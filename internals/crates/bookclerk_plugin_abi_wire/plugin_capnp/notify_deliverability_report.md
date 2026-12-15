# bookclerk_plugin_abi_wire::plugin_capnp::notify_deliverability_report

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

#### Reader::get_checks

```rust
pub fn get_checks(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_checks

```rust
pub fn has_checks(&self) -> bool
```

#### Reader::get_advice

```rust
pub fn get_advice(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_advice

```rust
pub fn has_advice(&self) -> bool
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

#### Builder::get_checks

```rust
pub fn get_checks(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_checks

```rust
pub fn set_checks(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_checks

```rust
pub fn init_checks(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_checks

```rust
pub fn has_checks(&self) -> bool
```

#### Builder::get_advice

```rust
pub fn get_advice(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_advice

```rust
pub fn set_advice(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_advice

```rust
pub fn init_advice(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_advice

```rust
pub fn has_advice(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
