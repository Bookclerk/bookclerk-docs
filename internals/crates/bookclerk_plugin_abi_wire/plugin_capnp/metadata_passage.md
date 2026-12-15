# bookclerk_plugin_abi_wire::plugin_capnp::metadata_passage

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

#### Reader::get_kind

```rust
pub fn get_kind(self) -> Result<PassageKind, NotInSchema>
```

#### Reader::get_language

```rust
pub fn get_language(self) -> Result<Reader<'a>>
```

#### Reader::has_language

```rust
pub fn has_language(&self) -> bool
```

#### Reader::get_text

```rust
pub fn get_text(self) -> Result<Reader<'a>>
```

#### Reader::has_text

```rust
pub fn has_text(&self) -> bool
```

#### Reader::get_source_url

```rust
pub fn get_source_url(self) -> Result<Reader<'a>>
```

#### Reader::has_source_url

```rust
pub fn has_source_url(&self) -> bool
```

#### Reader::get_revision

```rust
pub fn get_revision(self) -> Result<Reader<'a>>
```

#### Reader::has_revision

```rust
pub fn has_revision(&self) -> bool
```

#### Reader::get_licence

```rust
pub fn get_licence(self) -> Result<Reader<'a>>
```

#### Reader::has_licence

```rust
pub fn has_licence(&self) -> bool
```

#### Reader::get_title

```rust
pub fn get_title(self) -> Result<Reader<'a>>
```

#### Reader::has_title

```rust
pub fn has_title(&self) -> bool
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

#### Builder::get_kind

```rust
pub fn get_kind(self) -> Result<PassageKind, NotInSchema>
```

#### Builder::set_kind

```rust
pub fn set_kind(&mut self, value: PassageKind)
```

#### Builder::get_language

```rust
pub fn get_language(self) -> Result<Builder<'a>>
```

#### Builder::set_language

```rust
pub fn set_language(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_language

```rust
pub fn init_language(self, size: u32) -> Builder<'a>
```

#### Builder::has_language

```rust
pub fn has_language(&self) -> bool
```

#### Builder::get_text

```rust
pub fn get_text(self) -> Result<Builder<'a>>
```

#### Builder::set_text

```rust
pub fn set_text(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_text

```rust
pub fn init_text(self, size: u32) -> Builder<'a>
```

#### Builder::has_text

```rust
pub fn has_text(&self) -> bool
```

#### Builder::get_source_url

```rust
pub fn get_source_url(self) -> Result<Builder<'a>>
```

#### Builder::set_source_url

```rust
pub fn set_source_url(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_source_url

```rust
pub fn init_source_url(self, size: u32) -> Builder<'a>
```

#### Builder::has_source_url

```rust
pub fn has_source_url(&self) -> bool
```

#### Builder::get_revision

```rust
pub fn get_revision(self) -> Result<Builder<'a>>
```

#### Builder::set_revision

```rust
pub fn set_revision(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_revision

```rust
pub fn init_revision(self, size: u32) -> Builder<'a>
```

#### Builder::has_revision

```rust
pub fn has_revision(&self) -> bool
```

#### Builder::get_licence

```rust
pub fn get_licence(self) -> Result<Builder<'a>>
```

#### Builder::set_licence

```rust
pub fn set_licence(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_licence

```rust
pub fn init_licence(self, size: u32) -> Builder<'a>
```

#### Builder::has_licence

```rust
pub fn has_licence(&self) -> bool
```

#### Builder::get_title

```rust
pub fn get_title(self) -> Result<Builder<'a>>
```

#### Builder::set_title

```rust
pub fn set_title(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_title

```rust
pub fn init_title(self, size: u32) -> Builder<'a>
```

#### Builder::has_title

```rust
pub fn has_title(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
