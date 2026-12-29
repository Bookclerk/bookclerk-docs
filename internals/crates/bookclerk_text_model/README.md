# bookclerk_text_model

Runs a text-embedding model pack.

The part of an embedding run that does no input or output, so the
`embedder` plugin and the search-words Worker (`bookclerk-search-words`,
built to Wasm) give the same vector for the same text:

1. [`text`](text.md) turns a text into the model's token ids with the whole
   vocabulary (`bookclerk-sentencepiece`), and [`text::TextEncoder::resolve`](text.md#textencoderresolve) spells a
   token whose row is missing with smaller pieces.
2. The caller fetches each token's table row from the row packs
   (`bookclerk-model-pack`), from disk or from a bucket.
3. [`engine`](engine.md) runs the cut ONNX graph on those rows with `rten`, and
   [`unit()`](#unit) scales the result to length one.

The layout of a model is described in `docs/internals/model-packs.md`.

## Modules

- [`engine`](engine.md): Running a cut graph with `rten`, an ONNX runtime written in Rust.
- [`text`](text.md): From a text to the model's token ids.

## Functions

### unit

```rust
pub fn unit(vector: Vec<f32>) -> Option<Vec<f32>>
```

Scales a vector to length one. A vector of zeros stays as it is.

#### Arguments

* `vector` - What the graph gave.

#### Returns

The scaled vector, or `None` when a number in it is not finite.
