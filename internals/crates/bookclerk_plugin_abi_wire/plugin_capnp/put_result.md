# bookclerk_plugin_abi_wire::plugin_capnp::put_result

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

#### Reader::get_key

```rust
pub fn get_key(self) -> Result<Reader<'a>>
```

#### Reader::has_key

```rust
pub fn has_key(&self) -> bool
```

#### Reader::get_bytes_written

```rust
pub fn get_bytes_written(self) -> u64
```

#### Reader::get_etag

```rust
pub fn get_etag(self) -> Result<Reader<'a>>
```

#### Reader::has_etag

```rust
pub fn has_etag(&self) -> bool
```

#### Reader::get_sha256

```rust
pub fn get_sha256(self) -> Result<Reader<'a>>
```

#### Reader::has_sha256

```rust
pub fn has_sha256(&self) -> bool
```

#### Reader::get_modified_at_ms

```rust
pub fn get_modified_at_ms(self) -> u64
```

#### Reader::get_version_id

```rust
pub fn get_version_id(self) -> Result<Reader<'a>>
```

#### Reader::has_version_id

```rust
pub fn has_version_id(&self) -> bool
```

#### Reader::get_signature

```rust
pub fn get_signature(self) -> Result<Reader<'a>>
```

#### Reader::has_signature

```rust
pub fn has_signature(&self) -> bool
```

#### Reader::get_condition_checked_first

```rust
pub fn get_condition_checked_first(self) -> bool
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

#### Builder::get_key

```rust
pub fn get_key(self) -> Result<Builder<'a>>
```

#### Builder::set_key

```rust
pub fn set_key(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_key

```rust
pub fn init_key(self, size: u32) -> Builder<'a>
```

#### Builder::has_key

```rust
pub fn has_key(&self) -> bool
```

#### Builder::get_bytes_written

```rust
pub fn get_bytes_written(self) -> u64
```

#### Builder::set_bytes_written

```rust
pub fn set_bytes_written(&mut self, value: u64)
```

#### Builder::get_etag

```rust
pub fn get_etag(self) -> Result<Builder<'a>>
```

#### Builder::set_etag

```rust
pub fn set_etag(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_etag

```rust
pub fn init_etag(self, size: u32) -> Builder<'a>
```

#### Builder::has_etag

```rust
pub fn has_etag(&self) -> bool
```

#### Builder::get_sha256

```rust
pub fn get_sha256(self) -> Result<Builder<'a>>
```

#### Builder::set_sha256

```rust
pub fn set_sha256(&mut self, value: Reader<'_>)
```

#### Builder::init_sha256

```rust
pub fn init_sha256(self, size: u32) -> Builder<'a>
```

#### Builder::has_sha256

```rust
pub fn has_sha256(&self) -> bool
```

#### Builder::get_modified_at_ms

```rust
pub fn get_modified_at_ms(self) -> u64
```

#### Builder::set_modified_at_ms

```rust
pub fn set_modified_at_ms(&mut self, value: u64)
```

#### Builder::get_version_id

```rust
pub fn get_version_id(self) -> Result<Builder<'a>>
```

#### Builder::set_version_id

```rust
pub fn set_version_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_version_id

```rust
pub fn init_version_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_version_id

```rust
pub fn has_version_id(&self) -> bool
```

#### Builder::get_signature

```rust
pub fn get_signature(self) -> Result<Builder<'a>>
```

#### Builder::set_signature

```rust
pub fn set_signature(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_signature

```rust
pub fn init_signature(self, size: u32) -> Builder<'a>
```

#### Builder::has_signature

```rust
pub fn has_signature(&self) -> bool
```

#### Builder::get_condition_checked_first

```rust
pub fn get_condition_checked_first(self) -> bool
```

#### Builder::set_condition_checked_first

```rust
pub fn set_condition_checked_first(&mut self, value: bool)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
