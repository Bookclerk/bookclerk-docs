# bookclerk_plugin_abi_wire::plugin_capnp::fetch_options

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

#### Reader::get_download_cover

```rust
pub fn get_download_cover(self) -> bool
```

#### Reader::get_download_pdf

```rust
pub fn get_download_pdf(self) -> bool
```

#### Reader::get_cover_size

```rust
pub fn get_cover_size(self) -> Result<Reader<'a>>
```

#### Reader::has_cover_size

```rust
pub fn has_cover_size(&self) -> bool
```

#### Reader::get_chapter_layout

```rust
pub fn get_chapter_layout(self) -> Result<Reader<'a>>
```

#### Reader::has_chapter_layout

```rust
pub fn has_chapter_layout(&self) -> bool
```

#### Reader::get_download_clips_bookmarks

```rust
pub fn get_download_clips_bookmarks(self) -> bool
```

#### Reader::get_retain_aax_file

```rust
pub fn get_retain_aax_file(self) -> bool
```

#### Reader::get_download_speed_limit_kbps

```rust
pub fn get_download_speed_limit_kbps(self) -> u32
```

#### Reader::get_save_metadata_json

```rust
pub fn get_save_metadata_json(self) -> bool
```

#### Reader::get_records_only

```rust
pub fn get_records_only(self) -> bool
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

#### Builder::get_download_cover

```rust
pub fn get_download_cover(self) -> bool
```

#### Builder::set_download_cover

```rust
pub fn set_download_cover(&mut self, value: bool)
```

#### Builder::get_download_pdf

```rust
pub fn get_download_pdf(self) -> bool
```

#### Builder::set_download_pdf

```rust
pub fn set_download_pdf(&mut self, value: bool)
```

#### Builder::get_cover_size

```rust
pub fn get_cover_size(self) -> Result<Builder<'a>>
```

#### Builder::set_cover_size

```rust
pub fn set_cover_size(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_cover_size

```rust
pub fn init_cover_size(self, size: u32) -> Builder<'a>
```

#### Builder::has_cover_size

```rust
pub fn has_cover_size(&self) -> bool
```

#### Builder::get_chapter_layout

```rust
pub fn get_chapter_layout(self) -> Result<Builder<'a>>
```

#### Builder::set_chapter_layout

```rust
pub fn set_chapter_layout(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_chapter_layout

```rust
pub fn init_chapter_layout(self, size: u32) -> Builder<'a>
```

#### Builder::has_chapter_layout

```rust
pub fn has_chapter_layout(&self) -> bool
```

#### Builder::get_download_clips_bookmarks

```rust
pub fn get_download_clips_bookmarks(self) -> bool
```

#### Builder::set_download_clips_bookmarks

```rust
pub fn set_download_clips_bookmarks(&mut self, value: bool)
```

#### Builder::get_retain_aax_file

```rust
pub fn get_retain_aax_file(self) -> bool
```

#### Builder::set_retain_aax_file

```rust
pub fn set_retain_aax_file(&mut self, value: bool)
```

#### Builder::get_download_speed_limit_kbps

```rust
pub fn get_download_speed_limit_kbps(self) -> u32
```

#### Builder::set_download_speed_limit_kbps

```rust
pub fn set_download_speed_limit_kbps(&mut self, value: u32)
```

#### Builder::get_save_metadata_json

```rust
pub fn get_save_metadata_json(self) -> bool
```

#### Builder::set_save_metadata_json

```rust
pub fn set_save_metadata_json(&mut self, value: bool)
```

#### Builder::get_records_only

```rust
pub fn get_records_only(self) -> bool
```

#### Builder::set_records_only

```rust
pub fn set_records_only(&mut self, value: bool)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
