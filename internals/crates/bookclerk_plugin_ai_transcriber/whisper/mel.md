# bookclerk_plugin_ai_transcriber::whisper::mel

Audio samples to a Whisper encoder's input.

Every Whisper model hears a window of 30 seconds as 3,000 frames of
log-mel features, and shorter audio as the same window with silence
after it. The steps are the ones of OpenAI's own program:

1. scale 16-bit samples to `-1.0..1.0`, with 200 samples mirrored
   before the window and after it;
2. take a Hann-windowed power spectrum of 400 samples every 160;
3. sum the spectrum into mel bands (Slaney scale, area-normalised
   triangles up to 8 kHz);
4. take the base-10 logarithm, guarded by `1e-10`;
5. raise everything to within 8 of the loudest value, then map `v` to
   `(v + 4) / 4`.

A spectrum of 400 samples is not a power of two, so the transform here
halves the problem while its size is even and sums directly below that
(sixteen sums over 25 samples each).

| Item | Kind | Summary |
| --- | --- | --- |
| [`WhisperMel`](#whispermel) | struct | Turns samples into a Whisper encoder's input. Built once per loaded model. |
| [`WINDOW_FRAMES`](#window_frames) | constant | Frames of features in one window. |
| [`WINDOW_SAMPLES`](#window_samples) | constant | Samples in one window: 30 seconds. |

## Structs

### WhisperMel

```rust
pub struct WhisperMel {
    /* private fields */
}
```

Turns samples into a Whisper encoder's input. Built once per loaded
model.

#### WhisperMel::new

```rust
pub fn new(mel_bins: usize) -> Self
```

Prepares the window, the mel bands and the transform.

##### Arguments

* `mel_bins` - Mel bands the model takes (80 or 128).

#### WhisperMel::mel_bins

```rust
pub fn mel_bins(&self) -> usize
```

Mel bands per frame.

#### WhisperMel::extract

```rust
pub fn extract(&self, samples: &[i16]) -> Vec<f32>
```

The features of one window of audio.

##### Arguments

* `samples` - One channel of 16-bit audio at 16 kHz. What is past
  30 seconds is not heard.

##### Returns

`mel_bins * 3000` numbers, band by band: the layout
`[mel_bins, 3000]` the encoder takes.

Implements: `Clone`, `Debug`

## Constants

### WINDOW_FRAMES

```rust
pub const WINDOW_FRAMES: usize = 3000;
```

Frames of features in one window.

### WINDOW_SAMPLES

```rust
pub const WINDOW_SAMPLES: usize = _;
```

Samples in one window: 30 seconds.
