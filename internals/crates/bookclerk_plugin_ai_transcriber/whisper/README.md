# bookclerk_plugin_ai_transcriber::whisper

Transcribing with an OpenAI Whisper model.

A run hears at most 30 seconds:

1. Audio that is silent or one level sound is not passed to the model
   ([`loudness`](loudness.md)): Whisper writes a word for it.
2. [`mel`](mel.md) turns the samples into the features the model was trained
   on and the encoder turns those into frames ([`graphs`](graphs.md)).
3. The decoder writes the text token by token, always the most likely
   one. Hints are passed as the text said before, which makes the
   model spell the names in them the same way.
4. A run that wrote up to its limit or very few words for its length
   has looped or skipped speech, which hints can set off. It is
   written again without hints and the better text kept.
5. [`align`](align.md) gives each word its time from the decoder's attention.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Whisper`](#whisper) | struct | A loaded Whisper model. |
| [`WhisperError`](#whispererror) | enum | Why a Whisper run failed. |

## Modules

- [`align`](align.md): A time for every word Whisper wrote.
- [`graphs`](graphs.md): Running a Whisper model's three graphs with `rten`.
- [`loudness`](loudness.md): How loud a piece of audio is, hundredth of a second by hundredth.
- [`mel`](mel.md): Audio samples to a Whisper encoder's input.
- [`vocabulary`](vocabulary.md): Text to a Whisper model's tokens and back.

## Structs

### Whisper

```rust
pub struct Whisper {
    /* private fields */
}
```

A loaded Whisper model.

#### Whisper::load

```rust
pub fn load(
    spec: &WhisperSpec,
    languages: &[LanguageTag],
    encoder: Vec<u8>,
    first: Vec<u8>,
    later: Vec<u8>,
    tokens: TokenTable,
    threads: usize,
) -> Result<Self, EngineError>
```

Loads a Whisper model from files already checked against the model
description.

##### Arguments

* `spec` - The Whisper part of a checked description.
* `languages` - The description's languages.
* `encoder` - The encoder graph file.
* `first` - The first-step decoder graph file.
* `later` - The later-step decoder graph file.
* `tokens` - The token table.
* `threads` - Threads a run may use, at least one.

##### Errors

What [`Graphs::load`](graphs.md#graphsload) reports.

#### Whisper::vocabulary

```rust
pub fn vocabulary(&self) -> &Vocabulary
```

The model's vocabulary.

#### Whisper::transcribe

```rust
pub fn transcribe(
    &self,
    samples: &[i16],
    language: Option<&str>,
    hints: &[String],
    audio_ms: u32,
    word_times: bool,
) -> Result<(Transcript, Option<&LanguageTag>), WhisperError>
```

Transcribes one piece of audio.

##### Arguments

* `samples` - One channel of 16-bit audio at 16 kHz, at most 30
  seconds.
* `language` - The language spoken, when known; otherwise the
  model's own guess is used.
* `hints` - Names and words the audio may hold.
* `audio_ms` - Length of the audio in milliseconds.
* `word_times` - Whether the reply lists words with their times.

##### Returns

The transcript and the language it was written in; `None` for
audio without speech, which gets an empty transcript.

##### Errors

[`WhisperError::Engine`](#whispererror) when a graph fails and
[`WhisperError::Words`](#whispererror) when the text does not fit one reply.

Implements: `Debug`

## Enums

### WhisperError

```rust
pub enum WhisperError {
    Engine(EngineError),
    Words(WordsError),
}
```

Why a Whisper run failed.

**Variants**

- `Engine`: A graph failed.
- `Words`: The model gave more text than a reply holds.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `From<EngineError>`, `From<WhisperError>`, `From<WordsError>`, `PartialEq`
