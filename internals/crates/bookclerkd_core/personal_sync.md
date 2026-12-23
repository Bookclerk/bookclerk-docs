# bookclerkd_core::personal_sync

Store personal-state sync after a patron's change
(`docs/adr/store-personal-state.md`).

A scan of a store account syncs every title it holds. Between scans,
a patron's change to a work (a rating, a review, a finish, a wish, where
they stopped listening) syncs that work's titles on the accounts linked to
them: a change waits [`EDIT_DELAY`](#edit_delay) so a burst of edits or a listening
session's position reports fold into one sync, a pause or close waits
[`CLOSE_DELAY`](#close_delay), and opening a book to play pulls at once, so the
player starts where the store says the patron stopped.

The sync runs on this node only when it runs the account's
storefront; otherwise the next scan of the account carries the change
(its merge still sees it as changed since the baseline). Pending syncs
live in memory and are lost on restart, which the next scan also
covers.

An account whose sign-in a branch keeps cannot be refreshed here: a
sync that finds it expired has that branch asked for a new one, and
runs again after each of `KEEPER_RETRIES` until it arrived.

| Item | Kind | Summary |
| --- | --- | --- |
| [`SyncReason`](#syncreason) | enum | Why a sync is queued. |
| [`queue_personal_sync`](#queue_personal_sync) | function | Queues a sync of `work_id`'s titles for `user_id`. A sync already waiting for the same work is brought forward when this one is due sooner; a later one folds into it. Best effort and never blocks the caller. |
| [`sync_before_play`](#sync_before_play) | function | Syncs `work_id`'s titles for `user_id` before a play session opens, so the session starts where the store says the patron stopped. |
| [`EDIT_DELAY`](#edit_delay) | constant | How long a patron's edit waits before it syncs. |
| [`CLOSE_DELAY`](#close_delay) | constant | How long a pause or the end of a listening session waits before it syncs. |
| [`OPEN_SYNC_BUDGET`](#open_sync_budget) | constant | Longest a play request waits for the store's side before it opens the session at the position Bookclerk holds. |

## Enums

### SyncReason

```rust
pub enum SyncReason {
    Edit,
    Listening,
    Close,
}
```

Why a sync is queued.

**Variants**

- `Edit`: The patron edited the work's state (rating, review, finished), or
  wished for it or took the wish back.
- `Listening`: A listening session reported a position.
- `Close`: A listening session paused or ended.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### queue_personal_sync

```rust
pub fn queue_personal_sync(
    state: &AppState,
    user_id: i64,
    work_id: &str,
    reason: SyncReason,
)
```

Queues a sync of `work_id`'s titles for `user_id`. A sync already
waiting for the same work is brought forward when this one is due
sooner; a later one folds into it. Best effort and never blocks the
caller.

#### Arguments

* `state` - The daemon state (its library and storefronts are read
  when the sync runs, so a reload in between is honored).
* `user_id` - The patron.
* `work_id` - The work they changed or opened.
* `reason` - What happened, which sets the delay.

### sync_before_play

```rust
pub async fn sync_before_play(state: &AppState, user_id: i64, work_id: &str)
```

Syncs `work_id`'s titles for `user_id` before a play session opens, so
the session starts where the store says the patron stopped.

Waits at most [`OPEN_SYNC_BUDGET`](#open_sync_budget). A slower store keeps syncing in the
background, but no longer pulls the store's position: the session has
opened at Bookclerk's position by then, and its reports would overwrite
a pulled one. The position keeps its old baseline, so the next run
merges it again against what the session played. Finished, ratings and
the review still sync.

#### Arguments

* `state` - The daemon state.
* `user_id` - The patron.
* `work_id` - The work they opened.

## Constants

### EDIT_DELAY

```rust
pub const EDIT_DELAY: Duration = _;
```

How long a patron's edit waits before it syncs.

### CLOSE_DELAY

```rust
pub const CLOSE_DELAY: Duration = _;
```

How long a pause or the end of a listening session waits before it
syncs.

### OPEN_SYNC_BUDGET

```rust
pub const OPEN_SYNC_BUDGET: Duration = _;
```

Longest a play request waits for the store's side before it opens the
session at the position Bookclerk holds.
