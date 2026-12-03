# bookclerk_plugin_database_d1::units

D1 read views and staged restore units (`AdapterDatabaseSession`
unit-handle methods).

D1 has no interactive transactions, so neither handle holds one:

- A **staged unit** is a new, empty D1 database created beside the live
  one, in the same jurisdiction. Every batch on it commits on its own
  through the D1 batch API. Committing changes nothing on Cloudflare: the
  handle names the new database (`replacesInPlace = false`) and the host
  repoints the library or binding at it. Discarding deletes it.
- A **read view** is a consistent export of the live database loaded into
  a local SQLite file; see [`crate::export`](export.md).

The host never sees the API token or the database UUIDs it does not need:
a commit returns the new database's UUID for the library unit (it goes in
`[database.d1].database_id`) and its name for a binding (bindings are
resolved by name).

| Item | Kind | Summary |
| --- | --- | --- |
| [`open_staged_unit`](#open_staged_unit) | function | Creates a staged D1 database beside `live` and registers it. |
| [`execute_on_staged`](#execute_on_staged) | function | Runs one atomic batch on a staged unit, or `None` when `id` is not one. |
| [`export_staged_identity`](#export_staged_identity) | function | Identity high-water marks of a staged unit, or `None` when `id` is not one. |
| [`import_staged_identity`](#import_staged_identity) | function | Applies identity high-water marks to a staged unit, or `None` when `id` is not one. |
| [`assert_staged_constraints`](#assert_staged_constraints) | function | Fails unless every foreign key of a staged unit holds, or `None` when `id` is not one. |
| [`commit_staged`](#commit_staged) | function | Releases a staged unit for the host to rebind to, or `None` when `id` is not one. The new database stays; the commit names it: its UUID for the library unit, its name for a binding. |
| [`close_staged`](#close_staged) | function | Deletes an uncommitted staged unit, or `None` when `id` is not one. |

## Functions

### open_staged_unit

```rust
pub async fn open_staged_unit(
    live: &D1Proxy,
    binding_name: Option<&str>,
) -> Result<DbUnitHandle, PluginError>
```

Creates a staged D1 database beside `live` and registers it.

#### Errors

Returns when the live database's jurisdiction cannot be read or the new
database cannot be created or reached.

### execute_on_staged

```rust
pub async fn execute_on_staged(
    id: &str,
    request: AdapterExecuteRequest,
) -> Option<Result<ExecuteReply, PluginError>>
```

Runs one atomic batch on a staged unit, or `None` when `id` is not one.

#### Errors

`unsupported` for anything but an atomic batch, or the batch's error.

### export_staged_identity

```rust
pub async fn export_staged_identity(
    id: &str,
) -> Option<Result<Vec<DbIdentityHighWater>, PluginError>>
```

Identity high-water marks of a staged unit, or `None` when `id` is not
one.

### import_staged_identity

```rust
pub async fn import_staged_identity(
    id: &str,
    rows: &[DbIdentityHighWater],
) -> Option<Result<(), PluginError>>
```

Applies identity high-water marks to a staged unit, or `None` when `id`
is not one.

### assert_staged_constraints

```rust
pub async fn assert_staged_constraints(id: &str) -> Option<Result<(), PluginError>>
```

Fails unless every foreign key of a staged unit holds, or `None` when
`id` is not one.

### commit_staged

```rust
pub async fn commit_staged(id: &str) -> Option<Result<StagedUnitCommit, PluginError>>
```

Releases a staged unit for the host to rebind to, or `None` when `id` is
not one. The new database stays; the commit names it: its UUID for the
library unit, its name for a binding.

### close_staged

```rust
pub async fn close_staged(id: &str) -> Option<Result<(), PluginError>>
```

Deletes an uncommitted staged unit, or `None` when `id` is not one.

The unit stays registered until D1 confirms the delete, so a failed
discard can be retried by closing the handle again; the error names the
database for an operator to delete by hand otherwise.
