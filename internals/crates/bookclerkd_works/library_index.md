# bookclerkd_works::library_index

The library's page index (`library_work_rows`), kept current by library
events.

`GET /api/library/works` pages one row per held work from this index
(see [`bookclerk_library::LibraryStore::library_works_page`](../bookclerk_library/README.md#librarystorelibrary_works_page)). Two pieces
keep it current:

- **Event consumer.** The daemon registers one library-wide consumer,
  [`LIBRARY_INDEX_CONSUMER_ID`](#library_index_consumer_id), on the durable outbox for the library
  model's events ([`INDEX_EVENT_TYPES`](#index_event_types)). Every node registers the same
  id, so the catalog collapses them into one subscriber and each event
  is handled once in the library. An edition event refreshes the
  edition's work, a holding event the work of its listing, and
  `book_acquired` the work of its edition (or title), and
  `edition_acquire_changed` the work of its edition.
- **Rebuild job.** When the library has no finished build of
  [`bookclerk_library::LIBRARY_INDEX_LAYOUT`](../bookclerk_library/README.md#library_index_layout) (a new library, a database
  copied to another backend, a new layout), the heartbeat queues one
  `library_index_rebuild` job, which any node claims and which walks
  every work in pages.

Rows are refreshed from the model as it is when the refresh reads it, so
a delivery that runs late, twice, or beside the rebuild still leaves the
right row. See `docs/internals/jobs.md` (*Library index*).

| Item | Kind | Summary |
| --- | --- | --- |
| [`is_library_index_consumer_id`](#is_library_index_consumer_id) | function | True when `plugin_id` is the page index consumer. |
| [`catalog_subscriptions`](#catalog_subscriptions) | function | The consumer's catalog subscriptions: schema 1 of each index event. |
| [`upsert_catalog_row`](#upsert_catalog_row) | function | Heartbeats this node's row for the page index consumer. |
| [`run_library_index_deliveries`](#run_library_index_deliveries) | function | Handles a claimed delivery for the page index consumer, together with the consumer's other deliveries that are ready now (up to `DRAIN_BATCH`): refreshes every work they touched once, then acks them; retries them all when the refresh fails; dead-letters a body this consumer cannot read. |
| [`LIBRARY_INDEX_CONSUMER_ID`](#library_index_consumer_id) | constant | Catalog id of the page index consumer. The `host:` scheme is not a plugin key provenance nor a node queue consumer (`node:`), so it never collides with a plugin's deliveries. |
| [`INDEX_EVENT_TYPES`](#index_event_types) | constant | The event types that change a work's row. |

## Functions

### is_library_index_consumer_id

```rust
pub fn is_library_index_consumer_id(plugin_id: &str) -> bool
```

True when `plugin_id` is the page index consumer.

### catalog_subscriptions

```rust
pub fn catalog_subscriptions() -> Vec<EventCatalogSubscription>
```

The consumer's catalog subscriptions: schema 1 of each index event.

### upsert_catalog_row

```rust
pub async fn upsert_catalog_row(library: &LibraryStore, node_id: &str)
```

Heartbeats this node's row for the page index consumer.

#### Arguments

* `library` - Open library store.
* `node_id` - This node's catalog id.

### run_library_index_deliveries

```rust
pub async fn run_library_index_deliveries(
    library: &LibraryStore,
    node_id: &str,
    event: DomainEventRecord,
    delivery: EventDeliveryRecord,
)
```

Handles a claimed delivery for the page index consumer, together with
the consumer's other deliveries that are ready now (up to
`DRAIN_BATCH`): refreshes every work they touched once, then acks
them; retries them all when the refresh fails; dead-letters a body this
consumer cannot read.

A scan of a podcast with N episodes publishes about N events for one
show, and a refresh reads every episode, so refreshing per event cost
O(N²) reads. Deliveries that queue up while a refresh runs are claimed
and folded into the next one, so the show is read about once per batch
(#989). Rows derive from the model as the refresh reads it, so the
order of the events does not matter.

#### Arguments

* `library` - Open library store.
* `node_id` - This node's catalog id, for claiming more deliveries.
* `event` - The claimed delivery's event.
* `delivery` - The claimed delivery.

## Constants

### LIBRARY_INDEX_CONSUMER_ID

```rust
pub const LIBRARY_INDEX_CONSUMER_ID: &str = "host:library-index";
```

Catalog id of the page index consumer. The `host:` scheme is not a
plugin key provenance nor a node queue consumer (`node:`), so it never
collides with a plugin's deliveries.

### INDEX_EVENT_TYPES

```rust
pub const INDEX_EVENT_TYPES: [&str; 7] = _;
```

The event types that change a work's row.

Every one is a host event type
([`bookclerk_plugin_manifest::HOST_EVENT_TYPES`](../bookclerk_plugin_manifest/types.md#host_event_types)), which no plugin may
produce, so the payloads come from the host.
