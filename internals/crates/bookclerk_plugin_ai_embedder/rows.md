# bookclerk_plugin_ai_embedder::rows

Row packs left on disk: a row is read when a text needs it.

A published pack holds a row for every token of the vocabulary, 100 MB
of them, and a text uses a few hundred. [`RowFile`](#rowfile) keeps the pack's id
column in memory (4 bytes a token) and reads each row from the file at
the offset the index gives.

The rows are read with positioned reads rather than mapped into memory.
A mapping brings in the pages around each one touched, which measured
as nearly the whole file, and needs unsafe code.

## Structs

### RowFile

```rust
pub struct RowFile {
    /* private fields */
}
```

A checked row pack whose rows stay on disk.

The file stays open while the model is loaded, so a model that replaces
this one on disk (a rename, never a write into the file) does not change
the rows read here.

#### RowFile::open

```rust
pub fn open(dir: &Path, listed: &PackFile, row_bytes: usize) -> Result<Self, ModelError>
```

Opens a listed row pack and checks it: its length and SHA-256
against the model description, read in pieces, then its layout.

##### Arguments

* `dir` - The model directory.
* `listed` - The pack's entry in the model description.
* `row_bytes` - Bytes per row the model's tables add up to.

##### Errors

[`ModelError::Io`](model.md#modelerror) when the file cannot be read, and
[`ModelError::Pack`](model.md#modelerror) when it is not the file listed or not a row
pack of this model.

#### RowFile::offset

```rust
pub fn offset(&self, id: u32) -> Option<u64>
```

Where the row of token `id` starts, or `None` when the pack does not
hold the token. Reads nothing from disk.

#### RowFile::read

```rust
pub fn read(&self, offset: u64, row: &mut [u8]) -> Result<(), ModelError>
```

Reads one row.

##### Arguments

* `offset` - What [`RowFile::offset`](#rowfileoffset) gave for the token.
* `row` - Takes the row; as long as the model's rows.

##### Errors

[`ModelError::Io`](model.md#modelerror) when the file cannot be read or ends early.

Implements: `Debug`
