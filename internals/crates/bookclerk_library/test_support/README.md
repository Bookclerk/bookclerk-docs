# bookclerk_library::test_support

A library store that behaves like one opened on an external database
plugin, for tests.

Production hosts reach every database through an adapter guest that
refuses interactive transactions and enforces the limits it advertised. A
plain engine connection does neither, so a test that passes on one can
still fail on the hosted demo. [`ProfileStore`](#profilestore) wraps an engine proxy in
a [`BeginGate`](../../bookclerk_db_exec/begin_gate.md#begingate) and routes every host batch through a [`ProfileExec`](../../bookclerk_library_schema/test_support/README.md#profileexec)
that applies a [`Profile`](../../bookclerk_library_schema/test_support/README.md#profile)'s capability advertisement. Named atomic
operations (job claims, outbox writes, user security changes) go the way
the plugin host sends them to an adapter: compiled to one typed batch,
validated against the profile and run through the same executor
([`ProfileAtomic`](#profileatomic)).

This module is the engine-neutral core; the `bookclerk-db-testkit` crate
opens it on in-memory SQLite and adds fixtures.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ProfileAtomic`](#profileatomic) | struct | Runs named atomic operations the way the plugin host sends them to a database adapter, through a `ProfileExec`. |
| [`ProfileStore`](#profilestore) | struct | A library store opened on an engine proxy that behaves like an external database plugin under one `Profile`. |
| [`register_test_node`](#register_test_node) | function | Registers `node_id` as a shared node of the library in `store`, as a daemon does at startup, so a test can record its heartbeats (which are written only for a registered node). |

## Re-exports

- [`bookclerk_library_schema::test_support::engine_error`](../../bookclerk_library_schema/test_support/README.md#engine_error)
- [`bookclerk_library_schema::test_support::paging`](../../bookclerk_library_schema/test_support/paging.md)
- [`bookclerk_library_schema::test_support::uncapped`](../../bookclerk_library_schema/test_support/README.md#uncapped)
- [`bookclerk_library_schema::test_support::Profile`](../../bookclerk_library_schema/test_support/README.md#profile)
- [`bookclerk_library_schema::test_support::ProfileExec`](../../bookclerk_library_schema/test_support/README.md#profileexec)
- [`bookclerk_library_schema::test_support::ReadTally`](../../bookclerk_db_exec/begin_gate.md#readtally)
- [`bookclerk_library_schema::test_support::INTERACTIVE_TRANSACTIONS_REFUSED`](../../bookclerk_db_exec/begin_gate.md#interactive_transactions_refused)

## Modules

- [`capped`](capped.md): A library over an adapter that refuses replies past byte, cell and bind caps a test sets, the way a database plugin refuses a reply past its advertised limits. For store and control-plane tests of paged reads.
- [`postgres`](postgres.md): Two-pool PostgreSQL stores for tests that race two connections, on the disposable server `BOOKCLERK_TEST_POSTGRES_URL` names.

## Structs

### ProfileAtomic

```rust
pub struct ProfileAtomic {
    /* private fields */
}
```

Runs named atomic operations the way the plugin host sends them to a
database adapter, through a [`ProfileExec`](../../bookclerk_library_schema/test_support/README.md#profileexec).

Each compiled plan is validated against the profile's advertisement,
authorized and stamped as the host does for a guest batch, run through
the profile executor and interpreted from the typed reply. Nothing here
reaches the engine another way, so a named operation that would exceed
the profile fails closed in the test as it would on the hosted adapter.

#### ProfileAtomic::new

```rust
pub fn new(exec: Arc<ProfileExec>, caps: DbCapabilities) -> Self
```

Wraps `exec` with `caps`.

Implements: `Debug`, `NamedAtomicRunner`

### ProfileStore

```rust
pub struct ProfileStore {
    /* private fields */
}
```

A library store opened on an engine proxy that behaves like an external
database plugin under one [`Profile`](../../bookclerk_library_schema/test_support/README.md#profile).

#### ProfileStore::open

```rust
pub async fn open(
    engine: impl ProxyDatabaseTrait + 'static,
    backend: DbBackend,
    profile: Profile,
) -> Result<Self>
```

Opens `engine` behind a begin gate, applies the host schema and wires
a store that enforces `profile` on every host batch and every named
atomic operation.

`backend` is the SQL dialect the engine proxy speaks, which SeaORM
needs to render statements; the kit opens sqlite-shaped engines.

##### Errors

Returns the engine or schema error when the database cannot be opened.

#### ProfileStore::open_with_capabilities

```rust
pub async fn open_with_capabilities(
    engine: impl ProxyDatabaseTrait + 'static,
    backend: DbBackend,
    profile: Profile,
    caps: DbCapabilities,
) -> Result<Self>
```

Opens `engine` as [`Self::open`](#profilestoreopen) does, but enforcing `caps` instead of
`profile`'s advertisement; `profile` only names the store.

`caps` may sit below the host minimums, which no adapter can
advertise: tests use it to reach code that splits values into
pieces narrower than any accepted cell.

##### Errors

Returns the engine or schema error when the database cannot be opened.

#### ProfileStore::profile

```rust
pub fn profile(&self) -> Profile
```

The enforced profile.

#### ProfileStore::into_store

```rust
pub fn into_store(self) -> LibraryStore
```

The store alone, for fixtures that only need a store that behaves
like one on an external plugin. The gate keeps refusing `begin()`.

#### ProfileStore::capabilities

```rust
pub fn capabilities(&self) -> &DbCapabilities
```

The enforced capability advertisement.

#### ProfileStore::store

```rust
pub fn store(&self) -> &LibraryStore
```

The library store under test.

#### ProfileStore::connection

```rust
pub fn connection(&self) -> &DatabaseConnection
```

The begin-refusing connection, for reads a test makes directly.

#### ProfileStore::refused_begins

```rust
pub fn refused_begins(&self) -> u32
```

How many interactive transactions the code under test tried to open.

A host write that works on an external adapter leaves this at zero.

#### ProfileStore::batch_sizes

```rust
pub fn batch_sizes(&self) -> Vec<usize>
```

Statement counts of every batch sent so far, in arrival order,
including batches a fault turned away.

#### ProfileStore::read_tally

```rust
pub fn read_tally(&self) -> ReadTally
```

What the store's plain reads have cost so far (statements, rows
and encoded bytes), leaving out a test's own [`uncapped`](../../bookclerk_library_schema/test_support/README.md#uncapped) reads.
With [`Self::batch_sizes`](#profilestorebatch_sizes), whose length counts the batches, this
is every round trip the store made to the database.

#### ProfileStore::lose_next_replies

```rust
pub fn lose_next_replies(&self, n: u32)
```

The next `n` batches are applied but their replies are lost: the
caller sees `unavailable`, the way a dropped RPC reply looks, and a
retry with the same operation id must not repeat the write.

#### ProfileStore::replies_left_to_lose

```rust
pub fn replies_left_to_lose(&self) -> u32
```

How many replies armed with [`Self::lose_next_replies`](#profilestorelose_next_replies) are not lost
yet: zero once every fault has reached a batch.

#### ProfileStore::lock_next_requests

```rust
pub fn lock_next_requests(&self, n: u32)
```

The next `n` batches are refused with SQLite lock contention before
anything is applied, the way a busy file lock answers.

#### ProfileStore::yield_next_requests

```rust
pub fn yield_next_requests(&self, n: u32)
```

The next `n` batches step aside once before they run, holding no
lock. A test that polls a write by hand sees it pending there and can
make another write land first.

#### ProfileStore::aim_faults_at

```rust
pub fn aim_faults_at(&self, prefix: Option<&str>)
```

Aims the armed faults at batches with a statement whose SQL starts
with `prefix`, so a test can fail one step of a multi-batch write;
`None` aims them at every batch again.

#### ProfileStore::execute_batch

```rust
pub async fn execute_batch(
    &self,
    request: ExecuteRequest,
) -> Result<ExecuteReply, PluginError>
```

Runs one host-authored batch through the profile the way a store
write does: stamped against the host schema, admitted against the
advertisement, run as one transaction, its reply checked.

##### Errors

Returns the typed `limit_exceeded` error when the request or the
reply exceeds a cap, `invalid_params` when the batch does not
typecheck against the host schema, and `unavailable` for an injected
fault or an engine failure.

Implements: `Debug`

## Functions

### register_test_node

```rust
pub async fn register_test_node(store: &LibraryStore, node_id: &str)
```

Registers `node_id` as a shared node of the library in `store`, as a
daemon does at startup, so a test can record its heartbeats (which are
written only for a registered node).

#### Panics

Panics when the insert fails.
