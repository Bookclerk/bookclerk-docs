# bookclerk_plugin_abi_wire::plugin_capnp::discover

| Item | Kind | Summary |
| --- | --- | --- |
| [`Server`](#server) | trait |  |
| [`Client`](#client) | struct |  |
| [`Owned`](#owned) | struct |  |
| [`ServerDispatch`](#serverdispatch) | struct |  |
| [`SearchParams`](#searchparams) | type alias |  |
| [`SearchResults`](#searchresults) | type alias |  |
| [`ShelvesParams`](#shelvesparams) | type alias |  |
| [`ShelvesResults`](#shelvesresults) | type alias |  |
| [`ShelfParams`](#shelfparams) | type alias |  |
| [`ShelfResults`](#shelfresults) | type alias |  |
| [`MatchesParams`](#matchesparams) | type alias |  |
| [`MatchesResults`](#matchesresults) | type alias |  |

## Modules

- [`search_params`](search_params.md)
- [`search_results`](search_results.md)
- [`shelves_params`](shelves_params.md)
- [`shelves_results`](shelves_results.md)
- [`shelf_params`](shelf_params.md)
- [`shelf_results`](shelf_results.md)
- [`matches_params`](matches_params.md)
- [`matches_results`](matches_results.md)

## Traits

### Server

```rust
pub trait Server: 'static {
    fn search(
        self: Rc<Self>,
        _: SearchParams,
        _: SearchResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn shelves(
        self: Rc<Self>,
        _: ShelvesParams,
        _: ShelvesResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn shelf(
        self: Rc<Self>,
        _: ShelfParams,
        _: ShelfResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn matches(
        self: Rc<Self>,
        _: MatchesParams,
        _: MatchesResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
}
```

#### Server::search

```rust
fn search(
    self: Rc<Self>,
    _: SearchParams,
    _: SearchResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::shelves

```rust
fn shelves(
    self: Rc<Self>,
    _: ShelvesParams,
    _: ShelvesResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::shelf

```rust
fn shelf(
    self: Rc<Self>,
    _: ShelfParams,
    _: ShelfResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::matches

```rust
fn matches(
    self: Rc<Self>,
    _: MatchesParams,
    _: MatchesResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

## Structs

### Client

```rust
pub struct Client {
    pub client: Client,
}
```

#### Client::search_request

```rust
pub fn search_request(&self) -> Request<Owned, Owned>
```

#### Client::search_request_with_size_hint

```rust
pub fn search_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::shelves_request

```rust
pub fn shelves_request(&self) -> Request<Owned, Owned>
```

#### Client::shelves_request_with_size_hint

```rust
pub fn shelves_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::shelf_request

```rust
pub fn shelf_request(&self) -> Request<Owned, Owned>
```

#### Client::shelf_request_with_size_hint

```rust
pub fn shelf_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::matches_request

```rust
pub fn matches_request(&self) -> Request<Owned, Owned>
```

#### Client::matches_request_with_size_hint

```rust
pub fn matches_request_with_size_hint(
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

### SearchParams

```rust
pub type SearchParams = Params<Owned>;
```

### SearchResults

```rust
pub type SearchResults = Results<Owned>;
```

### ShelvesParams

```rust
pub type ShelvesParams = Params<Owned>;
```

### ShelvesResults

```rust
pub type ShelvesResults = Results<Owned>;
```

### ShelfParams

```rust
pub type ShelfParams = Params<Owned>;
```

### ShelfResults

```rust
pub type ShelfResults = Results<Owned>;
```

### MatchesParams

```rust
pub type MatchesParams = Params<Owned>;
```

### MatchesResults

```rust
pub type MatchesResults = Results<Owned>;
```
