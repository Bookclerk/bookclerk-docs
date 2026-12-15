# bookclerkd_core::job_handler

The job context a handler runs under ([`JobExecCtx`](#jobexecctx)): its fence and
cooperative cancel token, and the versioned command ([`JobCommand`](#jobcommand)) a
[`JobTransport`](#jobtransport) runs. The in-process transport that dispatches to the
handlers stays in the daemon.

| Item | Kind | Summary |
| --- | --- | --- |
| [`JobTransport`](#jobtransport) | trait | Executes a validated `JobCommand`. |
| [`JobExecCtx`](#jobexecctx) | struct | Fence + cooperative cancel token handed to a handler. |
| [`JobCommand`](#jobcommand) | struct | Versioned command decoded from a durable job row. |
| [`JOB_COMMAND_VERSION`](#job_command_version) | constant | Current command envelope version the daemon's job transports accept. |

## Traits

### JobTransport

```rust
pub trait JobTransport: Send + Sync {
    fn execute(
        &self,
        cmd: JobCommand,
        ctx: JobExecCtx,
    ) -> impl Future<Output = Result<String>> + Send;
}
```

Executes a validated [`JobCommand`](#jobcommand).

#### JobTransport::execute

```rust
fn execute(
    &self,
    cmd: JobCommand,
    ctx: JobExecCtx,
) -> impl Future<Output = Result<String>> + Send
```

Runs `cmd` until it finishes or `ctx` is cancelled.

## Structs

### JobExecCtx

```rust
pub struct JobExecCtx {
    pub fence: JobFence,
    pub cancel: Arc<AtomicBool>,
    pub attempt_count: i64,
    pub dedup_key: String,
    pub lease_expires_at: Option<DateTime<Utc>>,
    pub checkpoint: Option<JobCheckpoint>,
    pub invocation_sequence: u32,
    pub host: Option<Arc<HostJobCtx>>,
    pub host_bindings: Option<Arc<HostJobBindings>>,
}
```

Fence + cooperative cancel token handed to a handler.

**Fields**

- `fence`: Lease identity the handler must use for progress and finalization.
- `cancel`: Set when the heartbeat loses the fence or the operator cancels.
- `attempt_count`: 1-based attempt counter from the claim that produced this fence.
- `dedup_key`: Durable dedup key; stable across reclaim of the same command.
- `lease_expires_at`: Lease expiry; used as the guest `deadlineUnixMs` hint.
- `checkpoint`: Checkpoint restored after a prior suspension, when present.
- `invocation_sequence`: Resume ordinal from the durable payload; distinct from [`Self::attempt_count`](#jobexecctx).
- `host`: Set when this daemon runs the job as a branch node for an owner
  library: the secrets the owner handed with it (opened with this
  node's box key, never written to disk) and token write-back under
  the owner's fence. `None` for the daemon's own jobs.
- `host_bindings`: Set with [`Self::host`]: what the owner plugin's guest is opened
  with on this host (`CONFIG`, `SECRETS` under the consented grant,
  and the job's store credentials).

#### JobExecCtx::is_cancelled

```rust
pub fn is_cancelled(&self) -> bool
```

True when the handler should stop after the current step.

#### JobExecCtx::request_cancel

```rust
pub fn request_cancel(&self)
```

Marks the handler cancelled (heartbeat loss or operator request).

Implements: `Clone`

### JobCommand

```rust
pub struct JobCommand {
    pub version: u32,
    pub kind: JobKind,
    pub payload: JobPayload,
}
```

Versioned command decoded from a durable job row.

**Fields**

- `version`: Envelope version (`JobPayload.v`).
- `kind`: Command kind.
- `payload`: Kind-specific filters.

#### JobCommand::from_record

```rust
pub fn from_record(job: &JobRecord) -> Result<Self>
```

Builds a command from a claimed row, rejecting unknown/invalid kinds.

##### Errors

Returns an error when the envelope version or kind cannot be executed.

#### JobCommand::from_parts

```rust
pub fn from_parts(kind: JobKind, payload: JobPayload) -> Result<Self>
```

Builds a command from a kind and payload (a job handed by an owner
library), rejecting unknown/invalid kinds.

##### Errors

Returns an error when the envelope version or kind cannot be executed.

## Constants

### JOB_COMMAND_VERSION

```rust
pub const JOB_COMMAND_VERSION: u32 = JOB_PAYLOAD_VERSION;
```

Current command envelope version the daemon's job transports accept.
