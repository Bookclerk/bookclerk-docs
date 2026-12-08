# bookclerk_plugin_abi::observability

Checks on what an `observabilityDestination` handler answers.

A plugin's reply is untrusted: [`outcome_after_reply`](#outcome_after_reply) turns it, or the
plugin's error, into the [`BatchDecision`](#batchdecision) the host acts on, with every
message cut to [`MAX_OBSERVABILITY_MESSAGE_BYTES`](README.md#max_observability_message_bytes) and every wait cut to
[`MAX_OBSERVABILITY_RETRY_AFTER_MS`](README.md#max_observability_retry_after_ms). The host never retries a partial
success, as the OTLP specification asks.

| Item | Kind | Summary |
| --- | --- | --- |
| [`BatchDecision`](#batchdecision) | enum | What the host does with a batch after one handler call. |
| [`outcome_after_reply`](#outcome_after_reply) | function | Decides what to do with a batch from one handler's reply. |
| [`decode_observability_reply_bytes`](#decode_observability_reply_bytes) | function | Decodes an `ObservabilityReply` from an unpacked Cap'n Proto message, the form a destination's answer crosses the plugin boundary in. |
| [`encode_observability_reply_bytes`](#encode_observability_reply_bytes) | function | Encodes an `ObservabilityReply`, the inverse of `decode_observability_reply_bytes`. |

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
