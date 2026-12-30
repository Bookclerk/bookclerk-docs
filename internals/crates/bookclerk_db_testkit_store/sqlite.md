# bookclerk_db_testkit_store::sqlite

A plain library store on the in-process sqlite engine, for tests.

Production hosts open the library through the spawned sqlite adapter
guest; these open the same engine in process on a library that starts
from a copy of the finished host schema
([`bookclerk_plugin_database_sqlite::library`](../bookclerk_plugin_database_sqlite/library.md)).

| Item | Kind | Summary |
| --- | --- | --- |
| [`open_store`](#open_store) | function | Opens SQLite at `path`, creating it with the host schema when missing, and wraps it as a `LibraryStore`. |
| [`open_store_memory`](#open_store_memory) | function | Opens an in-memory `LibraryStore` for tests. |

## Functions

### open_store

```rust
pub async fn open_store(path: &Path) -> Result<LibraryStore>
```

Opens SQLite at `path`, creating it with the host schema when missing, and wraps it as a `LibraryStore`.

Prefer this entry point from CLI / tests that need the high-level library
API rather than a raw [`sea_orm::DatabaseConnection`](https://docs.rs/sea_orm/latest/sea_orm/database/db_connection/struct.DatabaseConnection.html). Plain statements are
held to the SQL contract. Production guests use
[`bookclerk_plugin_database_sqlite::open`](../bookclerk_plugin_database_sqlite/sqlite.md#open).

#### Arguments

* `path` - Absolute path to the SQLite database file.

#### Errors

Propagates errors from [`open_library`](../bookclerk_plugin_database_sqlite/library.md#open_library).

### open_store_memory

```rust
pub async fn open_store_memory() -> Result<LibraryStore>
```

Opens an in-memory `LibraryStore` for tests.

#### Errors

Propagates errors from [`open_memory`](../bookclerk_plugin_database_sqlite/library.md#open_memory).
