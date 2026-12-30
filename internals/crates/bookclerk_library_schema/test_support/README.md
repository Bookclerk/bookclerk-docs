# bookclerk_library_schema::test_support

The profile executor and helpers a database test needs below the store.

A [`Profile`](#profile) is a capability advertisement a database plugin may present;
[`ProfileExec`](#profileexec) runs host batches on a bare connection the way an adapter
guest would under that advertisement. The library's `test_support` builds
its profile store on these, and `bookclerk-db-testkit` its binding and
adapter suites.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ProfileExec`](#profileexec) | struct | Stands in for a database adapter's `executeAtomic`. |
| [`Profile`](#profile) | enum | A capability advertisement a database plugin may present to the host. |
| [`engine_error`](#engine_error) | function | Maps an engine error onto the error the guest would answer with: a typed `limit_exceeded` when the message carries one, `deadline_exceeded` when the batch's deadline elapsed, otherwise the adapter's classification of the failure. |
| [`check_host_statement`](#check_host_statement) | function | Type-checks one plain SeaORM statement against the host schema, as the plugin host's proxy does before it sends the statement to a database plugin. |
| [`uncapped`](#uncapped) | function | Runs `read`, a test's own look at the tables, past the profile's result limits: the store's reads are held to them, but no plugin serves an assertion in production. |

## Re-exports

- [`bookclerk_db_exec::begin_gate::ReadTally`](../../bookclerk_db_exec/begin_gate.md#readtally)
- [`bookclerk_db_exec::begin_gate::INTERACTIVE_TRANSACTIONS_REFUSED`](../../bookclerk_db_exec/begin_gate.md#interactive_transactions_refused)

## Modules

- [`paging`](paging.md): Checks that a paged listing returns what the full listing returns.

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

#### ProfileExec::replies_left_to_lose

```rust
pub fn replies_left_to_lose(&self) -> u32
```

How many armed lost replies no batch has taken yet, so a test can
tell that its fault reached the write it was meant for.

#### ProfileExec::lock_next_requests

```rust
pub fn lock_next_requests(&self, n: u32)
```

Arms `n` lock-contention refusals: nothing is applied, the caller
sees `unavailable` naming `SQLITE_BUSY`.

#### ProfileExec::yield_next_requests

```rust
pub fn yield_next_requests(&self, n: u32)
```

Arms `n` batches to step aside once before they run, holding no lock,
so a test that polls the write by hand can let another one go first.

#### ProfileExec::aim_faults_at

```rust
pub fn aim_faults_at(&self, prefix: Option<&str>)
```

Aims armed faults at batches with a statement whose SQL starts with
`prefix`, or at every batch when `None`.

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

### check_host_statement

```rust
pub fn check_host_statement(
    statement: &Statement,
    path: StatementPath,
) -> Result<(), DbErr>
```

Type-checks one plain SeaORM statement against the host schema, as the
plugin host's proxy does before it sends the statement to a database
plugin.

The in-process engines that tests open accept more SQL than
`BookclerkSQL` v1 does. They arm this check
([`check_statements`](../../bookclerk_db_exec/begin_gate.md#begingatehandlecheck_statements)),
so a query the contract leaves out fails its test instead of failing in
production.

#### Errors

Returns `sea_orm::DbErr::Custom` naming what the contract refuses, or
the bind that has no wire value.

### uncapped

```rust
pub async fn uncapped<F, T>(read: F) -> T
where
    F: Future<Output = T>,
```

Runs `read`, a test's own look at the tables, past the profile's
result limits: the store's reads are held to them, but no plugin
serves an assertion in production.
