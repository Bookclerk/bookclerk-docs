# bookclerkd_media::stream_views

Single-stream views of stored MP4s: one language of a file that holds
several, served to a player as a file of its own
(`docs/adr/audio-streams.md`, decision 5).

A view is a header (the file's `ftyp`, its `moov` rebuilt around one
audio track, and an `mdat` header) followed by one byte range of the
stored file, the span of that track's chunks. The confined media
worker builds the header on the first request
(`bookclerk_media::MediaPool::stream_view`); this node keeps it in
`cache/stream-views/`, keyed by the destination, the storage key, the
file's size, the digest of the edition's file rows and the track, so a
replaced file never meets an old header. Each later request reads only
the bytes it asks for: the header part from the cache, the rest from
the destination.

A cache entry is the view's range (two big-endian `u64`s: where the
media starts in the stored file and how long it is) followed by the
header. The oldest entries go once the cache passes
[`CACHE_BUDGET_BYTES`](#cache_budget_bytes).

| Item | Kind | Summary |
| --- | --- | --- |
| [`ViewKey`](#viewkey) | struct | Which view of which stored file. |
| [`CachedView`](#cachedview) | struct | A view kept in the cache, with the entry held open: a request that found it reads it to the end even when the cache is trimmed meanwhile (an open file outlives its removal on Unix, and on Windows it cannot be removed while open). |
| [`ViewFile`](#viewfile) | struct | A view read a range at a time, for the media worker: the header part from the cache, the media part from the destination. |
| [`ViewError`](#viewerror) | enum | Why a view could not be had. |
| [`cache_dir`](#cache_dir) | function | The cache directory under `files_dir`. |
| [`view_of`](#view_of) | function | The view `view` names of a stored file of `size` bytes: the kept one, or a new one the media worker builds and this node keeps. |
| [`serve_view`](#serve_view) | function | Streams `view` of the file at `key` on `destination`, whole or the one byte range a `Range` header asks for, as `crate::stored_files::serve_file` streams a whole file: the header part from the cache, the media part from the destination. |
| [`stored_size`](#stored_size) | function | The stored file's size, or the 503 a request gets when the destination does not hold it or cannot be asked. |
| [`CACHE_BUDGET_BYTES`](#cache_budget_bytes) | constant | Bytes `cache/stream-views/` may hold before the oldest views are removed. A view's header is a few MiB at most for a long book. |

## Structs

### ViewKey

```rust
pub struct ViewKey<'a> {
    pub destination: &'a str,
    pub key: &'a str,
    pub files_digest: &'a str,
    pub track: u32,
}
```

Which view of which stored file.

**Fields**

- `destination`: The destination holding the file.
- `key`: The file's storage key there.
- `files_digest`: The digest of the edition's file rows the caller authorized
  against: a changed row makes a new key.
- `track`: The audio track's `tkhd` id (the stream's `track_ref`).

Implements: `Clone`, `Copy`, `Debug`

### CachedView

```rust
pub struct CachedView {
    /* private fields */
}
```

A view kept in the cache, with the entry held open: a request that
found it reads it to the end even when the cache is trimmed meanwhile
(an open file outlives its removal on Unix, and on Windows it cannot
be removed while open).

#### CachedView::len

```rust
pub fn len(&self) -> u64
```

The view's whole length in bytes, header and media.

#### CachedView::is_empty

```rust
pub fn is_empty(&self) -> bool
```

Whether the view holds nothing (never true for a kept view).

Implements: `Clone`, `Debug`, `PartialEq`

### ViewFile

```rust
pub struct ViewFile {
    pub view: CachedView,
    pub stored: StoredFile,
}
```

A view read a range at a time, for the media worker: the header part from
the cache, the media part from the destination.

**Fields**

- `view`: The view.
- `stored`: The stored file it is a view of.

Implements: `RangeSource`

## Enums

### ViewError

```rust
pub enum ViewError {
    Unavailable(String),
    Build(MediaError),
    Io(Error),
}
```

Why a view could not be had.

**Variants**

- `Unavailable`: The destination does not hold the file or could not be read.
- `Build`: The worker could not build the view (not an MP4, no such track, no
  worker).
- `Io`: The cache could not be written.

Implements: `Debug`, `Display`, `Error`, `From<Error>`, `From<MediaError>`

## Functions

### cache_dir

```rust
pub fn cache_dir(files_dir: &Path) -> PathBuf
```

The cache directory under `files_dir`.

### view_of

```rust
pub async fn view_of(
    files_dir: &Path,
    backend: &dyn StorageBackend,
    view: ViewKey<'_>,
    size: u64,
) -> Result<CachedView, ViewError>
```

The view `view` names of a stored file of `size` bytes: the kept one,
or a new one the media worker builds and this node keeps.

#### Errors

[`ViewError::Build`](#viewerror) when the worker refuses the file or no worker
runs, [`ViewError::Io`](#viewerror) when the cache cannot be written.

### serve_view

```rust
pub async fn serve_view(
    destination: &dyn StorageBackend,
    key: &str,
    view: &CachedView,
    range: Option<&HeaderValue>,
    content_type: HeaderValue,
) -> Response
```

Streams `view` of the file at `key` on `destination`, whole or the one
byte range a `Range` header asks for, as [`crate::stored_files::serve_file`](stored_files.md#serve_file)
streams a whole file: the header part from the cache, the media part
from the destination.

#### Returns

200 or 206 with the bytes; 416 `range_not_satisfiable` with the view's
size in `Content-Range`; or 503 `unavailable` when the cache or the
destination cannot be read.

### stored_size

```rust
pub async fn stored_size(
    destination: &dyn StorageBackend,
    key: &str,
) -> Result<u64, ViewError>
```

The stored file's size, or the 503 a request gets when the
destination does not hold it or cannot be asked.

#### Errors

[`ViewError::Unavailable`](#viewerror).

## Constants

### CACHE_BUDGET_BYTES

```rust
pub const CACHE_BUDGET_BYTES: u64 = _;
```

Bytes `cache/stream-views/` may hold before the oldest views are
removed. A view's header is a few MiB at most for a long book.
