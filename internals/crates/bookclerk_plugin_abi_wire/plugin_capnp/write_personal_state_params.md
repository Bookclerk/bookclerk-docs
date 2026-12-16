# bookclerk_plugin_abi_wire::plugin_capnp::write_personal_state_params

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

#### Reader::get_changes

```rust
pub fn get_changes(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_changes

```rust
pub fn has_changes(&self) -> bool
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

#### Builder::get_changes

```rust
pub fn get_changes(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_changes

```rust
pub fn set_changes(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_changes

```rust
pub fn init_changes(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_changes

```rust
pub fn has_changes(&self) -> bool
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
