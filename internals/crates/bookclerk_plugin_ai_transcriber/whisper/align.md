# bookclerk_plugin_ai_transcriber::whisper::align

A time for every word Whisper wrote.

Whisper does not write word times. They are worked out from its
cross-attention: how much the decoder listened to each 20 ms of the
audio while it wrote each token. As in OpenAI's own program, the
attention of the heads known to follow the speech is normalised,
smoothed over seven frames and averaged, and the best path through
tokens and frames that never goes back ([`token_frames`](#token_frames)) says where
each token begins.

The path has to spend a pause somewhere and mostly gives it to the
word after it, so a caption would come up early. [`leave_pauses`](#leave_pauses)
moves word edges out of the quiet stretches the audio's loudness
shows.

Everything here is arithmetic on slices; no model is run.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Attention`](#attention) | struct | The attention of the alignment heads over one run. |
| [`TimedWord`](#timedword) | struct | One word with its time in the audio. |
| [`token_frames`](#token_frames) | function | The frame at which each token begins. |
| [`words`](#words) | function | The words of a transcript, each from the token its first letter is in to the token after its last. |
| [`leave_pauses`](#leave_pauses) | function | Moves word edges out of pauses. |
| [`FRAME_MS`](#frame_ms) | constant | Milliseconds one attention frame stands for. |

## Structs

### Attention

```rust
pub struct Attention {
    pub heads: usize,
    pub rows: usize,
    pub width: usize,
    pub values: Vec<f32>,
}
```

The attention of the alignment heads over one run.

**Fields**

- `heads`: Heads.
- `rows`: Decoder steps, one row each. Row `r` belongs to the step that read
  token `r` and wrote token `r + 1`.
- `width`: Frames per row.
- `values`: `heads * rows * width` numbers, head by head and row by row.

Implements: `Clone`, `Debug`, `PartialEq`

### TimedWord

```rust
pub struct TimedWord {
    pub text: String,
    pub start_ms: u32,
    pub end_ms: u32,
}
```

One word with its time in the audio.

**Fields**

- `text`: The word as written, with its punctuation.
- `start_ms`: Where it begins, in milliseconds.
- `end_ms`: Where it ends, in milliseconds.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Functions

### token_frames

```rust
pub fn token_frames(attention: &Attention, skip: usize, frames: usize) -> Vec<usize>
```

The frame at which each token begins.

#### Arguments

* `attention` - The attention of one run.
* `skip` - Leading rows that wrote control tokens. They take part in
  normalising and get no frame.
* `frames` - Frames that hold sound; the rest of each row is not read.

#### Returns

For each row after the skipped ones, the frame at which the token it
wrote begins, never going back. Empty when the attention is not the
size it states or has no row to place.

### words

```rust
pub fn words(text: &[u8], ends: &[usize], starts_ms: &[u32]) -> Vec<TimedWord>
```

The words of a transcript, each from the token its first letter is in
to the token after its last.

#### Arguments

* `text` - The transcript's bytes.
* `ends` - For each token, the length of the text up to and including
  it.
* `starts_ms` - Where each token begins, then where the last one ends:
  one more than there are tokens.

#### Returns

The words split at white space. Punctuation stays on its word and
does not stretch it: a word lasts from its first letter or digit to
its last. Empty when `starts_ms` is not one longer than `ends`.

### leave_pauses

```rust
pub fn leave_pauses(words: &mut [TimedWord], gaps: &[Gap])
```

Moves word edges out of pauses.

For each pause, the word that mostly sounds after it starts at the
pause's end when it began inside or shortly after the pause, and the
word before it ends at the pause's start when it ran into the pause.
Words away from a pause are left as they are.

#### Arguments

* `words` - The words in order.
* `gaps` - The quiet stretches of the same audio, in order.

## Constants

### FRAME_MS

```rust
pub const FRAME_MS: u32 = 20;
```

Milliseconds one attention frame stands for.
