# bookclerk_library::unsubscribe

One-click unsubscribe tokens: the link a patron notification carries so
its recipient can stop that notification type at that address without
signing in (RFC 8058).

A token names one patron, one personal destination and one notification
type, plus the version of the format and when it was issued, and carries
a truncated HMAC-SHA256 over all of that under a key derived from the
library's master key. It grants nothing but turning that one type off
for that one address, so the routes that take it need no session.
Shared branches hold the same master key, so a token any of them issued
opens on all of them.

The token is one unpadded base64url string of
`version (1) || issued_at (u64 BE, Unix seconds) || patron (i64 BE) ||
destination (16 UUID bytes) || notification type (the rest) ||
tag (MAC_BYTES)`. Decoding rejects non-canonical spellings, so a token
has exactly one. [`open`](#open) is the parser for tokens arriving in request
paths; it is a function over a string so the `unsubscribe_token` fuzz
target drives exactly what the daemon runs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`UnsubscribeKey`](#unsubscribekey) | struct | The secret that signs unsubscribe tokens, derived from the master key; never printed. |
| [`UnsubscribeScope`](#unsubscribescope) | struct | What one token turns off: one notification type at one patron's personal address. |
| [`OpenedToken`](#openedtoken) | struct | An opened token: its scope and when it was issued. |
| [`is_tokenable`](#is_tokenable) | function | Whether `scope` may get a token: a positive patron and a well-formed routed notification type of at most `MAX_TYPE_BYTES`. |
| [`mint`](#mint) | function | The token for `scope`, issued at `issued_at` (Unix seconds). |
| [`open`](#open) | function | What a token names, when `key` issued it. |
| [`is_one_click_body`](#is_one_click_body) | function | Whether a POST body is the RFC 8058 one-click request: the pair `List-Unsubscribe=One-Click` in an `application/x-www-form-urlencoded` body (also read when no type is sent), or a `multipart/form-data` body (split on the content type's `boundary`, RFC 2046) with a part whose `Content-Disposition` is `form-data` named `List-Unsubscribe`, with no `filename`, and whose value is exactly `One-Click`. |
| [`TOKEN_VERSION`](#token_version) | constant | The token format this build issues and opens. |
| [`MAC_BYTES`](#mac_bytes) | constant | Bytes of the HMAC-SHA256 tag a token carries (128 bits). |
| [`MAX_TYPE_BYTES`](#max_type_bytes) | constant | Longest notification type a token names, in bytes: a plugin id of up to 32 bytes, a colon and a local type id of up to 64. |
| [`MAX_TOKEN_CHARS`](#max_token_chars) | constant | Longest token `open` reads, in characters. |
| [`MAX_BODY_BYTES`](#max_body_bytes) | constant | Longest one-click POST body the route reads, in bytes. |

## Structs

### UnsubscribeKey

```rust
pub struct UnsubscribeKey(/* private */);
```

The secret that signs unsubscribe tokens, derived from the master key;
never printed.

#### UnsubscribeKey::from_master

```rust
pub fn from_master(dek: &MasterKey) -> Self
```

The library's token key: the DEK's
[`Unsubscribe`](../bookclerk_secrets/key_purpose.md#keypurpose) subkey.

##### Arguments

* `dek` - The process data-encryption key
  ([`crate::master_key::require_master_key`](../bookclerk_secrets/master_key.md#require_master_key)).

#### UnsubscribeKey::from_bytes

```rust
pub const fn from_bytes(bytes: [u8; 32]) -> Self
```

A key from its 32 bytes (tests and the fuzz oracle).

Implements: `Clone`, `Debug`

### UnsubscribeScope

```rust
pub struct UnsubscribeScope {
    pub patron: i64,
    pub destination_id: Uuid,
    pub notification_type: String,
}
```

What one token turns off: one notification type at one patron's
personal address.

**Fields**

- `patron`: The patron (`users.id`), always positive.
- `destination_id`: The personal destination (`notify_destinations.id`, a UUID).
- `notification_type`: The routed notification type id (`book_ready`,
  `<plugin>:<type>`), at most [`MAX_TYPE_BYTES`](#max_type_bytes).

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### OpenedToken

```rust
pub struct OpenedToken {
    pub scope: UnsubscribeScope,
    pub issued_at: u64,
}
```

An opened token: its scope and when it was issued.

**Fields**

- `scope`: What the token turns off.
- `issued_at`: When it was issued, in Unix seconds.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Functions

### is_tokenable

```rust
pub fn is_tokenable(scope: &UnsubscribeScope) -> bool
```

Whether `scope` may get a token: a positive patron and a well-formed
routed notification type of at most [`MAX_TYPE_BYTES`](#max_type_bytes).

### mint

```rust
pub fn mint(
    key: &UnsubscribeKey,
    scope: &UnsubscribeScope,
    issued_at: u64,
) -> Option<String>
```

The token for `scope`, issued at `issued_at` (Unix seconds).

#### Returns

`None` when the scope is not [tokenable](#is_tokenable).

### open

```rust
pub fn open(key: &UnsubscribeKey, token: &str) -> Option<OpenedToken>
```

What a token names, when `key` issued it.

#### Returns

`None` for a malformed or over-long token, another format version, a
wrong or shortened tag, or a scope that is not
[tokenable](#is_tokenable).

### is_one_click_body

```rust
pub fn is_one_click_body(content_type: Option<&str>, body: &[u8]) -> bool
```

Whether a POST body is the RFC 8058 one-click request: the pair
`List-Unsubscribe=One-Click` in an `application/x-www-form-urlencoded`
body (also read when no type is sent), or a `multipart/form-data` body
(split on the content type's `boundary`, RFC 2046) with a part whose
`Content-Disposition` is `form-data` named `List-Unsubscribe`, with no
`filename`, and whose value is exactly `One-Click`.

#### Arguments

* `content_type` - The request's `Content-Type`, if any.
* `body` - The body, at most [`MAX_BODY_BYTES`](#max_body_bytes).

## Constants

### TOKEN_VERSION

```rust
pub const TOKEN_VERSION: u8 = 1;
```

The token format this build issues and opens.

### MAC_BYTES

```rust
pub const MAC_BYTES: usize = 16;
```

Bytes of the HMAC-SHA256 tag a token carries (128 bits).

### MAX_TYPE_BYTES

```rust
pub const MAX_TYPE_BYTES: usize = 97;
```

Longest notification type a token names, in bytes: a plugin id of up to
32 bytes, a colon and a local type id of up to 64.

### MAX_TOKEN_CHARS

```rust
pub const MAX_TOKEN_CHARS: usize = _;
```

Longest token [`open`](#open) reads, in characters.

### MAX_BODY_BYTES

```rust
pub const MAX_BODY_BYTES: usize = 1024;
```

Longest one-click POST body the route reads, in bytes.
