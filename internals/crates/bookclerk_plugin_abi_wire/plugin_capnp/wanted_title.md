# bookclerk_plugin_abi_wire::plugin_capnp::wanted_title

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

#### Reader::get_store_ref

```rust
pub fn get_store_ref(self) -> Result<Reader<'a>>
```

#### Reader::has_store_ref

```rust
pub fn has_store_ref(&self) -> bool
```

#### Reader::get_title

```rust
pub fn get_title(self) -> Result<Reader<'a>>
```

#### Reader::has_title

```rust
pub fn has_title(&self) -> bool
```

#### Reader::get_authors

```rust
pub fn get_authors(self) -> Result<Reader<'a>>
```

#### Reader::has_authors

```rust
pub fn has_authors(&self) -> bool
```

#### Reader::get_identifiers

```rust
pub fn get_identifiers(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_identifiers

```rust
pub fn has_identifiers(&self) -> bool
```

#### Reader::get_other_identifiers

```rust
pub fn get_other_identifiers(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_other_identifiers

```rust
pub fn has_other_identifiers(&self) -> bool
```

#### Reader::get_cover_url

```rust
pub fn get_cover_url(self) -> Result<Reader<'a>>
```

#### Reader::has_cover_url

```rust
pub fn has_cover_url(&self) -> bool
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

#### Builder::get_store_ref

```rust
pub fn get_store_ref(self) -> Result<Builder<'a>>
```

#### Builder::set_store_ref

```rust
pub fn set_store_ref(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_store_ref

```rust
pub fn init_store_ref(self, size: u32) -> Builder<'a>
```

#### Builder::has_store_ref

```rust
pub fn has_store_ref(&self) -> bool
```

#### Builder::get_title

```rust
pub fn get_title(self) -> Result<Builder<'a>>
```

#### Builder::set_title

```rust
pub fn set_title(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_title

```rust
pub fn init_title(self, size: u32) -> Builder<'a>
```

#### Builder::has_title

```rust
pub fn has_title(&self) -> bool
```

#### Builder::get_authors

```rust
pub fn get_authors(self) -> Result<Builder<'a>>
```

#### Builder::set_authors

```rust
pub fn set_authors(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_authors

```rust
pub fn init_authors(self, size: u32) -> Builder<'a>
```

#### Builder::has_authors

```rust
pub fn has_authors(&self) -> bool
```

#### Builder::get_identifiers

```rust
pub fn get_identifiers(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_identifiers

```rust
pub fn set_identifiers(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_identifiers

```rust
pub fn init_identifiers(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_identifiers

```rust
pub fn has_identifiers(&self) -> bool
```

#### Builder::get_other_identifiers

```rust
pub fn get_other_identifiers(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_other_identifiers

```rust
pub fn set_other_identifiers(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_other_identifiers

```rust
pub fn init_other_identifiers(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_other_identifiers

```rust
pub fn has_other_identifiers(&self) -> bool
```

#### Builder::get_cover_url

```rust
pub fn get_cover_url(self) -> Result<Builder<'a>>
```

#### Builder::set_cover_url

```rust
pub fn set_cover_url(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_cover_url

```rust
pub fn init_cover_url(self, size: u32) -> Builder<'a>
```

#### Builder::has_cover_url

```rust
pub fn has_cover_url(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
