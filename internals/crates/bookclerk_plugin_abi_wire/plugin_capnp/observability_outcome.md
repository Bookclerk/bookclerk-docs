# bookclerk_plugin_abi_wire::plugin_capnp::observability_outcome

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

#### Reader::has_partial

```rust
pub fn has_partial(&self) -> bool
```

#### Reader::has_retry

```rust
pub fn has_retry(&self) -> bool
```

#### Reader::has_failed

```rust
pub fn has_failed(&self) -> bool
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

#### Builder::set_ok

```rust
pub fn set_ok(&mut self, _value: ())
```

#### Builder::set_partial

```rust
pub fn set_partial(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_partial

```rust
pub fn init_partial(self) -> Builder<'a>
```

#### Builder::has_partial

```rust
pub fn has_partial(&self) -> bool
```

#### Builder::set_retry

```rust
pub fn set_retry(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_retry

```rust
pub fn init_retry(self) -> Builder<'a>
```

#### Builder::has_retry

```rust
pub fn has_retry(&self) -> bool
```

#### Builder::set_failed

```rust
pub fn set_failed(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_failed

```rust
pub fn init_failed(self, size: u32) -> Builder<'a>
```

#### Builder::has_failed

```rust
pub fn has_failed(&self) -> bool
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
pub enum Which<A0, A1, A2> {
    Ok(()),
    Partial(A0),
    Retry(A1),
    Failed(A2),
}
```

## Type aliases

### WhichReader

```rust
pub type WhichReader<'a> = Which<Result<Reader<'a>>, Result<Reader<'a>>, Result<Reader<'a>>>;
```

### WhichBuilder

```rust
pub type WhichBuilder<'a> = Which<Result<Builder<'a>>, Result<Builder<'a>>, Result<Builder<'a>>>;
```
