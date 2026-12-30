# bookclerk_search_words::model

One model held in memory, except for its token rows.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Files`](#files) | struct | The files of a model the caller has to read. |
| [`Block`](#block) | struct | A stretch of the base rows file. |
| [`Loading`](#loading) | struct | A model whose files are still coming in. |
| [`SearchModel`](#searchmodel) | struct | A model ready to run on search words and on texts to be found. |
| [`WordsError`](#wordserror) | enum | Why a model could not be loaded or a text not turned into a vector. |

## Structs

### Files

```rust
pub struct Files {
    pub model: String,
    pub revision: String,
    pub dimensions: u32,
    pub tokenizer: String,
    pub graph: String,
    pub rows: String,
}
```

The files of a model the caller has to read.

**Fields**

- `model`: The model's id, such as `bookclerk-a8m-1`.
- `revision`: The model's revision without language packs, as the `embedder`
  plugin reports it.
- `dimensions`: Numbers per vector.
- `tokenizer`: Name of the tokenizer file.
- `graph`: Name of the graph file.
- `rows`: Name of the base rows file.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`, `Serialize`

### Block

```rust
pub struct Block {
    pub offset: u64,
    pub bytes: usize,
}
```

A stretch of the base rows file.

**Fields**

- `offset`: Where it starts in the file, in bytes.
- `bytes`: Its length in bytes.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`, `Serialize`

### Loading

```rust
pub struct Loading {
    /* private fields */
}
```

A model whose files are still coming in.

#### Loading::new

```rust
pub fn new(manifest: &[u8]) -> Result<Self, WordsError>
```

Starts with the model description.

##### Arguments

* `manifest` - The bytes of `model.json`. The caller has checked
  their digest; every other file is checked against them.

##### Errors

When it is not a model description.

#### Loading::files

```rust
pub fn files(&self) -> Files
```

The files to read next.

#### Loading::head_bytes

```rust
pub fn head_bytes(&self, start: &[u8]) -> Result<usize, WordsError>
```

Length of the base rows' head.

##### Arguments

* `start` - The first [`bookclerk_model_pack::ROWS_HEADER_BYTES`](../bookclerk_model_pack/README.md#rows_header_bytes) of the file.

##### Errors

When they are not the start of a row pack of this model.

#### Loading::tokenizer

```rust
pub fn tokenizer(&mut self, bytes: Vec<u8>) -> Result<(), WordsError>
```

Takes the tokenizer file.

##### Errors

When it is not the file listed or cannot be set up.

#### Loading::graph

```rust
pub fn graph(&mut self, bytes: Vec<u8>) -> Result<(), WordsError>
```

Takes the graph file.

##### Errors

When it is not the file listed or the runtime refuses it.

#### Loading::rows

```rust
pub fn rows(&mut self, head: &[u8]) -> Result<(), WordsError>
```

Takes the head of the base rows.

##### Errors

When it is not the head listed.

#### Loading::finish

```rust
pub fn finish(self) -> Result<SearchModel, WordsError>
```

The model, once every part is in.

##### Errors

When a part is missing, or the base rows lack a token every text
needs.

Implements: `Debug`

### SearchModel

```rust
pub struct SearchModel {
    /* private fields */
}
```

A model ready to run on search words and on texts to be found.

#### SearchModel::plan

```rust
pub fn plan(&self, text: &str, role: Role) -> Result<Vec<Block>, WordsError>
```

The blocks a text needs, each once, in file order.

##### Arguments

* `text` - The search words, or a text to be found.
* `role` - Which of the two it is.

##### Errors

Not for a model [`Loading::finish`](#loadingfinish) accepted.

#### SearchModel::vector

```rust
pub fn vector(&self, text: &str, role: Role, bytes: &[u8]) -> Result<Vec<f32>, WordsError>
```

The vector of a text.

##### Arguments

* `text`, `role` - As [`Self::plan`](#searchmodelplan) got them.
* `bytes` - The planned blocks' bytes, one after another.

##### Returns

The vector, scaled to length one.

##### Errors

When the bytes are not those blocks or the graph fails.

Implements: `Debug`

## Enums

### WordsError

```rust
pub enum WordsError {
    Pack(PackError),
    Text(TextError),
    Engine(EngineError),
    NotLoaded(&'static str),
    BaseRow(u32),
    Blocks,
    Input,
    NotFinite,
}
```

Why a model could not be loaded or a text not turned into a vector.

**Variants**

- `Pack`: A file is not what the layout or the model description says.
- `Text`: The tokenizer could not be set up.
- `Engine`: The graph could not be loaded or run.
- `NotLoaded`: A part was handed over before one it depends on, or never.
- `BaseRow`: The base rows lack a token every text needs.
- `Blocks`: The blocks given are not the ones the text needs.
- `Input`: The input is not text, or not laid out as the call expects.
- `NotFinite`: The graph gave a number that is not finite.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `From<EngineError>`, `From<PackError>`, `From<TextError>`, `PartialEq`
