# Architectural Decisions Record (docs/decisions.md)

## ADR 001: Explicit Model Metadata and Decoders over Metaclasses

- **Context:** Nox is a statically-typed language without Python-style dynamic metaclasses, class decorators that alter class structure at runtime, or compile-time reflection macros.
- **Decision:** Models are defined with explicit `Table` metadata and pure decoder/encoder functions. A generic `Model[T]` pairs the table metadata with typed `(Row) -> T` and `(T) -> dict[str, Value]` functions.
- **Consequences:** Eliminates runtime magic, ensures 100% static type safety, and avoids compiler/runtime crashes.

## ADR 002: Structured Value Union and Zero-Based Parameter Binding

- **Context:** Nox database drivers expect zero-based parameter bindings for `Statement.bind_*`. Concatenating values into SQL strings introduces severe injection risks.
- **Decision:** All query values are wrapped in a typed `Value` union (`val_int`, `val_str`, `val_float`, `val_bool`, `val_null`). The query compiler generates parameter lists in exact lockstep with placeholders.
- **Consequences:** Safe by construction. Zero SQL injection vulnerability for values.

## ADR 003: Dialect Abstraction Layer

- **Context:** SQLite and MySQL use `?` placeholders, while PostgreSQL requires numbered placeholders (`$1, $2, ...`). SQLite/PostgreSQL use `"` for identifiers, whereas MySQL uses `` ` ``. Key generation differs across engines.
- **Decision:** Introduce a `Dialect` class with dialect-specific methods (`quote_identifier`, `placeholder`, `column_type_sql`, `create_table_sql`, `limit_offset_sql`).
- **Consequences:** Queries compile cleanly to the targeted engine's dialect without leaky cross-engine syntax assumptions.

## ADR 004: State-Tracked Explicit Transactions

- **Context:** Database operations can fail mid-stream. Incomplete transactions leave connection state corrupted or tables locked.
- **Decision:** Provide an explicit `Transaction` object tracking states (`IDLE`, `ACTIVE`, `COMMITTED`, `ROLLED_BACK`, `FAILED`). Rollback is automatically triggered on unhandled exceptions in transaction scopes.
- **Consequences:** Clean lifecycle, no lingering open transactions, and strict ownership semantics.

## ADR 005: Built-in Connection Pooling

- **Context:** Creating new database connections per request is expensive.
- **Decision:** Implement a light, deterministic `ConnectionPool` with `acquire()` and `release()` semantics, tracking active and idle connections.
- **Consequences:** Reusable connections with predictable resource boundaries and zero external dependencies.

## ADR 006: Versioned Migration Manager

- **Context:** Applications need repeatable, reversible schema definitions.
- **Decision:** Provide a migration runner tracking applied versions in a metadata table (`_feather_migrations`). Support both forward (`up`) and rollback (`down`) scripts within transactions.
- **Consequences:** Clean, deterministic schema evolution.

## ADR 007: Declarative Foreign-Key Relationship Loaders

- **Context:** Full active-record graph persistence leads to unpredictable N+1 queries.
- **Decision:** Define explicit relationships (`HasOne`, `HasMany`, `BelongsTo`) and provide explicit eager loader methods that execute bounded, transparent queries.
- **Consequences:** Highly predictable query count, zero hidden lazy database fetches.

## ADR 008: Poisoned Connection Isolation and Monotonic Leases

- **Context:** Sockets severed mid-transaction or failed commits can corrupt connection state. Attempting subsequent rollbacks or re-leasing damaged connections causes cascading failures.
- **Decision:** Track `Session.is_poisoned` and `Session.lease_id`. Discard severed connections immediately upon release without running redundant rollbacks. Enforce capacity invariants (`total = active + idle <= max`). Block queries on poisoned sessions while permitting rollback cleanup.
- **Consequences:** Bulletproof connection pool stability, zero capacity leaks, and immediate quarantine of broken sockets.

## ADR 009: Two-Phase Tamper-Resistant Migration Checksums

- **Context:** Migration files must be guarded against post-deployment tampering. Migrating from 8-character hashes to SHA-256 without breaking existing databases requires smooth upgrades.
- **Decision:** Use standard SHA-256 checksums across UP and DOWN SQLs. Perform a two-phase check: validate legacy checksums in-memory, and only when all migrations verify, atomically upgrade database records to SHA-256. Reject duplicate or unknown applied versions.
- **Consequences:** Uncompromising cryptographic integrity with backwards compatibility.

## ADR 010: Grouped Batch Relations and Large IN Chunking

- **Context:** Resolving 1:N relations across many parents via individual queries causes N+1 performance degradation. Exceeding SQLite's 999 parameter limit in raw `IN (...)` queries crashes drivers.
- **Decision:** Implement `load_has_many_grouped` returning `dict[int, list[Child]]` (and `load_has_many_grouped_str` for string/UUID keys) in a single batched query, automatically chunked into 500-element slices.
- **Consequences:** Eliminates N+1 queries cleanly, supports UUID/string PKs, and guarantees zero parameter limit violations.

## ADR 011: Truly Atomic Migration Concurrency Locking & Non-Transactional DDL State Tracking

- **Context:** High-concurrency or multi-instance deployments risk simultaneous migration execution. Multi-step SELECT then INSERT/UPDATE patterns create race conditions. Furthermore, MySQL executes DDL with implicit commits, making traditional transaction rollbacks impossible.
- **Decision:**
  1. Pre-initialize a singleton lock row (`id = 1`) via dialect-specific SQL (`INSERT OR IGNORE`, `ON CONFLICT DO NOTHING`, `ON DUPLICATE KEY UPDATE`).
  2. Perform lock acquisition in a single atomic database statement:
     `UPDATE _feather_migration_lock SET is_locked = 1, locked_at = ?, locked_by = ?, timeout_at = ? WHERE id = 1 AND (is_locked = 0 OR timeout_at < ?)`.
  3. Enforce lock ownership matching on release (`release_lock(owner_token)`).
  4. Automatically recover stale locks when `timeout_at < current_timestamp`.
  5. For non-transactional DDL engines (MySQL), track execution states (`RUNNING`, `APPLIED`, `FAILED`) in `_feather_migrations`, preventing corrupted retries of partially applied DDL.
  6. Provide zero-side-effect dry runs (`preview_up`, `preview_down`).
- **Consequences:** 100% database-engine atomicity, cross-runner ownership protection, resilient stale-lock recovery, and schema protection against MySQL non-transactional DDL failures.

## ADR 012: Cryptographic Token Uniqueness, Active Lease Fencing, and Metadata Table Self-Upgrade

- **Context:** User-provided worker names (`locked_by`) or sequential IDs are not safe lock ownership tokens. Long-running migrations run the risk of lease expiration mid-execution, enabling a competing process to steal the lock and execute concurrent DDL. Additionally, upgrading Feather on existing databases fails if metadata tables (`_feather_migration_lock`, `_feather_migrations`) lack newly introduced columns.
- **Decision:**
  1. Decouple descriptive `locked_by` labels from secret ownership tokens (`owner_token`). Generate unguessable RFC-4122 v4 UUIDs using `nox.crypto.sha256` seeded by `nox.random.randint` and `nox.time.now()`.
  2. Implement active step-level lease fencing (`refresh_lock()`) before every migration execution step; immediately abort if the lease was lost or reclaimed.
  3. Integrate server-managed advisory locks (`pg_try_advisory_lock`, `GET_LOCK`) for PostgreSQL and MySQL.
  4. Implement `_ensure_metadata_columns()` in `init_table()` using zero-cost `LIMIT 0` probes to automatically upgrade legacy metadata tables via non-destructive `ALTER TABLE`.
  5. Refine dry-run error handling with `_is_table_not_found_error()` to ensure fatal connection drops or permission rejections are properly propagated.
  6. Provide administrative recovery methods (`repair_migration_status`, `drop_migration_record`) for manual operator intervention on non-transactional DDL states.
- **Consequences:** Eliminates lease hijacking, prevents split-brain execution on slow migrations, ensures seamless backward compatibility across versions, and exposes explicit administrative recovery tools.

## ADR 013: Dialect-Safe Advisory Lock Parsing, Statement-Level Lease Fencing, and Validated Metadata Recovery

- **Context:** Reading PostgreSQL boolean strings from advisory locks as integers produces false lock rejections. An expired lease could previously be extended retroactively if no competitor had yet claimed it. Multi-statement migrations without statement-level fencing risk lock loss during long individual DDL statements. Unchecked recovery API calls risk database corruption.
- **Decision:**
  1. Implement `Dialect.parse_advisory_lock_result()` to parse engine-native boolean/integer strings correctly. Use 2-key advisory locks with Feather's dedicated namespace ID `117901` on PostgreSQL.
  2. Enforce `timeout_at >= now_ts` in `refresh_lock()` SQL: leases can ONLY be extended while actively valid; expired leases cannot be renewed.
  3. Perform statement-level lease fencing before *every single SQL statement* inside a migration.
  4. Re-verify column existence via `LIMIT 0` after `ALTER TABLE` in `_ensure_metadata_columns()` to ensure real failures (permissions, disk full) are raised rather than swallowed.
  5. Bootstrap metadata tables under advisory lock mutual exclusion.
  6. Require migration lock and status whitelist validation on `repair_migration_status()` and `drop_migration_record()`, requiring explicit `force_unlock=True` to alter `APPLIED` migrations.
- **Consequences:** True cross-dialect advisory lock safety, zero split-brain execution during heavy DDL, verified self-upgrades, and protected administrative recovery operations.

## ADR 014: Context Managers, Acyclic Deterministic `__del__`, and Retryable Transactions

- **Context:** Manual `tx.rollback()` / `cp.release_connection(s)` boilerplate invites connection and transaction leaks when exceptions occur.
- **Decision:**
  1. Consolidate `Transaction` into `session.nox` (eliminating circular imports; `transaction.nox` re-exports) and implement `__enter__()` / `__exit__()` on `Transaction` and `PoolLease` (`pool.nox`).
  2. Keep object ownership strictly acyclic (`PoolLease -> ConnectionPool/Session`, `Transaction -> Session`) so Nox ARC invokes `__del__` deterministically on scope exit without reference cycles.
  3. Extend `FeatherError` with SQLSTATE/constraint fields, structured error subclasses (`UniqueConstraintError`, `DeadlockError`, `SerializationFailureError`, etc.), and `run_in_tx(..., *, retries=..., backoff_ms=...)` with exponential retry on transient failures.
- **Consequences:** Exception-safe transaction and pool scoping via `with` blocks plus leak-proof ARC destructors and structured error handling.

## ADR 015: Tagged `SqlValue`, Pure-Nox `nox.json` Codecs, and Optional `nox.reflect` Schema Mapping

- **Context:** Hand-writing row decoders/encoders and `Column` lists for every model creates unnecessary boilerplate on Nox 2.2, while C-backed stdlib modules (`nox.xxhash`, `nox.yyjson`, `nox.pcre2`) break WebAssembly and mobile builds.
- **Decision:**
  1. Keep Feather's core 100% pure Nox: use `nox.json`, `nox.path.safe_join`, `nox.crypto`, and `nox.reflect`; exclude unconditional imports of C-backed `nox.xxhash`, `nox.yyjson`, and `nox.pcre2`.
  2. Provide `enum SqlValue` for pattern-matching value dispatch alongside existing `Value` structs.
  3. Support `@dataclass` + `@derive("copy", "json")` dirty-tracking (`compute_dirty_fields`, `Session.save_changes`, `dataclass_model[T]`) and optional `reflect_schema.reflect_table` / `reflect_dataclass_model` for `@table`, `@primary_key`, `@auto_increment`, `@nullable`, `@unique`.
- **Consequences:** Zero-boilerplate declarative models when desired, 100% backward compatibility with explicit `Model[T]`, and strict pure-Nox portability.

## ADR 016: Lazy Chunked Streaming (`yield` / `Iterator[T]`) and Disk SQL Migration Loading

- **Context:** Materializing large tables into a `list[T]` consumes excessive memory, and multi-environment deployments often manage `.sql` files in a migrations directory.
- **Decision:**
  1. Add `Session.stream[T]` and `Session.stream_rows` using Nox `yield` generators over chunked `LIMIT`/`OFFSET` slices, plus `Session.stream_keyset[T]` for O(1) ordered keyset pagination.
  2. Add `safe_migration_path`, `safe_sqlite_path` (`nox.path.safe_join` traversal confinement), and `load_migrations_from_dir` (`nox.fs.read_to_string` parsing `-- +feather Up` / `-- +feather Down`).
- **Consequences:** Bounded memory iteration over arbitrarily large result sets with safe path confinement for local files.

## ADR 017: Zero-Allocation JSON Tape Mapping, Exception Cause Chaining, Scalar `match`, and Module Boundaries

- **Context:** Nox `2.2.4` introduced the zero-allocation `nox.json.pos_*` tape navigation API, `2.2.5` added opt-in `__all__` module visibility checks, `2.2.22` added `Exception.cause` (`raise ... from`), and `2.2.37`/`2.2.38` added scalar `match` lowering to LLVM jump tables.
- **Decision:**
  1. Replace `JsonValue` node-tree traversal inside `mapper.json_object_to_values` with `nox.json.pos_*` (`pos_root`, `pos_len`, `pos_key`, `pos_at`, `pos_kind`, `pos_int`, `pos_number`, `pos_bool`, `pos_str`, `pos_dump`) and expose `json_pos_get_*` / `row_json_get_*` extractors.
  2. Chain wrapped driver/JSON/filesystem/path exceptions with `raise ... from e` and use bare `raise` in pass-through `except` blocks so `Exception.cause` preserves original diagnostics without swallowing rollback failures.
  3. Use scalar `match` for fixed SQLSTATE/dialect/column-type dispatch (`errors.nox`, `dialects.nox`, `mapper.nox`, `reflect_schema.nox`, `value.nox`).
  4. Enforce compile-time module encapsulation via `__all__` on pure-function/class modules (`errors`, `types`, `mapper`, `reflect_schema`, `pool`, `migrations`); omit `__all__` on constant/enum-exporting modules (`value`, `metadata`, `dialects`, `query`, `session`, `relations`) until `noxc` allows constants/enums in `__all__`.
  5. Expose `Session.execute_script(sql)` for multi-statement `;`-delimited DDL/migration scripts built on `nox.sqlite` `2.1.195+` while keeping parameterized CRUD strictly in `execute_raw`/`query_raw`.
- **Consequences:** Faster pure-Nox JSON model encoding/field access, lossless error cause chains, cleaner pattern-matched dispatch, and stricter module hygiene.

## ADR 018: Flat Zero-Allocation Companion Enums, Complete `__all__` Enforcement, and `nox.decimal` Bridge

- **Context:** Nox `2.2.61` compiles pure-variant enums into allocation-free scalar tags, `2.2.63` extended `__all__` to module constants and facade re-exports plus field context managers (`with self.guard`), and `2.2.158` delivered fast 128-bit/SIMD paths in pure-Nox `nox.decimal`.
- **Decision:**
  1. Introduce additive zero-allocation flat enums (`DialectKind`, `ColumnType`, `OrderDir`, `TxState`) with conversion helpers (`kind_enum()`, `dialect_from_kind()`, `type_enum()`, `SelectQuery.order_dir()`, `state_enum()`) while keeping every integer constant (`DIALECT_*`, `TYPE_*`, `ORDER_*`, `TX_STATE_*`) intact for 100% backward compatibility.
  2. Enforce complete `__all__` boundaries across all Feather modules (`value`, `metadata`, `dialects`, `query`, `session`, `transaction`, `relations`, `feather`) in addition to the existing pure-function/class modules.
  3. Add pure-Nox `Decimal.to_nox_decimal()` and `from_nox_decimal()` helpers (`types.nox`) bridging Feather's lossless SQL `Decimal` representation with fast `nox.decimal.Decimal` arithmetic.
- **Consequences:** Type-safe zero-allocation enum ergonomics, airtight compile-time API visibility across the entire package, and fast exact decimal math with zero C-library lock-in.
