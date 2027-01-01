# bookclerk_plugin_abi::library

Sans-IO checks for the `LIBRARY` and `DISCOVER` bindings.

A plugin looks up books, downloads and holdings through [`crate::Library`](README.md#library)
and the stores and a patron's shelves through [`crate::Discover`](README.md#discover). As with
[`crate::activity`](activity.md), the guest SDK applies these checks before a call
leaves and the host again before one reaches the library, and the fuzz
target drives the same code.

Whether the operator approved the scope a call needs, whether a patron
exists and what they may see are the host's checks: only it knows.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CheckedPage`](#checkedpage) | struct | One page of a lookup whose fields are well formed. |
| [`CheckedBookSearch`](#checkedbooksearch) | struct | A search of the library whose fields are well formed. |
| [`CheckedHoldingQuery`](#checkedholdingquery) | struct | A lookup of holdings whose fields are well formed. |
| [`CheckedStoreSearch`](#checkedstoresearch) | struct | A search of the stores whose fields are well formed. |
| [`CheckedShelfQuery`](#checkedshelfquery) | struct | A lookup of one shelf whose fields are well formed. |
| [`LibraryArea`](#libraryarea) | enum | The part of the library or of Discover a call is about. Each has its own consent scopes. |
| [`check_book_search`](#check_book_search) | function | Checks a search of the library. |
| [`check_book_lookup`](#check_book_lookup) | function | Checks a lookup of one book. |
| [`check_name_query`](#check_name_query) | function | Checks a lookup of names. |
| [`check_download_query`](#check_download_query) | function | Checks a lookup of downloads. |
| [`check_download_ask`](#check_download_ask) | function | Checks a request for a download. |
| [`check_holding_query`](#check_holding_query) | function | Checks a lookup of holdings. |
| [`check_fingerprint_query`](#check_fingerprint_query) | function | Checks a lookup of fingerprinted copies. |
| [`check_fingerprint_read`](#check_fingerprint_read) | function | Checks a read of one fingerprint. |
| [`is_fingerprint_digest`](#is_fingerprint_digest) | function | Whether `digest` has the form of `crate::AudioFingerprint::digest`: 64 lowercase hex digits. |
| [`check_store_search`](#check_store_search) | function | Checks a search of the stores. |
| [`check_shelf_patron`](#check_shelf_patron) | function | Checks the patron whose shelves are asked for. |
| [`check_shelf_query`](#check_shelf_query) | function | Checks a lookup of one shelf. |
| [`check_match_query`](#check_match_query) | function | Checks an ask about how books go with a patron's taste. |
| [`check_book_matches`](#check_book_matches) | function | Checks what the host answers to `asked`: one match for each book, none over 100 percent, and offers only when they were asked for. Discover links go with offers for unheld books and library links with holdings. |
| [`check_book_page`](#check_book_page) | function | Checks a page of books. |
| [`check_name_page`](#check_name_page) | function | Checks a page of names. |
| [`check_store_book_page`](#check_store_book_page) | function | Checks a page of store books. |
| [`download_matches`](#download_matches) | function | Whether a download in `state` is one `filter` asks for. |
| [`check_download_page`](#check_download_page) | function | Checks a page of downloads. |
| [`check_holding_page`](#check_holding_page) | function | Checks a page of holdings. |
| [`check_fingerprint_page`](#check_fingerprint_page) | function | Checks a page of fingerprinted copies. |
| [`check_listing_query`](#check_listing_query) | function | Checks a lookup of store listings. |
| [`check_listing_page`](#check_listing_page) | function | Checks a page of store listings. |
| [`is_public_package`](#is_public_package) | function | Whether `name` has the form of `crate::EditionListing::source_package`: a registry, then the package's name there. |
| [`check_fingerprint_bytes`](#check_fingerprint_bytes) | function | Checks the bytes a read of a fingerprint answers. |
| [`DOWNLOAD_WRITE_SCOPE`](#download_write_scope) | constant | The scope that covers asking for a download. |
| [`HOLDING_IDENTITY_SCOPE`](#holding_identity_scope) | constant | The scope that adds who has a book. |

## Structs

### CheckedPage

```rust
pub struct CheckedPage<'a> {
    pub cursor: Option<&'a str>,
    pub limit: u32,
}
```

One page of a lookup whose fields are well formed.

**Fields**

- `cursor`: Where the page before ended.
- `limit`: Most entries to answer, at least 1.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### CheckedBookSearch

```rust
pub struct CheckedBookSearch<'a> {
    pub query: Option<&'a str>,
    pub for_patron: Option<i64>,
    pub page: CheckedPage<'a>,
}
```

A search of the library whose fields are well formed.

**Fields**

- `query`: The words, trimmed; `None` walks every book.
- `for_patron`: Whose view.
- `page`: The page.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### CheckedHoldingQuery

```rust
pub struct CheckedHoldingQuery<'a> {
    pub work_id: Option<&'a str>,
    pub patron: Option<i64>,
    pub page: CheckedPage<'a>,
}
```

A lookup of holdings whose fields are well formed.

**Fields**

- `work_id`: Only holdings of this book.
- `patron`: Only what this patron has.
- `page`: The page.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### CheckedStoreSearch

```rust
pub struct CheckedStoreSearch<'a> {
    pub query: &'a str,
    pub for_patron: Option<i64>,
    pub page: CheckedPage<'a>,
}
```

A search of the stores whose fields are well formed.

**Fields**

- `query`: The words, trimmed: at least 2 bytes.
- `for_patron`: Whose view.
- `page`: The page.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### CheckedShelfQuery

```rust
pub struct CheckedShelfQuery<'a> {
    pub patron: i64,
    pub shelf_id: &'a str,
    pub page: CheckedPage<'a>,
}
```

A lookup of one shelf whose fields are well formed.

**Fields**

- `patron`: Whose shelf.
- `shelf_id`: Which shelf.
- `page`: The page.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Enums

### LibraryArea

```rust
pub enum LibraryArea {
    Books,
    Downloads,
    Holdings,
    Fingerprints,
    Listings,
    Search,
    Shelves,
    Matches,
}
```

The part of the library or of Discover a call is about. Each has its own
consent scopes.

**Variants**

- `Books`: The books the library knows, and their series and people.
- `Downloads`: Downloads.
- `Holdings`: Who has a book.
- `Fingerprints`: What the stored audio sounds like.
- `Listings`: What the stores say about the editions held.
- `Search`: Books in the stores.
- `Shelves`: What the library recommends to a patron.
- `Matches`: How books go with a patron's taste.

#### LibraryArea::LIBRARY

```rust
pub const LIBRARY: [Self; 5] = _
```

The areas of `env.LIBRARY`.

#### LibraryArea::DISCOVER

```rust
pub const DISCOVER: [Self; 3] = _
```

The areas of `env.DISCOVER`.

#### LibraryArea::key

```rust
pub fn key(self) -> &'static str
```

The area's scope without its access, such as `library.books`: also its
row under `[bindings]`, and in upper case its place on `env`.

#### LibraryArea::read_scope

```rust
pub fn read_scope(self) -> String
```

The scope that covers looking the area up.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

## Functions

### check_book_search

```rust
pub fn check_book_search(params: &BookSearch) -> Result<CheckedBookSearch<'_>>
```

Checks a search of the library.

#### Errors

`invalid_params` for text over `maxSearchTextBytes` or with control
characters, a malformed patron id, or a limit over `maxActivityPage`;
`invalid_cursor` for a malformed cursor.

### check_book_lookup

```rust
pub fn check_book_lookup(params: &BookLookup) -> Result<(BookName<'_>, Option<i64>)>
```

Checks a lookup of one book.

#### Returns

How the book is named, and whose view it is.

#### Errors

`invalid_params` for a book [`check_book`](activity.md#check_book) refuses or a malformed patron
id.

### check_name_query

```rust
pub fn check_name_query(params: &NameQuery) -> Result<(Option<i64>, CheckedPage<'_>)>
```

Checks a lookup of names.

#### Returns

Whose view it is, and the page.

#### Errors

As [`check_book_search`](#check_book_search), without its text.

### check_download_query

```rust
pub fn check_download_query(
    params: &DownloadQuery,
) -> Result<(Option<&str>, CheckedPage<'_>)>
```

Checks a lookup of downloads.

#### Returns

The one book asked about, and the page.

#### Errors

`invalid_params` for a malformed work id or a limit over
`maxActivityPage`; `invalid_cursor` for a malformed cursor.

### check_download_ask

```rust
pub fn check_download_ask(params: &DownloadAsk) -> Result<(BookName<'_>, Option<i64>)>
```

Checks a request for a download.

#### Returns

How the book is named, and the patron who asks.

#### Errors

As [`check_book_lookup`](#check_book_lookup).

### check_holding_query

```rust
pub fn check_holding_query(params: &HoldingQuery) -> Result<CheckedHoldingQuery<'_>>
```

Checks a lookup of holdings.

#### Errors

As [`check_download_query`](#check_download_query), and `invalid_params` for a malformed patron
id.

### check_fingerprint_query

```rust
pub fn check_fingerprint_query(params: &FingerprintQuery) -> Result<CheckedPage<'_>>
```

Checks a lookup of fingerprinted copies.

#### Errors

`invalid_params` for a limit over `maxActivityPage`; `invalid_cursor` for
a malformed cursor.

### check_fingerprint_read

```rust
pub fn check_fingerprint_read(params: &FingerprintRead) -> Result<()>
```

Checks a read of one fingerprint.

#### Errors

`invalid_params` for a digest that is not a lowercase hex SHA-256.

### is_fingerprint_digest

```rust
pub fn is_fingerprint_digest(digest: &str) -> bool
```

Whether `digest` has the form of [`crate::AudioFingerprint::digest`]: 64
lowercase hex digits.

### check_store_search

```rust
pub fn check_store_search(params: &StoreSearch) -> Result<CheckedStoreSearch<'_>>
```

Checks a search of the stores.

#### Errors

As [`check_book_search`](#check_book_search) with `maxStoreBookPage`, and `invalid_params` for
fewer than 2 bytes of text.

### check_shelf_patron

```rust
pub fn check_shelf_patron(patron_id: &str) -> Result<i64>
```

Checks the patron whose shelves are asked for.

#### Errors

`invalid_params` for one that is no patron's id.

### check_shelf_query

```rust
pub fn check_shelf_query(params: &ShelfQuery) -> Result<CheckedShelfQuery<'_>>
```

Checks a lookup of one shelf.

#### Errors

`invalid_params` for a malformed patron or shelf id or a limit over
`maxStoreBookPage`; `invalid_cursor` for a malformed cursor.

### check_match_query

```rust
pub fn check_match_query(params: &MatchQuery) -> Result<i64>
```

Checks an ask about how books go with a patron's taste.

#### Returns

Whose taste.

#### Errors

`invalid_params` for a malformed patron id, no books or too many, a book
without a title, a malformed ASIN or ISBN, more text than
`maxMatchTextBytes`, or a radar request for multiple books or an invalid axis count.

### check_book_matches

```rust
pub fn check_book_matches(answer: &BookMatches, asked: &MatchQuery) -> Result<()>
```

Checks what the host answers to `asked`: one match for each book, none
over 100 percent, and offers only when they were asked for. Discover
links go with offers for unheld books and library links with holdings.

#### Errors

`internal`, which is a fault of the host; nothing of the answer reaches
the plugin.

### check_book_page

```rust
pub fn check_book_page(page: &BookPage, asked: u32) -> Result<()>
```

Checks a page of books.

#### Errors

`internal` for more books than `asked`.

### check_name_page

```rust
pub fn check_name_page(page: &NamePage, asked: u32) -> Result<()>
```

Checks a page of names.

#### Errors

`internal` for more names than `asked`.

### check_store_book_page

```rust
pub fn check_store_book_page(page: &StoreBookPage, asked: u32) -> Result<()>
```

Checks a page of store books.

#### Errors

`internal` for more books than `asked`.

### download_matches

```rust
pub fn download_matches(filter: DownloadFilter, state: DownloadState) -> bool
```

Whether a download in `state` is one `filter` asks for.

### check_download_page

```rust
pub fn check_download_page(
    page: &DownloadPage,
    filter: DownloadFilter,
    asked: u32,
) -> Result<()>
```

Checks a page of downloads.

#### Errors

`internal` for more downloads than `asked`, or one `filter` leaves out.

### check_holding_page

```rust
pub fn check_holding_page(page: &HoldingPage, asked: u32, identity: bool) -> Result<()>
```

Checks a page of holdings.

#### Arguments

* `page` - The page.
* `asked` - Most holdings asked for.
* `identity` - Whether the caller may learn who has them.

#### Errors

`internal` for more holdings than `asked`, or one that names a patron
without `identity`.

### check_fingerprint_page

```rust
pub fn check_fingerprint_page(page: &FingerprintPage, asked: u32) -> Result<()>
```

Checks a page of fingerprinted copies.

#### Errors

`internal` for more copies than `asked`, or a copy without files, with
more than `maxFingerprintFiles` or with a malformed digest.

### check_listing_query

```rust
pub fn check_listing_query(params: &ListingQuery) -> Result<CheckedPage<'_>>
```

Checks a lookup of store listings.

#### Errors

`invalid_params` for a limit over `maxActivityPage`; `invalid_cursor` for
a malformed cursor.

### check_listing_page

```rust
pub fn check_listing_page(page: &ListingPage, asked: u32) -> Result<()>
```

Checks a page of store listings.

#### Errors

`internal` for more listings than `asked`, one without a title or an
edition, or one whose package is a plugin key or a path, which would say
where the library's files are.

### is_public_package

```rust
pub fn is_public_package(name: &str) -> bool
```

Whether `name` has the form of [`crate::EditionListing::source_package`]:
a registry, then the package's name there.

### check_fingerprint_bytes

```rust
pub fn check_fingerprint_bytes(answer: &FingerprintBytes, offset: u32) -> Result<()>
```

Checks the bytes a read of a fingerprint answers.

#### Arguments

* `answer` - The answer.
* `offset` - The first byte asked for.

#### Errors

`internal` for more than `maxFingerprintReadBytes`, or for bytes past the
fingerprint's own size.

## Constants

### DOWNLOAD_WRITE_SCOPE

```rust
pub const DOWNLOAD_WRITE_SCOPE: &str = "library.downloads:write";
```

The scope that covers asking for a download.

### HOLDING_IDENTITY_SCOPE

```rust
pub const HOLDING_IDENTITY_SCOPE: &str = "library.holdings.identity:read";
```

The scope that adds who has a book.
