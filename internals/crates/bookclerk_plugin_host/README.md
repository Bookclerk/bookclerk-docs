# bookclerk_plugin_host

External plugin host for Bookclerk (`bookclerk-plugin-host`).

Discovers staged guests under `$BOOKCLERK_FILES_DIR/plugins/` and spawns
them over the Workers RPC ABI through the mandatory `bookclerk-workerd`
front door (`api_version = 3` Cap'n Proto on stdio).

Production hosts never link ordinary plugin implementation crates.
First-party storefronts (Audible, Libro.fm, …) are staged guests, the
same path third-party plugins use. Database adapters own physical
lowering behind the typed `databaseAdapter` capability (`openSession`,
`dropUnit`); production hosts do not link `bookclerk-plugin-database-*`
crates to perform product behavior.

External plugins are **untrusted** relative to the host: the host never
passes `library.db` / `master.key` / the files-dir root, clears
secret-bearing env on spawn, and mediates credentials + library upserts.
Operators must `bookclerk plugins approve` domains/bindings before enable;
the same covering grant is required again at every external spawn and at
privileged delivery points (`config` / `secrets` / `work_fs` / `oauth`).
Durable identity is provenance-qualified `PluginKey`;
the manifest `id` is a display / CLI alias.

Host binaries should depend on **this** crate for registration — not on
individual store crates.

## Guest SDK

Third-party Rust plugins should depend on [`bookclerk_plugin_sdk`](../../../plugins/sdk/rust/README.md), not this
crate. This host crate re-exports the protocol types for in-tree convenience.

See `docs/plugins/README.md`, `docs/adr/plugin-workers-rpc-workerd.md`, and
`docs/plugins/registry.md`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`OnDemandStatus`](#ondemandstatus) | trait | What the deployment reconciler reads from, and does to, any on-demand proxy. |
| [`BucketBackends`](#bucketbackends) | trait | Finds the storage backend of a destination deployed on this node. |
| [`DeploymentRuntime`](#deploymentruntime) | trait | Install health and spawn for one deployment row. |
| [`RefreshedCredentialSink`](#refreshedcredentialsink) | trait | Receives the credentials a guest refreshed while it used credentials an library handed with a job (`ScanPage.refreshedCredentials`, `PlainFetch.refreshedCredentials`), already checked against the ABI bounds. The daemon writes them back to the owner under the job's fence. |
| [`IngressHost`](#ingresshost) | trait | What the daemon supplies to run the library's ingress. |
| [`LibraryOrigin`](#libraryorigin) | trait | The library as the daemon serves it to a relay plugin: plain requests (`Origin::fetch`) and WebSocket upgrades (`LibraryOrigin::upgrade`). |
| [`LibraryServices`](#libraryservices) | trait | What the running host does for the `LIBRARY` and `DISCOVER` bindings. |
| [`SocketSink`](#socketsink) | trait | Where a plugin instance's socket events go: its guest's `socketHandler`. |
| [`BucketDestination`](#bucketdestination) | struct | One granted and mapped bucket binding. |
| [`BucketInstance`](#bucketinstance) | struct | A plugin instance as `bucket_cycle` sees it. |
| [`HostBuckets`](#hostbuckets) | struct | The bucket bindings one session hands its guest. |
| [`BucketTarget`](#buckettarget) | struct | Where the operator mapped one `[[buckets]]` binding: a storage destination and the prefix inside it the guest is confined to. |
| [`PendingStructural`](#pendingstructural) | struct | Newly requested capabilities awaiting operator consent: structural ones, and network destinations wider than the stored grant. |
| [`PluginGrant`](#plugingrant) | struct | One approved grant snapshot for a provenance-qualified plugin. |
| [`PluginGrantStore`](#plugingrantstore) | struct | On-disk grant store. |
| [`SettingNetworkOverlay`](#settingnetworkoverlay) | struct | Network destinations one spawn adds from approved network settings. |
| [`DbStream`](#dbstream) | struct | One open streamed reply from a database adapter. |
| [`AuthorizedLocalPackages`](#authorizedlocalpackages) | struct | Operator-placed archives keyed by canonical plugin key. |
| [`DeploymentCatalogSnapshot`](#deploymentcatalogsnapshot) | struct | Membership inputs observed while reconciling this node. Comparing two snapshots requires no second database or filesystem discovery pass. |
| [`DeploymentSpawn`](#deploymentspawn) | struct | Spawn request after config resolution. |
| [`LiveDeploymentRuntime`](#livedeploymentruntime) | struct | Production runtime: spawn through the existing host adapters and register the session on the live registry. |
| [`LocalPackage`](#localpackage) | struct | Local archive the reconciler may install when the ledger has no row. |
| [`DiscoveredPlugin`](#discoveredplugin) | struct | A discovered plugin ready to spawn. |
| [`DiscoveredTheme`](#discoveredtheme) | struct | A theme package in one of this host's plugin folders. |
| [`LinkStateDir`](#linkstatedir) | struct | The directory leaf that holds one joined library's plugin state: `link-` and 32 lowercase hex digits (128 bits of the SHA-256 of the library's id, as `PluginKey::fs_id` keeps). An owner picks its own library id, so the digest must be long enough that no library can search for an id that lands in another library's directory. |
| [`PluginNaming`](#pluginnaming) | struct | What an installed plugin calls itself. |
| [`EnrolledPlugin`](#enrolledplugin) | struct | One plugin after enrollment on this node. |
| [`EventOutbox`](#eventoutbox) | struct | Host-owned facts a session needs before it can hand a guest an `EVENTS` binding: the outbox store, the producer allowlist and what it may read. |
| [`EventReaders`](#eventreaders) | struct | What an `EVENTS` binding may read back from the outbox. |
| [`OutboxEventPublisher`](#outboxeventpublisher) | struct | `EventPublisher` server for one invocation: validates a guest `PluginEvent` and appends it to the library outbox. |
| [`DatabaseRegistry`](#databaseregistry) | struct | Long-lived external database plugin for the active `[database].plugin`. |
| [`DeployedDestination`](#deployeddestination) | struct | One deployed destination as acquire sees it. |
| [`DeployedIntake`](#deployedintake) | struct | One deployed drop folder as the intake runner sees it. |
| [`DestinationRegistry`](#destinationregistry) | struct | Long-lived external output plugins loaded at host startup. |
| [`DestinationSettings`](#destinationsettings) | struct | Key layout settings the host reads from a deployed destination's instance document: a storage plugin declares `prefix` and the naming overrides as `[[settings]]`, and acquire needs them to plan storage keys. |
| [`ExternalDatabase`](#externaldatabase) | struct | External database backend spawned for `[database].plugin`. |
| [`ExternalIntegration`](#externalintegration) | struct | External integration backed by a discovered plugin binary. |
| [`ExternalSource`](#externalsource) | struct | External content source backed by a discovered plugin binary. |
| [`HandedPass`](#handedpass) | struct | How one account's pass of a handed scan ended. |
| [`HandedScan`](#handedscan) | struct | What a scan with handed credentials found (`ExternalSource::scan_handed`). |
| [`LiveBindingUnits`](#livebindingunits) | struct | Where each plugin database binding lives on the active adapter, read from the live `plugin_databases` registry before a library restore replaces it. |
| [`PluginDatabases`](#plugindatabases) | struct | What opens a guest's approved `[[databases]]` when it starts. |
| [`RefreshLease`](#refreshlease) | struct | The right to refresh one account's sign-in, held from reading it until the renewed one is stored. |
| [`HostControlPlane`](#hostcontrolplane) | struct | Open control plane for this process. |
| [`NodeEnrollment`](#nodeenrollment) | struct | Result of `enroll_node`: the bootstrap half of a host control plane. |
| [`PresentDeployment`](#presentdeployment) | struct | A deployment the database wants present on this node, joined with the instance row and the local install it will run. |
| [`HostGrants`](#hostgrants) | struct | The approved host values one plugin may read, and where they come from. |
| [`ProtectedPaths`](#protectedpaths) | struct | The folders no plugin may reach on this host, resolved once. |
| [`BrokeredOrigin`](#brokeredorigin) | struct | The `ORIGIN` binding a relay plugin's session hands out: the library, with accepted upgrades made sockets of the instance's broker. |
| [`AddedVersion`](#addedversion) | struct | What `add_package_version` recorded. |
| [`InstallRequest`](#installrequest) | struct | An operator's `install`: what `bookclerk plugins install` and `POST /api/config/plugin-versions` both install. |
| [`InstalledVersion`](#installedversion) | struct | What `install_version` did. |
| [`VersionRequest`](#versionrequest) | struct | One package to install. |
| [`PreparedOpen`](#preparedopen) | struct | Bindings passed to `PluginWorker.open`, plus the spawn config table. |
| [`KvNamespaces`](#kvnamespaces) | struct | Host-owned facts a session needs before it can hand a guest its KV bindings: the library store plus the granted rows. |
| [`LibraryKvNamespace`](#librarykvnamespace) | struct | `KvNamespace` server for one `(plugin_key, namespace)` on the library. |
| [`PluginDownload`](#plugindownload) | struct | A download a plugin asks for, once the library found the book. |
| [`ModelDelivery`](#modeldelivery) | struct | Downloads and tracks the models of this node's model plugins. |
| [`ModelStatus`](#modelstatus) | struct | One offered model and where it stands on this node. |
| [`ModelWant`](#modelwant) | struct | What one deployed model plugin should have, as the reconciler saw it at the last spawn. |
| [`PluginModels`](#pluginmodels) | struct | The models of one deployed model plugin on this node. |
| [`OnDemandIntegration`](#ondemandintegration) | struct | Integration registry entry that starts its guest on the first call and stops it after the idle timeout without calls. |
| [`OnDemandSource`](#ondemandsource) | struct | Source registry entry that starts its storefront guest on the first call and stops it after the idle timeout without calls. |
| [`HeldSession`](#heldsession) | struct | A guest session lent to a caller, with the hold that keeps an on-demand guest up. |
| [`OnDemandStorage`](#ondemandstorage) | struct | Destination registry entry that starts its storage guest on a call and stops it after the idle timeout without calls. |
| [`ProvisionToken`](#provisiontoken) | struct | A token the operator pasted for one guided setup run. `Debug` never prints it, and constructing one registers it with log redaction. |
| [`OutboxQueueProducer`](#outboxqueueproducer) | struct | `QueueProducer` server for one binding of one invocation: validates a guest `QueueSendMessage` and appends it to the library outbox. |
| [`QueueOutbox`](#queueoutbox) | struct | Host-owned facts a session needs before it can hand a guest its queue producer bindings: the outbox store plus the granted `(binding, queue)` pairs. |
| [`BookclerkPackageMetadata`](#bookclerkpackagemetadata) | struct | `[package.metadata.bookclerk]` published on crates.io. |
| [`PluginCatalogEntry`](#plugincatalogentry) | struct | One catalog hit from crates.io (or a curated index). |
| [`PluginCrateName`](#plugincratename) | struct | Parsed crates.io crate name for a Bookclerk plugin. |
| [`LocalPlatformInstall`](#localplatforminstall) | struct | This host's own platform-bundled install of a plugin, as its provenance check found it: what an owner's request for the same plugin is compared with before it is approved without asking. |
| [`RemoteNarrowing`](#remotenarrowing) | struct | What a host operator takes out of an owner plugin's request. |
| [`ExecutorIdentity`](#executoridentity) | struct | Expanded executor identity. Pooling is an optimization; correctness must not depend on a PID surviving. |
| [`PluginSession`](#pluginsession) | struct | Host-side plugin session (one jailed child + one vat thread). |
| [`PluginStorage`](#pluginstorage) | struct | `StorageBackend` over a plugin destination capability (streams, fail-closed scalars). |
| [`RpcBackupOps`](#rpcbackupops) | struct | Send-safe backup primitives over a vat-held adapter session (or its open txn). |
| [`SessionServices`](#sessionservices) | struct | Host services a session hands its guest as `Bindings` on every `PluginWorker.open`. |
| [`InstanceSettingStatuses`](#instancesettingstatuses) | struct | The network-setting statuses of one plugin instance. |
| [`SettingGrantStatus`](#settinggrantstatus) | struct | One network setting, the destination its value names, and its state. |
| [`BrokerSockets`](#brokersockets) | struct | The `SOCKETS` binding a guest session hands out: the instance's broker. |
| [`LocalSocket`](#localsocket) | struct | A WebSocket into the library that the host holds for a plugin instance: an `Origin.connect` the library accepted. |
| [`SocketBroker`](#socketbroker) | struct | The host's handle on one plugin instance's socket broker. |
| [`SpawnPlan`](#spawnplan) | struct | Everything the spawn path needs to start one guest. |
| [`WorkerdFrontDoor`](#workerdfrontdoor) | struct | Resolved `bookclerk-workerd` launcher and the pinned `workerd` beside it. |
| [`AvailableTheme`](#availabletheme) | struct | One theme package the library can choose. |
| [`HostWebhooks`](#hostwebhooks) | struct | The `WEBHOOKS` hook of one session: the library, the deployed instance and the approved rows. |
| [`WebhookEndpoint`](#webhookendpoint) | struct | What the public route needs to check a request for one webhook of an instance this node runs. |
| [`SpawnHealth`](#spawnhealth) | enum | Result of spawn plus the health RPC. |
| [`StateScope`](#statescope) | enum | Whose library a guest works for, which keeps one library's plugin state apart from another's on the same install. |
| [`PluginError`](#pluginerror) | enum | Failures from discovery, RPC, consent, or plugin adapters. |
| [`DestinationSession`](#destinationsession) | enum | A deployed destination's guest, as handed to a job that calls the guest's entrypoints directly. |
| [`MigrationPreviewError`](#migrationpreviewerror) | enum | Why a backend-migration preview did not count the source. |
| [`StorageRole`](#storagerole) | enum | What the host does with a deployed storage instance. |
| [`PathRefusal`](#pathrefusal) | enum | Why a path was refused. |
| [`OriginUpgrade`](#originupgrade) | enum | The library's answer to one WebSocket upgrade a relay plugin carries. |
| [`Activate`](#activate) | enum | When installing moves the active pointer. |
| [`ModelState`](#modelstate) | enum | Where one model stands on this node. |
| [`ProvisionRunError`](#provisionrunerror) | enum | Why a guided setup run did not produce something to store. |
| [`RemoteApprovalError`](#remoteapprovalerror) | enum | Why `approve_remote_request` refused, by cause, so a caller (the operator API) can tell "review again" from "fix the input" from "retry later". |
| [`RemoteConsentState`](#remoteconsentstate) | enum | How this host stands on one owner plugin's request. |
| [`LookupKind`](#lookupkind) | enum | What a catalog lookup asks a storefront, which decides the lanes it shares (`PluginSession::storefront_lookup`). |
| [`LocalInbound`](#localinbound) | enum | What the library's side of a `LocalSocket` delivers. |
| [`LocalOutbound`](#localoutbound) | enum | What the guest asks of the library's side of a `LocalSocket`. |
| [`SocketEvent`](#socketevent) | enum | What a socket delivered: a message, or its close. |
| [`GuestRuntimeKind`](#guestruntimekind) | enum | Process tree the jail will contain, as reported in `crate::ExecutorIdentity`. |
| [`SpawnTransport`](#spawntransport) | enum | Which transport a spawn uses to reach the guest. |
| [`set_web_app_origin`](#set_web_app_origin) | function | Sets the origin `env.PATRONS.linkUrl` builds its addresses on. |
| [`apply_grant_store`](#apply_grant_store) | function | Reconcile every live session against a loaded **persisted** grant store. |
| [`authority_revision`](#authority_revision) | function | Canonical SHA-256 of security-relevant **effective** authority. |
| [`fence_plugin_key`](#fence_plugin_key) | function | Fences every live session for `plugin_key` (grant/authority change). |
| [`fence_stale_grant_revisions`](#fence_stale_grant_revisions) | function | Fences live sessions whose **persisted** `crate::grant_revision` is not current. |
| [`fence_stale_sessions`](#fence_stale_sessions) | function | Fences live sessions for `plugin_key` whose revision is not `current_revision`. |
| [`is_fenced`](#is_fenced) | function | True when this cancel flag has been fenced. |
| [`live_session_count`](#live_session_count) | function | Sessions currently registered with the process-wide authority table. |
| [`notify_grants_changed`](#notify_grants_changed) | function | Wake the grant watcher in **this** process (same-process save / tests). |
| [`reconcile_grants_from_disk`](#reconcile_grants_from_disk) | function | Load `plugin-grants.json` and fence sessions that no longer match. |
| [`register_session`](#register_session) | function | Registers a live session and returns its cancel flag. |
| [`register_session_revisions`](#register_session_revisions) | function | Registers a live session with distinct persisted vs effective revisions. |
| [`register_session_with_shutdown`](#register_session_with_shutdown) | function | Registers a live session whose shutdown hook runs the instant it is fenced. |
| [`spawn_grant_watcher`](#spawn_grant_watcher) | function | Spawn the daemon grant watcher (fire-and-forget). |
| [`subscribe_grant_changes`](#subscribe_grant_changes) | function | Subscribes to applied changes, including grant files written by the CLI. |
| [`unregister_session`](#unregister_session) | function | Drops a previously registered cancel flag from the live set. |
| [`watch_grants_loop`](#watch_grants_loop) | function | Watch `plugin-grants.json` until the process exits. |
| [`bucket_cycle`](#bucket_cycle) | function | Finds a loop of bucket mappings that saving `approved` would complete. |
| [`install_bundled_platform_plugins`](#install_bundled_platform_plugins) | function | Installs bundled platform plugins from beside the running executable into the files directory. |
| [`active_processes_for`](#active_processes_for) | function | Absolute Spec `active_processes` from runtime overhead + extra budget. |
| [`ai_task_grant`](#ai_task_grant) | function | Grant token for running models of `task` through the `AI` binding. |
| [`bucket_grant`](#bucket_grant) | function | Grant token for the `[[buckets]]` binding `binding`. |
| [`consent_request`](#consent_request) | function | Build the consent request surface from a manifest and its PluginKey. |
| [`consent_request_alias`](#consent_request_alias) | function | Build the consent request surface from a manifest (alias only; tests). |
| [`consent_summary`](#consent_summary) | function | Human-readable consent lines for CLI/UI. |
| [`cores_to_percent`](#cores_to_percent) | function | Convert cores to Spec/config percent-of-one-core, rounded to 0.01 core. |
| [`cron_grant`](#cron_grant) | function | Grant token for firing the normalized cron schedule `cron`. |
| [`database_binding_name`](#database_binding_name) | function | The binding name when a grant entry is a named database binding. |
| [`effective_cpu_cores`](#effective_cpu_cores) | function | Clamp operator/manifest cores into `0.01..=``host_cpu_cores_max`. |
| [`effective_cpu_rate_percent`](#effective_cpu_rate_percent) | function | Resolved jail Spec CPU rate as percent of one logical CPU. |
| [`effective_disk_budget_bytes`](#effective_disk_budget_bytes) | function | Resolved disk budget in bytes for `data/` and `tmp/` checks. |
| [`effective_disk_mib`](#effective_disk_mib) | function | Resolved disk budget in MiB (default + host clamp). |
| [`effective_extra_processes`](#effective_extra_processes) | function | Clamp an operator/manifest extra-process budget (`0..=``PLUGIN_JAIL_EXTRA_PROCESSES_MAX`). |
| [`effective_grant`](#effective_grant) | function | Spawn/delivery grant: stored approval is authoritative, host-normalized. |
| [`effective_memory_mib`](#effective_memory_mib) | function | Resolved jail Spec memory ceiling in MiB. |
| [`format_cpu_cores`](#format_cpu_cores) | function | Format cores for operator-facing text (`0.80`). |
| [`grant_covers`](#grant_covers) | function | True when a stored grant is usable for enable/spawn of this PluginKey. |
| [`grant_has_binding`](#grant_has_binding) | function | True when `grant.bindings` contains `name` (case-insensitive). |
| [`grant_revision`](#grant_revision) | function | Canonical SHA-256 of a grant's security-relevant fields (not presentation). |
| [`grant_within_ceiling`](#grant_within_ceiling) | function | True when an existing grant stays within the manifest request surface. |
| [`granted_buckets`](#granted_buckets) | function | Approved `[[buckets]]` bindings on a grant, in name order. |
| [`granted_database_bindings`](#granted_database_bindings) | function | Consented database binding names on a grant, in manifest-set order. |
| [`granted_host_env`](#granted_host_env) | function | Approved `[capabilities.host_env]` names on a grant, in name order. |
| [`granted_host_files`](#granted_host_files) | function | Approved `[capabilities.host_files]` paths on a grant, in path order. |
| [`granted_jobs_from_manifest`](#granted_jobs_from_manifest) | function | Job trigger types declared by `[triggers].jobs`. |
| [`granted_media_hosts`](#granted_media_hosts) | function | Approved `[capabilities.media_hosts]` hosts on a grant, in name order. |
| [`granted_queue_consumers`](#granted_queue_consumers) | function | Consented queue consumer names on a grant. |
| [`granted_webhook_responders`](#granted_webhook_responders) | function | Approved `[[webhooks]]` rows the plugin answers itself, in name order. |
| [`granted_webhooks`](#granted_webhooks) | function | The `[[webhooks]]` rows of `manifest` that `grant` approves, in manifest order. The `WEBHOOKS` binding and the public route serve these and no others. |
| [`host_cpu_cores_max`](#host_cpu_cores_max) | function | Host max jail CPU in cores (`logical_cpus` as a 2 d.p. float). |
| [`host_cpu_rate_max`](#host_cpu_rate_max) | function | Host CPU rate ceiling in one-core percent units (`logical_cpus × 100`). |
| [`host_env_grant`](#host_env_grant) | function | Grant token for reading the `[capabilities.host_env]` name `name`. |
| [`host_file_grant`](#host_file_grant) | function | Grant token for reading the `[capabilities.host_files]` path `path`. |
| [`host_overlay_config_digest`](#host_overlay_config_digest) | function | SHA-256 of host config that participates in implied network overlays. |
| [`inject_workerd_grant_env`](#inject_workerd_grant_env) | function | Injects effective-grant overrides for `bookclerk-workerd` into a guest command. |
| [`is_platform_envelope`](#is_platform_envelope) | function | True when `grant` stays inside the platform installer envelope: only `config` / `work_fs` bindings, and no network beyond what the host's own table allows the platform plugin the grant names (`bookclerk_plugin_catalog::PlatformNetwork`). That is the request a Bookclerk platform plugin may receive without the operator being asked. |
| [`jail_process_overhead`](#jail_process_overhead) | function | Fixed payload occupancy for the launcher / primary guest tree. |
| [`kv_grant`](#kv_grant) | function | Grant token for the `[[kv_namespaces]]` binding `binding`. |
| [`media_host_grant`](#media_host_grant) | function | Grant token for the normalized `[capabilities.media_hosts]` host `host`. |
| [`missing_required_scopes`](#missing_required_scopes) | function | The scopes the plugin in `requested` cannot run without that `approved` does not cover, in scope order. |
| [`network_compatible`](#network_compatible) | function | Returns true when a stored network mode can satisfy a requested network mode. |
| [`node_logical_cpus`](#node_logical_cpus) | function | Logical CPUs visible to this process (at least 1). |
| [`notify_type_grant`](#notify_type_grant) | function | Grant token for raising notifications of the declared type `id`. |
| [`overlay_host_implied_network`](#overlay_host_implied_network) | function | Overlay TCP + CIDR implied by host configuration (not persisted). |
| [`pending_structural`](#pending_structural) | function | Structural capabilities the current manifest requests that the stored grant does not yet authorize. |
| [`percent_to_cores`](#percent_to_cores) | function | Convert Spec/config percent-of-one-core (100 = 1.00 core) to cores (2 d.p.). |
| [`queue_consumer_grant`](#queue_consumer_grant) | function | Grant token for consuming `queue`. |
| [`queue_producer_grant`](#queue_producer_grant) | function | Grant token for sending through the `[[queues.producers]]` binding `binding`. |
| [`reapprove_grant`](#reapprove_grant) | function | Re-approves the current request on top of a stored grant, keeping the operator's earlier answers. |
| [`reasked_scopes`](#reasked_scopes) | function | The scopes a new approval of `requested` grants when it says nothing about single scopes: all of them, except optional ones refused in `existing`. |
| [`reconcile_host_overlay_authority`](#reconcile_host_overlay_authority) | function | Recomputes effective overlay authority and fences sessions that no longer match. |
| [`refuse_scopes`](#refuse_scopes) | function | Takes scopes out of an approval of `requested`. |
| [`require_binding`](#require_binding) | function | Fail closed when a delivery site needs a binding the covering grant lacks. |
| [`require_grant`](#require_grant) | function | Require an operator grant before enable **or** every external spawn. |
| [`spawn_config_for_grant`](#spawn_config_for_grant) | function | Spawn `config` payload: non-empty settings only when the grant includes `config`. |
| [`spawn_grant`](#spawn_grant) | function | Resolve the covering grant for spawn: verified platform auto-grant, else `require_grant`. |
| [`validate_approved_grant`](#validate_approved_grant) | function | Validates and normalizes an operator-supplied grant against host hard caps. |
| [`validate_described_capabilities`](#validate_described_capabilities) | function | Reject `describe()` capability claims that exceed the manifest and the covering grant. |
| [`validate_described_config_options`](#validate_described_config_options) | function | Validates `describe().configOptions` against the manifest `[[settings]]`. |
| [`validate_described_media`](#validate_described_media) | function | Checks the `media` a guest's `describe()` returns against its manifest. |
| [`validated_bucket_targets`](#validated_bucket_targets) | function | Checks the operator's bucket targets against the approved bindings. |
| [`validated_host_file_targets`](#validated_host_file_targets) | function | Checks the operator's host file targets against the approved bindings. |
| [`webhook_grant`](#webhook_grant) | function | Grant token for receiving requests to the `[[webhooks]]` row `name`. |
| [`webhook_respond_grant`](#webhook_respond_grant) | function | Grant token for answering requests to the `[[webhooks]]` row `name`. |
| [`windows_session_active_processes`](#windows_session_active_processes) | function | Windows outer session Job active-process cap: baseline 5 plus `extra`. |
| [`search_crates_io`](#search_crates_io) | function | Search crates.io for Bookclerk plugins. |
| [`load_authorized_local_packages`](#load_authorized_local_packages) | function | Loads operator-placed archives under `$FILES_DIR/plugin-packages/<name>/`. |
| [`reconcile_deployment_catalog`](#reconcile_deployment_catalog) | function | Reconciles deployments and returns the inputs that determine event membership. |
| [`reconcile_local_deployments`](#reconcile_local_deployments) | function | Reconciles every present deployment for `node_id`. |
| [`build_acquire_destinations`](#build_acquire_destinations) | function | Build destination backends for acquire from the deployed output plugins. |
| [`build_storage_backend`](#build_storage_backend) | function | Build listing/storage backends from the deployed output plugins. |
| [`discover_plugins`](#discover_plugins) | function | Discover plugins under the configured search directories. |
| [`discover_themes`](#discover_themes) | function | Finds the theme packages under the configured search directories. |
| [`first_party_database_kind`](#first_party_database_kind) | function | First-party database adapter kind when provenance + PluginKey match. |
| [`identity_matches_occupancy`](#identity_matches_occupancy) | function | True when `plugin_key` / `alias` is the occupant named by `spec`. |
| [`installed_plugin_names`](#installed_plugin_names) | function | What the plugins in this host's plugin folders call themselves. |
| [`is_first_party_local_output`](#is_first_party_local_output) | function | True when this install is the verified Bookclerk local-filesystem destination. |
| [`is_first_party_local_output_key`](#is_first_party_local_output_key) | function | True when `key` names the Bookclerk local-filesystem destination. |
| [`occupancy_matches_alias`](#occupancy_matches_alias) | function | True when occupancy `spec` names the display alias (or kind token) `alias`. |
| [`occupancy_names_alias`](#occupancy_names_alias) | function | True when occupancy `spec` names `alias` among `discovered` installs. |
| [`occupancy_spec`](#occupancy_spec) | function | Config occupancy selector (`plugin = "…"`), or `alias` when the field is empty. |
| [`plugin_matches_occupancy`](#plugin_matches_occupancy) | function | True when `plugin` is the occupant named by `spec` (PluginKey or alias). |
| [`plugin_search_dirs`](#plugin_search_dirs) | function | Resolve search roots: `BOOKCLERK_PLUGIN_DIRS` then `$FILES_DIR/plugins`. |
| [`resolve_plugin_ref`](#resolve_plugin_ref) | function | Resolves `spec` to a discovered plugin. |
| [`resolve_plugin_slot`](#resolve_plugin_slot) | function | Resolves `spec` among `plugins` without treating a vacant slot as an error. |
| [`settings_table`](#settings_table) | function | Bootstrap connection settings for a database adapter from `config.toml`. |
| [`settings_table_for`](#settings_table_for) | function | `settings_table` for one explicit handler `family`. |
| [`stamp_occupancy_plugin_key`](#stamp_occupancy_plugin_key) | function | Records `plugin` as the `[database].plugin` occupant. |
| [`upgrade_unique_alias_occupancy`](#upgrade_unique_alias_occupancy) | function | Rewrites a unique `[database].plugin` alias to the canonical PluginKey. |
| [`enroll_local_plugins`](#enroll_local_plugins) | function | Enrolls every discovered plugin on `node_id`. |
| [`enroll_one`](#enroll_one) | function | Enrolls one discovered plugin. See the module docs for the steps. |
| [`has_covering_grant`](#has_covering_grant) | function | True when the operator already consented to this plugin, or it is a verified platform guest that grants itself on first spawn. |
| [`is_bootstrap_only`](#is_bootstrap_only) | function | True when the plugin is a database adapter and nothing else: those stay bootstrap (`[database]` in `config.toml`) in this phase. |
| [`granted_event_subscriptions`](#granted_event_subscriptions) | function | The catalog rows of a manifest's `[[events.consumers]]` that the approved scopes let through, each saying whether it may learn who its events are about. |
| [`without_identity`](#without_identity) | function | Removes who `event` is about: the payload keys that name someone, the account, and the correlation and causation ids, which can repeat them. |
| [`backup_adapter_id`](#backup_adapter_id) | function | Adapter id recorded on a backup (diagnostic; restore is capability-driven). |
| [`capture_live_binding_units`](#capture_live_binding_units) | function | Reads where each binding lives on `ext`'s adapter, before a library restore replaces the registry. |
| [`database_connect_bindings`](#database_connect_bindings) | function | Builds the `bookclerk_plugin_sdk::BindingValues` for the adapter's `PluginWorker.open` (then `databaseAdapter.openSession`). |
| [`export_registered_plugin_units`](#export_registered_plugin_units) | function | Exports every registered plugin-owned database binding as SeaORM sessions. |
| [`load_external_database`](#load_external_database) | function | Discover and spawn the external database plugin matching `[database].plugin`. |
| [`migrate_database_plugin`](#migrate_database_plugin) | function | Preview the source row counts without initializing a destination. |
| [`migrate_library_schema`](#migrate_library_schema) | function | Opens the active database guest without auto-apply and migrates to `target`. |
| [`open_library_store`](#open_library_store) | function | Open `bookclerk_library::LibraryStore` via the external database guest (required). |
| [`open_library_store_for_plugin`](#open_library_store_for_plugin) | function | Open the library for a specific `[database].plugin` id (ignoring the active config value). |
| [`restore_plugin_backup_units`](#restore_plugin_backup_units) | function | Restores plugin binding units onto the **current** adapter. |
| [`storage_role`](#storage_role) | function | Reads the role of the storage instance `plugin_instance_id`. |
| [`allow_credential_login`](#allow_credential_login) | function | `allow_credential_login` from the resolved `CONFIG`; absent means allowed. |
| [`enroll_node`](#enroll_node) | function | Bootstraps the control plane on an open library and enrolls every local plugin, without loading any guest. |
| [`open_host_control_plane`](#open_host_control_plane) | function | Opens the library database and the control plane for `config`. |
| [`open_host_control_plane_with_store`](#open_host_control_plane_with_store) | function | `open_host_control_plane` on a library that is already open. |
| [`refresh_present`](#refresh_present) | function | Loads an already-open host control plane's deployments again, for callers that changed desired state and want a fresh view without re-enrolling. |
| [`resolve_host_path`](#resolve_host_path) | function | The folder a `HostPath` names on this host, or `None` when it names a folder this operating system does not have (a Windows drive on Linux, `/` on Windows, a user folder that is not set up). |
| [`scratch_folders`](#scratch_folders) | function | Bookclerk's scratch folders: the default cache and wherever downloads are unpacked. No host file is read from them; unlike the state files, they may sit under a folder a plugin is handed, such as an output root that holds the download folder. |
| [`state_files`](#state_files) | function | Bookclerk's state where the configuration actually keeps it: the configuration file, the database with its SQLite sidecars, the search index and the log folder, which `PROTECTED_FILES_DIR_ENTRIES` covers only under their default names. |
| [`add_package_version`](#add_package_version) | function | Verifies `package`, records a `PluginVersion`, and moves the active pointer per `VersionRequest::activate`. |
| [`approve_version_request`](#approve_version_request) | function | The grant a new approval records on `version`: what its manifest requests, with the operator's earlier answers kept (`reapprove_grant`) and without the scopes they refuse now. |
| [`earlier_version_grant`](#earlier_version_grant) | function | The approval a new one of `version` follows: the version's own, or for a version nobody approved yet the newest among the plugin's other versions. |
| [`enroll_version`](#enroll_version) | function | Creates the default instance of a installed plugin with its schema defaults, as enrollment does for a host-local plugin. Idempotent. |
| [`grant_covers_version`](#grant_covers_version) | function | True when `grant` still covers everything `version` requests, so an update may carry an earlier approval forward. A widened request, or a new scope the version cannot run without, needs a fresh `plugins approve`. |
| [`host_artifact`](#host_artifact) | function | The version artifact this node runs. |
| [`install_plugin_key`](#install_plugin_key) | function | The plugin key an install installs under. |
| [`install_version`](#install_version) | function | Installs an operator's package as a version, carries an earlier approval forward when it still covers the new version (or approves when asked), and enrolls the plugin's default instance. |
| [`is_sha256_hex`](#is_sha256_hex) | function | True for a canonical SHA-256 digest: exactly 64 lowercase hex digits. |
| [`materialize_owner_version`](#materialize_owner_version) | function | `materialize_version` for a version a library deploys to this host: a `blob:` archive is read from the library as usual (the caller fetched it over the owner link and checked its digest), and any other URL is fetched only as an owner `https:` URL (`bookclerk_plugin_catalog::fetch_owner_artifact`: no `file:`, no local or private hosts, every redirect hop checked the same way). |
| [`materialize_version`](#materialize_version) | function | Makes the active version's tree available under `plugins/.versions/<payload digest>` and returns that path. |
| [`open_installed_plugin`](#open_installed_plugin) | function | Opens a materialized version tree as a spawnable plugin carrying the version's identity and consent grant. |
| [`packaged_theme`](#packaged_theme) | function | Reads and checks the theme of an unpacked theme package. |
| [`sweep_version_cache`](#sweep_version_cache) | function | Removes cached digests not in `keep` and older than `grace`, plus stale version staging directories. Returns how many entries were removed. |
| [`version_cache_path`](#version_cache_path) | function | Cached tree of one payload-root digest. |
| [`version_cache_root`](#version_cache_root) | function | Cache root: `<files_dir>/plugins/.versions`. |
| [`version_consent_request`](#version_consent_request) | function | Consent the version's manifest requests (what `plugins approve` shows). |
| [`version_grant`](#version_grant) | function | The consent grant recorded on `version`. |
| [`version_is_approved`](#version_is_approved) | function | Whether an operator has nothing left to approve on `version`: its consent is recorded, or it is a theme and asks for none. |
| [`version_runs_guest`](#version_runs_guest) | function | Whether `version` has a guest to run, and so capabilities to approve and an instance to configure. A theme has none. |
| [`configured_alias_occupants`](#configured_alias_occupants) | function | Occupancy (PluginKey, alias, path) under every configured discovery root. |
| [`install_from_manifest_with_configured_aliases`](#install_from_manifest_with_configured_aliases) | function | Catalog install after `reject_configured_alias_collision`. |
| [`install_local_archive_with_configured_aliases`](#install_local_archive_with_configured_aliases) | function | Local-archive install after `reject_configured_alias_collision`. |
| [`reject_configured_alias_collision`](#reject_configured_alias_collision) | function | Rejects installing `incoming_alias` when a different PluginKey already owns it anywhere in the configured discovery universe. |
| [`binding_grant_flags`](#binding_grant_flags) | function | `config` / `secrets` flags of the plugin's covering grant. |
| [`prepare_open_for_instance`](#prepare_open_for_instance) | function | Resolves open bindings for `instance_id` of `plugin`. |
| [`prepared_open_from_resolved`](#prepared_open_from_resolved) | function | Builds open bindings from a deployment's already resolved payloads. |
| [`guest_reservation`](#guest_reservation) | function | CPU and memory one guest may use at most on this host: its grant's ceilings after `[plugins.jail]`, the numbers its jail enforces. The library scheduler accounts host budgets against these. |
| [`host_confinement`](#host_confinement) | function | Describes the confinement this machine offers plugins, for diagnostics. |
| [`plugin_data_dir`](#plugin_data_dir) | function | The private directory a plugin keeps state in. |
| [`set_library_services`](#set_library_services) | function | Installs what the running host does for the `LIBRARY` and `DISCOVER` bindings. Until then the calls that need it answer `unavailable`. |
| [`activates_on_demand`](#activates_on_demand) | function | True when a deployment of `manifest` may sleep while idle and start on the next call. |
| [`storefront_activates_on_demand`](#storefront_activates_on_demand) | function | True when a storefront deployment of `manifest` may sleep while idle. |
| [`storage_activates_on_demand`](#storage_activates_on_demand) | function | True when a storage deployment of `manifest` may sleep while idle. |
| [`deprovision_instance`](#deprovision_instance) | function | Asks `plugin` to remove what its guided setup created for `instance_id`. |
| [`provision_instance`](#provision_instance) | function | Runs `plugin`'s guided setup for `instance_id` with `token`. |
| [`family_keyword`](#family_keyword) | function | Family-specific crates.io keyword (`bookclerk-source`, …). |
| [`host_target_triple`](#host_target_triple) | function | Host target triple used when selecting release assets. |
| [`validate_plugin_id`](#validate_plugin_id) | function | Validate plugin id segment used in crate names and `plugin.toml`. |
| [`approve_remote_request`](#approve_remote_request) | function | Approves the request recorded from `library_id` for `plugin_key`, exactly as it was reviewed: `reviewed_digest` must be the recorded request's digest (`bookclerk_control_plane::RemotePluginConsent::request_digest`, shown with the request), and the consent is that request minus `narrowing` (`remote_consent`). The write is a compare-and-swap on the recorded request, so a request that changed after it was read is refused rather than approved unseen. |
| [`narrow_remote_grant`](#narrow_remote_grant) | function | The grant a guest runs with: `requested ∩ consent`. |
| [`remembered_scope_denials`](#remembered_scope_denials) | function | The scopes `row`'s request asks for that this host turned down in its last approval of the plugin, for a caller that approves again without asking about each scope. One the plugin now needs is not among them, so its approval is asked for anew. |
| [`remote_consent`](#remote_consent) | function | The consent an operator gives to `requested` with `narrowing` applied. |
| [`remote_consent_state`](#remote_consent_state) | function | Evaluates a stored consent row's grants: the current request (`requested_json`), the request as reviewed and the consent (both `None` while unapproved). |
| [`remote_consent_view`](#remote_consent_view) | function | The one JSON view of a consent row, shared by the operator API and the CLI so both answer the same fields: the request (version, grant, the archive this host would fetch, and its `request_digest`), the approval (`approved_version`, `grant`, `approved_at`, `approved_by`), `revoked_at`, `updated_at`, the `state` (`remote_row_consent_state`), and `pending`, what the request asks for beyond the approval (`remote_row_changes`). A stored grant that does not parse shows as `null`. |
| [`remote_platform_auto_approval`](#remote_platform_auto_approval) | function | True when a platform plugin's request may be approved without asking: the key is a Bookclerk platform key, this host's own install of that key (`local`, from this host's provenance check) is platform-bundled with the same payload digest as the owner's artifact, the request stays inside the platform envelope (`crate::consent::is_platform_envelope`), and it asks for no larger budget (memory, disk, CPU, processes, workerd CPU time and subrequests) than this host gives its own install. A request with a larger budget waits for this host's operator. |
| [`remote_request_changes`](#remote_request_changes) | function | Operator-facing lines naming what `requested` asks for beyond `reviewed`. |
| [`remote_request_within`](#remote_request_within) | function | True when `requested` asks for nothing outside `reviewed`: the same plugin, every capability set a subset, network no wider (outbound only if reviewed outbound), undeclared redirects only if reviewed, and no larger budget. |
| [`remote_row_changes`](#remote_row_changes) | function | `remote_request_changes` for a stored consent row: what the owner's current request asks for beyond the request the operator approved. |
| [`remote_row_consent_state`](#remote_row_consent_state) | function | Evaluates a stored consent row: `remote_consent_state` over its grants, except that an approval of another archive (the owner changed the artifact URL or digest since the operator approved) needs approval again, whatever the grant. |
| [`plugin_instance_key`](#plugin_instance_key) | function | Isolation key: different accounts never share a plugin isolate. |
| [`apply_setting_destinations`](#apply_setting_destinations) | function | Adds every approved destination the instance's settings name to `grant`. |
| [`approve_setting_destinations`](#approve_setting_destinations) | function | The approved setting destinations after the operator answers the form. |
| [`destinations_in_use`](#destinations_in_use) | function | The destinations `rows` name, per setting key, for `approve_setting_destinations`'s `in_use`. |
| [`library_setting_statuses`](#library_setting_statuses) | function | Judges the network settings of every instance of a plugin in the library. |
| [`network_grant_binding`](#network_grant_binding) | function | The `NETWORK` binding a guest receives at `open`: the grant in effect (after `apply_setting_destinations` filled its setting overlay) and each network setting's destination and state. |
| [`network_settings`](#network_settings) | function | The settings of `manifest` that declare `network`, in declaration order. |
| [`setting_grant_statuses`](#setting_grant_statuses) | function | Derives the destination each network setting names in `settings`. |
| [`note_spawn_stage`](#note_spawn_stage) | function | Record one secret-free startup line. |
| [`purge_link_plugin_state`](#purge_link_plugin_state) | function | Deletes the plugin state this install kept for a library it no longer belongs to: `plugin-state/<link dir>/`, every plugin's `data`, `tmp` and session directories in it. |
| [`recent_spawn_diagnostics`](#recent_spawn_diagnostics) | function | Bounded startup log for the current process. |
| [`retry_abandoned_acl_journals`](#retry_abandoned_acl_journals) | function | Retry abandoned journals for every plugin under `files_dir/plugin-state`. |
| [`revoke_plugin_state_before_purge`](#revoke_plugin_state_before_purge) | function | Revoke this plugin's journal before `--purge-state` deletes the directory. |
| [`available_themes`](#available_themes) | function | Lists the themes the library can choose from, by name. |
| [`use_theme`](#use_theme) | function | Makes a listed theme the library's look. |
| [`stop_all_vats`](#stop_all_vats) | function | Stops every running plugin vat and waits for their teardown, plugins first and database adapters last. |
| [`set_webhook_public_origin`](#set_webhook_public_origin) | function | Sets the origin webhook URLs are built on. |
| [`webhook_public_origin`](#webhook_public_origin) | function | The origin webhook URLs are built on, when one is set. |
| [`SessionShutdown`](#sessionshutdown) | type alias | Shutdown hook invoked the moment a live session is fenced. |
| [`ErrorDetails`](#errordetails) | type alias | A guest error's structured detail object (`PluginError.details`). |
| [`Result`](#result) | type alias | Result alias for `PluginError`. |
| [`HandedPermissions`](#handedpermissions) | type alias | What the owner of each handed account allows, by account id. |
| [`GuestDatabaseFactory`](#guestdatabasefactory) | type alias | Send-safe constructor for a per-binding `bookclerk_plugin_sdk::GuestDatabase`. |
| [`SettingDestinationMap`](#settingdestinationmap) | type alias | Per setting key, the destinations a plugin's instances name now. |
| [`PATRON_LINK_PATH`](#patron_link_path) | constant | The page of the web app that asks a patron to confirm a link. The token follows as the address's fragment, which browsers never send, so it reaches neither this server's log nor a proxy's. |
| [`AI_BINDING_RUN_TIMEOUT`](#ai_binding_run_timeout) | constant | Longest one run through the `AI` binding may take. |
| [`AI_ITEMS_PER_MINUTE`](#ai_items_per_minute) | constant | Input items (texts for text embeddings, stretches of audio for speech to text) one plugin session may send through `AI` per minute. The budget refills continuously and allows a burst of the whole minute. Work over many items belongs in a job that the host runs against the model plugin itself. |
| [`GRANT_WATCH_INTERVAL`](#grant_watch_interval) | constant | How often the daemon re-reads `plugin-grants.json` when no in-process notify fires. |
| [`AI_TASK_BINDING_PREFIX`](#ai_task_binding_prefix) | constant | Grant `bindings` entry prefix for one `[ai].calls` task (`ai:<task>`, such as `ai:textEmbeddings`): the plugin may run models of that task through its `AI` binding. |
| [`BUCKET_BINDING_PREFIX`](#bucket_binding_prefix) | constant | Grant `bindings` entry prefix for one `[[buckets]]` binding (`bucket:<BINDING>`): the guest may read and write the objects under the prefix of the storage destination the operator mapped the binding to (`PluginGrant::bucket_targets`). |
| [`GRANTS_FILE`](#grants_file) | constant | Filename under `$BOOKCLERK_FILES_DIR` for persisted grants. |
| [`GRANT_SCHEMA_VERSION`](#grant_schema_version) | constant | Current persisted `PluginGrant` document version. |
| [`HOST_ENV_BINDING_PREFIX`](#host_env_binding_prefix) | constant | Grant `bindings` entry prefix for one `[capabilities.host_env]` name (`host_env:<NAME>`): the guest may read the host variable `BOOKCLERK_PLUGIN_<ID>__<NAME>` as `HOST_ENV.<NAME>`. |
| [`HOST_FILE_BINDING_PREFIX`](#host_file_binding_prefix) | constant | Grant `bindings` entry prefix for one `[capabilities.host_files]` path (`host_file:<path>`): the host reads that path for the guest's `HOST_FILES`. |
| [`KNOWN_HOST_BINDINGS`](#known_host_bindings) | constant | Host binding names operators may grant (widen or narrow). |
| [`KV_BINDING_PREFIX`](#kv_binding_prefix) | constant | Grant `bindings` entry prefix for one `[[kv_namespaces]]` row (`kv:<BINDING>`): the plugin may keep keys in that namespace. |
| [`MEDIA_HOST_BINDING_PREFIX`](#media_host_binding_prefix) | constant | Grant `bindings` entry prefix for one `[capabilities.media_hosts]` host (`media_host:<host>`): the plugin's replies may name covers, pictures and samples on that host. The plugin itself still cannot reach it. |
| [`NOTIFY_TYPE_BINDING_PREFIX`](#notify_type_binding_prefix) | constant | Grant `bindings` entry prefix for one `[[notifications.types]]` row (`notify:<type>`): the plugin may raise notifications of that type. |
| [`PENDING_HEADER`](#pending_header) | constant | First line of `PendingStructural::summary_lines` and `crate::remote_request_changes`. |
| [`PLUGIN_JAIL_ACTIVE_PROCESSES_MAX`](#plugin_jail_active_processes_max) | constant | Absolute OS jail PID ceiling (`overhead + extra`, inclusive). |
| [`PLUGIN_JAIL_CPU_CORES_DEFAULT`](#plugin_jail_cpu_cores_default) | constant | Default jail CPU as cores (`PLUGIN_JAIL_CPU_RATE_DEFAULT` / 100). |
| [`PLUGIN_JAIL_CPU_RATE_DEFAULT`](#plugin_jail_cpu_rate_default) | constant | Default jail Spec CPU rate percent for confined guests (one-core units). |
| [`PLUGIN_JAIL_CPU_RATE_MAX`](#plugin_jail_cpu_rate_max) | constant | Absolute ceiling used only when host CPU detection is unavailable in docs. |
| [`PLUGIN_JAIL_EXTRA_PROCESSES_DEFAULT`](#plugin_jail_extra_processes_default) | constant | Default **extra** processes/threads beyond launcher overhead. |
| [`PLUGIN_JAIL_EXTRA_PROCESSES_MAX`](#plugin_jail_extra_processes_max) | constant | Host hard cap for per-plugin extra process budget. |
| [`PLUGIN_JAIL_MEMORY_MIB_DEFAULT`](#plugin_jail_memory_mib_default) | constant | Default jail Spec memory ceiling (MiB) for confined guests. |
| [`PLUGIN_JAIL_MEMORY_MIB_MAX`](#plugin_jail_memory_mib_max) | constant | Host hard cap for per-plugin jail memory overrides (MiB). |
| [`PLUGIN_STATE_BUDGET_MIB_DEFAULT`](#plugin_state_budget_mib_default) | constant | Default per-plugin `data/` and `tmp/` disk budget (MiB each). |
| [`PLUGIN_STATE_BUDGET_MIB_MAX`](#plugin_state_budget_mib_max) | constant | Host hard cap for per-plugin disk budget overrides (MiB). |
| [`QUEUE_CONSUMER_BINDING_PREFIX`](#queue_consumer_binding_prefix) | constant | Grant `bindings` entry prefix for one `[[queues.consumers]]` row (`queue_consumer:<queue>`): the host may deliver that queue to the plugin. |
| [`QUEUE_PRODUCER_BINDING_PREFIX`](#queue_producer_binding_prefix) | constant | Grant `bindings` entry prefix for one `[[queues.producers]]` binding (`queue:<BINDING>`): the plugin may send through that `env` binding. |
| [`WEBHOOK_BINDING_PREFIX`](#webhook_binding_prefix) | constant | Grant `bindings` entry prefix for one `[[webhooks]]` row (`webhook:<name>`): the public route takes requests for that address, and the plugin may read them. |
| [`WEBHOOK_RESPOND_BINDING_PREFIX`](#webhook_respond_binding_prefix) | constant | Grant `bindings` entry prefix for one `[[webhooks]]` row with `respond = true` (`webhook_respond:<name>`): the plugin may answer the outside service that calls that address, not only learn of the call. |
| [`WINDOWS_SESSION_PROCESS_BASELINE`](#windows_session_process_baseline) | constant | Windows outer session Job processes before the granted extra budget. |
| [`WORKERD_GRANT_CPU_MS_ENV`](#workerd_grant_cpu_ms_env) | constant | Grant CPU budget (ms) for workerd logging / limit narrowing. |
| [`WORKERD_GRANT_DOMAINS_ENV`](#workerd_grant_domains_env) | constant | Comma-separated grant domain allowlist for workerd egress. |
| [`WORKERD_GRANT_NETWORK_MODE_ENV`](#workerd_grant_network_mode_env) | constant | Env keys consumed by `bookclerk-workerd` (`grant.rs`) at isolate start. |
| [`WORKERD_GRANT_POLICY_ENV`](#workerd_grant_policy_env) | constant | Canonical JSON `EgressPolicy` (preferred over piecemeal domain env vars). |
| [`WORKERD_GRANT_SUBREQUESTS_ENV`](#workerd_grant_subrequests_env) | constant | Grant subrequest budget injected into workerd `EGRESS_POLICY`. |
| [`AUTHORIZED_PACKAGE_DIR`](#authorized_package_dir) | constant | Directory under the files dir that holds operator-placed package archives. |
| [`INGRESS_HEALTH_INTERVAL`](#ingress_health_interval) | constant | How often a running ingress is asked whether it is serving. |
| [`VERSION_CACHE_DIR`](#version_cache_dir) | constant | Directory under `plugins/` holding materialized version trees. |
| [`VERSION_CACHE_GRACE`](#version_cache_grace) | constant | How long an unreferenced cached digest survives before the sweep. |
| [`MODELS_DIR`](#models_dir) | constant | Directory in a model plugin's data directory that holds one directory per installed model. |
| [`MODEL_SETTING_KEY`](#model_setting_key) | constant | Key of the instance setting that names the chosen model. |
| [`TRIGGER_IDLE_TIMEOUT`](#trigger_idle_timeout) | constant | How long a trigger-driven guest stays up after its last call returns. |
| [`STOREFRONT_IDLE_TIMEOUT`](#storefront_idle_timeout) | constant | How long a storefront stays up after its last call returns. |
| [`STORAGE_IDLE_TIMEOUT`](#storage_idle_timeout) | constant | How long a storage destination stays up after its last call returns. |
| [`PROVISION_TIMEOUT`](#provision_timeout) | constant | Longest a `provision` or `deprovision` call may take: creating cloud resources and minting a token are a handful of API calls. |
| [`CRATE_NAME_PREFIX`](#crate_name_prefix) | constant | Required crates.io name prefix: `bookclerk-plugin-{family}-{id}`. |
| [`PRODUCT_KEYWORD`](#product_keyword) | constant | Shared crates.io keyword (`bookclerk`) expected on published plugin crates. |
| [`REGISTRY_KEYWORD`](#registry_keyword) | constant | Keyword every published plugin crate should include. |
| [`HOST_SHARED_ACCOUNT`](#host_shared_account) | constant | Registry-loaded source/integration guests (not a user account). |
| [`OPERATOR_ACCOUNT`](#operator_account) | constant | Isolation key: different accounts never share a plugin isolate. |
| [`WORKERD_BIN_ENV`](#workerd_bin_env) | constant | Override for the pinned Cloudflare `workerd` binary, honoured by `bookclerk-workerd` and forwarded to it by the host. |
| [`WORKERD_LAUNCHER_ENV`](#workerd_launcher_env) | constant | Override for the `bookclerk-workerd` launcher path (tests / packaging). |
| [`TEST_CHANNEL_IDENT_ENV`](#test_channel_ident_env) | constant | Set to `1` or `true` in the host process to give each proxy a channel tag. |
| [`TEST_CHANNEL_TAG_FILE`](#test_channel_tag_file) | constant | Session-directory file holding the tag when `TEST_CHANNEL_IDENT_ENV` is set. |
| [`TEST_INJECT_EXTRA_ENDPOINT_ENV`](#test_inject_extra_endpoint_env) | constant | Host-process description of one extra endpoint to add to the guest handoff. |
| [`TEST_OBSERVE_EXTRA_ENDPOINT_ENV`](#test_observe_extra_endpoint_env) | constant | Host-process request to publish candidate-endpoint observation metadata. |
| [`ON_DEMAND_USER_POLL_INTERVAL`](#on_demand_user_poll_interval) | constant | How often the host polls a sleeping remote library for new users. |
| [`RESIDENT_USER_POLL_INTERVAL`](#resident_user_poll_interval) | constant | How often the host polls a resident remote library for new users. |

## Re-exports

- [`bookclerk_workerd::webhook_request`](../bookclerk_workerd/webhook_request.md)
- [`bookclerk_plugin_sdk::protocol`](../../../plugins/sdk/rust/protocol.md)
- [`bookclerk_plugin_sdk::methods`](../../../plugins/sdk/rust/methods.md)
- [`bookclerk_plugin_sdk::CatalogHit`](../bookclerk_plugin_abi_wire/generated.md#cataloghit)
- [`bookclerk_plugin_sdk::CliArg`](../bookclerk_plugin_abi_wire/generated.md#cliarg)
- [`bookclerk_plugin_sdk::CliArgKind`](../bookclerk_plugin_abi_wire/generated.md#cliargkind)
- [`bookclerk_plugin_sdk::CliArgSpec`](../bookclerk_plugin_abi_wire/generated.md#cliargspec)
- [`bookclerk_plugin_sdk::CliCommandSpec`](../bookclerk_plugin_abi_wire/generated.md#clicommandspec)
- [`bookclerk_plugin_sdk::CliInvokeParams`](../bookclerk_plugin_abi_wire/generated.md#cliinvokeparams)
- [`bookclerk_plugin_sdk::CliInvokeResult`](../bookclerk_plugin_abi_wire/generated.md#cliinvokeresult)
- [`bookclerk_plugin_sdk::CliSchema`](../bookclerk_plugin_abi_wire/generated.md#clischema)
- [`bookclerk_plugin_sdk::EventPollResult`](../bookclerk_plugin_abi_wire/generated.md#eventpollresult)
- [`bookclerk_plugin_sdk::ExpandCandidatesParams`](../bookclerk_plugin_abi_wire/generated.md#expandcandidatesparams)
- [`bookclerk_plugin_sdk::ExternalUser`](../bookclerk_plugin_abi_wire/generated.md#externaluser)
- [`bookclerk_plugin_sdk::FetchTitleParams`](../bookclerk_plugin_abi_wire/generated.md#fetchtitleparams)
- [`bookclerk_plugin_sdk::FetchedFileRole`](../bookclerk_plugin_abi_wire/generated.md#fetchedfilerole)
- [`bookclerk_plugin_sdk::FetchedStream`](../bookclerk_plugin_abi/fetch_stream.md#fetchedstream)
- [`bookclerk_plugin_sdk::ListeningProgress`](../bookclerk_plugin_abi_wire/generated.md#listeningprogress)
- [`bookclerk_plugin_sdk::LoginCompleteParams`](../bookclerk_plugin_abi_wire/generated.md#logincompleteparams)
- [`bookclerk_plugin_sdk::LoginParams`](../bookclerk_plugin_abi_wire/generated.md#loginparams)
- [`bookclerk_plugin_sdk::LoginResult`](../bookclerk_plugin_abi_wire/generated.md#loginresult)
- [`bookclerk_plugin_sdk::LoginStartResult`](../bookclerk_plugin_abi_wire/generated.md#loginstartresult)
- [`bookclerk_plugin_sdk::PlainFetch`](../bookclerk_plugin_abi/fetch_stream.md#plainfetch)
- [`bookclerk_plugin_sdk::PluginDescribe`](../bookclerk_plugin_abi/README.md#plugindescribe)
- [`bookclerk_plugin_sdk::PurchaseHint`](../bookclerk_plugin_abi_wire/generated.md#purchasehint)
- [`bookclerk_plugin_sdk::PurchaseHintParams`](../bookclerk_plugin_abi_wire/generated.md#purchasehintparams)
- [`bookclerk_plugin_sdk::ScanBook`](../bookclerk_plugin_abi_wire/generated.md#scanbook)
- [`bookclerk_plugin_sdk::ScanPage`](../bookclerk_plugin_abi_wire/generated.md#scanpage)
- [`bookclerk_plugin_sdk::ScanParams`](../bookclerk_plugin_abi_wire/generated.md#scanparams)
- [`bookclerk_plugin_sdk::SearchCatalogParams`](../bookclerk_plugin_abi_wire/generated.md#searchcatalogparams)
- [`bookclerk_plugin_sdk::SourceAccount`](../bookclerk_plugin_abi_wire/generated.md#sourceaccount)
- [`bookclerk_plugin_sdk::SyncListeningResult`](../bookclerk_plugin_abi_wire/generated.md#synclisteningresult)
- [`bookclerk_plugin_sdk::PRODUCT_API_VERSION`](../bookclerk_plugin_abi/README.md#product_api_version)
- [`bookclerk_plugin_sdk::PROTOCOL_NAME`](../../../plugins/sdk/rust/protocol.md#protocol_name)
- [`bookclerk_plugin_catalog::host_bookclerk_target`](../bookclerk_plugin_catalog/README.md#host_bookclerk_target)
- [`bookclerk_plugin_manifest::derive_setting_destination`](../bookclerk_plugin_manifest/setting_network.md#derive_setting_destination)
- [`bookclerk_plugin_manifest::DestinationScope`](../bookclerk_plugin_manifest/setting_network.md#destinationscope)
- [`bookclerk_plugin_manifest::Scope`](../bookclerk_plugin_manifest/scope.md#scope)
- [`bookclerk_plugin_manifest::ScopeRequest`](../bookclerk_plugin_manifest/scope.md#scoperequest)
- [`bookclerk_plugin_manifest::SettingDestination`](../bookclerk_plugin_manifest/setting_network.md#settingdestination)
- [`bookclerk_plugin_manifest::TcpGrant`](../bookclerk_plugin_manifest/egress.md#tcpgrant)
- [`bookclerk_plugin_sdk::JobCheckpoint`](../bookclerk_plugin_abi/README.md#jobcheckpoint)
- [`bookclerk_plugin_sdk::JobInvocationLease`](../bookclerk_plugin_abi/README.md#jobinvocationlease)
- [`bookclerk_plugin_sdk::JobOutcome`](../bookclerk_plugin_abi/README.md#joboutcome)
- [`consent::scope_granted`](../bookclerk_plugin_manifest/scope.md#scope_granted)
- [`consent::EventAccess`](../bookclerk_plugin_manifest/scope.md#eventaccess)
- [`consent::MAX_HOST_FILE_TARGET_LEN`](../bookclerk_plugin_manifest/host_paths.md#max_host_file_target_len)
- [`manifest::embedded_logo_api_path`](../bookclerk_plugin_manifest/logo.md#embedded_logo_api_path)
- [`manifest::entrypoint_family`](../bookclerk_plugin_manifest/types.md#entrypoint_family)
- [`manifest::logo_content_type`](../bookclerk_plugin_manifest/logo.md#logo_content_type)
- [`manifest::validate_logo`](../bookclerk_plugin_manifest/logo.md#validate_logo)
- [`manifest::BindingCapabilities`](../bookclerk_plugin_manifest/types.md#bindingcapabilities)
- [`manifest::CapabilitiesManifest`](../bookclerk_plugin_manifest/types.md#capabilitiesmanifest)
- [`manifest::CredentialSharing`](../bookclerk_plugin_manifest/types.md#credentialsharing)
- [`manifest::DatabaseBindingManifest`](../bookclerk_plugin_manifest/types.md#databasebindingmanifest)
- [`manifest::Entrypoint`](../bookclerk_plugin_abi_wire/generated.md#entrypoint)
- [`manifest::EventConsumer`](../bookclerk_plugin_manifest/types.md#eventconsumer)
- [`manifest::EventProducer`](../bookclerk_plugin_manifest/types.md#eventproducer)
- [`manifest::EventsManifest`](../bookclerk_plugin_manifest/types.md#eventsmanifest)
- [`manifest::JailNetworkNeed`](../bookclerk_plugin_manifest/types.md#jailnetworkneed)
- [`manifest::LogoKind`](../bookclerk_plugin_manifest/logo.md#logokind)
- [`manifest::ModuleSpec`](../bookclerk_plugin_manifest/types.md#modulespec)
- [`manifest::NamedBinding`](../bookclerk_plugin_manifest/types.md#namedbinding)
- [`manifest::NetworkCapabilities`](../bookclerk_plugin_manifest/types.md#networkcapabilities)
- [`manifest::NetworkMode`](../bookclerk_plugin_manifest/types.md#networkmode)
- [`manifest::PluginFamily`](../bookclerk_plugin_manifest/types.md#pluginfamily)
- [`manifest::PluginManifest`](../bookclerk_plugin_manifest/types.md#pluginmanifest)
- [`manifest::PluginRuntimeKind`](../bookclerk_plugin_manifest/types.md#pluginruntimekind)
- [`manifest::TriggersManifest`](../bookclerk_plugin_manifest/types.md#triggersmanifest)
- [`manifest::WorkerdLimits`](../bookclerk_plugin_manifest/types.md#workerdlimits)
- [`manifest::WorkerdRuntimeManifest`](../bookclerk_plugin_manifest/types.md#workerdruntimemanifest)
- [`manifest::ALL_ENTRYPOINTS`](../bookclerk_plugin_manifest/types.md#all_entrypoints)
- [`manifest::MAX_EMBEDDED_LOGO_BYTES`](../bookclerk_plugin_manifest/logo.md#max_embedded_logo_bytes)
- [`setting_grants::SettingGrantState`](../bookclerk_plugin_abi/network_grant.md#settinggrantstate)

## Modules

- [`metrics_dataset`](metrics_dataset.md): Host-served `[[metrics.datasets]]` bindings: a plugin writes data points (Workers Analytics Engine's `writeDataPoint`) and the host turns them into metrics.

## Traits

### OnDemandStatus

```rust
pub trait OnDemandStatus: Send + Sync {
    fn is_retired(&self) -> bool;
    fn retire<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = ()> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn is_awake(&self) -> bool;
    fn guest_pid(&self) -> Option<u32>;
    fn wakes(&self) -> u64;
    fn idle_timeout(&self) -> Duration;
    fn respond_webhook<'life0, 'async_trait>(
        &'life0 self,
        request: WebhookRequest,
    ) -> Pin<Box<dyn Future<Output = Result<WebhookResponse>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

What the deployment reconciler reads from, and does to, any on-demand
proxy.

#### OnDemandStatus::is_retired

```rust
fn is_retired(&self) -> bool
```

True once the deployment stopped the proxy; it does not wake again
unless a rollback revives it.

#### OnDemandStatus::retire

```rust
fn retire<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = ()> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Stops the proxy for good: a running guest stops and later calls
fail, including calls through a registry snapshot a job still holds.

#### OnDemandStatus::is_awake

```rust
fn is_awake(&self) -> bool
```

True while a guest is running. False while a wake or a sleep holds
the guest slot.

#### OnDemandStatus::guest_pid

```rust
fn guest_pid(&self) -> Option<u32>
```

Native pid of the running guest, if awake.

#### OnDemandStatus::wakes

```rust
fn wakes(&self) -> u64
```

Guests started on demand since the proxy was created.

#### OnDemandStatus::idle_timeout

```rust
fn idle_timeout(&self) -> Duration
```

Idle time after which the guest is stopped.

#### OnDemandStatus::respond_webhook

```rust
fn respond_webhook<'life0, 'async_trait>(
    &'life0 self,
    request: WebhookRequest,
) -> Pin<Box<dyn Future<Output = Result<WebhookResponse>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Has the guest's `webhookHandler` answer one verified request,
starting the guest when it sleeps.

##### Errors

Returns an error when the proxy is retired, the guest cannot start,
or its handler is missing or fails.

Implemented by: `OnDemandIntegration`, `OnDemandSource`, `OnDemandStorage`

### BucketBackends

```rust
pub trait BucketBackends: Send + Sync {
    fn backend<'life0, 'life1, 'async_trait>(
        &'life0 self,
        destination: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Option<Arc<dyn StorageBackend>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
}
```

Finds the storage backend of a destination deployed on this node.

#### BucketBackends::backend

```rust
fn backend<'life0, 'life1, 'async_trait>(
    &'life0 self,
    destination: &'life1 str,
) -> Pin<Box<dyn Future<Output = Option<Arc<dyn StorageBackend>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

The backend of the storage destination `destination` (a plugin
instance id), or `None` when it is not deployed here as a
destination.

Implemented by: `Weak<RwLock<DestinationRegistry>>`

### DeploymentRuntime

```rust
pub trait DeploymentRuntime: Send + Sync {
    fn spawn_and_health<'life0, 'life1, 'async_trait>(
        &'life0 self,
        request: &'life1 DeploymentSpawn,
    ) -> Pin<Box<dyn Future<Output = SpawnHealth> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn guest_still_running<'life0, 'life1, 'async_trait>(
        &'life0 self,
        plugin_instance_id: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = bool> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn guest_root<'life0, 'life1, 'async_trait>(
        &'life0 self,
        plugin_instance_id: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Option<PathBuf>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn guest_grant_revision<'life0, 'life1, 'async_trait>(
        &'life0 self,
        plugin_instance_id: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Option<String>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn retire_instance<'life0, 'life1, 'async_trait>(
        &'life0 self,
        plugin_instance_id: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = ()> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn tracked_instance_ids<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Vec<String>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Install health and spawn for one deployment row.

#### DeploymentRuntime::spawn_and_health

```rust
fn spawn_and_health<'life0, 'life1, 'async_trait>(
    &'life0 self,
    request: &'life1 DeploymentSpawn,
) -> Pin<Box<dyn Future<Output = SpawnHealth> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Spawn the guest and run health. Health is the deployment observation;
there is no pre-commit gate and nothing to roll back.

#### DeploymentRuntime::guest_still_running

```rust
fn guest_still_running<'life0, 'life1, 'async_trait>(
    &'life0 self,
    plugin_instance_id: &'life1 str,
) -> Pin<Box<dyn Future<Output = bool> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

True when the guest spawned for `plugin_instance_id` is still running.

The default is true so a runtime that does not track processes keeps
the healthy-observation skip. [`LiveDeploymentRuntime`](#livedeploymentruntime) checks the
session.

#### DeploymentRuntime::guest_root

```rust
fn guest_root<'life0, 'life1, 'async_trait>(
    &'life0 self,
    plugin_instance_id: &'life1 str,
) -> Pin<Box<dyn Future<Output = Option<PathBuf>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Tree the running guest for `plugin_instance_id` was spawned from.

`None` (the default) means unknown and never forces a respawn.

#### DeploymentRuntime::guest_grant_revision

```rust
fn guest_grant_revision<'life0, 'life1, 'async_trait>(
    &'life0 self,
    plugin_instance_id: &'life1 str,
) -> Pin<Box<dyn Future<Output = Option<String>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

[`crate::grant_revision`](#grant_revision) of the approval the running guest for
`plugin_instance_id` was started under.

`None` (the default) means unknown and never forces a respawn.

#### DeploymentRuntime::retire_instance

```rust
fn retire_instance<'life0, 'life1, 'async_trait>(
    &'life0 self,
    plugin_instance_id: &'life1 str,
) -> Pin<Box<dyn Future<Output = ()> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Stops a guest this process is running for `plugin_instance_id`.

Used when a storefront is disabled. The default does nothing so a
runtime that does not track processes still compiles. The deployment
row is left in place so a later enable can start it again.

#### DeploymentRuntime::tracked_instance_ids

```rust
fn tracked_instance_ids<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Vec<String>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Instance ids this process is still tracking.

The default is empty. [`LiveDeploymentRuntime`](#livedeploymentruntime) returns the guest map
so a deployment row that disappeared can be retired.

Implemented by: `LiveDeploymentRuntime`

### RefreshedCredentialSink

```rust
pub trait RefreshedCredentialSink: Send + Sync {
    fn refreshed<'life0, 'life1, 'async_trait>(
        &'life0 self,
        account_id: &'life1 str,
        credentials: Vec<u8>,
    ) -> Pin<Box<dyn Future<Output = ()> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn latest(&self, account_id: &str) -> Option<Vec<u8>>;
    fn kept_elsewhere_refused(&self, account_id: &str);
    fn account_permission_needed(&self, account_id: &str, needed: &AccountPermission);
}
```

Receives the credentials a guest refreshed while it used credentials an
library handed with a job (`ScanPage.refreshedCredentials`,
`PlainFetch.refreshedCredentials`), already checked against the ABI
bounds. The daemon writes them back to the owner under the job's fence.

One sink serves a whole job, so the job's later guest calls (the next
title of an acquire, a fetch after a scan) are sent the refreshed
credentials ([`Self::latest`](#refreshedcredentialsinklatest)) rather than the stale handed ones.

#### RefreshedCredentialSink::refreshed

```rust
fn refreshed<'life0, 'life1, 'async_trait>(
    &'life0 self,
    account_id: &'life1 str,
    credentials: Vec<u8>,
) -> Pin<Box<dyn Future<Output = ()> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Hands back `credentials`, the guest's refreshed credentials for
`account_id`. Failures are the sink's to log; the job goes on.

#### RefreshedCredentialSink::latest

```rust
fn latest(&self, account_id: &str) -> Option<Vec<u8>>
```

The newest credentials handed to [`Self::refreshed`](#refreshedcredentialsinkrefreshed) for
`account_id` during this job, if any; they replace the handed ones.

#### RefreshedCredentialSink::kept_elsewhere_refused

```rust
fn kept_elsewhere_refused(&self, account_id: &str)
```

The guest refused `account_id`'s expired sign-in, which the owner
said a branch keeps (`refreshKeptElsewhere`): the job fails, and its
runner tells the owner so it asks that branch to refresh. The
default ignores it.

#### RefreshedCredentialSink::account_permission_needed

```rust
fn account_permission_needed(&self, account_id: &str, needed: &AccountPermission)
```

The guest needed an outside service `account_id`'s owner has not
allowed: the job fails, and its runner tells the owner's library so
it asks them about `needed`. The default ignores it.

### IngressHost

```rust
pub trait IngressHost: Send + Sync {
    fn admit<'life0, 'life1, 'async_trait>(
        &'life0 self,
        plugin_instance_id: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<(), String>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn origin(&self) -> Arc<dyn LibraryOrigin>;
    fn started<'life0, 'life1, 'async_trait>(
        &'life0 self,
        plugin_instance_id: &'life1 str,
        started: IngressStarted,
    ) -> Pin<Box<dyn Future<Output = Result<(), String>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn stopped<'life0, 'life1, 'async_trait>(
        &'life0 self,
        plugin_instance_id: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = ()> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
}
```

What the daemon supplies to run the library's ingress.

#### IngressHost::admit

```rust
fn admit<'life0, 'life1, 'async_trait>(
    &'life0 self,
    plugin_instance_id: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<(), String>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Whether `plugin_instance_id` may serve the library's public address
now.

##### Errors

Returns why not, for the deployment observation: not the active
ingress, no Owner yet, or the settings could not be read.

#### IngressHost::origin

```rust
fn origin(&self) -> Arc<dyn LibraryOrigin>
```

The library as relay plugins reach it (`ORIGIN`).

#### IngressHost::started

```rust
fn started<'life0, 'life1, 'async_trait>(
    &'life0 self,
    plugin_instance_id: &'life1 str,
    started: IngressStarted,
) -> Pin<Box<dyn Future<Output = Result<(), String>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

`plugin_instance_id` started and reported `started`.

##### Errors

Returns why the report was refused (an origin that is not `https://`
and a DNS name); the instance is then stopped.

#### IngressHost::stopped

```rust
fn stopped<'life0, 'life1, 'async_trait>(
    &'life0 self,
    plugin_instance_id: &'life1 str,
) -> Pin<Box<dyn Future<Output = ()> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

`plugin_instance_id` stopped serving: retired, replaced, or refused.

### LibraryOrigin

```rust
pub trait LibraryOrigin: Origin + Send + Sync {
    fn upgrade<'life0, 'async_trait>(
        &'life0 self,
        request: CheckedOriginRequest,
    ) -> Pin<Box<dyn Future<Output = AbiResult<OriginUpgrade>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

The library as the daemon serves it to a relay plugin: plain requests
([`Origin::fetch`](../bookclerk_plugin_abi/README.md#originfetch)) and WebSocket upgrades ([`LibraryOrigin::upgrade`](#libraryoriginupgrade)).

The host wraps it with the instance's socket broker
([`BrokeredOrigin`](#brokeredorigin)) to serve the plugin's `Origin.connect`, so the
daemon never sees socket ids.

#### LibraryOrigin::upgrade

```rust
fn upgrade<'life0, 'async_trait>(
    &'life0 self,
    request: CheckedOriginRequest,
) -> Pin<Box<dyn Future<Output = AbiResult<OriginUpgrade>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Opens a WebSocket to the library for one checked upgrade request.

##### Errors

`invalid_params` for a request the router cannot take;
`unavailable` while the library cannot serve.

### LibraryServices

```rust
pub trait LibraryServices: Send + Sync {
    fn public_book_url<'life0, 'life1, 'async_trait>(
        &'life0 self,
        _work_id: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Option<String>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn find_books<'life0, 'life1, 'life2, 'life3, 'async_trait>(
        &'life0 self,
        library: &'life1 LibraryStore,
        query: &'life2 str,
        scope: Option<WorkScope>,
        page: CheckedPage<'life3>,
    ) -> Pin<Box<dyn Future<Output = Result<BookPage, PluginError>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,;
    fn request_download<'life0, 'life1, 'async_trait>(
        &'life0 self,
        library: &'life1 LibraryStore,
        ask: PluginDownload,
    ) -> Pin<Box<dyn Future<Output = Result<DownloadAskOutcome, PluginError>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn search_stores<'life0, 'life1, 'life2, 'life3, 'async_trait>(
        &'life0 self,
        library: &'life1 LibraryStore,
        query: &'life2 str,
        scope: Option<WorkScope>,
        page: CheckedPage<'life3>,
    ) -> Pin<Box<dyn Future<Output = Result<StoreBookPage, PluginError>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,;
    fn shelves<'life0, 'life1, 'async_trait>(
        &'life0 self,
        library: &'life1 LibraryStore,
        patron: i64,
        scope: Option<WorkScope>,
    ) -> Pin<Box<dyn Future<Output = Result<ShelfList, PluginError>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn shelf<'life0, 'life1, 'life2, 'life3, 'async_trait>(
        &'life0 self,
        library: &'life1 LibraryStore,
        patron: i64,
        scope: Option<WorkScope>,
        shelf_id: &'life2 str,
        page: CheckedPage<'life3>,
    ) -> Pin<Box<dyn Future<Output = Result<StoreBookPage, PluginError>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,;
    fn matches<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        library: &'life1 LibraryStore,
        patron: i64,
        scope: Option<WorkScope>,
        query: &'life2 MatchQuery,
    ) -> Pin<Box<dyn Future<Output = Result<BookMatches, PluginError>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
}
```

What the running host does for the `LIBRARY` and `DISCOVER` bindings.

Scopes, budgets and parameters are checked before a call arrives here.

#### LibraryServices::public_book_url

```rust
fn public_book_url<'life0, 'life1, 'async_trait>(
    &'life0 self,
    _work_id: &'life1 str,
) -> Pin<Box<dyn Future<Output = Option<String>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

A public, token-free page for a held work the patron may see.
Hosts that cannot verify a public web app return no link.

#### LibraryServices::find_books

```rust
fn find_books<'life0, 'life1, 'life2, 'life3, 'async_trait>(
    &'life0 self,
    library: &'life1 LibraryStore,
    query: &'life2 str,
    scope: Option<WorkScope>,
    page: CheckedPage<'life3>,
) -> Pin<Box<dyn Future<Output = Result<BookPage, PluginError>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
```

Finds books of the library by words, best first.

##### Arguments

* `library` - The library the plugin runs for.
* `query` - The words.
* `scope` - What the answer may show; `None` for everything.
* `page` - The checked cursor and limit.

##### Errors

`invalid_params` for words that do not parse, `invalid_cursor` for a
cursor of other words, `unavailable` while the index is not built.

#### LibraryServices::request_download

```rust
fn request_download<'life0, 'life1, 'async_trait>(
    &'life0 self,
    library: &'life1 LibraryStore,
    ask: PluginDownload,
) -> Pin<Box<dyn Future<Output = Result<DownloadAskOutcome, PluginError>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Queues a download of a book an account of the library holds.

##### Errors

`forbidden` when the patron may not ask for books or no account can
download it, `unavailable` when it cannot be queued now.

#### LibraryServices::search_stores

```rust
fn search_stores<'life0, 'life1, 'life2, 'life3, 'async_trait>(
    &'life0 self,
    library: &'life1 LibraryStore,
    query: &'life2 str,
    scope: Option<WorkScope>,
    page: CheckedPage<'life3>,
) -> Pin<Box<dyn Future<Output = Result<StoreBookPage, PluginError>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
```

Searches the stores.

##### Arguments

As [`Self::find_books`](#libraryservicesfind_books).

##### Errors

`unavailable` when the stores do not answer in time.

#### LibraryServices::shelves

```rust
fn shelves<'life0, 'life1, 'async_trait>(
    &'life0 self,
    library: &'life1 LibraryStore,
    patron: i64,
    scope: Option<WorkScope>,
) -> Pin<Box<dyn Future<Output = Result<ShelfList, PluginError>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

The shelves recommended to a patron.

##### Arguments

* `library` - The library the plugin runs for.
* `patron` - Whose; an active patron.
* `scope` - What they may see.

##### Errors

`unavailable` when the library cannot be read.

#### LibraryServices::shelf

```rust
fn shelf<'life0, 'life1, 'life2, 'life3, 'async_trait>(
    &'life0 self,
    library: &'life1 LibraryStore,
    patron: i64,
    scope: Option<WorkScope>,
    shelf_id: &'life2 str,
    page: CheckedPage<'life3>,
) -> Pin<Box<dyn Future<Output = Result<StoreBookPage, PluginError>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
```

The books on one of them, best first.

##### Arguments

As [`Self::shelves`](#libraryservicesshelves), with the shelf's id and the checked page.

##### Errors

`not_found` for a shelf the patron does not have, `invalid_cursor`
for a cursor this did not answer.

#### LibraryServices::matches

```rust
fn matches<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    library: &'life1 LibraryStore,
    patron: i64,
    scope: Option<WorkScope>,
    query: &'life2 MatchQuery,
) -> Pin<Box<dyn Future<Output = Result<BookMatches, PluginError>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

How well books go with a patron's taste, whether the library has them
for them and, when asked, where they can buy or hear them.

##### Arguments

As [`Self::shelves`](#libraryservicesshelves), with the checked books.

##### Returns

One match for each book, in order.

##### Errors

`unavailable` when the library cannot be read.

### SocketSink

```rust
pub trait SocketSink: Send + Sync {
    fn deliver_socket_event<'life0, 'async_trait>(
        &'life0 self,
        event: SocketEvent,
    ) -> Pin<Box<dyn Future<Output = Result<SocketMessageOk, String>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Where a plugin instance's socket events go: its guest's `socketHandler`.

#### SocketSink::deliver_socket_event

```rust
fn deliver_socket_event<'life0, 'async_trait>(
    &'life0 self,
    event: SocketEvent,
) -> Pin<Box<dyn Future<Output = Result<SocketMessageOk, String>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Hands one event to the guest, starting it if it sleeps.

A sink that schedules the guest's event poll acts on the guest's
`SocketMessageOk::poll_events` itself, polling at once.

##### Returns

The guest's reply to a message; the default for a close.

##### Errors

Returns the wake or delivery failure as text. The broker logs it and
carries on: a socket is not closed because one delivery failed.

Implemented by: `ExternalIntegration`, `OnDemandIntegration`

## Structs

### BucketDestination

```rust
pub struct BucketDestination {
    /* private fields */
}
```

One granted and mapped bucket binding.

#### BucketDestination::new

```rust
pub fn new(
    backends: Arc<dyn BucketBackends>,
    destination: String,
    prefix: BucketPrefix,
) -> Self
```

A bucket over `destination`, confined to `prefix`.

Implements: `Clone`, `Destination`

### BucketInstance

```rust
pub struct BucketInstance {
    pub id: String,
    pub plugin_key: String,
    pub declared: Option<BTreeSet<String>>,
}
```

A plugin instance as [`bucket_cycle`](#bucket_cycle) sees it.

**Fields**

- `id`: Plugin instance id, as [`crate::BucketTarget::destination`](#buckettarget) names it.
- `plugin_key`: Canonical plugin key; the grant stored under it applies to the instance.
- `declared`: Bucket bindings the plugin's installed manifest declares; the grant's
  others are left from an earlier version and are never handed out.
  `None` when this node has no manifest for it: every binding of the
  grant then counts.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### HostBuckets

```rust
pub struct HostBuckets {
    /* private fields */
}
```

The bucket bindings one session hands its guest.

#### HostBuckets::granted

```rust
pub fn granted(
    backends: Option<Arc<dyn BucketBackends>>,
    manifest: &PluginManifest,
    grant: &PluginGrant,
    own_instance: Option<&str>,
) -> Option<Self>
```

The bindings `manifest` declares that `grant` approves and maps, or
`None` when there are none or the node offers no backends.

A binding approved without a target is left out (and logged): the
host never picks a destination for the operator. So is one mapped to
`own_instance`, the session's own plugin instance: a storage guest
calling its own bucket would wait on the session that is running it.

#### HostBuckets::bindings

```rust
pub fn bindings(&self) -> Vec<(String, Arc<dyn Destination>)>
```

The bindings as `open` carries them.

Implements: `Clone`

### BucketTarget

```rust
pub struct BucketTarget {
    pub destination: String,
    pub prefix: String,
}
```

Where the operator mapped one `[[buckets]]` binding: a storage
destination and the prefix inside it the guest is confined to.

**Fields**

- `destination`: Plugin instance id of the storage destination (a hyphenated UUID).
- `prefix`: Prefix inside the destination, stored with one trailing `/`
  ([`bookclerk_plugin_abi::bucket::BucketPrefix`](../bookclerk_plugin_abi/bucket.md#bucketprefix)); never empty.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`

### PendingStructural

```rust
pub struct PendingStructural {
    pub entrypoints: BTreeSet<String>,
    pub scopes: BTreeSet<Scope>,
    pub jobs: BTreeSet<String>,
    pub bindings: BTreeSet<String>,
    pub compatibility_flags: BTreeSet<String>,
    pub own_user_agent_hosts: BTreeSet<String>,
    pub domains: BTreeSet<String>,
    pub tcp: BTreeSet<TcpGrant>,
    pub address_cidrs: BTreeSet<String>,
    pub undeclared_public_redirects: bool,
}
```

Newly requested capabilities awaiting operator consent: structural ones,
and network destinations wider than the stored grant.

**Fields**

- `entrypoints`: Entrypoints declared by the current manifest but not granted.
- `scopes`: Scopes the current manifest asks for that were neither approved nor
  refused, and required ones even when refused.
- `jobs`: Job triggers declared by the current manifest but not granted.
- `bindings`: Host / database bindings declared by the current manifest but not granted.
- `compatibility_flags`: Compatibility flags declared by the current manifest but not granted.
- `own_user_agent_hosts`: Hosts where the current manifest asks to keep its own `User-Agent`
  but the grant does not allow it yet.
- `domains`: Fetch host patterns (normalized, `*` for any public host) the request
  asks for that the grant neither approved nor denied.
- `tcp`: TCP `host:ports` the request asks for that the grant neither approved
  nor denied, narrowed to the new ports.
- `address_cidrs`: CIDRs the request asks for that the grant neither approved nor denied.
- `undeclared_public_redirects`: The request asks to follow undeclared public redirects, which the
  grant does not allow and the operator never answered.

#### PendingStructural::is_empty

```rust
pub fn is_empty(&self) -> bool
```

True when the current manifest introduces no unapproved structural caps.

#### PendingStructural::summary_lines

```rust
pub fn summary_lines(&self) -> Vec<String>
```

CLI/UI lines for capabilities waiting on consent.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### PluginGrant

```rust
pub struct PluginGrant {
    pub schema_version: u32,
    pub plugin_key: String,
    pub plugin_id: String,
    pub entrypoints: BTreeSet<String>,
    pub scopes: BTreeSet<Scope>,
    pub refused_scopes: BTreeSet<Scope>,
    pub scope_requests: Vec<ScopeRequest>,
    pub jobs: BTreeSet<String>,
    pub network_mode: String,
    pub domains: BTreeSet<String>,
    pub manifest_domains: BTreeSet<String>,
    pub operator_added_domains: BTreeSet<String>,
    pub operator_denied_domains: BTreeSet<String>,
    pub tcp: BTreeSet<TcpGrant>,
    pub manifest_tcp: BTreeSet<TcpGrant>,
    pub operator_added_tcp: BTreeSet<TcpGrant>,
    pub operator_denied_tcp: BTreeSet<TcpGrant>,
    pub address_cidrs: BTreeSet<String>,
    pub manifest_cidrs: BTreeSet<String>,
    pub operator_added_cidrs: BTreeSet<String>,
    pub operator_denied_cidrs: BTreeSet<String>,
    pub allow_undeclared_public_redirects: bool,
    pub operator_allow_undeclared_public_redirects: Option<bool>,
    pub own_user_agent_hosts: Option<BTreeSet<String>>,
    pub own_user_agent_reason: Option<String>,
    pub host_env_reason: Option<String>,
    pub host_files_reason: Option<String>,
    pub media_hosts_reason: Option<String>,
    pub metrics_blobs: BTreeMap<String, Vec<String>>,
    pub host_file_targets: BTreeMap<String, String>,
    pub bucket_targets: BTreeMap<String, BucketTarget>,
    pub own_user_agent_refused_hosts: BTreeSet<String>,
    pub declared_own_user_agent_hosts: Option<BTreeSet<String>>,
    pub bindings: BTreeSet<String>,
    pub compatibility_flags: BTreeSet<String>,
    pub cpu_ms: Option<u32>,
    pub subrequests: Option<u32>,
    pub disk_mib: Option<u32>,
    pub memory_mib: Option<u32>,
    pub cpu_rate_percent: Option<u32>,
    pub extra_processes: Option<u32>,
    pub approved_at: String,
    pub setting_destinations: BTreeMap<String, BTreeSet<SettingDestination>>,
    pub setting_network: SettingNetworkOverlay,
}
```

One approved grant snapshot for a provenance-qualified plugin.

**Fields**

- `schema_version`: Persisted grant document version.
  
  `0` (or omitted JSON) is a legacy document. Empty structural sets
  approve nothing at every version; a newer manifest cannot acquire
  entrypoints, scopes, jobs, or bindings by request alone.
- `plugin_key`: Canonical [`bookclerk_plugin_catalog::PluginKey`](../bookclerk_plugin_catalog/README.md#pluginkey).
- `plugin_id`: Display / CLI alias from `plugin.toml` (not security authoritative).
- `entrypoints`: Approved named entrypoints (wire names: `storefront`, `storage`,
  `databaseAdapter`, `remoteLibrary`, `cli`, `oidc`, `metadata`, `covers`,
  `metadataFiles`, `notifier`, `ai`).
- `scopes`: Approved consent scopes: which events the plugin may receive and
  publish, and whether it learns who they are about.
  
  This is the whole authority for events. A manifest row whose scope is
  not here is not delivered, and adding a row under an approved scope
  asks for nothing new.
- `refused_scopes`: Scopes an Administrator reviewed and left unticked.
  
  They are not pending (the question was answered), and they grant
  nothing. Not part of any revision.
- `scope_requests`: What the manifest says about each scope it asks for: whether the
  plugin needs it, why, and for which events. Shown on the consent
  form, and checked so that a required scope is never left out of an
  approval. It grants nothing.
- `jobs`: Approved `[triggers].jobs` types the plugin may handle.
- `network_mode`: Approved network mode: `deny` or `outbound`.
- `domains`: Approved initial outbound domain patterns (**workerd** allowlist).
  
  Effective set: (manifest request covered by the approval) ∪ operator
  additions − operator denials. On a stored grant this is the approved
  set; a newer manifest can't add to it ([`effective_grant`](#effective_grant)).
- `manifest_domains`: Network destinations requested by the installed manifest (not operator-added).
- `operator_added_domains`: Operator-added destinations beyond the current manifest request.
  
  Survive upgrades of the same [`Self::plugin_key`](#plugingrant). Do not transfer across provenance.
- `operator_denied_domains`: Operator-denied destinations (even if the manifest still lists them).
- `tcp`: Effective raw TCP grants: (manifest ports covered by the approval) ∪
  operator additions − denials. On a stored grant these are the approved
  grants; a newer manifest can't add to them ([`effective_grant`](#effective_grant)).
- `manifest_tcp`: TCP grants requested by the installed manifest.
- `operator_added_tcp`: Operator-added TCP grants; survive upgrades of the same PluginKey.
- `operator_denied_tcp`: Operator-denied TCP grants (even if the current manifest still lists them).
  
  Same PluginKey upgrades must not silently restore a TCP host the operator
  removed. Host spawn overlays (postgres URL, ABS, S3) may still add
  destinations from operator config after this set is applied.
- `address_cidrs`: Effective CIDR grants beyond the public Internet. On a stored grant
  these are the approved ranges; a newer manifest can't add to them
  ([`effective_grant`](#effective_grant)).
- `manifest_cidrs`: CIDRs requested by the installed manifest.
- `operator_added_cidrs`: Operator-added CIDRs; survive upgrades of the same PluginKey.
- `operator_denied_cidrs`: Operator-denied CIDRs (even if the current manifest still lists them).
  
  Same PluginKey upgrades must not silently restore an address-space grant
  the operator removed. Host spawn overlays (loopback postgres/ABS) may
  still add CIDRs from operator config after this set is applied.
- `allow_undeclared_public_redirects`: Effective undeclared-public-redirect permission.
- `operator_allow_undeclared_public_redirects`: Explicit operator override for undeclared public redirects (`None` = follow manifest).
- `own_user_agent_hosts`: Hosts (exact or `*.` wildcard) where the guest keeps its own `User-Agent`.
  
  Every other request carries the host's agent
  ([`bookclerk_plugin_manifest::host_user_agent`](../bookclerk_plugin_manifest/egress.md#host_user_agent)). `None` marks a grant
  approved before this permission existed, when every guest sent its
  own agent everywhere; [`effective_grant`](#effective_grant) then keeps the hosts the
  current manifest declares, which never widens what that grant allowed.
  `Some` is the operator's approval and narrows the manifest request.
- `own_user_agent_reason`: The manifest's reason for [`Self::own_user_agent_hosts`](#plugingrant), shown on the
  consent form. Display only; it grants nothing.
- `host_env_reason`: The manifest's `[capabilities.host_env]` reason, shown on the consent
  form. Display only; it grants nothing.
- `host_files_reason`: The manifest's `[capabilities.host_files]` reason, shown on the
  consent form. Display only; it grants nothing.
- `media_hosts_reason`: The manifest's `[capabilities.media_hosts]` reason, shown on the
  consent form. Display only; it grants nothing.
- `metrics_blobs`: The blob names each `[[metrics.datasets]]` binding declares (binding,
  as `metrics:<BINDING>` names it, to its blob names), shown on the
  consent form because their values leave the machine as metric
  attributes. Display only; it grants nothing.
- `host_file_targets`: Where the operator points approved `[capabilities.host_files]` paths
  instead: manifest path (as `host_file:<path>` names it) to an
  absolute path on the computer that runs the plugin.
  
  The plugin never sees the target; its values stay keyed by the
  manifest path. Only approved paths keep a target, every target is
  checked against the protected folders when it is approved and again
  on every read, and a path without one is read where the manifest
  says. Part of both revisions, so a new target reopens the plugin.
- `bucket_targets`: Where the operator mapped each approved `[[buckets]]` binding: binding
  name (as `bucket:<BINDING>` names it) to a storage destination and a
  prefix inside it.
  
  A binding with no target is approved but not handed to the guest:
  the host never guesses a destination. Only approved bindings keep a
  target. Part of both revisions, so a new target reopens the plugin.
- `own_user_agent_refused_hosts`: Declared own-agent hosts the operator reviewed and left unticked.
  
  They are not pending (the operator answered), and they grant nothing.
  Not part of any revision.
- `declared_own_user_agent_hosts`: Own-agent hosts the current manifest declares, once this grant has
  been resolved against it ([`consent_request`](#consent_request), [`effective_grant`](#effective_grant)).
  
  Never stored and not part of any revision. The run-time set is
  [`Self::own_user_agent_hosts`](#plugingrant) narrowed to these (all of them for a
  legacy `None` grant), so an effective grant keeps the stored grant's
  own field and hashes to the same revisions: a grants write or a config
  reload doesn't fence its session when the manifest drops a host.
  `None` on a grant read from storage.
- `bindings`: Approved host binding names (`config`, `secrets`, `oauth`, …).
- `compatibility_flags`: Approved workerd compatibility flags from the consent snapshot.
- `cpu_ms`: Optional workerd CPU budget override in milliseconds.
- `subrequests`: Optional workerd outbound fetch / subrequest budget override.
- `disk_mib`: Optional per-plugin disk budget for `data/` and `tmp/` (MiB each).
  
  Applies to **native and workerd** guests. Unset →
  [`PLUGIN_STATE_BUDGET_MIB_DEFAULT`](#plugin_state_budget_mib_default); clamped to
  [`PLUGIN_STATE_BUDGET_MIB_MAX`](#plugin_state_budget_mib_max).
- `memory_mib`: Optional jail Spec memory ceiling (MiB) for **native and workerd**.
- `cpu_rate_percent`: Optional jail Spec CPU rate as percent of one logical CPU for **native**
  guests (`1..=`[`host_cpu_rate_max`](#host_cpu_rate_max); values above 100 request multi-core
  bandwidth). Workerd guests omit this and use `cpu_ms` plus the host jail
  CPU ceiling instead.
- `extra_processes`: Optional **extra** process/thread budget beyond launcher overhead (**native**).
  
  Workerd guests omit this; the host applies default extra headroom only.
  Absolute Spec `active_processes` = overhead(runtime) + this value.
- `approved_at`: RFC 3339 time when the operator approved this grant.
- `setting_destinations`: Destinations derived from network settings
  (`[[settings]] network = …`) that the operator approved, by setting
  key.
  
  A destination is used only while an instance's value for that
  setting still derives it ([`crate::apply_setting_destinations`](#apply_setting_destinations)), and
  approving a setting again withdraws destinations no instance names
  any more ([`crate::approve_setting_destinations`](#approve_setting_destinations)).
- `setting_network`: What approved setting destinations add for this spawn.
  
  Filled at spawn by [`crate::apply_setting_destinations`](#apply_setting_destinations) from the
  instance's values; never stored. [`Self::egress_policy`](#plugingrantegress_policy) adds it to
  the stored network grant. It is kept apart from [`Self::domains`](#plugingrant) and
  [`Self::tcp`](#plugingrant) so the effective authority a session records stays the
  stored grant's: the approvals themselves are in
  [`Self::setting_destinations`](#plugingrant) (part of the grant revision), and a
  changed value changes the instance's configuration revision.

#### PluginGrant::allows_scope

```rust
pub fn allows_scope(&self, scope: &Scope) -> bool
```

True when this grant approves `scope`, on its own or through a wider
one.

#### PluginGrant::event_access

```rust
pub fn event_access(&self, event_type: &str, source: &str) -> Option<EventAccess>
```

Whether the plugin may receive an event of `event_type` that `source`
published, and whether it learns who the event is about.

An `.identity` scope covers the events whose rows asked for it, which
are the ones the consent screen listed. Another event of the same
area stays without names.

##### Arguments

* `event_type` - The event's type.
* `source` - Plugin key on the event's envelope.

##### Returns

`None` when no approved scope covers the event.

#### PluginGrant::allows_publish

```rust
pub fn allows_publish(&self, event_type: &str) -> bool
```

True when this grant authorizes publishing the plugin event
`event_type`.

#### PluginGrant::allows_queue_consumer

```rust
pub fn allows_queue_consumer(&self, queue: &str) -> bool
```

True when this grant authorizes delivering messages from `queue`.

#### PluginGrant::allows_cron

```rust
pub fn allows_cron(&self, cron: &str) -> bool
```

True when this grant authorizes firing the normalized cron `cron`.

#### PluginGrant::allows_webhook

```rust
pub fn allows_webhook(&self, name: &str) -> bool
```

True when this grant lets the plugin receive requests to the webhook
`name`.

#### PluginGrant::allows_kv

```rust
pub fn allows_kv(&self, binding: &str) -> bool
```

True when this grant lets the plugin use the `[[kv_namespaces]]`
binding `binding`.

#### PluginGrant::allows_notify_type

```rust
pub fn allows_notify_type(&self, id: &str) -> bool
```

True when this grant lets the plugin raise notifications of the
declared type `id`.

#### PluginGrant::allows_webhook_respond

```rust
pub fn allows_webhook_respond(&self, name: &str) -> bool
```

True when this grant lets the plugin answer requests to the webhook
`name`.

#### PluginGrant::allows_queue_producer

```rust
pub fn allows_queue_producer(&self, binding: &str) -> bool
```

True when this grant authorizes sending through the queue producer
`binding`.

#### PluginGrant::allows_ai_task

```rust
pub fn allows_ai_task(&self, task: AiTask) -> bool
```

True when this grant authorizes running models of `task` through
the `AI` binding.

#### PluginGrant::allows_observability

```rust
pub fn allows_observability(&self, signal: ObservabilitySignalKind) -> bool
```

True when this grant authorizes handing `signal` to the plugin's
observability destination handlers.

#### PluginGrant::allows_job

```rust
pub fn allows_job(&self, job_type: &str) -> bool
```

True when this grant authorizes handling `job_type`.

#### PluginGrant::empty

```rust
pub fn empty() -> Self
```

Empty grant used as a struct-update base for tests and new fields.

#### PluginGrant::egress_policy

```rust
pub fn egress_policy(&self) -> EgressPolicy
```

Canonical typed network policy for workerd and the native socket proxy.

#### PluginGrant::effective_domains

```rust
pub fn effective_domains(&self) -> BTreeSet<String>
```

The fetch allowlist this spawn uses: [`Self::domains`](#plugingrant) plus what
approved setting destinations add.

#### PluginGrant::approved_own_user_agent_hosts

```rust
pub fn approved_own_user_agent_hosts(&self) -> BTreeSet<String>
```

Approved own-agent hosts; a legacy `None` grant approves none here.

Revisions hash this set, so a legacy grant and its effective grant
agree. [`Self::effective_own_user_agent_hosts`](#plugingranteffective_own_user_agent_hosts) is what a guest gets.

#### PluginGrant::effective_own_user_agent_hosts

```rust
pub fn effective_own_user_agent_hosts(&self) -> BTreeSet<String>
```

Hosts where the guest keeps its own agent at run time.

##### Returns

The approved hosts the current manifest still declares; for a legacy
`None` grant, every declared host. Without a declared set (a grant
read from storage) the approved set as is, or none.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PluginGrantStore

```rust
pub struct PluginGrantStore {
    pub grants: Vec<PluginGrant>,
}
```

On-disk grant store.

**Fields**

- `grants`: Persisted per-plugin grant snapshots.

#### PluginGrantStore::path

```rust
pub fn path(files_dir: &Path) -> PathBuf
```

Absolute path to `plugin-grants.json` under `files_dir`.

#### PluginGrantStore::load

```rust
pub fn load(files_dir: &Path) -> Result<Self>
```

Loads grants from disk, or an empty store when the file is missing.

Operator-selected `files_dir` may contain `..` spelling (resolved via
canonicalize). Escaping or dangling leaf symlinks at `plugin-grants.json`
are hard errors; a true missing file yields an empty store.

##### Arguments

* `files_dir` - Bookclerk files directory that owns `plugin-grants.json`.

##### Returns

Parsed [`PluginGrantStore`](#plugingrantstore), defaulting when the file does not exist.

##### Errors

Returns [`PluginError`](#pluginerror) when the file cannot be read or parsed.

#### PluginGrantStore::save

```rust
pub fn save(&self, files_dir: &Path) -> Result<()>
```

Writes this grant store to `plugin-grants.json` under `files_dir`.

Uses unique same-dir `create_new` staging and Unix `rename` / Windows
`MoveFileExW` so a leaf symlink at the final path is replaced as a
directory entry (not followed). Cleanup removes only staging this call
created.

##### Arguments

* `files_dir` - Bookclerk files directory that owns `plugin-grants.json`.

##### Errors

Returns [`PluginError`](#pluginerror) when serialization or the write fails.

#### PluginGrantStore::get_by_plugin_key

```rust
pub fn get_by_plugin_key(&self, plugin_key: &str) -> Option<&PluginGrant>
```

Returns the grant whose canonical PluginKey matches `plugin_key`.

Does not fall back to display aliases — spawn and privilege checks must
not inherit another provenance's grant.

#### PluginGrantStore::get

```rust
pub fn get(&self, plugin_key: &str) -> Option<&PluginGrant>
```

Returns the grant for `plugin_key` (canonical), or an unambiguous alias.

Display / CLI helper only. Spawn, overlay, and other privilege checks
must call [`Self::get_by_plugin_key`](#plugingrantstoreget_by_plugin_key) so an alias cannot inherit another
provenance's grant.

##### Arguments

* `plugin_key` - Canonical PluginKey text, or a display alias.

##### Returns

A reference to the matching [`PluginGrant`](#plugingrant), or `None`.

#### PluginGrantStore::upsert

```rust
pub fn upsert(&mut self, grant: PluginGrant)
```

Inserts or replaces the grant for `grant.plugin_key`.

Incoming grants with a PluginKey match only that key: they never
overwrite a different provenance, and never collapse onto a keyless
same-alias legacy row. A keyless incoming grant (legacy files / tests)
matches only other keyless rows by alias so it cannot replace a
provenance-qualified grant.

##### Arguments

* `grant` - Full consent snapshot to persist in memory (call [`Self::save`](#plugingrantstoresave) to flush).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SettingNetworkOverlay

```rust
pub struct SettingNetworkOverlay {
    pub domains: BTreeSet<String>,
    pub tcp: BTreeSet<TcpGrant>,
    pub local_names: BTreeSet<String>,
    pub pending: BTreeSet<PendingSettingDestination>,
}
```

Network destinations one spawn adds from approved network settings.

**Fields**

- `domains`: Fetch `host:port` entries ([`EgressPolicy::domains`](../bookclerk_plugin_manifest/egress.md#egresspolicydomains)).
- `tcp`: Raw TCP grants (`EgressPolicy::tcp`).
- `local_names`: Names and local-network addresses bound to the local network
  ([`EgressPolicy::local_names`](../bookclerk_plugin_manifest/egress.md#egresspolicy)).
- `pending`: Destinations settings name that await approval; they grant nothing
  and only let a refusal name its setting
  ([`EgressPolicy::pending_settings`](../bookclerk_plugin_manifest/egress.md#egresspolicy)).

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### DbStream

```rust
pub struct DbStream {
    /* private fields */
}
```

One open streamed reply from a database adapter.

#### DbStream::limits

```rust
pub fn limits(&self) -> ExecuteStreamLimits
```

The budget the frames are held to.

#### DbStream::frames

```rust
pub fn frames(self) -> ExecuteFrames
```

Reads the reply frame by frame (see [`ExecuteFrames`](../bookclerk_plugin_abi/db_stream_pipe.md#executeframes)), rows handed
out once as they arrive, until the deadline.

#### DbStream::validated

```rust
pub fn validated(self) -> ExecuteStream
```

The reply as validated frames to relay onward (to a plugin's
`GuestDatabase.executeStreamed`): only whole frames the decoder
accepted, and an `Err` frame in place of whatever breaks, a passed
deadline included (the source is dropped then, as by [`Self::frames`](#dbstreamframes)).

#### DbStream::collect

```rust
pub async fn collect(self) -> Result<ExecuteReply>
```

Reads the whole reply into memory, for a caller that needs every
row at once.

##### Errors

The adapter's error, a budget overrun, a decode failure, a broken or
truncated stream, cancellation, the fence, or a passed deadline.

Implements: `Debug`

### AuthorizedLocalPackages

```rust
pub struct AuthorizedLocalPackages {
    /* private fields */
}
```

Operator-placed archives keyed by canonical plugin key.

A key that two packages both resolve to is removed from the map and
recorded in [`Self::is_conflicted`](#authorizedlocalpackagesis_conflicted). Neither package is installed.

#### AuthorizedLocalPackages::get

```rust
pub fn get(&self, key: &str) -> Option<&LocalPackage>
```

Package for `key`, when exactly one authorized archive resolved to it.

#### AuthorizedLocalPackages::is_conflicted

```rust
pub fn is_conflicted(&self, key: &str) -> bool
```

True when two archives resolved to `key` and neither was kept.

#### AuthorizedLocalPackages::is_empty

```rust
pub fn is_empty(&self) -> bool
```

True when no archive was loaded and no key collided.

#### AuthorizedLocalPackages::keys

```rust
pub fn keys(&self) -> Keys<'_, String, LocalPackage>
```

Canonical keys that have exactly one package.

#### AuthorizedLocalPackages::insert

```rust
pub fn insert(&mut self, key: String, package: LocalPackage)
```

Inserts `package` under `key`, clearing a previous conflict on that key.

Implements: `Clone`, `Debug`, `Default`

### DeploymentCatalogSnapshot

```rust
pub struct DeploymentCatalogSnapshot {
    /* private fields */
}
```

Membership inputs observed while reconciling this node. Comparing two
snapshots requires no second database or filesystem discovery pass.

Implements: `Debug`, `Eq`, `PartialEq`

### DeploymentSpawn

```rust
pub struct DeploymentSpawn {
    pub plugin_instance_id: String,
    pub plugin_key: String,
    pub plugin_root: Option<PathBuf>,
    pub config: ExtensibleConfig,
    pub secrets: ExtensibleConfig,
    pub config_revision: i64,
    pub installed: Option<Arc<PluginVersion>>,
    pub grant_revision: String,
    pub webhooks: BTreeSet<String>,
}
```

Spawn request after config resolution.

**Fields**

- `plugin_instance_id`: Instance this deployment runs. Not derived from the plugin key.
- `plugin_key`: Canonical plugin key.
- `plugin_root`: Installed tree, when discovery or install produced one.
- `config`: Granted `CONFIG` payload.
- `secrets`: Granted `SECRETS` payload.
- `config_revision`: Document revision the spawn applies.
- `installed`: Installed version the tree was materialized from; `None` for a
  host-local tree.
- `grant_revision`: [`crate::grant_revision`](#grant_revision) of the approval the guest starts under. The
  reconciler replaces a guest whose approval has changed since.
- `webhooks`: Names of the `[[webhooks]]` rows that approval lets the plugin
  receive; the public route serves no others.

Implements: `Clone`, `Debug`

### LiveDeploymentRuntime

```rust
pub struct LiveDeploymentRuntime {
    pub config: Arc<RwLock<Config>>,
    pub store: Arc<RwLock<LibraryStore>>,
    pub sources: Arc<RwLock<SourceRegistry>>,
    pub integrations: Arc<RwLock<IntegrationRegistry>>,
    pub destinations: Arc<RwLock<DestinationRegistry>>,
    pub ai: Arc<AiRouter>,
    /* private fields */
}
```

Production runtime: spawn through the existing host adapters and register
the session on the live registry.

**Fields**

- `config`: Live daemon config.
- `store`: Open library, used for instance bindings.
- `sources`: Storefront sessions the reconciler owns.
- `integrations`: Integration sessions the reconciler owns.
- `destinations`: Destination sessions the reconciler owns.
- `ai`: The node's model router over [`Self::integrations`]: behind every
  granted `AI` binding, and what the host's own features run models
  through.

#### LiveDeploymentRuntime::new

```rust
pub fn new(
    config: Arc<RwLock<Config>>,
    store: Arc<RwLock<LibraryStore>>,
    sources: Arc<RwLock<SourceRegistry>>,
    integrations: Arc<RwLock<IntegrationRegistry>>,
    destinations: Arc<RwLock<DestinationRegistry>>,
) -> Self
```

Runtime bound to the daemon's live registries.

#### LiveDeploymentRuntime::set_plugin_databases

```rust
pub fn set_plugin_databases(&self, database: Arc<ExternalDatabase>)
```

Serves guests' approved `[[databases]]` from `database`. Until it is
set, guests start without theirs.

#### LiveDeploymentRuntime::set_model_delivery

```rust
pub fn set_model_delivery(&self, delivery: ModelDelivery)
```

Lets this node install the models its model plugins pin. Until it is
set, no model is looked for or downloaded.

#### LiveDeploymentRuntime::model_delivery

```rust
pub fn model_delivery(&self) -> Option<ModelDelivery>
```

What installs models on this node, when the daemon set it.

#### LiveDeploymentRuntime::set_ingress_host

```rust
pub fn set_ingress_host(&self, host: Arc<dyn IngressHost>)
```

Stores what the daemon supplies to run the library's ingress. Until
it is set, ingress plugins are not spawned.

#### LiveDeploymentRuntime::on_demand

```rust
pub fn on_demand(&self, plugin_instance_id: &str) -> Option<Arc<dyn OnDemandStatus>>
```

The on-demand proxy registered for `plugin_instance_id`, if this
process tracks one.

Only reads the map, so a poisoned lock still yields it.

#### LiveDeploymentRuntime::reconcile_lock

```rust
pub fn reconcile_lock(&self) -> &Mutex<()>
```

Lock a caller holds for the duration of one reconcile pass.

#### LiveDeploymentRuntime::set_integration_context

```rust
pub fn set_integration_context(&self, ctx: IntegrationContext)
```

Stores the daemon lifecycle context used when a deployment starts an integration.

##### Panics

Panics when the integration-context lock is poisoned.

#### LiveDeploymentRuntime::retire_plugin_instance

```rust
pub async fn retire_plugin_instance(&self, plugin_instance_id: &str)
```

Stops every registry entry for `plugin_instance_id` and drops the guest.

Sources, integrations, and storage slots all hold the session. Removing
only the source leaves an integration claiming events or a destination
still accepting writes. Other instances of the same plugin key stay.

#### LiveDeploymentRuntime::forget_guest

```rust
pub async fn forget_guest(&self, plugin_instance_id: &str)
```

Drops the tracked guest for `plugin_instance_id` without taking the source registry.

Config reload already holds that registry. Dropping this entry stops a
resident process once the registry no longer keeps the session; an
on-demand proxy is retired so no snapshot of it can wake it again.

##### Panics

Panics when the deployment guest lock is poisoned.

#### LiveDeploymentRuntime::opened_config_json

```rust
pub fn opened_config_json(&self, plugin_instance_id: &str) -> Option<Value>
```

`CONFIG` JSON the live `open` call delivered for `plugin_instance_id`.

##### Panics

Panics when the deployment guest lock is poisoned.

#### LiveDeploymentRuntime::running_version

```rust
pub fn running_version(&self, plugin_instance_id: &str) -> Option<String>
```

Installed version the guest for `plugin_instance_id` runs, which stays
an older one while the active version waits for approval.

##### Returns

`None` when this process runs no guest for the instance, or runs it
from a host-local tree.

##### Panics

Panics when the deployment guest lock is poisoned.

#### LiveDeploymentRuntime::tracked_guest_pid

```rust
pub fn tracked_guest_pid(&self, plugin_instance_id: &str) -> Option<u32>
```

Native guest pid for `plugin_instance_id`, when this process spawned it.

##### Panics

Panics when the deployment guest lock is poisoned.

#### LiveDeploymentRuntime::webhook_endpoint

```rust
pub fn webhook_endpoint(
    &self,
    plugin_instance_id: &str,
    name: &str,
) -> Option<WebhookEndpoint>
```

The `[[webhooks]]` row `name` of the instance this node runs, with
the value of the setting its signature rule names (a shared secret or
a public key) when it names one and the operator set it.

##### Returns

`None` when this node runs no guest for `plugin_instance_id` or its
manifest declares no row `name`.

#### LiveDeploymentRuntime::wake_webhook

```rust
pub fn wake_webhook(&self, plugin_instance_id: &str, event: WebhookDelivered)
```

Tells the instance's resident guest that requests wait for webhook
`event.name`, without waiting for its answer.

A sleeping on-demand guest is not started: it pulls on its next call,
and a storage guest's feed is read on its next sync pass.

#### LiveDeploymentRuntime::respond_webhook

```rust
pub async fn respond_webhook(
    &self,
    plugin_instance_id: &str,
    request: WebhookRequest,
    timeout: Duration,
) -> Result<WebhookResponse, WebhookRefusal>
```

Has the instance's guest answer one verified request for a
`respond = true` webhook, starting the guest when it sleeps.

A guest that starts too slowly for this request still finishes
starting, so the sender's next try finds it running.

##### Arguments

* `plugin_instance_id` - The instance the webhook belongs to.
* `request` - The verified request.
* `timeout` - Longest the sender waits, the start included.

##### Errors

[`WebhookRefusal::Unavailable`](../bookclerk_workerd/webhook_request.md#webhookrefusal) when this node runs no such guest, it
cannot start, or its handler is missing or fails;
[`WebhookRefusal::TimedOut`](../bookclerk_workerd/webhook_request.md#webhookrefusal) when no answer came in `timeout`.

Implements: `DeploymentRuntime`

### LocalPackage

```rust
pub struct LocalPackage {
    pub archive: PathBuf,
    pub manifest: BookclerkPackageManifest,
}
```

Local archive the reconciler may install when the ledger has no row.

**Fields**

- `archive`: Archive path (`tar.gz` or `zip`).
- `manifest`: Install-grade package manifest for `archive`.

Implements: `Clone`, `Debug`

### DiscoveredPlugin

```rust
pub struct DiscoveredPlugin {
    pub manifest: PluginManifest,
    pub root: PathBuf,
    pub command: PathBuf,
    pub identity: PluginInstallIdentity,
    pub version_grant: Option<PluginGrant>,
    pub state_scope: StateScope,
}
```

A discovered plugin ready to spawn.

**Fields**

- `manifest`: Parsed `plugin.toml` for this install directory.
- `root`: Directory containing `plugin.toml` (cwd + relative `command` base).
- `command`: Absolute path to the plugin executable.
- `identity`: Host-evaluated provenance-qualified identity.
- `version_grant`: Consent grant recorded on the library release this tree was
  materialized from; `None` for host-local trees, whose grant lives in
  `plugin-grants.json`.
- `state_scope`: Whose library the guest works for, which decides where its
  host-managed `data` and `tmp` directories live.

#### DiscoveredPlugin::new

```rust
pub fn new(manifest: PluginManifest, root: PathBuf, command: PathBuf) -> Self
```

Builds a discovered plugin, evaluating content hashes and provenance.

Incomplete synthetic trees should use [`Self::for_test`](#discoveredpluginfor_test) instead of
weakening production evaluation.

##### Panics

Panics when the install tree cannot be evaluated. Prefer [`Self::try_new`](#discoveredplugintry_new).

#### DiscoveredPlugin::try_new

```rust
pub fn try_new(
    manifest: PluginManifest,
    root: PathBuf,
    command: PathBuf,
    files_dir: Option<&Path>,
) -> Result<Self>
```

Production constructor: fail closed on malformed receipts, hash errors,
and unrecognized install receipts.

##### Errors

Returns when identity evaluation fails closed.

#### DiscoveredPlugin::for_test

```rust
pub fn for_test(manifest: PluginManifest, root: PathBuf, command: PathBuf) -> Self
```

Explicit test/dev constructor for incomplete plugin trees.

Does not hash the tree or consult receipts. Never grants platform trust.

#### DiscoveredPlugin::from_release

```rust
pub fn from_release(
    manifest: PluginManifest,
    root: PathBuf,
    plugin_key: &str,
    version: &str,
    payload_root_sha256: &str,
    archive_sha256: &str,
    grant: PluginGrant,
) -> Result<Self>
```

Builds a plugin from a tree materialized from a library release.

The caller has already verified the tree's payload-root digest
against the release row; identity, version, and the consent grant
come from that row, not from a receipt or the host grant file.

##### Errors

Returns an error when the spawn command cannot be resolved, the
manifest cannot be hashed, or `plugin_key` is malformed.

#### DiscoveredPlugin::alias

```rust
pub fn alias(&self) -> &str
```

Display / CLI alias (`plugin.toml` id).

#### DiscoveredPlugin::plugin_key

```rust
pub fn plugin_key(&self) -> &PluginKey
```

Provenance-qualified key.

Implements: `Clone`, `Debug`

### DiscoveredTheme

```rust
pub struct DiscoveredTheme {
    pub manifest: PluginManifest,
    pub root: PathBuf,
    pub identity: PluginInstallIdentity,
}
```

A theme package in one of this host's plugin folders.

It is not a [`DiscoveredPlugin`]: nothing in it runs, so it has no
command, grant or instance.

**Fields**

- `manifest`: Its parsed `plugin.toml`.
- `root`: Folder that holds the package.
- `identity`: Where it came from, checked against its files.

Implements: `Clone`, `Debug`

### LinkStateDir

```rust
pub struct LinkStateDir(/* private */);
```

The directory leaf that holds one joined library's plugin state:
`link-` and 32 lowercase hex digits (128 bits of the SHA-256 of the
library's id, as `PluginKey::fs_id` keeps). An owner picks its
own library id, so the digest must be long enough that no library can
search for an id that lands in another library's directory.

Derived from the library id rather than copying it, so the leaf is
always filesystem-safe and fixed-length whatever the owner sent.

#### LinkStateDir::for_library

```rust
pub fn for_library(library_id: &str) -> Self
```

The state directory leaf of the library with `library_id`.

#### LinkStateDir::as_str

```rust
pub fn as_str(&self) -> &str
```

The directory leaf (`link-` + 32 hex digits).

#### LinkStateDir::is_leaf

```rust
pub fn is_leaf(leaf: &str) -> bool
```

True when `leaf` has the shape of a link state directory, so a
sweep never mistakes a plugin's own state directory for one.

Implements: `Clone`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### PluginNaming

```rust
pub struct PluginNaming {
    pub plugin_key: String,
    pub id: String,
    pub name: String,
}
```

What an installed plugin calls itself.

**Fields**

- `plugin_key`: Its canonical plugin key.
- `id`: Its manifest `id`.
- `name`: Its manifest `name`, or the `id` when it gives none.

#### PluginNaming::new

```rust
pub fn new(plugin_key: String, manifest: PluginManifest) -> Self
```

What the plugin `manifest` describes calls itself.

##### Arguments

* `plugin_key` - Its canonical plugin key.
* `manifest` - Its parsed `plugin.toml`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### EnrolledPlugin

```rust
pub struct EnrolledPlugin {
    pub plugin: DiscoveredPlugin,
    pub instance: PluginInstance,
    pub deployment: PluginDeployment,
    pub schema: PinnedPluginSchema,
}
```

One plugin after enrollment on this node.

**Fields**

- `plugin`: Discovered install.
- `instance`: Default instance for the plugin key.
- `deployment`: This node's deployment of the default instance.
- `schema`: Pinned settings schema.

Implements: `Clone`, `Debug`

### EventOutbox

```rust
pub struct EventOutbox {
    /* private fields */
}
```

Host-owned facts a session needs before it can hand a guest an `EVENTS`
binding: the outbox store, the producer allowlist and what it may read.

#### EventOutbox::new

```rust
pub fn new(
    store: LibraryStore,
    plugin_id: &str,
    declared: impl IntoIterator<Item = String>,
    grant: &PluginGrant,
    readers: EventReaders,
) -> Option<Self>
```

Builds the outbox hook for `plugin_id`, or `None` when `grant` lets
the plugin neither publish one of its `declared` producers nor read a
subscription (the guest then sees no `EVENTS` binding).

#### EventOutbox::publisher

```rust
pub fn publisher(&self, invocation: &Invocation) -> OutboxEventPublisher
```

Publisher bound to one `PluginWorker.open` invocation (account scope
and default correlation / causation come from `invocation`).

Implements: `Clone`

### EventReaders

```rust
pub struct EventReaders {
    pub subscriptions: Vec<EventCatalogSubscription>,
    pub retention_days: u64,
    pub settle_secs: u64,
}
```

What an `EVENTS` binding may read back from the outbox.

**Fields**

- `subscriptions`: Subscriptions the approved scopes let through
  ([`granted_event_subscriptions`](#granted_event_subscriptions)).
- `retention_days`: `[events].retention_days`: reads never go further back.
- `settle_secs`: Seconds an event must age before a read returns it
  (`bookclerk_library::EVENT_STREAM_SETTLE_SECS` in a session), so a
  late-committing publication is never behind a returned cursor.

Implements: `Clone`, `Debug`, `Default`

### OutboxEventPublisher

```rust
pub struct OutboxEventPublisher {
    /* private fields */
}
```

[`EventPublisher`](../bookclerk_plugin_abi/README.md#eventpublisher) server for one invocation: validates a guest
[`PluginEvent`](../bookclerk_plugin_abi_wire/generated.md#pluginevent) and appends it to the library outbox.

#### OutboxEventPublisher::spec

```rust
pub fn spec(&self, event: PluginEvent) -> Result<PublishDomainEventSpec, PluginError>
```

Validates `event` and builds the outbox row the host will insert.

##### Errors

* `forbidden` when `eventType` is not a consented producer.
* `payload_too_large` when `payload` exceeds [`MAX_EVENT_PAYLOAD_BYTES`](../bookclerk_plugin_abi/README.md#max_event_payload_bytes).
* `invalid_params` when `payload` is not UTF-8 JSON.

Implements: `EventPublisher`

### DatabaseRegistry

```rust
pub struct DatabaseRegistry {
    /* private fields */
}
```

Long-lived external database plugin for the active `[database].plugin`.

#### DatabaseRegistry::active

```rust
pub fn active(&self) -> Option<Arc<ExternalDatabase>>
```

Currently active external database guest for `[database].plugin`.

Implements: `Clone`, `Default`

### DeployedDestination

```rust
pub struct DeployedDestination {
    pub id: DestinationId,
    pub backend: Arc<dyn StorageBackend>,
    pub settings: DestinationSettings,
}
```

One deployed destination as acquire sees it.

**Fields**

- `id`: The destination's id: its plugin instance id.
- `backend`: Storage backend over the destination's guest.
- `settings`: Key layout from the instance document.

Implements: `Clone`

### DeployedIntake

```rust
pub struct DeployedIntake {
    pub id: DestinationId,
    pub backend: Arc<dyn StorageBackend>,
    pub settings: DestinationSettings,
}
```

One deployed drop folder as the intake runner sees it.

**Fields**

- `id`: The drop folder's plugin instance id.
- `backend`: Storage backend over the folder's guest.
- `settings`: Key layout from the instance document (its `prefix`).

Implements: `Clone`

### DestinationRegistry

```rust
pub struct DestinationRegistry {
    /* private fields */
}
```

Long-lived external output plugins loaded at host startup.

#### DestinationRegistry::destination_backend

```rust
pub fn destination_backend(&self, id: &str) -> Option<Arc<dyn StorageBackend>>
```

The storage backend of the destination deployed under plugin
instance id `id`, or `None` when no destination (a drop folder is
not one) is deployed under it.

#### DestinationRegistry::destinations

```rust
pub fn destinations(&self) -> Vec<DeployedDestination>
```

Every deployed destination, one per plugin instance, by id. No kind
of storage plugin comes first: each translates the host's keys
itself.

Several instances of one plugin are separate destinations. Drop
folders ([`StorageRole::Intake`](#storagerole)) are not destinations and are left
out; see [`Self::intakes`](#destinationregistryintakes).

#### DestinationRegistry::refresh_roles

```rust
pub async fn refresh_roles(&self, store: &LibraryStore)
```

Reads every deployed slot's role from its stored `core.intake`
document again, so [`Self::destinations`](#destinationregistrydestinations) and [`Self::intakes`](#destinationregistryintakes)
answer by the role stored now rather than the one the guest started
under. A slot whose document cannot be read drops out of both until
a later refresh reads it.

Call it before a routing decision: an acquire choosing where to
write, the drop folder runner choosing what to list.

#### DestinationRegistry::intakes

```rust
pub fn intakes(&self) -> Vec<DeployedIntake>
```

Every deployed drop folder, sorted by id.

#### DestinationRegistry::plugin_session

```rust
pub fn plugin_session(
    &self,
    plugin_id: &str,
    account_id: &str,
) -> Option<DestinationSession>
```

Plugin session for `plugin_id` and `account_id`, when that guest was loaded.

`plugin_id` may be the canonical PluginKey (how sessions are stored) or
a display alias. Aliases are installation-unique; two occupants sharing
an alias is invalid state and fails closed rather than returning a twin.

#### DestinationRegistry::require_plugin_session

```rust
pub fn require_plugin_session(
    &self,
    plugin_id: &str,
    account_id: &str,
) -> Result<DestinationSession, String>
```

[`Self::plugin_session`](#destinationregistryplugin_session) that reports same-key ambiguity.

##### Errors

Returns an error when no guest is loaded, or when more than one session
matches `plugin_id`.

#### DestinationRegistry::reattach_owned

```rust
pub fn reattach_owned(&self, candidate: &mut Self, deployed_instances: &BTreeSet<String>)
```

Copies deployed sessions from this registry onto `candidate`.

`deployed_instances` is the set of present plugin instance ids. Reload
builds `candidate` without those plugin keys. Only sessions the
reconciler bound to one of those ids are copied, including the
backend they own. A transitional session for the same key is left
behind.

Implements: `Clone`, `Default`

### DestinationSettings

```rust
pub struct DestinationSettings {
    pub prefix: String,
    pub naming: DestinationNaming,
    pub config_revision: i64,
    /* private fields */
}
```

Key layout settings the host reads from a deployed destination's instance
document: a storage plugin declares `prefix` and the naming overrides
as `[[settings]]`, and acquire needs them to plan storage keys.

**Fields**

- `prefix`: Key prefix under the destination root or bucket.
- `naming`: Naming overrides; unset values inherit global `[output]`.
- `config_revision`: The instance document revision the guest was opened with (0 when
  unknown). A branch upload's grant pins it, so a configuration change
  between the grant's files (a moved `root`, another bucket) refuses
  the rest instead of splitting the title across two backends.

#### DestinationSettings::from_granted_config

```rust
pub fn from_granted_config(granted: &Value) -> Self
```

Reads the layout settings from a resolved `CONFIG` object.

#### DestinationSettings::effective_intake

```rust
pub fn effective_intake(
    &self,
    settings: IntakeSettings,
    capabilities: StorageCapabilities,
) -> IntakeSettings
```

Applies the drop folder policy supported by this deployment.

Bucket cleanup needs a provider-enforced delete that this instance's
service was found to keep, not only one its plugin declares. Without
it the source stays in place, including unsuccessful imports and old archives.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### ExternalDatabase

```rust
pub struct ExternalDatabase {
    /* private fields */
}
```

External database backend spawned for `[database].plugin`.

#### ExternalDatabase::start_commit_feed

```rust
pub fn start_commit_feed(&self)
```

Starts the commit feed on this library database: other nodes'
commits, heard through the database's native subscriptions, wake
this process's workers ([`bookclerk_library::commit_signal`](../bookclerk_library_schema/commit_signal.md)). It
does nothing when the database offers no subscriptions, and ends
once this database's session is dropped (after the wait in
progress answers, at most 30 s). A long-running host (the
daemon) starts it once the library is open; short-lived commands
have no workers to wake.

#### ExternalDatabase::spawn

```rust
pub async fn spawn(plugin: &DiscoveredPlugin, config: &Config) -> PluginResult<Self>
```

Spawn and describe a database plugin (connection happens later).

##### Errors

Returns an error when the operation fails.

#### ExternalDatabase::spawn_with

```rust
pub async fn spawn_with(
    plugin: &DiscoveredPlugin,
    config: &Config,
    services: SessionServices,
) -> PluginResult<Self>
```

[`Self::spawn`](#externaldatabasespawn) with explicit session services (spawn transport, …).

Product callers use [`Self::spawn`](#externaldatabasespawn); this exists so transport
diagnostics can compare the front door against direct native.

##### Errors

Returns an error when the guest cannot start or negotiate.

#### ExternalDatabase::bind_runtime_config

```rust
pub fn bind_runtime_config(&self, config: &mut Config)
```

Carries the same effective connection into a daemon config used by
runtime reopen, job binding, backup, drop and branch enrollment paths.

#### ExternalDatabase::accepts_runtime_config

```rust
pub fn accepts_runtime_config(&self, candidate: &mut Config) -> bool
```

Compares a candidate's current credential source with the connection
already open. Read failure refuses the reload without publishing an error
containing the URL. Accepted runtime configs inherit the existing pin.

#### ExternalDatabase::connect

```rust
pub async fn connect(
    &self,
    config: &Config,
) -> Result<(DatabaseConnection, DbCapabilities), DbErr>
```

Open the library connection through the guest (`database.openSession`).

##### Errors

Returns an error when the operation fails.

#### ExternalDatabase::connect_without_migrate

```rust
pub async fn connect_without_migrate(
    &self,
    config: &Config,
) -> Result<(DatabaseConnection, DbCapabilities), DbErr>
```

Open the library connection without applying host schema (CLI migrate / version).

##### Errors

Returns an error when the guest cannot open a session.

#### ExternalDatabase::library_backup_ops

```rust
pub fn library_backup_ops(&self) -> SharedAdapterBackupOps
```

Adapter snapshot/identity/restore hooks for the library session.

#### ExternalDatabase::binding_backup_ops

```rust
pub fn binding_backup_ops(&self, key: impl Into<String>) -> SharedAdapterBackupOps
```

Adapter snapshot/identity/restore hooks for one named binding session.

#### ExternalDatabase::library_unit_handles

```rust
pub fn library_unit_handles(&self, caps: DbCapabilities) -> SharedAdapterUnitHandles
```

Adapter-held read views and staged units for the library unit.

#### ExternalDatabase::library_unit_handles_with_rebind

```rust
pub fn library_unit_handles_with_rebind(
    &self,
    caps: DbCapabilities,
    rebind: SharedUnitRebind,
) -> SharedAdapterUnitHandles
```

[`ExternalDatabase::library_unit_handles`](#externaldatabaselibrary_unit_handles) that repoint the library
through `rebind` when a staged restore lands in a new unit.

#### ExternalDatabase::binding_unit_handles

```rust
pub fn binding_unit_handles(
    &self,
    key: impl Into<String>,
    caps: DbCapabilities,
) -> SharedAdapterUnitHandles
```

Adapter-held read views and staged units for one named binding.

#### ExternalDatabase::binding_unit_handles_with_rebind

```rust
pub fn binding_unit_handles_with_rebind(
    &self,
    key: impl Into<String>,
    caps: DbCapabilities,
    rebind: SharedUnitRebind,
) -> SharedAdapterUnitHandles
```

[`ExternalDatabase::binding_unit_handles`](#externaldatabasebinding_unit_handles) that repoint the binding
through `rebind` when a staged restore lands in a new unit.

#### ExternalDatabase::migrate_to

```rust
pub async fn migrate_to(
    &self,
    db: &DatabaseConnection,
    caps: &DbCapabilities,
    target: i64,
    opts: SchemaApplyOptions,
) -> Result<SchemaWalk, DbErr>
```

Migrates toward `target` using guest `executeAtomic` batches (CLI migrate / downgrade).

##### Errors

Returns when capability flags are unknown or a schema batch fails.

#### ExternalDatabase::open_binding_databases

```rust
pub async fn open_binding_databases(
    &self,
    config: &Config,
    store: &LibraryStore,
    owner_plugin_id: &str,
    bindings: &[String],
    owner: &PluginSession,
) -> PluginResult<Vec<(String, GuestDatabaseFactory)>>
```

Opens (provisioning on first use) isolated sessions for the named
plugin database bindings of `owner_plugin_id`.

Backend-native units: SQLite gets a file per binding under
`<files_dir>/plugin-databases/<plugin-key-fs-id>/<BINDING>.db`, PostgreSQL a
dedicated database (`pb_` + 32 hex of the `(plugin, binding)` digest).
Third-party
adapters advertising `pluginDatabases` receive `binding` plus a
collision-resistant `instanceId` on the public
[`bookclerk_plugin_abi::DatabaseAdapterConfig`](../bookclerk_plugin_abi_wire/generated.md#databaseadapterconfig). Each provisioned unit
is recorded in the `plugin_databases` registry (an existing row wins so
a re-open never re-targets a binding). A SQLite unit is recorded
relative to the files dir, so it follows a library that moves.

##### Errors

Fails closed when the adapter does not advertise
`DbCapabilities::plugin_databases`, when provisioning fails, or when
the registry cannot be recorded.

#### ExternalDatabase::open_binding_seaorm

```rust
pub async fn open_binding_seaorm(
    &self,
    config: &Config,
    owner_plugin_id: &str,
    binding: &str,
    unit_ref: &str,
    provision: bool,
) -> PluginResult<(DatabaseConnection, DbCapabilities)>
```

Opens one plugin binding as a SeaORM connection through the guest session.

Physical provisioning is adapter-owned (`provision`). Logical identity is
`(plugin_id, binding)`. Does not switch on sqlite/postgres beyond
building the adapter's own connect context.

##### Errors

Returns when the guest cannot open the binding or the proxy fails.

#### ExternalDatabase::drop_provisioned_unit

```rust
pub async fn drop_provisioned_unit(
    config: &Config,
    adapter_plugin_key: &str,
    unit_ref: &str,
) -> PluginResult<()>
```

Physically deletes a provisioned binding unit. The registry row is the
caller's to remove **after** this returns success.

Spawns the **original** adapter PluginKey and calls `Database.dropUnit`.
SQLite unlinks the file and journal sidecars. PostgreSQL issues
`DROP DATABASE`. Adapters
that do not implement `dropUnit` fail closed so a registry row cannot
outlive a unit the host cannot prove is gone.

##### Errors

Returns when the adapter is not installed, spawn fails, credentials
are missing, or the guest refuses the delete.

#### ExternalDatabase::adapter_plugin_key

```rust
pub fn adapter_plugin_key(&self) -> &str
```

Canonical PluginKey of this adapter guest.

#### ExternalDatabase::first_party_kind

```rust
pub fn first_party_kind(&self) -> Option<DatabasePluginKind>
```

Verified first-party adapter kind, if any.

Implements: `Clone`

### ExternalIntegration

```rust
pub struct ExternalIntegration {
    /* private fields */
}
```

External integration backed by a discovered plugin binary.

#### ExternalIntegration::bind_lookup_account

```rust
pub fn bind_lookup_account(&mut self, lookup: LookupAccount)
```

Makes every metadata call carry `lookup`'s credential, charged to its
daily budget.

#### ExternalIntegration::spawn_prepared

```rust
pub async fn spawn_prepared(
    plugin: &DiscoveredPlugin,
    config: &Config,
    services: SessionServices,
    prepared: PreparedOpen,
    allow_credential_login: bool,
) -> Result<Self>
```

Spawn with bindings already resolved for one plugin instance.

Does not look up an instance by plugin key.

##### Errors

Returns an error when the guest cannot start or `open` fails.

#### ExternalIntegration::bind_plugin_instance

```rust
pub fn bind_plugin_instance(&mut self, plugin_instance_id: &str)
```

Records the plugin instance id used to recognize this guest on reload.

#### ExternalIntegration::check_health

```rust
pub async fn check_health(&self) -> Result<()>
```

Integration health RPC.

Calls `health` on each exported entrypoint that has one
(`remoteLibrary`, `metadata`). Guests that export neither are ready
once `open` has succeeded: event, job, OIDC, and CLI-only integrations
use that describe/open check.

##### Errors

Returns an error when an entrypoint's health reports not ok, or a
`deadline_exceeded` error when the guest does not answer within
30 seconds.

Implements: `Integration`, `SocketSink`

### ExternalSource

```rust
pub struct ExternalSource {
    /* private fields */
}
```

External content source backed by a discovered plugin binary.

#### ExternalSource::spawn_prepared

```rust
pub async fn spawn_prepared(
    plugin: &DiscoveredPlugin,
    config: &Config,
    services: SessionServices,
    prepared: PreparedOpen,
) -> Result<Self>
```

Spawn with bindings already resolved for one plugin instance.

Does not look up an instance by plugin key. See
[`crate::prepare_open_for_instance`](#prepare_open_for_instance) for how the bindings are built.

##### Errors

Returns an error when the guest cannot start or `open` fails.

#### ExternalSource::with_refresh_sink

```rust
pub fn with_refresh_sink(self, sink: Arc<dyn RefreshedCredentialSink>) -> Self
```

Sends credentials the guest refreshes while using handed credentials
to `sink` (see [`Self::with_handed_credentials`](#externalsourcewith_handed_credentials)).

#### ExternalSource::with_handed_credentials

```rust
pub fn with_handed_credentials(self, credentials: Vec<AccountCredential>) -> Self
```

Uses only `credentials` (a library handed them with a job)
for every guest call: no library is read for credentials, and
`ContentSource::scan` is refused in favour of
[`Self::scan_handed`](#externalsourcescan_handed).

#### ExternalSource::with_handed_permissions

```rust
pub fn with_handed_permissions(self, permissions: HandedPermissions) -> Self
```

Lets a handed account's fetches use the outside services its owner
allows, as the owner's library sent them with the job. An account
that is missing uses none.

#### ExternalSource::scan_handed

```rust
pub async fn scan_handed(
    &self,
    opts: ScanOptions,
    sync_tokens: &HashMap<String, String>,
) -> Result<HandedScan>
```

Scans with the handed credentials and answers the guest's rows
unwritten, with how each account's pass ended (the owner validates
and writes them, removes what a pass found gone, and keeps the sync
tokens).

`opts.accounts` narrows the scan to those account ids; empty means
every handed account. An account with a token in `sync_tokens` (the
owner's, from its last complete pass) runs a delta pass from it; the
others run full passes. A pass whose token the guest refuses
restarts once as a full pass, and its report says so.

##### Errors

Returns an error when this source has no handed credentials, the
grant lacks the `secrets` binding, or the guest fails.

#### ExternalSource::bind_plugin_instance

```rust
pub fn bind_plugin_instance(&mut self, plugin_instance_id: &str)
```

Records the plugin instance id used as this source's registry address.

#### ExternalSource::check_health

```rust
pub async fn check_health(&self) -> Result<()>
```

Storefront health RPC.

##### Errors

Returns an error when the guest has no storefront or health reports
not ok, or a `deadline_exceeded` error when the guest does not answer
within 30 seconds.

#### ExternalSource::guest_pid

```rust
pub fn guest_pid(&self) -> Option<u32>
```

Native guest pid, when the session recorded one.

Implements: `ContentSource`

### HandedPass

```rust
pub struct HandedPass {
    pub account_id: String,
    pub removed: Vec<String>,
    pub sync_token: String,
    pub complete: bool,
    pub full: bool,
}
```

How one account's pass of a handed scan ended.

**Fields**

- `account_id`: The account.
- `removed`: Product ids the pass reported gone from the account (a delta pass's
  removals).
- `sync_token`: The plugin's token for the account's next pass; empty when it keeps
  none.
- `complete`: The pass listed every title the account holds.
- `full`: The pass was full (sent no token, or restarted after its token was
  refused), so with `complete` its rows are all the account holds.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### HandedScan

```rust
pub struct HandedScan {
    pub rows: Vec<ScanBook>,
    pub passes: Vec<HandedPass>,
}
```

What a scan with handed credentials found ([`ExternalSource::scan_handed`](#externalsourcescan_handed)).

**Fields**

- `rows`: Every account's rows, unwritten.
- `passes`: How each account's pass ended, in the order the accounts ran.

Implements: `Debug`, `Default`

### LiveBindingUnits

```rust
pub struct LiveBindingUnits(/* private */);
```

Where each plugin database binding lives on the active adapter, read
from the live `plugin_databases` registry before a library restore
replaces it.

A library restore that carries plugin units restores the captured
registry, whose unit references are the ones at capture time. A binding
an earlier restore rebound into a new unit (a D1 `*-r…` database) lives
elsewhere now, so plugin restore replaces and deletes the unit named
here instead.

Implements: `Clone`, `Debug`, `Default`

### PluginDatabases

```rust
pub struct PluginDatabases {
    /* private fields */
}
```

What opens a guest's approved `[[databases]]` when it starts.

Held by [`SessionServices::databases`](#sessionservices). Each binding is an isolated
database the active database plugin serves, never the library.

#### PluginDatabases::new

```rust
pub fn new(database: Arc<ExternalDatabase>, store: LibraryStore) -> Self
```

Databases served by `database` and recorded in `store`.

Implements: `Clone`

### RefreshLease

```rust
pub struct RefreshLease {
    /* private fields */
}
```

The right to refresh one account's sign-in, held from reading it until
the renewed one is stored.

It is the account's process-wide lock
([`bookclerk_source::account_refresh_lock`](../bookclerk_source/README.md#account_refresh_lock)) plus a library lease, since
the nodes of one library share its accounts. Renewed while it is held;
give it back with [`Self::release`](#refreshleaserelease). A lease that is only dropped (its
task panicked) expires on its own.

#### RefreshLease::take

```rust
pub async fn take(
    store: &LibraryStore,
    plugin_key: &str,
    account_id: &str,
) -> Result<Option<Self>>
```

Takes the account's lease, waiting up to two and a half minutes for
other refreshes of it, in this process and on other nodes, to end.

##### Arguments

* `store` - The library the account belongs to.
* `plugin_key` - The storefront's PluginKey.
* `account_id` - The account.

##### Returns

`None` when another refresh still runs after the wait.

##### Errors

Returns an error when the lease cannot be read or written.

#### RefreshLease::release

```rust
pub async fn release(self)
```

Gives the lease back, so the next refresh need not wait for it to
expire. A failure is logged; the lease then expires on its own.

Implements: `Debug`, `Drop`

### HostControlPlane

```rust
pub struct HostControlPlane {
    pub config: Config,
    pub database_registry: DatabaseRegistry,
    pub store: LibraryStore,
    pub session: ControlPlaneSession,
    pub enrolled: Vec<EnrolledPlugin>,
    pub present: Vec<PresentDeployment>,
    pub default_instances: HashMap<String, String>,
    /* private fields */
}
```

Open control plane for this process.

**Fields**

- `config`: Bootstrap config with the database-backed domains overlaid.
- `database_registry`: Database adapters discovered for bootstrap.
- `store`: Open library.
- `session`: Node identity, library id, and core documents.
- `enrolled`: Plugins enrolled on this pass.
- `present`: Deployments desired present on this node, in deployment-id order.
- `default_instances`: Default instance id per plugin key, for routing a bare key.

#### HostControlPlane::node_id

```rust
pub fn node_id(&self) -> &str
```

This node's id.

#### HostControlPlane::load_sources

```rust
pub async fn load_sources(&self, services: &SessionServices) -> Result<SourceRegistry>
```

Spawns every present storefront deployment and registers it under its
instance id, with the plugin's default instance recorded for routing.

A guest that fails to start is logged and skipped so the rest of the
command still runs.

##### Errors

Returns an error when the files directory is unavailable.

#### HostControlPlane::load_integrations

```rust
pub async fn load_integrations(
    &self,
    services: &SessionServices,
) -> Result<IntegrationRegistry>
```

Spawns every present integration deployment.

##### Errors

Returns an error when the files directory is unavailable.

#### HostControlPlane::load_destinations

```rust
pub async fn load_destinations(&self) -> Result<DestinationRegistry>
```

Spawns every present storage deployment.

##### Errors

Returns an error when a present destination guest cannot start: a
destination the database wants here that does not come up would
otherwise silently drop acquire output.

### NodeEnrollment

```rust
pub struct NodeEnrollment {
    pub config: Config,
    pub session: ControlPlaneSession,
    pub enrolled: Vec<EnrolledPlugin>,
}
```

Result of [`enroll_node`]: the bootstrap half of a host control plane.

**Fields**

- `config`: Bootstrap config with the database-backed domains overlaid.
- `session`: Node identity, library id, and core documents.
- `enrolled`: Plugins enrolled on this pass.

### PresentDeployment

```rust
pub struct PresentDeployment {
    pub deployment: PluginDeployment,
    pub instance: PluginInstance,
    pub plugin: Option<DiscoveredPlugin>,
}
```

A deployment the database wants present on this node, joined with the
instance row and the local install it will run.

**Fields**

- `deployment`: Desired row.
- `instance`: Instance the row runs.
- `plugin`: Install discovered on this node, when there is one.

Implements: `Clone`, `Debug`

### HostGrants

```rust
pub struct HostGrants {
    /* private fields */
}
```

The approved host values one plugin may read, and where they come from.

#### HostGrants::granted

```rust
pub fn granted(
    manifest: &PluginManifest,
    grant: &PluginGrant,
    files_dir: &Path,
) -> Option<Self>
```

The values `grant` approves among those `manifest` declares, or
`None` when there are none.

##### Arguments

* `manifest` - The installed manifest.
* `grant` - The effective grant.

* `files_dir` - Bookclerk's files directory, kept out of reach.

##### Returns

The grants, reading `~/` paths under the current user's home.

#### HostGrants::granted_with_home

```rust
pub fn granted_with_home(
    manifest: &PluginManifest,
    grant: &PluginGrant,
    files_dir: &Path,
    home: Option<PathBuf>,
) -> Option<Self>
```

As [`Self::granted`](#hostgrantsgranted), with an explicit home folder.

##### Arguments

* `manifest` - The installed manifest.
* `grant` - The effective grant.
* `files_dir` - Bookclerk's files directory, kept out of reach.
* `home` - The folder `~` stands for; `None` reads no `~/` path.

##### Returns

The grants, or `None` when nothing is both declared and approved.

#### HostGrants::read

```rust
pub fn read(&self) -> (HostValues, HostValues)
```

Reads `HOST_ENV` from the process environment and `HOST_FILES` from
disk, bounded by the schema limits, and registers both for log
redaction.

##### Returns

`(host_env, host_files)`.

#### HostGrants::with_state_files

```rust
pub fn with_state_files(self, files: Vec<PathBuf>) -> Self
```

Also keeps `files` out of reach: the configuration file and database
wherever the configuration puts them (see
[`crate::host_paths::state_files`](#state_files)).

##### Arguments

* `files` - The state files.

#### HostGrants::with_scratch

```rust
pub fn with_scratch(self, folders: Vec<PathBuf>) -> Self
```

Also keeps `folders`, Bookclerk's scratch, out of reach (see
[`crate::host_paths::scratch_folders`](#scratch_folders)).

##### Arguments

* `folders` - The scratch folders.

#### HostGrants::read_with

```rust
pub fn read_with(
    &self,
    lookup: impl Fn(&str) -> Option<String>,
) -> (HostValues, HostValues)
```

As [`Self::read`](#hostgrantsread), looking variables up with `lookup`.

##### Arguments

* `lookup` - Returns the value of one host variable, if set.

##### Returns

`(host_env, host_files)`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ProtectedPaths

```rust
pub struct ProtectedPaths {
    /* private fields */
}
```

The folders no plugin may reach on this host, resolved once.

#### ProtectedPaths::for_host

```rust
pub fn for_host(files_dir: &Path, home: Option<&Path>) -> Self
```

The protected folders of this host.

##### Arguments

* `files_dir` - Bookclerk's files directory.
* `home` - The host user's home folder, if known.

##### Returns

The list, with every entry resolved through symlinks where it exists.

#### ProtectedPaths::for_config

```rust
pub fn for_config(paths: &Paths, home: Option<&Path>) -> Self
```

The protected folders of this host for a loaded configuration:
[`Self::for_host`](#protectedpathsfor_host) over its files directory, plus the configuration
file and database wherever the configuration puts them (see
[`state_files`](#state_files)).

##### Arguments

* `paths` - The configuration's resolved paths.
* `home` - The host user's home folder, if known.

#### ProtectedPaths::with_state_files

```rust
pub fn with_state_files(self, files: &[PathBuf]) -> Self
```

Adds files that are protected wherever they are, such as a database
the configuration keeps outside the files directory.

##### Arguments

* `files` - The files, resolved through symlinks where they exist.

#### ProtectedPaths::with_scratch

```rust
pub fn with_scratch(self, folders: &[PathBuf]) -> Self
```

Adds scratch folders no host file is read from (see
[`scratch_folders`](#scratch_folders)).

##### Arguments

* `folders` - The folders, resolved through symlinks where they exist.

#### ProtectedPaths::check_host_file

```rust
pub fn check_host_file(&self, path: &Path) -> Result<PathBuf, PathRefusal>
```

Checks a path the host is about to read for a plugin's `HOST_FILES`:
[`Self::check_read`](#protectedpathscheck_read), and out of Bookclerk's scratch as well.

The answer holds only while no folder on the way changes, so the
caller opens the returned path without following links.

##### Arguments

* `path` - An absolute path.

##### Returns

The path with every symlink followed.

##### Errors

As [`Self::check_read`](#protectedpathscheck_read), with [`PathRefusal::Inside`](#pathrefusal) for a path in a
scratch folder too.

#### ProtectedPaths::check_read

```rust
pub fn check_read(&self, path: &Path) -> Result<PathBuf, PathRefusal>
```

Checks a path the host is about to read.

##### Arguments

* `path` - An absolute path.

##### Returns

The path with every symlink followed (the part that does not exist
yet kept as written), for the caller to read.

##### Errors

[`PathRefusal::Inside`](#pathrefusal) when the resolved path is a protected folder
or inside one, and [`PathRefusal::Relative`](#pathrefusal) for a relative path.

#### ProtectedPaths::check_tree

```rust
pub fn check_tree(&self, path: &Path) -> Result<PathBuf, PathRefusal>
```

Checks a folder the host is about to hand a plugin whole, such as an
output root it may write under.

##### Arguments

* `path` - An absolute path.

##### Returns

The resolved path, as for [`Self::check_read`](#protectedpathscheck_read).

##### Errors

As [`Self::check_read`](#protectedpathscheck_read), except that a folder in the files directory
is not refused for the system folder that one is under, and
[`PathRefusal::Holds`](#pathrefusal) when a protected folder is inside it.

Implements: `Clone`, `Debug`

### BrokeredOrigin

```rust
pub struct BrokeredOrigin {
    /* private fields */
}
```

The `ORIGIN` binding a relay plugin's session hands out: the library,
with accepted upgrades made sockets of the instance's broker.

#### BrokeredOrigin::new

```rust
pub fn new(library: Arc<dyn LibraryOrigin>, sockets: Option<SocketBroker>) -> Self
```

The binding for `library`, putting upgrades on `sockets`.

Implements: `Origin`

### AddedVersion

```rust
pub struct AddedVersion {
    pub version: PluginVersion,
    pub created: bool,
    pub pointer: Option<PluginInstall>,
}
```

What [`add_package_version`](#add_package_version) recorded.

**Fields**

- `version`: The version row.
- `created`: True when this call wrote the row (false for an identical re-install).
- `pointer`: Pointer after activation, when this call moved it.

Implements: `Clone`, `Debug`

### InstallRequest

```rust
pub struct InstallRequest {
    pub package: BookclerkPackageManifest,
    pub coordinate: PackageCoordinate,
    pub archive: Option<PathBuf>,
    pub target: Option<String>,
    pub offline: bool,
    pub activate: bool,
    pub approve: bool,
}
```

An operator's `install`: what `bookclerk plugins install` and
`POST /api/config/plugin-versions` both install.

**Fields**

- `package`: Resolved package manifest.
- `coordinate`: Where the package came from. A local archive's coordinate is
  path-derived and is not recorded on the version.
- `archive`: Local archive to install instead of fetching the coordinate.
- `target`: Install only this target instead of every target in the package.
- `offline`: Refuse network fetches.
- `activate`: Make the version active even when another version already is.
- `approve`: Record the requested consent as approved when no earlier approval
  carries forward.

Implements: `Clone`, `Debug`

### InstalledVersion

```rust
pub struct InstalledVersion {
    pub version: PluginVersion,
    pub created: bool,
    pub active: bool,
    pub instance: Option<PluginInstance>,
}
```

What [`install_version`](#install_version) did.

**Fields**

- `version`: The installed (and maybe approved) version.
- `created`: False when this exact version was already installed.
- `active`: True when the version is the plugin's active version afterwards.
- `instance`: The plugin's default instance; `None` for a theme, which has nothing
  to configure or run.

Implements: `Clone`, `Debug`

### VersionRequest

```rust
pub struct VersionRequest {
    pub plugin_key: String,
    pub package: BookclerkPackageManifest,
    pub archive: Option<PathBuf>,
    pub target: Option<String>,
    pub coordinate: String,
    pub offline: bool,
    pub publisher_verified: bool,
    pub grant: Option<PluginGrant>,
    pub activate: Activate,
}
```

One package to install.

**Fields**

- `plugin_key`: Canonical plugin key the version is recorded under.
- `package`: Install-grade package manifest.
- `archive`: Local archive. `None` fetches every target's artifact from its URL
  and verifies the manifest digests.
- `target`: Target the local archive is built for (default: this host's).
- `coordinate`: Package coordinate recorded for `update`; empty for a local archive.
- `offline`: Refuse remote downloads (a local archive needs none).
- `publisher_verified`: Publisher verification result (recorded on the version).
- `grant`: Consent grant approved at install time, if any.
- `activate`: When to move the active pointer.

Implements: `Clone`, `Debug`

### PreparedOpen

```rust
pub struct PreparedOpen {
    pub bindings: BindingValues,
    pub spawn_config_table: Value,
    pub granted_config: Value,
    pub config_revision: i64,
}
```

Bindings passed to `PluginWorker.open`, plus the spawn config table.

**Fields**

- `bindings`: Values for `PluginWorker.open`.
- `spawn_config_table`: JSON object passed into [`crate::PluginSession::spawn_with`](#pluginsessionspawn_with).
  
  The session still applies [`crate::spawn_config_for_grant`](#spawn_config_for_grant).
- `granted_config`: JSON object the guest receives when the grant includes `config`.
- `config_revision`: Document revision this open applies.

Implements: `Clone`, `Debug`

### KvNamespaces

```rust
pub struct KvNamespaces {
    /* private fields */
}
```

Host-owned facts a session needs before it can hand a guest its KV
bindings: the library store plus the granted rows.

#### KvNamespaces::new

```rust
pub fn new(
    store: LibraryStore,
    plugin_key: &str,
    manifest: &PluginManifest,
    grant: &PluginGrant,
) -> Option<Self>
```

Builds the KV hook for `plugin_key` over the rows the grant approves
by name ([`PluginGrant::allows_kv`](#plugingrantallows_kv)), or `None` when it approves none.

#### KvNamespaces::binding_names

```rust
pub fn binding_names(&self) -> Vec<String>
```

Granted binding names in manifest order.

#### KvNamespaces::namespaces

```rust
pub fn namespaces(&self) -> Vec<(String, String, Arc<dyn KvNamespace>)>
```

Namespaces shaped for `HostBindings::kv` as `(binding, namespace, kv)`.

Implements: `Clone`

### LibraryKvNamespace

```rust
pub struct LibraryKvNamespace {
    /* private fields */
}
```

[`KvNamespace`](../bookclerk_plugin_abi/README.md#kvnamespace) server for one `(plugin_key, namespace)` on the library.

#### LibraryKvNamespace::new

```rust
pub fn new(store: LibraryStore, plugin_key: &str, row: &KvNamespaceManifest) -> Self
```

Builds one namespace directly (tests and in-process hosts).

#### LibraryKvNamespace::namespace

```rust
pub fn namespace(&self) -> &str
```

Namespace this binding is scoped to.

Implements: `KvNamespace`

### PluginDownload

```rust
pub struct PluginDownload {
    pub plugin_key: String,
    pub book: FoundBook,
    pub patron: Option<i64>,
}
```

A download a plugin asks for, once the library found the book.

**Fields**

- `plugin_key`: Canonical key of the plugin that asks.
- `book`: The book, and the edition when the plugin named one.
- `patron`: The patron it asks for, who may see the book. Whether they may ask
  for books is still to be checked.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ModelDelivery

```rust
pub struct ModelDelivery {
    /* private fields */
}
```

Downloads and tracks the models of this node's model plugins.

#### ModelDelivery::new

```rust
pub fn new(ai: Arc<AiRouter>, download: bool, mirror: Option<String>) -> Self
```

A delivery with no plugin tracked yet.

##### Arguments

* `ai` - The node's model router; an installed chosen model becomes
  the model its tasks' aliases name.
* `download` - False to never download (`plugins.models.download`);
  models an operator placed by hand are still found.
* `mirror` - Address to reach the registry at instead of the one
  the package names (`plugins.models.registry`).

#### ModelDelivery::ensure

```rust
pub fn ensure(&self, want: ModelWant)
```

Takes the want of a plugin instance that is about to be spawned and
makes sure a worker is installing its chosen model.

The chosen model becomes the library's model for the plugin's
tasks right away; until it is installed the router falls back to a
model the plugin already lists. Must be called inside a Tokio
runtime.

##### Arguments

* `want` - What the instance should have.

#### ModelDelivery::forget

```rust
pub fn forget(&self, plugin_instance_id: &str)
```

Stops following a plugin instance that no longer runs on this node.
A download in flight finishes its current attempt and is not
retried; the files stay for the next deployment.

##### Arguments

* `plugin_instance_id` - The retired instance.

#### ModelDelivery::downloads

```rust
pub fn downloads(&self) -> bool
```

Whether this node downloads models.

#### ModelDelivery::status

```rust
pub fn status(&self) -> Vec<PluginModels>
```

The models of every tracked model plugin, ascending by instance id.

Implements: `Clone`

### ModelStatus

```rust
pub struct ModelStatus {
    pub model_id: String,
    pub offer: ModelOffer,
    pub state: ModelState,
}
```

One offered model and where it stands on this node.

**Fields**

- `model_id`: The model id (`bekko-a8m`).
- `offer`: The offer from the plugin package: label, sizes, pin.
- `state`: Where the model stands on this node.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ModelWant

```rust
pub struct ModelWant {
    pub plugin_instance_id: String,
    pub plugin_key: String,
    pub plugin_id: String,
    pub serves: Vec<AiTask>,
    pub offers: ModelOffers,
    pub chosen: Option<String>,
    pub data_dir: PathBuf,
    pub memory_ceiling_bytes: u64,
}
```

What one deployed model plugin should have, as the reconciler saw it at
the last spawn.

**Fields**

- `plugin_instance_id`: The deployed plugin instance.
- `plugin_key`: Canonical plugin key of the plugin.
- `plugin_id`: The plugin's id (`plugin.toml` `id`), which model names start with.
- `serves`: Tasks the plugin's models perform; the chosen model becomes the
  library's model for each.
- `offers`: The models the package offers.
- `chosen`: The instance's `model` setting, when set.
- `data_dir`: The plugin's data directory (its `HOME`).
- `memory_ceiling_bytes`: Memory the plugin's jail lets it use, in bytes.

Implements: `Clone`, `Debug`

### PluginModels

```rust
pub struct PluginModels {
    pub plugin_instance_id: String,
    pub plugin_key: String,
    pub chosen: String,
    pub memory_ceiling_bytes: u64,
    pub models: Vec<ModelStatus>,
}
```

The models of one deployed model plugin on this node.

**Fields**

- `plugin_instance_id`: The deployed plugin instance.
- `plugin_key`: Canonical plugin key of the plugin.
- `chosen`: The model the instance's setting chose (the package's default when
  the setting names no offered model).
- `memory_ceiling_bytes`: Memory the plugin's jail lets it use, in bytes. A model that needs
  more cannot run on this node.
- `models`: Every offered model, ascending by model id.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### OnDemandIntegration

```rust
pub struct OnDemandIntegration {
    /* private fields */
}
```

Integration registry entry that starts its guest on the first call and
stops it after the idle timeout without calls.

#### OnDemandIntegration::sleep_if_idle

```rust
pub async fn sleep_if_idle(&self) -> bool
```

Stops the guest now if it has been idle for the timeout.

##### Returns

True when a running guest was stopped.

Implements: `Integration`, `OnDemandStatus`, `SocketSink`

### OnDemandSource

```rust
pub struct OnDemandSource {
    /* private fields */
}
```

Source registry entry that starts its storefront guest on the first call
and stops it after the idle timeout without calls.

#### OnDemandSource::sleep_if_idle

```rust
pub async fn sleep_if_idle(&self) -> bool
```

Stops the guest now if it has been idle for the timeout.

##### Returns

True when a running guest was stopped.

Implements: `ContentSource`, `OnDemandStatus`

### HeldSession

```rust
pub struct HeldSession {
    pub session: Arc<PluginSession>,
    /* private fields */
}
```

A guest session lent to a caller, with the hold that keeps an on-demand
guest up.

**Fields**

- `session`: The running guest's session.

### OnDemandStorage

```rust
pub struct OnDemandStorage {
    /* private fields */
}
```

Destination registry entry that starts its storage guest on a call and
stops it after the idle timeout without calls.

Cloning shares the guest: every clone is the same destination.

#### OnDemandStorage::sleep_if_idle

```rust
pub async fn sleep_if_idle(&self) -> bool
```

Stops the guest now if it has been idle for the timeout.

##### Returns

True when a running guest was stopped.

#### OnDemandStorage::session

```rust
pub async fn session(&self) -> Result<HeldSession, String>
```

The running guest's session, starting the guest when asleep, held
awake until the returned value is dropped.

##### Errors

Returns an error when the proxy is retired, the guest cannot start, or
the guest has no session (a test double).

Implements: `Clone`, `OnDemandStatus`, `StorageBackend`

### ProvisionToken

```rust
pub struct ProvisionToken(/* private */);
```

A token the operator pasted for one guided setup run. `Debug` never
prints it, and constructing one registers it with log redaction.

#### ProvisionToken::parse

```rust
pub fn parse(token: &str) -> Result<Self, String>
```

Checks and keeps a pasted token.

##### Arguments

* `token` - The text the operator pasted; surrounding space is
  trimmed.

##### Errors

Returns a message when the token is empty, longer than
`maxProvisionTokenBytes`, or holds a space or control character.

#### ProvisionToken::expose

```rust
pub fn expose(&self) -> &str
```

The token's text, for the plugin.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### OutboxQueueProducer

```rust
pub struct OutboxQueueProducer {
    /* private fields */
}
```

[`QueueProducer`](../bookclerk_plugin_abi/README.md#queueproducer) server for one binding of one invocation: validates a
guest [`QueueSendMessage`](../bookclerk_plugin_abi_wire/generated.md#queuesendmessage) and appends it to the library outbox.

#### OutboxQueueProducer::queue

```rust
pub fn queue(&self) -> &str
```

Queue this producer sends to.

#### OutboxQueueProducer::spec

```rust
pub fn spec(
    &self,
    message: QueueSendMessage,
    default_delay: u32,
) -> Result<PublishDomainEventSpec, PluginError>
```

Validates `message` and builds the outbox row the host will insert.
`default_delay` applies when the message carries no delay of its own.

##### Errors

* `payload_too_large` when `body` exceeds [`MAX_EVENT_PAYLOAD_BYTES`](../bookclerk_plugin_abi/README.md#max_event_payload_bytes).
* `invalid_params` when `contentType` is unknown, a `json` body is not
  UTF-8 JSON, or a `text` body is not UTF-8.

Implements: `QueueProducer`

### QueueOutbox

```rust
pub struct QueueOutbox {
    /* private fields */
}
```

Host-owned facts a session needs before it can hand a guest its queue
producer bindings: the outbox store plus the granted `(binding, queue)`
pairs.

#### QueueOutbox::new

```rust
pub fn new(
    store: LibraryStore,
    plugin_id: &str,
    manifest: &PluginManifest,
    grant: &PluginGrant,
) -> Option<Self>
```

Builds the outbox hook for `plugin_id`, or `None` when no producer row
is both declared and granted (the guest then sees no queue bindings).

#### QueueOutbox::binding_names

```rust
pub fn binding_names(&self) -> Vec<String>
```

Granted binding names in manifest order.

#### QueueOutbox::producers

```rust
pub fn producers(
    &self,
    invocation: &Invocation,
) -> Vec<(String, String, Arc<dyn QueueProducer>)>
```

Producers bound to one `PluginWorker.open` invocation, shaped for
`HostBindings::queues` as `(binding, queue, producer)`.

Implements: `Clone`

### BookclerkPackageMetadata

```rust
pub struct BookclerkPackageMetadata {
    pub api_version: u32,
    pub family: PluginFamily,
    pub id: String,
    pub display_name: Option<String>,
    pub artifact_base_url: Option<String>,
    pub artifact_url: Option<String>,
    pub archive_root: Option<String>,
    pub min_host: Option<String>,
}
```

`[package.metadata.bookclerk]` published on crates.io.

**Fields**

- `api_version`: Plugin ABI / package metadata API version (must be >= 1).
- `family`: Plugin family encoded in the crates.io name.
- `id`: Plugin id (`[a-z0-9_]{2,32}`), unique across kinds in one host namespace.
- `display_name`: Optional human-readable name for catalog UI.
- `artifact_base_url`: Template with `{tag}`, `{version}`, `{target}`, `{crate}` placeholders.
  
  Any HTTPS host works (GitHub/GitLab/Codeberg releases, S3/R2, CDN,
  self-hosted). Combined with the conventional archive filename unless
  [`Self::artifact_url`](#bookclerkpackagemetadata) is set.
- `artifact_url`: Full download URL template (overrides base + conventional filename).
  
  Placeholders: `{tag}`, `{version}`, `{target}`, `{crate}`, `{ext}`.
- `archive_root`: Optional path inside the release archive where `plugin.toml` lives.
- `min_host`: Optional minimum Bookclerk host version required to run this plugin.

#### BookclerkPackageMetadata::validate_against_crate_name

```rust
pub fn validate_against_crate_name(&self, crate_name: &str) -> Result<()>
```

Ensure metadata matches the crate naming taxonomy.

##### Errors

Returns an error when the operation fails.

#### BookclerkPackageMetadata::artifact_download_url

```rust
pub fn artifact_download_url(
    &self,
    crate_name: &str,
    version: &str,
    target: &str,
) -> Option<String>
```

Build a download URL for a release asset.

Prefers the `artifact_url` metadata field when set; otherwise
`{artifact_base_url}/{crate}-{version}-{target}.{ext}` with `{ext}` =
`zip` for Windows targets and `tar.gz` otherwise.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PluginCatalogEntry

```rust
pub struct PluginCatalogEntry {
    pub crate_name: String,
    pub version: String,
    pub description: Option<String>,
    pub downloads: u64,
    pub documentation: Option<String>,
    pub repository: Option<String>,
    pub homepage: Option<String>,
    pub parsed: Option<PluginCrateName>,
    pub metadata: Option<BookclerkPackageMetadata>,
}
```

One catalog hit from crates.io (or a curated index).

**Fields**

- `crate_name`: crates.io package name (`bookclerk-plugin-{family}-{id}`).
- `version`: Published crate / release version string.
- `description`: Short crates.io description when the index provides one.
- `downloads`: Download count from the registry index, when known.
- `documentation`: Documentation URL from crate metadata, when present.
- `repository`: Source repository URL from crate metadata, when present.
- `homepage`: Project homepage URL from crate metadata, when present.
- `parsed`: Parsed from crate name when it matches the taxonomy.
- `metadata`: Present when crates.io returned Cargo.toml metadata (install phase).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PluginCrateName

```rust
pub struct PluginCrateName {
    pub family: PluginFamily,
    pub id: String,
}
```

Parsed crates.io crate name for a Bookclerk plugin.

**Fields**

- `family`: Plugin family encoded in the crates.io name.
- `id`: Plugin id (`[a-z0-9_]{2,32}`), unique across kinds in one host namespace.

#### PluginCrateName::crate_name

```rust
pub fn crate_name(&self) -> String
```

Format as `bookclerk-plugin-{family}-{id}`.

#### PluginCrateName::parse

```rust
pub fn parse(name: &str) -> Result<Self>
```

Parse `bookclerk-plugin-{family}-{id}`.

##### Errors

Returns an error when the operation fails.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Display`, `Eq`, `PartialEq`, `Serialize`

### LocalPlatformInstall

```rust
pub struct LocalPlatformInstall {
    pub payload_root_sha256: String,
    pub request: PluginGrant,
}
```

This host's own platform-bundled install of a plugin, as its provenance
check found it: what an owner's request for the same plugin is compared
with before it is approved without asking.

**Fields**

- `payload_root_sha256`: Payload-root digest of the bundled tree (from the provenance check).
- `request`: The grant this host gives its own install without asking
  ([`crate::consent::consent_request`](#consent_request) of the bundled manifest): its
  budgets are this host's defaults for the plugin.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### RemoteNarrowing

```rust
pub struct RemoteNarrowing {
    pub deny_domains: BTreeSet<String>,
    pub deny_bindings: BTreeSet<String>,
    pub deny_own_user_agent_hosts: BTreeSet<String>,
    pub deny_scopes: BTreeSet<Scope>,
    pub deny_network: bool,
}
```

What a host operator takes out of an owner plugin's request.

**Fields**

- `deny_domains`: Outbound domain patterns to deny.
- `deny_bindings`: Host bindings to deny (`secrets`, `oauth`, `kv`, ...).
- `deny_own_user_agent_hosts`: Requested own-agent hosts to refuse: requests to them carry
  Bookclerk's agent. The hosts stay reachable.
- `deny_scopes`: Requested consent scopes to refuse. A scope the plugin needs cannot
  be refused; leave the plugin unapproved instead.
- `deny_network`: Turn outbound network off altogether.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### ExecutorIdentity

```rust
pub struct ExecutorIdentity {
    pub plugin_id: String,
    pub artifact_digest: String,
    pub version: String,
    pub role: String,
    pub account_id: String,
    pub configuration_revision: String,
    pub grant_revision: String,
    pub authority_revision: String,
    pub runtime_backend: String,
    pub compatibility_date: String,
}
```

Expanded executor identity. Pooling is an optimization; correctness must not
depend on a PID surviving.

**Fields**

- `plugin_id`: Provenance-qualified [`bookclerk_plugin_catalog::PluginKey`](../bookclerk_plugin_catalog/README.md#pluginkey) (canonical text).
- `artifact_digest`: Artifact payload-root digest (or install-path stand-in when unsigned/dev).
- `version`: Manifest version.
- `role`: Role (`destination`, `source`, `database`, `integration`).
- `account_id`: Account / principal.
- `configuration_revision`: Configuration revision (installed `plugin.toml` SHA-256).
- `grant_revision`: Grant revision (persisted operator consent; revocation changes this).
- `authority_revision`: Effective runtime authority (host overlays + clamped budgets).
- `runtime_backend`: `workerd` / `native-behind-workerd` / `native-direct`
  ([`GuestRuntimeKind::label`](#guestruntimekindlabel)).
- `compatibility_date`: Workerd compatibility date when applicable.

#### ExecutorIdentity::from_plugin

```rust
pub fn from_plugin(plugin: &DiscoveredPlugin, account_id: &str) -> Self
```

Builds an identity from a discovered plugin and account on the default
(front-door) transport.

#### ExecutorIdentity::from_plugin_on

```rust
pub fn from_plugin_on(
    plugin: &DiscoveredPlugin,
    account_id: &str,
    transport: SpawnTransport,
) -> Self
```

Builds an identity for `plugin` spawned over `transport`.

#### ExecutorIdentity::from_plugin_with_runtime

```rust
pub fn from_plugin_with_runtime(
    plugin: &DiscoveredPlugin,
    account_id: &str,
    runtime: GuestRuntimeKind,
) -> Self
```

Builds an identity whose `runtime_backend` is the resolved launcher tree.

#### ExecutorIdentity::with_overlay_config

```rust
pub fn with_overlay_config(self, config: &Config) -> Self
```

Folds overlay-relevant host config into [`Self::configuration_revision`](#executoridentity).

Changing a Postgres URL / S3 endpoint must not reuse a
session that was spawned under the old overlay.

#### ExecutorIdentity::with_grant_revision

```rust
pub fn with_grant_revision(self, grant: &PluginGrant) -> Self
```

Fills persisted [`Self::grant_revision`](#executoridentity) and effective
[`Self::authority_revision`](#executoridentity) from a grant snapshot.

When host overlays apply, pass the persisted grant to
[`Self::with_persisted_and_effective`](#executoridentitywith_persisted_and_effective).

#### ExecutorIdentity::with_persisted_and_effective

```rust
pub fn with_persisted_and_effective(
    self,
    persisted: &PluginGrant,
    effective: &PluginGrant,
) -> Self
```

Fills revisions from a persisted operator grant and the effective runtime grant.

#### ExecutorIdentity::session_key

```rust
pub fn session_key(&self) -> String
```

Stable session key. Distinct PIDs with the same key are the same logical
instance; pooling must use this key, not a PID.

Implements: `Clone`, `Debug`, `Eq`, `Hash`, `PartialEq`

### PluginSession

```rust
pub struct PluginSession {
    /* private fields */
}
```

Host-side plugin session (one jailed child + one vat thread).

#### PluginSession::spawn

```rust
pub async fn spawn(
    plugin: &DiscoveredPlugin,
    config: &Config,
    config_table: Value,
) -> Result<Self>
```

Spawns a plugin guest and connects Cap'n Proto on stdio.

##### Errors

Fails when the child cannot start, describe fails, or `apiVersion` is not 2.

#### PluginSession::spawn_for_account

```rust
pub async fn spawn_for_account(
    plugin: &DiscoveredPlugin,
    config: &Config,
    config_table: Value,
    account_id: &str,
) -> Result<Self>
```

[`Self::spawn`](#pluginsessionspawn) keyed by `(plugin_id, account_id)` so different accounts
never share a plugin isolate.

##### Errors

Fails when the child cannot start, describe fails, or negotiation fails.

#### PluginSession::spawn_for_account_with_env

```rust
pub async fn spawn_for_account_with_env(
    plugin: &DiscoveredPlugin,
    config: &Config,
    config_table: Value,
    account_id: &str,
    extra_env: &[(&str, OsString)],
) -> Result<Self>
```

[`Self::spawn_for_account`](#pluginsessionspawn_for_account) with transport-private extra environment.

##### Errors

Fails when the child cannot start, describe fails, or negotiation fails.

#### PluginSession::spawn_with

```rust
pub async fn spawn_with(
    plugin: &DiscoveredPlugin,
    config: &Config,
    config_table: Value,
    account_id: &str,
    extra_env: &[(&str, OsString)],
    services: SessionServices,
) -> Result<Self>
```

[`Self::spawn_for_account_with_env`](#pluginsessionspawn_for_account_with_env) plus the host services the guest
may receive as bindings (`EVENTS` outbox, …) and the spawn transport.

This is the one place every product spawn passes through: the
[`SpawnPlan`](#spawnplan) resolved here decides that a `runtime = "native"` manifest
is fronted by `bookclerk-workerd` (host-spawned sibling jails joined by
inherited links) unless `services.spawn_transport` opted into the
diagnostic direct transport.

##### Errors

Fails when the front door (`bookclerk-workerd` + pinned `workerd`) is
missing, the child cannot start, describe fails, or negotiation fails.

#### PluginSession::instance_key

```rust
pub fn instance_key(&self) -> &str
```

Isolation instance key (`plugin_id:account_id`).

#### PluginSession::account_id

```rust
pub fn account_id(&self) -> &str
```

Account scope carried on every `PluginWorker.open` invocation.

#### PluginSession::session_key

```rust
pub fn session_key(&self) -> &str
```

Expanded executor session key (artifact, role, grant revision, …).

#### PluginSession::guest_pid

```rust
pub fn guest_pid(&self) -> Option<u32>
```

Native guest PID (sibling jail) or the single child when there is none.

#### PluginSession::gateway_pid

```rust
pub fn gateway_pid(&self) -> Option<u32>
```

Gateway / Cap'n Proto child PID for native-behind-workerd, when known.

#### PluginSession::guest_running

```rust
pub fn guest_running(&self) -> bool
```

True when the guest process, and the gateway when one was spawned, are
still running.

#### PluginSession::session_dir

```rust
pub fn session_dir(&self) -> Option<&Path>
```

Host-owned gateway session directory, when this session has a sibling.

#### PluginSession::limits

```rust
pub fn limits(&self) -> ScalarLimits
```

Negotiated scalar limits.

#### PluginSession::supports_server_copy

```rust
pub fn supports_server_copy(&self) -> bool
```

True when the guest accepted `storage.copy`.

#### PluginSession::storage_capabilities

```rust
pub fn storage_capabilities(&self) -> StorageCapabilities
```

The optional storage operations the guest accepted (`storage.*`).

#### PluginSession::id

```rust
pub fn id(&self) -> &str
```

Provenance-qualified PluginKey (canonical text).

#### PluginSession::alias

```rust
pub fn alias(&self) -> &str
```

Manifest display / CLI alias (`plugin.toml` `id`).

#### PluginSession::data_dir

```rust
pub fn data_dir(&self) -> &Path
```

Guest data directory.

#### PluginSession::open

```rust
pub async fn open(&self, values: BindingValues) -> Result<()>
```

Opens the session's primary entrypoints with the granted binding
values (`CONFIG` / `SECRETS`).

Idempotent for equal values; different values re-open. Entrypoint
calls that run before `open` use empty bindings.

##### Errors

Returns a plugin error when `PluginWorker.open` fails.

#### PluginSession::describe

```rust
pub async fn describe(&self) -> Result<PluginDescribe>
```

Calls `PluginWorker.describe`.

##### Errors

Returns a plugin error when the RPC fails.

#### PluginSession::stream_copy

```rust
pub async fn stream_copy(&self, job_id: &str, from: &str, to: &str) -> Result<JobOutcome>
```

Runs the stream-copy job handler on the guest.

##### Errors

Returns a plugin error when the handler fails.

#### PluginSession::stream_copy_with_cancel

```rust
pub async fn stream_copy_with_cancel(
    &self,
    lease: JobInvocationLease,
    from: &str,
    to: &str,
    cancel: Arc<AtomicBool>,
    progress: Option<(LibraryStore, JobFence)>,
) -> Result<JobOutcome>
```

[`Self::stream_copy`](#pluginsessionstream_copy) raced against a host cancel/fence flag.

When `progress` is set, reports are persisted with
`LibraryStore::set_job_progress`; a lost fence surfaces as cancellation.

The job's own `PluginWorker.open` carries the plugin's approved
databases, bound to the job's cancel flag and lease deadline.

##### Errors

Returns a plugin error when the handler fails or the fence is lost.

#### PluginSession::describe_snapshot

```rust
pub fn describe_snapshot(&self) -> &PluginDescribe
```

Snapshot from the guest `describe()` call at spawn.

#### PluginSession::source_ids

```rust
pub fn source_ids(&self) -> &SourceIdsManifest
```

Sources whose own ids the plugin declares (`[source_ids]`); empty
when it has no such table.

#### PluginSession::grant

```rust
pub fn grant(&self) -> &PluginGrant
```

Covering consent grant from spawn.

#### PluginSession::require_binding

```rust
pub fn require_binding(&self, name: &str) -> Result<()>
```

Fail closed when a delivery site needs an ungranted binding.

##### Errors

Returns an error when the binding is missing from the grant.

#### PluginSession::scratch_dir

```rust
pub fn scratch_dir(&self) -> &Path
```

Guest TMPDIR / scratch directory.

#### PluginSession::guest_ipc_dir

```rust
pub fn guest_ipc_dir(&self) -> Option<&Path>
```

Directory the guest may use for pathname sockets, when this session has one.

#### PluginSession::package_sid

```rust
pub fn package_sid(&self) -> Option<&str>
```

AppContainer package SID when the guest is jailed on Windows.

#### PluginSession::spawn_config

```rust
pub fn spawn_config(&self) -> &Value
```

Spawn config JSON captured at spawn.

#### PluginSession::has_entrypoint

```rust
pub fn has_entrypoint(&self, entrypoint: Entrypoint) -> bool
```

True when the guest exported `entrypoint` in `describe()`.

#### PluginSession::consumes_event

```rust
pub fn consumes_event(&self, event_type: &str) -> bool
```

True when the guest's default entrypoint consumes `event_type`.

#### PluginSession::consumes_events

```rust
pub fn consumes_events(&self) -> bool
```

True when the guest's default entrypoint consumes any event type.

#### PluginSession::consumes_queues

```rust
pub fn consumes_queues(&self) -> bool
```

True when the guest's default entrypoint consumes at least one
`[[queues.consumers]]` queue.

#### PluginSession::storefront

```rust
pub async fn storefront<T, F, Fut>(&self, call: F) -> Result<T>
where
    T: Send + 'static,
    F: FnOnce(Box<dyn ContentSource>) -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, PluginError>> + 'static,
```

One typed `storefront` method on the opened primary entrypoints.

`call` runs on the vat thread; its output crosses back to the caller's
runtime.

##### Errors

Returns a plugin error when the guest did not export `storefront` or
the method fails.

#### PluginSession::storefront_detached

```rust
pub async fn storefront_detached<T, F, Fut>(&self, call: F) -> Result<T>
where
    T: Send + 'static,
    F: FnOnce(Box<dyn ContentSource>) -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, PluginError>> + 'static,
```

One typed `storefront` method that does not hold the session's queue
while it runs.

The session runs its calls one after another. A call that waits for
other calls of the same plugin to finish, such as `loginComplete`
waiting for the `loginRequest` calls of a browser sign-in, would
deadlock there, so this one starts on the vat and the queue moves on.

##### Errors

Returns a plugin error when the guest did not export `storefront` or
the method fails.

#### PluginSession::storefront_beside_queue

```rust
pub async fn storefront_beside_queue<T, F, Fut>(&self, call: F) -> Result<T>
where
    T: Send + 'static,
    F: FnOnce(Box<dyn ContentSource>) -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, PluginError>> + 'static,
```

One typed `storefront` method that never waits for the call the
session is running, for work that must start soon: a sign-in refresh
holds its account's lease, and the running call may be another
account's long download.

Unlike [`Self::storefront_detached`](#pluginsessionstorefront_detached), which waits for its turn before
it starts, this one starts at once on the entrypoints already open.
Only a guest that must be opened first (nothing is open yet, or an
approved host value changed) makes it wait for the loop, ahead of the
queue. The call is skipped when the returned future was dropped
before it started.

##### Errors

Returns a plugin error when the guest did not export `storefront` or
the method fails.

#### PluginSession::storefront_lookup

```rust
pub async fn storefront_lookup<T, F, Fut>(&self, kind: LookupKind, call: F) -> Result<T>
where
    T: Send + 'static,
    F: FnOnce(Box<dyn ContentSource>) -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, PluginError>> + 'static,
```

One typed `storefront` method that only reads the store's public
catalog for a page someone is looking at: a search, a title's detail
or its prices.

It runs beside the session's queue
([`Self::storefront_beside_queue`](#pluginsessionstorefront_beside_queue)), so it waits neither for a scan or
a download nor, while a lane of its `kind` is free, for the page's
other lookups; past that, lookups of a kind follow in order. When the returned future is dropped (its deadline passed), the
guest's call is dropped with it, which tells the guest it is over and
frees the lane.

##### Errors

Returns a plugin error when the guest did not export `storefront`, the
session has ended or the method fails.

#### PluginSession::metadata

```rust
pub async fn metadata<T, F, Fut>(&self, call: F) -> Result<T>
where
    T: Send + 'static,
    F: FnOnce(Box<dyn MetadataProvider>) -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, PluginError>> + 'static,
```

One typed `metadata` method on the opened primary entrypoints.

`call` runs on the vat thread; its output crosses back to the caller's
runtime.

##### Errors

Returns a plugin error when the guest did not export `metadata` or the
method fails.

#### PluginSession::media_download

```rust
pub async fn media_download<T, F, Fut>(&self, call: F) -> Result<T>
where
    T: Send + 'static,
    F: FnOnce(Box<dyn MediaDownloader>) -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, PluginError>> + 'static,
```

One typed `mediaDownload` method, beside the session's queue.

Downloads wait on servers, not on each other: a store's sample is
read while it is still arriving, and the end of its file is fetched
before the front has arrived, so one download must never hold back
the next. The caller bounds how many it starts.

`call` runs on the vat thread; its output crosses back to the caller's
runtime.

##### Errors

Returns a plugin error when the guest did not export `mediaDownload`
or the method fails.

#### PluginSession::metadata_files

```rust
pub async fn metadata_files<T, F, Fut>(&self, call: F) -> Result<T>
where
    T: Send + 'static,
    F: FnOnce(Box<dyn MetadataFiles>) -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, PluginError>> + 'static,
```

One typed `metadataFiles` method on the opened primary entrypoints.

`call` runs on the vat thread; its output crosses back to the caller's
runtime.

##### Errors

Returns a plugin error when the guest did not export `metadataFiles`
or the method fails.

#### PluginSession::notifier

```rust
pub async fn notifier<T, F, Fut>(&self, call: F) -> Result<T>
where
    T: Send + 'static,
    F: FnOnce(Box<dyn Notifier>) -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, PluginError>> + 'static,
```

One typed `notifier` method on the opened primary entrypoints.

`call` runs on the vat thread; its output crosses back to the caller's
runtime.

##### Errors

Returns a plugin error when the guest did not export `notifier` or
the method fails.

#### PluginSession::ai

```rust
pub async fn ai<T, F, Fut>(&self, call: F) -> Result<T>
where
    T: Send + 'static,
    F: FnOnce(Box<dyn AiModels>) -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, PluginError>> + 'static,
```

One typed `ai` method on the opened primary entrypoints.

`call` runs on the vat thread; its output crosses back to the caller's
runtime.

##### Errors

Returns a plugin error when the guest did not export `ai` or the
method fails.

#### PluginSession::observability_destination

```rust
pub async fn observability_destination<T, F, Fut>(&self, call: F) -> Result<T>
where
    T: Send + 'static,
    F: FnOnce(Box<dyn ObservabilityDestination>) -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, PluginError>> + 'static,
```

One typed `observabilityDestination` method (`logs`, `traces` or
`metrics`) on the opened primary entrypoints.

`call` runs on the vat thread; its output crosses back to the caller's
runtime.

##### Errors

Returns a plugin error when the guest did not export
`observabilityDestination` or the method fails.

#### PluginSession::provisioning

```rust
pub async fn provisioning<T, F, Fut>(&self, call: F) -> Result<T>
where
    T: Send + 'static,
    F: FnOnce(Box<dyn Provisioning>) -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, PluginError>> + 'static,
```

One typed `provisioning` method (`provision` or `deprovision`) on
the opened primary entrypoints. Open the session with
[`bookclerk_plugin_sdk::InvocationPurpose::Provision`](../bookclerk_plugin_abi_wire/generated.md#invocationpurpose) first.

`call` runs on the vat thread; its output crosses back to the caller's
runtime.

##### Errors

Returns a plugin error when the guest did not export `provisioning`
or the method fails.

#### PluginSession::ingress

```rust
pub async fn ingress<T, F, Fut>(&self, call: F) -> Result<T>
where
    T: Send + 'static,
    F: FnOnce(Box<dyn Ingress>) -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, PluginError>> + 'static,
```

One typed `ingress` method (`start`, `health` or `stop`) on the
opened primary entrypoints.

`call` runs on the vat thread; its output crosses back to the caller's
runtime.

##### Errors

Returns a plugin error when the guest did not export `ingress` or the
method fails.

#### PluginSession::deliver_webhook_wake

```rust
pub async fn deliver_webhook_wake(&self, event: WebhookDelivered) -> Result<()>
```

Tells the guest's `webhookHandler` entrypoint that requests wait for
one of its webhooks.

##### Errors

Returns a plugin error when the guest did not export `webhookHandler`
or its handler failed.

#### PluginSession::respond_webhook

```rust
pub async fn respond_webhook(&self, request: WebhookRequest) -> Result<WebhookResponse>
```

Has the guest's `webhookHandler` entrypoint answer one verified
request, for a `[[webhooks]]` row with `respond = true`.

The call runs beside the session's queue, so a long job, copy or
queue batch does not use up the sender's time, and a slow answer
holds nothing else back. Dropping the returned future cancels it.

##### Returns

The checked response the sender gets.

##### Errors

Returns a plugin error when the guest did not export
`webhookHandler`, its handler failed, or its response breaks the
contract's bounds, and without calling the guest when the operator's
grant lacks the token to receive this webhook or the one to answer it.

#### PluginSession::deliver_socket_event

```rust
pub async fn deliver_socket_event(&self, event: SocketEvent) -> Result<SocketMessageOk>
```

Hands one socket event to the guest's `socketHandler` entrypoint.

##### Returns

The guest's reply to a message (whether it asks for an events poll
now); the default for a close.

##### Errors

Returns a plugin error when the guest did not export `socketHandler`
or its handler failed.

#### PluginSession::remote_library

```rust
pub async fn remote_library<T, F, Fut>(&self, call: F) -> Result<T>
where
    T: Send + 'static,
    F: FnOnce(Box<dyn RemoteLibrary>) -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, PluginError>> + 'static,
```

One typed `remoteLibrary` method on the opened primary entrypoints.

##### Errors

Returns a plugin error when the guest did not export `remoteLibrary`
or the method fails.

#### PluginSession::remote_library_cancelable

```rust
pub async fn remote_library_cancelable<T, F, Fut>(
    &self,
    cancel: Arc<AtomicBool>,
    call: F,
) -> Result<T>
where
    T: Send + 'static,
    F: FnOnce(Box<dyn RemoteLibrary>) -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, PluginError>> + 'static,
```

Typed `remoteLibrary` method aborted when `cancel` is set.

##### Errors

Returns a plugin error when the RPC fails or is cancelled.

#### PluginSession::deliver_events

```rust
pub async fn deliver_events(
    &self,
    batch: Vec<DomainEvent>,
    cancel: Arc<AtomicBool>,
) -> Result<Vec<EventResult>>
```

Delivers one ordered event batch to the guest `eventConsumer` trigger
(`EventConsumer.event`), aborted when `cancel` is set (fence loss).

Every event passes the approved scopes here, whoever queued it: one
they do not cover is refused, and one they cover without identity
loses who it is about ([`crate::event_publisher::without_identity`](#without_identity)).

Returns exactly one [`EventResult`](../bookclerk_plugin_abi/README.md#eventresult) per input event.

##### Errors

Returns a plugin error when no approved scope covers an event, the
guest did not export an event consumer, the RPC fails, or the delivery
is cancelled.

#### PluginSession::deliver_queue

```rust
pub async fn deliver_queue(
    &self,
    batch: QueueBatch,
    cancel: Arc<AtomicBool>,
) -> Result<Vec<QueueResult>>
```

Delivers one ordered batch from a `[[queues.consumers]]` queue to the
guest's `queue(batch)` trigger.

Returns exactly one [`bookclerk_plugin_abi::QueueResult`](../bookclerk_plugin_abi_wire/generated.md#queueresult) per message.

##### Errors

Returns a plugin error when the grant does not cover the queue, the
guest did not export a queue consumer, the RPC fails, or the delivery
is cancelled.

#### PluginSession::run_scheduled

```rust
pub async fn run_scheduled(
    &self,
    controller: ScheduledController,
    cancel: Arc<AtomicBool>,
) -> Result<()>
```

Runs one cron fire through the guest's `scheduled(controller)`
trigger, aborted when `cancel` is set. It runs beside the session's
queue, so other calls do not wait for it.

##### Errors

Returns a plugin error when the grant does not cover the cron, the
guest did not export a scheduled handler, the handler fails, or the
fire is cancelled.

#### PluginSession::cli_describe

```rust
pub async fn cli_describe(&self) -> Result<CliSchema>
```

Guest CLI schema.

##### Errors

Returns a plugin error when the RPC fails.

#### PluginSession::cli_invoke

```rust
pub async fn cli_invoke(&self, params: CliInvokeParams) -> Result<CliInvokeResult>
```

Guest CLI invoke.

##### Errors

Returns a plugin error when the RPC fails.

#### PluginSession::oidc_clients

```rust
pub async fn oidc_clients(&self) -> Result<Vec<OidcClientTemplate>>
```

Plugin-provided OIDC authorization-server client templates
(`Oidc.clients`); empty when the guest exports no `oidc` entrypoint.

##### Errors

Returns a plugin error when the RPC fails.

#### PluginSession::oidc_authenticate_user

```rust
pub async fn oidc_authenticate_user(
    &self,
    params: AuthenticateUserParams,
) -> Result<ExternalUser>
```

Verifies remote credentials through the guest `oidc` entrypoint
(`Oidc.authenticateUser`).

##### Errors

Returns a plugin error when the guest exports no `oidc` entrypoint or
the RPC fails.

#### PluginSession::database_migrations

```rust
pub async fn database_migrations(&self, binding: &str) -> Result<Vec<PluginMigration>>
```

Complete ordered plugin-owned migration sequence for one named binding.

##### Errors

Returns a plugin error when the RPC fails.

#### PluginSession::db_open

```rust
pub async fn db_open(&self, values: BindingValues) -> Result<()>
```

Opens the library adapter session (held on the vat until drop).

Performs a dedicated `PluginWorker.open` whose bindings carry the
host-private connect params in `values`, then `openSession` on the
returned `databaseAdapter` entrypoint.

##### Errors

Returns a plugin error when `open` / `openSession` fails or the guest
exports no `databaseAdapter`.

#### PluginSession::db_drop_unit

```rust
pub async fn db_drop_unit(&self, values: BindingValues, unit_ref: &str) -> Result<()>
```

Physically drops one provisioned binding unit via `Database.dropUnit`.

Opens the adapter factory with `values` (library connect params) and
does not retain a session. Used by `plugins db drop`.

##### Errors

Returns a plugin error when `open` / `dropUnit` fails or the guest
exports no `databaseAdapter`.

#### PluginSession::db_open_binding

```rust
pub async fn db_open_binding(
    &self,
    name: &str,
    values: BindingValues,
) -> Result<DbCapabilities>
```

Opens an isolated adapter session for one named plugin database binding.

Negotiates [`bookclerk_plugin_sdk::DbCapabilities`](../bookclerk_plugin_abi_sql/db_execute.md#dbcapabilities) on the binding
session itself (not the library session).

##### Errors

Returns a plugin error when the guest rejects the open or the binding
session fails host capability minima.

#### PluginSession::db_execute_binding_request

```rust
pub async fn db_execute_binding_request(
    &self,
    name: &str,
    request: AdapterExecuteRequest,
    cancel: Arc<AtomicBool>,
) -> Result<ExecuteReply>
```

Typed execute on a named plugin database binding session.

##### Errors

Returns a plugin error when the binding is not open or the guest
rejects the call.

#### PluginSession::db_execute_streamed_binding_request

```rust
pub async fn db_execute_streamed_binding_request(
    &self,
    name: &str,
    request: AdapterExecuteRequest,
    limits: ExecuteStreamLimits,
    cancel: Arc<AtomicBool>,
) -> Result<ExecuteReply>
```

Typed `AdapterDatabaseSession.executeStreamed` on a named plugin
database binding, collected into one reply under `limits`.

##### Errors

Returns a plugin error when the binding is not open, the adapter rejects
the call or does not implement streaming, the frames break the budget,
or `cancel` is set.

#### PluginSession::db_open_streamed_binding_request

```rust
pub async fn db_open_streamed_binding_request(
    &self,
    name: &str,
    request: AdapterExecuteRequest,
    limits: ExecuteStreamLimits,
    cancel: Arc<AtomicBool>,
) -> Result<DbStream>
```

Typed `AdapterDatabaseSession.executeStreamed` on a named plugin
database binding, handed back unread (see [`crate::DbStream`](#dbstream)).

##### Errors

Returns a plugin error when the binding is not open, the adapter
refuses the call, admission refuses it, or `cancel` is set.

#### PluginSession::db_execute_binding_envelope_request

```rust
pub async fn db_execute_binding_envelope_request(
    &self,
    name: &str,
    envelope: AdapterExecuteRequest,
    cancel: Arc<AtomicBool>,
) -> Result<ExecuteReply>
```

Host-private envelope execute on a named plugin database binding.

Forwards [`bookclerk_plugin_abi::AdapterExecuteRequest`](../bookclerk_plugin_abi/README.md#adapterexecuterequest) so the adapter
persists guest receipt payloads before COMMIT.

##### Errors

Returns a plugin error when the binding is not open, the guest rejects
the call, or `cancel` is set.

#### PluginSession::db_capabilities

```rust
pub async fn db_capabilities(&self) -> Result<DbCapabilities>
```

Typed `AdapterDatabaseSession.capabilities`.

##### Errors

Returns a plugin error when the guest rejects the call.

#### PluginSession::db_bootstrap

```rust
pub async fn db_bootstrap(&self) -> Result<DbBootstrap>
```

Typed `AdapterDatabaseSession.bootstrap`.

##### Errors

Returns a plugin error when the guest rejects the call or lacks `bootstrap`.

#### PluginSession::db_execute_request

```rust
pub async fn db_execute_request(
    &self,
    request: AdapterExecuteRequest,
    cancel: Arc<AtomicBool>,
) -> Result<ExecuteReply>
```

Typed `AdapterDatabaseSession.execute`.

##### Errors

Returns a plugin error when the guest rejects the call or `cancel` is set.

#### PluginSession::db_execute_streamed_request

```rust
pub async fn db_execute_streamed_request(
    &self,
    request: AdapterExecuteRequest,
    limits: ExecuteStreamLimits,
    cancel: Arc<AtomicBool>,
) -> Result<ExecuteReply>
```

Typed `AdapterDatabaseSession.executeStreamed`, collected into one
reply.

The frames are decoded as they arrive, on the caller's task, and the
read stops with `limit_exceeded` as soon as the collected rows or
bytes pass `limits`, so a runaway result never fully lands in host
memory. A caller that can use rows one at a time opens the stream
instead ([`Self::db_open_streamed_request`](#pluginsessiondb_open_streamed_request)).

##### Errors

Returns a plugin error when the adapter rejects the call or does not
implement streaming, the frames break the budget, or `cancel` is set.

#### PluginSession::db_open_streamed_request

```rust
pub async fn db_open_streamed_request(
    &self,
    request: AdapterExecuteRequest,
    limits: ExecuteStreamLimits,
    cancel: Arc<AtomicBool>,
) -> Result<DbStream>
```

Typed `AdapterDatabaseSession.executeStreamed` on the library
session, handed back unread: the caller reads the rows as they
arrive (see [`crate::DbStream`](#dbstream)).

##### Errors

Returns a plugin error when the adapter refuses the call, admission
refuses it, or `cancel` is set.

#### PluginSession::db_execute_envelope_request

```rust
pub async fn db_execute_envelope_request(
    &self,
    envelope: AdapterExecuteRequest,
    cancel: Arc<AtomicBool>,
) -> Result<ExecuteReply>
```

Typed `HostAdapterDatabaseSession.execute`.

##### Errors

Returns a plugin error when the guest rejects the call or `cancel` is set.

#### PluginSession::db_export_identity

```rust
pub async fn db_export_identity(
    &self,
    binding: Option<&str>,
) -> Result<Vec<DbIdentityHighWater>>
```

Identity high-water from the adapter (open txn if any).

##### Errors

Returns when the session is closed or the guest rejects the call.

#### PluginSession::db_import_identity

```rust
pub async fn db_import_identity(
    &self,
    binding: Option<&str>,
    rows: Vec<DbIdentityHighWater>,
) -> Result<()>
```

Restore identity high-water into the adapter.

##### Errors

Returns when the session is closed or the guest rejects the call.

#### PluginSession::db_list_user_relations

```rust
pub async fn db_list_user_relations(&self, binding: Option<&str>) -> Result<Vec<String>>
```

User-visible relation names from the adapter.

##### Errors

Returns when the session is closed or the guest rejects the call.

#### PluginSession::db_prepare_unit_restore

```rust
pub async fn db_prepare_unit_restore(&self, binding: Option<&str>) -> Result<()>
```

Prepare the open restore transaction.

##### Errors

Returns when the session is closed or the guest rejects the call.

#### PluginSession::db_drop_user_relations

```rust
pub async fn db_drop_user_relations(
    &self,
    binding: Option<&str>,
    names: Vec<String>,
) -> Result<()>
```

Drop named user relations.

##### Errors

Returns when the session is closed or the guest rejects the call.

#### PluginSession::db_assert_restore_constraints

```rust
pub async fn db_assert_restore_constraints(&self, binding: Option<&str>) -> Result<()>
```

Fail closed when restore FK checks still fail.

##### Errors

Returns when the session is closed or the guest rejects the call.

#### PluginSession::db_open_read_view

```rust
pub async fn db_open_read_view(&self, binding: Option<&str>) -> Result<DbUnitHandle>
```

Opens an adapter-held consistent read view (`openReadView`).

##### Errors

Returns when the session is closed or the adapter refuses (for
example `unsupported` without `consistentBackupRead`).

#### PluginSession::db_open_staged_unit

```rust
pub async fn db_open_staged_unit(&self, binding: Option<&str>) -> Result<DbUnitHandle>
```

Opens an adapter-held staged restore unit (`openStagedUnit`).

##### Errors

Returns when the session is closed or the adapter refuses (for
example `unsupported` without `atomicUnitRestore`).

#### PluginSession::db_execute_on_handle

```rust
pub async fn db_execute_on_handle(
    &self,
    binding: Option<&str>,
    handle: &str,
    request: AdapterExecuteRequest,
) -> Result<ExecuteReply>
```

Runs one stamped batch on a read view or staged unit.

##### Errors

Returns when the session is closed or the adapter rejects the batch.

#### PluginSession::db_export_handle_identity

```rust
pub async fn db_export_handle_identity(
    &self,
    binding: Option<&str>,
    handle: &str,
) -> Result<Vec<DbIdentityHighWater>>
```

Identity high-water marks as a handle sees them.

##### Errors

Returns when the session is closed or the adapter rejects the call.

#### PluginSession::db_import_handle_identity

```rust
pub async fn db_import_handle_identity(
    &self,
    binding: Option<&str>,
    handle: &str,
    rows: Vec<DbIdentityHighWater>,
) -> Result<()>
```

Applies identity high-water marks to a staged unit.

##### Errors

Returns when the session is closed or the adapter rejects the call.

#### PluginSession::db_assert_handle_constraints

```rust
pub async fn db_assert_handle_constraints(
    &self,
    binding: Option<&str>,
    handle: &str,
) -> Result<()>
```

Fails unless every constraint of a staged unit holds.

##### Errors

Returns when the session is closed or a constraint is violated.

#### PluginSession::db_commit_staged_unit

```rust
pub async fn db_commit_staged_unit(
    &self,
    binding: Option<&str>,
    handle: &str,
) -> Result<StagedUnitCommit>
```

Atomically swaps a staged unit in and closes its handle.

##### Errors

Returns when the session is closed or the swap fails (the live unit is
then unchanged).

#### PluginSession::db_close_handle

```rust
pub async fn db_close_handle(&self, binding: Option<&str>, handle: &str) -> Result<()>
```

Releases a read view or discards a staged unit.

##### Errors

Returns when the session is closed or the adapter cannot release it.

#### PluginSession::db_subscribe

```rust
pub async fn db_subscribe(
    &self,
    channels: Vec<SubscriptionChannel>,
) -> Result<DbSubscriptionId>
```

Subscribes the library session to commit hints on `channels`
(`subscribe`); answers once the adapter listens.

##### Errors

Returns when the session is closed or the adapter refuses
(`unsupported` without `nativeSubscriptions`).

#### PluginSession::db_await_notifications

```rust
pub async fn db_await_notifications(
    &self,
    subscription: &DbSubscriptionId,
    wait_ms: u32,
) -> Result<DbNotifications>
```

Waits up to `wait_ms` for commit hints on a library subscription
(`awaitNotifications`).

##### Errors

Returns when the session is closed or the adapter refuses.

#### PluginSession::db_unsubscribe

```rust
pub async fn db_unsubscribe(&self, subscription: &DbSubscriptionId) -> Result<()>
```

Ends a library subscription (`unsubscribe`).

##### Errors

Returns when the session is closed or the adapter fails to release it.

#### PluginSession::db_open_snapshot

```rust
pub async fn db_open_snapshot(
    &self,
    binding: Option<&str>,
    options: SnapshotOptions,
) -> Result<DbUnitHandle>
```

Opens an adapter-held snapshot (`openSnapshot`): one point in time,
`SELECT` only, ended by the adapter when its lifetime passes.

##### Errors

Returns when the session is closed or the adapter refuses
(`unsupported` without `maxSnapshotMillis`, `unavailable` when its
handle budget stays full).

#### PluginSession::db_begin_transaction

```rust
pub async fn db_begin_transaction(
    &self,
    binding: Option<&str>,
    options: TransactionOptions,
) -> Result<DbUnitHandle>
```

Begins an adapter-held serializable transaction
(`beginTransaction`), rolled back by the adapter when its lifetime
passes before commit is sent.

##### Errors

Returns when the session is closed or the adapter refuses
(`unsupported` without `maxTransactionMillis`, `unavailable` or
`deadline_exceeded` when no connection or writer frees up in time).

#### PluginSession::db_commit_transaction

```rust
pub async fn db_commit_transaction(
    &self,
    binding: Option<&str>,
    handle: &str,
) -> Result<()>
```

Commits a transaction handle (`commitTransaction`).

`Ok` means committed. A failure the adapter did not answer with a
typed code (the guest exited, the call was cut off or refused) comes
back as `outcome_unknown`, because the commit may already have been
sent: only the caller's reconciliation can tell.

##### Errors

`transaction_aborted` for a retryable confirmed rollback,
`outcome_unknown` when the outcome is unknown, and any other code
for a confirmed rollback.

#### PluginSession::db_rollback_transaction

```rust
pub async fn db_rollback_transaction(
    &self,
    binding: Option<&str>,
    handle: &str,
) -> Result<()>
```

Rolls a transaction handle back (`rollbackTransaction`); unknown or
expired handles are success.

##### Errors

Returns when the session is closed or the adapter cannot roll back.

Implements: `Drop`

### PluginStorage

```rust
pub struct PluginStorage {
    /* private fields */
}
```

[`StorageBackend`](../bookclerk_storage/README.md#storagebackend) over a plugin destination capability (streams, fail-closed scalars).

#### PluginStorage::new

```rust
pub fn new(session: Arc<PluginSession>) -> Self
```

Wraps a connected session after [`PluginSession::open`](#pluginsessionopen) granted the
`storage` entrypoint.

Implements: `Clone`, `StorageBackend`

### RpcBackupOps

```rust
pub struct RpcBackupOps {
    /* private fields */
}
```

Send-safe backup primitives over a vat-held adapter session (or its open txn).

#### RpcBackupOps::library

```rust
pub fn library(session: Arc<PluginSession>) -> Self
```

Library adapter session (no named binding).

#### RpcBackupOps::binding

```rust
pub fn binding(session: Arc<PluginSession>, name: impl Into<String>) -> Self
```

Named plugin-database binding (`plugin_id/binding`).

#### RpcBackupOps::shared

```rust
pub fn shared(self) -> SharedAdapterBackupOps
```

Shared handle stored on backup/restore options.

Implements: `AdapterBackupOps`

### SessionServices

```rust
pub struct SessionServices {
    pub event_outbox: Option<LibraryStore>,
    pub spawn_transport: SpawnTransport,
    pub selected_instance_id: Option<String>,
    pub local_output_root: Option<PathBuf>,
    pub sockets: Option<SocketBroker>,
    pub ai: Option<Arc<AiRouter>>,
    pub origin: Option<Arc<dyn LibraryOrigin>>,
    pub webhooks: Option<PluginInstanceId>,
    pub buckets: Option<Arc<dyn BucketBackends>>,
    pub databases: Option<PluginDatabases>,
}
```

Host services a session hands its guest as `Bindings` on every
`PluginWorker.open`.

Nothing here is guest-visible on its own: the session still gates each
binding on the manifest declaration plus the covering consent grant.

**Fields**

- `event_outbox`: Library store whose outbox backs the `EVENTS` binding. `None` (the
  default) never exposes `EVENTS`, even to a granted producer.
- `spawn_transport`: How the guest is reached. The default fronts every guest with
  `bookclerk-workerd`; [`SpawnTransport::DirectNativeDiagnostic`](#spawntransport) is for
  tests and diagnostics only and no product binary selects it.
- `selected_instance_id`: Plugin instance id selected by CLI scan or acquire.
  
  `None` uses the only instance document for a plugin key, or transitional
  file settings when that key has no document. Several documents require
  this id. An id selects only the plugin key it belongs to.
- `local_output_root`: Writable root for a deployed local destination.
  
  Set from the deployed local destination's instance document; it is the
  jail write grant. `None` grants no output directory.
- `sockets`: The instance's socket broker, behind the `SOCKETS` binding.
  
  Owned by the deployment so sockets outlive the guest process. The
  session hands it out only when the manifest declares `[sockets]` and
  the covering grant has the `sockets` token; `None` never exposes
  `SOCKETS`.
- `ai`: The node's model router, behind the `AI` binding.
  
  The session hands it out only when the manifest lists tasks under
  `[ai].calls` and the covering grant has the token of at least one;
  `None` never exposes `AI`.
- `origin`: The library as a relay ingress plugin reaches it, behind the `ORIGIN`
  binding.
  
  The deployment sets it only for the library's active ingress
  instance. The session hands it out only when the manifest also
  exports `ingress` with `[ingress] kind = "relay"`; `None` never
  exposes `ORIGIN`.
- `webhooks`: The deployed instance whose inbound webhooks back the `WEBHOOKS`
  binding. The session hands the binding out only when the manifest
  declares a `[[webhooks]]` row, the covering grant has its
  `webhook:<name>` token and the library store is attached; `None` never exposes `WEBHOOKS`.
- `buckets`: The node's storage destinations, behind `[[buckets]]` bindings.
  
  The session hands a binding out only when the manifest declares it,
  the covering grant has its `bucket:<BINDING>` token and the operator
  mapped it to a destination and prefix; `None` never exposes a bucket.
- `databases`: The active database plugin, behind `[[databases]]` bindings.
  
  The session opens a binding only when the manifest declares it and
  the covering grant has its `database:<NAME>` token, and hands it to
  every `open`. An approved database that cannot be opened fails the
  spawn. `None` never exposes a database.

#### SessionServices::with_event_outbox

```rust
pub fn with_event_outbox(store: LibraryStore) -> Self
```

Services with the library outbox attached.

#### SessionServices::from_outbox

```rust
pub fn from_outbox(store: Option<&LibraryStore>) -> Self
```

Services with the library outbox attached when `store` is present.

#### SessionServices::direct_native_diagnostic

```rust
pub fn direct_native_diagnostic() -> Self
```

Default services on the direct native diagnostic transport.

For shell-probe jail tests and transport benchmarks: the host speaks
Cap'n Proto to the native guest's stdio with no `bookclerk-workerd`.

Implements: `Clone`, `Default`

### InstanceSettingStatuses

```rust
pub struct InstanceSettingStatuses {
    pub instance_id: Option<String>,
    pub statuses: Vec<SettingGrantStatus>,
}
```

The network-setting statuses of one plugin instance.

**Fields**

- `instance_id`: The instance; `None` when the plugin has no instance yet and the
  statuses judge the settings' defaults.
- `statuses`: One status per network setting, in declaration order.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### SettingGrantStatus

```rust
pub struct SettingGrantStatus {
    pub key: String,
    pub label: String,
    pub network: SettingNetwork,
    pub destination: Option<SettingDestination>,
    pub error: Option<SettingDestinationError>,
    pub state: SettingGrantState,
}
```

One network setting, the destination its value names, and its state.

**Fields**

- `key`: The setting key.
- `label`: The setting's label, falling back to the key.
- `network`: Whether the value is fetched or dialed.
- `destination`: The derived destination, when the value names one.
- `error`: Why the value names no destination, for [`SettingGrantState::Invalid`](../bookclerk_plugin_abi/network_grant.md#settinggrantstate).
- `state`: Where the grant stands.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### BrokerSockets

```rust
pub struct BrokerSockets {
    /* private fields */
}
```

The `SOCKETS` binding a guest session hands out: the instance's broker.

#### BrokerSockets::new

```rust
pub fn new(broker: SocketBroker) -> Self
```

The binding for `broker`.

Implements: `Sockets`

### LocalSocket

```rust
pub struct LocalSocket {
    pub runtime: Handle,
    pub url: String,
    pub protocol: Option<String>,
    pub outbound: Sender<LocalOutbound>,
    pub inbound: Receiver<LocalInbound>,
}
```

A WebSocket into the library that the host holds for a plugin instance:
an `Origin.connect` the library accepted.

The library's side runs on `runtime` and talks to the host through the
two channels. Dropping `outbound` (the instance is retired) tells it to
close the socket; it reports every close on `inbound` once, last.

**Fields**

- `runtime`: Runtime the host's delivery task runs on; it outlives the guest's
  sessions, so a sleeping guest keeps the socket.
- `url`: URL the guest sees for the socket, without credentials.
- `protocol`: Subprotocol the library chose; `None` when none.
- `outbound`: Messages and the close for the library.
- `inbound`: Messages and the close from the library.

### SocketBroker

```rust
pub struct SocketBroker {
    /* private fields */
}
```

The host's handle on one plugin instance's socket broker.

Cheap to clone; every clone shares the broker. Dropping the last clone
stops the broker process and its sockets.

#### SocketBroker::new

```rust
pub fn new(plugin: DiscoveredPlugin, config: Config) -> Self
```

A broker handle for `plugin`; nothing starts until the first
`connect`.

##### Arguments

* `plugin` - The deployed plugin; it must declare `[sockets]`.
* `config` - Host config for the broker's spawn.

#### SocketBroker::set_sink

```rust
pub fn set_sink(&self, sink: Weak<dyn SocketSink>)
```

Sets where socket events go. Only the first call takes effect.

The broker keeps a weak reference, so it never keeps a retired
instance's proxy alive.

#### SocketBroker::open_sockets

```rust
pub fn open_sockets(&self) -> Vec<String>
```

Ids of the sockets the host believes open: broker sockets oldest
id first, then local ones.

#### SocketBroker::adopt_local

```rust
pub fn adopt_local(
    &self,
    socket: LocalSocket,
    attachment: Vec<u8>,
) -> AbiResult<SocketInfo>
```

Makes a WebSocket into the library a socket of this instance and
starts delivering what arrives on it.

##### Arguments

* `socket` - The library's side.
* `attachment` - The guest's initial attachment.

##### Returns

The socket as the guest sees it.

##### Errors

`payload_too_large` for an oversized attachment; `limit_exceeded`
when the instance holds its most origin sockets. The socket is closed
either way.

#### SocketBroker::connect

```rust
pub async fn connect(&self, request: SocketConnectRequest) -> AbiResult<SocketInfo>
```

Opens a socket, starting the broker when none runs.

##### Errors

The broker's refusal or dial failure, or `unavailable` when the
broker cannot be started.

#### SocketBroker::send

```rust
pub async fn send(&self, socket: String, frame: SocketFrame) -> AbiResult<()>
```

Sends one message on an open socket.

##### Errors

`not_found` when the socket is not open; the broker's refusal.

#### SocketBroker::close

```rust
pub async fn close(&self, socket: String, code: u16, reason: String) -> AbiResult<()>
```

Closes a socket; closing an unknown or closed socket is not an error.

##### Errors

The broker's refusal of the code or reason.

#### SocketBroker::set_attachment

```rust
pub async fn set_attachment(&self, socket: String, attachment: Vec<u8>) -> AbiResult<()>
```

Replaces a socket's attachment.

##### Errors

`not_found` when the socket is not open; the broker's refusal.

#### SocketBroker::set_heartbeat

```rust
pub async fn set_heartbeat(
    &self,
    socket: String,
    heartbeat: SocketHeartbeat,
) -> AbiResult<()>
```

Sets, replaces or stops the heartbeat the broker sends on a socket.

##### Errors

`not_found` when the socket is not open; `invalid_params` for a
socket into the library, which needs none; the broker's refusal.

#### SocketBroker::list

```rust
pub async fn list(&self) -> AbiResult<Vec<SocketInfo>>
```

The instance's open sockets, oldest first.

##### Errors

The broker's failure to answer.

Implements: `Clone`

### SpawnPlan

```rust
pub struct SpawnPlan {
    pub launcher: PathBuf,
    pub args: Vec<String>,
    pub native_backend: Option<PathBuf>,
    pub workerd_bin: Option<PathBuf>,
    pub runtime: GuestRuntimeKind,
}
```

Everything the spawn path needs to start one guest.

**Fields**

- `launcher`: Program the jail execs: `bookclerk-workerd`, or the native command on
  the diagnostic transport.
- `args`: Arguments after `launcher` (manifest `args`; diagnostic transport only).
- `native_backend`: Native executable the host spawns as the sibling guest. `None` for
  author isolates and direct native.
- `workerd_bin`: Pinned `workerd` the launcher will spawn (must stay readable in the jail).
- `runtime`: Process tree this plan produces.

#### SpawnPlan::resolve

```rust
pub fn resolve(plugin: &DiscoveredPlugin, transport: SpawnTransport) -> Result<Self>
```

Resolves the launch for `plugin` on `transport` using the host's front door.

##### Errors

Fails when the front door is required but `bookclerk-workerd` or the
pinned `workerd` cannot be found, when a native manifest declares `args`
(the launcher spawns the backend with none), or when a `workerd` manifest
asks for the diagnostic transport.

#### SpawnPlan::resolve_with

```rust
pub fn resolve_with(
    plugin: &DiscoveredPlugin,
    transport: SpawnTransport,
    locate: impl FnOnce() -> Result<WorkerdFrontDoor>,
) -> Result<Self>
```

[`Self::resolve`](#spawnplanresolve) with an injected front-door locator (called only when
the plan needs `bookclerk-workerd`).

##### Errors

Same as [`Self::resolve`](#spawnplanresolve); locator failures are wrapped in the
front-door refusal message.

#### SpawnPlan::fronted_by_workerd

```rust
pub fn fronted_by_workerd(&self) -> bool
```

True when `bookclerk-workerd` is the program the jail execs.

#### SpawnPlan::executable_reads

```rust
pub fn executable_reads(&self) -> Vec<PathBuf>
```

Executable paths the jail must let the launcher tree read and exec.

For [`GuestRuntimeKind::NativeBehindWorkerd`](#guestruntimekind) this is the union of
[`Self::gateway_executable_reads`](#spawnplangateway_executable_reads) and [`Self::guest_executable_reads`](#spawnplanguest_executable_reads).

#### SpawnPlan::gateway_executable_reads

```rust
pub fn gateway_executable_reads(&self) -> Vec<PathBuf>
```

Paths the gateway jail may read to run: `bookclerk-workerd`, `workerd`
and, when present, the pinned Pyodide bundle directory beside
`workerd`, which Python isolates load at start because workerd has no
network of its own.

Direct native uses the guest command as the (only) launcher.

#### SpawnPlan::guest_executable_reads

```rust
pub fn guest_executable_reads(&self) -> Vec<PathBuf>
```

Executables the native sibling jail may read (the backend only).

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### WorkerdFrontDoor

```rust
pub struct WorkerdFrontDoor {
    pub launcher: PathBuf,
    pub workerd_bin: PathBuf,
}
```

Resolved `bookclerk-workerd` launcher and the pinned `workerd` beside it.

**Fields**

- `launcher`: `bookclerk-workerd` executable the jail execs.
- `workerd_bin`: Pinned Cloudflare `workerd` the launcher spawns.

#### WorkerdFrontDoor::locate

```rust
pub fn locate() -> Result<Self>
```

Locates the front door for this host process.

Launcher: [`WORKERD_LAUNCHER_ENV`](#workerd_launcher_env) when set (must be a file), else
beside the current executable (or its `deps/` parent for cargo test
binaries), else on `PATH`. `workerd`: [`WORKERD_BIN_ENV`](#workerd_bin_env) when set
(must be a file), else beside the launcher.

##### Errors

Returns an error naming what was looked for and where when either
binary is missing.

#### WorkerdFrontDoor::locate_in

```rust
pub fn locate_in(dir: &Path) -> Result<Self>
```

Locates the front door looking **only** in `dir` (no environment
overrides, no `PATH`). A test seam for missing-launcher planning.

##### Errors

Returns an error when `dir` lacks `bookclerk-workerd` or `workerd`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### AvailableTheme

```rust
pub struct AvailableTheme {
    pub plugin_key: String,
    pub id: String,
    pub name: String,
    pub description: Option<String>,
    pub version: String,
    pub theme: Result<Theme, String>,
}
```

One theme package the library can choose.

**Fields**

- `plugin_key`: Canonical plugin key; what a choice names.
- `id`: Manifest id, which the command line takes.
- `name`: Manifest name, or the id when it gives none.
- `description`: What the package says about itself, when it does.
- `version`: Package version; `0.0.0` for a folder that names none.
- `theme`: The checked theme, or why the package can't be used.

Implements: `Clone`, `Debug`

### HostWebhooks

```rust
pub struct HostWebhooks {
    /* private fields */
}
```

The `WEBHOOKS` hook of one session: the library, the deployed instance
and the approved rows.

Implements: `Clone`, `Webhooks`

### WebhookEndpoint

```rust
pub struct WebhookEndpoint {
    pub row: WebhookManifest,
    pub key: Option<Zeroizing<Vec<u8>>>,
}
```

What the public route needs to check a request for one webhook of an
instance this node runs.

**Fields**

- `row`: The manifest's `[[webhooks]]` row.
- `key`: The value of the setting the row's rule names (a shared secret or a
  public key), when it names one and the operator set it.

Implements: `Clone`, `Debug`

## Enums

### SpawnHealth

```rust
pub enum SpawnHealth {
    Healthy,
    SpawnFailed { detail: String },
    HealthFailed { detail: String },
}
```

Result of spawn plus the health RPC.

**Variants**

- `Healthy`: Health succeeded.
- `SpawnFailed`: The guest did not start. No config revision was applied.
  - `detail`: Bounded later by the observation writer.
- `HealthFailed`: The guest started and health failed. The install tree stays.
  - `detail`: Bounded later by the observation writer.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### StateScope

```rust
pub enum StateScope {
    Local,
    Link(LinkStateDir),
}
```

Whose library a guest works for, which keeps one library's plugin state
apart from another's on the same install.

A branch runs the plugins of every library it joined beside its own. Two
libraries can deploy the same plugin key, so the key alone cannot name
the guest's state: each joined library gets its own subtree under
`plugin-state/`, and this install's own guests keep the top level.

**Variants**

- `Local`: This install's own library: `plugin-state/<PluginKey fs-id>/`.
- `Link`: A library this install is a branch of:
  `plugin-state/<link dir>/<PluginKey fs-id>/`.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### PluginError

```rust
pub enum PluginError {
    Message(String),
    InstanceSelection(String),
    Conflict(String),
    NotFound(String),
    Unavailable { message: String, details: Option<ErrorDetails> },
    Io(Error),
    Json(Error),
    Toml(Error),
    Manifest(Error),
    Other(Error),
    RateLimited { message: String, retry_after: Option<Duration>, details: Option<ErrorDetails> },
    RefreshKeptElsewhere(String),
    Abi { code: String, message: String, details: Option<ErrorDetails> },
}
```

Failures from discovery, RPC, consent, or plugin adapters.

**Variants**

- `Message`: Operator-facing error text with no structured code.
- `InstanceSelection`: Instance selection failed closed: missing, wrong plugin key, or ambiguous.
  
  Callers match this variant instead of the message text.
- `Conflict`: The request conflicts with library state (an alias owned by another
  plugin, a version installed with different content).
- `NotFound`: A plugin, version, or row the request names does not exist.
- `Unavailable`: Backend or plugin transport is temporarily unreachable; retry the same
  idempotency key when the caller still holds consume-once material.
  - `message`: Operator-facing explanation.
  - `details`: The guest's structured detail object, when it sent one.
- `Io`: Filesystem or process I/O failure.
- `Json`: JSON encode/decode failure on the RPC wire or grant file.
- `Toml`: TOML decode failure (settings tables, legacy paths).
- `Manifest`: Invalid or unsupported `plugin.toml` / package manifest.
- `Other`: Catch-all for otherwise unclassified failures.
- `RateLimited`: The guest's backend asked it to slow down (ABI `rate_limited`);
  `retry_after` is how long it said, when it did.
  - `message`: Operator-facing explanation (which backend, which call).
  - `retry_after`: How long the backend asked to be left alone, when it said.
  - `details`: The guest's structured detail object as it came
    (`retryAfterMs` included), when it sent one.
- `RefreshKeptElsewhere`: A single-keeper storefront refused an expired sign-in it was told
  another install keeps (ABI `unauthorized`, `details.reason =
  "refresh_kept_elsewhere"`): it did not refresh it at the store.
- `Abi`: Guest ABI error with a preserved wire `code` (including `unknown`).
  - `code`: Wire error code (`not_found`, `unknown`, …).
  - `message`: Operator-facing explanation.
  - `details`: The guest's structured detail object (`PluginError.details`), kept
    so a binding guest receives what the adapter produced; `None`
    when the error carried none.

#### PluginError::message

```rust
pub fn message(msg: impl Into<String>) -> Self
```

Builds a [`PluginError::Message`](#pluginerror) from any displayable string.

##### Arguments

* `msg` - Operator-facing explanation; must not embed secrets.

##### Returns

A message-only [`PluginError`](#pluginerror).

#### PluginError::conflict

```rust
pub fn conflict(msg: impl Into<String>) -> Self
```

Builds a [`PluginError::Conflict`](#pluginerror).

#### PluginError::unavailable

```rust
pub fn unavailable(msg: impl Into<String>) -> Self
```

Builds a structured unavailable error (lost RPC, timeout, incomplete reply).

#### PluginError::instance_selection

```rust
pub fn instance_selection(msg: impl Into<String>) -> Self
```

Instance id, plugin key, or alias cannot select exactly one instance.

#### PluginError::is_instance_selection

```rust
pub fn is_instance_selection(&self) -> bool
```

True when spawn must stop instead of skipping this guest.

#### PluginError::from_abi

```rust
pub fn from_abi(code: Option<&str>, message: impl Into<String>) -> Self
```

Maps a guest ABI error, preserving [`unavailable`](#pluginerrorunavailable)
so atomic retries can classify without string matching.

#### PluginError::from_abi_error

```rust
pub fn from_abi_error(err: PluginError) -> Self
```

Maps a guest ABI error like [`Self::from_abi`](#pluginerrorfrom_abi), keeping its `details`.

##### Arguments

* `err` - The guest's error.

##### Returns

[`Self::Unavailable`](#pluginerror) for `unavailable`, otherwise [`Self::Abi`](#pluginerror) with
the wire code; both keep the message and details.

#### PluginError::is_ambiguous_transport

```rust
pub fn is_ambiguous_transport(&self) -> bool
```

True when an atomic-execute caller should retry the same operation id.

Relies on the structured [`Self::Unavailable`](#pluginerror) variant (guest ABI
`unavailable`, RPC timeout, or a closed guest) rather than matching
`D1 HTTP` strings: permanent 4xx from D1 is `internal` / `invalid_params`.

Implements: `Debug`, `Display`, `Error`, `From<Error>`, `From<PluginError>`

### DestinationSession

```rust
pub enum DestinationSession {
    Resident(Arc<PluginSession>),
    OnDemand(Arc<OnDemandStorage>),
}
```

A deployed destination's guest, as handed to a job that calls the
guest's entrypoints directly.

**Variants**

- `Resident`: A guest that is always running.
- `OnDemand`: A guest that sleeps while idle; [`Self::lend`](#destinationsessionlend) starts it.

#### DestinationSession::lend

```rust
pub async fn lend(&self) -> Result<HeldSession, String>
```

The guest's session, starting the guest when it sleeps; it stays
awake until the returned value is dropped.

##### Errors

Returns an error when an on-demand guest was retired or cannot start.

Implements: `Clone`

### MigrationPreviewError

```rust
pub enum MigrationPreviewError {
    RequiresExclusivity,
    InvalidAdapter(String),
    SourceMissing { adapter: String, detail: String },
    SourceUnreadable { adapter: String, detail: String },
}
```

Why a backend-migration preview did not count the source.

Each variant is a category an operator can act on. [`Display`] is the
full operator-facing text (it can carry adapter or engine detail, so the
CLI prints it); [`Self::code`](#migrationpreviewerrorcode) and [`Self::public_message`](#migrationpreviewerrorpublic_message) are the safe
form for an HTTP response.

[`Display`]: https://doc.rust-lang.org/stable/core/fmt/trait.Display.html

**Variants**

- `RequiresExclusivity`: A copy was requested; no adapter can fence every writer through cutover.
- `InvalidAdapter`: The source or destination selection does not name a usable,
  distinct database adapter.
- `SourceMissing`: The source database the adapter was pointed at does not exist.
  - `adapter`: Source adapter selection as the operator gave it.
  - `detail`: Adapter or engine detail; never part of an HTTP response.
- `SourceUnreadable`: The source exists but could not be opened read-only or counted.
  - `adapter`: Source adapter selection as the operator gave it.
  - `detail`: Adapter or engine detail; never part of an HTTP response.

#### MigrationPreviewError::code

```rust
pub fn code(&self) -> &'static str
```

Stable machine slug for an HTTP error body.

#### MigrationPreviewError::public_message

```rust
pub fn public_message(&self) -> String
```

Operator guidance without adapter, engine, or credential detail.

The adapter selections echoed here are the operator's own input.

Implements: `Debug`, `Display`, `Error`

### StorageRole

```rust
pub enum StorageRole {
    Destination,
    Intake,
}
```

What the host does with a deployed storage instance.

The role comes from the instance's `core.intake` document. It is read
when the guest starts and again by
[`DestinationRegistry::refresh_roles`](#destinationregistryrefresh_roles) before every routing decision,
so the registered role follows the stored one even when the document
changes after the guest was published.

**Variants**

- `Destination`: An acquire destination: acquired books are written to it.
- `Intake`: A drop folder: the host lists it and ingests what lands there, and
  never writes acquired books to it.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### PathRefusal

```rust
pub enum PathRefusal {
    Inside { path: PathBuf, protected: PathBuf },
    Holds { path: PathBuf, protected: PathBuf },
    Relative(PathBuf),
}
```

Why a path was refused.

**Variants**

- `Inside`: The path is, or is inside, a protected folder.
  - `path`: The resolved path.
  - `protected`: The protected folder.
- `Holds`: The path is a folder that holds a protected one.
  - `path`: The resolved path.
  - `protected`: The protected folder inside it.
- `Relative`: The path is not absolute once resolved.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

### OriginUpgrade

```rust
pub enum OriginUpgrade {
    Accepted(LocalSocket),
    Refused(OriginRefusal),
}
```

The library's answer to one WebSocket upgrade a relay plugin carries.

**Variants**

- `Accepted`: The library accepted: its side of the socket.
- `Refused`: The library answered without upgrading.

### Activate

```rust
pub enum Activate {
    Always,
    IfNone,
    Never,
}
```

When installing moves the active pointer.

**Variants**

- `Always`: Always point at the new version (`update`, `--activate`).
- `IfNone`: Only when the plugin has no active version yet (first install).
- `Never`: Never; install only.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### ModelState

```rust
pub enum ModelState {
    NotInstalled,
    Checking,
    Downloading { received_bytes: u64, total_bytes: u64 },
    Waiting { detail: String },
    DownloadsOff,
    Installed,
}
```

Where one model stands on this node.

**Variants**

- `NotInstalled`: Not on this node and not wanted: another model is chosen.
- `Checking`: Chosen, and the host has not looked at the files yet.
- `Downloading`: Chosen and being downloaded.
  - `received_bytes`: Bytes on disk so far.
  - `total_bytes`: Bytes of the whole model.
- `Waiting`: Chosen, and the last download failed; the host tries again.
  - `detail`: Why the last download failed, without addresses or tokens.
- `DownloadsOff`: Chosen but not on this node, and this node does not download
  models (`plugins.models.download = false`).
- `Installed`: Every file is on this node and matches the pin.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ProvisionRunError

```rust
pub enum ProvisionRunError {
    NotOffered(String),
    BadInput(String),
    Refused(PluginError),
    Answer(ProvisionRefusal),
    Host(String),
}
```

Why a guided setup run did not produce something to store.

**Variants**

- `NotOffered`: The plugin offers no guided setup, or not with this grant, or does
  not remove what it creates.
- `BadInput`: An input is not one `[provisioning] inputs` lists, or the inputs are
  too long.
- `Refused`: The guest refused the run (its typed error, for example a choice it
  cannot honour or a token without the needed permissions).
- `Answer`: The guest's answer broke the provisioning contract.
- `Host`: The guest could not be prepared, spawned, opened or reached in time.

Implements: `Debug`, `Display`, `Error`, `From<ProvisionRefusal>`

### RemoteApprovalError

```rust
pub enum RemoteApprovalError {
    NotRequested(String),
    Conflict(String),
    Invalid(String),
    Store(String),
}
```

Why [`approve_remote_request`](#approve_remote_request) refused, by cause, so a caller (the
operator API) can tell "review again" from "fix the input" from "retry
later".

**Variants**

- `NotRequested`: No request is recorded for that library and plugin.
- `Conflict`: The recorded request is not the reviewed one (its digest differs),
  or it changed between the read and the write (the store's
  compare-and-swap), or an automatic approval met a revoke: review it
  again.
- `Invalid`: The recorded request does not parse, the narrowing names something
  the request does not ask for, or a field is malformed.
- `Store`: The store failed (a fault that may pass).

Implements: `Debug`, `Display`, `Error`, `From<LibraryError>`

### RemoteConsentState

```rust
pub enum RemoteConsentState {
    Consented(Box<PluginGrant>),
    Pending,
    NeedsReapproval,
    Invalid,
}
```

How this host stands on one owner plugin's request.

**Variants**

- `Consented`: Approved and the request is within what was reviewed: the guest
  runs with this grant.
- `Pending`: Never approved (or revoked): waiting for the host's operator.
- `NeedsReapproval`: Approved once, but the request now asks for more than was reviewed,
  cannot run without a scope this host denied, or names another archive.
- `Invalid`: The request or the stored approval does not parse; nothing runs.

#### RemoteConsentState::grant

```rust
pub fn grant(&self) -> Option<&PluginGrant>
```

The grant to run with, when consented.

#### RemoteConsentState::as_str

```rust
pub fn as_str(&self) -> &'static str
```

Stable text for observations and listings.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### LookupKind

```rust
pub enum LookupKind {
    Prices,
    Titles,
}
```

What a catalog lookup asks a storefront, which decides the lanes it
shares ([`PluginSession::storefront_lookup`](#pluginsessionstorefront_lookup)).

**Variants**

- `Prices`: Prices, of a page of titles or of one. A batch may take the guest
  several seconds and four store requests at a time.
- `Titles`: A search or one title's detail, usually a single store request.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### LocalInbound

```rust
pub enum LocalInbound {
    Frame(SocketFrame),
    Closed { code: u16, reason: Option<String>, clean: bool },
}
```

What the library's side of a [`LocalSocket`](#localsocket) delivers.

**Variants**

- `Frame`: One message from the library.
- `Closed`: The socket ended; nothing more arrives on it.
  - `code`: WebSocket close code; 1006 when it dropped without one.
  - `reason`: Close reason the library sent; `None` when none.
  - `clean`: Whether the close handshake completed.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### LocalOutbound

```rust
pub enum LocalOutbound {
    Frame(SocketFrame),
    Close { code: u16, reason: String },
}
```

What the guest asks of the library's side of a [`LocalSocket`](#localsocket).

**Variants**

- `Frame`: Send one message to the library.
- `Close`: Close the socket with this code (already checked) and reason.
  - `code`: WebSocket close code.
  - `reason`: Close reason, at most 123 bytes.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### SocketEvent

```rust
pub enum SocketEvent {
    Message(SocketMessage),
    Closed(SocketClosed),
}
```

What a socket delivered: a message, or its close.

**Variants**

- `Message`: One message on an open socket.
- `Closed`: The socket ended; nothing more arrives on it.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### GuestRuntimeKind

```rust
pub enum GuestRuntimeKind {
    Workerd,
    NativeBehindWorkerd,
    NativeDirect,
}
```

Process tree the jail will contain, as reported in [`crate::ExecutorIdentity`](#executoridentity).

**Variants**

- `Workerd`: `bookclerk-workerd` + the pinned `workerd` running author modules.
- `NativeBehindWorkerd`: `bookclerk-workerd` + `workerd` (control plane) + the native guest.
- `NativeDirect`: The native guest alone, spoken to directly (diagnostic transport).

#### GuestRuntimeKind::label

```rust
pub fn label(self) -> &'static str
```

Stable label used in executor identities and logs.

#### GuestRuntimeKind::process_overhead

```rust
pub fn process_overhead(self) -> u32
```

Payload occupancy before guest-owned children.

`NativeDirect`: the guest (1). `Workerd`: `bookclerk-workerd` plus the
pinned `workerd` (2). `NativeBehindWorkerd`: gateway payload (2) plus
the native guest (1) = 3. This count does **not** include the two
`bookclerk-jail` supervisors. The Windows outer session Job adds those
supervisors ([`crate::consent::WINDOWS_SESSION_PROCESS_BASELINE`](#windows_session_process_baseline)); Linux
`pids.max` stays on a thread budget and must not reuse the Windows
process total.

#### GuestRuntimeKind::fronted_by_workerd

```rust
pub fn fronted_by_workerd(self) -> bool
```

True when `bookclerk-workerd` is the program the jail execs.

#### GuestRuntimeKind::for_manifest

```rust
pub fn for_manifest(runtime: PluginRuntimeKind, transport: SpawnTransport) -> Self
```

Runtime kind a manifest resolves to under `transport`.

A data package never gets here with anything to run
([`SpawnPlan::resolve_with`](#spawnplanresolve_with) refuses it); it counts as an isolate, the
stricter answer to both questions asked of a kind.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

### SpawnTransport

```rust
pub enum SpawnTransport {
    WorkerdFrontDoor,
    DirectNativeDiagnostic,
}
```

Which transport a spawn uses to reach the guest.

**Variants**

- `WorkerdFrontDoor`: Product path: `bookclerk-workerd` fronts every guest, native or isolate.
- `DirectNativeDiagnostic`: Host ↔ native Cap'n Proto on the guest's own stdio, no isolate.
  
  Diagnostic only: shell-probe jail tests and transport benchmarks. A
  `runtime = "workerd"` manifest cannot use it (there is no native guest
  to talk to) and the product binaries never select it.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

## Functions

### set_web_app_origin

```rust
pub fn set_web_app_origin(origin: Option<&str>)
```

Sets the origin `env.PATRONS.linkUrl` builds its addresses on.

#### Arguments

* `origin` - Scheme, host and port; `None` or blank when the library has
  no public origin, which makes `linkUrl` answer `unavailable`.

### apply_grant_store

```rust
pub fn apply_grant_store(store: &PluginGrantStore)
```

Reconcile every live session against a loaded **persisted** grant store.

Missing keys and [`crate::grant_revision`](#grant_revision) mismatches are fenced. Effective
[`authority_revision`](#authority_revision) (host overlays, clamped budgets) is **not** compared
to the persisted digest. Host-config overlay changes fence through
[`crate::ExecutorIdentity::configuration_revision`](#executoridentity).

### authority_revision

```rust
pub fn authority_revision(grant: &PluginGrant) -> String
```

Canonical SHA-256 of security-relevant **effective** authority.

Hash the grant **after** manifest ∩ operator ∩ host policy and host-controlled
overlays (TCP/CIDR implied by configured destinations, clamped budgets).
Omits `approved_at` and display aliases except the PluginKey. Distinct from
[`crate::grant_revision`](#grant_revision) and [`crate::ExecutorIdentity::configuration_revision`](#executoridentity).

### fence_plugin_key

```rust
pub fn fence_plugin_key(plugin_key: &str)
```

Fences every live session for `plugin_key` (grant/authority change).

### fence_stale_grant_revisions

```rust
pub fn fence_stale_grant_revisions(plugin_key: &str, current_grant_revision: &str)
```

Fences live sessions whose **persisted** [`crate::grant_revision`](#grant_revision) is not current.

### fence_stale_sessions

```rust
pub fn fence_stale_sessions(plugin_key: &str, current_revision: &str)
```

Fences live sessions for `plugin_key` whose revision is not `current_revision`.

Pass an empty `current_revision` to fence every session for the key.
Each fenced session is cancelled **and** its shutdown hook is invoked
immediately (the vat's stop signal, which kills the child and mediated
sockets). Hooks run after the live-table lock is released.

### is_fenced

```rust
pub fn is_fenced(flag: &Arc<AtomicBool>) -> bool
```

True when this cancel flag has been fenced.

### live_session_count

```rust
pub fn live_session_count() -> usize
```

Sessions currently registered with the process-wide authority table.

### notify_grants_changed

```rust
pub fn notify_grants_changed()
```

Wake the grant watcher in **this** process (same-process save / tests).

Cross-process CLI writes are observed by polling the grants file.

### reconcile_grants_from_disk

```rust
pub fn reconcile_grants_from_disk(files_dir: &Path)
```

Load `plugin-grants.json` and fence sessions that no longer match.

Unreadable / malformed files are left untouched for this tick so a
torn write cannot mass-fence. [`PluginGrantStore::save`](#plugingrantstoresave) writes atomically.

### register_session

```rust
pub fn register_session(plugin_key: &str, revision: &str) -> Arc<AtomicBool>
```

Registers a live session and returns its cancel flag.

Drop the session (or call [`unregister_session`](#unregister_session)) when the vat exits.
Sessions registered this way are still cancelled on grant change, but
have no shutdown hook — prefer [`register_session_with_shutdown`](#register_session_with_shutdown) for
product vats so fencing does not wait for the next RPC.

### register_session_revisions

```rust
pub fn register_session_revisions(
    plugin_key: &str,
    grant_revision: &str,
    revision: &str,
    shutdown: SessionShutdown,
) -> Arc<AtomicBool>
```

Registers a live session with distinct persisted vs effective revisions.

`grant_revision` is the digest of the **stored** operator grant. `revision`
is [`authority_revision`](#authority_revision) of the **effective** runtime grant (after host
overlays). The grant watcher compares grant revisions only.

### register_session_with_shutdown

```rust
pub fn register_session_with_shutdown(
    plugin_key: &str,
    revision: &str,
    shutdown: SessionShutdown,
) -> Arc<AtomicBool>
```

Registers a live session whose shutdown hook runs the instant it is fenced.

Call this **after** the vat work channel exists so `shutdown` can send
the vat's stop signal without racing spawn.

### spawn_grant_watcher

```rust
pub fn spawn_grant_watcher(files_dir: PathBuf) -> Arc<AtomicBool>
```

Spawn the daemon grant watcher (fire-and-forget).

#### Returns

Stop flag; set it to end the loop (tests). Production callers leak the task
until process exit.

### subscribe_grant_changes

```rust
pub fn subscribe_grant_changes() -> Receiver<u64>
```

Subscribes to applied changes, including grant files written by the CLI.

### unregister_session

```rust
pub fn unregister_session(flag: &Arc<AtomicBool>)
```

Drops a previously registered cancel flag from the live set.

### watch_grants_loop

```rust
pub async fn watch_grants_loop(files_dir: PathBuf, stop: Arc<AtomicBool>)
```

Watch `plugin-grants.json` until the process exits.

In-process [`notify_grants_changed`](#notify_grants_changed) wakes immediately; CLI writes in
another process are picked up within [`GRANT_WATCH_INTERVAL`](#grant_watch_interval).

### bucket_cycle

```rust
pub fn bucket_cycle(
    grants: &PluginGrantStore,
    approved: &PluginGrant,
    instances: &[BucketInstance],
) -> Option<Vec<String>>
```

Finds a loop of bucket mappings that saving `approved` would complete.

Every instance of a plugin holds the buckets of that plugin's one grant,
so each declared, approved and mapped binding leads from each of its
instances to the binding's destination. An instance mapped to itself is not a loop:
[`HostBuckets::granted`](#hostbucketsgranted) leaves that binding out.

#### Arguments

* `grants` - The stored grants; the one `approved` replaces is ignored.
* `approved` - The grant about to be saved.
* `instances` - Every plugin instance of the library.

#### Returns

The instance ids along a shortest loop, starting with an instance of the
approved plugin and without repeating it at the end, or `None` when no
loop passes through that plugin. A loop between other plugins only is
not reported, since this grant neither makes nor mends it.

### install_bundled_platform_plugins

```rust
pub async fn install_bundled_platform_plugins(config: &Config)
```

Installs bundled platform plugins from beside the running executable into the files directory.

A no-op when no `plugins/` directory sits beside the executable (development
builds) or this process already tried that files directory. The hashing and copying
run on the blocking pool. Failures are logged and do not stop startup:
discovery then reports the missing or untrusted plugin the same way it
would without a bundle.

When something has to be installed the sync takes the files directory's
[`bookclerk_plugin_catalog::PluginMutationLock`](../bookclerk_plugin_catalog/README.md#pluginmutationlock), so the first call for a
files directory must not run while this process holds that lock.

#### Arguments

* `config` - Host configuration: its files directory owns `plugins/` and
  the install ledger, and its plugin search folders are checked for plugins
  that already use a bundled plugin's name.

### active_processes_for

```rust
pub fn active_processes_for(runtime: GuestRuntimeKind, extra: u32) -> u32
```

Absolute Spec `active_processes` from runtime overhead + extra budget.

### ai_task_grant

```rust
pub fn ai_task_grant(task: AiTask) -> String
```

Grant token for running models of `task` through the `AI` binding.

### bucket_grant

```rust
pub fn bucket_grant(binding: &str) -> String
```

Grant token for the `[[buckets]]` binding `binding`.

### consent_request

```rust
pub fn consent_request(manifest: &PluginManifest, plugin_key: &PluginKey) -> PluginGrant
```

Build the consent request surface from a manifest and its PluginKey.

### consent_request_alias

```rust
pub fn consent_request_alias(manifest: &PluginManifest) -> PluginGrant
```

Build the consent request surface from a manifest (alias only; tests).

### consent_summary

```rust
pub fn consent_summary(grant: &PluginGrant) -> Vec<String>
```

Human-readable consent lines for CLI/UI.

### cores_to_percent

```rust
pub fn cores_to_percent(cores: f64) -> u32
```

Convert cores to Spec/config percent-of-one-core, rounded to 0.01 core.

### cron_grant

```rust
pub fn cron_grant(cron: &str) -> String
```

Grant token for firing the normalized cron schedule `cron`.

### database_binding_name

```rust
pub fn database_binding_name(binding: &str) -> Option<&str>
```

The binding name when a grant entry is a named database binding.

### effective_cpu_cores

```rust
pub fn effective_cpu_cores(value: Option<f64>) -> f64
```

Clamp operator/manifest cores into `0.01..=`[`host_cpu_cores_max`](#host_cpu_cores_max).

### effective_cpu_rate_percent

```rust
pub fn effective_cpu_rate_percent(value: Option<u32>) -> u32
```

Resolved jail Spec CPU rate as percent of one logical CPU.

Clamped to `1..=`[`host_cpu_rate_max`](#host_cpu_rate_max) (100 × logical CPUs).

### effective_disk_budget_bytes

```rust
pub fn effective_disk_budget_bytes(grant: Option<&PluginGrant>) -> u64
```

Resolved disk budget in bytes for `data/` and `tmp/` checks.

### effective_disk_mib

```rust
pub fn effective_disk_mib(value: Option<u32>) -> u32
```

Resolved disk budget in MiB (default + host clamp).

### effective_extra_processes

```rust
pub fn effective_extra_processes(value: Option<u32>) -> u32
```

Clamp an operator/manifest extra-process budget (`0..=`[`PLUGIN_JAIL_EXTRA_PROCESSES_MAX`](#plugin_jail_extra_processes_max)).

### effective_grant

```rust
pub fn effective_grant(existing: &PluginGrant, requested: &PluginGrant) -> PluginGrant
```

Spawn/delivery grant: stored approval is authoritative, host-normalized.

Structural capabilities stay at the stored operator snapshot (narrowed).
Network destinations re-evaluate the current manifest against the stored
approval plus persisted operator additions/denials: the manifest can drop
a destination but never add one the operator did not approve, and
undeclared public redirects follow the manifest only while the stored
grant allows them. A stored grant that names no network mode denies the
network: what the manifest asks for is never an approval.

### effective_memory_mib

```rust
pub fn effective_memory_mib(value: Option<u32>) -> u32
```

Resolved jail Spec memory ceiling in MiB.

### format_cpu_cores

```rust
pub fn format_cpu_cores(cores: f64) -> String
```

Format cores for operator-facing text (`0.80`).

### grant_covers

```rust
pub fn grant_covers(existing: &PluginGrant, requested: &PluginGrant) -> bool
```

True when a stored grant is usable for enable/spawn of this PluginKey.

The grant must be for the same PluginKey and the same manifest `id`: the
id names the host variables it approved, so a package that renames itself
asks again. That match is enough. Extra capabilities on a newer manifest
stay pending until the operator approves them; [`effective_grant`](#effective_grant)
intersects.

### grant_has_binding

```rust
pub fn grant_has_binding(grant: &PluginGrant, name: &str) -> bool
```

True when `grant.bindings` contains `name` (case-insensitive).

### grant_revision

```rust
pub fn grant_revision(grant: &PluginGrant) -> String
```

Canonical SHA-256 of a grant's security-relevant fields (not presentation).

### grant_within_ceiling

```rust
pub fn grant_within_ceiling(existing: &PluginGrant, requested: &PluginGrant) -> bool
```

True when an existing grant stays within the manifest request surface.

Used for **platform auto-grants** (installer envelope). Operator approvals
are not limited to this subset — see [`validate_approved_grant`](#validate_approved_grant). A domain
is inside the surface when a requested pattern covers it, so an operator
may narrow `*` to named hosts, or when the operator added it.

### granted_buckets

```rust
pub fn granted_buckets(grant: &PluginGrant) -> Vec<String>
```

Approved `[[buckets]]` bindings on a grant, in name order.

### granted_database_bindings

```rust
pub fn granted_database_bindings(grant: &PluginGrant) -> Vec<String>
```

Consented database binding names on a grant, in manifest-set order.

### granted_host_env

```rust
pub fn granted_host_env(grant: &PluginGrant) -> Vec<String>
```

Approved `[capabilities.host_env]` names on a grant, in name order.

### granted_host_files

```rust
pub fn granted_host_files(grant: &PluginGrant) -> Vec<String>
```

Approved `[capabilities.host_files]` paths on a grant, in path order.

### granted_jobs_from_manifest

```rust
pub fn granted_jobs_from_manifest(manifest: &PluginManifest) -> BTreeSet<String>
```

Job trigger types declared by `[triggers].jobs`.

### granted_media_hosts

```rust
pub fn granted_media_hosts(grant: &PluginGrant) -> Vec<String>
```

Approved `[capabilities.media_hosts]` hosts on a grant, in name order.

### granted_queue_consumers

```rust
pub fn granted_queue_consumers(grant: &PluginGrant) -> Vec<String>
```

Consented queue consumer names on a grant.

### granted_webhook_responders

```rust
pub fn granted_webhook_responders(grant: &PluginGrant) -> Vec<String>
```

Approved `[[webhooks]]` rows the plugin answers itself, in name order.

### granted_webhooks

```rust
pub fn granted_webhooks(
    manifest: &PluginManifest,
    grant: &PluginGrant,
) -> Vec<WebhookManifest>
```

The `[[webhooks]]` rows of `manifest` that `grant` approves, in manifest
order. The `WEBHOOKS` binding and the public route serve these and no
others.

### host_cpu_cores_max

```rust
pub fn host_cpu_cores_max() -> f64
```

Host max jail CPU in cores (`logical_cpus` as a 2 d.p. float).

### host_cpu_rate_max

```rust
pub fn host_cpu_rate_max() -> u32
```

Host CPU rate ceiling in one-core percent units (`logical_cpus × 100`).

### host_env_grant

```rust
pub fn host_env_grant(name: &str) -> String
```

Grant token for reading the `[capabilities.host_env]` name `name`.

### host_file_grant

```rust
pub fn host_file_grant(path: &str) -> String
```

Grant token for reading the `[capabilities.host_files]` path `path`.

### host_overlay_config_digest

```rust
pub fn host_overlay_config_digest(config: &Config) -> String
```

SHA-256 of host config that participates in implied network overlays.

Changing a Postgres URL must mint a new executor
`configuration_revision` and fence live sessions. Plugin endpoints are
network settings the operator approves, not host overlays.

### inject_workerd_grant_env

```rust
pub fn inject_workerd_grant_env(cmd: &mut Command, grant: &PluginGrant)
```

Injects effective-grant overrides for `bookclerk-workerd` into a guest command.

Must be called after `env_clear` (explicit `BOOKCLERK_*` is blocked from
inheritance). Domains are always set (possibly empty) so a subset approval
cannot fall back to the full manifest allowlist.

#### Arguments

* `cmd` - Guest process command being prepared for spawn.
* `grant` - Effective covering grant for this plugin.

### is_platform_envelope

```rust
pub fn is_platform_envelope(grant: &PluginGrant) -> bool
```

True when `grant` stays inside the platform installer envelope: only
`config` / `work_fs` bindings, and no network beyond what the host's own
table allows the platform plugin the grant names
([`bookclerk_plugin_catalog::PlatformNetwork`](../bookclerk_plugin_catalog/README.md#platformnetwork)). That is the request a
Bookclerk platform plugin may receive without the operator being asked.

### jail_process_overhead

```rust
pub fn jail_process_overhead(runtime: GuestRuntimeKind) -> u32
```

Fixed payload occupancy for the launcher / primary guest tree.

Workerd isolate: `bookclerk-workerd` plus the `workerd` child (2).
Native behind workerd: those two plus the native guest (3). Direct native
(diagnostic transport): the guest (1). The Windows outer Job adds the two
jail supervisors on top of the native-behind payload; see
[`WINDOWS_SESSION_PROCESS_BASELINE`](#windows_session_process_baseline).

### kv_grant

```rust
pub fn kv_grant(binding: &str) -> String
```

Grant token for the `[[kv_namespaces]]` binding `binding`.

### media_host_grant

```rust
pub fn media_host_grant(host: &str) -> String
```

Grant token for the normalized `[capabilities.media_hosts]` host `host`.

### missing_required_scopes

```rust
pub fn missing_required_scopes(
    approved: &BTreeSet<Scope>,
    requested: &PluginGrant,
) -> BTreeSet<Scope>
```

The scopes the plugin in `requested` cannot run without that `approved`
does not cover, in scope order.

#### Arguments

* `approved` - The scopes an Administrator approved.
* `requested` - The request of the current manifest.

### network_compatible

```rust
pub fn network_compatible(existing: &str, requested: &str) -> bool
```

Returns true when a stored network mode can satisfy a requested network mode.

#### Arguments

* `existing` - Network mode already approved by the operator.
* `requested` - Network mode requested by the current plugin manifest.

#### Returns

`true` when the modes match, or when an existing `deny` grant is stricter
than a requested `outbound` grant.

### node_logical_cpus

```rust
pub fn node_logical_cpus() -> u32
```

Logical CPUs visible to this process (at least 1).

### notify_type_grant

```rust
pub fn notify_type_grant(id: &str) -> String
```

Grant token for raising notifications of the declared type `id`.

### overlay_host_implied_network

```rust
pub fn overlay_host_implied_network(
    grant: &mut PluginGrant,
    plugin: &DiscoveredPlugin,
    config: &Config,
    discovered: &[DiscoveredPlugin],
)
```

Overlay TCP + CIDR implied by host configuration (not persisted).

Not operator-invented structural authority. The operator already configured
the destination URL; spawn injects matching `EgressPolicy` so the nested
native guest can `connect()` it. Covers:

- active Postgres `[database.postgres].url`

Occupancy is uniquified with [`crate::resolve_plugin_slot`]: a bare alias
overlays only the unique occupant, and a PluginKey never overlays a twin.

No-op unless the covering grant is outbound.

#### Arguments

* `grant` - Effective covering grant (mutated in place).
* `plugin` - Guest being spawned.
* `config` - Host config (URL already env-applied).
* `discovered` - Installs used to uniquify occupancy (must include `plugin`).

### pending_structural

```rust
pub fn pending_structural(
    existing: &PluginGrant,
    requested: &PluginGrant,
) -> PendingStructural
```

Structural capabilities the current manifest requests that the stored grant
does not yet authorize.

### percent_to_cores

```rust
pub fn percent_to_cores(percent: u32) -> f64
```

Convert Spec/config percent-of-one-core (100 = 1.00 core) to cores (2 d.p.).

### queue_consumer_grant

```rust
pub fn queue_consumer_grant(queue: &str) -> String
```

Grant token for consuming `queue`.

### queue_producer_grant

```rust
pub fn queue_producer_grant(binding: &str) -> String
```

Grant token for sending through the `[[queues.producers]]` binding `binding`.

### reapprove_grant

```rust
pub fn reapprove_grant(
    existing: &PluginGrant,
    requested: &PluginGrant,
) -> Result<PluginGrant>
```

Re-approves the current request on top of a stored grant, keeping the
operator's earlier answers.

This is what accepting the web consent dialog unchanged does, for a
caller with no dialog (`bookclerk plugins approve`):

- Structural capabilities (entrypoints, jobs, bindings, compatibility
  flags) are what the current version declares.
- Scopes are the ones it asks for, minus the optional ones an
  Administrator refused.
- Network destinations are the request's, minus the destinations the
  operator denied, plus the ones they added (`operator_denied_*` /
  `operator_added_*`, rebuilt for legacy grants as [`effective_grant`](#effective_grant)
  does). A TCP denial removes the denied ports of that host.
- Network mode stays `deny` when the operator turned network off for a
  version that asked for destinations; otherwise it is the request's.
- The operator's redirect answer and the own `User-Agent` hosts they
  refused stay answered; a host the request newly declares is approved.
- Budgets are the request's: a grant cannot tell a budget the operator
  chose from one it inherited, and a new version may need more.

The draft then goes through [`validate_approved_grant`](#validate_approved_grant), so the stored
`operator_*` sets are recomputed against the current request.

#### Arguments

* `existing` - The stored grant for this PluginKey.
* `requested` - Consent request generated from the current manifest.

#### Returns

The normalized grant to store.

#### Errors

Returns [`PluginError`](#pluginerror) when the draft fails [`validate_approved_grant`](#validate_approved_grant)
(for example a stored addition is no longer a valid pattern).

### reasked_scopes

```rust
pub fn reasked_scopes(existing: &PluginGrant, requested: &PluginGrant) -> BTreeSet<Scope>
```

The scopes a new approval of `requested` grants when it says nothing about
single scopes: all of them, except optional ones refused in `existing`.

### reconcile_host_overlay_authority

```rust
pub fn reconcile_host_overlay_authority(config: &Config)
```

Recomputes effective overlay authority and fences sessions that no longer match.

Host-config destination changes do not touch `plugin-grants.json`, so the
grant watcher cannot see them. Config reload must call this.

A revision mismatch fences that session only. Several vats may share one
PluginKey with different effective revisions, and cancelling the key would
kill a sibling whose authority did not change.

### refuse_scopes

```rust
pub fn refuse_scopes(
    grant: PluginGrant,
    requested: &PluginGrant,
    refused: &BTreeSet<Scope>,
) -> Result<PluginGrant>
```

Takes scopes out of an approval of `requested`.

#### Arguments

* `grant` - The approval so far.
* `requested` - The request it answers.
* `refused` - Scopes to refuse. Refusing a scope also refuses the
  `.identity` one that extends it.

#### Errors

Returns an error when the request does not ask for one of them, or the
plugin cannot run without one.

### require_binding

```rust
pub fn require_binding(grant: &PluginGrant, name: &str) -> Result<()>
```

Fail closed when a delivery site needs a binding the covering grant lacks.

#### Errors

Returns an error when the operation fails.

### require_grant

```rust
pub fn require_grant(files_dir: &Path, plugin: &DiscoveredPlugin) -> Result<PluginGrant>
```

Require an operator grant before enable **or** every external spawn.

#### Arguments

* `files_dir` - Bookclerk files directory containing `plugin-grants.json`.
* `manifest` - Plugin manifest whose id must have a stored grant.

#### Returns

Effective [`PluginGrant`](#plugingrant) (operator approval, host-normalized).

#### Errors

Returns [`PluginError`](#pluginerror) when no grant exists for the plugin id, or the
grant leaves out a scope the plugin cannot run without.

### spawn_config_for_grant

```rust
pub fn spawn_config_for_grant(grant: &PluginGrant, config_table: Value) -> Value
```

Spawn `config` payload: non-empty settings only when the grant includes `config`.

### spawn_grant

```rust
pub fn spawn_grant(files_dir: &Path, plugin: &DiscoveredPlugin) -> Result<PluginGrant>
```

Resolve the covering grant for spawn: verified platform auto-grant, else [`require_grant`](#require_grant).

#### Errors

Returns an error when the operation fails.

### validate_approved_grant

```rust
pub fn validate_approved_grant(
    approved: &PluginGrant,
    baseline: &PluginGrant,
) -> Result<PluginGrant>
```

Validates and normalizes an operator-supplied grant against host hard caps.

The manifest `baseline` supplies identity defaults and suggested values.
Operators may **narrow** structural capabilities (entrypoints, scopes,
host bindings, flags) and **widen or narrow** network destinations.
Inventing a structural capability the package did not declare is rejected.
Workerd / disk limits clamp to host maximums.

#### Arguments

* `approved` - Operator-supplied grant draft.
* `baseline` - Consent request generated from the current manifest.

#### Returns

A normalized grant with plugin identity and a fresh `approved_at`.

#### Errors

Returns [`PluginError`](#pluginerror) when identity mismatches, network mode is invalid,
a binding is unknown, or a domain pattern cannot be normalized.

#### Panics

Panics when an internal invariant does not hold.

### validate_described_capabilities

```rust
pub fn validate_described_capabilities(
    manifest: &PluginManifest,
    grant: &PluginGrant,
    described: &PluginCapabilities,
    portal_auth_mode: PortalAuthMode,
) -> Result<()>
```

Reject `describe()` capability claims that exceed the manifest and the
covering grant.

The guest's typed [`PluginCapabilities`](../bookclerk_plugin_abi_wire/generated.md#plugincapabilities) must not widen what
`plugin.toml` declares: no extra entrypoints, event consumers, producers,
job types, database bindings, or named bindings. Every advertised
entrypoint must also be present in the operator grant, and OAuth
storefronts need the `oauth` binding. Events are not checked against the
grant: a guest describes everything it can handle, and the host delivers
and accepts only what the approved scopes let through.

#### Arguments

* `manifest` - Installed manifest for the plugin.
* `grant` - Effective covering grant.
* `described` - Capability block the guest returned from `describe()`.
* `portal_auth_mode` - Storefront connect mode from `describe()`.

#### Errors

Returns an error naming the first widening capability or missing grant.

### validate_described_config_options

```rust
pub fn validate_described_config_options(
    manifest: &PluginManifest,
    described: &[ConfigOption],
) -> Result<()>
```

Validates `describe().configOptions` against the manifest `[[settings]]`.

The manifest is the authority for the settings a plugin takes. An empty
list means the guest defers to the manifest. A non-empty list must name
the same keys with the same enum value ids (labels may differ), so a guest
cannot widen or narrow its own writable keys at runtime.

#### Arguments

* `manifest` - Installed manifest for the plugin.
* `described` - `configOptions` the guest returned from `describe()`.

#### Errors

Returns an error naming the first key or value that differs.

### validate_described_media

```rust
pub fn validate_described_media(
    manifest: &PluginManifest,
    described: &PluginDescribe,
) -> Result<()>
```

Checks the `media` a guest's `describe()` returns against its manifest.

The manifest's `[media]` table is the authority: the host routes work to
sleeping plugins from it without spawning them, so a guest may neither
widen nor narrow it at runtime. The described declaration must name the
same kinds (order and repeats ignored) and pass the same rules the
manifest does.

#### Arguments

* `manifest` - Installed manifest for the plugin.
* `described` - The guest's `describe()` reply.

#### Errors

Returns an error when the declaration differs from `[media]` or breaks a
declaration rule (empty for a storefront or metadata provider, names
`unspecified`, fetches a carrier it does not list).

### validated_bucket_targets

```rust
pub fn validated_bucket_targets(
    targets: &BTreeMap<String, BucketTarget>,
    bindings: &BTreeSet<String>,
) -> Result<BTreeMap<String, BucketTarget>>
```

Checks the operator's bucket targets against the approved bindings.

#### Arguments

* `targets` - Binding name to the operator's destination and prefix, as
  submitted.
* `bindings` - The approved bindings.

#### Returns

The targets with the destination id normalized and the prefix stored
with one trailing `/`.

#### Errors

Returns an error for a target whose binding is not an approved
`bucket:` binding, whose destination is not a plugin instance id, or
whose prefix [`bookclerk_plugin_abi::bucket::BucketPrefix::parse`](../bookclerk_plugin_abi/bucket.md#bucketprefixparse)
refuses (an empty prefix included). Whether the destination is a
storage destination deployed on this node is checked on every call.

### validated_host_file_targets

```rust
pub fn validated_host_file_targets(
    targets: &BTreeMap<String, String>,
    bindings: &BTreeSet<String>,
) -> Result<BTreeMap<String, String>>
```

Checks the operator's host file targets against the approved bindings.

#### Arguments

* `targets` - Manifest path to operator target, as submitted.
* `bindings` - The approved bindings.

#### Returns

The targets, trimmed, with empty ones dropped.

#### Errors

Returns an error for a target whose path is not an approved
`host_file:` binding, one that
[`bookclerk_plugin_manifest::HostPath::parse_target`](../bookclerk_plugin_manifest/host_paths.md#hostpathparse_target) refuses, or one
inside a protected system folder on its face. The resolved path is
checked against every protected folder by the caller, which knows the
host's files directory, and again on every read.

### webhook_grant

```rust
pub fn webhook_grant(name: &str) -> String
```

Grant token for receiving requests to the `[[webhooks]]` row `name`.

### webhook_respond_grant

```rust
pub fn webhook_respond_grant(name: &str) -> String
```

Grant token for answering requests to the `[[webhooks]]` row `name`.

### windows_session_active_processes

```rust
pub fn windows_session_active_processes(extra: u32) -> u32
```

Windows outer session Job active-process cap: baseline 5 plus `extra`.

`extra` is clamped to [`PLUGIN_JAIL_EXTRA_PROCESSES_MAX`](#plugin_jail_extra_processes_max). The sum is
clamped to [`PLUGIN_JAIL_ACTIVE_PROCESSES_MAX`](#plugin_jail_active_processes_max). Inner jail caps are not
inflated by this baseline: the gateway stays at 2 and the guest stays at
1 plus the same extra budget.

### search_crates_io

```rust
pub fn search_crates_io(
    query: Option<&str>,
    per_page: u32,
) -> Result<Vec<PluginCatalogEntry>>
```

Search crates.io for Bookclerk plugins.

Uses keyword [`REGISTRY_KEYWORD`](#registry_keyword) plus optional free text, then keeps hits
whose crate name starts with [`CRATE_NAME_PREFIX`](#crate_name_prefix) and parses cleanly.

#### Errors

Returns an error when the operation fails.

### load_authorized_local_packages

```rust
pub fn load_authorized_local_packages(files_dir: &Path) -> Result<AuthorizedLocalPackages>
```

Loads operator-placed archives under `$FILES_DIR/plugin-packages/<name>/`.

Each directory holds `package.json` (a [`BookclerkPackageManifest`](../bookclerk_plugin_catalog/README.md#bookclerkpackagemanifest))
and `archive.tar.gz`. Artifact URLs must be `file:` paths inside that
directory. The reconciler does not download plugins. A missing directory
is an empty map.

#### Errors

Returns an error when `plugin-packages` itself cannot be read. One bad
package is skipped and does not abort the rest of the directory.

### reconcile_deployment_catalog

```rust
pub async fn reconcile_deployment_catalog(
    store: &LibraryStore,
    config: &Config,
    node_id: &str,
    packages: &AuthorizedLocalPackages,
    runtime: &dyn DeploymentRuntime,
) -> Result<DeploymentCatalogSnapshot>
```

Reconciles deployments and returns the inputs that determine event membership.

#### Errors

Returns the same deployment read errors as [`reconcile_local_deployments`](#reconcile_local_deployments).

### reconcile_local_deployments

```rust
pub async fn reconcile_local_deployments(
    store: &LibraryStore,
    config: &Config,
    node_id: &str,
    packages: &AuthorizedLocalPackages,
    runtime: &dyn DeploymentRuntime,
) -> Result<()>
```

Reconciles every present deployment for `node_id`.

#### Errors

Returns an error when the deployment list cannot be read. A single row's
install, spawn, or observation failure is stored on that row and does not
stop the others.

### build_acquire_destinations

```rust
pub fn build_acquire_destinations(
    config: &Config,
    destinations: &DestinationRegistry,
    filters: &BTreeMap<String, DestinationFilter>,
) -> Result<AcquireDestinations>
```

Build destination backends for acquire from the deployed output plugins.

Every deployed storage plugin instance is a destination, in id order,
and the first destination is the primary.

#### Arguments

* `config` - The host's configuration, for download options.
* `destinations` - The deployed destinations.
* `filters` - Stored destination filters by plugin instance id
  (`bookclerk_control_plane::destination_filters`), or an
  empty map when the caller sets them later; a
  destination without one takes every book.

#### Errors

Returns an error when no destination is deployed on this host.

### build_storage_backend

```rust
pub fn build_storage_backend(
    destinations: &DestinationRegistry,
) -> Result<Box<dyn StorageBackend>>
```

Build listing/storage backends from the deployed output plugins.

#### Errors

Returns an error when no destination is deployed.

### discover_plugins

```rust
pub fn discover_plugins(config: &Config) -> Result<Vec<DiscoveredPlugin>>
```

Discover plugins under the configured search directories.

Accepts either:
- `$dir/plugin.toml` (single plugin at root), or
- `$dir/<name>/plugin.toml` (one plugin per subdirectory).

Duplicate [`PluginKey`](../bookclerk_plugin_catalog/README.md#pluginkey) values are a hard error. Duplicate aliases from
different PluginKeys are also a hard error (invalid installation state). A
`plugin.toml` this host can't read only leaves its own plugin out.

#### Errors

Returns [`PluginError`](#pluginerror) on duplicate keys, duplicate aliases, missing binaries, or I/O failures.

Packages with nothing to run are not among them; see [`discover_themes`](#discover_themes).

### discover_themes

```rust
pub fn discover_themes(config: &Config) -> Vec<DiscoveredTheme>
```

Finds the theme packages under the configured search directories.

A package that can't be read, or whose identity can't be checked, is
logged and left out: a broken theme never stops the host.

#### Arguments

* `config` - Names the plugin folders.

#### Returns

The themes sorted by plugin key, each key once (the first folder wins).

### first_party_database_kind

```rust
pub fn first_party_database_kind(plugin: &DiscoveredPlugin) -> Option<DatabasePluginKind>
```

First-party database adapter kind when provenance + PluginKey match.

`PlatformBundled` (platform sqlite) and `VerifiedStaged` (crates.io /
platform postgres) both qualify. `LocalDevelopment` and `Modified`
never do. Alias text (`id = "sqlite"`) is not consulted.

### identity_matches_occupancy

```rust
pub fn identity_matches_occupancy(plugin_key: &str, alias: &str, spec: &str) -> bool
```

True when `plugin_key` / `alias` is the occupant named by `spec`.

A parseable PluginKey never falls through to an alias comparison, so a
miss cannot inherit another provenance's grant or session. Does not
detect corrupt duplicate aliases — callers that load or privilege-check
must require a unique match ([`resolve_plugin_slot`](#resolve_plugin_slot)).

#### Arguments

* `plugin_key` - Canonical [`PluginKey`](../bookclerk_plugin_catalog/README.md#pluginkey) text.
* `alias` - Manifest display id.
* `spec` - Occupancy selector from [`occupancy_spec`](#occupancy_spec) or a job/CLI id.

### installed_plugin_names

```rust
pub fn installed_plugin_names(config: &Config) -> Result<Vec<PluginNaming>>
```

What the plugins in this host's plugin folders call themselves.

Versions installed into the library are not among them; the library keeps
their manifests.

Reads their manifests and receipts only: unlike [`discover_plugins`](#discover_plugins) it
hashes no package, so a page may ask for names whenever it opens. The keys
are the ones records are stored under, but unverified: they are for naming
a plugin and grant nothing. A package whose receipt cannot be read is
logged and left out.

#### Arguments

* `config` - Names the plugin folders.

#### Errors

Returns [`PluginError`](#pluginerror) on duplicate keys, duplicate aliases, or I/O
failures while reading manifests.

### is_first_party_local_output

```rust
pub fn is_first_party_local_output(plugin: &DiscoveredPlugin) -> bool
```

True when this install is the verified Bookclerk local-filesystem destination.

### is_first_party_local_output_key

```rust
pub fn is_first_party_local_output_key(key: &PluginKey) -> bool
```

True when `key` names the Bookclerk local-filesystem destination.

This is the key half of [`is_first_party_local_output`]: it does not see
an install, so it cannot check provenance. Use it only where matching
more plugins than the verified one is safe, such as routing acquires to
the nodes that hold their output disks, which reads deployed instances'
plugin keys rather than installs.

#### Arguments

* `key` - Durable plugin identity to classify.

#### Returns

`true` for the first-party local destination package on a first-party
provenance scheme.

### occupancy_matches_alias

```rust
pub fn occupancy_matches_alias(spec: &str, alias: &str) -> bool
```

True when occupancy `spec` names the display alias (or kind token) `alias`.

Bare kind tokens (`pg` ↔ `postgres`) match without discovery. A PluginKey
occupant matches only when it is a host-controlled first-party package
whose **package name** maps to that alias — never via a `#fragment`.
Third-party keys need [`occupancy_names_alias`](#occupancy_names_alias) plus discovery.

A bare alias does **not** match a PluginKey string passed as `alias`.

#### Arguments

* `spec` - Occupancy selector from config (`plugin = "…"`).
* `alias` - Display alias or first-party kind token being compared.

### occupancy_names_alias

```rust
pub fn occupancy_names_alias(
    spec: &str,
    alias: &str,
    discovered: &[DiscoveredPlugin],
) -> bool
```

True when occupancy `spec` names `alias` among `discovered` installs.

Uses [`occupancy_matches_alias`](#occupancy_matches_alias) first, then resolves `spec` to exactly one
PluginKey. Corrupt duplicate aliases fail closed (`false`).

### occupancy_spec

```rust
pub fn occupancy_spec<'a>(plugin_field: &'a str, alias: &'a str) -> &'a str
```

Config occupancy selector (`plugin = "…"`), or `alias` when the field is empty.

Occupancy is how host config names the guest that may use a singleton
slot (`[database].plugin`, `[output.s3].plugin`, `[sources.<id>].plugin`).
An empty field still means the display alias, which
[`resolve_plugin_slot`](#resolve_plugin_slot) accepts only when exactly one install uses it.

#### Arguments

* `plugin_field` - Occupancy string from config (`plugin = "…"`).
* `alias` - Display alias used when `plugin_field` is empty.

### plugin_matches_occupancy

```rust
pub fn plugin_matches_occupancy(plugin: &DiscoveredPlugin, spec: &str) -> bool
```

True when `plugin` is the occupant named by `spec` (PluginKey or alias).

Does not detect corrupt duplicate aliases — loaders must call [`resolve_plugin_slot`](#resolve_plugin_slot).

#### Arguments

* `plugin` - Candidate install.
* `spec` - Occupancy selector from [`occupancy_spec`](#occupancy_spec).

### plugin_search_dirs

```rust
pub fn plugin_search_dirs(config: &Config) -> Vec<PathBuf>
```

Resolve search roots: `BOOKCLERK_PLUGIN_DIRS` then `$FILES_DIR/plugins`.

### resolve_plugin_ref

```rust
pub fn resolve_plugin_ref<'a>(
    plugins: &'a [DiscoveredPlugin],
    spec: &str,
) -> Result<&'a DiscoveredPlugin>
```

Resolves `spec` to a discovered plugin.

`spec` may be a canonical [`PluginKey`](../bookclerk_plugin_catalog/README.md#pluginkey) or an alias unique in this host
plugin namespace. In valid installed state an alias maps to exactly one
PluginKey. Duplicate aliases fail closed rather than picking first or last.

#### Errors

Returns an error when `spec` matches nothing, or when corrupt disk state
contains duplicate keys or aliases.

### resolve_plugin_slot

```rust
pub fn resolve_plugin_slot<'a>(
    plugins: &'a [DiscoveredPlugin],
    spec: &str,
) -> Result<Option<&'a DiscoveredPlugin>>
```

Resolves `spec` among `plugins` without treating a vacant slot as an error.

`None` means nothing installed matches. An ambiguous alias is an error
so callers fail closed instead of spawning every twin or last-write-wins.

#### Arguments

* `plugins` - Already-filtered family candidates.
* `spec` - Occupancy selector from [`occupancy_spec`](#occupancy_spec).

#### Errors

Returns [`PluginError`](#pluginerror) when two installs share the alias (or PluginKey).

### settings_table

```rust
pub fn settings_table(config: &Config, plugin: &DiscoveredPlugin) -> Table
```

Bootstrap connection settings for a database adapter from `config.toml`.

Database adapters are the one plugin family whose configuration stays in
the bootstrap file: the process needs it to open the library before the
database-backed control plane exists. Every other family receives its
settings from the plugin instance document.

### settings_table_for

```rust
pub fn settings_table_for(
    config: &Config,
    plugin: &DiscoveredPlugin,
    family: PluginFamily,
) -> Table
```

[`settings_table`](#settings_table) for one explicit handler `family`.

Only [`PluginFamily::Database`](../bookclerk_plugin_manifest/types.md#pluginfamily) has a
`config.toml` table; every other family returns an empty table.

### stamp_occupancy_plugin_key

```rust
pub fn stamp_occupancy_plugin_key(
    config: &mut Config,
    plugin: &DiscoveredPlugin,
) -> Result<()>
```

Records `plugin` as the `[database].plugin` occupant.

Database adapters are the bootstrap exception: they stay selected in
`config.toml` because the connection is needed before the database can be
read. Every other plugin is enabled by a `plugin_deployments` row.

#### Errors

Returns an error when `plugin` is not a database adapter.

### upgrade_unique_alias_occupancy

```rust
pub fn upgrade_unique_alias_occupancy(
    config: &mut Config,
    discovered: &[DiscoveredPlugin],
)
```

Rewrites a unique `[database].plugin` alias to the canonical PluginKey.

An ambiguous alias or vacant slot is left unchanged so loaders still fail
closed. An empty `discovered` slice is a no-op so a settings discovery
timeout cannot wipe occupancy.

### enroll_local_plugins

```rust
pub async fn enroll_local_plugins(
    store: &LibraryStore,
    config: &Config,
    node_id: &str,
) -> Result<Vec<EnrolledPlugin>>
```

Enrolls every discovered plugin on `node_id`.

A plugin that fails to enroll is logged and skipped so one bad install
does not keep the others from starting.

#### Errors

Returns an error when discovery or the grant store cannot be read.

### enroll_one

```rust
pub async fn enroll_one(
    store: &LibraryStore,
    node_id: &str,
    plugin: &DiscoveredPlugin,
    grants: &PluginGrantStore,
) -> Result<EnrolledPlugin>
```

Enrolls one discovered plugin. See the module docs for the steps.

#### Errors

Returns an error when a schema, instance, document, or deployment write fails.

### has_covering_grant

```rust
pub fn has_covering_grant(plugin: &DiscoveredPlugin, grants: &PluginGrantStore) -> bool
```

True when the operator already consented to this plugin, or it is a
verified platform guest that grants itself on first spawn.

### is_bootstrap_only

```rust
pub fn is_bootstrap_only(plugin: &DiscoveredPlugin) -> bool
```

True when the plugin is a database adapter and nothing else: those stay
bootstrap (`[database]` in `config.toml`) in this phase.

### granted_event_subscriptions

```rust
pub fn granted_event_subscriptions(
    manifest: &PluginManifest,
    grant: &PluginGrant,
) -> Vec<EventCatalogSubscription>
```

The catalog rows of a manifest's `[[events.consumers]]` that the approved
scopes let through, each saying whether it may learn who its events are
about.

A row that names its publishers keeps the approved ones, and becomes two
rows when only some of them may name people.

### without_identity

```rust
pub fn without_identity(event: DomainEvent) -> DomainEvent
```

Removes who `event` is about: the payload keys that name someone, the
account, and the correlation and causation ids, which can repeat them.

### backup_adapter_id

```rust
pub fn backup_adapter_id(plugin_id: &str) -> String
```

Adapter id recorded on a backup (diagnostic; restore is capability-driven).

### capture_live_binding_units

```rust
pub async fn capture_live_binding_units(
    ext: &ExternalDatabase,
    library: &DatabaseConnection,
) -> Result<LiveBindingUnits>
```

Reads where each binding lives on `ext`'s adapter, before a library
restore replaces the registry.

A missing registry (uninitialized library) yields no bindings.

#### Errors

Returns when the registry cannot be read.

### database_connect_bindings

```rust
pub fn database_connect_bindings(
    config: &Config,
    plugin: &DiscoveredPlugin,
    session: &PluginSession,
) -> Result<BindingValues>
```

Builds the [`bookclerk_plugin_sdk::BindingValues`](../bookclerk_plugin_abi/README.md#bindingvalues) for the adapter's
`PluginWorker.open` (then `databaseAdapter.openSession`).

Used by the CLI diagnose probe and mirrors [`ExternalDatabase::connect`](#externaldatabaseconnect).

#### Errors

Returns an error when plugin data paths, secrets, or context encoding fail.

### export_registered_plugin_units

```rust
pub async fn export_registered_plugin_units(
    ext: &ExternalDatabase,
    config: &Config,
    library: &DatabaseConnection,
) -> Result<Vec<PreparedPluginUnit>>
```

Exports every registered plugin-owned database binding as SeaORM sessions.

A missing `plugin_databases` table (uninitialized library) is treated as an
empty registry. Fails closed if any registered binding cannot be opened.

#### Errors

Returns when a binding is inaccessible.

### load_external_database

```rust
pub async fn load_external_database(config: &Config) -> Result<DatabaseRegistry>
```

Discover and spawn the external database plugin matching `[database].plugin`.

Platform plugins bundled beside the host executable are installed into the
files directory first ([`crate::install_bundled_platform_plugins`](#install_bundled_platform_plugins)).

Guests are required: when the matching database plugin is missing or fails to
start, [`open_library_store`](#open_library_store) returns an error (no in-process engine).

#### Errors

Returns an error when the operation fails.

### migrate_database_plugin

```rust
pub async fn migrate_database_plugin(
    config: &Config,
    from_plugin: &str,
    to_plugin: &str,
    opts: &BackendMigrateOptions,
) -> Result<BackendMigrateSummary, MigrationPreviewError>
```

Preview the source row counts without initializing a destination.

A write requires a writer fence on both backends that survives through
verification and cutover. No current adapter advertises that guarantee.

#### Errors

[`MigrationPreviewError::RequiresExclusivity`](#migrationpreviewerror) for a copy,
[`MigrationPreviewError::InvalidAdapter`](#migrationpreviewerror) when either selection is not a
distinct installed database adapter, and
[`MigrationPreviewError::SourceMissing`](#migrationpreviewerror) /
[`MigrationPreviewError::SourceUnreadable`](#migrationpreviewerror) when the source cannot be
opened or counted.

### migrate_library_schema

```rust
pub async fn migrate_library_schema(
    config: &Config,
    target: i64,
    opts: SchemaApplyOptions,
) -> Result<SchemaWalk>
```

Opens the active database guest without auto-apply and migrates to `target`.

Uses guest `executeAtomic` batches (the same path as daemon connect).

#### Errors

Returns when the guest cannot start, connect, or apply schema.

### open_library_store

```rust
pub async fn open_library_store(
    config: &Config,
    registry: &DatabaseRegistry,
) -> Result<LibraryStore>
```

Open `bookclerk_library::LibraryStore` via the external database guest (required).

#### Errors

Returns an error when the operation fails.

### open_library_store_for_plugin

```rust
pub async fn open_library_store_for_plugin(
    config: &Config,
    plugin_id: &str,
) -> Result<LibraryStore>
```

Open the library for a specific `[database].plugin` id (ignoring the active config value).

#### Errors

Returns an error when the operation fails.

### restore_plugin_backup_units

```rust
pub async fn restore_plugin_backup_units(
    ext: &ExternalDatabase,
    config: &Config,
    library: &DatabaseConnection,
    repo: &BackupRepository,
    units: &[BackupUnit],
    live: &LiveBindingUnits,
) -> Result<()>
```

Restores plugin binding units onto the **current** adapter.

Each unit is replaced independently. A later failure leaves earlier units
already replaced (no cross-database atomicity). Plugin migrations are not
run; version rows restore as captured data. Registry rows are rebound to
the target adapter's physical placement.

Each binding is replaced in the unit `live` names (captured with
[`capture_live_binding_units`](#capture_live_binding_units) before the library restore), else the one
the restored registry names, else the adapter's default unit.

Each `open_binding_seaorm` session must itself advertise `atomicUnitRestore`.
Restore binds, payload, and request limits come from that session.

#### Errors

Returns when provisioning or canonical restore fails. Partial completion is
reported in the error message.

### storage_role

```rust
pub async fn storage_role(
    store: &LibraryStore,
    plugin_instance_id: &str,
) -> Result<StorageRole>
```

Reads the role of the storage instance `plugin_instance_id`.

#### Errors

Returns an error when the instance's `core.intake` document cannot be
read or is invalid; the guest is then not published, rather than
published as a destination a drop folder's settings may have meant to
keep acquired books out of.

### allow_credential_login

```rust
pub fn allow_credential_login(granted_config: &Value) -> bool
```

`allow_credential_login` from the resolved `CONFIG`; absent means allowed.

### enroll_node

```rust
pub async fn enroll_node(config: &Config, store: &LibraryStore) -> Result<NodeEnrollment>
```

Bootstraps the control plane on an open library and enrolls every local
plugin, without loading any guest.

The daemon's config reload uses this: guests stay with the deployment
reconciler, which picks up the enrolled deployments on its next pass.

#### Errors

Returns an error when the secret root or node identity cannot be
established, or enrollment fails as a whole.

### open_host_control_plane

```rust
pub async fn open_host_control_plane(config: &Config) -> Result<HostControlPlane>
```

Opens the library database and the control plane for `config`.

#### Errors

Returns an error when the database cannot be opened, the secret root or
node identity cannot be established, or enrollment fails as a whole.

### open_host_control_plane_with_store

```rust
pub async fn open_host_control_plane_with_store(
    config: &Config,
    database_registry: DatabaseRegistry,
    store: LibraryStore,
) -> Result<HostControlPlane>
```

[`open_host_control_plane`](#open_host_control_plane) on a library that is already open.

The daemon's config reload uses this so it does not reopen the database.

#### Errors

Returns an error when bootstrap or enrollment fails.

### refresh_present

```rust
pub async fn refresh_present(
    store: &LibraryStore,
    node_id: &str,
    enrolled: &[EnrolledPlugin],
) -> Result<(Vec<PresentDeployment>, HashMap<String, String>)>
```

Loads an already-open host control plane's deployments again, for callers
that changed desired state and want a fresh view without re-enrolling.

#### Errors

Returns an error when the deployment table cannot be read.

### resolve_host_path

```rust
pub fn resolve_host_path(path: &HostPath, home: Option<&Path>) -> Option<PathBuf>
```

The folder a [`HostPath`](../bookclerk_plugin_manifest/host_paths.md#hostpath) names on this host, or `None` when it names a
folder this operating system does not have (a Windows drive on Linux,
`/` on Windows, a user folder that is not set up).

#### Arguments

* `path` - The parsed manifest path.
* `home` - The host user's home folder, if known.

#### Returns

The absolute path, not yet checked against [`ProtectedPaths`](#protectedpaths).

### scratch_folders

```rust
pub fn scratch_folders(config: &Config) -> Vec<PathBuf>
```

Bookclerk's scratch folders: the default cache and wherever downloads are
unpacked. No host file is read from them; unlike the state files, they
may sit under a folder a plugin is handed, such as an output root that
holds the download folder.

#### Arguments

* `config` - The loaded configuration.

### state_files

```rust
pub fn state_files(paths: &Paths) -> Vec<PathBuf>
```

Bookclerk's state where the configuration actually keeps it: the
configuration file, the database with its SQLite sidecars, the search
index and the log folder, which `PROTECTED_FILES_DIR_ENTRIES` covers
only under their default names.

#### Arguments

* `paths` - The configuration's resolved paths.

### add_package_version

```rust
pub async fn add_package_version(
    store: &LibraryStore,
    actor: &ConfigActor,
    files_dir: &Path,
    node_id: &str,
    request: VersionRequest,
) -> Result<AddedVersion>
```

Verifies `package`, records a [`PluginVersion`](../bookclerk_control_plane/README.md#pluginversion), and moves the active
pointer per [`VersionRequest::activate`](#versionrequest).

A local archive's digest is computed here (it is the operator's own
file); a remote artifact must match the digest its package manifest
declares. Archives up to the library blob cap are stored in the
database when no shared URL exists, so every host can materialize them.

#### Errors

Returns an error for a platform key (platform guests ship with the
host), a malformed or yanked package, a digest mismatch, a tree that
disagrees with the package, or a library write failure.

### approve_version_request

```rust
pub fn approve_version_request(
    version: &PluginVersion,
    earlier: Option<&PluginGrant>,
    refused: &BTreeSet<Scope>,
) -> Result<PluginGrant>
```

The grant a new approval records on `version`: what its manifest requests,
with the operator's earlier answers kept
([`reapprove_grant`](#reapprove_grant)) and without the scopes they
refuse now.

#### Arguments

* `version` - The installed version.
* `earlier` - The approval this one follows ([`earlier_version_grant`](#earlier_version_grant)).
  Destinations it denied, a network it turned off and optional scopes it
  refused stay that way, and destinations it added stay. `None` takes the
  request as is.
* `refused` - Scopes to refuse now.

#### Errors

Returns an error when the recorded manifest or key does not parse, a kept
addition is no longer valid, or a scope to refuse is one the plugin does
not ask for or cannot run without.

### earlier_version_grant

```rust
pub async fn earlier_version_grant(
    store: &LibraryStore,
    version: &PluginVersion,
) -> Result<Option<PluginGrant>>
```

The approval a new one of `version` follows: the version's own, or for a
version nobody approved yet the newest among the plugin's other versions.

#### Errors

Returns an error when the version rows cannot be read.

### enroll_version

```rust
pub async fn enroll_version(
    store: &LibraryStore,
    actor: &ConfigActor,
    version: &PluginVersion,
) -> Result<PluginInstance>
```

Creates the default instance of a installed plugin with its schema
defaults, as enrollment does for a host-local plugin. Idempotent.

#### Errors

Returns an error when an instance or document write fails.

### grant_covers_version

```rust
pub fn grant_covers_version(grant: &PluginGrant, version: &PluginVersion) -> bool
```

True when `grant` still covers everything `version` requests, so an
update may carry an earlier approval forward. A widened request, or a new
scope the version cannot run without, needs a fresh `plugins approve`.

### host_artifact

```rust
pub fn host_artifact(version: &PluginVersion) -> Result<&PluginArtifact>
```

The version artifact this node runs.

#### Errors

Returns an error naming the host target when the version has none for
it, so placement can exclude this host.

### install_plugin_key

```rust
pub async fn install_plugin_key(
    store: &LibraryStore,
    files_dir: &Path,
    coordinate: &PackageCoordinate,
    package: &BookclerkPackageManifest,
) -> Result<String>
```

The plugin key an install installs under.

A registry coordinate names a stable key. A local archive's path does
not: a new version of an already installed plugin arrives as another
file, so its key is the key its alias is already installed under, and
only a first install takes the path-derived key.

#### Errors

Returns an error when the coordinate yields no key or the alias is
installed under several keys.

### install_version

```rust
pub async fn install_version(
    store: &LibraryStore,
    actor: &ConfigActor,
    files_dir: &Path,
    node_id: &str,
    request: InstallRequest,
) -> Result<InstalledVersion>
```

Installs an operator's package as a version, carries an earlier
approval forward when it still covers the new version (or approves when
asked), and enrolls the plugin's default instance.

One alias names one plugin: a version may not take an alias another
plugin's active version already answers to.

#### Errors

Returns an error when the key cannot be derived, the alias belongs to
another plugin, or installing, approval, or enrollment fails.

### is_sha256_hex

```rust
pub fn is_sha256_hex(raw: &str) -> bool
```

True for a canonical SHA-256 digest: exactly 64 lowercase hex digits.

Every digest that names a path (the version cache) or is compared
against a computed digest is held to this form, so an owner- or
registry-supplied value such as `..`, an absolute path, or one with a
separator can never select a directory outside the cache.

### materialize_owner_version

```rust
pub async fn materialize_owner_version(
    store: &LibraryStore,
    files_dir: &Path,
    version: &PluginVersion,
) -> Result<PathBuf>
```

[`materialize_version`](#materialize_version) for a version a library deploys to this
host: a `blob:` archive is read from the library as usual (the caller
fetched it over the owner link and checked its digest), and any other
URL is fetched only as an owner `https:` URL
([`bookclerk_plugin_catalog::fetch_owner_artifact`]: no `file:`, no
local or private hosts, every redirect hop checked the same way).

A tree already cached under the artifact's payload digest is reused
without a fetch or an archive check, so the caller must have checked
the whole artifact (URL, archive digest and payload digest) against the
host operator's approval first
(`RemotePluginConsent::approved_artifact_matches`).

#### Arguments

* `store` - This host's library.
* `files_dir` - This host's files dir.
* `version` - The owner's version, with the grant this host runs it with.

#### Errors

As [`materialize_version`](#materialize_version), and when the owner's URL is refused.

### materialize_version

```rust
pub async fn materialize_version(
    store: &LibraryStore,
    files_dir: &Path,
    version: &PluginVersion,
) -> Result<PathBuf>
```

Makes the active version's tree available under
`plugins/.versions/<payload digest>` and returns that path.

A cached tree is hashed again and reused when it still has the version's
digest; one that was changed on disk is replaced. Otherwise the archive is fetched (from
the library blob store, HTTPS, or a `file:` path the operator's own
archive or index named, never a registry's), its digest checked,
extracted under `.staging`, the payload-root digest checked against the
version, and renamed into place under the plugin mutation lock.

#### Errors

Returns an error when the version has no artifact for this host, a
digest is not 64 lowercase hex digits ([`is_sha256_hex`](#is_sha256_hex); checked before
any path is formed or a cached tree reused), the artifact cannot be
fetched, or a digest does not match.

### open_installed_plugin

```rust
pub fn open_installed_plugin(
    root: &Path,
    version: &PluginVersion,
) -> Result<DiscoveredPlugin>
```

Opens a materialized version tree as a spawnable plugin carrying the
version's identity and consent grant.

#### Errors

Returns an error when the tree's manifest is unreadable or names another
plugin, or the version has no approved grant yet.

### packaged_theme

```rust
pub fn packaged_theme(root: &Path, manifest: &PluginManifest) -> Result<Theme>
```

Reads and checks the theme of an unpacked theme package.

#### Arguments

* `root` - The package's folder.
* `manifest` - Its parsed `plugin.toml`.

#### Errors

Returns an error when the package is not a theme, or its theme breaks a
rule of the format.

### sweep_version_cache

```rust
pub fn sweep_version_cache(
    files_dir: &Path,
    keep: &BTreeSet<String>,
    grace: Duration,
) -> Result<usize>
```

Removes cached digests not in `keep` and older than `grace`, plus stale
version staging directories. Returns how many entries were removed.

#### Errors

Returns an error when the mutation lock cannot be taken.

### version_cache_path

```rust
pub fn version_cache_path(files_dir: &Path, payload_root_sha256: &str) -> Result<PathBuf>
```

Cached tree of one payload-root digest.

#### Errors

Returns an error when `payload_root_sha256` is not a canonical SHA-256
([`is_sha256_hex`](#is_sha256_hex)): it is joined onto the cache root, so anything else
could name a directory outside it.

### version_cache_root

```rust
pub fn version_cache_root(files_dir: &Path) -> PathBuf
```

Cache root: `<files_dir>/plugins/.versions`.

### version_consent_request

```rust
pub fn version_consent_request(version: &PluginVersion) -> Result<PluginGrant>
```

Consent the version's manifest requests (what `plugins approve` shows).

#### Errors

Returns an error when the recorded `plugin.toml` or plugin key no longer
parses.

### version_grant

```rust
pub fn version_grant(version: &PluginVersion) -> Result<PluginGrant>
```

The consent grant recorded on `version`.

#### Errors

Returns an error when no operator has approved the version yet or the
recorded grant is malformed.

### version_is_approved

```rust
pub fn version_is_approved(version: &PluginVersion) -> bool
```

Whether an operator has nothing left to approve on `version`: its consent
is recorded, or it is a theme and asks for none.

A manifest that does not parse counts as not approved.

### version_runs_guest

```rust
pub fn version_runs_guest(version: &PluginVersion) -> Result<bool>
```

Whether `version` has a guest to run, and so capabilities to approve and
an instance to configure. A theme has none.

#### Errors

Returns an error when the recorded manifest does not parse.

### configured_alias_occupants

```rust
pub fn configured_alias_occupants(
    config: &Config,
) -> Result<Vec<(PluginKey, String, PathBuf)>>
```

Occupancy (PluginKey, alias, path) under every configured discovery root.

Walks [`plugin_search_dirs`](#plugin_search_dirs) without hashing payloads. A receipt PluginKey
is preferred; otherwise `PluginKey::from_install_path`.

#### Errors

Returns when a `plugin.toml` cannot be read or parsed, or a PluginKey
cannot be formed for an occupant.

### install_from_manifest_with_configured_aliases

```rust
pub fn install_from_manifest_with_configured_aliases(
    config: &Config,
    lock: &PluginMutationLock,
    manifest: &BookclerkPackageManifest,
    coordinate: &PackageCoordinate,
    opts: &InstallOptions,
) -> Result<InstallOutcome>
```

Catalog install after [`reject_configured_alias_collision`](#reject_configured_alias_collision).

`lock` must already cover `opts.plugins_root` so alias preflight and the
catalog transaction share one host-local mutation lock.

#### Errors

Returns a catalog error when the lock does not cover this plugins root,
preflight rejects the alias, or install fails.

### install_local_archive_with_configured_aliases

```rust
pub fn install_local_archive_with_configured_aliases(
    config: &Config,
    lock: &PluginMutationLock,
    archive: &Path,
    manifest: &BookclerkPackageManifest,
    opts: &InstallOptions,
) -> Result<InstallOutcome>
```

Local-archive install after [`reject_configured_alias_collision`](#reject_configured_alias_collision).

`lock` must already cover `opts.plugins_root`.

#### Errors

Returns a catalog error when the lock does not cover this plugins root,
preflight rejects the alias, or install fails.

### reject_configured_alias_collision

```rust
pub fn reject_configured_alias_collision(
    config: &Config,
    incoming_key: &PluginKey,
    incoming_alias: &str,
) -> Result<()>
```

Rejects installing `incoming_alias` when a different PluginKey already owns
it anywhere in the configured discovery universe.

Same PluginKey remains eligible for update/replace at the **same** alias.
`--replace` cannot seize a foreign alias or rename an installed alias.

#### Errors

Returns [`PluginError`](#pluginerror) when the alias is occupied by another PluginKey or
occupancy cannot be read.

### binding_grant_flags

```rust
pub fn binding_grant_flags(grant: &PluginGrant) -> InstanceBindingGrant
```

`config` / `secrets` flags of the plugin's covering grant.

### prepare_open_for_instance

```rust
pub async fn prepare_open_for_instance(
    store: &LibraryStore,
    files_dir: &Path,
    plugin: &DiscoveredPlugin,
    instance_id: &PluginInstanceId,
) -> Result<PreparedOpen>
```

Resolves open bindings for `instance_id` of `plugin`.

The covering grant comes from `plugin-grants.json`; the settings schema
from the installed manifest. A missing document, a dangling secret ref, or
a missing required setting is an error. Document keys the installed
manifest no longer declares are dropped and logged.

#### Errors

Returns an error when the grant cannot be loaded, the instance is not this
plugin's, or its document cannot be resolved.

### prepared_open_from_resolved

```rust
pub fn prepared_open_from_resolved(
    config: ExtensibleConfig,
    secrets: ExtensibleConfig,
    config_revision: i64,
) -> PreparedOpen
```

Builds open bindings from a deployment's already resolved payloads.

Does not look up an instance by plugin key.

### guest_reservation

```rust
pub fn guest_reservation(
    manifest: &PluginManifest,
    grant: Option<&PluginGrant>,
    jail: &PluginsJailConfig,
) -> GuestReservation
```

CPU and memory one guest may use at most on this host: its grant's
ceilings after `[plugins.jail]`, the numbers its jail enforces. The
library scheduler accounts host budgets against these.

### host_confinement

```rust
pub fn host_confinement() -> String
```

Describes the confinement this machine offers plugins, for diagnostics.

#### Returns

The backend and, in parentheses, what it does and does not cover here.

### plugin_data_dir

```rust
pub fn plugin_data_dir(config: &Config, plugin: &DiscoveredPlugin) -> Result<PathBuf>
```

The private directory a plugin keeps state in.

State is keyed by [`bookclerk_plugin_catalog::PluginKey`](../bookclerk_plugin_catalog/README.md#pluginkey) (`plugin-state/<fs_id>/data`), not the
display alias. Invalid keys cannot be constructed.

#### Errors

Returns an error when the operation fails.

### set_library_services

```rust
pub fn set_library_services(services: Arc<dyn LibraryServices>)
```

Installs what the running host does for the `LIBRARY` and `DISCOVER`
bindings. Until then the calls that need it answer `unavailable`.

#### Arguments

* `services` - The host's services. They replace the ones before.

### activates_on_demand

```rust
pub fn activates_on_demand(manifest: &PluginManifest) -> bool
```

True when a deployment of `manifest` may sleep while idle and start on
the next call.

The plugin must belong only to the integration family. A Python guest
sleeps too: it starts from its stored start-up snapshot in about a
second. Every integration entrypoint works through a wake: a
`remoteLibrary` guest keeps what must outlive a sleep in its plugin
database, and its new-user poll is scheduled by the host; a sign-in
(`oidc`) call starts the guest the way a lookup does. A `cli`
entrypoint is fine: the CLI starts its own session for each command.

#### Arguments

* `manifest` - the installed manifest the deployment spawns.

### storefront_activates_on_demand

```rust
pub fn storefront_activates_on_demand(manifest: &PluginManifest) -> bool
```

True when a storefront deployment of `manifest` may sleep while idle.

The plugin must belong only to the source family. Python storefronts
sleep too, since they start from a stored snapshot.

#### Arguments

* `manifest` - the installed manifest the deployment spawns.

### storage_activates_on_demand

```rust
pub fn storage_activates_on_demand(manifest: &PluginManifest) -> bool
```

True when a storage deployment of `manifest` may sleep while idle.

The plugin must belong only to the storage family. The deployment also
requires a host-side backend (the first-party `s3` or `local` package);
other storage guests stay running.

#### Arguments

* `manifest` - the installed manifest the deployment spawns.

### deprovision_instance

```rust
pub async fn deprovision_instance(
    store: &LibraryStore,
    config: &Config,
    plugin: &DiscoveredPlugin,
    instance_id: &PluginInstanceId,
    token: Option<&ProvisionToken>,
) -> Result<(), ProvisionRunError>
```

Asks `plugin` to remove what its guided setup created for
`instance_id`.

#### Arguments

* `store` - The library, for the instance's stored settings and secrets.
* `config` - Host configuration, for the spawn.
* `plugin` - The installed plugin the instance belongs to.
* `instance_id` - The instance being torn down.
* `token` - A fresh token from the operator, or `None` for the plugin to
  use its stored secrets.

#### Errors

Returns [`ProvisionRunError::NotOffered`](#provisionrunerror) unless the manifest sets
`[provisioning] deprovision = true`, and the other variants as
[`provision_instance`](#provision_instance) does.

### provision_instance

```rust
pub async fn provision_instance(
    store: &LibraryStore,
    config: &Config,
    plugin: &DiscoveredPlugin,
    instance_id: &PluginInstanceId,
    token: &ProvisionToken,
    inputs: &BTreeMap<String, Value>,
) -> Result<CheckedProvision, ProvisionRunError>
```

Runs `plugin`'s guided setup for `instance_id` with `token`.

#### Arguments

* `store` - The library, for the instance's stored settings and secrets.
* `config` - Host configuration, for the spawn.
* `plugin` - The installed plugin the instance belongs to.
* `instance_id` - The instance being set up.
* `token` - The operator's pasted token.
* `inputs` - The operator's choices, keyed by `[provisioning] inputs`.

#### Returns

The settings to store, credentials to seal and summary lines, checked
against `[provisioning] outputs`. The caller still checks each value
against the pinned settings schema before writing.

#### Errors

Returns a [`ProvisionRunError`](#provisionrunerror) for each way the run can fail.

### family_keyword

```rust
pub fn family_keyword(family: PluginFamily) -> &'static str
```

Family-specific crates.io keyword (`bookclerk-source`, …).

### host_target_triple

```rust
pub fn host_target_triple() -> &'static str
```

Host target triple used when selecting release assets.

### validate_plugin_id

```rust
pub fn validate_plugin_id(id: &str) -> Result<()>
```

Validate plugin id segment used in crate names and `plugin.toml`.

Delegates to [`bookclerk_plugin_manifest::validate_plugin_id`](../bookclerk_plugin_manifest/id.md#validate_plugin_id) (strict
`[a-z0-9_]{2,32}` grammar; unique across kinds in one host plugin namespace).

#### Errors

Returns an error when the operation fails.

### approve_remote_request

```rust
pub async fn approve_remote_request(
    store: &LibraryStore,
    library_id: &str,
    plugin_key: &str,
    reviewed_digest: &str,
    narrowing: &RemoteNarrowing,
    approver: RemoteApprover<'_>,
) -> Result<RemotePluginConsent, RemoteApprovalError>
```

Approves the request recorded from `library_id` for `plugin_key`,
exactly as it was reviewed: `reviewed_digest` must be the recorded
request's digest
(`bookclerk_control_plane::RemotePluginConsent::request_digest`,
shown with the request), and the consent is that request minus
`narrowing` ([`remote_consent`](#remote_consent)). The write is a compare-and-swap on the
recorded request, so a request that changed after it was read is
refused rather than approved unseen.

#### Arguments

* `store` - This host's library.
* `library_id` - Library id.
* `plugin_key` - Canonical plugin key.
* `reviewed_digest` - Digest of the request as the approver reviewed it.
* `narrowing` - What the approver takes out of the request.
* `approver` - Who approves (an automatic approval never overrides an
  operator's revoke).

#### Errors

Returns [`RemoteApprovalError::NotRequested`](#remoteapprovalerror) when nothing is recorded,
[`RemoteApprovalError::Conflict`](#remoteapprovalerror) when the recorded request is not the
reviewed one (its digest differs) or the store refuses the write (a
request that changed in between, or an automatic approval of a revoked
one), [`RemoteApprovalError::Invalid`](#remoteapprovalerror) when it does not parse or the
narrowing names something it does not ask for, and
[`RemoteApprovalError::Store`](#remoteapprovalerror) when a read or write fails.

### narrow_remote_grant

```rust
pub fn narrow_remote_grant(requested: &PluginGrant, consent: &PluginGrant) -> PluginGrant
```

The grant a guest runs with: `requested ∩ consent`.

Every structural set and network destination is intersected; network
is outbound only when both are; undeclared redirects only when both
allow; budgets take the smaller. Destinations the request asks for but
the result lacks are recorded as operator denials, so the spawn path's
manifest re-evaluation ([`crate::effective_grant`](#effective_grant)) keeps them out.

### remembered_scope_denials

```rust
pub fn remembered_scope_denials(row: &RemotePluginConsent) -> BTreeSet<Scope>
```

The scopes `row`'s request asks for that this host turned down in its
last approval of the plugin, for a caller that approves again without
asking about each scope. One the plugin now needs is not among them, so
its approval is asked for anew.

### remote_consent

```rust
pub fn remote_consent(
    requested: &PluginGrant,
    narrowing: &RemoteNarrowing,
) -> Result<PluginGrant>
```

The consent an operator gives to `requested` with `narrowing` applied.

#### Errors

Returns an error when the narrowing names a domain, binding or own-agent
host the request does not ask for (it would deny nothing, and a typo must not
read as a narrowing that did not happen).

### remote_consent_state

```rust
pub fn remote_consent_state(
    plugin_key: &str,
    requested_json: &str,
    reviewed_json: Option<&str>,
    consent_json: Option<&str>,
) -> RemoteConsentState
```

Evaluates a stored consent row's grants: the current request
(`requested_json`), the request as reviewed and the consent (both
`None` while unapproved).

### remote_consent_view

```rust
pub fn remote_consent_view(row: &RemotePluginConsent) -> Value
```

The one JSON view of a consent row, shared by the operator API and the
CLI so both answer the same fields: the request (version, grant, the
archive this host would fetch, and its `request_digest`), the approval
(`approved_version`, `grant`, `approved_at`, `approved_by`), `revoked_at`,
`updated_at`, the `state` ([`remote_row_consent_state`](#remote_row_consent_state)), and `pending`,
what the request asks for beyond the approval ([`remote_row_changes`](#remote_row_changes)).
A stored grant that does not parse shows as `null`.

### remote_platform_auto_approval

```rust
pub fn remote_platform_auto_approval(
    requested: &PluginGrant,
    owner_payload_root_sha256: &str,
    local: Option<&LocalPlatformInstall>,
) -> bool
```

True when a platform plugin's request may be approved without asking:
the key is a Bookclerk platform key, this host's own install of that key
(`local`, from this host's provenance check) is platform-bundled with
the same payload digest as the owner's artifact, the request stays
inside the platform envelope ([`crate::consent::is_platform_envelope`](#is_platform_envelope)),
and it asks for no larger budget (memory, disk, CPU, processes, workerd
CPU time and subrequests) than this host gives its own install. A
request with a larger budget waits for this host's operator.

### remote_request_changes

```rust
pub fn remote_request_changes(
    reviewed: &PluginGrant,
    requested: &PluginGrant,
) -> Vec<String>
```

Operator-facing lines naming what `requested` asks for beyond `reviewed`.

The same lines (and header) the local consent flow prints for a widened
plugin ([`crate::PendingStructural::summary_lines`](#pendingstructuralsummary_lines)), plus network turned
on and larger budgets, which only an owner request can change. Network
destinations are compared exactly as [`remote_request_within`](#remote_request_within) compares
them (whole TCP grants, exact patterns and ranges), so the lines are
empty exactly when that holds.

#### Arguments

* `reviewed` - The owner's request as this host's operator approved it.
* `requested` - The owner's current request.

#### Returns

A header line then one indented line per kind of widening, or nothing.

### remote_request_within

```rust
pub fn remote_request_within(reviewed: &PluginGrant, requested: &PluginGrant) -> bool
```

True when `requested` asks for nothing outside `reviewed`: the same
plugin, every capability set a subset, network no wider (outbound only
if reviewed outbound), undeclared redirects only if reviewed, and no
larger budget.

### remote_row_changes

```rust
pub fn remote_row_changes(row: &RemotePluginConsent) -> Vec<String>
```

[`remote_request_changes`](#remote_request_changes) for a stored consent row: what the owner's
current request asks for beyond the request the operator approved.

Empty when nothing was approved yet (the whole request is new), when
the request stays within the approval and runs with what it left, or when either grant does not
parse (the row's state already says `invalid_grant`).

### remote_row_consent_state

```rust
pub fn remote_row_consent_state(row: &RemotePluginConsent) -> RemoteConsentState
```

Evaluates a stored consent row: [`remote_consent_state`](#remote_consent_state) over its
grants, except that an approval of another archive (the owner changed
the artifact URL or digest since the operator approved) needs approval
again, whatever the grant.

#### Arguments

* `row` - The consent row as stored.

### plugin_instance_key

```rust
pub fn plugin_instance_key(plugin_id: &str, account_id: &str) -> String
```

Isolation key: different accounts never share a plugin isolate.

### apply_setting_destinations

```rust
pub fn apply_setting_destinations(
    grant: &mut PluginGrant,
    manifest: &PluginManifest,
    settings: &Value,
) -> Vec<SettingGrantStatus>
```

Adds every approved destination the instance's settings name to `grant`.

A fetch destination adds its `host:port`, a TCP destination its host and
port, and a name or local-network address its local binding, all to
[`PluginGrant::setting_network`](#plugingrant). A
destination is added only when the current value derives exactly what
the operator approved for that setting. Nothing is added unless the grant
is outbound.

#### Arguments

* `grant` - The covering grant for this spawn (mutated in place).
* `manifest` - The plugin being spawned.
* `settings` - The instance's effective settings (the spawn `CONFIG`).

#### Returns

The status of each network setting, for the plugin's feedback.

### approve_setting_destinations

```rust
pub fn approve_setting_destinations(
    existing: &BTreeMap<String, BTreeSet<SettingDestination>>,
    manifest: &PluginManifest,
    in_use: &BTreeMap<String, BTreeSet<SettingDestination>>,
    approve: &BTreeMap<String, BTreeSet<SettingDestination>>,
) -> BTreeMap<String, BTreeSet<SettingDestination>>
```

The approved setting destinations after the operator answers the form.

For each network setting the result holds what is approved and still in
use (`in_use` lists the destinations the instances' current values
derive), plus each destination the operator approved now that is in use.
Anything else is withdrawn: a value that changed no longer keeps its old
destination, and a destination nobody named cannot be approved.

#### Arguments

* `existing` - The stored grant's approvals.
* `manifest` - The plugin; only its network settings are kept.
* `in_use` - Per setting key, the destinations the instances name now.
* `approve` - Per setting key, the destinations the operator approved now.

#### Returns

The new [`PluginGrant::setting_destinations`](#plugingrant).

### destinations_in_use

```rust
pub fn destinations_in_use(rows: &[InstanceSettingStatuses]) -> SettingDestinationMap
```

The destinations `rows` name, per setting key, for
[`approve_setting_destinations`](#approve_setting_destinations)'s `in_use`.

### library_setting_statuses

```rust
pub async fn library_setting_statuses(
    library: &LibraryStore,
    manifest: &PluginManifest,
    plugin_key: &str,
    grant: Option<&PluginGrant>,
) -> Result<Vec<InstanceSettingStatuses>>
```

Judges the network settings of every instance of a plugin in the library.

Each instance's configuration document is read and its defaults applied
as at spawn; an instance without a document runs on its defaults, and a
plugin with no instance yet is judged on its defaults alone. Nothing is
read when the plugin declares no network setting.

#### Arguments

* `library` - The library holding the instances.
* `manifest` - The plugin; its schema supplies the defaults.
* `plugin_key` - The plugin's canonical key, which its instances carry.
* `grant` - The stored grant, which decides approved against pending.

#### Returns

One entry per instance, oldest first.

#### Errors

Returns an error when the instances or a document cannot be read.

### network_grant_binding

```rust
pub fn network_grant_binding(
    grant: &PluginGrant,
    statuses: &[SettingGrantStatus],
) -> NetworkGrant
```

The `NETWORK` binding a guest receives at `open`: the grant in effect
(after [`apply_setting_destinations`](#apply_setting_destinations) filled its setting overlay) and
each network setting's destination and state.

#### Arguments

* `grant` - The effective spawn grant.
* `statuses` - What [`apply_setting_destinations`](#apply_setting_destinations) returned for it.

#### Returns

The grant as the ABI carries it, within the schema's list bound.

### network_settings

```rust
pub fn network_settings(manifest: &PluginManifest) -> impl Iterator<Item = &SettingSpec>
```

The settings of `manifest` that declare `network`, in declaration order.

### setting_grant_statuses

```rust
pub fn setting_grant_statuses(
    manifest: &PluginManifest,
    settings: &Value,
    grant: Option<&PluginGrant>,
) -> Vec<SettingGrantStatus>
```

Derives the destination each network setting names in `settings`.

#### Arguments

* `manifest` - The plugin whose `[[settings]]` declare the networks.
* `settings` - One instance's effective settings (defaults applied), as
  the JSON object the guest's `CONFIG` carries.
* `grant` - The stored grant, which decides approved against pending.

#### Returns

One status per network setting, in declaration order.

### note_spawn_stage

```rust
pub fn note_spawn_stage(message: &str)
```

Record one secret-free startup line.

The line is a `bookclerk::spawn` tracing event and a byte-capped ring
entry. Raw stderr is written only when [`spawn_diag_stderr_enabled`](../bookclerk_sandbox/README.md#spawn_diag_stderr_enabled) is
set (`BOOKCLERK_SPAWN_DIAG=1|true|stderr`). Session challenges are stripped.
Plugin stderr is not stored here; the per-session tail is separate.

### purge_link_plugin_state

```rust
pub fn purge_link_plugin_state(
    files_dir: &Path,
    link: &LinkStateDir,
) -> Result<(), String>
```

Deletes the plugin state this install kept for a library it no longer
belongs to: `plugin-state/<link dir>/`, every plugin's `data`, `tmp`
and session directories in it.

Each plugin's state root goes through [`revoke_plugin_state_before_purge`](#revoke_plugin_state_before_purge)
first, so a Windows package-SID grant still journalled there is revoked
(or the purge refused) rather than left behind. Rejected journals are not
discarded. A missing subtree is not an error.

Call it only once no guest of that library is running.

#### Arguments

* `files_dir` - This install's files directory.
* `link` - The joined library's state directory leaf.

#### Errors

Returns a message naming every plugin whose journal refused the purge,
or saying the
subtree could not be deleted; whatever was not deleted stays in place,
and a later call retries it.

### recent_spawn_diagnostics

```rust
pub fn recent_spawn_diagnostics() -> String
```

Bounded startup log for the current process.

A deadline handler prints this before exiting. The snapshot is a second
capped copy of the ring, not a join of unbounded strings.

### retry_abandoned_acl_journals

```rust
pub fn retry_abandoned_acl_journals(files_dir: &Path)
```

Retry abandoned journals for every plugin under `files_dir/plugin-state`.

Host startup calls this so a crash does not wait for the next spawn of the
same plugin. A live session's owner lock is left alone.

### revoke_plugin_state_before_purge

```rust
pub fn revoke_plugin_state_before_purge(
    state_root: &Path,
    discard_rejected: bool,
) -> Result<(), String>
```

Revoke this plugin's journal before `--purge-state` deletes the directory.

`discard_rejected` deletes `session-*.json.rejected` with plugin state.
A readable journal that is still present is never discarded that way.

#### Errors

Returns an error when a journal file is still present, when a live session
holds one, or when a rejected record remains and `discard_rejected` is
false. Purge then leaves plugin-state in place.

### available_themes

```rust
pub async fn available_themes(
    store: &LibraryStore,
    config: &Config,
) -> Result<Vec<AvailableTheme>>
```

Lists the themes the library can choose from, by name.

A package both installed and in a plugin folder is listed once, as
installed.

#### Arguments

* `store` - The library database.
* `config` - Names the plugin folders and the files folder installed
  packages are unpacked under.

#### Errors

Returns an error when the installed plugins can't be read. A single
package that can't is listed with its reason.

### use_theme

```rust
pub async fn use_theme(
    store: &LibraryStore,
    actor: &ConfigActor,
    theme: &AvailableTheme,
) -> Result<bool>
```

Makes a listed theme the library's look.

#### Arguments

* `store` - The library database.
* `actor` - Who is choosing.
* `theme` - An entry of [`available_themes`](#available_themes).

#### Returns

Whether the look changed.

#### Errors

Returns an error when the package can't be used, the actor may not
choose, or the choice can't be written.

### stop_all_vats

```rust
pub async fn stop_all_vats(grace: Duration) -> usize
```

Stops every running plugin vat and waits for their teardown, plugins
first and database adapters last.

Call it once on the way out of a host process, after the work that uses
plugins has stopped. Each vat asks its guest processes to stop, waits
briefly for them, then kills what is left, so a database guest can
checkpoint and no `bookclerk-workerd` front outlives the host.

#### Arguments

* `grace` - Longest the whole stop may take. The database wave keeps
  10 seconds of it (at most half, at least a third), and the
  plugin wave gets the rest. Vats still running then are left to process
  exit.

#### Returns

How many vats were still running when `grace` ran out (`0` when every vat
finished its teardown).

### set_webhook_public_origin

```rust
pub fn set_webhook_public_origin(origin: Option<&str>)
```

Sets the origin webhook URLs are built on.

The daemon calls this once it knows its public origin and that webhooks
are on (`plugins.webhooks = "auto"`), and with `None` to stop handing URLs
out. A trailing `/` is dropped.

### webhook_public_origin

```rust
pub fn webhook_public_origin() -> Option<String>
```

The origin webhook URLs are built on, when one is set.

## Type aliases

### SessionShutdown

```rust
pub type SessionShutdown = Arc<dyn Fn() + Send + Sync>;
```

Shutdown hook invoked the moment a live session is fenced.

### ErrorDetails

```rust
pub type ErrorDetails = Map<String, Value>;
```

A guest error's structured detail object (`PluginError.details`).

### Result

```rust
pub type Result<T> = Result<T, PluginError>;
```

Result alias for [`PluginError`](#pluginerror).

### HandedPermissions

```rust
pub type HandedPermissions = BTreeMap<String, Vec<AccountPermission>>;
```

What the owner of each handed account allows, by account id.

### GuestDatabaseFactory

```rust
pub type GuestDatabaseFactory = Arc<dyn Fn(Arc<AtomicBool>, u64) -> Arc<dyn GuestDatabase> + Send + Sync>;
```

Send-safe constructor for a per-binding [`bookclerk_plugin_sdk::GuestDatabase`](../bookclerk_plugin_abi/README.md#guestdatabase).

`GuestDatabase` trait objects are `?Send`, so named plugin database
bindings cross into the vat task as factories and are constructed on the
vat thread just before each `PluginWorker.open`. The factory receives the
session's or the job's cancel flag and the host lease deadline (`0` for
none), so binding execute can abort and cap `deadlineUnixMs`.

### SettingDestinationMap

```rust
pub type SettingDestinationMap = BTreeMap<String, BTreeSet<SettingDestination>>;
```

Per setting key, the destinations a plugin's instances name now.

## Constants

### PATRON_LINK_PATH

```rust
pub const PATRON_LINK_PATH: &str = "/connected-services/approve";
```

The page of the web app that asks a patron to confirm a link. The token
follows as the address's fragment, which browsers never send, so it
reaches neither this server's log nor a proxy's.

### AI_BINDING_RUN_TIMEOUT

```rust
pub const AI_BINDING_RUN_TIMEOUT: Duration = _;
```

Longest one run through the `AI` binding may take.

### AI_ITEMS_PER_MINUTE

```rust
pub const AI_ITEMS_PER_MINUTE: u32 = 240;
```

Input items (texts for text embeddings, stretches of audio for speech
to text) one plugin session may send
through `AI` per minute. The budget refills continuously and allows a
burst of the whole minute. Work over many items belongs in a job that
the host runs against the model plugin itself.

### GRANT_WATCH_INTERVAL

```rust
pub const GRANT_WATCH_INTERVAL: Duration = _;
```

How often the daemon re-reads `plugin-grants.json` when no in-process notify fires.

### AI_TASK_BINDING_PREFIX

```rust
pub const AI_TASK_BINDING_PREFIX: &str = "ai:";
```

Grant `bindings` entry prefix for one `[ai].calls` task
(`ai:<task>`, such as `ai:textEmbeddings`): the plugin may run models of
that task through its `AI` binding.

### BUCKET_BINDING_PREFIX

```rust
pub const BUCKET_BINDING_PREFIX: &str = "bucket:";
```

Grant `bindings` entry prefix for one `[[buckets]]` binding
(`bucket:<BINDING>`): the guest may read and write the objects under the
prefix of the storage destination the operator mapped the binding to
([`PluginGrant::bucket_targets`](#plugingrant)).

### GRANTS_FILE

```rust
pub const GRANTS_FILE: &str = "plugin-grants.json";
```

Filename under `$BOOKCLERK_FILES_DIR` for persisted grants.

### GRANT_SCHEMA_VERSION

```rust
pub const GRANT_SCHEMA_VERSION: u32 = 2;
```

Current persisted [`PluginGrant`](#plugingrant) document version.

This constant versions the on-disk grant representation. Missing / `0` JSON
is a legacy document. Empty structural sets are fail-closed at **every**
schema version: they approve nothing and do not acquire capabilities merely
because a newer manifest requests them.

### HOST_ENV_BINDING_PREFIX

```rust
pub const HOST_ENV_BINDING_PREFIX: &str = "host_env:";
```

Grant `bindings` entry prefix for one `[capabilities.host_env]` name
(`host_env:<NAME>`): the guest may read the host variable
`BOOKCLERK_PLUGIN_<ID>__<NAME>` as `HOST_ENV.<NAME>`.

### HOST_FILE_BINDING_PREFIX

```rust
pub const HOST_FILE_BINDING_PREFIX: &str = "host_file:";
```

Grant `bindings` entry prefix for one `[capabilities.host_files]` path
(`host_file:<path>`): the host reads that path for the guest's
`HOST_FILES`.

### KNOWN_HOST_BINDINGS

```rust
pub const KNOWN_HOST_BINDINGS: &[&str] = _;
```

Host binding names operators may grant (widen or narrow).

### KV_BINDING_PREFIX

```rust
pub const KV_BINDING_PREFIX: &str = "kv:";
```

Grant `bindings` entry prefix for one `[[kv_namespaces]]` row
(`kv:<BINDING>`): the plugin may keep keys in that namespace.

### MEDIA_HOST_BINDING_PREFIX

```rust
pub const MEDIA_HOST_BINDING_PREFIX: &str = "media_host:";
```

Grant `bindings` entry prefix for one `[capabilities.media_hosts]` host
(`media_host:<host>`): the plugin's replies may name covers, pictures and
samples on that host. The plugin itself still cannot reach it.

### NOTIFY_TYPE_BINDING_PREFIX

```rust
pub const NOTIFY_TYPE_BINDING_PREFIX: &str = "notify:";
```

Grant `bindings` entry prefix for one `[[notifications.types]]` row
(`notify:<type>`): the plugin may raise notifications of that type.

### PENDING_HEADER

```rust
pub const PENDING_HEADER: &str = "Awaiting consent (not automatically approved):";
```

First line of [`PendingStructural::summary_lines`](#pendingstructuralsummary_lines) and
[`crate::remote_request_changes`](#remote_request_changes).

### PLUGIN_JAIL_ACTIVE_PROCESSES_MAX

```rust
pub const PLUGIN_JAIL_ACTIVE_PROCESSES_MAX: u32 = 64;
```

Absolute OS jail PID ceiling (`overhead + extra`, inclusive).

### PLUGIN_JAIL_CPU_CORES_DEFAULT

```rust
pub const PLUGIN_JAIL_CPU_CORES_DEFAULT: f64 = 0.80;
```

Default jail CPU as cores (`PLUGIN_JAIL_CPU_RATE_DEFAULT` / 100).

### PLUGIN_JAIL_CPU_RATE_DEFAULT

```rust
pub const PLUGIN_JAIL_CPU_RATE_DEFAULT: u32 = 80;
```

Default jail Spec CPU rate percent for confined guests (one-core units).

### PLUGIN_JAIL_CPU_RATE_MAX

```rust
pub const PLUGIN_JAIL_CPU_RATE_MAX: u32 = 100;
```

Absolute ceiling used only when host CPU detection is unavailable in docs.

Prefer [`host_cpu_rate_max`](#host_cpu_rate_max) at runtime (`logical_cpus × 100`).

### PLUGIN_JAIL_EXTRA_PROCESSES_DEFAULT

```rust
pub const PLUGIN_JAIL_EXTRA_PROCESSES_DEFAULT: u32 = 2;
```

Default **extra** processes/threads beyond launcher overhead.

### PLUGIN_JAIL_EXTRA_PROCESSES_MAX

```rust
pub const PLUGIN_JAIL_EXTRA_PROCESSES_MAX: u32 = 62;
```

Host hard cap for per-plugin extra process budget.

### PLUGIN_JAIL_MEMORY_MIB_DEFAULT

```rust
pub const PLUGIN_JAIL_MEMORY_MIB_DEFAULT: u32 = 512;
```

Default jail Spec memory ceiling (MiB) for confined guests.

### PLUGIN_JAIL_MEMORY_MIB_MAX

```rust
pub const PLUGIN_JAIL_MEMORY_MIB_MAX: u32 = 4096;
```

Host hard cap for per-plugin jail memory overrides (MiB).

### PLUGIN_STATE_BUDGET_MIB_DEFAULT

```rust
pub const PLUGIN_STATE_BUDGET_MIB_DEFAULT: u32 = 512;
```

Default per-plugin `data/` and `tmp/` disk budget (MiB each).

### PLUGIN_STATE_BUDGET_MIB_MAX

```rust
pub const PLUGIN_STATE_BUDGET_MIB_MAX: u32 = 4096;
```

Host hard cap for per-plugin disk budget overrides (MiB).

### QUEUE_CONSUMER_BINDING_PREFIX

```rust
pub const QUEUE_CONSUMER_BINDING_PREFIX: &str = "queue_consumer:";
```

Grant `bindings` entry prefix for one `[[queues.consumers]]` row
(`queue_consumer:<queue>`): the host may deliver that queue to the plugin.

### QUEUE_PRODUCER_BINDING_PREFIX

```rust
pub const QUEUE_PRODUCER_BINDING_PREFIX: &str = "queue:";
```

Grant `bindings` entry prefix for one `[[queues.producers]]` binding
(`queue:<BINDING>`): the plugin may send through that `env` binding.

### WEBHOOK_BINDING_PREFIX

```rust
pub const WEBHOOK_BINDING_PREFIX: &str = "webhook:";
```

Grant `bindings` entry prefix for one `[[webhooks]]` row
(`webhook:<name>`): the public route takes requests for that address, and
the plugin may read them.

### WEBHOOK_RESPOND_BINDING_PREFIX

```rust
pub const WEBHOOK_RESPOND_BINDING_PREFIX: &str = "webhook_respond:";
```

Grant `bindings` entry prefix for one `[[webhooks]]` row with
`respond = true` (`webhook_respond:<name>`): the plugin may answer the
outside service that calls that address, not only learn of the call.

### WINDOWS_SESSION_PROCESS_BASELINE

```rust
pub const WINDOWS_SESSION_PROCESS_BASELINE: u32 = 5;
```

Windows outer session Job processes before the granted extra budget.

Both `bookclerk-jail` supervisors, `bookclerk-workerd`, the pinned
`workerd`, and the native guest. Payload overhead stays 3
([`GuestRuntimeKind::process_overhead`](#guestruntimekindprocess_overhead)); this baseline is only the outer
Windows Job. Linux `pids.max` counts threads and must not use this number.

### WORKERD_GRANT_CPU_MS_ENV

```rust
pub const WORKERD_GRANT_CPU_MS_ENV: &str = "BOOKCLERK_WORKERD_GRANT_CPU_MS";
```

Grant CPU budget (ms) for workerd logging / limit narrowing.

### WORKERD_GRANT_DOMAINS_ENV

```rust
pub const WORKERD_GRANT_DOMAINS_ENV: &str = "BOOKCLERK_WORKERD_GRANT_DOMAINS";
```

Comma-separated grant domain allowlist for workerd egress.

### WORKERD_GRANT_NETWORK_MODE_ENV

```rust
pub const WORKERD_GRANT_NETWORK_MODE_ENV: &str = "BOOKCLERK_WORKERD_GRANT_NETWORK_MODE";
```

Env keys consumed by `bookclerk-workerd` (`grant.rs`) at isolate start.

### WORKERD_GRANT_POLICY_ENV

```rust
pub const WORKERD_GRANT_POLICY_ENV: &str = "BOOKCLERK_WORKERD_GRANT_POLICY";
```

Canonical JSON [`EgressPolicy`](../bookclerk_plugin_manifest/egress.md#egresspolicy) (preferred over piecemeal domain env vars).

### WORKERD_GRANT_SUBREQUESTS_ENV

```rust
pub const WORKERD_GRANT_SUBREQUESTS_ENV: &str = "BOOKCLERK_WORKERD_GRANT_SUBREQUESTS";
```

Grant subrequest budget injected into workerd `EGRESS_POLICY`.

### AUTHORIZED_PACKAGE_DIR

```rust
pub const AUTHORIZED_PACKAGE_DIR: &str = "plugin-packages";
```

Directory under the files dir that holds operator-placed package archives.

### INGRESS_HEALTH_INTERVAL

```rust
pub const INGRESS_HEALTH_INTERVAL: Duration = _;
```

How often a running ingress is asked whether it is serving.

### VERSION_CACHE_DIR

```rust
pub const VERSION_CACHE_DIR: &str = ".versions";
```

Directory under `plugins/` holding materialized version trees.

### VERSION_CACHE_GRACE

```rust
pub const VERSION_CACHE_GRACE: Duration = _;
```

How long an unreferenced cached digest survives before the sweep.

### MODELS_DIR

```rust
pub const MODELS_DIR: &str = "models";
```

Directory in a model plugin's data directory that holds one directory
per installed model.

### MODEL_SETTING_KEY

```rust
pub const MODEL_SETTING_KEY: &str = "model";
```

Key of the instance setting that names the chosen model.

### TRIGGER_IDLE_TIMEOUT

```rust
pub const TRIGGER_IDLE_TIMEOUT: Duration = _;
```

How long a trigger-driven guest stays up after its last call returns.

One minute matches the event delivery lease, so a burst of deliveries
reuses one process while a quiet plugin is gone within a minute.

### STOREFRONT_IDLE_TIMEOUT

```rust
pub const STOREFRONT_IDLE_TIMEOUT: Duration = _;
```

How long a storefront stays up after its last call returns.

Storefront work comes in bursts (a scan pages through a library, an
acquire fetches several parts, Discover asks for a page of hints), so
the timeout is longer than for trigger-driven plugins.

### STORAGE_IDLE_TIMEOUT

```rust
pub const STORAGE_IDLE_TIMEOUT: Duration = _;
```

How long a storage destination stays up after its last call returns.

Storage work comes in bursts (an acquire writes several parts and a
cover, a library scan pages through the inventory), so the timeout
matches storefronts.

### PROVISION_TIMEOUT

```rust
pub const PROVISION_TIMEOUT: Duration = _;
```

Longest a `provision` or `deprovision` call may take: creating cloud
resources and minting a token are a handful of API calls.

### CRATE_NAME_PREFIX

```rust
pub const CRATE_NAME_PREFIX: &str = "bookclerk-plugin-";
```

Required crates.io name prefix: `bookclerk-plugin-{family}-{id}`.

### PRODUCT_KEYWORD

```rust
pub const PRODUCT_KEYWORD: &str = "bookclerk";
```

Shared crates.io keyword (`bookclerk`) expected on published plugin crates.

### REGISTRY_KEYWORD

```rust
pub const REGISTRY_KEYWORD: &str = "bookclerk-plugin";
```

Keyword every published plugin crate should include.

### HOST_SHARED_ACCOUNT

```rust
pub const HOST_SHARED_ACCOUNT: &str = "host";
```

Registry-loaded source/integration guests (not a user account).

### OPERATOR_ACCOUNT

```rust
pub const OPERATOR_ACCOUNT: &str = "operator";
```

Isolation key: different accounts never share a plugin isolate.

### WORKERD_BIN_ENV

```rust
pub const WORKERD_BIN_ENV: &str = "BOOKCLERK_WORKERD_BIN";
```

Override for the pinned Cloudflare `workerd` binary, honoured by
`bookclerk-workerd` and forwarded to it by the host.

### WORKERD_LAUNCHER_ENV

```rust
pub const WORKERD_LAUNCHER_ENV: &str = "BOOKCLERK_PLUGIN_WORKERD";
```

Override for the `bookclerk-workerd` launcher path (tests / packaging).

### TEST_CHANNEL_IDENT_ENV

```rust
pub const TEST_CHANNEL_IDENT_ENV: &str = "BOOKCLERK_TEST_CHANNEL_IDENT";
```

Set to `1` or `true` in the host process to give each proxy a channel tag.

The variable is not copied into the guest. The tag is written under the
gateway session directory as [`TEST_CHANNEL_TAG_FILE`](#test_channel_tag_file) and answered only
by that session's proxy. Production leaves it unset.

### TEST_CHANNEL_TAG_FILE

```rust
pub const TEST_CHANNEL_TAG_FILE: &str = "channel-tag";
```

Session-directory file holding the tag when [`TEST_CHANNEL_IDENT_ENV`](#test_channel_ident_env) is set.

### TEST_INJECT_EXTRA_ENDPOINT_ENV

```rust
pub const TEST_INJECT_EXTRA_ENDPOINT_ENV: &str = "BOOKCLERK_TEST_INJECT_EXTRA_ENDPOINT";
```

Host-process description of one extra endpoint to add to the guest handoff.

Unix: `fd:<n>` of a socket in this process. Windows:
`handle:<read>,handle:<write>` of the guest pipe ends in this process.
The variable is not copied into the guest. Production leaves it unset, so
the guest preserve list stays [`bookclerk_sandbox::GUEST_PROXY_FD`](../bookclerk_sandbox/README.md#guest_proxy_fd) only.
Setting it transfers the endpoint. It does not, by itself, publish the
candidate metadata the guest uses to observe that slot.

### TEST_OBSERVE_EXTRA_ENDPOINT_ENV

```rust
pub const TEST_OBSERVE_EXTRA_ENDPOINT_ENV: &str = "BOOKCLERK_TEST_OBSERVE_EXTRA_ENDPOINT";
```

Host-process request to publish candidate-endpoint observation metadata.

`1` or `true` names the fixed Unix slot, and on Windows the handles from
[`TEST_INJECT_EXTRA_ENDPOINT_ENV`](#test_inject_extra_endpoint_env). A Windows `handle:<read>,handle:<write>`
value names that candidate without transferring it. The variable is not
copied into the guest. Unset means the guest reports `not-run`, which is
not proof the endpoint is absent.

### ON_DEMAND_USER_POLL_INTERVAL

```rust
pub const ON_DEMAND_USER_POLL_INTERVAL: Duration = _;
```

How often the host polls a sleeping remote library for new users.

Each poll wakes the guest, which then stays up for the idle timeout, so
the interval is several idle timeouts long: the guest sleeps most of the
time, and a new user waits at most this long for a claim ticket.

### RESIDENT_USER_POLL_INTERVAL

```rust
pub const RESIDENT_USER_POLL_INTERVAL: Duration = _;
```

How often the host polls a resident remote library for new users.

A resident guest is running anyway, so a short interval costs one RPC.
