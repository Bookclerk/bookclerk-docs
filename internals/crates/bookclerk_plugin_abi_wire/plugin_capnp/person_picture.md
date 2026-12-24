# bookclerk_plugin_abi_wire::plugin_capnp::person_picture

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

#### Reader::get_image_url

```rust
pub fn get_image_url(self) -> Result<Reader<'a>>
```

#### Reader::has_image_url

```rust
pub fn has_image_url(&self) -> bool
```

#### Reader::get_source_name

```rust
pub fn get_source_name(self) -> Result<Reader<'a>>
```

#### Reader::has_source_name

```rust
pub fn has_source_name(&self) -> bool
```

#### Reader::get_source_url

```rust
pub fn get_source_url(self) -> Result<Reader<'a>>
```

#### Reader::has_source_url

```rust
pub fn has_source_url(&self) -> bool
```

#### Reader::get_credit

```rust
pub fn get_credit(self) -> Result<Reader<'a>>
```

#### Reader::has_credit

```rust
pub fn has_credit(&self) -> bool
```

#### Reader::get_licence

```rust
pub fn get_licence(self) -> Result<Reader<'a>>
```

#### Reader::has_licence

```rust
pub fn has_licence(&self) -> bool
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

#### Builder::get_image_url

```rust
pub fn get_image_url(self) -> Result<Builder<'a>>
```

#### Builder::set_image_url

```rust
pub fn set_image_url(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_image_url

```rust
pub fn init_image_url(self, size: u32) -> Builder<'a>
```

#### Builder::has_image_url

```rust
pub fn has_image_url(&self) -> bool
```

#### Builder::get_source_name

```rust
pub fn get_source_name(self) -> Result<Builder<'a>>
```

#### Builder::set_source_name

```rust
pub fn set_source_name(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_source_name

```rust
pub fn init_source_name(self, size: u32) -> Builder<'a>
```

#### Builder::has_source_name

```rust
pub fn has_source_name(&self) -> bool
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

#### Builder::get_credit

```rust
pub fn get_credit(self) -> Result<Builder<'a>>
```

#### Builder::set_credit

```rust
pub fn set_credit(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_credit

```rust
pub fn init_credit(self, size: u32) -> Builder<'a>
```

#### Builder::has_credit

```rust
pub fn has_credit(&self) -> bool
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

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
