# bookclerk_plugin_abi_wire::plugin_capnp::entity_listing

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

#### Reader::get_found

```rust
pub fn get_found(self) -> bool
```

#### Reader::get_profile

```rust
pub fn get_profile(self) -> Result<Reader<'a>>
```

#### Reader::has_profile

```rust
pub fn has_profile(&self) -> bool
```

#### Reader::get_hits

```rust
pub fn get_hits(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_hits

```rust
pub fn has_hits(&self) -> bool
```

#### Reader::get_next_page

```rust
pub fn get_next_page(self) -> u32
```

#### Reader::get_total

```rust
pub fn get_total(self) -> u32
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

#### Builder::get_found

```rust
pub fn get_found(self) -> bool
```

#### Builder::set_found

```rust
pub fn set_found(&mut self, value: bool)
```

#### Builder::get_profile

```rust
pub fn get_profile(self) -> Result<Builder<'a>>
```

#### Builder::set_profile

```rust
pub fn set_profile(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_profile

```rust
pub fn init_profile(self) -> Builder<'a>
```

#### Builder::has_profile

```rust
pub fn has_profile(&self) -> bool
```

#### Builder::get_hits

```rust
pub fn get_hits(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_hits

```rust
pub fn set_hits(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_hits

```rust
pub fn init_hits(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_hits

```rust
pub fn has_hits(&self) -> bool
```

#### Builder::get_next_page

```rust
pub fn get_next_page(self) -> u32
```

#### Builder::set_next_page

```rust
pub fn set_next_page(&mut self, value: u32)
```

#### Builder::get_total

```rust
pub fn get_total(self) -> u32
```

#### Builder::set_total

```rust
pub fn set_total(&mut self, value: u32)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_profile

```rust
pub fn get_profile(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
