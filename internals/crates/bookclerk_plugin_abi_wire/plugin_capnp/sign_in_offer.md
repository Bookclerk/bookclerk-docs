# bookclerk_plugin_abi_wire::plugin_capnp::sign_in_offer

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

#### Reader::get_path

```rust
pub fn get_path(self) -> Result<Reader<'a>>
```

#### Reader::has_path

```rust
pub fn has_path(&self) -> bool
```

#### Reader::get_origin

```rust
pub fn get_origin(self) -> Result<Reader<'a>>
```

#### Reader::has_origin

```rust
pub fn has_origin(&self) -> bool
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

#### Builder::get_path

```rust
pub fn get_path(self) -> Result<Builder<'a>>
```

#### Builder::set_path

```rust
pub fn set_path(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_path

```rust
pub fn init_path(self, size: u32) -> Builder<'a>
```

#### Builder::has_path

```rust
pub fn has_path(&self) -> bool
```

#### Builder::get_origin

```rust
pub fn get_origin(self) -> Result<Builder<'a>>
```

#### Builder::set_origin

```rust
pub fn set_origin(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_origin

```rust
pub fn init_origin(self, size: u32) -> Builder<'a>
```

#### Builder::has_origin

```rust
pub fn has_origin(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
