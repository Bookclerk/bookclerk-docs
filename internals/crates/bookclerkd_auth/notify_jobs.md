# bookclerkd_auth::notify_jobs

The `notify_send` job and the sweep that keeps every delivery scheduled.

The router (`bookclerk_library::LibraryStore::route_notification`)
writes one delivery-log row per destination and enqueues its send job.
Each job sends one notification to one destination through its
notifier instance and records the outcome on the delivery:

- accepted or delivered, for anyone: the destination's failure count
  resets, and recipients the service put off are tried again alone;
- no answer after the message was handed over: an operational message is
  sent once more, a patron's is not (their inbox has it), and one still
  without an answer ends as ambiguous;
- `rate_limited` or `unavailable` (or a notifier that could not be
  reached): the job is parked until the service's `Retry-After`, or an
  exponential backoff, without spending a claim; after
  [`MAX_SEND_ATTEMPTS`](../bookclerk_library/notifications.md#max_send_attempts) tries the delivery fails;
- any other refusal: the delivery fails, the destination's failure count
  rises, and the destination pauses at
  [`bookclerk_library::notifications::PAUSE_AFTER_FAILURES`](../bookclerk_library/notifications.md#pause_after_failures).

A delivery whose destination is gone or paused, or whose notifier
instance does not run here, is dropped without a send.

| Item | Kind | Summary |
| --- | --- | --- |
| [`retry_backoff`](#retry_backoff) | function | The backoff before retry number `attempts + 1`: `RETRY_BASE` doubled per attempt made, capped at `RETRY_MAX`. |
| [`run_notify_send`](#run_notify_send) | function | Runs one `notify_send` job: sends the delivery its payload names. |
| [`spawn_notify_sweep`](#spawn_notify_sweep) | function | Starts the sweep: every `NOTIFY_SWEEP_INTERVAL` it drops deliveries whose send job ended without a result and enqueues the send job of each delivery that has none (its enqueue failed or found the queue full). |
| [`sweep_once`](#sweep_once) | function | One sweep pass. |
| [`NOTIFY_SWEEP_INTERVAL`](#notify_sweep_interval) | constant | How often the sweep looks for deliveries without a live send job. |
| [`NOTIFY_STALL_AFTER`](#notify_stall_after) | constant | How long a send job may stay ready to run without being claimed before the sweep fails its delivery, when its notifier instance runs on no live node. A send waiting this long behind other work while its notifier runs is left alone. |

## Functions

### retry_backoff

```rust
pub fn retry_backoff(attempts: i64) -> Duration
```

The backoff before retry number `attempts + 1`: `RETRY_BASE` doubled
per attempt made, capped at `RETRY_MAX`.

#### Arguments

* `attempts` - Attempts already made (1 after the first failure).

### run_notify_send

```rust
pub async fn run_notify_send(
    state: &AppState,
    payload: &JobPayload,
    ctx: Option<&JobExecCtx>,
) -> Result<String>
```

Runs one `notify_send` job: sends the delivery its payload names.

#### Arguments

* `state` - Daemon state (library, integrations, config).
* `payload` - The job payload; `notify_delivery` names the delivery, or
  `account_mail` an account mail, or `password_reset_request` a
  self-service reset request ([`crate::account_mail`](account_mail.md)).
* `ctx` - Lease and cancel token; needed to park a retry.

#### Returns

A one-line summary for the job row, or the suspended marker when the
job was parked for a retry.

#### Errors

[`JobFailedForGood`](../bookclerkd_core/jobs.md#jobfailedforgood) when the delivery failed (so the job is not
retried: the delivery log already says why); another error when the
library could not be read or written, which the job's own retries
cover.

### spawn_notify_sweep

```rust
pub fn spawn_notify_sweep(state: Arc<AppState>)
```

Starts the sweep: every [`NOTIFY_SWEEP_INTERVAL`](#notify_sweep_interval) it drops deliveries
whose send job ended without a result and enqueues the send job of each
delivery that has none (its enqueue failed or found the queue full).

Every daemon runs it; the send jobs are deduplicated per delivery, so
two daemons sweeping at once enqueue each job once.

### sweep_once

```rust
pub async fn sweep_once(state: &AppState) -> Result<()>
```

One sweep pass.

#### Errors

An error when a library read or write fails.

## Constants

### NOTIFY_SWEEP_INTERVAL

```rust
pub const NOTIFY_SWEEP_INTERVAL: Duration = _;
```

How often the sweep looks for deliveries without a live send job.

### NOTIFY_STALL_AFTER

```rust
pub const NOTIFY_STALL_AFTER: Duration = _;
```

How long a send job may stay ready to run without being claimed
before the sweep fails its delivery, when its notifier instance runs
on no live node. A send waiting this long behind other work while its
notifier runs is left alone.
