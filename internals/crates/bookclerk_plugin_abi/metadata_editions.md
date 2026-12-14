# bookclerk_plugin_abi::metadata_editions

Validation of `MetadataProvider.editions` replies before the host records
a work or its editions from them.

The reply is bytes a jailed metadata guest produced, so the host checks
it here, sans-IO, against the request it answers and the bounds below.
The `metadata_editions_reply` fuzz target drives these functions
(`fuzz/oracles/metadata_editions_reply.rs`) with the same code the host
runs. Each edition's record is checked again by the resolver's own rules
when the host records it.

| Item | Kind | Summary |
| --- | --- | --- |
| [`EditionsField`](#editionsfield) | enum | The part of a group that broke a rule. |
| [`EditionsReplyError`](#editionsreplyerror) | enum | Why the host refused an `editions` reply; nothing from a refused reply is recorded. |
| [`validate_metadata_editions`](#validate_metadata_editions) | function | Checks one `editions` reply against the request it answers. |
| [`decode_metadata_editions_bytes`](#decode_metadata_editions_bytes) | function | Decodes an unpacked single-segment Cap'n Proto message whose root is a `MetadataEditions`, with a traversal budget derived from the input size. |
| [`encode_metadata_editions_bytes`](#encode_metadata_editions_bytes) | function | Encodes `reply` as an unpacked single-segment Cap'n Proto message, the inverse of `decode_metadata_editions_bytes`. |
| [`MAX_METADATA_EDITION_IDS`](#max_metadata_edition_ids) | constant | Most identifiers one `editions` call asks about. |
| [`MAX_METADATA_GROUP_EDITIONS`](#max_metadata_group_editions) | constant | Most editions one group lists. |
| [`MAX_METADATA_GROUP_IDENTIFIERS`](#max_metadata_group_identifiers) | constant | Most identifiers in one group's `workIdentifiers` or `otherIdentifiers`. |

## Enums

### EditionsField

```rust
pub enum EditionsField {
    Identifier,
    WorkIdentifiers,
    EditionCount,
    EditionMediaKind,
    EditionIdentifiers,
    EditionRating,
    OtherIdentifiers,
}
```

The part of a group that broke a rule.

**Variants**

- `Identifier`: `identifier` was not one the host asked about, or repeated an
  earlier group's.
- `WorkIdentifiers`: `workIdentifiers` held too many entries or an invalid identifier.
- `EditionCount`: `editions` held too many records.
- `EditionMediaKind`: An edition's `mediaKind` was `unspecified` or a carrier the host did
  not ask for.
- `EditionIdentifiers`: An edition carried no identifier, or an invalid one.
- `EditionRating`: An edition's `ratingOverall` was not a finite number (NaN or an
  infinity), which no rating scale holds and which never compares
  equal to itself.
- `OtherIdentifiers`: `otherIdentifiers` held too many entries or an invalid identifier.

#### EditionsField::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The field's wire name, for error messages.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### EditionsReplyError

```rust
pub enum EditionsReplyError {
    TooManyGroups { count: usize, asked: usize },
    Group { index: usize, field: EditionsField },
}
```

Why the host refused an `editions` reply; nothing from a refused reply
is recorded.

**Variants**

- `TooManyGroups`: The reply carried more groups than identifiers asked about.
  - `count`: Groups the reply carried.
  - `asked`: Identifiers the host asked about.
- `Group`: One group broke a rule.
  - `index`: Position of the group in the reply.
  - `field`: The part that broke it.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `From<EditionsReplyError>`, `PartialEq`

## Functions

### validate_metadata_editions

```rust
pub fn validate_metadata_editions(
    reply: &MetadataEditions,
    params: &MetadataEditionsParams,
) -> Result<(), EditionsReplyError>
```

Checks one `editions` reply against the request it answers.

#### Arguments

* `reply` - The decoded reply (untrusted).
* `params` - The request the host sent.

#### Errors

Returns the first rule the reply breaks: more groups than identifiers
asked about, a group naming an identifier the host did not ask about or
one an earlier group already answered, too many editions or
identifiers, an invalid identifier, an edition with no identifier or in
a carrier the host did not ask for, or an edition whose rating is not a
finite number.

### decode_metadata_editions_bytes

```rust
pub fn decode_metadata_editions_bytes(bytes: &[u8]) -> Result<MetadataEditions>
```

Decodes an unpacked single-segment Cap'n Proto message whose root is a
`MetadataEditions`, with a traversal budget derived from the input size.

The host decodes replies through the RPC layer; this byte entry point
serves the `metadata_editions_reply` fuzz target and its corpus replay.

#### Arguments

* `bytes` - The message bytes (untrusted).

#### Returns

The decoded reply.

#### Errors

Returns the Cap'n Proto error the framing or the codec reports.

### encode_metadata_editions_bytes

```rust
pub fn encode_metadata_editions_bytes(reply: &MetadataEditions) -> Result<Vec<u8>>
```

Encodes `reply` as an unpacked single-segment Cap'n Proto message, the
inverse of [`decode_metadata_editions_bytes`](#decode_metadata_editions_bytes).

#### Arguments

* `reply` - The reply to encode.

#### Returns

The message bytes.

#### Errors

Returns the Cap'n Proto error the builder reports.

## Constants

### MAX_METADATA_EDITION_IDS

```rust
pub const MAX_METADATA_EDITION_IDS: usize = _;
```

Most identifiers one `editions` call asks about.

### MAX_METADATA_GROUP_EDITIONS

```rust
pub const MAX_METADATA_GROUP_EDITIONS: usize = _;
```

Most editions one group lists.

### MAX_METADATA_GROUP_IDENTIFIERS

```rust
pub const MAX_METADATA_GROUP_IDENTIFIERS: usize = _;
```

Most identifiers in one group's `workIdentifiers` or `otherIdentifiers`.
