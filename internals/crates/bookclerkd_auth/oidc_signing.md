# bookclerkd_auth::oidc_signing

The key the OIDC provider signs access and ID tokens with.

One random RSA key per library, made the first time it is needed and
kept sealed in `encrypted_secrets`, so every node that shares the
database signs with the same one. It has nothing to do with the operator
token: a token says nothing about the operator token, and rotating that
one leaves the provider's tokens valid. Apps check signatures with the
public half, published at `GET /oidc/jwks`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`SigningKey`](#signingkey) | struct | The library's signing key, ready to sign and check. |
| [`signing_key`](#signing_key) | function | The library's signing key, made and stored on first use. |

## Structs

### SigningKey

```rust
pub struct SigningKey {
    /* private fields */
}
```

The library's signing key, ready to sign and check.

#### SigningKey::sign

```rust
pub fn sign(&self, claims: &Value) -> Result<String>
```

Signs `claims` as a JWT whose header names this key.

##### Errors

When the claims cannot be serialized or signed.

#### SigningKey::verify

```rust
pub fn verify(&self, token: &str) -> Option<AccessToken>
```

Reads an access token this key signed that has not expired.

##### Returns

`None` for any other text; [`AccessTokenKey::verify`](../bookclerk_player_api/access_token.md#accesstokenkeyverify) has the rules.

## Functions

### signing_key

```rust
pub async fn signing_key(library: &LibraryStore) -> Result<SigningKey>
```

The library's signing key, made and stored on first use.

Two nodes that make one at the same time both read back the row that was
stored first.

#### Errors

When the row cannot be read, unsealed or stored, or holds no RSA key.
