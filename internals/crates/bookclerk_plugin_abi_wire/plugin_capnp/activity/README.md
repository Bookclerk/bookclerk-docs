# bookclerk_plugin_abi_wire::plugin_capnp::activity

| Item | Kind | Summary |
| --- | --- | --- |
| [`Server`](#server) | trait |  |
| [`Client`](#client) | struct |  |
| [`Owned`](#owned) | struct |  |
| [`ServerDispatch`](#serverdispatch) | struct |  |
| [`ListParams`](#listparams) | type alias |  |
| [`ListResults`](#listresults) | type alias |  |
| [`ChangeParams`](#changeparams) | type alias |  |
| [`ChangeResults`](#changeresults) | type alias |  |

## Modules

- [`list_params`](list_params.md)
- [`list_results`](list_results.md)
- [`change_params`](change_params.md)
- [`change_results`](change_results.md)

## Traits

### Server

```rust
pub trait Server: 'static {
    fn list(
        self: Rc<Self>,
        _: ListParams,
        _: ListResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn change(
        self: Rc<Self>,
        _: ChangeParams,
        _: ChangeResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
}
```

#### Server::list

```rust
fn list(
    self: Rc<Self>,
    _: ListParams,
    _: ListResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::change

```rust
fn change(
    self: Rc<Self>,
    _: ChangeParams,
    _: ChangeResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

## Structs

### Client

```rust
pub struct Client {
    pub client: Client,
}
```

#### Client::list_request

```rust
pub fn list_request(&self) -> Request<Owned, Owned>
```

#### Client::list_request_with_size_hint

```rust
pub fn list_request_with_size_hint(&self, size_hint: MessageSize) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::change_request

```rust
pub fn change_request(&self) -> Request<Owned, Owned>
```

#### Client::change_request_with_size_hint

```rust
pub fn change_request_with_size_hint(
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

### ListParams

```rust
pub type ListParams = Params<Owned>;
```

### ListResults

```rust
pub type ListResults = Results<Owned>;
```

### ChangeParams

```rust
pub type ChangeParams = Params<Owned>;
```

### ChangeResults

```rust
pub type ChangeResults = Results<Owned>;
```
