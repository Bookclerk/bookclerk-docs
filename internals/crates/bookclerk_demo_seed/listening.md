# bookclerk_demo_seed::listening

What Sam and the visitor listened to in the weeks before the demo.

Stats, the patrons' board and the shelves are counted from what people
heard, and nobody listens in a demo: it has no audio files. So the seed
writes the listening an app would have reported ([`seed_listening`](#seed_listening)):
sessions on most days up to yesterday, books finished on the day their
last session ended, and one book each is in the middle of. Three books
are on both lists, so the two have something in common to compare.

## Functions

### seed_listening

```rust
pub async fn seed_listening(
    store: &LibraryStore,
    plugin_keys: &BTreeMap<&str, String>,
    records: &StoreRecords,
    when: DateTime<Utc>,
) -> Result<()>
```

Writes what Sam and the visitor listened to before the demo began: the
sessions Stats counts, where each stopped in the book they are in, and
the books they finished with the days they did.

Run it after [`crate::seed`](README.md#seed) and [`crate::seed_visitor`](README.md#seed_visitor). A listener the
library does not have is left out, as is a book of a storefront missing
from `plugin_keys`. Running it again replaces what it wrote.

#### Arguments

* `store` - The open library.
* `plugin_keys` - PluginKey of each enrolled storefront, by plugin id.
* `records` - The storefront records [`crate::seed`](README.md#seed) was given.
* `when` - The time the library was seeded; the days count back from it.

#### Errors

Returns an error when a read or write fails.
