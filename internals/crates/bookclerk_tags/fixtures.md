# bookclerk_tags::fixtures

Small, valid files for tests, seeds and examples: one tagged M4B, MP3 and
FLAC, built in memory. Enabled by the `fixtures` feature; not part of
the reader.

| Item | Kind | Summary |
| --- | --- | --- |
| [`FixtureTrack`](#fixturetrack) | struct | One audio track of `multitrack_m4b`. |
| [`MkaTrack`](#mkatrack) | struct | One audio track of `matroska_audio`. |
| [`MkaChapter`](#mkachapter) | struct | One chapter of `matroska_audio`: its start, the track UIDs it is tied to (none for every track) and its titles with their languages. |
| [`MkaFile`](#mkafile) | struct | What `matroska_audio` writes. |
| [`mp4_box`](#mp4_box) | function | A box of `kind` around `body`. |
| [`tagged_m4b`](#tagged_m4b) | function | An M4B: ftyp, an mdat with fake audio and two chapter samples, then moov with an audio track, a text chapter track, chpl and ilst. |
| [`tagged_m4b_with_audio_config`](#tagged_m4b_with_audio_config) | function | `tagged_m4b` whose `mp4a` sample entry carries `asc` as its MPEG-4 `AudioSpecificConfig` (stereo, 44.1 kHz in the entry itself). |
| [`tagged_m4b_with_sample_entry`](#tagged_m4b_with_sample_entry) | function | `tagged_m4b` whose audio sample entry is of type `kind` (stereo, 44.1 kHz in the entry itself) with `child` as its one child box. |
| [`multitrack_m4b`](#multitrack_m4b) | function | An M4B holding one AAC-LC audio track per entry of `tracks`, in order, with no chapters or tags. The movie lasts as long as the longest track. |
| [`multitrack_m4b_with_chapters`](#multitrack_m4b_with_chapters) | function | `multitrack_m4b` where each `(audio track id, chapters)` entry of `chapters` gives that audio track a QuickTime chapter text track of its own (ids from 1001 up, in entry order), named by its `tref/chap`; each chapter is `(title, start ms)`, in order. |
| [`multitrack_m4b_sharing_chapters`](#multitrack_m4b_sharing_chapters) | function | `multitrack_m4b` where every audio track names one chapter text track (id 1001) holding `chapters`, each `(title, start ms)`, in order. |
| [`tagged_mp3`](#tagged_mp3) | function | A tagged MP3: an ID3v2.4 tag and a few silent frames. |
| [`vorbis_comments`](#vorbis_comments) | function | A Vorbis comment block body (vendor `vendor`) holding `items`. |
| [`tagged_flac`](#tagged_flac) | function | A FLAC file: 10 s at 44.1 kHz, three comments, two chapters, a cover. |
| [`ogg_page`](#ogg_page) | function | One Ogg page of stream `serial` with header flags `flags` and granule position `granule`, holding `packets` laced in order. A packet whose length is a multiple of 255 ends with a zero lacing value unless it is the page's last and exactly fills the table (so it continues). |
| [`tagged_ogg_opus`](#tagged_ogg_opus) | function | An Ogg Opus file: 10 s of (silent, empty) audio past a 312-sample pre-skip, a title, two chapters and a PNG cover as a `METADATA_BLOCK_PICTURE` comment. |
| [`two_language_ogg_opus`](#two_language_ogg_opus) | function | An Ogg file multiplexing two Opus streams, English then German (each naming its `LANGUAGE`), with a Skeleton-like stream of another kind between them that the reader skips. The English stream lasts 10 s and the German one 12 s, both past a 312-sample pre-skip. |
| [`ebml`](#ebml) | function | One EBML element: `id` (as the Matroska specification writes it, marker bits included) around `body`, with an eight-byte size. |
| [`ebml_uint`](#ebml_uint) | function | An unsigned integer EBML element. |
| [`ebml_str`](#ebml_str) | function | A string EBML element. |
| [`ebml_float`](#ebml_float) | function | An eight-byte float EBML element. |
| [`matroska_audio`](#matroska_audio) | function | A Matroska file with one cluster of fake audio, built from `file`. |
| [`two_language_matroska`](#two_language_matroska) | function | A two-language Matroska audiobook: English (default, original) and Spanish Opus tracks, three chapters titled in both languages with a fourth tied to the Spanish track alone, book tags, per-track statistics, and a JPEG cover; tags and cover after the audio. |

## Structs

### FixtureTrack

```rust
pub struct FixtureTrack {
    pub id: u32,
    pub enabled: bool,
    pub alt_group: u16,
    pub language: [u8; 3],
    pub extended_language: Option<&'static str>,
    pub name: Option<&'static str>,
    pub dash_role: Option<&'static str>,
    pub duration_ms: u32,
    pub btrt_bits: Option<u32>,
}
```

One audio track of [`multitrack_m4b`](#multitrack_m4b).

**Fields**

- `id`: `tkhd` track id.
- `enabled`: Whether `tkhd` marks the track enabled.
- `alt_group`: `tkhd` alternate group.
- `language`: The three-letter `mdhd` language.
- `extended_language`: An `elng` tag, when the track carries one.
- `name`: A `udta/name`, when the track carries one.
- `dash_role`: A `udta/kind` MPEG-DASH role value, when the track carries one.
- `duration_ms`: The `tkhd` duration in the movie's 1 kHz timescale.
- `btrt_bits`: The average bitrate a `btrt` box states, when there is one.

Implements: `Clone`, `Debug`

### MkaTrack

```rust
pub struct MkaTrack {
    pub number: u64,
    pub uid: u64,
    pub language: Option<&'static str>,
    pub bcp47: Option<&'static str>,
    pub name: Option<&'static str>,
    pub default: Option<bool>,
    pub original: Option<bool>,
    pub commentary: bool,
    pub codec_id: &'static str,
    pub private: Vec<u8>,
    pub rate_hz: f64,
    pub channels: u64,
    pub stats: Option<(&'static str, &'static str)>,
}
```

One audio track of [`matroska_audio`](#matroska_audio).

**Fields**

- `number`: `TrackNumber`.
- `uid`: `TrackUID`.
- `language`: `Language` (ISO 639-2); `None` leaves it out (`eng` by default).
- `bcp47`: `LanguageBCP47`, when written.
- `name`: `Name`, when written.
- `default`: `FlagDefault`; `None` leaves it out (default 1).
- `original`: `FlagOriginal`, when written.
- `commentary`: `FlagCommentary`, when written.
- `codec_id`: `CodecID`.
- `private`: `CodecPrivate`, when written.
- `rate_hz`: Sampling frequency and channels.
- `channels`: Channels.
- `stats`: The `BPS` and `DURATION` statistics tags, when written.

#### MkaTrack::opus

```rust
pub fn opus(number: u64, language: &'static str) -> Self
```

A stereo 48 kHz Opus track `number` (`uid` = `number` × 1000) in
`language`.

Implements: `Clone`, `Debug`

### MkaChapter

```rust
pub struct MkaChapter {
    pub start_ms: u64,
    pub tracks: Vec<u64>,
    pub titles: Vec<(&'static str, &'static str)>,
}
```

One chapter of [`matroska_audio`]: its start, the track UIDs it is tied
to (none for every track) and its titles with their languages.

**Fields**

- `start_ms`: Start in milliseconds.
- `tracks`: `ChapterTrackUID`s.
- `titles`: (`ChapString`, language) pairs: a three-letter code is written as
  `ChapLanguage`, any other tag as `ChapLanguageBCP47` alone.

Implements: `Clone`, `Debug`

### MkaFile

```rust
pub struct MkaFile {
    pub doc_type: &'static str,
    pub title: Option<&'static str>,
    pub duration_ms: f64,
    pub tracks: Vec<MkaTrack>,
    pub chapters: Vec<MkaChapter>,
    pub tags: Vec<(&'static str, &'static str)>,
    pub cover: Option<(&'static str, &'static str, Vec<u8>)>,
    pub tail_metadata: bool,
    pub split_tags: bool,
    pub extra_tags: usize,
}
```

What [`matroska_audio`](#matroska_audio) writes.

**Fields**

- `doc_type`: `DocType`: `matroska` or `webm`.
- `title`: The segment's title.
- `duration_ms`: Duration in milliseconds.
- `tracks`: Audio tracks, in order.
- `chapters`: Chapters of one default edition.
- `tags`: Book-level (target 50) simple tags.
- `cover`: An attached cover: file name, media type and bytes.
- `tail_metadata`: Write `Tags` and `Attachments` after the cluster, found through the
  `SeekHead` (as mkvmerge does with tags), rather than before it.
- `split_tags`: Write the tracks' statistics in a `Tags` element of their own,
  after the book's, rather than in the same one.
- `extra_tags`: How many further `Tags` elements, each holding an empty tag, to
  write beside the others.

Implements: `Clone`, `Debug`

## Functions

### mp4_box

```rust
pub fn mp4_box(kind: &[u8; 4], body: &[u8]) -> Vec<u8>
```

A box of `kind` around `body`.

#### Panics

Never: the fixed sizes all fit their fields.

### tagged_m4b

```rust
pub fn tagged_m4b() -> Vec<u8>
```

An M4B: ftyp, an mdat with fake audio and two chapter samples, then
moov with an audio track, a text chapter track, chpl and ilst.

#### Panics

Never: the fixed sizes all fit their fields.

### tagged_m4b_with_audio_config

```rust
pub fn tagged_m4b_with_audio_config(asc: &[u8]) -> Vec<u8>
```

[`tagged_m4b`](#tagged_m4b) whose `mp4a` sample entry carries `asc` as its MPEG-4
`AudioSpecificConfig` (stereo, 44.1 kHz in the entry itself).

#### Panics

When `asc` is longer than 100 bytes, which a one-byte descriptor length
cannot hold here.

### tagged_m4b_with_sample_entry

```rust
pub fn tagged_m4b_with_sample_entry(kind: &[u8; 4], child: &[u8]) -> Vec<u8>
```

[`tagged_m4b`](#tagged_m4b) whose audio sample entry is of type `kind` (stereo,
44.1 kHz in the entry itself) with `child` as its one child box.

#### Panics

Never: the fixed sizes all fit their fields.

### multitrack_m4b

```rust
pub fn multitrack_m4b(tracks: &[FixtureTrack]) -> Vec<u8>
```

An M4B holding one AAC-LC audio track per entry of `tracks`, in order,
with no chapters or tags. The movie lasts as long as the longest track.

#### Panics

Never: the fixed sizes all fit their fields.

### multitrack_m4b_with_chapters

```rust
pub fn multitrack_m4b_with_chapters(
    tracks: &[FixtureTrack],
    chapters: &[(u32, &[(&str, u32)])],
) -> Vec<u8>
```

[`multitrack_m4b`](#multitrack_m4b) where each `(audio track id, chapters)` entry of
`chapters` gives that audio track a QuickTime chapter text track of its
own (ids from 1001 up, in entry order), named by its `tref/chap`; each
chapter is `(title, start ms)`, in order.

#### Panics

Never: the fixed sizes all fit their fields.

### multitrack_m4b_sharing_chapters

```rust
pub fn multitrack_m4b_sharing_chapters(
    tracks: &[FixtureTrack],
    chapters: &[(&str, u32)],
) -> Vec<u8>
```

[`multitrack_m4b`](#multitrack_m4b) where every audio track names one chapter text track
(id 1001) holding `chapters`, each `(title, start ms)`, in order.

#### Panics

Never: the fixed sizes all fit their fields.

### tagged_mp3

```rust
pub fn tagged_mp3() -> Vec<u8>
```

A tagged MP3: an ID3v2.4 tag and a few silent frames.

#### Panics

Never: the fixed tag always encodes.

### vorbis_comments

```rust
pub fn vorbis_comments(items: &[&str]) -> Vec<u8>
```

A Vorbis comment block body (vendor `vendor`) holding `items`.

#### Panics

When an item is longer than `u32::MAX` bytes.

### tagged_flac

```rust
pub fn tagged_flac() -> Vec<u8>
```

A FLAC file: 10 s at 44.1 kHz, three comments, two chapters, a cover.

#### Panics

Never: the fixed sizes all fit their fields.

### ogg_page

```rust
pub fn ogg_page(flags: u8, granule: u64, serial: u32, packets: &[&[u8]]) -> Vec<u8>
```

One Ogg page of stream `serial` with header flags `flags` and granule
position `granule`, holding `packets` laced in order. A packet whose
length is a multiple of 255 ends with a zero lacing value unless it is
the page's last and exactly fills the table (so it continues).

#### Panics

When the packets need more than 255 lacing values.

### tagged_ogg_opus

```rust
pub fn tagged_ogg_opus() -> Vec<u8>
```

An Ogg Opus file: 10 s of (silent, empty) audio past a 312-sample
pre-skip, a title, two chapters and a PNG cover as a
`METADATA_BLOCK_PICTURE` comment.

#### Panics

Never: the fixed sizes all fit their fields.

### two_language_ogg_opus

```rust
pub fn two_language_ogg_opus() -> Vec<u8>
```

An Ogg file multiplexing two Opus streams, English then German (each
naming its `LANGUAGE`), with a Skeleton-like stream of another kind
between them that the reader skips. The English stream lasts 10 s and
the German one 12 s, both past a 312-sample pre-skip.

#### Panics

Never: the fixed sizes all fit their fields.

### ebml

```rust
pub fn ebml(id: u32, body: &[u8]) -> Vec<u8>
```

One EBML element: `id` (as the Matroska specification writes it,
marker bits included) around `body`, with an eight-byte size.

#### Panics

Never: ids are at most four bytes and sizes fit eight.

### ebml_uint

```rust
pub fn ebml_uint(id: u32, value: u64) -> Vec<u8>
```

An unsigned integer EBML element.

### ebml_str

```rust
pub fn ebml_str(id: u32, value: &str) -> Vec<u8>
```

A string EBML element.

### ebml_float

```rust
pub fn ebml_float(id: u32, value: f64) -> Vec<u8>
```

An eight-byte float EBML element.

### matroska_audio

```rust
pub fn matroska_audio(file: &MkaFile) -> Vec<u8>
```

A Matroska file with one cluster of fake audio, built from `file`.

#### Panics

Never: the fixed sizes all fit their fields.

### two_language_matroska

```rust
pub fn two_language_matroska() -> Vec<u8>
```

A two-language Matroska audiobook: English (default, original) and
Spanish Opus tracks, three chapters titled in both languages with a
fourth tied to the Spanish track alone, book tags, per-track
statistics, and a JPEG cover; tags and cover after the audio.
