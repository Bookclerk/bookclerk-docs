# bookclerk_plugin_abi_wire::plugin_capnp::activity_change

| Item | Kind | Summary |
| --- | --- | --- |
| [`Owned`](#owned) | struct |  |
| [`Reader`](#reader) | struct |  |
| [`Builder`](#builder) | struct |  |
| [`Pipeline`](#pipeline) | struct |  |
| [`Which`](#which) | enum |  |
| [`WhichReader`](#whichreader) | type alias |  |
| [`WhichBuilder`](#whichbuilder) | type alias |  |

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

#### Reader::has_add_wish

```rust
pub fn has_add_wish(&self) -> bool
```

#### Reader::has_remove_wish

```rust
pub fn has_remove_wish(&self) -> bool
```

#### Reader::has_add_follow

```rust
pub fn has_add_follow(&self) -> bool
```

#### Reader::has_remove_follow

```rust
pub fn has_remove_follow(&self) -> bool
```

#### Reader::has_set_position

```rust
pub fn has_set_position(&self) -> bool
```

#### Reader::has_set_finished

```rust
pub fn has_set_finished(&self) -> bool
```

#### Reader::has_set_reading_status

```rust
pub fn has_set_reading_status(&self) -> bool
```

#### Reader::has_set_rating

```rust
pub fn has_set_rating(&self) -> bool
```

#### Reader::has_remove_rating

```rust
pub fn has_remove_rating(&self) -> bool
```

#### Reader::has_set_review

```rust
pub fn has_set_review(&self) -> bool
```

#### Reader::has_remove_review

```rust
pub fn has_remove_review(&self) -> bool
```

#### Reader::which

```rust
pub fn which(self) -> Result<WhichReader<'a>, NotInSchema>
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

#### Builder::set_add_wish

```rust
pub fn set_add_wish(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_add_wish

```rust
pub fn init_add_wish(self) -> Builder<'a>
```

#### Builder::has_add_wish

```rust
pub fn has_add_wish(&self) -> bool
```

#### Builder::set_remove_wish

```rust
pub fn set_remove_wish(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_remove_wish

```rust
pub fn init_remove_wish(self) -> Builder<'a>
```

#### Builder::has_remove_wish

```rust
pub fn has_remove_wish(&self) -> bool
```

#### Builder::set_add_follow

```rust
pub fn set_add_follow(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_add_follow

```rust
pub fn init_add_follow(self) -> Builder<'a>
```

#### Builder::has_add_follow

```rust
pub fn has_add_follow(&self) -> bool
```

#### Builder::set_remove_follow

```rust
pub fn set_remove_follow(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_remove_follow

```rust
pub fn init_remove_follow(self) -> Builder<'a>
```

#### Builder::has_remove_follow

```rust
pub fn has_remove_follow(&self) -> bool
```

#### Builder::set_set_position

```rust
pub fn set_set_position(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_set_position

```rust
pub fn init_set_position(self) -> Builder<'a>
```

#### Builder::has_set_position

```rust
pub fn has_set_position(&self) -> bool
```

#### Builder::set_set_finished

```rust
pub fn set_set_finished(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_set_finished

```rust
pub fn init_set_finished(self) -> Builder<'a>
```

#### Builder::has_set_finished

```rust
pub fn has_set_finished(&self) -> bool
```

#### Builder::set_set_reading_status

```rust
pub fn set_set_reading_status(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_set_reading_status

```rust
pub fn init_set_reading_status(self) -> Builder<'a>
```

#### Builder::has_set_reading_status

```rust
pub fn has_set_reading_status(&self) -> bool
```

#### Builder::set_set_rating

```rust
pub fn set_set_rating(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_set_rating

```rust
pub fn init_set_rating(self) -> Builder<'a>
```

#### Builder::has_set_rating

```rust
pub fn has_set_rating(&self) -> bool
```

#### Builder::set_remove_rating

```rust
pub fn set_remove_rating(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_remove_rating

```rust
pub fn init_remove_rating(self) -> Builder<'a>
```

#### Builder::has_remove_rating

```rust
pub fn has_remove_rating(&self) -> bool
```

#### Builder::set_set_review

```rust
pub fn set_set_review(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_set_review

```rust
pub fn init_set_review(self) -> Builder<'a>
```

#### Builder::has_set_review

```rust
pub fn has_set_review(&self) -> bool
```

#### Builder::set_remove_review

```rust
pub fn set_remove_review(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_remove_review

```rust
pub fn init_remove_review(self) -> Builder<'a>
```

#### Builder::has_remove_review

```rust
pub fn has_remove_review(&self) -> bool
```

#### Builder::which

```rust
pub fn which(self) -> Result<WhichBuilder<'a>, NotInSchema>
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`

## Enums

### Which

```rust
pub enum Which<A0, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10> {
    AddWish(A0),
    RemoveWish(A1),
    AddFollow(A2),
    RemoveFollow(A3),
    SetPosition(A4),
    SetFinished(A5),
    SetReadingStatus(A6),
    SetRating(A7),
    RemoveRating(A8),
    SetReview(A9),
    RemoveReview(A10),
}
```

## Type aliases

### WhichReader

```rust
pub type WhichReader<'a> = Which<Result<Reader<'a>>, Result<Reader<'a>>, Result<Reader<'a>>, Result<Reader<'a>>, Result<Reader<'a>>, Result<Reader<'a>>, Result<Reader<'a>>, Result<Reader<'a>>, Result<Reader<'a>>, Result<Reader<'a>>, Result<Reader<'a>>>;
```

### WhichBuilder

```rust
pub type WhichBuilder<'a> = Which<Result<Builder<'a>>, Result<Builder<'a>>, Result<Builder<'a>>, Result<Builder<'a>>, Result<Builder<'a>>, Result<Builder<'a>>, Result<Builder<'a>>, Result<Builder<'a>>, Result<Builder<'a>>, Result<Builder<'a>>, Result<Builder<'a>>>;
```
