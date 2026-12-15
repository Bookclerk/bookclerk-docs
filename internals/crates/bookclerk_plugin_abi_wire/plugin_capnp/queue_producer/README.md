# bookclerk_plugin_abi_wire::plugin_capnp::queue_producer

| Item | Kind | Summary |
| --- | --- | --- |
| [`Server`](#server) | trait |  |
| [`Client`](#client) | struct |  |
| [`Owned`](#owned) | struct |  |
| [`ServerDispatch`](#serverdispatch) | struct |  |
| [`SendParams`](#sendparams) | type alias |  |
| [`SendResults`](#sendresults) | type alias |  |
| [`SendBatchParams`](#sendbatchparams) | type alias |  |
| [`SendBatchResults`](#sendbatchresults) | type alias |  |

## Modules

- [`send_params`](send_params.md)
- [`send_results`](send_results.md)
- [`send_batch_params`](send_batch_params.md)
- [`send_batch_results`](send_batch_results.md)

## Traits

### Server

```rust
pub trait Server: 'static {
    fn send(
        self: Rc<Self>,
        _: SendParams,
        _: SendResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn send_batch(
        self: Rc<Self>,
        _: SendBatchParams,
        _: SendBatchResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
}
```

#### Server::send

```rust
fn send(
    self: Rc<Self>,
    _: SendParams,
    _: SendResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::send_batch

```rust
fn send_batch(
    self: Rc<Self>,
    _: SendBatchParams,
    _: SendBatchResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

## Structs

### Client

```rust
pub struct Client {
    pub client: Client,
}
```

#### Client::send_request

```rust
pub fn send_request(&self) -> Request<Owned, Owned>
```

#### Client::send_request_with_size_hint

```rust
pub fn send_request_with_size_hint(&self, size_hint: MessageSize) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::send_batch_request

```rust
pub fn send_batch_request(&self) -> Request<Owned, Owned>
```

#### Client::send_batch_request_with_size_hint

```rust
pub fn send_batch_request_with_size_hint(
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

### SendParams

```rust
pub type SendParams = Params<Owned>;
```

### SendResults

```rust
pub type SendResults = Results<Owned>;
```

### SendBatchParams

```rust
pub type SendBatchParams = Params<Owned>;
```

### SendBatchResults

```rust
pub type SendBatchResults = Results<Owned>;
```
