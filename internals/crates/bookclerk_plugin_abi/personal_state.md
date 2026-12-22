# bookclerk_plugin_abi::personal_state

Validation of `ContentSource.readPersonalState` and `writePersonalState`
replies before the host merges an account holder's own state (listening
position, finished flag, ratings, review) from a storefront.

Both replies are bytes a jailed storefront guest produced, so the host
checks them here, sans-IO, against the request and the bounds below. The
`personal_state_reply` fuzz target drives these functions
(`fuzz/oracles/personal_state_reply.rs`) with the same code the host runs.
See `docs/adr/store-personal-state.md`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`PersonalStateField`](#personalstatefield) | enum | The entry field that broke a rule. |
| [`PersonalStateReplyError`](#personalstatereplyerror) | enum | Why the host refused a personal-state reply; nothing from a refused reply is merged. |
| [`any_personal_field`](#any_personal_field) | function | Whether `fields` names any part of a patron's state. |
| [`is_valid_reading_day`](#is_valid_reading_day) | function | Whether `day` is a calendar date written `YYYY-MM-DD` (years 1000 to 9999), the form `startedOn` and `finishedOn` carry. |
| [`is_valid_personal_product_id`](#is_valid_personal_product_id) | function | Whether `id` is a usable store product id: not empty, at most `MAX_PERSONAL_PRODUCT_ID_BYTES`, and free of control characters. |
| [`validate_read_personal_state`](#validate_read_personal_state) | function | Validates a `readPersonalState` reply against the request it answers. |
| [`validate_write_personal_state`](#validate_write_personal_state) | function | Validates a `writePersonalState` reply against the changes it answers. |
| [`decode_read_personal_state_bytes`](#decode_read_personal_state_bytes) | function | Decodes an unpacked single-segment Cap'n Proto message whose root is a `ReadPersonalStateResult`, with a traversal budget derived from the input size. The host decodes replies through the RPC layer; this byte entry point serves the `personal_state_reply` fuzz target and its replay. |
| [`encode_read_personal_state_bytes`](#encode_read_personal_state_bytes) | function | Encodes `result` as an unpacked single-segment Cap'n Proto message, the inverse of `decode_read_personal_state_bytes`. |
| [`decode_write_personal_state_bytes`](#decode_write_personal_state_bytes) | function | Decodes an unpacked single-segment Cap'n Proto message whose root is a `WritePersonalStateResult`, as `decode_read_personal_state_bytes` does. |
| [`encode_write_personal_state_bytes`](#encode_write_personal_state_bytes) | function | Encodes `result` as an unpacked single-segment Cap'n Proto message, the inverse of `decode_write_personal_state_bytes`. |
| [`MAX_PERSONAL_STATE_BATCH`](#max_personal_state_batch) | constant | Most product ids in one call, changes in one write, and entries or outcomes in one reply. |
| [`MAX_REVIEW_TITLE_BYTES`](#max_review_title_bytes) | constant | Longest review title in bytes. |
| [`MAX_REVIEW_TEXT_BYTES`](#max_review_text_bytes) | constant | Longest review text in bytes. |
| [`MAX_PERSONAL_PRODUCT_ID_BYTES`](#max_personal_product_id_bytes) | constant | Longest store product id in bytes. |
| [`MAX_PERSONAL_OUTCOME_TEXT_BYTES`](#max_personal_outcome_text_bytes) | constant | Longest outcome `code` or `message` in bytes. |
| [`MAX_STAR_RATING`](#max_star_rating) | constant | Highest star rating a store may report or receive. |
| [`MAX_RATING_STEPS`](#max_rating_steps) | constant | Highest `ratingSteps` a store may report: the top of the largest scale (`points` out of 100). |
| [`MAX_PERSONAL_TITLE_IDENTIFIERS`](#max_personal_title_identifiers) | constant | Most identifiers on one title the host asks about by identifiers. |
| [`MAX_PERSONAL_STORE_REF_BYTES`](#max_personal_store_ref_bytes) | constant | Longest store reference for a title in bytes. |
| [`MAX_PERSONAL_TIMELINE_MS`](#max_personal_timeline_ms) | constant | Longest position or runtime a store may report, in milliseconds (1,000 hours; the longest audiobooks run about 150). |

## Enums

### PersonalStateField

```rust
pub enum PersonalStateField {
    ProductId,
    Timeline,
    Rating,
    ReadingDate,
    StoreRef,
    ReviewTitle,
    ReviewText,
}
```

The entry field that broke a rule.

**Variants**

- `ProductId`: `productId` was empty, too long, or held a control character.
- `Timeline`: `positionMs` or `runtimeMs` was over [`MAX_PERSONAL_TIMELINE_MS`](#max_personal_timeline_ms).
- `Rating`: A star rating was over [`MAX_STAR_RATING`](#max_star_rating), or `ratingSteps` over
  [`MAX_RATING_STEPS`](#max_rating_steps).
- `ReadingDate`: `startedOn` or `finishedOn` was not a `YYYY-MM-DD` calendar date.
- `StoreRef`: `storeRef` was over [`MAX_PERSONAL_STORE_REF_BYTES`](#max_personal_store_ref_bytes) or held a
  control character.
- `ReviewTitle`: `reviewTitle` was over [`MAX_REVIEW_TITLE_BYTES`](#max_review_title_bytes) or held a control
  character.
- `ReviewText`: `reviewText` was over [`MAX_REVIEW_TEXT_BYTES`](#max_review_text_bytes) or held a control
  character other than a line break or tab.

#### PersonalStateField::as_str

```rust
pub fn as_str(self) -> &'static str
```

The field's wire name, for messages.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### PersonalStateReplyError

```rust
pub enum PersonalStateReplyError {
    TooMany { count: usize },
    Unasked { index: usize },
    Duplicate { index: usize },
    Entry { index: usize, field: PersonalStateField },
    OutcomeText { index: usize },
    Stop,
    CursorTooLong,
    CursorRepeats,
    CredentialsTooLong,
}
```

Why the host refused a personal-state reply; nothing from a refused reply
is merged.

**Variants**

- `TooMany`: The reply carried more than [`MAX_PERSONAL_STATE_BATCH`](#max_personal_state_batch) entries or
  outcomes.
  - `count`: Items the reply carried.
- `Unasked`: An entry or outcome named a product the host did not ask about.
  - `index`: Position of the item in the reply.
- `Duplicate`: Two entries or outcomes named the same product.
  - `index`: Position of the second item with the product id.
- `Entry`: An entry field broke a bound.
  - `index`: Position of the entry in the reply.
  - `field`: The field that broke a rule.
- `OutcomeText`: An outcome's `code` or `message` was over
  [`MAX_PERSONAL_OUTCOME_TEXT_BYTES`](#max_personal_outcome_text_bytes).
  - `index`: Position of the outcome in the reply.
- `Stop`: `stopCode` or `stopMessage` was over
  [`MAX_PERSONAL_OUTCOME_TEXT_BYTES`](#max_personal_outcome_text_bytes), or a `stopMessage` or
  `stopRetryAfterMs` came without a `stopCode`.
- `CursorTooLong`: `nextCursor` or `syncToken` was over [`MAX_SCAN_CURSOR_BYTES`](README.md#max_scan_cursor_bytes).
- `CursorRepeats`: `nextCursor` named the page the host just asked for, so following it
  would loop.
- `CredentialsTooLong`: `refreshedCredentials` was over [`MAX_REFRESHED_CREDENTIAL_BYTES`](README.md#max_refreshed_credential_bytes).

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `From<PersonalStateReplyError>`, `PartialEq`

## Functions

### any_personal_field

```rust
pub fn any_personal_field(fields: &PersonalFields) -> bool
```

Whether `fields` names any part of a patron's state.

#### Arguments

* `fields` - The fields a capability or call covers.

#### Returns

`true` when at least one field is set.

### is_valid_reading_day

```rust
pub fn is_valid_reading_day(day: &str) -> bool
```

Whether `day` is a calendar date written `YYYY-MM-DD` (years 1000 to
9999), the form `startedOn` and `finishedOn` carry.

#### Arguments

* `day` - The date the guest sent.

#### Returns

`true` when the date exists in the proleptic Gregorian calendar.

### is_valid_personal_product_id

```rust
pub fn is_valid_personal_product_id(id: &str) -> bool
```

Whether `id` is a usable store product id: not empty, at most
[`MAX_PERSONAL_PRODUCT_ID_BYTES`](#max_personal_product_id_bytes), and free of control characters.

#### Arguments

* `id` - The product id the guest sent.

#### Returns

`true` when the host may key state by it.

### validate_read_personal_state

```rust
pub fn validate_read_personal_state(
    result: &ReadPersonalStateResult,
    asked: &[String],
    cursor: &str,
) -> Result<(), PersonalStateReplyError>
```

Validates a `readPersonalState` reply against the request it answers.

#### Arguments

* `result` - The decoded reply (untrusted).
* `asked` - The product ids the host sent; empty for a delta read, where
  any product may appear.
* `cursor` - The cursor the host sent; a `nextCursor` equal to it is a loop.

#### Errors

Returns the first rule the reply breaks.

### validate_write_personal_state

```rust
pub fn validate_write_personal_state(
    result: &WritePersonalStateResult,
    sent: &[String],
) -> Result<(), PersonalStateReplyError>
```

Validates a `writePersonalState` reply against the changes it answers.

#### Arguments

* `result` - The decoded reply (untrusted).
* `sent` - The product ids of the changes the host sent.

#### Errors

Returns the first rule the reply breaks.

### decode_read_personal_state_bytes

```rust
pub fn decode_read_personal_state_bytes(bytes: &[u8]) -> Result<ReadPersonalStateResult>
```

Decodes an unpacked single-segment Cap'n Proto message whose root is a
`ReadPersonalStateResult`, with a traversal budget derived from the
input size. The host decodes replies through the RPC layer; this byte
entry point serves the `personal_state_reply` fuzz target and its replay.

#### Arguments

* `bytes` - The message bytes (untrusted).

#### Returns

The decoded reply.

#### Errors

Returns the Cap'n Proto error the framing or the codec reports.

### encode_read_personal_state_bytes

```rust
pub fn encode_read_personal_state_bytes(
    result: &ReadPersonalStateResult,
) -> Result<Vec<u8>>
```

Encodes `result` as an unpacked single-segment Cap'n Proto message, the
inverse of [`decode_read_personal_state_bytes`](#decode_read_personal_state_bytes).

#### Arguments

* `result` - The reply to encode.

#### Returns

The message bytes.

#### Errors

Returns the Cap'n Proto error the builder reports.

### decode_write_personal_state_bytes

```rust
pub fn decode_write_personal_state_bytes(bytes: &[u8]) -> Result<WritePersonalStateResult>
```

Decodes an unpacked single-segment Cap'n Proto message whose root is a
`WritePersonalStateResult`, as [`decode_read_personal_state_bytes`](#decode_read_personal_state_bytes) does.

#### Arguments

* `bytes` - The message bytes (untrusted).

#### Returns

The decoded reply.

#### Errors

Returns the Cap'n Proto error the framing or the codec reports.

### encode_write_personal_state_bytes

```rust
pub fn encode_write_personal_state_bytes(
    result: &WritePersonalStateResult,
) -> Result<Vec<u8>>
```

Encodes `result` as an unpacked single-segment Cap'n Proto message, the
inverse of [`decode_write_personal_state_bytes`](#decode_write_personal_state_bytes).

#### Arguments

* `result` - The reply to encode.

#### Returns

The message bytes.

#### Errors

Returns the Cap'n Proto error the builder reports.

## Constants

### MAX_PERSONAL_STATE_BATCH

```rust
pub const MAX_PERSONAL_STATE_BATCH: usize = _;
```

Most product ids in one call, changes in one write, and entries or
outcomes in one reply.

### MAX_REVIEW_TITLE_BYTES

```rust
pub const MAX_REVIEW_TITLE_BYTES: usize = _;
```

Longest review title in bytes.

### MAX_REVIEW_TEXT_BYTES

```rust
pub const MAX_REVIEW_TEXT_BYTES: usize = _;
```

Longest review text in bytes.

### MAX_PERSONAL_PRODUCT_ID_BYTES

```rust
pub const MAX_PERSONAL_PRODUCT_ID_BYTES: usize = 256;
```

Longest store product id in bytes.

### MAX_PERSONAL_OUTCOME_TEXT_BYTES

```rust
pub const MAX_PERSONAL_OUTCOME_TEXT_BYTES: usize = 1024;
```

Longest outcome `code` or `message` in bytes.

### MAX_STAR_RATING

```rust
pub const MAX_STAR_RATING: u32 = 5;
```

Highest star rating a store may report or receive.

### MAX_RATING_STEPS

```rust
pub const MAX_RATING_STEPS: u32 = 100;
```

Highest `ratingSteps` a store may report: the top of the largest scale
(`points` out of 100).

### MAX_PERSONAL_TITLE_IDENTIFIERS

```rust
pub const MAX_PERSONAL_TITLE_IDENTIFIERS: usize = _;
```

Most identifiers on one title the host asks about by identifiers.

### MAX_PERSONAL_STORE_REF_BYTES

```rust
pub const MAX_PERSONAL_STORE_REF_BYTES: usize = _;
```

Longest store reference for a title in bytes.

### MAX_PERSONAL_TIMELINE_MS

```rust
pub const MAX_PERSONAL_TIMELINE_MS: u64 = _;
```

Longest position or runtime a store may report, in milliseconds
(1,000 hours; the longest audiobooks run about 150).
