# bookclerk_audible_catalog::personal

The account holder's own state on Audible (listening position, finished
marks, star ratings, review and wishlist), read from and written to
Audible's signed API by the `audible` guest's `readPersonalState`,
`writePersonalState` and `listWantedTitles`
(`docs/adr/store-personal-state.md`).

Everything here is sans-IO: the guest sends the requests and hands the
reply bodies to the parsers, which the `audible_personal` fuzz target and
the corpus replay test drive the same way. A reply is untrusted, so the
parsers keep only what fits the plugin ABI's bounds: ten-character ASINs,
positions within `MAX_PERSONAL_TIMELINE_MS`, whole-star ratings from 1 to
`MAX_STAR_RATING`, and review text within its byte limits with no
control characters the host would refuse.

The endpoints, as the Audible Android app calls them (paths relative to
`https://api.audible.{tld}/1.0/`):

| Field | Read | Write |
| --- | --- | --- |
| Position | `GET annotations/lastpositions?asins=…` | `PUT lastpositions/{asin}` |
| Finished | `GET stats/status/finished` | `PUT stats/events` |
| Ratings, review | `GET library/reviews/{asin}` | `PUT catalog/review` |
| Wishlist | `GET collections/__WISHLIST/items` | `POST` and `DELETE` of the same |

A wishlist write names the state of the list it changes: the
`state_token` that `GET collections/__WISHLIST` answers
([`parse_collection_state`](#parse_collection_state)).

A position write names the recording by its content reference (ACR),
which `GET content/{asin}/metadata?response_groups=content_reference`
answers ([`parse_content_acr`](#parse_content_acr)); Audible refuses a position whose ACR
does not belong to the ASIN.

| Item | Kind | Summary |
| --- | --- | --- |
| [`PositionRead`](#positionread) | struct | One title's listening position on Audible. |
| [`FinishedRead`](#finishedread) | struct | One title's finished mark on Audible. |
| [`FinishedPage`](#finishedpage) | struct | One page of Audible's finished marks. |
| [`ReviewRead`](#reviewread) | struct | The account holder's own rating and review of one title. |
| [`WishlistItem`](#wishlistitem) | struct | One title on the account holder's wishlist. |
| [`WishlistPage`](#wishlistpage) | struct | One page of the account holder's wishlist. |
| [`WishlistPlace`](#wishlistplace) | struct | Where a part of the wishlist starts, as the cursor of `listWantedTitles` spells it: Audible's token of the page, and how many of its titles earlier parts listed. Audible may put more titles on a page than one reply carries. |
| [`ReviewWrite`](#reviewwrite) | struct | The rating and review to save with `PUT catalog/review`. |
| [`FinishedWrite`](#finishedwrite) | struct | One finished mark to save with `PUT stats/events`. |
| [`PersonalReplyError`](#personalreplyerror) | enum | Why a personal-state reply could not be read at all; a reply that reads but carries odd entries drops those entries instead. |
| [`parse_audible_time`](#parse_audible_time) | function | Unix milliseconds of an Audible time: RFC 3339 (`2026-12-16T05:10:00Z`, `…00.123+00:00`), an offset without a colon (`…00.123+0000`) or no zone at all (read as UTC), with a `T` or, as `annotations/lastpositions` writes `last_updated` (`2026-12-17 04:00:36.246`), a space between the date and the time. `None` for anything else or a time before 1970. |
| [`parse_last_positions`](#parse_last_positions) | function | The positions in Audible's `annotations/lastpositions` reply: one per ASIN whose `last_position_heard.status` is `Exists` (any case), with its `position_ms` when that is a whole number from 0 to `MAX_PERSONAL_TIMELINE_MS`. An ASIN listed twice keeps its first entry. |
| [`parse_finished_page`](#parse_finished_page) | function | One page of Audible's `stats/status/finished` reply: each entry with an ASIN and a boolean `is_marked_as_finished`, dated by `event_timestamp` (else `update_date`). An ASIN listed twice keeps its latest mark (the later one on a tie). The continuation is the non-empty `continuation_token`, at most `MAX_FINISHED_CONTINUATION_BYTES` of visible ASCII; any other token that is not null or empty marks the page `FinishedPage::unusable_continuation`. |
| [`parse_wishlist_page`](#parse_wishlist_page) | function | One page of Audible's `collections/__WISHLIST/items` reply: each entry with an ASIN, dated by `addition_date`. An ASIN listed twice keeps its first entry. The continuation reads as in `parse_finished_page`. |
| [`parse_collection_state`](#parse_collection_state) | function | The `state_token` of Audible's `collections/{id}` reply, which a change to that collection must name. |
| [`wishlist_add_body`](#wishlist_add_body) | function | The body of the `POST collections/__WISHLIST/items` that puts `asins` on the wishlist. |
| [`parse_user_review`](#parse_user_review) | function | The account holder's review in Audible's `library/reviews/{asin}` reply: the first object in `review_list`, with its `ratings` (`overall_rating`, `performance_rating`, `story_rating`), `title`, `body` and `submission_date`. `None` when the list is empty or its first entry carries no rating and no text. |
| [`review_request_body`](#review_request_body) | function | The JSON body of `PUT catalog/review`, as the Audible app sends it: the ratings set (1 to `MAX_STAR_RATING`) as `rating_dimensions`, and the title and text only when not empty. Audible has no way to clear a rating here, so a rating outside 1 to `MAX_STAR_RATING` is left out. |
| [`review_saved`](#review_saved) | function | Whether Audible saved a review: its reply carries a non-empty `review_id` (a string or a number). |
| [`finished_events_body`](#finished_events_body) | function | The JSON body of `PUT stats/events` for `marks`, as the Audible app sends a manual mark: `ManualMarkAsFinished` or `ManualMarkAsUnfinished`, the event time in UTC, the store, and the book's length when known. |
| [`finished_start_date`](#finished_start_date) | function | `ms` as RFC 3339 in UTC with milliseconds, for the `start_date` of a finished listing. |
| [`parse_content_acr`](#parse_content_acr) | function | The content reference (ACR) in Audible's `content/{asin}/metadata?response_groups=content_reference` reply: its `content_metadata.content_reference.acr`, trimmed, when that is 1 to `MAX_ACR_BYTES` of visible ASCII; `None` when the reply names none. |
| [`position_request_body`](#position_request_body) | function | The JSON body of `PUT lastpositions/{asin}`, as the Audible app sends it: the recording's ACR, the ASIN and the position in milliseconds. |
| [`MAX_FINISHED_CONTINUATION_BYTES`](#max_finished_continuation_bytes) | constant | The longest continuation token kept from a page of finished marks or of the wishlist, and the longest state token kept from the wishlist; a longer one is refused rather than travel in a request. |
| [`WISHLIST_ID`](#wishlist_id) | constant | Audible's id of the account holder's wishlist among their collections. |
| [`MAX_ACR_BYTES`](#max_acr_bytes) | constant | The longest content reference kept from a metadata reply; a longer one is not an ACR and the position is not sent. |

## Structs

### PositionRead

```rust
pub struct PositionRead {
    pub asin: String,
    pub position_ms: Option<u64>,
    pub changed_at_ms: u64,
}
```

One title's listening position on Audible.

**Fields**

- `asin`: The title's ASIN, upper-cased.
- `position_ms`: Milliseconds from the start, at most `MAX_PERSONAL_TIMELINE_MS`;
  `None` when Audible holds a position that does not read, so nobody
  takes the title for one never played.
- `changed_at_ms`: When Audible says the position last changed, unix milliseconds; 0
  when it gave no time that parses.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### FinishedRead

```rust
pub struct FinishedRead {
    pub asin: String,
    pub finished: bool,
    pub changed_at_ms: u64,
}
```

One title's finished mark on Audible.

**Fields**

- `asin`: The title's ASIN, upper-cased.
- `finished`: Whether the title is marked finished.
- `changed_at_ms`: When the mark was set, unix milliseconds; 0 when Audible gave no time
  that parses.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### FinishedPage

```rust
pub struct FinishedPage {
    pub marks: Vec<FinishedRead>,
    pub continuation: Option<String>,
    pub unusable_continuation: bool,
}
```

One page of Audible's finished marks.

**Fields**

- `marks`: The marks on this page, each ASIN at most once (its latest mark).
- `continuation`: The token for the next page; `None` on the last page or when the
  reply's token cannot be used.
- `unusable_continuation`: True when the reply named a next page with a token that cannot be
  used (not a string, too long or not visible ASCII): the listing
  does not end here, it cannot be followed.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### ReviewRead

```rust
pub struct ReviewRead {
    pub overall: Option<u32>,
    pub performance: Option<u32>,
    pub story: Option<u32>,
    pub title: Option<String>,
    pub text: Option<String>,
    pub changed_at_ms: u64,
}
```

The account holder's own rating and review of one title.

**Fields**

- `overall`: Overall rating, 1 to `MAX_STAR_RATING`; `None` when unrated.
- `performance`: Performance rating, 1 to `MAX_STAR_RATING`; `None` when unrated.
- `story`: Story rating, 1 to `MAX_STAR_RATING`; `None` when unrated.
- `title`: Review headline: one line, at most `MAX_REVIEW_TITLE_BYTES`; `None`
  when empty.
- `text`: Review body: plain text, at most `MAX_REVIEW_TEXT_BYTES`; `None` when
  empty.
- `changed_at_ms`: When the review was submitted, unix milliseconds; 0 when Audible gave
  no time that parses.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### WishlistItem

```rust
pub struct WishlistItem {
    pub asin: String,
    pub added_at_ms: u64,
}
```

One title on the account holder's wishlist.

**Fields**

- `asin`: The title's ASIN, upper-cased.
- `added_at_ms`: When it was added, unix milliseconds; 0 when Audible gave no time
  that parses.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### WishlistPage

```rust
pub struct WishlistPage {
    pub items: Vec<WishlistItem>,
    pub continuation: Option<String>,
    pub unusable_continuation: bool,
}
```

One page of the account holder's wishlist.

**Fields**

- `items`: The titles on this page in Audible's order, each ASIN once.
- `continuation`: The token for the next page; `None` on the last page or when the
  reply's token cannot be used.
- `unusable_continuation`: True when the reply named a next page with a token that cannot be
  used, as in [`FinishedPage::unusable_continuation`](#finishedpage).

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### WishlistPlace

```rust
pub struct WishlistPlace {
    pub token: Option<String>,
    pub skip: usize,
}
```

Where a part of the wishlist starts, as the cursor of `listWantedTitles`
spells it: Audible's token of the page, and how many of its titles
earlier parts listed. Audible may put more titles on a page than one
reply carries.

**Fields**

- `token`: Audible's continuation token; `None` for the first page.
- `skip`: Titles of the page already listed.

#### WishlistPlace::parse

```rust
pub fn parse(cursor: &str) -> Option<Self>
```

The place `cursor` names; the start for an empty one.

##### Returns

`None` for anything but the empty cursor and what [`Self::cursor`](#wishlistplacecursor)
writes for a place past the start.

#### WishlistPlace::cursor

```rust
pub fn cursor(&self) -> String
```

The cursor [`Self::parse`](#wishlistplaceparse) reads back: the count, a dot and the
token.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### ReviewWrite

```rust
pub struct ReviewWrite {
    pub asin: String,
    pub overall: Option<u32>,
    pub performance: Option<u32>,
    pub story: Option<u32>,
    pub title: Option<String>,
    pub text: Option<String>,
}
```

The rating and review to save with `PUT catalog/review`.

**Fields**

- `asin`: The title's ASIN.
- `overall`: Overall rating, 1 to `MAX_STAR_RATING`; `None` leaves it out.
- `performance`: Performance rating; `None` leaves it out.
- `story`: Story rating; `None` leaves it out.
- `title`: Review headline; `None` or empty leaves it out.
- `text`: Review body; `None` or empty leaves it out.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### FinishedWrite

```rust
pub struct FinishedWrite {
    pub asin: String,
    pub finished: bool,
    pub at_ms: u64,
    pub runtime_ms: Option<u64>,
}
```

One finished mark to save with `PUT stats/events`.

**Fields**

- `asin`: The title's ASIN.
- `finished`: Mark finished (`true`) or unfinished.
- `at_ms`: When the patron set the mark, unix milliseconds.
- `runtime_ms`: The recording's runtime in milliseconds, when known.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### PersonalReplyError

```rust
pub enum PersonalReplyError {
    NotJson,
    MissingList(&'static str),
    MissingObject(&'static str),
}
```

Why a personal-state reply could not be read at all; a reply that reads
but carries odd entries drops those entries instead.

**Variants**

- `NotJson`: The body is not JSON.
- `MissingList`: The body is JSON but not an object holding the expected list.
- `MissingObject`: The body is JSON but not an object, or holds something other than
  an object under the named key.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Functions

### parse_audible_time

```rust
pub fn parse_audible_time(text: &str) -> Option<u64>
```

Unix milliseconds of an Audible time: RFC 3339 (`2026-12-16T05:10:00Z`,
`…00.123+00:00`), an offset without a colon (`…00.123+0000`) or no zone
at all (read as UTC), with a `T` or, as `annotations/lastpositions`
writes `last_updated` (`2026-12-17 04:00:36.246`), a space between the
date and the time. `None` for anything else or a time before 1970.

#### Arguments

* `text` - The time as Audible wrote it.

### parse_last_positions

```rust
pub fn parse_last_positions(body: &[u8]) -> Result<Vec<PositionRead>, PersonalReplyError>
```

The positions in Audible's `annotations/lastpositions` reply: one per
ASIN whose `last_position_heard.status` is `Exists` (any case), with its
`position_ms` when that is a whole number from 0 to
`MAX_PERSONAL_TIMELINE_MS`.
An ASIN listed twice keeps its first entry.

#### Arguments

* `body` - The reply body.

#### Errors

[`PersonalReplyError`](#personalreplyerror) when the body is not a JSON object with an
`asin_last_position_heard_annots` list.

### parse_finished_page

```rust
pub fn parse_finished_page(body: &[u8]) -> Result<FinishedPage, PersonalReplyError>
```

One page of Audible's `stats/status/finished` reply: each entry with an
ASIN and a boolean `is_marked_as_finished`, dated by `event_timestamp`
(else `update_date`). An ASIN listed twice keeps its latest mark (the
later one on a tie). The continuation is the non-empty
`continuation_token`, at most [`MAX_FINISHED_CONTINUATION_BYTES`](#max_finished_continuation_bytes) of
visible ASCII; any other token that is not null or empty marks the page
[`FinishedPage::unusable_continuation`](#finishedpage).

#### Arguments

* `body` - The reply body.

#### Errors

[`PersonalReplyError`](#personalreplyerror) when the body is not a JSON object with a
`mark_as_finished_status_list` list.

### parse_wishlist_page

```rust
pub fn parse_wishlist_page(body: &[u8]) -> Result<WishlistPage, PersonalReplyError>
```

One page of Audible's `collections/__WISHLIST/items` reply: each entry
with an ASIN, dated by `addition_date`. An ASIN listed twice keeps its
first entry. The continuation reads as in [`parse_finished_page`](#parse_finished_page).

#### Arguments

* `body` - The reply body.

#### Errors

[`PersonalReplyError`](#personalreplyerror) when the body is not a JSON object with an
`items` list.

### parse_collection_state

```rust
pub fn parse_collection_state(body: &[u8]) -> Result<Option<String>, PersonalReplyError>
```

The `state_token` of Audible's `collections/{id}` reply, which a change
to that collection must name.

#### Arguments

* `body` - The reply body.

#### Returns

The token; `None` when the reply has none of 1 to
[`MAX_FINISHED_CONTINUATION_BYTES`](#max_finished_continuation_bytes) bytes of visible ASCII.

#### Errors

[`PersonalReplyError::NotJson`](#personalreplyerror) when the body is not JSON.

### wishlist_add_body

```rust
pub fn wishlist_add_body(asins: &[String], state_token: &str) -> Value
```

The body of the `POST collections/__WISHLIST/items` that puts `asins` on
the wishlist.

#### Arguments

* `asins` - The titles.
* `state_token` - The list's state ([`parse_collection_state`](#parse_collection_state)).

### parse_user_review

```rust
pub fn parse_user_review(body: &[u8]) -> Result<Option<ReviewRead>, PersonalReplyError>
```

The account holder's review in Audible's `library/reviews/{asin}`
reply: the first object in `review_list`, with its `ratings`
(`overall_rating`, `performance_rating`, `story_rating`), `title`,
`body` and `submission_date`. `None` when the list is empty or its first
entry carries no rating and no text.

#### Arguments

* `body` - The reply body.

#### Errors

[`PersonalReplyError`](#personalreplyerror) when the body is not a JSON object with a
`review_list` list.

### review_request_body

```rust
pub fn review_request_body(write: &ReviewWrite) -> Value
```

The JSON body of `PUT catalog/review`, as the Audible app sends it: the
ratings set (1 to `MAX_STAR_RATING`) as `rating_dimensions`, and the
title and text only when not empty. Audible has no way to clear a rating
here, so a rating outside 1 to `MAX_STAR_RATING` is left out.

#### Arguments

* `write` - What to save.

### review_saved

```rust
pub fn review_saved(body: &[u8]) -> bool
```

Whether Audible saved a review: its reply carries a non-empty
`review_id` (a string or a number).

#### Arguments

* `body` - The reply body of `PUT catalog/review`.

### finished_events_body

```rust
pub fn finished_events_body(marks: &[FinishedWrite]) -> Value
```

The JSON body of `PUT stats/events` for `marks`, as the Audible app
sends a manual mark: `ManualMarkAsFinished` or `ManualMarkAsUnfinished`,
the event time in UTC, the store, and the book's length when known.

#### Arguments

* `marks` - The marks to save.

### finished_start_date

```rust
pub fn finished_start_date(ms: u64) -> String
```

`ms` as RFC 3339 in UTC with milliseconds, for the `start_date` of a
finished listing.

#### Arguments

* `ms` - Unix milliseconds.

### parse_content_acr

```rust
pub fn parse_content_acr(body: &[u8]) -> Result<Option<String>, PersonalReplyError>
```

The content reference (ACR) in Audible's
`content/{asin}/metadata?response_groups=content_reference` reply: its
`content_metadata.content_reference.acr`, trimmed, when that is 1 to
[`MAX_ACR_BYTES`](#max_acr_bytes) of visible ASCII; `None` when the reply names none.

#### Arguments

* `body` - The reply body.

#### Errors

[`PersonalReplyError::NotJson`](#personalreplyerror), or [`PersonalReplyError::MissingObject`](#personalreplyerror)
when the body has no `content_metadata` object.

### position_request_body

```rust
pub fn position_request_body(asin: &str, acr: &str, position_ms: u64) -> Value
```

The JSON body of `PUT lastpositions/{asin}`, as the Audible app sends
it: the recording's ACR, the ASIN and the position in milliseconds.

#### Arguments

* `asin` - The title's ASIN.
* `acr` - The recording's content reference ([`parse_content_acr`](#parse_content_acr)).
* `position_ms` - Milliseconds from the start.

## Constants

### MAX_FINISHED_CONTINUATION_BYTES

```rust
pub const MAX_FINISHED_CONTINUATION_BYTES: usize = 2_048;
```

The longest continuation token kept from a page of finished marks or of
the wishlist, and the longest state token kept from the wishlist; a
longer one is refused rather than travel in a request.

### WISHLIST_ID

```rust
pub const WISHLIST_ID: &str = "__WISHLIST";
```

Audible's id of the account holder's wishlist among their collections.

### MAX_ACR_BYTES

```rust
pub const MAX_ACR_BYTES: usize = 256;
```

The longest content reference kept from a metadata reply; a longer one
is not an ACR and the position is not sent.
