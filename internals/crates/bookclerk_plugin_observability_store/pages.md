# bookclerk_plugin_observability_store::pages

Checks the page headers of a Parquet file before it is decoded.

The Parquet reader reserves each compressed page's declared
`uncompressed_page_size` before it reads the page, so a few bytes that
declare a 2 GiB page would make it reserve 2 GiB. Files reach the store
from its bucket and from other replicas (`extraRows`), so every page
header is read here first (sans-IO, over the file's bytes) and a file
with a row group whose pages declare more than the caller may hold is
refused before the reader runs.

The headers must also describe pages the reader can decode in the order
they come: a dictionary encoded data page follows its chunk's dictionary
page, and a data page's levels are in the encoding the store writes and
lie inside the page.

What one read decodes is bounded for the file as a whole too, in bytes
([`MAX_FILE_DECODED_BYTES`](#max_file_decoded_bytes)) and rows ([`MAX_FILE_ROWS`](#max_file_rows)): a few bytes
can stand for any number of repeated rows, and rows a query then drops
never count against what it may hold.

Page headers are Thrift structs in the compact protocol; only the three
leading `PageHeader` fields (`type`, `uncompressed_page_size` and
`compressed_page_size`) and the value counts, encodings and level sizes
of the data page headers matter here, and every other field is skipped by its wire
type.

| Item | Kind | Summary |
| --- | --- | --- |
| [`DeclaredPages`](#declaredpages) | struct | What the page headers of a file declare. |
| [`PageError`](#pageerror) | enum | Why a file's pages were refused. |
| [`check_pages`](#check_pages) | function | Reads the page headers of the row groups `row_groups` of `file` (described by `metadata`) and checks that each page declares at most `MAX_PAGE_BYTES` and the pages of each row group together at most `budget` bytes decoded. The reader decodes one row group at a time, so a file may declare more than `budget` in all when its row groups are read one after another (the caller counts the rows it keeps), up to `MAX_FILE_DECODED_BYTES` and `MAX_FILE_ROWS`. |
| [`MAX_PAGE_BYTES`](#max_page_bytes) | constant | Largest one page may declare decoded, in bytes. The store's own writer keeps pages near 1 MiB; a single long value can make one larger. |
| [`MAX_FILE_DECODED_BYTES`](#max_file_decoded_bytes) | constant | Most decoded bytes the checked pages of one file may declare together: twice what the rows of the largest file the store writes take in memory (`MAX_MERGE_DECODED_BYTES`), so dictionaries and levels fit as well. |
| [`MAX_FILE_ROWS`](#max_file_rows) | constant | Most rows the checked pages of one file may declare together: every row takes at least the eight bytes of its time in memory, so the store never writes a file with more. |

## Structs

### DeclaredPages

```rust
pub struct DeclaredPages {
    pub total_bytes: usize,
    pub row_group_bytes: usize,
    pub dictionary_bytes: usize,
    pub rows: usize,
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
- `rows`: Rows of every checked row group together, each group counted by its
  column that declares the most values (no column of the store's
  tables repeats within a row).

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

## Enums

### PageError

```rust
pub enum PageError {
    Malformed(&'static str),
    PageTooLarge(usize),
    TooLarge(usize),
    FileTooLong,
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
- `FileTooLong`: The pages of the file together declare more than
  [`MAX_FILE_DECODED_BYTES`](#max_file_decoded_bytes) or [`MAX_FILE_ROWS`](#max_file_rows), which no file the
  store writes does.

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
read one after another (the caller counts the rows it keeps), up to
[`MAX_FILE_DECODED_BYTES`](#max_file_decoded_bytes) and [`MAX_FILE_ROWS`](#max_file_rows).

#### Errors

[`PageError`](#pageerror) for a row group that does not exist, a column chunk
outside the file, a header that does not parse, a page larger than its
chunk, a dictionary encoded data page with no dictionary page before it
in its chunk, levels in another encoding than the store writes or past
their page, or declared sizes past the caps.

## Constants

### MAX_PAGE_BYTES

```rust
pub const MAX_PAGE_BYTES: usize = _;
```

Largest one page may declare decoded, in bytes. The store's own writer
keeps pages near 1 MiB; a single long value can make one larger.

### MAX_FILE_DECODED_BYTES

```rust
pub const MAX_FILE_DECODED_BYTES: usize = _;
```

Most decoded bytes the checked pages of one file may declare together:
twice what the rows of the largest file the store writes take in memory
([`MAX_MERGE_DECODED_BYTES`](store.md#max_merge_decoded_bytes)), so dictionaries and levels fit as well.

### MAX_FILE_ROWS

```rust
pub const MAX_FILE_ROWS: usize = _;
```

Most rows the checked pages of one file may declare together: every row
takes at least the eight bytes of its time in memory, so the store never
writes a file with more.
