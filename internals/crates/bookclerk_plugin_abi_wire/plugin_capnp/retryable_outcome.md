# bookclerk_plugin_abi_wire::plugin_capnp::retryable_outcome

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

#### Reader::get_retry_after_unix_ms

```rust
pub fn get_retry_after_unix_ms(self) -> u64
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

#### Builder::get_retry_after_unix_ms

```rust
pub fn get_retry_after_unix_ms(self) -> u64
```

#### Builder::set_retry_after_unix_ms

```rust
pub fn set_retry_after_unix_ms(&mut self, value: u64)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
