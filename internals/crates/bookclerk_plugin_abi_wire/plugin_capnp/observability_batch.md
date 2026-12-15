# bookclerk_plugin_abi_wire::plugin_capnp::observability_batch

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

#### Reader::get_signal

```rust
pub fn get_signal(self) -> Result<ObservabilitySignal, NotInSchema>
```

#### Reader::get_encoding

```rust
pub fn get_encoding(self) -> Result<ObservabilityEncoding, NotInSchema>
```

#### Reader::get_body

```rust
pub fn get_body(self) -> Result<Reader<'a>>
```

#### Reader::has_body

```rust
pub fn has_body(&self) -> bool
```

#### Reader::get_record_count

```rust
pub fn get_record_count(self) -> u32
```

#### Reader::get_attempt

```rust
pub fn get_attempt(self) -> u32
```

#### Reader::get_dropped_records

```rust
pub fn get_dropped_records(self) -> u64
```

#### Reader::get_temporality

```rust
pub fn get_temporality(self) -> Result<MetricsTemporality, NotInSchema>
```

#### Reader::get_first_time_unix_nano

```rust
pub fn get_first_time_unix_nano(self) -> u64
```

#### Reader::get_last_time_unix_nano

```rust
pub fn get_last_time_unix_nano(self) -> u64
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

#### Builder::get_signal

```rust
pub fn get_signal(self) -> Result<ObservabilitySignal, NotInSchema>
```

#### Builder::set_signal

```rust
pub fn set_signal(&mut self, value: ObservabilitySignal)
```

#### Builder::get_encoding

```rust
pub fn get_encoding(self) -> Result<ObservabilityEncoding, NotInSchema>
```

#### Builder::set_encoding

```rust
pub fn set_encoding(&mut self, value: ObservabilityEncoding)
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

#### Builder::get_record_count

```rust
pub fn get_record_count(self) -> u32
```

#### Builder::set_record_count

```rust
pub fn set_record_count(&mut self, value: u32)
```

#### Builder::get_attempt

```rust
pub fn get_attempt(self) -> u32
```

#### Builder::set_attempt

```rust
pub fn set_attempt(&mut self, value: u32)
```

#### Builder::get_dropped_records

```rust
pub fn get_dropped_records(self) -> u64
```

#### Builder::set_dropped_records

```rust
pub fn set_dropped_records(&mut self, value: u64)
```

#### Builder::get_temporality

```rust
pub fn get_temporality(self) -> Result<MetricsTemporality, NotInSchema>
```

#### Builder::set_temporality

```rust
pub fn set_temporality(&mut self, value: MetricsTemporality)
```

#### Builder::get_first_time_unix_nano

```rust
pub fn get_first_time_unix_nano(self) -> u64
```

#### Builder::set_first_time_unix_nano

```rust
pub fn set_first_time_unix_nano(&mut self, value: u64)
```

#### Builder::get_last_time_unix_nano

```rust
pub fn get_last_time_unix_nano(self) -> u64
```

#### Builder::set_last_time_unix_nano

```rust
pub fn set_last_time_unix_nano(&mut self, value: u64)
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

Implements: `FromTypelessPipeline`
