# bookclerk_plugin_abi_wire::plugin_capnp::library

| Item | Kind | Summary |
| --- | --- | --- |
| [`Server`](#server) | trait |  |
| [`Client`](#client) | struct |  |
| [`Owned`](#owned) | struct |  |
| [`ServerDispatch`](#serverdispatch) | struct |  |
| [`SearchParams`](#searchparams) | type alias |  |
| [`SearchResults`](#searchresults) | type alias |  |
| [`GetParams`](#getparams) | type alias |  |
| [`GetResults`](#getresults) | type alias |  |
| [`NamesParams`](#namesparams) | type alias |  |
| [`NamesResults`](#namesresults) | type alias |  |
| [`DownloadsParams`](#downloadsparams) | type alias |  |
| [`DownloadsResults`](#downloadsresults) | type alias |  |
| [`RequestDownloadParams`](#requestdownloadparams) | type alias |  |
| [`RequestDownloadResults`](#requestdownloadresults) | type alias |  |
| [`HoldingsParams`](#holdingsparams) | type alias |  |
| [`HoldingsResults`](#holdingsresults) | type alias |  |
| [`FingerprintsParams`](#fingerprintsparams) | type alias |  |
| [`FingerprintsResults`](#fingerprintsresults) | type alias |  |
| [`FingerprintParams`](#fingerprintparams) | type alias |  |
| [`FingerprintResults`](#fingerprintresults) | type alias |  |
| [`ListingsParams`](#listingsparams) | type alias |  |
| [`ListingsResults`](#listingsresults) | type alias |  |

## Modules

- [`search_params`](search_params.md)
- [`search_results`](search_results.md)
- [`get_params`](get_params.md)
- [`get_results`](get_results.md)
- [`names_params`](names_params.md)
- [`names_results`](names_results.md)
- [`downloads_params`](downloads_params.md)
- [`downloads_results`](downloads_results.md)
- [`request_download_params`](request_download_params.md)
- [`request_download_results`](request_download_results.md)
- [`holdings_params`](holdings_params.md)
- [`holdings_results`](holdings_results.md)
- [`fingerprints_params`](fingerprints_params.md)
- [`fingerprints_results`](fingerprints_results.md)
- [`fingerprint_params`](fingerprint_params.md)
- [`fingerprint_results`](fingerprint_results.md)
- [`listings_params`](listings_params.md)
- [`listings_results`](listings_results.md)

## Traits

### Server

```rust
pub trait Server: 'static {
    fn search(
        self: Rc<Self>,
        _: SearchParams,
        _: SearchResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn get(
        self: Rc<Self>,
        _: GetParams,
        _: GetResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn names(
        self: Rc<Self>,
        _: NamesParams,
        _: NamesResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn downloads(
        self: Rc<Self>,
        _: DownloadsParams,
        _: DownloadsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn request_download(
        self: Rc<Self>,
        _: RequestDownloadParams,
        _: RequestDownloadResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn holdings(
        self: Rc<Self>,
        _: HoldingsParams,
        _: HoldingsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn fingerprints(
        self: Rc<Self>,
        _: FingerprintsParams,
        _: FingerprintsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn fingerprint(
        self: Rc<Self>,
        _: FingerprintParams,
        _: FingerprintResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn listings(
        self: Rc<Self>,
        _: ListingsParams,
        _: ListingsResults,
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

#### Server::get

```rust
fn get(
    self: Rc<Self>,
    _: GetParams,
    _: GetResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::names

```rust
fn names(
    self: Rc<Self>,
    _: NamesParams,
    _: NamesResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::downloads

```rust
fn downloads(
    self: Rc<Self>,
    _: DownloadsParams,
    _: DownloadsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::request_download

```rust
fn request_download(
    self: Rc<Self>,
    _: RequestDownloadParams,
    _: RequestDownloadResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::holdings

```rust
fn holdings(
    self: Rc<Self>,
    _: HoldingsParams,
    _: HoldingsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::fingerprints

```rust
fn fingerprints(
    self: Rc<Self>,
    _: FingerprintsParams,
    _: FingerprintsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::fingerprint

```rust
fn fingerprint(
    self: Rc<Self>,
    _: FingerprintParams,
    _: FingerprintResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::listings

```rust
fn listings(
    self: Rc<Self>,
    _: ListingsParams,
    _: ListingsResults,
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

#### Client::get_request

```rust
pub fn get_request(&self) -> Request<Owned, Owned>
```

#### Client::get_request_with_size_hint

```rust
pub fn get_request_with_size_hint(&self, size_hint: MessageSize) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::names_request

```rust
pub fn names_request(&self) -> Request<Owned, Owned>
```

#### Client::names_request_with_size_hint

```rust
pub fn names_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::downloads_request

```rust
pub fn downloads_request(&self) -> Request<Owned, Owned>
```

#### Client::downloads_request_with_size_hint

```rust
pub fn downloads_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::request_download_request

```rust
pub fn request_download_request(&self) -> Request<Owned, Owned>
```

#### Client::request_download_request_with_size_hint

```rust
pub fn request_download_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::holdings_request

```rust
pub fn holdings_request(&self) -> Request<Owned, Owned>
```

#### Client::holdings_request_with_size_hint

```rust
pub fn holdings_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::fingerprints_request

```rust
pub fn fingerprints_request(&self) -> Request<Owned, Owned>
```

#### Client::fingerprints_request_with_size_hint

```rust
pub fn fingerprints_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::fingerprint_request

```rust
pub fn fingerprint_request(&self) -> Request<Owned, Owned>
```

#### Client::fingerprint_request_with_size_hint

```rust
pub fn fingerprint_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::listings_request

```rust
pub fn listings_request(&self) -> Request<Owned, Owned>
```

#### Client::listings_request_with_size_hint

```rust
pub fn listings_request_with_size_hint(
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

### GetParams

```rust
pub type GetParams = Params<Owned>;
```

### GetResults

```rust
pub type GetResults = Results<Owned>;
```

### NamesParams

```rust
pub type NamesParams = Params<Owned>;
```

### NamesResults

```rust
pub type NamesResults = Results<Owned>;
```

### DownloadsParams

```rust
pub type DownloadsParams = Params<Owned>;
```

### DownloadsResults

```rust
pub type DownloadsResults = Results<Owned>;
```

### RequestDownloadParams

```rust
pub type RequestDownloadParams = Params<Owned>;
```

### RequestDownloadResults

```rust
pub type RequestDownloadResults = Results<Owned>;
```

### HoldingsParams

```rust
pub type HoldingsParams = Params<Owned>;
```

### HoldingsResults

```rust
pub type HoldingsResults = Results<Owned>;
```

### FingerprintsParams

```rust
pub type FingerprintsParams = Params<Owned>;
```

### FingerprintsResults

```rust
pub type FingerprintsResults = Results<Owned>;
```

### FingerprintParams

```rust
pub type FingerprintParams = Params<Owned>;
```

### FingerprintResults

```rust
pub type FingerprintResults = Results<Owned>;
```

### ListingsParams

```rust
pub type ListingsParams = Params<Owned>;
```

### ListingsResults

```rust
pub type ListingsResults = Results<Owned>;
```
