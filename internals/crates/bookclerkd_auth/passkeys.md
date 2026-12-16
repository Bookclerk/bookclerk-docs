# bookclerkd_auth::passkeys

WebAuthn passkeys for User login and Owner elevation.

Passkeys are the User-plane hatch when an upstream IdP is down. The Operator
token remains host break-glass and is never a passkey subject.

| Item | Kind | Summary |
| --- | --- | --- |
| [`PasskeyCreationOptions`](#passkeycreationoptions) | struct | WebAuthn creation options for `navigator.credentials.create()`, plus the challenge id for the finish step. |
| [`PasskeyRequestOptions`](#passkeyrequestoptions) | struct | WebAuthn request options for `navigator.credentials.get()`, plus the challenge id for the finish step. |
| [`PasskeysResponse`](#passkeysresponse) | struct | JSON body for `GET /api/auth/passkeys`. |
| [`PasskeySummary`](#passkeysummary) | struct | One stored passkey. |

## Structs

### PasskeyCreationOptions

```rust
pub struct PasskeyCreationOptions {
    pub challenge_id: String,
    pub public_key: Value,
}
```

WebAuthn creation options for `navigator.credentials.create()`, plus the challenge id for the finish step.

**Fields**

- `challenge_id`: Server-issued challenge id to send back with the attestation; consumed once, five-minute lifetime.
- `public_key`: The W3C `PublicKeyCredentialCreationOptions`, with binary fields base64url-encoded.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### PasskeyRequestOptions

```rust
pub struct PasskeyRequestOptions {
    pub challenge_id: String,
    pub public_key: Value,
    pub mediation: Option<String>,
}
```

WebAuthn request options for `navigator.credentials.get()`, plus the challenge id for the finish step.

**Fields**

- `challenge_id`: Server-issued challenge id to send back with the assertion; consumed once, five-minute lifetime.
- `public_key`: The W3C `PublicKeyCredentialRequestOptions`, with binary fields base64url-encoded.
- `mediation`: Credential mediation the daemon asks the browser for; absent unless
  conditional mediation was requested.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### PasskeysResponse

```rust
pub struct PasskeysResponse {
    pub passkeys: Vec<PasskeySummary>,
}
```

JSON body for `GET /api/auth/passkeys`.

**Fields**

- `passkeys`: The caller's passkeys, oldest first.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### PasskeySummary

```rust
pub struct PasskeySummary {
    pub id: i64,
    pub credential_id: String,
    pub name: String,
}
```

One stored passkey.

**Fields**

- `id`: Row id, for `DELETE /api/auth/passkeys/{id}`.
- `credential_id`: Base64url credential id the authenticator reports.
- `name`: Label chosen at registration (`Passkey` when none was given).

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`
