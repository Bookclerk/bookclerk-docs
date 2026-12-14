# bookclerk_plugin_sdk::fetch

Return `fetchTitle` files as streamed bodies from a guest scratch folder.

Audience: Rust storefront authors implementing `fetch_title`. A fetch
reply names no paths: each file is a [`FetchedStream`](../../../internals/crates/bookclerk_plugin_abi/fetch_stream.md#fetchedstream) with a stable key
and a lazy [`FetchBody`](../../../internals/crates/bookclerk_plugin_abi/fetch_stream.md#fetchbody) the host drains into its own cache, one file at a
time, in list order. Guests that must post-process a download (unzip,
decrypt, remux) do that work in a per-title [`FetchScratch`](#fetchscratch) folder under
their own `TMPDIR`, then hand each finished file back with
[`FetchScratch::file`](#fetchscratchfile). The body opens the file on the host's first pull,
starts at the host's resume offset when the file still matches, and
removes the file once the host has read it to the end.

A guest that streams straight from the network instead returns
[`FetchBody::lazy`](../../../internals/crates/bookclerk_plugin_abi/fetch_stream.md#fetchbodylazy) bodies of its own.

See `docs/plugins/abi.md` (fetchTitle) for the host side.

| Item | Kind | Summary |
| --- | --- | --- |
| [`FetchScratch`](#fetchscratch) | struct | One title's scratch folder for a `fetchTitle` call, plus the host's resume offsets. |
| [`DrainedFile`](#drainedfile) | struct | One file a test drain read (see `drain_fetch`). |
| [`DrainedFetch`](#drainedfetch) | struct | What `drain_fetch` read. |
| [`scratch_body`](#scratch_body) | function | A lazy body over a scratch file: opens it at `offset` on the first pull, removes it after the last byte. |
| [`drain_fetch`](#drain_fetch) | function | Test kit: drains a `fetch_title` reply like the host, one file at a time in list order, optionally stopping `key` after `after_bytes` bytes. |
| [`SCRATCH_ROOT_NAME`](#scratch_root_name) | constant | Name of the folder under the guest's `TMPDIR` that holds every title's scratch folder. |
| [`SCRATCH_MAX_AGE`](#scratch_max_age) | constant | How long an untouched title scratch folder survives before the next fetch removes it as abandoned. |

## Structs

### FetchScratch

```rust
pub struct FetchScratch {
    /* private fields */
}
```

One title's scratch folder for a `fetchTitle` call, plus the host's resume offsets.

#### FetchScratch::open

```rust
pub fn open(params: &FetchTitleParams) -> Result<Self>
```

Opens (creating it if needed) the scratch folder for the title in `params`.

The folder is `$TMPDIR/bookclerk-fetch/<sha-256 of the title id, 16 hex>`,
so a retried fetch of the same title finds its partial downloads again.
Sibling folders untouched for [`SCRATCH_MAX_AGE`](#scratch_max_age) are removed first.

##### Arguments

* `params` - The host's `fetchTitle` params (title id and resume list).

##### Returns

The open scratch folder.

##### Errors

Returns [`SdkError::Io`](README.md#sdkerror) when the folder cannot be created.

#### FetchScratch::open_in

```rust
pub fn open_in(tmp: &Path, params: &FetchTitleParams) -> Result<Self>
```

Like [`Self::open`](#fetchscratchopen), under `tmp` instead of the process temp folder.

##### Arguments

* `tmp` - Folder that holds [`SCRATCH_ROOT_NAME`](#scratch_root_name).
* `params` - The host's `fetchTitle` params.

##### Returns

The open scratch folder.

##### Errors

Returns [`SdkError::Io`](README.md#sdkerror) when the folder cannot be created.

#### FetchScratch::dir

```rust
pub fn dir(&self) -> &Path
```

The absolute scratch folder for this title.

#### FetchScratch::held

```rust
pub fn held(&self, key: &str) -> Option<u64>
```

Bytes of the file `key` the host already holds from an earlier attempt, if any.

#### FetchScratch::file

```rust
pub fn file(&self, key: &str, role: FetchedFileRole, path: &Path) -> Result<FetchedStream>
```

Hands back one finished file in the scratch folder as a streamed reply file.

`size` is the file's length, and the validator is the SHA-256 of its
contents (`sha256:<hex>`). When the host holds `offset` bytes of `key`
from an attempt with the same digest and `offset` is at most the
length, the body starts there (`start_offset = offset`); otherwise it
starts at 0 and the host starts the file over, so a re-download that
changed, even to the same length, is never spliced onto the old bytes. The file is opened on the first pull and removed once
read to the end; a body dropped before the end leaves the file for the
next attempt.

##### Arguments

* `key` - Stable key (`[a-z0-9-]{1,64}`), such as `part-0003` or `cover`.
* `role` - What the file is.
* `path` - The finished file, inside [`Self::dir`](#fetchscratchdir).

##### Returns

A [`FetchedStream`](../../../internals/crates/bookclerk_plugin_abi/fetch_stream.md#fetchedstream) with key, role, size, start offset and body set;
the caller fills in title, duration and content type.

##### Errors

Returns [`SdkError`](README.md#sdkerror) when `key` breaks the key rule, `path` is outside
the scratch folder, or the file cannot be read.

Implements: `Debug`

### DrainedFile

```rust
pub struct DrainedFile {
    pub key: String,
    pub role: FetchedFileRole,
    pub start_offset: u64,
    pub size: Option<u64>,
    pub validator: Option<String>,
    pub data: Vec<u8>,
}
```

One file a test drain read (see [`drain_fetch`](#drain_fetch)).

**Fields**

- `key`: The file's key.
- `role`: Its role.
- `start_offset`: Where its body began.
- `size`: Its declared total length, when given.
- `validator`: Its validator, when given.
- `data`: The bytes read, from `start_offset`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### DrainedFetch

```rust
pub struct DrainedFetch {
    pub files: Vec<DrainedFile>,
    pub cut_at: Option<String>,
    pub resume: Vec<FetchResume>,
}
```

What [`drain_fetch`](#drain_fetch) read.

**Fields**

- `files`: Files read, in order; a cut file holds only the bytes before the cut.
- `cut_at`: The key the drain was cut at, if any.
- `resume`: The resume list a host would send on the next attempt.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

## Functions

### scratch_body

```rust
pub fn scratch_body(path: PathBuf, offset: u64) -> FetchBody
```

A lazy body over a scratch file: opens it at `offset` on the first pull,
removes it after the last byte.

#### Arguments

* `path` - The file to stream.
* `offset` - Where the body starts.

#### Returns

The body.

### drain_fetch

```rust
pub async fn drain_fetch(
    fetch: PlainFetch,
    cut: Option<(&str, u64)>,
) -> Result<DrainedFetch>
```

Test kit: drains a `fetch_title` reply like the host, one file at a time
in list order, optionally stopping `key` after `after_bytes` bytes.

Matches the TypeScript SDK's `drainTestFetch` and the Python SDK's
`drain_fetch`, so storefront tests in every language exercise the same
resume path.

#### Arguments

* `fetch` - The reply the storefront built.
* `cut` - `(key, after_bytes)` to cut that file and stop the drain.

#### Returns

Every file read and the resume list for a retry.

#### Errors

Returns [`SdkError`](README.md#sdkerror) when a body fails to open or read.

## Constants

### SCRATCH_ROOT_NAME

```rust
pub const SCRATCH_ROOT_NAME: &str = "bookclerk-fetch";
```

Name of the folder under the guest's `TMPDIR` that holds every title's scratch folder.

### SCRATCH_MAX_AGE

```rust
pub const SCRATCH_MAX_AGE: Duration = _;
```

How long an untouched title scratch folder survives before the next fetch
removes it as abandoned.
