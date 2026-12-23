# bookclerk_plugin_abi::wanted_titles

Validation of `ContentSource.listWantedTitles` replies before the host
turns an account holder's want-to-read list into wishes.

The reply is bytes a jailed storefront guest produced, so the host checks
it here, sans-IO, against the bounds below. The `personal_state_reply`
fuzz target drives these functions (`fuzz/oracles/personal_state_reply.rs`)
with the same code the host runs. See `docs/adr/store-personal-state.md`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`WantedField`](#wantedfield) | enum | The field of a `WantedTitle` that broke a rule. |
| [`WantedTitlesError`](#wantedtitleserror) | enum | Why the host refused a `listWantedTitles` reply; nothing from a refused reply is wished for. |
| [`validate_wanted_titles`](#validate_wanted_titles) | function | Validates one page of a `listWantedTitles` reply. |
| [`decode_wanted_titles_bytes`](#decode_wanted_titles_bytes) | function | Decodes an unpacked single-segment Cap'n Proto message whose root is a `WantedTitles`, with a traversal budget derived from the input size. The host decodes replies through the RPC layer; this byte entry point serves the `personal_state_reply` fuzz target and its replay. |
| [`encode_wanted_titles_bytes`](#encode_wanted_titles_bytes) | function | Encodes `page` as an unpacked single-segment Cap'n Proto message, the inverse of `decode_wanted_titles_bytes`. |
| [`MAX_WANTED_TITLES`](#max_wanted_titles) | constant | Most titles on one page. |
| [`MAX_WANTED_TITLE_BYTES`](#max_wanted_title_bytes) | constant | Longest title name, and longest cover URL, in bytes. |
| [`MAX_WANTED_TITLE_AUTHORS`](#max_wanted_title_authors) | constant | Most authors on one title. |
| [`MAX_WANTED_TITLE_AUTHOR_BYTES`](#max_wanted_title_author_bytes) | constant | Longest author name in bytes. |

## Enums

### WantedField

```rust
pub enum WantedField {
    StoreRef,
    Title,
    Authors,
    Identifiers,
    CoverUrl,
}
```

The field of a [`WantedTitle`](../bookclerk_plugin_abi_wire/generated.md#wantedtitle) that broke a rule.

**Variants**

- `StoreRef`: `storeRef` was empty, over [`MAX_PERSONAL_STORE_REF_BYTES`](personal_state.md#max_personal_store_ref_bytes) or held a
  control character.
- `Title`: `title` was blank, over [`MAX_WANTED_TITLE_BYTES`](#max_wanted_title_bytes) or held a control
  character.
- `Authors`: There were over [`MAX_WANTED_TITLE_AUTHORS`](#max_wanted_title_authors) authors, or a name was
  blank, over [`MAX_WANTED_TITLE_AUTHOR_BYTES`](#max_wanted_title_author_bytes) or held a control
  character.
- `Identifiers`: `identifiers` or `otherIdentifiers` held over
  [`MAX_PERSONAL_TITLE_IDENTIFIERS`](personal_state.md#max_personal_title_identifiers) entries or an invalid one.
- `CoverUrl`: `coverUrl` was not an `https` URL within [`MAX_WANTED_TITLE_BYTES`](#max_wanted_title_bytes).

#### WantedField::as_str

```rust
pub fn as_str(self) -> &'static str
```

The field's wire name, for messages.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### WantedTitlesError

```rust
pub enum WantedTitlesError {
    TooMany { count: usize },
    Duplicate { index: usize },
    Title { index: usize, field: WantedField },
    CursorTooLong,
    CursorRepeats,
    CredentialsTooLong,
}
```

Why the host refused a `listWantedTitles` reply; nothing from a refused
reply is wished for.

**Variants**

- `TooMany`: The page carried more than [`MAX_WANTED_TITLES`](#max_wanted_titles) titles.
  - `count`: Titles the page carried.
- `Duplicate`: Two titles of the page named the same `storeRef`.
  - `index`: Position of the second title.
- `Title`: A title's field broke a bound.
  - `index`: Position of the title on the page.
  - `field`: The field that broke a rule.
- `CursorTooLong`: `nextCursor` was over [`MAX_SCAN_CURSOR_BYTES`](README.md#max_scan_cursor_bytes).
- `CursorRepeats`: `nextCursor` named the page the host just asked for, so following it
  would loop.
- `CredentialsTooLong`: `refreshedCredentials` was over [`MAX_REFRESHED_CREDENTIAL_BYTES`](README.md#max_refreshed_credential_bytes).

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `From<WantedTitlesError>`, `PartialEq`

## Functions

### validate_wanted_titles

```rust
pub fn validate_wanted_titles(
    page: &WantedTitles,
    cursor: &str,
) -> Result<(), WantedTitlesError>
```

Validates one page of a `listWantedTitles` reply.

#### Arguments

* `page` - The decoded page (untrusted).
* `cursor` - The cursor the host sent; a `nextCursor` equal to it is a loop.

#### Errors

Returns the first rule the page breaks.

### decode_wanted_titles_bytes

```rust
pub fn decode_wanted_titles_bytes(bytes: &[u8]) -> Result<WantedTitles>
```

Decodes an unpacked single-segment Cap'n Proto message whose root is a
`WantedTitles`, with a traversal budget derived from the input size. The
host decodes replies through the RPC layer; this byte entry point serves
the `personal_state_reply` fuzz target and its replay.

#### Arguments

* `bytes` - The message bytes (untrusted).

#### Returns

The decoded page.

#### Errors

Returns the Cap'n Proto error the framing or the codec reports.

### encode_wanted_titles_bytes

```rust
pub fn encode_wanted_titles_bytes(page: &WantedTitles) -> Result<Vec<u8>>
```

Encodes `page` as an unpacked single-segment Cap'n Proto message, the
inverse of [`decode_wanted_titles_bytes`](#decode_wanted_titles_bytes).

#### Arguments

* `page` - The page to encode.

#### Returns

The message bytes.

#### Errors

Returns the Cap'n Proto error the builder reports.

## Constants

### MAX_WANTED_TITLES

```rust
pub const MAX_WANTED_TITLES: usize = _;
```

Most titles on one page.

### MAX_WANTED_TITLE_BYTES

```rust
pub const MAX_WANTED_TITLE_BYTES: usize = _;
```

Longest title name, and longest cover URL, in bytes.

### MAX_WANTED_TITLE_AUTHORS

```rust
pub const MAX_WANTED_TITLE_AUTHORS: usize = _;
```

Most authors on one title.

### MAX_WANTED_TITLE_AUTHOR_BYTES

```rust
pub const MAX_WANTED_TITLE_AUTHOR_BYTES: usize = _;
```

Longest author name in bytes.
