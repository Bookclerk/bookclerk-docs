# bookclerk_library::store_txn

Named, deadline-bound store transactions (BookclerkSQL v2).

A store operation that needs more than one atomic batch runs its
statements inside one adapter transaction through
[`LibraryStore::run_store_transaction`](README.md#librarystorerun_store_transaction). The wrapper owns the rules of
the v2 contract (`docs/plugins/sql-contract/v2.md`, "Receipts and retries"):

- every attempt is one serializable transaction with a deadline (2
  seconds by default, 10 at most) that the adapter enforces;
- one logical deadline covers every attempt and the backoff between
  them;
- the receipt row in `bookclerk_receipts` is claimed as the first write
  of each attempt and holds the committed result, so a retry, a
  concurrent duplicate or a resume after an unknown outcome is answered
  from it instead of running the body again;
- only a confirmed abort the engine marks retryable (serialization
  failure, deadlock, SQLite busy) is retried, read from typed codes;
- a commit whose outcome is unknown is resolved from the receipt in a
  fresh read, and otherwise surfaces as
  [`LibraryError::OutcomeUnknown`](README.md#libraryerror) carrying the operation id, which the
  caller resumes with the same [`StoreOperation`](#storeoperation).

The body gets a [`StoreTransaction`](../bookclerk_db_exec/README.md#storetransaction), a SeaORM connection bound to the
transaction, and must touch nothing but it: no clock, network, file,
spawn or event outside the database (values a retry must see unchanged
are computed before and passed in), and no side effect before the commit
is confirmed. `scripts/check-db-plugin-isolation.py` flags the common
breaks of that rule inside the closures handed to the wrapper.

| Item | Kind | Summary |
| --- | --- | --- |
| [`StoreTxnAttempt`](#storetxnattempt) | trait | One attempt of a store transaction, open on the adapter. |
| [`StoreTxnBackend`](#storetxnbackend) | trait | Opens store transaction attempts on the database plugin. |
| [`StoreOperationId`](#storeoperationid) | struct | The stable identity of one logical store request. |
| [`StoreOperation`](#storeoperation) | struct | One named store operation: what the receipt binds and the deadlines it runs under. |
| [`StoreOutcome`](#storeoutcome) | struct | What `LibraryStore::run_store_transaction` answers. |
| [`StoreCommit`](#storecommit) | enum | How a commit ended. |
| [`StoreTxnFuture`](#storetxnfuture) | type alias | The body of a store operation: statements on the transaction only. |
| [`STORE_TXN_DEFAULT_MILLIS`](#store_txn_default_millis) | constant | Default lifetime of one attempt, in milliseconds. |
| [`STORE_TXN_MAX_MILLIS`](#store_txn_max_millis) | constant | Longest lifetime an attempt may ask for, in milliseconds. |
| [`STORE_TXN_MAX_ATTEMPTS`](#store_txn_max_attempts) | constant | Attempts one operation gets before a retryable abort is returned. |
| [`STORE_TXN_DEFAULT_DEADLINE`](#store_txn_default_deadline) | constant | Default logical deadline of one operation: every attempt and backoff. |
| [`STORE_RECEIPT_HORIZON_HOURS`](#store_receipt_horizon_hours) | constant | How long a committed store receipt answers replays (the v2 replay horizon). |

## Re-exports

- [`bookclerk_db_exec::StoreTransaction`](../bookclerk_db_exec/README.md#storetransaction)

## Traits

### StoreTxnAttempt

```rust
pub trait StoreTxnAttempt: Send + Sync {
    fn transaction(&self) -> &StoreTransaction;
    fn is_retryable_abort(&self, err: &LibraryError) -> bool;
    fn commit<'async_trait>(
        self: Box<Self>,
    ) -> Pin<Box<dyn Future<Output = StoreCommit> + Send + 'async_trait>>
    where
        Self: 'async_trait,;
    fn rollback<'async_trait>(
        self: Box<Self>,
    ) -> Pin<Box<dyn Future<Output = ()> + Send + 'async_trait>>
    where
        Self: 'async_trait,;
}
```

One attempt of a store transaction, open on the adapter.

#### StoreTxnAttempt::transaction

```rust
fn transaction(&self) -> &StoreTransaction
```

The connection the body runs on.

#### StoreTxnAttempt::is_retryable_abort

```rust
fn is_retryable_abort(&self, err: &LibraryError) -> bool
```

Whether `err`, returned by a statement of this attempt, is a
confirmed abort the engine marks retryable. Reads typed codes only:
on a native connection that is the driver code of a
[`LibraryError::Orm`](README.md#libraryerror), so a body propagates statement errors with
`.map_err(LibraryError::Orm)` rather than `LibraryError::from_db_err`
(which keeps only the message); an adapter attempt reads the code the
adapter answered on the wire instead.

#### StoreTxnAttempt::commit

```rust
fn commit<'async_trait>(
    self: Box<Self>,
) -> Pin<Box<dyn Future<Output = StoreCommit> + Send + 'async_trait>>
where
    Self: 'async_trait,
```

Commits the attempt.

#### StoreTxnAttempt::rollback

```rust
fn rollback<'async_trait>(
    self: Box<Self>,
) -> Pin<Box<dyn Future<Output = ()> + Send + 'async_trait>>
where
    Self: 'async_trait,
```

Rolls the attempt back; an attempt the adapter already ended is
left as it is.

### StoreTxnBackend

```rust
pub trait StoreTxnBackend: Send + Sync {
    fn begin<'life0, 'life1, 'async_trait>(
        &'life0 self,
        label: &'life1 str,
        lifetime_ms: u32,
    ) -> Pin<Box<dyn Future<Output = Result<Box<dyn StoreTxnAttempt>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
}
```

Opens store transaction attempts on the database plugin.

#### StoreTxnBackend::begin

```rust
fn begin<'life0, 'life1, 'async_trait>(
    &'life0 self,
    label: &'life1 str,
    lifetime_ms: u32,
) -> Pin<Box<dyn Future<Output = Result<Box<dyn StoreTxnAttempt>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Begins one serializable attempt.

##### Arguments

* `label` - The operation name, for the adapter's logs.
* `lifetime_ms` - The attempt's lifetime; the adapter rolls it back
  when it passes before commit is sent.

##### Errors

Returns when the adapter cannot open a transaction in time.

## Structs

### StoreOperationId

```rust
pub struct StoreOperationId(/* private */);
```

The stable identity of one logical store request.

Every attempt, retry and resume of the request reuses it; reusing it for
other inputs is refused.

#### StoreOperationId::new

```rust
pub fn new() -> Self
```

A fresh random id (UUID v4).

#### StoreOperationId::parse

```rust
pub fn parse(id: &str) -> Result<Self>
```

Parses an id the caller kept, for example from an earlier
[`LibraryError::OutcomeUnknown`](README.md#libraryerror).

##### Errors

[`LibraryError::Invalid`](README.md#libraryerror) unless `id` is 1 to 128 bytes of ASCII
letters, digits, `-`, `_`, `.` or `:`.

#### StoreOperationId::as_str

```rust
pub fn as_str(&self) -> &str
```

The id as stored in `bookclerk_receipts.operation_id`.

Implements: `Clone`, `Debug`, `Default`, `Display`, `Eq`, `Hash`, `PartialEq`

### StoreOperation

```rust
pub struct StoreOperation {
    /* private fields */
}
```

One named store operation: what the receipt binds and the deadlines it
runs under.

#### StoreOperation::new

```rust
pub fn new(
    name: &'static str,
    version: u32,
    id: StoreOperationId,
    inputs: &impl Serialize,
) -> Result<Self>
```

Describes one request of the operation `name`.

##### Arguments

* `name` - Operation name, stable across releases.
* `version` - Operation version.
* `id` - The logical request; reuse it to retry or resume.
* `inputs` - Every input the body reads besides the database,
  computed once before the first attempt (ids, timestamps, tokens).

##### Errors

[`LibraryError::Other`](README.md#libraryerror) when `inputs` cannot be serialized.

#### StoreOperation::with_lifetime

```rust
pub fn with_lifetime(self, lifetime: Duration) -> Self
```

Sets each attempt's lifetime, clamped to 1 ms ..
[`STORE_TXN_MAX_MILLIS`](#store_txn_max_millis) (the adapter may clamp it further).

#### StoreOperation::with_deadline

```rust
pub fn with_deadline(self, deadline: Duration) -> Self
```

Sets the logical deadline over every attempt and the backoff between
them.

#### StoreOperation::id

```rust
pub fn id(&self) -> &StoreOperationId
```

The logical request.

Implements: `Clone`, `Debug`

### StoreOutcome

```rust
pub struct StoreOutcome<T> {
    pub value: T,
    pub replayed: bool,
}
```

What [`LibraryStore::run_store_transaction`](README.md#librarystorerun_store_transaction) answers.

**Fields**

- `value`: The operation's committed result.
- `replayed`: True when the result came from an earlier commit of the same
  operation id (a retry, a duplicate or a resume), not this call's.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### StoreCommit

```rust
pub enum StoreCommit {
    Committed,
    Aborted { retryable: bool, error: LibraryError },
    Unknown(String),
}
```

How a commit ended.

**Variants**

- `Committed`: Confirmed by the engine.
- `Aborted`: Confirmed rolled back.
  - `retryable`: Whether the engine marked the abort retryable (serialization
    failure, deadlock, SQLite busy).
  - `error`: Why it rolled back.
- `Unknown`: Commit was sent and no confirmation came back.

Implements: `Debug`

## Type aliases

### StoreTxnFuture

```rust
pub type StoreTxnFuture<'t, T> = Pin<Box<dyn Future<Output = Result<T>> + Send + 't>>;
```

The body of a store operation: statements on the transaction only.

## Constants

### STORE_TXN_DEFAULT_MILLIS

```rust
pub const STORE_TXN_DEFAULT_MILLIS: u32 = bookclerk_plugin_abi::DEFAULT_TRANSACTION_MILLIS;
```

Default lifetime of one attempt, in milliseconds.

### STORE_TXN_MAX_MILLIS

```rust
pub const STORE_TXN_MAX_MILLIS: u32 = bookclerk_plugin_abi::HOST_MAX_TRANSACTION_MILLIS;
```

Longest lifetime an attempt may ask for, in milliseconds.

### STORE_TXN_MAX_ATTEMPTS

```rust
pub const STORE_TXN_MAX_ATTEMPTS: u32 = 4;
```

Attempts one operation gets before a retryable abort is returned.

### STORE_TXN_DEFAULT_DEADLINE

```rust
pub const STORE_TXN_DEFAULT_DEADLINE: Duration = _;
```

Default logical deadline of one operation: every attempt and backoff.

### STORE_RECEIPT_HORIZON_HOURS

```rust
pub const STORE_RECEIPT_HORIZON_HOURS: i64 = 24;
```

How long a committed store receipt answers replays (the v2 replay
horizon).
