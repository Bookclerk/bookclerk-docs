# bookclerk_plugin_abi::entity_listing

Validation of one `ContentSource.listSeries` / `listContributor` reply
before the host pools its books or stores the entity's profile.

The reply is bytes a jailed storefront guest produced, so the host checks
it here, sans-IO, against the page it asked for and the bounds below. The
`entity_listing` fuzz target drives this function
(`fuzz/oracles/entity_listing.rs`) with the same code the host runs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ProfileField`](#profilefield) | enum | The profile field that broke a rule. |
| [`EntityListingError`](#entitylistingerror) | enum | Why the host refused an entity listing; nothing from a refused reply is pooled. |
| [`validate_entity_listing`](#validate_entity_listing) | function | Checks one entity listing against the page the host asked for. |
| [`decode_entity_listing_bytes`](#decode_entity_listing_bytes) | function | Decodes an unpacked single-segment Cap'n Proto message whose root is an `EntityListing`, with a traversal budget derived from the input size. |
| [`encode_entity_listing_bytes`](#encode_entity_listing_bytes) | function | Encodes `listing` as an unpacked single-segment Cap'n Proto message, the inverse of `decode_entity_listing_bytes`. |
| [`MAX_ENTITY_PAGE`](#max_entity_page) | constant | Most books one page of an entity listing may carry, whatever page size the host asked for. |
| [`MAX_ENTITY_NAME_BYTES`](#max_entity_name_bytes) | constant | Longest profile name in bytes. |
| [`MAX_ENTITY_DESCRIPTION_BYTES`](#max_entity_description_bytes) | constant | Longest profile description (a series blurb or a biography) in bytes. |
| [`MAX_ENTITY_URL_BYTES`](#max_entity_url_bytes) | constant | Longest profile URL (image or page) in bytes. |

## Enums

### ProfileField

```rust
pub enum ProfileField {
    Name,
    Description,
    ImageUrl,
    Url,
}
```

The profile field that broke a rule.

**Variants**

- `Name`: `name` was over [`MAX_ENTITY_NAME_BYTES`](#max_entity_name_bytes).
- `Description`: `description` was over [`MAX_ENTITY_DESCRIPTION_BYTES`](#max_entity_description_bytes).
- `ImageUrl`: `imageUrl` was over [`MAX_ENTITY_URL_BYTES`](#max_entity_url_bytes) or not `https://`.
- `Url`: `url` was over [`MAX_ENTITY_URL_BYTES`](#max_entity_url_bytes) or not `https://`.

#### ProfileField::as_str

```rust
pub fn as_str(self) -> &'static str
```

The field's wire name, for messages.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### EntityListingError

```rust
pub enum EntityListingError {
    TooManyHits { count: usize, most: usize },
    HitsWhenNotFound,
    NextPageBehind { asked: u32, next: u32 },
    Profile(ProfileField),
}
```

Why the host refused an entity listing; nothing from a refused reply is
pooled.

**Variants**

- `TooManyHits`: The page carried more books than the host asked for, or than
  [`MAX_ENTITY_PAGE`](#max_entity_page).
  - `count`: Books the reply carried.
  - `most`: Most the host accepts for this request.
- `HitsWhenNotFound`: The reply said the id is unknown but still carried books.
- `NextPageBehind`: `nextPage` did not move past the page asked for, so following it
  could loop.
  - `asked`: The page the host asked for (1-based).
  - `next`: The page the reply named next.
- `Profile`: A profile field broke a bound.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `From<EntityListingError>`, `PartialEq`

## Functions

### validate_entity_listing

```rust
pub fn validate_entity_listing(
    listing: &EntityListing,
    page: u32,
    limit: u32,
) -> Result<(), EntityListingError>
```

Checks one entity listing against the page the host asked for.

The books themselves are checked by the same rules as any catalog hit
when the host pools them; this checks the page around them.

#### Arguments

* `listing` - The decoded reply (untrusted).
* `page` - The page the host asked for (1-based; 0 is read as 1).
* `limit` - The page size the host asked for; 0 means
  [`MAX_ENTITY_PAGE`](#max_entity_page).

#### Errors

Returns the first rule the reply breaks.

### decode_entity_listing_bytes

```rust
pub fn decode_entity_listing_bytes(bytes: &[u8]) -> Result<EntityListing>
```

Decodes an unpacked single-segment Cap'n Proto message whose root is an
`EntityListing`, with a traversal budget derived from the input size.

The host decodes replies through the RPC layer; this byte entry point
serves the `entity_listing` fuzz target and its corpus replay.

#### Arguments

* `bytes` - The message bytes (untrusted).

#### Returns

The decoded reply.

#### Errors

Returns the Cap'n Proto error the framing or the codec reports.

### encode_entity_listing_bytes

```rust
pub fn encode_entity_listing_bytes(listing: &EntityListing) -> Result<Vec<u8>>
```

Encodes `listing` as an unpacked single-segment Cap'n Proto message, the
inverse of [`decode_entity_listing_bytes`](#decode_entity_listing_bytes).

#### Arguments

* `listing` - The reply to encode.

#### Returns

The message bytes.

#### Errors

Returns the Cap'n Proto error the builder reports.

## Constants

### MAX_ENTITY_PAGE

```rust
pub const MAX_ENTITY_PAGE: usize = 100;
```

Most books one page of an entity listing may carry, whatever page size
the host asked for.

### MAX_ENTITY_NAME_BYTES

```rust
pub const MAX_ENTITY_NAME_BYTES: usize = 512;
```

Longest profile name in bytes.

### MAX_ENTITY_DESCRIPTION_BYTES

```rust
pub const MAX_ENTITY_DESCRIPTION_BYTES: usize = _;
```

Longest profile description (a series blurb or a biography) in bytes.

### MAX_ENTITY_URL_BYTES

```rust
pub const MAX_ENTITY_URL_BYTES: usize = 2048;
```

Longest profile URL (image or page) in bytes.
