# bookclerk_plugin_ai_embedder::rows

Row packs left on disk: a row is read when a text needs it.

A published pack holds a row for every token of the vocabulary, 100 MB
of them, and a text uses a few hundred. [`RowFile`](#rowfile) checks and keeps the
pack's head in memory (about 7 bytes a token) and reads the block of rows
that holds a token's when a text needs it, checking the block against its
digest in the head. So a changed file is noticed without reading all of
it first.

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
pub fn open(
    dir: &Path,
    listed: &RowPackSpec,
    row_bytes: usize,
) -> Result<Self, ModelError>
```

Opens a listed row pack and checks its length and its head against
the model description. The rows are checked when they are read.

##### Arguments

* `dir` - The model directory.
* `listed` - The pack's entry in the model description.
* `row_bytes` - Bytes per row the model's tables add up to.

##### Errors

[`ModelError::Io`](model.md#modelerror) when the file cannot be read, and
[`ModelError::Pack`](model.md#modelerror) when it is not the file listed or not a row
pack of this model.

#### RowFile::locate

```rust
pub fn locate(&self, id: u32) -> Option<RowPlace>
```

Where the row of token `id` is, or `None` when the pack does not hold
the token. Reads nothing from disk.

#### RowFile::read_block

```rust
pub fn read_block(&self, place: &RowPlace, block: &mut Vec<u8>) -> Result<(), ModelError>
```

Reads and checks the block that holds a row.

##### Arguments

* `place` - What [`RowFile::locate`](#rowfilelocate) gave for the token.
* `block` - Takes the block's bytes in place of what it held; the row
  starts at `RowPlace::row_start`.

##### Errors

[`ModelError::Io`](model.md#modelerror) when the file cannot be read or ends early, and
[`ModelError::Damaged`](model.md#modelerror) when the block is not the one the pack was
written with.

Implements: `Debug`
