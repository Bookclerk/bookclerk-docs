# bookclerkd_auth::oidc_rp

OIDC/OAuth relying party (identity broker) for first-party User login.

Bookclerk remains the authorization server for Audiobookshelf. These routes
consume upstream IdPs, JIT/link Users, and mint portal sessions. The Operator
account is never an OAuth subject.

| Item | Kind | Summary |
| --- | --- | --- |
| [`OidcProvidersResponse`](#oidcprovidersresponse) | struct | JSON body for `GET /api/auth/oidc/providers`. |
| [`LinkedIdentitiesResponse`](#linkedidentitiesresponse) | struct | JSON body for `GET /api/auth/oidc/identities`. |
| [`LinkedIdentity`](#linkedidentity) | struct | One sign-in identity linked to a user. |

## Re-exports

- [`bookclerk_oidc::collect_role_claims`](../bookclerk_oidc/README.md#collect_role_claims)
- [`bookclerk_oidc::Endpoints`](../bookclerk_oidc/README.md#endpoints)

## Structs

### OidcProvidersResponse

```rust
pub struct OidcProvidersResponse {
    pub enabled: bool,
    pub providers: Vec<SigninOidcProvider>,
}
```

JSON body for `GET /api/auth/oidc/providers`.

**Fields**

- `enabled`: Whether the OIDC broker is switched on at all.
- `providers`: Providers enabled in configuration, in configuration order (empty while the broker is off).

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### LinkedIdentitiesResponse

```rust
pub struct LinkedIdentitiesResponse {
    pub identities: Vec<LinkedIdentity>,
}
```

JSON body for `GET /api/auth/oidc/identities`.

**Fields**

- `identities`: Every sign-in identity linked to the caller's user, the local one included.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### LinkedIdentity

```rust
pub struct LinkedIdentity {
    pub provider: String,
    pub external_user_id: String,
    pub label: Option<String>,
}
```

One sign-in identity linked to a user.

**Fields**

- `provider`: Identity-broker id (`local`, `oidc:google`, …).
- `external_user_id`: Provider-stable subject.
- `label`: Operator-facing label, when the provider supplied one.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`
