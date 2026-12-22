# bookclerk_plugin_abi_wire::plugin_capnp::observability_rows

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

#### Reader::get_columns

```rust
pub fn get_columns(self) -> Result<Reader<'a>>
```

#### Reader::has_columns

```rust
pub fn has_columns(&self) -> bool
```

#### Reader::get_rows

```rust
pub fn get_rows(self) -> Result<Reader<'a>>
```

#### Reader::has_rows

```rust
pub fn has_rows(&self) -> bool
```

#### Reader::get_truncated

```rust
pub fn get_truncated(self) -> bool
```

#### Reader::get_omitted_keys

```rust
pub fn get_omitted_keys(self) -> Result<Reader<'a>>
```

#### Reader::has_omitted_keys

```rust
pub fn has_omitted_keys(&self) -> bool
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

#### Builder::get_columns

```rust
pub fn get_columns(self) -> Result<Builder<'a>>
```

#### Builder::set_columns

```rust
pub fn set_columns(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_columns

```rust
pub fn init_columns(self, size: u32) -> Builder<'a>
```

#### Builder::has_columns

```rust
pub fn has_columns(&self) -> bool
```

#### Builder::get_rows

```rust
pub fn get_rows(self) -> Result<Builder<'a>>
```

#### Builder::set_rows

```rust
pub fn set_rows(&mut self, value: Reader<'_>)
```

#### Builder::init_rows

```rust
pub fn init_rows(self, size: u32) -> Builder<'a>
```

#### Builder::has_rows

```rust
pub fn has_rows(&self) -> bool
```

#### Builder::get_truncated

```rust
pub fn get_truncated(self) -> bool
```

#### Builder::set_truncated

```rust
pub fn set_truncated(&mut self, value: bool)
```

#### Builder::get_omitted_keys

```rust
pub fn get_omitted_keys(self) -> Result<Builder<'a>>
```

#### Builder::set_omitted_keys

```rust
pub fn set_omitted_keys(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_omitted_keys

```rust
pub fn init_omitted_keys(self, size: u32) -> Builder<'a>
```

#### Builder::has_omitted_keys

```rust
pub fn has_omitted_keys(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
