# bookclerk_plugin_abi_wire::plugin_capnp::sign_in_response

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

#### Reader::get_status

```rust
pub fn get_status(self) -> u16
```

#### Reader::get_headers

```rust
pub fn get_headers(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_headers

```rust
pub fn has_headers(&self) -> bool
```

#### Reader::get_body

```rust
pub fn get_body(self) -> Result<Reader<'a>>
```

#### Reader::has_body

```rust
pub fn has_body(&self) -> bool
```

#### Reader::get_finished

```rust
pub fn get_finished(self) -> bool
```

#### Reader::get_form

```rust
pub fn get_form(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_form

```rust
pub fn has_form(&self) -> bool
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

#### Builder::get_status

```rust
pub fn get_status(self) -> u16
```

#### Builder::set_status

```rust
pub fn set_status(&mut self, value: u16)
```

#### Builder::get_headers

```rust
pub fn get_headers(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_headers

```rust
pub fn set_headers(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_headers

```rust
pub fn init_headers(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_headers

```rust
pub fn has_headers(&self) -> bool
```

#### Builder::get_body

```rust
pub fn get_body(self) -> Result<Builder<'a>>
```

#### Builder::set_body

```rust
pub fn set_body(&mut self, value: Reader<'_>)
```

#### Builder::init_body

```rust
pub fn init_body(self, size: u32) -> Builder<'a>
```

#### Builder::has_body

```rust
pub fn has_body(&self) -> bool
```

#### Builder::get_finished

```rust
pub fn get_finished(self) -> bool
```

#### Builder::set_finished

```rust
pub fn set_finished(&mut self, value: bool)
```

#### Builder::get_form

```rust
pub fn get_form(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_form

```rust
pub fn set_form(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_form

```rust
pub fn init_form(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_form

```rust
pub fn has_form(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
