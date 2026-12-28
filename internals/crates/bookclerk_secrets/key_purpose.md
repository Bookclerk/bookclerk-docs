# bookclerk_secrets::key_purpose

One key per use of the library key.

The data-encryption key (DEK) in `master.key` is a root: it is wrapped,
moved and fingerprinted, and everything else that needs a key derives its
own from it with [`MasterKey::subkey`](master_key.md#masterkeysubkey). A flaw or a leak in one use then
says nothing about the key another use runs on.

A subkey is HKDF-SHA256 (RFC 5869) of the DEK without a salt, with
`bookclerk/<purpose>/v1` as the info string. The DEK is 32 uniform bytes,
so HKDF needs no salt; the info string is what keeps the keys apart.

## Enums

### KeyPurpose

```rust
pub enum KeyPurpose {
    Sealing,
    ClaimSession,
    ClaimPassword,
    Unsubscribe,
    LocalIdentity,
    SignInThrottle,
}
```

What a key derived from the library key is for.

**Variants**

- `Sealing`: Sealing rows and files with XChaCha20-Poly1305.
- `ClaimSession`: Deriving the session a claim ticket redeems into.
- `ClaimPassword`: Fingerprinting an invitation's password for idempotent retries.
- `Unsubscribe`: Signing unsubscribe links.
- `LocalIdentity`: Proving to a program on this computer that the daemon on a loopback
  port is this library's (see [`crate::local_identity`](local_identity.md)).
- `SignInThrottle`: Hashing the client addresses and names the sign-in throttle stores
  (see [`crate::token_hash::sign_in_throttle_tag`](token_hash.md#sign_in_throttle_tag)).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`
