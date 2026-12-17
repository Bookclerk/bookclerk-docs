# bookclerk_plugin_abi_wire::plugin_capnp::read_personal_state_params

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

#### Reader::get_account_id

```rust
pub fn get_account_id(self) -> Result<Reader<'a>>
```

#### Reader::has_account_id

```rust
pub fn has_account_id(&self) -> bool
```

#### Reader::get_credential

```rust
pub fn get_credential(self) -> Result<Reader<'a>>
```

#### Reader::has_credential

```rust
pub fn has_credential(&self) -> bool
```

#### Reader::get_product_ids

```rust
pub fn get_product_ids(self) -> Result<Reader<'a>>
```

#### Reader::has_product_ids

```rust
pub fn has_product_ids(&self) -> bool
```

#### Reader::get_sync_token

```rust
pub fn get_sync_token(self) -> Result<Reader<'a>>
```

#### Reader::has_sync_token

```rust
pub fn has_sync_token(&self) -> bool
```

#### Reader::get_cursor

```rust
pub fn get_cursor(self) -> Result<Reader<'a>>
```

#### Reader::has_cursor

```rust
pub fn has_cursor(&self) -> bool
```

#### Reader::get_fields

```rust
pub fn get_fields(self) -> Result<Reader<'a>>
```

#### Reader::has_fields

```rust
pub fn has_fields(&self) -> bool
```

#### Reader::get_titles

```rust
pub fn get_titles(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_titles

```rust
pub fn has_titles(&self) -> bool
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

#### Builder::get_account_id

```rust
pub fn get_account_id(self) -> Result<Builder<'a>>
```

#### Builder::set_account_id

```rust
pub fn set_account_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_account_id

```rust
pub fn init_account_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_account_id

```rust
pub fn has_account_id(&self) -> bool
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

#### Builder::get_product_ids

```rust
pub fn get_product_ids(self) -> Result<Builder<'a>>
```

#### Builder::set_product_ids

```rust
pub fn set_product_ids(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_product_ids

```rust
pub fn init_product_ids(self, size: u32) -> Builder<'a>
```

#### Builder::has_product_ids

```rust
pub fn has_product_ids(&self) -> bool
```

#### Builder::get_sync_token

```rust
pub fn get_sync_token(self) -> Result<Builder<'a>>
```

#### Builder::set_sync_token

```rust
pub fn set_sync_token(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_sync_token

```rust
pub fn init_sync_token(self, size: u32) -> Builder<'a>
```

#### Builder::has_sync_token

```rust
pub fn has_sync_token(&self) -> bool
```

#### Builder::get_cursor

```rust
pub fn get_cursor(self) -> Result<Builder<'a>>
```

#### Builder::set_cursor

```rust
pub fn set_cursor(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_cursor

```rust
pub fn init_cursor(self, size: u32) -> Builder<'a>
```

#### Builder::has_cursor

```rust
pub fn has_cursor(&self) -> bool
```

#### Builder::get_fields

```rust
pub fn get_fields(self) -> Result<Builder<'a>>
```

#### Builder::set_fields

```rust
pub fn set_fields(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_fields

```rust
pub fn init_fields(self) -> Builder<'a>
```

#### Builder::has_fields

```rust
pub fn has_fields(&self) -> bool
```

#### Builder::get_titles

```rust
pub fn get_titles(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_titles

```rust
pub fn set_titles(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_titles

```rust
pub fn init_titles(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_titles

```rust
pub fn has_titles(&self) -> bool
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

#### Pipeline::get_fields

```rust
pub fn get_fields(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
