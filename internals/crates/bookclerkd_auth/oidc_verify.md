# bookclerkd_auth::oidc_verify

ID token verification for the OIDC RP: fetches the provider's keys and hands
them to [`bookclerk_oidc`](../bookclerk_oidc/README.md), which holds everything that reads an answer.

## Re-exports

- [`bookclerk_oidc::*`](../bookclerk_oidc/README.md)

## Functions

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
