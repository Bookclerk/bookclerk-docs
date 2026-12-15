# bookclerk_plugin_abi_wire::plugin_capnp::kv_get_ok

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

#### Reader::get_found

```rust
pub fn get_found(self) -> bool
```

#### Reader::get_value

```rust
pub fn get_value(self) -> Result<Reader<'a>>
```

#### Reader::has_value

```rust
pub fn has_value(&self) -> bool
```

#### Reader::get_metadata

```rust
pub fn get_metadata(self) -> Result<Reader<'a>>
```

#### Reader::has_metadata

```rust
pub fn has_metadata(&self) -> bool
```

#### Reader::get_expiration_unix_ms

```rust
pub fn get_expiration_unix_ms(self) -> u64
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

#### Builder::get_found

```rust
pub fn get_found(self) -> bool
```

#### Builder::set_found

```rust
pub fn set_found(&mut self, value: bool)
```

#### Builder::get_value

```rust
pub fn get_value(self) -> Result<Builder<'a>>
```

#### Builder::set_value

```rust
pub fn set_value(&mut self, value: Reader<'_>)
```

#### Builder::init_value

```rust
pub fn init_value(self, size: u32) -> Builder<'a>
```

#### Builder::has_value

```rust
pub fn has_value(&self) -> bool
```

#### Builder::get_metadata

```rust
pub fn get_metadata(self) -> Result<Builder<'a>>
```

#### Builder::set_metadata

```rust
pub fn set_metadata(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_metadata

```rust
pub fn init_metadata(self, size: u32) -> Builder<'a>
```

#### Builder::has_metadata

```rust
pub fn has_metadata(&self) -> bool
```

#### Builder::get_expiration_unix_ms

```rust
pub fn get_expiration_unix_ms(self) -> u64
```

#### Builder::set_expiration_unix_ms

```rust
pub fn set_expiration_unix_ms(&mut self, value: u64)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
