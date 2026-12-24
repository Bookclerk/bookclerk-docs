# bookclerk_mp4::fixture

Synthetic progressive MP4 files for tests.

Behind the `fixtures` feature so it never reaches a release build. Tests in
this crate and in the store plugins both need real files to parse — a plugin
proving its decrypt round-trips through [`crate::remux_progressive`](README.md#remux_progressive) needs
one that carries its sample entry — and a writer they share is one fewer
copy of ISO-BMFF layout to keep correct.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ProgressiveFixture`](#progressivefixture) | struct | A progressive MP4 with one AAC audio track (or more, see `ProgressiveFixture::more_audio`), described by its samples. |
| [`OwnChapters`](#ownchapters) | struct | A chapter `text` track of `ProgressiveFixture::own_chapters`. |

## Structs

### ProgressiveFixture

```rust
pub struct ProgressiveFixture {
    pub timescale: u32,
    pub sample_duration: u32,
    pub samples: Vec<Vec<u8>>,
    pub sample_entry: [u8; 4],
    pub samples_per_chunk: u32,
    pub chapter_track: bool,
    pub more_audio: Vec<Vec<Vec<u8>>>,
    pub own_chapters: Vec<OwnChapters>,
}
```

A progressive MP4 with one AAC audio track (or more, see
[`ProgressiveFixture::more_audio`](#progressivefixture)), described by its samples.

**Fields**

- `timescale`: Media timescale (ticks per second) of the audio track.
- `sample_duration`: Duration of every sample, in timescale ticks.
- `samples`: Payload bytes of each sample, in track order.
- `sample_entry`: `stsd` sample entry type: `mp4a` for clear AAC, `aavd` for Audible's
  encrypted flavour, or anything else a reader should cope with.
- `samples_per_chunk`: How many samples each chunk holds. Must divide the sample count.
- `chapter_track`: Whether a chapter `text` track follows the audio track, referenced
  from it by `tref`/`chap`, with its one sample after the audio in
  `mdat`, as in Audible's downloads.
- `more_audio`: Further audio tracks after the first, each its own list of sample
  payloads, with the first track's timing and sample entry and the
  language `spa`. Their samples follow the first track's in `mdat`.
- `own_chapters`: Chapter `text` tracks of the audio tracks' own, after the audio (and
  after [`Self::chapter_track`](#progressivefixture)'s), with ids from 1001 up. Their
  samples follow everything else in `mdat`.

#### ProgressiveFixture::with_generated_samples

```rust
pub fn with_generated_samples(count: usize) -> Self
```

A fixture of `count` samples whose bytes are deterministic but distinct.

##### Arguments

* `count` - Numeric `count` value for this call.

##### Returns

Updated `Self` for chaining.

#### ProgressiveFixture::with_samples

```rust
pub fn with_samples(self, samples: Vec<Vec<u8>>) -> Self
```

Replace every sample payload, keeping the timing.

##### Arguments

* `samples` - `samples` input for this call.

##### Returns

Updated `Self` for chaining.

#### ProgressiveFixture::with_sample_entry

```rust
pub fn with_sample_entry(self, sample_entry: &[u8; 4]) -> Self
```

Set the `stsd` sample entry type.

##### Arguments

* `sample_entry` - `sample_entry` input for this call.

##### Returns

Updated `Self` for chaining.

#### ProgressiveFixture::with_chapter_track

```rust
pub fn with_chapter_track(self) -> Self
```

Adds a chapter `text` track after the audio track (see
[`Self::chapter_track`](#progressivefixture)).

##### Returns

Updated `Self` for chaining.

#### ProgressiveFixture::with_more_audio

```rust
pub fn with_more_audio(self, samples: Vec<Vec<u8>>) -> Self
```

Adds an audio track after the first (see [`Self::more_audio`](#progressivefixture)).

##### Arguments

* `samples` - The new track's sample payloads.

##### Returns

Updated `Self` for chaining.

#### ProgressiveFixture::with_own_chapters

```rust
pub fn with_own_chapters(self, audio: &[usize], chapters: &[(&str, u32)]) -> Self
```

Adds a chapter `text` track of its own for some of the audio tracks
(see [`Self::own_chapters`](#progressivefixture)).

##### Arguments

* `audio` - The audio tracks that name it, 0 for the first.
* `chapters` - Each chapter's title and length in milliseconds.

##### Returns

Updated `Self` for chaining.

#### ProgressiveFixture::duration_ms

```rust
pub fn duration_ms(&self) -> u64
```

Duration of the whole track in milliseconds.

#### ProgressiveFixture::write

```rust
pub fn write(&self, path: &Path) -> Result<()>
```

Write the file. Payloads land in a single trailing `mdat`.

##### Arguments

* `path` - Filesystem path involved in this operation.

##### Returns

The successful result value for this operation.

##### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

##### Panics

Panics when an internal invariant does not hold.

Implements: `Clone`, `Debug`, `Default`

### OwnChapters

```rust
pub struct OwnChapters {
    pub audio: Vec<usize>,
    pub chapters: Vec<(String, u32)>,
}
```

A chapter `text` track of [`ProgressiveFixture::own_chapters`](#progressivefixture).

**Fields**

- `audio`: The audio tracks that name it, 0 for the first.
- `chapters`: Each chapter's title and length in milliseconds, in order.

Implements: `Clone`, `Debug`
