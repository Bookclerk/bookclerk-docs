# bookclerk_db_guest

First-party database guest internals (SeaORM session workers).

Third-party database plugin authors should depend on
[`bookclerk_plugin_sdk::database_adapter`](../../../plugins/sdk/rust/database_adapter/README.md) only. Platform SQLite / Postgres /
D1 guests use this crate for host-mediated session and transaction workers.

| Item | Kind | Summary |
| --- | --- | --- |
| [`StagedUnit`](#stagedunit) | trait | A fresh database an adapter created for a restore, beside the live unit. |
| [`BoundGuestHostAdapterSession`](#boundguesthostadaptersession) | struct | Host-private envelope session bound to one dedicated connection (named bindings). |
| [`GuestHostAdapterSession`](#guesthostadaptersession) | struct | Host-private envelope session on the shared library connection. |
| [`ConnectionLanes`](#connectionlanes) | struct | Lanes of one dedicated PostgreSQL connection (a plugin database binding), shared by every session the adapter opens on it. |
| [`LanePermit`](#lanepermit) | struct | A held lane of a `ConnectionLanes` (released on drop). Empty when the connection has no lanes. |
| [`GuestStatement`](#gueststatement) | struct | SQL text, JSON-encoded binds, and optional txn id for the session worker. |
| [`SessionScope`](#sessionscope) | struct | The handles of one `AdapterDatabaseSession`: its identity and its share of the handle budget. |
| [`HandleConnection`](#handleconnection) | enum | Where a snapshot or transaction handle runs. |
| [`host_session`](#host_session) | function | Returns the default host adapter session on the shared guest connection. |
| [`host_session_in_lanes`](#host_session_in_lanes) | function | `host_session_on` whose batches take `lanes`, the lanes the adapter's own sessions on `conn` share, so the binding's batches from both paths stay within its pool. |
| [`host_session_on`](#host_session_on) | function | Host envelope session that persists guest receipts on `conn`. |
| [`inject_commit_outcome_unknown`](#inject_commit_outcome_unknown) | function | Arms the next `count` transaction-handle commits to commit for real and then answer `outcome_unknown`, as if the reply were lost. Test support for receipt reconciliation; never armed in production. |
| [`bootstrap_for`](#bootstrap_for) | function | Bootstrap metadata for an explicit connection's engine family. |
| [`capabilities_for`](#capabilities_for) | function | Advertised capabilities for an explicit connection's engine family. |
| [`guest_assert_restore_constraints`](#guest_assert_restore_constraints) | function | Assert restore constraints on the process-wide connection. |
| [`guest_assert_restore_constraints_on`](#guest_assert_restore_constraints_on) | function | Assert restore constraints on `conn`. |
| [`guest_assert_restore_constraints_on_txn`](#guest_assert_restore_constraints_on_txn) | function | Assert restore constraints on an open guest transaction. |
| [`guest_begin`](#guest_begin) | function | Begins a top-level transaction or a nested savepoint. |
| [`guest_begin_isolated`](#guest_begin_isolated) | function | Begins a top-level transaction realizing `isolation` (or a nested savepoint). |
| [`guest_begin_on`](#guest_begin_on) | function | Begins a top-level transaction on an explicit connection (plugin bindings). |
| [`guest_begin_on_isolated`](#guest_begin_on_isolated) | function | `guest_begin_on` with an explicit isolation requirement. |
| [`guest_bootstrap`](#guest_bootstrap) | function | Bootstrap-only SeaORM proxy metadata for the connected engine. |
| [`guest_capabilities`](#guest_capabilities) | function | Typed `AdapterDatabaseSession.capabilities` for the connected engine. |
| [`guest_commit`](#guest_commit) | function | Commits a transaction previously returned by `guest_begin`. |
| [`guest_connection`](#guest_connection) | function | The shared library connection `set_connection` installed, for adapter work outside the typed execute path (a staged restore's swap). |
| [`guest_drop_user_relations`](#guest_drop_user_relations) | function | Drop relations on the process-wide connection. |
| [`guest_drop_user_relations_on`](#guest_drop_user_relations_on) | function | Drop relations on `conn`. |
| [`guest_drop_user_relations_on_txn`](#guest_drop_user_relations_on_txn) | function | Drop relations on an open guest transaction. |
| [`guest_execute`](#guest_execute) | function | Runs a mutating SQL statement through the guest database bridge. |
| [`guest_execute_atomic`](#guest_execute_atomic) | function | Typed `AdapterDatabaseSession.execute` on the shared library connection. |
| [`guest_execute_atomic_on`](#guest_execute_atomic_on) | function | Typed `execute` on an explicit connection (per-binding sessions). |
| [`guest_execute_atomic_on_library`](#guest_execute_atomic_on_library) | function | Typed `execute` on an explicit connection that holds a host library unit (a staged library restore): statements type against the host bookkeeping schema as on the shared library connection, without the process-wide writer gate (the staged database is private to the restore). |
| [`guest_execute_atomic_on_txn`](#guest_execute_atomic_on_txn) | function | Typed `Transaction.executeAtomic` on an already-open guest transaction. |
| [`guest_execute_request`](#guest_execute_request) | function | First-party adapter execute: proofs required (`require_stamped=true`). |
| [`guest_execute_request_on`](#guest_execute_request_on) | function | First-party adapter execute on an explicit connection. |
| [`guest_execute_streamed_request`](#guest_execute_streamed_request) | function | `guest_execute_atomic` answered as a streamed reply. |
| [`guest_execute_streamed_request_holding`](#guest_execute_streamed_request_holding) | function | `guest_execute_streamed_request_on` that keeps `hold` (such as the lease that keeps `conn`'s pool open, and its lane) until a streamed read's transaction has ended, rather than only until the stream opens. |
| [`guest_execute_streamed_request_on`](#guest_execute_streamed_request_on) | function | `guest_execute_atomic_on` answered as a streamed reply (per-binding sessions); reads stream and other batches are framed after their commit, as in `guest_execute_streamed_request`. |
| [`guest_export_identity`](#guest_export_identity) | function | Identity high-water on the process-wide connection. |
| [`guest_export_identity_on`](#guest_export_identity_on) | function | Identity high-water on `conn`. |
| [`guest_export_identity_on_txn`](#guest_export_identity_on_txn) | function | Identity high-water on an open guest transaction. |
| [`guest_import_identity`](#guest_import_identity) | function | Restore identity on the process-wide connection. |
| [`guest_import_identity_on`](#guest_import_identity_on) | function | Restore identity on `conn`. |
| [`guest_import_identity_on_txn`](#guest_import_identity_on_txn) | function | Restore identity on an open guest transaction. |
| [`guest_list_user_relations`](#guest_list_user_relations) | function | User-visible relations on the process-wide connection. |
| [`guest_list_user_relations_on`](#guest_list_user_relations_on) | function | User-visible relations on `conn`. |
| [`guest_list_user_relations_on_txn`](#guest_list_user_relations_on_txn) | function | User-visible relations on an open guest transaction. |
| [`guest_ping`](#guest_ping) | function | Issues a guest `db.ping` RPC against the process-local SeaORM connection. |
| [`guest_prepare_unit_restore`](#guest_prepare_unit_restore) | function | Prepare restore on the process-wide connection. |
| [`guest_prepare_unit_restore_on`](#guest_prepare_unit_restore_on) | function | Prepare restore on `conn`. |
| [`guest_prepare_unit_restore_on_txn`](#guest_prepare_unit_restore_on_txn) | function | Prepare restore on an open guest transaction. |
| [`guest_query`](#guest_query) | function | Runs a read-only SQL query through the guest database bridge. |
| [`guest_query_page`](#guest_query_page) | function | Runs a read-only statement and returns one bounded page (`limit + 1` fetch). |
| [`guest_rollback`](#guest_rollback) | function | Rolls back a transaction previously returned by `guest_begin`. |
| [`row_to_dto`](#row_to_dto) | function | Projects one SeaORM query row into a `GuestRow` (integration tests). |
| [`set_connection`](#set_connection) | function | Store the opened engine connection for subsequent ping/query/execute calls. |
| [`guest_sql`](#guest_sql) | function | Builds a `GuestStatement` for plain SQL without binds. |
| [`guest_assert_handle_constraints`](#guest_assert_handle_constraints) | function | Fails unless every constraint of the staged unit holds. |
| [`guest_begin_transaction`](#guest_begin_transaction) | function | Opens a `beginTransaction` handle: a serializable read-write transaction on one connection, rolled back by the adapter when its lifetime passes before commit is sent. |
| [`guest_close_handle`](#guest_close_handle) | function | Releases a read view or snapshot, rolls a transaction back, or discards an uncommitted staged unit. Unknown, expired, already-closed and other sessions' ids are success (and leave another session's handle alone). |
| [`guest_commit_staged_unit`](#guest_commit_staged_unit) | function | Swaps a staged unit in and closes its handle. |
| [`guest_commit_transaction`](#guest_commit_transaction) | function | Commits a transaction handle and closes it. |
| [`guest_execute_on_handle`](#guest_execute_on_handle) | function | Runs one atomic batch on a handle. |
| [`guest_export_handle_identity`](#guest_export_handle_identity) | function | Identity high-water marks as the handle sees them. |
| [`guest_import_handle_identity`](#guest_import_handle_identity) | function | Applies identity high-water marks to a staged unit. |
| [`guest_open_read_view`](#guest_open_read_view) | function | Opens a consistent, read-only backup view: the shared library connection when `conn` is `None`, otherwise the given binding connection. |
| [`guest_open_read_view_in_lanes`](#guest_open_read_view_in_lanes) | function | `guest_open_read_view` on a binding's dedicated connection, holding one of `lanes` while the view is open so the binding's batches and its views never need more connections than its pool has. |
| [`guest_open_snapshot`](#guest_open_snapshot) | function | Opens an `openSnapshot` handle: one point in time fixed before this returns, `SELECT` only, ended by the adapter when its lifetime passes. |
| [`guest_register_staged_unit`](#guest_register_staged_unit) | function | Registers a staged unit the adapter just created. |
| [`guest_rollback_transaction`](#guest_rollback_transaction) | function | Rolls a transaction handle back and closes it. Unknown, expired or already-closed handles are success. |
| [`VIEW_LANE_WAIT`](#view_lane_wait) | constant | Longest a backup read view waits for a lane before it fails with `unavailable`. |

## Traits

### StagedUnit

```rust
pub trait StagedUnit: Send + Sync {
    fn connection(&self) -> &DatabaseConnection;
    fn is_library(&self) -> bool;
    fn assert_constraints<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<(), PluginError>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn commit<'async_trait>(
        self: Box<Self>,
    ) -> Pin<Box<dyn Future<Output = Result<StagedUnitCommit, PluginError>> + Send + 'async_trait>>
    where
        Self: 'async_trait,;
    fn discard<'async_trait>(
        self: Box<Self>,
    ) -> Pin<Box<dyn Future<Output = Result<(), PluginError>> + Send + 'async_trait>>
    where
        Self: 'async_trait,;
}
```

A fresh database an adapter created for a restore, beside the live unit.

#### StagedUnit::connection

```rust
fn connection(&self) -> &DatabaseConnection
```

Connection to the staged database. Batches on it commit on their own.

#### StagedUnit::is_library

```rust
fn is_library(&self) -> bool
```

True when this is the host library unit (statements type against the
host bookkeeping schema), false for a plugin database binding.

#### StagedUnit::assert_constraints

```rust
fn assert_constraints<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<(), PluginError>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Fails unless every constraint of the staged database holds.

##### Errors

`conflict` naming a violated constraint, or the engine's error.

#### StagedUnit::commit

```rust
fn commit<'async_trait>(
    self: Box<Self>,
) -> Pin<Box<dyn Future<Output = Result<StagedUnitCommit, PluginError>> + Send + 'async_trait>>
where
    Self: 'async_trait,
```

Atomically makes the staged database the live unit, then releases the
staged resources. Afterwards either the whole staged database is live
or the old unit still is.

##### Errors

Fails when the swap cannot be made; the live unit is then unchanged.

#### StagedUnit::discard

```rust
fn discard<'async_trait>(
    self: Box<Self>,
) -> Pin<Box<dyn Future<Output = Result<(), PluginError>> + Send + 'async_trait>>
where
    Self: 'async_trait,
```

Drops the staged database without touching the live unit.

##### Errors

Fails when the staged resources cannot be released.

## Structs

### BoundGuestHostAdapterSession

```rust
pub struct BoundGuestHostAdapterSession {
    /* private fields */
}
```

Host-private envelope session bound to one dedicated connection (named bindings).

Implements: `HostAdapterDatabaseSession`

### GuestHostAdapterSession

```rust
pub struct GuestHostAdapterSession;
```

Host-private envelope session on the shared library connection.

Implements: `HostAdapterDatabaseSession`

### ConnectionLanes

```rust
pub struct ConnectionLanes {
    /* private fields */
}
```

Lanes of one dedicated PostgreSQL connection (a plugin database
binding), shared by every session the adapter opens on it.

A binding's batches no longer queue behind each other in the host, so
they take a lane here exactly as library batches do: one per connection of
the binding's pool, each batch needing only the connection it runs on. Other engines get no lanes
(their bindings keep their own rules).

#### ConnectionLanes::for_connection

```rust
pub fn for_connection(conn: &DatabaseConnection) -> Self
```

Lanes sized to `conn`'s pool when it is PostgreSQL, none otherwise.

#### ConnectionLanes::enter

```rust
pub async fn enter(&self, deadline_unix_ms: u64) -> Result<LanePermit, PluginError>
```

Takes a lane, waiting no longer than the request's deadline.

##### Arguments

* `deadline_unix_ms` - The request's deadline in Unix milliseconds
  (`0` = none).

##### Errors

`deadline_exceeded` when the deadline passes before a lane frees up
(the request never reaches the database).

#### ConnectionLanes::enter_for_view

```rust
pub async fn enter_for_view(&self) -> Result<LanePermit, PluginError>
```

Takes a lane for a backup read view, waiting at most
[`VIEW_LANE_WAIT`](#view_lane_wait).

A view has no request deadline, and only another view's close frees
a lane that views hold, so the wait is bounded rather than open-ended.

##### Errors

`unavailable` when no lane frees up in time.

Implements: `Clone`, `Debug`, `Default`

### LanePermit

```rust
pub struct LanePermit {
    /* private fields */
}
```

A held lane of a [`ConnectionLanes`](#connectionlanes) (released on drop). Empty when the
connection has no lanes.

Implements: `Debug`

### GuestStatement

```rust
pub struct GuestStatement {
    pub sql: String,
    pub values: Vec<Value>,
    pub txn_id: Option<String>,
}
```

SQL text, JSON-encoded binds, and optional txn id for the session worker.

**Fields**

- `sql`: SQL text with positional placeholders.
- `values`: Ordered bind values (JSON encoding for typed nulls and bytes).
- `txn_id`: Active guest transaction id, if any.

Implements: `Clone`, `Debug`

### SessionScope

```rust
pub struct SessionScope {
    /* private fields */
}
```

The handles of one `AdapterDatabaseSession`: its identity and its share
of the handle budget.

Create one per session the adapter hands out and pass it to every handle
call of that session. Dropping it (the session's capability was released)
rolls back and closes every handle the session still holds.

#### SessionScope::new

```rust
pub fn new() -> Self
```

A new, empty scope with a fresh random key.

#### SessionScope::close

```rust
pub async fn close(&self)
```

Closes the session explicitly (`AdapterDatabaseSession.close`): no
new snapshot or transaction opens, calls on its handles answer
`not_found`, and every handle it still holds is rolled back or
discarded now rather than when the capability is released.
Closing twice is a no-op.

#### SessionScope::is_closed

```rust
pub fn is_closed(&self) -> bool
```

Whether [`Self::close`](#sessionscopeclose) ran.

#### SessionScope::ensure_open

```rust
pub fn ensure_open(&self) -> Result<(), PluginError>
```

Refuses a call on a session that [`Self::close`](#sessionscopeclose) released, as the
ABI's `close` requires ("further calls fail").

##### Errors

`invalid_params` once the session is closed.

Implements: `Debug`, `Default`, `Drop`

## Enums

### HandleConnection

```rust
pub enum HandleConnection<'a> {
    Library,
    Binding(&'a DatabaseConnection, &'a ConnectionLanes),
}
```

Where a snapshot or transaction handle runs.

**Variants**

- `Library`: The shared library connection.
- `Binding`: A binding's dedicated connection and its lanes.

Implements: `Clone`, `Copy`

## Functions

### host_session

```rust
pub fn host_session() -> GuestHostAdapterSession
```

Returns the default host adapter session on the shared guest connection.

### host_session_in_lanes

```rust
pub fn host_session_in_lanes(
    conn: DatabaseConnection,
    lanes: ConnectionLanes,
) -> BoundGuestHostAdapterSession
```

[`host_session_on`](#host_session_on) whose batches take `lanes`, the lanes the adapter's
own sessions on `conn` share, so the binding's batches from both paths
stay within its pool.

### host_session_on

```rust
pub fn host_session_on(conn: DatabaseConnection) -> BoundGuestHostAdapterSession
```

Host envelope session that persists guest receipts on `conn`.

### inject_commit_outcome_unknown

```rust
pub fn inject_commit_outcome_unknown(count: u32)
```

Arms the next `count` transaction-handle commits to commit for real and
then answer `outcome_unknown`, as if the reply were lost. Test support
for receipt reconciliation; never armed in production.

### bootstrap_for

```rust
pub fn bootstrap_for(conn: &DatabaseConnection) -> DbBootstrap
```

Bootstrap metadata for an explicit connection's engine family.

### capabilities_for

```rust
pub fn capabilities_for(conn: &DatabaseConnection) -> DbCapabilities
```

Advertised capabilities for an explicit connection's engine family.

### guest_assert_restore_constraints

```rust
pub async fn guest_assert_restore_constraints() -> Result<(), String>
```

Assert restore constraints on the process-wide connection.

#### Errors

Returns when not connected or FK violations remain.

### guest_assert_restore_constraints_on

```rust
pub async fn guest_assert_restore_constraints_on(
    conn: &DatabaseConnection,
) -> Result<(), String>
```

Assert restore constraints on `conn`.

#### Errors

Returns when FK violations remain.

### guest_assert_restore_constraints_on_txn

```rust
pub async fn guest_assert_restore_constraints_on_txn(txn_id: String) -> Result<(), String>
```

Assert restore constraints on an open guest transaction.

#### Errors

Returns when the txn id is unknown or FK violations remain.

### guest_begin

```rust
pub async fn guest_begin(parent_txn_id: Option<String>) -> Result<String, String>
```

Begins a top-level transaction or a nested savepoint.

A top-level begin holds the library permit for the transaction's whole
life: on SQLite it waits until no other transaction is open, on
PostgreSQL it takes one lane. Nested begins run on the parent worker task.

#### Arguments

* `parent_txn_id` - Existing txn id to nest under; `None` for top-level.

#### Returns

Opaque txn id the host must attach to subsequent statements.

#### Errors

Returns an error string when not connected, the parent is unknown, or the
engine rejects `BEGIN`.

### guest_begin_isolated

```rust
pub async fn guest_begin_isolated(
    parent_txn_id: Option<String>,
    isolation: IsolationReq,
) -> Result<String, String>
```

Begins a top-level transaction realizing `isolation` (or a nested savepoint).

#### Errors

Returns an error string when not connected, the parent is unknown, or the
engine rejects `BEGIN`.

### guest_begin_on

```rust
pub async fn guest_begin_on(conn: DatabaseConnection) -> Result<String, String>
```

Begins a top-level transaction on an explicit connection (plugin bindings).

Does not take the process-wide library writer gate; each binding connection
is independent.

#### Errors

Returns an error string when begin fails.

### guest_begin_on_isolated

```rust
pub async fn guest_begin_on_isolated(
    conn: DatabaseConnection,
    isolation: IsolationReq,
) -> Result<String, String>
```

[`guest_begin_on`](#guest_begin_on) with an explicit isolation requirement.

#### Errors

Returns an error string when begin fails.

### guest_bootstrap

```rust
pub async fn guest_bootstrap() -> Result<DbBootstrap, PluginError>
```

Bootstrap-only SeaORM proxy metadata for the connected engine.

#### Errors

Returns when no connection has been opened.

### guest_capabilities

```rust
pub async fn guest_capabilities() -> Result<DbCapabilities, PluginError>
```

Typed `AdapterDatabaseSession.capabilities` for the connected engine.

#### Errors

Returns when no connection has been opened.

### guest_commit

```rust
pub async fn guest_commit(txn_id: String) -> Result<(), String>
```

Commits a transaction previously returned by [`guest_begin`](#guest_begin).

#### Arguments

* `txn_id` - Id from [`guest_begin`](#guest_begin).

#### Errors

Returns an error string when the id is unknown or the engine rejects commit.

### guest_connection

```rust
pub async fn guest_connection() -> Result<DatabaseConnection, String>
```

The shared library connection [`set_connection`](#set_connection) installed, for adapter
work outside the typed execute path (a staged restore's swap).

#### Errors

Returns an error string when no connection is open.

### guest_drop_user_relations

```rust
pub async fn guest_drop_user_relations(names: &[String]) -> Result<(), String>
```

Drop relations on the process-wide connection.

#### Errors

Returns when not connected or a drop fails.

### guest_drop_user_relations_on

```rust
pub async fn guest_drop_user_relations_on(
    conn: &DatabaseConnection,
    names: &[String],
) -> Result<(), String>
```

Drop relations on `conn`.

#### Errors

Returns when a drop fails.

### guest_drop_user_relations_on_txn

```rust
pub async fn guest_drop_user_relations_on_txn(
    txn_id: String,
    names: Vec<String>,
) -> Result<(), String>
```

Drop relations on an open guest transaction.

#### Errors

Returns when the txn id is unknown or a drop fails.

### guest_execute

```rust
pub async fn guest_execute(dto: GuestStatement) -> Result<GuestExecResult, String>
```

Runs a mutating SQL statement through the guest database bridge.

#### Arguments

* `dto` - RPC statement DTO from the host bridge.

#### Returns

Last-insert id and rows-affected in a `GuestExecResult`.

#### Errors

Returns an error string when not connected or the engine rejects the statement.

### guest_execute_atomic

```rust
pub async fn guest_execute_atomic(
    envelope: AdapterExecuteRequest,
) -> Result<ExecuteReply, PluginError>
```

Typed `AdapterDatabaseSession.execute` on the shared library connection.

Proofs are required. The guest encodes [`ExecuteReply`](../bookclerk_plugin_abi_sql/db_execute.md#executereply) before COMMIT;
post-commit failures are classified as `unavailable`.

#### Errors

Returns when no connection is open, proofs are missing, isolation is
unsupported, or the engine rejects the work.

### guest_execute_atomic_on

```rust
pub async fn guest_execute_atomic_on(
    conn: &DatabaseConnection,
    envelope: AdapterExecuteRequest,
) -> Result<ExecuteReply, PluginError>
```

Typed `execute` on an explicit connection (per-binding sessions).

Unlike [`guest_execute_atomic`](#guest_execute_atomic), no process-wide writer gate applies:
plugin database bindings are independent databases, so their transactions
never interleave with the shared library connection. A batch that only
reads (every statement a `SELECT` returning rows, no guest receipt)
runs on the binding file's read connections, beside its writer.

#### Errors

Returns when the engine rejects the work.

### guest_execute_atomic_on_library

```rust
pub async fn guest_execute_atomic_on_library(
    conn: &DatabaseConnection,
    envelope: AdapterExecuteRequest,
) -> Result<ExecuteReply, PluginError>
```

Typed `execute` on an explicit connection that holds a host library unit
(a staged library restore): statements type against the host bookkeeping
schema as on the shared library connection, without the process-wide
writer gate (the staged database is private to the restore).

#### Errors

Returns when the engine rejects the work.

### guest_execute_atomic_on_txn

```rust
pub async fn guest_execute_atomic_on_txn(
    txn_id: String,
    request: AdapterExecuteRequest,
) -> Result<ExecuteReply, PluginError>
```

Typed `Transaction.executeAtomic` on an already-open guest transaction.

Does not BEGIN or COMMIT. The host still owns commit/rollback.

#### Errors

Returns when the txn id is unknown or the engine rejects the work.

### guest_execute_request

```rust
pub async fn guest_execute_request(
    request: AdapterExecuteRequest,
) -> Result<ExecuteReply, PluginError>
```

First-party adapter execute: proofs required (`require_stamped=true`).

#### Errors

Returns when no connection is open, proofs are missing, or the engine
rejects the work.

### guest_execute_request_on

```rust
pub async fn guest_execute_request_on(
    conn: &DatabaseConnection,
    request: AdapterExecuteRequest,
) -> Result<ExecuteReply, PluginError>
```

First-party adapter execute on an explicit connection.

#### Errors

Returns when proofs are missing or the engine rejects the work.

### guest_execute_streamed_request

```rust
pub async fn guest_execute_streamed_request(
    envelope: AdapterExecuteRequest,
) -> Result<ExecuteStream, PluginError>
```

[`guest_execute_atomic`](#guest_execute_atomic) answered as a streamed reply.

A batch that only reads ([`bookclerk_db_exec::streams_incrementally`](../bookclerk_db_exec/README.md#streams_incrementally))
streams: its rows go out as the engine produces them, a page at a time,
through a channel of a few frames, so the guest holds about one page
whatever the result's size. Any other
batch runs to its commit first and is then framed whole, under the
process-wide buffered budget (`GUEST_BUFFERED_STREAM_BYTES`), so a
write never reports a result before it committed.

#### Errors

Returns `unsupported` when this engine advertises no streamed budget, and
otherwise what [`guest_execute_atomic`](#guest_execute_atomic) returns before any frame. Once
streaming, a failure is the stream's `Err` frame.

### guest_execute_streamed_request_holding

```rust
pub async fn guest_execute_streamed_request_holding<H: Send + 'static>(
    conn: &DatabaseConnection,
    envelope: AdapterExecuteRequest,
    hold: H,
) -> Result<ExecuteStream, PluginError>
```

[`guest_execute_streamed_request_on`](#guest_execute_streamed_request_on) that keeps `hold` (such as the
lease that keeps `conn`'s pool open, and its lane) until a streamed
read's transaction has ended, rather than only until the stream opens.

#### Errors

As [`guest_execute_streamed_request_on`](#guest_execute_streamed_request_on).

### guest_execute_streamed_request_on

```rust
pub async fn guest_execute_streamed_request_on(
    conn: &DatabaseConnection,
    envelope: AdapterExecuteRequest,
) -> Result<ExecuteStream, PluginError>
```

[`guest_execute_atomic_on`](#guest_execute_atomic_on) answered as a streamed reply (per-binding
sessions); reads stream and other batches are framed after their commit,
as in [`guest_execute_streamed_request`](#guest_execute_streamed_request).

#### Errors

Returns `unsupported` when this engine advertises no streamed budget, and
otherwise what [`guest_execute_atomic_on`](#guest_execute_atomic_on) returns before any frame.

### guest_export_identity

```rust
pub async fn guest_export_identity() -> Result<Vec<DbIdentityHighWater>, String>
```

Identity high-water on the process-wide connection.

#### Errors

Returns when not connected or a catalog query fails.

### guest_export_identity_on

```rust
pub async fn guest_export_identity_on(
    conn: &DatabaseConnection,
) -> Result<Vec<DbIdentityHighWater>, String>
```

Identity high-water on `conn`.

#### Errors

Returns when a catalog query fails.

### guest_export_identity_on_txn

```rust
pub async fn guest_export_identity_on_txn(
    txn_id: String,
) -> Result<Vec<DbIdentityHighWater>, String>
```

Identity high-water on an open guest transaction.

#### Errors

Returns when the txn id is unknown or a catalog query fails.

### guest_import_identity

```rust
pub async fn guest_import_identity(rows: &[DbIdentityHighWater]) -> Result<(), String>
```

Restore identity on the process-wide connection.

#### Errors

Returns when not connected or a catalog write fails.

### guest_import_identity_on

```rust
pub async fn guest_import_identity_on(
    conn: &DatabaseConnection,
    rows: &[DbIdentityHighWater],
) -> Result<(), String>
```

Restore identity on `conn`.

#### Errors

Returns when a catalog write fails.

### guest_import_identity_on_txn

```rust
pub async fn guest_import_identity_on_txn(
    txn_id: String,
    rows: Vec<DbIdentityHighWater>,
) -> Result<(), String>
```

Restore identity on an open guest transaction.

#### Errors

Returns when the txn id is unknown or a catalog write fails.

### guest_list_user_relations

```rust
pub async fn guest_list_user_relations() -> Result<Vec<String>, String>
```

User-visible relations on the process-wide connection.

#### Errors

Returns when not connected or the catalog probe fails.

### guest_list_user_relations_on

```rust
pub async fn guest_list_user_relations_on(
    conn: &DatabaseConnection,
) -> Result<Vec<String>, String>
```

User-visible relations on `conn`.

#### Errors

Returns when the catalog probe fails.

### guest_list_user_relations_on_txn

```rust
pub async fn guest_list_user_relations_on_txn(
    txn_id: String,
) -> Result<Vec<String>, String>
```

User-visible relations on an open guest transaction.

#### Errors

Returns when the txn id is unknown or the catalog probe fails.

### guest_ping

```rust
pub async fn guest_ping() -> Result<(), String>
```

Issues a guest `db.ping` RPC against the process-local SeaORM connection.

#### Returns

`Ok(())` when the engine responds to ping.

#### Errors

Returns an error string when [`set_connection`](#set_connection) was never called or ping fails.

### guest_prepare_unit_restore

```rust
pub async fn guest_prepare_unit_restore() -> Result<(), String>
```

Prepare restore on the process-wide connection.

#### Errors

Returns when not connected or the pragma fails.

### guest_prepare_unit_restore_on

```rust
pub async fn guest_prepare_unit_restore_on(
    conn: &DatabaseConnection,
) -> Result<(), String>
```

Prepare restore on `conn`.

#### Errors

Returns when the pragma fails.

### guest_prepare_unit_restore_on_txn

```rust
pub async fn guest_prepare_unit_restore_on_txn(txn_id: String) -> Result<(), String>
```

Prepare restore on an open guest transaction.

#### Errors

Returns when the txn id is unknown or the pragma fails.

### guest_query

```rust
pub async fn guest_query(dto: GuestStatement) -> Result<GuestQueryResult, String>
```

Runs a read-only SQL query through the guest database bridge.

#### Arguments

* `dto` - RPC statement DTO from the host bridge.

#### Returns

Query rows projected into `GuestQueryResult`.

#### Errors

Returns an error string when not connected or the engine rejects the statement.

### guest_query_page

```rust
pub async fn guest_query_page(
    dto: GuestStatement,
    cursor: &str,
    limit: u32,
) -> Result<QueryPage, String>
```

Runs a read-only statement and returns one bounded page (`limit + 1` fetch).

The adapter wraps `SELECT`/`WITH` SQL once with `LIMIT`/`OFFSET` so later
pages do not rematerialize the full result set. Data-modifying CTEs and
`FOR UPDATE`/`FOR SHARE` are rejected with a literal/comment-aware scan.
Postgres pins one transaction for create → probe → stream → drop:
autocommit pages `BEGIN` + `CREATE TEMP TABLE … ON COMMIT DROP AS` (caller
SQL once), then `pg_column_size` and an ordered select from that table.
The adapter-private `ROW_NUMBER` column reuses the temp-table UUID as a
suffix so it cannot collide with a caller alias such as `_bookclerk_page_ord`.
Guest-txn pages reuse the already-pinned `DatabaseTransaction`.
`SET TRANSACTION READ ONLY` cannot wrap this path: PostgreSQL rejects
`CREATE TABLE` in a read-only transaction. SQLite/D1 issue one
`query_all_raw`. Encoding stops at [`MAX_SCALAR_BYTES`](../bookclerk_plugin_abi/README.md#max_scalar_bytes). Cursors are parsed
as a bounded `u64` so `offset + page` cannot overflow.

Huge *server-side* expressions can still stress the engine during
materialize; the protocol bound is the decode/scalar cap.

#### Errors

Returns an error string when not connected, the cursor is invalid, the
engine rejects the statement, a row exceeds the scalar budget, or the
driver returns more than `limit + 1` rows.

### guest_rollback

```rust
pub async fn guest_rollback(txn_id: String) -> Result<(), String>
```

Rolls back a transaction previously returned by [`guest_begin`](#guest_begin).

#### Arguments

* `txn_id` - Id from [`guest_begin`](#guest_begin).

#### Errors

Returns an error string when the id is unknown or the engine rejects rollback.

### row_to_dto

```rust
pub fn row_to_dto(row: &QueryResult) -> GuestRow
```

Projects one SeaORM query row into a `GuestRow` (integration tests).

### set_connection

```rust
pub async fn set_connection(conn: DatabaseConnection)
```

Store the opened engine connection for subsequent ping/query/execute calls.

A PostgreSQL connection also sizes the library lanes to its pool (see the
module docs).

#### Arguments

* `conn` - Opened SeaORM database connection for this guest process.

### guest_sql

```rust
pub fn guest_sql(sql: impl Into<String>) -> GuestStatement
```

Builds a [`GuestStatement`](#gueststatement) for plain SQL without binds.

### guest_assert_handle_constraints

```rust
pub async fn guest_assert_handle_constraints(
    scope: &SessionScope,
    id: &str,
) -> Result<(), PluginError>
```

Fails unless every constraint of the staged unit holds.

#### Errors

`not_found` for a handle this session cannot use, `invalid_params` for
another kind, or the adapter's constraint failure.

### guest_begin_transaction

```rust
pub async fn guest_begin_transaction(
    scope: &SessionScope,
    on: HandleConnection<'_>,
    options: TransactionOptions,
) -> Result<DbUnitHandle, PluginError>
```

Opens a `beginTransaction` handle: a serializable read-write transaction
on one connection, rolled back by the adapter when its lifetime passes
before commit is sent.

#### Arguments

* `scope` - The session's handles.
* `on` - The library or a binding.
* `options` - The requested lifetime (`0` = 2 s, at most 10 s); the
  label goes to the adapter's logs only.

#### Errors

`unavailable` when the handle budget stays full, `deadline_exceeded`
when no connection or writer frees up within the lifetime, and the
engine's error when the transaction cannot begin.

### guest_close_handle

```rust
pub async fn guest_close_handle(scope: &SessionScope, id: &str) -> Result<(), PluginError>
```

Releases a read view or snapshot, rolls a transaction back, or discards
an uncommitted staged unit. Unknown, expired, already-closed and other
sessions' ids are success (and leave another session's handle alone).

#### Errors

Fails when the transaction cannot be rolled back or the staged unit
cannot be dropped.

### guest_commit_staged_unit

```rust
pub async fn guest_commit_staged_unit(
    scope: &SessionScope,
    id: &str,
) -> Result<StagedUnitCommit, PluginError>
```

Swaps a staged unit in and closes its handle.

#### Errors

`not_found` for a handle this session cannot use, `invalid_params` for
another kind (which stays open), or the adapter's swap failure.

### guest_commit_transaction

```rust
pub async fn guest_commit_transaction(
    scope: &SessionScope,
    id: &str,
) -> Result<(), PluginError>
```

Commits a transaction handle and closes it.

#### Errors

`not_found` for a handle this session cannot use, `invalid_params` for a
handle that is not a transaction, `deadline_exceeded` when its lifetime
passed before commit was sent (rolled back), and the commit outcome
otherwise: `outcome_unknown`, `transaction_aborted`, `conflict`.

### guest_execute_on_handle

```rust
pub async fn guest_execute_on_handle(
    scope: &SessionScope,
    id: &str,
    request: AdapterExecuteRequest,
) -> Result<ExecuteReply, PluginError>
```

Runs one atomic batch on a handle.

On a transaction the batch runs inside it without a commit of its own;
a batch that fails for a retryable reason (serialization failure,
deadlock, busy writer) rolls the whole transaction back and closes the
handle before `transaction_aborted` is answered; when that rollback
fails the answer is `internal` instead.

#### Errors

`not_found` for a handle this session cannot use, `invalid_params` for a
statement that is not a `SELECT` on a view or snapshot, or for locks or
claims on one,
`deadline_exceeded` on a transaction whose lifetime passed,
`transaction_aborted` or `internal` as above, and the engine's error
otherwise.

### guest_export_handle_identity

```rust
pub async fn guest_export_handle_identity(
    scope: &SessionScope,
    id: &str,
) -> Result<Vec<DbIdentityHighWater>, PluginError>
```

Identity high-water marks as the handle sees them.

#### Errors

`not_found` for a handle this session cannot use, `invalid_params` for a
transaction, or the engine's error.

### guest_import_handle_identity

```rust
pub async fn guest_import_handle_identity(
    scope: &SessionScope,
    id: &str,
    rows: &[DbIdentityHighWater],
) -> Result<(), PluginError>
```

Applies identity high-water marks to a staged unit.

#### Errors

`not_found` for a handle this session cannot use, `invalid_params` for a
view, snapshot or transaction, or the engine's error.

### guest_open_read_view

```rust
pub async fn guest_open_read_view(
    scope: &SessionScope,
    conn: Option<DatabaseConnection>,
) -> Result<DbUnitHandle, PluginError>
```

Opens a consistent, read-only backup view: the shared library connection
when `conn` is `None`, otherwise the given binding connection.

#### Errors

`unavailable` when the library runs in lanes (PostgreSQL) and none frees
up within [`VIEW_LANE_WAIT`](#view_lane_wait), and the engine's
error when the snapshot transaction cannot begin.

### guest_open_read_view_in_lanes

```rust
pub async fn guest_open_read_view_in_lanes(
    scope: &SessionScope,
    conn: DatabaseConnection,
    lanes: &ConnectionLanes,
) -> Result<DbUnitHandle, PluginError>
```

[`guest_open_read_view`](#guest_open_read_view) on a binding's dedicated connection, holding
one of `lanes` while the view is open so the binding's batches and its
views never need more connections than its pool has.

#### Errors

`unavailable` when no lane frees up within
[`VIEW_LANE_WAIT`](#view_lane_wait), and what
[`guest_open_read_view`](#guest_open_read_view) returns otherwise.

### guest_open_snapshot

```rust
pub async fn guest_open_snapshot(
    scope: &SessionScope,
    on: HandleConnection<'_>,
    options: SnapshotOptions,
) -> Result<DbUnitHandle, PluginError>
```

Opens an `openSnapshot` handle: one point in time fixed before this
returns, `SELECT` only, ended by the adapter when its lifetime passes.

#### Arguments

* `scope` - The session's handles.
* `on` - The library or a binding.
* `options` - The requested lifetime (`0` = 30 s, at most 5 minutes).

#### Errors

`unavailable` when the handle budget or the connections stay busy for
the whole lifetime, and the engine's error when the snapshot cannot
begin.

### guest_register_staged_unit

```rust
pub async fn guest_register_staged_unit(
    scope: &SessionScope,
    unit: Box<dyn StagedUnit>,
    replaces_in_place: bool,
) -> Result<DbUnitHandle, PluginError>
```

Registers a staged unit the adapter just created.

#### Errors

`invalid_params` when the session closed while the unit was being
created; the unit is discarded first.

### guest_rollback_transaction

```rust
pub async fn guest_rollback_transaction(
    scope: &SessionScope,
    id: &str,
) -> Result<(), PluginError>
```

Rolls a transaction handle back and closes it. Unknown, expired or
already-closed handles are success.

#### Errors

`invalid_params` for a handle that is not a transaction, and the
engine's error when the rollback fails.

## Constants

### VIEW_LANE_WAIT

```rust
pub const VIEW_LANE_WAIT: Duration = _;
```

Longest a backup read view waits for a lane before it fails with
`unavailable`.
