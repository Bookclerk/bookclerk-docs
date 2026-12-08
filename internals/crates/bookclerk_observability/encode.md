# bookclerk_observability::encode

OTLP export requests and their encodings.

The host encodes each batch once, in the encoding the destination
plugin declared: OTLP/HTTP JSON (the default, what Cloudflare's
destinations send) or binary protobuf. The body is ready to POST to an
OTLP receiver's `/v1/logs`, `/v1/traces` or `/v1/metrics`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ResourceBase`](#resourcebase) | struct | What the host knows about itself, for OTel resource attributes. |
| [`resource`](#resource) | function | The OTel resource one destination receives. |
| [`logs_request`](#logs_request) | function | A logs export request: the records grouped by scope, in order of first appearance within each scope. |
| [`traces_request`](#traces_request) | function | A traces export request. |
| [`metrics_request`](#metrics_request) | function | A metrics export request with `resource` in place of the SDK's. |
| [`encode`](#encode) | function | Encodes an export request. |
| [`record_size`](#record_size) | function | Bytes `record` adds to a batch in `encoding`, for budgeting. |
| [`DEFAULT_SERVICE_NAME`](#default_service_name) | constant | Default `service.name`. |

## Structs

### ResourceBase

```rust
pub struct ResourceBase {
    pub service_version: String,
    pub node_id: String,
    pub library_id: String,
    pub host_name: Option<String>,
}
```

What the host knows about itself, for OTel resource attributes.

**Fields**

- `service_version`: The build's version (`service.version`).
- `node_id`: This node's id (`service.instance.id`).
- `library_id`: The library's opaque id (`bookclerk.library.id`).
- `host_name`: This machine's host name, sent only when a destination asks.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

## Functions

### resource

```rust
pub fn resource(base: &ResourceBase, options: &DestinationOptions) -> Resource
```

The OTel resource one destination receives.

### logs_request

```rust
pub fn logs_request(resource: Resource, logs: Vec<ScopedLog>) -> ExportLogsServiceRequest
```

A logs export request: the records grouped by scope, in order of first
appearance within each scope.

### traces_request

```rust
pub fn traces_request(resource: Resource, spans: Vec<Span>) -> ExportTraceServiceRequest
```

A traces export request.

### metrics_request

```rust
pub fn metrics_request(
    resource: Resource,
    request: ExportMetricsServiceRequest,
) -> ExportMetricsServiceRequest
```

A metrics export request with `resource` in place of the SDK's.

### encode

```rust
pub fn encode<T>(
    request: &T,
    encoding: ObservabilityEncodingKind,
) -> Result<Vec<u8>, String>
where
    T: Message + Serialize,
```

Encodes an export request.

#### Errors

Returns an error when JSON serialization fails, which the OTLP types
never do in practice.

### record_size

```rust
pub fn record_size<T>(record: &T, encoding: ObservabilityEncodingKind) -> usize
where
    T: Message + Serialize,
```

Bytes `record` adds to a batch in `encoding`, for budgeting.

## Constants

### DEFAULT_SERVICE_NAME

```rust
pub const DEFAULT_SERVICE_NAME: &str = "bookclerkd";
```

Default `service.name`.
