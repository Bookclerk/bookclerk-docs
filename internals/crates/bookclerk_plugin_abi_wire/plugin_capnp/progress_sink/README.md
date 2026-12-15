# bookclerk_plugin_abi_wire::plugin_capnp::progress_sink

| Item | Kind | Summary |
| --- | --- | --- |
| [`Server`](#server) | trait |  |
| [`Client`](#client) | struct |  |
| [`Owned`](#owned) | struct |  |
| [`ServerDispatch`](#serverdispatch) | struct |  |
| [`ReportParams`](#reportparams) | type alias |  |
| [`ReportResults`](#reportresults) | type alias |  |

## Modules

- [`report_params`](report_params.md)
- [`report_results`](report_results.md)

## Traits

### Server

```rust
pub trait Server: 'static {
    fn report(
        self: Rc<Self>,
        _: ReportParams,
        _: ReportResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
}
```

#### Server::report

```rust
fn report(
    self: Rc<Self>,
    _: ReportParams,
    _: ReportResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

## Structs

### Client

```rust
pub struct Client {
    pub client: Client,
}
```

#### Client::report_request

```rust
pub fn report_request(&self) -> Request<Owned, Owned>
```

#### Client::report_request_with_size_hint

```rust
pub fn report_request_with_size_hint(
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

### ReportParams

```rust
pub type ReportParams = Params<Owned>;
```

### ReportResults

```rust
pub type ReportResults = Results<Owned>;
```
