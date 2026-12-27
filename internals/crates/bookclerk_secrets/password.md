# bookclerk_secrets::password

Argon2id password hashing for first-party local login.

| Item | Kind | Summary |
| --- | --- | --- |
| [`NewPasswordProblem`](#newpasswordproblem) | enum | Why a password cannot be set. Displays as a sentence fragment for an error message; it never repeats the password. |
| [`check_new_password`](#check_new_password) | function | The rule every new password follows, whichever route sets it. |
| [`hash_password`](#hash_password) | function | Hash a plaintext password with Argon2id (PHC string). |
| [`verify_password`](#verify_password) | function | Verify a plaintext password against a stored PHC hash. |
| [`MIN_PASSWORD_CHARS`](#min_password_chars) | constant | Fewest characters a new password may have. |
| [`MAX_PASSWORD_BYTES`](#max_password_bytes) | constant | Most bytes a new password may have, so hashing one stays cheap. |

## Enums

### NewPasswordProblem

```rust
pub enum NewPasswordProblem {
    Blank,
    TooShort,
    TooLong,
}
```

Why a password cannot be set. Displays as a sentence fragment for an
error message; it never repeats the password.

**Variants**

- `Blank`: It is only spaces.
- `TooShort`: It has fewer than [`MIN_PASSWORD_CHARS`](#min_password_chars) characters.
- `TooLong`: It has more than [`MAX_PASSWORD_BYTES`](#max_password_bytes) bytes.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Functions

### check_new_password

```rust
pub fn check_new_password(password: &str) -> Result<(), NewPasswordProblem>
```

The rule every new password follows, whichever route sets it.

A password is used exactly as typed: spaces at its ends are part of it,
here and wherever it is checked.

#### Arguments

* `password` - The password as the person typed it.

#### Errors

The first rule it breaks.

### hash_password

```rust
pub fn hash_password(password: &str) -> Result<String>
```

Hash a plaintext password with Argon2id (PHC string).

#### Arguments

* `password` - Plaintext password; never logged or stored.

#### Returns

PHC-formatted Argon2id hash string for durable storage.

#### Errors

Returns [`LibraryError::Other`](error.md#keyerror) when hashing fails.

### verify_password

```rust
pub fn verify_password(password: &str, password_hash: &str) -> Result<bool>
```

Verify a plaintext password against a stored PHC hash.

#### Arguments

* `password` - Candidate plaintext password.
* `password_hash` - Stored Argon2id PHC string from [`hash_password`](#hash_password).

#### Returns

`Ok(true)` on match, `Ok(false)` on mismatch.

#### Errors

Returns [`LibraryError::Other`](error.md#keyerror) when the stored hash cannot be parsed.

## Constants

### MIN_PASSWORD_CHARS

```rust
pub const MIN_PASSWORD_CHARS: usize = 8;
```

Fewest characters a new password may have.

### MAX_PASSWORD_BYTES

```rust
pub const MAX_PASSWORD_BYTES: usize = 1024;
```

Most bytes a new password may have, so hashing one stays cheap.
