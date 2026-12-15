# bookclerk_plugin_abi_wire::plugin_capnp::plugin_worker::open_params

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

#### Reader::get_invocation

```rust
pub fn get_invocation(self) -> Result<Reader<'a>>
```

#### Reader::has_invocation

```rust
pub fn has_invocation(&self) -> bool
```

#### Reader::get_bindings

```rust
pub fn get_bindings(self) -> Result<Reader<'a>>
```

#### Reader::has_bindings

```rust
pub fn has_bindings(&self) -> bool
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

#### Builder::get_invocation

```rust
pub fn get_invocation(self) -> Result<Builder<'a>>
```

#### Builder::set_invocation

```rust
pub fn set_invocation(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_invocation

```rust
pub fn init_invocation(self) -> Builder<'a>
```

#### Builder::has_invocation

```rust
pub fn has_invocation(&self) -> bool
```

#### Builder::get_bindings

```rust
pub fn get_bindings(self) -> Result<Builder<'a>>
```

#### Builder::set_bindings

```rust
pub fn set_bindings(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_bindings

```rust
pub fn init_bindings(self) -> Builder<'a>
```

#### Builder::has_bindings

```rust
pub fn has_bindings(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_invocation

```rust
pub fn get_invocation(&self) -> Pipeline
```

#### Pipeline::get_bindings

```rust
pub fn get_bindings(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
