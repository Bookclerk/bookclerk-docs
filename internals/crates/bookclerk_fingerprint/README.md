# bookclerk_fingerprint

Acoustic fingerprints of audiobook audio
(`docs/adr/audio-fingerprints.md`).

A fingerprint is the [Chromaprint](https://acoustid.org/chromaprint)
of one audio stream: a 32-bit hash of the sound about every 124 ms.
Two encodings of one recording (another bitrate, another codec, a
per-buyer watermark) give hashes that differ in a few bits, while two
recordings give unrelated ones, so a fingerprint identifies a recording
where a digest of the file's bytes cannot.

This crate reads decoded samples only. The host feeds a [`Recorder`](#recorder)
the PCM that the confined media worker decoded, so no file parser runs
here; what comes out is a [`Print`](#print). A print is stored as
[`segment`](segment.md)s of at most [`segment::MAX_HASHES`](segment.md#max_hashes) hashes, each in
Chromaprint's own compressed encoding.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Recorder`](#recorder) | struct | Computes the fingerprint of one audio stream from its decoded samples. |
| [`Print`](#print) | struct | The fingerprint of one audio stream: its hashes in time order, one every `HASH_STEP_MICROS`. |
| [`RecorderError`](#recordererror) | enum | Why a `Recorder` could not be started. |
| [`bit_error_rate`](#bit_error_rate) | function | The share of bits two equally long runs of hashes differ in, 0 to 1: about 0.03 to 0.10 for two encodings of the same sound, about 0.5 for unrelated sound. `None` when the runs are empty or differ in length. |
| [`ALGORITHM`](#algorithm) | constant | Name of the algorithm and settings every print here is made with: Chromaprint's default (`TEST2`) at 11,025 Hz mono. A print made with other settings cannot be compared with these, so the name is stored with each print. |
| [`ALGORITHM_ID`](#algorithm_id) | constant | Chromaprint's own number for `ALGORITHM`, the first byte of every encoded segment. |
| [`HASH_STEP_MICROS`](#hash_step_micros) | constant | Microseconds of audio between one hash and the next: 1,365 samples at 11,025 Hz. |
| [`MAX_PRINT_HASHES`](#max_print_hashes) | constant | Most hashes one print holds: what the segment encoding's 24-bit count could state, about 577 hours of audio. |

## Modules

- [`segment`](segment.md): One stored piece of a print: up to `MAX_HASHES` hashes in Chromaprint's compressed encoding, the one `fpcalc` prints (before its base64) and AcoustID accepts.
- [`window`](window.md): A stretch of a print's bytes, cut from the few stored segments that hold it.

## Structs

### Recorder

```rust
pub struct Recorder {
    /* private fields */
}
```

Computes the fingerprint of one audio stream from its decoded samples.

#### Recorder::new

```rust
pub fn new(sample_rate: u32, channels: u8) -> Result<Self, RecorderError>
```

Starts a fingerprint of a stream of interleaved signed 16-bit
samples.

##### Arguments

* `sample_rate` - The stream's sample rate in hertz.
* `channels` - Its channel count; samples are interleaved by frame.

##### Errors

[`RecorderError::Unsupported`](#recordererror) for a rate or channel count
Chromaprint cannot read.

#### Recorder::push

```rust
pub fn push(&mut self, samples: &[i16])
```

Adds the next samples, whole frames at a time.

#### Recorder::hashes

```rust
pub fn hashes(&self) -> usize
```

Hashes computed so far.

#### Recorder::finish

```rust
pub fn finish(self) -> Print
```

Ends the stream and returns its print: the hashes of everything
pushed, cut to [`MAX_PRINT_HASHES`](#max_print_hashes).

Implements: `Debug`

### Print

```rust
pub struct Print {
    /* private fields */
}
```

The fingerprint of one audio stream: its hashes in time order, one
every [`HASH_STEP_MICROS`](#hash_step_micros).

#### Print::from_hashes

```rust
pub fn from_hashes(hashes: Vec<u32>) -> Self
```

A print of `hashes`, cut to [`MAX_PRINT_HASHES`](#max_print_hashes).

#### Print::hashes

```rust
pub fn hashes(&self) -> &[u32]
```

The hashes, in time order.

#### Print::digest

```rust
pub fn digest(&self) -> [u8; 32]
```

The SHA-256 that names this print: of [`ALGORITHM_ID`](#algorithm_id) and then
every hash, big-endian. Two files with the same decoded sound have
the same digest whatever their container or tags; it is the key a
copy's derived data (a transcript, a contributed print) hangs on.

#### Print::segments

```rust
pub fn segments(&self) -> Vec<Vec<u8>>
```

The print as encoded segments of at most [`segment::MAX_HASHES`](segment.md#max_hashes)
hashes, in order; none for an empty print.

#### Print::from_segments

```rust
pub fn from_segments<'a>(
    segments: impl IntoIterator<Item = &'a [u8]>,
) -> Result<Self, SegmentError>
```

Reads a print back from its encoded segments, in order.

##### Errors

The [`segment::SegmentError`](segment.md#segmenterror) of the first segment that does not
decode, or [`segment::SegmentError::TooManyHashes`](segment.md#segmenterror) when together
they hold more than [`MAX_PRINT_HASHES`](#max_print_hashes).

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

## Enums

### RecorderError

```rust
pub enum RecorderError {
    Unsupported { sample_rate: u32, channels: u8 },
}
```

Why a [`Recorder`](#recorder) could not be started.

**Variants**

- `Unsupported`: The stream states a sample rate or channel count Chromaprint cannot
  resample from (zero, or more than it supports).
  - `sample_rate`: The stream's sample rate in hertz.
  - `channels`: The stream's channel count.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Functions

### bit_error_rate

```rust
pub fn bit_error_rate(a: &[u32], b: &[u32]) -> Option<f64>
```

The share of bits two equally long runs of hashes differ in, 0 to 1:
about 0.03 to 0.10 for two encodings of the same sound, about 0.5 for
unrelated sound. `None` when the runs are empty or differ in length.

## Constants

### ALGORITHM

```rust
pub const ALGORITHM: &str = "chromaprint-1";
```

Name of the algorithm and settings every print here is made with:
Chromaprint's default (`TEST2`) at 11,025 Hz mono. A print made with
other settings cannot be compared with these, so the name is stored
with each print.

### ALGORITHM_ID

```rust
pub const ALGORITHM_ID: u8 = 1;
```

Chromaprint's own number for [`ALGORITHM`](#algorithm), the first byte of every
encoded segment.

### HASH_STEP_MICROS

```rust
pub const HASH_STEP_MICROS: u64 = 123_810;
```

Microseconds of audio between one hash and the next: 1,365 samples at
11,025 Hz.

### MAX_PRINT_HASHES

```rust
pub const MAX_PRINT_HASHES: usize = _;
```

Most hashes one print holds: what the segment encoding's 24-bit count
could state, about 577 hours of audio.
