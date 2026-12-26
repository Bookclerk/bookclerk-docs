# bookclerk_plugin_ai_transcriber::features

Audio samples to the encoder's input: log-mel features.

The steps are the ones NVIDIA NeMo's feature extractor applies when a
Parakeet model is trained, so the encoder sees what it learned from:

1. scale 16-bit samples to `-1.0..1.0` and apply pre-emphasis;
2. take a Hann-windowed power spectrum every `hop_samples`, with the
   audio padded by half an FFT on both sides;
3. sum the spectrum into mel bands (Slaney scale, area-normalised
   triangles);
4. take the logarithm, guarded by `2^-24`;
5. shift and scale each band to mean 0 and deviation 1 over the audio.

Everything is arithmetic on slices: no file and no model is read here.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Features`](#features) | struct | The features of one piece of audio. |
| [`FeatureExtractor`](#featureextractor) | struct | Turns samples into features for one model. Built once per loaded model. |
| [`SAMPLE_RATE_HZ`](#sample_rate_hz) | constant | Sample rate of speech audio, fixed by the speech-to-text task. |

## Structs

### Features

```rust
pub struct Features {
    pub mel_bins: usize,
    pub frames: usize,
    pub values: Vec<f32>,
}
```

The features of one piece of audio.

**Fields**

- `mel_bins`: Mel bands per frame.
- `frames`: Frames.
- `values`: The numbers, band by band: `values[band * frames + frame]`, the
  layout `[mel_bins, frames]` the encoder takes.

Implements: `Clone`, `Debug`, `PartialEq`

### FeatureExtractor

```rust
pub struct FeatureExtractor {
    /* private fields */
}
```

Turns samples into features for one model. Built once per loaded model.

#### FeatureExtractor::new

```rust
pub fn new(spec: &FeatureSpec) -> Self
```

Prepares the window, the mel bands and the FFT for a model.

##### Arguments

* `spec` - The feature part of a checked model description.

#### FeatureExtractor::frames_for

```rust
pub fn frames_for(&self, samples: usize) -> usize
```

Frames [`FeatureExtractor::extract`](#featureextractorextract) gives for a number of samples:
one per whole hop, as NeMo counts them.

#### FeatureExtractor::extract

```rust
pub fn extract(&self, samples: &[i16]) -> Features
```

The features of one piece of audio.

##### Arguments

* `samples` - One channel of 16-bit audio at [`SAMPLE_RATE_HZ`](#sample_rate_hz).

##### Returns

One frame per whole hop of audio; no frames for audio shorter than
one hop.

Implements: `Clone`, `Debug`

## Constants

### SAMPLE_RATE_HZ

```rust
pub const SAMPLE_RATE_HZ: u32 = bookclerk_plugin_sdk::AI_SPEECH_SAMPLE_RATE_HZ;
```

Sample rate of speech audio, fixed by the speech-to-text task.
