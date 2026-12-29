# bookclerk_plugin_ai_transcriber::whisper::loudness

How loud a piece of audio is, hundredth of a second by hundredth.

Whisper writes words for audio without speech ("you" for silence), and
the times worked out for its words give a pause to the word after it.
Both are repaired with the audio's loudness alone: audio that is
silent or level throughout is not passed to the model
([`Loudness::has_speech`](#loudnesshas_speech)), and the quiet stretches between words
([`Loudness::gaps`](#loudnessgaps)) are where word edges are moved out of.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Gap`](#gap) | struct | A quiet stretch of audio, in milliseconds from the audio's start. |
| [`Loudness`](#loudness) | struct | The loudness of one piece of audio. |

## Structs

### Gap

```rust
pub struct Gap {
    pub start_ms: u32,
    pub end_ms: u32,
}
```

A quiet stretch of audio, in milliseconds from the audio's start.

**Fields**

- `start_ms`: Where the quiet begins.
- `end_ms`: Where sound begins again, or the audio ends.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### Loudness

```rust
pub struct Loudness {
    /* private fields */
}
```

The loudness of one piece of audio.

#### Loudness::of

```rust
pub fn of(samples: &[i16]) -> Self
```

Measures a piece of audio.

##### Arguments

* `samples` - One channel of 16-bit audio at 16 kHz.

#### Loudness::has_speech

```rust
pub fn has_speech(&self) -> bool
```

Whether the audio may hold speech: long enough to judge, not
silent and not one level sound.

Half a second of sound above the rest is enough, wherever it is:
a few words in a long silence are speech.

#### Loudness::gaps

```rust
pub fn gaps(&self, least_ms: u32) -> Vec<Gap>
```

The quiet stretches of the audio.

##### Arguments

* `least_ms` - Shortest stretch to list.

##### Returns

The stretches in order; none for audio too short to judge. A
stretch ends where sound holds for most of the next 60 ms, so a
click does not end it.

Implements: `Clone`, `Debug`, `PartialEq`
