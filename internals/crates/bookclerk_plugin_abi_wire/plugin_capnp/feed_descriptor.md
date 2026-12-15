# bookclerk_plugin_abi_wire::plugin_capnp::feed_descriptor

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

#### Reader::get_feed_id

```rust
pub fn get_feed_id(self) -> Result<Reader<'a>>
```

#### Reader::has_feed_id

```rust
pub fn has_feed_id(&self) -> bool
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

#### Reader::get_kind

```rust
pub fn get_kind(self) -> Result<FeedKind, NotInSchema>
```

#### Reader::get_regions

```rust
pub fn get_regions(self) -> Result<Reader<'a>>
```

#### Reader::has_regions

```rust
pub fn has_regions(&self) -> bool
```

#### Reader::get_languages

```rust
pub fn get_languages(self) -> Result<Reader<'a>>
```

#### Reader::has_languages

```rust
pub fn has_languages(&self) -> bool
```

#### Reader::get_refresh_every_hours

```rust
pub fn get_refresh_every_hours(self) -> u32
```

#### Reader::get_attribution

```rust
pub fn get_attribution(self) -> Result<Reader<'a>>
```

#### Reader::has_attribution

```rust
pub fn has_attribution(&self) -> bool
```

#### Reader::get_media_kinds

```rust
pub fn get_media_kinds(self) -> Result<Reader<'a, MediaKind>>
```

#### Reader::has_media_kinds

```rust
pub fn has_media_kinds(&self) -> bool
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

#### Builder::get_feed_id

```rust
pub fn get_feed_id(self) -> Result<Builder<'a>>
```

#### Builder::set_feed_id

```rust
pub fn set_feed_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_feed_id

```rust
pub fn init_feed_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_feed_id

```rust
pub fn has_feed_id(&self) -> bool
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

#### Builder::get_kind

```rust
pub fn get_kind(self) -> Result<FeedKind, NotInSchema>
```

#### Builder::set_kind

```rust
pub fn set_kind(&mut self, value: FeedKind)
```

#### Builder::get_regions

```rust
pub fn get_regions(self) -> Result<Builder<'a>>
```

#### Builder::set_regions

```rust
pub fn set_regions(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_regions

```rust
pub fn init_regions(self, size: u32) -> Builder<'a>
```

#### Builder::has_regions

```rust
pub fn has_regions(&self) -> bool
```

#### Builder::get_languages

```rust
pub fn get_languages(self) -> Result<Builder<'a>>
```

#### Builder::set_languages

```rust
pub fn set_languages(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_languages

```rust
pub fn init_languages(self, size: u32) -> Builder<'a>
```

#### Builder::has_languages

```rust
pub fn has_languages(&self) -> bool
```

#### Builder::get_refresh_every_hours

```rust
pub fn get_refresh_every_hours(self) -> u32
```

#### Builder::set_refresh_every_hours

```rust
pub fn set_refresh_every_hours(&mut self, value: u32)
```

#### Builder::get_attribution

```rust
pub fn get_attribution(self) -> Result<Builder<'a>>
```

#### Builder::set_attribution

```rust
pub fn set_attribution(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_attribution

```rust
pub fn init_attribution(self) -> Builder<'a>
```

#### Builder::has_attribution

```rust
pub fn has_attribution(&self) -> bool
```

#### Builder::get_media_kinds

```rust
pub fn get_media_kinds(self) -> Result<Builder<'a, MediaKind>>
```

#### Builder::set_media_kinds

```rust
pub fn set_media_kinds(&mut self, value: impl SetterInput<Owned<MediaKind>>) -> Result<()>
```

#### Builder::init_media_kinds

```rust
pub fn init_media_kinds(self, size: u32) -> Builder<'a, MediaKind>
```

#### Builder::has_media_kinds

```rust
pub fn has_media_kinds(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_attribution

```rust
pub fn get_attribution(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
