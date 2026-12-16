# bookclerkd_link::library_link::linked_feed

On a branch: trading Discover feeds for its Owner with the library it
joined (`docs/adr/person-state.md`, *Linked recommendations*).

One [`LinkedFeedSync`](#linkedfeedsync) runs beside each link's client. While connected,
at most once every [`LINKED_FEED_EVERY`](../../bookclerk_library/README.md#linked_feed_every) it sends the Owner's stored
feed here (`discover.feed`, [`bookclerk_discover::linked_feed_for`](../../bookclerk_discover/README.md#linked_feed_for)) and
stores the library's answer as the Owner's candidates
(`LibraryStore::store_linked_cards`), then queues the Owner's ranking
so the library's picks join this branch's shelves, ordered by this
branch's own profile. The library learns this branch's picks from the
same frame, since it cannot call the branch.

| Item | Kind | Summary |
| --- | --- | --- |
| [`FeedRanker`](#feedranker) | trait | Queues a person's Discover ranking. |
| [`DaemonRanker`](#daemonranker) | struct | The daemon's `FeedRanker`: a `discover_feed` job. |
| [`LinkedFeedSync`](#linkedfeedsync) | struct | Trades one link's person's feed with the library. |

## Traits

### FeedRanker

```rust
pub trait FeedRanker: Send + Sync + 'static {
    fn rank(&self, user_id: i64) -> impl Future<Output = ()> + Send;
}
```

Queues a person's Discover ranking.

#### FeedRanker::rank

```rust
fn rank(&self, user_id: i64) -> impl Future<Output = ()> + Send
```

Queues the ranking of `user_id`'s feed.

Implemented by: `DaemonRanker`

## Structs

### DaemonRanker

```rust
pub struct DaemonRanker {
    pub state: Arc<AppState>,
}
```

The daemon's [`FeedRanker`]: a `discover_feed` job.

**Fields**

- `state`: The daemon whose job queue takes the ranking.

Implements: `FeedRanker`

### LinkedFeedSync

```rust
pub struct LinkedFeedSync<R> {
    pub library: LibraryStore,
    pub library_id: String,
    pub handle: HostClientHandle,
    pub ranker: R,
}
```

Trades one link's person's feed with the library.

**Fields**

- `library`: This install's library.
- `library_id`: The library this link joined.
- `handle`: The link's client.
- `ranker`: Queues the person's ranking.

#### LinkedFeedSync::run

```rust
pub async fn run(self, shutdown: Receiver<bool>)
```

Runs exchanges until `shutdown` turns true.

#### LinkedFeedSync::exchange_once

```rust
pub async fn exchange_once(&self) -> Result<Option<usize>>
```

One exchange, when the link is bound and due.

##### Returns

How many of the library's cards were stored, or `None` when the
link was not due.

##### Errors

Returns an error when the library cannot be reached or refuses, or
a local read or write fails.
