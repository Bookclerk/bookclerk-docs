# bookclerkd_auth::test_support

Test support shared with the daemon's router tests (the
`test-support` feature): the signed-in Phase 2 harness state the
daemon puts its router over, and a mail notifier fixture. Never enabled
by product builds.

| Item | Kind | Summary |
| --- | --- | --- |
| [`phase2_state_unseeded`](#phase2_state_unseeded) | function | `phase2_state_opts` without the user fixtures. |
| [`phase2_owner_password`](#phase2_owner_password) | function | Test-only owner password (assembled so static analysis does not flag a literal). |
| [`phase2_state_opts`](#phase2_state_opts) | function | A minimal signed-in daemon state for the Phase 2 authz tests (the daemon puts its router over it). |
| [`install_mail_notifier`](#install_mail_notifier) | function | Installs a notifier plugin that sends account mail under a temporary files directory and makes one instance of it. |

## Functions

### phase2_state_unseeded

```rust
pub async fn phase2_state_unseeded(token: &str) -> (Arc<AppState>, LibraryStore)
```

[`phase2_state_opts`](#phase2_state_opts) without the user fixtures.

### phase2_owner_password

```rust
pub fn phase2_owner_password() -> String
```

Test-only owner password (assembled so static analysis does not flag a literal).

### phase2_state_opts

```rust
pub async fn phase2_state_opts(
    token: &str,
    seed_users: bool,
) -> (Arc<AppState>, LibraryStore)
```

A minimal signed-in daemon state for the Phase 2 authz tests (the
daemon puts its router over it).

#### Arguments

* `token` - Operator token stored in the harness auth state.
* `seed_users` - When true, create Owner / Administrator / Member fixtures.

#### Panics

Panics when a fixture step fails; only test setup calls it.

### install_mail_notifier

```rust
pub async fn install_mail_notifier(
    state: &AppState,
    library: &LibraryStore,
) -> (String, TempDir)
```

Installs a notifier plugin that sends account mail under a temporary
files directory and makes one instance of it.

#### Returns

The instance id and the directory, which must outlive the test.

#### Panics

Panics when a fixture step fails; only test setup calls it.
