# bookclerk_plugin_observability_store::pages

Checks the page headers of a Parquet file before it is decoded.

The Parquet reader reserves each compressed page's declared
`uncompressed_page_size` before it reads the page, so a few bytes that
declare a 2 GiB page would make it reserve 2 GiB. Files reach the store
from its bucket and from other replicas (`extraRows`), so every page
header is read here first (sans-IO, over the file's bytes) and a file
with a row group whose pages declare more than the caller may hold is
refused before the reader runs.

Page headers are Thrift structs in the compact protocol; only the three
leading `PageHeader` fields matter here (`type`, `uncompressed_page_size`
and `compressed_page_size`), and every other field is skipped by its
wire type.

| Item | Kind | Summary |
| --- | --- | --- |
| [`DeclaredPages`](#declaredpages) | struct | What the page headers of a file declare. |
| [`PageError`](#pageerror) | enum | Why a file's pages were refused. |
| [`check_pages`](#check_pages) | function | Reads the page headers of the row groups `row_groups` of `file` (described by `metadata`) and checks that each page declares at most `MAX_PAGE_BYTES` and the pages of each row group together at most `budget` bytes decoded. The reader decodes one row group at a time, so a file may declare more than `budget` in all when its row groups are read one after another (the caller counts the rows it keeps). |
| [`MAX_PAGE_BYTES`](#max_page_bytes) | constant | Largest one page may declare decoded, in bytes. The store's own writer keeps pages near 1 MiB; a single long value can make one larger. |

## Structs

### DeclaredPages

```rust
pub struct DeclaredPages {
    pub total_bytes: usize,
    pub row_group_bytes: usize,
    pub dictionary_bytes: usize,
}
```

What the page headers of a file declare.

**Fields**

- `total_bytes`: Decoded bytes of every checked page together.
- `row_group_bytes`: Decoded bytes of the pages of the largest checked row group: the
  reader decodes one row group at a time, so this is what one read
  may reserve at once.
- `dictionary_bytes`: Decoded bytes of the dictionary pages of the row group with the
  most (0 when none): every row of a batch may repeat the largest
  value of each column, so one row can cost up to this much.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

## Enums

### PageError

```rust
pub enum PageError {
    Malformed(&'static str),
    PageTooLarge(usize),
    TooLarge(usize),
}
```

Why a file's pages were refused.

**Variants**

- `Malformed`: A column chunk or page header lies outside the file or does not
  parse; names the part.
- `PageTooLarge`: One page declares this many bytes decoded, more than
  [`MAX_PAGE_BYTES`](#max_page_bytes).
- `TooLarge`: The pages of one row group together declare this many bytes
  decoded, more than the caller may hold.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Functions

### check_pages

```rust
pub fn check_pages(
    file: &[u8],
    metadata: &ParquetMetaData,
    row_groups: &[usize],
    budget: usize,
) -> Result<DeclaredPages, PageError>
```

Reads the page headers of the row groups `row_groups` of `file`
(described by `metadata`) and checks that each page declares at most
[`MAX_PAGE_BYTES`](#max_page_bytes) and the pages of each row group together at most
`budget` bytes decoded. The reader decodes one row group at a time, so
a file may declare more than `budget` in all when its row groups are
read one after another (the caller counts the rows it keeps).

#### Errors

[`PageError`](#pageerror) for a row group that does not exist, a column chunk
outside the file, a header that does not parse, a page larger than its
chunk, or declared sizes past the caps.

## Constants

### MAX_PAGE_BYTES

```rust
pub const MAX_PAGE_BYTES: usize = _;
```

Largest one page may declare decoded, in bytes. The store's own writer
keeps pages near 1 MiB; a single long value can make one larger.
