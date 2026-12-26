# bookclerk_plugin_abi::fetch_stream

Streamed `fetchTitle` results: each fetched file travels as metadata plus
a lazy `ByteSource` body, which the host drains into its own work folder.

A storefront answers `fetchTitle` with a [`PlainFetch`](#plainfetch) whose
[`FetchedStream`](#fetchedstream)s carry a [`FetchBody`]: a reader, or a function that
opens one on the host's first pull (so a guest holds at most one open
transfer while the host drains the files in list order). On the host
side the same type wraps the guest's `ByteSource` until the drain opens
it. These types carry capabilities, so they are hand-written here rather
than generated with the rest of the typed payloads.

| Item | Kind | Summary |
| --- | --- | --- |
| [`FetchBody`](#fetchbody) | struct | The body of one fetched file. |
| [`FetchedStream`](#fetchedstream) | struct | One file of a fetched title, streamed to the host (`FetchedStream`). |
| [`PlainFetch`](#plainfetch) | struct | Plain (DRM-free) fetch result: the edition's files as streams, plus what the store says about them (`PlainFetch`). |
| [`write_plain_fetch`](#write_plain_fetch) | function | Encodes a `PlainFetch`, handing each file's body over as a capability. |
| [`read_plain_fetch`](#read_plain_fetch) | function | Decodes a `PlainFetch` received over RPC; each body wraps the guest's `ByteSource` until `FetchBody::open`. |
| [`write_fetch_title_reply`](#write_fetch_title_reply) | function | Encodes a `FetchTitleReply` union from a typed result. |
| [`read_fetch_title_reply`](#read_fetch_title_reply) | function | Decodes a `FetchTitleReply` union into a typed result. |
| [`FetchReader`](#fetchreader) | type alias | A fetched file's bytes, read from `FetchedStream::start_offset` to the end of the file. |
| [`FetchOpenFuture`](#fetchopenfuture) | type alias | The future a lazy `FetchBody` runs to open its reader. |

## Structs

### FetchBody

```rust
pub struct FetchBody(/* private */);
```

The body of one fetched file.

A guest builds it with [`FetchBody::reader`](#fetchbodyreader), [`FetchBody::bytes`](#fetchbodybytes) or
[`FetchBody::lazy`](#fetchbodylazy); the host receives the guest's `ByteSource` and opens
it with [`FetchBody::open`](#fetchbodyopen) when it drains that file.

#### FetchBody::reader

```rust
pub fn reader(reader: FetchReader) -> Self
```

A body that reads from `reader`, already open.

##### Arguments

* `reader` - The file's bytes from the stream's start offset.

##### Returns

The body.

#### FetchBody::bytes

```rust
pub fn bytes(bytes: Vec<u8>) -> Self
```

A body holding `bytes` in memory (a cover, a catalog record).

##### Arguments

* `bytes` - The whole file from the stream's start offset.

##### Returns

The body.

#### FetchBody::lazy

```rust
pub fn lazy<F, Fut>(open: F) -> Self
where
    F: FnOnce() -> Fut + 'static,
    Fut: Future<Output = Result<FetchReader>> + 'static,
```

A body that runs `open` on the host's first pull, so the transfer
starts only when the host drains this file.

##### Arguments

* `open` - Opens the file's reader (a ranged HTTP download, a
  decrypting reader); its error ends the drain of this file.

##### Returns

The body.

#### FetchBody::open

```rust
pub async fn open(self) -> Result<FetchReader>
```

Opens the body for reading.

On the host this starts pulling the guest's `ByteSource`; on a guest
(or in a test) it runs the opener.

##### Returns

The file's bytes from the stream's start offset.

##### Errors

Returns the opener's error. A failed pull of a remote body surfaces
as a read error of the returned reader, never as a clean end.

#### FetchBody::into_byte_source

```rust
pub fn into_byte_source(self) -> Client
```

The `ByteSource` capability that serves this body, opening it on the
first pull.

##### Returns

A client to hand over in a Cap'n Proto message.

Implements: `Debug`, `Default`

### FetchedStream

```rust
pub struct FetchedStream {
    pub key: String,
    pub role: FetchedFileRole,
    pub content_type: Option<String>,
    pub title: Option<String>,
    pub duration_ms: Option<u64>,
    pub size: Option<u64>,
    pub start_offset: u64,
    pub body: FetchBody,
    pub validator: Option<String>,
}
```

One file of a fetched title, streamed to the host (`FetchedStream`).

**Fields**

- `key`: Stable name of the file across attempts at the same title
  (`part-003`, `cover`): 1 to `maxFetchKeyBytes` of `[a-z0-9-]`, unique
  in the reply, never a path.
- `role`: What the file is to the edition.
- `content_type`: MIME type when the guest knows it; the host sniffs the file either way.
- `title`: Part title (disc or chapter label), for a `part`.
- `duration_ms`: Playing time of the file in milliseconds, for audio, when known.
- `size`: Total length of the file in bytes, when known.
- `start_offset`: Byte offset of the file where `body` begins: `0`, or the offset the
  host asked for in `FetchTitleParams.resume`.
- `body`: The file's bytes from `start_offset` to the end.
- `validator`: Version of the file at the store (an ETag, a Last-Modified value, or a
  guest-chosen token), echoed in the next attempt's resume entry.

Implements: `Debug`, `Default`

### PlainFetch

```rust
pub struct PlainFetch {
    pub media_kind: MediaKind,
    pub files: Vec<FetchedStream>,
    pub chapters: Vec<ChapterMarker>,
    pub pdf_url: Option<String>,
    pub refreshed_credentials: Option<Vec<u8>>,
    pub chapter_kind: ChapterKind,
    pub lead_in_cut_ms: u64,
    pub tail_cut_ms: u64,
}
```

Plain (DRM-free) fetch result: the edition's files as streams, plus what
the store says about them (`PlainFetch`).

**Fields**

- `media_kind`: Carrier of what was fetched; one of the storefront's declared
  `MediaSupport.fetches`.
- `files`: The title's files, streamed: ordered `part`s or one `whole` file,
  plus optional extras, at most `maxFetchedFiles`.
- `chapters`: Chapter markers; empty when unknown.
- `pdf_url`: Retired: hosts ignore it. A companion PDF travels as a file of the
  `companionPdf` role.
- `refreshed_credentials`: The account's credentials as the guest holds them after refreshing
  them during the fetch; `None` when nothing changed.
- `chapter_kind`: What `chapters` marks.
- `lead_in_cut_ms`: Milliseconds of the store's own timeline the guest cut from the
  start of these files (a brand intro); 0 when nothing was cut.
- `tail_cut_ms`: Milliseconds of the store's own timeline the guest cut from the end
  of these files (a brand outro); 0 when nothing was cut.

Implements: `Debug`, `Default`

## Functions

### write_plain_fetch

```rust
pub fn write_plain_fetch(b: Builder<'_>, v: PlainFetch) -> Result<()>
```

Encodes a [`PlainFetch`](#plainfetch), handing each file's body over as a capability.

#### Arguments

* `b` - The `PlainFetch` builder.
* `v` - The reply; consumed, since bodies move into the message.

#### Errors

Returns a Cap'n Proto error when a list is too long or a field cannot be
encoded.

### read_plain_fetch

```rust
pub fn read_plain_fetch(r: Reader<'_>) -> Result<PlainFetch>
```

Decodes a [`PlainFetch`](#plainfetch) received over RPC; each body wraps the guest's
`ByteSource` until [`FetchBody::open`](#fetchbodyopen).

#### Errors

Returns a Cap'n Proto error when a field is malformed.

### write_fetch_title_reply

```rust
pub fn write_fetch_title_reply(b: Builder<'_>, v: Result<PlainFetch>) -> Result<()>
```

Encodes a `FetchTitleReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_fetch_title_reply

```rust
pub fn read_fetch_title_reply(r: Reader<'_>) -> Result<Result<PlainFetch>>
```

Decodes a `FetchTitleReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the union is unset or a field is malformed.

## Type aliases

### FetchReader

```rust
pub type FetchReader = Pin<Box<dyn AsyncRead + Send>>;
```

A fetched file's bytes, read from [`FetchedStream::start_offset`](#fetchedstream) to the
end of the file.

### FetchOpenFuture

```rust
pub type FetchOpenFuture = Pin<Box<dyn Future<Output = Result<FetchReader>>>>;
```

The future a lazy [`FetchBody`](#fetchbody) runs to open its reader.
