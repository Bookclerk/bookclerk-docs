# bookclerk_plugin_abi::metrics_datasets

Custom metrics datasets: the limits on a `[[metrics.datasets]]`
binding's data points and the checks that apply them.

The call, its limits and its sampling are Workers Analytics Engine's
`writeDataPoint({ blobs, doubles, indexes })`. Both sides of the wire
run [`check_data_points`]: the guest client before a write leaves, so a
plugin learns of a refused point without a round trip, and the host
server before the point reaches the metrics pipeline.

| Item | Kind | Summary |
| --- | --- | --- |
| [`value_bytes`](#value_bytes) | function | The size of one blob or index, in bytes; `0` for `null`. |
| [`check_data_point`](#check_data_point) | function | Checks one data point against the per-point limits. |
| [`check_data_points`](#check_data_points) | function | Checks one `writeDataPoints` call: each point within the per-point limits (`check_data_point`), and the invocation's total within `MAX_DATA_POINTS_PER_INVOCATION`. |
| [`MAX_DATA_POINT_BLOBS`](#max_data_point_blobs) | constant | Most blobs one data point carries. |
| [`MAX_DATA_POINT_DOUBLES`](#max_data_point_doubles) | constant | Most doubles one data point carries. |
| [`MAX_DATA_POINT_INDEXES`](#max_data_point_indexes) | constant | Most indexes one data point carries. |
| [`MAX_DATA_POINT_BLOB_BYTES`](#max_data_point_blob_bytes) | constant | Largest total size of one data point's blobs, in bytes. |
| [`MAX_DATA_POINT_INDEX_BYTES`](#max_data_point_index_bytes) | constant | Largest data point index, in bytes. |
| [`MAX_DATA_POINTS_PER_INVOCATION`](#max_data_points_per_invocation) | constant | Most data points one invocation writes across its dataset bindings. |
| [`DATA_POINTS_PER_MINUTE`](#data_points_per_minute) | constant | Data points a plugin instance keeps in a minute before the host samples. |
| [`MAX_DATASET_SERIES`](#max_dataset_series) | constant | Distinct blob combinations one dataset keeps per metrics interval. |

## Functions

### value_bytes

```rust
pub fn value_bytes(value: &DataPointValue) -> usize
```

The size of one blob or index, in bytes; `0` for `null`.

#### Arguments

* `value` - A blob or index.

#### Returns

Its UTF-8 or byte length.

### check_data_point

```rust
pub fn check_data_point(point: &DataPoint) -> Result<(), PluginError>
```

Checks one data point against the per-point limits.

#### Arguments

* `point` - The point a plugin wrote.

#### Errors

`invalid_params` naming the first limit the point breaks: more than
[`MAX_DATA_POINT_BLOBS`](#max_data_point_blobs) blobs, more than [`MAX_DATA_POINT_DOUBLES`](#max_data_point_doubles)
doubles, a double that is not finite, more than
[`MAX_DATA_POINT_INDEXES`](#max_data_point_indexes) indexes, blobs larger than
[`MAX_DATA_POINT_BLOB_BYTES`](#max_data_point_blob_bytes) together, or an index larger than
[`MAX_DATA_POINT_INDEX_BYTES`](#max_data_point_index_bytes).

### check_data_points

```rust
pub fn check_data_points(points: &[DataPoint], written: u64) -> Result<(), PluginError>
```

Checks one `writeDataPoints` call: each point within the per-point
limits ([`check_data_point`](#check_data_point)), and the invocation's total within
[`MAX_DATA_POINTS_PER_INVOCATION`](#max_data_points_per_invocation).

#### Arguments

* `points` - The points of one call, in order.
* `written` - Points the invocation wrote in earlier calls (`0` where
  the caller does not count them).

#### Errors

`limit_exceeded` (`maxDataPointsPerInvocation`) when the total passes
the limit; otherwise the first bad point's `invalid_params`, its
position named.

## Constants

### MAX_DATA_POINT_BLOBS

```rust
pub const MAX_DATA_POINT_BLOBS: u32 = crate::plugin_capnp::MAX_DATA_POINT_BLOBS;
```

Most blobs one data point carries.

### MAX_DATA_POINT_DOUBLES

```rust
pub const MAX_DATA_POINT_DOUBLES: u32 = crate::plugin_capnp::MAX_DATA_POINT_DOUBLES;
```

Most doubles one data point carries.

### MAX_DATA_POINT_INDEXES

```rust
pub const MAX_DATA_POINT_INDEXES: u32 = crate::plugin_capnp::MAX_DATA_POINT_INDEXES;
```

Most indexes one data point carries.

### MAX_DATA_POINT_BLOB_BYTES

```rust
pub const MAX_DATA_POINT_BLOB_BYTES: u32 = crate::plugin_capnp::MAX_DATA_POINT_BLOB_BYTES;
```

Largest total size of one data point's blobs, in bytes.

### MAX_DATA_POINT_INDEX_BYTES

```rust
pub const MAX_DATA_POINT_INDEX_BYTES: u32 = crate::plugin_capnp::MAX_DATA_POINT_INDEX_BYTES;
```

Largest data point index, in bytes.

### MAX_DATA_POINTS_PER_INVOCATION

```rust
pub const MAX_DATA_POINTS_PER_INVOCATION: u32 = crate::plugin_capnp::MAX_DATA_POINTS_PER_INVOCATION;
```

Most data points one invocation writes across its dataset bindings.

### DATA_POINTS_PER_MINUTE

```rust
pub const DATA_POINTS_PER_MINUTE: u32 = crate::plugin_capnp::DATA_POINTS_PER_MINUTE;
```

Data points a plugin instance keeps in a minute before the host samples.

### MAX_DATASET_SERIES

```rust
pub const MAX_DATASET_SERIES: u32 = crate::plugin_capnp::MAX_DATASET_SERIES;
```

Distinct blob combinations one dataset keeps per metrics interval.
