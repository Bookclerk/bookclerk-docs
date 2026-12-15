# bookclerk_plugin_abi_sql::db_locks

Named transaction-scoped locks and skip-locked claims
(`AdapterExecuteRequest.locks` and `skipLockedStatements`).

A host request may name locks the adapter takes before its first
statement and holds until its transaction ends ([`TxnLockName`](#txnlockname)). Every
adapter honours them: PostgreSQL maps each name to
`pg_advisory_xact_lock` on [`TxnLockName::engine_key`](#txnlocknameengine_key), and a
single-writer engine (SQLite) already holds its writer lock for the whole
transaction. Locks are always taken in ascending engine-key order
([`ordered_lock_keys`](#ordered_lock_keys)), so the locks of one request never wait on each
other in a cycle. A transaction handle keeps the locks its earlier
requests took, so handles that take locks over several requests can still
deadlock; the engine then aborts one of them.

A request may also mark statements as **skip-locked claims**: an
`UPDATE` whose `WHERE` starts with `<column> IN (SELECT <column> FROM
<same table> ...)`, so choosing a candidate and claiming it is one
statement ([`claim_subquery_end`](#claim_subquery_end)). PostgreSQL appends
`FOR UPDATE SKIP LOCKED` to that subquery, so claimers pass over each
other's rows instead of queueing; other engines run it as written.

Everything here is sans-IO, so the `abi_decode` fuzz target, the host
and the adapters drive the same checks.

| Item | Kind | Summary |
| --- | --- | --- |
| [`TxnLockName`](#txnlockname) | struct | A validated transaction lock name: 1 to `MAX_TXN_LOCK_NAME_BYTES` bytes of `a`-`z`, `0`-`9`, `_`, `-`, `.` and `:`, starting with a letter. |
| [`validate_txn_locks`](#validate_txn_locks) | function | Checks a request's lock list: at most `MAX_TXN_LOCKS_PER_REQUEST` names and no name twice. |
| [`ordered_lock_keys`](#ordered_lock_keys) | function | The engine keys of `locks` in the order every adapter takes them: ascending, each key once (two names whose keys collide take one lock). |
| [`validate_skip_locked_statements`](#validate_skip_locked_statements) | function | Checks a request's skip-locked statement indexes against its statements' SQL: at most `MAX_TXN_LOCKS_PER_REQUEST` indexes, each below the statement count, no repeats, and each naming a statement of the claim shape (`claim_subquery_end`). |
| [`claim_subquery_end`](#claim_subquery_end) | function | Finds the candidate subquery of a skip-locked claim and answers the byte offset of its closing parenthesis, where PostgreSQL appends `FOR UPDATE SKIP LOCKED`. |
| [`postgres_skip_locked_claim`](#postgres_skip_locked_claim) | function | `sql` with `FOR UPDATE SKIP LOCKED` appended to its claim subquery (`claim_subquery_end`), for PostgreSQL. |
| [`MAX_TXN_LOCKS_PER_REQUEST`](#max_txn_locks_per_request) | constant | Most locks, and most skip-locked statements, on one adapter execute request. |
| [`MAX_TXN_LOCK_NAME_BYTES`](#max_txn_lock_name_bytes) | constant | Longest `TxnLockName`, in bytes. |

## Structs

### TxnLockName

```rust
pub struct TxnLockName(/* private */);
```

A validated transaction lock name: 1 to [`MAX_TXN_LOCK_NAME_BYTES`](#max_txn_lock_name_bytes)
bytes of `a`-`z`, `0`-`9`, `_`, `-`, `.` and `:`, starting with a
letter.

The name carries no authority; it only says which callers exclude each
other. Names are compared byte for byte.

#### TxnLockName::parse

```rust
pub fn parse(name: &str) -> Result<Self>
```

Parses a lock name.

##### Errors

`invalid_params` when `name` is empty, too long, does not start with
`a`-`z`, or holds a byte outside `a`-`z`, `0`-`9`, `_`, `-`, `.`, `:`.

#### TxnLockName::as_str

```rust
pub fn as_str(&self) -> &str
```

The name as it travels on the wire.

#### TxnLockName::engine_key

```rust
pub fn engine_key(&self) -> i64
```

The signed 64-bit engine key the name maps to: the first eight bytes
of SHA-256 over a fixed domain separator and the name, big-endian.

Stable across releases and processes, so every host and adapter on
one database maps a name to the same key. Two names that collide only
exclude each other more than they need to; they never exclude less.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

## Functions

### validate_txn_locks

```rust
pub fn validate_txn_locks(locks: &[TxnLockName]) -> Result<()>
```

Checks a request's lock list: at most [`MAX_TXN_LOCKS_PER_REQUEST`](#max_txn_locks_per_request)
names and no name twice.

#### Errors

`invalid_params` when the list is too long or repeats a name.

### ordered_lock_keys

```rust
pub fn ordered_lock_keys(locks: &[TxnLockName]) -> Vec<i64>
```

The engine keys of `locks` in the order every adapter takes them:
ascending, each key once (two names whose keys collide take one lock).

### validate_skip_locked_statements

```rust
pub fn validate_skip_locked_statements(
    indexes: &[u32],
    statement_sql: &[&str],
) -> Result<()>
```

Checks a request's skip-locked statement indexes against its statements'
SQL: at most [`MAX_TXN_LOCKS_PER_REQUEST`](#max_txn_locks_per_request) indexes, each below the
statement count, no repeats, and each naming a statement of the claim
shape ([`claim_subquery_end`](#claim_subquery_end)).

#### Errors

`invalid_params` when an index is out of range or repeated, the list is
too long, or a marked statement is not a claim.

### claim_subquery_end

```rust
pub fn claim_subquery_end(sql: &str) -> Result<usize>
```

Finds the candidate subquery of a skip-locked claim and answers the byte
offset of its closing parenthesis, where PostgreSQL appends
`FOR UPDATE SKIP LOCKED`.

The claim shape, in canonical or lowered SQL:

```text
UPDATE <table> SET ... WHERE <column> IN (
    SELECT <column> FROM <table> [WHERE ...] [ORDER BY ...] [LIMIT ...]
) [AND ...] [RETURNING ...]
```

The subquery reads the updated table alone (no join, no second source,
no grouping, aggregation window or set operation), selects the column
the outer `WHERE` compares, and the statement carries no comments.

#### Errors

`invalid_params` when `sql` is not of that shape.

### postgres_skip_locked_claim

```rust
pub fn postgres_skip_locked_claim(sql: &str) -> Result<String>
```

`sql` with `FOR UPDATE SKIP LOCKED` appended to its claim subquery
([`claim_subquery_end`](#claim_subquery_end)), for PostgreSQL.

#### Errors

`invalid_params` when `sql` is not of the claim shape.

## Constants

### MAX_TXN_LOCKS_PER_REQUEST

```rust
pub const MAX_TXN_LOCKS_PER_REQUEST: u32 = crate::plugin_capnp::MAX_TXN_LOCKS_PER_REQUEST;
```

Most locks, and most skip-locked statements, on one adapter execute
request.

### MAX_TXN_LOCK_NAME_BYTES

```rust
pub const MAX_TXN_LOCK_NAME_BYTES: u32 = crate::plugin_capnp::MAX_TXN_LOCK_NAME_BYTES;
```

Longest [`TxnLockName`](#txnlockname), in bytes.
