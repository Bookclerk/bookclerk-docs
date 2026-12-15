# bookclerk_plugin_abi_wire::plugin_capnp::adapter_database_session

| Item | Kind | Summary |
| --- | --- | --- |
| [`Server`](#server) | trait |  |
| [`Client`](#client) | struct |  |
| [`Owned`](#owned) | struct |  |
| [`ServerDispatch`](#serverdispatch) | struct |  |
| [`CapabilitiesParams`](#capabilitiesparams) | type alias |  |
| [`CapabilitiesResults`](#capabilitiesresults) | type alias |  |
| [`ExecuteParams`](#executeparams) | type alias |  |
| [`ExecuteResults`](#executeresults) | type alias |  |
| [`CloseParams`](#closeparams) | type alias |  |
| [`CloseResults`](#closeresults) | type alias |  |
| [`BootstrapParams`](#bootstrapparams) | type alias |  |
| [`BootstrapResults`](#bootstrapresults) | type alias |  |
| [`ExportIdentityParams`](#exportidentityparams) | type alias |  |
| [`ExportIdentityResults`](#exportidentityresults) | type alias |  |
| [`ImportIdentityParams`](#importidentityparams) | type alias |  |
| [`ImportIdentityResults`](#importidentityresults) | type alias |  |
| [`ListUserRelationsParams`](#listuserrelationsparams) | type alias |  |
| [`ListUserRelationsResults`](#listuserrelationsresults) | type alias |  |
| [`PrepareUnitRestoreParams`](#prepareunitrestoreparams) | type alias |  |
| [`PrepareUnitRestoreResults`](#prepareunitrestoreresults) | type alias |  |
| [`DropUserRelationsParams`](#dropuserrelationsparams) | type alias |  |
| [`DropUserRelationsResults`](#dropuserrelationsresults) | type alias |  |
| [`AssertRestoreConstraintsParams`](#assertrestoreconstraintsparams) | type alias |  |
| [`AssertRestoreConstraintsResults`](#assertrestoreconstraintsresults) | type alias |  |
| [`ExecuteStreamedParams`](#executestreamedparams) | type alias |  |
| [`ExecuteStreamedResults`](#executestreamedresults) | type alias |  |
| [`OpenReadViewParams`](#openreadviewparams) | type alias |  |
| [`OpenReadViewResults`](#openreadviewresults) | type alias |  |
| [`OpenStagedUnitParams`](#openstagedunitparams) | type alias |  |
| [`OpenStagedUnitResults`](#openstagedunitresults) | type alias |  |
| [`ExecuteOnHandleParams`](#executeonhandleparams) | type alias |  |
| [`ExecuteOnHandleResults`](#executeonhandleresults) | type alias |  |
| [`ExportHandleIdentityParams`](#exporthandleidentityparams) | type alias |  |
| [`ExportHandleIdentityResults`](#exporthandleidentityresults) | type alias |  |
| [`ImportHandleIdentityParams`](#importhandleidentityparams) | type alias |  |
| [`ImportHandleIdentityResults`](#importhandleidentityresults) | type alias |  |
| [`AssertHandleConstraintsParams`](#asserthandleconstraintsparams) | type alias |  |
| [`AssertHandleConstraintsResults`](#asserthandleconstraintsresults) | type alias |  |
| [`CommitStagedUnitParams`](#commitstagedunitparams) | type alias |  |
| [`CommitStagedUnitResults`](#commitstagedunitresults) | type alias |  |
| [`CloseHandleParams`](#closehandleparams) | type alias |  |
| [`CloseHandleResults`](#closehandleresults) | type alias |  |
| [`SubscribeParams`](#subscribeparams) | type alias |  |
| [`SubscribeResults`](#subscriberesults) | type alias |  |
| [`AwaitNotificationsParams`](#awaitnotificationsparams) | type alias |  |
| [`AwaitNotificationsResults`](#awaitnotificationsresults) | type alias |  |
| [`UnsubscribeParams`](#unsubscribeparams) | type alias |  |
| [`UnsubscribeResults`](#unsubscriberesults) | type alias |  |
| [`OpenSnapshotParams`](#opensnapshotparams) | type alias |  |
| [`OpenSnapshotResults`](#opensnapshotresults) | type alias |  |
| [`BeginTransactionParams`](#begintransactionparams) | type alias |  |
| [`BeginTransactionResults`](#begintransactionresults) | type alias |  |
| [`CommitTransactionParams`](#committransactionparams) | type alias |  |
| [`CommitTransactionResults`](#committransactionresults) | type alias |  |
| [`RollbackTransactionParams`](#rollbacktransactionparams) | type alias |  |
| [`RollbackTransactionResults`](#rollbacktransactionresults) | type alias |  |

## Modules

- [`capabilities_params`](capabilities_params.md)
- [`capabilities_results`](capabilities_results.md)
- [`execute_params`](execute_params.md)
- [`execute_results`](execute_results.md)
- [`close_params`](close_params.md)
- [`close_results`](close_results.md)
- [`bootstrap_params`](bootstrap_params.md)
- [`bootstrap_results`](bootstrap_results.md)
- [`export_identity_params`](export_identity_params.md)
- [`export_identity_results`](export_identity_results.md)
- [`import_identity_params`](import_identity_params.md)
- [`import_identity_results`](import_identity_results.md)
- [`list_user_relations_params`](list_user_relations_params.md)
- [`list_user_relations_results`](list_user_relations_results.md)
- [`prepare_unit_restore_params`](prepare_unit_restore_params.md)
- [`prepare_unit_restore_results`](prepare_unit_restore_results.md)
- [`drop_user_relations_params`](drop_user_relations_params.md)
- [`drop_user_relations_results`](drop_user_relations_results.md)
- [`assert_restore_constraints_params`](assert_restore_constraints_params.md)
- [`assert_restore_constraints_results`](assert_restore_constraints_results.md)
- [`execute_streamed_params`](execute_streamed_params.md)
- [`execute_streamed_results`](execute_streamed_results.md)
- [`open_read_view_params`](open_read_view_params.md)
- [`open_read_view_results`](open_read_view_results.md)
- [`open_staged_unit_params`](open_staged_unit_params.md)
- [`open_staged_unit_results`](open_staged_unit_results.md)
- [`execute_on_handle_params`](execute_on_handle_params.md)
- [`execute_on_handle_results`](execute_on_handle_results.md)
- [`export_handle_identity_params`](export_handle_identity_params.md)
- [`export_handle_identity_results`](export_handle_identity_results.md)
- [`import_handle_identity_params`](import_handle_identity_params.md)
- [`import_handle_identity_results`](import_handle_identity_results.md)
- [`assert_handle_constraints_params`](assert_handle_constraints_params.md)
- [`assert_handle_constraints_results`](assert_handle_constraints_results.md)
- [`commit_staged_unit_params`](commit_staged_unit_params.md)
- [`commit_staged_unit_results`](commit_staged_unit_results.md)
- [`close_handle_params`](close_handle_params.md)
- [`close_handle_results`](close_handle_results.md)
- [`subscribe_params`](subscribe_params.md)
- [`subscribe_results`](subscribe_results.md)
- [`await_notifications_params`](await_notifications_params.md)
- [`await_notifications_results`](await_notifications_results.md)
- [`unsubscribe_params`](unsubscribe_params.md)
- [`unsubscribe_results`](unsubscribe_results.md)
- [`open_snapshot_params`](open_snapshot_params.md)
- [`open_snapshot_results`](open_snapshot_results.md)
- [`begin_transaction_params`](begin_transaction_params.md)
- [`begin_transaction_results`](begin_transaction_results.md)
- [`commit_transaction_params`](commit_transaction_params.md)
- [`commit_transaction_results`](commit_transaction_results.md)
- [`rollback_transaction_params`](rollback_transaction_params.md)
- [`rollback_transaction_results`](rollback_transaction_results.md)

## Traits

### Server

```rust
pub trait Server: 'static {
    fn capabilities(
        self: Rc<Self>,
        _: CapabilitiesParams,
        _: CapabilitiesResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn execute(
        self: Rc<Self>,
        _: ExecuteParams,
        _: ExecuteResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn close(
        self: Rc<Self>,
        _: CloseParams,
        _: CloseResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn bootstrap(
        self: Rc<Self>,
        _: BootstrapParams,
        _: BootstrapResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn export_identity(
        self: Rc<Self>,
        _: ExportIdentityParams,
        _: ExportIdentityResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn import_identity(
        self: Rc<Self>,
        _: ImportIdentityParams,
        _: ImportIdentityResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn list_user_relations(
        self: Rc<Self>,
        _: ListUserRelationsParams,
        _: ListUserRelationsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn prepare_unit_restore(
        self: Rc<Self>,
        _: PrepareUnitRestoreParams,
        _: PrepareUnitRestoreResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn drop_user_relations(
        self: Rc<Self>,
        _: DropUserRelationsParams,
        _: DropUserRelationsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn assert_restore_constraints(
        self: Rc<Self>,
        _: AssertRestoreConstraintsParams,
        _: AssertRestoreConstraintsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn execute_streamed(
        self: Rc<Self>,
        _: ExecuteStreamedParams,
        _: ExecuteStreamedResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn open_read_view(
        self: Rc<Self>,
        _: OpenReadViewParams,
        _: OpenReadViewResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn open_staged_unit(
        self: Rc<Self>,
        _: OpenStagedUnitParams,
        _: OpenStagedUnitResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn execute_on_handle(
        self: Rc<Self>,
        _: ExecuteOnHandleParams,
        _: ExecuteOnHandleResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn export_handle_identity(
        self: Rc<Self>,
        _: ExportHandleIdentityParams,
        _: ExportHandleIdentityResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn import_handle_identity(
        self: Rc<Self>,
        _: ImportHandleIdentityParams,
        _: ImportHandleIdentityResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn assert_handle_constraints(
        self: Rc<Self>,
        _: AssertHandleConstraintsParams,
        _: AssertHandleConstraintsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn commit_staged_unit(
        self: Rc<Self>,
        _: CommitStagedUnitParams,
        _: CommitStagedUnitResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn close_handle(
        self: Rc<Self>,
        _: CloseHandleParams,
        _: CloseHandleResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn subscribe(
        self: Rc<Self>,
        _: SubscribeParams,
        _: SubscribeResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn await_notifications(
        self: Rc<Self>,
        _: AwaitNotificationsParams,
        _: AwaitNotificationsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn unsubscribe(
        self: Rc<Self>,
        _: UnsubscribeParams,
        _: UnsubscribeResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn open_snapshot(
        self: Rc<Self>,
        _: OpenSnapshotParams,
        _: OpenSnapshotResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn begin_transaction(
        self: Rc<Self>,
        _: BeginTransactionParams,
        _: BeginTransactionResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn commit_transaction(
        self: Rc<Self>,
        _: CommitTransactionParams,
        _: CommitTransactionResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn rollback_transaction(
        self: Rc<Self>,
        _: RollbackTransactionParams,
        _: RollbackTransactionResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
}
```

#### Server::capabilities

```rust
fn capabilities(
    self: Rc<Self>,
    _: CapabilitiesParams,
    _: CapabilitiesResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::execute

```rust
fn execute(
    self: Rc<Self>,
    _: ExecuteParams,
    _: ExecuteResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::close

```rust
fn close(
    self: Rc<Self>,
    _: CloseParams,
    _: CloseResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::bootstrap

```rust
fn bootstrap(
    self: Rc<Self>,
    _: BootstrapParams,
    _: BootstrapResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::export_identity

```rust
fn export_identity(
    self: Rc<Self>,
    _: ExportIdentityParams,
    _: ExportIdentityResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::import_identity

```rust
fn import_identity(
    self: Rc<Self>,
    _: ImportIdentityParams,
    _: ImportIdentityResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::list_user_relations

```rust
fn list_user_relations(
    self: Rc<Self>,
    _: ListUserRelationsParams,
    _: ListUserRelationsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::prepare_unit_restore

```rust
fn prepare_unit_restore(
    self: Rc<Self>,
    _: PrepareUnitRestoreParams,
    _: PrepareUnitRestoreResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::drop_user_relations

```rust
fn drop_user_relations(
    self: Rc<Self>,
    _: DropUserRelationsParams,
    _: DropUserRelationsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::assert_restore_constraints

```rust
fn assert_restore_constraints(
    self: Rc<Self>,
    _: AssertRestoreConstraintsParams,
    _: AssertRestoreConstraintsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::execute_streamed

```rust
fn execute_streamed(
    self: Rc<Self>,
    _: ExecuteStreamedParams,
    _: ExecuteStreamedResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::open_read_view

```rust
fn open_read_view(
    self: Rc<Self>,
    _: OpenReadViewParams,
    _: OpenReadViewResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::open_staged_unit

```rust
fn open_staged_unit(
    self: Rc<Self>,
    _: OpenStagedUnitParams,
    _: OpenStagedUnitResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::execute_on_handle

```rust
fn execute_on_handle(
    self: Rc<Self>,
    _: ExecuteOnHandleParams,
    _: ExecuteOnHandleResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::export_handle_identity

```rust
fn export_handle_identity(
    self: Rc<Self>,
    _: ExportHandleIdentityParams,
    _: ExportHandleIdentityResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::import_handle_identity

```rust
fn import_handle_identity(
    self: Rc<Self>,
    _: ImportHandleIdentityParams,
    _: ImportHandleIdentityResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::assert_handle_constraints

```rust
fn assert_handle_constraints(
    self: Rc<Self>,
    _: AssertHandleConstraintsParams,
    _: AssertHandleConstraintsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::commit_staged_unit

```rust
fn commit_staged_unit(
    self: Rc<Self>,
    _: CommitStagedUnitParams,
    _: CommitStagedUnitResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::close_handle

```rust
fn close_handle(
    self: Rc<Self>,
    _: CloseHandleParams,
    _: CloseHandleResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::subscribe

```rust
fn subscribe(
    self: Rc<Self>,
    _: SubscribeParams,
    _: SubscribeResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::await_notifications

```rust
fn await_notifications(
    self: Rc<Self>,
    _: AwaitNotificationsParams,
    _: AwaitNotificationsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::unsubscribe

```rust
fn unsubscribe(
    self: Rc<Self>,
    _: UnsubscribeParams,
    _: UnsubscribeResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::open_snapshot

```rust
fn open_snapshot(
    self: Rc<Self>,
    _: OpenSnapshotParams,
    _: OpenSnapshotResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::begin_transaction

```rust
fn begin_transaction(
    self: Rc<Self>,
    _: BeginTransactionParams,
    _: BeginTransactionResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::commit_transaction

```rust
fn commit_transaction(
    self: Rc<Self>,
    _: CommitTransactionParams,
    _: CommitTransactionResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::rollback_transaction

```rust
fn rollback_transaction(
    self: Rc<Self>,
    _: RollbackTransactionParams,
    _: RollbackTransactionResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

## Structs

### Client

```rust
pub struct Client {
    pub client: Client,
}
```

#### Client::capabilities_request

```rust
pub fn capabilities_request(&self) -> Request<Owned, Owned>
```

#### Client::capabilities_request_with_size_hint

```rust
pub fn capabilities_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::execute_request

```rust
pub fn execute_request(&self) -> Request<Owned, Owned>
```

#### Client::execute_request_with_size_hint

```rust
pub fn execute_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::close_request

```rust
pub fn close_request(&self) -> Request<Owned, Owned>
```

#### Client::close_request_with_size_hint

```rust
pub fn close_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::bootstrap_request

```rust
pub fn bootstrap_request(&self) -> Request<Owned, Owned>
```

#### Client::bootstrap_request_with_size_hint

```rust
pub fn bootstrap_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::export_identity_request

```rust
pub fn export_identity_request(&self) -> Request<Owned, Owned>
```

#### Client::export_identity_request_with_size_hint

```rust
pub fn export_identity_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::import_identity_request

```rust
pub fn import_identity_request(&self) -> Request<Owned, Owned>
```

#### Client::import_identity_request_with_size_hint

```rust
pub fn import_identity_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::list_user_relations_request

```rust
pub fn list_user_relations_request(&self) -> Request<Owned, Owned>
```

#### Client::list_user_relations_request_with_size_hint

```rust
pub fn list_user_relations_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::prepare_unit_restore_request

```rust
pub fn prepare_unit_restore_request(&self) -> Request<Owned, Owned>
```

#### Client::prepare_unit_restore_request_with_size_hint

```rust
pub fn prepare_unit_restore_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::drop_user_relations_request

```rust
pub fn drop_user_relations_request(&self) -> Request<Owned, Owned>
```

#### Client::drop_user_relations_request_with_size_hint

```rust
pub fn drop_user_relations_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::assert_restore_constraints_request

```rust
pub fn assert_restore_constraints_request(&self) -> Request<Owned, Owned>
```

#### Client::assert_restore_constraints_request_with_size_hint

```rust
pub fn assert_restore_constraints_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::execute_streamed_request

```rust
pub fn execute_streamed_request(&self) -> Request<Owned, Owned>
```

#### Client::execute_streamed_request_with_size_hint

```rust
pub fn execute_streamed_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::open_read_view_request

```rust
pub fn open_read_view_request(&self) -> Request<Owned, Owned>
```

#### Client::open_read_view_request_with_size_hint

```rust
pub fn open_read_view_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::open_staged_unit_request

```rust
pub fn open_staged_unit_request(&self) -> Request<Owned, Owned>
```

#### Client::open_staged_unit_request_with_size_hint

```rust
pub fn open_staged_unit_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::execute_on_handle_request

```rust
pub fn execute_on_handle_request(&self) -> Request<Owned, Owned>
```

#### Client::execute_on_handle_request_with_size_hint

```rust
pub fn execute_on_handle_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::export_handle_identity_request

```rust
pub fn export_handle_identity_request(&self) -> Request<Owned, Owned>
```

#### Client::export_handle_identity_request_with_size_hint

```rust
pub fn export_handle_identity_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::import_handle_identity_request

```rust
pub fn import_handle_identity_request(&self) -> Request<Owned, Owned>
```

#### Client::import_handle_identity_request_with_size_hint

```rust
pub fn import_handle_identity_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::assert_handle_constraints_request

```rust
pub fn assert_handle_constraints_request(&self) -> Request<Owned, Owned>
```

#### Client::assert_handle_constraints_request_with_size_hint

```rust
pub fn assert_handle_constraints_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::commit_staged_unit_request

```rust
pub fn commit_staged_unit_request(&self) -> Request<Owned, Owned>
```

#### Client::commit_staged_unit_request_with_size_hint

```rust
pub fn commit_staged_unit_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::close_handle_request

```rust
pub fn close_handle_request(&self) -> Request<Owned, Owned>
```

#### Client::close_handle_request_with_size_hint

```rust
pub fn close_handle_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::subscribe_request

```rust
pub fn subscribe_request(&self) -> Request<Owned, Owned>
```

#### Client::subscribe_request_with_size_hint

```rust
pub fn subscribe_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::await_notifications_request

```rust
pub fn await_notifications_request(&self) -> Request<Owned, Owned>
```

#### Client::await_notifications_request_with_size_hint

```rust
pub fn await_notifications_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::unsubscribe_request

```rust
pub fn unsubscribe_request(&self) -> Request<Owned, Owned>
```

#### Client::unsubscribe_request_with_size_hint

```rust
pub fn unsubscribe_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::open_snapshot_request

```rust
pub fn open_snapshot_request(&self) -> Request<Owned, Owned>
```

#### Client::open_snapshot_request_with_size_hint

```rust
pub fn open_snapshot_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::begin_transaction_request

```rust
pub fn begin_transaction_request(&self) -> Request<Owned, Owned>
```

#### Client::begin_transaction_request_with_size_hint

```rust
pub fn begin_transaction_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::commit_transaction_request

```rust
pub fn commit_transaction_request(&self) -> Request<Owned, Owned>
```

#### Client::commit_transaction_request_with_size_hint

```rust
pub fn commit_transaction_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::rollback_transaction_request

```rust
pub fn rollback_transaction_request(&self) -> Request<Owned, Owned>
```

#### Client::rollback_transaction_request_with_size_hint

```rust
pub fn rollback_transaction_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

Implements: `Clone`, `FromClientHook`, `FromPointerBuilder<'a>`, `FromPointerReader<'a>`, `FromServer<_S>`, `HasTypeId`, `SetterInput<Owned>`

### Owned

```rust
pub struct Owned(/* private */);
```

Implements: `Clone`, `Copy`, `Introspect`, `Owned`, `Pipelined`, `SetterInput<Owned>`

### ServerDispatch

```rust
pub struct ServerDispatch<_T> {
    pub server: Rc<_T>,
}
```

#### ServerDispatch::dispatch_call_internal

```rust
pub fn dispatch_call_internal(
    this: Rc<_T>,
    method_id: u16,
    params: Params<Owned>,
    results: Results<Owned>,
) -> DispatchCallResult
```

Implements: `Clone`, `Deref`, `Server`

## Type aliases

### CapabilitiesParams

```rust
pub type CapabilitiesParams = Params<Owned>;
```

### CapabilitiesResults

```rust
pub type CapabilitiesResults = Results<Owned>;
```

### ExecuteParams

```rust
pub type ExecuteParams = Params<Owned>;
```

### ExecuteResults

```rust
pub type ExecuteResults = Results<Owned>;
```

### CloseParams

```rust
pub type CloseParams = Params<Owned>;
```

### CloseResults

```rust
pub type CloseResults = Results<Owned>;
```

### BootstrapParams

```rust
pub type BootstrapParams = Params<Owned>;
```

### BootstrapResults

```rust
pub type BootstrapResults = Results<Owned>;
```

### ExportIdentityParams

```rust
pub type ExportIdentityParams = Params<Owned>;
```

### ExportIdentityResults

```rust
pub type ExportIdentityResults = Results<Owned>;
```

### ImportIdentityParams

```rust
pub type ImportIdentityParams = Params<Owned>;
```

### ImportIdentityResults

```rust
pub type ImportIdentityResults = Results<Owned>;
```

### ListUserRelationsParams

```rust
pub type ListUserRelationsParams = Params<Owned>;
```

### ListUserRelationsResults

```rust
pub type ListUserRelationsResults = Results<Owned>;
```

### PrepareUnitRestoreParams

```rust
pub type PrepareUnitRestoreParams = Params<Owned>;
```

### PrepareUnitRestoreResults

```rust
pub type PrepareUnitRestoreResults = Results<Owned>;
```

### DropUserRelationsParams

```rust
pub type DropUserRelationsParams = Params<Owned>;
```

### DropUserRelationsResults

```rust
pub type DropUserRelationsResults = Results<Owned>;
```

### AssertRestoreConstraintsParams

```rust
pub type AssertRestoreConstraintsParams = Params<Owned>;
```

### AssertRestoreConstraintsResults

```rust
pub type AssertRestoreConstraintsResults = Results<Owned>;
```

### ExecuteStreamedParams

```rust
pub type ExecuteStreamedParams = Params<Owned>;
```

### ExecuteStreamedResults

```rust
pub type ExecuteStreamedResults = Results<Owned>;
```

### OpenReadViewParams

```rust
pub type OpenReadViewParams = Params<Owned>;
```

### OpenReadViewResults

```rust
pub type OpenReadViewResults = Results<Owned>;
```

### OpenStagedUnitParams

```rust
pub type OpenStagedUnitParams = Params<Owned>;
```

### OpenStagedUnitResults

```rust
pub type OpenStagedUnitResults = Results<Owned>;
```

### ExecuteOnHandleParams

```rust
pub type ExecuteOnHandleParams = Params<Owned>;
```

### ExecuteOnHandleResults

```rust
pub type ExecuteOnHandleResults = Results<Owned>;
```

### ExportHandleIdentityParams

```rust
pub type ExportHandleIdentityParams = Params<Owned>;
```

### ExportHandleIdentityResults

```rust
pub type ExportHandleIdentityResults = Results<Owned>;
```

### ImportHandleIdentityParams

```rust
pub type ImportHandleIdentityParams = Params<Owned>;
```

### ImportHandleIdentityResults

```rust
pub type ImportHandleIdentityResults = Results<Owned>;
```

### AssertHandleConstraintsParams

```rust
pub type AssertHandleConstraintsParams = Params<Owned>;
```

### AssertHandleConstraintsResults

```rust
pub type AssertHandleConstraintsResults = Results<Owned>;
```

### CommitStagedUnitParams

```rust
pub type CommitStagedUnitParams = Params<Owned>;
```

### CommitStagedUnitResults

```rust
pub type CommitStagedUnitResults = Results<Owned>;
```

### CloseHandleParams

```rust
pub type CloseHandleParams = Params<Owned>;
```

### CloseHandleResults

```rust
pub type CloseHandleResults = Results<Owned>;
```

### SubscribeParams

```rust
pub type SubscribeParams = Params<Owned>;
```

### SubscribeResults

```rust
pub type SubscribeResults = Results<Owned>;
```

### AwaitNotificationsParams

```rust
pub type AwaitNotificationsParams = Params<Owned>;
```

### AwaitNotificationsResults

```rust
pub type AwaitNotificationsResults = Results<Owned>;
```

### UnsubscribeParams

```rust
pub type UnsubscribeParams = Params<Owned>;
```

### UnsubscribeResults

```rust
pub type UnsubscribeResults = Results<Owned>;
```

### OpenSnapshotParams

```rust
pub type OpenSnapshotParams = Params<Owned>;
```

### OpenSnapshotResults

```rust
pub type OpenSnapshotResults = Results<Owned>;
```

### BeginTransactionParams

```rust
pub type BeginTransactionParams = Params<Owned>;
```

### BeginTransactionResults

```rust
pub type BeginTransactionResults = Results<Owned>;
```

### CommitTransactionParams

```rust
pub type CommitTransactionParams = Params<Owned>;
```

### CommitTransactionResults

```rust
pub type CommitTransactionResults = Results<Owned>;
```

### RollbackTransactionParams

```rust
pub type RollbackTransactionParams = Params<Owned>;
```

### RollbackTransactionResults

```rust
pub type RollbackTransactionResults = Results<Owned>;
```
