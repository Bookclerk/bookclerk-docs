# bookclerk_db_exec::locks

Adapter side of named transaction locks and skip-locked claims
(`AdapterExecuteRequest.locks` / `skipLockedStatements`, see
[`bookclerk_plugin_abi::db_locks`](../bookclerk_plugin_abi_sql/db_locks.md)).

PostgreSQL takes each lock with `pg_advisory_xact_lock` on the name's
engine key, in ascending key order, inside the request's transaction, so
the lock is released when that transaction ends. SQLite has one writer:
every batch and transaction handle begins with `BEGIN IMMEDIATE`, which
already excludes every other writer for the whole transaction, so a lock
needs no statement there.

A skip-locked claim gets `FOR UPDATE SKIP LOCKED` on its candidate
subquery on PostgreSQL; SQLite runs it as written.

| Item | Kind | Summary |
| --- | --- | --- |
| [`lock_statement`](#lock_statement) | function | The statement that takes `locks` on PostgreSQL, or `None` when there is nothing to take or the engine needs no statement. |
| [`acquire_txn_locks`](#acquire_txn_locks) | function | Takes `locks` inside the transaction `conn` runs on. |
| [`begin_for_locks`](#begin_for_locks) | function | Begins a transaction on `db` that may take named locks after reads: on PostgreSQL it runs `READ COMMITTED` whatever the database's default, so every statement after a lock reads what committed before it started; other engines begin as usual. |
| [`lower_skip_locked`](#lower_skip_locked) | function | `lowered` with the skip-locked clause a claim gets on `backend`: the candidate subquery locks the rows it picks and passes over rows another transaction holds on PostgreSQL; other engines run it unchanged. |

## Functions

### lock_statement

```rust
pub fn lock_statement(backend: DatabaseBackend, locks: &[TxnLockName]) -> Option<String>
```

The statement that takes `locks` on PostgreSQL, or `None` when there is
nothing to take or the engine needs no statement.

One `SELECT` takes every lock left to right in ascending key order, so a
request costs one round trip however many locks it names. The keys are
integers the host derived, written as literals (no binds to plan).

### acquire_txn_locks

```rust
pub async fn acquire_txn_locks<C: ConnectionTrait>(
    conn: &C,
    locks: &[TxnLockName],
) -> Result<(), DbErr>
```

Takes `locks` inside the transaction `conn` runs on.

The wait counts against the transaction's `statement_timeout` (set from
the request deadline), so it is bounded like any statement; a deadlock is
the engine's `40P01`, a confirmed abort the caller may retry.

#### Errors

Returns the engine's error when a lock cannot be taken.

### begin_for_locks

```rust
pub async fn begin_for_locks(
    db: &DatabaseConnection,
) -> Result<DatabaseTransaction, DbErr>
```

Begins a transaction on `db` that may take named locks after reads: on
PostgreSQL it runs `READ COMMITTED` whatever the database's default, so
every statement after a lock reads what committed before it started;
other engines begin as usual.

For the host's in-process fallbacks, which take their locks partway
through a transaction they began themselves.

#### Errors

Returns the engine's error when the transaction cannot begin.

### lower_skip_locked

```rust
pub fn lower_skip_locked(
    backend: DatabaseBackend,
    lowered: String,
) -> Result<String, DbErr>
```

`lowered` with the skip-locked clause a claim gets on `backend`: the
candidate subquery locks the rows it picks and passes over rows another
transaction holds on PostgreSQL; other engines run it unchanged.

#### Errors

`DbErr::Custom` when `lowered` is not of the claim shape (the request
was checked on decode, so this is a lowering that broke the shape).
