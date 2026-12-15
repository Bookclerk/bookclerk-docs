# bookclerk_plugin_abi_wire::plugin_host_capnp::host_adapter_database_session

| Item | Kind | Summary |
| --- | --- | --- |
| [`Server`](#server) | trait |  |
| [`Client`](#client) | struct |  |
| [`Owned`](#owned) | struct |  |
| [`ServerDispatch`](#serverdispatch) | struct |  |
| [`RetiredBeginParams`](#retiredbeginparams) | type alias |  |
| [`RetiredBeginResults`](#retiredbeginresults) | type alias |  |
| [`ExecuteParams`](#executeparams) | type alias |  |
| [`ExecuteResults`](#executeresults) | type alias |  |

## Modules

- [`retired_begin_params`](retired_begin_params.md)
- [`retired_begin_results`](retired_begin_results.md)
- [`execute_params`](execute_params.md)
- [`execute_results`](execute_results.md)

## Traits

### Server

```rust
pub trait Server: 'static {
    fn retired_begin(
        self: Rc<Self>,
        _: RetiredBeginParams,
        _: RetiredBeginResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn execute(
        self: Rc<Self>,
        _: ExecuteParams,
        _: ExecuteResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
}
```

#### Server::retired_begin

```rust
fn retired_begin(
    self: Rc<Self>,
    _: RetiredBeginParams,
    _: RetiredBeginResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::execute

```rust
fn execute(
    self: Rc<Self>,
    _: ExecuteParams,
    _: ExecuteResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

## Structs

### Client

```rust
pub struct Client {
    pub client: Client,
}
```

#### Client::retired_begin_request

```rust
pub fn retired_begin_request(&self) -> Request<Owned, Owned>
```

#### Client::retired_begin_request_with_size_hint

```rust
pub fn retired_begin_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::execute_request

```rust
pub fn execute_request(&self) -> Request<Owned, Owned>
```

#### Client::execute_request_with_size_hint

```rust
pub fn execute_request_with_size_hint(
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

### RetiredBeginParams

```rust
pub type RetiredBeginParams = Params<Owned>;
```

### RetiredBeginResults

```rust
pub type RetiredBeginResults = Results<Owned>;
```

### ExecuteParams

```rust
pub type ExecuteParams = Params<Owned>;
```

### ExecuteResults

```rust
pub type ExecuteResults = Results<Owned>;
```
