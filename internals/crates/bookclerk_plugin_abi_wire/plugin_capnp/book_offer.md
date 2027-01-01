# bookclerk_plugin_abi_wire::plugin_capnp::book_offer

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

#### Reader::get_plugin_key

```rust
pub fn get_plugin_key(self) -> Result<Reader<'a>>
```

#### Reader::has_plugin_key

```rust
pub fn has_plugin_key(&self) -> bool
```

#### Reader::get_price_cents

```rust
pub fn get_price_cents(self) -> u32
```

#### Reader::get_currency

```rust
pub fn get_currency(self) -> Result<Reader<'a>>
```

#### Reader::has_currency

```rust
pub fn has_currency(&self) -> bool
```

#### Reader::get_url

```rust
pub fn get_url(self) -> Result<Reader<'a>>
```

#### Reader::has_url

```rust
pub fn has_url(&self) -> bool
```

#### Reader::get_audience

```rust
pub fn get_audience(self) -> Result<Reader<'a>>
```

#### Reader::has_audience

```rust
pub fn has_audience(&self) -> bool
```

#### Reader::get_credits

```rust
pub fn get_credits(self) -> u32
```

#### Reader::get_observed_at

```rust
pub fn get_observed_at(self) -> Result<Reader<'a>>
```

#### Reader::has_observed_at

```rust
pub fn has_observed_at(&self) -> bool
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

#### Builder::get_plugin_key

```rust
pub fn get_plugin_key(self) -> Result<Builder<'a>>
```

#### Builder::set_plugin_key

```rust
pub fn set_plugin_key(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_plugin_key

```rust
pub fn init_plugin_key(self, size: u32) -> Builder<'a>
```

#### Builder::has_plugin_key

```rust
pub fn has_plugin_key(&self) -> bool
```

#### Builder::get_price_cents

```rust
pub fn get_price_cents(self) -> u32
```

#### Builder::set_price_cents

```rust
pub fn set_price_cents(&mut self, value: u32)
```

#### Builder::get_currency

```rust
pub fn get_currency(self) -> Result<Builder<'a>>
```

#### Builder::set_currency

```rust
pub fn set_currency(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_currency

```rust
pub fn init_currency(self, size: u32) -> Builder<'a>
```

#### Builder::has_currency

```rust
pub fn has_currency(&self) -> bool
```

#### Builder::get_url

```rust
pub fn get_url(self) -> Result<Builder<'a>>
```

#### Builder::set_url

```rust
pub fn set_url(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_url

```rust
pub fn init_url(self, size: u32) -> Builder<'a>
```

#### Builder::has_url

```rust
pub fn has_url(&self) -> bool
```

#### Builder::get_audience

```rust
pub fn get_audience(self) -> Result<Builder<'a>>
```

#### Builder::set_audience

```rust
pub fn set_audience(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_audience

```rust
pub fn init_audience(self, size: u32) -> Builder<'a>
```

#### Builder::has_audience

```rust
pub fn has_audience(&self) -> bool
```

#### Builder::get_credits

```rust
pub fn get_credits(self) -> u32
```

#### Builder::set_credits

```rust
pub fn set_credits(&mut self, value: u32)
```

#### Builder::get_observed_at

```rust
pub fn get_observed_at(self) -> Result<Builder<'a>>
```

#### Builder::set_observed_at

```rust
pub fn set_observed_at(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_observed_at

```rust
pub fn init_observed_at(self, size: u32) -> Builder<'a>
```

#### Builder::has_observed_at

```rust
pub fn has_observed_at(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
