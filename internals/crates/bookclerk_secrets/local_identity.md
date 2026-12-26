# bookclerk_secrets::local_identity

How a local program knows it is talking to this library's daemon.

The daemon listens on a loopback port, and any program on the computer
can listen there instead while the daemon is stopped or bound elsewhere.
So before the CLI sends the operator token to a loopback address, it
sends a fresh random [`IdentityChallenge`](#identitychallenge), and only a daemon that holds
the same library key can answer it: the proof is an HMAC-SHA256, under
the key for [`KeyPurpose::LocalIdentity`](key_purpose.md#keypurpose), of the challenge, of the
address the daemon was reached at and of the node it runs as.

The address is what stops a program in the middle. One that listens on
`[::1]:8787` and passes the challenge on to the real daemon at
`127.0.0.1:8787` gets a proof for `127.0.0.1:8787`, which is not where
the CLI connected. The node stops one that passes it on to another
computer, where a node of the same library has the same key and the same
address.

Both sides are free of I/O here: the daemon parses a challenge and
proves, the CLI checks the answer's bytes. The `local_identity` fuzz
target drives both.

| Item | Kind | Summary |
| --- | --- | --- |
| [`IdentityChallenge`](#identitychallenge) | struct | Random bytes a caller asks the daemon to prove itself with, used once. |
| [`prove_local_identity`](#prove_local_identity) | function | The daemon's answer to a challenge. |
| [`is_local_identity`](#is_local_identity) | function | Whether an answer proves that this library's daemon sent it. |
| [`MAX_IDENTITY_ANSWER_BYTES`](#max_identity_answer_bytes) | constant | Longest answer the CLI reads from whatever listens on the port, in bytes. |

## Structs

### IdentityChallenge

```rust
pub struct IdentityChallenge(/* private */);
```

Random bytes a caller asks the daemon to prove itself with, used once.

#### IdentityChallenge::random

```rust
pub fn random() -> Self
```

A new challenge from the operating system's random source.

#### IdentityChallenge::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Reads a challenge as the daemon receives it.

##### Arguments

* `text` - The caller's text.

##### Returns

The challenge, or `None` unless the text is exactly 64 lowercase hex
digits.

#### IdentityChallenge::to_hex

```rust
pub fn to_hex(&self) -> String
```

The challenge as the 64 lowercase hex digits a request carries.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Functions

### prove_local_identity

```rust
pub fn prove_local_identity(
    key: &MasterKey,
    node_id: &str,
    challenge: &IdentityChallenge,
    local: SocketAddr,
) -> String
```

The daemon's answer to a challenge.

#### Arguments

* `key` - The library key.
* `node_id` - The node the daemon runs as (`node-identity.json`).
* `challenge` - What the caller sent.
* `local` - The daemon's own end of the connection the challenge came in
  on (the accepted socket's address, never the listener's).

#### Returns

The proof as 64 lowercase hex digits.

### is_local_identity

```rust
pub fn is_local_identity(
    key: &MasterKey,
    node_id: &str,
    challenge: &IdentityChallenge,
    dialled: SocketAddr,
    answer: &[u8],
) -> bool
```

Whether an answer proves that this library's daemon sent it.

#### Arguments

* `key` - The library key.
* `node_id` - This computer's node (`node-identity.json`).
* `challenge` - The challenge that was sent, never used before.
* `dialled` - The address the caller connected to.
* `answer` - The response body, from whatever listens there: JSON with
  the proof as `proof`.

#### Returns

`true` only for a body of at most [`MAX_IDENTITY_ANSWER_BYTES`](#max_identity_answer_bytes) that
holds the proof for this key, node, challenge and address. The comparison
takes the same time wherever the proof differs.

## Constants

### MAX_IDENTITY_ANSWER_BYTES

```rust
pub const MAX_IDENTITY_ANSWER_BYTES: usize = 1024;
```

Longest answer the CLI reads from whatever listens on the port, in bytes.
