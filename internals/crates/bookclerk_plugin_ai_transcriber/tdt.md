# bookclerk_plugin_ai_transcriber::tdt

Running a token-and-duration transducer (NVIDIA Parakeet TDT) with
[`rten`](https://docs.rs/rten/latest//rten/index.html), an ONNX runtime written in Rust.

The encoder runs once over the features of a piece of audio and gives
one frame of numbers per `stride` feature frames. The decoder then
walks those frames greedily: for the frame it is at and the last token
it gave, the joint network scores every vocabulary piece, the blank and
every duration. A piece is given and remembered; the duration says how
many frames to move on. A blank, or `max_symbols_per_frame` pieces for
one frame, moves on by at least one frame, so decoding always ends.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Encoded`](#encoded) | struct | The frames an encoder gave for one piece of audio. |
| [`Transducer`](#transducer) | struct | The encoder and the decoder of one model, ready to run. |
| [`EngineError`](#engineerror) | enum | Why a model's graphs could not be loaded or not run. |

## Structs

### Encoded

```rust
pub struct Encoded {
    /* private fields */
}
```

The frames an encoder gave for one piece of audio.

#### Encoded::frames

```rust
pub fn frames(&self) -> usize
```

Frames the encoder gave.

Implements: `Clone`, `Debug`, `PartialEq`

### Transducer

```rust
pub struct Transducer {
    /* private fields */
}
```

The encoder and the decoder of one model, ready to run.

#### Transducer::load

```rust
pub fn load(
    encoder_bytes: Vec<u8>,
    decoder_bytes: Vec<u8>,
    encoder: &TdtEncoderSpec,
    decoder: &TdtDecoderSpec,
    pieces: usize,
    threads: usize,
) -> Result<Self, EngineError>
```

Loads a model's two graphs.

##### Arguments

* `encoder_bytes` - The encoder file, already checked against the
  model description.
* `decoder_bytes` - The decoder file, checked likewise.
* `encoder` - The encoder part of the description.
* `decoder` - The decoder part of the description.
* `pieces` - Pieces in the model's vocabulary.
* `threads` - Threads a run may use, at least one.

##### Errors

[`EngineError::Graph`](#engineerror) when the runtime refuses a file, and
[`EngineError::MissingName`](#engineerror) when a graph lacks a named input or
output.

#### Transducer::encode

```rust
pub fn encode(&self, features: &Features) -> Result<Encoded, EngineError>
```

Runs the encoder over the features of one piece of audio.

##### Arguments

* `features` - At least one frame of features.

##### Errors

[`EngineError::Run`](#engineerror) when the runtime fails,
[`EngineError::OutputShape`](#engineerror) when the output is not whole frames of
the listed width, and [`EngineError::TooLong`](#engineerror) for more frames than
a tensor indexes.

#### Transducer::decode

```rust
pub fn decode(&self, encoded: &Encoded) -> Result<Vec<Token>, EngineError>
```

Decodes the encoder's frames greedily.

##### Arguments

* `encoded` - What [`Transducer::encode`](#transducerencode) gave.

##### Returns

The tokens in order, each with the frame it was given at.

##### Errors

[`EngineError::Run`](#engineerror) or [`EngineError::OutputShape`](#engineerror) when a decoder
step fails.

Implements: `Debug`

## Enums

### EngineError

```rust
pub enum EngineError {
    Graph { graph: &'static str, reason: String },
    MissingName { graph: &'static str, kind: &'static str, name: String },
    Run { graph: &'static str, reason: String },
    OutputShape { graph: &'static str, expected: usize, found: usize },
    TooLong,
}
```

Why a model's graphs could not be loaded or not run.

**Variants**

- `Graph`: A graph file is not a graph the runtime accepts.
  - `graph`: `encoder` or `decoder`.
  - `reason`: The runtime's reason.
- `MissingName`: A graph lacks an input or output the model description names.
  - `graph`: `encoder` or `decoder`.
  - `kind`: `input` or `output`.
  - `name`: The name the description gives.
- `Run`: The runtime failed while running a graph.
  - `graph`: `encoder` or `decoder`.
  - `reason`: The runtime's reason.
- `OutputShape`: An output is not the shape the model description promises.
  - `graph`: `encoder` or `decoder`.
  - `expected`: Numbers the description promises.
  - `found`: Numbers the graph gave.
- `TooLong`: The audio is longer than the runtime's tensors can index.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `From<EngineError>`, `PartialEq`
