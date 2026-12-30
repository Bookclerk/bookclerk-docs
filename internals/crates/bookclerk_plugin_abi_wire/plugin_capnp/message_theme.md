# bookclerk_plugin_abi_wire::plugin_capnp::message_theme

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

#### Reader::get_revision

```rust
pub fn get_revision(self) -> Result<Reader<'a>>
```

#### Reader::has_revision

```rust
pub fn has_revision(&self) -> bool
```

#### Reader::get_name

```rust
pub fn get_name(self) -> Result<Reader<'a>>
```

#### Reader::has_name

```rust
pub fn has_name(&self) -> bool
```

#### Reader::get_page

```rust
pub fn get_page(self) -> Result<Reader<'a>>
```

#### Reader::has_page

```rust
pub fn has_page(&self) -> bool
```

#### Reader::get_card

```rust
pub fn get_card(self) -> Result<Reader<'a>>
```

#### Reader::has_card

```rust
pub fn has_card(&self) -> bool
```

#### Reader::get_panel

```rust
pub fn get_panel(self) -> Result<Reader<'a>>
```

#### Reader::has_panel

```rust
pub fn has_panel(&self) -> bool
```

#### Reader::get_text

```rust
pub fn get_text(self) -> Result<Reader<'a>>
```

#### Reader::has_text

```rust
pub fn has_text(&self) -> bool
```

#### Reader::get_muted_text

```rust
pub fn get_muted_text(self) -> Result<Reader<'a>>
```

#### Reader::has_muted_text

```rust
pub fn has_muted_text(&self) -> bool
```

#### Reader::get_accent

```rust
pub fn get_accent(self) -> Result<Reader<'a>>
```

#### Reader::has_accent

```rust
pub fn has_accent(&self) -> bool
```

#### Reader::get_line

```rust
pub fn get_line(self) -> Result<Reader<'a>>
```

#### Reader::has_line

```rust
pub fn has_line(&self) -> bool
```

#### Reader::get_button_background

```rust
pub fn get_button_background(self) -> Result<Reader<'a>>
```

#### Reader::has_button_background

```rust
pub fn has_button_background(&self) -> bool
```

#### Reader::get_button_text

```rust
pub fn get_button_text(self) -> Result<Reader<'a>>
```

#### Reader::has_button_text

```rust
pub fn has_button_text(&self) -> bool
```

#### Reader::get_heading_font

```rust
pub fn get_heading_font(self) -> Result<Reader<'a>>
```

#### Reader::has_heading_font

```rust
pub fn has_heading_font(&self) -> bool
```

#### Reader::get_body_font

```rust
pub fn get_body_font(self) -> Result<Reader<'a>>
```

#### Reader::has_body_font

```rust
pub fn has_body_font(&self) -> bool
```

#### Reader::get_corner_radius_px

```rust
pub fn get_corner_radius_px(self) -> u16
```

#### Reader::get_logo

```rust
pub fn get_logo(self) -> Result<Reader<'a>>
```

#### Reader::has_logo

```rust
pub fn has_logo(&self) -> bool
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

#### Builder::get_name

```rust
pub fn get_name(self) -> Result<Builder<'a>>
```

#### Builder::set_name

```rust
pub fn set_name(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_name

```rust
pub fn init_name(self, size: u32) -> Builder<'a>
```

#### Builder::has_name

```rust
pub fn has_name(&self) -> bool
```

#### Builder::get_page

```rust
pub fn get_page(self) -> Result<Builder<'a>>
```

#### Builder::set_page

```rust
pub fn set_page(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_page

```rust
pub fn init_page(self, size: u32) -> Builder<'a>
```

#### Builder::has_page

```rust
pub fn has_page(&self) -> bool
```

#### Builder::get_card

```rust
pub fn get_card(self) -> Result<Builder<'a>>
```

#### Builder::set_card

```rust
pub fn set_card(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_card

```rust
pub fn init_card(self, size: u32) -> Builder<'a>
```

#### Builder::has_card

```rust
pub fn has_card(&self) -> bool
```

#### Builder::get_panel

```rust
pub fn get_panel(self) -> Result<Builder<'a>>
```

#### Builder::set_panel

```rust
pub fn set_panel(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_panel

```rust
pub fn init_panel(self, size: u32) -> Builder<'a>
```

#### Builder::has_panel

```rust
pub fn has_panel(&self) -> bool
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

#### Builder::get_muted_text

```rust
pub fn get_muted_text(self) -> Result<Builder<'a>>
```

#### Builder::set_muted_text

```rust
pub fn set_muted_text(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_muted_text

```rust
pub fn init_muted_text(self, size: u32) -> Builder<'a>
```

#### Builder::has_muted_text

```rust
pub fn has_muted_text(&self) -> bool
```

#### Builder::get_accent

```rust
pub fn get_accent(self) -> Result<Builder<'a>>
```

#### Builder::set_accent

```rust
pub fn set_accent(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_accent

```rust
pub fn init_accent(self, size: u32) -> Builder<'a>
```

#### Builder::has_accent

```rust
pub fn has_accent(&self) -> bool
```

#### Builder::get_line

```rust
pub fn get_line(self) -> Result<Builder<'a>>
```

#### Builder::set_line

```rust
pub fn set_line(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_line

```rust
pub fn init_line(self, size: u32) -> Builder<'a>
```

#### Builder::has_line

```rust
pub fn has_line(&self) -> bool
```

#### Builder::get_button_background

```rust
pub fn get_button_background(self) -> Result<Builder<'a>>
```

#### Builder::set_button_background

```rust
pub fn set_button_background(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_button_background

```rust
pub fn init_button_background(self, size: u32) -> Builder<'a>
```

#### Builder::has_button_background

```rust
pub fn has_button_background(&self) -> bool
```

#### Builder::get_button_text

```rust
pub fn get_button_text(self) -> Result<Builder<'a>>
```

#### Builder::set_button_text

```rust
pub fn set_button_text(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_button_text

```rust
pub fn init_button_text(self, size: u32) -> Builder<'a>
```

#### Builder::has_button_text

```rust
pub fn has_button_text(&self) -> bool
```

#### Builder::get_heading_font

```rust
pub fn get_heading_font(self) -> Result<Builder<'a>>
```

#### Builder::set_heading_font

```rust
pub fn set_heading_font(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_heading_font

```rust
pub fn init_heading_font(self, size: u32) -> Builder<'a>
```

#### Builder::has_heading_font

```rust
pub fn has_heading_font(&self) -> bool
```

#### Builder::get_body_font

```rust
pub fn get_body_font(self) -> Result<Builder<'a>>
```

#### Builder::set_body_font

```rust
pub fn set_body_font(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_body_font

```rust
pub fn init_body_font(self, size: u32) -> Builder<'a>
```

#### Builder::has_body_font

```rust
pub fn has_body_font(&self) -> bool
```

#### Builder::get_corner_radius_px

```rust
pub fn get_corner_radius_px(self) -> u16
```

#### Builder::set_corner_radius_px

```rust
pub fn set_corner_radius_px(&mut self, value: u16)
```

#### Builder::get_logo

```rust
pub fn get_logo(self) -> Result<Builder<'a>>
```

#### Builder::set_logo

```rust
pub fn set_logo(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_logo

```rust
pub fn init_logo(self) -> Builder<'a>
```

#### Builder::has_logo

```rust
pub fn has_logo(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_logo

```rust
pub fn get_logo(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
