# bookclerk_plugin_abi_sql::db_handles

Snapshot and read-write transaction handles on an adapter session
(BookclerkSQL v2, `AdapterDatabaseSession.openSnapshot` /
`beginTransaction` / `commitTransaction` / `rollbackTransaction`).

A handle is an opaque, unguessable id the adapter hands out. The host
never holds a transaction across calls itself: it holds the id, sends
batches through `executeOnHandle`, and ends the handle with a commit,
a rollback or `closeHandle`. The adapter ends a handle itself when its
lifetime passes. See `docs/plugins/sql-contract/v2.md`.

This module holds the shapes both ends share: the begin options, the
lifetime policy and its clamping, and the validation the host applies to
a handle id an adapter answers with (an untrusted boundary: the
`DbUnitHandleReply` reader applies it, and the `abi_decode` fuzz target
covers that reader).

| Item | Kind | Summary |
| --- | --- | --- |
| [`SnapshotOptions`](#snapshotoptions) | struct | Options of `AdapterDatabaseSession.openSnapshot`. |
| [`TransactionOptions`](#transactionoptions) | struct | Options of `AdapterDatabaseSession.beginTransaction`. |
| [`granted_lifetime`](#granted_lifetime) | function | The lifetime an adapter grants a request. |
| [`validate_handle_id`](#validate_handle_id) | function | Checks a handle id an adapter answered with before the host keeps it. |
| [`DEFAULT_TRANSACTION_MILLIS`](#default_transaction_millis) | constant | Lifetime a transaction gets when the caller asks for none (`0`): the host policy's starting value, 2 seconds. |
| [`HOST_MAX_TRANSACTION_MILLIS`](#host_max_transaction_millis) | constant | Longest transaction lifetime the host ever asks for, 10 seconds. A transaction holds a connection (and on SQLite the one writer) for its whole life, so it is kept short. |
| [`DEFAULT_SNAPSHOT_MILLIS`](#default_snapshot_millis) | constant | Lifetime an ordinary snapshot gets when the caller asks for none (`0`), 30 seconds. |
| [`HOST_MAX_SNAPSHOT_MILLIS`](#host_max_snapshot_millis) | constant | Longest ordinary snapshot lifetime the host asks for, 5 minutes. A long snapshot holds back SQLite WAL checkpoints and PostgreSQL old row versions. (Backup capture uses the separate maintenance read view.) |
| [`HOST_MIN_TRANSACTION_MILLIS`](#host_min_transaction_millis) | constant | Shortest transaction lifetime a BookclerkSQL v2 adapter may advertise (`maxTransactionMillis`): the host's default lifetime, so a default request is never clamped. |
| [`HOST_MIN_SNAPSHOT_MILLIS`](#host_min_snapshot_millis) | constant | Shortest snapshot lifetime a BookclerkSQL v2 adapter may advertise (`maxSnapshotMillis`): the host's default snapshot lifetime. |
| [`FIRST_PARTY_MAX_SESSION_HANDLES`](#first_party_max_session_handles) | constant | Handles one session of a first-party adapter may hold at once. |
| [`FIRST_PARTY_MAX_ADAPTER_HANDLES`](#first_party_max_adapter_handles) | constant | Handles open at once across every session of one first-party adapter process. |
| [`MAX_HANDLE_ID_BYTES`](#max_handle_id_bytes) | constant | Longest handle id, in bytes, the host accepts from an adapter. |

## Structs

### SnapshotOptions

```rust
pub struct SnapshotOptions {
    pub lifetime_ms: u32,
}
```

Options of `AdapterDatabaseSession.openSnapshot`.

**Fields**

- `lifetime_ms`: Requested lifetime in milliseconds; `0` means
  [`DEFAULT_SNAPSHOT_MILLIS`](#default_snapshot_millis). The adapter clamps it to its
  `maxSnapshotMillis`.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

### TransactionOptions

```rust
pub struct TransactionOptions {
    pub lifetime_ms: u32,
    pub label: String,
}
```

Options of `AdapterDatabaseSession.beginTransaction`.

**Fields**

- `lifetime_ms`: Requested lifetime in milliseconds; `0` means
  [`DEFAULT_TRANSACTION_MILLIS`](#default_transaction_millis). The adapter clamps it to its
  `maxTransactionMillis`. The lifetime starts when the begin is
  received, so a wait for a connection or the writer counts against it.
- `label`: Host operation name, for the adapter's logs only (never trusted for
  anything else). Empty when the caller gave none.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

## Functions

### granted_lifetime

```rust
pub fn granted_lifetime(requested_ms: u32, default_ms: u32, max_ms: u32) -> Duration
```

The lifetime an adapter grants a request.

#### Arguments

* `requested_ms` - The caller's lifetime in milliseconds, `0` for the
  default.
* `default_ms` - The lifetime `0` stands for.
* `max_ms` - The adapter's advertised ceiling (`0` means the handle kind
  is not offered; the caller checks that first).

#### Returns

`requested_ms` (or `default_ms` for `0`) clamped to `1..=max_ms`.

### validate_handle_id

```rust
pub fn validate_handle_id(id: &str) -> Result<()>
```

Checks a handle id an adapter answered with before the host keeps it.

A handle id is opaque, but it is echoed back into later calls and into
logs, so the host accepts only a short, printable token: 1 to
[`MAX_HANDLE_ID_BYTES`](#max_handle_id_bytes) bytes of ASCII letters, digits, `-`, `_`, `.` or
`:`.

#### Errors

`internal` naming the problem when the id is empty, too long or holds
another byte. The adapter answered something no conforming adapter
sends, so the handle is not used.

## Constants

### DEFAULT_TRANSACTION_MILLIS

```rust
pub const DEFAULT_TRANSACTION_MILLIS: u32 = 2_000;
```

Lifetime a transaction gets when the caller asks for none (`0`): the
host policy's starting value, 2 seconds.

### HOST_MAX_TRANSACTION_MILLIS

```rust
pub const HOST_MAX_TRANSACTION_MILLIS: u32 = 10_000;
```

Longest transaction lifetime the host ever asks for, 10 seconds. A
transaction holds a connection (and on SQLite the one writer) for its
whole life, so it is kept short.

### DEFAULT_SNAPSHOT_MILLIS

```rust
pub const DEFAULT_SNAPSHOT_MILLIS: u32 = 30_000;
```

Lifetime an ordinary snapshot gets when the caller asks for none (`0`),
30 seconds.

### HOST_MAX_SNAPSHOT_MILLIS

```rust
pub const HOST_MAX_SNAPSHOT_MILLIS: u32 = 300_000;
```

Longest ordinary snapshot lifetime the host asks for, 5 minutes. A long
snapshot holds back SQLite WAL checkpoints and PostgreSQL old row
versions. (Backup capture uses the separate maintenance read view.)

### HOST_MIN_TRANSACTION_MILLIS

```rust
pub const HOST_MIN_TRANSACTION_MILLIS: u32 = DEFAULT_TRANSACTION_MILLIS;
```

Shortest transaction lifetime a BookclerkSQL v2 adapter may advertise
(`maxTransactionMillis`): the host's default lifetime, so a default
request is never clamped.

### HOST_MIN_SNAPSHOT_MILLIS

```rust
pub const HOST_MIN_SNAPSHOT_MILLIS: u32 = DEFAULT_SNAPSHOT_MILLIS;
```

Shortest snapshot lifetime a BookclerkSQL v2 adapter may advertise
(`maxSnapshotMillis`): the host's default snapshot lifetime.

### FIRST_PARTY_MAX_SESSION_HANDLES

```rust
pub const FIRST_PARTY_MAX_SESSION_HANDLES: u32 = 8;
```

Handles one session of a first-party adapter may hold at once.

### FIRST_PARTY_MAX_ADAPTER_HANDLES

```rust
pub const FIRST_PARTY_MAX_ADAPTER_HANDLES: u32 = 32;
```

Handles open at once across every session of one first-party adapter
process.

### MAX_HANDLE_ID_BYTES

```rust
pub const MAX_HANDLE_ID_BYTES: usize = 128;
```

Longest handle id, in bytes, the host accepts from an adapter.
