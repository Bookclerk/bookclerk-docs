# bookclerk_plugin_database_sqlite::sqlite

Local SQLite engine for the database plugin (rusqlite SeaORM proxy).

| Item | Kind | Summary |
| --- | --- | --- |
| [`SqliteProxy`](#sqliteproxy) | struct | SeaORM proxy over a shared rusqlite connection. |
| [`open`](#open) | function | Opens a SQLite library file in WAL mode and returns a SeaORM proxy (no schema application). |
| [`checkpoint_open_databases`](#checkpoint_open_databases) | function | Rolls back any open transaction on each open WAL library and copies its WAL into the database file (`wal_checkpoint(TRUNCATE)`). |
| [`staged_unit_path`](#staged_unit_path) | function | Where a staged restore copy of a unit lives: a fresh file in the guest's own scratch directory (`TMPDIR`), never beside the live unit. The jailed guest has file-level grants for `library.db`, not its parent directory, so it cannot create or rename files there. |
| [`open_staged_unit`](#open_staged_unit) | function | Opens a fresh staging database at `path` for a restore. |
| [`assert_staged_constraints`](#assert_staged_constraints) | function | Fails when the staged database has a foreign-key violation or does not pass SQLite's integrity check. |
| [`replace_with_staged`](#replace_with_staged) | function | Replaces the contents of the live database at `live` with the staged database at `staged` in one destination transaction. |
| [`remove_staged_unit`](#remove_staged_unit) | function | Removes a staged restore database and its sidecars. Missing files are success. |
| [`drop_unit_files`](#drop_unit_files) | function | Deletes a SQLite binding unit and journal sidecars. Missing files are success. |
| [`open_memory`](#open_memory) | function | Opens an in-memory SQLite database, applies host schema, and returns a SeaORM proxy. |
| [`open_memory_unmigrated`](#open_memory_unmigrated) | function | Opens in-memory SQLite without applying schema (guest-shaped connect). |
| [`open_store`](#open_store) | function | Opens SQLite at `path`, applies host schema, and wraps it as a `LibraryStore`. |
| [`open_store_memory`](#open_store_memory) | function | Opens an in-memory `LibraryStore` for tests. |

## Structs

### SqliteProxy

```rust
pub struct SqliteProxy {
    /* private fields */
}
```

SeaORM proxy over a shared rusqlite connection.

#### SqliteProxy::new

```rust
pub fn new(conn: Connection) -> Result<Self>
```

Wraps an already-opened rusqlite connection for SeaORM proxy queries.

Call after the host applies schema (see [`open`](#open) / [`open_memory`](#open_memory)).

##### Errors

Returns when this connection refuses the query-deadline progress
handler. rusqlite 0.38+ returns that error when the handle is not owned
by this [`Connection`](https://docs.rs/rusqlite/latest/rusqlite/struct.Connection.html), which would leave statements without a deadline.

Implements: `Debug`, `ProxyDatabaseTrait`

## Functions

### open

```rust
pub async fn open(path: &Path) -> Result<DatabaseConnection, DbErr>
```

Opens a SQLite library file in WAL mode and returns a SeaORM proxy (no
schema application).

One writer connection runs transactions and writes; a small pool of
`query_only` reader connections serves autocommit reads from their own
WAL snapshots, so reads do not queue behind an open write transaction.
A file still in rollback mode first has any hot journal rolled back
under EXCLUSIVE locking, then switches to WAL. Every connection
goes through the truncating VFS, so the switch and the final checkpoint
at close never unlink a sidecar the jail cannot delete.

When the file system cannot hold a WAL (SQLite keeps the old mode), the
library stays on its rollback journal with the writer alone, and a
warning says so.

The host applies DDL after `openSession` + capability negotiation.

#### Errors

Returns [`DbErr`](https://docs.rs/sea_orm/latest/sea_orm/error/enum.DbErr.html) when the parent directory cannot be created, the file
cannot be opened or recovered, the read pool cannot be opened, the
query-deadline handler cannot be installed, or the SeaORM proxy cannot
connect.

### checkpoint_open_databases

```rust
pub fn checkpoint_open_databases() -> usize
```

Rolls back any open transaction on each open WAL library and copies its
WAL into the database file (`wal_checkpoint(TRUNCATE)`).

The guest calls this when it is told to stop (SIGTERM), before exiting,
so committed pages do not stay only in `-wal`. A transaction still open
at that point was never committed; rolling it back is what the process
exit would do. Waits for a statement already running on a writer to
finish. A checkpoint that cannot complete (a reader still holds a
snapshot) is logged and left for the next open, which replays the WAL.

#### Returns

How many databases were fully checkpointed.

### staged_unit_path

```rust
pub fn staged_unit_path() -> PathBuf
```

Where a staged restore copy of a unit lives: a fresh file in the guest's
own scratch directory (`TMPDIR`), never beside the live unit. The jailed
guest has file-level grants for `library.db`, not its parent directory,
so it cannot create or rename files there.

### open_staged_unit

```rust
pub async fn open_staged_unit(path: &Path) -> Result<DatabaseConnection, DbErr>
```

Opens a fresh staging database at `path` for a restore.

Foreign keys are not enforced while rows load (tables arrive in dependency
order, but rows inside one table may reference each other);
[`assert_staged_constraints`](#assert_staged_constraints) checks them all before the swap.

#### Errors

Returns when `path` already exists or the database cannot be opened.

### assert_staged_constraints

```rust
pub async fn assert_staged_constraints(conn: &DatabaseConnection) -> Result<(), DbErr>
```

Fails when the staged database has a foreign-key violation or does not
pass SQLite's integrity check.

#### Errors

Returns a message naming the first violating table, or the engine error.

### replace_with_staged

```rust
pub fn replace_with_staged(staged: &Path, live: &Path) -> Result<(), DbErr>
```

Replaces the contents of the live database at `live` with the staged
database at `staged` in one destination transaction.

SQLite's online backup copies every page in a single step while it holds
the live database's write lock, journaled like any other write: a crash
part-way rolls the live file back to its old contents, so readers see
either the old unit or the whole restored one. The live file is rewritten
in place (no rename), which is all the jailed guest's file-level grants
allow. Other connections to `live` see the new contents on their next
statement.

#### Errors

Returns when either file cannot be opened, the live database stays locked
past the busy timeout, or the copy fails; the live file is then unchanged.

### remove_staged_unit

```rust
pub fn remove_staged_unit(path: &Path) -> Result<(), DbErr>
```

Removes a staged restore database and its sidecars. Missing files are
success.

#### Errors

Returns when a file exists but cannot be removed.

### drop_unit_files

```rust
pub fn drop_unit_files(unit_ref: &str) -> Result<(), DbErr>
```

Deletes a SQLite binding unit and journal sidecars. Missing files are success.

Called from the sqlite adapter's `Database.dropUnit` implementation so the
host does not link this crate to unlink plugin-database files.

#### Errors

Returns when a sidecar exists but cannot be removed.

### open_memory

```rust
pub async fn open_memory() -> Result<DatabaseConnection>
```

Opens an in-memory SQLite database, applies host schema, and returns a SeaORM proxy.

Intended for unit tests and dry-run paths (no durable file). Version
selection lives in [`bookclerk_library::apply_host_schema`](../bookclerk_library/README.md#apply_host_schema).

#### Errors

Returns [`bookclerk_library::LibraryError`](../bookclerk_library/README.md#libraryerror) when the SeaORM proxy or host schema fails.

### open_memory_unmigrated

```rust
pub async fn open_memory_unmigrated() -> Result<DatabaseConnection, DbErr>
```

Opens in-memory SQLite without applying schema (guest-shaped connect).

#### Errors

Returns [`DbErr`](https://docs.rs/sea_orm/latest/sea_orm/error/enum.DbErr.html) when the in-memory database cannot be opened, the
query-deadline handler cannot be installed, or the SeaORM proxy fails.

### open_store

```rust
pub async fn open_store(path: &Path) -> Result<LibraryStore>
```

Opens SQLite at `path`, applies host schema, and wraps it as a [`LibraryStore`](../bookclerk_library/README.md#librarystore).

Prefer this entry point from CLI / tests that need the high-level library
API rather than a raw [`DatabaseConnection`](https://docs.rs/sea_orm/latest/sea_orm/database/db_connection/struct.DatabaseConnection.html). Production guests use [`open`](#open).

#### Arguments

* `path` - Absolute path to the SQLite database file.

#### Errors

Propagates errors from [`open`](#open) or host schema application.

### open_store_memory

```rust
pub async fn open_store_memory() -> Result<LibraryStore>
```

Opens an in-memory [`LibraryStore`](../bookclerk_library/README.md#librarystore) for tests.

#### Errors

Propagates errors from [`open_memory`](#open_memory).
