# bookclerk_plugin_database_postgres::postgres

PostgreSQL engine for the database plugin (SeaORM sqlx-postgres).

| Item | Kind | Summary |
| --- | --- | --- |
| [`open`](#open) | function | Opens the library pool (`library` connections of `budget`) at a host-mediated connection URL (ping only; the host applies the schema). |
| [`postgres_tcp_target`](#postgres_tcp_target) | function | TCP host/port a Postgres URL would dial (`None` for Unix-socket URLs). |
| [`postgres_url_with_database`](#postgres_url_with_database) | function | Rewrites the database name in a Postgres URL, preserving query options. |
| [`current_schema`](#current_schema) | function | Schema the `conn` session resolves unqualified names in (`current_schema()`). |
| [`open_staged_schema`](#open_staged_schema) | function | Creates an empty staging schema beside the live one and connects to it. |
| [`swap_in_staged_schema`](#swap_in_staged_schema) | function | Swaps the staging schema in for the live one in one transaction. |
| [`drop_staged_schema`](#drop_staged_schema) | function | Drops a staging schema and everything in it. A missing schema is success. |
| [`open_binding`](#open_binding) | function | Open a dedicated per-binding **database** (not a schema on the library DB). |
| [`open_binding_existing`](#open_binding_existing) | function | Connects to an existing isolated binding database without creating it (see `open_binding` for how its pool uses `budget`). |
| [`drop_binding`](#drop_binding) | function | Drops an isolated per-binding PostgreSQL database. |
| [`MIN_POSTGRES_MAJOR`](#min_postgres_major) | constant | Minimum PostgreSQL major BookclerkSQL adapters accept. |
| [`MIN_POSTGRES_VERSION_NUM`](#min_postgres_version_num) | constant | `server_version_num` floor (`160000` for PostgreSQL 16). |
| [`STAGED_SCHEMA_PREFIX`](#staged_schema_prefix) | constant | Prefix of the schemas a staged restore lives in until it is swapped in. |

## Functions

### open

```rust
pub async fn open(
    budget: &ConnectionBudget,
    url: &str,
) -> Result<DatabaseConnection, DbErr>
```

Opens the library pool (`library` connections of `budget`) at a
host-mediated connection URL (ping only; the host applies the schema).

#### Errors

Returns an error when the operation fails, the server is older than
[`MIN_POSTGRES_MAJOR`](#min_postgres_major), or the session encoding is not UTF8.

### postgres_tcp_target

```rust
pub fn postgres_tcp_target(url: &str) -> Option<(String, u16)>
```

TCP host/port a Postgres URL would dial (`None` for Unix-socket URLs).

Query `host` / `hostaddr` / `port` override the URL authority. A `host`
that starts with `/` is a libpq directory for `.s.PGSQL.{port}`.

### postgres_url_with_database

```rust
pub fn postgres_url_with_database(url: &str, database: &str) -> String
```

Rewrites the database name in a Postgres URL, preserving query options.

### current_schema

```rust
pub async fn current_schema(conn: &DatabaseConnection) -> Result<String, DbErr>
```

Schema the `conn` session resolves unqualified names in (`current_schema()`).

#### Errors

Returns when the query fails or the session has no current schema.

### open_staged_schema

```rust
pub async fn open_staged_schema(
    budget: &Arc<ConnectionBudget>,
    live: &DatabaseConnection,
    url: &str,
) -> Result<(String, MaintenanceConnection), DbErr>
```

Creates an empty staging schema beside the live one and connects to it.

`live` is a connection to the unit's database; `url` reaches the same
database. The returned connection, a maintenance connection of `budget`,
resolves every unqualified name in the staging schema only, so a restore
written through it never touches the live tables.

#### Errors

Returns when the role may not create schemas in the database (it needs
`CREATE` on it), the budget has no maintenance room in time, or the
staging connection fails.

### swap_in_staged_schema

```rust
pub async fn swap_in_staged_schema(
    live: &DatabaseConnection,
    staged: &str,
) -> Result<(), DbErr>
```

Swaps the staging schema in for the live one in one transaction.

Inside one transaction the live schema is renamed aside, the staging
schema takes its name, and the old schema is dropped. PostgreSQL DDL is
transactional, so either every step commits or the live schema is left
exactly as it was. Sessions that resolve names through the live schema's
name see the restored tables from their next statement.

#### Errors

Returns when the role does not own the live schema or any step fails; the
live schema is then unchanged and the staging schema still exists.

### drop_staged_schema

```rust
pub async fn drop_staged_schema(
    live: &DatabaseConnection,
    staged: &str,
) -> Result<(), DbErr>
```

Drops a staging schema and everything in it. A missing schema is success.

#### Errors

Returns when the name is not a staging schema or the drop fails.

### open_binding

```rust
pub async fn open_binding(
    budget: &Arc<ConnectionBudget>,
    url: &str,
    database: &str,
) -> Result<BindingPool, DbErr>
```

Open a dedicated per-binding **database** (not a schema on the library DB).

Creates the database when missing (on a maintenance connection of
`budget`), then opens its pool once to check it. The pool's room comes
from `budget`; it may be closed while idle and reopens on its next
lease. Plugin SQL cannot see host library tables in another database,
even via `CREATE TABLE AS` or `REFERENCES public.books`.

#### Errors

Returns an error when the name is unsafe, `CREATE DATABASE` fails (the
role needs `CREATEDB`), the budget has no room in time, the binding
connection cannot ping, or the binding session is older than
[`MIN_POSTGRES_MAJOR`](#min_postgres_major) or not UTF8.

### open_binding_existing

```rust
pub async fn open_binding_existing(
    budget: &Arc<ConnectionBudget>,
    url: &str,
    database: &str,
) -> Result<BindingPool, DbErr>
```

Connects to an existing isolated binding database without creating it
(see [`open_binding`](#open_binding) for how its pool uses `budget`).

#### Errors

Returns when the name is unsafe, the database is missing, the budget has
no room in time, ping fails, or the binding session is older than
[`MIN_POSTGRES_MAJOR`](#min_postgres_major) or not UTF8.

### drop_binding

```rust
pub async fn drop_binding(
    budget: &Arc<ConnectionBudget>,
    url: &str,
    database: &str,
) -> Result<(), DbErr>
```

Drops an isolated per-binding PostgreSQL database.

Connects to the admin URL (not `database`) on a maintenance connection of
`budget`, so `DROP DATABASE` is legal. Other backends attached to the
target are terminated first. Missing databases are success (`IF EXISTS`)
so the registry row can be removed.

#### Errors

Returns when the name is unsafe, the budget has no maintenance room in
time, or `DROP DATABASE` fails.

## Constants

### MIN_POSTGRES_MAJOR

```rust
pub const MIN_POSTGRES_MAJOR: u32 = 16;
```

Minimum PostgreSQL major BookclerkSQL adapters accept.

### MIN_POSTGRES_VERSION_NUM

```rust
pub const MIN_POSTGRES_VERSION_NUM: u32 = _;
```

`server_version_num` floor (`160000` for PostgreSQL 16).

### STAGED_SCHEMA_PREFIX

```rust
pub const STAGED_SCHEMA_PREFIX: &str = "bookclerk_restore_";
```

Prefix of the schemas a staged restore lives in until it is swapped in.
