# bookclerk_observability::exponential

Base-2 exponential histograms for the custom metrics datasets, as the
OpenTelemetry SDKs build them.

At scale `s` the bucket with index `i` holds the magnitudes in
`(base^i, base^(i + 1)]`, where `base = 2^(2^-s)`. A histogram starts at
the finest scale and halves its resolution, merging neighbouring
buckets, whenever its values no longer fit the buckets it may keep.
Counts are weighted, because a sampled data point stands for several
written ones.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ExponentialHistogram`](#exponentialhistogram) | struct | One exponential histogram. |
| [`MAX_SCALE`](#max_scale) | constant | Finest scale, where every histogram starts; the SDKs' default. |
| [`MAX_BUCKETS`](#max_buckets) | constant | Most buckets per sign; the SDKs' default. |

## Structs

### ExponentialHistogram

```rust
pub struct ExponentialHistogram {
    /* private fields */
}
```

One exponential histogram.

#### ExponentialHistogram::new

```rust
pub fn new(start: u64, max_buckets: u16) -> Self
```

An empty histogram.

##### Arguments

* `start` - When it starts, in nanoseconds since the Unix epoch.
* `max_buckets` - Most buckets it keeps per sign, at least 2.

#### ExponentialHistogram::record

```rust
pub fn record(&mut self, value: f64, weight: u32)
```

Adds one finite value that stands for `weight` written ones; any
other value is ignored, as the SDKs do.

#### ExponentialHistogram::merge

```rust
pub fn merge(&mut self, other: &Self)
```

Folds `other` into this histogram, at the coarser of the two scales
or below it.

#### ExponentialHistogram::data_point

```rust
pub fn data_point(
    &self,
    attributes: Vec<KeyValue>,
    interval_start: Option<u64>,
    now: u64,
) -> Option<ExponentialHistogramDataPoint>
```

The histogram as an OTLP data point.

##### Arguments

* `attributes` - The series' attributes.
* `interval_start` - Start of a delta interval; a cumulative point
  passes `None` and starts when the histogram did.
* `now` - When it was read, in nanoseconds since the Unix epoch.

##### Returns

The point, or `None` when nothing was recorded.

Implements: `Clone`, `Debug`, `PartialEq`

## Constants

### MAX_SCALE

```rust
pub const MAX_SCALE: u8 = 20;
```

Finest scale, where every histogram starts; the SDKs' default.

### MAX_BUCKETS

```rust
pub const MAX_BUCKETS: u16 = 160;
```

Most buckets per sign; the SDKs' default.
