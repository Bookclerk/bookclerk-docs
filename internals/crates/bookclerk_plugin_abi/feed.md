# bookclerk_plugin_abi::feed

Validation of `ContentSource.listFeeds` and `readFeed` replies before the
host stores a storefront's feeds or their entries.

Both replies are bytes a jailed storefront guest produced, so the host
checks them here, sans-IO, against the request and the bounds below. The
`feed_reply` fuzz target drives these functions (`fuzz/oracles/feed_reply.rs`)
with the same code the host runs. Each entry's book is checked later by
the same rules as any catalog hit, when the host resolves it.

| Item | Kind | Summary |
| --- | --- | --- |
| [`FeedField`](#feedfield) | enum | The descriptor field that broke a rule. |
| [`FeedReplyError`](#feedreplyerror) | enum | Why the host refused a feed reply; nothing from a refused reply is stored. |
| [`is_valid_feed_id`](#is_valid_feed_id) | function | Whether `id` is a valid feed id: 1 to `MAX_FEED_ID_BYTES` bytes of lowercase ASCII letters, digits, `-`, `_` and `.`. |
| [`validate_feed_list`](#validate_feed_list) | function | Checks one `listFeeds` reply. |
| [`validate_feed_page`](#validate_feed_page) | function | Checks one `readFeed` page against the request it answers. |
| [`decode_feed_list_bytes`](#decode_feed_list_bytes) | function | Decodes an unpacked single-segment Cap'n Proto message whose root is a `FeedList`, with a traversal budget derived from the input size. |
| [`encode_feed_list_bytes`](#encode_feed_list_bytes) | function | Encodes `list` as an unpacked single-segment Cap'n Proto message, the inverse of `decode_feed_list_bytes`. |
| [`decode_feed_page_bytes`](#decode_feed_page_bytes) | function | Decodes an unpacked single-segment Cap'n Proto message whose root is a `FeedPage`, with a traversal budget derived from the input size. |
| [`encode_feed_page_bytes`](#encode_feed_page_bytes) | function | Encodes `page` as an unpacked single-segment Cap'n Proto message, the inverse of `decode_feed_page_bytes`. |
| [`MAX_FEEDS`](#max_feeds) | constant | Most feeds one storefront may offer. |
| [`MAX_FEED_ID_BYTES`](#max_feed_id_bytes) | constant | Longest feed id in bytes. |
| [`MAX_FEED_TITLE_BYTES`](#max_feed_title_bytes) | constant | Longest feed title (the shelf heading) in bytes. |
| [`MAX_FEED_TEXT_BYTES`](#max_feed_text_bytes) | constant | Longest feed subtitle or attribution label in bytes. |
| [`MAX_FEED_URL_BYTES`](#max_feed_url_bytes) | constant | Longest attribution URL in bytes. |
| [`MAX_FEED_CODES`](#max_feed_codes) | constant | Most region or language codes one feed may name. |
| [`MAX_FEED_CODE_BYTES`](#max_feed_code_bytes) | constant | Longest region or language code in bytes. |
| [`MAX_FEED_PAGE`](#max_feed_page) | constant | Most entries one page of a feed may carry, whatever page size the host asked for. |
| [`MAX_FEED_CURSOR_BYTES`](#max_feed_cursor_bytes) | constant | Longest page cursor in bytes. |

## Enums

### FeedField

```rust
pub enum FeedField {
    FeedId,
    Title,
    Subtitle,
    Regions,
    Languages,
    AttributionLabel,
    AttributionUrl,
    MediaKinds,
}
```

The descriptor field that broke a rule.

**Variants**

- `FeedId`: `feedId` was empty, too long, or not lowercase ASCII letters, digits,
  `-`, `_` and `.`.
- `Title`: `title` was empty or over [`MAX_FEED_TITLE_BYTES`](#max_feed_title_bytes).
- `Subtitle`: `subtitle` was over [`MAX_FEED_TEXT_BYTES`](#max_feed_text_bytes).
- `Regions`: `regions` held too many codes, or a code that is empty, too long or
  not ASCII letters, digits and `-`.
- `Languages`: `languages` broke the same rules as `regions`.
- `AttributionLabel`: `attribution.label` was empty or over [`MAX_FEED_TEXT_BYTES`](#max_feed_text_bytes).
- `AttributionUrl`: `attribution.url` was over [`MAX_FEED_URL_BYTES`](#max_feed_url_bytes) or not `https://`
  with a host (an optional port, no user info).
- `MediaKinds`: `mediaKinds` named `unspecified` or a kind twice.

#### FeedField::as_str

```rust
pub fn as_str(self) -> &'static str
```

The field's wire name, for messages.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### FeedReplyError

```rust
pub enum FeedReplyError {
    TooManyFeeds { count: usize },
    DuplicateFeedId { index: usize },
    Descriptor { index: usize, field: FeedField },
    TooManyEntries { count: usize, most: usize },
    RankOutOfOrder { index: usize },
    ListDate,
    CursorTooLong,
    CursorRepeats,
}
```

Why the host refused a feed reply; nothing from a refused reply is stored.

**Variants**

- `TooManyFeeds`: `listFeeds` named more than [`MAX_FEEDS`](#max_feeds) feeds.
  - `count`: Feeds the reply named.
- `DuplicateFeedId`: Two feeds share an id.
  - `index`: Position of the second feed with the id.
- `Descriptor`: A descriptor field broke a bound.
  - `index`: Position of the feed in the reply.
  - `field`: The field that broke a rule.
- `TooManyEntries`: The page carried more entries than the host asked for, or than
  [`MAX_FEED_PAGE`](#max_feed_page).
  - `count`: Entries the reply carried.
  - `most`: Most the host accepts for this request.
- `RankOutOfOrder`: An entry's rank was 0, or lower than the entry before it.
  - `index`: Position of the entry in the page.
- `ListDate`: `listDate` was not a `YYYY-MM-DD` date.
- `CursorTooLong`: `nextCursor` was over [`MAX_FEED_CURSOR_BYTES`](#max_feed_cursor_bytes).
- `CursorRepeats`: `nextCursor` named the page the host just asked for, so following it
  would loop.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `From<FeedReplyError>`, `PartialEq`

## Functions

### is_valid_feed_id

```rust
pub fn is_valid_feed_id(id: &str) -> bool
```

Whether `id` is a valid feed id: 1 to [`MAX_FEED_ID_BYTES`](#max_feed_id_bytes) bytes of
lowercase ASCII letters, digits, `-`, `_` and `.`.

### validate_feed_list

```rust
pub fn validate_feed_list(list: &FeedList) -> Result<(), FeedReplyError>
```

Checks one `listFeeds` reply.

#### Arguments

* `list` - The decoded reply (untrusted).

#### Errors

Returns the first rule the reply breaks.

### validate_feed_page

```rust
pub fn validate_feed_page(
    page: &FeedPage,
    cursor: &str,
    limit: u32,
) -> Result<(), FeedReplyError>
```

Checks one `readFeed` page against the request it answers.

#### Arguments

* `page` - The decoded reply (untrusted).
* `cursor` - The cursor the host sent (empty for the first page).
* `limit` - The page size the host asked for; 0 means [`MAX_FEED_PAGE`](#max_feed_page).

#### Errors

Returns the first rule the reply breaks.

### decode_feed_list_bytes

```rust
pub fn decode_feed_list_bytes(bytes: &[u8]) -> Result<FeedList>
```

Decodes an unpacked single-segment Cap'n Proto message whose root is a
`FeedList`, with a traversal budget derived from the input size.

The host decodes replies through the RPC layer; this byte entry point
serves the `feed_reply` fuzz target and its corpus replay.

#### Arguments

* `bytes` - The message bytes (untrusted).

#### Returns

The decoded reply.

#### Errors

Returns the Cap'n Proto error the framing or the codec reports.

### encode_feed_list_bytes

```rust
pub fn encode_feed_list_bytes(list: &FeedList) -> Result<Vec<u8>>
```

Encodes `list` as an unpacked single-segment Cap'n Proto message, the
inverse of [`decode_feed_list_bytes`](#decode_feed_list_bytes).

#### Arguments

* `list` - The reply to encode.

#### Returns

The message bytes.

#### Errors

Returns the Cap'n Proto error the builder reports.

### decode_feed_page_bytes

```rust
pub fn decode_feed_page_bytes(bytes: &[u8]) -> Result<FeedPage>
```

Decodes an unpacked single-segment Cap'n Proto message whose root is a
`FeedPage`, with a traversal budget derived from the input size.

#### Arguments

* `bytes` - The message bytes (untrusted).

#### Returns

The decoded reply.

#### Errors

Returns the Cap'n Proto error the framing or the codec reports.

### encode_feed_page_bytes

```rust
pub fn encode_feed_page_bytes(page: &FeedPage) -> Result<Vec<u8>>
```

Encodes `page` as an unpacked single-segment Cap'n Proto message, the
inverse of [`decode_feed_page_bytes`](#decode_feed_page_bytes).

#### Arguments

* `page` - The reply to encode.

#### Returns

The message bytes.

#### Errors

Returns the Cap'n Proto error the builder reports.

## Constants

### MAX_FEEDS

```rust
pub const MAX_FEEDS: usize = 32;
```

Most feeds one storefront may offer.

### MAX_FEED_ID_BYTES

```rust
pub const MAX_FEED_ID_BYTES: usize = 64;
```

Longest feed id in bytes.

### MAX_FEED_TITLE_BYTES

```rust
pub const MAX_FEED_TITLE_BYTES: usize = 256;
```

Longest feed title (the shelf heading) in bytes.

### MAX_FEED_TEXT_BYTES

```rust
pub const MAX_FEED_TEXT_BYTES: usize = 512;
```

Longest feed subtitle or attribution label in bytes.

### MAX_FEED_URL_BYTES

```rust
pub const MAX_FEED_URL_BYTES: usize = 2048;
```

Longest attribution URL in bytes.

### MAX_FEED_CODES

```rust
pub const MAX_FEED_CODES: usize = 64;
```

Most region or language codes one feed may name.

### MAX_FEED_CODE_BYTES

```rust
pub const MAX_FEED_CODE_BYTES: usize = 16;
```

Longest region or language code in bytes.

### MAX_FEED_PAGE

```rust
pub const MAX_FEED_PAGE: usize = 200;
```

Most entries one page of a feed may carry, whatever page size the host
asked for.

### MAX_FEED_CURSOR_BYTES

```rust
pub const MAX_FEED_CURSOR_BYTES: usize = 512;
```

Longest page cursor in bytes.
