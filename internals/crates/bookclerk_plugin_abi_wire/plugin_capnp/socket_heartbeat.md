# bookclerk_plugin_abi_wire::plugin_capnp::socket_heartbeat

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

#### Reader::get_frame

```rust
pub fn get_frame(self) -> Result<Reader<'a>>
```

#### Reader::has_frame

```rust
pub fn has_frame(&self) -> bool
```

#### Reader::get_interval_ms

```rust
pub fn get_interval_ms(self) -> u32
```

#### Reader::get_acks

```rust
pub fn get_acks(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_acks

```rust
pub fn has_acks(&self) -> bool
```

#### Reader::get_requests

```rust
pub fn get_requests(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_requests

```rust
pub fn has_requests(&self) -> bool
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

#### Builder::get_frame

```rust
pub fn get_frame(self) -> Result<Builder<'a>>
```

#### Builder::set_frame

```rust
pub fn set_frame(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_frame

```rust
pub fn init_frame(self) -> Builder<'a>
```

#### Builder::has_frame

```rust
pub fn has_frame(&self) -> bool
```

#### Builder::get_interval_ms

```rust
pub fn get_interval_ms(self) -> u32
```

#### Builder::set_interval_ms

```rust
pub fn set_interval_ms(&mut self, value: u32)
```

#### Builder::get_acks

```rust
pub fn get_acks(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_acks

```rust
pub fn set_acks(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_acks

```rust
pub fn init_acks(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_acks

```rust
pub fn has_acks(&self) -> bool
```

#### Builder::get_requests

```rust
pub fn get_requests(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_requests

```rust
pub fn set_requests(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_requests

```rust
pub fn init_requests(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_requests

```rust
pub fn has_requests(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_frame

```rust
pub fn get_frame(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
