# bookclerk_observability::tail

Tail items for tail consumers: each finished unit of work with the logs
recorded while it ran.

While a tail consumer exists, [`TailCollector`](#tailcollector) holds each trace's
tapped logs (by span) and the parents of the trace's ended spans. When a
span that ends a unit of work finishes (`InvocationKind::of_span`), it
takes the logs of its own span and of its ended descendants that no
nested unit of work took first, and [`tail_item`](#tail_item) turns them into one
JSON [`TailItem`](../bookclerk_plugin_abi/tail.md#tailitem) per consumer, at that consumer's redaction level.
Nothing is sampled. Memory is bounded: [`TAIL_BUFFER_BYTES`](#tail_buffer_bytes) in all, the
least recently touched trace dropped first, and traces idle for
[`TAIL_TRACE_IDLE`](#tail_trace_idle) dropped. A dropped trace is remembered for a while,
so the items of its later units of work say they are `truncated`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Finished`](#finished) | struct | The logs a finished unit of work takes. |
| [`TailCollector`](#tailcollector) | struct | Groups tapped logs by the unit of work they ran in. |
| [`tail_item`](#tail_item) | function | The tail item of a finished unit of work, encoded as JSON and cut to `max_bytes`. |
| [`TAIL_BUFFER_BYTES`](#tail_buffer_bytes) | constant | Bytes of logs the collector holds across all traces: 8 MiB. |
| [`TAIL_TRACE_IDLE`](#tail_trace_idle) | constant | A trace with no new log or span for this long is dropped. |

## Structs

### Finished

```rust
pub struct Finished {
    pub logs: Vec<TapLog>,
    pub truncated: bool,
}
```

The logs a finished unit of work takes.

**Fields**

- `logs`: Its logs, oldest first.
- `truncated`: Whether some of its trace's logs were dropped for the caps.

Implements: `Debug`, `Default`

### TailCollector

```rust
pub struct TailCollector {
    /* private fields */
}
```

Groups tapped logs by the unit of work they ran in.

#### TailCollector::log

```rust
pub fn log(&self, log: &TapLog)
```

Holds `log` until the unit of work it ran in ends. A log outside a
trace belongs to no unit of work and is not held.

#### TailCollector::span

```rust
pub fn span(&self, data: &SpanData) -> Option<Finished>
```

Notes that a span ended.

##### Arguments

* `data` - The finished span.

##### Returns

The logs it takes when it ends a unit of work, else `None`.

#### TailCollector::held_bytes

```rust
pub fn held_bytes(&self) -> usize
```

Bytes held now.

#### TailCollector::clear

```rust
pub fn clear(&self)
```

Drops everything held, as when the last tail consumer goes away.

Implements: `Debug`, `Default`

## Functions

### tail_item

```rust
pub fn tail_item(
    data: &SpanData,
    finished: &Finished,
    redaction: Redaction,
    max_bytes: usize,
) -> Option<Vec<u8>>
```

The tail item of a finished unit of work, encoded as JSON and cut to
`max_bytes`.

#### Arguments

* `data` - The span that ended the unit of work.
* `finished` - The logs it took.
* `redaction` - The consumer's redaction level.
* `max_bytes` - The consumer's `max_record_bytes`.

#### Returns

The JSON item, its later logs dropped (and `truncated` set) when it is
too large; `None` when `data` does not end a unit of work or the item
does not fit even without logs.

## Constants

### TAIL_BUFFER_BYTES

```rust
pub const TAIL_BUFFER_BYTES: usize = _;
```

Bytes of logs the collector holds across all traces: 8 MiB.

### TAIL_TRACE_IDLE

```rust
pub const TAIL_TRACE_IDLE: Duration = _;
```

A trace with no new log or span for this long is dropped.
