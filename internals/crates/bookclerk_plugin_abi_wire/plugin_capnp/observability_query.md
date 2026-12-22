# bookclerk_plugin_abi_wire::plugin_capnp::observability_query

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

#### Reader::get_sql

```rust
pub fn get_sql(self) -> Result<Reader<'a>>
```

#### Reader::has_sql

```rust
pub fn has_sql(&self) -> bool
```

#### Reader::get_start_time_unix_nano

```rust
pub fn get_start_time_unix_nano(self) -> u64
```

#### Reader::get_end_time_unix_nano

```rust
pub fn get_end_time_unix_nano(self) -> u64
```

#### Reader::get_max_rows

```rust
pub fn get_max_rows(self) -> u32
```

#### Reader::get_extra_rows

```rust
pub fn get_extra_rows(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_extra_rows

```rust
pub fn has_extra_rows(&self) -> bool
```

#### Reader::get_skip_keys

```rust
pub fn get_skip_keys(self) -> Result<Reader<'a>>
```

#### Reader::has_skip_keys

```rust
pub fn has_skip_keys(&self) -> bool
```

#### Reader::get_paged_out_keys

```rust
pub fn get_paged_out_keys(self) -> Result<Reader<'a>>
```

#### Reader::has_paged_out_keys

```rust
pub fn has_paged_out_keys(&self) -> bool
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

#### Builder::get_sql

```rust
pub fn get_sql(self) -> Result<Builder<'a>>
```

#### Builder::set_sql

```rust
pub fn set_sql(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_sql

```rust
pub fn init_sql(self, size: u32) -> Builder<'a>
```

#### Builder::has_sql

```rust
pub fn has_sql(&self) -> bool
```

#### Builder::get_start_time_unix_nano

```rust
pub fn get_start_time_unix_nano(self) -> u64
```

#### Builder::set_start_time_unix_nano

```rust
pub fn set_start_time_unix_nano(&mut self, value: u64)
```

#### Builder::get_end_time_unix_nano

```rust
pub fn get_end_time_unix_nano(self) -> u64
```

#### Builder::set_end_time_unix_nano

```rust
pub fn set_end_time_unix_nano(&mut self, value: u64)
```

#### Builder::get_max_rows

```rust
pub fn get_max_rows(self) -> u32
```

#### Builder::set_max_rows

```rust
pub fn set_max_rows(&mut self, value: u32)
```

#### Builder::get_extra_rows

```rust
pub fn get_extra_rows(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_extra_rows

```rust
pub fn set_extra_rows(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_extra_rows

```rust
pub fn init_extra_rows(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_extra_rows

```rust
pub fn has_extra_rows(&self) -> bool
```

#### Builder::get_skip_keys

```rust
pub fn get_skip_keys(self) -> Result<Builder<'a>>
```

#### Builder::set_skip_keys

```rust
pub fn set_skip_keys(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_skip_keys

```rust
pub fn init_skip_keys(self, size: u32) -> Builder<'a>
```

#### Builder::has_skip_keys

```rust
pub fn has_skip_keys(&self) -> bool
```

#### Builder::get_paged_out_keys

```rust
pub fn get_paged_out_keys(self) -> Result<Builder<'a>>
```

#### Builder::set_paged_out_keys

```rust
pub fn set_paged_out_keys(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_paged_out_keys

```rust
pub fn init_paged_out_keys(self, size: u32) -> Builder<'a>
```

#### Builder::has_paged_out_keys

```rust
pub fn has_paged_out_keys(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
