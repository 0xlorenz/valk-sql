
# valk-sql

One API over the SQL databases [Valk](https://valk-lang.dev) speaks: SQLite, MySQL and
Postgres. It holds what every program writes again otherwise — a connection pool, migrations, a
query builder, rows read into your own classes — and the driver packages plug into it.

Requires Valk 0.9.1 or newer. Install it together with the driver for your database.

## Install

```
vman install github.com/0xlorenz/valk-sql
```

Together with a driver, whichever you use:

```
vman install github.com/0xlorenz/valk-sqlite
vman install github.com/0xlorenz/valk-postgres
vman install github.com/0xlorenz/valk-mysql
```

## Example

```rust
use sql
use sqlite

let db = sqlite.database(sqlite.open("app.db") ! panic("%{E.message}"))
defer db.close()

// Values go in by name, whatever the database is; they are bound, never pasted in
db.exec("INSERT INTO users (name, age) VALUES (:name, :age)", .{ "name" => "Ada", "age" => 36 }) ! panic("%{E.message}")

let rows = db.all("SELECT * FROM users WHERE age > :age", .{ "age" => 18 }) ! panic("%{E.message}")
each rows as row {
    println((row.get("name") !? sql.Value.null()).to_string())
}

let total = (db.value("SELECT count(*) FROM users") ! panic("%{E.message}")).to_int()
```

`exec` returns the rows it changed, `all` every row, `one` the first row or null, `value` a
single value, and `query` hands back a `Rows` to read one row at a time when the result is too
large to hold in memory.

The same code runs on another database by changing the line that opens it. What differs between
them — placeholders, `RETURNING`, `LIMIT`/`OFFSET`, the id of an insert — is what this package
smooths over; SQL that is special to one database still is.

## Values

A row is a `Map[sql.Value]`:

```rust
value.is_null()             // plus is_bool, is_int, is_float, is_text, is_blob, is_list
value.to_string()           // numbers are formatted, NULL is ""
value.to_string_or_null()   // null for NULL
value.to_int()
value.to_float()
value.to_bool()             // case-insensitive "true", "yes", "on", "t", "1", or non-zero number
value.to_json()
value == other              // value equality
```

Numbers (including sized `i8`/`i16`/`i32`/`u8`/`u16`/`u32`/`f32`), text, bools, JSON values and arrays of them turn into values by themselves. A blob is
made with `sql.Value.of_blob` or `sql.Value.of_blob_bytes(slice)`, a list with `sql.Value.of_list`, and `sql.convert(x)` converts whatever a variable (including nullables) holds.

## Values by name

Every statement takes its values by name (`:name` or `@name`). A name may appear more than once, and an array becomes
a list, so an `IN` takes any number of ids from one placeholder:

```rust
let orders = db.all("SELECT * FROM orders WHERE customer = :who AND status IN (:statuses) OR referrer = @who", .{
    "who" => 7
    "statuses" => Array[String]{ "new", "paid" }
}) ! panic("%{E.message}")

let found = db.all("SELECT * FROM users WHERE id IN (:ids)", .{ "ids" => ids }) ! panic("%{E.message}")
```

An empty list becomes `NULL`, so `IN (:ids)` matches nothing and `NOT IN (:ids)` matches nothing
either. Text in quotes (with MySQL's backslash escapes), Postgres casts (`::int`), MySQL system
variables (`@@version`), and Postgres JSON operators (`?`, `@>`, `<@`) are left alone. A name
without a value throws `syntax`. `sql.named(statement, values, dialect)` and
`sql.named_for(statement, record, dialect)` (binding from a struct/class via `sql.params_of`)
do the conversion by themselves, and `sql.named_into(statement, values, out, args, dialect)`
appends into a reusable `ByteBuffer` and `Array[Value]`.

## Prepared statements and fast paths

A statement that runs many times can be prepared once: its placeholders are read once, and the
driver gets the same text every time, which SQLite and Postgres keep prepared on the connection.

```rust
let insert = db.prepare("INSERT INTO users (name, age) VALUES (:name, :age)") ! panic("%{E.message}")
each people as person {
    insert.exec(.{ "name" => person.name, "age" => person.age }) ! panic("%{E.message}")
}

let find = db.prepare("SELECT * FROM users WHERE id = :id") ! panic("%{E.message}")
let user = find.one(.{ "id" => 7 }) ! panic("%{E.message}")
```

A statement has `exec`, `query`, `all`, `one`, `value`, `scalar[T]`, `each_row`, and streaming typed scans
(`all_to[T]`, `one_to[T]`, `each_to[T]`), like the database. Use `db.prepare_cached(sql)` to reuse
parsed `Statement` objects per connection (up to `db.statement_cache_size`, default 256; reset with
`db.clear_statement_cache()`). Every name needs a value, and a list cannot be bound to a prepared statement.

For hot paths that want zero map or placeholder-scan overhead, every layer provides safe
positional / buffer-reusing APIs alongside the named ones:

- **`Db` & `Tx` positional fast paths**: `exec_raw`, `query_raw`, `all_raw`, `one_raw`,
  `value_raw`, `scalar_raw[T]`, `each_row_raw`, `all_raw_to[T]`, `one_raw_to[T]`, and `each_raw_to[T]` take
  driver placeholders (`?` or `$1`) and `Array[sql.Value]` directly.
- **`Statement` positional & batch fast paths**: `exec_args`, `query_args`, `all_args`,
  `one_args`, `value_args`, `scalar_args[T]`, `each_row_args`, `all_args_to[T]`, `one_args_to[T]`, `each_args_to[T]`,
  plus `exec_many(rows)` and `exec_many_args(rows)` for batched execution reusing a single
  argument buffer.
- **Buffer-reusing builders**: `sql.named_into(...)`, `sql.quote_identifier_into(...)`,
  `query.to_sql_args(dialect)` (single-pass SQL + args), `query.build_into(out, args, dialect)`,
  and `query.build_into_writer(writer, args, dialect)`.

## The query builder

The builder writes the statement and keeps the values apart from it. Every method returns the
query, so a query reads as one chain:

```rust
let rows = db.select("users.name, count(posts.id) AS posts")
    .from("users")
    .join("LEFT JOIN posts ON posts.user_id = users.id")
    .where("users.active", true)
    .where("users.id", ids)
    .group_by("users.id")
    .having("count(posts.id)", ">", 2)
    .order_by("posts DESC")
    .limit(10)
    .all() ! panic("%{E.message}")
```

`where` takes a column and a value, or a column, an operator and a value:

```rust
query.where("name", "Ada")                  // name = ?
query.where("age", ">=", 18)                // =, !=, <>, <, >, <=, >=, like, not like, ilike, not ilike
query.where("deleted_at", null)             // deleted_at IS NULL
query.where("banned_at", "!=", null)        // banned_at IS NOT NULL
query.where("id", ids)                      // id IN (...)
query.where("team", "not in", teams)        // team NOT IN (...)
query.where_raw("lower(email) = :email", .{ "email" => email })
```

The column is written as it is given, so `users.id` works; it must come from your program, never
from the input it handles. A name that does come from input, or is a reserved word, goes through
`sql.quote_identifier(name, db.dialect)`, which quotes it for the database. The columns of `values`, `set` and
the upserts must be names, plain or quoted; anything else is thrown as `syntax`. What `where` cannot say goes into `where_raw`, with values by name.
A mistake, such as an operator it does not know, is thrown as `syntax` when the query runs.

## Mixing AND and OR

`where` joins with `AND` and `or_where` with `OR`. Where the two are mixed, a group puts the
brackets in, so what binds to what is never left to precedence:

```rust
// WHERE (active = ?) AND ((role = ?) OR (score > ?))
let rows = db.select()
    .from("users")
    .where("active", true)
    .where_group(fn(w: sql.Conditions) {
        w.where("role", "admin")
        w.or_where("score", ">", 100)
    })
    .all() ! panic("%{E.message}")
```

Groups nest, so the other shape — `OR` of two `AND`s — reads the same way:

```rust
// WHERE ((role = ?) AND (active = ?)) OR ((role = ?) AND ((score > ?) OR (score IS NULL)))
query.where_group(fn(w: sql.Conditions) {
    w.where("role", "admin")
    w.where("active", true)
})
query.or_where_group(fn(w: sql.Conditions) {
    w.where("role", "owner")
    w.group(fn(inner: sql.Conditions) {
        inner.where("score", ">", 50)
        inner.or_where_null("score")
    })
})
```

Inside a group the methods are `where`, `or_where`, `where_raw`, `or_where_raw`, `group`,
`or_group`, `where_in`, `or_where_in`, `where_not_in`, `or_where_not_in`, `where_between`,
`or_where_between`, `where_not_between`, `or_where_not_between`, `where_null`, `or_where_null`,
`where_not_null` and `or_where_not_null`. Values come out in the order the placeholders take them,
however deep the nesting goes, and `HAVING` mixes the same way with `having`, `or_having`,
`having_raw`, `or_having_raw`, `having_group` and `or_having_group`.

`run()` is for writes, `all()`, `one()`, `value()`, `exists()`, `query()`, `each_row()`,
`all_to[T]()`, `one_to[T]()` and `each_to[T]()` for reads, `clone()` copies a base query
independently, and `to_sql(dialect)` / `to_sql_args(dialect)` / `build_into(out, args, dialect)`
build the statement without running it. Writes are built the same way:

```rust
db.insert_into("users")
    .values(.{ "name" => "Ada", "age" => 36 })
    .run() ! panic("%{E.message}")

db.update("users")
    .set("active", false)
    .set_expression("visits", "visits + :step", .{ "step" => 1 })
    .where("id", 7)
    .run() ! panic("%{E.message}")

db.delete_from("users")
    .where("id", 7)
    .run() ! panic("%{E.message}")
```

## Joins, CTEs, subqueries, set operations, pages and upserts

```rust
query.distinct()                                        // SELECT DISTINCT (or distinct_on("team_id"))
query.add_select("users.email")                         // append columns to SELECT
query.with("active", active_subquery)                   // WITH / with_raw / with_recursive
query.from_subquery(sub, "u")                           // FROM (...) AS u
query.join_on("posts", "posts.user_id = users.id")      // JOIN / inner_join / left_join / right_join / full_join / cross_join
query.where_in_subquery("id", ids_subquery)             // IN / NOT IN (subquery) & where_exists / where_not_exists
query.where_between("age", 18, 65)                      // age BETWEEN ? AND ?
query.union(other)                                      // UNION / union_all / intersect / except
query.for_update().skip_locked()                        // FOR UPDATE / FOR SHARE + SKIP LOCKED / NOWAIT
query.page(2, 20)                                       // LIMIT 20 OFFSET 20, counting from page 1
let total = query.count() ! panic("%{E.message}")       // the same query as a count(*)
let any = query.exists() ! panic("%{E.message}")        // fast SELECT 1 ... LIMIT 1
```

`count` runs the query the caller built — its table, joins and conditions — without the order,
limit and offset, which is the number that belongs next to a page of rows. Bulk inserts support
`values_many(rows)`, zero-map `values_rows(columns, rows)`, `insert_select(columns, subquery)`,
and `returning(...)` works on `INSERT`, `UPDATE`, and `DELETE`.

An upsert is written differently by every one of these databases, and the builder writes the
right one:

```rust
db.insert_into("counters")
    .values(.{ "name" => "visits", "n" => 1 })
    .on_conflict_update(.{ "name" }, .{ "n" })
    .on_conflict_where("counters.n < :cap", .{ "cap" => 100 })
    .run() ! panic("%{E.message}")

// SQLite, Postgres: INSERT INTO counters (name, n) VALUES (?, ?)
//                   ON CONFLICT (name) DO UPDATE SET n = excluded.n WHERE counters.n < ?
// MySQL:            INSERT INTO counters (name, n) VALUES (?, ?)
//                   ON DUPLICATE KEY UPDATE n = VALUES(n)
```

`on_conflict_nothing` keeps the row that is already there. Pass `use_ignore: true`
(`on_conflict_nothing(null, true)`) to emit `INSERT IGNORE INTO ...` on MySQL instead of
`ON DUPLICATE KEY UPDATE col = col`. The columns that decide what a clash is are what SQLite and
Postgres need; MySQL works that out from its own indexes and ignores them.

## Walking a large result

`all()` holds every row in memory, which is fine for a page and wrong for a table. There are
three ways to walk more rows than fit.

`each_row` streams them one at a time, straight from the connection:

```rust
db.each_row("SELECT id, email FROM users", null, fn(row: Map[sql.Value]) bool !sql.Error {
    send_email(row)
    return true                      // false stops the walk
}) ! panic("%{E.message}")
```

Nothing else may run on that connection while it walks: a statement sent in the middle takes the
connection, and the walk then throws rather than quietly stopping halfway. For a walk that
writes, take a page at a time instead.

`chunk` runs the query again per page, with a `LIMIT` and an `OFFSET`, so the connection is free
in between:

```rust
db.select().from("users").order_by("id").chunk(500, fn(rows: Array[Map[sql.Value]]) bool !sql.Error {
    each rows as row : send_email(row)
    return true
}) ! panic("%{E.message}")
```

`chunk_by_id` walks forward by a column instead of counting rows, which is the one to use on a
table that is being written:

```rust
db.select().from("users").chunk_by_id("id", 500, fn(rows: Array[Map[sql.Value]]) bool !sql.Error {
    each rows as row {
        db.exec("UPDATE users SET checked = 1 WHERE id = :id", .{ "id" => row.get("id") !? sql.Value.null() }) !>
    }
    return true
}) ! panic("%{E.message}")
```

Each page asks for `column > the last value seen`, so a row inserted or deleted while the walk
runs cannot make it skip a row or see one twice — which an `OFFSET` can — and the database uses
the index on that column instead of counting its way to a deep offset. The column must be unique
and never decrease: a primary key, or a `uuid.v7()`. The order is set by the method.

## Rows into your own classes

```rust
class User {
    id: uint $tag(omitempty)
    full_name: String $tag(sql: "full_name", json: "fullName")
    nickname: ?String $tag(omitempty)
    active: bool (false) $tag(sql: "is_active")
    cached: String ("") $tag(sql: "-")
}

let users = db.all_to[User]("SELECT id, full_name, nickname, is_active FROM users") ! panic("%{E.message}")
let first = db.one_to[User]("SELECT id, full_name, nickname, is_active FROM users WHERE id = :id", .{ "id" => 1 }) ! panic("%{E.message}")
```

`all_to[T]`, `one_to[T]`, `each_to[T]`, and `scalar[T]` (available on `Db`, `Tx`, `Statement`, and `Query`)
stream rows directly into `T` reusing a single row map and scanning numeric fields directly
without intermediate `json.Value` allocations. Top-level helpers `sql.scan_all[T]`,
`sql.scan_one[T]`, `sql.scan_optional[T]`, `sql.scan_scalar[T]`, `sql.scan_scalars[T]`,
`sql.each_row[T]`, `sql.row_to[T](row)`, and `sql.rows_to[T](rows)` work directly on `Rows` or
`Map[Value]`. For maximum throughput across many rows or queries, `sql.RowScanner[T]` caches
field metadata, boolean flags, scratch buffers, and (with optional `sql.ColumnarRows`) O(1)
column-to-field indices.

Fields are matched by name unless overridden with `$tag(sql: "col_name")`. Use `$tag(sql: "-")` to
skip a field (keeping its default value on scan), `$tag(inline)` (with optional `$tag(sql_prefix: "addr_")`)
to flatten embedded/nested structs into columns of the parent row, and `$tag(omitempty)` to omit zero,
empty, or null fields in `values_of` (and accept missing/NULL columns when the field has a default).
`sql` tags are independent of `json` tags: if no `sql` tag is present, the field name is used.
Use `sql.params_of(record)` to bind all non-skipped fields (including zero/false `omitempty` fields)
to named query parameters.

Boolean fields accept both Postgres booleans and SQLite/MySQL `0`/`1` integers automatically; pass
`bool_columns` (e.g. `sql.rows_to[User](rows, .{ "is_active" })`) when a column stores text
booleans such as `"true"` or `"yes"`. Custom types implementing `to_sql_value()` / `from_sql_value`,
or `to_json_string()` / `from_json_value_auto` (such as `uuid.Uuid`, `uuid.Ulid`, and `decimal.Decimal`),
and nested JSON columns are converted automatically.

`sql.values_of(record)` converts a class or struct back into a `Map[sql.Value]` respecting the
same `$tag(sql: ...)`, `$tag(sql: "-")`, and `$tag(omitempty)` tags:

```rust
db.insert_into("users").values(sql.values_of(user)).run() ! panic("%{E.message}")
db.update("users").set_many(sql.values_of(user)).where("id", user.id).run() ! panic("%{E.message}")
```

## Transactions

A transaction that fits in a closure commits when the closure returns and rolls back when it
throws:

```rust
db.transaction(fn(tx: sql.Db) !sql.Error {
    tx.exec("UPDATE accounts SET balance = balance - :amount WHERE id = :id", .{ "amount" => 10, "id" => 1 }) !>
    tx.exec("UPDATE accounts SET balance = balance + :amount WHERE id = :id", .{ "amount" => 10, "id" => 2 }) !>
}) ! panic("%{E.message}")
```

For work that does not fit in one closure, `begin_transaction` hands the transaction back
instead. `close` rolls back unless the work was committed, so a `defer` covers every way out of
the function — an early return, a thrown error, a panic:

```rust
let tx = db.begin_transaction() ! panic("%{E.message}")
defer tx.close()

tx.exec("UPDATE accounts SET balance = balance - :amount WHERE id = :id", .{ "amount" => amount, "id" => from }) !>
if (tx.value("SELECT balance FROM accounts WHERE id = :id", .{ "id" => from }) !>).to_int() < 0 {
    return "not enough money"      // the defer rolls it back
}
tx.exec("UPDATE accounts SET balance = balance + :amount WHERE id = :id", .{ "amount" => amount, "id" => to }) !>
tx.commit() !>
```

A `Tx` takes the same statements, streaming helpers, and builders as a `Db`, rejects use after
`commit`/`rollback`/`close` with `.closed`, and supports nested savepoints via
`tx.savepoint(name)`, `tx.release(name)`, `tx.rollback_to(name)`, and composable
`tx.transaction(fn(inner: sql.Tx) !sql.Error { ... })`. Use `db.with_tx(work, options)` /
`db.with_tx_result[T](work, options)` / `db.begin_transaction_with(options)` with `sql.TxOptions`
for dialect-aware `IsolationLevel`, `read_only`, automatic savepoints on nested calls, and
automatic retries (`max_retries`) on serialization failures and deadlocks. The plain `begin`,
`commit` and `rollback` are there as well, for a transaction that is handed around by something else.

## Migrations

```rust
let migrator = sql.Migrator.new(db)
migrator.add_many(#embed_dir("migrations"))
let done = migrator.migrate() ! panic("Migration failed: %{E.message}")
each done as name : println("ran " + name)
```

`#embed_dir` puts the files inside the program, so no directory has to exist where it runs;
`migrator.add_dir("migrations")` also loads `.sql` files directly from disk. Migrations run in
the order of their names (`0001-users.sql`, `0002-posts.sql`, ...), each in a transaction by
default (use `add_no_transaction(name, sql)` for statements such as Postgres
`CREATE INDEX CONCURRENTLY` or SQLite `PRAGMA foreign_keys = OFF`), and applied names and
SHA-256 checksums are kept in `schema_migrations`.

Reversible migrations are supported via `add_reversible(name, up, down)`, paired `.up.sql` /
`.down.sql` files, or `-- +migrate Up` / `-- +migrate Down` (`-- migrate:up` / `-- migrate:down`)
sections: call `migrate_up(steps)`, `migrate_down(steps)` / `rollback(steps)`, `migrate_to(target)`,
`pending()`, `applied()`, `status()`, and `verify()` (or `migrator.verify_checksums = true`).
Use `migrator.with_lock(lock, unlock)` or `migrator.use_advisory_lock()` to coordinate concurrent
runners. A file is split into statements on `;`, except inside text, comments, `$$` bodies and
the `BEGIN ... END` of a trigger or procedure, and runs raw without `:name` placeholder expansion.

## Pools

```rust
global pool: sql.Pool (sql.Pool.new(fn() sql.Db !sql.Error {
    return sqlite.database(sqlite.open("app.db") ! throw .connect(E.message, "", ""))
}, 8))

fn handler(req: http.Request) http.Response {
    let db = pool.get() ! return http.Response.text("database down", 503)
    defer pool.put(db)
    ...
}
```

A pool belongs to one thread, like the connections in it, so a server gives every worker thread
its own through a `global`. `get` suspends in O(1) FIFO order on a `Deque` waker queue when the
pool is at `max_connections` and wakes immediately when a connection returns. Use `pool.with` /
`pool.with_conn` / `pool.with_result[T]` for automatic borrow/return, `pool.with_tx` /
`pool.with_tx_result[T]` for pooled transactions with `TxOptions` (discarding broken `.closed` /
`.connect` connections), `pool.stats()` for `PoolStats` metrics, `pool.warm(count)` to pre-open
connections, `pool.evict_expired()` to proactively retire aged idle connections, `pool.discard(db)`
to drop a broken connection, `pool.close()` for graceful shutdown, and `max_idle_ms` /
`max_lifetime_ms` / `check_on_get` to manage connection health.

## Errors

Every method throws `sql.Error`, a tagged union whose variants each carry `(message, driver_code, sql)`, whichever driver is behind it:

| variant | when |
| --- | --- |
| `.connect` | the database could not be opened or reached |
| `.syntax` | the statement could not be prepared |
| `.constraint` | a `UNIQUE`, `NOT NULL`, `CHECK` or foreign key rule was broken |
| `.busy` | the database was held by someone else for too long |
| `.readonly` | the database cannot be written |
| `.timeout` | no connection came back from the pool in time |
| `.closed` | the connection is closed |
| `.error` | anything else the driver reported |

`E.message`, `E.driver_code` (such as a SQLSTATE like `23505`), and `E.sql` are available as getters on `sql.Error`, and `E.to_string()` returns `E.message`.

## Writing a driver

A driver implements two interfaces, `sql.Driver` and `sql.Rows`, and hands out a `sql.Db`
wrapping itself. `example/main.valk` has a working one in about forty lines.

## Development

`make test` runs the suite, which needs no database: the tests drive a fake driver.
`make example` runs the example, `make lint` checks the sources and `make docs` regenerates the
API documentation.

## License

[MIT](LICENSE).
