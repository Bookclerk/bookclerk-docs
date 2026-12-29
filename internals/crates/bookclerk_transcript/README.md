# bookclerk_transcript

Transcripts of audiobook audio (`docs/adr/transcripts.md`).

The host's `file_transcribe` job turns a stored audio file into text by
running stretches of it through the library's speech-to-text model.
This crate holds the parts of that job that touch no file, no model and
no clock, so they can be tested and fuzzed on their own:

- [`audio`](audio.md) folds the media worker's decoded samples to one channel at
  16,000 samples a second, the form a speech model takes;
- [`plan`](plan.md) says which windows of a file a sampled or a full transcript
  covers;
- [`cut`](cut.md) cuts a window into stretches at pauses and says how much of a
  stretch is speech;
- [`hints`](hints.md) turns an edition's title and names into the hints a run may
  carry;
- [`check`](check.md) says when a stretch's text looks wrong and should be made
  again;
- [`mod@file`](file.md) is the transcript as it is stored beside the audio;
- [`words`](words.md) counts the words of a stored transcript for the search
  index;
- [`passages`](passages.md) says which windows of a stored transcript a
  text-embedding model reads, and makes one vector of several;
- [`captions`](captions.md) cuts a stored transcript into captions and writes them
  as WebVTT;
- [`ebook`](ebook.md) lays a copy's transcript out as chapters of paragraphs and
  writes them as an EPUB file.

Nothing here parses audio: the samples come from the confined media
worker.

| Item | Kind | Summary |
| --- | --- | --- |
| [`samples_ms`](#samples_ms) | function | Milliseconds of audio `samples` speech samples last, rounded down. |
| [`SPEECH_RATE`](#speech_rate) | constant | Samples a second of the audio a speech model takes, one channel. |
| [`SAMPLES_PER_MS`](#samples_per_ms) | constant | Samples in one millisecond of speech audio. |

## Modules

- [`audio`](audio.md): Decoded audio made ready for a speech model: one channel, 16,000 samples a second.
- [`captions`](captions.md): Captions of an audio file, from its transcript.
- [`check`](check.md): Telling when a stretch's text looks wrong.
- [`cut`](cut.md): Cutting speech audio into stretches at pauses.
- [`ebook`](ebook.md): An ebook of an audiobook, from its transcript.
- [`file`](file.md): The transcript as it is stored beside the audio it was made from.
- [`hints`](hints.md): The hints a speech-to-text run of a book carries.
- [`passages`](passages.md): The passages of a transcript a text-embedding model reads (`docs/adr/transcripts.md`, *Vectors*).
- [`plan`](plan.md): Which parts of a file a transcript covers.
- [`words`](words.md): The words of a transcript and how often each is said, for a search by word (`docs/adr/transcripts.md`, *Words*).

## Functions

### samples_ms

```rust
pub fn samples_ms(samples: u64) -> u64
```

Milliseconds of audio `samples` speech samples last, rounded down.

## Constants

### SPEECH_RATE

```rust
pub const SPEECH_RATE: u32 = bookclerk_plugin_abi::AI_SPEECH_SAMPLE_RATE_HZ;
```

Samples a second of the audio a speech model takes, one channel.

### SAMPLES_PER_MS

```rust
pub const SAMPLES_PER_MS: u64 = 16;
```

Samples in one millisecond of speech audio.
