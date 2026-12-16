# bookclerk_db_testkit_store::sqlite

A plain library store on the in-process sqlite engine, for tests.

Production hosts open the library through the spawned sqlite adapter
guest; these open the same engine in process with the host schema
applied.

| Item | Kind | Summary |
| --- | --- | --- |
| [`open_store`](#open_store) | function | Opens SQLite at `path`, applies host schema, and wraps it as a `LibraryStore`. |
| [`open_store_memory`](#open_store_memory) | function | Opens an in-memory `LibraryStore` for tests. |

## Functions

### open_store

```rust
pub async fn open_store(path: &Path) -> Result<LibraryStore>
```

Opens SQLite at `path`, applies host schema, and wraps it as a `LibraryStore`.

Prefer this entry point from CLI / tests that need the high-level library
API rather than a raw [`sea_orm::DatabaseConnection`](https://docs.rs/sea_orm/latest/sea_orm/database/db_connection/struct.DatabaseConnection.html). Production guests use [`open`](../bookclerk_plugin_database_sqlite/sqlite.md#open).

#### Arguments

* `path` - Absolute path to the SQLite database file.

#### Errors

Propagates errors from [`open`](../bookclerk_plugin_database_sqlite/sqlite.md#open) or host schema application.

### open_store_memory

```rust
pub async fn open_store_memory() -> Result<LibraryStore>
```

Opens an in-memory `LibraryStore` for tests.

#### Errors

Propagates errors from [`open_memory`](../bookclerk_plugin_database_sqlite/sqlite.md#open_memory).
