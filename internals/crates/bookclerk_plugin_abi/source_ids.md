# bookclerk_plugin_abi::source_ids

Labels of the ids a plugin reports for sources without a scheme of
their own (`IdentifierScheme::SourceEdition` and `SourceWork`, whose
values are `label:value`).

The library normalizes the whole value (`bookclerk_resolve`); this is
the part a plugin manifest and the host's check of an answer need.

| Item | Kind | Summary |
| --- | --- | --- |
| [`is_source_label`](#is_source_label) | function | Whether `label` may name a source's ids: 1 to `MAX_SOURCE_LABEL_BYTES` lower-case letters, digits, dashes and underscores, and not one of `RESERVED_SOURCE_LABELS`. |
| [`has_label_form`](#has_label_form) | function | Whether `label` has the length and characters of a label, reserved or not. |
| [`source_label`](#source_label) | function | The label of a source id's value, as the source printed it. |
| [`RESERVED_SOURCE_LABELS`](#reserved_source_labels) | constant | Labels no source id may carry: each names a kind of identifier that has a scheme of its own, here or in the global catalog's index. |
| [`MAX_SOURCE_LABEL_BYTES`](#max_source_label_bytes) | constant | Longest label, in bytes. |

## Functions

### is_source_label

```rust
pub fn is_source_label(label: &str) -> bool
```

Whether `label` may name a source's ids: 1 to
[`MAX_SOURCE_LABEL_BYTES`](#max_source_label_bytes) lower-case letters, digits, dashes and
underscores, and not one of [`RESERVED_SOURCE_LABELS`](#reserved_source_labels).

### has_label_form

```rust
pub fn has_label_form(label: &str) -> bool
```

Whether `label` has the length and characters of a label, reserved or
not.

### source_label

```rust
pub fn source_label(value: &str) -> Option<&str>
```

The label of a source id's value, as the source printed it.

#### Returns

The text before the first colon, or `None` when there is no colon.

## Constants

### RESERVED_SOURCE_LABELS

```rust
pub const RESERVED_SOURCE_LABELS: &[&str] = _;
```

Labels no source id may carry: each names a kind of identifier that has
a scheme of its own, here or in the global catalog's index.

### MAX_SOURCE_LABEL_BYTES

```rust
pub const MAX_SOURCE_LABEL_BYTES: usize = 64;
```

Longest label, in bytes.
