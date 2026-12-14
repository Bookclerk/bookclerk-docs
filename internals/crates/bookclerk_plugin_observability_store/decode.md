# bookclerk_plugin_observability_store::decode

Turns one OTLP protobuf export request into an Arrow record batch.

The host hands the store each batch as the export request it would send
an OTLP/HTTP receiver, already redacted. [`decode`](#decode) flattens it into the
rows of one [`Table`]: resource and scope fields become columns, the
record's own attributes one JSON object. Decoding is sans-IO, so the unit
tests drive the same code the store runs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`DecodeError`](#decodeerror) | enum | Why a batch could not be decoded. |
| [`decode`](#decode) | function | Decodes one export request of `table`'s signal into its rows. |

## Enums

### DecodeError

```rust
pub enum DecodeError {
    Protobuf(DecodeError),
    Arrow(ArrowError),
}
```

Why a batch could not be decoded.

**Variants**

- `Protobuf`: The body is not the export request its signal names.
- `Arrow`: The rows did not fit the table's schema (a bug, not bad input).

Implements: `Debug`, `Display`, `Error`, `From<ArrowError>`, `From<DecodeError>`

## Functions

### decode

```rust
pub fn decode(table: Table, body: &[u8]) -> Result<RecordBatch, DecodeError>
```

Decodes one export request of `table`'s signal into its rows.

#### Arguments

* `table` - Which table the body's signal fills.
* `body` - One OTLP protobuf export request.

#### Returns

The rows, in the table's schema; zero rows when the request holds none.

#### Errors

[`DecodeError::Protobuf`](#decodeerror) when the body is not the request the table
expects.
