# bookclerkd_works::test_support

Test support shared with the daemon's router tests (the `test-support`
feature): pause points the tests use to interleave a request with a
write. Never enabled by product builds.

| Item | Kind | Summary |
| --- | --- | --- |
| [`after_browse_revision_read`](#after_browse_revision_read) | function | Lets a test commit a rename while a page is being assembled. |
| [`BROWSE_READ`](#browse_read) | static | Pauses just this request after its first revision read. |

## Functions

### after_browse_revision_read

```rust
pub async fn after_browse_revision_read()
```

Lets a test commit a rename while a page is being assembled.

## Statics

### BROWSE_READ

```rust
pub static BROWSE_READ: LocalKey<Arc<Barrier>>;
```

Pauses just this request after its first revision read.
