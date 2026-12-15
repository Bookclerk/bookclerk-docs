# bookclerk_plugin_abi_wire::plugin_capnp::feed_entry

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

#### Reader::get_rank

```rust
pub fn get_rank(self) -> u32
```

#### Reader::get_previous_rank

```rust
pub fn get_previous_rank(self) -> u32
```

#### Reader::get_weeks_on_list

```rust
pub fn get_weeks_on_list(self) -> u32
```

#### Reader::get_hit

```rust
pub fn get_hit(self) -> Result<Reader<'a>>
```

#### Reader::has_hit

```rust
pub fn has_hit(&self) -> bool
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

#### Builder::get_rank

```rust
pub fn get_rank(self) -> u32
```

#### Builder::set_rank

```rust
pub fn set_rank(&mut self, value: u32)
```

#### Builder::get_previous_rank

```rust
pub fn get_previous_rank(self) -> u32
```

#### Builder::set_previous_rank

```rust
pub fn set_previous_rank(&mut self, value: u32)
```

#### Builder::get_weeks_on_list

```rust
pub fn get_weeks_on_list(self) -> u32
```

#### Builder::set_weeks_on_list

```rust
pub fn set_weeks_on_list(&mut self, value: u32)
```

#### Builder::get_hit

```rust
pub fn get_hit(self) -> Result<Builder<'a>>
```

#### Builder::set_hit

```rust
pub fn set_hit(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_hit

```rust
pub fn init_hit(self) -> Builder<'a>
```

#### Builder::has_hit

```rust
pub fn has_hit(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_hit

```rust
pub fn get_hit(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
