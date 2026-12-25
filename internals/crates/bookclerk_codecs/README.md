# bookclerk_codecs

The codecs and file writers that run inside `bookclerk-media-worker`.

[`run`](#run) carries out one [`MediaJob`](../bookclerk_media/README.md#mediajob) and [`serve_pcm`](#serve_pcm) decodes for a
player. Only the worker links this crate: the hosts depend on
`bookclerk-media`, which describes jobs and starts workers, and never on
this one. That keeps the C libraries that parse untrusted audio out of the
process that holds the keys, and keeps FDK AAC, whose licence the GPL does
not allow beside code under the GPL alone, out of every binary that holds
such code (`docs/contributing/licensing.md`). Host crates may use it as a
dev-dependency, to run jobs in a test's own process ([`in_process_pool`](#in_process_pool)).

Style: `docs/contributing/code-documentation.md`. Product narrative:
`docs/server/media.md`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`PcmFormat`](#pcmformat) | struct | The PCM layout of a decoded stream. |
| [`OutChannels`](#outchannels) | enum | How many channels the caller wants decoded PCM in. |
| [`align_chapter_starts`](#align_chapter_starts) | function | Snap chapter starts just before nearby speech onsets (spoken chapter titles). |
| [`decode_pcm_bytes`](#decode_pcm_bytes) | function | Decodes a whole media file held in memory to PCM, the path the `media_decode` fuzz target and its replay test drive. |
| [`decode_pcm_bytes_from`](#decode_pcm_bytes_from) | function | As `decode_pcm_bytes`, from a position in the file, as the player and book samples start one. |
| [`write_output_within_budget`](#write_output_within_budget) | function | Appends `data` only when the result stays within `max`. |
| [`package_keeping_codec`](#package_keeping_codec) | function | Packages `parts` into one M4B at `output` keeping their audio, with a chapter at the start of each part titled from `titles`. |
| [`remux_trimmed`](#remux_trimmed) | function | Remux a progressive clear M4B/M4A with an optional media-time trim (chapter split). |
| [`encode_to_opus_native`](#encode_to_opus_native) | function | Encodes the audio in `input` to an Ogg Opus file at `output`. |
| [`package_m4b_from_pcm`](#package_m4b_from_pcm) | function | Encode interleaved PCM to AAC-LC and mux an M4B (test / internal helper). |
| [`serve_pcm`](#serve_pcm) | function | Serves one PCM decode over `input` and `output` (the worker's stdin and stdout): reads `Open`, then streams `Format`, `Pcm` frames and `End`, or `Failed` when the file cannot be decoded. Opened with `Sample` instead, streams `Format`, `Encoded` frames and `End`. |
| [`run`](#run) | function | Execute the job on the calling thread. |
| [`in_process_pool`](#in_process_pool) | function | A pool that runs every job on a blocking thread of this process, for tests that have no worker binary to start. |

## Structs

### PcmFormat

```rust
pub struct PcmFormat {
    pub sample_rate: u32,
    pub channels: u16,
}
```

The PCM layout of a decoded stream.

**Fields**

- `sample_rate`: Samples per second per channel, in Hz; between 1 and
  [`MAX_SAMPLE_RATE_HZ`](../bookclerk_media/pcm_wire.md#max_sample_rate_hz).
- `channels`: Interleaved channels in every chunk: 1 (mono) or 2 (stereo).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Enums

### OutChannels

```rust
pub enum OutChannels {
    SourceUpToStereo,
    Mono,
}
```

How many channels the caller wants decoded PCM in.

**Variants**

- `SourceUpToStereo`: The source's own count, folded to stereo when it has more than two.
- `Mono`: One channel: the average of the source's first two.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### align_chapter_starts

```rust
pub fn align_chapter_starts(
    path: &Path,
    chapters: &[(String, u64)],
    opts: ChapterAlignOptions,
) -> Vec<(String, u64)>
```

Snap chapter starts just before nearby speech onsets (spoken chapter titles).

Detects the speech-band onset of the spoken title, then walks backward
through quiet frames up to `max_lead_in_ms` so the marker precedes the title
without landing on a prior vocal waveform. Chapters at `0` are left
unchanged. Failures keep the original timestamp. Results stay monotonic.

Opens the media once and reuses a seek index across chapter windows so a
long book stays cheap (~tens of seconds of decode total, not a full pass).

### decode_pcm_bytes

```rust
pub fn decode_pcm_bytes<F>(
    bytes: Vec<u8>,
    out: OutChannels,
    on_pcm: F,
) -> Result<PcmFormat>
where
    F: FnMut(PcmFormat, &[i16]) -> Result<()>,
```

Decodes a whole media file held in memory to PCM, the path the
`media_decode` fuzz target and its replay test drive.

#### Arguments

* `bytes` - The file.
* `out` - The channel layout wanted.
* `on_pcm` - Called once per decoded packet with the stream's layout and
  that packet's interleaved samples (a whole number of frames).

#### Errors

[`MediaError::Native`](../bookclerk_media/README.md#mediaerror) when no known container or audio track is found,
no decoder handles the codec, the demuxer fails, or the file decodes to
no PCM at all; or what `on_pcm` returns.

### decode_pcm_bytes_from

```rust
pub fn decode_pcm_bytes_from<F>(
    bytes: Vec<u8>,
    out: OutChannels,
    start_ms: u64,
    on_pcm: F,
) -> Result<(PcmFormat, u64)>
where
    F: FnMut(PcmFormat, &[i16]) -> Result<()>,
```

As [`decode_pcm_bytes`](#decode_pcm_bytes), from a position in the file, as the player and
book samples start one.

#### Arguments

* `bytes` - The file.
* `out` - The channel layout wanted.
* `start_ms` - Where to start, in milliseconds.
* `on_pcm` - Called once per decoded packet with the stream's layout and
  that packet's interleaved samples (a whole number of frames).

#### Returns

The layout and the position decoding started at, in milliseconds.

#### Errors

[`MediaError::Native`](../bookclerk_media/README.md#mediaerror) when the file does not open, cannot seek there, or
fails to demux after that; or what `on_pcm` returns.

### write_output_within_budget

```rust
pub fn write_output_within_budget(
    file: &mut impl Write,
    data: &[u8],
    written: &mut u64,
    max: Option<u64>,
) -> Result<()>
```

Appends `data` only when the result stays within `max`.

The failing call writes nothing, so the file length never passes the budget.
`max == None` does not impose a byte ceiling.

#### Errors

Returns [`MediaError::Native`](../bookclerk_media/README.md#mediaerror) when `written + data.len()` would exceed
`max`. Returns [`MediaError::Io`](../bookclerk_media/README.md#mediaerror) when the accepted bytes cannot be written.

### package_keeping_codec

```rust
pub fn package_keeping_codec(
    parts: &[PathBuf],
    output: &Path,
    titles: &[String],
) -> Result<Option<Vec<(String, u64)>>>
```

Packages `parts` into one M4B at `output` keeping their audio, with a
chapter at the start of each part titled from `titles`.

#### Returns

The chapters `(title, start ms)`, or `None` when the parts cannot be
kept together and should be transcoded instead.

#### Errors

A read or write error once packaging has started.

### remux_trimmed

```rust
pub fn remux_trimmed(input: &Path, output: &Path, trim: TrimRange) -> Result<MediaOutcome>
```

Remux a progressive clear M4B/M4A with an optional media-time trim (chapter split).

#### Errors

Returns an error when the operation fails.

### encode_to_opus_native

```rust
pub fn encode_to_opus_native(
    input: &Path,
    output: &Path,
    options: OpusEncodeOptions,
    max_output_bytes: Option<u64>,
) -> Result<MediaOutcome>
```

Encodes the audio in `input` to an Ogg Opus file at `output`.

#### Arguments

* `input` - Any file the decode front opens.
* `output` - Where the `.opus` file is written (replaced if present).
* `options` - Bitrate and channel choice.
* `max_output_bytes` - Fail rather than write past this many bytes.

#### Errors

[`MediaError::InputMissing`](../bookclerk_media/README.md#mediaerror) when the input does not exist; what the
decode front returns for audio it cannot open or decode;
[`MediaError::Native`](../bookclerk_media/README.md#mediaerror) when the encoder refuses a setting or a frame, the
input decodes to nothing, or the byte budget would be passed; an I/O
error when the output cannot be written.

### package_m4b_from_pcm

```rust
pub fn package_m4b_from_pcm(
    pcm: &[i16],
    sample_rate: u32,
    channels: u16,
    output: &Path,
    chapter_boundaries_ms: &[(String, u64)],
) -> Result<(MediaOutcome, Vec<(String, u64)>)>
```

Encode interleaved PCM to AAC-LC and mux an M4B (test / internal helper).

Feeds PCM in bounded chunks so callers with large buffers still do not
duplicate the full stream as AAC access units in memory.

#### Errors

Returns an error when the operation fails.

### serve_pcm

```rust
pub fn serve_pcm<R, W>(input: R, output: W) -> Result<(), String>
where
    R: Read + Send + Sync + 'static,
    W: Write + Send + Sync + 'static,
```

Serves one PCM decode over `input` and `output` (the worker's stdin and
stdout): reads `Open`, then streams `Format`, `Pcm` frames and `End`, or
`Failed` when the file cannot be decoded. Opened with `Sample` instead,
streams `Format`, `Encoded` frames and `End`.

#### Arguments

* `input` - Request frames from the host.
* `output` - Reply frames to the host.

#### Errors

Why the stream broke: the host sent no `Open` or `Sample`, or a pipe
failed. A file
that cannot be decoded is not an error here: the host is told with
`Failed`.

### run

```rust
pub fn run(job: MediaJob) -> Result<MediaJobOutput>
```

Execute the job on the calling thread.

This is the entry point the worker binary calls after confining itself.
Tests without a worker binary call it through [`crate::in_process_pool`](#in_process_pool).

#### Errors

Returns [`MediaError::InputMissing`](../bookclerk_media/README.md#mediaerror) when a declared input cannot
be reached, and propagates codec and I/O failures otherwise.

### in_process_pool

```rust
pub fn in_process_pool() -> MediaPool
```

A pool that runs every job on a blocking thread of this process, for
tests that have no worker binary to start.
