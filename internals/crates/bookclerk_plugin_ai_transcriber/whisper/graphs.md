# bookclerk_plugin_ai_transcriber::whisper::graphs

Running a Whisper model's three graphs with [`rten`](https://docs.rs/rten/latest//rten/index.html).

The encoder turns one window of features into 1,500 frames. The
decoder then writes one token per run. Its first run reads the whole
prompt and gives, for every layer, the keys and values of its own
attention and of its attention to the encoder's frames. Every later
run reads one token and those keys and values, and gives back the
grown keys and values of its own attention; the encoder's never
change, so they are kept from the first run.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Graphs`](#graphs) | struct | The three graphs of one model, ready to run. |
| [`Decoding`](#decoding) | struct | What the decoder holds between the steps of one run. |
| [`ENCODED_FRAMES`](#encoded_frames) | constant | Frames the encoder gives for one window, and the width of the attention over them. |

## Structs

### Graphs

```rust
pub struct Graphs {
    /* private fields */
}
```

The three graphs of one model, ready to run.

#### Graphs::load

```rust
pub fn load(
    encoder: Vec<u8>,
    first: Vec<u8>,
    later: Vec<u8>,
    spec: &WhisperSpec,
    threads: usize,
) -> Result<Self, EngineError>
```

Loads a model's three graphs.

##### Arguments

* `encoder` - The encoder file, already checked against the model
  description.
* `first` - The first-step decoder file, checked likewise.
* `later` - The later-step decoder file, checked likewise.
* `spec` - The Whisper part of the description.
* `threads` - Threads a run may use, at least one.

##### Errors

[`EngineError::Graph`](../tdt.md#engineerror) when the runtime refuses a file, and
[`EngineError::MissingName`](../tdt.md#engineerror) when a graph lacks an input or output
the layout names.

#### Graphs::encode

```rust
pub fn encode(&self, features: Vec<f32>) -> Result<Value, EngineError>
```

Runs the encoder over one window of features.

##### Arguments

* `features` - `mel_bins * 3000` numbers, band by band.

##### Errors

[`EngineError::OutputShape`](../tdt.md#engineerror) for another number of features, and
[`EngineError::Run`](../tdt.md#engineerror) when the runtime fails.

#### Graphs::start

```rust
pub fn start(
    &self,
    frames: &Value,
    prompt: &[u32],
    listen_from: Option<usize>,
) -> Result<(Vec<f32>, Decoding), EngineError>
```

The first step of a run: reads the prompt.

##### Arguments

* `frames` - What [`Graphs::encode`](#graphsencode) gave.
* `prompt` - The tokens before the transcript; at least one.
* `listen_from` - Position in the prompt from which the alignment
  heads' attention is kept; `None` to keep none during this run.

##### Returns

The logits after the last prompt token, and what later steps need.

##### Errors

[`EngineError::Run`](../tdt.md#engineerror) when the runtime fails,
[`EngineError::OutputShape`](../tdt.md#engineerror) when an output is not the size the
description promises, and [`EngineError::TooLong`](../tdt.md#engineerror) for an empty
prompt or a token id over the tensor's range.

#### Graphs::next

```rust
pub fn next(&self, decoding: &mut Decoding, token: u32) -> Result<Vec<f32>, EngineError>
```

A later step of a run: reads the token written last.

##### Arguments

* `decoding` - The run so far; updated.
* `token` - The token written last.

##### Returns

The logits after `token`.

##### Errors

As [`Graphs::start`](#graphsstart).

#### Graphs::attention

```rust
pub fn attention(&self, decoding: Decoding) -> Option<Attention>
```

The attention kept over a run, a row per step from the position
[`Graphs::start`](#graphsstart) was told to listen from.

##### Returns

`None` when none was kept.

Implements: `Debug`

### Decoding

```rust
pub struct Decoding {
    /* private fields */
}
```

What the decoder holds between the steps of one run.

Implements: `Debug`

## Constants

### ENCODED_FRAMES

```rust
pub const ENCODED_FRAMES: usize = _;
```

Frames the encoder gives for one window, and the width of the
attention over them.
