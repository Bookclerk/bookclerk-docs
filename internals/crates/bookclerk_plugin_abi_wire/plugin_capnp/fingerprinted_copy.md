# bookclerk_plugin_abi_wire::plugin_capnp::fingerprinted_copy

| Item | Kind | Summary |
| --- | --- | --- |
| [`Owned`](#owned) | struct |  |
| [`Reader`](#reader) | struct |  |
| [`Builder`](#builder) | struct |  |
| [`Pipeline`](#pipeline) | struct |  |

## Structs

### Owned

```rust
pub struct Owned(/* private */);
```

Implements: `Clone`, `Copy`, `Introspect`, `Owned`, `OwnedStruct`, `Pipelined`, `SetterInput<Owned>`

### Reader

```rust
pub struct Reader<'a> {
    /* private fields */
}
```

#### Reader::reborrow

```rust
pub fn reborrow(&self) -> Reader<'_>
```

#### Reader::total_size

```rust
pub fn total_size(&self) -> Result<MessageSize>
```

#### Reader::get_work_id

```rust
pub fn get_work_id(self) -> Result<Reader<'a>>
```

#### Reader::has_work_id

```rust
pub fn has_work_id(&self) -> bool
```

#### Reader::get_edition_id

```rust
pub fn get_edition_id(self) -> Result<Reader<'a>>
```

#### Reader::has_edition_id

```rust
pub fn has_edition_id(&self) -> bool
```

#### Reader::get_identifiers

```rust
pub fn get_identifiers(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_identifiers

```rust
pub fn has_identifiers(&self) -> bool
```

#### Reader::get_store

```rust
pub fn get_store(self) -> Result<Reader<'a>>
```

#### Reader::has_store

```rust
pub fn has_store(&self) -> bool
```

#### Reader::get_files

```rust
pub fn get_files(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_files

```rust
pub fn has_files(&self) -> bool
```

#### Reader::get_store_identifiers

```rust
pub fn get_store_identifiers(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_store_identifiers

```rust
pub fn has_store_identifiers(&self) -> bool
```

Implements: `Clone`, `Copy`, `Debug`, `From<Reader<'a>>`, `From<StructReader<'a>>`, `FromPointerReader<'a>`, `HasTypeId`, `Imbue<'a>`, `IntoInternalStructReader<'a>`, `SetterInput<Owned>`

### Builder

```rust
pub struct Builder<'a> {
    /* private fields */
}
```

#### Builder::into_reader

```rust
pub fn into_reader(self) -> Reader<'a>
```

#### Builder::reborrow

```rust
pub fn reborrow(&mut self) -> Builder<'_>
```

#### Builder::reborrow_as_reader

```rust
pub fn reborrow_as_reader(&self) -> Reader<'_>
```

#### Builder::total_size

```rust
pub fn total_size(&self) -> Result<MessageSize>
```

#### Builder::get_work_id

```rust
pub fn get_work_id(self) -> Result<Builder<'a>>
```

#### Builder::set_work_id

```rust
pub fn set_work_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_work_id

```rust
pub fn init_work_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_work_id

```rust
pub fn has_work_id(&self) -> bool
```

#### Builder::get_edition_id

```rust
pub fn get_edition_id(self) -> Result<Builder<'a>>
```

#### Builder::set_edition_id

```rust
pub fn set_edition_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_edition_id

```rust
pub fn init_edition_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_edition_id

```rust
pub fn has_edition_id(&self) -> bool
```

#### Builder::get_identifiers

```rust
pub fn get_identifiers(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_identifiers

```rust
pub fn set_identifiers(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_identifiers

```rust
pub fn init_identifiers(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_identifiers

```rust
pub fn has_identifiers(&self) -> bool
```

#### Builder::get_store

```rust
pub fn get_store(self) -> Result<Builder<'a>>
```

#### Builder::set_store

```rust
pub fn set_store(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_store

```rust
pub fn init_store(self, size: u32) -> Builder<'a>
```

#### Builder::has_store

```rust
pub fn has_store(&self) -> bool
```

#### Builder::get_files

```rust
pub fn get_files(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_files

```rust
pub fn set_files(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_files

```rust
pub fn init_files(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_files

```rust
pub fn has_files(&self) -> bool
```

#### Builder::get_store_identifiers

```rust
pub fn get_store_identifiers(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_store_identifiers

```rust
pub fn set_store_identifiers(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_store_identifiers

```rust
pub fn init_store_identifiers(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_store_identifiers

```rust
pub fn has_store_identifiers(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
