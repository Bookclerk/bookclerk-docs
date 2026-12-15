# bookclerk_plugin_abi_wire::plugin_capnp::list_contributor_params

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

#### Reader::get_store_contributor_id

```rust
pub fn get_store_contributor_id(self) -> Result<Reader<'a>>
```

#### Reader::has_store_contributor_id

```rust
pub fn has_store_contributor_id(&self) -> bool
```

#### Reader::get_name

```rust
pub fn get_name(self) -> Result<Reader<'a>>
```

#### Reader::has_name

```rust
pub fn has_name(&self) -> bool
```

#### Reader::get_role

```rust
pub fn get_role(self) -> Result<CreditRole, NotInSchema>
```

#### Reader::get_region

```rust
pub fn get_region(self) -> Result<Reader<'a>>
```

#### Reader::has_region

```rust
pub fn has_region(&self) -> bool
```

#### Reader::get_page

```rust
pub fn get_page(self) -> u32
```

#### Reader::get_limit

```rust
pub fn get_limit(self) -> u32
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

#### Builder::get_store_contributor_id

```rust
pub fn get_store_contributor_id(self) -> Result<Builder<'a>>
```

#### Builder::set_store_contributor_id

```rust
pub fn set_store_contributor_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_store_contributor_id

```rust
pub fn init_store_contributor_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_store_contributor_id

```rust
pub fn has_store_contributor_id(&self) -> bool
```

#### Builder::get_name

```rust
pub fn get_name(self) -> Result<Builder<'a>>
```

#### Builder::set_name

```rust
pub fn set_name(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_name

```rust
pub fn init_name(self, size: u32) -> Builder<'a>
```

#### Builder::has_name

```rust
pub fn has_name(&self) -> bool
```

#### Builder::get_role

```rust
pub fn get_role(self) -> Result<CreditRole, NotInSchema>
```

#### Builder::set_role

```rust
pub fn set_role(&mut self, value: CreditRole)
```

#### Builder::get_region

```rust
pub fn get_region(self) -> Result<Builder<'a>>
```

#### Builder::set_region

```rust
pub fn set_region(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_region

```rust
pub fn init_region(self, size: u32) -> Builder<'a>
```

#### Builder::has_region

```rust
pub fn has_region(&self) -> bool
```

#### Builder::get_page

```rust
pub fn get_page(self) -> u32
```

#### Builder::set_page

```rust
pub fn set_page(&mut self, value: u32)
```

#### Builder::get_limit

```rust
pub fn get_limit(self) -> u32
```

#### Builder::set_limit

```rust
pub fn set_limit(&mut self, value: u32)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
