# bookclerk_plugin_abi_wire::plugin_capnp::write_personal_state_result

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

#### Reader::get_outcomes

```rust
pub fn get_outcomes(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_outcomes

```rust
pub fn has_outcomes(&self) -> bool
```

#### Reader::get_refreshed_credentials

```rust
pub fn get_refreshed_credentials(self) -> Result<Reader<'a>>
```

#### Reader::has_refreshed_credentials

```rust
pub fn has_refreshed_credentials(&self) -> bool
```

#### Reader::get_stop_code

```rust
pub fn get_stop_code(self) -> Result<Reader<'a>>
```

#### Reader::has_stop_code

```rust
pub fn has_stop_code(&self) -> bool
```

#### Reader::get_stop_message

```rust
pub fn get_stop_message(self) -> Result<Reader<'a>>
```

#### Reader::has_stop_message

```rust
pub fn has_stop_message(&self) -> bool
```

#### Reader::get_stop_retry_after_ms

```rust
pub fn get_stop_retry_after_ms(self) -> u64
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

#### Builder::get_outcomes

```rust
pub fn get_outcomes(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_outcomes

```rust
pub fn set_outcomes(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_outcomes

```rust
pub fn init_outcomes(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_outcomes

```rust
pub fn has_outcomes(&self) -> bool
```

#### Builder::get_refreshed_credentials

```rust
pub fn get_refreshed_credentials(self) -> Result<Builder<'a>>
```

#### Builder::set_refreshed_credentials

```rust
pub fn set_refreshed_credentials(&mut self, value: Reader<'_>)
```

#### Builder::init_refreshed_credentials

```rust
pub fn init_refreshed_credentials(self, size: u32) -> Builder<'a>
```

#### Builder::has_refreshed_credentials

```rust
pub fn has_refreshed_credentials(&self) -> bool
```

#### Builder::get_stop_code

```rust
pub fn get_stop_code(self) -> Result<Builder<'a>>
```

#### Builder::set_stop_code

```rust
pub fn set_stop_code(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_stop_code

```rust
pub fn init_stop_code(self, size: u32) -> Builder<'a>
```

#### Builder::has_stop_code

```rust
pub fn has_stop_code(&self) -> bool
```

#### Builder::get_stop_message

```rust
pub fn get_stop_message(self) -> Result<Builder<'a>>
```

#### Builder::set_stop_message

```rust
pub fn set_stop_message(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_stop_message

```rust
pub fn init_stop_message(self, size: u32) -> Builder<'a>
```

#### Builder::has_stop_message

```rust
pub fn has_stop_message(&self) -> bool
```

#### Builder::get_stop_retry_after_ms

```rust
pub fn get_stop_retry_after_ms(self) -> u64
```

#### Builder::set_stop_retry_after_ms

```rust
pub fn set_stop_retry_after_ms(&mut self, value: u64)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
