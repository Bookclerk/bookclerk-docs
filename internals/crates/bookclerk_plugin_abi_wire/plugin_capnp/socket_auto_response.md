# bookclerk_plugin_abi_wire::plugin_capnp::socket_auto_response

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

#### Reader::get_request

```rust
pub fn get_request(self) -> Result<Reader<'a>>
```

#### Reader::has_request

```rust
pub fn has_request(&self) -> bool
```

#### Reader::get_response

```rust
pub fn get_response(self) -> Result<Reader<'a>>
```

#### Reader::has_response

```rust
pub fn has_response(&self) -> bool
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

#### Builder::get_request

```rust
pub fn get_request(self) -> Result<Builder<'a>>
```

#### Builder::set_request

```rust
pub fn set_request(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_request

```rust
pub fn init_request(self) -> Builder<'a>
```

#### Builder::has_request

```rust
pub fn has_request(&self) -> bool
```

#### Builder::get_response

```rust
pub fn get_response(self) -> Result<Builder<'a>>
```

#### Builder::set_response

```rust
pub fn set_response(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_response

```rust
pub fn init_response(self) -> Builder<'a>
```

#### Builder::has_response

```rust
pub fn has_response(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_request

```rust
pub fn get_request(&self) -> Pipeline
```

#### Pipeline::get_response

```rust
pub fn get_response(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
