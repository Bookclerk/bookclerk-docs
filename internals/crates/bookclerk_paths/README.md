# bookclerk_paths

Path resolution for programs that run in a jail.

A Windows AppContainer may not ask which drive a file is on, so
[`std::fs::canonicalize`](https://doc.rust-lang.org/stable/std/fs/fn.canonicalize.html) fails there for every path, readable or not.
[`canonicalize`](#canonicalize) works in and out of one. Hosts, helpers and native plugins
all check that a path stays in its folder this way, so they share it here;
plugins reach it as `bookclerk_plugin_sdk::canonicalize`.

This crate depends on no other Bookclerk crate.

## Functions

### canonicalize

```rust
pub fn canonicalize(path: &Path) -> Result<PathBuf>
```

[`std::fs::canonicalize`](https://doc.rust-lang.org/stable/std/fs/fn.canonicalize.html) that also works inside a Windows AppContainer.

On Windows, `canonicalize` asks the mount manager for the DOS drive letter
(`VOLUME_NAME_DOS`), which an AppContainer token may not query, so every
path fails with "Access is denied" even when the file is readable. The
fallback resolves the volume-relative final path from the open handle,
re-attaches the caller's drive, and accepts it only when it opens as the
very same file (volume serial + file index); otherwise the original error
stands. `GetFinalPathNameByHandleW` follows reparse points; a junction to
another volume yields a different identity and falls back to the original
error. Callers that later reopen the returned path by name (rather than by
the handle used here) still see the usual TOCTOU gap — this helper proves
identity at the moment of canonicalize, not at a later open.

#### Errors

Returns the [`std::fs::canonicalize`](https://doc.rust-lang.org/stable/std/fs/fn.canonicalize.html) error when the path cannot be
resolved (or, on Windows, cannot be proven identical by handle).
