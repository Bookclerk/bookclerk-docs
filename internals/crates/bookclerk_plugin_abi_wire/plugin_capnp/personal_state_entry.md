# bookclerk_plugin_abi_wire::plugin_capnp::personal_state_entry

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

#### Reader::get_product_id

```rust
pub fn get_product_id(self) -> Result<Reader<'a>>
```

#### Reader::has_product_id

```rust
pub fn has_product_id(&self) -> bool
```

#### Reader::get_position_ms

```rust
pub fn get_position_ms(self) -> u64
```

#### Reader::get_position_changed_at_unix_ms

```rust
pub fn get_position_changed_at_unix_ms(self) -> u64
```

#### Reader::get_runtime_ms

```rust
pub fn get_runtime_ms(self) -> u64
```

#### Reader::get_finished

```rust
pub fn get_finished(self) -> Result<FinishedState, NotInSchema>
```

#### Reader::get_finished_changed_at_unix_ms

```rust
pub fn get_finished_changed_at_unix_ms(self) -> u64
```

#### Reader::get_rating_overall

```rust
pub fn get_rating_overall(self) -> u32
```

#### Reader::get_rating_performance

```rust
pub fn get_rating_performance(self) -> u32
```

#### Reader::get_rating_story

```rust
pub fn get_rating_story(self) -> u32
```

#### Reader::get_ratings_changed_at_unix_ms

```rust
pub fn get_ratings_changed_at_unix_ms(self) -> u64
```

#### Reader::get_review_title

```rust
pub fn get_review_title(self) -> Result<Reader<'a>>
```

#### Reader::has_review_title

```rust
pub fn has_review_title(&self) -> bool
```

#### Reader::get_review_text

```rust
pub fn get_review_text(self) -> Result<Reader<'a>>
```

#### Reader::has_review_text

```rust
pub fn has_review_text(&self) -> bool
```

#### Reader::get_review_changed_at_unix_ms

```rust
pub fn get_review_changed_at_unix_ms(self) -> u64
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

#### Builder::get_product_id

```rust
pub fn get_product_id(self) -> Result<Builder<'a>>
```

#### Builder::set_product_id

```rust
pub fn set_product_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_product_id

```rust
pub fn init_product_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_product_id

```rust
pub fn has_product_id(&self) -> bool
```

#### Builder::get_position_ms

```rust
pub fn get_position_ms(self) -> u64
```

#### Builder::set_position_ms

```rust
pub fn set_position_ms(&mut self, value: u64)
```

#### Builder::get_position_changed_at_unix_ms

```rust
pub fn get_position_changed_at_unix_ms(self) -> u64
```

#### Builder::set_position_changed_at_unix_ms

```rust
pub fn set_position_changed_at_unix_ms(&mut self, value: u64)
```

#### Builder::get_runtime_ms

```rust
pub fn get_runtime_ms(self) -> u64
```

#### Builder::set_runtime_ms

```rust
pub fn set_runtime_ms(&mut self, value: u64)
```

#### Builder::get_finished

```rust
pub fn get_finished(self) -> Result<FinishedState, NotInSchema>
```

#### Builder::set_finished

```rust
pub fn set_finished(&mut self, value: FinishedState)
```

#### Builder::get_finished_changed_at_unix_ms

```rust
pub fn get_finished_changed_at_unix_ms(self) -> u64
```

#### Builder::set_finished_changed_at_unix_ms

```rust
pub fn set_finished_changed_at_unix_ms(&mut self, value: u64)
```

#### Builder::get_rating_overall

```rust
pub fn get_rating_overall(self) -> u32
```

#### Builder::set_rating_overall

```rust
pub fn set_rating_overall(&mut self, value: u32)
```

#### Builder::get_rating_performance

```rust
pub fn get_rating_performance(self) -> u32
```

#### Builder::set_rating_performance

```rust
pub fn set_rating_performance(&mut self, value: u32)
```

#### Builder::get_rating_story

```rust
pub fn get_rating_story(self) -> u32
```

#### Builder::set_rating_story

```rust
pub fn set_rating_story(&mut self, value: u32)
```

#### Builder::get_ratings_changed_at_unix_ms

```rust
pub fn get_ratings_changed_at_unix_ms(self) -> u64
```

#### Builder::set_ratings_changed_at_unix_ms

```rust
pub fn set_ratings_changed_at_unix_ms(&mut self, value: u64)
```

#### Builder::get_review_title

```rust
pub fn get_review_title(self) -> Result<Builder<'a>>
```

#### Builder::set_review_title

```rust
pub fn set_review_title(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_review_title

```rust
pub fn init_review_title(self, size: u32) -> Builder<'a>
```

#### Builder::has_review_title

```rust
pub fn has_review_title(&self) -> bool
```

#### Builder::get_review_text

```rust
pub fn get_review_text(self) -> Result<Builder<'a>>
```

#### Builder::set_review_text

```rust
pub fn set_review_text(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_review_text

```rust
pub fn init_review_text(self, size: u32) -> Builder<'a>
```

#### Builder::has_review_text

```rust
pub fn has_review_text(&self) -> bool
```

#### Builder::get_review_changed_at_unix_ms

```rust
pub fn get_review_changed_at_unix_ms(self) -> u64
```

#### Builder::set_review_changed_at_unix_ms

```rust
pub fn set_review_changed_at_unix_ms(&mut self, value: u64)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
