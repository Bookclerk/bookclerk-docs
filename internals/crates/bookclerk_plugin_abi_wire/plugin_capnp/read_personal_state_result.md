# bookclerk_plugin_abi_wire::plugin_capnp::read_personal_state_result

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

#### Reader::get_entries

```rust
pub fn get_entries(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_entries

```rust
pub fn has_entries(&self) -> bool
```

#### Reader::get_next_cursor

```rust
pub fn get_next_cursor(self) -> Result<Reader<'a>>
```

#### Reader::has_next_cursor

```rust
pub fn has_next_cursor(&self) -> bool
```

#### Reader::get_sync_token

```rust
pub fn get_sync_token(self) -> Result<Reader<'a>>
```

#### Reader::has_sync_token

```rust
pub fn has_sync_token(&self) -> bool
```

#### Reader::get_refreshed_credentials

```rust
pub fn get_refreshed_credentials(self) -> Result<Reader<'a>>
```

#### Reader::has_refreshed_credentials

```rust
pub fn has_refreshed_credentials(&self) -> bool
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

#### Builder::get_entries

```rust
pub fn get_entries(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_entries

```rust
pub fn set_entries(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_entries

```rust
pub fn init_entries(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_entries

```rust
pub fn has_entries(&self) -> bool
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

#### Builder::get_sync_token

```rust
pub fn get_sync_token(self) -> Result<Builder<'a>>
```

#### Builder::set_sync_token

```rust
pub fn set_sync_token(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_sync_token

```rust
pub fn init_sync_token(self, size: u32) -> Builder<'a>
```

#### Builder::has_sync_token

```rust
pub fn has_sync_token(&self) -> bool
```

#### Builder::get_refreshed_credentials

```rust
pub fn get_refreshed_credentials(self) -> Result<Builder<'a>>
```

#### Builder::set_refreshed_credentials

```rust
pub fn set_refreshed_credentials(&mut self, value: Reader<'_>)
```

#### Builder::init_refreshed_credentials

```rust
pub fn init_refreshed_credentials(self, size: u32) -> Builder<'a>
```

#### Builder::has_refreshed_credentials

```rust
pub fn has_refreshed_credentials(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
