# bookclerk_transcript::cut

Cutting speech audio into stretches at pauses.

A speech model takes a stretch of limited length, and a stretch cut in
the middle of a word loses the word (measured: fixed 25-second cuts
lost a name at a cut). A [`Cutter`](#cutter) takes 16 kHz mono samples as they
arrive and hands out stretches that end in a pause where the audio has
one: it measures how loud each 20 ms of audio is, calls the quiet ones
a pause, and cuts in the middle of the longest pause between the
shortest and the longest stretch it may make. Audio with no pause there
is cut at its quietest moment.

Each stretch also says how much of it is speech, so a stretch of
silence need not be run at all and a stretch of clear speech that came
back with little text can be made again ([`crate::check`](check.md)).

| Item | Kind | Summary |
| --- | --- | --- |
| [`StretchLimits`](#stretchlimits) | struct | How long the stretches of a `Cutter` may be. |
| [`Stretch`](#stretch) | struct | One stretch of audio to run through a speech model. |
| [`Cutter`](#cutter) | struct | Cuts 16 kHz mono audio into stretches as it arrives. |
| [`frame_levels`](#frame_levels) | function | How loud each whole frame of `samples` is: the root of the mean square of its samples, 0 to 32,768. |
| [`pause_level`](#pause_level) | function | The loudness at or below which a frame counts as a pause, judged from the frames themselves: a little above the quiet tenth of them, on the way to the loud tenth, at most half the loud tenth and never under the `SILENCE_FLOOR`. |
| [`stretches`](#stretches) | function | Cuts a whole piece of audio into stretches. |
| [`FRAME_SAMPLES`](#frame_samples) | constant | Samples in one measured frame: 20 ms. |
| [`FRAME_MS`](#frame_ms) | constant | Milliseconds one frame lasts. |

## Structs

### StretchLimits

```rust
pub struct StretchLimits {
    pub min_ms: u64,
    pub max_ms: u64,
}
```

How long the stretches of a [`Cutter`](#cutter) may be.

**Fields**

- `min_ms`: Shortest stretch cut at a pause, in milliseconds; only the last
  stretch of the audio may be shorter.
- `max_ms`: Longest stretch, in milliseconds.

#### StretchLimits::for_model

```rust
pub fn for_model(model_max_ms: u64) -> Self
```

The stretches a book is cut into: about 25 seconds, the length at
which the measured models lose the fewest words, and never more
than the model takes.

##### Arguments

* `model_max_ms` - The longest audio the model takes in one run.

#### StretchLimits::halved

```rust
pub fn halved(self) -> Self
```

Limits for making a stretch again in shorter pieces: half as long.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### Stretch

```rust
pub struct Stretch {
    pub start_sample: u64,
    pub samples: Vec<i16>,
    pub voiced_ms: u64,
}
```

One stretch of audio to run through a speech model.

**Fields**

- `start_sample`: Where the stretch starts, in samples from the start of the audio
  the cutter was given.
- `samples`: The stretch's samples.
- `voiced_ms`: How much of the stretch is louder than a pause, in milliseconds.

#### Stretch::start_ms

```rust
pub fn start_ms(&self) -> u64
```

Where the stretch starts, in milliseconds from the start of the
cutter's audio, rounded down.

#### Stretch::duration_ms

```rust
pub fn duration_ms(&self) -> u64
```

How long the stretch is, in milliseconds, rounded up.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Cutter

```rust
pub struct Cutter {
    /* private fields */
}
```

Cuts 16 kHz mono audio into stretches as it arrives.

#### Cutter::new

```rust
pub fn new(limits: StretchLimits) -> Self
```

Starts a cutter.

#### Cutter::push

```rust
pub fn push(&mut self, samples: &[i16])
```

Takes the next samples.

#### Cutter::held_samples

```rust
pub fn held_samples(&self) -> usize
```

Samples held and not yet handed out.

#### Cutter::next_stretch

```rust
pub fn next_stretch(&mut self, ended: bool) -> Option<Stretch>
```

The next stretch, when enough audio is held to choose its end.

##### Arguments

* `ended` - Whether no more audio will be pushed. Until then a
  stretch is handed out only once more than the longest stretch's
  worth of audio is held; after, the rest is handed out too.

##### Returns

The stretch, or `None` when more audio is needed or none is left.

Implements: `Debug`

## Functions

### frame_levels

```rust
pub fn frame_levels(samples: &[i16]) -> Vec<u32>
```

How loud each whole frame of `samples` is: the root of the mean square
of its samples, 0 to 32,768.

### pause_level

```rust
pub fn pause_level(levels: &[u32]) -> u32
```

The loudness at or below which a frame counts as a pause, judged from
the frames themselves: a little above the quiet tenth of them, on the
way to the loud tenth, at most half the loud tenth and never under the
`SILENCE_FLOOR`.

### stretches

```rust
pub fn stretches(samples: &[i16], limits: StretchLimits) -> Vec<Stretch>
```

Cuts a whole piece of audio into stretches.

#### Arguments

* `samples` - 16 kHz mono samples.
* `limits` - How long the stretches may be.

## Constants

### FRAME_SAMPLES

```rust
pub const FRAME_SAMPLES: usize = 320;
```

Samples in one measured frame: 20 ms.

### FRAME_MS

```rust
pub const FRAME_MS: u64 = 20;
```

Milliseconds one frame lasts.
