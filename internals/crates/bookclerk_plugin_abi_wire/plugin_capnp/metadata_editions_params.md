# bookclerk_plugin_abi_wire::plugin_capnp::metadata_editions_params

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

#### Reader::get_identifiers

```rust
pub fn get_identifiers(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_identifiers

```rust
pub fn has_identifiers(&self) -> bool
```

#### Reader::get_media_kinds

```rust
pub fn get_media_kinds(self) -> Result<Reader<'a, MediaKind>>
```

#### Reader::has_media_kinds

```rust
pub fn has_media_kinds(&self) -> bool
```

#### Reader::get_credential

```rust
pub fn get_credential(self) -> Result<Reader<'a>>
```

#### Reader::has_credential

```rust
pub fn has_credential(&self) -> bool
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

#### Builder::get_identifiers

```rust
pub fn get_identifiers(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_identifiers

```rust
pub fn set_identifiers(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_identifiers

```rust
pub fn init_identifiers(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_identifiers

```rust
pub fn has_identifiers(&self) -> bool
```

#### Builder::get_media_kinds

```rust
pub fn get_media_kinds(self) -> Result<Builder<'a, MediaKind>>
```

#### Builder::set_media_kinds

```rust
pub fn set_media_kinds(&mut self, value: impl SetterInput<Owned<MediaKind>>) -> Result<()>
```

#### Builder::init_media_kinds

```rust
pub fn init_media_kinds(self, size: u32) -> Builder<'a, MediaKind>
```

#### Builder::has_media_kinds

```rust
pub fn has_media_kinds(&self) -> bool
```

#### Builder::get_credential

```rust
pub fn get_credential(self) -> Result<Builder<'a>>
```

#### Builder::set_credential

```rust
pub fn set_credential(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_credential

```rust
pub fn init_credential(self) -> Builder<'a>
```

#### Builder::has_credential

```rust
pub fn has_credential(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_credential

```rust
pub fn get_credential(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
