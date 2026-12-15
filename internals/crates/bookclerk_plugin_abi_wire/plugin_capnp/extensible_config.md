# bookclerk_plugin_abi_wire::plugin_capnp::extensible_config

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

#### Reader::get_schema_version

```rust
pub fn get_schema_version(self) -> u32
```

#### Reader::get_media_type

```rust
pub fn get_media_type(self) -> Result<Reader<'a>>
```

#### Reader::has_media_type

```rust
pub fn has_media_type(&self) -> bool
```

#### Reader::get_payload

```rust
pub fn get_payload(self) -> Result<Reader<'a>>
```

#### Reader::has_payload

```rust
pub fn has_payload(&self) -> bool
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

#### Builder::get_schema_version

```rust
pub fn get_schema_version(self) -> u32
```

#### Builder::set_schema_version

```rust
pub fn set_schema_version(&mut self, value: u32)
```

#### Builder::get_media_type

```rust
pub fn get_media_type(self) -> Result<Builder<'a>>
```

#### Builder::set_media_type

```rust
pub fn set_media_type(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_media_type

```rust
pub fn init_media_type(self, size: u32) -> Builder<'a>
```

#### Builder::has_media_type

```rust
pub fn has_media_type(&self) -> bool
```

#### Builder::get_payload

```rust
pub fn get_payload(self) -> Result<Builder<'a>>
```

#### Builder::set_payload

```rust
pub fn set_payload(&mut self, value: Reader<'_>)
```

#### Builder::init_payload

```rust
pub fn init_payload(self, size: u32) -> Builder<'a>
```

#### Builder::has_payload

```rust
pub fn has_payload(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
