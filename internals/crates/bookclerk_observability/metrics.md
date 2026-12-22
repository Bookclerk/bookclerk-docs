# bookclerk_observability::metrics

Built-in metrics, the host's analog of Cloudflare's Workers metrics.

One OpenTelemetry SDK meter provider per process records them from the
spans that end a unit of work, so no code outside this crate changes to
feed them. Two manual readers, one cumulative and one delta, are
collected every `metrics.interval` for the destinations that chose each
temporality. Dimensions never hold titles, paths, account ids or user
ids, so cardinality stays bounded and nothing personal sits in a label.

| Item | Kind | Summary |
| --- | --- | --- |
| [`BuiltInMetrics`](#builtinmetrics) | struct | The built-in instruments and their readers. |
| [`data_points`](#data_points) | function | Data points in a metrics export request. |
| [`METRICS_SCOPE`](#metrics_scope) | constant | Instrumentation scope of the built-in metrics. |

## Structs

### BuiltInMetrics

```rust
pub struct BuiltInMetrics {
    /* private fields */
}
```

The built-in instruments and their readers.

#### BuiltInMetrics::new

```rust
pub fn new() -> Self
```

Creates the provider, its two readers and the instruments.

#### BuiltInMetrics::record_span

```rust
pub fn record_span(&self, span: &SpanData)
```

Records a finished span, when it ends a unit of work or a store
download.

#### BuiltInMetrics::record_dropped

```rust
pub fn record_dropped(&self, destination: &str, signal: &'static str, records: u64)
```

Counts records a destination lost.

#### BuiltInMetrics::collect

```rust
pub fn collect(&self, temporality: TemporalityKind) -> Option<ExportMetricsServiceRequest>
```

Collects one interval in `temporality`, or `None` when nothing was
recorded or the reader failed.

Implements: `Debug`, `Default`

## Functions

### data_points

```rust
pub fn data_points(request: &ExportMetricsServiceRequest) -> usize
```

Data points in a metrics export request.

## Constants

### METRICS_SCOPE

```rust
pub const METRICS_SCOPE: &str = "bookclerk";
```

Instrumentation scope of the built-in metrics.
