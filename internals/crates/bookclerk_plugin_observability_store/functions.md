# bookclerk_plugin_observability_store::functions

SQL functions the store adds to DataFusion's own.

[`Attribute`](#attribute) is `attribute(attributes, key)`: one value out of a
record's `attributes` JSON object, so a query can filter and group by
an attribute (a metric's `outcome`, a span's `http.route`) without a
JSON extension.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Attribute`](#attribute) | struct | `attribute(attributes, key)`: the value at `key` of the JSON object `attributes`, as text. |
| [`attribute_value`](#attribute_value) | function | The value at `key` of the JSON object `object`, as text: what `attribute(object, key)` answers for one row. |

## Structs

### Attribute

```rust
pub struct Attribute {
    /* private fields */
}
```

`attribute(attributes, key)`: the value at `key` of the JSON object
`attributes`, as text.

A string answers itself, a number or boolean its JSON spelling, and
an array or object its JSON text. A missing key, a JSON `null`, a
`NULL` argument or text that is not a JSON object answers `NULL`.

#### Attribute::NAME

```rust
pub const NAME: &'static str = "attribute"
```

The function's name in SQL.

#### Attribute::udf

```rust
pub fn udf() -> ScalarUDF
```

The function, ready to register on a session.

##### Returns

The `attribute` scalar function.

Implements: `Debug`, `Eq`, `Hash`, `PartialEq`, `ScalarUDFImpl`

## Functions

### attribute_value

```rust
pub fn attribute_value(object: &str, key: &str) -> Option<String>
```

The value at `key` of the JSON object `object`, as text: what
`attribute(object, key)` answers for one row.

The text comes from the query, so it may be anything; a caller can
write `attribute('<any text>', 'key')`.

#### Arguments

* `object` - The JSON text of the record's attributes.
* `key` - The attribute to read.

#### Returns

`None` when `object` is not a JSON object or `key` is missing or null.
