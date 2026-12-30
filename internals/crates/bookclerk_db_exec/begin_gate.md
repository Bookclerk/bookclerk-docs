# bookclerk_db_exec::begin_gate

A SeaORM proxy wrapper that refuses interactive transactions the way an
external database adapter does.

Production hosts reach every database through an adapter guest whose
session answers `begin()` with `unsupported`. A test that opens an engine
proxy directly gets a working `begin()` instead, so a host write that
opens an interactive transaction passes the test and fails in production.
Wrapping the engine proxy in a [`BeginGate`](#begingate) closes that gap.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ReadTally`](#readtally) | struct | What the plain reads through a `BeginGate` have cost so far: the reads the code under test made outside an atomic batch, not a test's own look at the tables (`with_uncapped_reads`). |
| [`ReadCaps`](#readcaps) | struct | The result limits a database plugin holds a host's plain proxy read to. |
| [`BeginGateHandle`](#begingatehandle) | struct | The test's handle on a `BeginGate`: the refusal switch and the count. |
| [`BeginGate`](#begingate) | struct | An engine proxy whose `begin()` can be refused. |
| [`StatementPath`](#statementpath) | enum | Which way SeaORM sent a plain statement. |
| [`with_batch_in_progress`](#with_batch_in_progress) | function | Runs `batch` with every gate open for the transaction it opens. |
| [`with_uncapped_reads`](#with_uncapped_reads) | function | Runs `read` with plain statements let past the `ReadCaps` and the `StatementCheck` set by `BeginGateHandle::cap_reads` and `BeginGateHandle::check_statements`: for a test's own look at the tables, which no plugin serves in production. |
| [`StatementCheck`](#statementcheck) | type alias | Refuses a plain statement whose SQL the plugin host would refuse to send. |
| [`INTERACTIVE_TRANSACTIONS_REFUSED`](#interactive_transactions_refused) | constant | The message the host sees when a guest refuses `begin()`. |

## Structs

### ReadTally

```rust
pub struct ReadTally {
    pub statements: u64,
    pub rows: u64,
    pub bytes: u64,
}
```

What the plain reads through a [`BeginGate`](#begingate) have cost so far: the
reads the code under test made outside an atomic batch, not a test's
own look at the tables ([`with_uncapped_reads`](#with_uncapped_reads)).

A test takes one before and one after the code it measures and holds
the difference to a budget, so a change that reads more of the library
fails there.

**Fields**

- `statements`: Read statements sent.
- `rows`: Rows returned.
- `bytes`: Encoded JSON bytes of the rows returned.

#### ReadTally::since

```rust
pub fn since(&self, earlier: &Self) -> Self
```

What was read between `earlier` and this tally.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

### ReadCaps

```rust
pub struct ReadCaps {
    pub max_rows: u32,
    pub max_bytes: u32,
    pub max_cell_bytes: u32,
}
```

The result limits a database plugin holds a host's plain proxy read to.

A plugin that streams results answers a read up to its streamed budget;
one that does not, up to its inline `maxResultRows` / `maxResultBytes`.
Every cell is held to `maxCellBytes` either way. `0` is unlimited.

**Fields**

- `max_rows`: Most rows one read returns.
- `max_bytes`: Most encoded JSON bytes of one read's rows.
- `max_cell_bytes`: Most UTF-8 (or base64 blob) bytes of one cell.

#### ReadCaps::from_capabilities

```rust
pub fn from_capabilities(caps: &DbCapabilities) -> Self
```

The limits `caps` puts on a plain read: its streamed budget when it
streams, else its inline result limits.

#### ReadCaps::check

```rust
pub fn check(&self, rows: &[ProxyRow]) -> Result<(), DbErr>
```

Checks `rows` against these limits, the way an adapter refuses a
reply: a typed `limit_exceeded` message naming the limit passed.

##### Errors

Returns `DbErr::Custom` carrying the typed limit message.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

### BeginGateHandle

```rust
pub struct BeginGateHandle(/* private */);
```

The test's handle on a [`BeginGate`]: the refusal switch and the count.

#### BeginGateHandle::refuse

```rust
pub fn refuse(&self, refusing: bool)
```

Switches refusal on or off.

A gate starts open, so schema application and other setup can use
the engine's transactions; the test switches it to refusing before
running the code under test.

#### BeginGateHandle::refused

```rust
pub fn refused(&self) -> u32
```

Refused `begin()` calls so far.

#### BeginGateHandle::read_tally

```rust
pub fn read_tally(&self) -> ReadTally
```

What the code under test's plain reads have cost so far.

#### BeginGateHandle::cap_reads

```rust
pub fn cap_reads(&self, caps: Option<ReadCaps>)
```

Holds every plain read outside an atomic batch to `caps` (`None`
lifts the limits). Batches are held to their own limits by their
executor.

#### BeginGateHandle::check_statements

```rust
pub fn check_statements(&self, check: Option<StatementCheck>)
```

Runs `check` on every plain statement outside an atomic batch before
the engine sees it (`None` lifts the check). An engine accepts more
SQL than the contract does, so without this a query can pass its
test and be refused in production.

Implements: `Clone`, `Debug`

### BeginGate

```rust
pub struct BeginGate {
    /* private fields */
}
```

An engine proxy whose `begin()` can be refused.

While refusing, a `begin()` from the code under test records the proxy's
fail-closed per-task fault, and the gate answers every statement inside
the transaction with [`INTERACTIVE_TRANSACTIONS_REFUSED`](#interactive_transactions_refused) (the adapters
refuse statements after a failed begin the same way, so none autocommits);
the matching commit or rollback clears the fault without touching the
engine, which never opened a transaction. Batches run inside [`with_batch_in_progress`](#with_batch_in_progress) pass
through: they are the adapter's atomic batches, not interactive
transactions.

#### BeginGate::new

```rust
pub fn new(inner: impl ProxyDatabaseTrait + 'static) -> (Self, BeginGateHandle)
```

Wraps `inner`. The gate starts open.

Implements: `Debug`, `ProxyDatabaseTrait`

## Enums

### StatementPath

```rust
pub enum StatementPath {
    Query,
    Execute,
}
```

Which way SeaORM sent a plain statement.

**Variants**

- `Query`: A statement whose rows the caller reads.
- `Execute`: A statement the caller only runs.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### with_batch_in_progress

```rust
pub async fn with_batch_in_progress<F, T>(batch: F) -> T
where
    F: Future<Output = T>,
```

Runs `batch` with every gate open for the transaction it opens.

### with_uncapped_reads

```rust
pub async fn with_uncapped_reads<F, T>(read: F) -> T
where
    F: Future<Output = T>,
```

Runs `read` with plain statements let past the [`ReadCaps`](#readcaps) and the
[`StatementCheck`](#statementcheck) set by [`BeginGateHandle::cap_reads`](#begingatehandlecap_reads) and
[`BeginGateHandle::check_statements`]: for a test's own look at the
tables, which no plugin serves in production.

## Type aliases

### StatementCheck

```rust
pub type StatementCheck = fn(&Statement, StatementPath) -> Result<(), DbErr>;
```

Refuses a plain statement whose SQL the plugin host would refuse to
send.

## Constants

### INTERACTIVE_TRANSACTIONS_REFUSED

```rust
pub const INTERACTIVE_TRANSACTIONS_REFUSED: &str = "unsupported: interactive adapter transactions";
```

The message the host sees when a guest refuses `begin()`.

Matches the native-behind-workerd gateway's answer, so a test that
matches on it also matches production logs.
