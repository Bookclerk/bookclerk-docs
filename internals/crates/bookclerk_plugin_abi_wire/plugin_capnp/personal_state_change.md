# bookclerk_plugin_abi_wire::plugin_capnp::personal_state_change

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

#### Reader::get_fields

```rust
pub fn get_fields(self) -> Result<Reader<'a>>
```

#### Reader::has_fields

```rust
pub fn has_fields(&self) -> bool
```

#### Reader::get_entry

```rust
pub fn get_entry(self) -> Result<Reader<'a>>
```

#### Reader::has_entry

```rust
pub fn has_entry(&self) -> bool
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

#### Builder::get_entry

```rust
pub fn get_entry(self) -> Result<Builder<'a>>
```

#### Builder::set_entry

```rust
pub fn set_entry(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_entry

```rust
pub fn init_entry(self) -> Builder<'a>
```

#### Builder::has_entry

```rust
pub fn has_entry(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_fields

```rust
pub fn get_fields(&self) -> Pipeline
```

#### Pipeline::get_entry

```rust
pub fn get_entry(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
