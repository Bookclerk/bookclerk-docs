# bookclerk_plugin_abi_wire::plugin_capnp::credit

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

#### Reader::get_level

```rust
pub fn get_level(self) -> Result<CreditLevel, NotInSchema>
```

#### Reader::get_store_contributor_id

```rust
pub fn get_store_contributor_id(self) -> Result<Reader<'a>>
```

#### Reader::has_store_contributor_id

```rust
pub fn has_store_contributor_id(&self) -> bool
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

#### Builder::get_level

```rust
pub fn get_level(self) -> Result<CreditLevel, NotInSchema>
```

#### Builder::set_level

```rust
pub fn set_level(&mut self, value: CreditLevel)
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

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
