# bookclerk_plugin_abi_wire::plugin_capnp::book_match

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

#### Reader::get_known

```rust
pub fn get_known(self) -> bool
```

#### Reader::get_percent

```rust
pub fn get_percent(self) -> u32
```

#### Reader::get_held

```rust
pub fn get_held(self) -> bool
```

#### Reader::get_offers

```rust
pub fn get_offers(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_offers

```rust
pub fn has_offers(&self) -> bool
```

#### Reader::get_sample_url

```rust
pub fn get_sample_url(self) -> Result<Reader<'a>>
```

#### Reader::has_sample_url

```rust
pub fn has_sample_url(&self) -> bool
```

#### Reader::get_library_url

```rust
pub fn get_library_url(self) -> Result<Reader<'a>>
```

#### Reader::has_library_url

```rust
pub fn has_library_url(&self) -> bool
```

#### Reader::get_discover_url

```rust
pub fn get_discover_url(self) -> Result<Reader<'a>>
```

#### Reader::has_discover_url

```rust
pub fn has_discover_url(&self) -> bool
```

#### Reader::get_radar

```rust
pub fn get_radar(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_radar

```rust
pub fn has_radar(&self) -> bool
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

#### Builder::get_known

```rust
pub fn get_known(self) -> bool
```

#### Builder::set_known

```rust
pub fn set_known(&mut self, value: bool)
```

#### Builder::get_percent

```rust
pub fn get_percent(self) -> u32
```

#### Builder::set_percent

```rust
pub fn set_percent(&mut self, value: u32)
```

#### Builder::get_held

```rust
pub fn get_held(self) -> bool
```

#### Builder::set_held

```rust
pub fn set_held(&mut self, value: bool)
```

#### Builder::get_offers

```rust
pub fn get_offers(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_offers

```rust
pub fn set_offers(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_offers

```rust
pub fn init_offers(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_offers

```rust
pub fn has_offers(&self) -> bool
```

#### Builder::get_sample_url

```rust
pub fn get_sample_url(self) -> Result<Builder<'a>>
```

#### Builder::set_sample_url

```rust
pub fn set_sample_url(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_sample_url

```rust
pub fn init_sample_url(self, size: u32) -> Builder<'a>
```

#### Builder::has_sample_url

```rust
pub fn has_sample_url(&self) -> bool
```

#### Builder::get_library_url

```rust
pub fn get_library_url(self) -> Result<Builder<'a>>
```

#### Builder::set_library_url

```rust
pub fn set_library_url(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_library_url

```rust
pub fn init_library_url(self, size: u32) -> Builder<'a>
```

#### Builder::has_library_url

```rust
pub fn has_library_url(&self) -> bool
```

#### Builder::get_discover_url

```rust
pub fn get_discover_url(self) -> Result<Builder<'a>>
```

#### Builder::set_discover_url

```rust
pub fn set_discover_url(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_discover_url

```rust
pub fn init_discover_url(self, size: u32) -> Builder<'a>
```

#### Builder::has_discover_url

```rust
pub fn has_discover_url(&self) -> bool
```

#### Builder::get_radar

```rust
pub fn get_radar(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_radar

```rust
pub fn set_radar(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_radar

```rust
pub fn init_radar(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_radar

```rust
pub fn has_radar(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
