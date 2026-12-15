# bookclerk_plugin_abi_wire::plugin_capnp::db_notifications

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

#### Reader::get_channels

```rust
pub fn get_channels(self) -> Result<Reader<'a>>
```

#### Reader::has_channels

```rust
pub fn has_channels(&self) -> bool
```

#### Reader::get_resynced

```rust
pub fn get_resynced(self) -> bool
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

#### Builder::get_channels

```rust
pub fn get_channels(self) -> Result<Builder<'a>>
```

#### Builder::set_channels

```rust
pub fn set_channels(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_channels

```rust
pub fn init_channels(self, size: u32) -> Builder<'a>
```

#### Builder::has_channels

```rust
pub fn has_channels(&self) -> bool
```

#### Builder::get_resynced

```rust
pub fn get_resynced(self) -> bool
```

#### Builder::set_resynced

```rust
pub fn set_resynced(&mut self, value: bool)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
