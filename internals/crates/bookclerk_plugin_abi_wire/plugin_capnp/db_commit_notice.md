# bookclerk_plugin_abi_wire::plugin_capnp::db_commit_notice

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

#### Reader::get_channel

```rust
pub fn get_channel(self) -> Result<Reader<'a>>
```

#### Reader::has_channel

```rust
pub fn has_channel(&self) -> bool
```

#### Reader::get_statements

```rust
pub fn get_statements(self) -> Result<Reader<'a, u32>>
```

#### Reader::has_statements

```rust
pub fn has_statements(&self) -> bool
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

#### Builder::get_channel

```rust
pub fn get_channel(self) -> Result<Builder<'a>>
```

#### Builder::set_channel

```rust
pub fn set_channel(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_channel

```rust
pub fn init_channel(self, size: u32) -> Builder<'a>
```

#### Builder::has_channel

```rust
pub fn has_channel(&self) -> bool
```

#### Builder::get_statements

```rust
pub fn get_statements(self) -> Result<Builder<'a, u32>>
```

#### Builder::set_statements

```rust
pub fn set_statements(&mut self, value: impl SetterInput<Owned<u32>>) -> Result<()>
```

#### Builder::init_statements

```rust
pub fn init_statements(self, size: u32) -> Builder<'a, u32>
```

#### Builder::has_statements

```rust
pub fn has_statements(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
