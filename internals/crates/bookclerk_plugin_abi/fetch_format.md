# bookclerk_plugin_abi::fetch_format

The host's rules for naming a streamed file's format from what the guest
sent.

A storefront's `fetchTitle` reply may give each file a `contentType`, and
the file's own first bytes come from the guest too. The host drain names
a drained file with the extension [`extension_for`](#extension_for) gives its content
type, or, when that names no format, the one [`sniff_extension`](#sniff_extension) reads
from its first [`SNIFF_HEAD_BYTES`](#sniff_head_bytes) bytes. Acquire then reads the file's
format from that extension. Both are sans-IO, so the `fetch_format` fuzz
target drives the same code the drain runs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`looks_like_pdf`](#looks_like_pdf) | function | Whether a file starts like a PDF: the `%PDF-` header lies whole within its first `PDF_HEAD_BYTES`. The host keeps a `companionPdf` only when it does, so a store's error page is never stored as the book's PDF. |
| [`extension_for`](#extension_for) | function | The extension for a file the guest says is `content_type`, from a fixed list; `None` for a type the list does not hold, or none. A `companionPdf` is a `pdf` whatever the guest says: the host keeps it only when `looks_like_pdf` agrees. |
| [`sniff_extension`](#sniff_extension) | function | The extension a file's first bytes show, for a file the guest gave no known content type; `None` when they match no format on the list. |
| [`FETCHED_EXTENSIONS`](#fetched_extensions) | constant | Every extension the host names drained files with: what acquire reads a fetched file's format from. |
| [`SNIFF_HEAD_BYTES`](#sniff_head_bytes) | constant | How many of a file's first bytes `sniff_extension` looks at; bytes past it never change the answer. Room for a whole EBML header, whose `DocType` follows at most a few small elements in any muxer's output (WebM's is about 31 bytes). |
| [`PDF_HEAD_BYTES`](#pdf_head_bytes) | constant | How many of a file's first bytes `looks_like_pdf` looks at: PDF readers accept a header that starts anywhere in the first 1024. |

## Functions

### looks_like_pdf

```rust
pub fn looks_like_pdf(head: &[u8]) -> bool
```

Whether a file starts like a PDF: the `%PDF-` header lies whole within
its first [`PDF_HEAD_BYTES`](#pdf_head_bytes). The host keeps a `companionPdf` only when
it does, so a store's error page is never stored as the book's PDF.

#### Arguments

* `head` - The file's first bytes (untrusted).

### extension_for

```rust
pub fn extension_for(
    content_type: Option<&str>,
    role: FetchedFileRole,
) -> Option<&'static str>
```

The extension for a file the guest says is `content_type`, from a fixed
list; `None` for a type the list does not hold, or none. A
`companionPdf` is a `pdf` whatever the guest says: the host keeps it only
when [`looks_like_pdf`](#looks_like_pdf) agrees.

#### Arguments

* `content_type` - The guest's `contentType` (untrusted); parameters
  after `;`, surrounding whitespace and ASCII letter case are ignored.
* `role` - The file's role: MP4 audio is an `.m4b` as the whole edition
  and an `.m4a` as a part.

#### Returns

One of [`FETCHED_EXTENSIONS`](#fetched_extensions), or `None`.

### sniff_extension

```rust
pub fn sniff_extension(head: &[u8], role: FetchedFileRole) -> Option<&'static str>
```

The extension a file's first bytes show, for a file the guest gave no
known content type; `None` when they match no format on the list.

MP4 audio is named by the file's role, whatever brand it carries, as
[`extension_for`](#extension_for) names it.

#### Arguments

* `head` - The file's first bytes (untrusted); only the first
  [`SNIFF_HEAD_BYTES`](#sniff_head_bytes) are looked at.
* `role` - The file's role in the reply.

#### Returns

One of [`FETCHED_EXTENSIONS`](#fetched_extensions) other than `json` and `pdf`, or `None`.

## Constants

### FETCHED_EXTENSIONS

```rust
pub const FETCHED_EXTENSIONS: &[&str] = _;
```

Every extension the host names drained files with: what acquire reads a
fetched file's format from.

### SNIFF_HEAD_BYTES

```rust
pub const SNIFF_HEAD_BYTES: usize = 64;
```

How many of a file's first bytes [`sniff_extension`](#sniff_extension) looks at; bytes past
it never change the answer. Room for a whole EBML header, whose
`DocType` follows at most a few small elements in any muxer's output
(WebM's is about 31 bytes).

### PDF_HEAD_BYTES

```rust
pub const PDF_HEAD_BYTES: usize = 1024;
```

How many of a file's first bytes [`looks_like_pdf`](#looks_like_pdf) looks at: PDF readers
accept a header that starts anywhere in the first 1024.
