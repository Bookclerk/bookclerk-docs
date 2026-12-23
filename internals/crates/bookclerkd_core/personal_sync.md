# bookclerkd_core::personal_sync

Store personal-state sync after a patron's change
(`docs/adr/store-personal-state.md`).

A scan of a store account syncs every title it holds. Between scans, a
patron's change to a work syncs that work's titles on the accounts
linked to them. What a patron changes publishes an event, and
[`crate::store_sync`](store_sync.md) queues a job for it. This module covers the two
moments no event reports: the position reports of a session that goes
on, which fold into one sync per [`EDIT_DELAY`](#edit_delay), and opening a book to
play, which pulls at once so the player starts where the store says
the patron stopped.

These syncs run only on a node that runs the account's storefront;
otherwise the event at the end of the session, or the next scan of the
account, carries the change (its merge still sees it as changed since
the baseline). Pending syncs live in memory and are lost on restart,
which the same two cover.

An account whose sign-in a branch keeps cannot be refreshed here: a
sync that finds it expired has that branch asked for a new one, and
runs again after each of `KEEPER_RETRIES` until it arrived.

| Item | Kind | Summary |
| --- | --- | --- |
| [`queue_listening_sync`](#queue_listening_sync) | function | Queues a sync of `work_id`'s titles for `user_id` after a position report of a session that goes on. The reports of `EDIT_DELAY` fold into one sync. Best effort and never blocks the caller. |
| [`drop_listening_sync`](#drop_listening_sync) | function | Drops the waiting sync of a session that just ended: the job its progress event queues syncs the same titles sooner. |
| [`sync_before_play`](#sync_before_play) | function | Syncs `work_id`'s titles for `user_id` before a play session opens, so the session starts where the store says the patron stopped. |
| [`EDIT_DELAY`](#edit_delay) | constant | How long a patron's edit waits before it syncs. |
| [`CLOSE_DELAY`](#close_delay) | constant | How long a pause or the end of a listening session waits before it syncs. |
| [`OPEN_SYNC_BUDGET`](#open_sync_budget) | constant | Longest a play request waits for the store's side before it opens the session at the position Bookclerk holds. |

## Functions

### queue_listening_sync

```rust
pub fn queue_listening_sync(state: &AppState, user_id: i64, work_id: &str)
```

Queues a sync of `work_id`'s titles for `user_id` after a position
report of a session that goes on. The reports of [`EDIT_DELAY`](#edit_delay) fold
into one sync. Best effort and never blocks the caller.

#### Arguments

* `state` - The daemon state (its library and storefronts are read
  when the sync runs, so a reload in between is honored).
* `user_id` - The patron.
* `work_id` - The work they are playing.

### drop_listening_sync

```rust
pub fn drop_listening_sync(user_id: i64, work_id: &str)
```

Drops the waiting sync of a session that just ended: the job its
progress event queues syncs the same titles sooner.

#### Arguments

* `user_id` - The patron.
* `work_id` - The work they played.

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
