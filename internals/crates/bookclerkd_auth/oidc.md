# bookclerkd_auth::oidc

Minimal OIDC authorization server (auth code + PKCE) for Audiobookshelf.

Tokens are always bound to a first-party User — never minted from the
operator token alone. Discovery lives at `/.well-known/openid-configuration`.

One client is built in and never stored: `bookclerk-branch`, the public
client a joining branch signs in through (scope `node:enroll`, loopback
or https redirect URIs). Its authorize requests go to the SPA consent
page `/join/approve`, and its codes are redeemed only at
`POST /api/node/v1/enroll/oauth` (`crate::node_api::branch`), never at
the token endpoint. A second, `bookclerk-clerk` (scope
`library:member`), is how a clerk signs in as a person: its
requests go to `/clerk/approve` and its codes are redeemed only at
`POST /api/clerk/v1/token` (`crate::node_api::clerk`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`AuthorizeQuery`](#authorizequery) | struct | Query parameters for `GET /oidc/authorize` (authorization-code + PKCE). |
| [`ConsentBody`](#consentbody) | struct | Form body for `POST /oidc/authorize` after the user grants or denies consent. |
| [`TokenForm`](#tokenform) | struct | `application/x-www-form-urlencoded` body for `POST /oidc/token`. |
| [`UserinfoResponse`](#userinforesponse) | struct | Standard OIDC claims for `GET /oidc/userinfo`, limited to the token's scopes. |
| [`RevokeForm`](#revokeform) | struct | Form body for `POST /oidc/revoke` (RFC 7009-style refresh-token revoke). |
| [`OidcClientView`](#oidcclientview) | struct | A Bookclerk-as-IdP client as operators see it; the secret appears only when freshly minted. |
| [`OidcClientsResponse`](#oidcclientsresponse) | struct | JSON body for `GET /api/auth/oidc/clients`. |
| [`sync_plugin_oidc_clients`](#sync_plugin_oidc_clients) | function | Materialize plugin-owned OIDC clients from guest RPC and `plugin.toml`. |
| [`redirect_uris_from_plugin_base`](#redirect_uris_from_plugin_base) | function | Build `{origin}{callback_path}` from an operator-set plugin server URL. |
| [`REFRESH_TTL_DAYS`](#refresh_ttl_days) | constant | Refresh-token lifetime in days, counted again from each use; only the hash is stored. |

## Structs

### AuthorizeQuery

```rust
pub struct AuthorizeQuery {
    pub client_id: String,
    pub redirect_uri: String,
    pub response_type: String,
    pub scope: Option<String>,
    pub state: Option<String>,
    pub code_challenge: String,
    pub code_challenge_method: Option<String>,
}
```

Query parameters for `GET /oidc/authorize` (authorization-code + PKCE).

**Fields**

- `client_id`: Registered OIDC client id (must exist in the library store).
- `redirect_uri`: Redirect URI; must match a URI registered for the client.
- `response_type`: OAuth `response_type`; only `code` is accepted.
- `scope`: Space-separated scopes; defaults to `openid profile` when omitted.
- `state`: Opaque CSRF value echoed back on the redirect.
- `code_challenge`: PKCE S256 challenge (base64url SHA-256 of the verifier).
- `code_challenge_method`: PKCE method; omitted is treated as `plain` and then rejected.

Implements: `Debug`, `Deserialize<'de>`, `IntoParams`

### ConsentBody

```rust
pub struct ConsentBody {
    pub client_id: String,
    pub redirect_uri: String,
    pub response_type: String,
    pub scope: Option<String>,
    pub state: Option<String>,
    pub code_challenge: String,
    pub code_challenge_method: Option<String>,
    pub consent: Option<String>,
}
```

Form body for `POST /oidc/authorize` after the user grants or denies consent.

**Fields**

- `client_id`: Registered OIDC client id (must exist in the library store).
- `redirect_uri`: Redirect URI; must match a URI registered for the client.
- `response_type`: OAuth `response_type`; only `code` is accepted.
- `scope`: Space-separated scopes; defaults to `openid profile` when omitted.
- `state`: Opaque CSRF value echoed back on the redirect.
- `code_challenge`: PKCE S256 challenge (base64url SHA-256 of the verifier).
- `code_challenge_method`: PKCE method; omitted is treated as `plain` and then rejected.
- `consent`: `deny` aborts with `access_denied`; any other value proceeds to issue a code.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### TokenForm

```rust
pub struct TokenForm {
    pub grant_type: String,
    pub code: Option<String>,
    pub redirect_uri: Option<String>,
    pub client_id: Option<String>,
    pub client_secret: Option<String>,
    pub code_verifier: Option<String>,
    pub refresh_token: Option<String>,
}
```

`application/x-www-form-urlencoded` body for `POST /oidc/token`.

**Fields**

- `grant_type`: Grant: `authorization_code` or `refresh_token`; anything else is 400.
- `code`: Authorization code from the redirect (`authorization_code` grant).
- `redirect_uri`: Must match the URI bound to the consumed authorization code.
- `client_id`: Client id; required for code exchange, optional (but checked) on refresh.
- `client_secret`: Client secret for confidential clients (`client_secret_post`).
- `code_verifier`: PKCE verifier; SHA-256 must match the stored challenge.
- `refresh_token`: Refresh token to use (`refresh_token` grant). It works once: the answer
  carries the one that replaces it.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### UserinfoResponse

```rust
pub struct UserinfoResponse {
    pub sub: String,
    pub name: Option<String>,
    pub preferred_username: Option<String>,
    pub email: Option<String>,
    pub email_verified: Option<bool>,
}
```

Standard OIDC claims for `GET /oidc/userinfo`, limited to the token's scopes.

**Fields**

- `sub`: Subject: the Bookclerk `users.id` as a string.
- `name`: Display name (`profile` scope), when the user has one.
- `preferred_username`: Login name (`profile` scope), when the user has one.
- `email`: Email (`email` scope), when the user has one.
- `email_verified`: Always `true` when `email` is present: Bookclerk trusts the address the Owner recorded.

#### UserinfoResponse::for_user

```rust
pub fn for_user(sub: String, user: &UserRecord, scope: &str) -> Self
```

Builds the claims `scope` allows for `user`, the same set for the ID token and userinfo.

`profile` adds the display and login names when the user has them;
`email` adds a non-blank email with `email_verified: true`. Claims
the user lacks are omitted rather than sent as `null`.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### RevokeForm

```rust
pub struct RevokeForm {
    pub token: String,
    pub token_type_hint: Option<String>,
}
```

Form body for `POST /oidc/revoke` (RFC 7009-style refresh-token revoke).

**Fields**

- `token`: Token to revoke; treated as a refresh token (hashed before lookup). Its whole grant ends.
- `token_type_hint`: Optional hint ignored; this server only stores refresh tokens.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### OidcClientView

```rust
pub struct OidcClientView {
    pub client_id: String,
    pub name: Option<String>,
    pub redirect_uris: Vec<String>,
    pub confidential: bool,
    pub issue_refresh_token: bool,
    pub allowed_scopes: Vec<String>,
    pub has_secret: bool,
    pub enabled: bool,
    pub plugin_id: Option<String>,
    pub client_secret: Option<String>,
}
```

A Bookclerk-as-IdP client as operators see it; the secret appears only when freshly minted.

**Fields**

- `client_id`: Public client id used at the authorize and token endpoints.
- `name`: Operator-facing display name.
- `redirect_uris`: Allowed OAuth redirect URIs.
- `confidential`: Whether the client authenticates with a secret (otherwise it is a public PKCE client).
- `issue_refresh_token`: Whether token responses include a refresh token.
- `allowed_scopes`: Scopes the client may be granted.
- `has_secret`: Same as `confidential`: a secret hash is stored.
- `enabled`: Whether the authorize and token endpoints accept this client.
- `plugin_id`: Plugin that provides this client, or `null` for an operator-created one.
- `client_secret`: The new secret, shown once after create, rotate-secret, or a PUT that makes a public client confidential; never stored in clear.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### OidcClientsResponse

```rust
pub struct OidcClientsResponse {
    pub clients: Vec<OidcClientView>,
}
```

JSON body for `GET /api/auth/oidc/clients`.

**Fields**

- `clients`: Every registered client, without secrets.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

## Functions

### sync_plugin_oidc_clients

```rust
pub async fn sync_plugin_oidc_clients(state: &AppState) -> Result<()>
```

Materialize plugin-owned OIDC clients from guest RPC and `plugin.toml`.

Used at startup and after config reload. New plugin clients start disabled;
existing rows keep their enable flag while redirects refresh from plugin
settings.

#### Errors

Returns the store error when reading or writing the library fails.

### redirect_uris_from_plugin_base

```rust
pub fn redirect_uris_from_plugin_base(base_url: &str, callback_path: &str) -> Vec<String>
```

Build `{origin}{callback_path}` from an operator-set plugin server URL.

Loopback hosts also register the usual `localhost` / `127.0.0.1` alias.

## Constants

### REFRESH_TTL_DAYS

```rust
pub const REFRESH_TTL_DAYS: i64 = 30;
```

Refresh-token lifetime in days, counted again from each use; only the
hash is stored.
