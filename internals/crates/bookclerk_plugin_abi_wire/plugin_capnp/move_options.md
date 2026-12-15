# bookclerk_plugin_abi_wire::plugin_capnp::move_options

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

#### Reader::get_no_overwrite

```rust
pub fn get_no_overwrite(self) -> bool
```

#### Reader::get_if_source_match

```rust
pub fn get_if_source_match(self) -> Result<Reader<'a>>
```

#### Reader::has_if_source_match

```rust
pub fn has_if_source_match(&self) -> bool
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

#### Builder::get_no_overwrite

```rust
pub fn get_no_overwrite(self) -> bool
```

#### Builder::set_no_overwrite

```rust
pub fn set_no_overwrite(&mut self, value: bool)
```

#### Builder::get_if_source_match

```rust
pub fn get_if_source_match(self) -> Result<Builder<'a>>
```

#### Builder::set_if_source_match

```rust
pub fn set_if_source_match(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_if_source_match

```rust
pub fn init_if_source_match(self, size: u32) -> Builder<'a>
```

#### Builder::has_if_source_match

```rust
pub fn has_if_source_match(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
