# bookclerk_plugin_abi_wire::plugin_capnp::metadata_edition_group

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

#### Reader::get_identifier

```rust
pub fn get_identifier(self) -> Result<Reader<'a>>
```

#### Reader::has_identifier

```rust
pub fn has_identifier(&self) -> bool
```

#### Reader::get_work_identifiers

```rust
pub fn get_work_identifiers(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_work_identifiers

```rust
pub fn has_work_identifiers(&self) -> bool
```

#### Reader::get_editions

```rust
pub fn get_editions(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_editions

```rust
pub fn has_editions(&self) -> bool
```

#### Reader::get_other_identifiers

```rust
pub fn get_other_identifiers(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_other_identifiers

```rust
pub fn has_other_identifiers(&self) -> bool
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

#### Builder::get_identifier

```rust
pub fn get_identifier(self) -> Result<Builder<'a>>
```

#### Builder::set_identifier

```rust
pub fn set_identifier(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_identifier

```rust
pub fn init_identifier(self) -> Builder<'a>
```

#### Builder::has_identifier

```rust
pub fn has_identifier(&self) -> bool
```

#### Builder::get_work_identifiers

```rust
pub fn get_work_identifiers(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_work_identifiers

```rust
pub fn set_work_identifiers(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_work_identifiers

```rust
pub fn init_work_identifiers(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_work_identifiers

```rust
pub fn has_work_identifiers(&self) -> bool
```

#### Builder::get_editions

```rust
pub fn get_editions(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_editions

```rust
pub fn set_editions(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_editions

```rust
pub fn init_editions(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_editions

```rust
pub fn has_editions(&self) -> bool
```

#### Builder::get_other_identifiers

```rust
pub fn get_other_identifiers(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_other_identifiers

```rust
pub fn set_other_identifiers(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_other_identifiers

```rust
pub fn init_other_identifiers(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_other_identifiers

```rust
pub fn has_other_identifiers(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_identifier

```rust
pub fn get_identifier(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
