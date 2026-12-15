# bookclerk_plugin_abi_wire::plugin_capnp::adapter_execute_request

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

#### Reader::get_operation_id

```rust
pub fn get_operation_id(self) -> Result<Reader<'a>>
```

#### Reader::has_operation_id

```rust
pub fn has_operation_id(&self) -> bool
```

#### Reader::get_request_hash

```rust
pub fn get_request_hash(self) -> Result<Reader<'a>>
```

#### Reader::has_request_hash

```rust
pub fn has_request_hash(&self) -> bool
```

#### Reader::get_statements

```rust
pub fn get_statements(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_statements

```rust
pub fn has_statements(&self) -> bool
```

#### Reader::get_deadline_unix_ms

```rust
pub fn get_deadline_unix_ms(self) -> u64
```

#### Reader::get_isolation

```rust
pub fn get_isolation(self) -> Result<IsolationReq, NotInSchema>
```

#### Reader::get_receipt

```rust
pub fn get_receipt(self) -> Result<Reader<'a>>
```

#### Reader::has_receipt

```rust
pub fn has_receipt(&self) -> bool
```

#### Reader::get_commit_notices

```rust
pub fn get_commit_notices(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_commit_notices

```rust
pub fn has_commit_notices(&self) -> bool
```

#### Reader::get_locks

```rust
pub fn get_locks(self) -> Result<Reader<'a>>
```

#### Reader::has_locks

```rust
pub fn has_locks(&self) -> bool
```

#### Reader::get_skip_locked_statements

```rust
pub fn get_skip_locked_statements(self) -> Result<Reader<'a, u32>>
```

#### Reader::has_skip_locked_statements

```rust
pub fn has_skip_locked_statements(&self) -> bool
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

#### Builder::get_operation_id

```rust
pub fn get_operation_id(self) -> Result<Builder<'a>>
```

#### Builder::set_operation_id

```rust
pub fn set_operation_id(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_operation_id

```rust
pub fn init_operation_id(self, size: u32) -> Builder<'a>
```

#### Builder::has_operation_id

```rust
pub fn has_operation_id(&self) -> bool
```

#### Builder::get_request_hash

```rust
pub fn get_request_hash(self) -> Result<Builder<'a>>
```

#### Builder::set_request_hash

```rust
pub fn set_request_hash(&mut self, value: impl SetterInput<Owned>)
```

#### Builder::init_request_hash

```rust
pub fn init_request_hash(self, size: u32) -> Builder<'a>
```

#### Builder::has_request_hash

```rust
pub fn has_request_hash(&self) -> bool
```

#### Builder::get_statements

```rust
pub fn get_statements(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_statements

```rust
pub fn set_statements(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_statements

```rust
pub fn init_statements(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_statements

```rust
pub fn has_statements(&self) -> bool
```

#### Builder::get_deadline_unix_ms

```rust
pub fn get_deadline_unix_ms(self) -> u64
```

#### Builder::set_deadline_unix_ms

```rust
pub fn set_deadline_unix_ms(&mut self, value: u64)
```

#### Builder::get_isolation

```rust
pub fn get_isolation(self) -> Result<IsolationReq, NotInSchema>
```

#### Builder::set_isolation

```rust
pub fn set_isolation(&mut self, value: IsolationReq)
```

#### Builder::get_receipt

```rust
pub fn get_receipt(self) -> Result<Builder<'a>>
```

#### Builder::set_receipt

```rust
pub fn set_receipt(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_receipt

```rust
pub fn init_receipt(self) -> Builder<'a>
```

#### Builder::has_receipt

```rust
pub fn has_receipt(&self) -> bool
```

#### Builder::get_commit_notices

```rust
pub fn get_commit_notices(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_commit_notices

```rust
pub fn set_commit_notices(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_commit_notices

```rust
pub fn init_commit_notices(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_commit_notices

```rust
pub fn has_commit_notices(&self) -> bool
```

#### Builder::get_locks

```rust
pub fn get_locks(self) -> Result<Builder<'a>>
```

#### Builder::set_locks

```rust
pub fn set_locks(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_locks

```rust
pub fn init_locks(self, size: u32) -> Builder<'a>
```

#### Builder::has_locks

```rust
pub fn has_locks(&self) -> bool
```

#### Builder::get_skip_locked_statements

```rust
pub fn get_skip_locked_statements(self) -> Result<Builder<'a, u32>>
```

#### Builder::set_skip_locked_statements

```rust
pub fn set_skip_locked_statements(
    &mut self,
    value: impl SetterInput<Owned<u32>>,
) -> Result<()>
```

#### Builder::init_skip_locked_statements

```rust
pub fn init_skip_locked_statements(self, size: u32) -> Builder<'a, u32>
```

#### Builder::has_skip_locked_statements

```rust
pub fn has_skip_locked_statements(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_receipt

```rust
pub fn get_receipt(&self) -> Pipeline
```

Implements: `FromTypelessPipeline`
