# bookclerk_plugin_abi_wire::plugin_capnp::patrons

| Item | Kind | Summary |
| --- | --- | --- |
| [`Server`](#server) | trait |  |
| [`Client`](#client) | struct |  |
| [`Owned`](#owned) | struct |  |
| [`ServerDispatch`](#serverdispatch) | struct |  |
| [`ListParams`](#listparams) | type alias |  |
| [`ListResults`](#listresults) | type alias |  |
| [`LinkUrlParams`](#linkurlparams) | type alias |  |
| [`LinkUrlResults`](#linkurlresults) | type alias |  |
| [`LinkedParams`](#linkedparams) | type alias |  |
| [`LinkedResults`](#linkedresults) | type alias |  |
| [`UnlinkParams`](#unlinkparams) | type alias |  |
| [`UnlinkResults`](#unlinkresults) | type alias |  |
| [`RedeemCodeParams`](#redeemcodeparams) | type alias |  |
| [`RedeemCodeResults`](#redeemcoderesults) | type alias |  |

## Modules

- [`list_params`](list_params.md)
- [`list_results`](list_results.md)
- [`link_url_params`](link_url_params.md)
- [`link_url_results`](link_url_results.md)
- [`linked_params`](linked_params.md)
- [`linked_results`](linked_results.md)
- [`unlink_params`](unlink_params.md)
- [`unlink_results`](unlink_results.md)
- [`redeem_code_params`](redeem_code_params.md)
- [`redeem_code_results`](redeem_code_results.md)

## Traits

### Server

```rust
pub trait Server: 'static {
    fn list(
        self: Rc<Self>,
        _: ListParams,
        _: ListResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn link_url(
        self: Rc<Self>,
        _: LinkUrlParams,
        _: LinkUrlResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn linked(
        self: Rc<Self>,
        _: LinkedParams,
        _: LinkedResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn unlink(
        self: Rc<Self>,
        _: UnlinkParams,
        _: UnlinkResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn redeem_code(
        self: Rc<Self>,
        _: RedeemCodeParams,
        _: RedeemCodeResults,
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

#### Server::link_url

```rust
fn link_url(
    self: Rc<Self>,
    _: LinkUrlParams,
    _: LinkUrlResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::linked

```rust
fn linked(
    self: Rc<Self>,
    _: LinkedParams,
    _: LinkedResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::unlink

```rust
fn unlink(
    self: Rc<Self>,
    _: UnlinkParams,
    _: UnlinkResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::redeem_code

```rust
fn redeem_code(
    self: Rc<Self>,
    _: RedeemCodeParams,
    _: RedeemCodeResults,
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

#### Client::link_url_request

```rust
pub fn link_url_request(&self) -> Request<Owned, Owned>
```

#### Client::link_url_request_with_size_hint

```rust
pub fn link_url_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::linked_request

```rust
pub fn linked_request(&self) -> Request<Owned, Owned>
```

#### Client::linked_request_with_size_hint

```rust
pub fn linked_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::unlink_request

```rust
pub fn unlink_request(&self) -> Request<Owned, Owned>
```

#### Client::unlink_request_with_size_hint

```rust
pub fn unlink_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::redeem_code_request

```rust
pub fn redeem_code_request(&self) -> Request<Owned, Owned>
```

#### Client::redeem_code_request_with_size_hint

```rust
pub fn redeem_code_request_with_size_hint(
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

### LinkUrlParams

```rust
pub type LinkUrlParams = Params<Owned>;
```

### LinkUrlResults

```rust
pub type LinkUrlResults = Results<Owned>;
```

### LinkedParams

```rust
pub type LinkedParams = Params<Owned>;
```

### LinkedResults

```rust
pub type LinkedResults = Results<Owned>;
```

### UnlinkParams

```rust
pub type UnlinkParams = Params<Owned>;
```

### UnlinkResults

```rust
pub type UnlinkResults = Results<Owned>;
```

### RedeemCodeParams

```rust
pub type RedeemCodeParams = Params<Owned>;
```

### RedeemCodeResults

```rust
pub type RedeemCodeResults = Results<Owned>;
```
