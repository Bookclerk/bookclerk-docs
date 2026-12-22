# bookclerk_plugin_observability_store::files

Parquet files in the store's bucket: their keys, contents and ranges.

A file holds the rows of one table from one hour, written zstd
compressed, under
`<table>/<yyyy>/<mm>/<dd>/<hh>/<first>-<last>-<writer>-<seq>-<bytes>[-<level><merge>[p]].parquet`,
where `first` and `last` are the oldest and newest row times in
nanoseconds (20 digits, so keys sort by time), `writer` and `seq`
keep two processes' files apart and `bytes` is the file's length. A
merged file also names its level and `merge`, a random id of 16
hexadecimal digits, new for every attempt. A query lists only the days
it reads and skips files whose range misses it, so the store needs no
index.

No key is ever written twice: a page-out takes a new sequence number
for every file it tries to write and a merge a new id. So an object a
listing showed as short is still that object when it is deleted, never
a whole one another store has put in its place.

Buckets have no rename, so a write that stops short can leave an object
under its final key. Its listed size then differs from the length its
key names, and every store, this one after a restart included, treats
it as incomplete ([`FileName::is_complete`](#filenameis_complete)): nothing reads it, and a
merged one covers nothing.

A page-out writes raw files (no level). The hourly maintenance pass
merges one writer's files of a closed hour into one file: `c`
(compacted) keeps every row, `h` (hourly) holds metrics rolled up to one
point per series and hour. A merged file with sequence number `S`
covers every file of its writer and hour numbered `S` or lower, so a
query reads it instead of them ([`live_files`](#live_files)). A merge is first
written under its pending key (the level followed by `p`, see
[`pending_key`](#pending_key)), which is never complete, so it is read by nothing
and covers nothing; only once a fresh listing of the hour shows that it
missed no file does the store write it again under its final key. A
store that fails or stops in between leaves only a pending file, which
maintenance deletes like a short one. A later pass deletes
what it covers once a pass's listing has shown it covered for at least
[`crate::maintenance::COVERED_GRACE_NS`](maintenance.md#covered_grace_ns), after any query that listed
the old files has finished. Everything here is sans-IO.

| Item | Kind | Summary |
| --- | --- | --- |
| [`FileName`](#filename) | struct | What a file's key says about it. |
| [`HourRows`](#hourrows) | struct | One hour's rows, ready to write. |
| [`Coverage`](#coverage) | struct | Which listed files a query reads and which a merged file covers. |
| [`FileError`](#fileerror) | enum | Why a file could not be written or read. |
| [`Level`](#level) | enum | How far a file's rows were merged; later levels win a tie. |
| [`file_key`](#file_key) | function | The key of a file of `rows` written by `writer` as its `seq`th, at `level`, `bytes` long. `merge` is the id of the attempt that writes a merged file; a raw file's key does not name it. |
| [`pending_key`](#pending_key) | function | The pending key of the merged file whose final key is `key`: its level and merge id followed by `p` (`FileName::pending`). |
| [`parse_key`](#parse_key) | function | Reads a file's key; `None` for a key the store did not write. |
| [`covered_first`](#covered_first) | function | Orders two files of one writer and hour so that every file comes after all the files it covers (`covers`). |
| [`live_files`](#live_files) | function | Splits `names` into the files to read and the files merged files cover: within one writer and hour, the merged file with the highest rank (sequence number, then level, then the earliest first time, the latest last time, the length and the merge id) covers every other file ranked lower, so of two merged files with the same sequence number and level only one is read. A pending merge covers nothing (callers leave it out anyway, as incomplete). |
| [`covers`](#covers) | function | Whether `merged` covers `other`: both are of one writer, table and hour, and `merged` is a merged file that ranks higher (`live_files`). |
| [`day_prefixes`](#day_prefixes) | function | The day folders a query of `[start_ns, end_ns)` lists, oldest first. |
| [`split_by_hour`](#split_by_hour) | function | Splits batches of one table into one batch per hour, oldest first. |
| [`split_for_files`](#split_for_files) | function | Splits `batches` into the files a page-out writes: one per hour, and an hour holding more than half of `max_bytes` in memory halved by rows, again and again, until each run of rows holds at most half of it (or is a single row), so every file decodes back to well under `max_bytes` even when a few large rows sit among many small ones. |
| [`reader_page_bytes`](#reader_page_bytes) | function | The bytes every page of `file` decompresses to, read with the Parquet crate's own page reader rather than `crate::pages`: an independent count the fuzz oracle holds the page check to. `None` when the reader cannot walk the file. |
| [`declared_pages`](#declared_pages) | function | What the page headers of `file` declare, checked against `budget` the way `read_parquet` checks it against `MAX_ROW_GROUP_DECODED_BYTES` before decoding. |
| [`write_parquet`](#write_parquet) | function | Encodes one batch as a zstd-compressed Parquet file, in row groups of at most `ROW_GROUP_BYTES` of values each, measured row by row (text lengths plus fixed widths; a row larger than that gets a group of its own). |
| [`write_parquet_within`](#write_parquet_within) | function | Encodes `batches` of `table`, taken one at a time, as one Parquet file like `write_parquet`'s, giving up once the file is past `max_bytes`: after each row group, so at most `ROW_GROUP_BYTES` of values (or one larger row) are encoded past the point where the file no longer fits. |
| [`read_parquet`](#read_parquet) | function | Decodes a Parquet file of `table`, holding at most `budget` bytes of decoded rows: the page headers are checked before anything is decoded (`crate::pages`), each row group against `MAX_ROW_GROUP_DECODED_BYTES`, batches are kept small enough that one cannot pass it by much (a row of a dictionary page may repeat its largest value), and decoding stops at the first batch that passes it. `budget` is left with what remains. |
| [`read_parquet_in`](#read_parquet_in) | function | `read_parquet`, keeping only the rows whose time is in `keep` (`[start, end)` in nanoseconds; `None` keeps every row). Row groups whose time statistics lie outside `keep` are not read at all, and the page check covers only the row groups read, so a narrow query over a large file decodes only the row groups that may hold its rows. Each batch is cut to its kept rows before it counts against `budget`, so the query holds only what it keeps. What is decoded on the way (one row group's pages and one batch at a time) is bounded by the fixed `MAX_ROW_GROUP_DECODED_BYTES` instead, so a query that has little of its budget left still reads the few rows it needs from a larger group. |
| [`filter_range`](#filter_range) | function | Keeps the rows of `batch` whose time is in `[start_ns, end_ns)`. |
| [`row_count`](#row_count) | function | Rows in `batches`, for reports. |
| [`HOUR_NS`](#hour_ns) | constant | Nanoseconds in one hour. |
| [`DAY_NS`](#day_ns) | constant | Nanoseconds in one day. |
| [`ROW_GROUP_BYTES`](#row_group_bytes) | constant | Decoded bytes the store aims to keep one row group of a file under, so a query that reads a few rows of a large hour decodes only the row groups that hold them, within the smallest `query_memory_mib`. |
| [`MAX_ROW_GROUP_DECODED_BYTES`](#max_row_group_decoded_bytes) | constant | Most decoded bytes the page headers of one row group may declare: room for a group of `ROW_GROUP_BYTES` whose largest row is several times that. It bounds what the reader may reserve for any one file, whatever is left of the caller's budget, which only the rows it keeps count against. |

## Structs

### FileName

```rust
pub struct FileName {
    pub table: Table,
    pub first_ns: i64,
    pub last_ns: i64,
    pub writer: u64,
    pub seq: u64,
    pub level: Level,
    pub merge: u64,
    pub bytes: u64,
    pub pending: bool,
}
```

What a file's key says about it.

**Fields**

- `table`: The table the file holds.
- `first_ns`: The oldest row time, in nanoseconds since the Unix epoch.
- `last_ns`: The newest row time, in nanoseconds since the Unix epoch.
- `writer`: The id of the store process that wrote the file.
- `seq`: The file's sequence number within its writer; a merged file takes
  the highest number it covers.
- `level`: How far its rows were merged.
- `merge`: The id of the attempt that wrote a merged file; 0 for a raw one.
- `bytes`: The file's length in bytes, as written.
- `pending`: Whether this is a merge written under its pending key, before the
  store checked that it missed no file: never complete.

#### FileName::overlaps

```rust
pub fn overlaps(&self, start_ns: i64, end_ns: i64) -> bool
```

Whether any row may fall in `[start_ns, end_ns)`.

#### FileName::hour_ns

```rust
pub fn hour_ns(&self) -> i64
```

The start of the hour the file's rows fall in, in nanoseconds.

#### FileName::is_complete

```rust
pub fn is_complete(&self, size: u64) -> bool
```

Whether an object the bucket lists at `size` bytes holds the whole
file; a short write leaves one that does not, which is read by
nothing and covers nothing. A pending merge is never complete.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### HourRows

```rust
pub struct HourRows {
    pub hour_ns: i64,
    pub first_ns: i64,
    pub last_ns: i64,
    pub batch: RecordBatch,
}
```

One hour's rows, ready to write.

**Fields**

- `hour_ns`: The start of the hour, in nanoseconds since the Unix epoch.
- `first_ns`: The oldest row time.
- `last_ns`: The newest row time.
- `batch`: The rows.

Implements: `Debug`

### Coverage

```rust
pub struct Coverage {
    pub live: Vec<usize>,
    pub covered: Vec<usize>,
}
```

Which listed files a query reads and which a merged file covers.

**Fields**

- `live`: Indexes of the files to read, in listing order.
- `covered`: Indexes of the files a merged file covers, in listing order.

Implements: `Debug`, `Default`, `Eq`, `PartialEq`

## Enums

### FileError

```rust
pub enum FileError {
    Arrow(ArrowError),
    Parquet(ParquetError),
    Schema(String),
    Pages(PageError),
    TooLarge,
}
```

Why a file could not be written or read.

**Variants**

- `Arrow`: Arrow refused the rows.
- `Parquet`: Parquet could not encode or decode the file.
- `Schema`: The file's columns are not the table's.
- `Pages`: The file's page headers are malformed or declare more than the read
  may hold.
- `TooLarge`: The rows decode to more bytes than the read may hold.

#### FileError::is_too_large

```rust
pub fn is_too_large(&self) -> bool
```

Whether the read was refused for its size rather than its bytes:
the file may be fine, only too large for what the caller may hold.

Implements: `Debug`, `Display`, `Error`, `From<ArrowError>`, `From<ParquetError>`

### Level

```rust
pub enum Level {
    Raw,
    Compacted,
    Hourly,
}
```

How far a file's rows were merged; later levels win a tie.

**Variants**

- `Raw`: Written by a page-out, as the rows arrived.
- `Compacted`: One writer's files of one hour merged, every row kept: `c`.
- `Hourly`: One writer's metric points of one hour rolled up to one point per
  series: `h`.

#### Level::suffix

```rust
pub fn suffix(self) -> Option<&'static str>
```

The key's level suffix, `None` for a raw file.

#### Level::from_suffix

```rust
pub fn from_suffix(text: &str) -> Option<Self>
```

Reads a level suffix; `None` for any other text.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

## Functions

### file_key

```rust
pub fn file_key(
    table: Table,
    rows: &HourRows,
    writer: u64,
    seq: u64,
    level: Level,
    merge: u64,
    bytes: u64,
) -> String
```

The key of a file of `rows` written by `writer` as its `seq`th, at
`level`, `bytes` long. `merge` is the id of the attempt that writes a
merged file; a raw file's key does not name it.

### pending_key

```rust
pub fn pending_key(key: &str) -> Option<String>
```

The pending key of the merged file whose final key is `key`: its level
and merge id followed by `p` ([`FileName::pending`](#filename)).

#### Returns

`None` unless `key` is the final key of a merged file.

### parse_key

```rust
pub fn parse_key(key: &str) -> Option<FileName>
```

Reads a file's key; `None` for a key the store did not write.

### covered_first

```rust
pub fn covered_first(a: &FileName, b: &FileName) -> Ordering
```

Orders two files of one writer and hour so that every file comes after
all the files it covers ([`covers`](#covers)).

### live_files

```rust
pub fn live_files(names: &[FileName]) -> Coverage
```

Splits `names` into the files to read and the files merged files
cover: within one writer and hour, the merged file with the highest
rank (sequence number, then level, then the earliest first time, the
latest last time, the length and the merge id) covers every other file ranked lower,
so of two merged files with the same sequence number and level only one
is read. A pending merge covers nothing (callers leave it out anyway,
as incomplete).

### covers

```rust
pub fn covers(merged: &FileName, other: &FileName) -> bool
```

Whether `merged` covers `other`: both are of one writer, table and hour,
and `merged` is a merged file that ranks higher ([`live_files`](#live_files)).

### day_prefixes

```rust
pub fn day_prefixes(table: Table, start_ns: i64, end_ns: i64) -> Vec<String>
```

The day folders a query of `[start_ns, end_ns)` lists, oldest first.

### split_by_hour

```rust
pub fn split_by_hour(
    table: Table,
    batches: &[RecordBatch],
) -> Result<Vec<HourRows>, FileError>
```

Splits batches of one table into one batch per hour, oldest first.

#### Errors

[`FileError::Arrow`](#fileerror) when the batches do not share the table's schema.

### split_for_files

```rust
pub fn split_for_files(
    table: Table,
    batches: &[RecordBatch],
    max_bytes: usize,
) -> Result<Vec<HourRows>, FileError>
```

Splits `batches` into the files a page-out writes: one per hour, and
an hour holding more than half of `max_bytes` in memory halved by rows,
again and again, until each run of rows holds at most half of it (or is
a single row), so every file decodes back to well under `max_bytes`
even when a few large rows sit among many small ones.

#### Errors

As [`split_by_hour`](#split_by_hour).

### reader_page_bytes

```rust
pub fn reader_page_bytes(file: &Bytes) -> Option<usize>
```

The bytes every page of `file` decompresses to, read with the Parquet
crate's own page reader rather than [`crate::pages`]: an independent
count the fuzz oracle holds the page check to. `None` when the reader
cannot walk the file.

Only call it on a file [`read_parquet`](#read_parquet) accepted: the reader allocates
what the headers declare, which that check has already bounded.

### declared_pages

```rust
pub fn declared_pages(file: &Bytes, budget: usize) -> Result<DeclaredPages, FileError>
```

What the page headers of `file` declare, checked against `budget` the
way [`read_parquet`](#read_parquet) checks it against [`MAX_ROW_GROUP_DECODED_BYTES`](#max_row_group_decoded_bytes)
before decoding.

#### Errors

[`FileError::Parquet`](#fileerror) when the footer does not parse,
[`FileError::Pages`](#fileerror) as [`crate::pages::check_pages`](pages.md#check_pages).

### write_parquet

```rust
pub fn write_parquet(batch: &RecordBatch) -> Result<Vec<u8>, FileError>
```

Encodes one batch as a zstd-compressed Parquet file, in row groups of
at most [`ROW_GROUP_BYTES`](#row_group_bytes) of values each, measured row by row (text
lengths plus fixed widths; a row larger than that gets a group of its
own).

#### Errors

[`FileError::Parquet`](#fileerror) when the writer fails.

### write_parquet_within

```rust
pub fn write_parquet_within(
    table: Table,
    batches: impl IntoIterator<Item = Result<RecordBatch, FileError>>,
    max_bytes: usize,
) -> Result<Option<Vec<u8>>, FileError>
```

Encodes `batches` of `table`, taken one at a time, as one Parquet file
like [`write_parquet`](#write_parquet)'s, giving up once the file is past `max_bytes`:
after each row group, so at most [`ROW_GROUP_BYTES`](#row_group_bytes) of values (or one
larger row) are encoded past the point where the file no longer fits.

#### Returns

The file, or `None` when it would be longer than `max_bytes`.

#### Errors

[`FileError::Parquet`](#fileerror) when the writer fails, and the first error
`batches` answers.

### read_parquet

```rust
pub fn read_parquet(
    table: Table,
    key: &str,
    bytes: Bytes,
    budget: &mut usize,
) -> Result<Vec<RecordBatch>, FileError>
```

Decodes a Parquet file of `table`, holding at most `budget` bytes of
decoded rows: the page headers are checked before anything is decoded
([`crate::pages`](pages.md)), each row group against
[`MAX_ROW_GROUP_DECODED_BYTES`](#max_row_group_decoded_bytes), batches are kept small enough that one
cannot pass it by much (a row of a dictionary page may repeat its
largest value), and decoding stops at the first batch that passes it.
`budget` is left with what remains.

The footer's column chunk ranges are checked against the file before
any page is read: the `parquet` reader panics on a negative offset or
size, and a file in the bucket is not trusted.

#### Errors

[`FileError::Parquet`](#fileerror) when the bytes are not Parquet or a column
chunk lies outside the file,
[`FileError::Schema`](#fileerror) when its columns are not the table's,
[`FileError::Pages`](#fileerror) when its page headers are malformed or declare too
much, and [`FileError::TooLarge`](#fileerror) when its rows pass `budget`.

### read_parquet_in

```rust
pub fn read_parquet_in(
    table: Table,
    key: &str,
    bytes: Bytes,
    budget: &mut usize,
    keep: Option<(i64, i64)>,
) -> Result<Vec<RecordBatch>, FileError>
```

[`read_parquet`](#read_parquet), keeping only the rows whose time is in `keep`
(`[start, end)` in nanoseconds; `None` keeps every row). Row groups
whose time statistics lie outside `keep` are not read at all, and the
page check covers only the row groups read, so a narrow query over a
large file decodes only the row groups that may hold its rows. Each
batch is cut to its kept rows before it counts against `budget`, so
the query holds only what it keeps. What is decoded on the way (one
row group's pages and one batch at a time) is bounded by the fixed
[`MAX_ROW_GROUP_DECODED_BYTES`](#max_row_group_decoded_bytes) instead, so a query that has little of
its budget left still reads the few rows it needs from a larger group.

#### Errors

As [`read_parquet`](#read_parquet), and [`FileError::Arrow`](#fileerror) when filtering fails.

### filter_range

```rust
pub fn filter_range(
    table: Table,
    batch: &RecordBatch,
    start_ns: i64,
    end_ns: i64,
) -> Result<RecordBatch, FileError>
```

Keeps the rows of `batch` whose time is in `[start_ns, end_ns)`.

#### Errors

[`FileError::Arrow`](#fileerror) when filtering fails.

### row_count

```rust
pub fn row_count(batches: &[RecordBatch]) -> usize
```

Rows in `batches`, for reports.

## Constants

### HOUR_NS

```rust
pub const HOUR_NS: i64 = 3_600_000_000_000;
```

Nanoseconds in one hour.

### DAY_NS

```rust
pub const DAY_NS: i64 = _;
```

Nanoseconds in one day.

### ROW_GROUP_BYTES

```rust
pub const ROW_GROUP_BYTES: usize = _;
```

Decoded bytes the store aims to keep one row group of a file under, so
a query that reads a few rows of a large hour decodes only the row
groups that hold them, within the smallest `query_memory_mib`.

### MAX_ROW_GROUP_DECODED_BYTES

```rust
pub const MAX_ROW_GROUP_DECODED_BYTES: usize = _;
```

Most decoded bytes the page headers of one row group may declare: room
for a group of [`ROW_GROUP_BYTES`](#row_group_bytes) whose largest row is several times
that. It bounds what the reader may reserve for any one file, whatever
is left of the caller's budget, which only the rows it keeps count
against.
