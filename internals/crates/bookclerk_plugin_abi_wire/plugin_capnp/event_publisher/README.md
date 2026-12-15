# bookclerk_plugin_abi_wire::plugin_capnp::event_publisher

| Item | Kind | Summary |
| --- | --- | --- |
| [`Server`](#server) | trait |  |
| [`Client`](#client) | struct |  |
| [`Owned`](#owned) | struct |  |
| [`ServerDispatch`](#serverdispatch) | struct |  |
| [`PublishParams`](#publishparams) | type alias |  |
| [`PublishResults`](#publishresults) | type alias |  |
| [`ReadParams`](#readparams) | type alias |  |
| [`ReadResults`](#readresults) | type alias |  |

## Modules

- [`publish_params`](publish_params.md)
- [`publish_results`](publish_results.md)
- [`read_params`](read_params.md)
- [`read_results`](read_results.md)

## Traits

### Server

```rust
pub trait Server: 'static {
    fn publish(
        self: Rc<Self>,
        _: PublishParams,
        _: PublishResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn read(
        self: Rc<Self>,
        _: ReadParams,
        _: ReadResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
}
```

#### Server::publish

```rust
fn publish(
    self: Rc<Self>,
    _: PublishParams,
    _: PublishResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::read

```rust
fn read(
    self: Rc<Self>,
    _: ReadParams,
    _: ReadResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

## Structs

### Client

```rust
pub struct Client {
    pub client: Client,
}
```

#### Client::publish_request

```rust
pub fn publish_request(&self) -> Request<Owned, Owned>
```

#### Client::publish_request_with_size_hint

```rust
pub fn publish_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::read_request

```rust
pub fn read_request(&self) -> Request<Owned, Owned>
```

#### Client::read_request_with_size_hint

```rust
pub fn read_request_with_size_hint(&self, size_hint: MessageSize) -> Request<Owned, Owned>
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

### PublishParams

```rust
pub type PublishParams = Params<Owned>;
```

### PublishResults

```rust
pub type PublishResults = Results<Owned>;
```

### ReadParams

```rust
pub type ReadParams = Params<Owned>;
```

### ReadResults

```rust
pub type ReadResults = Results<Owned>;
```
