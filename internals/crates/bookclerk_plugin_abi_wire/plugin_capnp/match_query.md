# bookclerk_plugin_abi_wire::plugin_capnp::match_query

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

#### Reader::get_books

```rust
pub fn get_books(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_books

```rust
pub fn has_books(&self) -> bool
```

#### Reader::get_with_offers

```rust
pub fn get_with_offers(self) -> bool
```

#### Reader::get_radar_limit

```rust
pub fn get_radar_limit(self) -> u32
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

#### Builder::get_books

```rust
pub fn get_books(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_books

```rust
pub fn set_books(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_books

```rust
pub fn init_books(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_books

```rust
pub fn has_books(&self) -> bool
```

#### Builder::get_with_offers

```rust
pub fn get_with_offers(self) -> bool
```

#### Builder::set_with_offers

```rust
pub fn set_with_offers(&mut self, value: bool)
```

#### Builder::get_radar_limit

```rust
pub fn get_radar_limit(self) -> u32
```

#### Builder::set_radar_limit

```rust
pub fn set_radar_limit(&mut self, value: u32)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
