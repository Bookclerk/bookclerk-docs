# bookclerk_plugin_abi_wire::plugin_capnp::media_downloader::download_media_params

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

#### Reader::get_params

```rust
pub fn get_params(self) -> Result<Reader<'a>>
```

#### Reader::has_params

```rust
pub fn has_params(&self) -> bool
```

#### Reader::get_sink

```rust
pub fn get_sink(self) -> Result<Client>
```

#### Reader::has_sink

```rust
pub fn has_sink(&self) -> bool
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

#### Builder::get_params

```rust
pub fn get_params(self) -> Result<Builder<'a>>
```

#### Builder::set_params

```rust
pub fn set_params(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_params

```rust
pub fn init_params(self) -> Builder<'a>
```

#### Builder::has_params

```rust
pub fn has_params(&self) -> bool
```

#### Builder::get_sink

```rust
pub fn get_sink(self) -> Result<Client>
```

#### Builder::set_sink

```rust
pub fn set_sink(&mut self, value: Client)
```

#### Builder::has_sink

```rust
pub fn has_sink(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_params

```rust
pub fn get_params(&self) -> Pipeline
```

#### Pipeline::get_sink

```rust
pub fn get_sink(&self) -> Client
```

Implements: `FromTypelessPipeline`
