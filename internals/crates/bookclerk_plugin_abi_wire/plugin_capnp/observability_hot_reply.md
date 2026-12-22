# bookclerk_plugin_abi_wire::plugin_capnp::observability_hot_reply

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

#### Reader::has_rows

```rust
pub fn has_rows(&self) -> bool
```

#### Reader::has_err

```rust
pub fn has_err(&self) -> bool
```

#### Reader::has_paged_out_files

```rust
pub fn has_paged_out_files(&self) -> bool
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

#### Builder::set_rows

```rust
pub fn set_rows(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_rows

```rust
pub fn init_rows(self) -> Builder<'a>
```

#### Builder::has_rows

```rust
pub fn has_rows(&self) -> bool
```

#### Builder::set_paged_out

```rust
pub fn set_paged_out(&mut self, _value: ())
```

#### Builder::set_err

```rust
pub fn set_err(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_err

```rust
pub fn init_err(self) -> Builder<'a>
```

#### Builder::has_err

```rust
pub fn has_err(&self) -> bool
```

#### Builder::set_paged_out_files

```rust
pub fn set_paged_out_files(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_paged_out_files

```rust
pub fn init_paged_out_files(self) -> Builder<'a>
```

#### Builder::has_paged_out_files

```rust
pub fn has_paged_out_files(&self) -> bool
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
    Rows(A0),
    PagedOut(()),
    Err(A1),
    PagedOutFiles(A2),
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
