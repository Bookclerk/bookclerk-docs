# bookclerk_model_pack

Layout of an embedding model on disk.

A text-embedding model has a vocabulary table with one row per token,
and that table is most of the download: 98 MB of bekko-a8m's 130 MB.
A library uses a handful of languages, so the table is shipped in
parts. One model directory holds:

| File | What it is |
| --- | --- |
| `model.json` | The [`PackManifest`]: what the model is and the size and SHA-256 of every other file. |
| graph (`core.onnx`) | The ONNX graph with its token tables turned into graph inputs and its layers' weights rounded to 8 bits. |
| tokenizer (`tokenizer.spm.fb`) | The whole vocabulary as a SentencePiece Lite model. |
| base rows (`base.rows`) | Table rows every text needs: special tokens, single characters, bytes. |
| language rows (`<tag>.rows`) | The other rows the texts of one language use. |

The model plugin tokenizes with the whole vocabulary, looks each token's
row up in the row packs it has, reads and checks only the blocks those
rows are in and passes the rows to the graph. Token ids for a text are
therefore the published model's own ids whichever packs are present.

Everything here is sans-IO: functions take bytes and return validated
values, so the plugin, the pack builder's tests and the fuzzers run the
same code. See `docs/internals/model-packs.md`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`GraphSpec`](#graphspec) | struct | The cut ONNX graph and the names it uses. |
| [`LanguageTag`](#languagetag) | struct | A language tag naming a language pack: lowercase letters and digits in `-`-separated parts of 1 to 8 characters, at most 35 bytes (`en`, `pt-br`). |
| [`PackFile`](#packfile) | struct | One file of a model directory, with what its content must be. |
| [`PackFileName`](#packfilename) | struct | A file name inside a model directory: 1 to 64 lowercase letters, digits, `.`, `_` and `-`, starting with a letter or digit. |
| [`PackManifest`](#packmanifest) | struct | `model.json`: one embedding model, cut for row packs. |
| [`RowPackSpec`](#rowpackspec) | struct | One row pack of a model directory (see `RowIndex` for its layout). |
| [`Sha256Hex`](#sha256hex) | struct | A SHA-256 digest as 64 lowercase hexadecimal characters. |
| [`TableSpec`](#tablespec) | struct | One token table the graph takes as an input: `[tokens, width]`. |
| [`TokenizerSpec`](#tokenizerspec) | struct | The tokenizer and how a text is framed for the model. |
| [`RowIndex`](#rowindex) | struct | Where a row pack keeps each token's row: its checked head, without the rows. |
| [`RowPlace`](#rowplace) | struct | Where one token's row is: the block to read and the row's place in it. |
| [`FeatureSpec`](#featurespec) | struct | How audio samples become the encoder's input: log-mel features as NeMo computes them, normalised per band over the audio passed. |
| [`SpeechManifest`](#speechmanifest) | struct | `model.json` of one speech model. |
| [`TdtDecoderSpec`](#tdtdecoderspec) | struct | The decoder and joint graph of a transducer with a duration head. |
| [`TdtEncoderSpec`](#tdtencoderspec) | struct | The encoder graph of a transducer model and the names it uses. |
| [`TokenTable`](#tokentable) | struct | The text of every token of a model, by token id. |
| [`WhisperSpec`](#whisperspec) | struct | What differs between Whisper models, and the files of one. |
| [`Element`](#element) | enum | Element type of a token table. |
| [`Pooling`](#pooling) | enum | How the graph's output becomes one vector per text. |
| [`ModelKind`](#modelkind) | enum | What a `model.json` with a `kind` describes. A description without the field is an embedding model's (`crate::PackManifest`). |
| [`SpeechArchitecture`](#speecharchitecture) | enum | How a speech model is built, with its graphs. |
| [`ModelDescription`](#modeldescription) | enum | A `model.json` of either kind: what the host needs to know to download a model, whichever plugin runs it. |
| [`PackError`](#packerror) | enum | Why a model directory's file was refused. |
| [`file_matches`](#file_matches) | function | Whether a file on disk has a given length and SHA-256, read in pieces so its size never matters to memory. |
| [`reader_matches`](#reader_matches) | function | Whether what `reader` gives until its end has a given length and SHA-256, read in pieces so its size never matters to memory. |
| [`encode_rows`](#encode_rows) | function | Writes a row pack. |
| [`revision`](#revision) | function | The revision of a loaded model: a digest of its description, which lists the digest of every file, and of the languages loaded. |
| [`MANIFEST_FILE`](#manifest_file) | constant | Name of the model description inside a model directory. |
| [`MAX_LANGUAGES`](#max_languages) | constant | Most language packs one model lists. |
| [`MAX_LITERAL_PIECES`](#max_literal_pieces) | constant | Most literal pieces a tokenizer lists (bekko-a8m has 142). |
| [`MAX_MANIFEST_BYTES`](#max_manifest_bytes) | constant | Most bytes of `model.json` that are read. |
| [`MAX_TABLES`](#max_tables) | constant | Most token tables one model has (bekko-a8m has two). |
| [`PACK_FORMAT`](#pack_format) | constant | Layout version this crate reads and writes (`format` in `model.json`). |
| [`BLOCK_BYTES`](#block_bytes) | constant | Most bytes one block of rows has, unless a single row is longer. |
| [`MAX_ROWS`](#max_rows) | constant | Most rows one pack holds. Vocabularies stay well under this (bekko-a8m has 256,000 tokens). |
| [`MAX_ROW_BYTES`](#max_row_bytes) | constant | Most bytes one row has (bekko-a8m's is 388). |
| [`ROWS_HEADER_BYTES`](#rows_header_bytes) | constant | Bytes before the token ids: the magic and the two counts. |
| [`ROWS_MAGIC`](#rows_magic) | constant | First eight bytes of every row pack. |
| [`MAX_DURATIONS`](#max_durations) | constant | Most durations a duration head predicts. |
| [`MAX_DURATION_FRAMES`](#max_duration_frames) | constant | Longest jump one duration stands for, in encoder frames. |
| [`MAX_ENCODER_STRIDE`](#max_encoder_stride) | constant | Most audio frames one encoder frame stands for. |
| [`MAX_FFT_SAMPLES`](#max_fft_samples) | constant | Largest FFT size a feature description asks for, in samples. |
| [`MAX_MEL_BINS`](#max_mel_bins) | constant | Most mel bands a feature description asks for. |
| [`MAX_PIECE_BYTES`](#max_piece_bytes) | constant | Most bytes of one vocabulary piece. |
| [`MAX_SPEECH_AUDIO_MS`](#max_speech_audio_ms) | constant | Longest audio one run may take, in milliseconds: the plugin ABI's own cap for the speech-to-text task. |
| [`MAX_SPEECH_LANGUAGES`](#max_speech_languages) | constant | Most languages one speech model lists. |
| [`MAX_STATE_LAYERS`](#max_state_layers) | constant | Most layers of decoder state. |
| [`MAX_SYMBOLS_PER_FRAME`](#max_symbols_per_frame) | constant | Most tokens the decoder may give for one encoder frame. |
| [`MAX_VOCABULARY_PIECES`](#max_vocabulary_pieces) | constant | Most pieces a vocabulary lists. |
| [`MAX_WIDTH`](#max_width) | constant | Largest width of an encoder frame or of a decoder state. |
| [`SPEECH_FORMAT`](#speech_format) | constant | Layout version of a speech model description (`format` in `model.json`). |
| [`MAX_ALIGNMENT_HEADS`](#max_alignment_heads) | constant | Most alignment heads a Whisper description lists. |
| [`MAX_SUPPRESSED_TOKENS`](#max_suppressed_tokens) | constant | Most token ids a list of tokens the decoder may not write holds. |
| [`MAX_TOKENS`](#max_tokens) | constant | Most tokens a token table lists. |
| [`MAX_TOKEN_BYTES`](#max_token_bytes) | constant | Most bytes of one token's text. |
| [`MAX_WHISPER_CONTEXT`](#max_whisper_context) | constant | Most tokens the decoder reads and writes in one run. |
| [`MAX_WHISPER_LAYERS`](#max_whisper_layers) | constant | Most decoder layers a Whisper description lists (the largest published model has 32). |
| [`TOKENS_HEADER_BYTES`](#tokens_header_bytes) | constant | Bytes before the first token of a token table: the signature and the token count. |
| [`TOKENS_MAGIC`](#tokens_magic) | constant | First bytes of a token table. |
| [`WHISPER_WINDOW_MS`](#whisper_window_ms) | constant | Longest audio one Whisper run hears, in milliseconds: the model's window. |

## Structs

### GraphSpec

```rust
pub struct GraphSpec {
    pub model: PackFile,
    pub ids_input: String,
    pub mask_input: String,
    pub output: String,
    pub pooling: Pooling,
}
```

The cut ONNX graph and the names it uses.

**Fields**

- `model`: The graph file.
- `ids_input`: Input that takes token positions: 64-bit integers `[1, tokens]`,
  numbered `0..tokens` because the tables passed hold one row per
  token of the text, in order.
- `mask_input`: Input that takes the attention mask: 64-bit ones, `[1, tokens]`.
- `output`: Output read after a run: 32-bit floats.
- `pooling`: How that output becomes the text's vector.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LanguageTag

```rust
pub struct LanguageTag(/* private */);
```

A language tag naming a language pack: lowercase letters and digits in
`-`-separated parts of 1 to 8 characters, at most 35 bytes (`en`,
`pt-br`).

#### LanguageTag::as_str

```rust
pub fn as_str(&self) -> &str
```

The tag as text.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `From<LanguageTag>`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`, `TryFrom<String>`

### PackFile

```rust
pub struct PackFile {
    pub file: PackFileName,
    pub bytes: u64,
    pub sha256: Sha256Hex,
}
```

One file of a model directory, with what its content must be.

**Fields**

- `file`: Name inside the model directory.
- `bytes`: Length in bytes.
- `sha256`: SHA-256 of the content.

#### PackFile::describe

```rust
pub fn describe(file: PackFileName, content: &[u8]) -> Self
```

Describes `content` under the name `file`.

#### PackFile::verify

```rust
pub fn verify(&self, content: &[u8]) -> Result<(), PackError>
```

Checks that `content` is the file the description lists.

##### Errors

[`PackError::FileMismatch`](#packerror) when the length or the digest differs.

#### PackFile::verify_file

```rust
pub fn verify_file(&self, path: &Path) -> Result<(), PackError>
```

Checks that a file on disk is the file the description lists,
reading it in pieces so its size never matters to memory.

##### Arguments

* `path` - The file to read.

##### Errors

[`PackError::FileMismatch`](#packerror) when the file cannot be read or its
length or digest differs.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PackFileName

```rust
pub struct PackFileName(/* private */);
```

A file name inside a model directory: 1 to 64 lowercase letters,
digits, `.`, `_` and `-`, starting with a letter or digit.

The grammar leaves no way to name a parent directory, a hidden file or
a path, so joining it to the model directory stays inside it.

#### PackFileName::as_str

```rust
pub fn as_str(&self) -> &str
```

The name as text.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `From<PackFileName>`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`, `TryFrom<String>`

### PackManifest

```rust
pub struct PackManifest {
    pub format: u32,
    pub model_id: String,
    pub dimensions: u32,
    pub max_tokens: u32,
    pub graph: GraphSpec,
    pub tokenizer: TokenizerSpec,
    pub tables: Vec<TableSpec>,
    pub base_rows: RowPackSpec,
    pub languages: BTreeMap<LanguageTag, RowPackSpec>,
}
```

`model.json`: one embedding model, cut for row packs.

**Fields**

- `format`: Layout version; [`PACK_FORMAT`](#pack_format).
- `model_id`: Model id within the plugin (`bekko-a8m`).
- `dimensions`: Numbers per vector.
- `max_tokens`: Tokens read from one text, counting the framing pieces; the rest of
  the text is cut off.
- `graph`: The cut graph.
- `tokenizer`: The tokenizer.
- `tables`: The token tables, in the order their rows are concatenated in a row
  pack.
- `base_rows`: Rows every text needs.
- `languages`: The row pack of each language, present on disk or not.

#### PackManifest::parse

```rust
pub fn parse(bytes: &[u8]) -> Result<Self, PackError>
```

Reads and checks a `model.json`.

##### Arguments

* `bytes` - The file's content.

##### Errors

[`PackError::ManifestTooLarge`](#packerror), [`PackError::ManifestSyntax`](#packerror),
[`PackError::UnsupportedFormat`](#packerror) or the first
[`PackError::ManifestField`](#packerror) rule broken.

#### PackManifest::to_json

```rust
pub fn to_json(&self) -> Result<Vec<u8>, PackError>
```

Writes the description as JSON that [`PackManifest::parse`](#packmanifestparse) reads.

##### Errors

The first rule the description breaks, as [`PackManifest::parse`](#packmanifestparse)
would report it.

#### PackManifest::files

```rust
pub fn files(&self) -> impl Iterator<Item = &PackFile>
```

Every file the description lists: the graph, the tokenizer, the
base rows, then each language's row pack by tag.

##### Returns

The files, each name once for a checked description.

#### PackManifest::row_bytes

```rust
pub fn row_bytes(&self) -> usize
```

Bytes of one row of a row pack: every table's row, concatenated.

Within 1 to [`MAX_ROW_BYTES`](#max_row_bytes) for a checked description.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### RowPackSpec

```rust
pub struct RowPackSpec {
    pub pack: PackFile,
    pub head_sha256: Sha256Hex,
}
```

One row pack of a model directory (see [`RowIndex`](#rowindex) for its layout).

**Fields**

- `pack`: The whole file. Its digest is what a download is checked against.
- `head_sha256`: SHA-256 of the pack's head: everything before the rows. The head
  lists a digest of every block of rows, so a reader that checks it
  can check single blocks later and need not hash the whole file.

#### RowPackSpec::describe

```rust
pub fn describe(
    file: PackFileName,
    content: &[u8],
    row_bytes: usize,
) -> Result<Self, PackError>
```

Describes a row pack under the name `file`.

##### Arguments

* `file` - Its name in the model directory.
* `content` - The whole pack.
* `row_bytes` - Bytes per row the model's tables add up to.

##### Errors

When `content` is not a row pack of `row_bytes`-byte rows.

#### RowPackSpec::index

```rust
pub fn index(&self, head: &[u8], row_bytes: usize) -> Result<RowIndex, PackError>
```

Checks a pack's head against this entry and reads its index.

##### Arguments

* `head` - The start of the file, exactly
  [`RowIndex::head_bytes`](#rowindexhead_bytes) long.
* `row_bytes` - Bytes per row the model's tables add up to.

##### Errors

[`PackError::RowsHead`](#packerror) when it is not the head listed, or the first
rule of the layout it breaks.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### Sha256Hex

```rust
pub struct Sha256Hex(/* private */);
```

A SHA-256 digest as 64 lowercase hexadecimal characters.

#### Sha256Hex::of

```rust
pub fn of(bytes: &[u8]) -> Self
```

The digest of `bytes`.

#### Sha256Hex::as_str

```rust
pub fn as_str(&self) -> &str
```

The digest as text.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `From<Sha256Hex>`, `Hash`, `PartialEq`, `Serialize`, `TryFrom<String>`

### TableSpec

```rust
pub struct TableSpec {
    pub input: String,
    pub element: Element,
    pub width: u32,
}
```

One token table the graph takes as an input: `[tokens, width]`.

**Fields**

- `input`: Graph input that takes the rows.
- `element`: Element type.
- `width`: Elements per row.

#### TableSpec::row_bytes

```rust
pub fn row_bytes(&self) -> Option<usize>
```

Bytes one row of this table takes, or `None` on overflow.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### TokenizerSpec

```rust
pub struct TokenizerSpec {
    pub model: PackFile,
    pub literal_pieces: Vec<String>,
    pub prefix_pieces: Vec<String>,
    pub suffix_pieces: Vec<String>,
    pub document_prefix: String,
    pub query_prefix: String,
}
```

The tokenizer and how a text is framed for the model.

**Fields**

- `model`: The SentencePiece Lite model with the whole vocabulary.
- `literal_pieces`: Pieces matched in the text before the tokenizer runs, longest match
  first; each becomes its own token and the text between them is
  tokenized segment by segment. A segment that starts with a space
  loses that space (a segment of only that space becomes the word
  boundary piece), as the published tokenizer does.
- `prefix_pieces`: Pieces put before the text's tokens (`<bos>`).
- `suffix_pieces`: Pieces put after the text's tokens (`<eos>`).
- `document_prefix`: Text put before a document before tokenizing.
- `query_prefix`: Text put before a search query before tokenizing.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### RowIndex

```rust
pub struct RowIndex {
    /* private fields */
}
```

Where a row pack keeps each token's row: its checked head, without the
rows.

The rows are most of a pack (100 MB of bekko-a8m's), and a text needs a
few hundred of them, so the reader keeps only this index in memory and
reads a block from the file when a text needs a row of it. Reading a
pack takes three steps:

1. [`RowIndex::head_bytes`](#rowindexhead_bytes) says how much of the file is the head.
2. [`crate::RowPackSpec::index`](#rowpackspecindex) checks the head against the model
   description and gives this index.
3. [`RowIndex::locate`](#rowindexlocate) says which block holds a token's row, and
   [`RowIndex::check_block`](#rowindexcheck_block) checks that block after it is read.

#### RowIndex::head_bytes

```rust
pub fn head_bytes(
    start: &[u8],
    file_bytes: u64,
    row_bytes: usize,
) -> Result<usize, PackError>
```

Bytes at the start of a pack that [`RowIndex::parse`](#rowindexparse) needs: the
header, the token ids and the block digests.

##### Arguments

* `start` - The file's first [`ROWS_HEADER_BYTES`](#rows_header_bytes) bytes, or more.
* `file_bytes` - Length of the whole file.
* `row_bytes` - Bytes per row the model's tables add up to.

##### Returns

At most `file_bytes`, whatever the header says.

##### Errors

The first rule of the header's layout the file breaks; see
[`PackError`](#packerror).

#### RowIndex::parse

```rust
pub fn parse(head: &[u8], file_bytes: u64, row_bytes: usize) -> Result<Self, PackError>
```

Checks everything in a pack but the rows themselves.

This checks the layout only. [`crate::RowPackSpec::index`](#rowpackspecindex) also
checks that the head is the one the model description lists.

##### Arguments

* `head` - The start of the file, [`RowIndex::head_bytes`](#rowindexhead_bytes) long;
  anything after that is not read.
* `file_bytes` - Length of the whole file.
* `row_bytes` - Bytes per row the model's tables add up to.

##### Errors

The first rule of the layout the file breaks; see [`PackError`](#packerror).

#### RowIndex::len

```rust
pub fn len(&self) -> usize
```

Rows in the pack.

#### RowIndex::is_empty

```rust
pub fn is_empty(&self) -> bool
```

Whether the pack has no rows.

#### RowIndex::row_bytes

```rust
pub fn row_bytes(&self) -> usize
```

Bytes per row.

#### RowIndex::ids

```rust
pub fn ids(&self) -> &[u32]
```

The token ids in the pack, ascending.

#### RowIndex::locate

```rust
pub fn locate(&self, id: u32) -> Option<RowPlace>
```

Where the row of token `id` is.

##### Arguments

* `id` - A token id of the model's vocabulary.

##### Returns

The block that holds the row and the row's place in it, or `None`
when the pack does not hold the token.

#### RowIndex::check_block

```rust
pub fn check_block(&self, block: usize, bytes: &[u8]) -> Result<(), PackError>
```

Checks a block read from the file against the head.

##### Arguments

* `block` - [`RowPlace::block`](#rowplace) of the block.
* `bytes` - The [`RowPlace::bytes`](#rowplace) bytes at [`RowPlace::offset`](#rowplace).

##### Errors

[`PackError::RowsBlock`](#packerror) when they are not the bytes the pack was
written with, or the pack has no such block.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### RowPlace

```rust
pub struct RowPlace {
    pub block: usize,
    pub offset: u64,
    pub bytes: usize,
    pub row_start: usize,
}
```

Where one token's row is: the block to read and the row's place in it.

**Fields**

- `block`: Number of the block in the pack, from 0.
- `offset`: Where the block starts, in bytes from the start of the file.
- `bytes`: Bytes in the block.
- `row_start`: Where the row starts, in bytes from the start of the block.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### FeatureSpec

```rust
pub struct FeatureSpec {
    pub mel_bins: u32,
    pub fft_samples: u32,
    pub window_samples: u32,
    pub hop_samples: u32,
    pub preemphasis_milli: u32,
}
```

How audio samples become the encoder's input: log-mel features as NeMo
computes them, normalised per band over the audio passed.

The sample rate is not listed: the speech-to-text task fixes it at
16 kHz.

**Fields**

- `mel_bins`: Mel bands per frame, 1 to [`MAX_MEL_BINS`](#max_mel_bins).
- `fft_samples`: FFT size in samples: a power of two up to [`MAX_FFT_SAMPLES`](#max_fft_samples).
- `window_samples`: Samples the Hann window covers, at most `fft_samples`.
- `hop_samples`: Samples between the starts of two frames, 1 to `window_samples`.
- `preemphasis_milli`: Pre-emphasis coefficient in thousandths (970 is 0.97), below 1000.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SpeechManifest

```rust
pub struct SpeechManifest {
    pub format: u32,
    pub kind: ModelKind,
    pub model_id: String,
    pub languages: Vec<LanguageTag>,
    pub max_audio_ms: u32,
    pub word_times: bool,
    pub features: Option<FeatureSpec>,
    pub architecture: SpeechArchitecture,
    pub vocabulary: Vec<String>,
}
```

`model.json` of one speech model.

**Fields**

- `format`: Layout version; [`SPEECH_FORMAT`](#speech_format).
- `kind`: What the description is of; [`ModelKind::Speech`](#modelkind).
- `model_id`: Model id within the plugin (`parakeet-tdt-v3`).
- `languages`: Languages the model transcribes, ascending and each once.
- `max_audio_ms`: Longest audio one run takes, in milliseconds.
- `word_times`: Whether the model gives a time for every word.
- `features`: How samples become a transducer's input; absent for Whisper.
- `architecture`: The graphs and how they are run.
- `vocabulary`: The vocabulary: piece `n` is the text of token `n`. A piece that
  starts with `▁` (U+2581) starts a word. The blank is the token
  after the last piece. Empty, and not written, for Whisper.

#### SpeechManifest::parse

```rust
pub fn parse(bytes: &[u8]) -> Result<Self, PackError>
```

Reads and checks a speech model's `model.json`.

##### Arguments

* `bytes` - The file's content.

##### Errors

[`PackError::ManifestTooLarge`](#packerror), [`PackError::ManifestSyntax`](#packerror),
[`PackError::UnsupportedFormat`](#packerror) or the first
[`PackError::ManifestField`](#packerror) rule broken.

#### SpeechManifest::to_json

```rust
pub fn to_json(&self) -> Result<Vec<u8>, PackError>
```

Writes the description as JSON that [`SpeechManifest::parse`](#speechmanifestparse) reads.

##### Errors

The first rule the description breaks, as [`SpeechManifest::parse`](#speechmanifestparse)
would report it.

#### SpeechManifest::files

```rust
pub fn files(&self) -> impl Iterator<Item = &PackFile>
```

Every file the description lists, each name once for a checked
description.

#### SpeechManifest::blank_token

```rust
pub fn blank_token(&self) -> usize
```

The token id of the blank: one past the last vocabulary piece.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### TdtDecoderSpec

```rust
pub struct TdtDecoderSpec {
    pub model: PackFile,
    pub frame_input: String,
    pub token_input: String,
    pub token_length_input: String,
    pub state_inputs: [String; 2],
    pub output: String,
    pub state_outputs: [String; 2],
    pub state_layers: u32,
    pub state_width: u32,
    pub durations: Vec<u32>,
    pub max_symbols_per_frame: u32,
}
```

The decoder and joint graph of a transducer with a duration head.

**Fields**

- `model`: The graph file.
- `frame_input`: Input that takes one encoder frame: 32-bit floats `[1, width, 1]`.
- `token_input`: Input that takes the last token given: 32-bit integers `[1, 1]`.
- `token_length_input`: Input that takes the number of tokens passed: one 32-bit integer, 1.
- `state_inputs`: The two inputs that take the decoder's state, each 32-bit floats
  `[state_layers, 1, state_width]`.
- `output`: Output read: the logit of every vocabulary piece, then of the
  blank, then of each duration.
- `state_outputs`: The two outputs that give the next state, in the order of
  `state_inputs`.
- `state_layers`: Layers of decoder state.
- `state_width`: Numbers per layer of decoder state.
- `durations`: Encoder frames each duration logit stands for, in the order of the
  logits (`[0, 1, 2, 3, 4]` for Parakeet).
- `max_symbols_per_frame`: Most tokens given for one encoder frame before decoding moves on.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### TdtEncoderSpec

```rust
pub struct TdtEncoderSpec {
    pub model: PackFile,
    pub features_input: String,
    pub length_input: String,
    pub output: String,
    pub width: u32,
    pub stride: u32,
}
```

The encoder graph of a transducer model and the names it uses.

**Fields**

- `model`: The graph file.
- `features_input`: Input that takes the features: 32-bit floats `[1, mel_bins, frames]`.
- `length_input`: Input that takes the number of frames: one 64-bit integer.
- `output`: Output read: 32-bit floats `[1, width, encoder frames]`.
- `width`: Numbers per encoder frame.
- `stride`: Feature frames one encoder frame stands for (8 for Parakeet).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### TokenTable

```rust
pub struct TokenTable {
    /* private fields */
}
```

The text of every token of a model, by token id.

The file is the signature [`TOKENS_MAGIC`](#tokens_magic), the token count as a
little-endian `u32`, then for each token one byte with its length and
that many bytes of text. A token's text need not be whole UTF-8
characters: a character may be split over tokens.

#### TokenTable::parse

```rust
pub fn parse(bytes: &[u8], tokens: usize) -> Result<Self, PackError>
```

Reads a token table.

##### Arguments

* `bytes` - The whole file.
* `tokens` - Tokens the model description says it lists.

##### Errors

[`PackError::Tokens`](#packerror) when the signature is wrong, the count is not
`tokens` or over [`MAX_TOKENS`](#max_tokens), a token is longer than
[`MAX_TOKEN_BYTES`](#max_token_bytes), or the file ends early or late.

#### TokenTable::encode

```rust
pub fn encode(pieces: &[&[u8]]) -> Result<Vec<u8>, PackError>
```

Writes a token table that [`TokenTable::parse`](#tokentableparse) reads.

##### Arguments

* `pieces` - The text of each token, by token id.

##### Errors

[`PackError::Tokens`](#packerror) for more than [`MAX_TOKENS`](#max_tokens) tokens or a
token over [`MAX_TOKEN_BYTES`](#max_token_bytes).

#### TokenTable::len

```rust
pub fn len(&self) -> usize
```

Tokens listed.

#### TokenTable::is_empty

```rust
pub fn is_empty(&self) -> bool
```

Whether the table lists no token.

#### TokenTable::piece

```rust
pub fn piece(&self, token: usize) -> Option<&[u8]>
```

The text of a token; `None` for an id the table does not list.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### WhisperSpec

```rust
pub struct WhisperSpec {
    pub encoder: PackFile,
    pub decoder: PackFile,
    pub decoder_with_past: PackFile,
    pub tokens: PackFile,
    pub mel_bins: u32,
    pub width: u32,
    pub layers: u32,
    pub vocabulary: u32,
    pub max_tokens: u32,
    pub alignment_heads: u32,
    pub end_of_text: u32,
    pub start_of_transcript: u32,
    pub transcribe: u32,
    pub start_of_previous: u32,
    pub no_timestamps: u32,
    pub first_timestamp: u32,
    pub language_tokens: Vec<u32>,
    pub suppress: Vec<u32>,
    pub begin_suppress: Vec<u32>,
}
```

What differs between Whisper models, and the files of one.

The three graphs keep the names of the Hugging Face export:

- the encoder takes `input_features`, 32-bit floats
  `[1, mel_bins, 3000]`, and gives `last_hidden_state`,
  `[1, 1500, width]`;
- the first decoder step takes `input_ids` `[1, tokens]` and
  `encoder_hidden_states`, and gives `logits`
  `[1, tokens, vocabulary]` and, per layer `n`,
  `present.<n>.decoder.key`, `present.<n>.decoder.value`,
  `present.<n>.encoder.key` and `present.<n>.encoder.value`;
- every later step takes `input_ids` `[1, 1]` and the same values as
  `past_key_values.<n>.…`, and gives `logits` and the decoder half of
  `present.<n>.…`.

With `alignment_heads` above zero both decoder graphs also give
`alignment_attention`, `[1, alignment_heads, tokens, 1500]`: how much
each token listened to each 20 ms of the audio.

**Fields**

- `encoder`: The encoder graph.
- `decoder`: The decoder graph for the first step, which reads the whole prompt.
- `decoder_with_past`: The decoder graph for every later step, which reads one token and
  the values the step before gave.
- `tokens`: The token table ([`TokenTable`](#tokentable)).
- `mel_bins`: Mel bands per frame, 1 to [`crate::MAX_MEL_BINS`](#max_mel_bins).
- `width`: Numbers per encoder frame, 1 to [`crate::MAX_WIDTH`](#max_width).
- `layers`: Decoder layers, 1 to [`MAX_WHISPER_LAYERS`](#max_whisper_layers).
- `vocabulary`: Tokens the model knows: logits per position, and tokens in the
  table. At most [`MAX_TOKENS`](#max_tokens).
- `max_tokens`: Most tokens one run reads and writes together, prompt included.
- `alignment_heads`: Heads in `alignment_attention`; 0 for graphs without it.
- `end_of_text`: The token that ends a transcript. Every token below it is text.
- `start_of_transcript`: The token that starts a transcript.
- `transcribe`: The token that asks for a transcript in the spoken language.
- `start_of_previous`: The token that starts text given as what was said before; hints
  follow it.
- `no_timestamps`: The token that asks for text without time marks.
- `first_timestamp`: The first time mark. It and every token after it is never written.
- `language_tokens`: The token of each language, in the order of the description's
  `languages`.
- `suppress`: Tokens never written, ascending.
- `begin_suppress`: Tokens not written first, ascending.

#### WhisperSpec::files

```rust
pub fn files(&self) -> [&PackFile; 4]
```

Every file of the model.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Enums

### Element

```rust
pub enum Element {
    I8,
    U8,
    F32,
}
```

Element type of a token table.

**Variants**

- `I8`: Signed 8-bit integers.
- `U8`: Unsigned 8-bit integers.
- `F32`: Little-endian IEEE 754 32-bit floats.

#### Element::size

```rust
pub fn size(self) -> usize
```

Bytes one element takes.

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Hash`, `PartialEq`, `Serialize`

### Pooling

```rust
pub enum Pooling {
    Mean,
    None,
}
```

How the graph's output becomes one vector per text.

**Variants**

- `Mean`: The output has one vector per token (`[1, tokens, dimensions]`);
  the text's vector is their mean.
- `None`: The output already is the text's vector (`[1, dimensions]`).

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Hash`, `PartialEq`, `Serialize`

### ModelKind

```rust
pub enum ModelKind {
    Speech,
}
```

What a `model.json` with a `kind` describes. A description without the
field is an embedding model's ([`crate::PackManifest`](#packmanifest)).

**Variants**

- `Speech`: A speech-to-text model ([`SpeechManifest`](#speechmanifest)).

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Hash`, `PartialEq`, `Serialize`

### SpeechArchitecture

```rust
pub enum SpeechArchitecture {
    Tdt { encoder: TdtEncoderSpec, decoder: TdtDecoderSpec },
    Whisper(WhisperSpec),
}
```

How a speech model is built, with its graphs.

**Variants**

- `Tdt`: A token-and-duration transducer (NVIDIA Parakeet TDT): an encoder
  run once per audio and a decoder run once per token.
  - `encoder`: The encoder.
  - `decoder`: The decoder and joint.
- `Whisper`: An OpenAI Whisper model: an encoder run once per audio and a
  decoder that writes one token per run. Its description has no
  `features` and no `vocabulary`: the features are the same for
  every Whisper model, and the vocabulary is a file.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ModelDescription

```rust
pub enum ModelDescription {
    Embedding(Box<PackManifest>),
    Speech(Box<SpeechManifest>),
}
```

A `model.json` of either kind: what the host needs to know to download
a model, whichever plugin runs it.

**Variants**

- `Embedding`: A text-embedding model.
- `Speech`: A speech-to-text model.

#### ModelDescription::parse

```rust
pub fn parse(bytes: &[u8]) -> Result<Self, PackError>
```

Reads and checks a `model.json` of either kind.

A description with `"kind": "speech"` is read as a
[`SpeechManifest`](#speechmanifest), one without the field as a [`PackManifest`](#packmanifest).

##### Arguments

* `bytes` - The file's content.

##### Errors

What the reader of that kind reports.

#### ModelDescription::model_id

```rust
pub fn model_id(&self) -> &str
```

The model id the description gives.

#### ModelDescription::files

```rust
pub fn files(&self) -> Vec<&PackFile>
```

Every file the description lists, each name once.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### PackError

```rust
pub enum PackError {
    ManifestTooLarge,
    ManifestSyntax(String),
    UnsupportedFormat(u32),
    ManifestField { field: &'static str, reason: &'static str },
    FileMismatch(String),
    RowsTruncated,
    RowsMagic,
    RowsWidth { expected: usize, found: usize },
    RowsTooLarge,
    RowsLength,
    RowsHead(String),
    RowsBlock(usize),
    RowsOrder,
    Tokens(&'static str),
}
```

Why a model directory's file was refused.

**Variants**

- `ManifestTooLarge`: `model.json` is longer than [`MAX_MANIFEST_BYTES`](#max_manifest_bytes).
- `ManifestSyntax`: `model.json` is not the JSON document this crate reads.
- `UnsupportedFormat`: `model.json` was written for another layout version.
- `ManifestField`: A field of `model.json` breaks a rule; the text names the field.
  - `field`: Dotted path of the field (`graph.output`).
  - `reason`: The rule it breaks.
- `FileMismatch`: A file's length or SHA-256 differs from what `model.json` lists.
- `RowsTruncated`: A row pack is shorter than its header.
- `RowsMagic`: A row pack does not start with [`ROWS_MAGIC`](#rows_magic).
- `RowsWidth`: A row pack's rows are not the length the model's tables give.
  - `expected`: Row length the model's tables add up to.
  - `found`: Row length the pack's header states.
- `RowsTooLarge`: A row pack's row count or row length is over the limits.
- `RowsLength`: A row pack's length differs from what its header implies.
- `RowsHead`: A row pack's head is not the one the model description lists.
- `RowsBlock`: The numbered block of a row pack is not what the pack's head lists.
- `RowsOrder`: A row pack's token ids are not strictly ascending.
- `Tokens`: A token table is not the layout [`TokenTable`](#tokentable) reads; the text
  says which rule it breaks.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Functions

### file_matches

```rust
pub fn file_matches(path: &Path, bytes: u64, sha256: &Sha256Hex) -> bool
```

Whether a file on disk has a given length and SHA-256, read in pieces
so its size never matters to memory.

#### Arguments

* `path` - The file to read.
* `bytes` - The length it must have.
* `sha256` - The digest it must have.

#### Returns

False when the file cannot be read or either differs.

### reader_matches

```rust
pub fn reader_matches(reader: impl Read, bytes: u64, sha256: &Sha256Hex) -> bool
```

Whether what `reader` gives until its end has a given length and
SHA-256, read in pieces so its size never matters to memory.

#### Arguments

* `reader` - The content, from its start.
* `bytes` - The length it must have.
* `sha256` - The digest it must have.

#### Returns

False when reading fails or either differs.

### encode_rows

```rust
pub fn encode_rows(row_bytes: usize, rows: &[(u32, &[u8])]) -> Result<Vec<u8>, PackError>
```

Writes a row pack.

#### Arguments

* `row_bytes` - Bytes per row.
* `rows` - Token id and row, in strictly ascending id order.

#### Returns

The file, which [`RowIndex::parse`](#rowindexparse) accepts.

#### Errors

[`PackError::RowsTooLarge`](#packerror) over the limits, [`PackError::RowsOrder`](#packerror)
when the ids do not ascend, and [`PackError::RowsWidth`](#packerror) for a row of
another length.

### revision

```rust
pub fn revision(manifest_bytes: &[u8], languages: &[LanguageTag]) -> String
```

The revision of a loaded model: a digest of its description, which
lists the digest of every file, and of the languages loaded.

Two outputs are comparable only when their revisions match, so the
revision changes when the weights, the tokenizer or the set of loaded
language packs change.

#### Arguments

* `manifest_bytes` - The bytes of `model.json`.
* `languages` - Tags of the language packs loaded, in any order.

#### Returns

32 lowercase hexadecimal characters.

## Constants

### MANIFEST_FILE

```rust
pub const MANIFEST_FILE: &str = "model.json";
```

Name of the model description inside a model directory.

### MAX_LANGUAGES

```rust
pub const MAX_LANGUAGES: usize = 64;
```

Most language packs one model lists.

### MAX_LITERAL_PIECES

```rust
pub const MAX_LITERAL_PIECES: usize = 1024;
```

Most literal pieces a tokenizer lists (bekko-a8m has 142).

### MAX_MANIFEST_BYTES

```rust
pub const MAX_MANIFEST_BYTES: usize = _;
```

Most bytes of `model.json` that are read.

### MAX_TABLES

```rust
pub const MAX_TABLES: usize = 8;
```

Most token tables one model has (bekko-a8m has two).

### PACK_FORMAT

```rust
pub const PACK_FORMAT: u32 = 2;
```

Layout version this crate reads and writes (`format` in `model.json`).

### BLOCK_BYTES

```rust
pub const BLOCK_BYTES: usize = 4096;
```

Most bytes one block of rows has, unless a single row is longer.

Reading one row reads and hashes its whole block, so a block is about
the size a disk reads at once.

### MAX_ROWS

```rust
pub const MAX_ROWS: usize = 4_000_000;
```

Most rows one pack holds. Vocabularies stay well under this (bekko-a8m
has 256,000 tokens).

### MAX_ROW_BYTES

```rust
pub const MAX_ROW_BYTES: usize = _;
```

Most bytes one row has (bekko-a8m's is 388).

### ROWS_HEADER_BYTES

```rust
pub const ROWS_HEADER_BYTES: usize = 16;
```

Bytes before the token ids: the magic and the two counts.

### ROWS_MAGIC

```rust
pub const ROWS_MAGIC: [u8; 8] = _;
```

First eight bytes of every row pack.

### MAX_DURATIONS

```rust
pub const MAX_DURATIONS: usize = 16;
```

Most durations a duration head predicts.

### MAX_DURATION_FRAMES

```rust
pub const MAX_DURATION_FRAMES: u32 = 64;
```

Longest jump one duration stands for, in encoder frames.

### MAX_ENCODER_STRIDE

```rust
pub const MAX_ENCODER_STRIDE: u32 = 64;
```

Most audio frames one encoder frame stands for.

### MAX_FFT_SAMPLES

```rust
pub const MAX_FFT_SAMPLES: u32 = 4096;
```

Largest FFT size a feature description asks for, in samples.

### MAX_MEL_BINS

```rust
pub const MAX_MEL_BINS: u32 = 256;
```

Most mel bands a feature description asks for.

### MAX_PIECE_BYTES

```rust
pub const MAX_PIECE_BYTES: usize = 64;
```

Most bytes of one vocabulary piece.

### MAX_SPEECH_AUDIO_MS

```rust
pub const MAX_SPEECH_AUDIO_MS: u32 = 60_000;
```

Longest audio one run may take, in milliseconds: the plugin ABI's own
cap for the speech-to-text task.

### MAX_SPEECH_LANGUAGES

```rust
pub const MAX_SPEECH_LANGUAGES: usize = 128;
```

Most languages one speech model lists.

### MAX_STATE_LAYERS

```rust
pub const MAX_STATE_LAYERS: u32 = 8;
```

Most layers of decoder state.

### MAX_SYMBOLS_PER_FRAME

```rust
pub const MAX_SYMBOLS_PER_FRAME: u32 = 32;
```

Most tokens the decoder may give for one encoder frame.

### MAX_VOCABULARY_PIECES

```rust
pub const MAX_VOCABULARY_PIECES: usize = 16_384;
```

Most pieces a vocabulary lists.

### MAX_WIDTH

```rust
pub const MAX_WIDTH: u32 = 8192;
```

Largest width of an encoder frame or of a decoder state.

### SPEECH_FORMAT

```rust
pub const SPEECH_FORMAT: u32 = 1;
```

Layout version of a speech model description (`format` in `model.json`).

### MAX_ALIGNMENT_HEADS

```rust
pub const MAX_ALIGNMENT_HEADS: u32 = 64;
```

Most alignment heads a Whisper description lists.

### MAX_SUPPRESSED_TOKENS

```rust
pub const MAX_SUPPRESSED_TOKENS: usize = 1024;
```

Most token ids a list of tokens the decoder may not write holds.

### MAX_TOKENS

```rust
pub const MAX_TOKENS: usize = 65_536;
```

Most tokens a token table lists.

### MAX_TOKEN_BYTES

```rust
pub const MAX_TOKEN_BYTES: usize = 128;
```

Most bytes of one token's text.

### MAX_WHISPER_CONTEXT

```rust
pub const MAX_WHISPER_CONTEXT: u32 = 4096;
```

Most tokens the decoder reads and writes in one run.

### MAX_WHISPER_LAYERS

```rust
pub const MAX_WHISPER_LAYERS: u32 = 32;
```

Most decoder layers a Whisper description lists (the largest published
model has 32).

### TOKENS_HEADER_BYTES

```rust
pub const TOKENS_HEADER_BYTES: usize = 12;
```

Bytes before the first token of a token table: the signature and the
token count.

### TOKENS_MAGIC

```rust
pub const TOKENS_MAGIC: [u8; 8] = _;
```

First bytes of a token table.

### WHISPER_WINDOW_MS

```rust
pub const WHISPER_WINDOW_MS: u32 = 30_000;
```

Longest audio one Whisper run hears, in milliseconds: the model's
window.
