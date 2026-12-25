# bookclerk_observability::datasets

Custom metrics: data points plugins write to their
`[[metrics.datasets]]` bindings, aggregated into OTLP metrics.

The binding has Workers Analytics Engine's shape (blobs, doubles and an
index per point); the host has no SQL store for raw points, so each
dataset becomes metrics instead:

- every double is a metric named `<dataset>.<name>`, aggregated the way
  the manifest row says (a sum, a histogram, the last value or the
  interval's largest value); a double past the declared ones is a sum
  named `<dataset>.double<N>`;
- the blobs are the attributes, named by the row (`blob<N>` past the
  declared names), beside `bookclerk.plugin`;
- `<dataset>.data_points` counts the points written.

A sampled point stands for `sample_interval` written ones, so sums,
counts and histogram buckets are weighted by it.

A histogram keeps explicit buckets. While a destination asks for
exponential ones in a temporality
([`DatasetMetrics::keep_exponential`](#datasetmetricskeep_exponential)), that temporality's histograms
keep those as well.

Cardinality is bounded: each dataset keeps at most
[`MAX_DATASET_SERIES`](#max_dataset_series) attribute sets per temporality, the process at
most [`MAX_TOTAL_SERIES`](#max_total_series) and [`MAX_SERIES_KEY_BYTES`](#max_series_key_bytes) of attribute
text. Points of a set past a limit fold into one series per dataset
with `otel.metric.overflow = true`, as the OpenTelemetry SDKs do.

| Item | Kind | Summary |
| --- | --- | --- |
| [`DatasetMetrics`](#datasetmetrics) | struct | Every dataset's series, cumulative and delta. |
| [`DatasetSnapshot`](#datasetsnapshot) | struct | One interval of every dataset, ready to encode per destination. |
| [`merge_requests`](#merge_requests) | function | Appends the scopes of `extra` to `base`'s first resource. |
| [`MAX_DATASET_SERIES`](#max_dataset_series) | constant | Most attribute sets one dataset keeps per temporality. The ABI's `maxDatasetSeries`; a test keeps the two equal. |
| [`MAX_TOTAL_SERIES`](#max_total_series) | constant | Most attribute sets every dataset of the process keeps together, per temporality. |
| [`MAX_SERIES_KEY_BYTES`](#max_series_key_bytes) | constant | Most bytes of attribute text every dataset of the process keeps together, per temporality. |
| [`OVERFLOW_ATTRIBUTE`](#overflow_attribute) | constant | Attribute marking the series that holds points past a cardinality limit. |
| [`POINTS_METRIC`](#points_metric) | constant | Suffix of the metric counting a dataset's points. |

## Structs

### DatasetMetrics

```rust
pub struct DatasetMetrics {
    /* private fields */
}
```

Every dataset's series, cumulative and delta.

#### DatasetMetrics::new

```rust
pub fn new(now: u64) -> Self
```

No series yet; the first delta interval starts at `now`
(nanoseconds since the Unix epoch).

#### DatasetMetrics::record

```rust
pub fn record(&self, dataset: &Arc<TapDataset>, points: &[TapDataPoint]) -> bool
```

Adds `points` one plugin wrote to `dataset`.

##### Returns

Whether the dataset just passed a cardinality limit, so the caller
warns once.

#### DatasetMetrics::keep_exponential

```rust
pub fn keep_exponential(&self, wanted: impl Fn(TemporalityKind) -> bool)
```

Chooses the temporalities whose histograms keep exponential buckets
beside the explicit ones, for [`DatasetSnapshot::request`](#datasetsnapshotrequest) to send.
A series that began before its temporality was chosen counts from
its next point.

#### DatasetMetrics::snapshot

```rust
pub fn snapshot(&self, temporality: TemporalityKind, now: u64) -> DatasetSnapshot
```

Takes one interval in `temporality` at `now` (nanoseconds since the
Unix epoch): a delta snapshot empties the delta series, and either
one starts a new interval for the largest-value doubles.

Implements: `Debug`, `Default`

### DatasetSnapshot

```rust
pub struct DatasetSnapshot {
    /* private fields */
}
```

One interval of every dataset, ready to encode per destination.

#### DatasetSnapshot::is_empty

```rust
pub fn is_empty(&self) -> bool
```

Whether the snapshot holds no series.

#### DatasetSnapshot::request

```rust
pub fn request(
    &self,
    redaction: Redaction,
    histograms: HistogramKind,
) -> Option<ExportMetricsServiceRequest>
```

The snapshot as an export request at `redaction`: the reports level
hides titles, paths and account ids in blob values, as diagnostics
reports do, and series it makes alike merge. Histograms are sent
with the buckets `histograms` names.

##### Returns

The request, or `None` when there is nothing to send.

Implements: `Clone`, `Debug`

## Functions

### merge_requests

```rust
pub fn merge_requests(
    base: Option<ExportMetricsServiceRequest>,
    extra: Option<ExportMetricsServiceRequest>,
) -> Option<ExportMetricsServiceRequest>
```

Appends the scopes of `extra` to `base`'s first resource.

#### Returns

The combined request; either one alone when the other is `None`.

## Constants

### MAX_DATASET_SERIES

```rust
pub const MAX_DATASET_SERIES: usize = 1000;
```

Most attribute sets one dataset keeps per temporality.
The ABI's `maxDatasetSeries`; a test keeps the two equal.

### MAX_TOTAL_SERIES

```rust
pub const MAX_TOTAL_SERIES: usize = 16_000;
```

Most attribute sets every dataset of the process keeps together, per
temporality.

### MAX_SERIES_KEY_BYTES

```rust
pub const MAX_SERIES_KEY_BYTES: usize = _;
```

Most bytes of attribute text every dataset of the process keeps
together, per temporality.

### OVERFLOW_ATTRIBUTE

```rust
pub const OVERFLOW_ATTRIBUTE: &str = "otel.metric.overflow";
```

Attribute marking the series that holds points past a cardinality
limit.

### POINTS_METRIC

```rust
pub const POINTS_METRIC: &str = "data_points";
```

Suffix of the metric counting a dataset's points.
