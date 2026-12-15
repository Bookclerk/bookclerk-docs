# bookclerk_plugin_abi_wire::plugin_capnp::observability_hot_rows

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

#### Reader::get_tables

```rust
pub fn get_tables(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_tables

```rust
pub fn has_tables(&self) -> bool
```

#### Reader::get_skip_keys

```rust
pub fn get_skip_keys(self) -> Result<Reader<'a>>
```

#### Reader::has_skip_keys

```rust
pub fn has_skip_keys(&self) -> bool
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

#### Builder::get_tables

```rust
pub fn get_tables(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_tables

```rust
pub fn set_tables(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_tables

```rust
pub fn init_tables(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_tables

```rust
pub fn has_tables(&self) -> bool
```

#### Builder::get_skip_keys

```rust
pub fn get_skip_keys(self) -> Result<Builder<'a>>
```

#### Builder::set_skip_keys

```rust
pub fn set_skip_keys(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_skip_keys

```rust
pub fn init_skip_keys(self, size: u32) -> Builder<'a>
```

#### Builder::has_skip_keys

```rust
pub fn has_skip_keys(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
