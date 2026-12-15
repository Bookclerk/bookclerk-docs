# bookclerk_plugin_abi_wire::plugin_capnp::fetched_stream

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

#### Reader::get_role

```rust
pub fn get_role(self) -> Result<FetchedFileRole, NotInSchema>
```

#### Reader::get_content_type

```rust
pub fn get_content_type(self) -> Result<Reader<'a>>
```

#### Reader::has_content_type

```rust
pub fn has_content_type(&self) -> bool
```

#### Reader::get_title

```rust
pub fn get_title(self) -> Result<Reader<'a>>
```

#### Reader::has_title

```rust
pub fn has_title(&self) -> bool
```

#### Reader::get_duration_ms

```rust
pub fn get_duration_ms(self) -> u64
```

#### Reader::get_size

```rust
pub fn get_size(self) -> u64
```

#### Reader::get_start_offset

```rust
pub fn get_start_offset(self) -> u64
```

#### Reader::get_body

```rust
pub fn get_body(self) -> Result<Client>
```

#### Reader::has_body

```rust
pub fn has_body(&self) -> bool
```

#### Reader::get_validator

```rust
pub fn get_validator(self) -> Result<Reader<'a>>
```

#### Reader::has_validator

```rust
pub fn has_validator(&self) -> bool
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

#### Builder::get_role

```rust
pub fn get_role(self) -> Result<FetchedFileRole, NotInSchema>
```

#### Builder::set_role

```rust
pub fn set_role(&mut self, value: FetchedFileRole)
```

#### Builder::get_content_type

```rust
pub fn get_content_type(self) -> Result<Builder<'a>>
```

#### Builder::set_content_type

```rust
pub fn set_content_type(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_content_type

```rust
pub fn init_content_type(self, size: u32) -> Builder<'a>
```

#### Builder::has_content_type

```rust
pub fn has_content_type(&self) -> bool
```

#### Builder::get_title

```rust
pub fn get_title(self) -> Result<Builder<'a>>
```

#### Builder::set_title

```rust
pub fn set_title(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_title

```rust
pub fn init_title(self, size: u32) -> Builder<'a>
```

#### Builder::has_title

```rust
pub fn has_title(&self) -> bool
```

#### Builder::get_duration_ms

```rust
pub fn get_duration_ms(self) -> u64
```

#### Builder::set_duration_ms

```rust
pub fn set_duration_ms(&mut self, value: u64)
```

#### Builder::get_size

```rust
pub fn get_size(self) -> u64
```

#### Builder::set_size

```rust
pub fn set_size(&mut self, value: u64)
```

#### Builder::get_start_offset

```rust
pub fn get_start_offset(self) -> u64
```

#### Builder::set_start_offset

```rust
pub fn set_start_offset(&mut self, value: u64)
```

#### Builder::get_body

```rust
pub fn get_body(self) -> Result<Client>
```

#### Builder::set_body

```rust
pub fn set_body(&mut self, value: Client)
```

#### Builder::has_body

```rust
pub fn has_body(&self) -> bool
```

#### Builder::get_validator

```rust
pub fn get_validator(self) -> Result<Builder<'a>>
```

#### Builder::set_validator

```rust
pub fn set_validator(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_validator

```rust
pub fn init_validator(self, size: u32) -> Builder<'a>
```

#### Builder::has_validator

```rust
pub fn has_validator(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_body

```rust
pub fn get_body(&self) -> Client
```

Implements: `FromTypelessPipeline`
