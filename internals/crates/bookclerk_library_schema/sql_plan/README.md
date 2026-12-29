# bookclerk_library_schema::sql_plan

Host-owned generic SQL atomic plans for database adapters.
Host-owned SQL atomic plans for database plugins.

The library compiles Bookclerk domain operations into a typed
[`bookclerk_plugin_abi::ExecuteRequest`](../../bookclerk_plugin_abi_sql/db_execute.md#executerequest) plus host-only
[`crate::sql_plan::host_ir::AtomicSelection`](host_ir.md#atomicselection) indexes. Database guests
execute the statements as one transaction and return a typed
[`bookclerk_plugin_abi::ExecuteReply`](../../bookclerk_plugin_abi_sql/db_execute.md#executereply).

| Item | Kind | Summary |
| --- | --- | --- |
| [`PlanStmtResult`](#planstmtresult) | struct | Rows produced by one plan statement. |
| [`CompiledAtomic`](#compiledatomic) | struct | Compiled typed request plus host result-selection indexes. |
| [`event_inflight_lock`](#event_inflight_lock) | function | The lock that serializes in-flight event claims for one plugin and resource class (`COUNT` of running deliveries then the claim `UPDATE`). |
| [`job_queue_lock`](#job_queue_lock) | function | The lock that serializes job admission (`COUNT` of active jobs then `INSERT`) and scratch-quota reservation (`SUM` then `UPDATE`). |
| [`link_code_lock`](#link_code_lock) | function | The lock that serializes making and using up link codes for one plugin: both read `plugin_link_codes` before they write. |
| [`lock_in_process`](#lock_in_process) | function | Takes `locks` on the caller's open transaction, for the in-process fallbacks local tools and tests run without a database plugin. |
| [`transcript_lock`](#transcript_lock) | function | The lock that serializes the batches that remove or publish the transcript rows of one edition. |
| [`validate_plan`](#validate_plan) | function | Rejects a compiled plan that exceeds negotiated guest limits or has out-of-range selectors. |
| [`validate_execute_request`](#validate_execute_request) | function | Rejects a typed `ExecuteRequest` that exceeds negotiated guest limits. |
| [`validate_proven_execute_request`](#validate_proven_execute_request) | function | After host typecheck, reject a resolved batch whose proven lowered size exceeds negotiated `maxLoweredStatementBytes`. |
| [`authorize_typed_request`](#authorize_typed_request) | function | Host-authorizes a guest typed batch: overwrite statement kinds, enforce negotiated caps, and stamp the canonical Cap'n request hash. |
| [`admit_typed_request`](#admit_typed_request) | function | Whether `authorize_typed_request` would accept `req`, without paying for its digest. |
| [`execute_guest_atomic_with`](#execute_guest_atomic_with) | function | Authorizes, receipt-wraps, executes, and unwraps one guest typed batch. |
| [`authorize_guest_typed_request`](#authorize_guest_typed_request) | function | Authorizes a **guest-authored** typed batch. |
| [`wake_page_for_max_binds`](#wake_page_for_max_binds) | function | Wake page size from negotiated `maxBinds` (SET/EXISTS overhead is 4 binds). |
| [`host_statement_kind`](#host_statement_kind) | function | Host-authored statement shape for the wire `kind` field. |
| [`proxy_read_kind`](#proxy_read_kind) | function | Kind for a SeaORM proxy **read**. `SELECT`/`WITH`/`VALUES` become `Select` (LIMIT-wrapped). `RETURNING` stays `Returning`. Everything else (PRAGMA, schema introspection) is `Returning` so it is not LIMIT-wrapped. |
| [`unquote_sea_identifiers`](#unquote_sea_identifiers) | function | Drops SeaORM double-quoted identifiers so typed execute sees SQL v1 names. |
| [`proxy_write_kind`](#proxy_write_kind) | function | Kind for a SeaORM proxy **write**. `RETURNING` is preserved; other DML is `Execute`. |
| [`proxy_insert_returning_identity`](#proxy_insert_returning_identity) | function | Rewrites a SeaORM proxy single-row `INSERT` to return the table's identity key. |
| [`JOB_QUEUE_LOCK`](#job_queue_lock-1) | constant | Lock name for job admission and scratch-quota reservation. |

## Re-exports

- [`bookclerk_plugin_abi::DbPlanStatementKind`](../../bookclerk_plugin_abi_sql/db_execute.md#dbplanstatementkind)
- [`sql_plan::host_ir::AtomicSelection`](host_ir.md#atomicselection)
- `exec::execute_compiled_on`
- `exec::execute_compiled_on_capped`
- `exec::execute_compiled_on_with_caps`
- `exec::execute_typed_on`
- `exec::execute_typed_on_binding`
- `exec::execute_typed_on_session`
- `exec::execute_typed_on_session_with`
- [`exec::AtomicSession`](../../bookclerk_db_exec/README.md#atomicsession)
- `exec::TxnConcurrency`
- `guest_receipt::expired_receipt_prune`
- `guest_receipt::RECEIPT_PRUNE_BATCH`
- `guest_receipt::RECEIPT_REPLAY_HOURS`
- `guest_stream::check_guest_read_reply`
- `guest_stream::execute_guest_streamed_with`
- `guest_stream::GuestReadRelay`
- `guest_stream::RelayedFrame`
- `named::compile_claim_event_delivery`
- `named::compile_named_request`
- `reply::validate_execute_reply`
- `reply::validate_streamed_execute_reply`
- `vectors_typed::run_typed_conn_vectors`
- `vectors_typed::run_typed_contract_vectors`
- `vectors_typed::run_typed_request_vectors`
- `vectors_typed::stamp_typed_vector`

## Modules

- [`host_ir`](host_ir.md): Domain result-selection metadata kept beside a typed `bookclerk_plugin_abi::ExecuteRequest`.

## Structs

### PlanStmtResult

```rust
pub struct PlanStmtResult {
    pub rows: Vec<Value>,
    pub rows_affected: u64,
}
```

Rows produced by one plan statement.

**Fields**

- `rows`: Result-set rows (empty for DML).
- `rows_affected`: Engine-reported rows affected.

Implements: `Clone`, `Debug`, `Default`, `From<&StatementResult>`

### CompiledAtomic

```rust
pub struct CompiledAtomic {
    pub request: ExecuteRequest,
    pub selection: AtomicSelection,
    pub expected_hash: String,
    pub locks: Vec<TxnLockName>,
}
```

Compiled typed request plus host result-selection indexes.

**Fields**

- `request`: Typed request executed by the guest. Its wire `request_hash` is empty;
  [`authorize_typed_request`](#authorize_typed_request) stamps the canonical Cap'n digest.
- `selection`: Host indexes used to interpret the typed reply.
- `expected_hash`: Domain receipt hash (SHA-256 hex) bound into the receipt SQL and
  compared on receipt replay. Never sent as the wire `request_hash`.
- `locks`: Named transaction locks the adapter takes before the first statement
  (`AdapterExecuteRequest.locks`); empty when the plan needs none.

#### CompiledAtomic::into_typed_request

```rust
pub fn into_typed_request(self, operation_id: impl Into<String>) -> ExecuteRequest
```

Typed [`ExecuteRequest`](../../bookclerk_plugin_abi_sql/db_execute.md#executerequest) for adapter `execute` (Cap'n data plane).

Implements: `Clone`, `Debug`

## Functions

### event_inflight_lock

```rust
pub fn event_inflight_lock(plugin_id: &str, resource_class: &str) -> TxnLockName
```

The lock that serializes in-flight event claims for one plugin and
resource class (`COUNT` of running deliveries then the claim `UPDATE`).

Plugin ids and class names are free text, so the name carries a digest
of both rather than the text: it always fits the lock-name grammar and
two different pairs never share a lock in practice.

### job_queue_lock

```rust
pub fn job_queue_lock() -> TxnLockName
```

The lock that serializes job admission (`COUNT` of active jobs then
`INSERT`) and scratch-quota reservation (`SUM` then `UPDATE`).

### link_code_lock

```rust
pub fn link_code_lock(plugin_key: &str) -> TxnLockName
```

The lock that serializes making and using up link codes for one plugin:
both read `plugin_link_codes` before they write.

### lock_in_process

```rust
pub async fn lock_in_process<C>(
    db: &C,
    in_process: bool,
    locks: &[TxnLockName],
) -> Result<()>
where
    C: ConnectionTrait + StreamTrait,
```

Takes `locks` on the caller's open transaction, for the in-process
fallbacks local tools and tests run without a database plugin.

First one canonical statement that writes nothing (a zero-row `UPDATE`):
on SQLite, whose deferred `BEGIN` does not claim the single writer, it
claims the writer lock as the adapter's `BEGIN IMMEDIATE` does, so reads
after it cannot race another writer; elsewhere it touches no row. Then
the engine locks the adapter would take
([`bookclerk_db_exec::acquire_txn_locks`](../../bookclerk_db_exec/locks.md#acquire_txn_locks), advisory locks on
PostgreSQL, nothing on SQLite).

#### Errors

Returns `LibraryError::Orm` when a lock statement fails.

### transcript_lock

```rust
pub fn transcript_lock(edition_id: &str) -> TxnLockName
```

The lock that serializes the batches that remove or publish the
transcript rows of one edition.

Two writes of one edition each hold their own rows and then touch the
other's (publishing one removes the rest), so without a common lock
PostgreSQL may find them deadlocked. Edition ids are free text, so the
name carries a digest.

### validate_plan

```rust
pub fn validate_plan(compiled: &CompiledAtomic, caps: &DbCapabilities) -> Result<()>
```

Rejects a compiled plan that exceeds negotiated guest limits or has
out-of-range selectors.

#### Errors

Returns `crate::LibraryError::Other` when the plan cannot be sent.

### validate_execute_request

```rust
pub fn validate_execute_request(req: &ExecuteRequest, caps: &DbCapabilities) -> Result<()>
```

Rejects a typed [`ExecuteRequest`](../../bookclerk_plugin_abi_sql/db_execute.md#executerequest) that exceeds negotiated guest limits.

`maxRequestBytes` is measured against the Cap'n-encoded [`ExecuteRequest`](../../bookclerk_plugin_abi_sql/db_execute.md#executerequest).

#### Errors

Returns `crate::LibraryError::LimitExceeded` when a negotiated cap is
exceeded and `crate::LibraryError::Other` when the request cannot be
sent for another reason.

### validate_proven_execute_request

```rust
pub fn validate_proven_execute_request(
    req: &ExecuteRequest,
    proofs: &[ResolvedStatement],
    caps: &DbCapabilities,
) -> Result<()>
```

After host typecheck, reject a resolved batch whose proven lowered size
exceeds negotiated `maxLoweredStatementBytes`.

Call this with the real `bookclerk_plugin_abi::ResolvedStatement` proofs
before adapter dispatch. [`validate_execute_request`](#validate_execute_request) only has an empty
catalog, so INTEGER column arithmetic is charged here.

#### Errors

Returns `crate::LibraryError::Other` when proofs are missing/mismatched
and `crate::LibraryError::LimitExceeded` when the standardized lowering
upper bound exceeds the advertised ceiling.

### authorize_typed_request

```rust
pub fn authorize_typed_request(
    req: &mut ExecuteRequest,
    caps: &DbCapabilities,
) -> Result<()>
```

Host-authorizes a guest typed batch: overwrite statement kinds, enforce
negotiated caps, and stamp the canonical Cap'n request hash.

A non-empty guest `requestHash` must match the host digest (retry token).
An empty `operationId` is replaced with a fresh UUID.

#### Errors

Returns `crate::LibraryError::Other` when the request exceeds caps, the
retry hash does not match, or the canonical digest cannot be encoded.

### admit_typed_request

```rust
pub fn admit_typed_request(req: &mut ExecuteRequest, caps: &DbCapabilities) -> Result<()>
```

Whether [`authorize_typed_request`](#authorize_typed_request) would accept `req`, without paying
for its digest.

A host read probes each chunk of a lookup with this before sending it,
and the proxy then authorizes the statement for real, so the probe's
digest was thrown away. The probe stamps a placeholder of the digest's
exact length instead, so the size limits see the same request bytes, and
checks the TEXT the digest's encoding would have refused.

#### Errors

The errors of [`authorize_typed_request`](#authorize_typed_request), except a retry-token
mismatch: `req` must carry no `requestHash`.

### execute_guest_atomic_with

```rust
pub async fn execute_guest_atomic_with<F, Fut>(
    req: ExecuteRequest,
    caps: &DbCapabilities,
    policy: &GuestSqlPolicy,
    exec: F,
) -> Result<ExecuteReply, PluginError>
where
    F: FnOnce(AdapterExecuteRequest) -> Fut,
    Fut: Future<Output = Result<ExecuteReply, PluginError>>,
```

Authorizes, receipt-wraps, executes, and unwraps one guest typed batch.

The composable core of
`LibraryStore::execute_guest_atomic`
for callers that execute on something other than the library connection —
e.g. an isolated plugin database binding session. `exec` receives the
receipt-wrapped envelope and must run it atomically on the target
database (which needs its own `bookclerk_receipts` table — see
[`crate::migrations::binding_bootstrap_ops`](../migrations.md#binding_bootstrap_ops)).

#### Errors

Returns `bookclerk_plugin_abi::PluginError::invalid_params` when the SQL
is outside the guest grammar or `policy`,
`bookclerk_plugin_abi::PluginError::limit_exceeded` when the request or
its result exceeds a negotiated cap, and the executor's error or a
validation error when the batch fails.

### authorize_guest_typed_request

```rust
pub fn authorize_guest_typed_request(
    req: &mut ExecuteRequest,
    caps: &DbCapabilities,
    policy: &GuestSqlPolicy,
) -> Result<()>
```

Authorizes a **guest-authored** typed batch.

Pipeline: plugin SQL → SQL-v1 grammar validation → binding
scope/security authorization → capability/limit validation → canonical
[`bookclerk_plugin_abi::ExecuteRequest`](../../bookclerk_plugin_abi_sql/db_execute.md#executerequest). Adapter-edge lowering happens
later, at execute, against the isolated physical DB.

Host schema DDL must use [`authorize_typed_request`](#authorize_typed_request) directly.

#### Errors

Returns `crate::LibraryError::Other` when the SQL is outside the guest
grammar or fails host validation.

### wake_page_for_max_binds

```rust
pub fn wake_page_for_max_binds(max_binds: u32) -> u64
```

Wake page size from negotiated `maxBinds` (SET/EXISTS overhead is 4 binds).

### host_statement_kind

```rust
pub fn host_statement_kind(sql: &str) -> DbPlanStatementKind
```

Host-authored statement shape for the wire `kind` field.

Adapters must not reparse SQL; they trust this classification.

### proxy_read_kind

```rust
pub fn proxy_read_kind(sql: &str) -> DbPlanStatementKind
```

Kind for a SeaORM proxy **read**. `SELECT`/`WITH`/`VALUES` become `Select`
(LIMIT-wrapped). `RETURNING` stays `Returning`. Everything else (PRAGMA,
schema introspection) is `Returning` so it is not LIMIT-wrapped.

### unquote_sea_identifiers

```rust
pub fn unquote_sea_identifiers(sql: &str) -> String
```

Drops SeaORM double-quoted identifiers so typed execute sees SQL v1 names.

String literals, including doubled single quotes, are preserved.

### proxy_write_kind

```rust
pub fn proxy_write_kind(sql: &str) -> DbPlanStatementKind
```

Kind for a SeaORM proxy **write**. `RETURNING` is preserved; other DML is
`Execute`.

### proxy_insert_returning_identity

```rust
pub fn proxy_insert_returning_identity(sql: &str, catalog: &SqlTypeEnv) -> Option<String>
```

Rewrites a SeaORM proxy single-row `INSERT` to return the table's identity
key.

The typed DB ABI carries no last-insert-id (Postgres portability), so
a proxy write cannot report SeaORM's `last_insert_id` from `rowsAffected`.
When `sql` is an `INSERT [OR …] INTO t (…) VALUES (…)` of exactly one tuple
and `catalog` gives `t` an `INTEGER PRIMARY KEY AUTOINCREMENT` column, this
returns `sql` with `RETURNING <identity>` appended. The result is proven
single-row ([`bookclerk_plugin_abi::returning_single_row_proven`](../../bookclerk_plugin_abi_sql/guest_sql.md#returning_single_row_proven)), so it
may carry `maxRows = 1` on every adapter.

Returns `None` for every other shape (already `RETURNING`, `INSERT …
SELECT`, multi-tuple `VALUES`, `ON CONFLICT` upserts, tables without an
identity column); those keep the plain execute shape.

## Constants

### JOB_QUEUE_LOCK

```rust
pub const JOB_QUEUE_LOCK: &str = "job-queue";
```

Lock name for job admission and scratch-quota reservation.
