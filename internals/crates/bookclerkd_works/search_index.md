# bookclerkd_works::search_index

This node's full-text works search index, kept current by library events.

`GET /api/library/works?q=` and `bookclerk library search` read the works
index under the node's own `search_index_works/`, so every daemon keeps
its own copy. Two pieces keep it current without a CLI run:

- **Event consumer.** Each node registers its own consumer,
  `host:search-index:<node id>`, on the durable outbox for the library
  model's events ([`INDEX_EVENT_TYPES`](#index_event_types)). Because the id names the node,
  every node receives every event (unlike Discover's library-wide
  consumer). An edition event refreshes the edition's work, and a
  holding event the work of its listing. A refresh deletes the work's
  document and adds it back while the work is held, so
  `holding_removed` drops a work nobody holds any more.
- **Rebuild job.** When the index has no finished rebuild of the current
  layout (a new node, a deleted directory, an older layout), the
  heartbeat queues a `search_index_rebuild` job pinned to this node
  (`bookclerk_library::JobPayload::node_id`), which reads the whole
  library in pages. Events delivered while it runs wait for it.

See `docs/internals/jobs.md` (*Search index*).

| Item | Kind | Summary |
| --- | --- | --- |
| [`consumer_id`](#consumer_id) | function | The search index consumer id of `node_id`. |
| [`is_search_consumer_id`](#is_search_consumer_id) | function | True when `plugin_id` is a node's search index consumer. |
| [`catalog_subscriptions`](#catalog_subscriptions) | function | The consumer's catalog subscriptions: schema 1 of each index event. |
| [`upsert_catalog_row`](#upsert_catalog_row) | function | Heartbeats this node's row for its search index consumer. |
| [`run_search_deliveries`](#run_search_deliveries) | function | Handles a claimed delivery for this node's search index consumer, together with the consumer's other deliveries that are ready now (up to `crate::event_worker::HOST_BATCH`): refreshes the documents they touched, each work once, then acks them; retries them shortly when the index is busy; dead-letters a body this consumer cannot read. |
| [`INDEX_EVENT_TYPES`](#index_event_types) | constant | The event types that change what the index holds. |

## Functions

### consumer_id

```rust
pub fn consumer_id(node_id: &str) -> String
```

The search index consumer id of `node_id`.

### is_search_consumer_id

```rust
pub fn is_search_consumer_id(plugin_id: &str) -> bool
```

True when `plugin_id` is a node's search index consumer.

### catalog_subscriptions

```rust
pub fn catalog_subscriptions() -> Vec<EventCatalogSubscription>
```

The consumer's catalog subscriptions: schema 1 of each index event.

### upsert_catalog_row

```rust
pub async fn upsert_catalog_row(library: &LibraryStore, node_id: &str)
```

Heartbeats this node's row for its search index consumer.

#### Arguments

* `library` - Open library store.
* `node_id` - This node's catalog id.

### run_search_deliveries

```rust
pub async fn run_search_deliveries(
    state: &AppState,
    library: &LibraryStore,
    node_id: &str,
    event: DomainEventRecord,
    delivery: EventDeliveryRecord,
)
```

Handles a claimed delivery for this node's search index consumer,
together with the consumer's other deliveries that are ready now (up to
[`crate::event_worker::HOST_BATCH`](../bookclerkd_core/event_worker.md#host_batch)): refreshes the documents they touched, each work once,
then acks them; retries them shortly when the index is busy;
dead-letters a body this consumer cannot read.

A podcast scan publishes an event per episode and a show's document
reads every episode, so deliveries that queue up while one refresh runs
are folded into the next (#989).

#### Arguments

* `state` - Daemon state (for the index directory).
* `library` - Open library store.
* `node_id` - This node's catalog id, for claiming more deliveries.
* `event` - The claimed delivery's event.
* `delivery` - The claimed delivery.

## Constants

### INDEX_EVENT_TYPES

```rust
pub const INDEX_EVENT_TYPES: [&str; 4] = _;
```

The event types that change what the index holds.

Every one is a host event type
([`bookclerk_plugin_manifest::HOST_EVENT_TYPES`](../bookclerk_plugin_manifest/types.md#host_event_types)), which no plugin may
produce, so the payloads come from the host.
