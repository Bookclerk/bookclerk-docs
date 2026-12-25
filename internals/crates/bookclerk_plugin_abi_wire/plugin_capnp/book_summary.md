# bookclerk_plugin_abi_wire::plugin_capnp::book_summary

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

#### Reader::get_work_id

```rust
pub fn get_work_id(self) -> Result<Reader<'a>>
```

#### Reader::has_work_id

```rust
pub fn has_work_id(&self) -> bool
```

#### Reader::get_kind

```rust
pub fn get_kind(self) -> Result<WorkKind, NotInSchema>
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

#### Reader::get_series

```rust
pub fn get_series(self) -> Result<Reader<'a>>
```

#### Reader::has_series

```rust
pub fn has_series(&self) -> bool
```

#### Reader::get_series_position

```rust
pub fn get_series_position(self) -> Result<Reader<'a>>
```

#### Reader::has_series_position

```rust
pub fn has_series_position(&self) -> bool
```

#### Reader::get_length_minutes

```rust
pub fn get_length_minutes(self) -> u64
```

#### Reader::get_added_at_unix_ms

```rust
pub fn get_added_at_unix_ms(self) -> u64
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

#### Builder::get_work_id

```rust
pub fn get_work_id(self) -> Result<Builder<'a>>
```

#### Builder::set_work_id

```rust
pub fn set_work_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_work_id

```rust
pub fn init_work_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_work_id

```rust
pub fn has_work_id(&self) -> bool
```

#### Builder::get_kind

```rust
pub fn get_kind(self) -> Result<WorkKind, NotInSchema>
```

#### Builder::set_kind

```rust
pub fn set_kind(&mut self, value: WorkKind)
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
pub fn set_authors(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_authors

```rust
pub fn init_authors(self, size: u32) -> Builder<'a>
```

#### Builder::has_authors

```rust
pub fn has_authors(&self) -> bool
```

#### Builder::get_series

```rust
pub fn get_series(self) -> Result<Builder<'a>>
```

#### Builder::set_series

```rust
pub fn set_series(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_series

```rust
pub fn init_series(self, size: u32) -> Builder<'a>
```

#### Builder::has_series

```rust
pub fn has_series(&self) -> bool
```

#### Builder::get_series_position

```rust
pub fn get_series_position(self) -> Result<Builder<'a>>
```

#### Builder::set_series_position

```rust
pub fn set_series_position(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_series_position

```rust
pub fn init_series_position(self, size: u32) -> Builder<'a>
```

#### Builder::has_series_position

```rust
pub fn has_series_position(&self) -> bool
```

#### Builder::get_length_minutes

```rust
pub fn get_length_minutes(self) -> u64
```

#### Builder::set_length_minutes

```rust
pub fn set_length_minutes(&mut self, value: u64)
```

#### Builder::get_added_at_unix_ms

```rust
pub fn get_added_at_unix_ms(self) -> u64
```

#### Builder::set_added_at_unix_ms

```rust
pub fn set_added_at_unix_ms(&mut self, value: u64)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
