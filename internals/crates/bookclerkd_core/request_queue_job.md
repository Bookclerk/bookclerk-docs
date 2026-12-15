# bookclerkd_core::request_queue_job

The `discover_request_queue` job: ranks the shared request queue and
stores the ranking, so `GET /api/request-queue` only reads.

The queue is not personalized, so one job serves everyone. Discover's
taste-event consumer queues it on `wishlist_changed`, `book_acquired` and
`listening_synced` (debounced, deduplicated, so a burst folds into one
pass), and a read queues it when the stored ranking is missing an entry
or older than a day. See `docs/internals/discovery.md`, *Request queue*.

| Item | Kind | Summary |
| --- | --- | --- |
| [`enqueue_request_queue_rank`](#enqueue_request_queue_rank) | function | Admits a ranking pass of the shared request queue, claimable after `delay`. |
| [`request_queue_ranked_since`](#request_queue_ranked_since) | function | True when a ranking pass was admitted at or after `since`, so it reads a change made then and needs no new job. |
| [`run_discover_request_queue`](#run_discover_request_queue) | function | Runs a `discover_request_queue` job: ranks every open queue entry against household taste and replaces the stored ranking. |

## Functions

### enqueue_request_queue_rank

```rust
pub async fn enqueue_request_queue_rank(
    state: &AppState,
    trigger: JobTrigger,
    delay: Duration,
) -> Result<AdmitJob>
```

Admits a ranking pass of the shared request queue, claimable after `delay`.

#### Arguments

* `state` - Daemon state.
* `trigger` - Who asked (a read or the event consumer, both host-initiated).
* `delay` - How long the job waits before a worker may claim it.

#### Errors

Returns the admission error.

### request_queue_ranked_since

```rust
pub async fn request_queue_ranked_since(
    library: &LibraryStore,
    since: DateTime<Utc>,
) -> Result<bool>
```

True when a ranking pass was admitted at or after `since`, so it reads
a change made then and needs no new job.

#### Errors

Returns the library error.

### run_discover_request_queue

```rust
pub async fn run_discover_request_queue(
    state: &AppState,
    ctx: Option<&JobExecCtx>,
) -> Result<String>
```

Runs a `discover_request_queue` job: ranks every open queue entry against
household taste and replaces the stored ranking.

#### Errors

Fails on cancellation, a closed Discover gate, or a library error.
