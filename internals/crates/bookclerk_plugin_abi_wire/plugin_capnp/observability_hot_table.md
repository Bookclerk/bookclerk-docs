# bookclerk_plugin_abi_wire::plugin_capnp::observability_hot_table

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

#### Reader::get_table

```rust
pub fn get_table(self) -> Result<Reader<'a>>
```

#### Reader::has_table

```rust
pub fn has_table(&self) -> bool
```

#### Reader::get_parquet

```rust
pub fn get_parquet(self) -> Result<Reader<'a>>
```

#### Reader::has_parquet

```rust
pub fn has_parquet(&self) -> bool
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

#### Builder::get_table

```rust
pub fn get_table(self) -> Result<Builder<'a>>
```

#### Builder::set_table

```rust
pub fn set_table(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_table

```rust
pub fn init_table(self, size: u32) -> Builder<'a>
```

#### Builder::has_table

```rust
pub fn has_table(&self) -> bool
```

#### Builder::get_parquet

```rust
pub fn get_parquet(self) -> Result<Builder<'a>>
```

#### Builder::set_parquet

```rust
pub fn set_parquet(&mut self, value: Reader<'_>)
```

#### Builder::init_parquet

```rust
pub fn init_parquet(self, size: u32) -> Builder<'a>
```

#### Builder::has_parquet

```rust
pub fn has_parquet(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
