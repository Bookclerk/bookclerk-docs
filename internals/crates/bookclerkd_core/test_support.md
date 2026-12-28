# bookclerkd_core::test_support

Test support shared with the daemon crates' test suites (the
`test-support` feature): a bootstrapped daemon state without the
daemon's hooks, the lock that keeps the process data key stable, and a
portal session cookie. Never enabled by product builds.

| Item | Kind | Summary |
| --- | --- | --- |
| [`control_plane_test_state`](#control_plane_test_state) | function | In-memory daemon state for control-plane publication tests. |
| [`test_state`](#test_state) | function | A bootstrapped single-node library and its daemon state. |
| [`test_state_with`](#test_state_with) | function | `test_state` with `config_toml` as the daemon's `config.toml`. |
| [`process_dek_lock`](#process_dek_lock) | function | Install a process DEK when tests have not already configured one. |
| [`ensure_process_dek`](#ensure_process_dek) | function | Gives this process a master key when it has none. |
| [`portal_cookie_for`](#portal_cookie_for) | function | A portal session cookie (`name=value`) for the identity `external` of `provider`, as a sign-in through that provider would set it. |

## Functions

### control_plane_test_state

```rust
pub fn control_plane_test_state(store: LibraryStore, config: Config) -> AppState
```

In-memory daemon state for control-plane publication tests.

### test_state

```rust
pub async fn test_state(files: &TempDir) -> (Arc<AppState>, LibraryStore)
```

A bootstrapped single-node library and its daemon state.

### test_state_with

```rust
pub async fn test_state_with(
    files: &TempDir,
    config_toml: &str,
) -> (Arc<AppState>, LibraryStore)
```

[`test_state`](#test_state) with `config_toml` as the daemon's `config.toml`.

#### Panics

Panics when the test files directory or library cannot be set up.

### process_dek_lock

```rust
pub async fn process_dek_lock() -> MutexGuard<'static, ()>
```

Install a process DEK when tests have not already configured one.

Production hosts call [`bookclerk_library::configure_master_key_with`](../bookclerk_secrets/master_key.md#configure_master_key_with) at
startup. Claim redeem HMACs the portal session from that key so HTTP
retries reuse the same atomic operation id.

Holds the process DEK stable while a test derives claim fingerprints.

`oidc_rp` persist tests replace `master.key`; without this lock a redeem
retry can HMAC with a different DEK and get 400.

Bootstrapping the control plane replaces the process DEK too
(`align_library_root` installs the files dir's key), and so does a config
reload, which re-enrolls the node. Tests that do either hold this lock
for their whole run, or they can swap the key between another test's
seal and unseal.

### ensure_process_dek

```rust
pub fn ensure_process_dek()
```

Gives this process a master key when it has none.

Serialized: parallel harness setup must not race on creating/reading a
half-written `master.key` (CI saw `truncated` under `--test-threads>1`).

#### Panics

Panics when the key cannot be made; only test setup calls it.

### portal_cookie_for

```rust
pub async fn portal_cookie_for(
    library: &LibraryStore,
    provider: &str,
    external: &str,
) -> String
```

A portal session cookie (`name=value`) for the identity `external` of
`provider`, as a sign-in through that provider would set it.

#### Panics

When the identity does not exist or the session cannot be stored.
