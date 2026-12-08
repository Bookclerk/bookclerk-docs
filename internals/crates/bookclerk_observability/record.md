# bookclerk_observability::record

OTLP records built from what the tap copies: log records from tracing
events, spans from the OpenTelemetry SDK, and invocation logs from the
spans that end a unit of work.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ScopedLog`](#scopedlog) | struct | One log record with the instrumentation scope it is filed under. |
| [`InvocationKind`](#invocationkind) | enum | What kind of unit of work an invocation is, as Cloudflare's invocation logs and the built-in metrics name it. |
| [`Outcome`](#outcome) | enum | How a unit of work ended, in Cloudflare's outcome names. |
| [`severity`](#severity) | function | OTel severity number of a `tracing` level. |
| [`log_record`](#log_record) | function | The OTLP log record for one tapped event, at `redaction`. |
| [`span`](#span) | function | The OTLP span for one finished span, at `redaction`. |
| [`invocation_log`](#invocation_log) | function | The invocation log for a span that ends a unit of work, or `None` for any other span. |
| [`attribute`](#attribute) | function | A span's attribute as text, when it has one. |
| [`status_code`](#status_code) | function | The HTTP status a web request span recorded, if any. |
| [`nanos`](#nanos) | function | Nanoseconds since the Unix epoch (0 before it). |
| [`string_kv`](#string_kv) | function | A string attribute. |
| [`PLUGIN_ATTRIBUTE`](#plugin_attribute) | constant | Attribute naming the plugin a record came from (the plugin key). |
| [`INVOCATION_SCOPE`](#invocation_scope) | constant | Scope of invocation logs. |
| [`SPAN_SCOPE`](#span_scope) | constant | Scope of spans (every span comes through one tracing bridge). |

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

## Enums

### InvocationKind

```rust
pub enum InvocationKind {
    Request,
    Job,
    Event,
    Scheduled,
    PluginCall,
}
```

What kind of unit of work an invocation is, as Cloudflare's invocation
logs and the built-in metrics name it.

**Variants**

- `Request`: A web request (`http.request`).
- `Job`: A job run (`job`).
- `Event`: An event delivery (`event.deliver`).
- `Scheduled`: A scheduled pass (`service.pass`, `scheduler.scan`).
- `PluginCall`: A host-to-plugin call (`plugin.call`).

#### InvocationKind::of_span

```rust
pub fn of_span(name: &str) -> Option<Self>
```

The kind of a span that ends a unit of work, by span name.

#### InvocationKind::as_str

```rust
pub fn as_str(self) -> &'static str
```

The `kind` dimension and attribute value.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

### Outcome

```rust
pub enum Outcome {
    Ok,
    Exception,
    Canceled,
    ExceededDeadline,
}
```

How a unit of work ended, in Cloudflare's outcome names.

**Variants**

- `Ok`: It finished.
- `Exception`: It failed.
- `Canceled`: It was cancelled.
- `ExceededDeadline`: It ran past its deadline.

#### Outcome::as_str

```rust
pub fn as_str(self) -> &'static str
```

The `outcome` attribute value.

#### Outcome::of_span

```rust
pub fn of_span(span: &SpanData) -> Self
```

The outcome of a finished span: its `outcome` field when it recorded
one, else its status (an error status is an exception, as is a web
request answered with a 5xx).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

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

### attribute

```rust
pub fn attribute<'a>(span: &'a SpanData, key: &str) -> Option<Cow<'a, str>>
```

A span's attribute as text, when it has one.

### status_code

```rust
pub fn status_code(span: &SpanData) -> Option<u16>
```

The HTTP status a web request span recorded, if any.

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
