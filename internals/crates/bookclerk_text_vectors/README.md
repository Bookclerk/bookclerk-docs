# bookclerk_text_vectors

Turns batches of texts into a model's vectors, over HTTP.

The global catalog (`tools/catalog`) runs this in a Container to embed new
podcast episodes and their transcripts. It is the code its search Worker
runs as Wasm (`bookclerk-search-words`), so both give the vectors a library
would compute, but as native code, which needs a fraction of the computing.

There is one route besides `GET /health`: `POST /embed` with
`{"texts": ["…"]}` answers the vectors one after another as little-endian
32-bit floats, and names the model in the headers [`MODEL_HEADER`](#model_header) and
[`REVISION_HEADER`](#revision_header). Only the Worker that starts the Container reaches it.
Texts are neither logged nor kept.

| Item | Kind | Summary |
| --- | --- | --- |
| [`TextModel`](#textmodel) | struct | A model held in memory, its token rows included. |
| [`VectorsError`](#vectorserror) | enum | Why a model could not be read from its folder or run. |
| [`routes`](#routes) | function | The routes over a model. |
| [`MODEL_HEADER`](#model_header) | constant | Response header with the model's id. |
| [`REVISION_HEADER`](#revision_header) | constant | Response header with the model's revision. |
| [`MAX_TEXTS`](#max_texts) | constant | Most texts in one request. |

## Structs

### TextModel

```rust
pub struct TextModel {
    /* private fields */
}
```

A model held in memory, its token rows included.

#### TextModel::read

```rust
pub fn read(folder: &Path) -> Result<Self, VectorsError>
```

Reads a model from its folder. Every file is checked against the
digests in `model.json`.

##### Arguments

* `folder` - The folder, with the files under the names `model.json`
  gives them.

##### Errors

When a file is missing or is not what `model.json` says.

#### TextModel::vector

```rust
pub fn vector(&self, text: &str) -> Result<Vec<f32>, WordsError>
```

The vector of a text to be found, scaled to length one. Search words
are read another way and go to the search Worker. Runs on one core.

##### Errors

When the rows were changed or the graph fails.

Implements: `Debug`

## Enums

### VectorsError

```rust
pub enum VectorsError {
    Read(String, Error),
    Model(WordsError),
}
```

Why a model could not be read from its folder or run.

**Variants**

- `Read`: A file could not be read.
- `Model`: The model's files or a text were refused.

Implements: `Debug`, `Display`, `Error`, `From<WordsError>`

## Functions

### routes

```rust
pub fn routes(model: TextModel, cores: usize) -> Router
```

The routes over a model.

#### Arguments

* `model` - The model.
* `cores` - Requests worked on at once; the others wait their turn.

## Constants

### MODEL_HEADER

```rust
pub const MODEL_HEADER: HeaderName = _;
```

Response header with the model's id.

### REVISION_HEADER

```rust
pub const REVISION_HEADER: HeaderName = _;
```

Response header with the model's revision.

### MAX_TEXTS

```rust
pub const MAX_TEXTS: usize = 64;
```

Most texts in one request.
