# bookclerkd_works::discover_jobs

Discover's two queued jobs and how they are admitted.

The page never builds shelves itself any more. A `discover_candidates`
job fetches one subject's storefront candidates
([`bookclerk_discover::fetch_subject_candidates`](../bookclerk_discover/README.md#fetch_subject_candidates)) and, when it finishes,
admits that subject's `discover_feed` job, which ranks them into stored
shelves ([`bookclerk_discover::rank_subject_feed`](../bookclerk_discover/README.md#rank_subject_feed)) with no network.
Both are deduplicated per subject, so a burst of triggers folds into the
job already waiting. See `docs/internals/discovery.md`, *Precomputed shelves*.

A fetch asks the storefronts deployed on the node that claims it. Each
storefront instance deployed only on other nodes gets a fetch of its own,
pinned to the instance so it is claimed where that instance runs; it
stores that store's rows and queues the ranking a moment later, so the
fetches finishing together rank once.

| Item | Kind | Summary |
| --- | --- | --- |
| [`FeedRefresh`](#feedrefresh) | enum | What a read of a subject's stored feed should queue. |
| [`enqueue_discover_candidates`](#enqueue_discover_candidates) | function | Admits a storefront candidate fetch for `subject`. |
| [`enqueue_discover_feed`](#enqueue_discover_feed) | function | Admits a feed ranking for `subject`. |
| [`run_discover_candidates`](#run_discover_candidates) | function | Runs a `discover_candidates` job, then admits the subject's ranking. |
| [`run_discover_feed`](#run_discover_feed) | function | Runs a `discover_feed` job: ranks stored candidates into stored shelves, again when a candidate fetch finished during the ranking. |
| [`subject_refresh_active`](#subject_refresh_active) | function | True when a fetch or ranking for `subject` is waiting or running, so the page can say its shelves are being rebuilt. |
| [`refresh_needed`](#refresh_needed) | function | Decides what a read should queue for a subject. |
| [`feed_read_plan`](#feed_read_plan) | function | What a read of a subject's stored feed should queue, and whether the feed may be shown. |
| [`queue_refresh`](#queue_refresh) | function | Queues whatever `refresh_needed` asks for, logging (not failing) on error. |
| [`queue_daily_refresh`](#queue_daily_refresh) | function | Queues a candidate fetch for every subject with a stored feed whose candidates are older than `CANDIDATES_MAX_AGE` (the daily refresh). |
| [`CANDIDATES_MAX_AGE`](#candidates_max_age) | constant | How old a subject's candidates may get before a read queues a refresh (the daily refresh; prices on cards still load live). |

## Enums

### FeedRefresh

```rust
pub enum FeedRefresh {
    None,
    Rank,
    Fetch,
}
```

What a read of a subject's stored feed should queue.

**Variants**

- `None`: Nothing: the feed is current.
- `Rank`: Rank again from stored candidates (they are newer than the feed).
- `Fetch`: Fetch candidates (none yet, or older than [`CANDIDATES_MAX_AGE`](#candidates_max_age)).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### enqueue_discover_candidates

```rust
pub async fn enqueue_discover_candidates(
    state: &AppState,
    subject: &DiscoverSubject,
    trigger: JobTrigger,
    delay: Duration,
) -> Result<AdmitJob>
```

Admits a storefront candidate fetch for `subject`.

#### Errors

Returns the admission error.

### enqueue_discover_feed

```rust
pub async fn enqueue_discover_feed(
    state: &AppState,
    subject: &DiscoverSubject,
    trigger: JobTrigger,
    delay: Duration,
) -> Result<AdmitJob>
```

Admits a feed ranking for `subject`.

#### Errors

Returns the admission error.

### run_discover_candidates

```rust
pub async fn run_discover_candidates(
    state: &AppState,
    payload: &JobPayload,
    ctx: Option<&JobExecCtx>,
) -> Result<String>
```

Runs a `discover_candidates` job, then admits the subject's ranking.

#### Errors

Fails on a missing subject, cancellation, or a library error. A store
that fails is reported in the summary, not as a job failure.

### run_discover_feed

```rust
pub async fn run_discover_feed(
    state: &AppState,
    payload: &JobPayload,
    ctx: Option<&JobExecCtx>,
) -> Result<String>
```

Runs a `discover_feed` job: ranks stored candidates into stored shelves,
again when a candidate fetch finished during the ranking.

#### Errors

Fails on a missing subject, cancellation, or a library error.

### subject_refresh_active

```rust
pub async fn subject_refresh_active(
    library: &LibraryStore,
    subject: &DiscoverSubject,
) -> Result<bool>
```

True when a fetch or ranking for `subject` is waiting or running, so the
page can say its shelves are being rebuilt.

#### Errors

Returns the library read error.

### refresh_needed

```rust
pub fn refresh_needed(
    feed: Option<&StoredSubjectFeed>,
    newest_candidates: Option<DateTime<Utc>>,
    now: DateTime<Utc>,
) -> FeedRefresh
```

Decides what a read should queue for a subject.

#### Arguments

* `feed` - The stored feed, when one decodes.
* `newest_candidates` - Newest stored candidate fetch, when any.
* `now` - The current time.

### feed_read_plan

```rust
pub async fn feed_read_plan(
    library: &LibraryStore,
    subject: &DiscoverSubject,
    feed: Option<&StoredSubjectFeed>,
    newest_candidates: Option<DateTime<Utc>>,
    now: DateTime<Utc>,
) -> Result<(FeedRefresh, bool)>
```

What a read of a subject's stored feed should queue, and whether the
feed may be shown.

Beside [`refresh_needed`](#refresh_needed), the feed is compared with what it would be
ranked by now ([`bookclerk_discover::feed_standing`](../bookclerk_discover/README.md#feed_standing)): one ranked by an
earlier taste, earlier choices, earlier evidence or an earlier
release's policy is ranked again, and one ranked before a visibility
rule or a membership changed is ranked again and not shown meanwhile.
The comparison is made on every read, so it does not depend on the
event for the change having arrived.

#### Errors

Returns the library read error: the caller then shows no feed.

### queue_refresh

```rust
pub async fn queue_refresh(
    state: &AppState,
    subject: &DiscoverSubject,
    refresh: FeedRefresh,
)
```

Queues whatever [`refresh_needed`](#refresh_needed) asks for, logging (not failing) on error.

### queue_daily_refresh

```rust
pub async fn queue_daily_refresh(state: &AppState) -> usize
```

Queues a candidate fetch for every subject with a stored feed whose
candidates are older than [`CANDIDATES_MAX_AGE`](#candidates_max_age) (the daily refresh).

#### Returns

How many fetches were admitted. Failures are logged, not returned, and
mark the caller's pass as failed
([`bookclerk_config::task::fail_pass`](../bookclerk_config/task.md#fail_pass)).

## Constants

### CANDIDATES_MAX_AGE

```rust
pub const CANDIDATES_MAX_AGE: Duration = _;
```

How old a subject's candidates may get before a read queues a refresh
(the daily refresh; prices on cards still load live).
