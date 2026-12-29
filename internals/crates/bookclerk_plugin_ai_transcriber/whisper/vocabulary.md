# bookclerk_plugin_ai_transcriber::whisper::vocabulary

Text to a Whisper model's tokens and back.

Whisper's vocabulary is a byte-pair encoding: every token is a run of
bytes, and a text is cut into the longest runs the vocabulary learned
to join. Writing text ([`Vocabulary::encode`](#vocabularyencode)) is needed for hints
only; the transcript itself is read from tokens
([`Vocabulary::text`](#vocabularytext)).

Encoding follows the two steps of the published tokenizer:

1. the text is split into words with the space before them, runs of
   digits, runs of other signs and English contractions;
2. inside each part, starting from single bytes, the two neighbours
   whose joined bytes are the token with the lowest id are joined,
   until no two neighbours form a token.

## Structs

### Vocabulary

```rust
pub struct Vocabulary {
    /* private fields */
}
```

A model's tokens.

#### Vocabulary::new

```rust
pub fn new(table: TokenTable, text_tokens: u32) -> Self
```

Prepares a token table for reading and writing.

##### Arguments

* `table` - The model's token table.
* `text_tokens` - The first id that is not text (the model's
  end-of-text token).

#### Vocabulary::len

```rust
pub fn len(&self) -> usize
```

Tokens in the table.

#### Vocabulary::is_empty

```rust
pub fn is_empty(&self) -> bool
```

Whether the table lists no token.

#### Vocabulary::encode

```rust
pub fn encode(&self, text: &str, limit: usize) -> Vec<u32>
```

The tokens of a text.

##### Arguments

* `text` - The text. Nothing in it becomes a control token.
* `limit` - Most tokens to give; the text is cut at a part's end.

##### Returns

The tokens, at most `limit`.

#### Vocabulary::text

```rust
pub fn text(&self, tokens: &[u32]) -> (Vec<u8>, Vec<usize>)
```

The bytes of text tokens, one after the other.

##### Arguments

* `tokens` - Token ids; control tokens and unknown ids add nothing.

##### Returns

The bytes, and for each token the length of the bytes up to and
including its own.

Implements: `Debug`
