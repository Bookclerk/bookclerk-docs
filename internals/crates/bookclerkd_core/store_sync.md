# bookclerkd_core::store_sync

Store sync's host consumer of a patron's reading and wishlist events, and the job
it queues (`docs/adr/store-personal-state.md`).

When a patron finishes a book, rates it, reviews it, moves it to
another shelf or stops listening, or wishes for a book, the library
publishes an event for it (`docs/plugins/abi.md`, *Reading events* and
*Wishlist and follow events*). The daemon registers one
library-wide consumer, [`STORE_SYNC_CONSUMER_ID`](#store_sync_consumer_id), for the changes the
patron made themselves, and each delivery queues one `personal_sync`
job per store account that may hold the work. A change a sync read from
a store, an import or a linked library is not sent on from here: the
next scan of the account merges it.

Wishes have one more source, Bookclerk itself: a wish made from a
follow goes to the patron's want-to-read list too, and a wish the store
lookups place on another work is synced again under that work.

The job requires the account's storefront instance, so it runs on a
node that has it, and it survives a restart.

| Item | Kind | Summary |
| --- | --- | --- |
| [`is_store_sync_consumer_id`](#is_store_sync_consumer_id) | function | True when `plugin_id` is the store sync's consumer. |
| [`catalog_subscriptions`](#catalog_subscriptions) | function | The consumer's catalog subscriptions: schema 1 of each event, the reading events only for the changes a patron made themselves. |
| [`upsert_catalog_row`](#upsert_catalog_row) | function | Heartbeats this node's row for the store sync's consumer. |
| [`run_store_sync_delivery`](#run_store_sync_delivery) | function | Handles one claimed delivery for the store sync's consumer: queue the syncs, then ack; retry later when a needed sync had already started; dead-letter a body this consumer cannot read. |
| [`run_personal_sync`](#run_personal_sync) | function | Runs one `personal_sync` job: syncs the titles of one work on one store account with the store. |
| [`STORE_SYNC_CONSUMER_ID`](#store_sync_consumer_id) | constant | Catalog id of the store sync's consumer. The `host:` scheme is neither a plugin key provenance nor a node consumer (`node:`), so it never collides with a plugin's deliveries. |
| [`STORE_SYNC_EVENT_TYPES`](#store_sync_event_types) | constant | The event types a store may hear of. |

## Functions

### is_store_sync_consumer_id

```rust
pub fn is_store_sync_consumer_id(plugin_id: &str) -> bool
```

True when `plugin_id` is the store sync's consumer.

### catalog_subscriptions

```rust
pub fn catalog_subscriptions() -> Vec<EventCatalogSubscription>
```

The consumer's catalog subscriptions: schema 1 of each event, the
reading events only for the changes a patron made themselves.

### upsert_catalog_row

```rust
pub async fn upsert_catalog_row(library: &LibraryStore, node_id: &str)
```

Heartbeats this node's row for the store sync's consumer.

#### Arguments

* `library` - Open library store.
* `node_id` - This node's catalog id.

### run_store_sync_delivery

```rust
pub async fn run_store_sync_delivery(
    state: &AppState,
    library: &LibraryStore,
    event: &DomainEventRecord,
    delivery: &EventDeliveryRecord,
)
```

Handles one claimed delivery for the store sync's consumer: queue the
syncs, then ack; retry later when a needed sync had already started;
dead-letter a body this consumer cannot read.

#### Arguments

* `state` - Daemon state.
* `library` - Open library store.
* `event` - The delivered event.
* `delivery` - The claimed delivery.

### run_personal_sync

```rust
pub async fn run_personal_sync(
    state: &Arc<AppState>,
    payload: &JobPayload,
    ctx: Option<&JobExecCtx>,
) -> Result<String>
```

Runs one `personal_sync` job: syncs the titles of one work on one store
account with the store.

A sync whose store asks for time, or whose sign-in a branch has to
refresh first, parks itself without spending an attempt.

#### Arguments

* `state` - Daemon state.
* `payload` - The job's payload: the account, the work (`title`) and
  the storefront instance.
* `ctx` - The job's claim.

#### Returns

What the sync did, for the job row.

#### Errors

Returns the store's or the database's error (retried with the queue's
backoff), and [`JobFailedForGood`](jobs.md#jobfailedforgood) when the account's sign-in no longer
works.

## Constants

### STORE_SYNC_CONSUMER_ID

```rust
pub const STORE_SYNC_CONSUMER_ID: &str = "host:store-sync";
```

Catalog id of the store sync's consumer. The `host:` scheme is neither
a plugin key provenance nor a node consumer (`node:`), so it never
collides with a plugin's deliveries.

### STORE_SYNC_EVENT_TYPES

```rust
pub const STORE_SYNC_EVENT_TYPES: [&str; 10] = _;
```

The event types a store may hear of.
