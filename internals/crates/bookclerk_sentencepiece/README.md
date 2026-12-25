# bookclerk_sentencepiece

SentencePiece tokenizer for models in the SentencePiece Lite format.

A tokenizer turns text into the token ids a transformer model was
trained on. This crate reads the `.spm.fb` file upstream's `spm_to_fb`
writes (a FlatBuffer with the vocabulary and a few lookup tables made
ahead of time) and gives the ids SentencePiece gives.

It is a Rust port of the part of [SentencePiece Lite](https://github.com/google/sentencepiece/tree/master/lite)
(Copyright 2026 Google LLC, Apache-2.0, commit
`b85b750589487f545a752e0dd51df497ade6f4fc`) that the embedding models
need: byte-pair encoding, with or without byte fallback, for models that
change nothing in the text but its spaces. Any other model is refused
with [`TokenizerError::Unsupported`](#tokenizererror).

The model bytes stay as they are in the file: loading checks where each
part is and copies nothing, and every read is checked against the end
of the file. A damaged model can give wrong ids but cannot make the
tokenizer panic, loop or give an id outside the vocabulary.

| Module | What it does |
| --- | --- |
| `flatbuffer` | Finds fields and vectors in the file |
| `model` | Checks the file and answers questions about pieces |
| `trie` | Looks strings up in the file's double-array tries |
| `bpe` | Merges characters into pieces |

```rust
use bookclerk_sentencepiece::Tokenizer;

let model = std::fs::read("tokenizer.spm.fb")?;
let tokenizer = Tokenizer::from_bytes(model)?;
let ids = tokenizer.encode("A detective in Victorian London", 512);
assert!(ids.len() <= 512);
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`Tokenizer`](#tokenizer) | struct | A loaded SentencePiece model. |
| [`TokenizerError`](#tokenizererror) | enum | Why a model could not be opened. |
| [`WORD_BOUNDARY`](#word_boundary) | constant | The mark SentencePiece writes in place of a space, U+2581. |

## Structs

### Tokenizer

```rust
pub struct Tokenizer {
    /* private fields */
}
```

A loaded SentencePiece model.

Encoding only reads it, so one tokenizer can serve many threads.

#### Tokenizer::from_bytes

```rust
pub fn from_bytes(model: Vec<u8>) -> Result<Self, TokenizerError>
```

Loads a model from the bytes of a `.spm.fb` file.

##### Arguments

* `model` - The whole file, kept for as long as the tokenizer lives.

##### Errors

[`TokenizerError::InvalidModel`](#tokenizererror) when the bytes are not a model, and
[`TokenizerError::Unsupported`](#tokenizererror) when the model is of a kind this
crate does not implement.

#### Tokenizer::vocab_size

```rust
pub fn vocab_size(&self) -> usize
```

Number of pieces in the model; every id is below it.

#### Tokenizer::unknown_id

```rust
pub fn unknown_id(&self) -> Option<u32>
```

The id that stands in for text no piece covers, or `None` when the
model has none.

#### Tokenizer::piece_to_id

```rust
pub fn piece_to_id(&self, piece: &str) -> Option<u32>
```

The id of the piece whose text is exactly `piece`, or `None` when
the model has no such piece.

A piece's text is what the model stores: a word-initial piece starts
with [`WORD_BOUNDARY`](#word_boundary) and a byte piece reads `<0x41>`.

#### Tokenizer::id_to_piece

```rust
pub fn id_to_piece(&self, id: u32) -> Option<&str>
```

The text of piece `id`, or `None` when `id` is not below
[`Tokenizer::vocab_size`](#tokenizervocab_size) or the model stores text that is not
UTF-8.

#### Tokenizer::encode

```rust
pub fn encode(&self, text: &str, limit: usize) -> Vec<u32>
```

Encodes `text` into token ids, keeping the first `limit` of them.

The ids are the model's own: no beginning or end marker is added.
The text past the limit is not looked at where the model allows it,
so a long text costs little more than its first part.

##### Arguments

* `text` - The text to encode.
* `limit` - The most ids to return.

##### Returns

At most `limit` ids in text order, each below
[`Tokenizer::vocab_size`](#tokenizervocab_size).

Implements: `Debug`

## Enums

### TokenizerError

```rust
pub enum TokenizerError {
    InvalidModel(&'static str),
    Unsupported(&'static str),
}
```

Why a model could not be opened.

**Variants**

- `InvalidModel`: The bytes are not a SentencePiece Lite model, or its parts disagree.
- `Unsupported`: The model needs something this tokenizer does not do.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Constants

### WORD_BOUNDARY

```rust
pub const WORD_BOUNDARY: &str = "\u{2581}";
```

The mark SentencePiece writes in place of a space, U+2581.
