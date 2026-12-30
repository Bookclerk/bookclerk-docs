# bookclerk_plugin_manifest::types

`plugin.toml` types: manifest root and nested capability / workerd tables.

These structs are the serde projection of the install descriptor. Unknown
keys are rejected (`deny_unknown_fields`) so typos fail at parse time.
Semantic rules that cannot be expressed in serde alone live in
[`PluginManifest::validate`](#pluginmanifestvalidate). Product narrative: `docs/plugins/README.md`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`MediaManifest`](#mediamanifest) | struct | `[media]`: the work kinds and edition carriers a storefront or metadata provider reports, and the carriers a storefront can download. |
| [`SourceIdsManifest`](#sourceidsmanifest) | struct | `[source_ids]`: the sources whose own ids the plugin reports for a book (`IdentifierScheme::SourceEdition` / `SourceWork`, values `label:value`), by label. |
| [`AcquireManifest`](#acquiremanifest) | struct | `[acquire]`: how fast the host may download from one store account of this storefront when it starts the downloads itself. |
| [`MetadataCallUnits`](#metadatacallunits) | struct | Units one metadata call costs, per method (`[metadata.call_units]`). |
| [`MetadataManifest`](#metadatamanifest) | struct | `[metadata]`: how a metadata provider's calls reach its service. |
| [`MetadataBudget`](#metadatabudget) | struct | One account's daily lookup budget, from a validated `MetadataManifest`. |
| [`IngressManifest`](#ingressmanifest) | struct | `[ingress]`: how an `ingress` plugin gives the library its public address. Required for that entrypoint and forbidden without it. |
| [`ProvisioningManifest`](#provisioningmanifest) | struct | `[provisioning]`: the guided setup a `provisioning` plugin offers. Required for that entrypoint and forbidden without it. |
| [`ObservabilityManifest`](#observabilitymanifest) | struct | `[observability]`: what an `observabilityDestination` plugin carries and how it wants its batches. Required for that entrypoint and forbidden without it. |
| [`MetadataFilesManifest`](#metadatafilesmanifest) | struct | `[metadata_files]`: the metadata file dialects a `metadataFiles` plugin implements. Required for that entrypoint and forbidden without it. |
| [`MetadataFileDialectManifest`](#metadatafiledialectmanifest) | struct | One `[[metadata_files.dialects]]` row: a file format the plugin reads, and writes when `writes` is true. |
| [`NotifierManifest`](#notifiermanifest) | struct | `[notifier]`: what a `notifier` plugin can carry. Required for that entrypoint and forbidden without it. |
| [`NotifierAddressField`](#notifieraddressfield) | struct | One `[[notifier.address_fields]]` row: a value a patron enters to receive notifications on this service. |
| [`NotificationsManifest`](#notificationsmanifest) | struct | `[notifications]`: the notification types a plugin raises through its `NOTIFY` binding. |
| [`NotificationTypeManifest`](#notificationtypemanifest) | struct | One `[[notifications.types]]` row. |
| [`AiManifest`](#aimanifest) | struct | `[ai]`: the model tasks a plugin serves on its `ai` entrypoint and the tasks it calls through its `AI` binding. |
| [`TcpCapability`](#tcpcapability) | struct | One raw TCP grant: hostname or wildcard plus allowed destination ports. |
| [`NetworkCapabilities`](#networkcapabilities) | struct | `[capabilities.network]` — mode plus optional workerd host allowlist. |
| [`OwnUserAgent`](#ownuseragent) | struct | `[capabilities.network.own_user_agent]`: where a plugin keeps its own `User-Agent`. |
| [`BindingCapabilities`](#bindingcapabilities) | struct | Host bindings a plugin declared, resolved from the v3 manifest tables. |
| [`DatabaseBindingManifest`](#databasebindingmanifest) | struct | One `[[databases]]` row — an isolated plugin-owned database binding. |
| [`BucketManifest`](#bucketmanifest) | struct | One `[[buckets]]` row — a bucket binding, shaped after Workers' R2 binding. |
| [`MetricsManifest`](#metricsmanifest) | struct | Custom metrics (`[metrics]`): dataset bindings a plugin writes data points through. |
| [`MetricsDatasetManifest`](#metricsdatasetmanifest) | struct | One `[[metrics.datasets]]` row: a binding with Workers Analytics Engine's `writeDataPoint({ blobs, doubles, indexes })`, aggregated into OTLP metrics. |
| [`DatasetDoubleManifest`](#datasetdoublemanifest) | struct | One `[[metrics.datasets.doubles]]` row: the meaning of one double. |
| [`NamedBinding`](#namedbinding) | struct | A named host binding (`[secrets]`, `[work_fs]`, `[oauth]`, `[[kv_namespaces]]`). |
| [`KvNamespaceManifest`](#kvnamespacemanifest) | struct | One `[[kv_namespaces]]` row — a durable key/value namespace the host serves from the library database, scoped to this plugin. |
| [`TriggersManifest`](#triggersmanifest) | struct | `[triggers]` — handlers on the default entrypoint the host invokes. |
| [`CapabilitiesManifest`](#capabilitiesmanifest) | struct | Full `[capabilities]` table required on every manifest. |
| [`HostEnvCapability`](#hostenvcapability) | struct | `[capabilities.host_env]`: values the operator sets in the host's environment for this plugin, such as the AWS SDK's `AWS_ACCESS_KEY_ID`. |
| [`HostFilesCapability`](#hostfilescapability) | struct | `[capabilities.host_files]`: files or folders on the host that a plugin asks to read, such as `~/.aws` or `xdg-config/rclone`. |
| [`MediaHostsCapability`](#mediahostscapability) | struct | `[capabilities.media_hosts]`: hosts beyond the plugin's own network grant that serve the covers, pictures and samples its replies name. |
| [`EventConsumer`](#eventconsumer) | struct | One `[[events.consumers]]` row — a durable domain-event trigger for the default entrypoint's `event(batch)` handler. |
| [`EventProducer`](#eventproducer) | struct | One `[[events.producers]]` row — an event type the plugin may publish through its `EVENTS` binding. |
| [`EventsManifest`](#eventsmanifest) | struct | `[events]` — consumers (triggers) and producers (publish grants). |
| [`QueuesManifest`](#queuesmanifest) | struct | `[queues]` — Workers Queues producers (send bindings) and consumers (`queue(batch)` triggers). |
| [`QueueProducer`](#queueproducer) | struct | One `[[queues.producers]]` row — a queue the plugin may send to through the named `env` binding. |
| [`QueueConsumer`](#queueconsumer) | struct | One `[[queues.consumers]]` row — a durable queue trigger for the default entrypoint's `queue(batch)` handler. |
| [`WorkerdRuntimeManifest`](#workerdruntimemanifest) | struct | `[workerd]` — WorkerCode-equivalent isolate configuration. |
| [`WorkerdLimits`](#workerdlimits) | struct | Optional workerd resource limits under `[workerd.limits]`. |
| [`EffectiveWorkerdLimits`](#effectiveworkerdlimits) | struct | Concrete limits after applying host defaults and hard caps. |
| [`ModuleSpec`](#modulespec) | struct | One module entry in `[[modules]]` (workerd script packages). |
| [`PluginManifest`](#pluginmanifest) | struct | On-disk plugin descriptor (`plugin.toml`, `api_version = 3`). |
| [`ThemeManifest`](#thememanifest) | struct | `[theme]`: where a theme package keeps its theme. |
| [`OidcManifest`](#oidcmanifest) | struct | `[[oidc.clients]]` install-time OIDC AS templates. |
| [`OidcClientToml`](#oidcclienttoml) | struct | One `[[oidc.clients]]` row (snake_case TOML). |
| [`PluginFamily`](#pluginfamily) | enum | Handler family — how the daemon, CLI, and UI group plugins and which `config.toml` prefix holds their settings. |
| [`PluginRuntimeKind`](#pluginruntimekind) | enum | Guest runtime selection (`runtime` key in `plugin.toml`). |
| [`CredentialSharing`](#credentialsharing) | enum | How a storefront's store credentials may be used from several Bookclerk instances at once (`credentials` key in `plugin.toml`). |
| [`MetadataAccountUse`](#metadataaccountuse) | enum | Which account a metadata provider's calls act as (`[metadata].account`). |
| [`MetadataMethod`](#metadatamethod) | enum | A metadata provider method, for its declared cost. |
| [`IngressKind`](#ingresskind) | enum | How public requests reach the library. |
| [`ProvisionGrantType`](#provisiongranttype) | enum | A grant a guided setup accepts (`[provisioning].grants`). |
| [`ObservabilitySignalKind`](#observabilitysignalkind) | enum | One of the observability signals (`[observability].signals`). |
| [`ObservabilityEncodingKind`](#observabilityencodingkind) | enum | How a destination wants its batches encoded (`[observability].encoding`). |
| [`TemporalityKind`](#temporalitykind) | enum | Temporality a destination wants its metric sums and histograms in (`[observability].temporality`). |
| [`HistogramKind`](#histogramkind) | enum | Buckets a destination wants its metric histograms in (`[observability].histograms`). |
| [`NotifierDestination`](#notifierdestination) | enum | Kind of destination a notifier sends to (`[notifier].destinations`). |
| [`NotifierFormat`](#notifierformat) | enum | Body format a notifier renders (`[notifier].formats`). |
| [`NetworkMode`](#networkmode) | enum | Network mode declared in `[capabilities.network]`. |
| [`DatasetAggregation`](#datasetaggregation) | enum | How a dataset double's values combine into one metric. |
| [`JailNetworkNeed`](#jailnetworkneed) | enum | OS jail network capability derived from the manifest's runtime and network mode. |
| [`entrypoint_family`](#entrypoint_family) | function | Handler family an `Entrypoint` belongs to. |
| [`reaches_notification_host`](#reaches_notification_host) | function | Whether a declared or granted network host (exact, `*.` wildcard, or `crate::ANY_PUBLIC_HOST`) reaches one of `KNOWN_NOTIFICATION_HOSTS`. |
| [`is_valid_database_binding_name`](#is_valid_database_binding_name) | function | True when `name` is a valid Workers-style binding name (`A-Z*`). |
| [`is_valid_dataset_name`](#is_valid_dataset_name) | function | Whether `name` is a dataset, blob or double name: `a-z*`, at most `MAX_DATASET_NAME_LEN` bytes. |
| [`host_env_variable`](#host_env_variable) | function | The host environment variable that carries `name` for plugin `plugin_id`: `BOOKCLERK_PLUGIN_<ID>__<NAME>`, with the id upper-cased. |
| [`is_valid_host_env_name`](#is_valid_host_env_name) | function | True when `name` is a variable name a plugin may ask to read: the `A-Z_*` grammar, at most `MAX_HOST_ENV_NAME_LEN` bytes, and not under `RESERVED_HOST_ENV_PREFIX`. |
| [`is_valid_host_file_path`](#is_valid_host_file_path) | function | True when `path` is a host file path a plugin may ask to read: one of the `crate::HostPath` forms (`~/<path>`, an `xdg-*` folder, `/<path>` or `C:/<path>`), at most `MAX_HOST_FILE_PATH_LEN` bytes, and not naming a protected folder (`crate::HostPath::is_protected`). |
| [`is_host_event_type`](#is_host_event_type) | function | True when `event_type` is in `HOST_EVENT_TYPES`. |
| [`is_valid_queue_name`](#is_valid_queue_name) | function | True when `name` is a valid queue name: `a-z0-9*`, at most `MAX_QUEUE_NAME_LEN` characters. |
| [`is_reserved_queue_name`](#is_reserved_queue_name) | function | True when `name` starts with a `RESERVED_QUEUE_PREFIXES` entry. |
| [`ALL_ENTRYPOINTS`](#all_entrypoints) | constant | Every entrypoint in declaration order (mirrors the Cap'n Proto enum). |
| [`REGISTRY_ENTRYPOINTS`](#registry_entrypoints) | constant | Entrypoints the host loads into their own registry (sources, destinations, database adapters) rather than the integration registry. |
| [`MAX_SOURCE_ID_LABELS`](#max_source_id_labels) | constant | Most labels each list of `[source_ids]` may hold. |
| [`MAX_DOWNLOADS_PER_DAY`](#max_downloads_per_day) | constant | Most downloads a day `[acquire].downloads_per_day` may declare. |
| [`MAX_MIN_GAP_SECONDS`](#max_min_gap_seconds) | constant | Longest gap between downloads `[acquire].min_gap_seconds` may declare (one day). |
| [`MAX_COOLDOWN_SECONDS`](#max_cooldown_seconds) | constant | Longest cool-down `[acquire].cooldown_seconds` may declare (one week). |
| [`MAX_METADATA_UNITS_PER_DAY`](#max_metadata_units_per_day) | constant | Most units a day `[metadata].units_per_day` may declare. |
| [`MAX_METADATA_CALL_UNITS`](#max_metadata_call_units) | constant | Most units one call may cost in `[metadata.call_units]`. |
| [`DEFAULT_METADATA_DAILY_SHARE_PERCENT`](#default_metadata_daily_share_percent) | constant | Share of the daily units the host spends on lookups when `[metadata].daily_share_percent` is not declared. |
| [`MAX_PROVISIONING_TOKEN_URL_BYTES`](#max_provisioning_token_url_bytes) | constant | Longest `[provisioning].token_url`, in bytes. |
| [`MAX_PROVISIONING_PERMISSIONS`](#max_provisioning_permissions) | constant | Most `[provisioning].token_permissions` lines. |
| [`MAX_PROVISIONING_PERMISSION_CHARS`](#max_provisioning_permission_chars) | constant | Longest `[provisioning].token_permissions` line, in characters. |
| [`MIN_OBSERVABILITY_BATCH_BYTES`](#min_observability_batch_bytes) | constant | Smallest `[observability].max_batch_bytes`, in bytes. |
| [`MAX_OBSERVABILITY_BATCH_RECORDS`](#max_observability_batch_records) | constant | Most `[observability].max_batch_records`. |
| [`MIN_OBSERVABILITY_RECORD_BYTES`](#min_observability_record_bytes) | constant | Smallest `[observability].max_record_bytes`, in bytes. |
| [`MAX_OBSERVABILITY_FLUSH_SECONDS`](#max_observability_flush_seconds) | constant | Longest `[observability].flush_interval`, in seconds. |
| [`MAX_NOTIFIER_ADDRESS_FIELDS`](#max_notifier_address_fields) | constant | Most `[[notifier.address_fields]]` rows; the same as the most keys an address document may carry. |
| [`MAX_NOTIFICATION_TYPES`](#max_notification_types) | constant | Most `[[notifications.types]]` rows one plugin may declare. |
| [`KNOWN_NOTIFICATION_HOSTS`](#known_notification_hosts) | constant | Hosts of chat, push and email services that notifier plugins talk to. A plugin that is not a notifier but asks for one of these is flagged: its consent screen says it can send messages outside Bookclerk. |
| [`SMTP_PORTS`](#smtp_ports) | constant | TCP ports of mail submission and relay (SMTP 25, SMTPS 465, submission 587); a non-notifier asking for them is flagged too. |
| [`MAX_OWN_USER_AGENT_REASON_CHARS`](#max_own_user_agent_reason_chars) | constant | Longest `OwnUserAgent::reason` a manifest may declare, in characters. |
| [`MAX_OWN_USER_AGENT_HOSTS`](#max_own_user_agent_hosts) | constant | Most hosts one `OwnUserAgent` table may list. |
| [`MAX_DATABASE_BINDINGS`](#max_database_bindings) | constant | Maximum named database bindings one plugin may declare. |
| [`MAX_DATABASE_BINDING_NAME_LEN`](#max_database_binding_name_len) | constant | Maximum length of one database binding name. |
| [`MAX_BUCKET_BINDINGS`](#max_bucket_bindings) | constant | Most `[[buckets]]` rows a plugin may declare. |
| [`MAX_METRICS_DATASETS`](#max_metrics_datasets) | constant | Most `[[metrics.datasets]]` rows a plugin may declare. |
| [`MAX_DATASET_FIELDS`](#max_dataset_fields) | constant | Most blob names or doubles one `[[metrics.datasets]]` row declares: a data point carries at most 20 of each (Workers Analytics Engine's limit). |
| [`MAX_DATASET_NAME_LEN`](#max_dataset_name_len) | constant | Longest dataset, blob or double name, in bytes. |
| [`MAX_DATASET_UNIT_LEN`](#max_dataset_unit_len) | constant | Longest double unit, in bytes. |
| [`DATASET_POINTS_METRIC`](#dataset_points_metric) | constant | Metric name suffix the host gives every dataset's point counter (`<dataset>.data_points`), so no double may take it. |
| [`DEFAULT_KV_MAX_VALUE_BYTES`](#default_kv_max_value_bytes) | constant | Default `max_value_bytes` for `[[kv_namespaces]]`: 64 KiB. |
| [`MAX_KV_VALUE_BYTES`](#max_kv_value_bytes) | constant | Largest `max_value_bytes` a namespace may declare: 1 MiB (the ABI cap). |
| [`DEFAULT_KV_MAX_KEYS`](#default_kv_max_keys) | constant | Default `max_keys` for `[[kv_namespaces]]`. |
| [`MAX_KV_KEYS`](#max_kv_keys) | constant | Largest `max_keys` a namespace may declare. |
| [`DEFAULT_SECRETS_BINDING`](#default_secrets_binding) | constant | Default `binding` for `[secrets]`. |
| [`DEFAULT_WORK_FS_BINDING`](#default_work_fs_binding) | constant | Default `binding` for `[work_fs]`. |
| [`DEFAULT_OAUTH_BINDING`](#default_oauth_binding) | constant | Default `binding` for `[oauth]`. |
| [`DEFAULT_SOCKETS_BINDING`](#default_sockets_binding) | constant | Default `binding` for `[sockets]`. |
| [`NOTIFY_BINDING`](#notify_binding) | constant | The `NOTIFY` binding a plugin with `[[notifications.types]]`, or a notifier with `delivery_reports`, receives; its name is fixed, so no other binding may take it. |
| [`AI_BINDING`](#ai_binding) | constant | The `AI` binding a plugin with `[ai].calls` receives; its name is fixed, so no other binding may take it. |
| [`LIBRARY_BINDING`](#library_binding) | constant | `env` name of the `[bindings.library]` binding. |
| [`DISCOVER_BINDING`](#discover_binding) | constant | `env` name of the `[bindings.discover]` binding. |
| [`ACTIVITY_BINDING`](#activity_binding) | constant | The `ACTIVITY` binding a plugin with `[bindings.activity.*]` receives; its name is fixed, so no other binding may take it. |
| [`PATRONS_BINDING`](#patrons_binding) | constant | The `PATRONS` binding a plugin with `[bindings.patrons]` receives; its name is fixed, so no other binding may take it. |
| [`DEFAULT_KV_BINDING`](#default_kv_binding) | constant | Default `binding` for `[[kv_namespaces]]`. |
| [`DEFAULT_EVENTS_BINDING`](#default_events_binding) | constant | Default `binding` for `[[events.producers]]`. |
| [`CONFIG_BINDING`](#config_binding) | constant | Binding name the host uses for operator config (`[vars]`). |
| [`NETWORK_BINDING`](#network_binding) | constant | Binding name the host uses for the network grant (`env.NETWORK`); no declared binding may take it. |
| [`MAX_CRON_TRIGGERS`](#max_cron_triggers) | constant | Most `[triggers] crons` entries one manifest may declare. |
| [`MAX_MEDIA_HOSTS`](#max_media_hosts) | constant | Most hosts one `MediaHostsCapability` may list. |
| [`HOST_ENV_BINDING`](#host_env_binding) | constant | Binding name of the approved host environment variables on `env`. |
| [`HOST_FILES_BINDING`](#host_files_binding) | constant | Binding name of the approved host files on `env`. |
| [`MAX_HOST_ENV_NAMES`](#max_host_env_names) | constant | Most variables one `HostEnvCapability` may list. |
| [`MAX_HOST_ENV_NAME_LEN`](#max_host_env_name_len) | constant | Longest variable name a `HostEnvCapability` may list, in bytes. |
| [`MAX_HOST_FILE_PATHS`](#max_host_file_paths) | constant | Most paths one `HostFilesCapability` may list. |
| [`MAX_HOST_FILE_PATH_LEN`](#max_host_file_path_len) | constant | Longest path a `HostFilesCapability` may list, in bytes. |
| [`RESERVED_HOST_ENV_PREFIX`](#reserved_host_env_prefix) | constant | Variable-name prefix a plugin may never ask for: the host's own settings and secrets (operator token, `master.key` password) live under it. |
| [`HOST_ENV_PLUGIN_PREFIX`](#host_env_plugin_prefix) | constant | Prefix of every host environment variable a plugin can be given: `BOOKCLERK_PLUGIN_<ID>__<NAME>`, see `host_env_variable`. |
| [`HOST_EVENT_TYPES`](#host_event_types) | constant | Domain event types only the host emits. |
| [`MAX_QUEUE_NAME_LEN`](#max_queue_name_len) | constant | Maximum length of a queue name. |
| [`RESERVED_QUEUE_PREFIXES`](#reserved_queue_prefixes) | constant | Queue-name prefixes only the host may use (`core.events`, `node.<id>`). |
| [`DEFAULT_QUEUE_MAX_BATCH_SIZE`](#default_queue_max_batch_size) | constant | Default `max_batch_size` for `[[queues.consumers]]`. |
| [`MAX_QUEUE_BATCH_SIZE`](#max_queue_batch_size) | constant | Largest `max_batch_size` a consumer may declare. |
| [`DEFAULT_QUEUE_MAX_BATCH_TIMEOUT_SECS`](#default_queue_max_batch_timeout_secs) | constant | Default `max_batch_timeout` (seconds) for `[[queues.consumers]]`. |
| [`MAX_QUEUE_BATCH_TIMEOUT_SECS`](#max_queue_batch_timeout_secs) | constant | Largest `max_batch_timeout` (seconds) a consumer may declare. |
| [`DEFAULT_QUEUE_MAX_RETRIES`](#default_queue_max_retries) | constant | Default `max_retries` for `[[queues.consumers]]`. |
| [`MAX_QUEUE_RETRIES`](#max_queue_retries) | constant | Largest `max_retries` a consumer may declare. |
| [`MAX_QUEUE_RETRY_DELAY_SECS`](#max_queue_retry_delay_secs) | constant | Largest `retry_delay` (seconds) a consumer may declare: 12 hours. |
| [`MIN_MESSAGE_RETENTION_SECS`](#min_message_retention_secs) | constant | Smallest `message_retention_period` (seconds) an event or queue consumer may declare: one minute, as in Cloudflare Queues. |
| [`MAX_MESSAGE_RETENTION_SECS`](#max_message_retention_secs) | constant | Largest `message_retention_period` (seconds) an event or queue consumer may declare: 14 days, as in Cloudflare Queues. The host also caps it at `events.retention_days`. |
| [`MAX_EVENT_PUBLISHERS`](#max_event_publishers) | constant | Most publishers one `[[events.consumers]]` row may name in `from`. |

## Re-exports

- [`bookclerk_plugin_abi::Entrypoint`](../bookclerk_plugin_abi_wire/generated.md#entrypoint)
- [`bookclerk_plugin_abi::EventConsumerSpec`](../bookclerk_plugin_abi_wire/generated.md#eventconsumerspec)
- [`bookclerk_plugin_abi::PluginCapabilities`](../bookclerk_plugin_abi_wire/generated.md#plugincapabilities)

## Structs

### MediaManifest

```rust
pub struct MediaManifest {
    pub works: Vec<WorkKind>,
    pub lists: Vec<MediaKind>,
    pub fetches: Vec<MediaKind>,
}
```

`[media]`: the work kinds and edition carriers a storefront or metadata
provider reports, and the carriers a storefront can download.

Spellings are the wire names (`book`, `podcast`; `audio`, `ebook`,
`print`). There is no default: a storefront or metadata provider
without this table, or with an empty `works` or `lists`, is refused.

**Fields**

- `works`: Work kinds the plugin reports.
- `lists`: Edition carriers the plugin reports in scans, catalog search and
  metadata records.
- `fetches`: Edition carriers `fetchTitle` can deliver; a subset of `lists`.
  Storefronts only.

#### MediaManifest::to_wire

```rust
pub fn to_wire(&self) -> MediaSupport
```

The declaration in its wire shape, as `describe()` returns it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SourceIdsManifest

```rust
pub struct SourceIdsManifest {
    pub editions: Vec<String>,
    pub works: Vec<String>,
}
```

`[source_ids]`: the sources whose own ids the plugin reports for a book
(`IdentifierScheme::SourceEdition` / `SourceWork`, values
`label:value`), by label.

Each label is a public catalogue's id, the same for everyone: never an
order, licence or account id. The host drops an id whose label the
plugin did not declare for its level.

**Fields**

- `editions`: Labels whose ids name an edition.
- `works`: Labels whose ids name a work.

#### SourceIdsManifest::allows

```rust
pub fn allows(&self, id: &Identifier) -> bool
```

Whether the plugin may report `id`: true for every scheme but the
two of source ids, which need their label declared for their level.

#### SourceIdsManifest::validate

```rust
pub fn validate(&self) -> Result<()>
```

Checks the labels, without the plugin's entrypoints
([`PluginManifest`](#pluginmanifest) checks those).

The same rules, with the same messages, run in the TypeScript and
Python author tools (`manifest-cases.json`).

##### Errors

Returns [`Error::Message`](error.md#error) when both lists are empty, a list is too
long or repeats a label, or a label is reserved or has another form.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AcquireManifest

```rust
pub struct AcquireManifest {
    pub downloads_per_day: Option<i64>,
    pub min_gap_seconds: Option<i64>,
    pub cooldown_seconds: Option<i64>,
}
```

`[acquire]`: how fast the host may download from one store account of
this storefront when it starts the downloads itself.

Stores rarely publish their limits and throttle after the fact, so a
storefront declares a safe pace here and the host keeps every automatic
download (auto-acquire, quality upgrades, acquire-all, requests from
other libraries) under it. Every field is optional: a missing
`downloads_per_day` means no daily budget, a missing `min_gap_seconds`
no gap, and a missing `cooldown_seconds` the host's one-hour default.
Only a plugin with the `storefront` entrypoint may declare the table.

The fields are signed so a negative value reaches validation and gets
the same message in every author tool, rather than a parser error.

**Fields**

- `downloads_per_day`: Downloads allowed per store account in any rolling 24 hours, from 1
  to [`MAX_DOWNLOADS_PER_DAY`](#max_downloads_per_day); `None` for no daily budget.
- `min_gap_seconds`: Seconds between the start of two downloads on one store account,
  from 0 to [`MAX_MIN_GAP_SECONDS`](#max_min_gap_seconds); `None` for no gap.
- `cooldown_seconds`: Seconds automatic downloads on an account pause after the store
  answers `rateLimited` without saying how long, from 1 to
  [`MAX_COOLDOWN_SECONDS`](#max_cooldown_seconds); `None` for the host default.

#### AcquireManifest::validate

```rust
pub fn validate(&self) -> Result<()>
```

Checks each declared value against its range.

The same rules, with the same messages, run in the TypeScript and
Python author tools (`manifest-cases.json`).

##### Errors

Returns [`Error::Message`](error.md#error) naming the first field outside its range.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataCallUnits

```rust
pub struct MetadataCallUnits {
    pub lookup: Option<i64>,
    pub search: Option<i64>,
    pub chapters: Option<i64>,
    pub editions: Option<i64>,
}
```

Units one metadata call costs, per method (`[metadata.call_units]`).

A method left out costs one unit. The host charges the declared cost
before it asks the provider, so a call that the service counts as
several requests (a query that names several top-level fields) is
charged as several.

**Fields**

- `lookup`: Units of one `lookup`, from 0 to [`MAX_METADATA_CALL_UNITS`](#max_metadata_call_units).
- `search`: Units of one `search`.
- `chapters`: Units of one `chapters`.
- `editions`: Units of one `editions`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataManifest

```rust
pub struct MetadataManifest {
    pub account: Option<MetadataAccountUse>,
    pub units_per_day: Option<i64>,
    pub daily_share_percent: Option<i64>,
    pub call_units: Option<MetadataCallUnits>,
}
```

`[metadata]`: how a metadata provider's calls reach its service.

Optional, and only for a plugin with the `metadata` entrypoint. A
provider whose service wants a signed-in account declares
`account = "lookup"` together with a `type = "account"` setting and the
`storefront` entrypoint (the account is one the plugin connects through
its sign-in). A service that limits each account to a number of
requests a day declares `units_per_day`; the host then keeps its own
ledger per account and UTC day, and spends at most
`daily_share_percent` of the units on lookups, leaving the rest for the
account's other uses.

The fields are signed so a negative value reaches validation and gets
the same message in every author tool, rather than a parser error.

**Fields**

- `account`: Which account the provider's calls act as; `None` for none.
- `units_per_day`: Units the service allows one account per UTC day, from 1 to
  [`MAX_METADATA_UNITS_PER_DAY`](#max_metadata_units_per_day); `None` for no budget. Needs
  `account`.
- `daily_share_percent`: Percent of `units_per_day` the host may spend on lookups, from 1 to
  100; `None` for [`DEFAULT_METADATA_DAILY_SHARE_PERCENT`](#default_metadata_daily_share_percent). Needs
  `units_per_day`.
- `call_units`: Units each call costs; needs `units_per_day`.

#### MetadataManifest::budget

```rust
pub fn budget(&self) -> Option<MetadataBudget>
```

The daily lookup budget, when `units_per_day` is declared.

#### MetadataManifest::validate

```rust
pub fn validate(&self) -> Result<()>
```

Checks each declared value and what it needs, without the plugin's
entrypoints and settings ([`PluginManifest`](#pluginmanifest) checks those).

The same rules, with the same messages, run in the TypeScript and
Python author tools (`manifest-cases.json`).

##### Errors

Returns [`Error::Message`](error.md#error) naming the first field that is out of its
range or declared without the field it needs.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataBudget

```rust
pub struct MetadataBudget {
    pub units_per_day: u64,
    pub call_units: MetadataCallUnits,
}
```

One account's daily lookup budget, from a validated [`MetadataManifest`](#metadatamanifest).

**Fields**

- `units_per_day`: Units the host may spend on lookups per account and UTC day:
  `units_per_day` times the daily share, at least one.
- `call_units`: Units per call, by method (one when undeclared).

#### MetadataBudget::cost

```rust
pub fn cost(&self, method: MetadataMethod) -> u64
```

Units one call of `method` costs.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### IngressManifest

```rust
pub struct IngressManifest {
    pub kind: IngressKind,
}
```

`[ingress]`: how an `ingress` plugin gives the library its public
address. Required for that entrypoint and forbidden without it.

**Fields**

- `kind`: Whether requests arrive through `ORIGIN` or straight at the daemon.

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ProvisioningManifest

```rust
pub struct ProvisioningManifest {
    pub provider: String,
    pub grants: Vec<ProvisionGrantType>,
    pub token_url: Option<String>,
    pub token_permissions: Vec<String>,
    pub inputs: Vec<String>,
    pub outputs: Vec<String>,
    pub deprovision: bool,
}
```

`[provisioning]`: the guided setup a `provisioning` plugin offers.
Required for that entrypoint and forbidden without it.

The setup screen is built from this table alone: what to ask the
operator (`inputs`), which grant to collect (`grants`, with
`token_url` and `token_permissions` for a pasted token), and which
settings the plugin may write back (`outputs`). The host refuses any
other key in the plugin's answer.

**Fields**

- `provider`: The provider the grant is for, lowercase (`cloudflare`); the shared
  account-linking screen groups plugins by it.
- `grants`: The grants the plugin accepts; never empty.
- `token_url`: Where the operator creates a token at the provider (`https://`).
- `token_permissions`: The permissions a pasted token needs, one line each, shown on the
  setup screen.
- `inputs`: Non-secret setting keys the screen asks for before running.
- `outputs`: Setting keys, secret or not, the plugin may write; never empty.
- `deprovision`: Whether the plugin can remove what it created (`deprovision`), which
  the host offers before the instance is deleted.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObservabilityManifest

```rust
pub struct ObservabilityManifest {
    pub signals: Vec<ObservabilitySignalKind>,
    pub encoding: ObservabilityEncodingKind,
    pub temporality: TemporalityKind,
    pub histograms: HistogramKind,
    pub max_batch_bytes: u32,
    pub max_batch_records: u32,
    pub max_record_bytes: u32,
    pub flush_interval: u32,
    pub store: bool,
}
```

`[observability]`: what an `observabilityDestination` plugin carries and
how it wants its batches. Required for that entrypoint and forbidden
without it.

The host batches from this table alone, so a sleeping destination is
started only when a batch is ready for it.

**Fields**

- `signals`: The signals the plugin sends; never empty, each once.
- `encoding`: How batch bodies are encoded.
- `temporality`: The temporality the plugin wants by default for metrics; the
  settings document may choose another per destination.
- `histograms`: The buckets the plugin wants metric histograms in.
- `max_batch_bytes`: Largest batch body, in bytes: between
  [`MIN_OBSERVABILITY_BATCH_BYTES`](#min_observability_batch_bytes) and the ABI's 480 KiB cap.
- `max_batch_records`: Most records in one batch: 1 to
  [`MAX_OBSERVABILITY_BATCH_RECORDS`](#max_observability_batch_records).
- `max_record_bytes`: Largest single record, in bytes; a larger one is dropped and
  counted. Between [`MIN_OBSERVABILITY_RECORD_BYTES`](#min_observability_record_bytes) and
  `max_batch_bytes`.
- `flush_interval`: Longest a record waits before its batch is sent, in seconds: 1 to
  [`MAX_OBSERVABILITY_FLUSH_SECONDS`](#max_observability_flush_seconds).
- `store`: Whether the plugin is a local store: the host routes every signal
  whose `persist` setting is on to it (without naming it in the
  settings document) and sends it observability queries. A store
  binds at least one bucket and reaches no network.

#### ObservabilityManifest::sends

```rust
pub fn sends(&self, signal: ObservabilitySignalKind) -> bool
```

Whether the plugin sends `signal`.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataFilesManifest

```rust
pub struct MetadataFilesManifest {
    pub dialects: Vec<MetadataFileDialectManifest>,
}
```

`[metadata_files]`: the metadata file dialects a `metadataFiles` plugin
implements. Required for that entrypoint and forbidden without it.

The host routes a file to a dialect from this table alone, so a
sleeping plugin is started only when a file it reads turns up.

**Fields**

- `dialects`: One row per dialect (`[[metadata_files.dialects]]`); never empty.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataFileDialectManifest

```rust
pub struct MetadataFileDialectManifest {
    pub id: String,
    pub name: String,
    pub file_names: Vec<String>,
    pub suffixes: Vec<String>,
    pub fields: Vec<MetadataField>,
    pub credit_roles: Vec<CreditRole>,
    pub writes: bool,
}
```

One `[[metadata_files.dialects]]` row: a file format the plugin reads,
and writes when `writes` is true.

**Fields**

- `id`: Dialect id (`[a-z][a-z0-9_]{0,63}`), unique within the plugin; the
  host passes it back in `parse` and `render`.
- `name`: Name shown in settings and on a book's files list.
- `file_names`: Exact file names the dialect reads (`metadata.json`), compared
  without ASCII case. An exact name wins over a suffix.
- `suffixes`: File name endings the dialect reads (`.opf`, `.metadata.json`),
  compared without ASCII case. Each starts with `.`; the longest match
  wins.
- `fields`: Fields the format carries (wire names such as `title`,
  `publishedAt`); never empty.
- `credit_roles`: Credit roles the format carries; required exactly when `fields`
  names `credits`.
- `writes`: Whether the dialect also writes files (`render`). Read-only formats,
  such as a store's catalog JSON, leave it false.

#### MetadataFileDialectManifest::to_dialect

```rust
pub fn to_dialect(&self) -> MetadataFileDialect
```

The row as the host's record checks take it.

##### Returns

The dialect's id, fields, credit roles and write flag.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifierManifest

```rust
pub struct NotifierManifest {
    pub destinations: Vec<NotifierDestination>,
    pub account_mail: bool,
    pub deliverability_check: bool,
    pub delivery_reports: Vec<NotifyReportKind>,
    pub formats: Vec<NotifierFormat>,
    pub address_fields: Vec<NotifierAddressField>,
}
```

`[notifier]`: what a `notifier` plugin can carry. Required for that
entrypoint and forbidden without it.

**Fields**

- `destinations`: Destination kinds the plugin sends to; never empty.
- `account_mail`: Whether administrators may mark an instance for account mail
  (invites, password resets). Needs a `personal` destination with an
  `email` address field.
- `deliverability_check`: Whether the plugin implements `Notifier.checkDeliverability`, so the
  instance's settings offer the operator a deliverability check.
- `delivery_reports`: What the plugin can report about a message after its service accepted
  it, through `NOTIFY.report`. Empty for a service that says nothing
  more (plain SMTP), so its messages stay "accepted", never
  "delivered".
- `formats`: Body formats the plugin renders; must include `text`.
- `address_fields`: Fields a personal destination's address holds; required exactly
  when `destinations` names `personal`.

#### NotifierManifest::sends_to

```rust
pub fn sends_to(&self, kind: NotifierDestination) -> bool
```

Whether the plugin sends to `kind`.

#### NotifierManifest::address_rules

```rust
pub fn address_rules(&self) -> Vec<AddressFieldRule>
```

The address fields as the host's address checks take them.

##### Returns

One rule per `[[notifier.address_fields]]` row.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifierAddressField

```rust
pub struct NotifierAddressField {
    pub key: String,
    pub label: String,
    pub required: bool,
    pub secret: bool,
}
```

One `[[notifier.address_fields]]` row: a value a patron enters to
receive notifications on this service.

**Fields**

- `key`: Key in the address document (`[a-z][a-z0-9_]{0,63}`).
- `label`: Label shown on the patron's form.
- `required`: Whether a destination must carry it.
- `secret`: Whether the value is a secret (a push subscription key): shown
  masked and never logged.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotificationsManifest

```rust
pub struct NotificationsManifest {
    pub types: Vec<NotificationTypeManifest>,
}
```

`[notifications]`: the notification types a plugin raises through its
`NOTIFY` binding.

**Fields**

- `types`: One row per type (`[[notifications.types]]`).

#### NotificationsManifest::is_default

```rust
pub fn is_default(&self) -> bool
```

Whether no type is declared (the table is then omitted).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotificationTypeManifest

```rust
pub struct NotificationTypeManifest {
    pub id: String,
    pub audience: NotificationAudience,
    pub severity: NotificationSeverity,
    pub title: String,
}
```

One `[[notifications.types]]` row.

**Fields**

- `id`: Type id (`[a-z][a-z0-9_]{0,63}`), unique within the plugin; routed
  as `<plugin id>:<id>`.
- `audience`: Who it is for: `operational` or `patron` (`account` is the host's).
- `severity`: Default severity (`info`, `warning`, `critical`).
- `title`: Title administrators and patrons see in the routing matrix and on
  each notification.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AiManifest

```rust
pub struct AiManifest {
    pub serves: Vec<AiTask>,
    pub calls: Vec<AiTask>,
}
```

`[ai]`: the model tasks a plugin serves on its `ai` entrypoint and the
tasks it calls through its `AI` binding.

**Fields**

- `serves`: Tasks the plugin's models perform (`serves = ["textEmbeddings"]`).
  Required, and never empty, for a plugin with the `ai` entrypoint;
  forbidden without it. The plugin may list only models of these
  tasks.
- `calls`: Tasks the plugin runs through `AI` (`calls = ["textEmbeddings"]`).
  The operator approves them like any capability; a plugin that
  lists none has no `AI` binding.

#### AiManifest::is_default

```rust
pub fn is_default(&self) -> bool
```

Whether neither list names a task (the table is then omitted).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### TcpCapability

```rust
pub struct TcpCapability {
    pub host: String,
    pub ports: Vec<u16>,
}
```

One raw TCP grant: hostname or wildcard plus allowed destination ports.

**Fields**

- `host`: Hostname or `*.` prefix wildcard (IDNA-normalized at validate time).
- `ports`: Destination ports that may be dialed. Empty is fail-closed (no ports).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`

### NetworkCapabilities

```rust
pub struct NetworkCapabilities {
    pub mode: NetworkMode,
    pub domains: Vec<String>,
    pub tcp: Vec<TcpCapability>,
    pub allow_undeclared_public_redirects: bool,
    pub address_cidrs: Vec<String>,
    pub own_user_agent: Option<OwnUserAgent>,
}
```

`[capabilities.network]` — mode plus optional workerd host allowlist.

Defaults to deny with an empty domain list. Unknown keys are rejected.

**Fields**

- `mode`: Whether the guest may open outbound connections / isolate fetches.
- `domains`: Workerd-only: initial-request host allowlist for isolate egress.
  
  Entries are exact hosts or `*.` prefix wildcards; validated with IDNA
  ToASCII at [`PluginManifest::validate`](#pluginmanifestvalidate). Must be empty for
  `runtime = "native"` and non-empty for workerd + outbound.
- `tcp`: Raw TCP (`connect`) grants. Fetch allowlists do not imply these.
- `allow_undeclared_public_redirects`: When true, fetch redirects may target undeclared **public** hosts.
  
  Address-space policy still applies: loopback / RFC1918 / link-local /
  metadata never piggy-back on this flag.
- `address_cidrs`: Explicit CIDR grants beyond the public Internet (no blanket `private`).
- `own_user_agent`: Hosts that receive the plugin's own `User-Agent` instead of the host's.
  
  Every other request carries the host's honest agent
  ([`crate::host_user_agent`](egress.md#host_user_agent)). Declaring this table asks the operator
  for permission on the consent form, which shows the hosts and reason.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### OwnUserAgent

```rust
pub struct OwnUserAgent {
    pub hosts: Vec<String>,
    pub reason: String,
}
```

`[capabilities.network.own_user_agent]`: where a plugin keeps its own
`User-Agent`.

By default the host replaces every guest request's `User-Agent` with
`bookclerk/<version> (+https://bookclerk.app)`. A plugin that talks to a
store's app API, which answers only the store's own app, lists those hosts
here with a reason. The operator sees both on the consent form and may
refuse; refused or unlisted hosts get the host's agent.

**Fields**

- `hosts`: Exact hosts or `*.` wildcards (never `*`), IDNA-normalized at
  validate time. Between 1 and [`MAX_OWN_USER_AGENT_HOSTS`](#max_own_user_agent_hosts) entries.
- `reason`: One sentence for the operator on why these hosts need the plugin's own
  agent, such as the app API contract it follows. Non-empty, at most
  [`MAX_OWN_USER_AGENT_REASON_CHARS`](#max_own_user_agent_reason_chars) characters, no control characters.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BindingCapabilities

```rust
pub struct BindingCapabilities {
    pub config: bool,
    pub secrets: bool,
    pub plugin_kv: bool,
    pub work_fs: bool,
    pub oauth: bool,
    pub sockets: bool,
    pub webhooks: bool,
    pub databases: Vec<String>,
    pub buckets: Vec<String>,
    pub metrics_datasets: Vec<String>,
    pub host_env: Vec<String>,
    pub host_files: Vec<String>,
}
```

Host bindings a plugin declared, resolved from the v3 manifest tables.

Derived view produced by [`PluginManifest::bindings`](#pluginmanifestbindings); `[vars]`,
`[secrets]`, `[[kv_namespaces]]`, `[work_fs]`, `[oauth]`, and
`[[databases]]` each map onto one flag or list here so host code can gate
jail layout, consent, and env injection uniformly.

**Fields**

- `config`: Guest may read plugin config delivered by the host (`[vars]`).
- `secrets`: Guest may read sealed secrets / credentials via host bindings (`[secrets]`).
- `plugin_kv`: `[[kv_namespaces]]` is declared: the host grants one durable
  key/value namespace per row, served from the library database. This
  is a different capability from [`Self::databases`](#bindingcapabilities).
- `work_fs`: Guest may use host-mediated work filesystem (`[work_fs]`).
- `oauth`: Guest signs in through the browser (`[oauth]`): the host serves the
  sign-in page on the library's origin and forwards each request to the
  guest's `loginRequest`.
  
  It grants no listener: the guest's jail network need is the same as
  without it (see [`PluginManifest::jail_network_need`](#pluginmanifestjail_network_need)).
- `sockets`: Guest may open host-brokered WebSockets (`[sockets]`): the
  `Sockets` binding plus the `SocketHandler` entrypoint that receives
  pushed messages while the process sleeps. Every target must also pass
  the `[capabilities.network]` grant.
- `webhooks`: Host serves inbound webhooks for the plugin (`[[webhooks]]`): the
  `WEBHOOKS` binding that pulls stored deliveries, plus the optional
  `webhookHandler` entrypoint the host wakes after storing one.
- `databases`: Named plugin-owned database bindings (`[[databases]] binding = "DB"`).
- `buckets`: Named bucket bindings (`[[buckets]] binding = "FILES"`), in
  declaration order: each is a prefix of a storage destination the
  operator chooses on the consent form.
- `metrics_datasets`: Named metrics dataset bindings (`[[metrics.datasets]] binding =
  "DOWNLOADS"`), in declaration order.
- `host_env`: Host environment variables requested by `[capabilities.host_env]`,
  in declaration order.
- `host_files`: Host file paths requested by `[capabilities.host_files]`, in
  declaration order.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### DatabaseBindingManifest

```rust
pub struct DatabaseBindingManifest {
    pub binding: String,
}
```

One `[[databases]]` row — an isolated plugin-owned database binding.

Each name binds a database provisioned by the active database adapter —
separate from the Bookclerk library and from every other plugin. Names
must be `[A-Z][A-Z0-9_]*`, unique, and at most
[`MAX_DATABASE_BINDING_NAME_LEN`](#max_database_binding_name_len) chars; the operator consents to each
binding before enable.

**Fields**

- `binding`: Binding name exposed on `env` (Workers-style, e.g. `"DB"`).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BucketManifest

```rust
pub struct BucketManifest {
    pub binding: String,
}
```

One `[[buckets]]` row — a bucket binding, shaped after Workers' R2
binding.

The guest sees `env.<binding>` with `put`, `get`, `head`, `list` and
`delete` over the keys under one prefix of one storage destination. The
manifest only names the binding: the operator picks the destination and
the prefix when approving `bucket:<binding>`, and every call goes
through the host's storage backend for that destination. Names must be
`[A-Z][A-Z0-9_]*` and unique among the plugin's bindings.

**Fields**

- `binding`: Binding name exposed on `env` (Workers-style, e.g. `"FILES"`).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetricsManifest

```rust
pub struct MetricsManifest {
    pub datasets: Vec<MetricsDatasetManifest>,
}
```

Custom metrics (`[metrics]`): dataset bindings a plugin writes data
points through.

**Fields**

- `datasets`: `[[metrics.datasets]]` rows, in declaration order.

#### MetricsManifest::is_default

```rust
pub fn is_default(&self) -> bool
```

Whether nothing is declared.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetricsDatasetManifest

```rust
pub struct MetricsDatasetManifest {
    pub binding: String,
    pub dataset: String,
    pub blobs: Vec<String>,
    pub doubles: Vec<DatasetDoubleManifest>,
}
```

One `[[metrics.datasets]]` row: a binding with Workers Analytics
Engine's `writeDataPoint({ blobs, doubles, indexes })`, aggregated into
OTLP metrics.

Each double becomes a metric named `<dataset>.<name>`, with the blobs
as attributes named by `blobs`; a blob or double past the declared
names is called `blob<N>` or `double<N>` (counted from 1) and a double
past the declared ones is summed. The operator approves
`metrics:<binding>`, and the consent screen lists the blob names,
since their values leave the machine as attributes.

**Fields**

- `binding`: Binding name exposed on `env` (Workers-style, e.g. `"DOWNLOADS"`).
- `dataset`: Dataset name, the metric prefix: `[a-z][a-z0-9_]*`, at most
  [`MAX_DATASET_NAME_LEN`](#max_dataset_name_len) bytes, unique in the plugin.
- `blobs`: Attribute names of `blob1` onwards, at most [`MAX_DATASET_FIELDS`](#max_dataset_fields).
- `doubles`: What `double1` onwards mean, at most [`MAX_DATASET_FIELDS`](#max_dataset_fields).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DatasetDoubleManifest

```rust
pub struct DatasetDoubleManifest {
    pub name: String,
    pub aggregation: DatasetAggregation,
    pub unit: String,
}
```

One `[[metrics.datasets.doubles]]` row: the meaning of one double.

**Fields**

- `name`: Metric name suffix (`bytes` makes `<dataset>.bytes`):
  `[a-z][a-z0-9_]*`, at most [`MAX_DATASET_NAME_LEN`](#max_dataset_name_len) bytes.
- `aggregation`: How the values of one interval combine.
- `unit`: UCUM unit (`By`, `s`, `{download}`), at most
  [`MAX_DATASET_UNIT_LEN`](#max_dataset_unit_len) printable ASCII bytes; empty for none.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NamedBinding

```rust
pub struct NamedBinding {
    pub binding: String,
}
```

A named host binding (`[secrets]`, `[work_fs]`, `[oauth]`, `[[kv_namespaces]]`).

The `binding` key names the property on `env`; it defaults per table
(`SECRETS`, `WORK_FS`, `OAUTH`, `KV`) when omitted.

**Fields**

- `binding`: Binding name exposed on `env`; empty means the table default.

#### NamedBinding::name_or

```rust
pub fn name_or<'a>(&'a self, default: &'a str) -> &'a str
```

Resolves the binding name, falling back to `default`.

##### Returns

The author's `binding` when non-empty, else `default`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### KvNamespaceManifest

```rust
pub struct KvNamespaceManifest {
    pub binding: String,
    pub namespace: String,
    pub max_value_bytes: u32,
    pub max_keys: u32,
}
```

One `[[kv_namespaces]]` row — a durable key/value namespace the host
serves from the library database, scoped to this plugin.

The `binding` key names the property on `env` (default `KV`). The
`namespace` defaults to the binding name lowercased, so two rows are
distinct stores unless they name the same namespace on purpose. Values
live in the library: an instance moved to another host reads its own keys.

**Fields**

- `binding`: Binding name exposed on `env`; empty means `KV`.
- `namespace`: Namespace the binding is scoped to (`[a-z0-9][a-z0-9._-]*`); empty
  means the binding name lowercased.
- `max_value_bytes`: Largest value in bytes (default [`DEFAULT_KV_MAX_VALUE_BYTES`](#default_kv_max_value_bytes), at
  most [`MAX_KV_VALUE_BYTES`](#max_kv_value_bytes)).
- `max_keys`: Most live keys in the namespace (default [`DEFAULT_KV_MAX_KEYS`](#default_kv_max_keys), at
  most [`MAX_KV_KEYS`](#max_kv_keys)); a `put` past the cap fails with `forbidden`.

#### KvNamespaceManifest::name_or

```rust
pub fn name_or<'a>(&'a self, default: &'a str) -> &'a str
```

Resolves the binding name, falling back to `default`.

#### KvNamespaceManifest::binding_name

```rust
pub fn binding_name(&self) -> &str
```

Binding name on `env` (`KV` when omitted).

#### KvNamespaceManifest::namespace_name

```rust
pub fn namespace_name(&self) -> String
```

Namespace the binding is scoped to: the declared name, or the binding
name lowercased.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### TriggersManifest

```rust
pub struct TriggersManifest {
    pub crons: Vec<CronSchedule>,
    pub jobs: Vec<String>,
}
```

`[triggers]` — handlers on the default entrypoint the host invokes.

Mirrors `wrangler.jsonc` `triggers`: `crons` are Workers-style
`scheduled(controller)` triggers, and `jobs` are durable commands
(`job(controller)`). Event triggers live under `[[events.consumers]]`.

**Fields**

- `crons`: Five-field UTC cron schedules the default entrypoint's
  `scheduled(controller)` handles (`*/30 * * * *`). At most
  [`MAX_CRON_TRIGGERS`](#max_cron_triggers), no duplicates. Empty means no cron trigger.
- `jobs`: Command types the default entrypoint's `job(controller)` handles
  (snake_case, e.g. `stream_copy`). Empty means no job trigger.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### CapabilitiesManifest

```rust
pub struct CapabilitiesManifest {
    pub network: NetworkCapabilities,
    pub host_env: Option<HostEnvCapability>,
    pub host_files: Option<HostFilesCapability>,
    pub media_hosts: Option<MediaHostsCapability>,
}
```

Full `[capabilities]` table required on every manifest.

Only `network` remains here in v3 (consent has no Wrangler analogue);
bindings and triggers moved to top-level Wrangler-shaped tables.

**Fields**

- `network`: Network mode and optional workerd domain allowlist.
- `host_env`: Host environment variables the plugin asks to read
  (`[capabilities.host_env]`), delivered as [`HOST_ENV_BINDING`](#host_env_binding) once
  the operator approves them.
- `host_files`: Host files or folders the plugin asks to read
  (`[capabilities.host_files]`), delivered as [`HOST_FILES_BINDING`](#host_files_binding)
  once the operator approves them.
- `media_hosts`: Further hosts the plugin's cover, picture and sample addresses may
  name (`[capabilities.media_hosts]`), once the operator approves them.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### HostEnvCapability

```rust
pub struct HostEnvCapability {
    pub names: Vec<String>,
    pub reason: String,
}
```

`[capabilities.host_env]`: values the operator sets in the host's
environment for this plugin, such as the AWS SDK's `AWS_ACCESS_KEY_ID`.

The host reads only its own prefix: name `N` of plugin `id` comes from
`BOOKCLERK_PLUGIN_<ID>__N` ([`host_env_variable`](#host_env_variable)), never from `N` itself,
so nothing outside that prefix reaches a plugin. The consent form shows
every name, the variable it comes from and the reason; the operator
approves or clears each one. Approved variables that are set reach the
guest under the short name as the read-only [`HOST_ENV_BINDING`](#host_env_binding) binding
(never as process environment), and their values are registered for log
redaction.

**Fields**

- `names`: Exact variable names, `[A-Z_][A-Z0-9_]*`, between 1 and
  [`MAX_HOST_ENV_NAMES`](#max_host_env_names) unique entries of at most
  [`MAX_HOST_ENV_NAME_LEN`](#max_host_env_name_len) bytes, none under
  [`RESERVED_HOST_ENV_PREFIX`](#reserved_host_env_prefix).
- `reason`: One sentence for the operator on what the plugin reads them for.
  Non-empty, at most [`MAX_OWN_USER_AGENT_REASON_CHARS`](#max_own_user_agent_reason_chars) characters, no
  control characters.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### HostFilesCapability

```rust
pub struct HostFilesCapability {
    pub paths: Vec<String>,
    pub reason: String,
}
```

`[capabilities.host_files]`: files or folders on the host that a plugin
asks to read, such as `~/.aws` or `xdg-config/rclone`.

The consent form shows every path and the reason; the operator approves
or clears each one. The host reads approved paths itself when it opens
the guest and hands the contents over as the read-only
[`HOST_FILES_BINDING`](#host_files_binding) binding; the guest never gets a file handle.

**Fields**

- `paths`: Paths in one of the [`crate::HostPath`](host_paths.md#hostpath) forms, none inside a
  protected folder; between 1 and [`MAX_HOST_FILE_PATHS`](#max_host_file_paths) unique
  entries of at most [`MAX_HOST_FILE_PATH_LEN`](#max_host_file_path_len) bytes. A folder
  grants the regular files directly inside it, not its subfolders.
- `reason`: One sentence for the operator on what the plugin reads them for.
  Non-empty, at most [`MAX_OWN_USER_AGENT_REASON_CHARS`](#max_own_user_agent_reason_chars) characters, no
  control characters.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MediaHostsCapability

```rust
pub struct MediaHostsCapability {
    pub hosts: Vec<String>,
    pub reason: String,
}
```

`[capabilities.media_hosts]`: hosts beyond the plugin's own network grant
that serve the covers, pictures and samples its replies name.

The plugin itself never reaches these hosts. The host drops an address
that neither the network grant nor an approved entry here covers
([`crate::MediaAddresses`](media_address.md#mediaaddresses)), and the consent form shows every entry and
the reason; the operator approves or clears each one.

**Fields**

- `hosts`: Exact hosts or `*.` wildcards (never `*`), between 1 and
  [`MAX_MEDIA_HOSTS`](#max_media_hosts) unique entries.
- `reason`: One sentence for the operator on what the hosts serve. Non-empty, at
  most [`MAX_OWN_USER_AGENT_REASON_CHARS`](#max_own_user_agent_reason_chars) characters, no control
  characters.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### EventConsumer

```rust
pub struct EventConsumer {
    pub event_type: String,
    pub schema_versions: Vec<u32>,
    pub supports_suspend: bool,
    pub resource_class: String,
    pub filter: Option<Value>,
    pub max_retries: Option<u32>,
    pub message_retention_period: Option<u32>,
    pub required: bool,
    pub identity: Option<IdentityRequest>,
    pub reason: Option<String>,
    pub from: Vec<String>,
}
```

One `[[events.consumers]]` row — a durable domain-event trigger for the
default entrypoint's `event(batch)` handler.

**Fields**

- `event_type`: Versioned event type (`book_acquired`, …).
- `schema_versions`: Schema versions this guest can consume (default `[1]`).
- `supports_suspend`: Whether `EventResult::Suspended` is supported for this type.
- `resource_class`: Concurrency class copied onto deliveries (default `"network"`).
- `filter`: Optional host-owned payload object filter (top-level key equality).
- `max_retries`: Redelivery attempts before dead-lettering; `None` uses the host default.
- `message_retention_period`: Seconds a delivery may wait, due but never handed to the plugin, before
  the host expires it (Cloudflare Queues' message retention period).
  `None` uses the host default; the value is
  [`MIN_MESSAGE_RETENTION_SECS`](#min_message_retention_secs)`..=`[`MAX_MESSAGE_RETENTION_SECS`](#max_message_retention_secs).
- `required`: Whether the plugin cannot be enabled when an Administrator refuses
  the event's scope. Needs a [`Self::reason`](#eventconsumer).
- `identity`: Whether the plugin asks to learn who the event is about: the patron,
  the store account or the holder. Without it the host leaves those
  fields out.
- `reason`: Why the plugin wants the event, shown on the consent screen: one line
  of at most [`MAX_OWN_USER_AGENT_REASON_CHARS`](#max_own_user_agent_reason_chars) characters.
- `from`: Plugin keys (`platform:bookclerk/source-chirp`) to accept the event
  from; empty accepts any publisher. Only for events plugins publish.

#### EventConsumer::areas

```rust
pub fn areas(&self) -> Vec<ScopeArea>
```

The scopes a delivery of this row needs one of: one for a host event
or an unrestricted plugin event, one per publisher for `from`.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### EventProducer

```rust
pub struct EventProducer {
    pub event_type: String,
    pub binding: String,
    pub required: bool,
    pub reason: Option<String>,
}
```

One `[[events.producers]]` row — an event type the plugin may publish
through its `EVENTS` binding.

**Fields**

- `event_type`: Event type the plugin publishes (snake_case).
- `binding`: Publisher binding name on `env` (default `EVENTS`).
- `required`: Whether the plugin cannot be enabled when an Administrator refuses to
  let it publish the event. Needs a [`Self::reason`](#eventproducer).
- `reason`: Why the plugin publishes the event, shown on the consent screen: one
  line of at most [`MAX_OWN_USER_AGENT_REASON_CHARS`](#max_own_user_agent_reason_chars) characters.

#### EventProducer::scope

```rust
pub fn scope(&self) -> Scope
```

The scope to publish this row's event.

#### EventProducer::binding_name

```rust
pub fn binding_name(&self) -> &str
```

Resolves the publisher binding name (default [`DEFAULT_EVENTS_BINDING`](#default_events_binding)).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### EventsManifest

```rust
pub struct EventsManifest {
    pub consumers: Vec<EventConsumer>,
    pub producers: Vec<EventProducer>,
}
```

`[events]` — consumers (triggers) and producers (publish grants).

**Fields**

- `consumers`: Event types delivered to the default entrypoint's `event(batch)`.
- `producers`: Event types the plugin may publish.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### QueuesManifest

```rust
pub struct QueuesManifest {
    pub producers: Vec<QueueProducer>,
    pub consumers: Vec<QueueConsumer>,
}
```

`[queues]` — Workers Queues producers (send bindings) and consumers
(`queue(batch)` triggers).

**Fields**

- `producers`: Queues the plugin may send to, one `env.<BINDING>` each.
- `consumers`: Queues delivered to the default entrypoint's `queue(batch)`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### QueueProducer

```rust
pub struct QueueProducer {
    pub queue: String,
    pub binding: String,
}
```

One `[[queues.producers]]` row — a queue the plugin may send to through
the named `env` binding.

**Fields**

- `queue`: Queue name (`[a-z0-9][a-z0-9._-]*`; `core.` and `node.` are reserved).
- `binding`: Binding name on `env` (`[A-Z][A-Z0-9_]*`); required, as in Wrangler.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### QueueConsumer

```rust
pub struct QueueConsumer {
    pub queue: String,
    pub max_batch_size: u32,
    pub max_batch_timeout: u32,
    pub max_retries: u32,
    pub dead_letter_queue: Option<String>,
    pub retry_delay: u32,
    pub max_concurrency: Option<u32>,
    pub message_retention_period: Option<u32>,
}
```

One `[[queues.consumers]]` row — a durable queue trigger for the default
entrypoint's `queue(batch)` handler.

**Fields**

- `queue`: Queue name to consume.
- `max_batch_size`: Most messages in one `queue(batch)` call (default
  [`DEFAULT_QUEUE_MAX_BATCH_SIZE`](#default_queue_max_batch_size), at most [`MAX_QUEUE_BATCH_SIZE`](#max_queue_batch_size)).
- `max_batch_timeout`: Longest wait, in seconds, to fill a batch (default
  [`DEFAULT_QUEUE_MAX_BATCH_TIMEOUT_SECS`](#default_queue_max_batch_timeout_secs)).
- `max_retries`: Redeliveries before a message is dead-lettered (default
  [`DEFAULT_QUEUE_MAX_RETRIES`](#default_queue_max_retries)).
- `dead_letter_queue`: Queue that receives messages after `max_retries` is exhausted.
- `retry_delay`: Seconds a retried message waits before redelivery (default `0`).
- `max_concurrency`: Most concurrent `queue(batch)` invocations across the library; `None`
  lets the host choose.
- `message_retention_period`: Seconds a message may wait, due but never handed to the plugin, before
  the host expires it. `None` uses the host default; the value is
  [`MIN_MESSAGE_RETENTION_SECS`](#min_message_retention_secs)`..=`[`MAX_MESSAGE_RETENTION_SECS`](#max_message_retention_secs).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WorkerdRuntimeManifest

```rust
pub struct WorkerdRuntimeManifest {
    pub compatibility_date: String,
    pub compatibility_flags: Vec<String>,
    pub main_module: String,
    pub modules_dir: String,
    pub entrypoint: String,
    pub limits: WorkerdLimits,
}
```

`[workerd]` — WorkerCode-equivalent isolate configuration.

Required when [`PluginRuntimeKind::Workerd`](#pluginruntimekind). Maps closely to Cloudflare
Worker module config consumed by `bookclerk-workerd`.

**Fields**

- `compatibility_date`: Cloudflare compatibility date (`YYYY-MM-DD`). A date newer than the pin
  ([`crate::WORKERD_PIN_COMPAT_DATE`](workerd_contract.md#workerd_pin_compat_date)) warns and loads at that pin.
- `compatibility_flags`: Author compatibility flags. Only the Python pair is allowed, and only
  when the guest has a Python module. See
  [`crate::PYTHON_COMPATIBILITY_FLAGS`](workerd_contract.md#python_compatibility_flags).
- `main_module`: Entrypoint module filename relative to the modules tree (e.g. `index.js`).
- `modules_dir`: Directory containing worker modules (default `"modules"`).
- `entrypoint`: Named export used as the Worker entrypoint (default `"default"`).
- `limits`: Optional CPU / subrequest budgets (host-clamped; see [`WorkerdLimits`](#workerdlimits)).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WorkerdLimits

```rust
pub struct WorkerdLimits {
    pub cpu_ms: Option<u32>,
    pub subrequests: Option<u32>,
}
```

Optional workerd resource limits under `[workerd.limits]`.

Local workerd does **not** Cap'n Proto-emit `cpuMs` / `subRequests`. Bookclerk
clamps these values, injects `subrequests` into egress policy JSON via
[`crate::EgressPolicy::from_manifest`](egress.md#egresspolicyfrom_manifest), and maps `cpu_ms` onto jail Spec CPU
rate (plus memory/process ceilings) for OS enforcement.

**Fields**

- `cpu_ms`: Soft CPU budget in milliseconds (unset/`0` → [`Self::DEFAULT_CPU_MS`](#workerdlimitsdefault_cpu_ms),
  then clamped to [`Self::MAX_CPU_MS`](#workerdlimitsmax_cpu_ms)).
- `subrequests`: Soft outbound fetch budget (unset/`0` → [`Self::DEFAULT_SUBREQUESTS`](#workerdlimitsdefault_subrequests),
  then clamped to [`Self::MAX_SUBREQUESTS`](#workerdlimitsmax_subrequests)). Injected into
  `EGRESS_POLICY.subrequests` for workerd guests.

#### WorkerdLimits::DEFAULT_CPU_MS

```rust
pub const DEFAULT_CPU_MS: u32 = 30_000
```

Default CPU budget when unset or `0` (matches Echo examples): 30_000 ms.

#### WorkerdLimits::DEFAULT_SUBREQUESTS

```rust
pub const DEFAULT_SUBREQUESTS: u32 = 50
```

Default outbound fetch budget when unset or `0` (matches Echo examples): 50.

#### WorkerdLimits::MAX_CPU_MS

```rust
pub const MAX_CPU_MS: u32 = 120_000
```

Hard host cap for CPU budget (ms): 120_000.

#### WorkerdLimits::MAX_SUBREQUESTS

```rust
pub const MAX_SUBREQUESTS: u32 = 1_000
```

Hard host cap for outbound fetch budget: 1_000.

#### WorkerdLimits::effective

```rust
pub fn effective(&self) -> EffectiveWorkerdLimits
```

Resolves concrete limits: unset/`0` → defaults, then clamp to hard caps.

##### Returns

[`EffectiveWorkerdLimits`](#effectiveworkerdlimits) with `cpu_ms` and `subrequests` in range
`[default, max]` (or exactly the author value when already in range).

#### WorkerdLimits::clamp

```rust
pub fn clamp(&self) -> EffectiveWorkerdLimits
```

Alias for [`Self::effective`](#workerdlimitseffective).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### EffectiveWorkerdLimits

```rust
pub struct EffectiveWorkerdLimits {
    pub cpu_ms: u32,
    pub subrequests: u32,
}
```

Concrete limits after applying host defaults and hard caps.

Produced by [`WorkerdLimits::effective`](#workerdlimitseffective).

**Fields**

- `cpu_ms`: Effective CPU budget in milliseconds.
- `subrequests`: Effective outbound fetch / subrequest budget.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### ModuleSpec

```rust
pub struct ModuleSpec {
    pub name: String,
    pub path: String,
    pub module_type: String,
}
```

One module entry in `[[modules]]` (workerd script packages).

Used for packaging, Python detection ([`crate::manifest_needs_python`](egress.md#manifest_needs_python)),
and documenting the isolate module graph alongside `[workerd].main_module`.

**Fields**

- `name`: Module name as known to the isolate (often matches the filename).
- `path`: Path relative to the plugin package root (or modules dir).
  
  When omitted or empty, [`Self::name`](#modulespec) is the source file in the modules
  directory. An explicit path is the only load-set key.
- `module_type`: Module type string (TOML key `type`; default `"js"`). Use `"python"`
  for Pyodide modules.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PluginManifest

```rust
pub struct PluginManifest {
    pub api_version: u32,
    pub id: String,
    pub name: Option<String>,
    pub description: Option<String>,
    pub version: Option<String>,
    pub logo: Option<String>,
    pub runtime: PluginRuntimeKind,
    pub command: Option<PathBuf>,
    pub args: Vec<String>,
    pub entrypoints: Vec<Entrypoint>,
    pub workerd: Option<WorkerdRuntimeManifest>,
    pub modules: Vec<ModuleSpec>,
    pub triggers: TriggersManifest,
    pub events: EventsManifest,
    pub bindings: BindingsManifest,
    pub databases: Vec<DatabaseBindingManifest>,
    pub vars: Option<BTreeMap<String, Value>>,
    pub settings: Vec<SettingSpec>,
    pub secrets: Option<NamedBinding>,
    pub kv_namespaces: Vec<KvNamespaceManifest>,
    pub buckets: Vec<BucketManifest>,
    pub queues: QueuesManifest,
    pub link_codes: Option<LinkCodesManifest>,
    pub work_fs: Option<NamedBinding>,
    pub oauth: Option<NamedBinding>,
    pub sockets: Option<NamedBinding>,
    pub webhooks: Vec<WebhookManifest>,
    pub credentials: Option<CredentialSharing>,
    pub media: Option<MediaManifest>,
    pub source_ids: Option<SourceIdsManifest>,
    pub acquire: Option<AcquireManifest>,
    pub account_permissions: Vec<AccountPermissionManifest>,
    pub metadata_files: Option<MetadataFilesManifest>,
    pub metadata: Option<MetadataManifest>,
    pub notifier: Option<NotifierManifest>,
    pub notifications: NotificationsManifest,
    pub ingress: Option<IngressManifest>,
    pub provisioning: Option<ProvisioningManifest>,
    pub metrics: MetricsManifest,
    pub observability: Option<ObservabilityManifest>,
    pub ai: AiManifest,
    pub theme: Option<ThemeManifest>,
    pub capabilities: CapabilitiesManifest,
    pub cli: Option<CliSchema>,
    pub oidc: OidcManifest,
}
```

On-disk plugin descriptor (`plugin.toml`, `api_version = 3`).

Root table for install / discovery, shaped after `wrangler.jsonc`: the
plugin exports named [`Entrypoint`](../bookclerk_plugin_abi_wire/generated.md#entrypoint)s, declares triggers for its default
entrypoint (`[triggers]`, `[[events.consumers]]`), and lists the host
bindings it expects on `env` (`[vars]`, `[secrets]`, `[[kv_namespaces]]`,
`[work_fs]`, `[oauth]`, `[[databases]]`, `[[events.producers]]`). Parse
with [`Self::parse`](#pluginmanifestparse) (deserialize + [`Self::validate`](#pluginmanifestvalidate)). Unknown keys are
rejected.

#### Validation highlights

- `api_version` must equal [`bookclerk_plugin_abi::PRODUCT_API_VERSION`](../bookclerk_plugin_abi/README.md#product_api_version)
- `id` must pass [`crate::validate_plugin_id`](id.md#validate_plugin_id)
- at least one entrypoint or trigger must be declared
- native requires `command`; workerd requires `[workerd]` with date + main
- `domains` forbidden on native (use `tcp` for mediated sockets); required for workerd + outbound
- optional `logo` must pass [`crate::validate_logo`](logo.md#validate_logo)
- optional `description` must pass [`crate::validate_description`](description.md#validate_description)

**Fields**

- `api_version`: ABI / schema version. Must equal [`bookclerk_plugin_abi::PRODUCT_API_VERSION`](../bookclerk_plugin_abi/README.md#product_api_version).
- `id`: Display / CLI alias (`[a-z0-9_]{2,32}` grammar). Not a privilege.
- `name`: Optional human-readable display name for Settings / Accounts UI.
- `description`: One plain sentence saying what the plugin is for, shown under its name
  in Settings. Validated by [`crate::validate_description`](description.md#validate_description) when present.
- `version`: Package version. Required for enrollment and `bookclerk plugin check`
  and must be semver: the host pins the `[[settings]]` schema with it
  (see [`Self::package_version`](#pluginmanifestpackage_version)).
- `logo`: Settings / UI logo: `https://…` URL or relative image path under the
  plugin root. Validated by [`crate::validate_logo`](logo.md#validate_logo) when present.
- `runtime`: Guest runtime (`native` default, or `workerd`). Selects the backend
  behind `bookclerk-workerd`; it does not change the ABI.
- `command`: Native executable path relative to the install root (required when
  `runtime = "native"`).
- `args`: Extra argv passed after `command` for native guests.
- `entrypoints`: Named entrypoints this plugin exports (`["storefront", "cli"]`).
- `workerd`: Workerd isolate config (required when `runtime = "workerd"`).
- `modules`: Optional module list for workerd packages (`[[modules]]`).
- `triggers`: Default-entrypoint triggers other than events (`[triggers]`).
- `events`: Event consumers (triggers) and producers (publish grants).
- `bindings`: What the plugin looks up and changes for patrons (`[bindings]`).
- `databases`: Isolated plugin-owned database bindings (`[[databases]]`).
- `vars`: Operator config binding (`[vars]`). Declares that the guest receives
  `CONFIG`; an empty table is the usual form. Values come from
  `[[settings]]` defaults and the plugin instance document.
- `settings`: Operator settings schema (`[[settings]]`): the keys an instance
  document may set, their types, enum values, and defaults. Non-secret
  entries need `[vars]`; `type = "secret"` entries need `[secrets]`.
- `secrets`: Sealed secrets binding (`[secrets]`).
- `kv_namespaces`: Per-plugin key/value storage bindings (`[[kv_namespaces]]`).
  
  Durable `env.<BINDING>` (default `KV`) served from the library
  database, distinct from [`Self::databases`]: a Workers `KVNamespace`
  surface (`get` / `put` / `delete` / `list`, expiration, metadata) that
  follows the instance across hosts.
- `buckets`: Bucket bindings (`[[buckets]]`): `env.<BINDING>` reads and writes
  the objects under one prefix of a storage destination the operator
  chooses, the way a Worker uses an R2 bucket.
- `queues`: Workers Queues (`[queues]` with `[[queues.producers]]` /
  `[[queues.consumers]]`): send bindings and `queue(batch)` triggers on
  the host outbox. The domain-event bus (`[events]`) is the host's own
  `core.events` queue; `[queues]` names plugin-owned queues.
- `link_codes`: Codes made in the web app that link an account elsewhere to a patron
  or connect something for the whole library (`[link_codes]`); see
  [`crate::LinkCodesManifest`](link_codes.md#linkcodesmanifest).
- `work_fs`: Work filesystem binding (`[work_fs]`), for native plugins only.
  
  Says the guest keeps files in its jail's own folders; the host hands
  out no store for it, so a workerd plugin that declares it is refused.
- `oauth`: Browser sign-in binding (`[oauth]`): the host serves the sign-in and
  forwards it to the guest's `loginRequest`; it grants no listener.
- `sockets`: Host-brokered WebSocket binding (`[sockets]`, default `SOCKETS`).
  
  The host holds each socket the guest opens, answers declared
  heartbeats itself, and wakes the guest's `SocketHandler` only when a
  real message arrives, so the guest process may sleep in between. Needs
  `[capabilities.network] mode = "outbound"`; every URL must also pass
  the network grant.
- `webhooks`: Inbound webhooks the host serves for each instance (`[[webhooks]]`);
  see [`crate::webhooks`](webhooks.md). Declaring any grants the fixed
  [`crate::WEBHOOKS_BINDING`](webhooks.md#webhooks_binding) binding.
- `credentials`: How the store accounts this storefront connects may be shared
  between Bookclerk instances (`credentials`); see
  [`CredentialSharing`](#credentialsharing) and [`Self::credential_sharing`](#pluginmanifestcredential_sharing). Only a
  plugin with the `storefront` entrypoint may set it.
- `media`: Media the plugin works with (`[media]`): required for plugins that
  export the `storefront` or `metadata` entrypoint and forbidden for
  every other plugin. `describe()` must return the same lists; see
  [`MediaManifest`](#mediamanifest).
- `source_ids`: Sources whose own ids the plugin reports (`[source_ids]`): optional,
  for plugins that export the `storefront`, `metadata` or
  `metadataFiles` entrypoint; see [`SourceIdsManifest`](#sourceidsmanifest).
- `acquire`: How fast the host may download from one store account (`[acquire]`):
  optional, storefronts only; see [`AcquireManifest`](#acquiremanifest).
- `account_permissions`: Outside services an account's owner may be asked to allow
  (`[[account_permissions]]`): optional, storefronts only; see
  [`crate::account_permissions`](account_permissions.md).
- `metadata_files`: Metadata file dialects (`[metadata_files]`): required for plugins
  that export the `metadataFiles` entrypoint and forbidden for every
  other plugin; see [`MetadataFilesManifest`](#metadatafilesmanifest).
- `metadata`: How a metadata provider's calls reach its service (`[metadata]`):
  optional, metadata providers only; see [`MetadataManifest`](#metadatamanifest).
- `notifier`: What a notifier carries (`[notifier]`): required for plugins that
  export the `notifier` entrypoint and forbidden for every other
  plugin; see [`NotifierManifest`](#notifiermanifest).
- `notifications`: Notification types the plugin raises through `NOTIFY`
  (`[[notifications.types]]`).
- `ingress`: How the plugin serves the library publicly (`[ingress]`): required
  for plugins that export the `ingress` entrypoint and forbidden for
  every other plugin; see [`IngressManifest`](#ingressmanifest).
- `provisioning`: The guided setup the plugin offers (`[provisioning]`): required for
  plugins that export the `provisioning` entrypoint and forbidden for
  every other plugin; see [`ProvisioningManifest`](#provisioningmanifest).
- `metrics`: Custom metrics dataset bindings (`[[metrics.datasets]]`):
  `env.<BINDING>.writeDataPoint(...)`, as Workers Analytics Engine.
- `observability`: What an observability destination carries (`[observability]`):
  required for plugins that export the `observabilityDestination`
  entrypoint and forbidden for every other plugin; see
  [`ObservabilityManifest`](#observabilitymanifest).
- `ai`: Model tasks the plugin serves and calls (`[ai]`); see
  [`AiManifest`](#aimanifest).
- `theme`: The theme the package holds (`[theme]`): required when
  `runtime = "data"` and forbidden otherwise; see [`ThemeManifest`](#thememanifest).
- `capabilities`: Declared network capability (consent has no Wrangler analogue).
- `cli`: Optional CLI schema advertised to `bookclerk plugins <id>` (from
  `bookclerk-plugin-abi::CliSchema`). Requires the `Cli` entrypoint.
- `oidc`: Optional Bookclerk-as-IdP client templates (`[[oidc.clients]]`).

#### PluginManifest::requires_every_scope

```rust
pub fn requires_every_scope(&self) -> bool
```

Whether the manifest asks for more than one thing in `[events]` and
`[bindings]` and says it cannot run without any of them, which leaves an Administrator
nothing to turn down. `bookclerk-plugin check` warns about it.

#### PluginManifest::scope_requests

```rust
pub fn scope_requests(&self) -> Vec<ScopeRequest>
```

Every scope the manifest's rows ask for, in scope order.

#### PluginManifest::media_support

```rust
pub fn media_support(&self) -> MediaSupport
```

The declared `[media]` in its wire shape; empty lists when the table
is left out (only valid for plugins that are neither storefronts
nor metadata providers).

#### PluginManifest::credential_sharing

```rust
pub fn credential_sharing(&self) -> CredentialSharing
```

How this plugin's store credentials may be shared between
instances: the declared `credentials`, or
[`CredentialSharing::SingleKeeper`](#credentialsharing) when it is left out.

#### PluginManifest::declares_python

```rust
pub fn declares_python(&self) -> bool
```

True when the manifest itself declares a Python workerd guest.

Python means any of: `main_module` ending in `.py`, or a `[[modules]]`
row with `type = "python"` or a `.py` load-set key. An explicit `path`
is that key; `name` is the key only when `path` is omitted. Compatibility
flags are not evidence. A `.py` file that exists only on disk is not a
declaration: check and materialize reject it.

##### Returns

`true` when Python flags are required and Pyodide consent hosts apply
for outbound guests.

#### PluginManifest::unimplemented_surface

```rust
pub fn unimplemented_surface(&self) -> Option<String>
```

Spawn/load error when the manifest declares a surface the host cannot
run yet.

Every manifest surface is implemented today (`[[kv_namespaces]]` and
`[queues]` included); the hook stays so a future declared-but-unbuilt
table can refuse load with "not implemented yet" without touching the
spawn sites.

##### Returns

The first unimplemented surface, or `None` when load may continue.

#### PluginManifest::settings_schema

```rust
pub fn settings_schema(&self) -> SettingsSchema
```

Operator settings schema declared by `[[settings]]`.

##### Returns

The declared entries in order; empty when the plugin takes no
operator settings.

#### PluginManifest::config_options

```rust
pub fn config_options(&self) -> Vec<ConfigOption>
```

`describe().configOptions` derived from `[[settings]]`.

A guest whose `describe()` returns a non-empty list must return this
list; an empty list means "use the manifest".

#### PluginManifest::bindings

```rust
pub fn bindings(&self) -> BindingCapabilities
```

Resolves the declared host bindings into one flat view.

##### Returns

[`BindingCapabilities`](#bindingcapabilities) with one flag per named-binding table and the
`[[databases]]` binding names in declaration order.

#### PluginManifest::has_entrypoint

```rust
pub fn has_entrypoint(&self, entrypoint: Entrypoint) -> bool
```

True when the plugin exports `entrypoint`.

#### PluginManifest::consumes_events

```rust
pub fn consumes_events(&self) -> bool
```

True when the default entrypoint has an `event(batch)` trigger.

#### PluginManifest::runs_jobs

```rust
pub fn runs_jobs(&self) -> bool
```

True when the default entrypoint has a `job(controller)` trigger.

#### PluginManifest::runs_crons

```rust
pub fn runs_crons(&self) -> bool
```

True when the default entrypoint has a `scheduled(controller)`
trigger (`[triggers] crons`).

#### PluginManifest::has_registry_entrypoint

```rust
pub fn has_registry_entrypoint(&self) -> bool
```

True when the plugin declares one of the [`REGISTRY_ENTRYPOINTS`](#registry_entrypoints).

#### PluginManifest::produces_events

```rust
pub fn produces_events(&self) -> bool
```

True when the plugin declares any publishable event type.

#### PluginManifest::consumes_queues

```rust
pub fn consumes_queues(&self) -> bool
```

True when the default entrypoint has a `queue(batch)` trigger.

#### PluginManifest::produces_queues

```rust
pub fn produces_queues(&self) -> bool
```

True when the plugin declares any queue send binding.

#### PluginManifest::queue_consumer_names

```rust
pub fn queue_consumer_names(&self) -> Vec<String>
```

Queue names the default entrypoint consumes (`[[queues.consumers]]`).

#### PluginManifest::queue_producer_names

```rust
pub fn queue_producer_names(&self) -> Vec<String>
```

Queue names this plugin may send to (`[[queues.producers]]`),
deduplicated in declaration order.

#### PluginManifest::families

```rust
pub fn families(&self) -> Vec<PluginFamily>
```

Handler families this plugin belongs to, in
[`PluginFamily::ALL`](#pluginfamilyall) priority order.

A plugin joins the `Source` / `Output` / `Database` / `Ingress` families through
the matching named entrypoint and the `Integration` family through
event consumers, queue consumers, crons, `RemoteLibrary`, `Cli`,
`Oidc`, `Metadata`, `Covers`, `MetadataFiles`, `Notifier`, `Ai` or
`ObservabilityDestination`.

Job triggers make a plugin an integration only when it has no
`storefront`, `storage`, `databaseAdapter` or `ingress` entrypoint. Beside one of
those, jobs run on that entrypoint's session (the host's `stream_copy`
job runs on the storage guest's destination session), so the plugin
stays in that one family and a deployment registers it there instead
of as an integration.

##### Returns

Deduplicated families; never empty for a validated manifest.

#### PluginManifest::primary_family

```rust
pub fn primary_family(&self) -> PluginFamily
```

Primary handler family: the first of [`Self::families`](#pluginmanifestfamilies).

Picks the `config.toml` settings prefix (`database.*` > `sources.*` >
`output.*` > `ingress.*` > `integrations.*`) and the API grouping.

##### Returns

The highest-priority family; `Integration` for a manifest with no
entrypoint (only reachable before validation).

#### PluginManifest::producer_types

```rust
pub fn producer_types(&self) -> Vec<String>
```

Event types this plugin may publish (from `[[events.producers]]`).

#### PluginManifest::capabilities

```rust
pub fn capabilities(&self) -> PluginCapabilities
```

Typed capability declaration this manifest implies.

Guests return exactly this value from `describe()` so the host's
widening check (manifest vs describe vs grant) is a plain equality
comparison. Native Rust guests typically call it on the manifest
embedded with `include_str!("../plugin.toml")`.

##### Returns

Entrypoints, event consumers/producers, job types, database binding
names, and named binding names (`CONFIG`, `SECRETS`, `WORK_FS`,
`OAUTH`, KV, event, and queue bindings) in manifest order.

#### PluginManifest::binding_names

```rust
pub fn binding_names(&self) -> Vec<String>
```

Names of the non-database bindings this manifest exposes on `env`.

##### Returns

`CONFIG` (when `[vars]` is present), the resolved `[secrets]`,
`[work_fs]`, `[oauth]`, `[sockets]` names, `WEBHOOKS` (with `[[webhooks]]`),
every `[[kv_namespaces]]` binding, every `[[buckets]]` binding,
every `[[metrics.datasets]]` binding, every distinct `[[events.producers]]` binding, and every
`[[queues.producers]]` binding, in that order.

#### PluginManifest::consent_domains

```rust
pub fn consent_domains(&self) -> Vec<String>
```

Returns domains for workerd network consent UI.

IDNA-normalizes author domains and includes Pyodide CDN hosts when this
is a Python + outbound guest. On normalization failure, falls back to
filtering author domains individually (invalid entries dropped).

##### Returns

Deduplicated host patterns suitable for operator consent display.

#### PluginManifest::logo_kind

```rust
pub fn logo_kind(&self) -> Result<Option<LogoKind>>
```

Classifies the optional `logo` field after validation.

##### Returns

`Ok(None)` when `logo` is unset; `Ok(Some(kind))` when valid.

##### Errors

Returns [`Error`](error.md#error) from [`crate::validate_logo`](logo.md#validate_logo) when `logo` is set but
invalid.

#### PluginManifest::parse

```rust
pub fn parse(text: &str) -> Result<Self>
```

Parses and validates a `plugin.toml` document.

Deserializes with `toml::from_str` then runs [`Self::validate`](#pluginmanifestvalidate).

##### Arguments

* `text` - Full UTF-8 contents of `plugin.toml`.

##### Returns

A semantically validated [`PluginManifest`](#pluginmanifest).

##### Errors

Returns [`Error::TomlDe`](error.md#error) on malformed TOML, or [`Error::Message`](error.md#error) from
[`Self::validate`](#pluginmanifestvalidate).

##### Examples

```rust
use bookclerk_plugin_manifest::PluginManifest;

let m = PluginManifest::parse(r#"
api_version = 3
id = "echo"
runtime = "native"
command = "./echo"
entrypoints = ["cli"]

[capabilities.network]
mode = "deny"
"#).unwrap();
assert_eq!(m.id, "echo");
```

#### PluginManifest::package_version

```rust
pub fn package_version(&self) -> Result<String>
```

Runs semantic validation after deserialize.

The declared `version`, validated as a semantic version.

Enrollment pins the settings schema under this version and refuses a
plugin whose version is older than the pin, so the field is required
even though the parser accepts its absence.

##### Errors

Returns [`Error::Message`](error.md#error) when `version` is missing or not semver.

#### PluginManifest::runs_guest

```rust
pub fn runs_guest(&self) -> bool
```

Whether the package has code the host starts. A theme has none: it is
never spawned, enrolled, deployed or asked for consent.

#### PluginManifest::reaches_network

```rust
pub fn reaches_network(&self) -> bool
```

Whether the plugin can reach any network: an outbound mode, a fetch
or TCP grant, or a setting whose value names a destination.

#### PluginManifest::provision_outputs

```rust
pub fn provision_outputs(&self) -> Option<ProvisionOutputs>
```

The keys the plugin's guided setup may write, split into settings
and secrets; `None` without `[provisioning]`.

#### PluginManifest::calls_ai_task

```rust
pub fn calls_ai_task(&self, task: AiTask) -> bool
```

Whether the plugin may run models of `task` through its `AI`
binding (`[ai].calls`).

##### Arguments

* `task` - The task of the model a run names.

##### Returns

True when the manifest declares the task.

#### PluginManifest::notification_hosts_requested

```rust
pub fn notification_hosts_requested(&self) -> Vec<String>
```

Notification hosts a plugin that is not a notifier asks to reach.

Nothing technical stops a plugin with a network grant from posting
to a chat service itself, so the author check warns and the
consent screen says the plugin can send messages outside Bookclerk.

##### Returns

The declared domains and TCP grants (`host:port`) that reach a
[`KNOWN_NOTIFICATION_HOSTS`](#known_notification_hosts) entry or an SMTP port, in declaration
order; empty for a notifier.

#### PluginManifest::validate

```rust
pub fn validate(&self) -> Result<()>
```

Checks id grammar, `api_version`, logo, description, runtime-specific
required fields, and network domain rules (native forbid / workerd outbound
require / IDNA).

##### Returns

`Ok(())` when all rules pass.

##### Errors

Returns [`Error::Message`](error.md#error) describing the first failed rule.

#### PluginManifest::spawn_command

```rust
pub fn spawn_command(&self) -> Option<&PathBuf>
```

Resolves the process path to spawn for this guest.

##### Returns

`Some(command)` for native guests; `None` for workerd (the host
resolves the `bookclerk-workerd` helper beside itself) and for
packages with no guest.

#### PluginManifest::jail_network_need

```rust
pub fn jail_network_need(&self) -> JailNetworkNeed
```

Maps the manifest's runtime and network mode to an OS jail network need.

Native-behind-workerd guests are nested under `NetPolicy::Deny`; they
must use the SDK socket capability, not ambient `AF_INET`. Direct-native
diagnostics still map `mode = "outbound"` to
[`JailNetworkNeed::Outbound`](#jailnetworkneed). Fetch hostname allowlists (`domains`)
remain workerd-only. `[oauth]` changes nothing here: browser sign-in is
served by the host and handed to the guest's `loginRequest`, so no guest
binds a listener. A workerd guest reports [`JailNetworkNeed::None`]: its
egress leaves as tunnels the host checks, so its jail needs no IP reach.

##### Returns

The jail network need the host should apply when spawning the guest.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ThemeManifest

```rust
pub struct ThemeManifest {
    pub file: String,
}
```

`[theme]`: where a theme package keeps its theme.

The document's own rules are in the `bookclerk-theme` crate; this table
only says which file it is.

**Fields**

- `file`: The theme document: a relative path of plain segments ending in
  `.json`.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### OidcManifest

```rust
pub struct OidcManifest {
    pub clients: Vec<OidcClientToml>,
}
```

`[[oidc.clients]]` install-time OIDC AS templates.

**Fields**

- `clients`: Client templates materialized when this plugin is installed.

#### OidcManifest::is_empty

```rust
pub fn is_empty(&self) -> bool
```

True when no clients are declared.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### OidcClientToml

```rust
pub struct OidcClientToml {
    pub client_id: String,
    pub display_name: String,
    pub callback_path: String,
    pub public_client: bool,
    pub default_scopes: Vec<String>,
    pub issue_refresh_token: bool,
    pub origin_config_key: String,
}
```

One `[[oidc.clients]]` row (snake_case TOML).

**Fields**

- `client_id`: OAuth `client_id`.
- `display_name`: Operator-facing card title.
- `callback_path`: Path appended to the plugin origin.
- `public_client`: Public PKCE when true (default).
- `default_scopes`: Scopes for first materialization.
- `issue_refresh_token`: Whether new rows may issue refresh tokens (default true).
- `origin_config_key`: Dotted config key for the player origin.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Enums

### PluginFamily

```rust
pub enum PluginFamily {
    Source,
    Integration,
    Output,
    Database,
    Ingress,
    Theme,
}
```

Handler family — how the daemon, CLI, and UI group plugins and which
`config.toml` prefix holds their settings.

Derived from the exported [`Entrypoint`](../bookclerk_plugin_abi_wire/generated.md#entrypoint)s and declared triggers (see
[`PluginManifest::families`](#pluginmanifestfamilies)); never written to `plugin.toml`. Wire values
are lowercase (`source`, `integration`, `output`, `database`, `ingress`,
`theme`).

**Variants**

- `Source`: Storefront / library source (`Storefront` entrypoint).
- `Integration`: Event consumer, job runner, remote library, CLI, OIDC bridge,
  metadata provider, media downloader, metadata file dialects,
  notifier, model plugin, or observability destination.
- `Output`: Destination / output backend (`Storage` entrypoint).
- `Database`: Library database backend (`DatabaseAdapter` entrypoint).
- `Ingress`: Public address provider (`Ingress` entrypoint): a relay or a
  dynamic DNS name for the library.
- `Theme`: A look for the web app and email (`[theme]`, `runtime = "data"`):
  files the host reads, with no guest to run.

#### PluginFamily::ALL

```rust
pub const ALL: [Self; 6] = _
```

Every family in settings-prefix priority order.

#### PluginFamily::as_str

```rust
pub fn as_str(self) -> &'static str
```

Returns the lowercase wire name used in API paths and config prefixes.

##### Returns

One of `"source"`, `"integration"`, `"output"`, `"database"`,
`"ingress"`, or `"theme"`.

#### PluginFamily::parse

```rust
pub fn parse(name: &str) -> Option<Self>
```

Parses a wire name produced by [`Self::as_str`](#pluginfamilyas_str).

##### Returns

`Some(family)` for a known name; `None` otherwise.

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`

### PluginRuntimeKind

```rust
pub enum PluginRuntimeKind {
    Native,
    Workerd,
    Data,
}
```

Guest runtime selection (`runtime` key in `plugin.toml`).

Defaults to [`PluginRuntimeKind::Native`](#pluginruntimekind) when omitted.

**Variants**

- `Native`: OS binary speaking the Workers RPC ABI, spawned through `bookclerk-jail`.
  
  Requires a non-empty `command`. Must not declare
  `capabilities.network.domains` (fetch allowlists are workerd-only).
  Raw TCP uses `capabilities.network.tcp` via the Bookclerk socket
  capability; ambient `AF_INET` is not a grant.
- `Workerd`: Author modules loaded by first-party `bookclerk-workerd` (one jail +
  one isolate per plugin).
  
  Requires a `[workerd]` table. Outbound mode requires non-empty
  `capabilities.network.domains`.
- `Data`: Files only: the host reads them and never starts anything.
  
  Requires a `[theme]` table and allows nothing else that a guest
  would need (see [`PluginManifest::runs_guest`](#pluginmanifestruns_guest)).

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### CredentialSharing

```rust
pub enum CredentialSharing {
    Shareable,
    SingleKeeper,
}
```

How a storefront's store credentials may be used from several
Bookclerk instances at once (`credentials` key in `plugin.toml`).

A person's store accounts follow them to every library and branch they
connect ("Accounts on every instance" in the library catalog network
ADR). Only the plugin knows whether its store tolerates one login being
refreshed in several places, so it declares it. Defaults to
[`CredentialSharing::SingleKeeper`](#credentialsharing), the choice that never logs a
person out, when the key is left out.

**Variants**

- `Shareable`: Every instance may hold a copy of the account's secrets and
  refresh them on its own: the store neither rotates its refresh
  tokens on use nor caps the devices one login may register.
- `SingleKeeper`: One instance at a time keeps the account's login fresh (its
  refresh keeper) and the others receive each new token from it.
  For stores that rotate refresh tokens on use or register one
  device per login (Audible).

#### CredentialSharing::as_str

```rust
pub fn as_str(self) -> &'static str
```

The `plugin.toml` spelling (`shareable` or `single_keeper`).

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataAccountUse

```rust
pub enum MetadataAccountUse {
    Lookup,
}
```

Which account a metadata provider's calls act as (`[metadata].account`).

**Variants**

- `Lookup`: Every call carries the sealed credential of the account the
  instance's `type = "account"` setting names (`credential` on the
  metadata params), so the service answers as that account.

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataMethod

```rust
pub enum MetadataMethod {
    Lookup,
    Search,
    Chapters,
    Editions,
}
```

A metadata provider method, for its declared cost.

**Variants**

- `Lookup`: `lookup`.
- `Search`: `search`.
- `Chapters`: `chapters`.
- `Editions`: `editions`.

#### MetadataMethod::as_str

```rust
pub fn as_str(self) -> &'static str
```

Wire / manifest name.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

### IngressKind

```rust
pub enum IngressKind {
    Relay,
    Direct,
}
```

How public requests reach the library.

**Variants**

- `Relay`: The provider holds the public address and relays each request to the
  plugin, which hands it to the library through the `ORIGIN` binding.
- `Direct`: The public address points at the daemon itself (port mapping or
  dynamic DNS); the plugin only keeps the address current and never
  receives `ORIGIN`.

#### IngressKind::as_str

```rust
pub fn as_str(self) -> &'static str
```

The `plugin.toml` spelling: `"relay"` or `"direct"`.

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ProvisionGrantType

```rust
pub enum ProvisionGrantType {
    ApiToken,
}
```

A grant a guided setup accepts (`[provisioning].grants`).

**Variants**

- `ApiToken`: An API token the operator creates at the provider and pastes.

#### ProvisionGrantType::as_str

```rust
pub fn as_str(self) -> &'static str
```

The `plugin.toml` spelling.

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`

### ObservabilitySignalKind

```rust
pub enum ObservabilitySignalKind {
    Logs,
    Traces,
    Metrics,
    DataPoints,
    Tail,
}
```

One of the observability signals (`[observability].signals`).

**Variants**

- `Logs`: Log records: invocation logs, custom logs and errors.
- `Traces`: Spans.
- `Metrics`: Metric data points.
- `DataPoints`: Plugins' custom data points as written (`[[metrics.datasets]]`),
  unaggregated; only a local store (`store = true`) carries them.
- `Tail`: Finished units of work with their logs and exceptions, for a tail
  consumer (the settings' `tail_consumers`); never a local store.

#### ObservabilitySignalKind::ALL

```rust
pub const ALL: [Self; 5] = _
```

Every signal, in the order the settings document lists them.

#### ObservabilitySignalKind::as_str

```rust
pub fn as_str(self) -> &'static str
```

The `plugin.toml` and settings spelling.

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`

### ObservabilityEncodingKind

```rust
pub enum ObservabilityEncodingKind {
    OtlpJson,
    OtlpProtobuf,
    Records,
}
```

How a destination wants its batches encoded
(`[observability].encoding`).

**Variants**

- `OtlpJson`: OTLP/HTTP JSON, as Cloudflare destinations send (the default).
- `OtlpProtobuf`: OTLP/HTTP binary protobuf.
- `Records`: Bookclerk's records document: logs as plain JSON records mirroring
  the OTLP log data model, for destinations that speak another
  protocol (Loki, Splunk HEC, syslog, GELF). Logs only.

#### ObservabilityEncodingKind::as_str

```rust
pub fn as_str(self) -> &'static str
```

The `plugin.toml` spelling.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### TemporalityKind

```rust
pub enum TemporalityKind {
    Cumulative,
    Delta,
}
```

Temporality a destination wants its metric sums and histograms in
(`[observability].temporality`).

**Variants**

- `Cumulative`: Totals since the process started (the default, as most OTLP
  backends expect).
- `Delta`: Totals since the previous collection.

#### TemporalityKind::as_str

```rust
pub fn as_str(self) -> &'static str
```

The `plugin.toml` and settings spelling.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `Hash`, `PartialEq`, `Serialize`

### HistogramKind

```rust
pub enum HistogramKind {
    Explicit,
    Exponential,
}
```

Buckets a destination wants its metric histograms in
(`[observability].histograms`).

**Variants**

- `Explicit`: Buckets with fixed bounds the host chooses per metric (the default,
  which every OTLP backend reads).
- `Exponential`: OpenTelemetry's base-2 exponential buckets, whose resolution follows
  the values.

#### HistogramKind::is_explicit

```rust
pub fn is_explicit(&self) -> bool
```

True for the default, which serialized manifests leave out.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `Hash`, `PartialEq`, `Serialize`

### NotifierDestination

```rust
pub enum NotifierDestination {
    Channel,
    Personal,
}
```

Kind of destination a notifier sends to (`[notifier].destinations`).

**Variants**

- `Channel`: A library channel the instance's own settings name (a Slack
  webhook, a PagerDuty service), which administrators route to.
- `Personal`: A patron's own address on the service (an email address, a
  Telegram chat), described by `[[notifier.address_fields]]`.

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`

### NotifierFormat

```rust
pub enum NotifierFormat {
    Text,
    Markdown,
    Html,
}
```

Body format a notifier renders (`[notifier].formats`).

**Variants**

- `Text`: Plain text; every notifier takes it.
- `Markdown`: Markdown, for chat services.
- `Html`: Minimal HTML, for email.

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`

### NetworkMode

```rust
pub enum NetworkMode {
    Deny,
    Outbound,
}
```

Network mode declared in `[capabilities.network]`.

Defaults to [`NetworkMode::Deny`](#networkmode). See `docs/plugins/README.md` for native vs
workerd semantics.

**Variants**

- `Deny`: No outbound network (default). Jail and isolate both refuse guest
  fetches / coarse outbound.
- `Outbound`: Coarse jail outbound (native) or workerd isolate egress.
  
  For **workerd**, pair with `domains` (isolate hostname allowlist;
  required and validated). For **native**, do **not** set `domains`;
  declare `tcp` for mediated `connect()`. Ambient internet sockets are
  not a grant (native-behind-workerd sibling jail is `NetPolicy::Deny`).

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DatasetAggregation

```rust
pub enum DatasetAggregation {
    Sum,
    Histogram,
    LastValue,
    Max,
}
```

How a dataset double's values combine into one metric.

**Variants**

- `Sum`: A running sum (an OTLP sum, not monotonic: values may be negative).
- `Histogram`: A distribution (an OTLP histogram).
- `LastValue`: The latest value (an OTLP gauge).
- `Max`: The largest value of the interval (an OTLP gauge).

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `Hash`, `PartialEq`, `Serialize`

### JailNetworkNeed

```rust
pub enum JailNetworkNeed {
    None,
    Outbound,
}
```

OS jail network capability derived from the manifest's runtime and network mode.

Produced by [`PluginManifest::jail_network_need`](#pluginmanifestjail_network_need). Distinct from isolate
hostname allowlists ([`crate::EgressPolicy`](egress.md#egresspolicy)), which apply only inside
workerd.

**Variants**

- `None`: No IP sockets: `mode = "deny"` on native, and every workerd guest.
- `Outbound`: Native `outbound`, with or without `[oauth]`: coarse jail outbound (no
  hostname filter) and no listener.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### entrypoint_family

```rust
pub fn entrypoint_family(entrypoint: Entrypoint) -> PluginFamily
```

Handler family an [`Entrypoint`](../bookclerk_plugin_abi_wire/generated.md#entrypoint) belongs to.

#### Returns

The [`PluginFamily`](#pluginfamily) whose `config.toml` prefix and API group hold plugins
exporting this entrypoint.

### reaches_notification_host

```rust
pub fn reaches_notification_host(declared: &str) -> bool
```

Whether a declared or granted network host (exact, `*.` wildcard, or
[`crate::ANY_PUBLIC_HOST`](egress.md#any_public_host)) reaches one of [`KNOWN_NOTIFICATION_HOSTS`](#known_notification_hosts).

#### Arguments

* `declared` - The host as `plugin.toml` or a grant names it.

#### Returns

True when a request to a known notification service would pass it.

### is_valid_database_binding_name

```rust
pub fn is_valid_database_binding_name(name: &str) -> bool
```

True when `name` is a valid Workers-style binding name (`[A-Z][A-Z0-9_]*`).

### is_valid_dataset_name

```rust
pub fn is_valid_dataset_name(name: &str) -> bool
```

Whether `name` is a dataset, blob or double name: `[a-z][a-z0-9_]*`,
at most [`MAX_DATASET_NAME_LEN`](#max_dataset_name_len) bytes.

### host_env_variable

```rust
pub fn host_env_variable(plugin_id: &str, name: &str) -> String
```

The host environment variable that carries `name` for plugin `plugin_id`:
`BOOKCLERK_PLUGIN_<ID>__<NAME>`, with the id upper-cased.

Two underscores separate the id from the name. An id never holds two in a
row and never ends in one, so no two plugins share a variable, whatever
names they list.

#### Arguments

* `plugin_id` - The manifest `id` (`[a-z0-9_]{2,32}`).
* `name` - A [`HostEnvCapability::names`](#hostenvcapability) entry.

#### Returns

The variable the operator sets, such as
`BOOKCLERK_PLUGIN_S3__AWS_ACCESS_KEY_ID`.

### is_valid_host_env_name

```rust
pub fn is_valid_host_env_name(name: &str) -> bool
```

True when `name` is a variable name a plugin may ask to read: the
`[A-Z_][A-Z0-9_]*` grammar, at most [`MAX_HOST_ENV_NAME_LEN`](#max_host_env_name_len) bytes, and
not under [`RESERVED_HOST_ENV_PREFIX`](#reserved_host_env_prefix).

### is_valid_host_file_path

```rust
pub fn is_valid_host_file_path(path: &str) -> bool
```

True when `path` is a host file path a plugin may ask to read: one of
the [`crate::HostPath`](host_paths.md#hostpath) forms (`~/<path>`, an `xdg-*` folder, `/<path>`
or `C:/<path>`), at most [`MAX_HOST_FILE_PATH_LEN`](#max_host_file_path_len) bytes, and not
naming a protected folder ([`crate::HostPath::is_protected`](host_paths.md#hostpathis_protected)).

### is_host_event_type

```rust
pub fn is_host_event_type(event_type: &str) -> bool
```

True when `event_type` is in [`HOST_EVENT_TYPES`](#host_event_types).

### is_valid_queue_name

```rust
pub fn is_valid_queue_name(name: &str) -> bool
```

True when `name` is a valid queue name: `[a-z0-9][a-z0-9._-]*`, at most
[`MAX_QUEUE_NAME_LEN`](#max_queue_name_len) characters.

### is_reserved_queue_name

```rust
pub fn is_reserved_queue_name(name: &str) -> bool
```

True when `name` starts with a [`RESERVED_QUEUE_PREFIXES`](#reserved_queue_prefixes) entry.

## Constants

### ALL_ENTRYPOINTS

```rust
pub const ALL_ENTRYPOINTS: [Entrypoint; 14] = _;
```

Every entrypoint in declaration order (mirrors the Cap'n Proto enum).

### REGISTRY_ENTRYPOINTS

```rust
pub const REGISTRY_ENTRYPOINTS: [Entrypoint; 4] = _;
```

Entrypoints the host loads into their own registry (sources,
destinations, database adapters) rather than the integration registry.

Crons are rejected beside these, and job triggers beside them stay on
that registry's session instead of making the plugin an integration.

### MAX_SOURCE_ID_LABELS

```rust
pub const MAX_SOURCE_ID_LABELS: usize = 32;
```

Most labels each list of `[source_ids]` may hold.

### MAX_DOWNLOADS_PER_DAY

```rust
pub const MAX_DOWNLOADS_PER_DAY: i64 = 10_000;
```

Most downloads a day `[acquire].downloads_per_day` may declare.

### MAX_MIN_GAP_SECONDS

```rust
pub const MAX_MIN_GAP_SECONDS: i64 = 86_400;
```

Longest gap between downloads `[acquire].min_gap_seconds` may declare
(one day).

### MAX_COOLDOWN_SECONDS

```rust
pub const MAX_COOLDOWN_SECONDS: i64 = 604_800;
```

Longest cool-down `[acquire].cooldown_seconds` may declare (one week).

### MAX_METADATA_UNITS_PER_DAY

```rust
pub const MAX_METADATA_UNITS_PER_DAY: i64 = 10_000_000;
```

Most units a day `[metadata].units_per_day` may declare.

### MAX_METADATA_CALL_UNITS

```rust
pub const MAX_METADATA_CALL_UNITS: i64 = 1_000;
```

Most units one call may cost in `[metadata.call_units]`.

### DEFAULT_METADATA_DAILY_SHARE_PERCENT

```rust
pub const DEFAULT_METADATA_DAILY_SHARE_PERCENT: i64 = 40;
```

Share of the daily units the host spends on lookups when
`[metadata].daily_share_percent` is not declared.

### MAX_PROVISIONING_TOKEN_URL_BYTES

```rust
pub const MAX_PROVISIONING_TOKEN_URL_BYTES: usize = 2048;
```

Longest `[provisioning].token_url`, in bytes.

### MAX_PROVISIONING_PERMISSIONS

```rust
pub const MAX_PROVISIONING_PERMISSIONS: usize = 16;
```

Most `[provisioning].token_permissions` lines.

### MAX_PROVISIONING_PERMISSION_CHARS

```rust
pub const MAX_PROVISIONING_PERMISSION_CHARS: usize = 120;
```

Longest `[provisioning].token_permissions` line, in characters.

### MIN_OBSERVABILITY_BATCH_BYTES

```rust
pub const MIN_OBSERVABILITY_BATCH_BYTES: u32 = _;
```

Smallest `[observability].max_batch_bytes`, in bytes.

### MAX_OBSERVABILITY_BATCH_RECORDS

```rust
pub const MAX_OBSERVABILITY_BATCH_RECORDS: u32 = 100_000;
```

Most `[observability].max_batch_records`.

### MIN_OBSERVABILITY_RECORD_BYTES

```rust
pub const MIN_OBSERVABILITY_RECORD_BYTES: u32 = 1024;
```

Smallest `[observability].max_record_bytes`, in bytes.

### MAX_OBSERVABILITY_FLUSH_SECONDS

```rust
pub const MAX_OBSERVABILITY_FLUSH_SECONDS: u32 = 60;
```

Longest `[observability].flush_interval`, in seconds.

### MAX_NOTIFIER_ADDRESS_FIELDS

```rust
pub const MAX_NOTIFIER_ADDRESS_FIELDS: usize = bookclerk_plugin_abi::notifications::MAX_NOTIFY_ADDRESS_KEYS;
```

Most `[[notifier.address_fields]]` rows; the same as the most keys an
address document may carry.

### MAX_NOTIFICATION_TYPES

```rust
pub const MAX_NOTIFICATION_TYPES: usize = 64;
```

Most `[[notifications.types]]` rows one plugin may declare.

### KNOWN_NOTIFICATION_HOSTS

```rust
pub const KNOWN_NOTIFICATION_HOSTS: &[&str] = _;
```

Hosts of chat, push and email services that notifier plugins talk to.
A plugin that is not a notifier but asks for one of these is flagged:
its consent screen says it can send messages outside Bookclerk.

### SMTP_PORTS

```rust
pub const SMTP_PORTS: [u16; 3] = _;
```

TCP ports of mail submission and relay (SMTP 25, SMTPS 465,
submission 587); a non-notifier asking for them is flagged too.

### MAX_OWN_USER_AGENT_REASON_CHARS

```rust
pub const MAX_OWN_USER_AGENT_REASON_CHARS: usize = 300;
```

Longest [`OwnUserAgent::reason`](#ownuseragent) a manifest may declare, in characters.

### MAX_OWN_USER_AGENT_HOSTS

```rust
pub const MAX_OWN_USER_AGENT_HOSTS: usize = 32;
```

Most hosts one [`OwnUserAgent`](#ownuseragent) table may list.

### MAX_DATABASE_BINDINGS

```rust
pub const MAX_DATABASE_BINDINGS: usize = 8;
```

Maximum named database bindings one plugin may declare.

### MAX_DATABASE_BINDING_NAME_LEN

```rust
pub const MAX_DATABASE_BINDING_NAME_LEN: usize = 32;
```

Maximum length of one database binding name.

### MAX_BUCKET_BINDINGS

```rust
pub const MAX_BUCKET_BINDINGS: usize = 8;
```

Most `[[buckets]]` rows a plugin may declare.

### MAX_METRICS_DATASETS

```rust
pub const MAX_METRICS_DATASETS: usize = 8;
```

Most `[[metrics.datasets]]` rows a plugin may declare.

### MAX_DATASET_FIELDS

```rust
pub const MAX_DATASET_FIELDS: usize = 20;
```

Most blob names or doubles one `[[metrics.datasets]]` row declares:
a data point carries at most 20 of each (Workers Analytics Engine's
limit).

### MAX_DATASET_NAME_LEN

```rust
pub const MAX_DATASET_NAME_LEN: usize = 63;
```

Longest dataset, blob or double name, in bytes.

### MAX_DATASET_UNIT_LEN

```rust
pub const MAX_DATASET_UNIT_LEN: usize = 31;
```

Longest double unit, in bytes.

### DATASET_POINTS_METRIC

```rust
pub const DATASET_POINTS_METRIC: &str = "data_points";
```

Metric name suffix the host gives every dataset's point counter
(`<dataset>.data_points`), so no double may take it.

### DEFAULT_KV_MAX_VALUE_BYTES

```rust
pub const DEFAULT_KV_MAX_VALUE_BYTES: u32 = 65_536;
```

Default `max_value_bytes` for `[[kv_namespaces]]`: 64 KiB.

### MAX_KV_VALUE_BYTES

```rust
pub const MAX_KV_VALUE_BYTES: u32 = 1_048_576;
```

Largest `max_value_bytes` a namespace may declare: 1 MiB (the ABI cap).

### DEFAULT_KV_MAX_KEYS

```rust
pub const DEFAULT_KV_MAX_KEYS: u32 = 10_000;
```

Default `max_keys` for `[[kv_namespaces]]`.

### MAX_KV_KEYS

```rust
pub const MAX_KV_KEYS: u32 = 1_000_000;
```

Largest `max_keys` a namespace may declare.

### DEFAULT_SECRETS_BINDING

```rust
pub const DEFAULT_SECRETS_BINDING: &str = "SECRETS";
```

Default `binding` for `[secrets]`.

### DEFAULT_WORK_FS_BINDING

```rust
pub const DEFAULT_WORK_FS_BINDING: &str = "WORK_FS";
```

Default `binding` for `[work_fs]`.

### DEFAULT_OAUTH_BINDING

```rust
pub const DEFAULT_OAUTH_BINDING: &str = "OAUTH";
```

Default `binding` for `[oauth]`.

### DEFAULT_SOCKETS_BINDING

```rust
pub const DEFAULT_SOCKETS_BINDING: &str = "SOCKETS";
```

Default `binding` for `[sockets]`.

### NOTIFY_BINDING

```rust
pub const NOTIFY_BINDING: &str = "NOTIFY";
```

The `NOTIFY` binding a plugin with `[[notifications.types]]`, or a
notifier with `delivery_reports`, receives;
its name is fixed, so no other binding may take it.

### AI_BINDING

```rust
pub const AI_BINDING: &str = "AI";
```

The `AI` binding a plugin with `[ai].calls` receives; its name is
fixed, so no other binding may take it.

### LIBRARY_BINDING

```rust
pub const LIBRARY_BINDING: &str = "LIBRARY";
```

`env` name of the `[bindings.library]` binding.

### DISCOVER_BINDING

```rust
pub const DISCOVER_BINDING: &str = "DISCOVER";
```

`env` name of the `[bindings.discover]` binding.

### ACTIVITY_BINDING

```rust
pub const ACTIVITY_BINDING: &str = "ACTIVITY";
```

The `ACTIVITY` binding a plugin with `[bindings.activity.*]` receives;
its name is fixed, so no other binding may take it.

### PATRONS_BINDING

```rust
pub const PATRONS_BINDING: &str = "PATRONS";
```

The `PATRONS` binding a plugin with `[bindings.patrons]` receives; its
name is fixed, so no other binding may take it.

### DEFAULT_KV_BINDING

```rust
pub const DEFAULT_KV_BINDING: &str = "KV";
```

Default `binding` for `[[kv_namespaces]]`.

### DEFAULT_EVENTS_BINDING

```rust
pub const DEFAULT_EVENTS_BINDING: &str = "EVENTS";
```

Default `binding` for `[[events.producers]]`.

### CONFIG_BINDING

```rust
pub const CONFIG_BINDING: &str = "CONFIG";
```

Binding name the host uses for operator config (`[vars]`).

### NETWORK_BINDING

```rust
pub const NETWORK_BINDING: &str = "NETWORK";
```

Binding name the host uses for the network grant (`env.NETWORK`); no
declared binding may take it.

### MAX_CRON_TRIGGERS

```rust
pub const MAX_CRON_TRIGGERS: usize = 8;
```

Most `[triggers] crons` entries one manifest may declare.

### MAX_MEDIA_HOSTS

```rust
pub const MAX_MEDIA_HOSTS: usize = 32;
```

Most hosts one [`MediaHostsCapability`](#mediahostscapability) may list.

### HOST_ENV_BINDING

```rust
pub const HOST_ENV_BINDING: &str = "HOST_ENV";
```

Binding name of the approved host environment variables on `env`.

### HOST_FILES_BINDING

```rust
pub const HOST_FILES_BINDING: &str = "HOST_FILES";
```

Binding name of the approved host files on `env`.

### MAX_HOST_ENV_NAMES

```rust
pub const MAX_HOST_ENV_NAMES: usize = 32;
```

Most variables one [`HostEnvCapability`](#hostenvcapability) may list.

### MAX_HOST_ENV_NAME_LEN

```rust
pub const MAX_HOST_ENV_NAME_LEN: usize = 64;
```

Longest variable name a [`HostEnvCapability`](#hostenvcapability) may list, in bytes.

### MAX_HOST_FILE_PATHS

```rust
pub const MAX_HOST_FILE_PATHS: usize = 8;
```

Most paths one [`HostFilesCapability`](#hostfilescapability) may list.

### MAX_HOST_FILE_PATH_LEN

```rust
pub const MAX_HOST_FILE_PATH_LEN: usize = 200;
```

Longest path a [`HostFilesCapability`](#hostfilescapability) may list, in bytes.

### RESERVED_HOST_ENV_PREFIX

```rust
pub const RESERVED_HOST_ENV_PREFIX: &str = "BOOKCLERK_";
```

Variable-name prefix a plugin may never ask for: the host's own settings
and secrets (operator token, `master.key` password) live under it.

### HOST_ENV_PLUGIN_PREFIX

```rust
pub const HOST_ENV_PLUGIN_PREFIX: &str = "BOOKCLERK_PLUGIN_";
```

Prefix of every host environment variable a plugin can be given:
`BOOKCLERK_PLUGIN_<ID>__<NAME>`, see [`host_env_variable`](#host_env_variable).

### HOST_EVENT_TYPES

```rust
pub const HOST_EVENT_TYPES: [&str; 27] = _;
```

Domain event types only the host emits.

Each type is one fact:

- `book_queued`, `book_download_started`, `book_acquired`,
  `book_acquire_failed` and `book_acquire_reset` follow an edition's
  acquire state, each written with it. `book_acquired` is written by the
  host once a source plugin's acquire handler returns, or when an upload
  is stored; the source never publishes it.
- `edition_linked`, `edition_updated` and `holding_added` are written by
  the library model resolver in the same batch as the listing they
  describe, `holding_removed` in the batch that deletes the holding (a
  scan no longer lists it, or its account was revoked or remapped), and
  `holding_access_ended` and `holding_access_restored` when a store ends
  or renews a holder's access to a listing it still holds.
- `ingest_batch_finished` is written when an upload or storage intake
  batch reaches a final state.
- `wishlist_added`, `wishlist_updated`, `wishlist_removed`,
  `follow_added`, `follow_updated` and `follow_removed` report a
  patron's wishlist and the series and people they follow.
- `progress_started`, `progress_updated` and `progress_finished` report
  how far a patron got in an edition or that they finished a work, and
  `progress_synced` that a listening sync changed what someone has
  started or finished.
- `reading_status_changed`, `rating_saved`, `rating_removed`,
  `review_saved` and `review_removed` report a patron's shelf, ratings
  and review of a work.

Plugins consume these types but cannot declare them under
`[[events.producers]]`.

### MAX_QUEUE_NAME_LEN

```rust
pub const MAX_QUEUE_NAME_LEN: usize = 63;
```

Maximum length of a queue name.

### RESERVED_QUEUE_PREFIXES

```rust
pub const RESERVED_QUEUE_PREFIXES: [&str; 2] = _;
```

Queue-name prefixes only the host may use (`core.events`, `node.<id>`).

### DEFAULT_QUEUE_MAX_BATCH_SIZE

```rust
pub const DEFAULT_QUEUE_MAX_BATCH_SIZE: u32 = 10;
```

Default `max_batch_size` for `[[queues.consumers]]`.

### MAX_QUEUE_BATCH_SIZE

```rust
pub const MAX_QUEUE_BATCH_SIZE: u32 = 100;
```

Largest `max_batch_size` a consumer may declare.

### DEFAULT_QUEUE_MAX_BATCH_TIMEOUT_SECS

```rust
pub const DEFAULT_QUEUE_MAX_BATCH_TIMEOUT_SECS: u32 = 5;
```

Default `max_batch_timeout` (seconds) for `[[queues.consumers]]`.

### MAX_QUEUE_BATCH_TIMEOUT_SECS

```rust
pub const MAX_QUEUE_BATCH_TIMEOUT_SECS: u32 = 60;
```

Largest `max_batch_timeout` (seconds) a consumer may declare.

### DEFAULT_QUEUE_MAX_RETRIES

```rust
pub const DEFAULT_QUEUE_MAX_RETRIES: u32 = 3;
```

Default `max_retries` for `[[queues.consumers]]`.

### MAX_QUEUE_RETRIES

```rust
pub const MAX_QUEUE_RETRIES: u32 = 100;
```

Largest `max_retries` a consumer may declare.

### MAX_QUEUE_RETRY_DELAY_SECS

```rust
pub const MAX_QUEUE_RETRY_DELAY_SECS: u32 = 43_200;
```

Largest `retry_delay` (seconds) a consumer may declare: 12 hours.

### MIN_MESSAGE_RETENTION_SECS

```rust
pub const MIN_MESSAGE_RETENTION_SECS: u32 = 60;
```

Smallest `message_retention_period` (seconds) an event or queue consumer
may declare: one minute, as in Cloudflare Queues.

### MAX_MESSAGE_RETENTION_SECS

```rust
pub const MAX_MESSAGE_RETENTION_SECS: u32 = 1_209_600;
```

Largest `message_retention_period` (seconds) an event or queue consumer
may declare: 14 days, as in Cloudflare Queues. The host also caps it at
`events.retention_days`.

### MAX_EVENT_PUBLISHERS

```rust
pub const MAX_EVENT_PUBLISHERS: usize = 16;
```

Most publishers one `[[events.consumers]]` row may name in `from`.
