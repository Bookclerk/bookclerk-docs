# bookclerkd_core::hooks

Behavior that lives above this crate, which code here and in the
feature crates reaches through the state ([`DaemonHooks`](#daemonhooks)).

A lower daemon crate never names a higher one. Where it must start work
that a higher crate owns (the acquire runtime, the deployment
reconciler), the daemon registers that work on
[`crate::api::AppState::hooks`](api.md#appstate) when it builds the state, and the
functions here call it. A state without hooks (a test state built
without the daemon) answers as if the work could not run: nothing is
taken, reconciled or started, and the call says so.

| Item | Kind | Summary |
| --- | --- | --- |
| [`DaemonHooks`](#daemonhooks) | trait | The daemon's behavior that feature crates start, registered on the state by the daemon (`bookclerkd`). |
| [`OfferedCopy`](#offeredcopy) | struct | One branch offer to take, as `take_offered_copy` is called with it. |
| [`reconcile_deployments`](#reconcile_deployments) | function | Reconciles plugin deployments now rather than at the next pass. |
| [`take_offered_copy`](#take_offered_copy) | function | Takes the copy a branch offered of the title `holding_id` into this node's destinations through the library's own acquire (`docs/adr/copy-sources.md`). The daemon's acquire runtime runs it under the node's work lock. |
| [`spawn_stored_copies`](#spawn_stored_copies) | function | Starts a run that copies stored editions to the destinations deployed here that lack them, as a local acquire would sync them (#689). Does nothing, with a warning, when the state carries no `DaemonHooks`. |

## Traits

### DaemonHooks

```rust
pub trait DaemonHooks: Send + Sync {
    fn reconcile_deployments<'a>(&'a self, state: &'a AppState) -> BoxFuture<'a, Result<()>>;
    fn take_offered_copy<'a>(
        &'a self,
        offer: OfferedCopy<'a>,
    ) -> BoxFuture<'a, Result<AcquireResult, TakeRefused>>;
    fn spawn_stored_copies(&self, state: Arc<AppState>);
}
```

The daemon's behavior that feature crates start, registered on the
state by the daemon (`bookclerkd`).

#### DaemonHooks::reconcile_deployments

```rust
fn reconcile_deployments<'a>(&'a self, state: &'a AppState) -> BoxFuture<'a, Result<()>>
```

Starts, stops and re-admits plugin instances to match the stored
deployments (the daemon's deployment reconciler).

##### Errors

Returns the reconciler's error.

#### DaemonHooks::take_offered_copy

```rust
fn take_offered_copy<'a>(
    &'a self,
    offer: OfferedCopy<'a>,
) -> BoxFuture<'a, Result<AcquireResult, TakeRefused>>
```

Takes a copy a branch offered into this node's destinations through
the library's own acquire (see [`take_offered_copy`](#take_offered_copy)).

##### Errors

Returns why the copy was not taken.

#### DaemonHooks::spawn_stored_copies

```rust
fn spawn_stored_copies(&self, state: Arc<AppState>)
```

Starts a run that copies stored editions to destinations that lack
them (see [`spawn_stored_copies`](#spawn_stored_copies)).

## Structs

### OfferedCopy

```rust
pub struct OfferedCopy<'a> {
    pub state: &'a AppState,
    pub library: &'a LibraryStore,
    pub upload_id: &'a str,
    pub holding_id: &'a str,
    pub taking_for: TakeFor<'a>,
    pub copies: Arc<dyn LibraryCopies>,
    pub offered_pdf: bool,
}
```

One branch offer to take, as [`take_offered_copy`](#take_offered_copy) is called with it.

**Fields**

- `state`: The daemon state.
- `library`: The library store, read under an admission permit the caller holds
  through the commit.
- `upload_id`: The upload session the copy arrived in.
- `holding_id`: The holding whose title is taken.
- `taking_for`: Whose offer it is.
- `copies`: The branch's files, as the acquire asks for them.
- `offered_pdf`: Whether the branch sent the companion PDF.

## Functions

### reconcile_deployments

```rust
pub async fn reconcile_deployments(state: &AppState) -> Result<()>
```

Reconciles plugin deployments now rather than at the next pass.

#### Errors

Returns the reconciler's error, or an error when the state carries no
[`DaemonHooks`](#daemonhooks).

### take_offered_copy

```rust
pub async fn take_offered_copy(
    state: &AppState,
    library: &LibraryStore,
    upload_id: &str,
    holding_id: &str,
    taking_for: TakeFor<'_>,
    copies: Arc<dyn LibraryCopies>,
    offered_pdf: bool,
) -> Result<AcquireResult, TakeRefused>
```

Takes the copy a branch offered of the title `holding_id` into this
node's destinations through the library's own acquire
(`docs/adr/copy-sources.md`). The daemon's acquire runtime runs it
under the node's work lock.

#### Arguments

* `state` - The daemon state, carrying the hooks.
* `library` - The store, read under an admission permit held through the commit.
* `upload_id` - The upload session the copy arrived in.
* `holding_id` - The holding whose title is taken.
* `taking_for` - Whose offer it is.
* `copies` - The branch's files.
* `offered_pdf` - Whether the branch sent the companion PDF.

#### Errors

Returns why the copy was not taken; `TakeRefused::NotTaken` when the
state carries no [`DaemonHooks`](#daemonhooks).

### spawn_stored_copies

```rust
pub fn spawn_stored_copies(state: Arc<AppState>)
```

Starts a run that copies stored editions to the destinations deployed
here that lack them, as a local acquire would sync them (#689). Does
nothing, with a warning, when the state carries no [`DaemonHooks`](#daemonhooks).

#### Arguments

* `state` - The daemon state, carrying the hooks.
