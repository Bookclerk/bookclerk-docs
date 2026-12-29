# bookclerk_oidc

What a sign-in provider's answers mean: ID tokens, key sets, discovery
documents and profiles.

Everything here is sans-IO. `bookclerkd-auth` fetches the documents; this
crate reads them, so the unit tests and the fuzz targets (`id_token`,
`sign_in_profile`) drive the code a sign-in does.

Custom OIDC, Google, and Apple ID tokens are verified with the
`openidconnect` crate (JWKS signature, issuer, audience, expiry, and
nonce). GitHub and Discord stay OAuth 2.0 adapters with provider-specific
verified-email lookups. `jsonwebtoken` is retained only to mint Apple's
ES256 client-secret JWT. Authorization Code + PKCE is OAuth-2.1-aligned
(RFC 9700); OAuth 2.1 itself remains a draft.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Endpoints`](#endpoints) | struct | Resolved authorize, token, userinfo, and JWKS URLs for one IdP. |
| [`UpstreamProfile`](#upstreamprofile) | struct | Verified upstream identity used for JIT / link / role mapping. |
| [`collect_role_claims`](#collect_role_claims) | function | Gathers role/group strings from userinfo, id_token, and Keycloak `realm_access.roles`. |
| [`json_subject`](#json_subject) | function | Parse `sub` / GitHub `id` from a JSON string or number. |
| [`verify_id_token_with_jwks`](#verify_id_token_with_jwks) | function | Verify an ID token against an already-fetched JWKS document. |
| [`apple_client_secret_jwt`](#apple_client_secret_jwt) | function | ES256 client-secret JWT required by Sign in with Apple. |
| [`github_verified_email`](#github_verified_email) | function | Pick verified GitHub email from `/user/emails` (primary verified, else any verified). |

## Structs

### Endpoints

```rust
pub struct Endpoints {
    pub authorize: String,
    pub token: String,
    pub userinfo: String,
    pub jwks_uri: Option<String>,
    pub issuer: String,
    pub id_token_signing_algs: Vec<CoreJwsSigningAlgorithm>,
}
```

Resolved authorize, token, userinfo, and JWKS URLs for one IdP.

**Fields**

- `authorize`: Authorization endpoint used for the browser redirect.
- `token`: Token endpoint used for the authorization-code exchange.
- `userinfo`: UserInfo URL; empty for Apple (profile comes from the id_token).
- `jwks_uri`: JWKS URL for id_token signature verification; absent for GitHub/Discord.
- `issuer`: Expected `iss` claim; discovery fails closed if it disagrees with the well-known issuer.
- `id_token_signing_algs`: Allowed id_token signing algorithms from discovery or the Apple preset.

#### Endpoints::from_discovery

```rust
pub fn from_discovery(issuer: &str, document: Value) -> Option<Self>
```

Reads a `/.well-known/openid-configuration` document.

##### Arguments

* `issuer` - The configured issuer the document was fetched from. A
  trailing `/` does not matter.
* `document` - The document as the provider sent it.

##### Returns

The endpoints, or `None` when the document is not provider metadata,
names no token endpoint, or belongs to another issuer.

Implements: `Clone`, `Debug`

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

### collect_role_claims

```rust
pub fn collect_role_claims(
    verified_claims: Option<&Value>,
    userinfo: &Value,
    claim: &str,
) -> Vec<String>
```

Gathers role/group strings from userinfo, id_token, and Keycloak `realm_access.roles`.

#### Arguments

* `verified_claims` - Claims of the verified ID token, when there is one.
* `userinfo` - The provider's userinfo answer, or `null`.
* `claim` - The top-level claim the operator set as the groups claim.

### json_subject

```rust
pub fn json_subject(value: Option<&Value>) -> Option<String>
```

Parse `sub` / GitHub `id` from a JSON string or number.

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
