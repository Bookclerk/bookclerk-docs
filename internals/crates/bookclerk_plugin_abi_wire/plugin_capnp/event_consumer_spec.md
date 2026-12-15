# bookclerk_plugin_abi_wire::plugin_capnp::event_consumer_spec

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

#### Reader::get_event_type

```rust
pub fn get_event_type(self) -> Result<Reader<'a>>
```

#### Reader::has_event_type

```rust
pub fn has_event_type(&self) -> bool
```

#### Reader::get_schema_versions

```rust
pub fn get_schema_versions(self) -> Result<Reader<'a, u32>>
```

#### Reader::has_schema_versions

```rust
pub fn has_schema_versions(&self) -> bool
```

#### Reader::get_supports_suspend

```rust
pub fn get_supports_suspend(self) -> bool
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

#### Builder::get_event_type

```rust
pub fn get_event_type(self) -> Result<Builder<'a>>
```

#### Builder::set_event_type

```rust
pub fn set_event_type(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_event_type

```rust
pub fn init_event_type(self, size: u32) -> Builder<'a>
```

#### Builder::has_event_type

```rust
pub fn has_event_type(&self) -> bool
```

#### Builder::get_schema_versions

```rust
pub fn get_schema_versions(self) -> Result<Builder<'a, u32>>
```

#### Builder::set_schema_versions

```rust
pub fn set_schema_versions(&mut self, value: impl SetterInput<Owned<u32>>) -> Result<()>
```

#### Builder::init_schema_versions

```rust
pub fn init_schema_versions(self, size: u32) -> Builder<'a, u32>
```

#### Builder::has_schema_versions

```rust
pub fn has_schema_versions(&self) -> bool
```

#### Builder::get_supports_suspend

```rust
pub fn get_supports_suspend(self) -> bool
```

#### Builder::set_supports_suspend

```rust
pub fn set_supports_suspend(&mut self, value: bool)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
