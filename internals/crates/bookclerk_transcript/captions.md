# bookclerk_transcript::captions

Captions of an audio file, from its transcript.

A stretch of a transcript is as long as the speech model listened in
one run, far more than fits on a screen at once. [`cues`](#cues) cuts the
stretches into cues a reader can follow, and [`to_vtt`](#to_vtt) writes them as
a WebVTT file. Where the transcript has a time for every word a cue
starts and ends with its words; where it has none, a stretch's time is
shared among its cues by the length of their text, which is close
enough to read along and not enough to highlight a word.

Times are milliseconds from the start of the audio file, as in the
transcript: one caption file belongs to one audio file.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Cue`](#cue) | struct | One caption: text shown from a time to a time. |
| [`cues`](#cues) | function | The captions of a transcript, in order, none overlapping. |
| [`to_vtt`](#to_vtt) | function | `cues` as a WebVTT file. |
| [`FORMAT`](#format) | constant | Names the rules below: raised whenever the same transcript would be cut into other cues, so a caller holding captions of older rules reads them again. |
| [`LINE_CHARS`](#line_chars) | constant | Most characters on one line of a cue. |
| [`CUE_CHARS`](#cue_chars) | constant | Most characters in one cue: two lines. A single word longer than a line is a cue of its own. |
| [`CUE_MS`](#cue_ms) | constant | Longest a cue stays up, in milliseconds, when its words say when they are spoken. |
| [`PAUSE_MS`](#pause_ms) | constant | A silence between two words, in milliseconds, from which the second starts a new cue. |

## Structs

### Cue

```rust
pub struct Cue {
    pub start_ms: u64,
    pub end_ms: u64,
    pub lines: Vec<String>,
}
```

One caption: text shown from a time to a time.

**Fields**

- `start_ms`: When the cue appears, in milliseconds from the start of the file.
- `end_ms`: When it goes; after it appears.
- `lines`: One or two lines of at most [`LINE_CHARS`](#line_chars) characters each, or one
  line that is a single longer word; without line breaks inside,
  never empty.

#### Cue::text

```rust
pub fn text(&self) -> String
```

The cue's words on one line.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Functions

### cues

```rust
pub fn cues(transcript: &Transcript) -> Vec<Cue>
```

The captions of a transcript, in order, none overlapping.

A cue ends at the end of a stretch, before a word that would make it
longer than [`CUE_CHARS`](#cue_chars), after [`CUE_MS`](#cue_ms), at a silence of
[`PAUSE_MS`](#pause_ms), and after a sentence once it holds a line of text. The
last three need a time for every word; without them a stretch's cues
follow from its text alone. Every word of the transcript is in
exactly one cue, in spoken order.

#### Arguments

* `transcript` - One audio file's transcript.

### to_vtt

```rust
pub fn to_vtt(cues: &[Cue]) -> String
```

`cues` as a WebVTT file.

#### Arguments

* `cues` - The captions, in order ([`cues`](#cues)).

## Constants

### FORMAT

```rust
pub const FORMAT: u32 = 1;
```

Names the rules below: raised whenever the same transcript would be
cut into other cues, so a caller holding captions of older rules reads
them again.

### LINE_CHARS

```rust
pub const LINE_CHARS: usize = 42;
```

Most characters on one line of a cue.

### CUE_CHARS

```rust
pub const CUE_CHARS: usize = _;
```

Most characters in one cue: two lines. A single word longer than a
line is a cue of its own.

### CUE_MS

```rust
pub const CUE_MS: u64 = 7_000;
```

Longest a cue stays up, in milliseconds, when its words say when they
are spoken.

### PAUSE_MS

```rust
pub const PAUSE_MS: u64 = 700;
```

A silence between two words, in milliseconds, from which the second
starts a new cue.
