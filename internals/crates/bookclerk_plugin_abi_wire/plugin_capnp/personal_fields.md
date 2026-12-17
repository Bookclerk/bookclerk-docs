# bookclerk_plugin_abi_wire::plugin_capnp::personal_fields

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

#### Reader::get_position

```rust
pub fn get_position(self) -> bool
```

#### Reader::get_finished

```rust
pub fn get_finished(self) -> bool
```

#### Reader::get_ratings

```rust
pub fn get_ratings(self) -> bool
```

#### Reader::get_review

```rust
pub fn get_review(self) -> bool
```

#### Reader::get_reading_status

```rust
pub fn get_reading_status(self) -> bool
```

#### Reader::get_reading_dates

```rust
pub fn get_reading_dates(self) -> bool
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

#### Builder::get_position

```rust
pub fn get_position(self) -> bool
```

#### Builder::set_position

```rust
pub fn set_position(&mut self, value: bool)
```

#### Builder::get_finished

```rust
pub fn get_finished(self) -> bool
```

#### Builder::set_finished

```rust
pub fn set_finished(&mut self, value: bool)
```

#### Builder::get_ratings

```rust
pub fn get_ratings(self) -> bool
```

#### Builder::set_ratings

```rust
pub fn set_ratings(&mut self, value: bool)
```

#### Builder::get_review

```rust
pub fn get_review(self) -> bool
```

#### Builder::set_review

```rust
pub fn set_review(&mut self, value: bool)
```

#### Builder::get_reading_status

```rust
pub fn get_reading_status(self) -> bool
```

#### Builder::set_reading_status

```rust
pub fn set_reading_status(&mut self, value: bool)
```

#### Builder::get_reading_dates

```rust
pub fn get_reading_dates(self) -> bool
```

#### Builder::set_reading_dates

```rust
pub fn set_reading_dates(&mut self, value: bool)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
