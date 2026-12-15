# bookclerk_plugin_abi_wire::plugin_capnp::catalog_capabilities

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

#### Reader::get_detail_by_isbn

```rust
pub fn get_detail_by_isbn(self) -> bool
```

#### Reader::get_price_by_isbn

```rust
pub fn get_price_by_isbn(self) -> bool
```

#### Reader::get_price_by_asin

```rust
pub fn get_price_by_asin(self) -> bool
```

#### Reader::get_detail_by_product_id

```rust
pub fn get_detail_by_product_id(self) -> bool
```

#### Reader::get_quality_offers

```rust
pub fn get_quality_offers(self) -> bool
```

#### Reader::get_series_listing

```rust
pub fn get_series_listing(self) -> bool
```

#### Reader::get_contributor_listing

```rust
pub fn get_contributor_listing(self) -> bool
```

#### Reader::get_related_listing

```rust
pub fn get_related_listing(self) -> bool
```

#### Reader::get_feeds

```rust
pub fn get_feeds(self) -> bool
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

#### Builder::get_detail_by_isbn

```rust
pub fn get_detail_by_isbn(self) -> bool
```

#### Builder::set_detail_by_isbn

```rust
pub fn set_detail_by_isbn(&mut self, value: bool)
```

#### Builder::get_price_by_isbn

```rust
pub fn get_price_by_isbn(self) -> bool
```

#### Builder::set_price_by_isbn

```rust
pub fn set_price_by_isbn(&mut self, value: bool)
```

#### Builder::get_price_by_asin

```rust
pub fn get_price_by_asin(self) -> bool
```

#### Builder::set_price_by_asin

```rust
pub fn set_price_by_asin(&mut self, value: bool)
```

#### Builder::get_detail_by_product_id

```rust
pub fn get_detail_by_product_id(self) -> bool
```

#### Builder::set_detail_by_product_id

```rust
pub fn set_detail_by_product_id(&mut self, value: bool)
```

#### Builder::get_quality_offers

```rust
pub fn get_quality_offers(self) -> bool
```

#### Builder::set_quality_offers

```rust
pub fn set_quality_offers(&mut self, value: bool)
```

#### Builder::get_series_listing

```rust
pub fn get_series_listing(self) -> bool
```

#### Builder::set_series_listing

```rust
pub fn set_series_listing(&mut self, value: bool)
```

#### Builder::get_contributor_listing

```rust
pub fn get_contributor_listing(self) -> bool
```

#### Builder::set_contributor_listing

```rust
pub fn set_contributor_listing(&mut self, value: bool)
```

#### Builder::get_related_listing

```rust
pub fn get_related_listing(self) -> bool
```

#### Builder::set_related_listing

```rust
pub fn set_related_listing(&mut self, value: bool)
```

#### Builder::get_feeds

```rust
pub fn get_feeds(self) -> bool
```

#### Builder::set_feeds

```rust
pub fn set_feeds(&mut self, value: bool)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
