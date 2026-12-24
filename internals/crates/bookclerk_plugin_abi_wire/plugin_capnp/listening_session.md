# bookclerk_plugin_abi_wire::plugin_capnp::listening_session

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

#### Reader::get_session_id

```rust
pub fn get_session_id(self) -> Result<Reader<'a>>
```

#### Reader::has_session_id

```rust
pub fn has_session_id(&self) -> bool
```

#### Reader::get_external_user_id

```rust
pub fn get_external_user_id(self) -> Result<Reader<'a>>
```

#### Reader::has_external_user_id

```rust
pub fn has_external_user_id(&self) -> bool
```

#### Reader::get_asin

```rust
pub fn get_asin(self) -> Result<Reader<'a>>
```

#### Reader::has_asin

```rust
pub fn has_asin(&self) -> bool
```

#### Reader::get_isbn

```rust
pub fn get_isbn(self) -> Result<Reader<'a>>
```

#### Reader::has_isbn

```rust
pub fn has_isbn(&self) -> bool
```

#### Reader::get_started_at_unix_ms

```rust
pub fn get_started_at_unix_ms(self) -> u64
```

#### Reader::get_ended_at_unix_ms

```rust
pub fn get_ended_at_unix_ms(self) -> u64
```

#### Reader::get_listened_seconds

```rust
pub fn get_listened_seconds(self) -> f64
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

#### Builder::get_session_id

```rust
pub fn get_session_id(self) -> Result<Builder<'a>>
```

#### Builder::set_session_id

```rust
pub fn set_session_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_session_id

```rust
pub fn init_session_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_session_id

```rust
pub fn has_session_id(&self) -> bool
```

#### Builder::get_external_user_id

```rust
pub fn get_external_user_id(self) -> Result<Builder<'a>>
```

#### Builder::set_external_user_id

```rust
pub fn set_external_user_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_external_user_id

```rust
pub fn init_external_user_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_external_user_id

```rust
pub fn has_external_user_id(&self) -> bool
```

#### Builder::get_asin

```rust
pub fn get_asin(self) -> Result<Builder<'a>>
```

#### Builder::set_asin

```rust
pub fn set_asin(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_asin

```rust
pub fn init_asin(self, size: u32) -> Builder<'a>
```

#### Builder::has_asin

```rust
pub fn has_asin(&self) -> bool
```

#### Builder::get_isbn

```rust
pub fn get_isbn(self) -> Result<Builder<'a>>
```

#### Builder::set_isbn

```rust
pub fn set_isbn(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_isbn

```rust
pub fn init_isbn(self, size: u32) -> Builder<'a>
```

#### Builder::has_isbn

```rust
pub fn has_isbn(&self) -> bool
```

#### Builder::get_started_at_unix_ms

```rust
pub fn get_started_at_unix_ms(self) -> u64
```

#### Builder::set_started_at_unix_ms

```rust
pub fn set_started_at_unix_ms(&mut self, value: u64)
```

#### Builder::get_ended_at_unix_ms

```rust
pub fn get_ended_at_unix_ms(self) -> u64
```

#### Builder::set_ended_at_unix_ms

```rust
pub fn set_ended_at_unix_ms(&mut self, value: u64)
```

#### Builder::get_listened_seconds

```rust
pub fn get_listened_seconds(self) -> f64
```

#### Builder::set_listened_seconds

```rust
pub fn set_listened_seconds(&mut self, value: f64)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
