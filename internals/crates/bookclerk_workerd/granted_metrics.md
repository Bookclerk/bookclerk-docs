# bookclerk_workerd::granted_metrics

The `/metrics/write` route body: data points an isolate writes through a
`[[metrics.datasets]]` binding, parsed sans-IO so the fuzz target
`metrics_data_point` and the route run the same code.

The body is JSON:

```json
{"points": [{"blobs": ["libro", null, {"b64": "q80="}], "doubles": [1.5], "indexes": ["acct"]}]}
```

A blob or index is a string, `null`, or `{"b64": "<base64>"}` for an
`ArrayBuffer`. Doubles are JSON numbers. The body, each point and each
`{"b64": ...}` value must be JSON objects: serde's derived struct
readers also take an array in field order, which `MapOnly` refuses.
The parsed points must pass
[`check_data_points`](../bookclerk_plugin_abi/metrics_datasets.md#check_data_points), so a body the route accepts is one the host
binding accepts.

| Item | Kind | Summary |
| --- | --- | --- |
| [`parse_data_points`](#parse_data_points) | function | Parses and checks a `/metrics/write` body. |
| [`MAX_METRICS_WRITE_BODY_BYTES`](#max_metrics_write_body_bytes) | constant | Largest `/metrics/write` request body. A write at every limit is about 8 MiB of JSON; the SDKs split writes into bodies of at most `METRICS_WRITE_CHUNK_BYTES`, so this only bounds the read. |
| [`METRICS_WRITE_CHUNK_BYTES`](#metrics_write_chunk_bytes) | constant | The body size the SDKs aim for when they split a write. |

## Functions

### parse_data_points

```rust
pub fn parse_data_points(body: &[u8]) -> Result<Vec<DataPoint>, PluginError>
```

Parses and checks a `/metrics/write` body.

#### Arguments

* `body` - The request body.

#### Returns

The points, each within the per-point limits, at most
`maxDataPointsPerInvocation` of them.

#### Errors

`invalid_params` for a body that is not the JSON above or a point past
a limit; `limit_exceeded` for more points than one invocation writes.

## Constants

### MAX_METRICS_WRITE_BODY_BYTES

```rust
pub const MAX_METRICS_WRITE_BODY_BYTES: u32 = _;
```

Largest `/metrics/write` request body. A write at every limit is about
8 MiB of JSON; the SDKs split writes into bodies of at most
[`METRICS_WRITE_CHUNK_BYTES`](#metrics_write_chunk_bytes), so this only bounds the read.

### METRICS_WRITE_CHUNK_BYTES

```rust
pub const METRICS_WRITE_CHUNK_BYTES: u32 = _;
```

The body size the SDKs aim for when they split a write.
