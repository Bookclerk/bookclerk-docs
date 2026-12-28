# bookclerk_secrets::secrets::secret_kind

Well-known `kind` values for the `encrypted_secrets` table.

Runtime credentials live here. Bootstrap credentials
(`BOOKCLERK_AUTH_PASSWORD`, `BOOKCLERK_DATABASE_POSTGRES_URL`) are
env-only and never stored in this
table. `BOOKCLERK_OPERATOR_TOKEN` may override the durable
[`OPERATOR_TOKEN`](#operator_token) row without writing it.

| Item | Kind | Summary |
| --- | --- | --- |
| [`SOURCE_AUTH`](#source_auth) | constant | Store / source OAuth credentials (Audible, Libro.fm, Chirp, GA). |
| [`S3`](#s3) | constant | S3 / object-storage credentials. |
| [`WIDEVINE`](#widevine) | constant | Widevine L3 CDM device blob of older installs. Nothing writes it now (an account's CDM is kept inside its `SOURCE_AUTH` credentials); revoking an account still deletes it. |
| [`OPERATOR_TOKEN`](#operator_token) | constant | Daemon HTTP operator API token (Bearer / GUI login). |
| [`OIDC_SIGNING_KEY`](#oidc_signing_key) | constant | The RSA key the daemon's own OIDC provider signs tokens with (PKCS#8; `name` = `default`). Made on first use; its public half is published at `GET /oidc/jwks`. |
| [`OIDC_CLIENT`](#oidc_client) | constant | OIDC/OAuth relying-party client secret (`name` = provider id). |
| [`TOTP`](#totp) | constant | User TOTP shared secret (`name` = `primary` or `pending`). |
| [`PLUGIN_INSTANCE`](#plugin_instance) | constant | Plugin-instance secret referenced by a `plugin_instance` config document. |
| [`LIBRARY_LINK`](#library_link) | constant | On a branch node: the private node keys of one owner-library link (`provider` = parent library id, `account_id` = this node's id there). |
| [`LIBRARY_JOIN`](#library_join) | constant | On a host joining a library: the PKCE verifier and node keys of one sign-in in progress (`provider` = parent library id, `account_id` = the pending join's state hash). Deleted when the join completes or expires. |
| [`LIBRARY_KEY`](#library_key) | constant | The library's own Ed25519 identity seed, which signs what it answers its branches (`provider` and `account_id` = the library's id). Made once; branches pin its public half, so it is never replaced. |
| [`CLERK_CARD`](#clerk_card) | constant | On a clerk: the library card of one library (`provider` = the library's id, `account_id` = the same). Deleted when the card is signed out. |
| [`PATRON_CARD`](#patron_card) | constant | On a branch: one patron's link to their account on a library this branch joined (`provider` = the library's id, `account_id` = the local user id, `account_type` = `user`). Deleted when the link is signed out. |
| [`WINDOW_SESSION`](#window_session) | constant | On a desktop branch: the portal session of the patron its window is signed in as (`provider` and `account_id` = this node's id, so branches sharing one database keep their own). Replaced at every launch and deleted when the window signs out. |

## Constants

### SOURCE_AUTH

```rust
pub const SOURCE_AUTH: &str = "source_auth";
```

Store / source OAuth credentials (Audible, Libro.fm, Chirp, GA).

### S3

```rust
pub const S3: &str = "s3";
```

S3 / object-storage credentials.

### WIDEVINE

```rust
pub const WIDEVINE: &str = "widevine";
```

Widevine L3 CDM device blob of older installs. Nothing writes it now
(an account's CDM is kept inside its [`SOURCE_AUTH`](#source_auth) credentials);
revoking an account still deletes it.

### OPERATOR_TOKEN

```rust
pub const OPERATOR_TOKEN: &str = "operator_token";
```

Daemon HTTP operator API token (Bearer / GUI login).

### OIDC_SIGNING_KEY

```rust
pub const OIDC_SIGNING_KEY: &str = "oidc_signing_key";
```

The RSA key the daemon's own OIDC provider signs tokens with
(PKCS#8; `name` = `default`). Made on first use; its public half is
published at `GET /oidc/jwks`.

### OIDC_CLIENT

```rust
pub const OIDC_CLIENT: &str = "oidc_client";
```

OIDC/OAuth relying-party client secret (`name` = provider id).

### TOTP

```rust
pub const TOTP: &str = "totp";
```

User TOTP shared secret (`name` = `primary` or `pending`).

### PLUGIN_INSTANCE

```rust
pub const PLUGIN_INSTANCE: &str = "plugin_instance";
```

Plugin-instance secret referenced by a `plugin_instance` config document.

Ciphertext stays in this table. The configuration document stores the
ref name only.

### LIBRARY_LINK

```rust
pub const LIBRARY_LINK: &str = "library_link";
```

On a branch node: the private node keys of one owner-library link
(`provider` = parent library id, `account_id` = this node's id there).

### LIBRARY_JOIN

```rust
pub const LIBRARY_JOIN: &str = "library_join";
```

On a host joining a library: the PKCE verifier and node keys of one
sign-in in progress (`provider` = parent library id, `account_id` =
the pending join's state hash). Deleted when the join completes or
expires.

### LIBRARY_KEY

```rust
pub const LIBRARY_KEY: &str = "library_key";
```

The library's own Ed25519 identity seed, which signs what it answers
its branches (`provider` and `account_id` = the library's id). Made
once; branches pin its public half, so it is never replaced.

### CLERK_CARD

```rust
pub const CLERK_CARD: &str = "clerk_card";
```

On a clerk: the library card of one library (`provider` = the
library's id, `account_id` = the same). Deleted when the card
is signed out.

### PATRON_CARD

```rust
pub const PATRON_CARD: &str = "patron_card";
```

On a branch: one patron's link to their account on a library this
branch joined (`provider` = the library's id, `account_id` = the
local user id, `account_type` = `user`). Deleted when the link is
signed out.

### WINDOW_SESSION

```rust
pub const WINDOW_SESSION: &str = "window_session";
```

On a desktop branch: the portal session of the patron its window is
signed in as (`provider` and `account_id` = this node's id, so
branches sharing one database keep their own). Replaced at every
launch and deleted when the window signs out.
