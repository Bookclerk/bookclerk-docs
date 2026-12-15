# bookclerk_plugin_abi_wire::plugin_capnp::destination::move_params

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

#### Reader::get_from

```rust
pub fn get_from(self) -> Result<Reader<'a>>
```

#### Reader::has_from

```rust
pub fn has_from(&self) -> bool
```

#### Reader::get_to

```rust
pub fn get_to(self) -> Result<Reader<'a>>
```

#### Reader::has_to

```rust
pub fn has_to(&self) -> bool
```

#### Reader::get_options

```rust
pub fn get_options(self) -> Result<Reader<'a>>
```

#### Reader::has_options

```rust
pub fn has_options(&self) -> bool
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

#### Builder::get_from

```rust
pub fn get_from(self) -> Result<Builder<'a>>
```

#### Builder::set_from

```rust
pub fn set_from(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_from

```rust
pub fn init_from(self, size: u32) -> Builder<'a>
```

#### Builder::has_from

```rust
pub fn has_from(&self) -> bool
```

#### Builder::get_to

```rust
pub fn get_to(self) -> Result<Builder<'a>>
```

#### Builder::set_to

```rust
pub fn set_to(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_to

```rust
pub fn init_to(self, size: u32) -> Builder<'a>
```

#### Builder::has_to

```rust
pub fn has_to(&self) -> bool
```

#### Builder::get_options

```rust
pub fn get_options(self) -> Result<Builder<'a>>
```

#### Builder::set_options

```rust
pub fn set_options(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_options

```rust
pub fn init_options(self) -> Builder<'a>
```

#### Builder::has_options

```rust
pub fn has_options(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_options

```rust
pub fn get_options(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
