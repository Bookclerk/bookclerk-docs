# bookclerk_plugin_abi::metadata_passages

Validation of `MetadataProvider.passages` replies before the host embeds
a passage into a work's narrative vector.

The reply is bytes a jailed metadata guest produced, so the host checks
it here, sans-IO, against the request it answers and the bounds below.
The `metadata_passages_reply` fuzz target drives these functions
(`fuzz/oracles/metadata_passages_reply.rs`) with the same code the host
runs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`PassagesField`](#passagesfield) | enum | The part of a passage that broke a rule. |
| [`PassagesReplyError`](#passagesreplyerror) | enum | Why the host refused a `passages` reply; nothing from a refused reply is embedded. |
| [`primary_language`](#primary_language) | function | The primary subtag of a language tag, lower-cased (`en` of `en-GB`). |
| [`validate_metadata_passages`](#validate_metadata_passages) | function | Checks one `passages` reply against the request it answers. |
| [`decode_metadata_passages_bytes`](#decode_metadata_passages_bytes) | function | Decodes an unpacked single-segment Cap'n Proto message whose root is a `MetadataPassages`, with a traversal budget derived from the input size. |
| [`encode_metadata_passages_bytes`](#encode_metadata_passages_bytes) | function | Encodes `reply` as an unpacked single-segment Cap'n Proto message, the inverse of `decode_metadata_passages_bytes`. |
| [`MAX_PASSAGE_IDS`](#max_passage_ids) | constant | Most identifiers one `passages` call sends. |
| [`MAX_PASSAGE_LANGUAGES`](#max_passage_languages) | constant | Most language tags one `passages` call asks for. |
| [`MAX_PASSAGES`](#max_passages) | constant | Most passages one `passages` reply carries. |
| [`MAX_PASSAGE_BYTES`](#max_passage_bytes) | constant | Longest passage text, in UTF-8 bytes. |
| [`MAX_PASSAGE_FIELD_BYTES`](#max_passage_field_bytes) | constant | Longest passage source URL, title or revision, in UTF-8 bytes. |

## Enums

### PassagesField

```rust
pub enum PassagesField {
    Kind,
    Language,
    Text,
    SourceUrl,
    Revision,
    Licence,
    Title,
}
```

The part of a passage that broke a rule.

**Variants**

- `Kind`: `kind` was `unspecified`.
- `Language`: `language` was not a language tag, or not one the host asked for.
- `Text`: `text` was empty, too long, or held control characters other than
  line breaks and tabs.
- `SourceUrl`: `sourceUrl` was not an `https://` address of at most
  [`MAX_PASSAGE_FIELD_BYTES`](#max_passage_field_bytes) bytes.
- `Revision`: `revision` was empty, too long, or held control characters.
- `Licence`: `licence` was not an SPDX-style identifier.
- `Title`: `title` was too long or held control characters.

#### PassagesField::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The field's wire name, for error messages.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### PassagesReplyError

```rust
pub enum PassagesReplyError {
    TooManyPassages { count: usize },
    Passage { index: usize, field: PassagesField },
}
```

Why the host refused a `passages` reply; nothing from a refused reply is
embedded.

**Variants**

- `TooManyPassages`: The reply carried more than [`MAX_PASSAGES`](#max_passages) passages.
  - `count`: Passages the reply carried.
- `Passage`: One passage broke a rule.
  - `index`: Position of the passage in the reply.
  - `field`: The part that broke it.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `From<PassagesReplyError>`, `PartialEq`

## Functions

### primary_language

```rust
pub fn primary_language(tag: &str) -> String
```

The primary subtag of a language tag, lower-cased (`en` of `en-GB`).

### validate_metadata_passages

```rust
pub fn validate_metadata_passages(
    reply: &MetadataPassages,
    params: &MetadataPassagesParams,
) -> Result<(), PassagesReplyError>
```

Checks one `passages` reply against the request it answers.

#### Arguments

* `reply` - The decoded reply (untrusted).
* `params` - The request the host sent.

#### Errors

Returns the first rule the reply breaks: more than [`MAX_PASSAGES`](#max_passages)
passages, an `unspecified` kind, a language that is not a tag or not
one asked for (by primary subtag), empty or oversized text or text with
control characters, a source URL that is not `https://`, an empty or
oversized revision, a licence that is not an SPDX-style identifier, or
an oversized title.

### decode_metadata_passages_bytes

```rust
pub fn decode_metadata_passages_bytes(bytes: &[u8]) -> Result<MetadataPassages>
```

Decodes an unpacked single-segment Cap'n Proto message whose root is a
`MetadataPassages`, with a traversal budget derived from the input size.

The host decodes replies through the RPC layer; this byte entry point
serves the `metadata_passages_reply` fuzz target and its corpus replay.

#### Arguments

* `bytes` - The message bytes (untrusted).

#### Returns

The decoded reply.

#### Errors

Returns the Cap'n Proto error the framing or the codec reports.

### encode_metadata_passages_bytes

```rust
pub fn encode_metadata_passages_bytes(reply: &MetadataPassages) -> Result<Vec<u8>>
```

Encodes `reply` as an unpacked single-segment Cap'n Proto message, the
inverse of [`decode_metadata_passages_bytes`](#decode_metadata_passages_bytes).

#### Arguments

* `reply` - The reply to encode.

#### Returns

The message bytes.

#### Errors

Returns the Cap'n Proto error the builder reports.

## Constants

### MAX_PASSAGE_IDS

```rust
pub const MAX_PASSAGE_IDS: usize = _;
```

Most identifiers one `passages` call sends.

### MAX_PASSAGE_LANGUAGES

```rust
pub const MAX_PASSAGE_LANGUAGES: usize = _;
```

Most language tags one `passages` call asks for.

### MAX_PASSAGES

```rust
pub const MAX_PASSAGES: usize = _;
```

Most passages one `passages` reply carries.

### MAX_PASSAGE_BYTES

```rust
pub const MAX_PASSAGE_BYTES: usize = _;
```

Longest passage text, in UTF-8 bytes.

### MAX_PASSAGE_FIELD_BYTES

```rust
pub const MAX_PASSAGE_FIELD_BYTES: usize = _;
```

Longest passage source URL, title or revision, in UTF-8 bytes.
