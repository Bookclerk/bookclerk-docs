# bookclerk_plugin_abi_wire::plugin_capnp::notify_recipient_result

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

#### Reader::get_recipient

```rust
pub fn get_recipient(self) -> Result<Reader<'a>>
```

#### Reader::has_recipient

```rust
pub fn has_recipient(&self) -> bool
```

#### Reader::get_label

```rust
pub fn get_label(self) -> Result<Reader<'a>>
```

#### Reader::has_label

```rust
pub fn has_label(&self) -> bool
```

#### Reader::get_state

```rust
pub fn get_state(self) -> Result<NotifySendState, NotInSchema>
```

#### Reader::get_code

```rust
pub fn get_code(self) -> Result<Reader<'a>>
```

#### Reader::has_code

```rust
pub fn has_code(&self) -> bool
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

#### Builder::get_recipient

```rust
pub fn get_recipient(self) -> Result<Builder<'a>>
```

#### Builder::set_recipient

```rust
pub fn set_recipient(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_recipient

```rust
pub fn init_recipient(self, size: u32) -> Builder<'a>
```

#### Builder::has_recipient

```rust
pub fn has_recipient(&self) -> bool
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

#### Builder::get_state

```rust
pub fn get_state(self) -> Result<NotifySendState, NotInSchema>
```

#### Builder::set_state

```rust
pub fn set_state(&mut self, value: NotifySendState)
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

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
