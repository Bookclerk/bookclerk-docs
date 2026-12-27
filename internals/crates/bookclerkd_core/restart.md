# bookclerkd_core::restart

A clean restart of the daemon on new bootstrap files.

Joining a library as a shared branch replaces this install's `[database]`,
`master.key` and `node-identity.json`. Those are read once at startup
(the database connection, the process DEK and the node id are fixed for
the life of the process), so the daemon does not hot-switch: [`request`](#request)
asks `main` to stop its listeners gracefully, as on SIGTERM, and `main`
then [`reexec`](#reexec)s the same binary with the same arguments and
environment. Nothing new goes on argv; the environment is the one the
operator started the daemon with, including the secrets the daemon took
out of it ([`bookclerk_config::hand_secrets_to_restart`](../bookclerk_config/README.md#hand_secrets_to_restart)).

On Unix the process image is replaced in place (same PID, so a
supervisor sees no exit). Elsewhere a new process is started and this one
exits; the new one retries binding until the old listeners are gone.

| Item | Kind | Summary |
| --- | --- | --- |
| [`request`](#request) | function | Asks the daemon to restart once in-flight requests finish. |
| [`is_requested`](#is_requested) | function | True once `request` was called. |
| [`requested`](#requested) | function | Completes when a restart is asked for. |
| [`reexec`](#reexec) | function | Starts this binary again with the same arguments and environment. |

## Functions

### request

```rust
pub fn request(reason: &'static str)
```

Asks the daemon to restart once in-flight requests finish.

### is_requested

```rust
pub fn is_requested() -> bool
```

True once [`request`](#request) was called.

### requested

```rust
pub async fn requested()
```

Completes when a restart is asked for.

### reexec

```rust
pub fn reexec() -> Result<()>
```

Starts this binary again with the same arguments and environment.

#### Errors

Returns the error when the binary cannot be found or started; on Unix a
successful call does not return.
