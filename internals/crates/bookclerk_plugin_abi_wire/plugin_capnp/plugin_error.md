# bookclerk_plugin_abi_wire::plugin_capnp::plugin_error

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

#### Reader::get_code

```rust
pub fn get_code(self) -> Result<Reader<'a>>
```

#### Reader::has_code

```rust
pub fn has_code(&self) -> bool
```

#### Reader::get_message

```rust
pub fn get_message(self) -> Result<Reader<'a>>
```

#### Reader::has_message

```rust
pub fn has_message(&self) -> bool
```

#### Reader::get_details

```rust
pub fn get_details(self) -> Result<Reader<'a>>
```

#### Reader::has_details

```rust
pub fn has_details(&self) -> bool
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

#### Builder::get_code

```rust
pub fn get_code(self) -> Result<Builder<'a>>
```

#### Builder::set_code

```rust
pub fn set_code(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_code

```rust
pub fn init_code(self, size: u32) -> Builder<'a>
```

#### Builder::has_code

```rust
pub fn has_code(&self) -> bool
```

#### Builder::get_message

```rust
pub fn get_message(self) -> Result<Builder<'a>>
```

#### Builder::set_message

```rust
pub fn set_message(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_message

```rust
pub fn init_message(self, size: u32) -> Builder<'a>
```

#### Builder::has_message

```rust
pub fn has_message(&self) -> bool
```

#### Builder::get_details

```rust
pub fn get_details(self) -> Result<Builder<'a>>
```

#### Builder::set_details

```rust
pub fn set_details(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_details

```rust
pub fn init_details(self, size: u32) -> Builder<'a>
```

#### Builder::has_details

```rust
pub fn has_details(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
