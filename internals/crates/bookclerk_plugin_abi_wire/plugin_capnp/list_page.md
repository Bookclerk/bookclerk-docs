# bookclerk_plugin_abi_wire::plugin_capnp::list_page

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

#### Reader::get_objects

```rust
pub fn get_objects(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_objects

```rust
pub fn has_objects(&self) -> bool
```

#### Reader::get_next_cursor

```rust
pub fn get_next_cursor(self) -> Result<Reader<'a>>
```

#### Reader::has_next_cursor

```rust
pub fn has_next_cursor(&self) -> bool
```

#### Reader::get_signatures_included

```rust
pub fn get_signatures_included(self) -> bool
```

#### Reader::get_modified_since_applied

```rust
pub fn get_modified_since_applied(self) -> bool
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

#### Builder::get_objects

```rust
pub fn get_objects(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_objects

```rust
pub fn set_objects(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_objects

```rust
pub fn init_objects(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_objects

```rust
pub fn has_objects(&self) -> bool
```

#### Builder::get_next_cursor

```rust
pub fn get_next_cursor(self) -> Result<Builder<'a>>
```

#### Builder::set_next_cursor

```rust
pub fn set_next_cursor(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_next_cursor

```rust
pub fn init_next_cursor(self, size: u32) -> Builder<'a>
```

#### Builder::has_next_cursor

```rust
pub fn has_next_cursor(&self) -> bool
```

#### Builder::get_signatures_included

```rust
pub fn get_signatures_included(self) -> bool
```

#### Builder::set_signatures_included

```rust
pub fn set_signatures_included(&mut self, value: bool)
```

#### Builder::get_modified_since_applied

```rust
pub fn get_modified_since_applied(self) -> bool
```

#### Builder::set_modified_since_applied

```rust
pub fn set_modified_since_applied(&mut self, value: bool)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
