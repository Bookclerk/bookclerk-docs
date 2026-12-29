# bookclerk_plugin_abi_wire::plugin_capnp::sign_in_field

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

#### Reader::get_name

```rust
pub fn get_name(self) -> Result<Reader<'a>>
```

#### Reader::has_name

```rust
pub fn has_name(&self) -> bool
```

#### Reader::get_label

```rust
pub fn get_label(self) -> Result<Reader<'a>>
```

#### Reader::has_label

```rust
pub fn has_label(&self) -> bool
```

#### Reader::get_kind

```rust
pub fn get_kind(self) -> Result<SignInFieldKind, NotInSchema>
```

#### Reader::get_value

```rust
pub fn get_value(self) -> Result<Reader<'a>>
```

#### Reader::has_value

```rust
pub fn has_value(&self) -> bool
```

#### Reader::get_options

```rust
pub fn get_options(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_options

```rust
pub fn has_options(&self) -> bool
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

#### Builder::get_label

```rust
pub fn get_label(self) -> Result<Builder<'a>>
```

#### Builder::set_label

```rust
pub fn set_label(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_label

```rust
pub fn init_label(self, size: u32) -> Builder<'a>
```

#### Builder::has_label

```rust
pub fn has_label(&self) -> bool
```

#### Builder::get_kind

```rust
pub fn get_kind(self) -> Result<SignInFieldKind, NotInSchema>
```

#### Builder::set_kind

```rust
pub fn set_kind(&mut self, value: SignInFieldKind)
```

#### Builder::get_value

```rust
pub fn get_value(self) -> Result<Builder<'a>>
```

#### Builder::set_value

```rust
pub fn set_value(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_value

```rust
pub fn init_value(self, size: u32) -> Builder<'a>
```

#### Builder::has_value

```rust
pub fn has_value(&self) -> bool
```

#### Builder::get_options

```rust
pub fn get_options(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_options

```rust
pub fn set_options(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_options

```rust
pub fn init_options(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_options

```rust
pub fn has_options(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
