# bookclerk_plugin_abi_wire::plugin_capnp::library_book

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

#### Reader::get_kind

```rust
pub fn get_kind(self) -> Result<WorkKind, NotInSchema>
```

#### Reader::get_title

```rust
pub fn get_title(self) -> Result<Reader<'a>>
```

#### Reader::has_title

```rust
pub fn has_title(&self) -> bool
```

#### Reader::get_description

```rust
pub fn get_description(self) -> Result<Reader<'a>>
```

#### Reader::has_description

```rust
pub fn has_description(&self) -> bool
```

#### Reader::get_series_position

```rust
pub fn get_series_position(self) -> Result<Reader<'a>>
```

#### Reader::has_series_position

```rust
pub fn has_series_position(&self) -> bool
```

#### Reader::get_genres

```rust
pub fn get_genres(self) -> Result<Reader<'a>>
```

#### Reader::has_genres

```rust
pub fn has_genres(&self) -> bool
```

#### Reader::get_names

```rust
pub fn get_names(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_names

```rust
pub fn has_names(&self) -> bool
```

#### Reader::get_editions

```rust
pub fn get_editions(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_editions

```rust
pub fn has_editions(&self) -> bool
```

#### Reader::get_held

```rust
pub fn get_held(self) -> bool
```

#### Reader::get_library_url

```rust
pub fn get_library_url(self) -> Result<Reader<'a>>
```

#### Reader::has_library_url

```rust
pub fn has_library_url(&self) -> bool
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

#### Builder::get_kind

```rust
pub fn get_kind(self) -> Result<WorkKind, NotInSchema>
```

#### Builder::set_kind

```rust
pub fn set_kind(&mut self, value: WorkKind)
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

#### Builder::get_description

```rust
pub fn get_description(self) -> Result<Builder<'a>>
```

#### Builder::set_description

```rust
pub fn set_description(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_description

```rust
pub fn init_description(self, size: u32) -> Builder<'a>
```

#### Builder::has_description

```rust
pub fn has_description(&self) -> bool
```

#### Builder::get_series_position

```rust
pub fn get_series_position(self) -> Result<Builder<'a>>
```

#### Builder::set_series_position

```rust
pub fn set_series_position(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_series_position

```rust
pub fn init_series_position(self, size: u32) -> Builder<'a>
```

#### Builder::has_series_position

```rust
pub fn has_series_position(&self) -> bool
```

#### Builder::get_genres

```rust
pub fn get_genres(self) -> Result<Builder<'a>>
```

#### Builder::set_genres

```rust
pub fn set_genres(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_genres

```rust
pub fn init_genres(self, size: u32) -> Builder<'a>
```

#### Builder::has_genres

```rust
pub fn has_genres(&self) -> bool
```

#### Builder::get_names

```rust
pub fn get_names(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_names

```rust
pub fn set_names(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_names

```rust
pub fn init_names(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_names

```rust
pub fn has_names(&self) -> bool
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

#### Builder::get_held

```rust
pub fn get_held(self) -> bool
```

#### Builder::set_held

```rust
pub fn set_held(&mut self, value: bool)
```

#### Builder::get_library_url

```rust
pub fn get_library_url(self) -> Result<Builder<'a>>
```

#### Builder::set_library_url

```rust
pub fn set_library_url(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_library_url

```rust
pub fn init_library_url(self, size: u32) -> Builder<'a>
```

#### Builder::has_library_url

```rust
pub fn has_library_url(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
