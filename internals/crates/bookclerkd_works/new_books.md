# bookclerkd_works::new_books

Notices that new books arrived: `library_new_books` for shared channels
and `new_books` for patrons' own addresses
(`docs/server/notifications.md`).

The daemon registers one library-wide consumer,
[`NEW_BOOKS_CONSUMER_ID`](#new_books_consumer_id), for `book_acquired`. Every node registers the
same id, so each arrival is handled once in the library. Neither type
goes anywhere until an administrator routes or offers it, and a delivery
nobody waits for is acknowledged without reading the book.

A patron's notice names only books their scope lets them see. A book is
named once, on its own or in a burst's notice: a second copy, or a
delivery that runs twice, raises nothing while the first notice is kept.

| Item | Kind | Summary |
| --- | --- | --- |
| [`is_new_books_consumer_id`](#is_new_books_consumer_id) | function | True when `plugin_id` is the new-books consumer. |
| [`upsert_catalog_row`](#upsert_catalog_row) | function | Heartbeats this node's row for the new-books consumer. |
| [`run_new_book_deliveries`](#run_new_book_deliveries) | function | Handles a claimed delivery together with the consumer's others that are ready now, so a burst of arrivals makes one notice: raises the notices, then acknowledges them all, or returns them all for a retry. |
| [`NEW_BOOKS_CONSUMER_ID`](#new_books_consumer_id) | constant | Catalog id of the consumer. The `host:` scheme never collides with a plugin's or a node queue's deliveries. |

## Functions

### is_new_books_consumer_id

```rust
pub fn is_new_books_consumer_id(plugin_id: &str) -> bool
```

True when `plugin_id` is the new-books consumer.

### upsert_catalog_row

```rust
pub async fn upsert_catalog_row(library: &LibraryStore, node_id: &str)
```

Heartbeats this node's row for the new-books consumer.

#### Arguments

* `library` - Open library store.
* `node_id` - This node's catalog id.

### run_new_book_deliveries

```rust
pub async fn run_new_book_deliveries(
    state: &AppState,
    library: &LibraryStore,
    node_id: &str,
    event: DomainEventRecord,
    delivery: EventDeliveryRecord,
)
```

Handles a claimed delivery together with the consumer's others that are
ready now, so a burst of arrivals makes one notice: raises the notices,
then acknowledges them all, or returns them all for a retry.

#### Arguments

* `state` - The daemon.
* `library` - Open library store.
* `node_id` - This node's catalog id, for claiming more deliveries.
* `event` - The claimed delivery's event.
* `delivery` - The claimed delivery.

## Constants

### NEW_BOOKS_CONSUMER_ID

```rust
pub const NEW_BOOKS_CONSUMER_ID: &str = "host:new-books";
```

Catalog id of the consumer. The `host:` scheme never collides with a
plugin's or a node queue's deliveries.
