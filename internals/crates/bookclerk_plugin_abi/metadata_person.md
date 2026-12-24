# bookclerk_plugin_abi::metadata_person

Validation of `MetadataProvider.person` replies before the host keeps a
biography or picture of an author or narrator.

The reply is bytes a jailed metadata guest produced, so the host checks
it here, sans-IO, against the request it answers and the bounds below.
The `metadata_person_reply` fuzz target drives these functions
(`fuzz/oracles/metadata_person_reply.rs`) with the same code the host
runs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`PersonField`](#personfield) | enum | The part of a biography or picture that broke a rule. |
| [`PersonList`](#personlist) | enum | Which list of a `person` reply an error is about. |
| [`PersonReplyError`](#personreplyerror) | enum | Why the host refused a `person` reply; nothing from a refused reply is kept. |
| [`validate_metadata_person`](#validate_metadata_person) | function | Checks one `person` reply against the request it answers. |
| [`validate_metadata_person_params`](#validate_metadata_person_params) | function | Checks a `person` request before it is sent. |
| [`decode_metadata_person_bytes`](#decode_metadata_person_bytes) | function | Decodes an unpacked single-segment Cap'n Proto message whose root is a `MetadataPerson`, with a traversal budget derived from the input size. |
| [`encode_metadata_person_bytes`](#encode_metadata_person_bytes) | function | Encodes `reply` as an unpacked single-segment Cap'n Proto message, the inverse of `decode_metadata_person_bytes`. |
| [`MAX_PERSON_IDS`](#max_person_ids) | constant | Most ids of the person one `person` call sends. |
| [`MAX_PERSON_WORK_IDS`](#max_person_work_ids) | constant | Most work identifiers one `person` call sends. |
| [`MAX_PERSON_LANGUAGES`](#max_person_languages) | constant | Most language tags one `person` call asks for. |
| [`MAX_PERSON_ENTRIES`](#max_person_entries) | constant | Most biographies, and most pictures, one `person` reply carries. |
| [`MAX_BIOGRAPHY_BYTES`](#max_biography_bytes) | constant | Longest biography text, in UTF-8 bytes. |
| [`MAX_PERSON_FIELD_BYTES`](#max_person_field_bytes) | constant | Longest address, revision, name or credit, in UTF-8 bytes. |
| [`MAX_PERSON_LABEL_BYTES`](#max_person_label_bytes) | constant | Longest source name or picture licence, in UTF-8 bytes. |

## Enums

### PersonField

```rust
pub enum PersonField {
    Language,
    Text,
    SourceName,
    SourceUrl,
    Revision,
    Licence,
    ImageUrl,
    Credit,
}
```

The part of a biography or picture that broke a rule.

**Variants**

- `Language`: `language` was not a language tag, or not one the host asked for.
- `Text`: `text` was blank, too long, or held control characters other than
  line breaks and tabs.
- `SourceName`: `sourceName` was blank, too long, or held control characters.
- `SourceUrl`: `sourceUrl` was given but is not an `https://` address of at most
  [`MAX_PERSON_FIELD_BYTES`](#max_person_field_bytes) bytes.
- `Revision`: `revision` was given but is blank, too long, or holds control
  characters.
- `Licence`: `licence` was given but is not an SPDX-style identifier (biography)
  or a short plain name (picture).
- `ImageUrl`: `imageUrl` was not an `https://` address of at most
  [`MAX_PERSON_FIELD_BYTES`](#max_person_field_bytes) bytes.
- `Credit`: `credit` was given but is blank, too long, or holds control
  characters.

#### PersonField::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The field's wire name, for error messages.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### PersonList

```rust
pub enum PersonList {
    Biographies,
    Pictures,
}
```

Which list of a `person` reply an error is about.

**Variants**

- `Biographies`: `biographies`.
- `Pictures`: `pictures`.

#### PersonList::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The list's wire name, for error messages.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### PersonReplyError

```rust
pub enum PersonReplyError {
    TooMany { list: PersonList, count: usize },
    Entry { list: PersonList, index: usize, field: PersonField },
}
```

Why the host refused a `person` reply; nothing from a refused reply is
kept.

**Variants**

- `TooMany`: A list carried more than [`MAX_PERSON_ENTRIES`](#max_person_entries) entries.
  - `list`: The list that was too long.
  - `count`: Entries it carried.
- `Entry`: One entry broke a rule.
  - `list`: The list the entry is in.
  - `index`: Position of the entry in that list.
  - `field`: The part that broke it.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `From<PersonReplyError>`, `PartialEq`

## Functions

### validate_metadata_person

```rust
pub fn validate_metadata_person(
    reply: &MetadataPerson,
    params: &MetadataPersonParams,
) -> Result<(), PersonReplyError>
```

Checks one `person` reply against the request it answers.

#### Arguments

* `reply` - The decoded reply (untrusted).
* `params` - The request the host sent.

#### Errors

Returns the first rule the reply breaks: a list with more than
[`MAX_PERSON_ENTRIES`](#max_person_entries) entries, a language that is not a tag or not one
asked for (by primary subtag), blank or oversized text or text with
control characters, a blank source name, or an address, revision,
credit or licence that is present but malformed.

### validate_metadata_person_params

```rust
pub fn validate_metadata_person_params(
    params: &MetadataPersonParams,
) -> Result<(), PluginError>
```

Checks a `person` request before it is sent.

#### Errors

`invalid_params` for a blank or oversized name, no role, or a list over
its bound.

### decode_metadata_person_bytes

```rust
pub fn decode_metadata_person_bytes(bytes: &[u8]) -> Result<MetadataPerson>
```

Decodes an unpacked single-segment Cap'n Proto message whose root is a
`MetadataPerson`, with a traversal budget derived from the input size.

The host decodes replies through the RPC layer; this byte entry point
serves the `metadata_person_reply` fuzz target and its corpus replay.

#### Arguments

* `bytes` - The message bytes (untrusted).

#### Returns

The decoded reply.

#### Errors

Returns the Cap'n Proto error the framing or the codec reports.

### encode_metadata_person_bytes

```rust
pub fn encode_metadata_person_bytes(reply: &MetadataPerson) -> Result<Vec<u8>>
```

Encodes `reply` as an unpacked single-segment Cap'n Proto message, the
inverse of [`decode_metadata_person_bytes`](#decode_metadata_person_bytes).

#### Arguments

* `reply` - The reply to encode.

#### Returns

The message bytes.

#### Errors

Returns the Cap'n Proto error the builder reports.

## Constants

### MAX_PERSON_IDS

```rust
pub const MAX_PERSON_IDS: usize = _;
```

Most ids of the person one `person` call sends.

### MAX_PERSON_WORK_IDS

```rust
pub const MAX_PERSON_WORK_IDS: usize = _;
```

Most work identifiers one `person` call sends.

### MAX_PERSON_LANGUAGES

```rust
pub const MAX_PERSON_LANGUAGES: usize = _;
```

Most language tags one `person` call asks for.

### MAX_PERSON_ENTRIES

```rust
pub const MAX_PERSON_ENTRIES: usize = _;
```

Most biographies, and most pictures, one `person` reply carries.

### MAX_BIOGRAPHY_BYTES

```rust
pub const MAX_BIOGRAPHY_BYTES: usize = _;
```

Longest biography text, in UTF-8 bytes.

### MAX_PERSON_FIELD_BYTES

```rust
pub const MAX_PERSON_FIELD_BYTES: usize = _;
```

Longest address, revision, name or credit, in UTF-8 bytes.

### MAX_PERSON_LABEL_BYTES

```rust
pub const MAX_PERSON_LABEL_BYTES: usize = _;
```

Longest source name or picture licence, in UTF-8 bytes.
