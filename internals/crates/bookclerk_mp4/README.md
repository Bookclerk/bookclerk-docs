# bookclerk_mp4

ISO-BMFF (MP4) container plumbing: read a progressive file, pick samples by
media time, and write a faststart `ftyp` + `moov` + `mdat` M4B in one pass.

## No cryptography here

[`remux_progressive`](#remux_progressive) streams payloads through a [`SampleTransform`](#sampletransform), and the
only implementation this crate ships is [`CopySamples`](#copysamples). A store that has to
turn its own ciphertext into plaintext keeps both the key and the cipher on
its side of that trait, inside its own plugin process.

That split is why two very similar remuxers used to exist: the host needed
one for clear media and the Audible plugin needed one that could decrypt
mid-copy, and neither could take on the other's dependencies. The transform
hook removes the copy without moving the boundary — see `docs/server/media.md` for
why the boundary is where it is.

| Item | Kind | Summary |
| --- | --- | --- |
| [`SampleTransform`](#sampletransform) | trait | Rewrites sample payloads as they stream from input to output. |
| [`BrandDurations`](#branddurations) | struct | Brand intro/outro durations from Audible `chapter_info`. |
| [`AudioTrack`](#audiotrack) | struct | Parsed audio track summary (timescale, samples, codec). |
| [`ChapterTrack`](#chaptertrack) | struct | A chapter `text` track: one title per sample, each lasting as long as its chapter. |
| [`Mp4File`](#mp4file) | struct | Parsed progressive (non-fragmented) MP4 relevant to remux. |
| [`Mp4aConfig`](#mp4aconfig) | struct | Clear AAC (`mp4a`) decoder config extracted from a progressive MP4/M4A/M4B. |
| [`MoovLocation`](#moovlocation) | struct | Where a file's `moov` sits. |
| [`SampleReader`](#samplereader) | struct | Reads sample payloads by absolute file offset, buffered. |
| [`CopySamples`](#copysamples) | struct | Copies every sample through untouched. |
| [`ProgressiveWriteInput`](#progressivewriteinput) | struct | Inputs for writing a progressive faststart M4B (ftyp + moov + mdat) in one pass. |
| [`RemuxOptions`](#remuxoptions) | struct | Options controlling sample-copy remux (trim window, etc.). |
| [`TrimRange`](#trimrange) | struct | Optional media-time trim window in milliseconds (absolute, pre-rebase). |
| [`ChunkMapEntry`](#chunkmapentry) | struct | One run from the sample-to-chunk (`stsc`) table. |
| [`SampleInfo`](#sampleinfo) | struct | One audio sample, located and timed. |
| [`StreamView`](#streamview) | struct | The single-stream view of one audio track. |
| [`TopLevelBox`](#toplevelbox) | struct | One top-level box of a file, as its header states it. |
| [`Mp4Error`](#mp4error) | enum | Errors from MP4 parse, remux, and in-place patch operations. |
| [`SampleEntryKind`](#sampleentrykind) | enum | Codec or encryption FourCC found in the track's sample description. |
| [`brand_durations_from_chapter_info`](#brand_durations_from_chapter_info) | function | Read brand intro/outro durations from chapter_info JSON. |
| [`brand_trim_range`](#brand_trim_range) | function | Build a media trim window that drops Audible branding audio. |
| [`rebase_chapters_after_brand_trim`](#rebase_chapters_after_brand_trim) | function | Adjust flat chapter start offsets after brand trim so cues/metadata stay aligned. |
| [`runtime_length_ms_from_chapter_info`](#runtime_length_ms_from_chapter_info) | function | Read `runtime_length_ms` / `runtimeLengthMs` from chapter_info JSON. |
| [`extract_mp4a_config`](#extract_mp4a_config) | function | Read sample-rate / channel count / ASC from a clear `mp4a` sample entry. |
| [`parse_mp4`](#parse_mp4) | function | Parses top-level boxes and the primary audio track from an MP4/M4A/M4B file. |
| [`sample_entry_bytes`](#sample_entry_bytes) | function | The audio track's whole sample entry box (size, type and body, its codec configuration box included), as `stsd` holds it, so another file can describe the same samples without decoding them. |
| [`track_duration_ms`](#track_duration_ms) | function | Absolute duration of the audio track in milliseconds. |
| [`pad_moov_to`](#pad_moov_to) | function | Grow `moov` to exactly `total` bytes by appending a `free` child. |
| [`read_moov`](#read_moov) | function | Read a file's `moov`, and note where it sits. |
| [`shift_chunk_offsets`](#shift_chunk_offsets) | function | Move every chunk offset in `moov` past `above` by `delta` bytes. |
| [`strip_trailing_free`](#strip_trailing_free) | function | Drop a `moov`'s trailing `free` child, if it has one. |
| [`top_level_boxes`](#top_level_boxes) | function | Every box at the top level, in file order. |
| [`write_moov_in_place`](#write_moov_in_place) | function | Write `moov` back where the old one was, padding it to the same length. |
| [`remux_progressive`](#remux_progressive) | function | Copy (and optionally trim) a progressive MP4 into a faststart M4B, passing every payload through `transform`. |
| [`remux_progressive_in_place`](#remux_progressive_in_place) | function | `remux_progressive` that uses the input up, so the title is never on disk twice: the input's own file becomes the output. |
| [`write_progressive_m4b`](#write_progressive_m4b) | function | Write a progressive faststart M4B by streaming one sample at a time. |
| [`write_progressive_m4b_in_place`](#write_progressive_m4b_in_place) | function | `write_progressive_m4b` that uses `source` up, as `remux_progressive_in_place` does: the samples are moved to their places inside `source` and the file is renamed to `output`. |
| [`build_samples`](#build_samples) | function | Builds a flat sample table from `stts` / `stsc` / `stsz` / `stco` (or `co64`). |
| [`select_samples_by_ms`](#select_samples_by_ms) | function | Indices of the samples whose media time overlaps `[start_ms, end_ms)`. |
| [`stream_view`](#stream_view) | function | Builds the single-stream view of the audio track `track_id`. |
| [`Result`](#result) | type alias | Result alias for this crate's error type. |
| [`MAX_AUDIO_TRACKS`](#max_audio_tracks) | constant | The most audio tracks `parse_mp4` reads from one file, the first included; later ones are ignored. Matches the tag reader's stream cap, so a remux keeps every stream the library recorded. |
| [`MAX_CHAPTER_SAMPLES`](#max_chapter_samples) | constant | The most samples (chapters) `parse_mp4` reads from one chapter track; a track with more is left out. Matches the tag reader's chapter cap. |
| [`MAX_CHAPTER_SAMPLE_BYTES`](#max_chapter_sample_bytes) | constant | The largest chapter title sample `parse_mp4` takes, in bytes; a track with a larger one is left out. Matches the tag reader's cap. |
| [`RESERVED_MOOV_SLACK`](#reserved_moov_slack) | constant | Slack every `moov` this crate writes carries, as a trailing `free` child. |
| [`MAX_TOP_LEVEL_BOXES`](#max_top_level_boxes) | constant | Most top-level boxes `TopLevelBox::parse` callers should walk before giving up on finding `moov`. |
| [`TOP_LEVEL_HEADER_BYTES`](#top_level_header_bytes) | constant | Bytes a caller reads at a top-level box's start to know its kind and size: a 64-bit size takes 16. |

## Modules

- [`boxutil`](boxutil.md): Low-level big-endian readers and MP4 box walking.
- [`edit`](edit.md): Editing a `moov` that is already in memory: find a box, replace a child, and keep every enclosing size field consistent.
- [`fixture`](fixture.md): Synthetic progressive MP4 files for tests.

## Traits

### SampleTransform

```rust
pub trait SampleTransform {
    fn retain(&mut self, track: usize, kept: &[usize]) -> Result<()>;
    fn sample(&mut self, track: usize, index: usize, payload: &mut [u8]) -> Result<()>;
}
```

Rewrites sample payloads as they stream from input to output.

The remuxer moves bytes and rebuilds tables; it never inspects a payload.
A caller that has to turn its own ciphertext into plaintext keeps the key and
the cipher on its side of this trait, which is how store plugins decrypt
their downloads without any of that living here. [`CopySamples`](#copysamples) is the only
implementation in this crate.

Every audio track of the input is kept, so each call names its track: the
track's position among the input's audio tracks, `0` for
[`crate::Mp4File::audio`](#mp4file) and `n` for `more_audio[n - 1]`.

#### SampleTransform::retain

```rust
fn retain(&mut self, track: usize, kept: &[usize]) -> Result<()>
```

The original sample indices of `track` kept by the trim, in output order.

Called once per kept track before any payload, so a transform holding
per-sample state (a table of initialization vectors, say) can narrow it
to the same selection and then index it by output position. A track
the trim leaves empty is dropped without a call.

##### Arguments

* `track` - The track's position among the input's audio tracks.
* `kept` - The track's original sample indices that are written.

##### Errors

A transform that cannot handle `track` (no key for it, say) refuses
here, before any byte is written.

#### SampleTransform::sample

```rust
fn sample(&mut self, track: usize, index: usize, payload: &mut [u8]) -> Result<()>
```

Rewrite output sample `index` of `track` in place. The length must not
change. Each sample is handed over exactly once, in output order by
[`remux_progressive`](#remux_progressive) and in any order by
[`remux_progressive_in_place`](#remux_progressive_in_place).

##### Arguments

* `track` - The track's position among the input's audio tracks.
* `index` - The sample's position in the track's output.
* `payload` - The sample's bytes.

##### Errors

Returns an error when the operation fails.

Implemented by: `CopySamples`

## Structs

### BrandDurations

```rust
pub struct BrandDurations {
    pub intro_ms: u64,
    pub outro_ms: u64,
}
```

Brand intro/outro durations from Audible `chapter_info`.

**Fields**

- `intro_ms`: Brand intro (pre-roll) duration in milliseconds.
- `outro_ms`: Brand outro (post-roll) duration in milliseconds.

#### BrandDurations::is_empty

```rust
pub fn is_empty(self) -> bool
```

True when both intro and outro are zero (nothing to trim).

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

### AudioTrack

```rust
pub struct AudioTrack {
    pub trak: BoxHeader,
    pub track_id: Option<u32>,
    pub enabled: bool,
    pub chapter_track: Option<u32>,
    pub timescale: u32,
    pub duration: u64,
    pub sample_entry_kind: SampleEntryKind,
    pub sample_entry_type_offset: u64,
    pub samples: Vec<SampleInfo>,
}
```

Parsed audio track summary (timescale, samples, codec).

**Fields**

- `trak`: ISO-BMFF `trak` (track) FourCC.
- `track_id`: The track's id from `tkhd`, which other boxes and readers name it
  by (the tag reader's `track_ref`); `None` when the track has no
  readable `tkhd`.
- `enabled`: Whether `tkhd` marks the track enabled, so a player that is told
  nothing else plays it; false when it has no readable `tkhd`.
- `chapter_track`: The id of the chapter track this one names by `tref`/`chap`: the first
  named that is among [`Mp4File::chapter_tracks`](#mp4file).
- `timescale`: Media timescale (ticks per second) for this track.
- `duration`: Track duration in media timescale ticks.
- `sample_entry_kind`: Codec or encryption FourCC found in the track's sample description.
- `sample_entry_type_offset`: Absolute file offset of the 4-byte sample-entry type inside stsd.
- `samples`: Decoded sample table (offsets, sizes, durations) for this track.

Implements: `Debug`

### ChapterTrack

```rust
pub struct ChapterTrack {
    pub track_id: u32,
    pub timescale: u32,
    pub sample_entry_type_offset: u64,
    pub samples: Vec<SampleInfo>,
}
```

A chapter `text` track: one title per sample, each lasting as long as its
chapter.

**Fields**

- `track_id`: The track's id from `tkhd`, which `tref`/`chap` names it by; never 0,
  and never the id of an audio track.
- `timescale`: Media timescale (ticks per second) for this track; never 0.
- `sample_entry_type_offset`: Absolute file offset of the 4-byte sample-entry type inside `stsd`.
- `samples`: The titles' places and times, at most [`MAX_CHAPTER_SAMPLES`](#max_chapter_samples) of at
  most [`MAX_CHAPTER_SAMPLE_BYTES`](#max_chapter_sample_bytes) each, all inside the file and
  outside its `moov`.

Implements: `Debug`

### Mp4File

```rust
pub struct Mp4File {
    pub path: PathBuf,
    pub file_size: u64,
    pub ftyp: BoxHeader,
    pub moov: BoxHeader,
    pub mdat: BoxHeader,
    pub major_brand: FourCC,
    pub compatible_brands: Vec<FourCC>,
    pub mvhd_timescale: u32,
    pub mvhd_duration: u64,
    pub audio: AudioTrack,
    pub more_audio: Vec<AudioTrack>,
    pub chapter_tracks: Vec<ChapterTrack>,
    pub moov_bytes: Vec<u8>,
    pub ftyp_bytes: Vec<u8>,
}
```

Parsed progressive (non-fragmented) MP4 relevant to remux.

**Fields**

- `path`: Absolute path to the MP4 file that was parsed.
- `file_size`: Total file size in bytes.
- `ftyp`: ISO-BMFF `ftyp` (file type) FourCC.
- `moov`: ISO-BMFF `moov` (movie metadata) FourCC.
- `mdat`: ISO-BMFF `mdat` (media data) FourCC.
- `major_brand`: Primary brand FourCC from `ftyp` (e.g. `M4A `, `isom`).
- `compatible_brands`: Compatible brand FourCCs advertised in `ftyp`.
- `mvhd_timescale`: Movie-header timescale (ticks per second).
- `mvhd_duration`: Movie-header duration in [`Self::mvhd_timescale`](#mp4file) ticks.
- `audio`: The first audio track in `moov`, which every single-stream reader
  (decode, packaging, chapter timing) works on.
- `more_audio`: The audio tracks after [`Self::audio`](#mp4file), in `moov` order: another
  language or another quality of the same recording. A track that does
  not parse is left out here (a remux then drops it), and at most
  [`MAX_AUDIO_TRACKS`](#max_audio_tracks) tracks are read in all.
- `chapter_tracks`: The chapter `text` tracks the audio tracks name
  ([`AudioTrack::chapter_track`](#audiotrack)), in `moov` order. Read only for a
  file of several audio tracks, whose languages may each follow a
  timeline of their own; a remux of one track writes its chapters
  again from the caller's list.
- `moov_bytes`: Raw moov bytes (including header) — used when rewriting with patched stsd.
- `ftyp_bytes`: Raw `ftyp` box bytes (including header) for remux / patch.

Implements: `Debug`

### Mp4aConfig

```rust
pub struct Mp4aConfig {
    pub sample_rate: u32,
    pub channels: u16,
    pub asc: Vec<u8>,
}
```

Clear AAC (`mp4a`) decoder config extracted from a progressive MP4/M4A/M4B.

**Fields**

- `sample_rate`: Audio sample rate in Hz from the sample entry.
- `channels`: Channel count from the sample entry.
- `asc`: AudioSpecificConfig from `esds` DecoderSpecificInfo.

Implements: `Clone`, `Debug`

### MoovLocation

```rust
pub struct MoovLocation {
    pub start: u64,
    pub len: u64,
    pub is_last: bool,
}
```

Where a file's `moov` sits.

**Fields**

- `start`: Byte offset of this box or region within the file.
- `len`: Total box length, `free` padding included.
- `is_last`: Whether `moov` is the last box in the file, in which case it can grow
  past its slack for the price of an append.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### SampleReader

```rust
pub struct SampleReader {
    /* private fields */
}
```

Reads sample payloads by absolute file offset, buffered.

Samples sit in track order in a progressive `mdat`, so consecutive reads are
usually already in place, and otherwise a short hop ahead. Both cases are
served out of the buffer; only a jump past it costs a real seek. Reading in
some other order still works, just without the benefit.

#### SampleReader::open

```rust
pub fn open(path: &Path) -> Result<Self>
```

Opens `path` for buffered sample reads.

##### Arguments

* `path` - Filesystem path to a progressive MP4/M4A/M4B.

##### Returns

Reader positioned at byte 0.

##### Errors

Returns [`crate::Mp4Error::Io`](#mp4error) when the file cannot be opened.

#### SampleReader::new

```rust
pub fn new(file: File) -> Self
```

Wraps an already-opened file with a buffered sample reader.

##### Arguments

* `file` - Seekable file handle positioned anywhere (reader seeks per sample).

##### Returns

Buffered reader ready for [`Self::read_sample`](#samplereaderread_sample).

#### SampleReader::read_sample

```rust
pub fn read_sample(&mut self, offset: u64, size: usize, buf: &mut Vec<u8>) -> Result<()>
```

Fill `buf` with exactly `size` bytes from `offset`, resizing it to match.

##### Arguments

* `offset` - Absolute byte offset in the file.
* `size` - Number of bytes to read.
* `buf` - Destination buffer resized to `size`.

##### Returns

The successful result value for this operation.

##### Errors

Returns [`Mp4Error::Container`](#mp4error) when the sample would end past the end of
the file (a forged or truncated sample table), and an I/O error when the
read itself fails.

Implements: `Debug`

### CopySamples

```rust
pub struct CopySamples;
```

Copies every sample through untouched.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `SampleTransform`

### ProgressiveWriteInput

```rust
pub struct ProgressiveWriteInput<'a> {
    pub moov_bytes: &'a [u8],
    pub moov_file_start: u64,
    pub sample_entry_type_offset: u64,
    pub audio_timescale: u32,
    pub mvhd_timescale: u32,
    pub sample_sizes: &'a [u32],
    pub durations: &'a [u32],
}
```

Inputs for writing a progressive faststart M4B (ftyp + moov + mdat) in one pass.

**Fields**

- `moov_bytes`: Raw `moov` bytes used while rewriting sample tables.
- `moov_file_start`: File offset where the `moov` box begins.
- `sample_entry_type_offset`: File offset of the sample-entry FourCC inside `stsd`.
- `audio_timescale`: Audio track media timescale (ticks per second).
- `mvhd_timescale`: Movie-header timescale (ticks per second).
- `sample_sizes`: Per-sample byte sizes copied into the output.
- `durations`: Per-sample durations in media timescale ticks.

### RemuxOptions

```rust
pub struct RemuxOptions {
    pub trim: Option<TrimRange>,
    pub track: Option<u32>,
}
```

Options controlling sample-copy remux (trim window, etc.).

**Fields**

- `trim`: Optional start/end trim window applied during remux.
- `track`: Keep only the audio track whose `tkhd` id this is (the tag reader's
  `track_ref`), so the output holds that one stream; `None` keeps
  every audio track.

Implements: `Clone`, `Debug`, `Default`

### TrimRange

```rust
pub struct TrimRange {
    pub start_ms: u64,
    pub end_ms: Option<u64>,
}
```

Optional media-time trim window in milliseconds (absolute, pre-rebase).

**Fields**

- `start_ms`: Trim start offset in milliseconds from the beginning of the audio.
- `end_ms`: Exclusive end; `None` means "through end of media".

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Serialize`

### ChunkMapEntry

```rust
pub struct ChunkMapEntry {
    pub first_chunk: u32,
    pub samples_per_chunk: u32,
    pub sample_description_index: u32,
}
```

One run from the sample-to-chunk (`stsc`) table.

**Fields**

- `first_chunk`: 1-based first chunk index for this `stsc` entry.
- `samples_per_chunk`: Number of samples in each chunk of this run.
- `sample_description_index`: 1-based index into the sample description table.

Implements: `Clone`, `Debug`

### SampleInfo

```rust
pub struct SampleInfo {
    pub offset: u64,
    pub size: u32,
    pub start_cts: u64,
    pub duration: u32,
    pub chunk_index: u32,
    pub description_index: u32,
}
```

One audio sample, located and timed.

**Fields**

- `offset`: Absolute file offset of the sample payload.
- `size`: Total box size in bytes including the header.
- `start_cts`: Composition start time in media timescale ticks.
- `duration`: Sample duration in media timescale ticks.
- `chunk_index`: 1-based chunk index that contains this sample.
- `description_index`: 1-based index into the track's sample description table (`stsd`)
  naming the decoder configuration this sample uses.

Implements: `Clone`, `Debug`

### StreamView

```rust
pub struct StreamView {
    pub header: Vec<u8>,
    pub source_start: u64,
    pub source_len: u64,
}
```

The single-stream view of one audio track.

**Fields**

- `header`: The view's first bytes: `ftyp`, the rebuilt `moov` and the `mdat`
  header.
- `source_start`: Where in the stored file the view's media begins: the stream's
  first chunk.
- `source_len`: How many bytes of the stored file follow the header: up to the end
  of the stream's last chunk.

#### StreamView::len

```rust
pub fn len(&self) -> u64
```

The view's whole length in bytes, header and media.

#### StreamView::is_empty

```rust
pub fn is_empty(&self) -> bool
```

Whether the view holds no bytes at all (never true for a view
[`stream_view`](#stream_view) built: it has a header).

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### TopLevelBox

```rust
pub struct TopLevelBox {
    pub kind: [u8; 4],
    pub offset: u64,
    pub len: u64,
}
```

One top-level box of a file, as its header states it.

**Fields**

- `kind`: The box type.
- `offset`: Where the box starts in the file.
- `len`: The box's whole length, header included.

#### TopLevelBox::parse

```rust
pub fn parse(header: &[u8], offset: u64, file_size: u64) -> Result<Self>
```

Reads the header of the top-level box at `offset` of a file of
`file_size` bytes from `header`, the file's bytes from `offset` on
(at least [`TOP_LEVEL_HEADER_BYTES`](#top_level_header_bytes) of them, or up to the end).

##### Errors

A header that is cut short, states a length under its own size, or
runs past the end of the file.

#### TopLevelBox::end

```rust
pub fn end(&self) -> u64
```

Where the next top-level box starts.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Enums

### Mp4Error

```rust
pub enum Mp4Error {
    Container(String),
    Transform(String),
    NoRoom { needed: usize, available: usize },
    Io(Error),
}
```

Errors from MP4 parse, remux, and in-place patch operations.

**Variants**

- `Container`: The file does not match the shape this crate can read or write.
- `Transform`: A [`crate::SampleTransform`](#sampletransform) refused a payload. The crate never produces
  this itself; it carries the caller's reason out through the remuxer.
- `NoRoom`: A rebuilt `moov` outgrew the space reserved for it, so it cannot be
  swapped in without moving the media. Callers fall back to a rewrite.
  - `needed`: Bytes required for the rebuilt `moov`.
  - `available`: Bytes currently reserved for in-place swap.
- `Io`: Underlying filesystem or stream I/O failure.

#### Mp4Error::container

```rust
pub fn container(detail: impl Into<String>) -> Self
```

Shorthand for [`Mp4Error::Container`](#mp4error).

##### Arguments

* `detail` - Human-readable error detail.

##### Returns

Updated `Self` for chaining.

#### Mp4Error::transform

```rust
pub fn transform(detail: impl Into<String>) -> Self
```

Shorthand for [`Mp4Error::Transform`](#mp4error).

##### Arguments

* `detail` - Human-readable error detail.

##### Returns

Updated `Self` for chaining.

Implements: `Debug`, `Display`, `Error`, `From<Error>`

### SampleEntryKind

```rust
pub enum SampleEntryKind {
    Aavd,
    Mp4a,
    Enca,
    Other(FourCC),
}
```

Codec or encryption FourCC found in the track's sample description.

**Variants**

- `Aavd`: Audible Adrm encrypted AAC (`aavd`).
- `Mp4a`: Clear AAC (`mp4a`).
- `Enca`: Common Encryption audio (`enca`).
- `Other`: Opaque error wrapped from `anyhow`.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### brand_durations_from_chapter_info

```rust
pub fn brand_durations_from_chapter_info(info: &Value) -> BrandDurations
```

Read brand intro/outro durations from chapter_info JSON.

Accepts both snake_case (`brand_intro_duration_ms`) and camelCase
(`brandIntroDurationMs`) — Audible's live API uses camelCase.

### brand_trim_range

```rust
pub fn brand_trim_range(
    brand: BrandDurations,
    runtime_length_ms: Option<u64>,
) -> Option<TrimRange>
```

Build a media trim window that drops Audible branding audio.

Classic Libation: shift the first chapter start by `intro_ms` and shorten the
last chapter by `outro_ms`, then remux only the remaining media. We express
the same idea as an absolute `[start_ms, end_ms)` window on the full file.

When `outro_ms > 0` but `runtime_length_ms` is missing, returns `None` so we
do not silently leave branding on the tail while trimming only the intro.
Callers should supply runtime (from chapter_info or a media probe) first,
and log when they still get `None` for a non-empty brand.

### rebase_chapters_after_brand_trim

```rust
pub fn rebase_chapters_after_brand_trim(
    chapters: &[(String, u64)],
    brand: BrandDurations,
    runtime_length_ms: Option<u64>,
) -> Vec<(String, u64)>
```

Adjust flat chapter start offsets after brand trim so cues/metadata stay aligned.

Drops chapters that fall entirely inside the stripped intro, rebases survivors
so the first kept chapter starts at 0, and shortens the implied end by `outro_ms`.

### runtime_length_ms_from_chapter_info

```rust
pub fn runtime_length_ms_from_chapter_info(info: &Value) -> Option<u64>
```

Read `runtime_length_ms` / `runtimeLengthMs` from chapter_info JSON.

### extract_mp4a_config

```rust
pub fn extract_mp4a_config(mp4: &Mp4File) -> Result<Mp4aConfig>
```

Read sample-rate / channel count / ASC from a clear `mp4a` sample entry.

#### Arguments

* `mp4` - `mp4` input for this call.

#### Returns

On success, the inner `Mp4aConfig` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

#### Panics

Panics when an internal invariant does not hold.

### parse_mp4

```rust
pub fn parse_mp4(path: &Path) -> Result<Mp4File>
```

Parses top-level boxes and the primary audio track from an MP4/M4A/M4B file.

#### Arguments

* `path` - Filesystem path involved in this operation.

#### Returns

On success, the inner `Mp4File` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### sample_entry_bytes

```rust
pub fn sample_entry_bytes(mp4: &Mp4File) -> Result<Vec<u8>>
```

The audio track's whole sample entry box (size, type and body, its
codec configuration box included), as `stsd` holds it, so another file
can describe the same samples without decoding them.

#### Errors

Returns a container error when the entry does not lie inside `moov` or
states a size smaller than a box header.

### track_duration_ms

```rust
pub fn track_duration_ms(track: &AudioTrack) -> u64
```

Absolute duration of the audio track in milliseconds.

#### Arguments

* `track` - `track` input for this call.

#### Returns

`u64` result.

### pad_moov_to

```rust
pub fn pad_moov_to(moov: &mut Vec<u8>, total: usize) -> Result<()>
```

Grow `moov` to exactly `total` bytes by appending a `free` child.

Stray bytes after the last child are dropped first, so the `free` child
starts where a reader looks for it.

#### Errors

[`Mp4Error::NoRoom`](#mp4error) when `moov` is already longer than `total`, or when the
gap is too small to express — a `free` box cannot be shorter than its own
header, so one to seven spare bytes are as unusable as none.

#### Panics

Panics when an internal invariant does not hold.

### read_moov

```rust
pub fn read_moov(path: &Path) -> Result<(MoovLocation, Vec<u8>)>
```

Read a file's `moov`, and note where it sits.

Only the box headers and `moov` itself are read, so the cost is the header's
and not the file's.

#### Arguments

* `path` - Filesystem path involved in this operation.

#### Returns

The successful result value for this operation.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### shift_chunk_offsets

```rust
pub fn shift_chunk_offsets(moov: &mut [u8], above: u64, delta: i64) -> Result<()>
```

Move every chunk offset in `moov` past `above` by `delta` bytes.

Chunk offsets are absolute file positions, so an edit that shifts the media
has to correct them — and an edit that only *appeared* to shift it, because
the work happened in a scratch file laid out differently, has to correct them
back. Only what sits after the edit moves, which is why `above` is usually
where `moov` starts: media in front of the header stays put.

#### Arguments

* `moov` - `moov` input for this call.
* `above` - Numeric `above` value for this call.
* `delta` - Numeric `delta` value for this call.

#### Returns

The successful result value for this operation.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

#### Panics

Panics when an internal invariant does not hold.

### strip_trailing_free

```rust
pub fn strip_trailing_free(moov: &mut Vec<u8>) -> Result<bool>
```

Drop a `moov`'s trailing `free` child, if it has one.

Anything appended to `moov` goes after its last child, so the slack has to
come off before an edit and go back on after it. Stray bytes after the last
child come off too, for the same reason. Returns whether a `free` child was
there to remove.

#### Arguments

* `moov` - `moov` input for this call.

#### Returns

On success, the inner `bool` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### top_level_boxes

```rust
pub fn top_level_boxes(file: &mut File) -> Result<Vec<BoxHeader>>
```

Every box at the top level, in file order.

#### Arguments

* `file` - Open file handle.

#### Returns

On success, the inner `Vec<BoxHeader>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### write_moov_in_place

```rust
pub fn write_moov_in_place(path: &Path, at: MoovLocation, moov: &[u8]) -> Result<()>
```

Write `moov` back where the old one was, padding it to the same length.

The media does not move, so every chunk offset in the file stays true.

#### Errors

[`Mp4Error::NoRoom`](#mp4error) when the rebuilt `moov` does not fit the space the old
one occupied and cannot simply be appended to.

### remux_progressive

```rust
pub fn remux_progressive(
    input: &Path,
    output: &Path,
    opts: &RemuxOptions,
    transform: &mut dyn SampleTransform,
) -> Result<()>
```

Copy (and optionally trim) a progressive MP4 into a faststart M4B, passing
every payload through `transform`.

Every audio track is kept (another language, another quality), each one's
samples written contiguously in `mdat` after the track before it, so a
reader that wants one stream reads one run of bytes. The trim applies to
every track in milliseconds, and a later track it leaves empty is dropped.

Tracks of any other kind are dropped, the chapter `text` track of the
main stream (the enabled audio track, else the first) with them: its
chapters are written again after the media, from the caller's list. When
several audio tracks are kept, another stream that names a chapter track
of its own keeps it, cut and rebased by the same trim, since no caller
has that stream's list to write again; those titles follow the audio in
`mdat`.

Sample *payloads* are streamed one buffer at a time. Only the retained sizes,
durations, and read offsets are held in memory; the parsed sample table is
never cloned.

#### Arguments

* `input` - The progressive MP4 to read.
* `output` - Where the M4B is written.
* `opts` - The trim window, if any.
* `transform` - Rewrites each payload on its way through.

#### Errors

An input that does not parse, a trim that leaves the first track empty,
a transform that refuses, or an I/O failure.

### remux_progressive_in_place

```rust
pub fn remux_progressive_in_place(
    input: &Path,
    output: &Path,
    opts: &RemuxOptions,
    transform: &mut dyn SampleTransform,
) -> Result<()>
```

[`remux_progressive`](#remux_progressive) that uses the input up, so the title is never on
disk twice: the input's own file becomes the output.

The payloads are moved to their places inside the input a few MiB at a
time and the new `ftyp` and `moov` written in front of them, so the disk
holds the larger of the two files and no more. That needs the kept
samples to lie in the file in the order they are written, which one
audio track's always do; an input whose tracks interleave is remuxed
into a second file instead, and the input deleted after it.

#### Arguments

* `input` - The progressive MP4; gone once this returns `Ok`.
* `output` - Where the M4B ends up, on the input's file system.
* `opts` - The trim window, if any.
* `transform` - Rewrites each payload on its way through. Samples may
  reach it in any order, each exactly once.

#### Errors

As [`remux_progressive`](#remux_progressive). An input that is refused before a byte of it
is moved is left as it was; one whose move fails is deleted, since what
is left of it is neither file.

### write_progressive_m4b

```rust
pub fn write_progressive_m4b<F>(
    output: &Path,
    input: ProgressiveWriteInput<'_>,
    fill_sample: F,
) -> Result<()>
where
    F: FnMut(usize, &mut Vec<u8>) -> Result<()>,
```

Write a progressive faststart M4B by streaming one sample at a time.

Layout is written as `ftyp` + `moov` + `mdat` in a single pass (no full-file
rewrite), and `ftyp` always declares M4B brands. `fill_sample(i, buf)` must
populate `buf` with the payload for sample `i` (length must match
`sample_sizes[i]`). Only one sample buffer is live at a time. The output
holds the one audio track named by `sample_entry_type_offset`.

Callers that assemble their own sample plan — from fragments, say, rather
than from one progressive `mdat` — use this directly.

#### Arguments

* `output` - Where the M4B is written.
* `input` - The source `moov`, the track and its samples.
* `fill_sample` - Fills the buffer with one sample's payload.

#### Errors

No samples, mismatched tables, a payload of the wrong size, or an I/O
failure.

### write_progressive_m4b_in_place

```rust
pub fn write_progressive_m4b_in_place<F>(
    source: &Path,
    output: &Path,
    input: ProgressiveWriteInput<'_>,
    offsets: &[u64],
    transform: F,
) -> Result<()>
where
    F: FnMut(usize, &mut [u8]) -> Result<()>,
```

[`write_progressive_m4b`](#write_progressive_m4b) that uses `source` up, as
[`remux_progressive_in_place`](#remux_progressive_in_place) does: the samples are moved to their
places inside `source` and the file is renamed to `output`.

#### Arguments

* `source` - The file the samples are in; gone once this returns `Ok`.
* `output` - Where the M4B ends up, on `source`'s file system.
* `input` - The source `moov`, the track and its samples.
* `offsets` - Where in `source` each sample's payload starts.
* `transform` - Rewrites sample `i`'s payload (`transform(i, payload)`);
  samples may reach it in any order, each exactly once.

#### Errors

No samples, mismatched tables, a sample past the end of `source`, a
transform that refuses, or an I/O failure. A `source` refused before a
byte of it is moved is left as it was; one whose move fails is deleted.

### build_samples

```rust
pub fn build_samples(
    stts: &[(u32, u32)],
    stsc: &[ChunkMapEntry],
    sample_sizes: &[u32],
    chunk_offsets: &[u64],
) -> Result<Vec<SampleInfo>>
```

Builds a flat sample table from `stts` / `stsc` / `stsz` / `stco` (or `co64`).

#### Arguments

* `stts` - Numeric `stts` value for this call.
* `stsc` - `stsc` input for this call.
* `sample_sizes` - Numeric `sample_sizes` value for this call.
* `chunk_offsets` - Numeric `chunk_offsets` value for this call.

#### Returns

On success, the inner `Vec<SampleInfo>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

#### Panics

Panics when an internal invariant does not hold.

### select_samples_by_ms

```rust
pub fn select_samples_by_ms(
    samples: &[SampleInfo],
    timescale: u32,
    start_ms: u64,
    end_ms: Option<u64>,
) -> Vec<usize>
```

Indices of the samples whose media time overlaps `[start_ms, end_ms)`.

Indices rather than clones: a long audiobook has millions of samples, and the
caller needs the original positions anyway to line up any per-sample state it
keeps of its own. Output composition times are rebased by the writer.

#### Arguments

* `samples` - `samples` input for this call.
* `timescale` - Numeric `timescale` value for this call.
* `start_ms` - Numeric `start_ms` value for this call.
* `end_ms` - Numeric `end_ms` value for this call.

#### Returns

Collected results (may be empty).

### stream_view

```rust
pub fn stream_view(ftyp: &[u8], moov: &[u8], track: u32) -> Result<StreamView>
```

Builds the single-stream view of the audio track `track_id`.

#### Arguments

* `ftyp` - The stored file's `ftyp` box, whole.
* `moov` - Its `moov` box, whole.
* `track` - The `tkhd` id of the audio track to keep (the tag
  reader's `track_ref`).

#### Returns

The view: its header, then the range of the stored file to append.
The movie header, the file's tags and the one track are kept; every
other track (other streams and chapter text tracks) is left out, and
so is the kept track's `tref`, which names them. The kept track is
enabled (a remux leaves every alternate but one disabled) and the
movie header's duration becomes the track's own.

#### Errors

[`Mp4Error::Container`](#mp4error) when a box is malformed, the track is missing
or not audio, its tables disagree, or its rebuilt offsets do not fit
their 32-bit table.

## Type aliases

### Result

```rust
pub type Result<T> = Result<T, Mp4Error>;
```

Result alias for this crate's error type.

## Constants

### MAX_AUDIO_TRACKS

```rust
pub const MAX_AUDIO_TRACKS: usize = 32;
```

The most audio tracks [`parse_mp4`](#parse_mp4) reads from one file, the first
included; later ones are ignored. Matches the tag reader's stream cap, so a
remux keeps every stream the library recorded.

### MAX_CHAPTER_SAMPLES

```rust
pub const MAX_CHAPTER_SAMPLES: usize = 4096;
```

The most samples (chapters) [`parse_mp4`](#parse_mp4) reads from one chapter track; a
track with more is left out. Matches the tag reader's chapter cap.

### MAX_CHAPTER_SAMPLE_BYTES

```rust
pub const MAX_CHAPTER_SAMPLE_BYTES: u32 = _;
```

The largest chapter title sample [`parse_mp4`](#parse_mp4) takes, in bytes; a track
with a larger one is left out. Matches the tag reader's cap.

### RESERVED_MOOV_SLACK

```rust
pub const RESERVED_MOOV_SLACK: usize = _;
```

Slack every `moov` this crate writes carries, as a trailing `free` child.

A megabyte covers a full tag set, a cover, and a chapter track for a book
with several hundred chapters — the things that get added after the media is
already on disk. Against the file it protects, which is hundreds of megabytes
of audio, it costs about a thousandth; against the alternative, which is
rewriting all of that to make room, it costs nothing at all.

### MAX_TOP_LEVEL_BOXES

```rust
pub const MAX_TOP_LEVEL_BOXES: usize = 64;
```

Most top-level boxes [`TopLevelBox::parse`](#toplevelboxparse) callers should walk before
giving up on finding `moov`.

### TOP_LEVEL_HEADER_BYTES

```rust
pub const TOP_LEVEL_HEADER_BYTES: usize = 16;
```

Bytes a caller reads at a top-level box's start to know its kind and
size: a 64-bit size takes 16.
