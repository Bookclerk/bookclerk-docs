# bookclerk_plugin_abi_wire::plugin_capnp::observability_destination

| Item | Kind | Summary |
| --- | --- | --- |
| [`Server`](#server) | trait |  |
| [`Client`](#client) | struct |  |
| [`Owned`](#owned) | struct |  |
| [`ServerDispatch`](#serverdispatch) | struct |  |
| [`HealthParams`](#healthparams) | type alias |  |
| [`HealthResults`](#healthresults) | type alias |  |
| [`LogsParams`](#logsparams) | type alias |  |
| [`LogsResults`](#logsresults) | type alias |  |
| [`TracesParams`](#tracesparams) | type alias |  |
| [`TracesResults`](#tracesresults) | type alias |  |
| [`MetricsParams`](#metricsparams) | type alias |  |
| [`MetricsResults`](#metricsresults) | type alias |  |
| [`QueryParams`](#queryparams) | type alias |  |
| [`QueryResults`](#queryresults) | type alias |  |
| [`HotRowsParams`](#hotrowsparams) | type alias |  |
| [`HotRowsResults`](#hotrowsresults) | type alias |  |
| [`DataPointsParams`](#datapointsparams) | type alias |  |
| [`DataPointsResults`](#datapointsresults) | type alias |  |
| [`TailParams`](#tailparams) | type alias |  |
| [`TailResults`](#tailresults) | type alias |  |

## Modules

- [`health_params`](health_params.md)
- [`health_results`](health_results.md)
- [`logs_params`](logs_params.md)
- [`logs_results`](logs_results.md)
- [`traces_params`](traces_params.md)
- [`traces_results`](traces_results.md)
- [`metrics_params`](metrics_params.md)
- [`metrics_results`](metrics_results.md)
- [`query_params`](query_params.md)
- [`query_results`](query_results.md)
- [`hot_rows_params`](hot_rows_params.md)
- [`hot_rows_results`](hot_rows_results.md)
- [`data_points_params`](data_points_params.md)
- [`data_points_results`](data_points_results.md)
- [`tail_params`](tail_params.md)
- [`tail_results`](tail_results.md)

## Traits

### Server

```rust
pub trait Server: 'static {
    fn health(
        self: Rc<Self>,
        _: HealthParams,
        _: HealthResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn logs(
        self: Rc<Self>,
        _: LogsParams,
        _: LogsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn traces(
        self: Rc<Self>,
        _: TracesParams,
        _: TracesResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn metrics(
        self: Rc<Self>,
        _: MetricsParams,
        _: MetricsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn query(
        self: Rc<Self>,
        _: QueryParams,
        _: QueryResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn hot_rows(
        self: Rc<Self>,
        _: HotRowsParams,
        _: HotRowsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn data_points(
        self: Rc<Self>,
        _: DataPointsParams,
        _: DataPointsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn tail(
        self: Rc<Self>,
        _: TailParams,
        _: TailResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
}
```

#### Server::health

```rust
fn health(
    self: Rc<Self>,
    _: HealthParams,
    _: HealthResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::logs

```rust
fn logs(
    self: Rc<Self>,
    _: LogsParams,
    _: LogsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::traces

```rust
fn traces(
    self: Rc<Self>,
    _: TracesParams,
    _: TracesResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::metrics

```rust
fn metrics(
    self: Rc<Self>,
    _: MetricsParams,
    _: MetricsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::query

```rust
fn query(
    self: Rc<Self>,
    _: QueryParams,
    _: QueryResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::hot_rows

```rust
fn hot_rows(
    self: Rc<Self>,
    _: HotRowsParams,
    _: HotRowsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::data_points

```rust
fn data_points(
    self: Rc<Self>,
    _: DataPointsParams,
    _: DataPointsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::tail

```rust
fn tail(
    self: Rc<Self>,
    _: TailParams,
    _: TailResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

## Structs

### Client

```rust
pub struct Client {
    pub client: Client,
}
```

#### Client::health_request

```rust
pub fn health_request(&self) -> Request<Owned, Owned>
```

#### Client::health_request_with_size_hint

```rust
pub fn health_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::logs_request

```rust
pub fn logs_request(&self) -> Request<Owned, Owned>
```

#### Client::logs_request_with_size_hint

```rust
pub fn logs_request_with_size_hint(&self, size_hint: MessageSize) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::traces_request

```rust
pub fn traces_request(&self) -> Request<Owned, Owned>
```

#### Client::traces_request_with_size_hint

```rust
pub fn traces_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::metrics_request

```rust
pub fn metrics_request(&self) -> Request<Owned, Owned>
```

#### Client::metrics_request_with_size_hint

```rust
pub fn metrics_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::query_request

```rust
pub fn query_request(&self) -> Request<Owned, Owned>
```

#### Client::query_request_with_size_hint

```rust
pub fn query_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::hot_rows_request

```rust
pub fn hot_rows_request(&self) -> Request<Owned, Owned>
```

#### Client::hot_rows_request_with_size_hint

```rust
pub fn hot_rows_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::data_points_request

```rust
pub fn data_points_request(&self) -> Request<Owned, Owned>
```

#### Client::data_points_request_with_size_hint

```rust
pub fn data_points_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::tail_request

```rust
pub fn tail_request(&self) -> Request<Owned, Owned>
```

#### Client::tail_request_with_size_hint

```rust
pub fn tail_request_with_size_hint(&self, size_hint: MessageSize) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

Implements: `Clone`, `FromClientHook`, `FromPointerBuilder<'a>`, `FromPointerReader<'a>`, `FromServer<_S>`, `HasTypeId`, `SetterInput<Owned>`

### Owned

```rust
pub struct Owned(/* private */);
```

Implements: `Clone`, `Copy`, `Introspect`, `Owned`, `Pipelined`, `SetterInput<Owned>`

### ServerDispatch

```rust
pub struct ServerDispatch<_T> {
    pub server: Rc<_T>,
}
```

#### ServerDispatch::dispatch_call_internal

```rust
pub fn dispatch_call_internal(
    this: Rc<_T>,
    method_id: u16,
    params: Params<Owned>,
    results: Results<Owned>,
) -> DispatchCallResult
```

Implements: `Clone`, `Deref`, `Server`

## Type aliases

### HealthParams

```rust
pub type HealthParams = Params<Owned>;
```

### HealthResults

```rust
pub type HealthResults = Results<Owned>;
```

### LogsParams

```rust
pub type LogsParams = Params<Owned>;
```

### LogsResults

```rust
pub type LogsResults = Results<Owned>;
```

### TracesParams

```rust
pub type TracesParams = Params<Owned>;
```

### TracesResults

```rust
pub type TracesResults = Results<Owned>;
```

### MetricsParams

```rust
pub type MetricsParams = Params<Owned>;
```

### MetricsResults

```rust
pub type MetricsResults = Results<Owned>;
```

### QueryParams

```rust
pub type QueryParams = Params<Owned>;
```

### QueryResults

```rust
pub type QueryResults = Results<Owned>;
```

### HotRowsParams

```rust
pub type HotRowsParams = Params<Owned>;
```

### HotRowsResults

```rust
pub type HotRowsResults = Results<Owned>;
```

### DataPointsParams

```rust
pub type DataPointsParams = Params<Owned>;
```

### DataPointsResults

```rust
pub type DataPointsResults = Results<Owned>;
```

### TailParams

```rust
pub type TailParams = Params<Owned>;
```

### TailResults

```rust
pub type TailResults = Results<Owned>;
```
