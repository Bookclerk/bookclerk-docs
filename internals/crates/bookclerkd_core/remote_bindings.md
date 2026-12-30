# bookclerkd_core::remote_bindings

What a branch node knows of the instances a library deployed to
it, and the bindings a handed job runs with (H-4 design, step 8).

[`RemoteCatalog`](#remotecatalog) is per link and in memory only: `super::consent`
fills it from `deployments.list` and `instance.config` and re-evaluates
each entry's host consent. [`host_job_bindings`](#host_job_bindings) turns one catalog
entry plus the secrets the owner handed with a job into what the guest
is opened with: `CONFIG`, `SECRETS` (only when the consented grant
carries the `secrets` binding) and the job's store credentials. Nothing
here is written to disk, and every type holding secret bytes redacts
its `Debug` and zeroizes on drop.

| Item | Kind | Summary |
| --- | --- | --- |
| [`RemoteInstanceConfig`](#remoteinstanceconfig) | struct | An instance's `CONFIG` and `SECRETS` as the owner served them. |
| [`RemoteInstanceEntry`](#remoteinstanceentry) | struct | One instance an owner deployed to this host. |
| [`RemoteCatalog`](#remotecatalog) | struct | The instances one library deployed to this host, by instance id. |
| [`HostJobBindings`](#hostjobbindings) | struct | What one handed job's guest is opened with. |
| [`host_job_bindings`](#host_job_bindings) | function | Builds the bindings a handed job's guest is opened with, failing closed when its instance is not deployed here, not consented, or not fetched. |
| [`INSTANCE_UNAVAILABLE`](#instance_unavailable) | constant | Error kind for a handed job whose instance this host cannot open. |

## Structs

### RemoteInstanceConfig

```rust
pub struct RemoteInstanceConfig {
    pub revision: i64,
    pub config: Value,
    pub secrets: Option<Arc<SecretValue>>,
    pub secrets_withheld: bool,
}
```

An instance's `CONFIG` and `SECRETS` as the owner served them.

**Fields**

- `revision`: Instance document revision.
- `config`: `CONFIG` (JSON object).
- `secrets`: `SECRETS` (JSON object bytes), opened with this node's box key;
  `None` when the instance has none or the owner withheld them.
- `secrets_withheld`: True when the owner withheld secrets this node is not trusted with.

Implements: `Clone`, `Debug`

### RemoteInstanceEntry

```rust
pub struct RemoteInstanceEntry {
    pub instance_id: String,
    pub plugin_key: String,
    pub default_instance: bool,
    pub consent: RemoteConsentState,
    pub root: Option<PathBuf>,
    pub version: Option<PluginVersion>,
    pub config: Option<RemoteInstanceConfig>,
    pub problem: Option<String>,
}
```

One instance an owner deployed to this host.

**Fields**

- `instance_id`: Owner plugin instance id.
- `plugin_key`: The instance's plugin key.
- `default_instance`: True for the plugin's default instance (unpinned jobs use it).
- `consent`: This host's consent to run it.
- `root`: Materialized plugin tree, once consented and fetched.
- `version`: The owner's version as materialized here, its grant the consented
  one; set with `root`.
- `config`: The instance's bindings, once consented and fetched.
- `problem`: Why it cannot run, when it cannot (observation detail).

#### RemoteInstanceEntry::is_ready

```rust
pub fn is_ready(&self) -> bool
```

True when a job may run on this entry: consented, materialized and
its bindings fetched.

Implements: `Clone`, `Debug`

### RemoteCatalog

```rust
pub struct RemoteCatalog {
    /* private fields */
}
```

The instances one library deployed to this host, by instance id.

#### RemoteCatalog::replace

```rust
pub fn replace(&self, entries: BTreeMap<String, RemoteInstanceEntry>)
```

Replaces every entry.

#### RemoteCatalog::entries

```rust
pub fn entries(&self) -> Vec<RemoteInstanceEntry>
```

Every entry.

#### RemoteCatalog::get

```rust
pub fn get(&self, instance_id: &str) -> Option<RemoteInstanceEntry>
```

One entry.

#### RemoteCatalog::set_consent

```rust
pub fn set_consent(&self, plugin_key: &str, consent: &RemoteConsentState) -> bool
```

Sets the consent of every entry of `plugin_key`; an entry that loses
consent, or whose consented grant changes, drops its fetched
bindings (and, on a grant change, its materialized tree), so its plugin is withdrawn (and held jobs given back)
until they are fetched again under the new grant. Answers whether
any entry changed from or to consented, or changed its grant.

#### RemoteCatalog::consented_keys

```rust
pub fn consented_keys(&self) -> BTreeSet<String>
```

Plugin keys whose every deployed instance here can run now: the
keys a host client may claim jobs for.

Per plugin, not per instance, on purpose: the claim filter the owner
applies is a set of plugin keys, and a handed job names its plugins,
not the instance it is pinned to. Admitting a plugin while one of
its instances is not ready would let a job pinned to that instance
be claimed and then fail ([`INSTANCE_UNAVAILABLE`](#instance_unavailable)
spends an attempt). Withholding the plugin instead gives jobs held
on its ready instances back unspent; they are claimed again once
every instance is ready (a consented instance that is not ready is
retried with backoff).

Implements: `Debug`, `Default`

### HostJobBindings

```rust
pub struct HostJobBindings {
    pub instance_id: String,
    pub plugin_key: String,
    pub grant: PluginGrant,
    pub root: PathBuf,
    pub version: PluginVersion,
    pub open: PreparedOpen,
    pub credentials: Vec<AccountCredential>,
    pub account_permissions: HandedPermissions,
}
```

What one handed job's guest is opened with.

**Fields**

- `instance_id`: Owner plugin instance id.
- `plugin_key`: The instance's plugin key.
- `grant`: The consented grant (the owner's grant narrowed by this host); the
  guest is spawned under exactly this grant.
- `root`: Materialized plugin tree.
- `version`: The version materialized at `root`.
- `open`: `CONFIG` and `SECRETS` for `PluginWorker.open`.
- `credentials`: Store credentials for the job's accounts, from the owner's handed
  secrets; empty without the `secrets` binding.
- `account_permissions`: The outside services each handed account's owner allows, by account
  id ([`bookclerk_node_proto::WorkJob::account_permissions`](../bookclerk_node_proto/README.md#workjob)).

Implements: `Debug`, `Drop`

## Functions

### host_job_bindings

```rust
pub fn host_job_bindings(
    catalog: &RemoteCatalog,
    ctx: &HostJobCtx,
) -> Result<HostJobBindings, HostJobError>
```

Builds the bindings a handed job's guest is opened with, failing closed
when its instance is not deployed here, not consented, or not fetched.

#### Errors

Returns [`AWAITING_HOST_CONSENT`](../bookclerk_node_client/README.md#awaiting_host_consent) when the instance is not consented and
[`INSTANCE_UNAVAILABLE`](#instance_unavailable) when it is unknown, unfetched, or ambiguous.

## Constants

### INSTANCE_UNAVAILABLE

```rust
pub const INSTANCE_UNAVAILABLE: &str = "instance_unavailable";
```

Error kind for a handed job whose instance this host cannot open.
