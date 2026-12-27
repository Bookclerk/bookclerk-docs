# bookclerk_transcript::file

The transcript as it is stored beside the audio it was made from.

A transcript file is UTF-8 text of JSON lines, each ended by a line
feed. The first line is the [`Header`]: which model wrote the text,
how much of the audio was listened to, and whether the words carry
times. Every further line is one [`Stretch`](#stretch) of the audio that held
speech, in order: where it starts and ends, the text, and the words
with their times.

```text
{"transcript":1,"model":"@transcriber/parakeet-tdt-v3","revision":"sha256:…","mode":"sample","duration_ms":36000000,"word_times":true,"covered":[[1065000,1185000]]}
{"s":1065000,"e":1088400,"t":"It is a truth universally acknowledged,","c":97,"w":[["It",1065080,1065240],["is",1065240,1065400]]}
```

The file sits on a storage destination, where anything may rewrite it,
and a linked library may send one along with the audio, so
[`Transcript::parse`](#transcriptparse) treats it as untrusted: it is bounded in size,
and every time, word and name in it is checked against the rules a
model's reply is held to before anything is rendered from it.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Header`](#header) | struct | The first line of a transcript file. |
| [`Word`](#word) | struct | One word of a stretch with its place in the audio file. |
| [`Stretch`](#stretch) | struct | One stretch of audio that held speech. |
| [`Transcript`](#transcript) | struct | A transcript: its header and its stretches in order. |
| [`TranscriptError`](#transcripterror) | enum | Why a transcript file is refused. |
| [`FORMAT`](#format) | constant | The number in a header's `transcript` field: this layout. |
| [`MAX_FILE_BYTES`](#max_file_bytes) | constant | Largest transcript file read, in bytes. A full transcript of a 100-hour book with word times is about 30 MiB. |
| [`MAX_LINE_BYTES`](#max_line_bytes) | constant | Longest line read, in bytes: the longest text a model may write and the most words, each with the longest times, fit in under 200 KiB. |
| [`MAX_STRETCHES`](#max_stretches) | constant | Most stretches in one transcript: 1,000 hours cut every 25 seconds is 144,000. |
| [`MAX_COVERED_SPANS`](#max_covered_spans) | constant | Most spans of audio a header lists as listened to. |
| [`MAX_REVISION_BYTES`](#max_revision_bytes) | constant | Longest model revision, in bytes, as the model contract has it. |
| [`MAX_LANGUAGE_TAG_BYTES`](#max_language_tag_bytes) | constant | Longest language tag, in bytes, as the model contract has it. |

## Structs

### Header

```rust
pub struct Header {
    pub transcript: u32,
    pub model: String,
    pub revision: String,
    pub mode: Mode,
    pub duration_ms: u64,
    pub language: Option<String>,
    pub word_times: bool,
    pub covered: Vec<(u64, u64)>,
}
```

The first line of a transcript file.

**Fields**

- `transcript`: The layout: [`FORMAT`](#format).
- `model`: Full name of the model that wrote the text
  (`@<plugin id>/<model id>`): one line of at most 192 bytes.
- `revision`: The model's revision when it wrote the text: 1 to
  [`MAX_REVISION_BYTES`](#max_revision_bytes) bytes of printable ASCII without spaces.
- `mode`: Whether the file was sampled or listened to whole.
- `duration_ms`: Length of the audio file, in milliseconds; at most 1,000 hours.
- `language`: The language the model was told or said it wrote, as a BCP 47
  tag, when one is known.
- `word_times`: Whether the stretches carry a time for every word.
- `covered`: The spans of the audio that were listened to, as `[start, end]` in
  milliseconds, in order and apart. Audio in a span with no stretch
  over it held no speech.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### Word

```rust
pub struct Word(pub String, pub u64, pub u64);
```

One word of a stretch with its place in the audio file.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### Stretch

```rust
pub struct Stretch {
    pub start_ms: u64,
    pub end_ms: u64,
    pub text: String,
    pub confidence: Option<u8>,
    pub words: Vec<Word>,
}
```

One stretch of audio that held speech.

**Fields**

- `start_ms`: Where the stretch starts, in milliseconds from the start of the
  file.
- `end_ms`: Where it ends; after it starts.
- `text`: What was said: one line of 1 to 16,384 bytes.
- `confidence`: How sure the model was of the text, 1 to 100, when it said.
- `words`: The words of the text in spoken order, each inside the stretch;
  empty unless the header says `word_times`.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### Transcript

```rust
pub struct Transcript {
    pub header: Header,
    pub stretches: Vec<Stretch>,
}
```

A transcript: its header and its stretches in order.

**Fields**

- `header`: The first line.
- `stretches`: The stretches that held speech, in order, none overlapping.

#### Transcript::check

```rust
pub fn check(&self) -> Result<(), TranscriptError>
```

Checks every rule of the layout.

##### Errors

[`TranscriptError::Field`](#transcripterror) for the first field that breaks a rule,
and [`TranscriptError::TooLarge`](#transcripterror) for more than [`MAX_STRETCHES`](#max_stretches)
stretches.

#### Transcript::parse

```rust
pub fn parse(bytes: &[u8]) -> Result<Self, TranscriptError>
```

Reads a transcript file.

##### Arguments

* `bytes` - The whole file.

##### Errors

[`TranscriptError`](#transcripterror) for a file that is too large, cut short, not
this layout's JSON, or that breaks one of its rules.

#### Transcript::to_bytes

```rust
pub fn to_bytes(&self) -> Result<Vec<u8>, TranscriptError>
```

Writes the transcript as a file.

##### Errors

What [`Transcript::check`](#transcriptcheck) refuses, and
[`TranscriptError::TooLarge`](#transcripterror) for a file or line over the limits
[`Transcript::parse`](#transcriptparse) reads.

#### Transcript::text

```rust
pub fn text(&self) -> String
```

The text of the transcript: one line for each stretch.

#### Transcript::covered_ms

```rust
pub fn covered_ms(&self) -> u64
```

How much audio was listened to, in milliseconds.

#### Transcript::word_count

```rust
pub fn word_count(&self) -> u64
```

The number of words in the text, counted at white space.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### TranscriptError

```rust
pub enum TranscriptError {
    TooLarge,
    Unfinished,
    Syntax { line: usize, reason: String },
    Field { line: usize, field: &'static str },
}
```

Why a transcript file is refused.

**Variants**

- `TooLarge`: The file is longer than [`MAX_FILE_BYTES`](#max_file_bytes), a line is longer than
  [`MAX_LINE_BYTES`](#max_line_bytes), or there are more than [`MAX_STRETCHES`](#max_stretches) lines.
- `Unfinished`: The file is empty or does not end in a line feed.
- `Syntax`: A line is not the JSON this layout has. Lines count from 1.
  - `line`: The line, counting the header as 1.
  - `reason`: What the JSON reader said.
- `Field`: A field holds a value this layout does not allow. Lines count
  from 1.
  - `line`: The line, counting the header as 1.
  - `field`: The field, by its name in the file.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Constants

### FORMAT

```rust
pub const FORMAT: u32 = 1;
```

The number in a header's `transcript` field: this layout.

### MAX_FILE_BYTES

```rust
pub const MAX_FILE_BYTES: usize = _;
```

Largest transcript file read, in bytes. A full transcript of a
100-hour book with word times is about 30 MiB.

### MAX_LINE_BYTES

```rust
pub const MAX_LINE_BYTES: usize = _;
```

Longest line read, in bytes: the longest text a model may write and
the most words, each with the longest times, fit in under 200 KiB.

### MAX_STRETCHES

```rust
pub const MAX_STRETCHES: usize = _;
```

Most stretches in one transcript: 1,000 hours cut every 25 seconds
is 144,000.

### MAX_COVERED_SPANS

```rust
pub const MAX_COVERED_SPANS: usize = 4096;
```

Most spans of audio a header lists as listened to.

### MAX_REVISION_BYTES

```rust
pub const MAX_REVISION_BYTES: usize = 128;
```

Longest model revision, in bytes, as the model contract has it.

### MAX_LANGUAGE_TAG_BYTES

```rust
pub const MAX_LANGUAGE_TAG_BYTES: usize = 35;
```

Longest language tag, in bytes, as the model contract has it.
