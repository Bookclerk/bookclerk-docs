# bookclerkd_core::job_alerts

Alerts for the people who run the library about jobs that failed for
good: the host's `job_failed` and `store_sign_in_expired` notifications
(`docs/server/notifications.md`).

An alert goes wherever an administrator routes its type, which may be a
chat channel many people read. So it names the kind of work and the
plugin, and leaves the rest to the page it links to: no account, no
title and no error text, which may quote either.

| Item | Kind | Summary |
| --- | --- | --- |
| [`JobFailure`](#jobfailure) | enum | Why a job failed, as far as its alert tells failures apart. |
| [`alert_failed_job`](#alert_failed_job) | function | Raises the alert for a job whose last try just ended, if it failed: to the channels its type is routed to, and to each Administrator and Owner who gets `staff_alerts` at an address of their own. A failure to raise it is logged: the job's own outcome is already stored. |
| [`alert_lost_jobs`](#alert_lost_jobs) | function | `alert_failed_job` for each job the library itself ended: the node running its last try stopped answering, or no node can run it. |

## Enums

### JobFailure

```rust
pub enum JobFailure {
    SignInRefused,
    Other,
}
```

Why a job failed, as far as its alert tells failures apart.

**Variants**

- `SignInRefused`: The store turned down the account's saved sign-in, so trying again
  does not help until someone signs in.
- `Other`: Anything else, or a cause nobody reported.

#### JobFailure::of

```rust
pub fn of(err: &Error) -> Self
```

Reads the cause from what the job's handler returned.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### alert_failed_job

```rust
pub async fn alert_failed_job(
    state: &AppState,
    library: &LibraryStore,
    job_id: &str,
    failure: JobFailure,
)
```

Raises the alert for a job whose last try just ended, if it failed: to the
channels its type is routed to, and to each Administrator and Owner who
gets `staff_alerts` at an address of their own. A failure to raise it is logged:
the job's own outcome is already stored.

#### Arguments

* `state` - The daemon.
* `library` - The library the job is in.
* `job_id` - The job. One that waits for another try raises nothing.
* `failure` - Why it failed.

### alert_lost_jobs

```rust
pub async fn alert_lost_jobs(state: &AppState, library: &LibraryStore, job_ids: &[String])
```

[`alert_failed_job`](#alert_failed_job) for each job the library itself ended: the node
running its last try stopped answering, or no node can run it.

#### Arguments

* `state` - The daemon.
* `library` - The library the jobs are in.
* `job_ids` - The jobs, such as those a lease sweep failed.
