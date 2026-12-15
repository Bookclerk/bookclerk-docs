# bookclerk_plugin_abi_wire::plugin_capnp::statement_result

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

#### Reader::get_rows

```rust
pub fn get_rows(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_rows

```rust
pub fn has_rows(&self) -> bool
```

#### Reader::get_columns

```rust
pub fn get_columns(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_columns

```rust
pub fn has_columns(&self) -> bool
```

#### Reader::get_rows_affected

```rust
pub fn get_rows_affected(self) -> u64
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

#### Builder::get_rows

```rust
pub fn get_rows(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_rows

```rust
pub fn set_rows(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_rows

```rust
pub fn init_rows(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_rows

```rust
pub fn has_rows(&self) -> bool
```

#### Builder::get_columns

```rust
pub fn get_columns(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_columns

```rust
pub fn set_columns(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_columns

```rust
pub fn init_columns(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_columns

```rust
pub fn has_columns(&self) -> bool
```

#### Builder::get_rows_affected

```rust
pub fn get_rows_affected(self) -> u64
```

#### Builder::set_rows_affected

```rust
pub fn set_rows_affected(&mut self, value: u64)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
