# bookclerk_workerd::granted_library

`POST /library/<op>` and `POST /discover/<op>` on the granted reverse
channel: a workerd isolate's `env.LIBRARY` and `env.DISCOVER` calls,
parsed and answered over plain byte slices.

The same grant token reaches these and the `/activity/<op>` and
`/patrons/<op>` calls of [`crate::granted_activity`](granted_activity.md); [`BindingCall`](#bindingcall) is
any of the four. Every request is checked with the same
`bookclerk_plugin_abi::library` rules the host applies again when it
serves `Library` and `Discover`. Whether the operator approved a call's
scope is the host's check. Keeping parsing sans-IO lets the
`library_route` fuzz target drive the code the bridge runs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`LibraryGrant`](#librarygrant) | struct | The host stubs behind `env.LIBRARY` and `env.DISCOVER`; the one the operator approved nothing for is absent. |
| [`BindingGrant`](#bindinggrant) | struct | The host stubs one `[bindings]` grant token reaches. |
| [`RoutePatron`](#routepatron) | struct | `POST /discover/shelves` body. |
| [`LibraryCall`](#librarycall) | enum | One checked `env.LIBRARY` or `env.DISCOVER` call, ready for the host. |
| [`LibraryReply`](#libraryreply) | enum | What the host answered one `LibraryCall` with. |
| [`BindingCall`](#bindingcall) | enum | One checked call to any of the `[bindings]` bindings. |
| [`parse_library_call`](#parse_library_call) | function | Parses and checks one call. |
| [`LIBRARY_ROUTE_PATHS`](#library_route_paths) | constant | Paths the route serves. |

## Structs

### LibraryGrant

```rust
pub struct LibraryGrant {
    pub library: Option<Rc<dyn Library>>,
    pub discover: Option<Rc<dyn Discover>>,
}
```

The host stubs behind `env.LIBRARY` and `env.DISCOVER`; the one the
operator approved nothing for is absent.

**Fields**

- `library`: Host side of `env.LIBRARY`.
- `discover`: Host side of `env.DISCOVER`.

Implements: `Clone`, `Default`

### BindingGrant

```rust
pub struct BindingGrant {
    pub activity: ActivityGrant,
    pub library: LibraryGrant,
}
```

The host stubs one `[bindings]` grant token reaches.

**Fields**

- `activity`: `env.ACTIVITY` and `env.PATRONS`.
- `library`: `env.LIBRARY` and `env.DISCOVER`.

#### BindingGrant::is_empty

```rust
pub fn is_empty(&self) -> bool
```

Whether it reaches nothing, so no token is worth minting.

Implements: `Clone`, `Default`

### RoutePatron

```rust
pub struct RoutePatron {
    pub patron_id: String,
}
```

`POST /discover/shelves` body.

**Fields**

- `patron_id`: The patron whose shelves are asked for.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Enums

### LibraryCall

```rust
pub enum LibraryCall {
    Search(BookSearch),
    Get(BookLookup),
    Names(NameQuery),
    Downloads(DownloadQuery),
    Request(DownloadAsk),
    Holdings(HoldingQuery),
    Stores(StoreSearch),
    Shelves(String),
    Shelf(ShelfQuery),
    Matches(MatchQuery),
    Fingerprints(FingerprintQuery),
    Fingerprint(FingerprintRead),
    Listings(ListingQuery),
}
```

One checked `env.LIBRARY` or `env.DISCOVER` call, ready for the host.

**Variants**

- `Search`: `Library.search`.
- `Get`: `Library.get`.
- `Names`: `Library.names`.
- `Downloads`: `Library.downloads`.
- `Request`: `Library.requestDownload`.
- `Holdings`: `Library.holdings`.
- `Stores`: `Discover.search`.
- `Shelves`: `Discover.shelves`.
- `Shelf`: `Discover.shelf`.
- `Matches`: `Discover.matches`.
- `Fingerprints`: `Library.fingerprints`.
- `Fingerprint`: `Library.fingerprint`.
- `Listings`: `Library.listings`.

Implements: `Clone`, `Debug`, `PartialEq`

### LibraryReply

```rust
pub enum LibraryReply {
    Books(BookPage),
    Book(Box<LibraryBook>),
    Names(NamePage),
    Downloads(DownloadPage),
    Asked(DownloadAsked),
    Holdings(HoldingPage),
    StoreBooks(StoreBookPage),
    Shelves(ShelfList),
    Matches(BookMatches),
    Fingerprints(FingerprintPage),
    Fingerprint(FingerprintBytes),
    Listings(ListingPage),
}
```

What the host answered one [`LibraryCall`](#librarycall) with.

**Variants**

- `Books`: A page of the library's books.
- `Book`: One book in full.
- `Names`: A page of series, people or genres.
- `Downloads`: A page of downloads.
- `Asked`: What asking for a download came to.
- `Holdings`: A page of holdings.
- `StoreBooks`: A page of books in the stores.
- `Shelves`: A patron's shelves.
- `Matches`: How books go with a patron's taste.
- `Fingerprints`: A page of fingerprinted copies.
- `Fingerprint`: Part of a fingerprint; its bytes are base64.
- `Listings`: A page of store listings.

Implements: `Clone`, `Debug`, `PartialEq`, `Serialize`

### BindingCall

```rust
pub enum BindingCall {
    Activity(ActivityCall),
    Library(LibraryCall),
}
```

One checked call to any of the `[bindings]` bindings.

**Variants**

- `Activity`: `env.ACTIVITY` or `env.PATRONS`.
- `Library`: `env.LIBRARY` or `env.DISCOVER`.

Implements: `Clone`, `Debug`, `PartialEq`

## Functions

### parse_library_call

```rust
pub fn parse_library_call(path: &str, body: &[u8]) -> Result<LibraryCall, PluginError>
```

Parses and checks one call.

#### Arguments

* `path` - Request path, one of [`LIBRARY_ROUTE_PATHS`](#library_route_paths).
* `body` - Request body bytes, already bounded by
  [`crate::granted_activity::MAX_ACTIVITY_ROUTE_BODY_BYTES`](granted_activity.md#max_activity_route_body_bytes).

#### Returns

The call, with every field within the ABI limits.

#### Errors

Returns `not_found` for a path the route does not serve, and
`invalid_params` or `invalid_cursor` for malformed JSON or a field the
ABI refuses.

## Constants

### LIBRARY_ROUTE_PATHS

```rust
pub const LIBRARY_ROUTE_PATHS: [&str; 13] = _;
```

Paths the route serves.
