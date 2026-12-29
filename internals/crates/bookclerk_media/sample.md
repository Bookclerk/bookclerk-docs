# bookclerk_media::sample

What a book sample is encoded as, and the size it comes to
(`docs/adr/book-samples.md`).

The media worker encodes to a [`SampleLayout`](#samplelayout) and the host states the
size from it, so both compute it here.

| Item | Kind | Summary |
| --- | --- | --- |
| [`SampleEncoding`](#sampleencoding) | struct | How a sample is encoded: format, rate, channels and bit rate. |
| [`SampleLayout`](#samplelayout) | struct | How a sample of known length is laid out: exactly `units` frames (MP3, AAC) or packets (Opus) of `unit_bytes` each, plus the format's fixed headers. Both the worker that encodes it and the host that answers with it compute this from the same facts, so the host can state the sample's size before it exists. |
| [`SampleCodec`](#samplecodec) | enum | A format a sample is offered in. |
| [`mp3_rate_for`](#mp3_rate_for) | function | The fastest sample rate (`MP3_RATES_HZ`) no faster than `hz`, or the slowest when `hz` is below every one. |
| [`source_bitrate`](#source_bitrate) | function | The bit rate of a source `size` bytes long that runs `duration_ms`, in bit/s; `None` when it states no duration. |
| [`opus_lookahead`](#opus_lookahead) | function | The Opus encoder's look-ahead in `Application::Audio` at `rate_hz`, in samples: 6.5 ms. |
| [`AAC_FRAME_SAMPLES`](#aac_frame_samples) | constant | Samples per channel in one AAC-LC frame. |
| [`AAC_ENCODER_DELAY`](#aac_encoder_delay) | constant | Samples per channel FDK-AAC holds back before the first frame that carries audio (its codec delay for AAC-LC). |
| [`ADTS_HEADER_BYTES`](#adts_header_bytes) | constant | Bytes of the ADTS header FDK-AAC writes before each frame, which a sample drops: its MP4 index describes the frames instead. |
| [`LAME_ENCODER_DELAY`](#lame_encoder_delay) | constant | Samples of silence LAME puts before the audio (its encoder delay), at the stream's rate. |
| [`LAME_FLUSH_FRAMES`](#lame_flush_frames) | constant | Frames a sample's layout leaves after the delayed audio for what LAME's flush writes. |
| [`MP3_RATES_HZ`](#mp3_rates_hz) | constant | The MP3 sample rates a sample is encoded at, in Hz, slowest first: the rates (of MPEG-1, -2 and -2.5) at which every frame of a constant bit rate stream has the same length. The 44.1 kHz family pads some frames by a byte, so a sample's size could not be known before it is encoded. |
| [`OPUS_PACKET_MS`](#opus_packet_ms) | constant | Opus packet length, in milliseconds. |

## Structs

### SampleEncoding

```rust
pub struct SampleEncoding {
    pub codec: SampleCodec,
    pub rate_hz: u32,
    pub channels: u8,
    pub bitrate_bps: u32,
}
```

How a sample is encoded: format, rate, channels and bit rate.

**Fields**

- `codec`: The format.
- `rate_hz`: Samples per second per channel, in Hz.
- `channels`: Channels: 1 or 2.
- `bitrate_bps`: Constant bit rate, in bit/s.

#### SampleEncoding::for_source

```rust
pub fn for_source(
    codec: SampleCodec,
    source_hz: u32,
    source_channels: u16,
    source_bps: Option<u64>,
) -> Self
```

The encoding of a sample in `codec` of a source at `source_hz` with
`source_channels`, whose own bit rate is `source_bps` (see
[`source_bitrate`](#source_bitrate)): the source's channels up to stereo, the rate
[`SampleCodec`](#samplecodec) picks for it, and the bit rate nearest the source's
that the format encodes with frames of one size.

#### SampleEncoding::stated

```rust
pub fn stated(
    codec: SampleCodec,
    rate_hz: u32,
    channels: u16,
    source_bps: Option<u64>,
) -> Option<Self>
```

The encoding a worker states it uses (its `Format` reply's rate and
channels) for a source whose own bit rate is `source_bps`, computed
as [`Self::for_source`](#sampleencodingfor_source) does.

##### Returns

`None` when `codec` is never encoded at that rate or channel count.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### SampleLayout

```rust
pub struct SampleLayout {
    pub encoding: SampleEncoding,
    pub samples: u64,
    pub units: u64,
    pub unit_bytes: u64,
}
```

How a sample of known length is laid out: exactly `units` frames (MP3,
AAC) or packets (Opus) of `unit_bytes` each, plus the format's fixed
headers. Both the worker that encodes it and the host that answers with
it compute this from the same facts, so the host can state the sample's
size before it exists.

**Fields**

- `encoding`: The encoding.
- `samples`: Samples per channel of the source the sample holds, at the
  encoding's rate.
- `units`: Frames or packets of audio.
- `unit_bytes`: Bytes in every frame or packet, as the sample holds it.

#### SampleLayout::of

```rust
pub fn of(
    encoding: SampleEncoding,
    start_ms: u64,
    duration_ms: Option<u64>,
    length_ms: u64,
) -> Option<Self>
```

The layout of a sample cut from `start_ms` for at most `length_ms`
of a source the container says runs `duration_ms`, in `encoding`.

##### Returns

The layout; `None` when the source states no duration.

#### SampleLayout::for_samples

```rust
pub fn for_samples(encoding: SampleEncoding, samples: u64) -> Option<Self>
```

The layout of `samples` samples per channel in `encoding`: the
encoder's delay before the audio and whole frames, plus, for MP3,
room for what LAME's flush adds.

##### Returns

The layout; `None` when a count passes `u32`.

#### SampleLayout::total_bytes

```rust
pub fn total_bytes(&self) -> u64
```

The sample's size in bytes.

#### SampleLayout::mp4_head

```rust
pub fn mp4_head(&self) -> Vec<u8>
```

What an Opus or AAC sample opens with: an MP4's `ftyp` and `moov`
boxes and the header of the `mdat` box its frames follow in. The
index is complete because every frame has one size, so a player
knows the running time, and where to seek to, from the first bytes.

#### SampleLayout::mp3_audio_bytes

```rust
pub fn mp3_audio_bytes(&self) -> u64
```

Bytes of MP3 audio after the Info frame.

#### SampleLayout::mp3_header

```rust
pub fn mp3_header(&self) -> [u8; 4]
```

An MP3 frame header of this stream: sync, MPEG version, layer III,
no CRC, the bit rate and sample rate, no padding, mono or joint
stereo, original.

#### SampleLayout::mp3_silent_frame

```rust
pub fn mp3_silent_frame(&self) -> Vec<u8>
```

An MP3 frame with this stream's header and no audio data: zeroed
side information, which decodes as silence.

#### SampleLayout::mp3_info_frame

```rust
pub fn mp3_info_frame(&self) -> Vec<u8>
```

The MP3 Info frame (the Xing header of a constant bit rate stream)
that opens the sample and states its frame count, so a player knows
the running time of a stream that is still arriving. Decoders skip
it as audio.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Enums

### SampleCodec

```rust
pub enum SampleCodec {
    Mp3,
    Opus,
    Aac,
}
```

A format a sample is offered in.

Opus and AAC are laid in MP4 with the index in front, not in Ogg or
ADTS: a browser reads the end of an Ogg or ADTS file before it plays it,
to learn how long it runs, and the end of a sample still being encoded
arrives last.

**Variants**

- `Mp3`: MPEG-1/2 Layer III: plays everywhere.
- `Opus`: Opus in MP4: the best sound for its size.
- `Aac`: AAC-LC in MP4.

#### SampleCodec::PREFERRED

```rust
pub const PREFERRED: [Self; 3] = _
```

Every format, in the order a player should prefer them: the best
sound for the bytes first, the one every player has last.

#### SampleCodec::name

```rust
pub const fn name(self) -> &'static str
```

The format's name in a sample URL's `format` parameter.

#### SampleCodec::from_name

```rust
pub fn from_name(name: &str) -> Option<Self>
```

The format a `format` parameter names, if any.

#### SampleCodec::content_type

```rust
pub const fn content_type(self) -> &'static str
```

The `Content-Type` a sample in this format is served with, which a
player also tests with `canPlayType`.

#### SampleCodec::for_duration

```rust
pub const fn for_duration(self, duration_ms: Option<u64>) -> Self
```

The format a sample of a source is encoded in when this one was asked
for: this one, or MP3 when the source states no duration. An MP4's
index says how long the sample is, and only MP3 plays without it.

#### SampleCodec::content_type_of

```rust
pub fn content_type_of(self, head: &[u8]) -> &'static str
```

The `Content-Type` of a sample asked for in this format whose first
bytes are `head`: this format's, or MP3's for a sample that came out
as MP3 instead ([`Self::for_duration`](#samplecodecfor_duration)).

#### SampleCodec::wire

```rust
pub const fn wire(self) -> u8
```

The format's byte on the worker wire.

#### SampleCodec::from_wire

```rust
pub const fn from_wire(byte: u8) -> Option<Self>
```

The format a wire byte names, if any.

#### SampleCodec::rates

```rust
pub fn rates(self) -> &'static [u32]
```

The sample rates this format is encoded at, in Hz, slowest first.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

## Functions

### mp3_rate_for

```rust
pub fn mp3_rate_for(hz: u32) -> u32
```

The fastest sample rate ([`MP3_RATES_HZ`](#mp3_rates_hz)) no faster than `hz`, or the
slowest when `hz` is below every one.

### source_bitrate

```rust
pub fn source_bitrate(size: u64, duration_ms: Option<u64>) -> Option<u64>
```

The bit rate of a source `size` bytes long that runs `duration_ms`, in
bit/s; `None` when it states no duration.

### opus_lookahead

```rust
pub fn opus_lookahead(rate_hz: u32) -> u64
```

The Opus encoder's look-ahead in `Application::Audio` at `rate_hz`, in samples:
6.5 ms.

## Constants

### AAC_FRAME_SAMPLES

```rust
pub const AAC_FRAME_SAMPLES: u64 = 1024;
```

Samples per channel in one AAC-LC frame.

### AAC_ENCODER_DELAY

```rust
pub const AAC_ENCODER_DELAY: u64 = 2048;
```

Samples per channel FDK-AAC holds back before the first frame that
carries audio (its codec delay for AAC-LC).

### ADTS_HEADER_BYTES

```rust
pub const ADTS_HEADER_BYTES: u64 = 7;
```

Bytes of the ADTS header FDK-AAC writes before each frame, which a sample
drops: its MP4 index describes the frames instead.

### LAME_ENCODER_DELAY

```rust
pub const LAME_ENCODER_DELAY: u64 = 576;
```

Samples of silence LAME puts before the audio (its encoder delay), at
the stream's rate.

### LAME_FLUSH_FRAMES

```rust
pub const LAME_FLUSH_FRAMES: u64 = 2;
```

Frames a sample's layout leaves after the delayed audio for what
LAME's flush writes.

### MP3_RATES_HZ

```rust
pub const MP3_RATES_HZ: [u32; 6] = _;
```

The MP3 sample rates a sample is encoded at, in Hz, slowest first: the
rates (of MPEG-1, -2 and -2.5) at which every frame of a constant bit
rate stream has the same length. The 44.1 kHz family pads some frames
by a byte, so a sample's size could not be known before it is encoded.

### OPUS_PACKET_MS

```rust
pub const OPUS_PACKET_MS: u32 = 20;
```

Opus packet length, in milliseconds.
