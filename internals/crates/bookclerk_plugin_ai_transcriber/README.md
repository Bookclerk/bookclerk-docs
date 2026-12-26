# bookclerk_plugin_ai_transcriber

Speech-to-text model plugin.

The optional `transcriber` guest serves speech models on the `ai`
entrypoint (`docs/adr/transcripts.md`). It has no network access: it
serves every model directory it finds under `models/` in its data
directory. The host puts verified model files in that directory and
removes them.

A run goes through four modules:

1. [`features`](features.md) turns the samples into the log-mel features the model
   was trained on.
2. [`tdt`](tdt.md) runs the encoder over them and decodes its frames into
   tokens with `rten`.
3. [`words`](words.md) joins the tokens' vocabulary pieces into words, each with
   its time.
4. [`model`](model.md) holds a loaded model and ties the three together.

The layout of a model directory is described in
`docs/internals/speech-model-packs.md`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ID`](#id) | constant | Plugin id advertised in `describe()`; models are named `@transcriber/<model id>`. |
| [`MODELS_DIR`](#models_dir) | constant | Directory under the plugin's data directory that holds one directory per model. |

## Modules

- [`features`](features.md): Audio samples to the encoder's input: log-mel features.
- [`model`](model.md): A speech model directory: what is in it, and the model loaded from it.
- [`plugin`](plugin.md): The plugin's `ai` entrypoint over the model directories on disk.
- [`tdt`](tdt.md): Running a token-and-duration transducer (NVIDIA Parakeet TDT) with `rten`, an ONNX runtime written in Rust.
- [`words`](words.md): Decoded tokens to a transcript: one line of text and a time for every word.

## Constants

### ID

```rust
pub const ID: &str = "transcriber";
```

Plugin id advertised in `describe()`; models are named
`@transcriber/<model id>`.

### MODELS_DIR

```rust
pub const MODELS_DIR: &str = "models";
```

Directory under the plugin's data directory that holds one directory
per model.
