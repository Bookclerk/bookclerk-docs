# bookclerk_secrets::error

The error type of the key and sealing code.

[`KeyError`](#keyerror) has exactly the variants of `bookclerk_library::LibraryError`
that this code produces, with the same messages, and the library converts
it variant for variant (`From<KeyError> for LibraryError`), so a failure
reads and classifies the same as before the code moved here. Inside this
crate it is also named [`LibraryError`](#keyerror) so the moved modules keep their
`crate::error::{LibraryError, Result}` imports.

| Item | Kind | Summary |
| --- | --- | --- |
| [`KeyError`](#keyerror) | enum | Failures from the master key, sealing, hashing and the database credential. |
| [`Result`](#result) | type alias | Result alias for `KeyError`. |

## Enums

### KeyError

```rust
pub enum KeyError {
    Config(ConfigError),
    Io(Error),
    Invalid(String),
    Other(Error),
}
```

Failures from the master key, sealing, hashing and the database credential.

Messages never carry key bytes, plaintext or passwords; they name the
file, format or step that failed.

**Variants**

- `Config`: Configuration load or validation failure.
- `Io`: Filesystem or other I/O failure.
- `Invalid`: The request or stored document failed validation.
- `Other`: Catch-all for otherwise unclassified failures.

Implements: `Debug`, `Display`, `Error`, `From<ConfigError>`, `From<Error>`

## Type aliases

### Result

```rust
pub type Result<T> = Result<T, KeyError>;
```

Result alias for [`KeyError`](#keyerror).
