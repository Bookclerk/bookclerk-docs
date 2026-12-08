# bookclerk_config::trace_context

W3C trace context for every span: trace and span ids on log lines, and
the `traceparent` header that carries a trace between processes.

Spans are tracked by OpenTelemetry's SDK through `tracing-opentelemetry`
with no exporter linked, so each span gets a W3C trace id (16 bytes) and
span id (8 bytes) and nothing leaves the process. [`TraceIdLayer`](#traceidlayer) keeps
those ids on the span the first time it is entered, and the sinks read
them from there: [`WithTraceIds`](#withtraceids) puts them on stderr lines, and the
diagnostics ring and the OS facility add them as fields.

A trace starts at a unit of work's root span (a web request, a CLI
command). [`set_remote_parent`](#set_remote_parent) continues a trace another process
started, from a parsed [`TraceParent`](#traceparent); [`traceparent_of`](#traceparent_of) gives the
header to send on an outgoing request.

[`TraceParent::parse`](#traceparentparse) reads bytes a client sent, so it is sans-IO and
fuzzed (`fuzz/fuzz_targets/traceparent.rs`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`TraceParent`](#traceparent) | struct | A parsed W3C `traceparent` header (Trace Context, level 1). |
| [`TraceIds`](#traceids) | struct | The ids of a span, kept on it the first time it is entered. |
| [`TraceIdLayer`](#traceidlayer) | struct | Keeps each span's `TraceIds` on it the first time it is entered, after `otel_layer` has started it. Must sit outside (be added after) `otel_layer`; use it through `trace_id_layer`, which filters it. |
| [`WithTraceIds`](#withtraceids) | struct | An event formatter that adds the event's `TraceIds` to what `F` writes. An event outside any traced span is written as `F` writes it. |
| [`LineShape`](#lineshape) | enum | How `WithTraceIds` adds the ids to a formatted line. |
| [`otel_layer`](#otel_layer) | function | The OpenTelemetry layer that gives each span its W3C ids, with no exporter. Events never reach it (they are written by the sinks, which read the ids instead), so a long span holds no copy of its events. |
| [`trace_id_layer`](#trace_id_layer) | function | `TraceIdLayer` behind the same spans-only filter as `otel_layer`. |
| [`ids_in_scope`](#ids_in_scope) | function | The `TraceIds` of the innermost span in `scope` that has them. |
| [`set_remote_parent`](#set_remote_parent) | function | Makes `span` continue the trace `parent` started in another process. Call it before the span is first entered; afterwards it does nothing. |
| [`traceparent_of`](#traceparent_of) | function | The `traceparent` to send on a request made inside `span`. |
| [`current_traceparent`](#current_traceparent) | function | The `traceparent` of the span the caller is in, to store with work it queues (a job, an event) so the work continues the caller's trace. |

## Modules

- [`serde_opt`](serde_opt.md): Serde for an optional `TraceParent` carried as its header text.

## Structs

### TraceParent

```rust
pub struct TraceParent {
    /* private fields */
}
```

A parsed W3C `traceparent` header (Trace Context, level 1).

Only well-formed values are kept: lowercase hex, a known or future
version (never `ff`), and trace and parent ids that are not all zeros.

#### TraceParent::parse

```rust
pub fn parse(value: &[u8]) -> Option<Self>
```

Parses a `traceparent` header value.

Follows the W3C rules for a receiver: a version `00` value is exactly
55 bytes; a later version may carry more after a `-`, and only its
first four fields are read; version `ff`, uppercase hex and all-zero
ids are refused.

##### Arguments

* `value` - The header's bytes, as received.

##### Returns

The trace parent, or `None` when the value is not a valid one.

#### TraceParent::trace_id_hex

```rust
pub fn trace_id_hex(&self) -> String
```

The trace's id as 32 lowercase hex characters.

#### TraceParent::parent_id_hex

```rust
pub fn parent_id_hex(&self) -> String
```

The calling span's id as 16 lowercase hex characters.

#### TraceParent::sampled

```rust
pub fn sampled(&self) -> bool
```

Whether the caller sampled the trace.

#### TraceParent::from_stored

```rust
pub fn from_stored(value: &str) -> Option<Self>
```

Reads a value stored with a job, event or delivery row.

##### Arguments

* `value` - The stored text; empty when the row was written outside
  any trace.

##### Returns

The trace parent, or `None` for an empty or malformed value, so a
bad row starts a fresh trace rather than failing the work.

#### TraceParent::to_stored

```rust
pub fn to_stored(parent: Option<&Self>) -> String
```

The text to store for an optional trace parent: the header value, or
empty for `None`.

##### Arguments

* `parent` - The trace parent to store, if any.

##### Returns

The value [`TraceParent::from_stored`](#traceparentfrom_stored) reads back.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `PartialEq`

### TraceIds

```rust
pub struct TraceIds {
    pub trace_id: String,
    pub span_id: String,
}
```

The ids of a span, kept on it the first time it is entered.

**Fields**

- `trace_id`: The trace's id as 32 lowercase hex characters.
- `span_id`: The span's id as 16 lowercase hex characters.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### TraceIdLayer

```rust
pub struct TraceIdLayer;
```

Keeps each span's [`TraceIds`](#traceids) on it the first time it is entered,
after [`otel_layer`](#otel_layer) has started it. Must sit outside (be added after)
[`otel_layer`](#otel_layer); use it through [`trace_id_layer`](#trace_id_layer), which filters it.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Layer<S>`

### WithTraceIds

```rust
pub struct WithTraceIds<F> {
    /* private fields */
}
```

An event formatter that adds the event's [`TraceIds`](#traceids) to what `F`
writes. An event outside any traced span is written as `F` writes it.

#### WithTraceIds::new

```rust
pub fn new(inner: F, shape: LineShape) -> Self
```

Wraps `inner`.

##### Arguments

* `inner` - The formatter that writes the line. It must set its own
  ANSI choice, since it writes into a plain buffer first.
* `shape` - Whether `inner` writes JSON or text.

Implements: `Clone`, `Debug`, `FormatEvent<S, N>`

## Enums

### LineShape

```rust
pub enum LineShape {
    Json,
    Text,
}
```

How [`WithTraceIds`](#withtraceids) adds the ids to a formatted line.

**Variants**

- `Json`: A JSON object: `"trace_id"` and `"span_id"` become its first keys,
  as OpenTelemetry's log data model names them.
- `Text`: A text line: ` trace_id=… span_id=…` is added at its end.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### otel_layer

```rust
pub fn otel_layer<S>() -> impl Layer<S> + Send + Sync + 'static
where
    S: Subscriber + for<'a> LookupSpan<'a> + Send + Sync,
```

The OpenTelemetry layer that gives each span its W3C ids, with no
exporter. Events never reach it (they are written by the sinks, which
read the ids instead), so a long span holds no copy of its events.

#### Returns

A layer filtered to spans: Bookclerk's own at every level, other
crates' from INFO up, matching what the diagnostics ring keeps.

### trace_id_layer

```rust
pub fn trace_id_layer<S>() -> impl Layer<S> + Send + Sync + 'static
where
    S: Subscriber + for<'a> LookupSpan<'a>,
```

[`TraceIdLayer`](#traceidlayer) behind the same spans-only filter as [`otel_layer`](#otel_layer).

The filter matters as much as the layer: an unfiltered layer would be
interested in every event, so a dependency's DEBUG and TRACE events that
every sink drops would still be built and dispatched before being
discarded.

#### Returns

The filtered layer. Add it after [`otel_layer`](#otel_layer).

### ids_in_scope

```rust
pub fn ids_in_scope<'a, R>(
    scope: impl IntoIterator<Item = SpanRef<'a, R>>,
) -> Option<TraceIds>
where
    R: LookupSpan<'a> + 'a,
```

The [`TraceIds`](#traceids) of the innermost span in `scope` that has them.

#### Arguments

* `scope` - An event's spans, innermost first.

### set_remote_parent

```rust
pub fn set_remote_parent(span: &Span, parent: &TraceParent)
```

Makes `span` continue the trace `parent` started in another process.
Call it before the span is first entered; afterwards it does nothing.

#### Arguments

* `span` - A root span that has not been entered yet.
* `parent` - The caller's trace parent.

The caller's sampled flag is not followed: Bookclerk records every unit
of work, so built-in metrics and invocation logs count it, and the
observability settings' head sampling decides which traces leave the
host. A caller that sent `00` would otherwise hide its requests from
both.

### traceparent_of

```rust
pub fn traceparent_of(span: &Span) -> Option<TraceParent>
```

The `traceparent` to send on a request made inside `span`.

#### Arguments

* `span` - The span the request is made in.

#### Returns

The header value, or `None` when the span has no trace (no subscriber,
or a span the trace layer filters out).

### current_traceparent

```rust
pub fn current_traceparent() -> Option<TraceParent>
```

The `traceparent` of the span the caller is in, to store with work it
queues (a job, an event) so the work continues the caller's trace.

#### Returns

The trace parent, or `None` outside any traced span.
