# bookclerk_plugin_abi_wire::plugin_capnp::metadata_person_params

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

#### Reader::get_roles

```rust
pub fn get_roles(self) -> Result<Reader<'a, CreditRole>>
```

#### Reader::has_roles

```rust
pub fn has_roles(&self) -> bool
```

#### Reader::get_ids

```rust
pub fn get_ids(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_ids

```rust
pub fn has_ids(&self) -> bool
```

#### Reader::get_work_identifiers

```rust
pub fn get_work_identifiers(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_work_identifiers

```rust
pub fn has_work_identifiers(&self) -> bool
```

#### Reader::get_languages

```rust
pub fn get_languages(self) -> Result<Reader<'a>>
```

#### Reader::has_languages

```rust
pub fn has_languages(&self) -> bool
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

#### Builder::get_roles

```rust
pub fn get_roles(self) -> Result<Builder<'a, CreditRole>>
```

#### Builder::set_roles

```rust
pub fn set_roles(&mut self, value: impl SetterInput<Owned<CreditRole>>) -> Result<()>
```

#### Builder::init_roles

```rust
pub fn init_roles(self, size: u32) -> Builder<'a, CreditRole>
```

#### Builder::has_roles

```rust
pub fn has_roles(&self) -> bool
```

#### Builder::get_ids

```rust
pub fn get_ids(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_ids

```rust
pub fn set_ids(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_ids

```rust
pub fn init_ids(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_ids

```rust
pub fn has_ids(&self) -> bool
```

#### Builder::get_work_identifiers

```rust
pub fn get_work_identifiers(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_work_identifiers

```rust
pub fn set_work_identifiers(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_work_identifiers

```rust
pub fn init_work_identifiers(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_work_identifiers

```rust
pub fn has_work_identifiers(&self) -> bool
```

#### Builder::get_languages

```rust
pub fn get_languages(self) -> Result<Builder<'a>>
```

#### Builder::set_languages

```rust
pub fn set_languages(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_languages

```rust
pub fn init_languages(self, size: u32) -> Builder<'a>
```

#### Builder::has_languages

```rust
pub fn has_languages(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
