# bookclerk_plugin_abi_wire::plugin_capnp::account_permission_grant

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

#### Reader::get_permission

```rust
pub fn get_permission(self) -> Result<Reader<'a>>
```

#### Reader::has_permission

```rust
pub fn has_permission(&self) -> bool
```

#### Reader::get_service

```rust
pub fn get_service(self) -> Result<Reader<'a>>
```

#### Reader::has_service

```rust
pub fn has_service(&self) -> bool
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

#### Builder::get_permission

```rust
pub fn get_permission(self) -> Result<Builder<'a>>
```

#### Builder::set_permission

```rust
pub fn set_permission(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_permission

```rust
pub fn init_permission(self, size: u32) -> Builder<'a>
```

#### Builder::has_permission

```rust
pub fn has_permission(&self) -> bool
```

#### Builder::get_service

```rust
pub fn get_service(self) -> Result<Builder<'a>>
```

#### Builder::set_service

```rust
pub fn set_service(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_service

```rust
pub fn init_service(self, size: u32) -> Builder<'a>
```

#### Builder::has_service

```rust
pub fn has_service(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
