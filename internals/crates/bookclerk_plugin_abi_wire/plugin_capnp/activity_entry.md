# bookclerk_plugin_abi_wire::plugin_capnp::activity_entry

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

#### Reader::has_wish

```rust
pub fn has_wish(&self) -> bool
```

#### Reader::has_follow

```rust
pub fn has_follow(&self) -> bool
```

#### Reader::has_progress

```rust
pub fn has_progress(&self) -> bool
```

#### Reader::has_reading_status

```rust
pub fn has_reading_status(&self) -> bool
```

#### Reader::has_rating

```rust
pub fn has_rating(&self) -> bool
```

#### Reader::has_review

```rust
pub fn has_review(&self) -> bool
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

#### Builder::set_wish

```rust
pub fn set_wish(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_wish

```rust
pub fn init_wish(self) -> Builder<'a>
```

#### Builder::has_wish

```rust
pub fn has_wish(&self) -> bool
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

#### Builder::set_progress

```rust
pub fn set_progress(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_progress

```rust
pub fn init_progress(self) -> Builder<'a>
```

#### Builder::has_progress

```rust
pub fn has_progress(&self) -> bool
```

#### Builder::set_reading_status

```rust
pub fn set_reading_status(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_reading_status

```rust
pub fn init_reading_status(self) -> Builder<'a>
```

#### Builder::has_reading_status

```rust
pub fn has_reading_status(&self) -> bool
```

#### Builder::set_rating

```rust
pub fn set_rating(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_rating

```rust
pub fn init_rating(self) -> Builder<'a>
```

#### Builder::has_rating

```rust
pub fn has_rating(&self) -> bool
```

#### Builder::set_review

```rust
pub fn set_review(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_review

```rust
pub fn init_review(self) -> Builder<'a>
```

#### Builder::has_review

```rust
pub fn has_review(&self) -> bool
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
pub enum Which<A0, A1, A2, A3, A4, A5> {
    Wish(A0),
    Follow(A1),
    Progress(A2),
    ReadingStatus(A3),
    Rating(A4),
    Review(A5),
}
```

## Type aliases

### WhichReader

```rust
pub type WhichReader<'a> = Which<Result<Reader<'a>>, Result<Reader<'a>>, Result<Reader<'a>>, Result<Reader<'a>>, Result<Reader<'a>>, Result<Reader<'a>>>;
```

### WhichBuilder

```rust
pub type WhichBuilder<'a> = Which<Result<Builder<'a>>, Result<Builder<'a>>, Result<Builder<'a>>, Result<Builder<'a>>, Result<Builder<'a>>, Result<Builder<'a>>>;
```
