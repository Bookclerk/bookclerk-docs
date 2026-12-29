# bookclerk_plugin_ai_transcriber::model

A speech model directory: what is in it, and the model loaded from it.

[`inspect`](#inspect) is cheap: it reads `model.json` and looks at file sizes, so
the plugin can list its models without loading one. [`load`](#load) reads the
graphs, checks them against the SHA-256 the description lists and
prepares them to run.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Listing`](#listing) | struct | What `inspect` found in a model directory. |
| [`LoadedModel`](#loadedmodel) | struct | A model in memory, ready to transcribe. |
| [`Heard`](#heard) | struct | A transcript and the language it is in. |
| [`ModelError`](#modelerror) | enum | Why a model directory could not be listed, loaded or run. |
| [`inspect`](#inspect) | function | Looks at a model directory without loading the model. |
| [`load`](#load) | function | Loads a listed model. |

## Structs

### Listing

```rust
pub struct Listing {
    /* private fields */
}
```

What [`inspect`](#inspect) found in a model directory.

#### Listing::revision

```rust
pub fn revision(&self) -> &str
```

Revision of the model.

#### Listing::info

```rust
pub fn info(&self) -> AiModel
```

The model as the `ai` entrypoint lists it.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### LoadedModel

```rust
pub struct LoadedModel {
    /* private fields */
}
```

A model in memory, ready to transcribe.

#### LoadedModel::revision

```rust
pub fn revision(&self) -> &str
```

Revision of the files the model was loaded from.

#### LoadedModel::speaks

```rust
pub fn speaks(&self, tag: &str) -> bool
```

Whether the model transcribes a language, by the tag's first part
(`en` for `en-GB`), whatever its case.

#### LoadedModel::hint_tokens

```rust
pub fn hint_tokens(&self, text: &str) -> Option<Vec<u32>>
```

The tokens a text takes when it is passed to the model as a hint.

##### Arguments

* `text` - The text.

##### Returns

The token ids; `None` for a model that takes no hints.

#### LoadedModel::transcribe

```rust
pub fn transcribe(
    &self,
    samples: &[i16],
    language: Option<&str>,
    hints: &[String],
) -> Result<Heard, ModelError>
```

Transcribes one piece of audio.

##### Arguments

* `samples` - One channel of 16-bit audio at 16 kHz, no longer than
  the model listed.
* `language` - The language spoken, when known. A Whisper model
  writes in it and otherwise in the language it hears; a
  transducer writes what it hears either way.
* `hints` - Names and words the audio may hold. A Whisper model
  spells them as given; a transducer does not use them, as no way
  to pass them was measured to help (`docs/adr/transcripts.md`).

##### Returns

The transcript, empty for audio shorter than one feature frame or
without speech, and the language when the model says which it
wrote in.

##### Errors

When a graph fails or the model gives more text than a reply holds.

Implements: `Debug`

### Heard

```rust
pub struct Heard {
    pub transcript: Transcript,
    pub language: Option<String>,
}
```

A transcript and the language it is in.

**Fields**

- `transcript`: The text, its words and how sure the model was.
- `language`: The language the model wrote in, when the model says: a tag the
  model description lists.

Implements: `Clone`, `Debug`, `PartialEq`

## Enums

### ModelError

```rust
pub enum ModelError {
    Io { file: String, reason: String },
    Pack(PackError),
    Name { directory: String, model: String },
    Incomplete(String),
    Engine(EngineError),
    Words(WordsError),
}
```

Why a model directory could not be listed, loaded or run.

**Variants**

- `Io`: A file could not be read.
  - `file`: File name inside the model directory.
  - `reason`: The operating system's reason.
- `Pack`: A file is not what the layout or the model description says.
- `Name`: The directory's name is not the model id its description gives.
  - `directory`: The directory's name.
  - `model`: `model_id` of its `model.json`.
- `Incomplete`: A file the model needs is missing or has another length.
- `Engine`: A graph could not be loaded or run.
- `Words`: The model gave more text than a reply holds.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `From<EngineError>`, `From<PackError>`, `From<WhisperError>`, `From<WordsError>`, `PartialEq`

## Functions

### inspect

```rust
pub fn inspect(dir: &Path) -> Result<Listing, ModelError>
```

Looks at a model directory without loading the model.

#### Arguments

* `dir` - `models/<model id>` in the plugin's data directory.

#### Returns

The checked description and the model's revision.

#### Errors

When `model.json` is missing or invalid, the directory is named
differently from the model, or a graph is missing or has another length
than listed.

### load

```rust
pub fn load(listing: &Listing, threads: usize) -> Result<LoadedModel, ModelError>
```

Loads a listed model.

#### Arguments

* `listing` - What [`inspect`](#inspect) found.
* `threads` - Threads a run may use, at least one.

#### Errors

When the description changed since it was listed, a graph is not the
file the description lists, or the runtime refuses a graph.
