# bookclerk_plugin_abi_wire::plugin_capnp::notify_send_params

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

#### Reader::get_message

```rust
pub fn get_message(self) -> Result<Reader<'a>>
```

#### Reader::has_message

```rust
pub fn has_message(&self) -> bool
```

#### Reader::get_destination

```rust
pub fn get_destination(self) -> Result<Reader<'a>>
```

#### Reader::has_destination

```rust
pub fn has_destination(&self) -> bool
```

#### Reader::get_recipients

```rust
pub fn get_recipients(self) -> Result<Reader<'a>>
```

#### Reader::has_recipients

```rust
pub fn has_recipients(&self) -> bool
```

#### Reader::get_theme

```rust
pub fn get_theme(self) -> Result<Reader<'a>>
```

#### Reader::has_theme

```rust
pub fn has_theme(&self) -> bool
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

#### Builder::get_message

```rust
pub fn get_message(self) -> Result<Builder<'a>>
```

#### Builder::set_message

```rust
pub fn set_message(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_message

```rust
pub fn init_message(self) -> Builder<'a>
```

#### Builder::has_message

```rust
pub fn has_message(&self) -> bool
```

#### Builder::get_destination

```rust
pub fn get_destination(self) -> Result<Builder<'a>>
```

#### Builder::set_destination

```rust
pub fn set_destination(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_destination

```rust
pub fn init_destination(self) -> Builder<'a>
```

#### Builder::has_destination

```rust
pub fn has_destination(&self) -> bool
```

#### Builder::get_recipients

```rust
pub fn get_recipients(self) -> Result<Builder<'a>>
```

#### Builder::set_recipients

```rust
pub fn set_recipients(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_recipients

```rust
pub fn init_recipients(self, size: u32) -> Builder<'a>
```

#### Builder::has_recipients

```rust
pub fn has_recipients(&self) -> bool
```

#### Builder::get_theme

```rust
pub fn get_theme(self) -> Result<Builder<'a>>
```

#### Builder::set_theme

```rust
pub fn set_theme(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_theme

```rust
pub fn init_theme(self) -> Builder<'a>
```

#### Builder::has_theme

```rust
pub fn has_theme(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_message

```rust
pub fn get_message(&self) -> Pipeline
```

#### Pipeline::get_destination

```rust
pub fn get_destination(&self) -> Pipeline
```

#### Pipeline::get_theme

```rust
pub fn get_theme(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
