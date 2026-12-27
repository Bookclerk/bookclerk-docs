# bookclerk_plugin_abi_wire::plugin_capnp::media_download_params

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

#### Reader::get_urls

```rust
pub fn get_urls(self) -> Result<Reader<'a>>
```

#### Reader::has_urls

```rust
pub fn has_urls(&self) -> bool
```

#### Reader::get_max_bytes

```rust
pub fn get_max_bytes(self) -> u32
```

#### Reader::get_conditions

```rust
pub fn get_conditions(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_conditions

```rust
pub fn has_conditions(&self) -> bool
```

#### Reader::get_media

```rust
pub fn get_media(self) -> Result<RemoteMedia, NotInSchema>
```

#### Reader::get_range_start

```rust
pub fn get_range_start(self) -> u64
```

#### Reader::get_range_length

```rust
pub fn get_range_length(self) -> u32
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

#### Builder::get_urls

```rust
pub fn get_urls(self) -> Result<Builder<'a>>
```

#### Builder::set_urls

```rust
pub fn set_urls(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_urls

```rust
pub fn init_urls(self, size: u32) -> Builder<'a>
```

#### Builder::has_urls

```rust
pub fn has_urls(&self) -> bool
```

#### Builder::get_max_bytes

```rust
pub fn get_max_bytes(self) -> u32
```

#### Builder::set_max_bytes

```rust
pub fn set_max_bytes(&mut self, value: u32)
```

#### Builder::get_conditions

```rust
pub fn get_conditions(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_conditions

```rust
pub fn set_conditions(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_conditions

```rust
pub fn init_conditions(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_conditions

```rust
pub fn has_conditions(&self) -> bool
```

#### Builder::get_media

```rust
pub fn get_media(self) -> Result<RemoteMedia, NotInSchema>
```

#### Builder::set_media

```rust
pub fn set_media(&mut self, value: RemoteMedia)
```

#### Builder::get_range_start

```rust
pub fn get_range_start(self) -> u64
```

#### Builder::set_range_start

```rust
pub fn set_range_start(&mut self, value: u64)
```

#### Builder::get_range_length

```rust
pub fn get_range_length(self) -> u32
```

#### Builder::set_range_length

```rust
pub fn set_range_length(&mut self, value: u32)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
