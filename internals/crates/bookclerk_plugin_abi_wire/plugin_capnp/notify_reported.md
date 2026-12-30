# bookclerk_plugin_abi_wire::plugin_capnp::notify_reported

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

#### Reader::get_recorded

```rust
pub fn get_recorded(self) -> u32
```

#### Reader::get_ignored

```rust
pub fn get_ignored(self) -> u32
```

#### Reader::get_unmatched

```rust
pub fn get_unmatched(self) -> Result<Reader<'a>>
```

#### Reader::has_unmatched

```rust
pub fn has_unmatched(&self) -> bool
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

#### Builder::get_recorded

```rust
pub fn get_recorded(self) -> u32
```

#### Builder::set_recorded

```rust
pub fn set_recorded(&mut self, value: u32)
```

#### Builder::get_ignored

```rust
pub fn get_ignored(self) -> u32
```

#### Builder::set_ignored

```rust
pub fn set_ignored(&mut self, value: u32)
```

#### Builder::get_unmatched

```rust
pub fn get_unmatched(self) -> Result<Builder<'a>>
```

#### Builder::set_unmatched

```rust
pub fn set_unmatched(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_unmatched

```rust
pub fn init_unmatched(self, size: u32) -> Builder<'a>
```

#### Builder::has_unmatched

```rust
pub fn has_unmatched(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
