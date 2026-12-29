# bookclerkd

`bookclerkd` — long-running scan / acquire daemon with HTTP control plane.

The library holds the whole host. The `bookclerkd` binary runs it behind
the HTTP listeners ([`run`](#run)); the desktop window runs the same host and
hands it requests in-process, and serves the same listeners only while
this computer is a branch ([`embedded`](embedded/README.md)).

| Item | Kind | Summary |
| --- | --- | --- |
| [`Args`](#args) | struct | `bookclerkd` CLI flags (files dir, config path, listen overrides). |
| [`OpenApiVersion`](#openapiversion) | enum | Which OpenAPI version `--print-openapi` writes. |
| [`run_on_daemon_thread`](#run_on_daemon_thread) | function | Runs `run` on its own Tokio runtime, on a thread with `DAEMON_STACK_BYTES` of stack, and waits for it. |
| [`host_runtime`](#host_runtime) | function | How the Tokio runtime a host runs on is set up, for the daemon and for the desktop window's in-process host: every driver, workers with `DAEMON_STACK_BYTES` of stack, and at least two of them, also on a single core. `TOKIO_WORKER_THREADS` overrides their number. |
| [`run`](#run) | function | Runs the daemon behind its HTTP listeners until the process is asked to stop (Ctrl+C, SIGTERM) or to restart onto new bootstrap files. |
| [`DAEMON_STACK_BYTES`](#daemon_stack_bytes) | constant | Stack reserved for the thread that drives the daemon's start-up and listeners, in bytes (8 MiB, the Linux main-thread default). |

## Modules

- [`embedded`](embedded/README.md): The host embedded in a desktop window.

## Structs

### Args

```rust
pub struct Args {
    pub bookclerk_files: Option<PathBuf>,
    pub config: Option<PathBuf>,
    pub listen: Option<String>,
    pub print_openapi: Option<OpenApiVersion>,
}
```

`bookclerkd` CLI flags (files dir, config path, listen overrides).

**Fields**

- `bookclerk_files`: Bookclerk files directory.
- `config`: Path to config.toml.
- `listen`: Override HTTP listen address(es), comma-separated
  (`127.0.0.1:8787,[::1]:8787`).
- `print_openapi`: Print the HTTP API's OpenAPI document (JSON) to stdout and exit,
  without reading any configuration. `3.1` (the default) is the
  document the daemon serves at `/api/openapi.json`; `3.0` is the same
  API restated for tools that only read OpenAPI 3.0.

Implements: `Args`, `CommandFactory`, `Debug`, `FromArgMatches`, `Parser`

## Enums

### OpenApiVersion

```rust
pub enum OpenApiVersion {
    V31,
    V30,
}
```

Which OpenAPI version `--print-openapi` writes.

**Variants**

- `V31`: OpenAPI 3.1, the document the daemon serves at `/api/openapi.json`.
- `V30`: OpenAPI 3.0.3, served at `/api/openapi-3.0.json`.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`, `ValueEnum`

## Functions

### run_on_daemon_thread

```rust
pub fn run_on_daemon_thread(args: Args) -> Result<()>
```

Runs [`run`](#run) on its own Tokio runtime, on a thread with
[`DAEMON_STACK_BYTES`](#daemon_stack_bytes) of stack, and waits for it.

The binary calls this instead of running the daemon on the process main
thread, whose stack size differs by OS. The runtime's worker threads get
the same stack: an unoptimized build's acquire job (the job worker
through the source pipeline into a database read) needs more than
Tokio's default 2 MiB of poll frames, and a debug daemon aborted with a
stack overflow when it stored a download.

The runtime is set up by [`host_runtime`](#host_runtime).

#### Arguments

* `args` - The parsed command line.

#### Errors

Returns an error when the daemon thread or its runtime cannot start, and
otherwise the daemon's own error (see [`run`](#run)).

#### Panics

Resumes a panic raised on the daemon thread.

### host_runtime

```rust
pub fn host_runtime() -> Builder
```

How the Tokio runtime a host runs on is set up, for the daemon and for the
desktop window's in-process host: every driver, workers with
[`DAEMON_STACK_BYTES`](#daemon_stack_bytes) of stack, and at least two of them, also on a
single core. `TOKIO_WORKER_THREADS` overrides their number.

### run

```rust
pub async fn run(args: Args) -> Result<()>
```

Runs the daemon behind its HTTP listeners until the process is asked to
stop (Ctrl+C, SIGTERM) or to restart onto new bootstrap files.

#### Arguments

* `args` - The parsed command line.

#### Errors

Returns an error when the configuration cannot be loaded, the host cannot
start (the control plane, an interrupted shared branch join, operator auth),
`daemon.listen` is invalid, or a restart cannot re-exec the binary.

## Constants

### DAEMON_STACK_BYTES

```rust
pub const DAEMON_STACK_BYTES: usize = _;
```

Stack reserved for the thread that drives the daemon's start-up and
listeners, in bytes (8 MiB, the Linux main-thread default).

Windows gives the process main thread 1 MiB. An unoptimized build's
start-up path (`start_host` through the first deployment reconcile and a
guest spawn) needs about 900 KiB of poll frames, so a debug daemon
overflowed there before it bound a listener.
