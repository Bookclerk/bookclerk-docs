# bookclerk_plugin_abi_wire::plugin_capnp::metrics_dataset

| Item | Kind | Summary |
| --- | --- | --- |
| [`Server`](#server) | trait |  |
| [`Client`](#client) | struct |  |
| [`Owned`](#owned) | struct |  |
| [`ServerDispatch`](#serverdispatch) | struct |  |
| [`WriteDataPointsParams`](#writedatapointsparams) | type alias |  |
| [`WriteDataPointsResults`](#writedatapointsresults) | type alias |  |

## Modules

- [`write_data_points_params`](write_data_points_params.md)
- [`write_data_points_results`](write_data_points_results.md)

## Traits

### Server

```rust
pub trait Server: 'static {
    fn write_data_points(
        self: Rc<Self>,
        _: WriteDataPointsParams,
        _: WriteDataPointsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
}
```

#### Server::write_data_points

```rust
fn write_data_points(
    self: Rc<Self>,
    _: WriteDataPointsParams,
    _: WriteDataPointsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

## Structs

### Client

```rust
pub struct Client {
    pub client: Client,
}
```

#### Client::write_data_points_request

```rust
pub fn write_data_points_request(&self) -> Request<Owned, Owned>
```

#### Client::write_data_points_request_with_size_hint

```rust
pub fn write_data_points_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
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

### WriteDataPointsParams

```rust
pub type WriteDataPointsParams = Params<Owned>;
```

### WriteDataPointsResults

```rust
pub type WriteDataPointsResults = Results<Owned>;
```
