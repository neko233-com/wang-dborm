# wang-dborm

Connection pool, session lifecycle, SQL repository helpers and deterministic SQL
for Wang game backends.

Independent library. Status: **partial**. The pool, sessions, repository and
in-memory connection are implemented and tested. A real MySQL/Postgres wire
driver is not claimed until Wang has a binary-safe `bytes` value; the `Connection`
class is the explicit driver boundary.

## What works

- `PoolConfig` / `default_pool_config` / `new_pool`
- `ConnectionPool.borrow_at`, `release`, `trim_idle_at`, `purge_idle_at`,
  `size`, `in_use_count`, `idle_count`, `borrows`
- `Connection.execute` records SQL and returns `"ok"`; `statements`, `last_sql`
- `Session.execute`, `statements`, `close`; `open_session`
- `Repository.find_sql`, `insert_sql`, `update_sql`, `delete_sql`
- `quote_ident`, `quote_value`
- `new_repository`

## Use

```toml
[dependencies]
dborm = { git = "https://github.com/neko233-com/wang-dborm", tag = "v0.1.0-alpha.1" }
```

```wang
import dborm;

fn main() {
    let pool = dborm.new_pool(dborm.default_pool_config());
    let repo = dborm.new_repository("game.player", "id");
    let session = dborm.open_session(pool);

    session.execute(repo.insert_sql(["name", "hp"], ["Neko", "42"]));
    io.println(repo.find_sql(1));
    io.println(session.statements());

    session.close();
}
```

## Driver boundary

`Connection.execute` currently records statements in memory. A wire driver must
preserve the same session/pool contract:

1. `borrow_at` returns a live connection or panics on exhaustion.
2. `release` returns it to the idle set; timeouts are purged explicitly.
3. `Session.close` releases exactly once.

Do not label this library `implemented` for network use until a real driver
passes interpreter and AOT loopback tests.

## Test

```powershell
wang test tests/test_dborm.wang -j 4
wang run tests/smoke.wang
```
