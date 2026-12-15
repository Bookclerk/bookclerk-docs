# bookclerk_plugin_abi_wire::plugin_capnp::event_suspended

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

#### Reader::get_checkpoint_json

```rust
pub fn get_checkpoint_json(self) -> Result<Reader<'a>>
```

#### Reader::has_checkpoint_json

```rust
pub fn has_checkpoint_json(&self) -> bool
```

#### Reader::get_checkpoint_schema_version

```rust
pub fn get_checkpoint_schema_version(self) -> u32
```

#### Reader::get_wake_at_unix_ms

```rust
pub fn get_wake_at_unix_ms(self) -> u64
```

#### Reader::get_wake_on_event_type

```rust
pub fn get_wake_on_event_type(self) -> Result<Reader<'a>>
```

#### Reader::has_wake_on_event_type

```rust
pub fn has_wake_on_event_type(&self) -> bool
```

#### Reader::get_wake_on_filter_json

```rust
pub fn get_wake_on_filter_json(self) -> Result<Reader<'a>>
```

#### Reader::has_wake_on_filter_json

```rust
pub fn has_wake_on_filter_json(&self) -> bool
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

#### Builder::get_checkpoint_json

```rust
pub fn get_checkpoint_json(self) -> Result<Builder<'a>>
```

#### Builder::set_checkpoint_json

```rust
pub fn set_checkpoint_json(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_checkpoint_json

```rust
pub fn init_checkpoint_json(self, size: u32) -> Builder<'a>
```

#### Builder::has_checkpoint_json

```rust
pub fn has_checkpoint_json(&self) -> bool
```

#### Builder::get_checkpoint_schema_version

```rust
pub fn get_checkpoint_schema_version(self) -> u32
```

#### Builder::set_checkpoint_schema_version

```rust
pub fn set_checkpoint_schema_version(&mut self, value: u32)
```

#### Builder::get_wake_at_unix_ms

```rust
pub fn get_wake_at_unix_ms(self) -> u64
```

#### Builder::set_wake_at_unix_ms

```rust
pub fn set_wake_at_unix_ms(&mut self, value: u64)
```

#### Builder::get_wake_on_event_type

```rust
pub fn get_wake_on_event_type(self) -> Result<Builder<'a>>
```

#### Builder::set_wake_on_event_type

```rust
pub fn set_wake_on_event_type(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_wake_on_event_type

```rust
pub fn init_wake_on_event_type(self, size: u32) -> Builder<'a>
```

#### Builder::has_wake_on_event_type

```rust
pub fn has_wake_on_event_type(&self) -> bool
```

#### Builder::get_wake_on_filter_json

```rust
pub fn get_wake_on_filter_json(self) -> Result<Builder<'a>>
```

#### Builder::set_wake_on_filter_json

```rust
pub fn set_wake_on_filter_json(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_wake_on_filter_json

```rust
pub fn init_wake_on_filter_json(self, size: u32) -> Builder<'a>
```

#### Builder::has_wake_on_filter_json

```rust
pub fn has_wake_on_filter_json(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
