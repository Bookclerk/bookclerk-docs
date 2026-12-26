# bookclerkd_core::jobs

Durable job admission: the queue's client side that feature modules
call to admit work (`admit`, `admission_permit`, the `enqueue_*`
functions), and the small acquire facts the node API shares with the
daemon's acquire runtime (`TakeRefused`, `placement_facts`,
`acquire_job_includes_title`). The executors stay in the daemon.

| Item | Kind | Summary |
| --- | --- | --- |
| [`JobUnroutable`](#jobunroutable) | struct | Admission refused a job that no node could ever claim. |
| [`JobFailedForGood`](#jobfailedforgood) | struct | A job failure another attempt cannot fix, so the job fails without going back to the queue whatever attempts it has left. |
| [`AcquireAsk`](#acquireask) | struct | What one acquire request asks for. |
| [`AdmitJob`](#admitjob) | enum | Result of admitting work into the durable queue. |
| [`enqueue_scan`](#enqueue_scan) | function | Admit a library scan through the scan planner. Does not spawn a per-request task. |
| [`enqueue_connected_scan`](#enqueue_connected_scan) | function | Admits the scan of a store account someone just connected, so its books appear without waiting for the scheduled scan. It scans that account only and downloads nothing. |
| [`enqueue_acquire`](#enqueue_acquire) | function | Admit acquire jobs through the acquire planner. |
| [`queue_copy_retries`](#queue_copy_retries) | function | Queues an acquire for each edition with a pending copy whose retry is due (`edition_copies`), so a destination that failed or was unavailable gets the files once its delay passes, without a fetch when another destination already holds them. |
| [`enqueue_listen_sync`](#enqueue_listen_sync) | function | Admit a listening-progress sync. |
| [`enqueue_integration_scan`](#enqueue_integration_scan) | function | Admit a remote integration library scan. |
| [`enqueue_plugin_copy`](#enqueue_plugin_copy) | function | Admit an ABI `JobHandler` stream-copy invocation. |
| [`JOB_SUSPENDED_DETAIL_PREFIX`](#job_suspended_detail_prefix) | constant | Progress/detail prefix after a fenced `bookclerk_plugin_host::JobOutcome::Suspended` commit. |

## Structs

### JobUnroutable

```rust
pub struct JobUnroutable(pub String);
```

Admission refused a job that no node could ever claim.

The job's required plugin instances share no node where all of them are
deployed to run, so the row would wait forever. Callers report it as a
conflict the operator fixes by deploying the instances to a common node,
not as a server failure.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

### JobFailedForGood

```rust
pub struct JobFailedForGood(pub String);
```

A job failure another attempt cannot fix, so the job fails without
going back to the queue whatever attempts it has left.

A hand-started acquire that the store asked to slow down returns it:
a retry would ask the store again during the cool-down the job just
recorded, and only a new request from a person may do that.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

### AcquireAsk

```rust
pub struct AcquireAsk {
    pub titles: Vec<String>,
    pub account: Option<String>,
    pub plugin_instance_id: Option<String>,
    pub force: bool,
    pub pdf_only: bool,
    pub paced: bool,
    pub convert: Option<OutputCopy>,
    pub copies_only: bool,
}
```

What one acquire request asks for.

**Fields**

- `titles`: Title ids (uuid, ASIN, ISBN, product id); each becomes its own job.
  Empty acquires every pending title in scope.
- `account`: Limit to one store account.
- `plugin_instance_id`: Pin every fetch to one deployed instance of the book's plugin;
  otherwise the plugin's default instance is used.
- `force`: Re-download titles already acquired.
- `pdf_only`: Fetch only each title's companion PDF.
- `paced`: The host started this acquire itself, so each download waits for
  its store account's pace (`bookclerk_library::pacing`).
- `convert`: Instead of downloading, add this copy to each title's stored edition
  from the copy the library holds (an administrator's convert).
- `copies_only`: Instead of downloading, only give each destination the stored books
  it lacks (an administrator's fill).

Implements: `Clone`, `Debug`, `Default`

## Enums

### AdmitJob

```rust
pub enum AdmitJob {
    Created(String),
    Duplicate(String),
    QueueFull,
}
```

Result of admitting work into the durable queue.

**Variants**

- `Created`: A new row was inserted.
- `Duplicate`: An equivalent pending/running job already exists.
- `QueueFull`: The pending+running cap was reached.

Implements: `Clone`, `Debug`, `Eq`, `From<EnqueueOutcome>`, `PartialEq`

## Functions

### enqueue_scan

```rust
pub async fn enqueue_scan(
    state: Arc<AppState>,
    requester: ScanRequester,
    account: Option<String>,
    plugin_instance_id: Option<String>,
    trigger: JobTrigger,
) -> Result<Vec<AdmitJob>>
```

Admit a library scan through the scan planner. Does not spawn a
per-request task.

`control_plane::plan_scan` decides what `requester` may scan: operator
authority, an Owner or an Administrator scanning every account gets one
job per scan-enabled account (so each can go to any node trusted with
it); any other user only scans accounts they own. `plugin_instance_id`
pins every planned job to one deployed instance.

#### Returns

One admission outcome per planned job, in plan order. Empty when the
requester owns nothing to scan.

#### Errors

Fails with a wrapped `bookclerk_library::LibraryError::Forbidden` when
the requester may not scan what was asked, and with the read or write
error otherwise. Jobs admitted before a failure stay admitted.

### enqueue_connected_scan

```rust
pub async fn enqueue_connected_scan(
    state: &AppState,
    plugin_key: &str,
    account_id: &str,
) -> Result<Option<AdmitJob>>
```

Admits the scan of a store account someone just connected, so its books
appear without waiting for the scheduled scan. It scans that account
only and downloads nothing.

#### Arguments

* `state` - The daemon state.
* `plugin_key` - The storefront's PluginKey.
* `account_id` - The store account that was connected.

#### Returns

The admission outcome, or `None` when there is nothing to scan
([`bookclerk_control_plane::plan_connected_scan`](../bookclerk_control_plane/README.md#plan_connected_scan)).

#### Errors

Returns the read or write error, or the refusal when job admission is
paused or no node can run the job.

### enqueue_acquire

```rust
pub async fn enqueue_acquire(
    state: Arc<AppState>,
    requester: ScanRequester,
    ask: AcquireAsk,
    trigger: JobTrigger,
) -> Result<Vec<AdmitJob>>
```

Admit acquire jobs through the acquire planner.

`control_plane::plan_acquire` decides what `requester` may acquire and
splits the request: one job per title id, and for a user who is not an
Owner or Administrator one job per account they own. A fill
([`AcquireAsk::copies_only`](#acquireask)) is planned by `control_plane::plan_fill`.

#### Returns

One admission outcome per planned job, in plan order. Empty when the
requester owns nothing to acquire.

#### Errors

Fails with a wrapped `bookclerk_library::LibraryError::Forbidden` when
the requester may not acquire what was asked, and with the read or write
error otherwise. Jobs admitted before a failure stay admitted.

### queue_copy_retries

```rust
pub async fn queue_copy_retries(state: Arc<AppState>) -> Result<usize>
```

Queues an acquire for each edition with a pending copy whose retry is
due (`edition_copies`), so a destination that failed or was
unavailable gets the files once its delay passes, without a fetch when
another destination already holds them.

Each acquire names one title of the edition, and every title of it is
queued, a branch's shared one too: its copy comes from the library's own
stored one, never from a store. The acquire's candidate selection sees
the due copy and visits the title though it is acquired, when a
destination with the due copy takes that title (see
`titles_lacking_copies`). Admission drops a duplicate of a job
still queued, so a pass that runs before the last one's jobs did adds
nothing.

#### Returns

How many acquire jobs were admitted.

#### Errors

Returns the read or admission error.

### enqueue_listen_sync

```rust
pub async fn enqueue_listen_sync(
    state: Arc<AppState>,
    trigger: JobTrigger,
) -> Result<AdmitJob>
```

Admit a listening-progress sync.

#### Errors

Returns the admission error when the job cannot be queued.

### enqueue_integration_scan

```rust
pub async fn enqueue_integration_scan(
    state: Arc<AppState>,
    integration_id: String,
    force: bool,
    trigger: JobTrigger,
) -> Result<AdmitJob>
```

Admit a remote integration library scan.

#### Errors

Returns the admission error when the job cannot be queued.

### enqueue_plugin_copy

```rust
pub async fn enqueue_plugin_copy(
    state: Arc<AppState>,
    plugin_id: String,
    source_key: String,
    dest_key: String,
    trigger: JobTrigger,
) -> Result<AdmitJob>
```

Admit an ABI `JobHandler` stream-copy invocation.

#### Errors

Returns the admission error when the job cannot be queued.

## Constants

### JOB_SUSPENDED_DETAIL_PREFIX

```rust
pub const JOB_SUSPENDED_DETAIL_PREFIX: &str = "suspended until ";
```

Progress/detail prefix after a fenced [`bookclerk_plugin_host::JobOutcome::Suspended`](../bookclerk_plugin_abi/README.md#joboutcome) commit.

[`crate::job_worker`](job_worker.md) must not call `complete_job` for this outcome: suspend already moved
the row to `pending`.
