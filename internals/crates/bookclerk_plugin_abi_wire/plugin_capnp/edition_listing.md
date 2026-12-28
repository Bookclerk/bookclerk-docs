# bookclerk_plugin_abi_wire::plugin_capnp::edition_listing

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

#### Reader::get_source_package

```rust
pub fn get_source_package(self) -> Result<Reader<'a>>
```

#### Reader::has_source_package

```rust
pub fn has_source_package(&self) -> bool
```

#### Reader::get_media_kind

```rust
pub fn get_media_kind(self) -> Result<MediaKind, NotInSchema>
```

#### Reader::get_title

```rust
pub fn get_title(self) -> Result<Reader<'a>>
```

#### Reader::has_title

```rust
pub fn has_title(&self) -> bool
```

#### Reader::get_subtitle

```rust
pub fn get_subtitle(self) -> Result<Reader<'a>>
```

#### Reader::has_subtitle

```rust
pub fn has_subtitle(&self) -> bool
```

#### Reader::get_authors

```rust
pub fn get_authors(self) -> Result<Reader<'a>>
```

#### Reader::has_authors

```rust
pub fn has_authors(&self) -> bool
```

#### Reader::get_narrators

```rust
pub fn get_narrators(self) -> Result<Reader<'a>>
```

#### Reader::has_narrators

```rust
pub fn has_narrators(&self) -> bool
```

#### Reader::get_series

```rust
pub fn get_series(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_series

```rust
pub fn has_series(&self) -> bool
```

#### Reader::get_publisher

```rust
pub fn get_publisher(self) -> Result<Reader<'a>>
```

#### Reader::has_publisher

```rust
pub fn has_publisher(&self) -> bool
```

#### Reader::get_published_at

```rust
pub fn get_published_at(self) -> Result<Reader<'a>>
```

#### Reader::has_published_at

```rust
pub fn has_published_at(&self) -> bool
```

#### Reader::get_length_minutes

```rust
pub fn get_length_minutes(self) -> u64
```

#### Reader::get_language

```rust
pub fn get_language(self) -> Result<Reader<'a>>
```

#### Reader::has_language

```rust
pub fn has_language(&self) -> bool
```

#### Reader::get_abridgement

```rust
pub fn get_abridgement(self) -> Result<Abridgement, NotInSchema>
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

#### Builder::get_source_package

```rust
pub fn get_source_package(self) -> Result<Builder<'a>>
```

#### Builder::set_source_package

```rust
pub fn set_source_package(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_source_package

```rust
pub fn init_source_package(self, size: u32) -> Builder<'a>
```

#### Builder::has_source_package

```rust
pub fn has_source_package(&self) -> bool
```

#### Builder::get_media_kind

```rust
pub fn get_media_kind(self) -> Result<MediaKind, NotInSchema>
```

#### Builder::set_media_kind

```rust
pub fn set_media_kind(&mut self, value: MediaKind)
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

#### Builder::get_subtitle

```rust
pub fn get_subtitle(self) -> Result<Builder<'a>>
```

#### Builder::set_subtitle

```rust
pub fn set_subtitle(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_subtitle

```rust
pub fn init_subtitle(self, size: u32) -> Builder<'a>
```

#### Builder::has_subtitle

```rust
pub fn has_subtitle(&self) -> bool
```

#### Builder::get_authors

```rust
pub fn get_authors(self) -> Result<Builder<'a>>
```

#### Builder::set_authors

```rust
pub fn set_authors(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_authors

```rust
pub fn init_authors(self, size: u32) -> Builder<'a>
```

#### Builder::has_authors

```rust
pub fn has_authors(&self) -> bool
```

#### Builder::get_narrators

```rust
pub fn get_narrators(self) -> Result<Builder<'a>>
```

#### Builder::set_narrators

```rust
pub fn set_narrators(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_narrators

```rust
pub fn init_narrators(self, size: u32) -> Builder<'a>
```

#### Builder::has_narrators

```rust
pub fn has_narrators(&self) -> bool
```

#### Builder::get_series

```rust
pub fn get_series(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_series

```rust
pub fn set_series(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_series

```rust
pub fn init_series(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_series

```rust
pub fn has_series(&self) -> bool
```

#### Builder::get_publisher

```rust
pub fn get_publisher(self) -> Result<Builder<'a>>
```

#### Builder::set_publisher

```rust
pub fn set_publisher(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_publisher

```rust
pub fn init_publisher(self, size: u32) -> Builder<'a>
```

#### Builder::has_publisher

```rust
pub fn has_publisher(&self) -> bool
```

#### Builder::get_published_at

```rust
pub fn get_published_at(self) -> Result<Builder<'a>>
```

#### Builder::set_published_at

```rust
pub fn set_published_at(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_published_at

```rust
pub fn init_published_at(self, size: u32) -> Builder<'a>
```

#### Builder::has_published_at

```rust
pub fn has_published_at(&self) -> bool
```

#### Builder::get_length_minutes

```rust
pub fn get_length_minutes(self) -> u64
```

#### Builder::set_length_minutes

```rust
pub fn set_length_minutes(&mut self, value: u64)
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

#### Builder::get_abridgement

```rust
pub fn get_abridgement(self) -> Result<Abridgement, NotInSchema>
```

#### Builder::set_abridgement

```rust
pub fn set_abridgement(&mut self, value: Abridgement)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
