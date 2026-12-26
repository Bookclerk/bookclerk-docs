# bookclerk_player_api::access_token

Checks the access tokens apps send to `GET /oidc/userinfo`.

The library signs each one as an RS256 JWT with a key of its own
(`bookclerkd-auth` holds the private half). An app sends it back in an
`Authorization` header, so the text is whatever a caller likes:
[`AccessTokenKey::verify`](#accesstokenkeyverify) reads it with the public half alone.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AccessTokenKey`](#accesstokenkey) | struct | The public half of the library's signing key, ready to check tokens. |
| [`AccessToken`](#accesstoken) | struct | What an access token the library signed says, once it was checked. |

## Structs

### AccessTokenKey

```rust
pub struct AccessTokenKey(/* private */);
```

The public half of the library's signing key, ready to check tokens.

#### AccessTokenKey::from_components

```rust
pub fn from_components(n: &str, e: &str) -> Result<Self, Error>
```

Makes the key from the members of an RSA JSON Web Key.

##### Arguments

* `n` - The modulus, base64url without padding.
* `e` - The public exponent, base64url without padding.

##### Errors

When a member is not base64url.

#### AccessTokenKey::verify

```rust
pub fn verify(&self, token: &str) -> Option<AccessToken>
```

Reads an access token this key's private half signed and that has
not expired.

The issuer and audience are not checked: only this library accepts
its access tokens, whichever app they were issued to.

##### Returns

`None` for any algorithm but RS256, another key or signature, a token
without `exp` or past it, an ID token (`token_use` is not `access`),
and a `sub` that is no user id.

### AccessToken

```rust
pub struct AccessToken {
    pub user_id: i64,
    pub scope: String,
}
```

What an access token the library signed says, once it was checked.

**Fields**

- `user_id`: The patron it was issued for: `users.id`, from the `sub` claim.
- `scope`: The scopes the patron allowed, separated by spaces.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`
