
# Documentation

Namespaces: [main](#main)

---

# main

## Enums for 'main'

```js
// Which database is on the other end, and so how a statement is written.
+ enum Dialect { sqlite, mysql, postgres }
// Transaction isolation level.
+ enum IsolationLevel { default, read_uncommitted, read_committed, repeatable_read, serializable }
// What a value holds. Every database this package speaks to has the first six; a `list` is only ever an argument, which a statement expands into one value per item.
+ enum TYPE { null, bool, int, float, text, blob, list }
```

## Functions for 'main'

```js
// Converts any supported value (integers, floats, bools, text, json values, and nullable versions of those) into a `Value`.
+ fn convert(ndata: $T) Value
// Zero-array streaming scan of `rows` into `T`, passing each item to `handler` and stopping early when `handler` returns false. Closes `rows` and returns how many rows were seen.
+ fn each_row[T](rows: Rows, handler: local fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
// Returns true when `err` represents a transient serialization failure, deadlock, or lock timeout that is safe to retry by re-running the enclosing transaction.
+ fn is_retryable_error(err: Error) bool
// Computes the SHA-256 hex checksum of a migration's SQL text.
+ fn migration_checksum(sql: local &[u8]) String
// Turns the `:name` and `@name` placeholders of `statement` into the placeholders of `dialect` (`?`, or `$1`, `$2`, ... for Postgres) and returns the values in their order.
+ fn named(statement: local &[u8], values: ?Map[Value], dialect: Dialect (Dialect.sqlite)) (String, Array[Value]) !Error
// Like `named`, binding placeholders from the fields of a class or struct `record` (respecting `$tag(sql: ...)`, `$tag(sql: "-")`, and `$tag(inline)`).
+ fn named_for[T](statement: local &[u8], record: T, dialect: Dialect (Dialect.sqlite)) (String, Array[Value]) !Error
// Buffer-reusing form of `named`: appends the rewritten SQL to `out` and appends its bound values to `args`. Clear `out` and `args` before reusing across calls.
+ fn named_into(statement: local &[u8], values: ?Map[Value], out: ByteBuffer, args: Array[Value], dialect: Dialect (Dialect.sqlite)) void !Error
// Converts a class or struct's fields into a `Map[Value]` for named query parameters (`:name` / `@name`), including zero/false/empty fields even when tagged `$tag(omitempty)`. Respects `$tag(sql: ...)`, `$tag(sql: "-")`, `$tag(inline)`, and `$tag(sql_prefix: ...)`.
+ fn params_of[T](record: T) Map[Value]
// Quotes a table or column name for `dialect`: `"name"`, or `` `name` `` for MySQL. A quote inside the name is doubled, and a dot splits it, so `public.users` becomes `"public"."users"`. This is how a name that comes from input, or is a reserved word, goes into a statement or the query builder.
+ fn quote_identifier(name: local &[u8], dialect: Dialect (Dialect.sqlite)) String
// Writes a dialect-quoted identifier directly into `out` and returns the bytes written.
+ fn quote_identifier_into(name: local &[u8], out: Writer, dialect: Dialect (Dialect.sqlite)) uint !io:IoError
// Reads a row into a class or struct of your own.
+ fn row_to[T](row: Map[Value], bool_columns: ?Array[String] (null)) T !Error
// Returns the row as a JSON object, for an answer that goes straight out as JSON.
+ fn row_to_json_value(row: Map[Value], bool_columns: ?Array[String] (null)) Value
// Reads every row into a class or struct of your own, as `row_to` does for one.
+ fn rows_to[T](rows: Array[Map[Value]], bool_columns: ?Array[String] (null)) Array[T] !Error
// Streams every row of `rows` into `Array[T]` and closes `rows`.
+ fn scan_all[T](rows: Rows, bool_columns: ?Array[String] (null)) Array[T] !Error
// Scans the first row of `rows` into `T` and closes `rows`. Throws when no row exists.
+ fn scan_one[T](rows: Rows, bool_columns: ?Array[String] (null)) T !Error
// Scans the first row of `rows` into `T` and closes `rows`, returning null when empty.
+ fn scan_optional[T](rows: Rows, bool_columns: ?Array[String] (null)) ?T !Error
// Scans the first column of the first row of `rows` directly into scalar type `T` (e.g. `int`, `uint`, `String`, `bool`, `?String`, `Value`, or a custom `from_sql_value` type) and closes `rows`. Returns null if `T` is nullable and no row exists; otherwise throws on empty result.
+ fn scan_scalar[T](rows: Rows, bool_columns: ?Array[String] (null)) T !Error
// Scans the first column of every row of `rows` into `Array[T]` and closes `rows`.
+ fn scan_scalars[T](rows: Rows, bool_columns: ?Array[String] (null)) Array[T] !Error
// Converts a class or struct's fields into a `Map[Value]` for `insert_into(...).values(...)` or `update(...).set_many(...)`.
+ fn values_of[T](record: T) Map[Value]
```

## Classes for 'main'

```js
// Optional high-performance interface a `Rows` implementation may also implement.
+ interface ColumnarRows {
    // Releases what the query still holds.
    + fn close() void
    // Returns the column names in result order.
    + fn column_names() Array[String]
    // Reads the next row's values in column order into `out` (clearing `out` first).
    + fn next_values(out: Array[Value]) bool !Error
}
```

```js
// Conditions joined by `AND` and `OR`, with groups where the two are mixed.
+ class Conditions {
    // Returns an independent deep copy of this condition group.
    + fn clone() Conditions
    // Adds a group of conditions with `AND`, written in brackets.
    + fn group(build: local fn(Conditions)()) Conditions
    // How many conditions this group holds.
    + get length: uint
    // Adds a group of conditions with `OR`, written in brackets.
    + fn or_group(build: local fn(Conditions)()) Conditions
    // The same, joined with `OR`.
    + fn or_where(column: String, operator_or_value: ?Value, value: ?Value (not_given())) Conditions
    // Adds `column BETWEEN low AND high` with `OR`.
    + fn or_where_between(column: String, low: Value, high: Value) Conditions
    // Adds `EXISTS (<subquery>)` with `OR`.
    + fn or_where_exists(subquery: Query) Conditions
    // The same with `OR`.
    + fn or_where_in(column: String, values: Array[Value]) Conditions
    // Adds `column IN (<subquery>)` with `OR`.
    + fn or_where_in_subquery(column: String, subquery: Query) Conditions
    // Adds `column NOT BETWEEN low AND high` with `OR`.
    + fn or_where_not_between(column: String, low: Value, high: Value) Conditions
    // Adds `NOT EXISTS (<subquery>)` with `OR`.
    + fn or_where_not_exists(subquery: Query) Conditions
    // Adds `column NOT IN (...)` with `OR`. An empty list matches everything.
    + fn or_where_not_in(column: String, values: Array[Value]) Conditions
    // Adds `column NOT IN (<subquery>)` with `OR`.
    + fn or_where_not_in_subquery(column: String, subquery: Query) Conditions
    // Adds `column IS NOT NULL` with `OR`.
    + fn or_where_not_null(column: String) Conditions
    // Adds `column IS NULL` with `OR`.
    + fn or_where_null(column: String) Conditions
    // The same, joined with `OR`.
    + fn or_where_raw(condition: String, values: ?Map[Value] (null)) Conditions
    // Adds `column = value` with `AND`, or `column <operator> value` when given three arguments.
    + fn where(column: String, operator_or_value: ?Value, value: ?Value (not_given())) Conditions
    // Adds `column BETWEEN low AND high` with `AND`.
    + fn where_between(column: String, low: Value, high: Value) Conditions
    // Adds `EXISTS (<subquery>)` with `AND`.
    + fn where_exists(subquery: Query) Conditions
    // Adds `column IN (...)` with `AND`. An empty list matches nothing.
    + fn where_in(column: String, values: Array[Value]) Conditions
    // Adds `column IN (<subquery>)` with `AND`.
    + fn where_in_subquery(column: String, subquery: Query) Conditions
    // Adds `column NOT BETWEEN low AND high` with `AND`.
    + fn where_not_between(column: String, low: Value, high: Value) Conditions
    // Adds `NOT EXISTS (<subquery>)` with `AND`.
    + fn where_not_exists(subquery: Query) Conditions
    // Adds `column NOT IN (...)` with `AND`. An empty list matches everything.
    + fn where_not_in(column: String, values: Array[Value]) Conditions
    // Adds `column NOT IN (<subquery>)` with `AND`.
    + fn where_not_in_subquery(column: String, subquery: Query) Conditions
    // Adds `column IS NOT NULL` with `AND`.
    + fn where_not_null(column: String) Conditions
    // Adds `column IS NULL` with `AND`.
    + fn where_null(column: String) Conditions
    // Adds a condition written in SQL, with `AND`, for what `where` cannot say. Values go in by name, as in `Db.exec`.
    + fn where_raw(condition: String, values: ?Map[Value] (null)) Conditions
}
```

```js
// A database, whichever driver is behind it.
+ class Db {
    // The driver behind this database.
    + driver: Driver
    // Maximum cached statements per connection (0 disables statement caching).
    + statement_cache_size: uint

    // Runs a statement and returns every row it answered with.
    + fn all(statement: String, values: ?Map[Value] (null)) Array[Map[Value]] !Error
    // High-performance fast path: runs a statement with positional `args` and returns every row.
    + fn all_raw(statement: String, args: ?Array[Value] (null)) Array[Map[Value]] !Error
    // High-performance fast path: streams every row of a positional statement directly into `T`.
    + fn all_raw_to[T](statement: String, args: ?Array[Value] (null), bool_columns: ?Array[String] (null)) Array[T] !Error
    // Runs a statement and streams every row directly into `T`, reusing one row map instead of allocating a map per row.
    + fn all_to[T](statement: String, values: ?Map[Value] (null), bool_columns: ?Array[String] (null)) Array[T] !Error
    // Opens a transaction.
    + fn begin(immediate: bool (false)) void !Error
    // Opens a transaction and hands it back, for work that does not fit in a closure.
    + fn begin_transaction(immediate: bool (false)) Tx !Error
    // Opens a transaction with `options` (isolation level, read-only, immediate). When called while another transaction is already open on this `Db`, automatically creates a savepoint.
    + fn begin_transaction_with(options: TxOptions) Tx !Error
    // Clears all cached named-parameter plans and prepared statements held by this `Db`.
    + fn clear_statement_cache() void
    // Closes the connection.
    + fn close() void
    // Commits the open transaction.
    + fn commit() void !Error
    // Starts a `DELETE FROM` on this database.
    + fn delete_from(table: String) Query
    // Which database is on the other end.
    + get dialect: Dialect
    // High-performance fast path: streams rows of a positional statement into `T` one at a time.
    + fn each_raw_to[T](statement: String, args: ?Array[Value], handler: local fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
    // Walks the rows of a statement one at a time, without holding them all in memory.
    + fn each_row(statement: String, values: ?Map[Value], handler: local fn(Map[Value])(bool !Error)) uint !Error
    // High-performance fast path: streams rows of a positional statement one at a time, reusing one row map.
    + fn each_row_raw(statement: String, args: ?Array[Value], handler: local fn(Map[Value])(bool !Error)) uint !Error
    // Streams rows one at a time into `T`, passing each to `handler` and stopping early when it returns false. Returns how many rows were seen.
    + fn each_to[T](statement: String, values: ?Map[Value], handler: local fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
    // Runs a statement that reads no rows, and returns how many rows it changed.
    + fn exec(statement: String, values: ?Map[Value] (null)) uint !Error
    // High-performance fast path: runs a statement with positional driver placeholders (`?` or `$1`) and positional `args`, bypassing `:name` scanning and map allocation.
    + fn exec_raw(statement: String, args: ?Array[Value] (null)) uint !Error
    // Starts an `INSERT INTO` on this database.
    + fn insert_into(table: String) Query
    // The id the last insert wrote. SQLite and MySQL fill this in; Postgres has no such counter, so ask it for the id with `INSERT ... RETURNING id` instead.
    + fn last_insert_id() int
    // Wraps a driver. Drivers call this; a program calls the driver's own function.
    + static fn new(driver: Driver) Db
    // Runs a statement and returns its first row, or null when it answered with none.
    + fn one(statement: String, values: ?Map[Value] (null)) ?Map[Value] !Error
    // High-performance fast path: runs a statement with positional `args` and returns its first row, or null.
    + fn one_raw(statement: String, args: ?Array[Value] (null)) ?Map[Value] !Error
    // High-performance fast path: scans the first row of a positional statement directly into `T`.
    + fn one_raw_to[T](statement: String, args: ?Array[Value] (null), bool_columns: ?Array[String] (null)) ?T !Error
    // Runs a statement and scans its first row into `T`, or null when it answered with none.
    + fn one_to[T](statement: String, values: ?Map[Value] (null), bool_columns: ?Array[String] (null)) ?T !Error
    // Returns whether the connection still answers.
    + fn ping() bool
    // Reads the `:name` / `@name` placeholders of a statement once, to run it many times with other values. A list cannot be bound to a prepared statement.
    + fn prepare(statement: String) Statement !Error
    // Like `prepare`, caching the resulting `Statement` on this connection up to `statement_cache_size` entries.
    + fn prepare_cached(statement: String) Statement !Error
    // Runs a statement and returns its rows, to be read one at a time with `Rows.next`.
    + fn query(statement: String, values: ?Map[Value] (null)) Rows !Error
    // High-performance fast path: runs a statement with positional `args` and returns its `Rows`.
    + fn query_raw(statement: String, args: ?Array[Value] (null)) Rows !Error
    // Rolls the open transaction back.
    + fn rollback() void !Error
    // Runs a statement and scans the first column of the first row directly into scalar `T`.
    + fn scalar[T](statement: String, values: ?Map[Value] (null), bool_columns: ?Array[String] (null)) T !Error
    // High-performance fast path: runs a positional statement and scans the first column into `T`.
    + fn scalar_raw[T](statement: String, args: ?Array[Value] (null), bool_columns: ?Array[String] (null)) T !Error
    // Starts a `SELECT` on this database.
    + fn select(columns: String ("*")) Query
    // Runs `work` inside a transaction: it commits when the work returns, and rolls back when it throws.
    + fn transaction(work: local fn(Db)(!Error), immediate: bool (false)) void !Error
    // Starts an `UPDATE` on this database.
    + fn update(table: String) Query
    // Runs a statement that answers with one value, and returns it. NULL when there is no row.
    + fn value(statement: String, values: ?Map[Value] (null)) Value !Error
    // High-performance fast path: runs a statement with positional `args` and returns the first value of its first row, or NULL.
    + fn value_raw(statement: String, args: ?Array[Value] (null)) Value !Error
    // Runs `work` inside a transaction with optional `TxOptions` (isolation level, read-only, retries on deadlock/serialization failure). Nested calls on the same `Db` automatically use savepoints.
    + fn with_tx(work: local fn(Tx)(!Error), options: ?TxOptions (null)) void !Error
    // Like `with_tx`, returning the value produced by `work`.
    + fn with_tx_result[T](work: local fn(Tx)(T !Error), options: ?TxOptions (null)) T !Error
}
```

```js
// What a driver has to provide. The driver packages implement this; a program uses `Db`.
+ interface Driver {
    // Opens a transaction; `immediate` takes the write lock at once where that exists.
    + fn begin(immediate: bool) void !Error
    // Closes the connection.
    + fn close() void
    + fn commit() void !Error
    // Which database this is.
    + get dialect: Dialect
    // Runs a statement that reads no rows and returns how many rows it changed.
    + fn exec(sql: String, args: Array[Value]) uint !Error
    // The id the last insert wrote, where the database has one.
    + fn last_insert_id() int
    // Returns whether the connection still answers.
    + fn ping() bool
    // Runs a statement and returns its rows.
    + fn query(sql: String, args: Array[Value]) Rows !Error
    + fn rollback() void !Error
}
```

```js
// Thrown by every operation of this package, and by the drivers behind it.
+ union Error {
    connect(String, String, String)
    syntax(String, String, String)
    constraint(String, String, String)
    busy(String, String, String)
    readonly(String, String, String)
    timeout(String, String, String)
    closed(String, String, String)
    error(String, String, String)

    + get driver_code: String
    + get message: String
    + get sql: String
    + fn to_string() String
}
```

```js
// One migration: a name and the statements it runs (up, and optionally down).
+ class Migration {
    // Optional down (rollback) statements, separated by `;`.
    + down_sql: String
    // The name, which is also the order they run in. A timestamp in front keeps them in order, as in `0001-users.sql` or `20260918-add-index.sql`.
    + name: String
    // The up statements, separated by `;`.
    + sql: String
    // Whether to wrap this migration in a transaction (true by default). Set to false for statements that cannot run inside a transaction, such as Postgres `CREATE INDEX CONCURRENTLY` or `ALTER TYPE ... ADD VALUE`.
    + transactional: bool
}
```

```js
// Status of one migration reported by `Migrator.status()`.
+ class MigrationStatus {
    + applied: bool
    + applied_at: String
    + checksum: String
    + checksum_match: bool
    + has_down: bool
    + name: String
}
```

```js
// Runs the migrations a database still needs, and remembers which it has run.
+ class Migrator {
    // The database to migrate.
    + db: Db
    // Optional lock hook called before running migrations (e.g. advisory lock).
    + lock: ?fn(Db)(!Error)
    // The migrations, in the order they were added; they run sorted by name.
    ~ migrations: Array[Migration]
    // The table the names of the migrations that ran are kept in.
    + table: String
    // Optional unlock hook called after migrations finish or fail.
    + unlock: ?fn(Db)(!Error)
    // When true, `migrate` / `migrate_up` / `migrate_to` verify stored SHA-256 checksums of already-applied migrations before running new ones.
    + verify_checksums: bool

    // Adds one migration. Set `transactional` to false to run outside a transaction.
    + fn add(name: String, sql: String, transactional: bool (true), down_sql: String ("")) Migrator
    // Loads all `.sql` files from directory `path` and adds them via `add_many`.
    + fn add_dir(path: String) Migrator !Error
    // Adds every file of a map of name to contents, sorted by name.
    + fn add_many(files: Map[String]) Migrator
    // Adds one migration that runs outside a transaction (e.g. Postgres `CREATE INDEX CONCURRENTLY` or SQLite `PRAGMA foreign_keys = OFF`).
    + fn add_no_transaction(name: String, sql: String, down_sql: String ("")) Migrator
    // Adds one reversible migration with explicit `up_sql` and `down_sql`.
    + fn add_reversible(name: String, up_sql: String, down_sql: String, transactional: bool (true)) Migrator
    // Returns the names that have run, oldest first.
    + fn applied() Array[String] !Error
    // Runs every migration that has not run yet, and returns their names.
    + fn migrate() Array[String] !Error
    // Rolls back the last `steps` applied migrations in reverse order (`0` rolls back all). Returns the names of the rolled-back migrations in the order they were rolled back.
    + fn migrate_down(steps: uint (1)) Array[String] !Error
    // Migrates up or down to reach `target` migration name. Pass `""` to roll back all applied migrations. Returns the names of migrations applied or rolled back.
    + fn migrate_to(target: String) Array[String] !Error
    // Runs pending migrations, stopping after `steps` migrations (`0` runs all pending).
    + fn migrate_up(steps: uint (0)) Array[String] !Error
    // Creates a migrator for a database.
    + static fn new(db: Db, table: String ("schema_migrations")) Migrator
    // Returns the migrations that have not run yet, in the order they would run.
    + fn pending() Array[String] !Error
    // Alias for `migrate_down(steps)`.
    + fn rollback(steps: uint (1)) Array[String] !Error
    // Returns detailed status for every registered (and applied) migration, ordered by name.
    + fn status() Array[MigrationStatus] !Error
    // Configures a dialect-aware database advisory lock (`pg_advisory_lock` on Postgres, `GET_LOCK` on MySQL, no-op on SQLite).
    + fn use_advisory_lock(lock_id: int (7391847261)) Migrator
    // Verifies that every applied migration whose checksum was recorded still matches its registered SQL text. Throws `.error` on mismatch.
    + fn verify() void !Error
    // Configures custom lock/unlock hooks acquired around `migrate`, `migrate_up`, `migrate_down`, `rollback`, and `migrate_to`.
    + fn with_lock(lock: fn(Db)(!Error), unlock: fn(Db)(!Error)) Migrator
}
```

```js
// A set of connections that are opened once and handed out as they are needed.
+ class Pool {
    // Whether `get` checks an idle connection before handing it out, which costs a round trip and catches a connection the database dropped in the meantime.
    + check_on_get: bool
    // Whether `close()` has been called on this pool.
    ~ closed: bool
    // How many connections are handed out at this moment.
    ~ in_use: uint
    // The greatest number of connections that may exist at one time, idle and handed out together. 0 is no limit.
    + max_connections: uint
    // How many idle connections are kept. Connections given back beyond this are closed.
    + max_idle: uint
    // Maximum time a connection may sit idle before `get` closes it and opens a fresh one, in milliseconds. 0 disables idle eviction.
    + max_idle_ms: uint
    // Maximum total age of a connection from creation before it is closed and replaced, in milliseconds. 0 disables lifetime eviction.
    + max_lifetime_ms: uint
    // Opens a new connection. The pool calls it whenever it needs one.
    + open: fn()(Db !Error)
    // How many connections the pool has: idle plus handed out.
    ~ size: uint
    // How long `get` waits for a connection to come back when the pool is at its limit, in milliseconds. It throws `timeout` after that; 0 waits forever.
    + wait_timeout_ms: uint

    // Gracefully shuts down the pool: marks it closed, closes all idle connections, and wakes any waiting `get()` calls with `.closed`. Checked-out connections are closed when returned.
    + fn close() void
    // Closes every idle connection. Connections that are handed out are left alone.
    + fn close_idle() void
    // Discards a broken or errored connection instead of returning it to the idle list, closing it and freeing its pool slot for waiting callers.
    + fn discard(db: Db) void
    // Proactively closes idle connections past `max_idle_ms` or `max_lifetime_ms`. Returns how many connections were closed.
    + fn evict_expired() uint
    // Takes a connection out of the pool, opening one when none is idle.
    + fn get() Db !Error
    // How many idle connections are currently waiting in the pool.
    + get idle_count: uint
    // Creates a pool. No connection is opened until the first `get`.
    + static fn new(open: fn()(Db !Error), max_connections: uint (8), max_idle: uint (4)) Pool
    // Gives a connection back. One beyond `max_idle`, past `max_lifetime_ms`, or returned to a closed pool is closed instead of kept. Calling `put` twice for the same checkout is ignored.
    + fn put(db: Db) void
    // Returns a snapshot of the pool's current state and cumulative counters.
    + fn stats() PoolStats
    // Eagerly opens up to `count` idle connections (capped by `max_idle` and `max_connections`).
    + fn warm(count: uint) void !Error
    // Borrows a connection for `work` and returns it automatically when `work` finishes. If `work` throws `.closed` or `.connect`, the broken connection is discarded instead of returned to the idle list.
    + fn with(work: local fn(Db)(!Error)) void !Error
    // Alias of `with`: borrows a connection for `work` and automatically returns or discards it.
    + fn with_conn(work: local fn(Db)(!Error)) void !Error
    // Like `with`, returning the value produced by `work`.
    + fn with_result[T](work: local fn(Db)(T !Error)) T !Error
    // Borrows a connection and runs `work` inside a transaction with optional `TxOptions` (isolation level, read-only, retries). Discards broken connections on `.closed`/`.connect`.
    + fn with_tx(work: local fn(Tx)(!Error), options: ?TxOptions (null)) void !Error
    // Like `with_tx`, returning the value produced by `work`.
    + fn with_tx_result[T](work: local fn(Tx)(T !Error), options: ?TxOptions (null)) T !Error
}
```

```js
// Snapshot of a `Pool`'s live state and cumulative counters.
+ struct PoolStats {
    + discarded: uint
    + idle: uint
    + in_use: uint
    + max_connections: uint
    + max_idle_closed: uint
    + max_idle_time_closed: uint
    + max_lifetime_closed: uint
    + open: uint
    + ping_failed_closed: uint
    + timeouts: uint
    + wait_count: uint
    + wait_duration_us: uint
    + waiters: uint
}
```

```js
// A statement built from its parts, with the values kept apart from the text.
+ class Query {
    // Appends additional columns to the `SELECT` projection list.
    + fn add_select(columns: String) Query
    // Runs the statement and returns every row.
    + fn all() Array[Map[Value]] !Error
    // Runs the statement and streams every row directly into `T`, reusing one row map.
    + fn all_to[T](bool_columns: ?Array[String] (null)) Array[T] !Error
    // Returns the values of the statement, in the order its placeholders take them.
    + fn args(dialect: Dialect (Dialect.sqlite)) Array[Value]
    // Buffer-reusing builder: appends the SQL for `dialect` into `out` and appends its bound values into `args`. Clear `out` and `args` before reusing across calls.
    + fn build_into(out: ByteBuffer, args: Array[Value], dialect: Dialect (Dialect.sqlite)) void
    // Writes the SQL for `dialect` into any `io.Writer`, fast-pathing `ByteBuffer`, and appends bound values into `args`. Returns the bytes written.
    + fn build_into_writer(out: Writer, args: Array[Value], dialect: Dialect (Dialect.sqlite)) uint !io:IoError
    // Runs the query a page at a time, handing each page to `handler`.
    + fn chunk(size: uint, handler: local fn(Array[Map[Value]])(bool !Error)) uint !Error
    // Runs the query a page at a time, walking forward by the last value of `column`.
    + fn chunk_by_id(column: String, size: uint, handler: local fn(Array[Map[Value]])(bool !Error)) uint !Error
    // Returns an independent deep copy of this query, so a base filtered query can be reused across multiple variants without mutating the original.
    + fn clone() Query
    // Runs the same query as a count, without its order, limit and offset.
    + fn count(expression: String ("*")) uint !Error
    // Adds `CROSS JOIN <table>`.
    + fn cross_join(table: String) Query
    // Starts a `DELETE FROM`.
    + static fn delete_from(table: String) Query
    // Emits `SELECT DISTINCT` when enabled (default true).
    + fn distinct(enabled: bool (true)) Query
    // Emits `SELECT DISTINCT ON (<columns>)` (Postgres).
    + fn distinct_on(columns: String) Query
    // Streams rows one at a time, reusing one row map, stopping early when `handler` returns false.
    + fn each_row(handler: local fn(Map[Value])(bool !Error)) uint !Error
    // Streams rows one at a time directly into `T`, stopping early when `handler` returns false.
    + fn each_to[T](handler: local fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
    // Combines this `SELECT` with `other` using `EXCEPT`.
    + fn except(other: Query) Query
    // Returns whether at least one row matches this query, using a fast `SELECT 1 ... LIMIT 1`.
    + fn exists() bool !Error
    // Appends `FOR SHARE` row locking to a `SELECT` (Postgres and MySQL 8+).
    + fn for_share() Query
    // Appends `FOR UPDATE` row locking to a `SELECT` (Postgres and MySQL).
    + fn for_update() Query
    // The table to read from.
    + fn from(table: String) Query
    // Reads from a derived table subquery: `FROM (<subquery>) AS <alias>`.
    + fn from_subquery(subquery: Query, alias: String) Query
    // Adds `FULL OUTER JOIN <table> ON <condition>`.
    + fn full_join(table: String, condition: String, values: ?Map[Value] (null)) Query
    // Adds a `GROUP BY`; a second call adds its columns after the first.
    + fn group_by(columns: String) Query
    // Adds a `HAVING` condition with `AND`, as `where` does: `having("count(*)", ">", 5)`.
    + fn having(column: String, operator_or_value: ?Value, value: ?Value (not_given())) Query
    // Adds a group of `HAVING` conditions with `AND`, written in brackets.
    + fn having_group(build: local fn(Conditions)()) Query
    // Adds a `HAVING` condition written in SQL, with `AND`; values go in by name.
    + fn having_raw(condition: String, values: ?Map[Value] (null)) Query
    // Adds `INNER JOIN <table> ON <condition>`.
    + fn inner_join(table: String, condition: String, values: ?Map[Value] (null)) Query
    // Starts an `INSERT INTO`.
    + static fn insert_into(table: String) Query
    // Builds `INSERT INTO <table> (<columns>) <subquery>`.
    + fn insert_select(columns: Array[String], subquery: Query) Query
    // Combines this `SELECT` with `other` using `INTERSECT`.
    + fn intersect(other: Query) Query
    // Adds a join, written as it is: `join("LEFT JOIN posts ON posts.user_id = users.id")`. Values go in by name, as in `Db.exec`.
    + fn join(clause: String, values: ?Map[Value] (null)) Query
    // Adds `JOIN <table> ON <condition>`.
    + fn join_on(table: String, condition: String, values: ?Map[Value] (null)) Query
    // Adds `LEFT JOIN <table> ON <condition>`, which keeps the rows that match nothing.
    + fn left_join(table: String, condition: String, values: ?Map[Value] (null)) Query
    // Adds a `LIMIT`; `limit(0)` returns no rows.
    + fn limit(count: uint) Query
    // Appends `NOWAIT` to the row lock clause (defaults to `FOR UPDATE NOWAIT` if `for_update` / `for_share` was not called yet).
    + fn nowait() Query
    // Adds an `OFFSET`.
    + fn offset(count: uint) Query
    // Binds the query to a database, so that it can run itself.
    + fn on(db: Db) Query
    // On a row that clashes with one that is already there, keeps the row that is there.
    + fn on_conflict_nothing(columns: ?Array[String] (null), use_ignore: bool (false)) Query
    // On a row that clashes with one that is already there, writes the new values over it.
    + fn on_conflict_update(columns: Array[String], update_columns: ?Array[String] (null)) Query
    // Adds a `WHERE` filter to `ON CONFLICT ... DO UPDATE SET ... WHERE <condition>` (Postgres and SQLite). Values go in by name.
    + fn on_conflict_where(condition: String, values: ?Map[Value] (null)) Query
    // Runs the statement and returns its first row, or null.
    + fn one() ?Map[Value] !Error
    // Runs the statement and scans its first row directly into `T`, or null.
    + fn one_to[T](bool_columns: ?Array[String] (null)) ?T !Error
    // The same, joined with `OR`.
    + fn or_having(column: String, operator_or_value: ?Value, value: ?Value (not_given())) Query
    // Adds a group of `HAVING` conditions with `OR`, written in brackets.
    + fn or_having_group(build: local fn(Conditions)()) Query
    // The same, joined with `OR`.
    + fn or_having_raw(condition: String, values: ?Map[Value] (null)) Query
    // The same, joined with `OR`.
    + fn or_where(column: String, operator_or_value: ?Value, value: ?Value (not_given())) Query
    // Adds `column BETWEEN low AND high` with `OR`.
    + fn or_where_between(column: String, low: Value, high: Value) Query
    // Adds `EXISTS (<subquery>)` with `OR`.
    + fn or_where_exists(subquery: Query) Query
    // Adds a group of conditions with `OR`, written in brackets.
    + fn or_where_group(build: local fn(Conditions)()) Query
    // Adds `column IN (...)` joined with `OR`.
    + fn or_where_in(column: String, values: Array[Value]) Query
    // Adds `column IN (<subquery>)` with `OR`.
    + fn or_where_in_subquery(column: String, subquery: Query) Query
    // Adds `column NOT BETWEEN low AND high` with `OR`.
    + fn or_where_not_between(column: String, low: Value, high: Value) Query
    // Adds `NOT EXISTS (<subquery>)` with `OR`.
    + fn or_where_not_exists(subquery: Query) Query
    // Adds `column NOT IN (...)` joined with `OR`.
    + fn or_where_not_in(column: String, values: Array[Value]) Query
    // Adds `column NOT IN (<subquery>)` with `OR`.
    + fn or_where_not_in_subquery(column: String, subquery: Query) Query
    // Adds `column IS NOT NULL` joined with `OR`.
    + fn or_where_not_null(column: String) Query
    // Adds `column IS NULL` joined with `OR`.
    + fn or_where_null(column: String) Query
    // The same, joined with `OR`.
    + fn or_where_raw(condition: String, values: ?Map[Value] (null)) Query
    // Adds an `ORDER BY`, written as it is: `order_by("name ASC, id DESC")`. A second call orders by its columns after the first.
    + fn order_by(columns: String) Query
    // Takes one page of rows: page 1 is the first `per_page` rows, page 2 the next, and so on.
    + fn page(number: uint, per_page: uint) Query
    // Runs the statement and returns its rows, to be read one at a time with `Rows.next`.
    + fn query() Rows !Error
    // Adds a `RETURNING`, which SQLite and Postgres have and MySQL does not.
    + fn returning(columns: String) Query
    // Adds `RIGHT JOIN <table> ON <condition>`.
    + fn right_join(table: String, condition: String, values: ?Map[Value] (null)) Query
    // Runs the statement and returns how many rows it changed.
    + fn run() uint !Error
    // Runs the statement and scans the first column of the first row directly into scalar `T`.
    + fn scalar[T](bool_columns: ?Array[String] (null)) T !Error
    // Starts a `SELECT`.
    + static fn select(columns: String ("*")) Query
    // Sets a column of an `UPDATE`.
    + fn set(column: String, value: Value) Query
    // Sets a column of an `UPDATE` to an expression, with values by name.
    + fn set_expression(column: String, expression: String, values: ?Map[Value] (null)) Query
    // Sets several columns of an `UPDATE`.
    + fn set_many(values: Map[Value]) Query
    // Appends `SKIP LOCKED` to the row lock clause (defaults to `FOR UPDATE SKIP LOCKED` if `for_update` / `for_share` was not called yet).
    + fn skip_locked() Query
    // Writes the statement for `dialect`.
    + fn to_sql(dialect: Dialect (Dialect.sqlite)) String
    // Builds both the SQL statement and its bound arguments in a single pass for `dialect`.
    + fn to_sql_args(dialect: Dialect (Dialect.sqlite)) (String, Array[Value])
    // Combines this `SELECT` with `other` using `UNION`.
    + fn union(other: Query) Query
    // Combines this `SELECT` with `other` using `UNION ALL`.
    + fn union_all(other: Query) Query
    // Starts an `UPDATE`.
    + static fn update(table: String) Query
    // Runs the statement and returns the first value of its first row.
    + fn value() Value !Error
    // Adds a row to an `INSERT`. Every row must have the same columns.
    + fn values(row: Map[Value]) Query
    // Adds multiple rows to a bulk `INSERT`. Every row must have the same columns.
    + fn values_many(rows: Array[Map[Value]]) Query
    // High-performance bulk `INSERT`: specifies column names once and appends positional rows without allocating a `Map[Value]` per row.
    + fn values_rows(columns: Array[String], rows: Array[Array[Value]]) Query
    // Adds `column = value` with `AND`, or `column <operator> value` with three arguments; see `Conditions.where` for the operators, null and lists.
    + fn where(column: String, operator_or_value: ?Value, value: ?Value (not_given())) Query
    // Adds `column BETWEEN low AND high` with `AND`.
    + fn where_between(column: String, low: Value, high: Value) Query
    // Adds `EXISTS (<subquery>)` with `AND`.
    + fn where_exists(subquery: Query) Query
    // Adds a group of conditions with `AND`, written in brackets, for a query that mixes `AND` and `OR`.
    + fn where_group(build: local fn(Conditions)()) Query
    // Adds `column IN (...)` with one placeholder per value. An empty list matches nothing.
    + fn where_in(column: String, values: Array[Value]) Query
    // Adds `column IN (<subquery>)` with `AND`.
    + fn where_in_subquery(column: String, subquery: Query) Query
    // Adds `column NOT BETWEEN low AND high` with `AND`.
    + fn where_not_between(column: String, low: Value, high: Value) Query
    // Adds `NOT EXISTS (<subquery>)` with `AND`.
    + fn where_not_exists(subquery: Query) Query
    // Adds `column NOT IN (...)`. An empty list matches everything.
    + fn where_not_in(column: String, values: Array[Value]) Query
    // Adds `column NOT IN (<subquery>)` with `AND`.
    + fn where_not_in_subquery(column: String, subquery: Query) Query
    // Adds `column IS NOT NULL`.
    + fn where_not_null(column: String) Query
    // Adds `column IS NULL`.
    + fn where_null(column: String) Query
    // Adds a condition written in SQL, with `AND`; values go in by name.
    + fn where_raw(condition: String, values: ?Map[Value] (null)) Query
    // Adds a Common Table Expression (`WITH name AS (<subquery>)`).
    + fn with(name: String, subquery: Query) Query
    // Adds a raw Common Table Expression (`WITH name AS (<sql>)`), with optional named values.
    + fn with_raw(name: String, sql: String, values: ?Map[Value] (null)) Query
    // Adds a recursive Common Table Expression (`WITH RECURSIVE name AS (<subquery>)`).
    + fn with_recursive(name: String, subquery: Query) Query
    // Adds a raw recursive Common Table Expression (`WITH RECURSIVE name AS (<sql>)`).
    + fn with_recursive_raw(name: String, sql: String, values: ?Map[Value] (null)) Query
}
```

```js
// Reusable scanner for type `T` that caches column-to-field mappings, boolean column flags, and scratch row/value buffers across rows and queries.
+ class RowScanner[T] {
    // Binds `columns` to field indices once; subsequent `scan_values` calls read fields in O(1) by array index without hashing column names.
    + fn bind(columns: Array[String]) void
    // High-performance zero-array columnar streaming scan.
    + fn each_columnar_row(rows: ColumnarRows, handler: local fn(T)(bool !Error)) uint !Error
    // Zero-array streaming scan: decodes each row into `T` and passes it to `handler`, stopping early when `handler` returns false. Closes `rows` and returns how many rows were seen.
    + fn each_row(rows: Rows, handler: local fn(T)(bool !Error)) uint !Error
    // Creates a reusable scanner for `T`.
    + static fn new(bool_columns: ?Array[String] (null)) RowScanner[T]
    // Clears cached column-to-field index bindings and scratch buffers.
    + fn reset() void
    // Scans every remaining row of `rows` into an `Array[T]` and closes `rows`.
    + fn scan_all(rows: Rows) Array[T] !Error
    // High-performance columnar scan: maps `rows.column_names()` to field indices once and scans every row by O(1) index without `Map[Value]` allocation or hashing.
    + fn scan_columnar_all(rows: ColumnarRows) Array[T] !Error
    // High-performance columnar scan of the first row into `T`. Throws when no row exists.
    + fn scan_columnar_one(rows: ColumnarRows) T !Error
    // High-performance columnar scan of the first row into `T`, or null when empty.
    + fn scan_columnar_optional(rows: ColumnarRows) ?T !Error
    // Scans the first row of `rows` into `T` and closes `rows`. Throws `.error` when no row exists.
    + fn scan_one(rows: Rows) T !Error
    // Scans the first row of `rows` into `T` and closes `rows`. Returns null when there is no row.
    + fn scan_optional(rows: Rows) ?T !Error
    // Scans one already-materialized `Map[Value]` row into `T`.
    + fn scan_row(row: Map[Value]) T !Error
    // Scans one positional value slice matching the column order last passed to `bind`.
    + fn scan_values(values: Array[Value]) T !Error
}
```

```js
// The rows of one query, read one at a time.
+ interface Rows {
    // Releases what the query still holds. Reading to the end does this as well.
    + fn close() void
    // Reads the next row into `row` and returns whether there was one. The map is cleared first, so one map can serve a whole result.
    + fn next(row: Map[Value]) bool !Error
}
```

```js
// A statement whose placeholders were read once, made by `Db.prepare`, to run many times with other values.
+ class Statement {
    // The database the statement runs on.
    + db: Db
    // The statement as it was given, with its named placeholders.
    ~+ sql: String

    // Runs the statement and returns every row it answered with.
    + fn all(values: ?Map[Value] (null)) Array[Map[Value]] !Error
    // High-performance fast path: runs the statement with positional `args` and returns every row.
    + fn all_args(args: ?Array[Value] (null)) Array[Map[Value]] !Error
    // High-performance fast path: runs the statement with positional `args` and scans all rows into `T`.
    + fn all_args_to[T](args: ?Array[Value] (null), bool_columns: ?Array[String] (null)) Array[T] !Error
    // Runs the statement and streams every row directly into `T`.
    + fn all_to[T](values: ?Map[Value] (null), bool_columns: ?Array[String] (null)) Array[T] !Error
    // High-performance fast path: streams rows with positional `args` into `T`.
    + fn each_args_to[T](args: ?Array[Value], handler: local fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
    // Streams rows one at a time, reusing one row map, stopping early when `handler` returns false.
    + fn each_row(values: ?Map[Value], handler: local fn(Map[Value])(bool !Error)) uint !Error
    // High-performance fast path: streams rows of the statement with positional `args`.
    + fn each_row_args(args: ?Array[Value], handler: local fn(Map[Value])(bool !Error)) uint !Error
    // Streams rows one at a time directly into `T`, stopping early when `handler` returns false.
    + fn each_to[T](values: ?Map[Value], handler: local fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
    // Runs the statement and returns how many rows it changed.
    + fn exec(values: ?Map[Value] (null)) uint !Error
    // High-performance fast path: runs the statement with positional `args` in placeholder order, avoiding `Map[Value]` allocation and name lookups.
    + fn exec_args(args: ?Array[Value] (null)) uint !Error
    // Executes the statement once per parameter map in `rows`, reusing a single argument buffer across iterations. Returns the total number of affected rows.
    + fn exec_many(rows: Array[Map[Value]]) uint !Error
    // High-performance batch helper: executes the statement once per positional argument array in `rows`. Returns the total number of affected rows.
    + fn exec_many_args(rows: Array[Array[Value]]) uint !Error
    // Runs the statement and returns its first row, or null when it answered with none.
    + fn one(values: ?Map[Value] (null)) ?Map[Value] !Error
    // High-performance fast path: runs the statement with positional `args` and returns its first row, or null.
    + fn one_args(args: ?Array[Value] (null)) ?Map[Value] !Error
    // High-performance fast path: runs the statement with positional `args` and scans the first row into `T`.
    + fn one_args_to[T](args: ?Array[Value] (null), bool_columns: ?Array[String] (null)) ?T !Error
    // Runs the statement and scans its first row into `T`, or null when there is none.
    + fn one_to[T](values: ?Map[Value] (null), bool_columns: ?Array[String] (null)) ?T !Error
    // How many positional placeholders the prepared statement expects.
    + get param_count: uint
    // Runs the statement and returns its rows, to be read one at a time with `Rows.next`.
    + fn query(values: ?Map[Value] (null)) Rows !Error
    // High-performance fast path: runs the statement with positional `args` and returns `Rows`.
    + fn query_args(args: ?Array[Value] (null)) Rows !Error
    // Runs the statement and scans the first column of the first row directly into scalar `T`.
    + fn scalar[T](values: ?Map[Value] (null), bool_columns: ?Array[String] (null)) T !Error
    // High-performance fast path: scans the first column of the first row into scalar `T`.
    + fn scalar_args[T](args: ?Array[Value] (null), bool_columns: ?Array[String] (null)) T !Error
    // Runs the statement and returns the first value of its first row, NULL when there is none.
    + fn value(values: ?Map[Value] (null)) Value !Error
    // High-performance fast path: runs the statement with positional `args` and returns the first value of its first row, or NULL.
    + fn value_args(args: ?Array[Value] (null)) Value !Error
}
```

```js
// A transaction that is not held by a closure.
+ class Tx {
    // The database this transaction runs on. Statements may go through it as well.
    + db: Db
    // Whether the transaction is still open: neither committed nor rolled back.
    ~ open: bool

    // Runs a statement and returns every row.
    + fn all(statement: String, values: ?Map[Value] (null)) Array[Map[Value]] !Error
    // High-performance fast path: runs a statement with positional `args` and returns every row.
    + fn all_raw(statement: String, args: ?Array[Value] (null)) Array[Map[Value]] !Error
    // High-performance fast path: streams every row of a positional statement directly into `T`.
    + fn all_raw_to[T](statement: String, args: ?Array[Value] (null), bool_columns: ?Array[String] (null)) Array[T] !Error
    // Runs a statement and streams every row directly into `T`.
    + fn all_to[T](statement: String, values: ?Map[Value] (null), bool_columns: ?Array[String] (null)) Array[T] !Error
    // Rolls the work back unless it was committed. Made for `defer`, so it throws nothing.
    + fn close() void
    // Commits the work (or releases the savepoint for a nested transaction). The transaction is closed afterwards.
    + fn commit() void !Error
    // Starts a `DELETE FROM` on this transaction.
    + fn delete_from(table: String) Query
    // Which database is on the other end.
    + get dialect: Dialect
    // High-performance fast path: streams rows of a positional statement into `T`.
    + fn each_raw_to[T](statement: String, args: ?Array[Value], handler: local fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
    // Streams rows one at a time, reusing one row map, stopping early when `handler` returns false.
    + fn each_row(statement: String, values: ?Map[Value], handler: local fn(Map[Value])(bool !Error)) uint !Error
    // High-performance fast path: streams rows of a positional statement one at a time.
    + fn each_row_raw(statement: String, args: ?Array[Value], handler: local fn(Map[Value])(bool !Error)) uint !Error
    // Streams rows one at a time directly into `T`.
    + fn each_to[T](statement: String, values: ?Map[Value], handler: local fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
    // Runs a statement that reads no rows, and returns how many rows it changed.
    + fn exec(statement: String, values: ?Map[Value] (null)) uint !Error
    // High-performance fast path: runs a statement with positional `args`.
    + fn exec_raw(statement: String, args: ?Array[Value] (null)) uint !Error
    // Starts an `INSERT INTO` on this transaction.
    + fn insert_into(table: String) Query
    // The id the last insert wrote, where the database has one.
    + fn last_insert_id() int
    // Runs a statement and returns its first row, or null.
    + fn one(statement: String, values: ?Map[Value] (null)) ?Map[Value] !Error
    // High-performance fast path: runs a statement with positional `args` and returns its first row.
    + fn one_raw(statement: String, args: ?Array[Value] (null)) ?Map[Value] !Error
    // High-performance fast path: scans the first row of a positional statement directly into `T`.
    + fn one_raw_to[T](statement: String, args: ?Array[Value] (null), bool_columns: ?Array[String] (null)) ?T !Error
    // Runs a statement and scans its first row into `T`, or null.
    + fn one_to[T](statement: String, values: ?Map[Value] (null), bool_columns: ?Array[String] (null)) ?T !Error
    // Reads the placeholders of a statement once, to run it many times; see `Db.prepare`.
    + fn prepare(statement: String) Statement !Error
    // Like `prepare`, caching the resulting `Statement` on the connection; see `Db.prepare_cached`.
    + fn prepare_cached(statement: String) Statement !Error
    // Runs a statement and returns its rows, to be read one at a time.
    + fn query(statement: String, values: ?Map[Value] (null)) Rows !Error
    // High-performance fast path: runs a statement with positional `args` and returns `Rows`.
    + fn query_raw(statement: String, args: ?Array[Value] (null)) Rows !Error
    // Releases a named savepoint, keeping its changes as part of the enclosing transaction.
    + fn release(name: String) void !Error
    // Rolls the work back (or rolls back to the savepoint for a nested transaction). The transaction is closed afterwards.
    + fn rollback() void !Error
    // Rolls back all changes made since the named savepoint without closing the transaction.
    + fn rollback_to(name: String) void !Error
    // Creates a named savepoint inside this transaction (supported by SQLite, Postgres, and MySQL).
    + fn savepoint(name: String) void !Error
    // Runs a statement and scans the first column of the first row directly into scalar `T`.
    + fn scalar[T](statement: String, values: ?Map[Value] (null), bool_columns: ?Array[String] (null)) T !Error
    // High-performance fast path: scans the first column of a positional statement into scalar `T`.
    + fn scalar_raw[T](statement: String, args: ?Array[Value] (null), bool_columns: ?Array[String] (null)) T !Error
    // Starts a `SELECT` on this transaction.
    + fn select(columns: String ("*")) Query
    // Runs `work` inside a nested savepoint: releases it on return, or rolls back to it on error.
    + fn transaction(work: local fn(Tx)(!Error)) void !Error
    // Starts an `UPDATE` on this transaction.
    + fn update(table: String) Query
    // Runs a statement that answers with one value, and returns it.
    + fn value(statement: String, values: ?Map[Value] (null)) Value !Error
    // High-performance fast path: runs a statement with positional `args` and returns its first value.
    + fn value_raw(statement: String, args: ?Array[Value] (null)) Value !Error
}
```

```js
// Options for opening or running a transaction via `Db.with_tx`, `Db.begin_transaction_with`, or `Pool.with_tx`.
+ struct TxOptions {
    // SQLite `BEGIN IMMEDIATE` (ignored when `read_only` is true).
    + immediate: bool
    // Isolation level (default leaves the database's configured level unchanged).
    + isolation: IsolationLevel
    // How many times `with_tx` retries on serialization failure, deadlock, or busy lock errors. 0 disables retries.
    + max_retries: uint
    // Opens a read-only transaction (Postgres/MySQL emit `SET TRANSACTION READ ONLY`; SQLite opens a deferred transaction).
    + read_only: bool
    // Initial retry backoff in milliseconds (doubles on each retry, capped at 1000ms).
    + retry_delay_ms: uint
}
```

```js
// One value: a cell of a row, or an argument of a statement.
+ struct Value {
    + bool_value: bool
    + float_value: float
    + int_value: int
    // The items of a list.
    + items: ?Array[Value]
    // The bytes of a text or blob value.
    + text: String
    // Which of the kinds this value is.
    + type: TYPE

    // Returns whether two values have the same type and content.
    + fn equals(other: Value) bool
    // Returns whether the value is a blob.
    + fn is_blob() bool
    // Returns whether the value is a real boolean, which only Postgres reports.
    + fn is_bool() bool
    // Returns whether the value is a floating point number.
    + fn is_float() bool
    // Returns whether the value is an integer.
    + fn is_int() bool
    // Returns whether the value is a list.
    + fn is_list() bool
    // Returns whether the value is NULL.
    + fn is_null() bool
    // Returns whether the value is text.
    + fn is_text() bool
    // Returns a NULL value.
    + static fn null() Value
    // Returns a text value.
    + static fn of(text: String ("")) Value
    // Returns a blob value; the bytes are stored as they are.
    + static fn of_blob(data: String ("")) Value
    // Returns a blob value copied from a byte slice.
    + static fn of_blob_bytes(data: local &[u8]) Value
    // Returns a bool value. A driver whose database has no boolean type sends it as 1 or 0.
    + static fn of_bool(value: bool (false)) Value
    // Returns a floating point value.
    + static fn of_float(number: float (0)) Value
    // Returns an integer value.
    + static fn of_int(number: int (0)) Value
    // Returns a list value for `IN (:ids)` expansion.
    + static fn of_list(items: Array[Value]) Value
    // Returns the value as a bool: any non-zero finite number, and the ASCII texts `1`, `t`, `true`, `yes` and `on` (case-insensitive).
    + fn to_bool() bool
    // Returns the value as a float; text is parsed, NULL is 0.
    + fn to_float() float
    // Returns the value as an integer; text is parsed, finite floats are truncated (non-finite becomes 0, out-of-range saturates), and NULL is 0.
    + fn to_int() int
    // Parses the value as JSON. Returns json null when the text is not valid JSON.
    + fn to_json() Value
    // Returns the value as text; numbers are formatted and NULL becomes "".
    + fn to_string() String
    // Like `to_string`, but null for NULL, which tells an empty value apart from a missing one.
    + fn to_string_or_null() ?String
    // Returns the value as an unsigned integer; negative numbers become 0.
    + fn to_uint() uint
}
```
