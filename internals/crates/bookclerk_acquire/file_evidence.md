# bookclerk_acquire::file_evidence

What a book's own files say, checked against what the acquire expected
(`docs/adr/audio-streams.md`, decision 5).

A delivered or uploaded file carries its own running time, chapters,
stream languages and cover. Each is compared with what the store
listing and the metadata providers said about the edition; the checks
together give one [`Findings`](#findings). A mismatch never fails anything:
the store is the authority on what it sold, so a mismatch only flags
the edition for an Administrator's review.

Everything here is a pure function over values the caller already
read, so the thresholds are tested without files.

| Item | Kind | Summary |
| --- | --- | --- |
| [`FilePart`](#filepart) | struct | One audio file of a book, in play order. |
| [`Mark`](#mark) | struct | One chapter as the checks compare it: its title and its start on the book's timeline, in milliseconds. |
| [`FileFacts`](#filefacts) | struct | What the book's files say about themselves. |
| [`Expected`](#expected) | struct | What the acquire expected, from the store listing and the providers. |
| [`Findings`](#findings) | struct | The verdict and the reasons for a mismatch. |
| [`StreamChapters`](#streamchapters) | struct | One stream's own chapters, from a delivered file. |
| [`file_chapters`](#file_chapters) | function | The book's chapters from its files, and the running time they were measured on. |
| [`check_evidence`](#check_evidence) | function | Compares the files with what was expected. |
| [`stream_chapters`](#stream_chapters) | function | The chapters of each language's reading in `tags`, as playback picks it (`ProbedAudioFile::stream_in`): per language, the default stream when it reads in that language, else the first reading in it. Commentary and description tracks are left out, and so is a picked stream with no list (its own, or the file-wide one it is marked as playing), or one that fails the lenient checks. |
| [`default_language`](#default_language) | function | The language of `tags`' default stream, else its first, as the file spells it. |
| [`file_chapter_claims`](#file_chapter_claims) | function | The file chapter claims one delivered copy makes, under `copy` (its source id). |
| [`delivery_source_id`](#delivery_source_id) | function | The source id a store delivery is checked and claimed under: `delivery-` and the first 32 hex digits of the SHA-256 of the store's PluginKey and its product id, so the id has a fixed length. |
| [`facts_of`](#facts_of) | function | What `parts` say, as the checks compare it. |
| [`embedded_cover_print`](#embedded_cover_print) | function | Fingerprints the first embedded cover among `records` the confined cover worker can decode, and records the fingerprint. A cover that cannot be read or decoded is passed over for the next file's. |
| [`RUNTIME_TOLERANCE_MS`](#runtime_tolerance_ms) | constant | Running times further apart than this many milliseconds, and further than `RUNTIME_TOLERANCE_PERCENT` of the expected one, disagree. |
| [`RUNTIME_TOLERANCE_PERCENT`](#runtime_tolerance_percent) | constant | Running times further apart than this share of the expected one, in percent, and further than `RUNTIME_TOLERANCE_MS`, disagree. |
| [`START_TOLERANCE_MS`](#start_tolerance_ms) | constant | A chapter start within this many milliseconds of one in the other list lands on it. |
| [`COUNT_TOLERANCE`](#count_tolerance) | constant | Chapter counts further apart than this disagree when the starts do. |
| [`COVER_DIFFERENT_ABOVE`](#cover_different_above) | constant | Cover fingerprints more than this many bits apart show different pictures (`bookclerk_cover::Likeness::Different` starts one above). |

## Structs

### FilePart

```rust
pub struct FilePart<'a> {
    pub path: &'a str,
    pub tags: Option<&'a TagRecord>,
}
```

One audio file of a book, in play order.

**Fields**

- `path`: The file's path or name; a file without chapters of its own names
  its one chapter after it.
- `tags`: What the tag reader found; `None` when the file could not be read.

Implements: `Clone`, `Copy`, `Debug`

### Mark

```rust
pub struct Mark {
    pub title: String,
    pub start_ms: u64,
}
```

One chapter as the checks compare it: its title and its start on the
book's timeline, in milliseconds.

**Fields**

- `title`: The chapter's title as its source wrote it.
- `start_ms`: Its start, in milliseconds from the start of the book.

#### Mark::new

```rust
pub fn new(title: impl Into<String>, start_ms: u64) -> Self
```

A mark from a `(title, start)` pair.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### FileFacts

```rust
pub struct FileFacts {
    pub runtime_ms: Option<u64>,
    pub chapters: Vec<Mark>,
    pub languages: Vec<Option<String>>,
}
```

What the book's files say about themselves.

**Fields**

- `runtime_ms`: The default stream's running time, in milliseconds.
- `chapters`: The chapters the files carry, on the book's timeline.
- `languages`: Each stream's language as the files spell it; `None` for a stream
  that states none.

Implements: `Clone`, `Debug`, `Default`

### Expected

```rust
pub struct Expected {
    pub runtimes_ms: Vec<u64>,
    pub chapter_lists: Vec<Vec<Mark>>,
    pub language: Option<String>,
    pub cover_distance: Option<u32>,
}
```

What the acquire expected, from the store listing and the providers.

**Fields**

- `runtimes_ms`: Running times the listing and the providers state, in
  milliseconds.
- `chapter_lists`: Chapter lists the listing and the providers state, each on its own
  source's timeline.
- `language`: The edition's language, as its expression records it.
- `cover_distance`: Bits the files' embedded cover differs from the listing's cover;
  `None` when either has none or was not fingerprinted.

Implements: `Clone`, `Debug`, `Default`

### Findings

```rust
pub struct Findings {
    pub verdict: EvidenceVerdict,
    pub reasons: Vec<MismatchReason>,
}
```

The verdict and the reasons for a mismatch.

**Fields**

- `verdict`: The verdict.
- `reasons`: Every check that disagreed, in `MismatchReason::ALL` order; empty
  unless the verdict is `Verdict::Mismatch`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### StreamChapters

```rust
pub struct StreamChapters {
    pub language: Option<String>,
    pub list: ChapterList,
    pub runtime_ms: Option<u64>,
}
```

One stream's own chapters, from a delivered file.

**Fields**

- `language`: The stream's language as the file spells it; `None` when it
  states none.
- `list`: Its chapters.
- `runtime_ms`: The stream's running time, in milliseconds, when the file states it.

Implements: `Clone`, `Debug`

## Functions

### file_chapters

```rust
pub fn file_chapters(parts: &[FilePart<'_>]) -> Option<(ChapterList, Option<u64>)>
```

The book's chapters from its files, and the running time they were
measured on.

Each file's chapters are shifted by the running time of the files
before it. A file with no chapters of its own starts one chapter named
after the file, so the list still covers the whole book once any file
carries chapters.

#### Returns

`None` when no file carries chapters, when a file other than the last
states no running time (so the files after it cannot be placed), or
when the list does not pass the chapter checks even leniently. The
running time is `None` when the last file states none.

### check_evidence

```rust
pub fn check_evidence(files: &FileFacts, expected: &Expected) -> Findings
```

Compares the files with what was expected.

Each check compares the files with every expected source and agrees
when any one source agrees, since the listing and a provider can
disagree with each other:

- running time: off by more than [`RUNTIME_TOLERANCE_PERCENT`](#runtime_tolerance_percent) and
  more than [`RUNTIME_TOLERANCE_MS`](#runtime_tolerance_ms) from every expected one;
- chapter layout: fewer than half the files' starts within
  [`START_TOLERANCE_MS`](#start_tolerance_ms) of a start in the list, and the counts more
  than [`COUNT_TOLERANCE`](#count_tolerance) apart, for every list (lists of one chapter
  are not compared);
- chapter titles: under half match in order, for every list where both
  lists have real titles (not "Chapter 1" and the like; lists of one
  chapter are not compared);
- language: no stream is in the edition's language while at least one
  stream states a language;
- cover: the embedded and listing covers are more than
  [`COVER_DIFFERENT_ABOVE`](#cover_different_above) bits apart.

### stream_chapters

```rust
pub fn stream_chapters(tags: &TagRecord) -> Vec<StreamChapters>
```

The chapters of each language's reading in `tags`, as playback picks
it (`ProbedAudioFile::stream_in`): per language, the default stream
when it reads in that language, else the first reading in it.
Commentary and description tracks are left out, and so is a picked
stream with no list (its own, or the file-wide one it is marked as
playing), or one that fails the lenient checks.

### default_language

```rust
pub fn default_language(tags: &TagRecord) -> Option<String>
```

The language of `tags`' default stream, else its first, as the file
spells it.

### file_chapter_claims

```rust
pub fn file_chapter_claims(
    copy: &str,
    wide: Option<&(ChapterList, Option<u64>)>,
    streams: &[StreamChapters],
    listed_language: Option<&str>,
    default_language: Option<&str>,
) -> Vec<ChapterClaimWrite>
```

The file chapter claims one delivered copy makes, under `copy` (its
source id).

A file whose streams carry lists of their own claims each list on the
timeline of its stream's language: the one in the edition's language
(the listing's, else the default stream's) is the edition's own, every
other is that language's. Without per-stream lists, the file-wide
list (`wide`) is the edition's own.

#### Arguments

* `copy` - The copy's source id.
* `wide` - The files' chapters as one list, and their running time.
* `streams` - The streams' own lists ([`stream_chapters`](#stream_chapters)).
* `listed_language` - The edition's language, when known.
* `default_language` - The file's default stream's language.

### delivery_source_id

```rust
pub fn delivery_source_id(plugin_key: &str, product_id: &str) -> String
```

The source id a store delivery is checked and claimed under:
`delivery-` and the first 32 hex digits of the SHA-256 of the store's
PluginKey and its product id, so the id has a fixed length.

### facts_of

```rust
pub fn facts_of(parts: &[FilePart<'_>]) -> (FileFacts, Option<(ChapterList, Option<u64>)>)
```

What `parts` say, as the checks compare it.

#### Arguments

* `parts` - The book's files in play order, with their tags.

#### Returns

The facts and the files' chapter list.

### embedded_cover_print

```rust
pub async fn embedded_cover_print(
    media: &MediaPool,
    library: &LibraryStore,
    paths: &[&Path],
    records: &[Option<TagRecord>],
) -> Option<(String, u64)>
```

Fingerprints the first embedded cover among `records` the confined
cover worker can decode, and records the fingerprint. A cover that
cannot be read or decoded is passed over for the next file's.

#### Arguments

* `media` - The media pool the cover worker runs in.
* `library` - Where the fingerprint is recorded.
* `paths` - The files `records` were read from, in the same order.
* `records` - What the tag reader found in each file.

#### Returns

The picture's SHA-256 and fingerprint; `None` when no file carries a
cover the worker can read.

## Constants

### RUNTIME_TOLERANCE_MS

```rust
pub const RUNTIME_TOLERANCE_MS: u64 = 60_000;
```

Running times further apart than this many milliseconds, and further
than [`RUNTIME_TOLERANCE_PERCENT`](#runtime_tolerance_percent) of the expected one, disagree.

### RUNTIME_TOLERANCE_PERCENT

```rust
pub const RUNTIME_TOLERANCE_PERCENT: u64 = 2;
```

Running times further apart than this share of the expected one, in
percent, and further than [`RUNTIME_TOLERANCE_MS`](#runtime_tolerance_ms), disagree.

### START_TOLERANCE_MS

```rust
pub const START_TOLERANCE_MS: u64 = 2_000;
```

A chapter start within this many milliseconds of one in the other list
lands on it.

### COUNT_TOLERANCE

```rust
pub const COUNT_TOLERANCE: usize = 2;
```

Chapter counts further apart than this disagree when the starts do.

### COVER_DIFFERENT_ABOVE

```rust
pub const COVER_DIFFERENT_ABOVE: u32 = 20;
```

Cover fingerprints more than this many bits apart show different
pictures (`bookclerk_cover::Likeness::Different` starts one above).
