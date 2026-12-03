# bookclerk_plugin_database_d1::export

D1 read views: a consistent export of the live database, loaded into a
local SQLite file.

D1 has no read transaction a backup can hold across calls, so a read
view is built from D1's own export instead:

1. [`crate::d1::export_database`](d1.md#export_database) asks D1 for an export, which reads at
   one bookmark and blocks other queries while it runs, and returns a
   presigned link to the SQL dump on the R2 export host.
2. [`crate::d1::download_export`](d1.md#download_export) downloads the dump.
3. [`crate::dump::load_dump`](dump.md#load_dump) loads it into a new SQLite file under the
   guest's temporary folder, refusing any action a D1 export never takes.
4. The file is opened like the SQLite adapter's own units and registered
   as a read view with [`bookclerk_db_guest::guest_open_read_view`](../bookclerk_db_guest/README.md#guest_open_read_view), so
   capture reads it through the same handle calls as on SQLite.

Closing the view deletes the file.

| Item | Kind | Summary |
| --- | --- | --- |
| [`open_read_view`](#open_read_view) | function | Exports the live database behind `live`, loads it locally and registers it as a read view. |
| [`open_view_from_dump`](#open_view_from_dump) | function | Loads an export `dump` into a new local file and registers it as a read view. |
| [`is_read_view`](#is_read_view) | function | Whether `id` names one of this guest's read views. |
| [`close_read_view`](#close_read_view) | function | Closes the read view `id` and deletes its file, or `None` when `id` is not one. |

## Functions

### open_read_view

```rust
pub async fn open_read_view(live: &D1Proxy) -> Result<DbUnitHandle, PluginError>
```

Exports the live database behind `live`, loads it locally and registers
it as a read view.

#### Errors

Returns when the export, download or load fails; nothing is left behind.

### open_view_from_dump

```rust
pub async fn open_view_from_dump(dump: String) -> Result<DbUnitHandle, PluginError>
```

Loads an export `dump` into a new local file and registers it as a read
view.

#### Errors

Returns when the dump is refused or does not load; nothing is left
behind.

### is_read_view

```rust
pub async fn is_read_view(id: &str) -> bool
```

Whether `id` names one of this guest's read views.

### close_read_view

```rust
pub async fn close_read_view(id: &str) -> Option<Result<(), PluginError>>
```

Closes the read view `id` and deletes its file, or `None` when `id` is
not one.

A file that cannot be deleted is reported and stays registered, so a
later close of the same id retries the delete. The handle is closed only
once, so an error closing it is reported with the first close even when
the delete fails too.
