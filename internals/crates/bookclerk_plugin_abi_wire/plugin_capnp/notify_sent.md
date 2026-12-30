# bookclerk_plugin_abi_wire::plugin_capnp::notify_sent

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

#### Reader::get_provider_id

```rust
pub fn get_provider_id(self) -> Result<Reader<'a>>
```

#### Reader::has_provider_id

```rust
pub fn has_provider_id(&self) -> bool
```

#### Reader::get_place

```rust
pub fn get_place(self) -> Result<Reader<'a>>
```

#### Reader::has_place

```rust
pub fn has_place(&self) -> bool
```

#### Reader::get_state

```rust
pub fn get_state(self) -> Result<NotifySendState, NotInSchema>
```

#### Reader::get_message_id

```rust
pub fn get_message_id(self) -> Result<Reader<'a>>
```

#### Reader::has_message_id

```rust
pub fn has_message_id(&self) -> bool
```

#### Reader::get_recipients

```rust
pub fn get_recipients(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_recipients

```rust
pub fn has_recipients(&self) -> bool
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

#### Builder::get_provider_id

```rust
pub fn get_provider_id(self) -> Result<Builder<'a>>
```

#### Builder::set_provider_id

```rust
pub fn set_provider_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_provider_id

```rust
pub fn init_provider_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_provider_id

```rust
pub fn has_provider_id(&self) -> bool
```

#### Builder::get_place

```rust
pub fn get_place(self) -> Result<Builder<'a>>
```

#### Builder::set_place

```rust
pub fn set_place(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_place

```rust
pub fn init_place(self, size: u32) -> Builder<'a>
```

#### Builder::has_place

```rust
pub fn has_place(&self) -> bool
```

#### Builder::get_state

```rust
pub fn get_state(self) -> Result<NotifySendState, NotInSchema>
```

#### Builder::set_state

```rust
pub fn set_state(&mut self, value: NotifySendState)
```

#### Builder::get_message_id

```rust
pub fn get_message_id(self) -> Result<Builder<'a>>
```

#### Builder::set_message_id

```rust
pub fn set_message_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_message_id

```rust
pub fn init_message_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_message_id

```rust
pub fn has_message_id(&self) -> bool
```

#### Builder::get_recipients

```rust
pub fn get_recipients(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_recipients

```rust
pub fn set_recipients(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_recipients

```rust
pub fn init_recipients(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_recipients

```rust
pub fn has_recipients(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
