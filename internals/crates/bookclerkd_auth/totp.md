# bookclerkd_auth::totp

TOTP authenticator-app MFA for local password login.

Secrets are sealed in `encrypted_secrets` (`kind=totp`, `account_type=user`).
Passkey sign-in is a separate second factor and does not require TOTP.

| Item | Kind | Summary |
| --- | --- | --- |
| [`TotpStatus`](#totpstatus) | struct | JSON body for `GET /api/auth/totp`. |
| [`TotpEnrollment`](#totpenrollment) | struct | JSON body after TOTP enrollment began: what the authenticator app needs. |
| [`TotpEnrolled`](#totpenrolled) | struct | The answer to a confirmed TOTP enrollment. |
| [`MfaPolicy`](#mfapolicy) | struct | The host-wide second-factor policy. |
| [`TotpChallenge`](#totpchallenge) | struct | Password accepted, but an authenticator-app code is needed before a session is issued. |
| [`TotpChallengeDetails`](#totpchallengedetails) | struct | The pending second-factor step after a password login. |
| [`TOTP_PRIMARY`](#totp_primary) | constant | Confirmed authenticator secret name. |

## Structs

### TotpStatus

```rust
pub struct TotpStatus {
    pub enabled: bool,
}
```

JSON body for `GET /api/auth/totp`.

**Fields**

- `enabled`: Whether an authenticator app is confirmed for the caller.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### TotpEnrollment

```rust
pub struct TotpEnrollment {
    pub secret: String,
    pub otpauth_url: String,
    pub qr_svg: String,
}
```

JSON body after TOTP enrollment began: what the authenticator app needs.

**Fields**

- `secret`: Pending base32 secret, for typing into an app by hand.
- `otpauth_url`: `otpauth://` URL the QR code encodes.
- `qr_svg`: The QR code as an SVG document, ready to inline.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### TotpEnrolled

```rust
pub struct TotpEnrolled {
    pub ok: bool,
    pub recovery_codes: Option<Vec<String>>,
}
```

The answer to a confirmed TOTP enrollment.

**Fields**

- `ok`: Always `true`.
- `recovery_codes`: Ten single-use recovery codes, when this is the caller's first
  second factor; shown this once. Absent when the caller already had
  codes.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### MfaPolicy

```rust
pub struct MfaPolicy {
    pub require_second_factor: bool,
}
```

The host-wide second-factor policy.

**Fields**

- `require_second_factor`: Whether every password sign-in must be followed by a passkey or authenticator code.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### TotpChallenge

```rust
pub struct TotpChallenge {
    pub ok: bool,
    pub mfa: TotpChallengeDetails,
}
```

Password accepted, but an authenticator-app code is needed before a session is issued.

**Fields**

- `ok`: Always `true`: the password step succeeded.
- `mfa`: The second step the client must complete.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### TotpChallengeDetails

```rust
pub struct TotpChallengeDetails {
    pub method: &'static str,
    pub challenge_id: String,
}
```

The pending second-factor step after a password login.

**Fields**

- `method`: Always `totp`: finish with `POST /api/auth/totp/login`.
- `challenge_id`: Challenge to send with the code; expires after five minutes.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

## Constants

### TOTP_PRIMARY

```rust
pub const TOTP_PRIMARY: &str = "primary";
```

Confirmed authenticator secret name.
