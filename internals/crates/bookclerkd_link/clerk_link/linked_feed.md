# bookclerkd_link::clerk_link::linked_feed

On a clerk: trading Discover feeds for the card's person with the
library (`docs/adr/person-state.md`, *Linked recommendations*).

While the clerk socket is welcomed, the reader looks every
[`FEED_CHECK`](#feed_check) whether the card's person link (`card:<library id>`) is
due ([`LINKED_FEED_EVERY`](../../bookclerk_library/README.md#linked_feed_every)). When it is, it sends the person's stored
feed here (`discover.feed`, [`bookclerk_discover::linked_feed_for`](../../bookclerk_discover/README.md#linked_feed_for)),
stores the library's answer (`discover.cards`) as the person's
candidates (`LibraryStore::store_linked_cards`) and queues the
person's ranking, as a branch does over the node socket
([`crate::library_link::linked_feed`](../library_link/linked_feed.md)). A patron link trades the
patron's feed the same way, over its own person link.

## Constants

### FEED_CHECK

```rust
pub const FEED_CHECK: Duration = _;
```

How often a connected reader looks whether the card's link is due.
