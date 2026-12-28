# bookclerk_secrets::token_hash

Hashing for claim tickets and session cookies (store hashes only).

| Item | Kind | Summary |
| --- | --- | --- |
| [`hash_token`](#hash_token) | function | SHA-256 hex digest of a raw ticket/session token for durable storage. |
| [`parse_claim_redeem_nonce`](#parse_claim_redeem_nonce) | function | Accept a browser-generated claim-redeem nonce. |
| [`derive_claim_session_token`](#derive_claim_session_token) | function | Derive the portal session token for a claim ticket plus browser nonce. |
| [`derive_claim_password_fingerprint`](#derive_claim_password_fingerprint) | function | Stable, non-secret fingerprint of an invite/reset password for idempotency. |
| [`sign_in_throttle_tag`](#sign_in_throttle_tag) | function | Keyed hash under which the sign-in throttle stores something a caller sent, such as a client address or a login name. |
| [`CLAIM_REDEEM_NONCE_HEX_LEN`](#claim_redeem_nonce_hex_len) | constant | Hex length of a browser-generated claim-redeem nonce (32 bytes). |

## Functions

### hash_token

```rust
pub fn hash_token(raw: &str) -> String
```

SHA-256 hex digest of a raw ticket/session token for durable storage.

#### Arguments

* `raw` - Opaque plaintext token; callers must not persist this value.

#### Returns

Lowercase hex SHA-256 digest (64 characters).

### parse_claim_redeem_nonce

```rust
pub fn parse_claim_redeem_nonce(raw: &str) -> Result<&str>
```

Accept a browser-generated claim-redeem nonce.

The SPA persists a 32-byte random value as 64 hex characters across HTTP
retries (`sessionStorage`). Possession of the used magic-link URL without
this nonce cannot recover the committed session.

#### Errors

Returns an error when the value is missing, the wrong length, or not hex.

### derive_claim_session_token

```rust
pub fn derive_claim_session_token(
    dek: &MasterKey,
    raw_ticket: &str,
    nonce: &str,
) -> String
```

Derive the portal session token for a claim ticket plus browser nonce.

The raw session is `HMAC-SHA256(key, ticket || 0x00 || nonce)` hex-encoded
(64 characters), where `key` is the DEK's [`KeyPurpose::ClaimSession`](key_purpose.md#keypurpose)
subkey. The same ticket, nonce, and process DEK always
yield the same session, so a browser retry after a lost atomic reply
reuses `redeemClaimTicket:{token}:{session}`. A different nonce (another
browser, or the magic link alone) cannot replay that receipt. The plaintext
bearer is never written to a receipt; only [`hash_token`](#hash_token) of this value is
stored.

#### Arguments

* `dek` - Process data-encryption key from [`crate::require_master_key`](master_key.md#require_master_key).
* `raw_ticket` - Plaintext claim ticket from the SPA / share URL.
* `nonce` - Validated 64-hex redeem nonce from [`parse_claim_redeem_nonce`](#parse_claim_redeem_nonce).

### derive_claim_password_fingerprint

```rust
pub fn derive_claim_password_fingerprint(
    dek: &MasterKey,
    nonce: &str,
    password: &str,
) -> String
```

Stable, non-secret fingerprint of an invite/reset password for idempotency.

Argon2id storage hashes use a fresh salt on every POST, so they cannot be
the atomic request hash. This value is
`HMAC-SHA256(key, nonce || 0x00 || password)`, where `key` is the DEK's
[`KeyPurpose::ClaimPassword`](key_purpose.md#keypurpose) subkey.
The randomized Argon2id hash is still what gets stored on the user row.

### sign_in_throttle_tag

```rust
pub fn sign_in_throttle_tag(dek: &MasterKey, parts: &[&str]) -> [u8; 32]
```

Keyed hash under which the sign-in throttle stores something a caller sent,
such as a client address or a login name.

Every host of a library derives the same value, since they share the DEK,
while whoever only reads the database cannot find the address by trying
all of them. The key is the DEK's [`KeyPurpose::SignInThrottle`](key_purpose.md#keypurpose) subkey.

#### Arguments

* `dek` - Process data-encryption key from [`crate::require_master_key`](master_key.md#require_master_key).
* `parts` - What to hash. Their lengths are hashed too, so no two lists
  of parts run together into the same input.

#### Returns

The 32-byte HMAC-SHA256.

## Constants

### CLAIM_REDEEM_NONCE_HEX_LEN

```rust
pub const CLAIM_REDEEM_NONCE_HEX_LEN: usize = 64;
```

Hex length of a browser-generated claim-redeem nonce (32 bytes).
