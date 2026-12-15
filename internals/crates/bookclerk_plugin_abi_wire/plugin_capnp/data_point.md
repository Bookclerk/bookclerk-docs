# bookclerk_plugin_abi_wire::plugin_capnp::data_point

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

#### Reader::get_blobs

```rust
pub fn get_blobs(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_blobs

```rust
pub fn has_blobs(&self) -> bool
```

#### Reader::get_doubles

```rust
pub fn get_doubles(self) -> Result<Reader<'a, f64>>
```

#### Reader::has_doubles

```rust
pub fn has_doubles(&self) -> bool
```

#### Reader::get_indexes

```rust
pub fn get_indexes(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_indexes

```rust
pub fn has_indexes(&self) -> bool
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

#### Builder::get_blobs

```rust
pub fn get_blobs(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_blobs

```rust
pub fn set_blobs(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_blobs

```rust
pub fn init_blobs(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_blobs

```rust
pub fn has_blobs(&self) -> bool
```

#### Builder::get_doubles

```rust
pub fn get_doubles(self) -> Result<Builder<'a, f64>>
```

#### Builder::set_doubles

```rust
pub fn set_doubles(&mut self, value: impl SetterInput<Owned<f64>>) -> Result<()>
```

#### Builder::init_doubles

```rust
pub fn init_doubles(self, size: u32) -> Builder<'a, f64>
```

#### Builder::has_doubles

```rust
pub fn has_doubles(&self) -> bool
```

#### Builder::get_indexes

```rust
pub fn get_indexes(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_indexes

```rust
pub fn set_indexes(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_indexes

```rust
pub fn init_indexes(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_indexes

```rust
pub fn has_indexes(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
