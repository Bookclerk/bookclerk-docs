# bookclerkd_auth::oidc_verify

ID token verification and provider profile adapters for the OIDC RP.

Custom OIDC, Google, and Apple ID tokens are verified with the
`openidconnect` crate (JWKS signature, issuer, audience/`azp`, expiry, and
nonce). GitHub and Discord stay OAuth 2.0 adapters with provider-specific
verified-email lookups. `jsonwebtoken` is retained only to mint Apple's
ES256 client-secret JWT. Authorization Code + PKCE is OAuth-2.1-aligned
(RFC 9700); OAuth 2.1 itself remains a draft.

| Item | Kind | Summary |
| --- | --- | --- |
| [`UpstreamProfile`](#upstreamprofile) | struct | Verified upstream identity used for JIT / link / role mapping. |
| [`json_subject`](#json_subject) | function | Parse `sub` / GitHub `id` from a JSON string or number. |
| [`verify_id_token`](#verify_id_token) | function | Fetch JWKS and verify an ID token via `openidconnect` (sig, iss, aud/azp, exp, nonce). |
| [`verify_id_token_with_jwks`](#verify_id_token_with_jwks) | function | Verify an ID token against an already-fetched JWKS document. |
| [`apple_client_secret_jwt`](#apple_client_secret_jwt) | function | ES256 client-secret JWT required by Sign in with Apple. |
| [`github_verified_email`](#github_verified_email) | function | Pick verified GitHub email from `/user/emails` (primary verified, else any verified). |

## Structs

### UpstreamProfile

```rust
pub struct UpstreamProfile {
    pub sub: String,
    pub email: Option<String>,
    pub email_verified: bool,
    pub name: Option<String>,
    pub picture_url: Option<String>,
}
```

Verified upstream identity used for JIT / link / role mapping.

**Fields**

- `sub`: Stable upstream subject (`sub`, or GitHub numeric `id` / login).
- `email`: Email from the ID token or userinfo; persist only via [`Self::verified_email`](#upstreamprofileverified_email).
- `email_verified`: True when the IdP marked the email verified (required for allowlist / `link_by_email`).
- `name`: Display name from userinfo / ID token / provider profile.
- `picture_url`: HTTPS profile picture from userinfo / ID token / provider profile.

#### UpstreamProfile::verified_email

```rust
pub fn verified_email(&self) -> Option<&str>
```

Email to persist, allowlist, or `link_by_email` — only when verified.

#### UpstreamProfile::from_oidc

```rust
pub fn from_oidc(claims: &Value, userinfo: &Value) -> Option<Self>
```

Build a profile from a **verified** OIDC ID token plus optional userinfo.

#### UpstreamProfile::from_github_user

```rust
pub fn from_github_user(user: &Value, verified_email: Option<String>) -> Option<Self>
```

GitHub `/user` plus a verified address from `/user/emails`.

#### UpstreamProfile::from_discord

```rust
pub fn from_discord(user: &Value) -> Option<Self>
```

Discord `/users/@me`.

#### UpstreamProfile::merge_apple_user_json

```rust
pub fn merge_apple_user_json(&mut self, user_json: &str)
```

Apple first-login `user` form field (name/email only on the initial grant).

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Functions

### json_subject

```rust
pub fn json_subject(value: Option<&Value>) -> Option<String>
```

Parse `sub` / GitHub `id` from a JSON string or number.

### verify_id_token

```rust
pub async fn verify_id_token(
    token: &str,
    jwks_uri: &str,
    issuer: &str,
    audience: &str,
    nonce: &str,
    signing_algs: &[CoreJwsSigningAlgorithm],
) -> Result<Value, ()>
```

Fetch JWKS and verify an ID token via `openidconnect` (sig, iss, aud/azp, exp, nonce).

#### Errors

Returns `Err(())` when the value cannot be read or verified; the caller turns that into its own refusal.

### verify_id_token_with_jwks

```rust
pub fn verify_id_token_with_jwks(
    token: &str,
    jwks: &Value,
    issuer: &str,
    audience: &str,
    nonce: &str,
    signing_algs: &[CoreJwsSigningAlgorithm],
) -> Result<Value, ()>
```

Verify an ID token against an already-fetched JWKS document.

#### Errors

Returns `Err(())` when the value cannot be read or verified; the caller turns that into its own refusal.

### apple_client_secret_jwt

```rust
pub fn apple_client_secret_jwt(
    team_id: &str,
    key_id: &str,
    client_id: &str,
    private_key_pem: &str,
    iat: i64,
    exp: i64,
) -> Result<String, ()>
```

ES256 client-secret JWT required by Sign in with Apple.

#### Errors

Returns `Err(())` when the value cannot be read or verified; the caller turns that into its own refusal.

### github_verified_email

```rust
pub fn github_verified_email(emails: &Value) -> Option<String>
```

Pick verified GitHub email from `/user/emails` (primary verified, else any verified).
