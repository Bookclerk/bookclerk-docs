# bookclerk_transcript::audio

Decoded audio made ready for a speech model: one channel, 16,000
samples a second.

The media worker hands out a file's samples at the rate and channel
count the file was encoded with. A [`Resampler`](#resampler) folds the channels to
one by averaging them and changes the rate with a windowed-sinc filter
that removes what the lower rate cannot carry, so speech above 8 kHz
does not fold back into the band the model listens to. Audio that is
already 16 kHz mono passes through unchanged.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Resampler`](#resampler) | struct | Turns interleaved samples at any rate into 16 kHz mono, a piece at a time. |
| [`AudioError`](#audioerror) | enum | Why a `Resampler` could not be started. |
| [`MAX_INPUT_RATE`](#max_input_rate) | constant | Highest input sample rate taken, in Hz. |
| [`MAX_INPUT_CHANNELS`](#max_input_channels) | constant | Most interleaved input channels taken. |

## Structs

### Resampler

```rust
pub struct Resampler {
    /* private fields */
}
```

Turns interleaved samples at any rate into 16 kHz mono, a piece at a
time.

#### Resampler::new

```rust
pub fn new(rate: u32, channels: u8) -> Result<Self, AudioError>
```

Starts a resampler for input of `rate` samples a second per channel
in `channels` interleaved channels.

##### Errors

[`AudioError`](#audioerror) for a rate or channel count outside what is taken.

#### Resampler::push

```rust
pub fn push(&mut self, interleaved: &[i16], out: &mut Vec<i16>)
```

Takes the next piece of interleaved input and appends the 16 kHz
mono samples it completes to `out`.

##### Arguments

* `interleaved` - Samples in channel order; a piece may end in the
  middle of a frame, and the next piece continues it.
* `out` - Where the output samples are appended.

#### Resampler::finish

```rust
pub fn finish(&mut self, out: &mut Vec<i16>)
```

Ends the input and appends the last output samples to `out`. A
frame cut short by the end of the input is dropped.

Implements: `Debug`

## Enums

### AudioError

```rust
pub enum AudioError {
    Rate(u32),
    Channels(u8),
}
```

Why a [`Resampler`](#resampler) could not be started.

**Variants**

- `Rate`: The sample rate is zero or more than [`MAX_INPUT_RATE`](#max_input_rate).
- `Channels`: There are no channels or more than [`MAX_INPUT_CHANNELS`](#max_input_channels).

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Constants

### MAX_INPUT_RATE

```rust
pub const MAX_INPUT_RATE: u32 = 384_000;
```

Highest input sample rate taken, in Hz.

### MAX_INPUT_CHANNELS

```rust
pub const MAX_INPUT_CHANNELS: u8 = 8;
```

Most interleaved input channels taken.
