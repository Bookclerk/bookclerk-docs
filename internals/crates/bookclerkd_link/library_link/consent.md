# bookclerkd_link::library_link::consent

Host consent for owner plugins, per library link (H-4 design, section 5;
step 8).

[`LinkSupervisor`](#linksupervisor) keeps one link's [`RemoteCatalog`](../../bookclerkd_core/remote_bindings.md#remotecatalog) current and tells
the host client which plugins it may claim jobs for:

- on every connection and on each `deployment.changed`,
  `install.changed`, `placement.changed` and `configuration.changed`
  wake it re-reads `deployments.list`, records what the owner asks to
  run (`remote_plugin_consents`, the owner's approved grant and the
  archive URL and digest for this host as the request), auto-approves a Bookclerk platform plugin only when this
  host's own provenance check says the owner's artifact is the bundled
  one, and evaluates consent;
- for each consented instance it materializes the version (an owner
  `blob:` archive comes over the signed artifact endpoint and is checked
  against its digest before it is stored; an `https:` archive is fetched
  by the materializer itself, only when its URL and digest are the ones
  this host's operator approved and its host (and every redirect
  hop's) is not local or private; `file:` URLs are refused) and reads the
  instance's `CONFIG` and `SECRETS` with `instance.config`;
- it reports each deployment as `materialized`, or `error` with the
  consent state (`awaiting_host_consent`, `awaiting_host_reapproval`,
  `invalid_grant`) or the failure as the detail;
- every [`CONSENT_POLL`](#consent_poll) and whenever [`notify_consent_changed`](#notify_consent_changed) is
  called (the API's approve and revoke) it re-reads the consent rows, so
  an approval or a revoke from the CLI takes effect without a wake.
  Losing consent cancels the plugin's held jobs and gives them back. A
  change notified while a refresh runs is not lost (it is a generation
  counter, not a one-shot wake-up), and a refresh re-reads the consent
  rows after its slow steps (fetch, `instance.config`) and before it
  publishes, so a revoke that lands mid-refresh is never overwritten by
  the state the refresh read when it started;
- a refresh that could not finish (the owner unreachable, or a consented
  instance whose archive or `instance.config` failed) is retried with
  backoff ([`RETRY_MIN`](#retry_min) doubling to [`RETRY_MAX`](#retry_max)) until it does, so a
  transient failure never leaves a consented plugin unclaimable;
- on the same poll and notification it reads the link's "Download for
  other members of *library*" setting and tells the client whose work
  to claim ([`bookclerk_node_proto::ClaimScope`](../../bookclerk_node_proto/README.md#claimscope));
- an operator's revoke is recorded and holds: a platform plugin is not
  approved automatically again until the operator approves it;
- a link that is gone or cannot be read claims nothing (fail closed).

The link's "Keep copies on this computer" setting does not change any
of this: a branch takes its library's work whether or not it keeps
copies of its person's books.

| Item | Kind | Summary |
| --- | --- | --- |
| [`LinkSupervisor`](#linksupervisor) | struct | Keeps one link's catalog and consented plugin set current. |
| [`notify_consent_changed`](#notify_consent_changed) | function | Tells every link supervisor in this process to re-read consent now. |
| [`platform_installs`](#platform_installs) | function | This host's platform-bundled plugins, by key: each one's payload digest and the grant this host gives it without asking (`bookclerk_plugin_host::consent_request` of its own manifest), whose budgets an owner's automatic approval may not exceed. |
| [`CONSENT_POLL`](#consent_poll) | constant | How often consent rows are re-read without a notification. |
| [`MAX_DEPLOYMENT_PAGES`](#max_deployment_pages) | constant | Most `deployments.list` pages one refresh reads (each up to a frame, so far more than any branch is deployed). |
| [`RETRY_MIN`](#retry_min) | constant | First delay before an unfinished refresh is retried. |
| [`RETRY_MAX`](#retry_max) | constant | Longest delay between retries of an unfinished refresh. |

## Structs

### LinkSupervisor

```rust
pub struct LinkSupervisor {
    pub library: LibraryStore,
    pub files_dir: PathBuf,
    pub handle: HostClientHandle,
    pub catalog: Arc<RemoteCatalog>,
    pub platform_installs: BTreeMap<String, LocalPlatformInstall>,
}
```

Keeps one link's catalog and consented plugin set current.

**Fields**

- `library`: This host's own database.
- `files_dir`: This host's files dir (the version cache lives under it).
- `handle`: The link's client.
- `catalog`: The link's catalog, shared with the job runner.
- `platform_installs`: This host's own platform-bundled plugins, by plugin key (from this
  host's provenance check): their payload digests and the grants (and
  so the budgets) this host gives them.

#### LinkSupervisor::run

```rust
pub async fn run(self, shutdown: Receiver<bool>)
```

Runs until `shutdown` turns true.

## Functions

### notify_consent_changed

```rust
pub fn notify_consent_changed()
```

Tells every link supervisor in this process to re-read consent now.

### platform_installs

```rust
pub fn platform_installs(config: &Config) -> BTreeMap<String, LocalPlatformInstall>
```

This host's platform-bundled plugins, by key: each one's payload digest
and the grant this host gives it without asking
([`bookclerk_plugin_host::consent_request`](../../bookclerk_plugin_host/README.md#consent_request) of its own manifest), whose
budgets an owner's automatic approval may not exceed.

## Constants

### CONSENT_POLL

```rust
pub const CONSENT_POLL: Duration = _;
```

How often consent rows are re-read without a notification.

### MAX_DEPLOYMENT_PAGES

```rust
pub const MAX_DEPLOYMENT_PAGES: usize = 256;
```

Most `deployments.list` pages one refresh reads (each up to a frame,
so far more than any branch is deployed).

### RETRY_MIN

```rust
pub const RETRY_MIN: Duration = CONSENT_POLL;
```

First delay before an unfinished refresh is retried.

### RETRY_MAX

```rust
pub const RETRY_MAX: Duration = _;
```

Longest delay between retries of an unfinished refresh.
