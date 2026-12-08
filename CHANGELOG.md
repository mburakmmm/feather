# Changelog

All notable changes to **Feather** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.1] - 2026-12-08

### Added
- **Repeatable Benchmark Suite (`benchmarks/feather_bench.nox`):**
  - Added 10 workloads measuring single/bulk inserts, complex query compilation, PK lookup, `dataclass_model` row decoding, pool acquire/release, keyset streaming, relation batch deduplication, and ISO-8601 parsing with `nox.time.monotonic_ns()`.
- **SQLite Native RowID Hook & Column Layout Mapping (`session.nox`, `mapper.nox`, `feather.nox`):**
  - Added `FeatherConn.last_insert_rowid()`, `wrap_sqlite_connection`, and `create_sqlite_session` (used by `connect_sqlite` and `create_sqlite_pool`).
  - Added `row_column_indices(row, tbl)`, `row_to_json_with_indices(row, tbl, col_indices)`, and `Model.set_batch_decoder(bd)`.

### Performance
- **Session & SQL Execution (`session.nox`, `value.nox`):**
  - Replaced full-SQL `nox.strings.upper(sql)` + token list allocation in `Session.execute_raw` with an $O(1)$ prefix scanner (`_detect_tx_control`).
  - Eliminated the second `SELECT last_insert_rowid()` round-trip in `Session.insert()` when using `nox.sqlite.Connection.last_insert_rowid()`.
  - Prebuilt non-PostgreSQL row placeholder templates in `insert_many()`, compiled base SQL once in `stream()` / `stream_rows()`, hoisted SQL templates + `pk_idx` out of `stream_keyset()`, added direct SQL paths for `find_by_id()` / `delete_by_id()`, and removed intermediate `SqlValue` allocation in `bind_value()`.
- **Pool, Mapping, Query Builder, Relations & Metadata (`pool.nox`, `mapper.nox`, `query.nox`, `relations.nox`, `metadata.nox`, `types.nox`):**
  - Switched `ConnectionPool.acquire()` from $O(N)$ list reconstruction to `self.idle_conns.pop()`.
  - Computed column index maps once per batch in `dataclass_model[T]` and reduced `row_to_json()` from $O(C^2)$ to $O(C)$.
  - Reused shared `_EMPTY_VALUES` across non-list predicates, replaced loop string concatenation with `nox.strings.join` / string slicing in `compile_where_clause` and `parse_iso_datetime`, skipped redundant validation in `SelectQuery.clone()`, indexed `Table.col_map` for $O(1)$ column lookup, and deduplicated foreign-key lists in `RelationLoader` batch loaders.

## [0.5.0] - 2026-12-06

### Added
- **Zero-Allocation Flat Companion Enums (`dialects.nox`, `metadata.nox`, `query.nox`, `session.nox`):**
  - Added pure-variant flat enums (`noxc 2.2.61+` allocation-free scalar tags): `DialectKind`, `ColumnType`, `OrderDir`, `TxState`.
  - Added `Dialect.kind_enum()`, `dialect_from_kind(k)`, `Column.type_enum()`, `SelectQuery.order_dir(col, dir)`, and `Transaction.state_enum()` alongside existing integer constants (`DIALECT_*`, `TYPE_*`, `ORDER_*`, `TX_STATE_*`) for 100% backward compatibility.
- **Complete Module Encapsulation (`__all__` — `noxc 2.2.63+`):**
  - Added `__all__` exports to all remaining modules (`value.nox`, `metadata.nox`, `dialects.nox`, `query.nox`, `session.nox`, `transaction.nox`, `relations.nox`, and top-level facade `feather.nox`) covering constants, enums, classes, functions, and facade re-exports.
- **Exact Financial Decimal Bridge (`types.nox`, `feather.nox` — `nox.decimal` `v2.2.158`):**
  - Added `Decimal.to_nox_decimal() -> nox.decimal.Decimal` and `from_nox_decimal(d: nox.decimal.Decimal) -> Decimal` connecting SQL string decimals with fast exact arithmetic while preserving `DecimalError` cause chains.
- **Runtime Modernization & Tests (`noxc 2.2.194`):**
  - Simplified `ConnectionPool.release_connection` (`pool.nox`) to use `self.idle_conns.append(fc)` directly via `v2.2.43` stable list handles.
  - Added 3 new test suites (`flat_enums_test.nox`, `complete_visibility_test.nox`, `sqlite_nul_and_json_depth_test.nox`) verifying flat enums, full `__all__` exports, `Decimal <-> nox.decimal` arithmetic, `nox.test.assert_false`, `_ = expr` discard, `with self.guard as ...:` field context managers (`v2.2.63`), SQLite embedded NUL text fidelity (`v2.2.63`), and >32 JSON nesting depth diagnostics (`v2.2.152`).
  - Updated CI/Release fallback compiler pins to `v2.2.194` and bumped `nox.json` to `0.5.0`.

## [0.4.0] - 2026-11-19

### Added
- **Zero-Allocation `nox.json.pos_*` JSON Mapping (`mapper.nox`, `feather.nox`):**
  - Rewrote `json_object_to_values` using `nox.json.pos_*` (`pos_root`, `pos_kind`, `pos_len`, `pos_key`, `pos_at`, `pos_int`, `pos_number`, `pos_bool`, `pos_str`, `pos_dump`) to avoid intermediate child `JsonValue` AST node allocations.
  - Added direct zero-tree extractors: `json_pos_get_str`, `json_pos_get_int`, `json_pos_get_float`, `json_pos_get_bool`, `row_json_get_str`, `row_json_get_int`, `row_json_get_bool`.
- **Exception Cause Chaining (`raise ... from e` & bare `raise`):**
  - Updated `types.nox`, `mapper.nox`, `migrations.nox`, and `session.nox` (`Transaction`, `Session.execute_raw`, `Session.query_raw`, `Session.run_in_tx`, `safe_sqlite_path`) to preserve `Exception.cause` across wrapped driver, JSON, path, and filesystem failures without masking rollback errors.
- **Multi-Statement Script Execution (`session.nox`):**
  - Added `Session.execute_script(sql: str) -> int` leveraging `nox.sqlite` `2.1.195+` sequential statement execution (`execute_script`) for unparameterized DDL/migration blocks.
- **Module Visibility (`__all__`) & Nox 2.2.38 Idioms:**
  - Added opt-in `__all__` exports to `errors.nox`, `types.nox`, `mapper.nox`, `reflect_schema.nox`, `pool.nox`, and `migrations.nox`.
  - Refactored `errors.nox`, `dialects.nox`, `value.nox`, `mapper.nox`, and `reflect_schema.nox` dispatch tables to scalar `match` (`noxc 2.2.37+`).
  - Formatted `feather.nox` facade imports using multi-line parenthesized `from ... import (...)` syntax (`noxc 2.1.195+`).
- **Tests, Examples & CI:**
  - Added 5 new test suites (`error_cause_chain_test`, `json_pos_mapper_test`, `module_visibility_test`, `compiler_regression_2_2_test`, `multi_with_and_script_test`) verifying compound `with cp.lease() as s, s.transaction() as tx:`, spread syntax (`{**a, **b}`, `[*a, *b]`), `type` aliases, local `:=`, attribute Optional narrowing, and inline `model.encode(...)` on `noxc 2.2.38`.
  - Updated CI/Release workflow fallback compiler pins to `v2.2.38` and bumped `nox.json` to `0.4.0`.

## [0.3.0] - 2026-11-15

### Added
- **Context Managers & Deterministic Leak Protection (`session.nox`, `pool.nox`):**
  - Added `with` protocol support (`__enter__`, `__exit__`) on `Transaction` (`with s.transaction() as tx:`) and `PoolLease` (`with cp.lease() as s:`) for guaranteed exception-safe rollback and pool connection return.
  - Added acyclic ARC destructors (`__del__`) on `Session` and `PoolLease` as last-resort leak guards.
- **Variadic & Keyword-Only Query / Update Ergonomics (`query.nox`, `session.nox`):**
  - Added `select_cols(table, *columns)`, `SelectQuery.cols(*columns)`, `SelectQuery.group_by_cols(*cols)`, `in_vals(col, *vals)`, `SelectQuery.clone()`, and keyword-only `SelectQuery.paginate(page, *, per_page=20)`.
  - Added `Session.update_fields(tbl, where_clause, **fields)`.
- **Structured Driver Errors, Retryable Transactions & Timeouts (`errors.nox`, `session.nox`):**
  - Added `sqlstate`, `table`, `column`, `constraint` fields and `is_retryable()` to `FeatherError`.
  - Added typed subclasses: `UniqueConstraintError`, `ForeignKeyError`, `NotNullViolationError`, `CheckConstraintError`, `DeadlockError`, `SerializationFailureError`, `QueryCanceledError`, plus `classify_driver_error` and `from_postgres_error`.
  - Added `wrap_postgres_connection`, `create_postgres_session`, `Session.is_ok()`, `set_query_timeout`, `set_statement_timeout`, `set_lock_timeout`, `cancel()`, and `Session.run_in_tx(fn, *, retries=0, backoff_ms=5)`.
- **Path Traversal Confinement (`session.nox`, `pool.nox`, `migrations.nox`):**
  - Integrated `nox.path.safe_join` via `safe_sqlite_path`, `connect_sqlite_safe`, `create_safe_sqlite_pool`, and `safe_migration_path`.
- **Algebraic `SqlValue`, Pure-Nox JSON & Reflection Mapping (`value.nox`, `types.nox`, `mapper.nox`, `reflect_schema.nox`):**
  - Added tagged `enum SqlValue` (`Integer`, `Float`, `Text`, `Boolean`, `Null`), `bind_sql_value`, `from_sql_value`, and `Value.to_enum()`.
  - Added pure-Nox `nox.json` helpers (`json_parse`, `json_dump`, `json_dump_pretty`, `row_get_json`, `row_get_json_by_name`, `row_to_json`, `json_object_to_values`, `values_to_json`), `dataclass_model[T]`, `compute_dirty_fields`, and `Session.save_changes` for `@dataclass` + `@derive("copy", "json")` workflows.
  - Added optional declarative `reflect_schema` module (`reflect_table`, `reflect_dataclass_model`) powered by `nox.reflect` (`@table`, `@primary_key`, `@auto_increment`, `@nullable`, `@unique`).
- **Lazy Streaming Queries & Disk Migration Loader (`session.nox`, `migrations.nox`):**
  - Added `yield` / `Iterator[T]` lazy chunked generators `Session.stream[T]`, `Session.stream_rows`, and `O(1)` seek-based `Session.stream_keyset[T]`.
  - Added `load_migration_file` and `load_migrations_from_dir` using `nox.fs.read_to_string` with `-- +feather Up` / `-- +feather Down` markers.
- **Examples & Expanded Test Suite:**
  - Added 10 new unit and integration test suites (`enum_value_test`, `error_classification_test`, `variadic_query_test`, `reflect_schema_test`, `context_manager_test`, `tx_context_test`, `dirty_tracking_test`, `dataclass_crud_test`, `streaming_test`, `safe_path_migration_test`) and 2 new examples (`examples/modern_dataclass.nox`, `examples/streaming_and_with.nox`).

## [0.2.8] - 2026-10-27

### Added
- **Dialect-Safe Advisory Lock Result Parsing (`dialects.nox`, `migrations.nox`):**
  - Added `Dialect.parse_advisory_lock_result(row: Row) -> bool` handling PostgreSQL boolean strings (`"t"`, `"true"`, `"1"`) without assuming integer conversion on `libpq` rows, and MySQL integer results with NULL safety.
  - Multi-app namespace isolation: PostgreSQL uses 2-key integer locking `pg_try_advisory_lock(117901, hash)` with Feather namespace constant `117901`, preventing advisory lock collisions between different applications sharing the same database.
- **Strict Lease Renewal Continuity in `refresh_lock()` (`migrations.nox`):**
  - Added `AND timeout_at >= ?` condition to `refresh_lock` SQL update. Enforces that a lease can ONLY be renewed while still active; an already expired lease cannot be retroactively extended.
- **Statement-Level Lease Fencing (`migrations.nox`):**
  - `migrate_up` and `migrate_down` now actively verify and extend the lease before *every single DDL statement* within a migration. If any heavy statement takes longer than the lease duration, the subsequent statement is aborted before execution with `MigrationError`.
- **Verified Metadata Self-Upgrade & Mutual Exclusion (`migrations.nox`):**
  - `_ensure_metadata_columns()` re-verifies column existence via `LIMIT 0` if `ALTER TABLE` fails. Tolerates concurrent execution while raising `MigrationError` on genuine failures (permissions, disk full, syntax).
  - `init_table()` runs under an advisory lock on PostgreSQL and MySQL, preventing race conditions during table bootstrap.
- **Restricted & Protected Migration Recovery API (`migrations.nox`):**
  - `repair_migration_status(version, new_status, force_unlock = False)` strictly validates `new_status` against `["APPLIED", "RUNNING", "FAILED"]`, rejecting invalid inputs (e.g. `"BANANA"`).
  - Both `repair_migration_status` and `drop_migration_record` require acquiring the migration lock and forbid modifying or dropping an already `APPLIED` migration without explicit `force_unlock=True`.
- **Expanded Integration Tests:**
  - Added multi-connection concurrent `init_table()` on shared memory, expired lease renewal rejection, recovery API input validation, and `force_unlock` protections.

## [0.2.7] - 2026-10-27

### Added
- **Cryptographic Token Uniqueness & Worker Label Decoupling (`migrations.nox`, `dialects.nox`):**
  - Added `owner_token` column to `_feather_migration_lock`.
  - Implemented `generate_lock_token() -> str` generating cryptographically seeded RFC-4122 v4 UUIDs combining `nox.crypto.sha256`, high-entropy `nox.random.randint`, and `nox.time.now()`.
  - Separates descriptive caller name (`locked_by`, e.g. `"api-worker-1"`) from secret ownership token (`owner_token`), eliminating release spoofing and lease ID collisions.
- **Active Lease Fencing & Heartbeat during Long Migrations (`migrations.nox`):**
  - Added `refresh_lock(owner_token: str = "", additional_seconds: int = 300) -> bool` to extend active leases.
  - In `migrate_up()` and `migrate_down()`, an atomic lease fencing check is executed before every migration step. If the lease was expired or reclaimed by another process, execution immediately halts with `MigrationError("migration lease lost or reclaimed by another instance: aborting execution to prevent concurrent schema corruption")`.
- **Database Engine Advisory Locks (`dialects.nox`, `migrations.nox`):**
  - Added `Dialect.advisory_lock_sql` and `Dialect.advisory_unlock_sql` supporting PostgreSQL (`pg_try_advisory_lock`) and MySQL (`GET_LOCK`), guaranteeing session-level server-managed lock drops upon socket death.
- **Automatic Metadata Table Self-Upgrade (`migrations.nox`):**
  - Implemented `_ensure_metadata_columns()` in `init_table()`.
  - Seamlessly inspects existing tables (`_feather_migration_lock`, `_feather_migrations`) using zero-cost `LIMIT 0` probing, automatically applying non-destructive `ALTER TABLE` upgrades to add `owner_token`, `timeout_at`, and `status` when upgrading from v0.2.0–v0.2.6.
- **Fatal Error Propagation in Dry-Run Previews (`migrations.nox`):**
  - Implemented `_is_table_not_found_error(err_msg)` in `preview_up` and `preview_down`. Only genuine missing-table conditions are treated as empty initial schema; connection drops, permission rejections, and syntax errors are cleanly propagated as `MigrationError`.
- **Administrative Migration Status Recovery API (`migrations.nox`):**
  - Added `repair_migration_status(version: int, new_status: str = "APPLIED")` to update partially executed non-transactional migration states.
  - Added `drop_migration_record(version: int)` to remove corrupted records following manual intervention.
- **Metadata Self-Upgrade Integration Test Suite:**
  - Added `tests/integration/migration_metadata_upgrade_test.nox` verifying legacy schema upgrading and dry-run error propagation. Total suite expanded to 30 test files (100% pass rate).

## [0.2.6] - 2026-10-27

### Added
- **Atomic Concurrency Lock Acquisition (`migrations.nox`, `dialects.nox`):**
  - Pre-initializes a singleton lock row (`id = 1`) via `Dialect.init_migration_lock_row_sql()` (`INSERT OR IGNORE` in SQLite, `ON CONFLICT (id) DO NOTHING` in PostgreSQL, `ON DUPLICATE KEY UPDATE` in MySQL).
  - Single conditional `UPDATE _feather_migration_lock SET is_locked = 1, locked_at = ?, locked_by = ?, timeout_at = ? WHERE id = 1 AND (is_locked = 0 OR timeout_at < ?)` executes with 100% database engine-level atomicity, eliminating race conditions between select and update.
- **Lock Ownership Verification (`migrations.nox`):**
  - Generates unique ownership tokens for each lock acquisition (`token: str = mgr.acquire_lock(...)`).
  - `release_lock(owner_token)` strictly validates lock ownership against the database record before releasing. Attempts by third-party runners or different instances to release another runner's lock raise `MigrationError("cannot release migration lock: lock ownership mismatch ...")`.
- **Stale Lock Recovery & Timeout Handling (`dialects.nox`, `migrations.nox`):**
  - Added `timeout_at` integer column to `_feather_migration_lock`.
  - `acquire_lock(locked_by, timeout_seconds = 300)` automatically sets expiration epoch. Stale locks left behind by crashed or killed workers are automatically and atomically reclaimed when `timeout_at < current_timestamp`.
- **MySQL Non-Transactional DDL Failure State Tracking (`dialects.nox`, `migrations.nox`):**
  - Added `status` column (`'RUNNING'`, `'APPLIED'`, `'FAILED'`) to `_feather_migrations`.
  - On non-transactional DDL engines (e.g., MySQL implicit commits), migrations are recorded as `'RUNNING'` prior to executing DDL statements.
  - Successfully executed migrations transition to `'APPLIED'`.
  - Failed migrations transition to `'FAILED'`. Any subsequent run immediately halts with `MigrationError` until manual resolution, preventing corrupted retries of partially applied DDL.
- **Zero-Side-Effect Dry-Run Previews (`migrations.nox`):**
  - Added `preview_up() -> list[str]` and `preview_down(target_version: int) -> list[str]` which inspect schema state without acquiring locks, initializing tables, or mutating the database.
- **Strict Whitespace-Independent SQL Tokenizer (`session.nox`):**
  - Implemented `_extract_sql_tokens(sql)` which scans across spaces, tabs (`\t`), newlines (`\n`, `\r`), and semicolons (`;`).
  - Correctly detects `BEGIN`, `START TRANSACTION`, `COMMIT`, `ROLLBACK`, `END` with arbitrary leading/trailing whitespace or newlines without false matches on words like `BEGINNING`.
- **Multi-Connection Concurrency Integration Suite (`tests/integration/migration_lock_test.nox`):**
  - Validates true cross-process concurrency using independent connection handles over shared memory (`file:memdb_shared_lock?mode=memory&cache=shared`).
  - Confirms lock conflicts, ownership protection, stale lock recovery, and zero side-effects on dry-run previews.

## [0.2.5] - 2026-10-27

### Added
- **Migration Concurrency Locking (`migrations.nox`, `dialects.nox`):**
  - Added dedicated `_feather_migration_lock` table tracking active migration locks (`id`, `is_locked`, `locked_at`, `locked_by`).
  - `acquire_lock(locked_by: str = "feather")` and `release_lock()` prevent race conditions when multiple application instances attempt simultaneous schema migrations.
  - `migrate_up()` and `migrate_down()` automatically acquire the concurrency lock and ensure it is reliably released even upon failure.
- **Migration Dry-Run & Plan Inspection (`migrations.nox`):**
  - Added `plan_up() -> list[str]` returning the exact list of UP SQL statements that would be executed without applying them.
  - Added `plan_down(target_version: int) -> list[str]` returning the rollback SQL statements without altering database state.
- **Dialect-Aware Transactional DDL Policy (`dialects.nox`, `migrations.nox`):**
  - Added `Dialect.supports_transactional_ddl() -> bool` returning `True` for SQLite and PostgreSQL, and `False` for MySQL.
  - Accurately accounts for MySQL's implicit commit behavior on DDL statements (`CREATE`, `DROP`, `ALTER`).
  - In MySQL, non-transactional DDL execution failures are explicitly diagnosed with clear messages indicating potential partial execution due to implicit commits.
- **Dedicated Migration Concurrency & Dry-Run Test Suite:**
  - Added `tests/integration/migration_lock_test.nox` verifying lock acquisition, concurrent acquisition rejection, automatic release, and `plan_up`/`plan_down` dry runs.

### Changed & Hardened
- **Poisoned Session Query Guard (`session.nox`):**
  - `_ensure_open(allow_cleanup: bool = False)` now actively checks `self.is_poisoned`.
  - Normal CRUD queries (`insert`, `update`, `delete`, `create_table`, `query_raw`, etc.) on a poisoned session immediately raise `ConnectionError("cannot execute operation on a poisoned Session: connection or transaction state is corrupted")`.
  - Controlled transaction cleanup operations (`ROLLBACK`) are permitted through `allow_cleanup = True` during recovery before session release.
- **Strict SQL Token Parsing for Raw Transactions (`session.nox`):**
  - Replaced broad prefix matching with tokenized SQL parsing (`nox.strings.split`).
  - Verifies exact command tokens (`first_token == "BEGIN"`, `first_token == "START" and second_token == "TRANSACTION"`), preventing false matches on non-transactional identifiers like `BEGINNING`.

## [0.2.4] - 2026-10-27

### Added
- **Migration Auto-Sorting and Duplicate Detection (`migrations.nox`):**
  - `MigrationManager` automatically sorts input migration lists into ascending order by `version` at initialization time via deterministic insertion sort.
  - Rejects duplicate migration versions with `MigrationError("duplicate migration version detected: ...")`.
  - Guarantees `migrate_up()` runs in strictly ascending order (`1 -> 2 -> 3`) and `migrate_down()` runs in strictly descending order (`3 -> 2 -> 1`) even if input lists are unsorted or out-of-order.
- **Rejection of Unknown Applied Migration Versions (`migrations.nox`):**
  - `verify_checksums()` now actively detects if any applied migration recorded in `_feather_migrations` is missing from the codebase/migration list, raising `MigrationError("unknown applied migration version in database: ... (migration missing from codebase)")`.
  - Prevents accidental or silent omission of applied migration definitions from the application repository.
- **Dedicated Migration Order & Validation Test Suite:**
  - Added `tests/integration/migration_validation_test.nox` verifying duplicate version rejection, scrambled list auto-sorting, and missing applied version detection.

### Changed & Hardened
- **Poisoned Connection Marking & Zero-Rollback Disposal (`session.nox`, `transaction.nox`, `pool.nox`):**
  - Added `Session.is_poisoned: bool` tracking compromised or broken connections.
  - `Transaction.commit()` and `rollback()` set `s.is_poisoned = True` upon encountering any driver or socket failure.
  - `ConnectionPool.release_connection()` inspects `s.is_poisoned` first; if poisoned, it immediately terminates and discards the socket (`fc.close()`) without attempting a redundant, failing rollback.
- **Enhanced Raw SQL Transaction Detection (`session.nox`):**
  - `execute_raw()` normalizes queries by stripping trailing semicolons and whitespace.
  - Supports `BEGIN;`, `BEGIN IMMEDIATE;`, `BEGIN EXCLUSIVE;`, `START TRANSACTION;`, and prefixed commands (`starts_with("BEGIN")`, `starts_with("START TRANSACTION")`) for robust `in_transaction` tracking.
  - Accurately clears `in_transaction = False` on `COMMIT;`, `ROLLBACK;`, and `END;`.

## [0.2.3] - 2026-10-27

### Added
- **String and UUID Grouped Relation Loading (`relations.nox`):**
  - Added `RelationLoader.load_has_many_grouped_str[C]` and `load_relation_has_many_grouped_str[C]` returning `dict[str, list[C]]` mapping string and UUID primary keys to child record lists.
- **Configurable Connection Liveness Ping (`pool.nox`):**
  - Added `ping_on_acquire: bool = True` to `PoolConfig`, `create_pool`, and `create_sqlite_pool` enabling optional fast-path acquire without round-trip health checks in latency-critical environments while retaining full capability to isolate poisoned connections.
- **Pre-Rollback Checksum Verification in `migrate_down()` (`migrations.nox`):**
  - `migrate_down()` now executes `verify_checksums()` prior to executing any rollback SQL, ensuring tampered migration files cannot execute arbitrary unverified down migrations.
- **Dedicated Transaction Lifecycle and Atomic Migration Verification Test Suites:**
  - `tests/integration/transaction_lifecycle_test.nox` verifying clean connection releases, uncommitted transaction auto-rollbacks, rollback failure isolation, and configurable health checks.
  - `tests/integration/migration_rollback_verify_test.nox` verifying atomic multi-migration legacy upgrades and rollback aborts upon checksum divergence.

### Changed & Hardened
- **Strict Conditional Rollback on Connection Release (`pool.nox`, `session.nox`):**
  - `release_connection()` only triggers `ROLLBACK` when `s.in_transaction == True`. Clean connections (committed or idle) are immediately returned to the idle pool without executing redundant rollbacks or generating benign driver errors.
  - Raw SQL inspection in `Session.execute_raw` now tracks `in_transaction = True` on `BEGIN`/`START TRANSACTION` and `False` on `COMMIT`/`ROLLBACK`.
- **Transaction Abort State Preservation on Failed Operations (`transaction.nox`):**
  - `Transaction.commit()` and `rollback()` only clear `s.in_transaction` upon successful completion. Failed commits or rollbacks preserve `in_transaction = True` so connection pool release reliably cleans up or discards the compromised connection.
- **Atomic Legacy Migration Checksum Upgrades (`migrations.nox`):**
  - `MigrationManager.verify_checksums()` now executes in two distinct phases: in-memory verification across all migrations first, followed by a single transactional batch update for all legacy checksums (`UPDATE _feather_migrations SET checksum = ? WHERE version = ?`). If any migration in the suite fails verification, the transaction aborts and no checksums are partially upgraded.

## [0.2.2] - 2026-10-27

### Added
- **Poisoned / Severed Connection Isolation (`pool.nox`):**
  - Detects broken, poisoned, or severed database sockets during uncommitted transaction rollback on connection release.
  - Poisoned connections are permanently closed (`fc.close()`) and discarded, preventing recycled bad connections from corrupting subsequent callers.
- **Connection Health Checks on Acquire (`pool.nox`):**
  - Executes a lightweight liveness query (`SELECT 1`) on idle connections prior to lease issuance; dead connections are cleanly disposed of and replaced with fresh connections from the factory.
- **Graceful vs Force Pool Shutdown (`pool.nox`):**
  - `close_all(force: bool = False)`, `close_graceful()`, and `close_force()`.
  - Default graceful shutdown marks the pool as closed to new requests while allowing in-flight leased sessions to complete their queries before closing upon release.
- **Migration Checksum Backward Compatibility (`migrations.nox`):**
  - Seamless automatic upgrade path from v0.2.0 (8-character DJB2) to modern SHA-256 (64 characters).
  - Automatically validates legacy checksums with `compute_legacy_migration_checksum()` and upgrades the database tracking record in `_feather_migrations` to SHA-256 on the fly without breaking existing databases.
- **Grouped Batched Relation Loading (`relations.nox`):**
  - `RelationLoader.load_has_many_grouped[C]` and `load_relation_has_many_grouped[C]` returning `dict[int, list[C]]` mapping parent primary keys directly to their child records.
- **Parameter Chunking for Large IN Clauses (`relations.nox`):**
  - Added `BATCH_CHUNK_SIZE = 500` chunking in `load_has_many_batch` and `load_belongs_to_batch` to avoid database engine parameter limit violations.

### Changed & Hardened
- **Transaction State Tracking on Session (`session.nox`, `transaction.nox`):**
  - Added `Session.in_transaction: bool` managed directly by `Transaction.begin()`, `commit()`, and `rollback()`.
  - Avoids redundant rollback executions on clean connections during pool release.

## [0.2.1] - 2026-10-27

### Added
- **Batched Relation Eager Loading (`relations.nox`):**
  - `RelationLoader.load_has_many_batch[C](child_model, fk_col, parent_pks)` and `load_belongs_to_batch[P](parent_model, pk_col, fks)` querying multiple parent/foreign records in a single `IN (?, ?, ...)` query, completely eliminating N+1 query patterns.
  - Added relation helper wrappers: `load_relation_has_many_batch[C]` and `load_relation_belongs_to_batch[P]`.
  - Immediate empty-list return safeguard avoiding redundant database roundtrips.
- **Parenthesized Condition Grouping & Expression AST (`query.nox`):**
  - `SelectQuery.where_group(grp: WhereClause, logic: int = 1)` and `or_where_group(grp: WhereClause)` supporting arbitrary parentheses grouping such as `(role = 'admin' OR role = 'moderator') AND is_active = true`.
  - `WhereClause.add_group(grp: WhereClause, logic: int = 1)` enabling nested clause structures.
  - `ParamCollector` abstraction for safely collecting parameters across recursive where clause compilation while respecting compiler limitations.
- **Dialect-Aware Migration Table DDL (`dialects.nox`, `migrations.nox`):**
  - Added `Dialect.migration_table_sql()` ensuring valid DDL across all engines: `INT AUTO_INCREMENT PRIMARY KEY` on MySQL, `SERIAL PRIMARY KEY` on PostgreSQL, and `INTEGER PRIMARY KEY AUTOINCREMENT` on SQLite.

### Changed & Hardened
- **Connection Pool Lease Security & Invariant Maintenance (`pool.nox`, `session.nox`):**
  - Unique `pool_id` identification and monotonic per-acquisition `lease_id` tracking.
  - Double-release prevention: throws `PoolError` if a session is released more than once.
  - Foreign-pool release prevention: throws `PoolError` if attempting to release a session into a different pool.
  - Session invalidation on release: sets `is_released = True`, causing subsequent database operations on the released session to raise `ConnectionError`.
  - Automatic rollback of uncommitted transactions upon release to prevent transaction leakage.
  - Preserved pool capacity invariant: `total = len(idle_conns) + len(active_leases) <= max_connections`.
- **Cryptographic SHA-256 Migration Checksums (`migrations.nox`):**
  - Replaced non-cryptographic hash with standard `nox.crypto.sha256` yielding canonical 64-character hex digests.
  - Checksum computation now encompasses migration version, name, all `up_sqls`, and all `down_sqls` for tamper protection.
- **Strict `insert_many` Column Uniformity Validation (`session.nox`):**
  - Validates that every row in batch insertion possesses the exact column set derived from the initial row; raises `QueryBuildError` on missing or extraneous keys, preventing silent SQL NULL insertion.
- **Aggregate Column Identifier Validation (`query.nox`):**
  - Validates inner column identifiers inside `COUNT(...)`, `SUM(...)`, `AVG(...)`, `MIN(...)`, and `MAX(...)` in `SelectQuery.__init__` and `compile`, rejecting SQL injection fragments with `IdentifierError`.
- **Composite Primary Key Validation (`metadata.nox`):**
  - Rejects `is_auto_increment=True` on tables with multi-column composite primary keys at definition time with `QueryBuildError`.

## [0.2.0] - 2026-10-27

### Added
- **Lossless Type Codecs (`types.nox`, `value.nox`, `mapper.nox`):**
  - `Decimal` / `Money`: Fixed-point and arbitrary precision monetary value codec backed by string representation to prevent float rounding errors.
  - `DateTime`: ISO-8601 UTC parser and formatter (`parse_iso_datetime`) with year, month, day, hour, minute, second components.
  - `UUID`: RFC-4122 compliant 36-character canonical hex validator and formatter (`uuid_parse`, `is_valid_uuid`).
  - Added value constructors: `val_decimal`, `val_datetime`, `val_uuid`.
  - Added row mapper decoders: `row_get_decimal`, `row_get_opt_decimal`, `row_get_datetime`, `row_get_opt_datetime`, `row_get_uuid`, `row_get_opt_uuid`.
- **Batch Insertion (`session.nox`, `dialects.nox`):**
  - `session.insert_many(tbl: Table, rows: list[dict[str, Value]]) -> int`: Single-query multi-row `VALUES (?, ?), (?, ?)...` generator.
  - Dialect-aware parameter index compilation (`?` for SQLite/MySQL, dynamic `$1..$N` for PostgreSQL).
  - Empty-list safeguard returning 0 immediately without executing database queries.
- **SQL Aggregates, GROUP BY & HAVING AST (`query.nox`):**
  - Aggregate functions: `count_all()`, `count_col(col)`, `sum_col(col)`, `avg_col(col)`, `min_col(col)`, `max_col(col)`.
  - `SelectQuery.group_by(cols: list[str])` for grouping results with identifier validation.
  - `SelectQuery.having(pred: Predicate)` with parameterized predicate conditions (`HAVING count > ?`).
- **Composite Primary Key Support (`metadata.nox`, `session.nox`, `dialects.nox`):**
  - Multi-column primary key definitions in `Table` via `primary_keys: list[str]`.
  - Dialect DDL generation with table-level `PRIMARY KEY ("col1", "col2")` constraint and `NOT NULL` column definitions.
  - Composite CRUD helpers: `update_by_pk(tbl, pk_values, values)`, `delete_by_pk(tbl, pk_values)`, and `find_by_pk(model, pk_values)`.
- **Migration Checksum & Tamper Protection (`migrations.nox`):**
  - Deterministic 8-hex-digit checksum computation for all migration SQL statements (`compute_migration_checksum`).
  - Tracking table `_feather_migrations` stores recorded `checksum TEXT NOT NULL`.
  - Verification on `migrate_up` aborts with `MigrationError` if an already applied migration was altered in code.
- **Many-to-Many Relationships (`relations.nox`):**
  - `many_to_many(name, source_table, target_table, through_table, source_fk, target_fk, target_pk)` relation definition.
  - `RelationLoader.load_many_to_many` and `RelationLoader.load_relation_many_to_many` eager loading via inner join query through pivot table.
- **Upsert Operations (`session.nox`, `dialects.nox`):**
  - `session.upsert(tbl, values, conflict_target, update_values) -> int`.
  - Multi-dialect syntax: `ON CONFLICT (...) DO UPDATE SET ...` or `DO NOTHING` on SQLite and PostgreSQL, and `ON DUPLICATE KEY UPDATE ...` on MySQL.
- **CLI Migration & Verification Tool (`main.nox`):**
  - Subcommands: `feather demo`, `feather migrate status [db]`, `feather migrate up [db]`, `feather migrate down [ver] [db]`.

## [0.1.0] - 2026-10-27

### Added
- **Core Model & Schema System:**
  - Declarative table schema metadata (`Table`, `Column`) with identifier syntax validation (`validate_identifier`).
  - Column builders: `col_int`, `col_str`, `col_float`, `col_bool`.
  - Generic `Model[T]` pairing `Table` with typed `decoder: (Row) -> T` and `encoder: (T) -> dict[str, Value]`.
  - Type-safe row getters with SQL `NULL` optionals (`row_get_int`, `row_get_str`, `row_get_float`, `row_get_bool`, `row_get_opt_int`, `row_get_opt_str`, etc.).
- **Type-Safe Value Representation:**
  - `Value` union (`val_int`, `val_str`, `val_float`, `val_bool`, `val_null`).
  - Zero-based parameter binder for single-use Nox `Statement` handles.
  - Formatted debug value logging (`format_bound_values`).
- **Multi-Dialect Query Engine:**
  - `Dialect` abstraction supporting SQLite, PostgreSQL, and MySQL.
  - Dialect-aware identifier quotation (`"` for SQLite/Postgres, `` ` `` for MySQL).
  - Dialect-aware parameter placeholders (`?` for SQLite/MySQL, `$1..$N` for PostgreSQL).
  - Dialect DDL generation with auto-increment mapping (`INTEGER PRIMARY KEY AUTOINCREMENT`, `SERIAL PRIMARY KEY`, `INT AUTO_INCREMENT PRIMARY KEY`).
- **AST Query Builder:**
  - Fluent `SelectQuery` AST builder supporting `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, `OFFSET`, `INNER JOIN`, and `LEFT JOIN`.
  - Predicates: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `like`, `is_null`, `is_not_null`, `is_in`.
  - Invariant security: Empty `is_in([], ...)` lists safely compile to `1 = 0`.
- **Session & Unit of Work:**
  - `Session` coordinating connection execution, DDL, parameterized queries, and typed CRUD (`insert`, `find_all`, `find_by_id`, `find_where`, `update_by_id`, `delete_by_id`, `count`).
  - Protection against accidental table wipes on unfiltered `update` and `delete`.
  - Parameterized raw SQL execution escape hatch (`execute_raw`, `query_raw`).
- **Explicit Transactions:**
  - `Transaction` lifecycle tracking states: `IDLE`, `ACTIVE`, `COMMITTED`, `ROLLED_BACK`, `FAILED`.
  - Automatic rollback on exception in transaction block scopes.
- **Connection Pooling:**
  - `ConnectionPool` with bounded capacity, `acquire()`, `release_connection()`, and `close_all()`.
- **Schema Migrations:**
  - `MigrationManager` with transactional `migrate_up()` and `migrate_down()` execution.
  - `_feather_migrations` version tracking table.
  - Migration status reporter (`status()`).
- **Relationships:**
  - Declarative foreign-key relationship metadata (`has_one`, `has_many`, `belongs_to`).
  - `RelationLoader` for explicit, transparent eager loading without N+1 queries.
- **Testing & Documentation:**
  - 12 comprehensive unit and SQLite in-memory integration test suites passing 100%.
  - 8 executable examples in `examples/`.
  - Full documentation suite in `docs/`.
