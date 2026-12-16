# bookclerk_config::telemetry_tap

The observability tap: a copy of the host's own logs and finished spans,
after redaction, for the daemon's observability destinations.

The tap knows nothing about any platform. It is a sink beside stderr, the
OS facility and the diagnostics ring:

- [`TapLayer`](#taplayer) copies each event a [`TelemetrySink`](#telemetrysink) wants into a
  [`TapLog`](#taplog), with its fields redacted the way every sink redacts them.
- [`TapSpanProcessor`](#tapspanprocessor) sits in the OpenTelemetry SDK provider that mints
  Bookclerk's trace ids ([`crate::trace_context::otel_layer`](trace_context/README.md#otel_layer)) and hands
  each finished span, its string attributes and error description
  redacted, to the sink.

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
| [`TapDouble`](#tapdouble) | struct | The meaning of one double of a dataset. |
| [`TapDataset`](#tapdataset) | struct | One plugin's `[[metrics.datasets]]` row, as the aggregation needs it. |
| [`TapDataPoint`](#tapdatapoint) | struct | One data point a plugin wrote, validated, sampled and redacted. |
| [`TapLayer`](#taplayer) | struct | The tracing layer that copies events into the installed sink. |
| [`TapSpanProcessor`](#tapspanprocessor) | struct | The span processor that hands finished spans to the installed sink. |
| [`TapAggregation`](#tapaggregation) | enum | How the values of one dataset double combine into a metric, as the plugin's `[[metrics.datasets.doubles]]` row declares. |
| [`wants_data_points`](#wants_data_points) | function | Whether an installed sink wants plugins' custom data points, so a plugin host can skip the work of sampling and redacting them. |
| [`send_data_points`](#send_data_points) | function | Hands data points one plugin wrote to the installed sink, if it wants them. |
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
    fn wants_data_points(&self) -> bool;
    fn data_points(&self, dataset: &Arc<TapDataset>, points: Vec<TapDataPoint>);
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

#### TelemetrySink::wants_data_points

```rust
fn wants_data_points(&self) -> bool
```

Whether any metrics destination wants plugins' custom data points.

#### TelemetrySink::data_points

```rust
fn data_points(&self, dataset: &Arc<TapDataset>, points: Vec<TapDataPoint>)
```

Takes data points one plugin wrote to one dataset.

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

### TapDouble

```rust
pub struct TapDouble {
    pub name: String,
    pub aggregation: TapAggregation,
    pub unit: String,
}
```

The meaning of one double of a dataset.

**Fields**

- `name`: Metric name suffix: the metric is `<dataset>.<name>`.
- `aggregation`: How the values of one interval combine.
- `unit`: UCUM unit, empty for none.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### TapDataset

```rust
pub struct TapDataset {
    pub plugin_id: String,
    pub plugin_key: String,
    pub dataset: String,
    pub blobs: Vec<String>,
    pub doubles: Vec<TapDouble>,
}
```

One plugin's `[[metrics.datasets]]` row, as the aggregation needs it.

**Fields**

- `plugin_id`: Plugin id, sent as the instrumentation scope.
- `plugin_key`: Plugin key, sent as the `bookclerk.plugin` attribute.
- `dataset`: Dataset name, the metric name prefix.
- `blobs`: Attribute names of `blob1` onwards; later blobs are `blob<N>`.
- `doubles`: Meanings of `double1` onwards; later doubles are summed `double<N>`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### TapDataPoint

```rust
pub struct TapDataPoint {
    pub time_unix_nano: u64,
    pub blobs: Vec<Option<String>>,
    pub doubles: Vec<f64>,
    pub index: Option<String>,
    pub sample_interval: u32,
}
```

One data point a plugin wrote, validated, sampled and redacted.

**Fields**

- `time_unix_nano`: When the host took the point, in nanoseconds since the Unix epoch.
- `blobs`: Blob values in position order, secrets redacted; `None` for a blob
  the plugin left null.
- `doubles`: Double values in position order, all finite.
- `index`: The point's index (its sampling key), secrets redacted; `None` when
  it has none. Only a local store keeps it; metrics never carry it.
- `sample_interval`: How many written points this one stands for (1 when unsampled; a
  power of two otherwise).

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

## Enums

### TapAggregation

```rust
pub enum TapAggregation {
    Sum,
    Histogram,
    LastValue,
    Max,
}
```

How the values of one dataset double combine into a metric, as the
plugin's `[[metrics.datasets.doubles]]` row declares.

**Variants**

- `Sum`: A running sum (an OTLP sum, not monotonic).
- `Histogram`: A distribution (an OTLP histogram).
- `LastValue`: The latest value (an OTLP gauge).
- `Max`: The largest value of the interval (an OTLP gauge).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

## Functions

### wants_data_points

```rust
pub fn wants_data_points() -> bool
```

Whether an installed sink wants plugins' custom data points, so a
plugin host can skip the work of sampling and redacting them.

### send_data_points

```rust
pub fn send_data_points(dataset: &Arc<TapDataset>, points: Vec<TapDataPoint>)
```

Hands data points one plugin wrote to the installed sink, if it wants
them.

#### Arguments

* `dataset` - The dataset the points belong to.
* `points` - The points, validated, sampled and redacted.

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
