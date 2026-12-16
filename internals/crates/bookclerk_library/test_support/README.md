# bookclerk_library::test_support

A library store that behaves like one opened on an external database
plugin, for tests.

Production hosts reach every database through an adapter guest that
refuses interactive transactions and enforces the limits it advertised. A
plain engine connection does neither, so a test that passes on one can
still fail on the hosted demo. [`ProfileStore`](#profilestore) wraps an engine proxy in
a [`BeginGate`](../../bookclerk_db_exec/begin_gate.md#begingate) and routes every host batch through a [`ProfileExec`](#profileexec)
that applies a [`Profile`](#profile)'s capability advertisement. Named atomic
operations (job claims, outbox writes, user security changes) go the way
the plugin host sends them to an adapter: compiled to one typed batch,
validated against the profile and run through the same executor
([`ProfileAtomic`](#profileatomic)).

This module is the engine-neutral core; the `bookclerk-db-testkit` crate
opens it on in-memory SQLite and adds fixtures.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ProfileExec`](#profileexec) | struct | Stands in for a database adapter's `executeAtomic`. |
| [`ProfileAtomic`](#profileatomic) | struct | Runs named atomic operations the way the plugin host sends them to a database adapter, through a `ProfileExec`. |
| [`ProfileStore`](#profilestore) | struct | A library store opened on an engine proxy that behaves like an external database plugin under one `Profile`. |
| [`Profile`](#profile) | enum | A capability advertisement a database plugin may present to the host. |
| [`engine_error`](#engine_error) | function | Maps an engine error onto the error the guest would answer with: a typed `limit_exceeded` when the message carries one, `deadline_exceeded` when the batch's deadline elapsed, otherwise the adapter's classification of the failure. |
| [`uncapped`](#uncapped) | function | Runs `read`, a test's own look at the tables, past the profile's result limits: the store's reads are held to them, but no plugin serves an assertion in production. |
| [`register_test_node`](#register_test_node) | function | Registers `node_id` as a shared node of the library in `store`, as a daemon does at startup, so a test can record its heartbeats (which are written only for a registered node). |

## Re-exports

- [`bookclerk_db_exec::begin_gate::ReadTally`](../../bookclerk_db_exec/begin_gate.md#readtally)
- [`bookclerk_db_exec::begin_gate::INTERACTIVE_TRANSACTIONS_REFUSED`](../../bookclerk_db_exec/begin_gate.md#interactive_transactions_refused)

## Modules

- [`capped`](capped.md): A library over an adapter that refuses replies past byte, cell and bind caps a test sets, the way a database plugin refuses a reply past its advertised limits. For store and control-plane tests of paged reads.
- [`paging`](paging.md): Checks that a paged listing returns what the full listing returns.
- [`postgres`](postgres.md): Two-pool PostgreSQL stores for tests that race two connections, on the disposable server `BOOKCLERK_TEST_POSTGRES_URL` names.

## Structs

### ProfileExec

```rust
pub struct ProfileExec {
    /* private fields */
}
```

Stands in for a database adapter's `executeAtomic`.

Each batch is admitted against the profile's capabilities the way the
adapter SDK admits it, run as one engine transaction under the profile's
result caps, and its reply checked the way the host checks a guest reply.
Injected faults are consumed one batch at a time.

#### ProfileExec::new

```rust
pub fn new(db: DatabaseConnection, caps: DbCapabilities) -> Self
```

Wraps `db` with `caps`.

#### ProfileExec::batch_sizes

```rust
pub fn batch_sizes(&self) -> Vec<usize>
```

Statement counts of every batch so far, including batches a fault
turned away.

#### ProfileExec::lose_next_replies

```rust
pub fn lose_next_replies(&self, n: u32)
```

Arms `n` lost replies: the batch is applied, the caller sees
`unavailable`.

#### ProfileExec::lock_next_requests

```rust
pub fn lock_next_requests(&self, n: u32)
```

Arms `n` lock-contention refusals: nothing is applied, the caller
sees `unavailable` naming `SQLITE_BUSY`.

#### ProfileExec::aim_faults_at

```rust
pub fn aim_faults_at(&self, prefix: Option<&str>)
```

Aims armed faults at batches with a statement whose SQL starts with
`prefix`, or at every batch when `None`.

Implements: `Debug`, `TypedAtomicExec`

### ProfileAtomic

```rust
pub struct ProfileAtomic {
    /* private fields */
}
```

Runs named atomic operations the way the plugin host sends them to a
database adapter, through a [`ProfileExec`](#profileexec).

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
database plugin under one [`Profile`](#profile).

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
and encoded bytes), leaving out a test's own [`uncapped`](#uncapped) reads.
With [`Self::batch_sizes`](#profilestorebatch_sizes), whose length counts the batches, this
is every round trip the store made to the database.

#### ProfileStore::lose_next_replies

```rust
pub fn lose_next_replies(&self, n: u32)
```

The next `n` batches are applied but their replies are lost: the
caller sees `unavailable`, the way a dropped RPC reply looks, and a
retry with the same operation id must not repeat the write.

#### ProfileStore::lock_next_requests

```rust
pub fn lock_next_requests(&self, n: u32)
```

The next `n` batches are refused with SQLite lock contention before
anything is applied, the way a busy file lock answers.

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

## Enums

### Profile

```rust
pub enum Profile {
    FirstParty,
    Minimum,
}
```

A capability advertisement a database plugin may present to the host.

Host and plugin database code is expected to pass under every profile:
what works on the shipped adapters must also work when a plugin
advertises only the host minimums.

**Variants**

- `FirstParty`: The shipped sqlite and Postgres adapters: 256 KiB inline results,
  streamed reads, the first-party statement and bind caps.
- `Minimum`: The smallest advertisement the host connects to
  (`DbCapabilities::host_minimum`, the BookclerkSQL v2 floor):
  128 KiB results, 64 KiB cells, 1,000 rows per statement, streamed
  reads at 16 MiB and 100,000 rows.

#### Profile::ALL

```rust
pub const ALL: [Profile; 2] = _
```

Every profile, in the order conformance runs report them.

#### Profile::name

```rust
pub fn name(self) -> &'static str
```

Stable name used in test output and the plugin tooling
(`first-party`, `minimum`).

#### Profile::parse

```rust
pub fn parse(name: &str) -> Option<Self>
```

Parses [`Self::name`](#profilename).

#### Profile::capabilities

```rust
pub fn capabilities(self) -> DbCapabilities
```

The capability advertisement this profile enforces.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

## Functions

### engine_error

```rust
pub fn engine_error(err: DbErr) -> PluginError
```

Maps an engine error onto the error the guest would answer with: a
typed `limit_exceeded` when the message carries one, `deadline_exceeded`
when the batch's deadline elapsed, otherwise the adapter's
classification of the failure.

`bookclerk-db-testkit` maps the engine errors of a plugin-owned binding
database the same way.

### uncapped

```rust
pub async fn uncapped<F, T>(read: F) -> T
where
    F: Future<Output = T>,
```

Runs `read`, a test's own look at the tables, past the profile's
result limits: the store's reads are held to them, but no plugin
serves an assertion in production.

### register_test_node

```rust
pub async fn register_test_node(store: &LibraryStore, node_id: &str)
```

Registers `node_id` as a shared node of the library in `store`, as a
daemon does at startup, so a test can record its heartbeats (which are
written only for a registered node).

#### Panics

Panics when the insert fails.
