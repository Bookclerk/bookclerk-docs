# bookclerk_plugin_ai_transcriber::words

Decoded tokens to a transcript: one line of text and a time for every
word.

A vocabulary piece that starts with `▁` (U+2581) starts a word; every
other piece continues the word before it, so punctuation stays on its
word. Pieces written `<like this>` are markers, not text, and are left
out. A piece of only digits that follows a word of letters starts a
word of its own: the vocabulary's digits carry no `▁`, and without the
rule "at 60" would read "at60" (the rule `parakeet-rs`, MIT OR
Apache-2.0, applies for the same models).

| Item | Kind | Summary |
| --- | --- | --- |
| [`Token`](#token) | struct | One token the decoder gave. |
| [`Transcript`](#transcript) | struct | A transcript of one piece of audio. |
| [`WordsError`](#wordserror) | enum | Why tokens could not become a reply. |
| [`assemble`](#assemble) | function | Puts decoded tokens together as a transcript. |

## Structs

### Token

```rust
pub struct Token {
    pub piece: usize,
    pub frame: usize,
    pub frames: usize,
    pub probability: f32,
}
```

One token the decoder gave.

**Fields**

- `piece`: Index of the vocabulary piece.
- `frame`: Encoder frame the token was given at.
- `frames`: Encoder frames the model says the token lasts; 0 when it gave more
  tokens for the same frame.
- `probability`: Probability the model gave the piece, 0 to 1.

Implements: `Clone`, `Copy`, `Debug`, `PartialEq`

### Transcript

```rust
pub struct Transcript {
    pub text: String,
    pub words: Vec<AiSpeechWord>,
    pub confidence: Option<u32>,
}
```

A transcript of one piece of audio.

**Fields**

- `text`: The words, in order, joined by single spaces.
- `words`: Every word with its time.
- `confidence`: How sure the model was, 1 to 100; `None` when it gave no words.

Implements: `Clone`, `Debug`, `PartialEq`

## Enums

### WordsError

```rust
pub enum WordsError {
    TooLong,
}
```

Why tokens could not become a reply.

**Variants**

- `TooLong`: More words, or more text, than one reply holds.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Error`, `From<WordsError>`, `PartialEq`

## Functions

### assemble

```rust
pub fn assemble(
    tokens: &[Token],
    vocabulary: &[String],
    ms_per_frame: u32,
    audio_ms: u32,
    word_times: bool,
) -> Result<Transcript, WordsError>
```

Puts decoded tokens together as a transcript.

#### Arguments

* `tokens` - The tokens in the order the decoder gave them.
* `vocabulary` - The model's pieces; a token of another index is left
  out.
* `ms_per_frame` - Milliseconds one encoder frame stands for.
* `audio_ms` - Length of the audio; no time is later.
* `word_times` - Whether the reply lists words; without it only the
  text and the confidence are given.

#### Errors

[`WordsError::TooLong`](#wordserror) when the words or the text do not fit one reply.
