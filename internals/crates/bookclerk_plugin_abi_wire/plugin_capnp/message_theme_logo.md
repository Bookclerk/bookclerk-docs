# bookclerk_plugin_abi_wire::plugin_capnp::message_theme_logo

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

#### Reader::get_png

```rust
pub fn get_png(self) -> Result<Reader<'a>>
```

#### Reader::has_png

```rust
pub fn has_png(&self) -> bool
```

#### Reader::get_width

```rust
pub fn get_width(self) -> u16
```

#### Reader::get_height

```rust
pub fn get_height(self) -> u16
```

#### Reader::get_alt

```rust
pub fn get_alt(self) -> Result<Reader<'a>>
```

#### Reader::has_alt

```rust
pub fn has_alt(&self) -> bool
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

#### Builder::get_png

```rust
pub fn get_png(self) -> Result<Builder<'a>>
```

#### Builder::set_png

```rust
pub fn set_png(&mut self, value: Reader<'_>)
```

#### Builder::init_png

```rust
pub fn init_png(self, size: u32) -> Builder<'a>
```

#### Builder::has_png

```rust
pub fn has_png(&self) -> bool
```

#### Builder::get_width

```rust
pub fn get_width(self) -> u16
```

#### Builder::set_width

```rust
pub fn set_width(&mut self, value: u16)
```

#### Builder::get_height

```rust
pub fn get_height(self) -> u16
```

#### Builder::set_height

```rust
pub fn set_height(&mut self, value: u16)
```

#### Builder::get_alt

```rust
pub fn get_alt(self) -> Result<Builder<'a>>
```

#### Builder::set_alt

```rust
pub fn set_alt(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_alt

```rust
pub fn init_alt(self, size: u32) -> Builder<'a>
```

#### Builder::has_alt

```rust
pub fn has_alt(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
