# bookclerk_plugin_abi_wire::plugin_capnp::provisioned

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

#### Reader::get_settings_json

```rust
pub fn get_settings_json(self) -> Result<Reader<'a>>
```

#### Reader::has_settings_json

```rust
pub fn has_settings_json(&self) -> bool
```

#### Reader::get_secrets

```rust
pub fn get_secrets(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_secrets

```rust
pub fn has_secrets(&self) -> bool
```

#### Reader::get_summary

```rust
pub fn get_summary(self) -> Result<Reader<'a>>
```

#### Reader::has_summary

```rust
pub fn has_summary(&self) -> bool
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

#### Builder::get_settings_json

```rust
pub fn get_settings_json(self) -> Result<Builder<'a>>
```

#### Builder::set_settings_json

```rust
pub fn set_settings_json(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_settings_json

```rust
pub fn init_settings_json(self, size: u32) -> Builder<'a>
```

#### Builder::has_settings_json

```rust
pub fn has_settings_json(&self) -> bool
```

#### Builder::get_secrets

```rust
pub fn get_secrets(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_secrets

```rust
pub fn set_secrets(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_secrets

```rust
pub fn init_secrets(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_secrets

```rust
pub fn has_secrets(&self) -> bool
```

#### Builder::get_summary

```rust
pub fn get_summary(self) -> Result<Builder<'a>>
```

#### Builder::set_summary

```rust
pub fn set_summary(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_summary

```rust
pub fn init_summary(self, size: u32) -> Builder<'a>
```

#### Builder::has_summary

```rust
pub fn has_summary(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
