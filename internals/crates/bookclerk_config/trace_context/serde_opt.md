# bookclerk_config::trace_context::serde_opt

Serde for an optional [`TraceParent`](README.md#traceparent) carried as its header text.

A missing, empty or malformed value reads as `None` rather than failing
the whole record, and `None` is written as nothing (pair it with
`#[serde(default, skip_serializing_if = "Option::is_none")]`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`serialize`](#serialize) | function | Writes `value` as its header text. |
| [`deserialize`](#deserialize) | function | Reads a header text, keeping only a valid one. |

## Functions

### serialize

```rust
pub fn serialize<S: Serializer>(
    value: &Option<TraceParent>,
    serializer: S,
) -> Result<<S as >::Ok, <S as >::Error>
```

Writes `value` as its header text.

#### Errors

Whatever `serializer` returns.

### deserialize

```rust
pub fn deserialize<'de, D: Deserializer<'de>>(
    deserializer: D,
) -> Result<Option<TraceParent>, <D as >::Error>
```

Reads a header text, keeping only a valid one.

#### Errors

When the value is neither a string nor null.
