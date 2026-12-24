# bookclerk_plugin_abi_wire::plugin_capnp::metadata_provider

| Item | Kind | Summary |
| --- | --- | --- |
| [`Server`](#server) | trait |  |
| [`Client`](#client) | struct |  |
| [`Owned`](#owned) | struct |  |
| [`ServerDispatch`](#serverdispatch) | struct |  |
| [`HealthParams`](#healthparams) | type alias |  |
| [`HealthResults`](#healthresults) | type alias |  |
| [`LookupParams`](#lookupparams) | type alias |  |
| [`LookupResults`](#lookupresults) | type alias |  |
| [`SearchParams`](#searchparams) | type alias |  |
| [`SearchResults`](#searchresults) | type alias |  |
| [`ChaptersParams`](#chaptersparams) | type alias |  |
| [`ChaptersResults`](#chaptersresults) | type alias |  |
| [`EditionsParams`](#editionsparams) | type alias |  |
| [`EditionsResults`](#editionsresults) | type alias |  |
| [`PassagesParams`](#passagesparams) | type alias |  |
| [`PassagesResults`](#passagesresults) | type alias |  |
| [`PersonParams`](#personparams) | type alias |  |
| [`PersonResults`](#personresults) | type alias |  |

## Modules

- [`health_params`](health_params.md)
- [`health_results`](health_results.md)
- [`lookup_params`](lookup_params.md)
- [`lookup_results`](lookup_results.md)
- [`search_params`](search_params.md)
- [`search_results`](search_results.md)
- [`chapters_params`](chapters_params.md)
- [`chapters_results`](chapters_results.md)
- [`editions_params`](editions_params.md)
- [`editions_results`](editions_results.md)
- [`passages_params`](passages_params.md)
- [`passages_results`](passages_results.md)
- [`person_params`](person_params.md)
- [`person_results`](person_results.md)

## Traits

### Server

```rust
pub trait Server: 'static {
    fn health(
        self: Rc<Self>,
        _: HealthParams,
        _: HealthResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn lookup(
        self: Rc<Self>,
        _: LookupParams,
        _: LookupResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn search(
        self: Rc<Self>,
        _: SearchParams,
        _: SearchResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn chapters(
        self: Rc<Self>,
        _: ChaptersParams,
        _: ChaptersResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn editions(
        self: Rc<Self>,
        _: EditionsParams,
        _: EditionsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn passages(
        self: Rc<Self>,
        _: PassagesParams,
        _: PassagesResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn person(
        self: Rc<Self>,
        _: PersonParams,
        _: PersonResults,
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

#### Server::lookup

```rust
fn lookup(
    self: Rc<Self>,
    _: LookupParams,
    _: LookupResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::search

```rust
fn search(
    self: Rc<Self>,
    _: SearchParams,
    _: SearchResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::chapters

```rust
fn chapters(
    self: Rc<Self>,
    _: ChaptersParams,
    _: ChaptersResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::editions

```rust
fn editions(
    self: Rc<Self>,
    _: EditionsParams,
    _: EditionsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::passages

```rust
fn passages(
    self: Rc<Self>,
    _: PassagesParams,
    _: PassagesResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::person

```rust
fn person(
    self: Rc<Self>,
    _: PersonParams,
    _: PersonResults,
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

#### Client::lookup_request

```rust
pub fn lookup_request(&self) -> Request<Owned, Owned>
```

#### Client::lookup_request_with_size_hint

```rust
pub fn lookup_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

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

#### Client::chapters_request

```rust
pub fn chapters_request(&self) -> Request<Owned, Owned>
```

#### Client::chapters_request_with_size_hint

```rust
pub fn chapters_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::editions_request

```rust
pub fn editions_request(&self) -> Request<Owned, Owned>
```

#### Client::editions_request_with_size_hint

```rust
pub fn editions_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::passages_request

```rust
pub fn passages_request(&self) -> Request<Owned, Owned>
```

#### Client::passages_request_with_size_hint

```rust
pub fn passages_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::person_request

```rust
pub fn person_request(&self) -> Request<Owned, Owned>
```

#### Client::person_request_with_size_hint

```rust
pub fn person_request_with_size_hint(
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

### HealthParams

```rust
pub type HealthParams = Params<Owned>;
```

### HealthResults

```rust
pub type HealthResults = Results<Owned>;
```

### LookupParams

```rust
pub type LookupParams = Params<Owned>;
```

### LookupResults

```rust
pub type LookupResults = Results<Owned>;
```

### SearchParams

```rust
pub type SearchParams = Params<Owned>;
```

### SearchResults

```rust
pub type SearchResults = Results<Owned>;
```

### ChaptersParams

```rust
pub type ChaptersParams = Params<Owned>;
```

### ChaptersResults

```rust
pub type ChaptersResults = Results<Owned>;
```

### EditionsParams

```rust
pub type EditionsParams = Params<Owned>;
```

### EditionsResults

```rust
pub type EditionsResults = Results<Owned>;
```

### PassagesParams

```rust
pub type PassagesParams = Params<Owned>;
```

### PassagesResults

```rust
pub type PassagesResults = Results<Owned>;
```

### PersonParams

```rust
pub type PersonParams = Params<Owned>;
```

### PersonResults

```rust
pub type PersonResults = Results<Owned>;
```
