# bookclerkd_core::account_throttle

Failed sign-ins counted per account, whichever client they come from.

The per-client counts in [`OperatorAuthState`](auth.md#operatorauthstate)
stop one address from trying many passwords. They cannot stop guesses at
one account that are spread over many addresses, so each account also has
a count of its own for each step of signing in ([`SignInStep`](#signinstep)).

An account's lockout doubles each time it is reached again, up to
[`MAX_LOCKOUT`](#max_lockout), and the count is kept until a success or
[`QUIET_PERIOD`](#quiet_period) without a miss. Six-digit codes need that: at a fixed
lockout of a minute, someone who knows the password would find a valid
code within weeks.

A count anyone can add to is also a way to lock somebody out. A client
that has completed a sign-in to the account before therefore keeps a
count of its own, which strangers' misses do not touch.

Everything is in memory: a restart forgets the counts and the known
clients.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AccountAttempt`](#accountattempt) | struct | An admitted attempt. It is already counted as a miss: settle it as succeeded or withdrawn, or leave it counted. |
| [`SignInAccount`](#signinaccount) | enum | The account a sign-in attempt names. |
| [`SignInStep`](#signinstep) | enum | The step of signing in whose misses count together. |
| [`MAX_LOCKOUT`](#max_lockout) | constant | Longest an account stays locked, however often the lockout is reached (a longer configured first lockout is kept as it is). |
| [`QUIET_PERIOD`](#quiet_period) | constant | How long after its last miss an account's count is forgotten. |

## Structs

### AccountAttempt

```rust
pub struct AccountAttempt {
    /* private fields */
}
```

An admitted attempt. It is already counted as a miss: settle it as
succeeded or withdrawn, or leave it counted.

#### AccountAttempt::lockout

```rust
pub const fn lockout(&self) -> Option<Duration>
```

The lockout this attempt starts unless it succeeds or is withdrawn;
`None` below the cap.

Implements: `Debug`

## Enums

### SignInAccount

```rust
pub enum SignInAccount<'a> {
    User(i64),
    Unknown(&'a str),
    Integration { provider: &'a str, username: &'a str },
}
```

The account a sign-in attempt names.

**Variants**

- `User`: A first-party user, by `users.id`.
- `Unknown`: A login name or email nobody has, as typed. It is counted like a
  real account, so a lockout does not tell which names exist.
- `Integration`: An account of another system, checked by the integration for it. Only
  that system knows whether the account exists.
  - `provider`: The integration's id.
  - `username`: The name typed for the account.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### SignInStep

```rust
pub enum SignInStep {
    Password,
    PasswordByEmail,
    SecondFactor,
    ResetSecondFactor,
}
```

The step of signing in whose misses count together.

**Variants**

- `Password`: The password of a password sign-in by login name (or by the username
  of an integration, or a name nobody has).
- `PasswordByEmail`: The password of a password sign-in by email address. It is counted
  apart from [`Self::Password`](#signinstep), as two names nobody has are, so a
  lockout does not tell which address belongs to which login name.
- `SecondFactor`: The authenticator code that follows a right password.
- `ResetSecondFactor`: The code or recovery code that finishes a password reset. It is
  apart from [`Self::SecondFactor`](#signinstep) so that someone who knows the old
  password cannot keep the account's owner from resetting it.

#### SignInStep::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The step's name in the security audit log.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

## Constants

### MAX_LOCKOUT

```rust
pub const MAX_LOCKOUT: Duration = _;
```

Longest an account stays locked, however often the lockout is reached
(a longer configured first lockout is kept as it is).

### QUIET_PERIOD

```rust
pub const QUIET_PERIOD: Duration = _;
```

How long after its last miss an account's count is forgotten.
