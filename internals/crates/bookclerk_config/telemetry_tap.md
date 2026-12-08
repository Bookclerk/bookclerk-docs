# bookclerk_config::telemetry_tap

The observability tap: a copy of the host's own logs and finished spans,
after redaction, for the daemon's observability destinations.

The tap knows nothing about any platform. It is a sink beside stderr, the
OS facility and the diagnostics ring:

- [`TapLayer`](#taplayer) copies each event a [`TelemetrySink`](#telemetrysink) wants into a
  [`TapLog`](#taplog), with its fields redacted the way every sink redacts them.
- [`TapSpanProcessor`](#tapspanprocessor) sits in the OpenTelemetry SDK provider that mints
  Bookclerk's trace ids ([`crate::trace_context::otel_layer`](trace_context/README.md#otel_layer)) and hands
  each finished span, its string attributes redacted, to the sink.

Nothing is copied until the daemon installs a sink with [`install_sink`](#install_sink),
and then only what [`TelemetrySink::wants_log`](#telemetrysinkwants_log) and
[`TelemetrySink::wants_spans`](#telemetrysinkwants_spans) ask for, so the tap costs one atomic load
per event and per span while no destination is configured.

Sending must never feed itself: work done while a batch is sent runs in
[`send_span`](#send_span), a root span whose trace is not sampled, so the SDK records
none of its spans and the tap copies none of its events.

| Item | Kind | Summary |
| --- | --- | --- |
| [`TelemetrySink`](#telemetrysink) | trait | Where the tap sends what it copies: the daemon's observability pipeline. |
| [`TapLog`](#taplog) | struct | One log the tap copied, redacted. |
| [`TapLayer`](#taplayer) | struct | The tracing layer that copies events into the installed sink. |
| [`TapSpanProcessor`](#tapspanprocessor) | struct | The span processor that hands finished spans to the installed sink. |
| [`install_sink`](#install_sink) | function | Installs (or, with `None`, removes) the sink the tap copies into. |
| [`send_span`](#send_span) | function | A root span for sending telemetry: its trace is not sampled, so the OpenTelemetry SDK records none of the spans under it (a destination plugin's `plugin.call` included) and `TapLayer` copies none of the events inside it. |
| [`SEND_SPAN_NAME`](#send_span_name) | constant | Name of the root span sending runs in (`send_span`); events inside it are never tapped. |

## Traits

### TelemetrySink

```rust
pub trait TelemetrySink: Send + Sync + 'static {
    fn wants_log(&self, level: &Level, target: &str) -> bool;
    fn log(&self, record: TapLog);
    fn wants_spans(&self) -> bool;
    fn span(&self, span: SpanData);
}
```

Where the tap sends what it copies: the daemon's observability pipeline.

Calls arrive on whatever thread logged or ended a span, so every method
must be quick and must not log.

#### TelemetrySink::wants_log

```rust
fn wants_log(&self, level: &Level, target: &str) -> bool
```

Whether any logs destination wants an event at `level` from
`target`; answered before the event's fields are read.

#### TelemetrySink::log

```rust
fn log(&self, record: TapLog)
```

Takes one copied log.

#### TelemetrySink::wants_spans

```rust
fn wants_spans(&self) -> bool
```

Whether any traces destination wants finished spans.

#### TelemetrySink::span

```rust
fn span(&self, span: SpanData)
```

Takes one finished span, its string attributes redacted.

## Structs

### TapLog

```rust
pub struct TapLog {
    pub time_unix_nano: u64,
    pub level: Level,
    pub target: String,
    pub message: String,
    pub fields: Vec<(String, String)>,
    pub trace_id: Option<[u8; 16]>,
    pub span_id: Option<[u8; 8]>,
    pub plugin: Option<String>,
}
```

One log the tap copied, redacted.

**Fields**

- `time_unix_nano`: When the event happened, in nanoseconds since the Unix epoch.
- `level`: The event's level.
- `target`: The event's tracing target (`bookclerk_library::jobs`), sent as the
  instrumentation scope.
- `message`: The redacted `message` field, empty when the event has none.
- `fields`: The event's other fields, redacted, in recording order.
- `trace_id`: The trace the event belongs to, when it is inside a traced span.
- `span_id`: The span the event belongs to, when it is inside a traced span.
- `plugin`: The plugin key when the event is a plugin's output (its `plugin`
  field, or the nearest span's).

Implements: `Clone`, `Debug`, `PartialEq`

### TapLayer

```rust
pub struct TapLayer;
```

The tracing layer that copies events into the installed sink.

Add it after [`crate::trace_context::trace_id_layer`](trace_context/README.md#trace_id_layer), so the ids are on
each span, and after the diagnostics layer, whose span fields it reads
for a plugin key.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Layer<S>`

### TapSpanProcessor

```rust
pub struct TapSpanProcessor;
```

The span processor that hands finished spans to the installed sink.

It sits in the provider [`crate::trace_context::otel_layer`](trace_context/README.md#otel_layer) builds, in
place of a network exporter. String attribute values are redacted with
[`redact_field_value`](README.md#redact_field_value) under their key before the span leaves the
processor.

Implements: `Debug`, `Default`, `SpanProcessor`

## Functions

### install_sink

```rust
pub fn install_sink(sink: Option<Arc<dyn TelemetrySink>>)
```

Installs (or, with `None`, removes) the sink the tap copies into.

#### Arguments

* `sink` - The daemon's pipeline, or `None` to stop copying.

### send_span

```rust
pub fn send_span() -> Span
```

A root span for sending telemetry: its trace is not sampled, so the
OpenTelemetry SDK records none of the spans under it (a destination
plugin's `plugin.call` included) and [`TapLayer`](#taplayer) copies none of the
events inside it.

#### Returns

The span, not yet entered. Run the send with `.instrument(span)`.

## Constants

### SEND_SPAN_NAME

```rust
pub const SEND_SPAN_NAME: &str = "observability.send";
```

Name of the root span sending runs in ([`send_span`](#send_span)); events inside it
are never tapped.
