# bookclerkd_works::wished_works

The wished books the library now holds, as the Wishlist shows them.

A wish stays open after its book arrives, so a reader's list has to say
which of its books can be heard already. The answer goes by the same rule
that takes a book off the shared request queue (the library holds the
kind of recording the wish is for) and by the reader's patron scope. It
is about that recording alone: a narration someone downloaded does not
make a wished dramatisation playable.

| Item | Kind | Summary |
| --- | --- | --- |
| [`WishArrivalJson`](#wisharrivaljson) | struct | How far a wished recording has come since the library got hold of it. |
| [`wish_arrivals`](#wish_arrivals) | function | How far each wish the library now satisfies has come. |

## Structs

### WishArrivalJson

```rust
pub struct WishArrivalJson {
    /* private fields */
}
```

How far a wished recording has come since the library got hold of it.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

## Functions

### wish_arrivals

```rust
pub async fn wish_arrivals(
    state: &AppState,
    library: &LibraryStore,
    headers: &HeaderMap,
    wishes: &[TitleRequestRecord],
    route: &str,
) -> Result<BTreeMap<String, WishArrivalJson>, WorksError>
```

How far each wish the library now satisfies has come.

#### Arguments

* `library` - The handle `wishes` were read from.
* `wishes` - The caller's own wishes.
* `route` - The route, for the log line of a failed read.

#### Returns

Wish uuid to the wished recording's state. A wish for a recording the
library does not hold, or for a work outside the caller's scope, is left
out, so a patron cannot tell a hidden book from a missing one.

#### Errors

A 401 when the caller's session ended, a 500 when the library, the caller
or their scope cannot be read.
