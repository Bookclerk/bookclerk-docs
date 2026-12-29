# bookclerk_plugin_abi_wire::plugin_capnp::sign_in_form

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

#### Reader::get_action

```rust
pub fn get_action(self) -> Result<Reader<'a>>
```

#### Reader::has_action

```rust
pub fn has_action(&self) -> bool
```

#### Reader::get_note

```rust
pub fn get_note(self) -> Result<Reader<'a>>
```

#### Reader::has_note

```rust
pub fn has_note(&self) -> bool
```

#### Reader::get_error

```rust
pub fn get_error(self) -> Result<Reader<'a>>
```

#### Reader::has_error

```rust
pub fn has_error(&self) -> bool
```

#### Reader::get_fields

```rust
pub fn get_fields(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_fields

```rust
pub fn has_fields(&self) -> bool
```

#### Reader::get_submit_label

```rust
pub fn get_submit_label(self) -> Result<Reader<'a>>
```

#### Reader::has_submit_label

```rust
pub fn has_submit_label(&self) -> bool
```

#### Reader::get_other_label

```rust
pub fn get_other_label(self) -> Result<Reader<'a>>
```

#### Reader::has_other_label

```rust
pub fn has_other_label(&self) -> bool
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

#### Builder::get_action

```rust
pub fn get_action(self) -> Result<Builder<'a>>
```

#### Builder::set_action

```rust
pub fn set_action(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_action

```rust
pub fn init_action(self, size: u32) -> Builder<'a>
```

#### Builder::has_action

```rust
pub fn has_action(&self) -> bool
```

#### Builder::get_note

```rust
pub fn get_note(self) -> Result<Builder<'a>>
```

#### Builder::set_note

```rust
pub fn set_note(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_note

```rust
pub fn init_note(self, size: u32) -> Builder<'a>
```

#### Builder::has_note

```rust
pub fn has_note(&self) -> bool
```

#### Builder::get_error

```rust
pub fn get_error(self) -> Result<Builder<'a>>
```

#### Builder::set_error

```rust
pub fn set_error(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_error

```rust
pub fn init_error(self, size: u32) -> Builder<'a>
```

#### Builder::has_error

```rust
pub fn has_error(&self) -> bool
```

#### Builder::get_fields

```rust
pub fn get_fields(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_fields

```rust
pub fn set_fields(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_fields

```rust
pub fn init_fields(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_fields

```rust
pub fn has_fields(&self) -> bool
```

#### Builder::get_submit_label

```rust
pub fn get_submit_label(self) -> Result<Builder<'a>>
```

#### Builder::set_submit_label

```rust
pub fn set_submit_label(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_submit_label

```rust
pub fn init_submit_label(self, size: u32) -> Builder<'a>
```

#### Builder::has_submit_label

```rust
pub fn has_submit_label(&self) -> bool
```

#### Builder::get_other_label

```rust
pub fn get_other_label(self) -> Result<Builder<'a>>
```

#### Builder::set_other_label

```rust
pub fn set_other_label(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_other_label

```rust
pub fn init_other_label(self, size: u32) -> Builder<'a>
```

#### Builder::has_other_label

```rust
pub fn has_other_label(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
