# valk-sql

One unified SQL toolkit for Valk — connection pools, migrations, query builder, and typed row mapping across SQLite, MySQL, and Postgres.

**[Documentation](https://0xlorenz.github.io/valk-sql/) · [Step-by-Step Guide](https://0xlorenz.github.io/valk-sql/tutorial.html) · [Query Builder & Recipes](https://0xlorenz.github.io/valk-sql/gallery.html) · [API Reference](docs/api.md)**

## Install

Requires Valk 0.12.0 or newer. Install `valk-sql` together with the driver for your database:

```sh
vman install github.com/0xlorenz/valk-sql

# Pick your driver:
vman install github.com/0xlorenz/valk-sqlite
vman install github.com/0xlorenz/valk-postgres
vman install github.com/0xlorenz/valk-mysql
```

## Quick start

```rust
use sql
use sqlite

class User {
    id: uint $tag(omitempty)
    name: String
    age: int
}

fn main() {
    let db = sqlite.database(sqlite.open("app.db") ! panic(E.message))
    defer db.close()

    // Named parameters are always bound — never interpolated
    db.exec("INSERT INTO users (name, age) VALUES (:name, :age)", .{
        "name" => "Ada"
        "age" => 36
    }) ! panic(E.message)

    // Stream rows straight into your class
    let adults = db.all_to[User]("SELECT id, name, age FROM users WHERE age >= :min", .{
        "min" => 18
    }) ! panic(E.message)

    // Or chain portable queries with the query builder
    let rows = db.select("users.name, count(posts.id) AS posts")
        .from("users")
        .left_join("posts", "posts.user_id = users.id")
        .where("users.active", true)
        .group_by("users.id")
        .order_by("posts DESC")
        .limit(10)
        .all() ! panic(E.message)

    let total = db.scalar[int]("SELECT count(*) FROM users") ! panic(E.message)
    println("adults: " + adults.length + ", active: " + rows.length + ", total: " + total)
}
```

Ready to set up pools, transactions, and embedded migrations? Follow the **[Step-by-Step Guide](https://0xlorenz.github.io/valk-sql/tutorial.html)**.

## Highlights

- **Multi-dialect portability** — One `sql.Db` API over SQLite, MySQL, and Postgres; switches placeholders (`?` vs `$1`), identifier quoting, upserts, and advisory locks automatically.
- **Safe named parameters** — Use `:name` and `@name` with repeated names and automatic `IN (:ids)` array expansion while preserving SQL strings, Postgres `::` casts, MySQL `@@vars`, and JSON operators.
- **Expressive query builder** — Fluent `SELECT`, `INSERT`, `UPDATE`, `DELETE`, nested `AND`/`OR` groups, joins, CTEs, subqueries, `UNION`/`INTERSECT`/`EXCEPT`, `FOR UPDATE SKIP LOCKED`, upserts, and keyset `chunk_by_id`. See **[Query Builder & Recipes](https://0xlorenz.github.io/valk-sql/gallery.html)**.
- **Typed row mapping** — Stream directly into classes via `all_to[T]`, `one_to[T]`, `each_to[T]`, `scalar[T]`, `$tag(sql: ...)` / `$tag(inline)` / `$tag(omitempty)`, `sql.values_of`, and reusable `RowScanner[T]`.
- **Transactions & migrations** — Closure transactions, `defer tx.close()`, nested savepoints, `TxOptions` isolation & deadlock retries, plus `#embed_dir` reversible migrations with SHA-256 checksum verification.
- **Thread-local connection pools** — O(1) FIFO waiter queue, `pool.with` / `pool.with_tx`, health checks, idle/lifetime eviction, warming, and live `PoolStats`.

<details>
<summary><strong>Prepared statements &amp; zero-allocation fast paths</strong></summary>

Alongside the ergonomic named APIs, `valk-sql` provides prepared, cached, positional, and buffer-reusing fast paths at every layer:

| Layer | Ergonomic / Named API | Fast Path / Buffer-Reusing API |
| :--- | :--- | :--- |
| `Db` & `Tx` | `exec`, `all`, `one`, `value`, `scalar[T]`, `all_to[T]` | `exec_raw`, `all_raw`, `one_raw`, `value_raw`, `scalar_raw[T]`, `all_raw_to[T]` |
| `Statement` | `prepare`, `prepare_cached`, `exec`, `exec_many` | `exec_args`, `exec_many_args`, `all_args`, `one_args_to[T]`, `each_args_to[T]` |
| Query & SQL | `sql.named`, `sql.quote_identifier`, `query.to_sql` | `sql.named_into`, `sql.quote_identifier_into`, `query.to_sql_args`, `query.build_into` |
| Row Scanning | `sql.rows_to[T]`, `sql.scan_all[T]` | `sql.RowScanner[T]` + `sql.ColumnarRows` (O(1) column-index binding) |

</details>

## Development

```sh
make test        # Run the test suite (no external database required)
make lint        # Lint with --deny-warnings
make example     # Run the in-memory driver example
make docs        # Regenerate docs/api.md and docs/api-full.md
make site-serve  # Preview docs locally at http://localhost:8000
```

## License

[MIT](LICENSE).
