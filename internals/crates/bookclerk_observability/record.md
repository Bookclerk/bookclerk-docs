# bookclerk_observability::record

OTLP records built from what the tap copies: log records from tracing
events, spans from the OpenTelemetry SDK, and invocation logs from the
spans that end a unit of work.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ScopedLog`](#scopedlog) | struct | One log record with the instrumentation scope it is filed under. |
| [`severity`](#severity) | function | OTel severity number of a `tracing` level. |
| [`log_record`](#log_record) | function | The OTLP log record for one tapped event, at `redaction`. |
| [`data_point_record`](#data_point_record) | function | One custom data point as a log record for a local store: an event named `bookclerk_plugin_abi::observability::DATA_POINT_EVENT` filed under the plugin's id, with the dataset, `index1`, `blob1` onwards (as the plugin wrote them, a null blob left out), `double1` onwards and `_sample_interval` as attributes. |
| [`span`](#span) | function | The OTLP span for one finished span, at `redaction`. |
| [`invocation_log`](#invocation_log) | function | The invocation log for a span that ends a unit of work, or `None` for any other span. |
| [`nanos`](#nanos) | function | Nanoseconds since the Unix epoch (0 before it). |
| [`string_kv`](#string_kv) | function | A string attribute. |
| [`PLUGIN_ATTRIBUTE`](#plugin_attribute) | constant | Attribute naming the plugin a record came from (the plugin key). |
| [`DATASET_ATTRIBUTE`](#dataset_attribute) | constant | Attribute naming the dataset a data point belongs to. |
| [`SAMPLE_INTERVAL_ATTRIBUTE`](#sample_interval_attribute) | constant | Attribute carrying how many written points a kept one stands for. |
| [`INVOCATION_SCOPE`](#invocation_scope) | constant | Scope of invocation logs. |
| [`SPAN_SCOPE`](#span_scope) | constant | Scope of spans (every span comes through one tracing bridge). |

## Re-exports

- [`bookclerk_config::invocation::attribute`](../bookclerk_config/invocation.md#attribute)
- [`bookclerk_config::invocation::status_code`](../bookclerk_config/invocation.md#status_code)
- [`bookclerk_config::invocation::InvocationKind`](../bookclerk_config/invocation.md#invocationkind)
- [`bookclerk_config::invocation::Outcome`](../bookclerk_config/invocation.md#outcome)

## Structs

### ScopedLog

```rust
pub struct ScopedLog {
    pub scope: String,
    pub record: LogRecord,
}
```

One log record with the instrumentation scope it is filed under.

**Fields**

- `scope`: Instrumentation scope: the tracing target.
- `record`: The OTLP record.

Implements: `Clone`, `Debug`, `PartialEq`

## Functions

### severity

```rust
pub fn severity(level: Level) -> SeverityNumber
```

OTel severity number of a `tracing` level.

### log_record

```rust
pub fn log_record(log: &TapLog, redaction: Redaction) -> ScopedLog
```

The OTLP log record for one tapped event, at `redaction`.

The tap already removed secrets; [`Redaction::Reports`](settings.md#redaction) also hides
titles, paths and account ids as diagnostics reports do.

### data_point_record

```rust
pub fn data_point_record(
    dataset: &TapDataset,
    point: &TapDataPoint,
    redaction: Redaction,
) -> ScopedLog
```

One custom data point as a log record for a local store: an event named
[`bookclerk_plugin_abi::observability::DATA_POINT_EVENT`](../bookclerk_plugin_abi/observability.md#data_point_event) filed under the
plugin's id, with the dataset, `index1`, `blob1` onwards (as the plugin
wrote them, a null blob left out), `double1` onwards and
`_sample_interval` as attributes.

#### Arguments

* `dataset` - The dataset the point belongs to.
* `point` - The point, its text already at the secrets level.
* `redaction` - The store's redaction level.

### span

```rust
pub fn span(data: SpanData, redaction: Redaction) -> Span
```

The OTLP span for one finished span, at `redaction`.

### invocation_log

```rust
pub fn invocation_log(data: &SpanData, redaction: Redaction) -> Option<ScopedLog>
```

The invocation log for a span that ends a unit of work, or `None` for
any other span.

Its body names the work (`GET /api/library/works`, `job library.scan`,
`plugin.call storefront`), and its attributes carry the kind, outcome,
duration and, for web requests, the status.

### nanos

```rust
pub fn nanos(time: SystemTime) -> u64
```

Nanoseconds since the Unix epoch (0 before it).

### string_kv

```rust
pub fn string_kv(key: &str, value: &str) -> KeyValue
```

A string attribute.

## Constants

### PLUGIN_ATTRIBUTE

```rust
pub const PLUGIN_ATTRIBUTE: &str = "bookclerk.plugin";
```

Attribute naming the plugin a record came from (the plugin key).

### DATASET_ATTRIBUTE

```rust
pub const DATASET_ATTRIBUTE: &str = "bookclerk.dataset";
```

Attribute naming the dataset a data point belongs to.

### SAMPLE_INTERVAL_ATTRIBUTE

```rust
pub const SAMPLE_INTERVAL_ATTRIBUTE: &str = "_sample_interval";
```

Attribute carrying how many written points a kept one stands for.

### INVOCATION_SCOPE

```rust
pub const INVOCATION_SCOPE: &str = "bookclerk::invocation";
```

Scope of invocation logs.

### SPAN_SCOPE

```rust
pub const SPAN_SCOPE: &str = "bookclerk";
```

Scope of spans (every span comes through one tracing bridge).
