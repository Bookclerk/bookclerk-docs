# bookclerkd_link::test_support

Test support shared with the daemon's router tests (the `test-support`
feature): the pause point and switch that `library_link::join` reads in
a test build. Never enabled by product builds.

| Item | Kind | Summary |
| --- | --- | --- |
| [`before_window_revision_check`](#before_window_revision_check) | function | Allows a test to change a card or edition after the response read its inventory. |
| [`WINDOW_READ`](#window_read) | static | Gate for a single request assembling a linked-window response. |
| [`ASSUME_DATABASE_GUESTS`](#assume_database_guests) | static | Tests have no database guests installed: treat the library's as present. |

## Functions

### before_window_revision_check

```rust
pub async fn before_window_revision_check()
```

Allows a test to change a card or edition after the response read its inventory.

## Statics

### WINDOW_READ

```rust
pub static WINDOW_READ: LocalKey<Arc<Barrier>>;
```

Gate for a single request assembling a linked-window response.

### ASSUME_DATABASE_GUESTS

```rust
pub static ASSUME_DATABASE_GUESTS: AtomicBool;
```

Tests have no database guests installed: treat the library's as present.
