# bookclerk_plugin_abi::observability

Checks on what an `observabilityDestination` handler answers.

A plugin's reply is untrusted: [`outcome_after_reply`](#outcome_after_reply) turns it, or the
plugin's error, into the [`BatchDecision`](#batchdecision) the host acts on, with every
message cut to [`MAX_OBSERVABILITY_MESSAGE_BYTES`](README.md#max_observability_message_bytes) and every wait cut to
[`MAX_OBSERVABILITY_RETRY_AFTER_MS`](README.md#max_observability_retry_after_ms). The host never retries a partial
success, as the OTLP specification asks.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CheckedQueryRows`](#checkedqueryrows) | struct | A query answer after the host's checks: every row has one scalar cell per column. |
| [`BatchDecision`](#batchdecision) | enum | What the host does with a batch after one handler call. |
| [`QueryCell`](#querycell) | enum | One scalar cell of a checked query answer. |
| [`QueryReplyError`](#queryreplyerror) | enum | Why a store's query answer was refused. |
| [`CheckedHotRows`](#checkedhotrows) | enum | A `hotRows` answer after the host's checks. |
| [`HotRowsError`](#hotrowserror) | enum | Why a `hotRows` answer was refused. |
| [`outcome_after_reply`](#outcome_after_reply) | function | Decides what to do with a batch from one handler's reply. |
| [`decode_observability_reply_bytes`](#decode_observability_reply_bytes) | function | Decodes an `ObservabilityReply` from an unpacked Cap'n Proto message, the form a destination's answer crosses the plugin boundary in. |
| [`encode_observability_reply_bytes`](#encode_observability_reply_bytes) | function | Encodes an `ObservabilityReply`, the inverse of `decode_observability_reply_bytes`. |
| [`checked_query_rows`](#checked_query_rows) | function | Checks what a store answered to a query before the host shows it. |
| [`checked_hot_rows`](#checked_hot_rows) | function | Checks what a store answered to `hotRows`, both as its host reads the plugin's reply and as the asking node reads it off the link. |
| [`parse_hot_rows_json`](#parse_hot_rows_json) | function | Reads a `hotRows` answer as one node sends it to another (its JSON form) and checks it: the `observability_hot_rows` fuzz target. |
| [`decode_observability_query_reply_bytes`](#decode_observability_query_reply_bytes) | function | Decodes an `ObservabilityQueryReply` message, as the host reads what a store answered: the decoding half of the `observability_query_reply` fuzz target. |
| [`encode_observability_query_reply_bytes`](#encode_observability_query_reply_bytes) | function | Encodes an `ObservabilityQueryReply`, the inverse of `decode_observability_query_reply_bytes`. |
| [`MAX_OBSERVABILITY_QUERY_COLUMN_BYTES`](#max_observability_query_column_bytes) | constant | Longest column name a query answer may carry, in UTF-8 bytes. |
| [`OBSERVABILITY_STORE_TABLES`](#observability_store_tables) | constant | The tables a local store keeps, as `hotRows` names them. |
| [`DATA_POINT_EVENT`](#data_point_event) | constant | The event name of every log record in a `dataPoints` batch: one record is one custom data point, its time the point's, its attributes `bookclerk.plugin`, `bookclerk.dataset`, `index1`, `blob1` onwards, `double1` onwards and `_sample_interval`. |
| [`EXTRA_ROWS_REFUSED`](#extra_rows_refused) | constant | How a store's `invalid_params` message starts when it cannot read the `extraRows` another replica handed over. The host then asks again without them and names the replicas that sent them partial. |
| [`HOT_ROWS_AFTER_PREFIX`](#hot_rows_after_prefix) | constant | The skip-key prefix that names files a replica writes after it answered `hotRows`: `after:<writer as 16 hex digits>-<sequence>` asks the reader to skip that writer's files with this sequence or a later one, which hold rows the answer already carries. Among the keys of a `pagedOutFiles` answer it names those files as the ones the replica wrote its rows to. |
| [`MAX_OBSERVABILITY_HOT_SKIP_KEY_BYTES`](#max_observability_hot_skip_key_bytes) | constant | Longest key one `hotRows` answer may name, in bytes. |

## Structs

### CheckedQueryRows

```rust
pub struct CheckedQueryRows {
    pub columns: Vec<String>,
    pub rows: Vec<Vec<QueryCell>>,
    pub truncated: bool,
    pub omitted_keys: Vec<String>,
}
```

A query answer after the host's checks: every row has one scalar cell
per column.

**Fields**

- `columns`: Column names in result order, each 1 to
  [`MAX_OBSERVABILITY_QUERY_COLUMN_BYTES`](#max_observability_query_column_bytes) bytes without control
  characters.
- `rows`: The rows, at most the requested `max_rows`.
- `truncated`: Whether the store left rows out, or the host cut the answer to
  `max_rows`.
- `omitted_keys`: The entries of the query's `pagedOutKeys` whose files the store left
  out, spelled like a skip key. The plugin says so: an entry the
  query did not send means nothing.

Implements: `Clone`, `Debug`, `PartialEq`

## Enums

### BatchDecision

```rust
pub enum BatchDecision {
    Delivered,
    Partial { rejected: u64, message: String },
    Retry { after: Option<Duration>, message: String },
    Failed { message: String },
}
```

What the host does with a batch after one handler call.

**Variants**

- `Delivered`: Every record was taken; the batch is done.
- `Partial`: The batch was taken but some records were refused for good; the
  batch is done.
  - `rejected`: Records the platform refused, at most the batch's record count.
  - `message`: The platform's reason, cut to the message cap.
- `Retry`: Send the batch again later.
  - `after`: The wait the platform asked for, cut to the retry cap; `None`
    when it did not say and the host backs off on its own.
  - `message`: Why, cut to the message cap.
- `Failed`: The batch was refused for good; the batch is dropped.
  - `message`: Why, cut to the message cap.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### QueryCell

```rust
pub enum QueryCell {
    Null,
    Bool(bool),
    Number(Number),
    Text(String),
}
```

One scalar cell of a checked query answer.

**Variants**

- `Null`: SQL `NULL`.
- `Bool`: A boolean.
- `Number`: A finite number.
- `Text`: Text, with control characters other than tab and newline replaced.

Implements: `Clone`, `Debug`, `PartialEq`

### QueryReplyError

```rust
pub enum QueryReplyError {
    Columns(usize),
    ColumnName(usize),
    TooLarge(usize),
    Shape,
    Width(usize),
    OmittedKeys,
}
```

Why a store's query answer was refused.

**Variants**

- `Columns`: More columns than the ABI allows, or none.
- `ColumnName`: A column name is empty, too long or holds a control character.
- `TooLarge`: The rows body is larger than the ABI allows.
- `Shape`: The rows body is not a JSON array of arrays of scalars.
- `Width`: A row has a different number of cells than there are columns.
- `OmittedKeys`: More omitted keys than a query may carry, or one no query carries.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

### CheckedHotRows

```rust
pub enum CheckedHotRows {
    Rows { tables: Vec<ObservabilityHotTable>, skip_keys: Vec<String> },
    PagedOut { keys: Vec<String> },
}
```

A `hotRows` answer after the host's checks.

**Variants**

- `Rows`: The store's rows in memory, at most one entry per kept table.
  - `tables`: One Parquet file per table, each beginning and ending with the
    Parquet magic `PAR1`.
  - `skip_keys`: File keys the asking store skips: visible ASCII (no space,
    quote or backslash), 1 to [`MAX_OBSERVABILITY_HOT_SKIP_KEY_BYTES`](#max_observability_hot_skip_key_bytes)
    bytes each.
- `PagedOut`: The store wrote its rows to its files instead.
  - `keys`: The files it wrote them to, spelled like `skip_keys`; empty when
    the store did not name them.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### HotRowsError

```rust
pub enum HotRowsError {
    Store(String),
    Table(String),
    NotParquet(String),
    TooLarge(usize),
    SkipKeys(usize),
    SkipKey(usize),
}
```

Why a `hotRows` answer was refused.

**Variants**

- `Store`: The store answered with an error.
- `Table`: A table the store does not keep, or one named twice.
- `NotParquet`: A table's bytes are not a Parquet file.
- `TooLarge`: More bytes, Parquet and keys together, than were asked for.
- `SkipKeys`: Too many keys, to skip or of files written.
- `SkipKey`: A key, to skip or of a file written, that is empty, too long, not visible ASCII (a space
  counts as not), or holds a quote or backslash.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Functions

### outcome_after_reply

```rust
pub fn outcome_after_reply(
    reply: &Result<ObservabilityOutcome, PluginError>,
    record_count: u32,
) -> BatchDecision
```

Decides what to do with a batch from one handler's reply.

#### Arguments

* `reply` - What the handler answered, or the plugin's (or the call's)
  error.
* `record_count` - Records in the batch, the most a partial success may
  refuse.

#### Returns

The decision, with messages and waits within the ABI's caps. A plugin
error is a retry when its code is `unavailable`, `rate_limited`
(honouring `details.retryAfterMs`), `deadline_exceeded` or `cancelled`,
and a failure otherwise.

### decode_observability_reply_bytes

```rust
pub fn decode_observability_reply_bytes(
    bytes: &[u8],
) -> Result<Result<ObservabilityOutcome, PluginError>>
```

Decodes an `ObservabilityReply` from an unpacked Cap'n Proto message,
the form a destination's answer crosses the plugin boundary in.

#### Arguments

* `bytes` - The message bytes.

#### Returns

The handler's outcome, or its typed error.

#### Errors

Returns the Cap'n Proto error the reader reports.

### encode_observability_reply_bytes

```rust
pub fn encode_observability_reply_bytes(
    reply: &Result<ObservabilityOutcome, PluginError>,
) -> Result<Vec<u8>>
```

Encodes an `ObservabilityReply`, the inverse of
[`decode_observability_reply_bytes`](#decode_observability_reply_bytes).

#### Arguments

* `reply` - The outcome or error to encode.

#### Returns

The unpacked message bytes.

#### Errors

Returns the Cap'n Proto error the builder reports.

### checked_query_rows

```rust
pub fn checked_query_rows(
    rows: &ObservabilityRows,
    max_rows: u32,
) -> Result<CheckedQueryRows, QueryReplyError>
```

Checks what a store answered to a query before the host shows it.

#### Arguments

* `rows` - The plugin's answer.
* `max_rows` - The `maxRows` the host asked for; rows past it are
  dropped and the answer marked truncated.

#### Returns

The columns and rows as scalars, with text cleaned of control
characters so a stored log line cannot forge terminal output.

#### Errors

Returns [`QueryReplyError`](#queryreplyerror) when the answer breaks the ABI's shape or
size limits.

### checked_hot_rows

```rust
pub fn checked_hot_rows(
    reply: ObservabilityHotReply,
    max_bytes: u32,
) -> Result<CheckedHotRows, HotRowsError>
```

Checks what a store answered to `hotRows`, both as its host reads the
plugin's reply and as the asking node reads it off the link.

#### Arguments

* `reply` - The answer.
* `max_bytes` - The `maxBytes` that was asked for; capped at
  [`MAX_OBSERVABILITY_HOT_ROWS_BYTES`](README.md#max_observability_hot_rows_bytes).

#### Errors

Returns [`HotRowsError`](#hotrowserror) when the answer is an error or breaks the
ABI's shape or size limits.

### parse_hot_rows_json

```rust
pub fn parse_hot_rows_json(
    bytes: &[u8],
    max_bytes: u32,
) -> Result<CheckedHotRows, HotRowsError>
```

Reads a `hotRows` answer as one node sends it to another (its JSON
form) and checks it: the `observability_hot_rows` fuzz target.

#### Errors

Returns [`HotRowsError::Store`](#hotrowserror) for bytes that are not an answer, and
what [`checked_hot_rows`](#checked_hot_rows) refuses.

### decode_observability_query_reply_bytes

```rust
pub fn decode_observability_query_reply_bytes(
    bytes: &[u8],
) -> Result<Result<ObservabilityRows, PluginError>>
```

Decodes an `ObservabilityQueryReply` message, as the host reads what a
store answered: the decoding half of the `observability_query_reply`
fuzz target.

#### Arguments

* `bytes` - The message bytes.

#### Returns

The store's rows, or its typed error.

#### Errors

Returns the Cap'n Proto error the reader reports.

### encode_observability_query_reply_bytes

```rust
pub fn encode_observability_query_reply_bytes(
    reply: &Result<ObservabilityRows, PluginError>,
) -> Result<Vec<u8>>
```

Encodes an `ObservabilityQueryReply`, the inverse of
[`decode_observability_query_reply_bytes`](#decode_observability_query_reply_bytes).

#### Arguments

* `reply` - The rows or error to encode.

#### Returns

The unpacked message bytes.

#### Errors

Returns the Cap'n Proto error the builder reports.

## Constants

### MAX_OBSERVABILITY_QUERY_COLUMN_BYTES

```rust
pub const MAX_OBSERVABILITY_QUERY_COLUMN_BYTES: usize = 256;
```

Longest column name a query answer may carry, in UTF-8 bytes.

### OBSERVABILITY_STORE_TABLES

```rust
pub const OBSERVABILITY_STORE_TABLES: [&str; 4] = _;
```

The tables a local store keeps, as `hotRows` names them.

### DATA_POINT_EVENT

```rust
pub const DATA_POINT_EVENT: &str = crate::plugin_capnp::OBSERVABILITY_DATA_POINT_EVENT;
```

The event name of every log record in a `dataPoints` batch: one record
is one custom data point, its time the point's, its attributes
`bookclerk.plugin`, `bookclerk.dataset`, `index1`, `blob1` onwards,
`double1` onwards and `_sample_interval`.

### EXTRA_ROWS_REFUSED

```rust
pub const EXTRA_ROWS_REFUSED: &str = crate::plugin_capnp::OBSERVABILITY_EXTRA_ROWS_REFUSED;
```

How a store's `invalid_params` message starts when it cannot read the
`extraRows` another replica handed over. The host then asks again
without them and names the replicas that sent them partial.

### HOT_ROWS_AFTER_PREFIX

```rust
pub const HOT_ROWS_AFTER_PREFIX: &str = crate::plugin_capnp::OBSERVABILITY_HOT_ROWS_AFTER;
```

The skip-key prefix that names files a replica writes after it
answered `hotRows`: `after:<writer as 16 hex digits>-<sequence>` asks
the reader to skip that writer's files with this sequence or
a later one, which hold rows the answer already carries. Among the keys
of a `pagedOutFiles` answer it names those files as the ones the
replica wrote its rows to.

### MAX_OBSERVABILITY_HOT_SKIP_KEY_BYTES

```rust
pub const MAX_OBSERVABILITY_HOT_SKIP_KEY_BYTES: usize = 1024;
```

Longest key one `hotRows` answer may name, in bytes.
