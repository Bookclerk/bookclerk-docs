# bookclerkd_works::discover_events

Discover's host consumer of taste events.

Stored shelves go stale when someone's taste changes: a wish is added,
refined or dropped (`wishlist_*`), a patron follows a series or person
(`follow_*`), finishes a book (`progress_finished`) or rates one
(`rating_*`), a listening sync shows someone started or finished a book
(`progress_synced`), or the household acquires a book
(`book_acquired`). The daemon registers one library-wide consumer,
[`DISCOVER_CONSUMER_ID`](#discover_consumer_id), on the durable outbox for those types, and each
delivery queues the Discover jobs the change affects, each claimable only
after [`EVENT_DEBOUNCE`](#event_debounce) so a burst of changes folds into one refresh per
person. Every event also queues one ranking of the shared request queue
([`crate::request_queue_job`](../bookclerkd_core/request_queue_job.md)). See `docs/internals/discovery.md`, *Taste
events*.

| Item | Kind | Summary |
| --- | --- | --- |
| [`is_discover_consumer_id`](#is_discover_consumer_id) | function | True when `plugin_id` is Discover's consumer. |
| [`catalog_subscriptions`](#catalog_subscriptions) | function | The consumer's catalog subscriptions: schema 1 of each taste event. |
| [`upsert_catalog_row`](#upsert_catalog_row) | function | Heartbeats this node's row for Discover's consumer. |
| [`run_discover_delivery`](#run_discover_delivery) | function | Handles one claimed delivery for Discover's consumer: queue the refreshes, then ack; retry later when a needed job has already started; dead-letter a body this consumer cannot read. |
| [`DISCOVER_CONSUMER_ID`](#discover_consumer_id) | constant | Catalog id of Discover's consumer. The `host:` scheme is not a plugin key provenance (`cargo:`, `platform:`, `path:` …) nor a node consumer (`node:`), so it never collides with a plugin's deliveries. Every node registers the same id; the catalog collapses them into one subscriber, so each event is handled once in the library. |
| [`EVENT_DEBOUNCE`](#event_debounce) | constant | How long a queued refresh waits before it may run, so the changes of one sync or one browsing session fold into a single job per person. |
| [`OWNER_DEBOUNCE`](#owner_debounce) | constant | How long the wish owner's own fetch waits: they are looking at the page, so their shelves follow their wish quickly, while wishes clicked in a row still fold into one job. |
| [`OWNER_RETRY`](#owner_retry) | constant | How long an owner's wish waits before it is tried again when the fetch it needs had already started (it may have read the wishlist before the wish). Shorter than `EVENT_DEBOUNCE`, so a wish clicked during a fetch gets its own fetch soon after; `MAX_RETRIES` of these still outlast a slow fetch (a store's 20 s deadline plus the ranking). |
| [`TASTE_EVENT_TYPES`](#taste_event_types) | constant | The event types that change what Discover shows someone. |

## Functions

### is_discover_consumer_id

```rust
pub fn is_discover_consumer_id(plugin_id: &str) -> bool
```

True when `plugin_id` is Discover's consumer.

### catalog_subscriptions

```rust
pub fn catalog_subscriptions() -> Vec<EventCatalogSubscription>
```

The consumer's catalog subscriptions: schema 1 of each taste event.

### upsert_catalog_row

```rust
pub async fn upsert_catalog_row(library: &LibraryStore, node_id: &str)
```

Heartbeats this node's row for Discover's consumer.

#### Arguments

* `library` - Open library store.
* `node_id` - This node's catalog id.

### run_discover_delivery

```rust
pub async fn run_discover_delivery(
    state: &AppState,
    library: &LibraryStore,
    event: &DomainEventRecord,
    delivery: &EventDeliveryRecord,
)
```

Handles one claimed delivery for Discover's consumer: queue the
refreshes, then ack; retry later when a needed job has already started;
dead-letter a body this consumer cannot read.

#### Arguments

* `state` - Daemon state (for job admission).
* `library` - Open library store.
* `event` - The delivered event.
* `delivery` - The claimed delivery.

## Constants

### DISCOVER_CONSUMER_ID

```rust
pub const DISCOVER_CONSUMER_ID: &str = "host:discover";
```

Catalog id of Discover's consumer. The `host:` scheme is not a plugin
key provenance (`cargo:`, `platform:`, `path:` …) nor a node consumer
(`node:`), so it never collides with a plugin's deliveries. Every node
registers the same id; the catalog collapses them into one subscriber,
so each event is handled once in the library.

### EVENT_DEBOUNCE

```rust
pub const EVENT_DEBOUNCE: Duration = _;
```

How long a queued refresh waits before it may run, so the changes of
one sync or one browsing session fold into a single job per person.

### OWNER_DEBOUNCE

```rust
pub const OWNER_DEBOUNCE: Duration = _;
```

How long the wish owner's own fetch waits: they are looking at the page,
so their shelves follow their wish quickly, while wishes clicked in a
row still fold into one job.

### OWNER_RETRY

```rust
pub const OWNER_RETRY: Duration = _;
```

How long an owner's wish waits before it is tried again when the fetch
it needs had already started (it may have read the wishlist before the
wish). Shorter than [`EVENT_DEBOUNCE`](#event_debounce), so a wish clicked during a fetch
gets its own fetch soon after; `MAX_RETRIES` of these still outlast a
slow fetch (a store's 20 s deadline plus the ranking).

### TASTE_EVENT_TYPES

```rust
pub const TASTE_EVENT_TYPES: [&str; 13] = _;
```

The event types that change what Discover shows someone.

A holding added or removed changes which works the household holds,
so it moves seeds and owned titles like an acquire does.

A follow changes only the follower's seeds and their "From what you
follow" row, and a finished or rated book only the seeds of the patron
who read it.
