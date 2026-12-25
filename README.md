# valk-sql

Write your SQL queries, migrations, and row mapping once — run on SQLite in tests and PostgreSQL or MySQL in production.

**[Documentation](https://0xlorenz.github.io/valk-sql/) · [Queries & Mapping](https://0xlorenz.github.io/valk-sql/queries.html) · [Query Builder & Migrations](https://0xlorenz.github.io/valk-sql/builder.html) · [API Reference](docs/api.md)**

## Install

Requires Valk 0.12.0 or newer. Install `valk-sql` alongside the driver package for your database:

```sh
vman install github.com/0xlorenz/valk-sql
```

| Database | Driver package | Placeholders | Identifier quoting |
| :--- | :--- | :--- | :--- |
| **SQLite** | `vman install github.com/0xlorenz/valk-sqlite` | `?` | `"table"."col"` |
| **PostgreSQL** | `vman install github.com/0xlorenz/valk-postgres` | `$1, $2, ...` | `"table"."col"` |
| **MySQL** | `vman install github.com/0xlorenz/valk-mysql` | `?` | `` `table`.`col` `` |

## Example

```rust
use sql
use sqlite

class User {
    id: uint $tag(omitempty)
    name: String
    age: int
    active: bool (true) $tag(sql: "is_active")
}

fn main() {
    let db = sqlite.database(sqlite.open("app.db") ! panic(E.message))
    defer db.close()

    // Named parameters are always bound — never interpolated
    db.exec(
        "INSERT INTO users (name, age, is_active) VALUES (:name, :age, :active)",
        .{ "name" => "Ada", "age" => 36, "active" => true }
    ) ! panic(E.message)

    // Compose portable queries with the builder and scan straight into your class
    let adults = db.select("id, name, age, is_active")
        .from("users")
        .where("is_active", true)
        .where("age", ">=", 18)
        .order_by("age DESC")
        .limit(20)
        .all_to[User]() ! panic(E.message)

    let total = db.scalar[int]("SELECT count(*) FROM users") ! panic(E.message)
    println("fetched: " + adults.length + " / total: " + total)
}
```

## What's included

- **One `sql.Db` across dialects** — Handles `?` vs `$1` placeholders, identifier quoting, upserts (`ON CONFLICT` / `ON DUPLICATE KEY UPDATE`), and migration advisory locks automatically.
- **Named parameters & typed row mapping** — `:name` / `@name` placeholders with `IN (:ids)` array expansion, streaming `all_to[T]` / `one_to[T]` / `each_to[T]` / `scalar[T]`, `$tag(sql: ...)` / `$tag(inline)` / `$tag(omitempty)`, and `sql.values_of`.
- **Multi-dialect query builder** — Fluent `SELECT`, `INSERT`, `UPDATE`, `DELETE`, nested `AND`/`OR` condition groups, joins, CTEs, subqueries, `UNION`/`INTERSECT`/`EXCEPT`, `FOR UPDATE SKIP LOCKED`, upserts, and keyset `chunk_by_id`.
- **Transactions & connection pools** — Closure transactions, `defer tx.close()`, nested savepoints, `TxOptions` isolation & deadlock retries, plus thread-local `sql.Pool` with O(1) FIFO waiters, health checks, lifetime eviction, and `PoolStats`.
- **Embedded & reversible migrations** — Ship `.sql` migrations inside your binary with `#embed_dir`, verify SHA-256 checksums, coordinate with advisory locks, and roll back step-by-step.
- **Prepared & zero-allocation fast paths** — `prepare_cached`, positional `*_raw` / `*_args` methods, buffer-reusing `named_into` / `build_into`, and reusable `RowScanner[T]` + `ColumnarRows`. See [Prepared & Fast Paths](https://0xlorenz.github.io/valk-sql/queries.html#fast-paths).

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
