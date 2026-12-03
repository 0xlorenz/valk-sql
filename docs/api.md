
# Documentation

Namespaces: [main](#main)

---

# main

## Enums for 'main'

```js
// Which database is on the other end, and so how a statement is written.
+ enum Dialect { sqlite, mysql, postgres }
// What a value holds. Every database this package speaks to has the first six; a `list` is only ever an argument, which a statement expands into one value per item.
+ enum TYPE { null, bool, int, float, text, blob, list }
```

## Functions for 'main'

```js
// Converts any supported value (integers, floats, bools, text, json values, and nullable versions of those) into a `Value`.
+ fn convert(ndata: $T) Value
// Turns the `:name` placeholders of `statement` into the placeholders of `dialect` (`?`, or `$1`, `$2`, ... for Postgres) and returns the values in their order.
+ fn named(statement: String, values: ?Map[Value], dialect: Dialect (Dialect.sqlite)) (String, Array[Value]) !Error
// Buffer-reusing form of `named`: appends the rewritten SQL to `out` and appends its bound values to `args`. Clear `out` and `args` before reusing across calls.
+ fn named_into(statement: String, values: ?Map[Value], out: ByteBuffer, args: Array[Value], dialect: Dialect (Dialect.sqlite)) void !Error
// Quotes a table or column name for `dialect`: `"name"`, or `` `name` `` for MySQL. A quote inside the name is doubled, and a dot splits it, so `public.users` becomes `"public"."users"`. This is how a name that comes from input, or is a reserved word, goes into a statement or the query builder.
+ fn quote_identifier(name: String, dialect: Dialect (Dialect.sqlite)) String
// Reads a row into a class or struct of your own.
+ fn row_to[T](row: Map[Value], bool_columns: ?Array[String] (null)) T !Error
// Returns the row as a JSON object, for an answer that goes straight out as JSON.
+ fn row_to_json_value(row: Map[Value], bool_columns: ?Array[String] (null)) Value
// Reads every row into a class or struct of your own, as `row_to` does for one.
+ fn rows_to[T](rows: Array[Map[Value]], bool_columns: ?Array[String] (null)) Array[T] !Error
// Converts a class or struct's fields into a `Map[Value]` for `insert_into(...).values(...)` or `update(...).set_many(...)`.
+ fn values_of[T](record: T) Map[Value]
```

## Classes for 'main'

```js
// Conditions joined by `AND` and `OR`, with groups where the two are mixed.
+ class Conditions {
    // Returns an independent deep copy of this condition group.
    + fn clone() Conditions
    // Adds a group of conditions with `AND`, written in brackets.
    + fn group(build: fn(Conditions)()) Conditions
    // How many conditions this group holds.
    + get length: uint
    // Adds a group of conditions with `OR`, written in brackets.
    + fn or_group(build: fn(Conditions)()) Conditions
    // The same, joined with `OR`.
    + fn or_where(column: String, operator_or_value: ?Value, value: ?Value (not_given())) Conditions
    // Adds `column BETWEEN low AND high` with `OR`.
    + fn or_where_between(column: String, low: Value, high: Value) Conditions
    // The same with `OR`.
    + fn or_where_in(column: String, values: Array[Value]) Conditions
    // Adds `column NOT BETWEEN low AND high` with `OR`.
    + fn or_where_not_between(column: String, low: Value, high: Value) Conditions
    // Adds `column NOT IN (...)` with `OR`. An empty list matches everything.
    + fn or_where_not_in(column: String, values: Array[Value]) Conditions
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
    // Adds `column IN (...)` with `AND`. An empty list matches nothing.
    + fn where_in(column: String, values: Array[Value]) Conditions
    // Adds `column NOT BETWEEN low AND high` with `AND`.
    + fn where_not_between(column: String, low: Value, high: Value) Conditions
    // Adds `column NOT IN (...)` with `AND`. An empty list matches everything.
    + fn where_not_in(column: String, values: Array[Value]) Conditions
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
    // Closes the connection.
    + fn close() void
    // Commits the open transaction.
    + fn commit() void !Error
    // Starts a `DELETE FROM` on this database.
    + fn delete_from(table: String) Query
    // Which database is on the other end.
    + get dialect: Dialect
    // High-performance fast path: streams rows of a positional statement into `T` one at a time.
    + fn each_raw_to[T](statement: String, args: ?Array[Value], handler: fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
    // Walks the rows of a statement one at a time, without holding them all in memory.
    + fn each_row(statement: String, values: ?Map[Value], handler: fn(Map[Value])(bool !Error)) uint !Error
    // High-performance fast path: streams rows of a positional statement one at a time, reusing one row map.
    + fn each_row_raw(statement: String, args: ?Array[Value], handler: fn(Map[Value])(bool !Error)) uint !Error
    // Streams rows one at a time into `T`, passing each to `handler` and stopping early when it returns false. Returns how many rows were seen.
    + fn each_to[T](statement: String, values: ?Map[Value], handler: fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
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
    // Reads the `:name` placeholders of a statement once, to run it many times with other values. A list cannot be bound to a prepared statement.
    + fn prepare(statement: String) Statement !Error
    // Runs a statement and returns its rows, to be read one at a time with `Rows.next`.
    + fn query(statement: String, values: ?Map[Value] (null)) Rows !Error
    // High-performance fast path: runs a statement with positional `args` and returns its `Rows`.
    + fn query_raw(statement: String, args: ?Array[Value] (null)) Rows !Error
    // Rolls the open transaction back.
    + fn rollback() void !Error
    // Starts a `SELECT` on this database.
    + fn select(columns: String ("*")) Query
    // Runs `work` inside a transaction: it commits when the work returns, and rolls back when it throws.
    + fn transaction(work: fn(Db)(!Error), immediate: bool (false)) void !Error
    // Starts an `UPDATE` on this database.
    + fn update(table: String) Query
    // Runs a statement that answers with one value, and returns it. NULL when there is no row.
    + fn value(statement: String, values: ?Map[Value] (null)) Value !Error
    // High-performance fast path: runs a statement with positional `args` and returns the first value of its first row, or NULL.
    + fn value_raw(statement: String, args: ?Array[Value] (null)) Value !Error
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
// One migration: a name and the statements it runs.
+ class Migration {
    // The name, which is also the order they run in. A timestamp in front keeps them in order, as in `0001-users.sql` or `20260918-add-index.sql`.
    + name: String
    // The statements, separated by `;`.
    + sql: String
    // Whether to wrap this migration in a transaction (true by default). Set to false for statements that cannot run inside a transaction, such as Postgres `CREATE INDEX CONCURRENTLY` or `ALTER TYPE ... ADD VALUE`.
    + transactional: bool
}
```

```js
// Runs the migrations a database still needs, and remembers which it has run.
+ class Migrator {
    // The database to migrate.
    + db: Db
    // The migrations, in the order they were added; they run sorted by name.
    ~ migrations: Array[Migration]
    // The table the names of the migrations that ran are kept in.
    + table: String

    // Adds one migration. Set `transactional` to false to run outside a transaction.
    + fn add(name: String, sql: String, transactional: bool (true)) Migrator
    // Adds every file of a map of name to contents, sorted by name.
    + fn add_many(files: Map[String]) Migrator
    // Adds one migration that runs outside a transaction (e.g. Postgres `CREATE INDEX CONCURRENTLY` or SQLite `PRAGMA foreign_keys = OFF`).
    + fn add_no_transaction(name: String, sql: String) Migrator
    // Returns the names that have run, oldest first.
    + fn applied() Array[String] !Error
    // Runs every migration that has not run yet, and returns their names.
    + fn migrate() Array[String] !Error
    // Creates a migrator for a database.
    + static fn new(db: Db, table: String ("schema_migrations")) Migrator
    // Returns the migrations that have not run yet, in the order they would run.
    + fn pending() Array[String] !Error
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
    // Takes a connection out of the pool, opening one when none is idle.
    + fn get() Db !Error
    // How many idle connections are currently waiting in the pool.
    + get idle_count: uint
    // Creates a pool. No connection is opened until the first `get`.
    + static fn new(open: fn()(Db !Error), max_connections: uint (8), max_idle: uint (4)) Pool
    // Gives a connection back. One beyond `max_idle`, past `max_lifetime_ms`, or returned to a closed pool is closed instead of kept. Calling `put` twice for the same checkout is ignored.
    + fn put(db: Db) void
    // Borrows a connection for `work` and returns it automatically when `work` finishes. If `work` throws `.closed` or `.connect`, the broken connection is discarded instead of returned to the idle list.
    + fn with(work: fn(Db)(!Error)) void !Error
}
```

```js
// A statement built from its parts, with the values kept apart from the text.
+ class Query {
    // Runs the statement and returns every row.
    + fn all() Array[Map[Value]] !Error
    // Runs the statement and streams every row directly into `T`, reusing one row map.
    + fn all_to[T](bool_columns: ?Array[String] (null)) Array[T] !Error
    // Returns the values of the statement, in the order its placeholders take them.
    + fn args(dialect: Dialect (Dialect.sqlite)) Array[Value]
    // Buffer-reusing builder: appends the SQL for `dialect` into `out` and appends its bound values into `args`. Clear `out` and `args` before reusing across calls.
    + fn build_into(out: ByteBuffer, args: Array[Value], dialect: Dialect (Dialect.sqlite)) void
    // Runs the query a page at a time, handing each page to `handler`.
    + fn chunk(size: uint, handler: fn(Array[Map[Value]])(bool !Error)) uint !Error
    // Runs the query a page at a time, walking forward by the last value of `column`.
    + fn chunk_by_id(column: String, size: uint, handler: fn(Array[Map[Value]])(bool !Error)) uint !Error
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
    // Streams rows one at a time, reusing one row map, stopping early when `handler` returns false.
    + fn each_row(handler: fn(Map[Value])(bool !Error)) uint !Error
    // Streams rows one at a time directly into `T`, stopping early when `handler` returns false.
    + fn each_to[T](handler: fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
    // Returns whether at least one row matches this query, using a fast `SELECT 1 ... LIMIT 1`.
    + fn exists() bool !Error
    // Appends `FOR SHARE` row locking to a `SELECT` (Postgres and MySQL 8+).
    + fn for_share() Query
    // Appends `FOR UPDATE` row locking to a `SELECT` (Postgres and MySQL).
    + fn for_update() Query
    // The table to read from.
    + fn from(table: String) Query
    // Adds a `GROUP BY`; a second call adds its columns after the first.
    + fn group_by(columns: String) Query
    // Adds a `HAVING` condition with `AND`, as `where` does: `having("count(*)", ">", 5)`.
    + fn having(column: String, operator_or_value: ?Value, value: ?Value (not_given())) Query
    // Adds a group of `HAVING` conditions with `AND`, written in brackets.
    + fn having_group(build: fn(Conditions)()) Query
    // Adds a `HAVING` condition written in SQL, with `AND`; values go in by name.
    + fn having_raw(condition: String, values: ?Map[Value] (null)) Query
    // Adds `INNER JOIN <table> ON <condition>`.
    + fn inner_join(table: String, condition: String, values: ?Map[Value] (null)) Query
    // Starts an `INSERT INTO`.
    + static fn insert_into(table: String) Query
    // Adds a join, written as it is: `join("LEFT JOIN posts ON posts.user_id = users.id")`. Values go in by name, as in `Db.exec`.
    + fn join(clause: String, values: ?Map[Value] (null)) Query
    // Adds `JOIN <table> ON <condition>`.
    + fn join_on(table: String, condition: String, values: ?Map[Value] (null)) Query
    // Adds `LEFT JOIN <table> ON <condition>`, which keeps the rows that match nothing.
    + fn left_join(table: String, condition: String, values: ?Map[Value] (null)) Query
    // Adds a `LIMIT`; `limit(0)` returns no rows.
    + fn limit(count: uint) Query
    // Adds an `OFFSET`.
    + fn offset(count: uint) Query
    // Binds the query to a database, so that it can run itself.
    + fn on(db: Db) Query
    // On a row that clashes with one that is already there, keeps the row that is there.
    + fn on_conflict_nothing(columns: ?Array[String] (null), use_ignore: bool (false)) Query
    // On a row that clashes with one that is already there, writes the new values over it.
    + fn on_conflict_update(columns: Array[String], update_columns: ?Array[String] (null)) Query
    // Runs the statement and returns its first row, or null.
    + fn one() ?Map[Value] !Error
    // Runs the statement and scans its first row directly into `T`, or null.
    + fn one_to[T](bool_columns: ?Array[String] (null)) ?T !Error
    // The same, joined with `OR`.
    + fn or_having(column: String, operator_or_value: ?Value, value: ?Value (not_given())) Query
    // Adds a group of `HAVING` conditions with `OR`, written in brackets.
    + fn or_having_group(build: fn(Conditions)()) Query
    // The same, joined with `OR`.
    + fn or_having_raw(condition: String, values: ?Map[Value] (null)) Query
    // The same, joined with `OR`.
    + fn or_where(column: String, operator_or_value: ?Value, value: ?Value (not_given())) Query
    // Adds `column BETWEEN low AND high` with `OR`.
    + fn or_where_between(column: String, low: Value, high: Value) Query
    // Adds a group of conditions with `OR`, written in brackets.
    + fn or_where_group(build: fn(Conditions)()) Query
    // Adds `column IN (...)` joined with `OR`.
    + fn or_where_in(column: String, values: Array[Value]) Query
    // Adds `column NOT BETWEEN low AND high` with `OR`.
    + fn or_where_not_between(column: String, low: Value, high: Value) Query
    // Adds `column NOT IN (...)` joined with `OR`.
    + fn or_where_not_in(column: String, values: Array[Value]) Query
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
    // Starts a `SELECT`.
    + static fn select(columns: String ("*")) Query
    // Sets a column of an `UPDATE`.
    + fn set(column: String, value: Value) Query
    // Sets a column of an `UPDATE` to an expression, with values by name.
    + fn set_expression(column: String, expression: String, values: ?Map[Value] (null)) Query
    // Sets several columns of an `UPDATE`.
    + fn set_many(values: Map[Value]) Query
    // Writes the statement for `dialect`.
    + fn to_sql(dialect: Dialect (Dialect.sqlite)) String
    // Builds both the SQL statement and its bound arguments in a single pass for `dialect`.
    + fn to_sql_args(dialect: Dialect (Dialect.sqlite)) (String, Array[Value])
    // Starts an `UPDATE`.
    + static fn update(table: String) Query
    // Runs the statement and returns the first value of its first row.
    + fn value() Value !Error
    // Adds a row to an `INSERT`. Every row must have the same columns.
    + fn values(row: Map[Value]) Query
    // Adds `column = value` with `AND`, or `column <operator> value` with three arguments; see `Conditions.where` for the operators, null and lists.
    + fn where(column: String, operator_or_value: ?Value, value: ?Value (not_given())) Query
    // Adds `column BETWEEN low AND high` with `AND`.
    + fn where_between(column: String, low: Value, high: Value) Query
    // Adds a group of conditions with `AND`, written in brackets, for a query that mixes `AND` and `OR`.
    + fn where_group(build: fn(Conditions)()) Query
    // Adds `column IN (...)` with one placeholder per value. An empty list matches nothing.
    + fn where_in(column: String, values: Array[Value]) Query
    // Adds `column NOT BETWEEN low AND high` with `AND`.
    + fn where_not_between(column: String, low: Value, high: Value) Query
    // Adds `column NOT IN (...)`. An empty list matches everything.
    + fn where_not_in(column: String, values: Array[Value]) Query
    // Adds `column IS NOT NULL`.
    + fn where_not_null(column: String) Query
    // Adds `column IS NULL`.
    + fn where_null(column: String) Query
    // Adds a condition written in SQL, with `AND`; values go in by name.
    + fn where_raw(condition: String, values: ?Map[Value] (null)) Query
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
    // The statement as it was given, with its `:name` placeholders.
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
    + fn each_args_to[T](args: ?Array[Value], handler: fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
    // Streams rows one at a time, reusing one row map, stopping early when `handler` returns false.
    + fn each_row(values: ?Map[Value], handler: fn(Map[Value])(bool !Error)) uint !Error
    // High-performance fast path: streams rows of the statement with positional `args`.
    + fn each_row_args(args: ?Array[Value], handler: fn(Map[Value])(bool !Error)) uint !Error
    // Streams rows one at a time directly into `T`, stopping early when `handler` returns false.
    + fn each_to[T](values: ?Map[Value], handler: fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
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
    // Commits the work. The transaction is closed afterwards.
    + fn commit() void !Error
    // Starts a `DELETE FROM` on this transaction.
    + fn delete_from(table: String) Query
    // Which database is on the other end.
    + get dialect: Dialect
    // High-performance fast path: streams rows of a positional statement into `T`.
    + fn each_raw_to[T](statement: String, args: ?Array[Value], handler: fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
    // Streams rows one at a time, reusing one row map, stopping early when `handler` returns false.
    + fn each_row(statement: String, values: ?Map[Value], handler: fn(Map[Value])(bool !Error)) uint !Error
    // High-performance fast path: streams rows of a positional statement one at a time.
    + fn each_row_raw(statement: String, args: ?Array[Value], handler: fn(Map[Value])(bool !Error)) uint !Error
    // Streams rows one at a time directly into `T`.
    + fn each_to[T](statement: String, values: ?Map[Value], handler: fn(T)(bool !Error), bool_columns: ?Array[String] (null)) uint !Error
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
    // Runs a statement and returns its rows, to be read one at a time.
    + fn query(statement: String, values: ?Map[Value] (null)) Rows !Error
    // High-performance fast path: runs a statement with positional `args` and returns `Rows`.
    + fn query_raw(statement: String, args: ?Array[Value] (null)) Rows !Error
    // Releases a named savepoint, keeping its changes as part of the enclosing transaction.
    + fn release(name: String) void !Error
    // Rolls the work back. The transaction is closed afterwards.
    + fn rollback() void !Error
    // Rolls back all changes made since the named savepoint without closing the transaction.
    + fn rollback_to(name: String) void !Error
    // Creates a named savepoint inside this transaction (supported by SQLite, Postgres, and MySQL).
    + fn savepoint(name: String) void !Error
    // Starts a `SELECT` on this transaction.
    + fn select(columns: String ("*")) Query
    // Runs `work` inside a nested savepoint: releases it on return, or rolls back to it on error.
    + fn transaction(work: fn(Tx)(!Error)) void !Error
    // Starts an `UPDATE` on this transaction.
    + fn update(table: String) Query
    // Runs a statement that answers with one value, and returns it.
    + fn value(statement: String, values: ?Map[Value] (null)) Value !Error
    // High-performance fast path: runs a statement with positional `args` and returns its first value.
    + fn value_raw(statement: String, args: ?Array[Value] (null)) Value !Error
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
