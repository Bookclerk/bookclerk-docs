# bookclerk_plugin_abi_wire::plugin_capnp::follow_entry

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

#### Reader::get_patron_id

```rust
pub fn get_patron_id(self) -> Result<Reader<'a>>
```

#### Reader::has_patron_id

```rust
pub fn has_patron_id(&self) -> bool
```

#### Reader::get_follow

```rust
pub fn get_follow(self) -> Result<Reader<'a>>
```

#### Reader::has_follow

```rust
pub fn has_follow(&self) -> bool
```

#### Reader::get_name

```rust
pub fn get_name(self) -> Result<Reader<'a>>
```

#### Reader::has_name

```rust
pub fn has_name(&self) -> bool
```

#### Reader::get_created_at_unix_ms

```rust
pub fn get_created_at_unix_ms(self) -> u64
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

#### Builder::get_patron_id

```rust
pub fn get_patron_id(self) -> Result<Builder<'a>>
```

#### Builder::set_patron_id

```rust
pub fn set_patron_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_patron_id

```rust
pub fn init_patron_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_patron_id

```rust
pub fn has_patron_id(&self) -> bool
```

#### Builder::get_follow

```rust
pub fn get_follow(self) -> Result<Builder<'a>>
```

#### Builder::set_follow

```rust
pub fn set_follow(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_follow

```rust
pub fn init_follow(self) -> Builder<'a>
```

#### Builder::has_follow

```rust
pub fn has_follow(&self) -> bool
```

#### Builder::get_name

```rust
pub fn get_name(self) -> Result<Builder<'a>>
```

#### Builder::set_name

```rust
pub fn set_name(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_name

```rust
pub fn init_name(self, size: u32) -> Builder<'a>
```

#### Builder::has_name

```rust
pub fn has_name(&self) -> bool
```

#### Builder::get_created_at_unix_ms

```rust
pub fn get_created_at_unix_ms(self) -> u64
```

#### Builder::set_created_at_unix_ms

```rust
pub fn set_created_at_unix_ms(&mut self, value: u64)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_follow

```rust
pub fn get_follow(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
