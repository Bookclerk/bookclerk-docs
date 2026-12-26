# bookclerk_secrets::local_access

Who counts as being on this computer, and who may take a recovery copy.

Some answers are only for whoever is on the computer that holds the
library key: the daemon's proof of itself ([`crate::local_identity`](local_identity.md)), a
sign-in link, and a recovery copy of a key no password protects. A
connection from a loopback address is not enough, because a reverse proxy
on the same computer makes those for everybody, so the request's headers
count too ([`is_direct_loopback`](#is_direct_loopback)).

The rules read a request without any I/O, so the daemon, its tests and
the `local_access` fuzz target run the same code.

| Item | Kind | Summary |
| --- | --- | --- |
| [`RecoveryCopyRule`](#recoverycopyrule) | enum | What a caller has to show for a recovery copy of the library key, beside being the operator. |
| [`RecoveryCopyRefusal`](#recoverycopyrefusal) | enum | Why a caller may not have a recovery copy. |
| [`is_direct_loopback`](#is_direct_loopback) | function | Whether a request comes straight from a program on this computer, and not through a proxy on it. |
| [`constant_time_eq`](#constant_time_eq) | function | Length-checked XOR compare so secret checks do not leak via timing. |

## Enums

### RecoveryCopyRule

```rust
pub enum RecoveryCopyRule {
    Nothing,
    AuthPassword,
    ThisComputer,
}
```

What a caller has to show for a recovery copy of the library key, beside
being the operator.

**Variants**

- `Nothing`: Nothing: the caller is on the computer that holds the key.
- `AuthPassword`: The auth password that wraps `master.key`.
- `ThisComputer`: To be on the computer that holds the key; this caller is not.

#### RecoveryCopyRule::of

```rust
pub fn of(wrapped: bool, here: bool) -> Self
```

The rule for one caller.

##### Arguments

* `wrapped` - Whether the auth password wraps `master.key`.
* `here` - Whether the caller is on the computer that holds it.

#### RecoveryCopyRule::check

```rust
pub fn check(
    self,
    given: Option<&str>,
    in_use: Option<&str>,
) -> Result<(), RecoveryCopyRefusal>
```

Decides whether the caller may have the copy.

##### Arguments

* `given` - The auth password the caller sent, if any.
* `in_use` - The auth password in use, if there is one.

##### Errors

Why the caller may not. Without a password in use every password is
wrong.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### RecoveryCopyRefusal

```rust
pub enum RecoveryCopyRefusal {
    NotHere,
    PasswordMissing,
    PasswordWrong,
}
```

Why a caller may not have a recovery copy.

**Variants**

- `NotHere`: The caller is not on the computer that holds the key.
- `PasswordMissing`: The auth password is needed, and none was sent.
- `PasswordWrong`: The auth password that was sent is not the one in use.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### is_direct_loopback

```rust
pub fn is_direct_loopback<'a>(
    peer: SocketAddr,
    headers: impl IntoIterator<Item = (&'a str, &'a [u8])>,
) -> bool
```

Whether a request comes straight from a program on this computer, and not
through a proxy on it.

#### Arguments

* `peer` - The address the connection came from.
* `headers` - The request's header lines, as names and values.

#### Returns

True when the peer is a loopback address, no header is one a proxy adds
(`Forwarded`, `Via`, `X-Real-IP` or any `X-Forwarded-*`, whatever its
value), and the one `Host` names this computer.

### constant_time_eq

```rust
pub fn constant_time_eq(a: &[u8], b: &[u8]) -> bool
```

Length-checked XOR compare so secret checks do not leak via timing.
