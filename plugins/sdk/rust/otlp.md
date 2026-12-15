# bookclerk_plugin_sdk::otlp

Turns an OTLP/HTTP receiver's answer into an [`ObservabilityOutcome`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#observabilityoutcome).

An observability destination receives batches whose body is already one
OTLP export request, so most destinations only send it and map the answer.
[`otlp_outcome`](#otlp_outcome) follows the OTLP/HTTP specification for that answer:
`2xx` with an optional partial success, `408`, `429`, `502`, `503` and
`504` worth retrying (honouring `Retry-After`), and anything else refused
for good. It is sans-IO and matches the TypeScript (`otlpOutcome`) and
Python (`otlp_outcome`) helpers.

| Item | Kind | Summary |
| --- | --- | --- |
| [`OtlpPartialSuccess`](#otlppartialsuccess) | struct | What an OTLP export response's `partial_success` says. |
| [`otlp_outcome`](#otlp_outcome) | function | Turns one OTLP/HTTP answer into an outcome. |
| [`outcome_from_network_error`](#outcome_from_network_error) | function | Turns a failed send (no answer at all) into an outcome worth retrying. |
| [`parse_retry_after`](#parse_retry_after) | function | Parses a `Retry-After` header: delay seconds or an HTTP date. |
| [`parse_partial_success`](#parse_partial_success) | function | Reads the `partial_success` of an OTLP export response, in either encoding. |
| [`RETRYABLE_STATUSES`](#retryable_statuses) | constant | HTTP statuses the OTLP/HTTP specification says to retry. |
| [`MAX_REJECTED_RECORDS`](#max_rejected_records) | constant | The largest rejected-record count read from an answer (2^53 - 1). |

## Structs

### OtlpPartialSuccess

```rust
pub struct OtlpPartialSuccess {
    pub rejected: u64,
    pub message: String,
}
```

What an OTLP export response's `partial_success` says.

**Fields**

- `rejected`: Records (log records, spans or data points) the receiver refused.
- `message`: The receiver's reason or warning; empty when it gave none.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Functions

### otlp_outcome

```rust
pub fn otlp_outcome(
    status: u16,
    retry_after: Option<&str>,
    content_type: Option<&str>,
    body: &[u8],
    now: DateTime<Utc>,
) -> ObservabilityOutcome
```

Turns one OTLP/HTTP answer into an outcome.

#### Arguments

* `status` - The HTTP status code.
* `retry_after` - The `Retry-After` header, if any.
* `content_type` - The `Content-Type` header, if any.
* `body` - The response body.
* `now` - The current time, for an HTTP-date `Retry-After`.

#### Returns

`Ok`, `Partial` (some records refused, never retried), `Retry` (with the
receiver's wait, capped at [`MAX_OBSERVABILITY_RETRY_AFTER_MS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_observability_retry_after_ms)) or
`Failed` with the receiver's message.

### outcome_from_network_error

```rust
pub fn outcome_from_network_error(error: &dyn Display) -> ObservabilityOutcome
```

Turns a failed send (no answer at all) into an outcome worth retrying.

#### Arguments

* `error` - What the HTTP client reported.

#### Returns

A `Retry` outcome with no wait, so the host backs off on its own.

### parse_retry_after

```rust
pub fn parse_retry_after(value: Option<&str>, now: DateTime<Utc>) -> Option<u32>
```

Parses a `Retry-After` header: delay seconds or an HTTP date.

#### Arguments

* `value` - The header, if any.
* `now` - The current time.

#### Returns

The wait in milliseconds, capped at [`MAX_OBSERVABILITY_RETRY_AFTER_MS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_observability_retry_after_ms),
or `None` when the header is absent or unreadable.

### parse_partial_success

```rust
pub fn parse_partial_success(
    content_type: Option<&str>,
    body: &[u8],
) -> Option<OtlpPartialSuccess>
```

Reads the `partial_success` of an OTLP export response, in either
encoding.

The three signals share its layout: field 1 holds the rejected count,
field 2 the message.

#### Arguments

* `content_type` - The `Content-Type` header, if any.
* `body` - The response body.

#### Returns

The partial success, or `None` when the body has none or cannot be read
(an unreadable `2xx` body still means the batch was taken).

## Constants

### RETRYABLE_STATUSES

```rust
pub const RETRYABLE_STATUSES: [u16; 5] = _;
```

HTTP statuses the OTLP/HTTP specification says to retry.

### MAX_REJECTED_RECORDS

```rust
pub const MAX_REJECTED_RECORDS: u64 = _;
```

The largest rejected-record count read from an answer (2^53 - 1).

A larger count is read as this one, so the TypeScript SDK, whose
numbers are exact only up to here, reads every answer as the Rust and
Python SDKs do.
