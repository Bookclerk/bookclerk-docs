# bookclerk_plugin_abi_wire::plugin_capnp::holding_entry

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

#### Reader::get_work_id

```rust
pub fn get_work_id(self) -> Result<Reader<'a>>
```

#### Reader::has_work_id

```rust
pub fn has_work_id(&self) -> bool
```

#### Reader::get_edition_id

```rust
pub fn get_edition_id(self) -> Result<Reader<'a>>
```

#### Reader::has_edition_id

```rust
pub fn has_edition_id(&self) -> bool
```

#### Reader::get_plugin_key

```rust
pub fn get_plugin_key(self) -> Result<Reader<'a>>
```

#### Reader::has_plugin_key

```rust
pub fn has_plugin_key(&self) -> bool
```

#### Reader::get_downloadable

```rust
pub fn get_downloadable(self) -> bool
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

#### Builder::get_edition_id

```rust
pub fn get_edition_id(self) -> Result<Builder<'a>>
```

#### Builder::set_edition_id

```rust
pub fn set_edition_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_edition_id

```rust
pub fn init_edition_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_edition_id

```rust
pub fn has_edition_id(&self) -> bool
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

#### Builder::get_downloadable

```rust
pub fn get_downloadable(self) -> bool
```

#### Builder::set_downloadable

```rust
pub fn set_downloadable(&mut self, value: bool)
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
