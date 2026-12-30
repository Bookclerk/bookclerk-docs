# bookclerk_plugin_abi_wire::plugin_capnp::notify_delivery_report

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

#### Reader::get_event_id

```rust
pub fn get_event_id(self) -> Result<Reader<'a>>
```

#### Reader::has_event_id

```rust
pub fn has_event_id(&self) -> bool
```

#### Reader::get_kind

```rust
pub fn get_kind(self) -> Result<NotifyReportKind, NotInSchema>
```

#### Reader::get_message

```rust
pub fn get_message(self) -> Result<Reader<'a>>
```

#### Reader::has_message

```rust
pub fn has_message(&self) -> bool
```

#### Reader::get_recipient

```rust
pub fn get_recipient(self) -> Result<Reader<'a>>
```

#### Reader::has_recipient

```rust
pub fn has_recipient(&self) -> bool
```

#### Reader::get_code

```rust
pub fn get_code(self) -> Result<Reader<'a>>
```

#### Reader::has_code

```rust
pub fn has_code(&self) -> bool
```

#### Reader::get_occurred_at_ms

```rust
pub fn get_occurred_at_ms(self) -> u64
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

#### Builder::get_event_id

```rust
pub fn get_event_id(self) -> Result<Builder<'a>>
```

#### Builder::set_event_id

```rust
pub fn set_event_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_event_id

```rust
pub fn init_event_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_event_id

```rust
pub fn has_event_id(&self) -> bool
```

#### Builder::get_kind

```rust
pub fn get_kind(self) -> Result<NotifyReportKind, NotInSchema>
```

#### Builder::set_kind

```rust
pub fn set_kind(&mut self, value: NotifyReportKind)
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

#### Builder::get_occurred_at_ms

```rust
pub fn get_occurred_at_ms(self) -> u64
```

#### Builder::set_occurred_at_ms

```rust
pub fn set_occurred_at_ms(&mut self, value: u64)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
