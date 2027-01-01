# bookclerk_plugin_sdk.workerd

Workerd author runtime — `BookclerkEntrypoint` and the named entrypoints.

Python mirror of `@bookclerk/plugin-sdk/workerd` (`embed/bookclerk_plugin.js`)
for `api_version = 3` guests running as Python Workers:

- `from bookclerk_plugin_sdk.workerd import BookclerkEntrypoint, js`

The default export is a module-level `Default` class extending
[`BookclerkEntrypoint`](#bookclerkentrypoint) with optional `event(batch)` / `job(job)`
triggers. Named entrypoints from `plugin.toml` `entrypoints` are module-level
classes named after the wire name (`Storefront`, `Storage`, `RemoteLibrary`,
`DatabaseAdapter`, `Cli`, `Oidc`, `Metadata`, `MediaDownload`, `MetadataFiles`, `Notifier`, `Ai`) extending the matching `*Entrypoint`
base. The launcher's adapter isolate reaches them only through the
`bookclerk*` dispatch methods; authors neither call nor override those.

Inside a Python Workers isolate, `bookclerk-workerd` injects this module under
`bookclerk_plugin_sdk.workerd` — authors do not vendor a relative filepath.
Outside the isolate (authoring / unit tests), lightweight stubs stand in for
`js` / `workers` imports and [`js`](#js) returns plain Python values.

| Name | Kind | Summary |
| --- | --- | --- |
| [`AdapterDatabaseSession`](#adapterdatabasesession) | class | Host ↔ database adapter session (`capabilities` + typed `execute`). |
| [`BookclerkEntrypoint`](#bookclerkentrypoint) | class | Default-export base for `api_version = 3` Python Workers guests. |
| [`CliEntrypoint`](#clientrypoint) | class | `cli` entrypoint (`PluginCli`): `describe()` → `CliSchema`, `invoke(params)` → `CliInvokeResult`. |
| [`DatabaseAdapterEntrypoint`](#databaseadapterentrypoint) | class | `databaseAdapter` entrypoint: opens typed SQL sessions for the host library. |
| [`EventBatch`](#eventbatch) | class | One `event(batch)` delivery (`EventBatch` struct), Workers `MessageBatch`-shaped. |
| [`EventsBinding`](#eventsbinding) | class | `EVENTS` binding, present when `plugin.toml` declares `[[events.producers]]`. |
| [`EventMessage`](#eventmessage) | class | One delivered domain event. |
| [`GuestDatabase`](#guestdatabase) | class | Host-granted SQL transport behind a named `[[databases]]` binding. |
| [`HostWebSocket`](#hostwebsocket) | class | One host-held WebSocket, shaped like a hibernatable Workers `WebSocket`. |
| [`IncomingWebhookRequest`](#incomingwebhookrequest) | class | One verified request for a `[[webhooks]]` row with `respond = true`. |
| [`JobController`](#jobcontroller) | class | Everything one job invocation may touch. |
| [`Bucket`](#bucket) | class | `[[buckets]]` binding (`env.<BINDING>`): R2-bucket-shaped object storage. |
| [`MetricsDataset`](#metricsdataset) | class | `[[metrics.datasets]]` binding (`env.<BINDING>`), shaped like Workers Analytics Engine. |
| [`KvNamespace`](#kvnamespace) | class | `[[kv_namespaces]]` binding (`env.<BINDING>`): Workers `KVNamespace`-shaped storage. |
| [`MediaDownloadEntrypoint`](#mediadownloadentrypoint) | class | `covers` entrypoint: downloads cover images for the host. |
| [`MetadataFilesEntrypoint`](#metadatafilesentrypoint) | class | `metadataFiles` entrypoint: reads and writes metadata files for the host. |
| [`IngressEntrypoint`](#ingressentrypoint) | class | `ingress` entrypoint: gives the library a public `https` address. |
| [`ProvisioningEntrypoint`](#provisioningentrypoint) | class | `provisioning` entrypoint: guided setup at a cloud provider. |
| [`MetadataEntrypoint`](#metadataentrypoint) | class | `metadata` entrypoint: bibliographic lookups against a public catalog. |
| [`NamedEntrypoint`](#namedentrypoint) | class | Base for named entrypoints. |
| [`ActivityBinding`](#activitybinding) | class | `ACTIVITY` binding, present when an Administrator approved any part of it. |
| [`DiscoverBinding`](#discoverbinding) | class | `DISCOVER` binding, present when an Administrator approved any part of it. |
| [`DiscoverShelves`](#discovershelves) | class | `env.DISCOVER.shelves`: what the library recommends to a patron. |
| [`FollowsActivity`](#followsactivity) | class | `env.ACTIVITY.follows`: the series and people patrons follow. |
| [`LibraryBinding`](#librarybinding) | class | `LIBRARY` binding, present when an Administrator approved any part of it. |
| [`LibraryBooks`](#librarybooks) | class | `env.LIBRARY.books`: the books the library has. |
| [`LibraryDownloads`](#librarydownloads) | class | `env.LIBRARY.downloads`: how far downloads are, and asking for one. |
| [`LibraryFingerprints`](#libraryfingerprints) | class | `env.LIBRARY.fingerprints`: what the stored audio sounds like. |
| [`LibraryListings`](#librarylistings) | class | `env.LIBRARY.listings`: what the stores say about the editions held. |
| [`LibraryHoldings`](#libraryholdings) | class | `env.LIBRARY.holdings`: who bought or shared which editions. |
| [`PatronsBinding`](#patronsbinding) | class | `PATRONS` binding, present when an Administrator approved `[bindings.patrons]`. |
| [`ProgressActivity`](#progressactivity) | class | `env.ACTIVITY.progress`: how far patrons are, and their shelves. |
| [`RatingsActivity`](#ratingsactivity) | class | `env.ACTIVITY.ratings`: the stars patrons gave books. |
| [`ReviewsActivity`](#reviewsactivity) | class | `env.ACTIVITY.reviews`: which books patrons reviewed. |
| [`WishlistActivity`](#wishlistactivity) | class | `env.ACTIVITY.wishlist`: the books patrons wish for. |
| [`AiBinding`](#aibinding) | class | `AI` binding, present when `plugin.toml` lists tasks under `[ai].calls`. |
| [`AiEntrypoint`](#aientrypoint) | class | `ai` entrypoint: serves models to the host and to plugins with the grant. |
| [`NotifierEntrypoint`](#notifierentrypoint) | class | `notifier` entrypoint: delivers messages the host already rendered. |
| [`ObservabilityDestinationEntrypoint`](#observabilitydestinationentrypoint) | class | `observabilityDestination` entrypoint: sends logs, traces and metrics. |
| [`NotifyBinding`](#notifybinding) | class | `NOTIFY` binding for `[[notifications.types]]` or `[notifier].delivery_reports`. |
| [`NotifyReport`](#notifyreport) | class | One report a notifier makes through `NotifyBinding.report`. |
| [`NotifySendResult`](#notifysendresult) | class | What a notifier's `send` answers: any part of a `NotifySent`. |
| [`OidcEntrypoint`](#oidcentrypoint) | class | `oidc` entrypoint: relying-party client templates and credential verification. |
| [`PluginError`](#pluginerror) | class | SDK-thrown failure. Unknown wire codes stay on `wire_code`. |
| [`QueueBatch`](#queuebatch) | class | One `queue(batch)` delivery (`QueueBatch` struct), Workers `MessageBatch`-shaped. |
| [`QueueBinding`](#queuebinding) | class | `[[queues.producers]]` binding (`env.<BINDING>`): Workers `Queue`-shaped producer. |
| [`QueueMessage`](#queuemessage) | class | One delivered queue message (`QueueMessage` struct), Workers `Message`-shaped. |
| [`RemoteLibraryEntrypoint`](#remotelibraryentrypoint) | class | `remoteLibrary` entrypoint: lifecycle, rescan, listening sync, user polling. |
| [`ScheduledController`](#scheduledcontroller) | class | One `[triggers] crons` fire, as `scheduled(controller)` receives it. |
| [`SocketHeartbeat`](#socketheartbeat) | class | A message the host sends on a timer while the guest sleeps. |
| [`SocketsBinding`](#socketsbinding) | class | `[sockets]` binding (`env.SOCKETS`): dial host-held WebSockets. |
| [`StorageEntrypoint`](#storageentrypoint) | class | `storage` entrypoint (`Destination` interface): an object store the host writes to. |
| [`StorefrontEntrypoint`](#storefrontentrypoint) | class | `storefront` entrypoint (`ContentSource` interface). |
| [`WebhookAnswer`](#webhookanswer) | class | What `webhook_request` returns, sent back to the sender. |
| [`WebhookMessage`](#webhookmessage) | class | One stored webhook request, leased to this pull. |
| [`WebhookPullResult`](#webhookpullresult) | class | One pull's leased requests. |
| [`WebhooksBinding`](#webhooksbinding) | class | `[[webhooks]]` binding (`env.WEBHOOKS`). |
| [`provisioned`](#provisioned) | function | Build a `Provisioned` answer from plain values. |
| [`gzip_body`](#gzip_body) | function | Compress a body with gzip, for `Content-Encoding: gzip`. |
| [`observability_failed`](#observability_failed) | function | The batch was refused for good. |
| [`observability_ok`](#observability_ok) | function | The platform took every record. |
| [`observability_partial`](#observability_partial) | function | The platform took the batch but refused some records for good. |
| [`observability_retry`](#observability_retry) | function | The batch was not taken and may succeed later. |
| [`otlp_outcome`](#otlp_outcome) | function | Turn one OTLP/HTTP answer into an outcome. |
| [`outcome_from_network_error`](#outcome_from_network_error) | function | Turn a failed `fetch` (no answer at all) into a `retry`. |
| [`outcome_from_otlp_response`](#outcome_from_otlp_response) | function | Read a `fetch` answer from an OTLP/HTTP receiver; see `otlp_outcome`. |
| [`parse_partial_success`](#parse_partial_success) | function | Read the `partial_success` of an OTLP export response. |
| [`parse_retry_after`](#parse_retry_after) | function | Parse a `Retry-After` header: delay seconds or an HTTP date. |
| [`body_text`](#body_text) | function | The text of a record's body; an absent body is empty. |
| [`epoch_seconds`](#epoch_seconds) | function | Seconds since the Unix epoch with millisecond precision (HEC, GELF). |
| [`gelf_field_name`](#gelf_field_name) | function | A GELF additional field name for an attribute, with its leading `_`. |
| [`gelf_message`](#gelf_message) | function | Format one record as a GELF 1.1 message. |
| [`hec_body`](#hec_body) | function | Join HEC events into one request body, one JSON object per line. |
| [`hec_events`](#hec_events) | function | Turn a records document into Splunk HEC events, one per record. |
| [`level_name`](#level_name) | function | The lower-case level name of a record. |
| [`loki_label_name`](#loki_label_name) | function | A name made safe for a Loki label or structured metadata key. |
| [`loki_push`](#loki_push) | function | Turn a records document into a Loki push request (JSON). |
| [`parse_records`](#parse_records) | function | Parse a `records` batch body. |
| [`parse_tail_items`](#parse_tail_items) | function | Parse a `tail` batch body: one finished unit of work per item. |
| [`record_time`](#record_time) | function | A record's time in nanoseconds: its own, else when the host saw it. |
| [`syslog_frame`](#syslog_frame) | function | Frame a syslog message for a stream (RFC 6587 octet counting). |
| [`syslog_line`](#syslog_line) | function | Format one record as an RFC 5424 syslog message. |
| [`syslog_sd_name`](#syslog_sd_name) | function | An SD-NAME: printable US-ASCII except `=`, space, `]`, `"`; 32 at most. |
| [`syslog_severity`](#syslog_severity) | function | The syslog severity (RFC 5424) of an OTel severity number. |
| [`syslog_timestamp`](#syslog_timestamp) | function | An RFC 3339 UTC time with microseconds, as RFC 5424 takes it. |
| [`value_text`](#value_text) | function | A value as text. |
| [`pack_embedding_vectors`](#pack_embedding_vectors) | function | Pack embedding vectors into the wire form of `AiTextEmbeddingsOutput["vectors"]`. |
| [`unpack_embedding_vectors`](#unpack_embedding_vectors) | function | Split the wire form of `AiTextEmbeddingsOutput["vectors"]` into vectors. |
| [`pack_speech_samples`](#pack_speech_samples) | function | Pack audio samples into the wire form of `AiSpeechToTextInput["audio"]`. |
| [`unpack_speech_samples`](#unpack_speech_samples) | function | Split the wire form of `AiSpeechToTextInput["audio"]` into samples. |
| [`cli_args`](#cli_args) | function | Turn `CliInvokeParams.args` (`[{name, value}]`) into a `{name: value}` dict. |
| [`decode_extensible_config`](#decode_extensible_config) | function | Decode an `ExtensibleConfig` into the plain value on `env.CONFIG`. |
| [`decode_socket_attachment`](#decode_socket_attachment) | function | Decode stored socket attachment bytes. |
| [`encode_socket_attachment`](#encode_socket_attachment) | function | Encode a socket attachment as the host stores it: UTF-8 JSON. |
| [`event_batch_results`](#event_batch_results) | function | Translate recorded outcomes into the wire `EventResult` list. |
| [`granted_databases`](#granted_databases) | function | Build named `DatabaseBinding` objects over `POST /db/execute`. |
| [`job_outcome_for`](#job_outcome_for) | function | Translate a `job()` return / raise into the wire `JobOutcome`. |
| [`js`](#js) | function | Convert a Python value to a JS value for Workers RPC results. |
| [`json_payload`](#json_payload) | function | Wrap a JSON-serializable value as an `application/json` `ExtensibleConfig`. |
| [`py`](#py) | function | Convert a JS value delivered over Workers RPC into plain Python. |
| [`queue_batch_results`](#queue_batch_results) | function | Translate recorded outcomes into the wire `QueueResult` list. |
| [`socket_message_data`](#socket_message_data) | function | The message a handler receives for one wire frame. |
| [`transport_database`](#transport_database) | function | Wrap an adapter `GrantedDatabaseTransport` stub as a `DatabaseBinding`. |
| [`transport_events`](#transport_events) | function | Wrap the adapter's granted events stub as an `EventsBinding`. |
| [`transport_bucket`](#transport_bucket) | function | Wrap the adapter's granted bucket stub as a `Bucket`. |
| [`transport_metrics_dataset`](#transport_metrics_dataset) | function | Wrap the adapter's granted dataset stub as a `MetricsDataset`. |
| [`wire_data_point`](#wire_data_point) | function | Check one data point against the per-point limits and put it in wire form. |
| [`transport_kv`](#transport_kv) | function | Wrap the adapter's granted KV stub as a `KvNamespace`. |
| [`transport_queue`](#transport_queue) | function | Wrap the adapter's granted queue stub as a `QueueBinding`. |
| [`transport_sockets`](#transport_sockets) | function | Wrap the adapter's granted sockets stub as a `SocketsBinding`. |
| [`transport_webhooks`](#transport_webhooks) | function | Wrap the adapter's granted webhooks stub as a `WebhooksBinding`. |
| [`stream_copy`](#stream_copy) | function | Run one `stream_copy` job, as the Rust and TypeScript SDKs do. |
| [`stream_copy_commit_token`](#stream_copy_commit_token) | function | The retry-stable commit token for one stream-copy step. |
| [`FEATURE_SCALAR_LIMITS`](#feature_scalar_limits) | constant | Guest honors scalar / stream-window / list-page caps (`rpc.scalarLimits`). |
| [`FEATURE_STORAGE_CHANGES`](#feature_storage_changes) | constant | Guest implements `Destination.changes` (`storage.changes`). |
| [`FEATURE_STORAGE_CHECKED_WRITE`](#feature_storage_checked_write) | constant | Guest enforces `WriteOptions.ifMatch` / `ifNoneMatch` by writing, then checking and withdrawing its write when another got in first (`storage.checkedWrite`); a reader may briefly see the losing write. |
| [`FEATURE_STORAGE_CONDITIONAL_WRITE`](#feature_storage_conditional_write) | constant | Guest enforces `WriteOptions.ifMatch` / `ifNoneMatch` (`storage.conditionalWrite`). |
| [`FEATURE_STORAGE_CONDITIONED_MOVE`](#feature_storage_conditioned_move) | constant | Guest enforces `MoveOptions.ifSourceMatch` on `Destination.move` itself: it moves only the listed object and refuses a changed source with `conflict` (`storage.conditionedMove`). Where it cannot rename atomically it may copy the listed bytes to the target, keep the source and still answer `conflict`, so a caller must expect a published target after a conflict. Without it a host that needs the guarantee copies and then calls `deleteIfMatch`. |
| [`FEATURE_STORAGE_COPY`](#feature_storage_copy) | constant | Guest implements server-side `Destination.copy` (`storage.copy`). |
| [`FEATURE_STORAGE_DELETE_IF_MATCH`](#feature_storage_delete_if_match) | constant | Guest enforces object identity in the provider delete operation. One that cannot tell until it asks the instance's service declares it and answers `deleteIfMatch` with `unsupported` where the service does not enforce it. |
| [`FEATURE_STORAGE_DELETE_MANY`](#feature_storage_delete_many) | constant | Guest implements `Destination.deleteMany` (`storage.deleteMany`). |
| [`FEATURE_STORAGE_HEAD_MANY`](#feature_storage_head_many) | constant | Guest implements `Destination.headMany` (`storage.headMany`). |
| [`FEATURE_STORAGE_MOVE`](#feature_storage_move) | constant | Guest implements `Destination.move` (`storage.move`). |
| [`FEATURE_STORAGE_MOVE_MANY`](#feature_storage_move_many) | constant | Guest implements `Destination.moveMany` (`storage.moveMany`). |
| [`FEATURE_STREAMS`](#feature_streams) | constant | Media moves through transferred `ByteRange` / `ByteSource` streams (`rpc.streams`). |
| [`MAX_BATCH_KEYS`](#max_batch_keys) | constant | Maximum keys or key pairs in one `Destination.moveMany`, `deleteMany` or `headMany` call, and maximum outcomes in one reply. |
| [`MAX_CHANGES_CURSOR_BYTES`](#max_changes_cursor_bytes) | constant | Maximum bytes of a `Destination.changes` cursor. |
| [`MAX_CHANGES_PAGE`](#max_changes_page) | constant | Maximum changes in one `Destination.changes` page. |
| [`MAX_CHECKPOINT_BYTES`](#max_checkpoint_bytes) | constant | Maximum job / event checkpoint payload size (bytes). |
| [`MAX_LIST_PAGE`](#max_list_page) | constant | Maximum objects in one `Destination.list` page. |
| [`MAX_PLUGIN_MIGRATION_OPS`](#max_plugin_migration_ops) | constant | Maximum already-separated operations in one plugin-owned migration. |
| [`MAX_PLUGIN_MIGRATION_REGISTRATION_BYTES`](#max_plugin_migration_registration_bytes) | constant | Maximum aggregate UTF-8 bytes of plugin migration ids plus SQL in one `databaseMigrations` registration. |
| [`MAX_PLUGIN_MIGRATION_TOTAL_OPS`](#max_plugin_migration_total_ops) | constant | Maximum already-separated operations across one `databaseMigrations` registration. |
| [`MAX_SCALAR_BYTES`](#max_scalar_bytes) | constant | Maximum decoded size of an ordinary RPC scalar value (not a stream window). |
| [`MAX_SOCKET_ATTACHMENT_BYTES`](#max_socket_attachment_bytes) | constant | Largest per-socket attachment the host keeps for a sleeping guest. |
| [`MAX_TAIL_ITEM_LOGS`](#max_tail_item_logs) | constant |  |
| [`MAX_SOCKET_FRAME_BYTES`](#max_socket_frame_bytes) | constant | Largest WebSocket message, text or binary, that `Sockets.send` accepts or `SocketHandler.message` delivers. |
| [`MAX_STREAM_WINDOW_BYTES`](#max_stream_window_bytes) | constant | Maximum bytes returned by one `ByteSource.pull` (flow-control window). |
| [`MAX_WEBHOOK_LEASE_ID_BYTES`](#max_webhook_lease_id_bytes) | constant | Longest `WebhookDelivery.leaseId`, in bytes. |
| [`MAX_WEBHOOK_NAME_BYTES`](#max_webhook_name_bytes) | constant | Longest `[[webhooks]]` name, in bytes. |
| [`MAX_WEBHOOK_PULL_BATCH`](#max_webhook_pull_batch) | constant | Most deliveries one `Webhooks.pull` returns. |
| [`MAX_WEBHOOK_VISIBILITY_MS`](#max_webhook_visibility_ms) | constant | Longest `Webhooks.pull` visibility timeout, in milliseconds (12 hours). |
| [`OBSERVABILITY_DATA_POINT_EVENT`](#observability_data_point_event) | constant | The event name of every log record in a `dataPoints` batch: one record is one custom data point, its time the point's, its attributes `bookclerk.plugin`, `bookclerk.dataset`, `index1`, `blob1` onwards, `double1` onwards and `_sample_interval`. |
| [`PRODUCT_API_VERSION`](#product_api_version) | constant | Product ABI version (`plugin.toml` `api_version` / `describe().apiVersion`). |
| [`DataPointValue`](#datapointvalue) | constant | A blob or index value: text, bytes, or `None`. |
| [`SYSLOG_DEFAULT_MAX_BYTES`](#syslog_default_max_bytes) | constant |  |
| [`SYSLOG_DEFAULT_SD_ID`](#syslog_default_sd_id) | constant |  |
| [`SYSLOG_MIN_MAX_BYTES`](#syslog_min_max_bytes) | constant |  |
| [`TAIL_HOST_SCRIPT_NAME`](#tail_host_script_name) | constant |  |
| [`STREAM_COPY_COMMAND`](#stream_copy_command) | constant | The job command type `stream_copy` runs. |

## Classes

### AdapterDatabaseSession

```python
class AdapterDatabaseSession
```

Host ↔ database adapter session (`capabilities` + typed `execute`).

The restore / identity methods are optional; the base class raises
`unsupported` for each.

#### AdapterDatabaseSession.capabilities

```python
async def capabilities(self) -> Any
```

Typed SQL-contract advertisement.

#### AdapterDatabaseSession.execute

```python
async def execute(self, _request: ExecuteRequest) -> ExecuteReply
```

Typed atomic batch (`ExecuteRequest` → `ExecuteReply`).

#### AdapterDatabaseSession.executeStreamed

```python
async def executeStreamed(self, _request: abi.AdapterExecuteRequest) -> Any
```

The same atomic batch as `execute`, answered as `ExecuteStreamFrame` bytes.

The frames are counted against the advertised `maxStreamedResultBytes`
/ `maxStreamedResultRows`; adapters that advertise `0` for both
keep this default, which answers `unsupported`. The request carries
the proven statements plus `isolation` and `receipt`, like the
adapter-side `execute` envelope.

Return the frames whole as `bytes`, or a function the SDK calls when
the host reads the reply (returning `bytes` or an async iterable of
`bytes`), so a read runs and leaves the isolate while the host
drains it. Frames past one scalar (`MAX_SCALAR_BYTES`) travel as a
stream either way. A batch that writes must commit before it answers,
so no tentative row is ever sent.
`db_value.execute_adapter_batch_streamed` does both: it answers a
small read-only batch inline, streams a larger one, and commits any
other batch, with its replay receipt, first.

**Returns**

The frames, or a function that makes them on the host's read.

#### AdapterDatabaseSession.close

```python
async def close(self) -> None
```

Close the session.

#### AdapterDatabaseSession.bootstrap

```python
async def bootstrap(self) -> Any
```

Bootstrap-only diagnostic metadata (`DbBootstrap`).

#### AdapterDatabaseSession.exportIdentity

```python
async def exportIdentity(self) -> list[Any]
```

Identity high-water marks for a logical export (`IdentityHighWater` rows).

#### AdapterDatabaseSession.importIdentity

```python
async def importIdentity(self, _rows: list[Any]) -> None
```

Restore identity high-water marks after a logical import.

#### AdapterDatabaseSession.listUserRelations

```python
async def listUserRelations(self) -> list[str]
```

Names of user relations the host may drop before a restore.

#### AdapterDatabaseSession.prepareUnitRestore

```python
async def prepareUnitRestore(self) -> None
```

Prepare the engine for a unit restore.

#### AdapterDatabaseSession.dropUserRelations

```python
async def dropUserRelations(self, _names: list[str]) -> None
```

Drop the named user relations.

#### AdapterDatabaseSession.assertRestoreConstraints

```python
async def assertRestoreConstraints(self) -> None
```

Re-check constraints after a unit restore.

#### AdapterDatabaseSession.openReadView

```python
async def openReadView(self) -> Any
```

Open one consistent, read-only view of this unit for backup capture.

Every read through `executeOnHandle` and `exportHandleIdentity`
must see the same point in time. Adapters that advertise
`consistentBackupRead` implement it their own way.

**Returns**

A `DbUnitHandle` (`id`, `replacesInPlace` false).

#### AdapterDatabaseSession.openStagedUnit

```python
async def openStagedUnit(self) -> Any
```

Open a fresh, empty staging unit beside the live one for restore.

Writes land only in the staging unit until `commitStagedUnit`.
Adapters that advertise `atomicUnitRestore` implement it.

**Returns**

A `DbUnitHandle` saying whether committing replaces in place.

#### AdapterDatabaseSession.executeOnHandle

```python
async def executeOnHandle(self, _handle: str, _request: abi.AdapterExecuteRequest) -> Any
```

Run one atomic batch on a read view (reads only) or a staged unit.

**Args**

- `_handle`: `DbUnitHandle.id` from this session.
- `_request`: Proven statements plus isolation and receipt.

**Returns**

The `ExecuteReply`.

#### AdapterDatabaseSession.exportHandleIdentity

```python
async def exportHandleIdentity(self, _handle: str) -> list[Any]
```

Identity high-water marks as the handle sees them.

**Args**

- `_handle`: `DbUnitHandle.id` from this session.

**Returns**

One `IdentityHighWater` row per identity column.

#### AdapterDatabaseSession.importHandleIdentity

```python
async def importHandleIdentity(self, _handle: str, _rows: list[Any]) -> None
```

Apply identity high-water marks to a staged unit.

**Args**

- `_handle`: Staged `DbUnitHandle.id` from this session.
- `_rows`: High-water rows to apply.

#### AdapterDatabaseSession.assertHandleConstraints

```python
async def assertHandleConstraints(self, _handle: str) -> None
```

Fail unless every constraint of the staged unit holds.

**Args**

- `_handle`: Staged `DbUnitHandle.id` from this session.

#### AdapterDatabaseSession.commitStagedUnit

```python
async def commitStagedUnit(self, _handle: str) -> Any
```

Atomically make the staged unit the live unit and close the handle.

**Args**

- `_handle`: Staged `DbUnitHandle.id` from this session.

**Returns**

A `StagedUnitCommit`; `unitRef` is empty for an in-place swap.

#### AdapterDatabaseSession.closeHandle

```python
async def closeHandle(self, _handle: str) -> None
```

Release a handle: a view, snapshot or transaction, or a staged unit.

A transaction rolls back and an uncommitted staged unit is
discarded. Unknown or already-closed handles are success.

**Args**

- `_handle`: `DbUnitHandle.id` from this session.

#### AdapterDatabaseSession.subscribe

```python
async def subscribe(self, _channels: list[str]) -> Any
```

Start listening for commit hints on `channels`; optional.

Adapters that advertise `nativeSubscriptions` implement it. Answer
only once the subscription is listening, so a commit after it is
never missed. Channels are 1 to 32 bytes of `a`-`z`, `0`-`9`
and `_`, starting with a letter, at most
`MAX_SUBSCRIPTION_CHANNELS` of them.

**Args**

- `_channels`: The channels to hear, as the host names them.

**Returns**

A `DbSubscription` (`id`), already listening.

#### AdapterDatabaseSession.awaitNotifications

```python
async def awaitNotifications(self, _subscription: str, _wait_ms: int) -> Any
```

Wait up to `wait_ms` for commit hints on a subscription.

Answer at once with what arrived since the last answer, each channel
once, or with empty `channels` when the wait ends (at most
`MAX_NOTIFICATION_WAIT_MS`). Set `resynced` when hints may have
been lost (a reconnected listener), so the host re-reads everything.

**Args**

- `_subscription`: `DbSubscription.id` from this session.
- `_wait_ms`: Longest wait, in milliseconds.

**Returns**

A `DbNotifications` (`channels`, `resynced`).

#### AdapterDatabaseSession.unsubscribe

```python
async def unsubscribe(self, _subscription: str) -> None
```

Stop a subscription. Unknown or already-closed ids are success.

**Args**

- `_subscription`: `DbSubscription.id` from this session.

#### AdapterDatabaseSession.openSnapshot

```python
async def openSnapshot(self, _lifetime_millis: int) -> Any
```

Open a read-only snapshot fixed at one point in time.

Batches through `executeOnHandle` may only `SELECT`; the adapter
ends the snapshot when its lifetime passes. Optional: adapters that
advertise `maxSnapshotMillis` override it.

**Args**

- `_lifetime_millis`: Requested lifetime (`0` = 30 s), clamped to `maxSnapshotMillis`.

**Returns**

A `DbUnitHandle` with an unguessable id scoped to this session.

#### AdapterDatabaseSession.beginTransaction

```python
async def beginTransaction(self, _lifetime_millis: int, _label: str) -> Any
```

Begin a serializable read-write transaction on one connection.

Batches through `executeOnHandle` run in order inside it; when the
lifetime passes before commit is sent, the adapter rolls back and
refuses further calls. Optional: adapters that advertise
`maxTransactionMillis` override it.

**Args**

- `_lifetime_millis`: Requested lifetime (`0` = 2 s), clamped to `maxTransactionMillis`.
- `_label`: Host operation name, for the adapter's logs only.

**Returns**

A `DbUnitHandle` with an unguessable id scoped to this session.

#### AdapterDatabaseSession.commitTransaction

```python
async def commitTransaction(self, _handle: str) -> None
```

Commit a transaction and close its handle.

Returning means committed. Raise `outcome_unknown` when commit was
sent but its result never came back, `transaction_aborted` for a
retryable confirmed rollback, and any other error for a confirmed
rollback of this commit. A handle the session no longer holds
answers `not_found`, which never resolves an earlier
`outcome_unknown` for it: the host reconciles that from its
receipt.

**Args**

- `_handle`: Transaction `DbUnitHandle.id` from this session.

#### AdapterDatabaseSession.rollbackTransaction

```python
async def rollbackTransaction(self, _handle: str) -> None
```

Roll a transaction back and close its handle.

Unknown, expired or already-closed transactions are success.

**Args**

- `_handle`: Transaction `DbUnitHandle.id` from this session.

### BookclerkEntrypoint

```python
class BookclerkEntrypoint(WorkerEntrypoint)
```

Default-export base for `api_version = 3` Python Workers guests.

Optional trigger methods: `event(batch)` (for `[[events.consumers]]`),
`queue(batch)` (for `[[queues.consumers]]`), `scheduled(controller)`
(for `[triggers] crons`) and `job(job)` (for `[triggers] jobs`);
optional `describe()`
(presentation fields beyond `plugin.toml`), `database_migrations(binding)`,
and `shutdown()`. Return plain Python values; the SDK converts them.

The `bookclerk*` methods are the adapter-facing dispatch surface; authors
neither call nor override them.

#### BookclerkEntrypoint.fetch

```python
async def fetch(self, _request=None)
```

Reject HTTP fetch — workerd guests are Workers-RPC only.

**Args**

- `_request`: Incoming HTTP request (unused by the default stub).

**Returns**

A 404 `Response`.

#### BookclerkEntrypoint.bookclerkSettle

```python
async def bookclerkSettle(self, method: Any='', args: Any=None) -> Any
```

Adapter entry for every dispatch method: run it and settle the outcome.

**Args**

- `method`: One of the `bookclerk*` dispatch methods below.
- `args`: That method's arguments, as one list.

**Returns**

`{"ok": value}` or `{"err": {"code", "message", "details"}}`.

#### BookclerkEntrypoint.bookclerkDescribe

```python
async def bookclerkDescribe(self)
```

Adapter dispatch: the author's optional `describe()` (or `None`).

#### BookclerkEntrypoint.bookclerkEvent

```python
async def bookclerkEvent(self, context=None, wire_batch=None)
```

Adapter dispatch: deliver one `EventBatch` to `event(batch)`.

**Raises**

- `PluginError`: `unsupported` when the author defines no `event`.

#### BookclerkEntrypoint.bookclerkQueue

```python
async def bookclerkQueue(self, context=None, wire_batch=None)
```

Adapter dispatch: deliver one `QueueBatch` to `queue(batch)`.

**Raises**

- `PluginError`: `unsupported` when the author defines no `queue`.

#### BookclerkEntrypoint.bookclerkScheduled

```python
async def bookclerkScheduled(
    self,
    context: Any=None,
    wire_controller: Any=None,
    cancel: Any=None,
) -> None
```

Adapter dispatch: run one cron fire through `scheduled(controller)`.

The handler receives a [`ScheduledController`](#scheduledcontroller). Returning
completes the fire; raising has the host retry the same fire.

**Args**

- `context`: Granted bindings for this invocation.
- `wire_controller`: Wire `ScheduledController`.
- `cancel`: Host cancel watch for this fire, when the host sent one.

**Raises**

- `PluginError`: `unsupported` when the author defines no `scheduled`.

#### BookclerkEntrypoint.bookclerkSocketMessage

```python
async def bookclerkSocketMessage(self, context: Any=None, wire: Any=None) -> Any
```

Adapter dispatch: one host-held socket message to `web_socket_message(ws, message)`.

Text arrives as `str`, binary as `bytes`. The handler may return
`{"poll_events": True}` (or `pollEvents`) when the message announced
something `poll_events` hands over, such as a new user; the host then
polls now instead of at its next scheduled poll.

**Returns**

The wire `SocketMessageOk`: `{"pollEvents": bool}`.

**Raises**

- `PluginError`: `unsupported` when the author defines no handler.

#### BookclerkEntrypoint.bookclerkSocketClosed

```python
async def bookclerkSocketClosed(self, context: Any=None, wire: Any=None) -> None
```

Adapter dispatch: a host-held socket closed, to `web_socket_close(ws, code, reason, was_clean)`.

Without a handler the close is acknowledged and ignored.

#### BookclerkEntrypoint.bookclerkWebhookDelivered

```python
async def bookclerkWebhookDelivered(self, context: Any=None, wire: Any=None) -> None
```

Adapter dispatch: the host stored requests, to `webhook_delivered(name, waiting)`.

Without a handler the call is acknowledged and ignored; the plugin
pulls on its own schedule.

#### BookclerkEntrypoint.bookclerkWebhookRequest

```python
async def bookclerkWebhookRequest(self, context: Any=None, wire: Any=None) -> Any
```

Adapter dispatch: answer one verified request, to `webhook_request(request)`.

Serves `[[webhooks]]` rows with `respond = true`. The handler gets an
[`IncomingWebhookRequest`](#incomingwebhookrequest) and returns a [`WebhookAnswer`](#webhookanswer).
Raising, or defining no handler, answers the sender with 503.

**Returns**

The wire `WebhookResponse`.

**Raises**

- `PluginError`: `unsupported` when the author defines no handler.

#### BookclerkEntrypoint.bookclerkJob

```python
async def bookclerkJob(self, context=None, invocation=None, granted=None)
```

Adapter dispatch: run one durable job through `job(controller)`.

**Raises**

- `PluginError`: `unsupported` when the author defines no `job`.

#### BookclerkEntrypoint.bookclerkDatabaseMigrations

```python
async def bookclerkDatabaseMigrations(self, binding='')
```

Adapter dispatch: the author's `database_migrations(binding)` (or `[]`).

#### BookclerkEntrypoint.bookclerkShutdown

```python
async def bookclerkShutdown(self)
```

Adapter dispatch: the author's optional `shutdown()`.

### CliEntrypoint

```python
class CliEntrypoint(NamedEntrypoint)
```

`cli` entrypoint (`PluginCli`): `describe()` → `CliSchema`, `invoke(params)` → `CliInvokeResult`.

#### CliEntrypoint.describe

```python
async def describe(self)
```

Guest CLI schema (`{"commands": []}` when the guest has no CLI).

#### CliEntrypoint.invoke

```python
async def invoke(self, _params: abi.CliInvokeParams)
```

Invoke a guest CLI command (use [`cli_args`](#cli_args) / [`json_payload`](#json_payload)).

### DatabaseAdapterEntrypoint

```python
class DatabaseAdapterEntrypoint(NamedEntrypoint)
```

`databaseAdapter` entrypoint: opens typed SQL sessions for the host library.

The adapter isolate drives sessions through two dispatch verbs on
`bookclerkInvoke`: `openSession` returns a fresh session id, and
`session(id, method, *params)` calls `method` on the retained
[`AdapterDatabaseSession`](#adapterdatabasesession); `close` releases the entry. A streamed
answer past one scalar, or made on the host's read, stays in this isolate
behind a marker (`prepare_streamed_frames`), and `openFetchStream`,
`releaseFetchStreams` and `fetchStreamFailure` serve it as they serve
a storefront's files.

#### DatabaseAdapterEntrypoint.openSession

```python
async def openSession(self)
```

Open an [`AdapterDatabaseSession`](#adapterdatabasesession).

#### DatabaseAdapterEntrypoint.dropUnit

```python
async def dropUnit(self, _unit_ref: str)
```

Physically drop one provisioned binding unit.

**Args**

- `_unit_ref`: Adapter-native unit identity.

**Returns**

`None` when the unit is dropped.

**Raises**

- `PluginError`: `unsupported` unless a subclass implements the drop.

#### DatabaseAdapterEntrypoint.bookclerkInvoke

```python
async def bookclerkInvoke(self, context=None, method='', *args)
```

Adapter dispatch: `openSession` → session id; `dropUnit`; `session` → call on a retained session.

**Args**

- `context`: Granted bindings for this invocation.
- `method`: `openSession`, `dropUnit`, `session`, or a stream body verb.
- `*args`: For `session`: `(id, session_method, *params)`.

**Returns**

The session id (`str`) for `openSession`, else the session
method result converted with [`js`](#js).

**Raises**

- `PluginError`: `invalid_params` for an unknown session id, `unsupported` for a method outside the session surface.

### EventBatch

```python
class EventBatch
```

One `event(batch)` delivery (`EventBatch` struct), Workers `MessageBatch`-shaped.

#### EventBatch.__init__

```python
def __init__(self, events: Any, invocation: dict[str, Any] | None=None) -> None
```

#### EventBatch.type

```python
@property
def type(self) -> str
```

Event type shared by the batch (`""` when mixed or empty).

#### EventBatch.ack_all

```python
def ack_all(self) -> None
```

Acknowledge every message.

#### EventBatch.retry_all

```python
def retry_all(self, **options: Any) -> None
```

Retry every message with the same [`EventMessage.retry`](#eventmessageretry) options.

**Args**

- `**options`: Keyword arguments forwarded to [`EventMessage.retry`](#eventmessageretry).

### EventsBinding

```python
class EventsBinding
```

`EVENTS` binding, present when `plugin.toml` declares `[[events.producers]]`.

Implements the generated [`EventPublisher`](abi.md#eventpublisher)
protocol: each method takes the ABI request dict and returns the ABI
reply union, `{"ok": ...}` or ``{"err": {"code", "message",
"details"}}``, rather than raising. The adapter isolate owns the events
grant; this wrapper converts Python values into the JS values it expects.

#### EventsBinding.__init__

```python
def __init__(self, stub: Any, scopes: Sequence[str]=()) -> None
```

#### EventsBinding.granted

```python
def granted(self, scope: str) -> bool
```

Say whether an Administrator approved a consent scope.

Lets the plugin turn off what it cannot do without the scope. Asks
nothing of the host, which enforces the scopes either way.
`EVENTS` itself is absent when no event scope was approved.

**Args**

- `scope`: Scope name, such as `activity.progress.identity:read`.

**Returns**

`True` when the scope is approved, by name or, for one limited
to a publisher (`plugins.price_dropped@<plugin key>:read`),
through the one for every publisher.

#### EventsBinding.publish

```python
async def publish(self, event: abi.PluginEvent) -> abi.PublishReply
```

Append one event to the outbox (`env.EVENTS.publish`).

**Args**

- `event`: `eventType` (a `[[events.producers]]` type), `schemaVersion`, `deduplicationKey`, `payload` (`bytes`, or a JSON value the adapter encodes), `occurredAtUnixMs`, `correlationId` and `causationId`.

**Returns**

`{"ok": {"eventId", "duplicate"}}`, or `{"err": ...}` with
`forbidden` for an ungranted type, `payload_too_large` past
`MAX_EVENT_PAYLOAD_BYTES`, or `invalid_params`.

#### EventsBinding.read

```python
async def read(self, request: abi.EventReadRequest | None=None) -> abi.EventReadReply
```

Read one page of past events this instance subscribes to (`env.EVENTS.read`).

**Args**

- `request`: `after` (cursor), `sinceUnixMs`, `types` and `limit`; omitted fields take their zero values.

**Returns**

``{"ok": {"events", "cursor", "more", "expiredEventIds",
"truncated"}}`, or `{"err": ...}` with `forbidden`` for an
unconsented type, `invalid_cursor` for a stale cursor, or
`invalid_params`.

### EventMessage

```python
class EventMessage
```

One delivered domain event.

Exactly one outcome is recorded per message; the first of `ack` /
`retry` / `reject` / `dead_letter` / `suspend` wins and later calls
are ignored (as with Workers queue messages). Messages left untouched are
acked when `event()` returns and retried when it raises.

#### EventMessage.__init__

```python
def __init__(self, event: Any) -> None
```

#### EventMessage.json

```python
def json(self) -> Any
```

Decode `body` as JSON (`{}` for an empty body).

**Returns**

The parsed payload.

#### EventMessage.result

```python
@property
def result(self) -> dict[str, Any] | None
```

Recorded wire `EventResult` (flat `{"kind": ...}`), or `None` while undecided.

#### EventMessage.ack

```python
def ack(self) -> None
```

Mark handled; the host marks the event delivered.

#### EventMessage.retry

```python
def retry(
    self,
    *,
    retry_at: datetime | int | float | None=None,
    delay_seconds: float=0,
    reason: str='',
) -> None
```

Redeliver later.

**Args**

- `retry_at`: Explicit earliest redelivery instant (`datetime` or Unix ms).
- `delay_seconds`: Delay from now; ignored when `retry_at` is set.
- `reason`: Short operator-facing reason.

#### EventMessage.reject

```python
def reject(self, reason: str='') -> None
```

Stop delivering; the host records `reason`.

**Args**

- `reason`: Short operator-facing reason.

#### EventMessage.dead_letter

```python
def dead_letter(self, reason: str='') -> None
```

Park for operator review.

**Args**

- `reason`: Short operator-facing reason.

#### EventMessage.suspend

```python
def suspend(
    self,
    *,
    checkpoint: Any=None,
    checkpoint_schema_version: int=1,
    wake_at: datetime | int | float | None=None,
    wake_on_event_type: str='',
    wake_on_filter: Any=None,
) -> None
```

Release with a bounded checkpoint; the host redelivers later.

**Args**

- `checkpoint`: JSON-serializable checkpoint (at most `MAX_CHECKPOINT_BYTES`).
- `checkpoint_schema_version`: Schema version of `checkpoint`.
- `wake_at`: Earliest resume instant (`datetime` or Unix ms).
- `wake_on_event_type`: Also wake when an event of this type arrives.
- `wake_on_filter`: Host-owned payload filter for wake events.

**Raises**

- `PluginError`: `payload_too_large` when the checkpoint exceeds the cap.

### GuestDatabase

```python
class GuestDatabase
```

Host-granted SQL transport behind a named `[[databases]]` binding.

#### GuestDatabase.execute

```python
async def execute(self, _request: ExecuteRequest) -> ExecuteReply
```

Host-mediated typed batch (`ExecuteRequest` → `ExecuteReply`).

#### GuestDatabase.execute_streamed

```python
async def execute_streamed(self, _request: ExecuteRequest) -> bytes | AsyncIterable[bytes]
```

The same batch answered as `ExecuteStreamFrame` bytes.

The reply is counted against the session's `maxStreamedResultBytes`
/ `maxStreamedResultRows` instead of the inline caps, so a result
past them still arrives whole.

**Returns**

Every frame, concatenated, or the frames as a byte stream.

**Raises**

- `PluginError`: `unsupported` on a host that predates the method.

#### GuestDatabase.close

```python
async def close(self) -> None
```

Close the grant.

#### GuestDatabase.limits

```python
async def limits(self) -> DbCapabilities
```

Negotiated limits of this session (`DbCapabilities`).

**Returns**

The adapter's capability advertisement for this session.

**Raises**

- `PluginError`: `unsupported` on a host that predates the method.

### HostWebSocket

```python
class HostWebSocket
```

One host-held WebSocket, shaped like a hibernatable Workers `WebSocket`.

The broker owns the connection; this handle only names it, so it stays
valid across invocations and the guest may sleep between messages.

**Attributes**

- `id`: Socket id the host assigned (`connect` / `get_web_sockets`).
- `url`: URL the socket dialed, without credentials.
- `protocol`: Subprotocol the server chose, or an empty string.

#### HostWebSocket.__init__

```python
def __init__(self, stub: Any, fields: Any) -> None
```

#### HostWebSocket.send

```python
async def send(self, message: str | bytes) -> None
```

Send one message.

**Args**

- `message`: `str` (text frame) or bytes (binary frame), at most `MAX_SOCKET_FRAME_BYTES` bytes.

#### HostWebSocket.close

```python
async def close(self, code: int=0, reason: str='') -> None
```

Close the socket.

**Args**

- `code`: Close code; `0` sends 1000.
- `reason`: Close reason, at most 123 UTF-8 bytes.

#### HostWebSocket.serialize_attachment

```python
async def serialize_attachment(self, value: Any) -> None
```

Store a JSON value with the socket, handed back with every message.

**Args**

- `value`: JSON-serializable value of at most `MAX_SOCKET_ATTACHMENT_BYTES` encoded bytes; `None` clears it.

#### HostWebSocket.set_heartbeat

```python
async def set_heartbeat(self, heartbeat: SocketHeartbeat | None) -> None
```

Have the host send a message on a timer while the guest sleeps.

For a server that expects heartbeats from its client. Calling it again
replaces the message; a heartbeat whose interval stays the same keeps
its timer, so a guest can update a sequence number in the message each
time it handles one.

**Args**

- `heartbeat`: What to send and when, or `None` to stop.

#### HostWebSocket.deserialize_attachment

```python
def deserialize_attachment(self) -> Any
```

The stored attachment value, or `None` when none is set.

### IncomingWebhookRequest

```python
@dataclass(frozen=True)
class IncomingWebhookRequest
```

One verified request for a `[[webhooks]]` row with `respond = true`.

**Attributes**

- `name`: The `[[webhooks]]` row.
- `timestamp`: When the host received the request.
- `deadline`: When the host stops waiting and answers the sender with 504. Work that takes longer belongs in a queue or a job.
- `headers`: Kept request headers, lowercase names: those the row lists, plus `content-type`.
- `body`: Request body as received.

### JobController

```python
class JobController
```

Everything one job invocation may touch.

Carries the durable envelope, `input` / `output` streams, `progress()`,
`cancelled`, and the terminal-outcome recorders `suspend()` /
`retry_later()`. Returning normally without a recorded outcome completes
the job; raising rejects it (`unavailable` / `deadline_exceeded` errors
are retryable, `cancelled` is cancelled).

#### JobController.__init__

```python
def __init__(self, invocation: Any, granted: Any=None) -> None
```

#### JobController.json

```python
def json(self) -> Any
```

Decode `payload_json` (`{}` when empty).

**Returns**

The parsed job payload.

#### JobController.progress

```python
async def progress(self, percent: float, message: str='') -> None
```

Report `percent` in `0..=100` with an operator-facing `message`.

**Args**

- `percent`: Completion percentage.
- `message`: Operator-facing status text.

#### JobController.result

```python
@property
def result(self) -> dict[str, Any] | None
```

Recorded terminal outcome (flat `{"kind": ...}`), or `None` while running.

#### JobController.suspend

```python
def suspend(
    self,
    *,
    checkpoint: Any=None,
    checkpoint_schema_version: int=1,
    wake_at: datetime | int | float | None=None,
) -> None
```

Release with a bounded checkpoint; the host resumes at `wake_at`.

**Args**

- `checkpoint`: JSON-serializable checkpoint (at most `MAX_CHECKPOINT_BYTES`).
- `checkpoint_schema_version`: Schema version of `checkpoint`.
- `wake_at`: Earliest resume instant (`datetime` or Unix ms).

**Raises**

- `PluginError`: `payload_too_large` when the checkpoint exceeds the cap.

#### JobController.retry_later

```python
def retry_later(
    self,
    *,
    retry_at: datetime | int | float | None=None,
    reason: str='',
) -> None
```

Give up this attempt and let the host retry at `retry_at` (or its default).

**Args**

- `retry_at`: Earliest retry instant (`datetime` or Unix ms).
- `reason`: Short operator-facing reason.

#### JobController.cancel

```python
def cancel(self) -> None
```

Host-side cancellation observed (adapter-internal).

### Bucket

```python
class Bucket
```

`[[buckets]]` binding (`env.<BINDING>`): R2-bucket-shaped object storage.

The operator maps the binding to a folder of one storage destination on
the consent form; keys are relative to that folder and can never reach
outside it. Every call goes through the host's storage backend. The
adapter isolate owns the bucket grant; this wrapper converts Python
values into the JS values the adapter stub expects.

#### Bucket.__init__

```python
def __init__(self, stub: Any) -> None
```

#### Bucket.head

```python
async def head(self, key: str) -> dict[str, Any] | None
```

Metadata for one key.

**Args**

- `key`: Key inside the bucket (`/`-separated segments).

**Returns**

`{"key", "size", "contentType"?, "etag"?, "modifiedAtMs"?}`, or
`None` when the key does not exist.

#### Bucket.list

```python
async def list(self, *, prefix: str='', cursor: str='', limit: int=0) -> dict[str, Any]
```

List keys in lexical order, one page at a time.

**Args**

- `prefix`: Only keys starting with this prefix (may end mid-segment).
- `cursor`: `nextCursor` from the previous page.
- `limit`: Most keys to return (host default when 0).

**Returns**

`{"objects": [{"key", "size", ...}], "nextCursor"?: str}`.

#### Bucket.get

```python
async def get(
    self,
    key: str,
    *,
    offset: int | None=None,
    length: int | None=None,
) -> dict[str, Any]
```

Stream one object, or a byte range of it.

**Args**

- `key`: Key inside the bucket.
- `offset`: First byte to read.
- `length`: Most bytes to read from `offset`.

**Returns**

`{"meta": {"key", "size", ...}, "body": AsyncIterator[bytes]}`.

**Raises**

- `PluginError`: `not_found` when the key does not exist.

#### Bucket.put

```python
async def put(
    self,
    key: str,
    body: bytes | str | AsyncIterator[bytes],
    *,
    content_type: str | None=None,
    content_length: int | None=None,
) -> dict[str, Any]
```

Write one object, replacing any previous one.

**Args**

- `key`: Key inside the bucket.
- `body`: `bytes`, `str` (UTF-8) or an async iterator of `bytes`, which streams without being held whole in memory.
- `content_type`: MIME type to store with the object.
- `content_length`: Exact length, when known ahead of a stream.

**Returns**

`{"key", "bytesWritten", "etag"?}`.

#### Bucket.delete

```python
async def delete(self, key: str) -> None
```

Delete one key; a missing key is not an error.

### MetricsDataset

```python
class MetricsDataset
```

`[[metrics.datasets]]` binding (`env.<BINDING>`), shaped like Workers Analytics Engine.

The host aggregates each point into OTLP metrics named
`<dataset>.<double name>`, with the blobs as attributes, and sends them
to every observability destination that takes metrics.
[`write_data_point`](#metricsdatasetwrite_data_point) checks a point at once and raises for a bad one,
then buffers it; the buffer is sent once the handler yields, and the
dispatch waits for it before it answers, so a handler never awaits a
write. One invocation writes at most `MAX_DATA_POINTS_PER_INVOCATION`
points across its dataset bindings.

#### MetricsDataset.__init__

```python
def __init__(self, stub: Any, budget: _DataPointBudget) -> None
```

#### MetricsDataset.write_data_point

```python
def write_data_point(self, point: Mapping[str, Any] | None=None) -> None
```

Write one data point; returns at once.

**Args**

- `point`: `blobs` (attributes, at most 20 and 16 KiB together), `doubles` (values, at most 20, each finite) and `indexes` (the sampling key, at most one of at most 96 bytes).

**Raises**

- `PluginError`: `invalid_params` for a point past a limit, `limit_exceeded` past `MAX_DATA_POINTS_PER_INVOCATION` points in one invocation.

### KvNamespace

```python
class KvNamespace
```

`[[kv_namespaces]]` binding (`env.<BINDING>`): Workers `KVNamespace`-shaped storage.

The host serves the namespace from the library database, scoped to this
plugin and the namespace the row names, so values follow the instance
across hosts. The adapter isolate owns the kv grant; this wrapper converts
Python values into the JS values the adapter stub expects.

#### KvNamespace.__init__

```python
def __init__(self, stub: Any) -> None
```

#### KvNamespace.get

```python
async def get(self, key: str, type: str='text') -> Any
```

Read one key.

**Args**

- `key`: Key, at most `MAX_KV_KEY_BYTES` UTF-8 bytes.
- `type`: `text` (`str`), `json` (decoded value), or `bytes`.

**Returns**

The value, or `None` when absent or expired.

#### KvNamespace.get_with_metadata

```python
async def get_with_metadata(self, key: str, type: str='text') -> tuple[Any, Any]
```

Read one key with its metadata.

**Args**

- `key`: Key to read.
- `type`: `text`, `json`, or `bytes`.

**Returns**

`(value, metadata)`; both `None` when absent.

#### KvNamespace.put

```python
async def put(
    self,
    key: str,
    value: str | bytes,
    *,
    expiration: int | None=None,
    expiration_ttl: int | None=None,
    metadata: Any=None,
) -> None
```

Write one key, replacing any previous value and metadata.

**Args**

- `key`: Key to write.
- `value`: `str` (stored as UTF-8) or `bytes`.
- `expiration`: Absolute expiry in seconds since the Unix epoch.
- `expiration_ttl`: Relative expiry in seconds from the write.
- `metadata`: JSON-serializable metadata.

#### KvNamespace.delete

```python
async def delete(self, key: str) -> None
```

Delete one key; a missing key is not an error.

#### KvNamespace.list

```python
async def list(self, *, prefix: str='', cursor: str='', limit: int=0) -> dict[str, Any]
```

List keys in lexical order, one page at a time.

**Args**

- `prefix`: Only keys starting with this prefix.
- `cursor`: Cursor from a previous page.
- `limit`: Most keys to return (host default when 0).

**Returns**

`{"keys": [{"name", "expiration"?, "metadata"?}], "list_complete": bool, "cursor"?: str}`.

### MediaDownloadEntrypoint

```python
class MediaDownloadEntrypoint(NamedEntrypoint)
```

`covers` entrypoint: downloads cover images for the host.

The host passes a `sink` destination; put the body for `urls[i]` under
the key `str(i)` and return one `DownloadResult` per URL, in request
order. The host sniffs, decodes and re-encodes every body.

#### MediaDownloadEntrypoint.health

```python
async def health(self) -> abi.HealthOk
```

Liveness / readiness probe (`HealthOk`).

#### MediaDownloadEntrypoint.downloadMedia

```python
async def downloadMedia(
    self,
    _params: abi.MediaDownloadParams,
    _sink: Any,
) -> list[abi.DownloadResult]
```

Fetch each URL into `_sink` under its index (list of `DownloadResult`).

### MetadataFilesEntrypoint

```python
class MetadataFilesEntrypoint(NamedEntrypoint)
```

`metadataFiles` entrypoint: reads and writes metadata files for the host.

The host reads every file, chooses every path and writes every result, so
the entrypoint only converts bytes. Each dialect is a
`[[metadata_files.dialects]]` row in `plugin.toml`; `params["dialect"]`
names the row.

#### MetadataFilesEntrypoint.health

```python
async def health(self) -> abi.HealthOk
```

Liveness / readiness probe (`HealthOk`).

#### MetadataFilesEntrypoint.parse

```python
async def parse(self, _params: abi.MetadataFileParseParams) -> abi.MetadataFileRecord
```

What one file says (`MetadataFileRecord`).

List every field the file states in `present`, including ones it
states as empty. Raise `invalid_params` for a file the dialect cannot
read.

#### MetadataFilesEntrypoint.render

```python
async def render(self, _params: abi.MetadataFileRenderParams) -> bytes | str
```

The new file: `existing` with `fields` set from `record`.

Everything else in the file is kept; a `str` is written as UTF-8.

### IngressEntrypoint

```python
class IngressEntrypoint(NamedEntrypoint)
```

`ingress` entrypoint: gives the library a public `https` address.

The host starts at most one ingress instance at a time. The Python SDK
serves `[ingress] kind = "direct"` plugins (dynamic DNS, port mapping),
which keep the address current and never receive requests; the `ORIGIN`
binding a relay plugin hands requests to is provided by the TypeScript
SDK only.

#### IngressEntrypoint.start

```python
async def start(self) -> abi.IngressStarted
```

Bring the address up and return it once it serves (`IngressStarted`).

The origin is `https://` and a host name, with no port, path or
trailing slash.

#### IngressEntrypoint.health

```python
async def health(self) -> abi.IngressHealth
```

Whether the address is serving (`IngressHealth`).

#### IngressEntrypoint.stop

```python
async def stop(self) -> None
```

Take the address down; the host stops relying on it after this returns.

### ProvisioningEntrypoint

```python
class ProvisioningEntrypoint(NamedEntrypoint)
```

`provisioning` entrypoint: guided setup at a cloud provider.

The host collects a short-lived grant from the operator (a pasted API
token), hands it to `provision` and stores what it returns: settings
listed in `[provisioning] outputs` and credentials it seals. The grant is
dropped after the call, so return any lasting credential you create. On a
re-run `CONFIG` and `SECRETS` hold the earlier outputs: update or rotate
rather than create again.

#### ProvisioningEntrypoint.provision

```python
async def provision(self, request: abi.ProvisionRequest) -> abi.Provisioned
```

Create (or update) what the instance needs.

**Args**

- `request`: The operator's grant and choices (`inputsJson`, a JSON object keyed by `[provisioning] inputs`).

**Returns**

Settings to store, credentials to seal and summary lines; see
[`provisioned`](#provisioned).

#### ProvisioningEntrypoint.deprovision

```python
async def deprovision(self, request: abi.DeprovisionRequest) -> None
```

Remove what `provision` created; what is already gone is not an error.

**Args**

- `request`: The operator's grant, or kind `none` to use stored secrets.

### MetadataEntrypoint

```python
class MetadataEntrypoint(NamedEntrypoint)
```

`metadata` entrypoint: bibliographic lookups against a public catalog.

Records describe editions; the host decides identity.

#### MetadataEntrypoint.health

```python
async def health(self) -> abi.HealthOk
```

Liveness / readiness probe (`HealthOk`).

#### MetadataEntrypoint.lookup

```python
async def lookup(self, _params: abi.MetadataLookupParams) -> list[abi.MetadataRecord]
```

Records for the editions the identifiers name (list of `MetadataRecord`).

#### MetadataEntrypoint.search

```python
async def search(self, _params: abi.MetadataSearchParams) -> list[abi.MetadataRecord]
```

Records matching a title and author (list of `MetadataRecord`).

#### MetadataEntrypoint.chapters

```python
async def chapters(self, _params: abi.MetadataChaptersParams) -> abi.MetadataChapters
```

Chapter layout of one edition (`MetadataChapters`).

#### MetadataEntrypoint.editions

```python
async def editions(self, _params: abi.MetadataEditionsParams) -> abi.MetadataEditions
```

The work each identifier belongs to and that work's other editions.

The host uses it to place a print or ebook ISBN from a bestseller
list under a work and find the work's audio editions. Answer a group
only for identifiers you could place, echoing the identifier as
sent, and list only editions in `mediaKinds` (any when empty)
(`MetadataEditionsParams` → `MetadataEditions`).

#### MetadataEntrypoint.passages

```python
async def passages(self, _params: abi.MetadataPassagesParams) -> abi.MetadataPassages
```

Free-licensed text about one work, such as a plot summary.

Find the work by its identifiers, never by its title. Answer only in
`languages` (any when empty), as plain text with the page's
`https://` address, its revision id and the text's SPDX licence.
The host embeds the text into the work's narrative vector and keeps
the text with its address, revision and licence
(`MetadataPassagesParams` → `MetadataPassages`).

#### MetadataEntrypoint.person

```python
async def person(self, _params: abi.MetadataPersonParams) -> abi.MetadataPerson
```

Biographies and pictures of one author or narrator.

Find the person by their own `ids` or by following
`workIdentifiers` to the author or narrator with this name; a name
alone answers only where one person is left it can be. Answer
biographies only in `languages` (any when empty), as plain text,
and give each entry the source name and licence its credit line
needs. Return both lists, empty when the person is not known
(`MetadataPersonParams` → `MetadataPerson`).

### NamedEntrypoint

```python
class NamedEntrypoint(WorkerEntrypoint)
```

Base for named entrypoints.

Subclasses list their RPC surface on `bookclerk_methods`; the adapter
reaches them only through `bookclerkInvoke`, which installs the
granted bindings on `env` before dispatching. Method arguments arrive as
plain Python values (`py`) and return values are converted with `js`.

**Fields**

- `bookclerk_methods: tuple[str, ...] = ()`

#### NamedEntrypoint.fetch

```python
async def fetch(self, _request=None)
```

Reject HTTP fetch — workerd guests are Workers-RPC only.

**Args**

- `_request`: Incoming HTTP request (unused by the default stub).

**Returns**

A 404 `Response`.

#### NamedEntrypoint.bookclerkSettle

```python
async def bookclerkSettle(self, method: Any='', args: Any=None) -> Any
```

Adapter entry for `bookclerkInvoke`: run it and settle the outcome.

**Args**

- `method`: `bookclerkInvoke`.
- `args`: Its arguments (granted context, method name, arguments).

**Returns**

`{"ok": value}` or `{"err": {"code", "message", "details"}}`.

#### NamedEntrypoint.bookclerkInvoke

```python
async def bookclerkInvoke(self, context=None, method='', *args)
```

Adapter dispatch: call `method` with the granted bindings installed.

**Raises**

- `PluginError`: `unsupported` for methods outside `bookclerk_methods`.

### ActivityBinding

```python
class ActivityBinding
```

`ACTIVITY` binding, present when an Administrator approved any part of it.

A plugin asks for each part under `[bindings.activity.*]`. A part is
`None` when neither reading nor changing it is approved. Every method
raises [`PluginError`](#pluginerror): `forbidden` for what was not approved,
`invalid_params` for a malformed call, `not_found` for a book or
patron the library does not know, `rate_limited` past
`ACTIVITY_CALLS_PER_MINUTE`, `unavailable` when it is worth trying
again.

**Attributes**

- `wishlist`: The books patrons wish for.
- `follows`: What patrons follow.
- `progress`: How far patrons are, and their shelves.
- `ratings`: The stars patrons gave.
- `reviews`: Which books patrons reviewed.

#### ActivityBinding.__init__

```python
def __init__(self, stub: Any, scopes: list[str]) -> None
```

### DiscoverBinding

```python
class DiscoverBinding
```

`DISCOVER` binding, present when an Administrator approved any part of it.

A plugin asks for `[bindings.discover.search]`,
`[bindings.discover.shelves]` and `[bindings.discover.matches]`. Only
`matches` answers prices, to a patron who may see them. Every method
raises [`PluginError`](#pluginerror) as [`LibraryBinding`](#librarybinding)'s do, with
`DISCOVER_CALLS_PER_MINUTE` as its budget.

**Attributes**

- `shelves`: What the library recommends to a patron; `None` when that is not approved.

#### DiscoverBinding.__init__

```python
def __init__(self, stub: Any, scopes: list[str]) -> None
```

#### DiscoverBinding.search

```python
async def search(
    self,
    query: str,
    *,
    for_patron: str | None=None,
    cursor: str | None=None,
    limit: int | None=None,
) -> abi.StoreBookPage
```

Search the stores the library is connected to (`discover.search:read`).

**Args**

- `query`: What to look for, at least 2 bytes.
- `for_patron`: Only what this patron may see.
- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most books to return, at most `MAX_STORE_BOOK_PAGE`.

**Returns**

One page, the best first. With `for_patron` it can hold fewer
books than asked for, or none, while more follow.

#### DiscoverBinding.matches

```python
async def matches(
    self,
    patron_id: str,
    books: Sequence[abi.MatchBook],
    *,
    with_offers: bool=False,
    radar_limit: int | None=None,
) -> list[abi.BookMatch]
```

Say how well books go with a patron's taste (`discover.matches:read`).

Also says whether the library has them where that patron can see it.
Keep the answer between you and that patron: it tells what they like.

**Args**

- `patron_id`: Whose taste.
- `books`: The books, from anywhere, at most `MAX_MATCH_BOOKS`.
- `with_offers`: Also ask the stores where the patron can buy or hear each, for at most `MAX_OFFER_BOOKS` books.
- `radar_limit`: Request 1 to 6 private taste axes for one book. Requires `library.books:read` and a known score.

**Returns**

One match for each book, in the order asked.

### DiscoverShelves

```python
class DiscoverShelves
```

`env.DISCOVER.shelves`: what the library recommends to a patron.

#### DiscoverShelves.__init__

```python
def __init__(self, stub: Any) -> None
```

#### DiscoverShelves.list

```python
async def list(self, patron_id: str) -> list[abi.ShelfInfo]
```

List a patron's shelves in the order they see them.

**Args**

- `patron_id`: Whose.

**Returns**

The shelves; none while the library has not worked them out yet.

#### DiscoverShelves.get

```python
async def get(
    self,
    patron_id: str,
    shelf_id: str,
    *,
    cursor: str | None=None,
    limit: int | None=None,
) -> abi.StoreBookPage
```

List the books on one shelf, the best first.

**Args**

- `patron_id`: Whose shelf.
- `shelf_id`: `shelfId` of the shelf.
- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most books to return, at most `MAX_STORE_BOOK_PAGE`.

**Returns**

One page.

### FollowsActivity

```python
class FollowsActivity(_ActivityPart)
```

`env.ACTIVITY.follows`: the series and people patrons follow.

#### FollowsActivity.list

```python
async def list(
    self,
    *,
    patron_id: str | None=None,
    cursor: str | None=None,
    limit: int | None=None,
) -> dict[str, Any]
```

Look up follows (`activity.follows:read`).

**Args**

- `patron_id`: Only this patron's; needs `activity.follows.identity:read`.
- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most entries to return, at most `MAX_ACTIVITY_PAGE`.

**Returns**

`{"entries": [...], "cursor": ...}`; each entry is an
`abi.FollowEntry` and `cursor` is `None` on the last page.

#### FollowsActivity.add

```python
async def add(
    self,
    patron_id: str,
    kind: abi.ActivityFollowKind,
    followed_id: str,
) -> abi.ActivityOutcome
```

Follow a series or a person (`activity.follows:write`).

**Args**

- `patron_id`: The patron to act for.
- `kind`: `series` or `person`.
- `followed_id`: The library's series or person id, as events carry it.

**Returns**

`unchanged` when the patron already follows it.

#### FollowsActivity.remove

```python
async def remove(
    self,
    patron_id: str,
    kind: abi.ActivityFollowKind,
    followed_id: str,
) -> abi.ActivityOutcome
```

Stop following one (`activity.follows:write`).

**Args**

- `patron_id`: The patron to act for.
- `kind`: `series` or `person`.
- `followed_id`: The library's series or person id.

**Returns**

`unchanged` when the patron did not follow it.

### LibraryBinding

```python
class LibraryBinding
```

`LIBRARY` binding, present when an Administrator approved any part of it.

A plugin asks for each part under `[bindings.library.*]`. A part is
`None` when neither reading nor changing it is approved. A lookup with
`for_patron` answers only what that patron may see. Every method
raises [`PluginError`](#pluginerror): `forbidden` for what was not approved,
`invalid_params` for a malformed call, `not_found` for a book or
patron the library does not know, `rate_limited` past
`LIBRARY_CALLS_PER_MINUTE`, `unavailable` when it is worth trying
again.

**Attributes**

- `books`: The books the library has.
- `downloads`: How far downloads are, and asking for one.
- `holdings`: Who bought or shared which editions.
- `fingerprints`: What the stored audio sounds like.
- `listings`: What the stores say about the editions held.

#### LibraryBinding.__init__

```python
def __init__(self, stub: Any, scopes: list[str]) -> None
```

### LibraryBooks

```python
class LibraryBooks
```

`env.LIBRARY.books`: the books the library has.

#### LibraryBooks.__init__

```python
def __init__(self, stub: Any) -> None
```

#### LibraryBooks.search

```python
async def search(
    self,
    query: str | None=None,
    *,
    for_patron: str | None=None,
    cursor: str | None=None,
    limit: int | None=None,
) -> abi.BookPage
```

Find books by words, the best first, or walk all of them by title.

**Args**

- `query`: Words of a title, author, narrator or series; `None` walks every book.
- `for_patron`: Only what this patron may see.
- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most books to return, at most `MAX_ACTIVITY_PAGE`.

**Returns**

One page.

#### LibraryBooks.get

```python
async def get(self, book: abi.BookRef, *, for_patron: str | None=None) -> abi.LibraryBook
```

Read one book with its editions, series and people.

**Args**

- `book`: The book, by exactly one id.
- `for_patron`: Only if this patron may see it.

**Returns**

The book; an episode answers its podcast.

#### LibraryBooks.names

```python
async def names(
    self,
    kind: abi.LibraryNameKind,
    *,
    for_patron: str | None=None,
    cursor: str | None=None,
    limit: int | None=None,
) -> abi.NamePage
```

List the series, authors or narrators of the library's books by name.

**Args**

- `kind`: Which: `series`, `author` or `narrator`.
- `for_patron`: Only those of books this patron may see.
- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most names to return, at most `MAX_ACTIVITY_PAGE`.

**Returns**

One page.

### LibraryDownloads

```python
class LibraryDownloads
```

`env.LIBRARY.downloads`: how far downloads are, and asking for one.

#### LibraryDownloads.__init__

```python
def __init__(self, stub: Any) -> None
```

#### LibraryDownloads.list

```python
async def list(
    self,
    state: abi.DownloadFilter='all',
    *,
    work_id: str | None=None,
    cursor: str | None=None,
    limit: int | None=None,
) -> abi.DownloadPage
```

List downloads (`library.downloads:read`).

**Args**

- `state`: Which states.
- `work_id`: Only the editions of this book.
- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most downloads to return, at most `MAX_ACTIVITY_PAGE`.

**Returns**

One page, in an order that does not say when they were asked for.

#### LibraryDownloads.request

```python
async def request(
    self,
    book: abi.BookRef,
    *,
    for_patron: str | None=None,
) -> abi.DownloadAskOutcome
```

Ask for a download of a book that a store account here holds.

Needs `library.downloads:write`. It waits its turn like any other.

**Args**

- `book`: The book, by exactly one id.
- `for_patron`: The patron it is for, within their own limits.

**Returns**

`unchanged` when the library has the book, or was asked before.

### LibraryFingerprints

```python
class LibraryFingerprints
```

`env.LIBRARY.fingerprints`: what the stored audio sounds like.

A fingerprint identifies a recording and cannot be played.

#### LibraryFingerprints.__init__

```python
def __init__(self, stub: Any) -> None
```

#### LibraryFingerprints.list

```python
async def list(
    self,
    *,
    cursor: str | None=None,
    limit: int | None=None,
) -> abi.FingerprintPage
```

List the stored copies whose every audio file has a fingerprint.

**Args**

- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most copies to return, at most `MAX_ACTIVITY_PAGE`.

**Returns**

One page, by edition; it can hold fewer copies than asked for
while more follow.

#### LibraryFingerprints.get

```python
async def get(self, digest: str, offset: int=0) -> abi.FingerprintBytes
```

Read one fingerprint's bytes, which together hash to its digest.

**Args**

- `digest`: `digest` of the fingerprint.
- `offset`: First byte wanted.

**Returns**

At most `MAX_FINGERPRINT_READ_BYTES` bytes, and the size of the
whole fingerprint.

### LibraryListings

```python
class LibraryListings
```

`env.LIBRARY.listings`: what the stores say about the editions held.

It names no account and no patron.

#### LibraryListings.__init__

```python
def __init__(self, stub: Any) -> None
```

#### LibraryListings.list

```python
async def list(
    self,
    *,
    cursor: str | None=None,
    limit: int | None=None,
) -> abi.ListingPage
```

List what each store says about each edition.

**Args**

- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most listings to return, at most `MAX_ACTIVITY_PAGE`.

**Returns**

One page, in an order that says nothing about the editions.

### LibraryHoldings

```python
class LibraryHoldings
```

`env.LIBRARY.holdings`: who bought or shared which editions.

#### LibraryHoldings.__init__

```python
def __init__(self, stub: Any) -> None
```

#### LibraryHoldings.list

```python
async def list(
    self,
    *,
    work_id: str | None=None,
    patron_id: str | None=None,
    cursor: str | None=None,
    limit: int | None=None,
) -> abi.HoldingPage
```

List holdings.

They name patrons only when `library.holdings.identity:read` is
approved too.

**Args**

- `work_id`: Only holdings of this book.
- `patron_id`: Only this patron's; needs `library.holdings.identity:read`.
- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most holdings to return, at most `MAX_ACTIVITY_PAGE`.

**Returns**

One page, in an order that says nothing about who they belong to.

### PatronsBinding

```python
class PatronsBinding
```

`PATRONS` binding, present when an Administrator approved `[bindings.patrons]`.

Each call counts against `PATRON_CALLS_PER_MINUTE`; what is not
approved raises `forbidden`.

#### PatronsBinding.__init__

```python
def __init__(self, stub: Any) -> None
```

#### PatronsBinding.list

```python
async def list(self, *, cursor: str | None=None, limit: int | None=None) -> abi.PatronPage
```

List the active patrons by name (`patrons:read`).

**Args**

- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most patrons to return, at most `MAX_ACTIVITY_PAGE`.

**Returns**

One page.

#### PatronsBinding.link_url

```python
async def link_url(self, external_id: str, label: str) -> abi.PatronLinkUrl
```

Make a one-time address that links an outside account (`patrons:write`).

**Args**

- `external_id`: The outside account's id.
- `label`: The name the patron knows the account by.

**Returns**

The address, to be handed to that person alone.

#### PatronsBinding.linked

```python
async def linked(self, external_id: str) -> str | None
```

Find the patron an outside account is linked to (`patrons:write`).

**Args**

- `external_id`: The outside account's id.

**Returns**

The patron, or `None` when it is linked to nobody.

#### PatronsBinding.unlink

```python
async def unlink(self, external_id: str) -> None
```

Remove the link of an outside account, if there is one (`patrons:write`).

**Args**

- `external_id`: The outside account's id.

#### PatronsBinding.redeem_code

```python
async def redeem_code(
    self,
    kind: abi.LinkCodeKind,
    *,
    code: str | None=None,
    code_hash: str | None=None,
    external_id: str | None=None,
    label: str | None=None,
) -> str | None
```

Use up a link code someone made in the web app (`patrons:write`).

A patron's code links the account it was typed from to them. A code
that does not work, or is mistyped, raises `not_found`.

**Args**

- `kind`: Whom the code is for: `"patron"` or `"library"`.
- `code`: The code as it was typed.
- `code_hash`: Its hash instead, as `LinkCodeMade` gave it.
- `external_id`: For a patron's code, the outside account's id.
- `label`: For a patron's code, the name the patron knows it by.

**Returns**

Whom the account is now linked to; `None` for a library's code.

### ProgressActivity

```python
class ProgressActivity(_ActivityPart)
```

`env.ACTIVITY.progress`: how far patrons are, and their shelves.

#### ProgressActivity.list

```python
async def list(
    self,
    *,
    patron_id: str | None=None,
    work_id: str | None=None,
    cursor: str | None=None,
    limit: int | None=None,
) -> dict[str, Any]
```

Look up positions (`activity.progress:read`).

**Args**

- `patron_id`: Only this patron's; needs `activity.progress.identity:read`.
- `work_id`: Only entries about this work.
- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most entries to return, at most `MAX_ACTIVITY_PAGE`.

**Returns**

`{"entries": [...], "cursor": ...}`; each entry is an
`abi.ProgressEntry` and `cursor` is `None` on the last page.

#### ProgressActivity.list_statuses

```python
async def list_statuses(
    self,
    *,
    patron_id: str | None=None,
    work_id: str | None=None,
    cursor: str | None=None,
    limit: int | None=None,
) -> dict[str, Any]
```

Look up reading statuses (`activity.progress:read`).

**Args**

- `patron_id`: Only this patron's; needs `activity.progress.identity:read`.
- `work_id`: Only entries about this work.
- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most entries to return, at most `MAX_ACTIVITY_PAGE`.

**Returns**

`{"entries": [...], "cursor": ...}`; each entry is an
`abi.ReadingStatusEntry` and `cursor` is `None` on the last page.

#### ProgressActivity.set_position

```python
async def set_position(
    self,
    patron_id: str,
    book: abi.BookRef,
    position_ms: int,
    *,
    changed_at_unix_ms: int | None=None,
) -> abi.ActivityOutcome
```

Set how far a patron is (`activity.progress:write`).

**Args**

- `patron_id`: The patron to act for.
- `book`: The book; an edition is the clearest name.
- `position_ms`: Milliseconds from the start of the library's copy.
- `changed_at_unix_ms`: When the patron did it; `None` means now.

**Returns**

`outdated` when the library holds a newer position.

#### ProgressActivity.set_finished

```python
async def set_finished(
    self,
    patron_id: str,
    book: abi.BookRef,
    finished: bool,
    *,
    changed_at_unix_ms: int | None=None,
) -> abi.ActivityOutcome
```

Mark a book finished, or not (`activity.progress:write`).

**Args**

- `patron_id`: The patron to act for.
- `book`: The book, by exactly one id.
- `finished`: Whether the patron finished it.
- `changed_at_unix_ms`: When the patron did it; `None` means now.

**Returns**

`outdated` when the library holds a newer change.

#### ProgressActivity.set_status

```python
async def set_status(
    self,
    patron_id: str,
    book: abi.BookRef,
    status: abi.ReadingStatus,
    *,
    started_on: str | None=None,
    finished_on: str | None=None,
    changed_at_unix_ms: int | None=None,
) -> abi.ActivityOutcome
```

Put a book on a shelf, or take it off (`activity.progress:write`).

**Args**

- `patron_id`: The patron to act for.
- `book`: The book, by exactly one id.
- `status`: The shelf; `none` takes the book off every shelf.
- `started_on`: The day the patron started, `YYYY-MM-DD`; `None` keeps it.
- `finished_on`: The day the patron finished; `None` keeps it.
- `changed_at_unix_ms`: When the patron did it; `None` means now.

**Returns**

`outdated` when the library holds a newer change.

### RatingsActivity

```python
class RatingsActivity(_ActivityPart)
```

`env.ACTIVITY.ratings`: the stars patrons gave books.

#### RatingsActivity.list

```python
async def list(
    self,
    *,
    patron_id: str | None=None,
    work_id: str | None=None,
    cursor: str | None=None,
    limit: int | None=None,
) -> dict[str, Any]
```

Look up ratings (`activity.ratings:read`).

**Args**

- `patron_id`: Only this patron's; needs `activity.ratings.identity:read`.
- `work_id`: Only entries about this work.
- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most entries to return, at most `MAX_ACTIVITY_PAGE`.

**Returns**

`{"entries": [...], "cursor": ...}`; each entry is an
`abi.RatingEntry` and `cursor` is `None` on the last page.

#### RatingsActivity.save

```python
async def save(
    self,
    patron_id: str,
    book: abi.BookRef,
    *,
    overall: float | None=None,
    performance: float | None=None,
    story: float | None=None,
    changed_at_unix_ms: int | None=None,
) -> abi.ActivityOutcome
```

Rate a book (`activity.ratings:write`).

**Args**

- `patron_id`: The patron to act for.
- `book`: The book, by exactly one id.
- `overall`: Stars for the book, 0.5 to 5 in half steps; `None` keeps them.
- `performance`: Stars for the narration; `None` keeps them.
- `story`: Stars for the story; `None` keeps them.
- `changed_at_unix_ms`: When the patron did it; `None` means now.

**Returns**

`outdated` when the library holds a newer rating.

#### RatingsActivity.remove

```python
async def remove(
    self,
    patron_id: str,
    book: abi.BookRef,
    *,
    changed_at_unix_ms: int | None=None,
) -> abi.ActivityOutcome
```

Remove the ratings of a book (`activity.ratings:write`).

**Args**

- `patron_id`: The patron to act for.
- `book`: The book, by exactly one id.
- `changed_at_unix_ms`: When the patron did it; `None` means now.

**Returns**

`unchanged` when there was none.

### ReviewsActivity

```python
class ReviewsActivity(_ActivityPart)
```

`env.ACTIVITY.reviews`: which books patrons reviewed.

#### ReviewsActivity.list

```python
async def list(
    self,
    *,
    patron_id: str | None=None,
    work_id: str | None=None,
    cursor: str | None=None,
    limit: int | None=None,
) -> dict[str, Any]
```

Look up reviews, without their text (`activity.reviews:read`).

**Args**

- `patron_id`: Only this patron's; needs `activity.reviews.identity:read`.
- `work_id`: Only entries about this work.
- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most entries to return, at most `MAX_ACTIVITY_PAGE`.

**Returns**

`{"entries": [...], "cursor": ...}`; each entry is an
`abi.ReviewEntry` and `cursor` is `None` on the last page.

#### ReviewsActivity.save

```python
async def save(
    self,
    patron_id: str,
    book: abi.BookRef,
    text: str,
    *,
    title: str | None=None,
    changed_at_unix_ms: int | None=None,
) -> abi.ActivityOutcome
```

Write a review, which stays in the library (`activity.reviews:write`).

**Args**

- `patron_id`: The patron to act for.
- `book`: The book, by exactly one id.
- `text`: The review, plain text.
- `title`: Headline, plain text.
- `changed_at_unix_ms`: When the patron did it; `None` means now.

**Returns**

`outdated` when the library holds a newer review.

#### ReviewsActivity.remove

```python
async def remove(
    self,
    patron_id: str,
    book: abi.BookRef,
    *,
    changed_at_unix_ms: int | None=None,
) -> abi.ActivityOutcome
```

Remove a review (`activity.reviews:write`).

**Args**

- `patron_id`: The patron to act for.
- `book`: The book, by exactly one id.
- `changed_at_unix_ms`: When the patron did it; `None` means now.

**Returns**

`unchanged` when there was none.

### WishlistActivity

```python
class WishlistActivity(_ActivityPart)
```

`env.ACTIVITY.wishlist`: the books patrons wish for.

#### WishlistActivity.list

```python
async def list(
    self,
    *,
    patron_id: str | None=None,
    work_id: str | None=None,
    cursor: str | None=None,
    limit: int | None=None,
) -> dict[str, Any]
```

Look up open wishes (`activity.wishlist:read`).

**Args**

- `patron_id`: Only this patron's; needs `activity.wishlist.identity:read`.
- `work_id`: Only entries about this work.
- `cursor`: `cursor` of the page before; `None` starts over.
- `limit`: Most entries to return, at most `MAX_ACTIVITY_PAGE`.

**Returns**

`{"entries": [...], "cursor": ...}`; each entry is an
`abi.WishEntry` and `cursor` is `None` on the last page.

#### WishlistActivity.add

```python
async def add(
    self,
    patron_id: str,
    book: abi.BookRef,
    *,
    title: str | None=None,
    authors: str | None=None,
) -> abi.ActivityOutcome
```

Wish for a book (`activity.wishlist:write`).

A book the library does not know is looked up in the stores by its
`asin`, `isbn` or `productId`.

**Args**

- `patron_id`: The patron to act for.
- `book`: The book, by exactly one id.
- `title`: Title to show until the stores answer.
- `authors`: Authors to show until the stores answer.

**Returns**

`unchanged` when the patron already wished for it.

#### WishlistActivity.remove

```python
async def remove(self, patron_id: str, book: abi.BookRef) -> abi.ActivityOutcome
```

Stop wishing for a book (`activity.wishlist:write`).

**Args**

- `patron_id`: The patron to act for.
- `book`: The book, by exactly one id.

**Returns**

`unchanged` when there was no such wish.

### AiBinding

```python
class AiBinding
```

`AI` binding, present when `plugin.toml` lists tasks under `[ai].calls`.

The host routes each run to the deployed plugin that serves the model.
The adapter isolate owns the ai grant; this wrapper converts Python
values into the JS values the adapter stub expects.

#### AiBinding.__init__

```python
def __init__(self, stub: Any) -> None
```

#### AiBinding.run

```python
async def run(
    self,
    model: str,
    *,
    text: str | list[str] | None=None,
    role: abi.AiTextRole='document',
    audio: bytes | Sequence[int] | None=None,
    language: str | None=None,
    hints: Sequence[str] | None=None,
) -> dict[str, Any]
```

Run one model on one input (`env.AI.run`).

Pass `text` to a text-embedding model, or `audio` to a
speech-to-text model.

**Args**

- `model`: `@<plugin id>/<model id>`, or a task alias (`@library/text-embeddings`, `@library/speech-to-text`) for the model the library chose.
- `text`: One text or a batch (at most `MAX_AI_EMBED_TEXTS`), none empty.
- `role`: `document` for stored content, `query` for a search query matched against documents.
- `audio`: One channel at `AI_SPEECH_SAMPLE_RATE_HZ`, as signed 16-bit little-endian `bytes` or as a sequence of samples: at most `MAX_AI_SPEECH_AUDIO_BYTES` bytes and no longer than the model's `maxAudioMs`.
- `language`: BCP 47 tag of the language spoken, when known.
- `hints`: Names and unusual words likely to be spoken, at most `MAX_AI_SPEECH_HINTS`. A model may ignore them.

**Returns**

For text, ``{"shape": [texts, dimensions], "data": [[...], ...],
"model": ..., "revision": ..., "fallbacks": [...]}``; vectors are
comparable only when their model and revision match. For audio,
``{"text": ..., "words": [{"text", "startMs", "endMs"}, ...],
"model": ..., "revision": ...}` with `language`` and
`confidence` (1 to 100) when the model states them; `words`
is empty when the model lists no word times.

**Raises**

- `PluginError`: `invalid_params` for a malformed run, `not_found` when nothing deployed serves the model, `forbidden` for a task that is not granted, `rate_limited` past the plugin's budget, `deadline_exceeded` or `unavailable` when the model plugin cannot answer.

### AiEntrypoint

```python
class AiEntrypoint(NamedEntrypoint)
```

`ai` entrypoint: serves models to the host and to plugins with the grant.

`[ai].serves` in `plugin.toml` declares the tasks. The host checks
every listing and every reply, so a wrong vector count or length fails
the run.

#### AiEntrypoint.health

```python
async def health(self) -> abi.HealthOk
```

Liveness / readiness probe (`HealthOk`).

#### AiEntrypoint.models

```python
async def models(self) -> abi.AiModelList
```

The models served now (`AiModelList`).

Must be cheap: do not load a model here. Change a model's
`revision` whenever its weights, tokenizer or loaded language packs
change, because outputs are comparable only within one revision.

#### AiEntrypoint.run

```python
async def run(self, _params: abi.AiRunParams) -> abi.AiRunOk
```

Run one model on one input (`AiRunOk`).

Raise `not_found` for a model this plugin does not serve and
`invalid_params` for an input of another task. For text embeddings
return one vector per text, in input order
([`pack_embedding_vectors`](#pack_embedding_vectors)), with the model's listed
`dimensions` and `revision`. For speech to text read the samples
with [`unpack_speech_samples`](#unpack_speech_samples) and return the text as one line
with the model's listed `revision`, and the words with their times
only when the model lists `wordTimes`; audio without speech is an
empty text. Return only the output of the model's task and leave
`model` unset.

### NotifierEntrypoint

```python
class NotifierEntrypoint(NamedEntrypoint)
```

`notifier` entrypoint: delivers messages the host already rendered.

The host decides what to send and where; the entrypoint only sends to
one outside service (a chat webhook, a mail relay, a paging service).
`[notifier]` in `plugin.toml` declares the destination kinds, formats
and personal address fields.

#### NotifierEntrypoint.health

```python
async def health(self) -> abi.HealthOk
```

Liveness / readiness probe (`HealthOk`).

#### NotifierEntrypoint.send

```python
async def send(self, _params: abi.NotifySendParams) -> NotifySendResult | None
```

Deliver one message to one destination (`NotifySent`).

Raise `rate_limited` (with `retryAfterMs` in the details when the
service says when) or `unavailable` for a failure worth retrying; any
other error fails this destination. Never log the message when
`sensitive` is set, nor `addressJson`. `None` means the service
took the message and gave no message id. `state` is `delivered`
only when the recipient's own service is known to have it, and
`ambiguous` when it may have gone out but the answer was lost.

#### NotifierEntrypoint.validateDestination

```python
async def validateDestination(
    self,
    params: abi.NotifyValidateParams,
) -> abi.NotifyValidated
```

Check and normalise a personal address (`NotifyValidated`).

Raise `invalid_params` for an address the service would refuse. The
default accepts the address as given.

### ObservabilityDestinationEntrypoint

```python
class ObservabilityDestinationEntrypoint(NamedEntrypoint)
```

`observabilityDestination` entrypoint: sends logs, traces and metrics.

The host taps its own telemetry after redaction, batches it per signal
and calls one handler per batch; each batch's `body` is one OTLP export
request in the `[observability] encoding` the manifest chose. The host
owns retries: return [`observability_retry`](#observability_retry) (or raise
`unavailable` / `rate_limited`) for a failure worth retrying, and
[`otlp_outcome`](#otlp_outcome) turns an OTLP/HTTP answer into the right outcome.

#### ObservabilityDestinationEntrypoint.health

```python
async def health(self) -> abi.HealthOk
```

Report whether the platform can be reached (`HealthOk`).

#### ObservabilityDestinationEntrypoint.logs

```python
async def logs(self, _batch: abi.ObservabilityBatch) -> abi.ObservabilityOutcome
```

Send one `ExportLogsServiceRequest` (`ObservabilityOutcome`).

#### ObservabilityDestinationEntrypoint.traces

```python
async def traces(self, _batch: abi.ObservabilityBatch) -> abi.ObservabilityOutcome
```

Send one `ExportTraceServiceRequest` (`ObservabilityOutcome`).

#### ObservabilityDestinationEntrypoint.metrics

```python
async def metrics(self, _batch: abi.ObservabilityBatch) -> abi.ObservabilityOutcome
```

Send one `ExportMetricsServiceRequest` (`ObservabilityOutcome`).

#### ObservabilityDestinationEntrypoint.query

```python
async def query(self, _request: abi.ObservabilityQuery) -> abi.ObservabilityRows
```

Answer a read-only SQL query over what a local store keeps.

Only a store (`[observability] store = true`) overrides this; the
default answers `unsupported`. `rows` is one UTF-8 JSON array of
arrays, one scalar per column; `omittedKeys` names the entries of
`pagedOutKeys` whose files were not read.

#### ObservabilityDestinationEntrypoint.hotRows

```python
async def hotRows(
    self,
    _request: abi.ObservabilityHotRequest,
) -> abi.ObservabilityHotReply
```

Hand over the rows a local store holds in memory.

Only a store overrides this: it answers ``{"kind": "rows", "value":
{"tables": [...], "skipKeys": [...]}}`` with one Parquet file per
table, or writes the rows to its files and answers ``{"kind":
"pagedOutFiles", "value": {"keys": [...]}}` (or `{"kind":
"pagedOut"}``, which names no file) when they do not fit
`maxBytes`. The default answers `unsupported`.

#### ObservabilityDestinationEntrypoint.dataPoints

```python
async def dataPoints(self, _batch: abi.ObservabilityBatch) -> abi.ObservabilityOutcome
```

Keep one batch of plugins' custom data points, for a local store.

The body is an OTLP `ExportLogsServiceRequest` in which every log
record is one point, an event named
`OBSERVABILITY_DATA_POINT_EVENT` with the dataset, `index1`,
`blob1` onwards, `double1` onwards and `_sample_interval` as
attributes. Only a store overrides this; the default answers
`unsupported`.

#### ObservabilityDestinationEntrypoint.tail

```python
async def tail(self, _batch: abi.ObservabilityBatch) -> abi.ObservabilityOutcome
```

Receive one batch of tail items, for a tail consumer.

A destination the library's `tail_consumers` names gets every
finished request, job, event delivery, pass and plugin call with its
logs and exceptions; read the body with `parse_tail_items`. Other
destinations keep this default, which answers `unsupported`.

### NotifyBinding

```python
class NotifyBinding
```

`NOTIFY` binding for `[[notifications.types]]` or `[notifier].delivery_reports`.

The host routes each raise by the administrators' rules and each
patron's preferences; the plugin never learns where it went. The adapter
isolate owns the notify grant; this wrapper converts Python values into
the JS values the adapter stub expects.

#### NotifyBinding.__init__

```python
def __init__(self, stub: Any) -> None
```

#### NotifyBinding.raise_

```python
async def raise_(
    self,
    notification_type: str,
    *,
    fields: list[abi.NotificationField] | dict[str, str] | None=None,
    patron_id: str='',
    link_path: str='',
    group_key: str='',
    alert_action: abi.NotificationAlertAction='none',
    alert_key: str='',
) -> abi.NotifyRaised
```

Raise one declared notification type (`env.NOTIFY.raise`).

**Args**

- `notification_type`: Type id from `[[notifications.types]]`, without a plugin prefix.
- `fields`: Labelled values as `{"name", "value"}` rows or a plain `name -> value` dict (at most `MAX_NOTIFICATION_FIELDS`).
- `patron_id`: Patron the notification is for; required for a `patron` type and must be inside the invocation's account scope.
- `link_path`: Path inside the library to link to (`/books/42`).
- `group_key`: Notifications with one group key may be threaded together.
- `alert_action`: `none`, `trigger` or `resolve`.
- `alert_key`: Alert to open or close; required unless `alert_action` is `none`.

**Returns**

`{"notificationId": ...}` the host assigned.

**Raises**

- `PluginError`: `invalid_params` for an undeclared type or a malformed raise, `forbidden` for a patron outside the account scope, `rate_limited` past the per-instance raise budget.

#### NotifyBinding.report

```python
async def report(self, reports: list[NotifyReport]) -> abi.NotifyReported
```

Report what became of messages this instance sent (`env.NOTIFY.report`).

Call it from a `[[webhooks]]` handler that has verified the
service's signature. The host applies each `eventId` once and in
any order.

**Args**

- `reports`: 1 to `MAX_NOTIFY_REPORTS` reports; `occurredAtMs` may be left out.

**Returns**

How many were `recorded` or `ignored`, and the `unmatched`
event ids that name no message of this instance (offer those again
later: a report can outrun the `send` it is about).

**Raises**

- `PluginError`: `invalid_params` for a malformed report, `forbidden` for a kind the manifest does not declare, `rate_limited` past the plugin's report budget.

### NotifyReport

```python
class NotifyReport(TypedDict)
```

One report a notifier makes through [`NotifyBinding.report`](#notifybindingreport).

**Attributes**

- `eventId`: The service's id for this report; the host applies each id once per instance.
- `kind`: What happened; must be listed in `[notifier].delivery_reports`.
- `message`: The `providerId` or `messageId` the send answered.
- `recipient`: Recipient key the report is about; leave out for the whole message.
- `code`: Short machine code (`5.1.1`), never the service's own text.
- `occurredAtMs`: When the service says it happened, in Unix milliseconds.

### NotifySendResult

```python
class NotifySendResult(TypedDict, total=False)
```

What a notifier's `send` answers: any part of a `NotifySent`.

**Attributes**

- `providerId`: The service's id for the message, when it gives one.
- `messageId`: The id the plugin itself gave the message, the same on every attempt.
- `state`: How far the message got; `accepted` when left out. `deferred` and `rejected` are for `recipients` only: raise an error when the whole message was put off or refused.
- `recipients`: What happened to each recipient of a message with several.

### OidcEntrypoint

```python
class OidcEntrypoint(NamedEntrypoint)
```

`oidc` entrypoint: relying-party client templates and credential verification.

#### OidcEntrypoint.clients

```python
async def clients(self)
```

Plugin-provided OIDC client templates (list of `OidcClientTemplate`).

#### OidcEntrypoint.authenticateUser

```python
async def authenticateUser(self, _params: abi.AuthenticateUserParams)
```

Verify remote credentials on behalf of the host (`ExternalUser`).

### PluginError

```python
class PluginError(RuntimeError)
```

SDK-thrown failure. Unknown wire codes stay on `wire_code`.

**Attributes**

- `code`: Known `PluginErrorCode` wire string, or `unknown`.
- `wire_code`: Raw wire code, including codes this SDK does not know.
- `details`: Structured detail object from the wire (`details` JSON), or `None` when the error carries none.

#### PluginError.__init__

```python
def __init__(self, code: str, message: str, details: dict[str, Any] | str | None=None)
```

#### PluginError.from_wire

```python
@classmethod
def from_wire(cls, code: str, message: str, details: str='') -> PluginError
```

Build a `PluginError` from a wire `code` string.

**Args**

- `code`: Snake_case wire code (unknown codes are kept on `wire_code`).
- `message`: Operator-facing error text.
- `details`: `details` JSON object text from the wire (empty when none).

**Returns**

A `PluginError` whose `code` is a known variant or `unknown`.

#### PluginError.limit_exceeded

```python
@classmethod
def limit_exceeded(cls, limit: LimitExceeded) -> PluginError
```

Build a `limit_exceeded` error carrying `limit` in message and details.

**Args**

- `limit`: Exceeded cap.

**Returns**

A `PluginError` with code `limit_exceeded`.

#### PluginError.account_permission_needed

```python
@classmethod
def account_permission_needed(
    cls,
    message: str,
    permission: str,
    service: str,
) -> PluginError
```

Build the `forbidden` error for a service the owner has not allowed.

A storefront raises it when a download needs an outside service that
is not among `FetchTitleParams.accountPermissions`. Send the service
nothing before; the host asks the account's owner.

**Args**

- `message`: Operator-facing error text; never a key of the service.
- `permission`: Key of the `[[account_permissions]]` entry.
- `service`: The service as the owner is shown it: a host name or a product name, never a URL.

**Returns**

A `PluginError` with code `forbidden`.

#### PluginError.limit

```python
@property
def limit(self) -> LimitExceeded | None
```

The exceeded cap when this is a `limit_exceeded` error.

**Returns**

The cap from `details` first, then from the canonical message;
`None` for every other code.

#### PluginError.details_text

```python
@property
def details_text(self) -> str
```

`details` as the JSON text the wire carries.

**Returns**

JSON object text, or an empty string when the error has none or
its details are not JSON (such as a set): the code and message
still reach the host.

### QueueBatch

```python
class QueueBatch
```

One `queue(batch)` delivery (`QueueBatch` struct), Workers `MessageBatch`-shaped.

#### QueueBatch.__init__

```python
def __init__(
    self,
    queue: Any,
    messages: Any,
    invocation: dict[str, Any] | None=None,
) -> None
```

#### QueueBatch.ack_all

```python
def ack_all(self) -> None
```

Acknowledge every message.

#### QueueBatch.retry_all

```python
def retry_all(self, **options: Any) -> None
```

Retry every message with the same [`QueueMessage.retry`](#queuemessageretry) options.

**Args**

- `**options`: Keyword arguments forwarded to [`QueueMessage.retry`](#queuemessageretry).

### QueueBinding

```python
class QueueBinding
```

`[[queues.producers]]` binding (`env.<BINDING>`): Workers `Queue`-shaped producer.

The adapter isolate owns the queue grant and serves `send` over the
granted channel; this wrapper converts Python bodies into the JS values
the adapter stub expects.

#### QueueBinding.__init__

```python
def __init__(self, stub: Any) -> None
```

#### QueueBinding.send

```python
async def send(
    self,
    body: Any,
    *,
    content_type: str='json',
    delay_seconds: int=0,
) -> dict[str, Any]
```

Send one message.

**Args**

- `body`: JSON value (default), `str` for `text`, or `bytes` for `bytes`.
- `content_type`: `json`, `text`, or `bytes`.
- `delay_seconds`: Seconds before the message may be delivered.

**Returns**

`{"messageIds": [...]}` with the outbox id the host assigned.

#### QueueBinding.send_batch

```python
async def send_batch(
    self,
    messages: list[dict[str, Any]],
    *,
    delay_seconds: int=0,
) -> dict[str, Any]
```

Send up to `MAX_LIST_PAGE` messages in order.

**Args**

- `messages`: `{"body": ..., "content_type": ..., "delay_seconds": ...}` entries.
- `delay_seconds`: Default delay for entries that carry none.

**Returns**

`{"messageIds": [...]}` with the outbox ids in send order.

### QueueMessage

```python
class QueueMessage
```

One delivered queue message (`QueueMessage` struct), Workers `Message`-shaped.

Exactly one outcome is recorded per message; the first of `ack` /
`retry` wins and later calls are ignored. Messages left untouched are
acked when `queue()` returns and retried when it raises.

#### QueueMessage.__init__

```python
def __init__(self, message: Any) -> None
```

#### QueueMessage.json

```python
def json(self) -> Any
```

Decode `body` as JSON (`None` for an empty body).

**Returns**

The parsed body.

#### QueueMessage.text

```python
def text(self) -> str
```

Decode `body` as UTF-8 text.

**Returns**

The body text.

#### QueueMessage.result

```python
@property
def result(self) -> dict[str, Any] | None
```

Recorded outcome (flat `{"kind": ...}`), or `None` while undecided.

#### QueueMessage.ack

```python
def ack(self) -> None
```

Mark handled; the host marks the message delivered.

#### QueueMessage.retry

```python
def retry(self, *, delay_seconds: float=0, reason: str='') -> None
```

Redeliver later.

**Args**

- `delay_seconds`: Seconds before redelivery; `0` applies the consumer's `retry_delay`.
- `reason`: Short operator-facing reason.

### RemoteLibraryEntrypoint

```python
class RemoteLibraryEntrypoint(NamedEntrypoint)
```

`remoteLibrary` entrypoint: lifecycle, rescan, listening sync, user polling.

#### RemoteLibraryEntrypoint.health

```python
async def health(self)
```

Liveness / readiness probe (`HealthOk`).

#### RemoteLibraryEntrypoint.diagnose

```python
async def diagnose(self)
```

Operator-facing diagnostic lines (list of strings).

#### RemoteLibraryEntrypoint.start

```python
async def start(self)
```

Start background work after the host has granted bindings.

#### RemoteLibraryEntrypoint.stop

```python
async def stop(self)
```

Stop background work.

#### RemoteLibraryEntrypoint.scanLibrary

```python
async def scanLibrary(self, _params: abi.ScanLibraryParams)
```

Re-sync the remote library.

#### RemoteLibraryEntrypoint.syncListening

```python
async def syncListening(self)
```

Push / pull listening progress (list of `ListeningProgress`).

#### RemoteLibraryEntrypoint.pollEvents

```python
async def pollEvents(self, _params: abi.EventPollParams | None=None)
```

`ExternalUser` records observed since the last poll.

**Args**

- `_params`: `{"ackFollows": True}` when the host calls [`ackEvents`](#remotelibraryentrypointackevents) with every user it passes on, so a user should be returned again until it is acknowledged. `None` or `False` from hosts that predate `ackEvents`.

#### RemoteLibraryEntrypoint.ackEvents

```python
async def ackEvents(self, _params: abi.EventAckParams) -> None
```

The host passed these users on; stop returning them.

**Args**

- `_params`: `{"externalUserIds": [...]}`, the `externalUserId` of each user the host received.

#### RemoteLibraryEntrypoint.listeningSessions

```python
async def listeningSessions(
    self,
    _params: abi.ListeningSessionsParams,
) -> abi.ListeningSessionsResult
```

One page of the listening sessions the remote library recorded.

Leave this out when the remote library keeps no sessions. A session
sent again under its id replaces the stored one.

**Args**

- `_params`: `{"cursor": ...}`, the cursor of the last page the host stored; empty to begin.

**Returns**

`{"items": [...], "cursor": ..., "more": ...}`: what is new or
changed since the cursor, the cursor after it, and whether the
host should ask again now.

#### RemoteLibraryEntrypoint.bookclerkInvoke

```python
async def bookclerkInvoke(self, context=None, method='', *args)
```

Dispatch as the base adapter does, keeping old `pollEvents` overrides working.

A `pollEvents` written before it took params (``async def
pollEvents(self)``) is called without them, as it was before.

**Args**

- `context`: The invocation context.
- `method`: The method name.
- `*args`: The method's wire arguments.

**Returns**

The method's wire result.

### ScheduledController

```python
@dataclass(frozen=True)
class ScheduledController
```

One `[triggers] crons` fire, as `scheduled(controller)` receives it.

Fires are delivered at least once; a fire that raises is retried with the
same `scheduled_time` and `fire_id`, so dedupe on `fire_id`.

**Attributes**

- `cron`: The schedule that fired, normalized to single spaces.
- `scheduled_time`: Fire time in UTC Unix milliseconds (a whole minute).
- `fire_id`: Durable id of this fire, stable across retries.
- `attempt`: Failure attempt, starting at 1.
- `deadline_unix_ms`: Deadline hint in Unix milliseconds; the host fence is authoritative.

Once the host stops awaiting the fire (fence loss or operator cancel),
[`cancelled`](#scheduledcontrollercancelled) turns `True` and [`wait_cancelled`](#scheduledcontrollerwait_cancelled) returns; stop
side effects then.

#### ScheduledController.cancelled

```python
@property
def cancelled(self) -> bool
```

Whether the host has cancelled this fire.

#### ScheduledController.wait_cancelled

```python
async def wait_cancelled(self) -> None
```

Return once the host cancels this fire (never, when it sent no probe).

#### ScheduledController.from_wire

```python
@classmethod
def from_wire(cls, wire: Any) -> ScheduledController
```

Builds the controller from a wire `ScheduledController`.

**Args**

- `wire`: Decoded wire struct (a JS proxy or a dict); fields may be missing.

**Returns**

The controller with every field present.

### SocketHeartbeat

```python
@dataclass(frozen=True)
class SocketHeartbeat
```

A message the host sends on a timer while the guest sleeps.

A matcher in `acks` or `requests` is one exact message (`str` or
bytes), or a `dict`: it then matches a text message that is a JSON object
with every one of these members, each equal, whatever other members it has.
Only messages of at most 256 bytes are compared, and none of the matched
ones wakes the guest.

**Attributes**

- `message`: What the host sends at each beat.
- `interval_ms`: Time between beats, `MIN_SOCKET_HEARTBEAT_MS` to `MAX_SOCKET_HEARTBEAT_MS`. The first beat goes out at a random point of the first interval.
- `acks`: Messages that acknowledge a beat, at most `MAX_SOCKET_HEARTBEAT_MATCHES`. When a beat is due and none arrived since the last one, the host drops the connection without a close message and `web_socket_close` gets code 1006. Empty expects no acknowledgement.
- `requests`: Messages by which the server asks for a beat at once, at most `MAX_SOCKET_HEARTBEAT_MATCHES`.

### SocketsBinding

```python
class SocketsBinding
```

`[sockets]` binding (`env.SOCKETS`): dial host-held WebSockets.

Every URL must pass the plugin's network grant. Messages arrive on the
default entrypoint's `web_socket_message(ws, message)`, closes on
`web_socket_close(ws, code, reason, was_clean)`.

#### SocketsBinding.__init__

```python
def __init__(self, stub: Any) -> None
```

#### SocketsBinding.connect

```python
async def connect(
    self,
    url: str,
    *,
    protocols: list[str] | None=None,
    headers: dict[str, str] | list[tuple[str, str]] | None=None,
    auto_responses: list[tuple[str | bytes, str | bytes]] | None=None,
    attachment: Any=None,
) -> HostWebSocket
```

Open one socket the host holds.

**Args**

- `url`: `wss://` or `ws://` URL on the network grant.
- `protocols`: Requested subprotocols.
- `headers`: Extra request headers (values may be credentials).
- `auto_responses`: `(request, response)` heartbeat pairs the host answers without waking the guest.
- `attachment`: Initial JSON attachment.

**Returns**

The socket handle.

#### SocketsBinding.get_web_sockets

```python
async def get_web_sockets(self) -> list[HostWebSocket]
```

The plugin's open sockets, oldest first.

### StorageEntrypoint

```python
class StorageEntrypoint(NamedEntrypoint)
```

`storage` entrypoint (`Destination` interface): an object store the host writes to.

#### StorageEntrypoint.head

```python
async def head(self, _key: str)
```

Object metadata or `None`.

#### StorageEntrypoint.list

```python
async def list(self, _options: Any)
```

One page of objects under a prefix.

#### StorageEntrypoint.get

```python
async def get(self, _key: str, _options: Any=None)
```

Read an object (optionally a byte range).

#### StorageEntrypoint.put

```python
async def put(self, _key: str, _body: Any, _options: Any=None)
```

Write an object from a byte stream.

#### StorageEntrypoint.copy

```python
async def copy(self, _from_key: str, _to_key: str)
```

Server-side copy.

#### StorageEntrypoint.delete

```python
async def delete(self, _key: str)
```

Delete an object.

#### StorageEntrypoint.commit

```python
async def commit(self, _key: str, _commit_token: str)
```

Publish a staged object.

#### StorageEntrypoint.abortStage

```python
async def abortStage(self, _key: str, _commit_token: str)
```

Discard a staged object.

#### StorageEntrypoint.move

```python
async def move(self, _from_key: str, _to_key: str, _options: Any=None)
```

Move one object (declare `storage.move`).

`options` may carry `noOverwrite` and `ifSourceMatch`. Returns
`{"atomic": bool, "alreadyMoved": bool}`; `alreadyMoved` reports a
retried move whose source is gone and whose target exists.

#### StorageEntrypoint.moveMany

```python
async def moveMany(self, _request: Any)
```

Move explicit pairs or one page of a prefix (declare `storage.moveMany`).

`request["target"]` is `{"kind": "pairs", "value": [...]}` (at
most `MAX_BATCH_KEYS`) or `{"kind": "prefix", "value": {...}}`,
paged through `cursor`. Returns ``{"results", "nextCursor",
"atomic", "objectsMoved"}``, one result per pair in order.

#### StorageEntrypoint.deleteIfMatch

```python
async def deleteIfMatch(self, _key: str, _etag: str) -> None
```

Delete the exact listed identity using a provider-enforced condition.

#### StorageEntrypoint.deleteMany

```python
async def deleteMany(self, _keys: list[str])
```

Delete up to `MAX_BATCH_KEYS` objects (declare `storage.deleteMany`).

Returns one `{"key", "error"?}` outcome per key, in order; a
missing object counts as deleted.

#### StorageEntrypoint.headMany

```python
async def headMany(self, _keys: list[str])
```

Metadata for up to `MAX_BATCH_KEYS` objects (declare `storage.headMany`).

Returns one entry per key, in order: object metadata or `None`.

#### StorageEntrypoint.changes

```python
async def changes(self, _request: Any)
```

One page of the change feed after a cursor (declare `storage.changes`).

Returns `{"changes", "cursor", "more", "complete"}`; `complete`
is false when changes may have been missed and the host must relist.

#### StorageEntrypoint.translateKeys

```python
async def translateKeys(self, _keys: list[str])
```

Translate up to `MAX_BATCH_KEYS` host keys (declare `storage.translateKeys`).

A host key is `/`-joined segments, none empty, `.`, `..` or
holding a backslash or a control character. Returns one relative key
per host key, in order: the key this destination stores it under.
The same host key must always translate to the same key; without the
feature the host stores each host key as written.

### StorefrontEntrypoint

```python
class StorefrontEntrypoint(NamedEntrypoint)
```

`storefront` entrypoint (`ContentSource` interface).

Every method takes and returns the generated [`bookclerk_plugin_sdk.abi`](abi.md)
TypedDict shapes as plain dicts (`LoginParams` → `LoginResult`, …).
Override only the operations the storefront supports; the rest raise
`unsupported`.

#### StorefrontEntrypoint.bookclerkInvoke

```python
async def bookclerkInvoke(self, context=None, method='', *args)
```

Adapter dispatch with the streamed fetch hand-off.

A `fetchTitle` reply's bodies stay in this isolate behind markers
(see [`bookclerk_plugin_sdk.fetch_stream`](fetch_stream.md)), and
`openFetchStream` opens one when the host reads that file, answering
`{"ok": body}` or `{"err": {"code", "message", "details"}}`;
`releaseFetchStreams` drops the ones the host let go of unopened;
`fetchStreamFailure` answers `None`, since no Python body records
a typed error after sending bytes.

**Raises**

- `PluginError`: `unsupported` for methods outside `bookclerk_methods`.

#### StorefrontEntrypoint.login

```python
async def login(self, _params: abi.LoginParams)
```

Password or one-shot OAuth login (`LoginParams` → `LoginResult`).

#### StorefrontEntrypoint.scan

```python
async def scan(self, _params: abi.ScanParams)
```

Return one page of one account's library (`ScanParams` → `ScanPage`).

#### StorefrontEntrypoint.fetchTitle

```python
async def fetchTitle(self, _params: abi.FetchTitleParams)
```

Fetch one title's files as streamed bodies (see [`bookclerk_plugin_sdk.fetch_stream`](fetch_stream.md)).

Returns a `PlainFetch`-shaped dict whose files carry a `body`
instead of a path: `bytes`, or a function (sync or async) called
when the host reads that file, which returns `bytes` or makes the
JS `Response` or `ReadableStream` there (one made earlier is
refused: workerd does not let a later request read it).
`params["resume"]` says how much of each file the host holds.

#### StorefrontEntrypoint.listAccounts

```python
async def listAccounts(self)
```

List accounts known to this storefront (list of `SourceAccount`).

#### StorefrontEntrypoint.loginStart

```python
async def loginStart(self, _params: abi.LoginParams)
```

Begin an interactive OAuth login (`LoginParams` → `LoginStartResult`).

#### StorefrontEntrypoint.loginComplete

```python
async def loginComplete(self, _params: abi.LoginCompleteParams)
```

Finish an interactive OAuth login (`LoginCompleteParams` → `LoginResult`).

#### StorefrontEntrypoint.loginRequest

```python
async def loginRequest(self, _params: abi.SignInRequest)
```

Answer one browser request of a sign-in (`SignInRequest` → `SignInResponse`).

Like a Workers `fetch` handler: the host serves `signIn.path` from
`loginStart`'s `LoginParams` on the library's own origin and hands
every request under it here. Answer with the page, a redirect under
that path or to the provider's `https://` page, or the "you can
close this tab" page with `finished` set, which the host replaces
with its own; the host keeps only `content-type` and `location`
and adds its own sandbox headers.

#### StorefrontEntrypoint.searchCatalog

```python
async def searchCatalog(self, _params: abi.SearchCatalogParams)
```

Free-text catalog search (`SearchCatalogParams` → list of `CatalogHit`).

#### StorefrontEntrypoint.expandCandidates

```python
async def expandCandidates(self, _params: abi.ExpandCandidatesParams)
```

Related-title expansion (`ExpandCandidatesParams` → list of `CatalogHit`).

A store that declares `catalog.relatedListing` answers a seed naming
only one of its own product ids (no title, people or series) with that
product's related list and nothing else; the host's catalog fill sends
such seeds for the books the library holds or wishes for.

#### StorefrontEntrypoint.purchaseHint

```python
async def purchaseHint(self, _params: abi.PurchaseHintParams)
```

Purchase link / price hint (`PurchaseHintParams` → `PurchaseHint`).

`params["lookup"]` says how the host names the title (`"product"`,
`"isbn"`, `"asin"`, `"title"` or `"unspecified"`). For a
`"title"` lookup, return `{"hint": ..., "records": [...]}` with
every priced listing the search matched (each ``{"record":
CatalogHit, "hint": PurchaseHint}``) so the host can keep the
recording it asked for; a bare `PurchaseHint` or `None` also works.

`None` says the store does not sell the title. When the store's site
did not answer, return ``{"hint": None, "records": [], "incomplete":
True}`` instead (with whatever was found), so the host asks again.

#### StorefrontEntrypoint.purchaseHints

```python
async def purchaseHints(self, params: abi.PurchaseHintsParams)
```

Purchase links / price hints for several titles at once.

Asks [`purchaseHint`](#storefrontentrypointpurchasehint) for each query,
`PURCHASE_HINTS_CONCURRENCY` at a time, those that already name
a product id first (one lookup each) and title searches after, and
starts nothing once `PURCHASE_HINTS_BUDGET_SECONDS` has passed,
answering the rest as `incomplete`, so the host's batch gets what
the store managed and asks for the others again. A store whose catalog
prices many products per request overrides this to make one request,
and marks what it did not finish the same way. Raise a `rate_limited`
[`PluginError`](#pluginerror) (with `details.retryAfterMs`) when the store
asks to slow down.

**Args**

- `params`: The titles to price, in order.

**Returns**

One `PurchaseHint`, answer with records, or `None` per query.

#### StorefrontEntrypoint.listDeals

```python
async def listDeals(self, _params: abi.ListDealsParams)
```

Current storefront deals (`ListDealsParams` → list of `CatalogHit`).

#### StorefrontEntrypoint.catalogDetail

```python
async def catalogDetail(self, _params: abi.CatalogDetailParams)
```

Full catalog record (`CatalogDetailParams` → `CatalogHit`).

#### StorefrontEntrypoint.revokeAccount

```python
async def revokeAccount(self, _params: abi.RevokeAccountParams) -> None
```

Sign the account out at the store before the host deletes its credentials.

Best effort: the host revokes the account whatever this returns. The
default does nothing (`RevokeAccountParams` → `None`).

#### StorefrontEntrypoint.qualityOffers

```python
async def qualityOffers(self, _params: abi.QualityOffersParams) -> abi.QualityOffersResult
```

Audio quality one account would download for each title.

One answer per title id in order (`found` false when the store
cannot say); it must not license or download anything. The host asks
only a store that declares `catalog.qualityOffers`; the default
raises unsupported (`QualityOffersParams` → `QualityOffersResult`).

#### StorefrontEntrypoint.listSeries

```python
async def listSeries(self, _params: abi.ListSeriesParams) -> abi.EntityListing
```

One page of the books of a series, by the store's own series id.

The id is the `storeSeriesId` the store's series entries carry; the
answer carries the series' profile and the next page. The host asks
only a store that declares `catalog.seriesListing`; the default
raises unsupported (`ListSeriesParams` → `EntityListing`).

#### StorefrontEntrypoint.listContributor

```python
async def listContributor(self, _params: abi.ListContributorParams) -> abi.EntityListing
```

One page of the books of a contributor, by the store's own id for them.

The id is the `storeContributorId` the store's credits carry; the
answer carries the person's biography and photo. The host asks only
a store that declares `catalog.contributorListing`; the default
raises unsupported (`ListContributorParams` → `EntityListing`).

#### StorefrontEntrypoint.listFeeds

```python
async def listFeeds(self) -> abi.FeedList
```

The feeds this install offers, given its settings.

Each feed is a ranked list of books (bestsellers, deals, editors'
picks) the host shows as a Discover shelf. The host asks only a store
that declares `catalog.feeds`; the default raises unsupported
(→ `FeedList`).

#### StorefrontEntrypoint.readFeed

```python
async def readFeed(self, _params: abi.ReadFeedParams) -> abi.FeedPage
```

One page of one feed `listFeeds` named, in list order.

The host resolves an audio entry by its identifiers first and, when
none matches, by a unique title and credited-author match; a print
or ebook entry would be matched to other formats by identifiers only
(not done yet, so such entries make no shelf today). The host asks
only a store that declares `catalog.feeds`; the default raises
unsupported
(`ReadFeedParams` → `FeedPage`).

#### StorefrontEntrypoint.readPersonalState

```python
async def readPersonalState(
    self,
    _params: abi.ReadPersonalStateParams,
) -> abi.ReadPersonalStateResult
```

The account holder's own state on the store for the asked titles.

For each title: listening position with the runtime it applies to,
finished flag, ratings on the store's `catalog.ratingScale` (the
three whole-star ratings, or `ratingSteps`; 0 unrated), review,
reading status and start and finish days, each with the time it
last changed. Answer only the fields in `fields` that
`describe()` declares in `catalog.personalReads`, and only the
asked product ids (every title changed since `syncToken` when none
are asked). A store whose `catalog.personalMatch` is
`"identifiers"` finds each of `titles` by its identifiers or
`storeRef` and answers with the title's `productId` and its own
`storeRef`. An entry without a position says the store has none and
may get Bookclerk's, so leave a title that could not be looked up
out. The host merges the answer with Bookclerk's state; the
default raises unsupported (`ReadPersonalStateParams` →
`ReadPersonalStateResult`).

#### StorefrontEntrypoint.writePersonalState

```python
async def writePersonalState(
    self,
    _params: abi.WritePersonalStateParams,
) -> abi.WritePersonalStateResult
```

Saves the account holder's own state on the store.

For each change, write only the fields its `fields` names (a
subset of `catalog.personalWrites`), and answer one outcome per
product id: `applied`, `refused` (the store does not allow it,
such as clearing a rating; the host keeps the patron's value and
does not send it again until it changes) or `failed` (retried
later). When the store asks to slow down or refuses the sign-in
part-way, answer the outcomes so far with `stopCode`
(`rate_limited` or `unauthorized`) and the store's wait in
`stopRetryAfterMs`: the host waits and sends the rest again.
With no outcome yet, raise that error instead. The host posts a
review only when the patron asked for it. The default raises
unsupported
(`WritePersonalStateParams` → `WritePersonalStateResult`).

#### StorefrontEntrypoint.listWantedTitles

```python
async def listWantedTitles(self, _params: abi.ListWantedTitlesParams) -> abi.WantedTitles
```

One page of the titles the account holder wants to read.

For a store whose `describe()` declares `catalog.wantedTitles`.
The host keeps the list and that patron's wishlist the same. All
pages together are the whole list: a title missing
from every page reads as no longer wanted, so raise rather than
leave out titles that could not be read. The default raises
unsupported (`ListWantedTitlesParams` → `WantedTitles`).

#### StorefrontEntrypoint.refreshCredentials

```python
async def refreshCredentials(
    self,
    _params: abi.RefreshCredentialsParams,
) -> abi.RefreshCredentialsResult
```

Refresh one account's sign-in ahead of expiry and say until when it holds.

Refresh when the access token expires within `refreshWithinMs`. The
install that keeps a single-keeper account calls this so the libraries
sharing the account get the new sign-in before the old one lapses; it
must not license or download anything. The default raises unsupported
(`RefreshCredentialsParams` → `RefreshCredentialsResult`).

#### StorefrontEntrypoint.health

```python
async def health(self)
```

Liveness / readiness probe (`HealthOk`).

#### StorefrontEntrypoint.diagnose

```python
async def diagnose(self)
```

Operator-facing diagnostic lines (list of strings).

### WebhookAnswer

```python
@dataclass(frozen=True)
class WebhookAnswer
```

What `webhook_request` returns, sent back to the sender.

**Attributes**

- `status`: HTTP status, 200 to 299 or 400 to 599.
- `body`: `bytes` as they are, `str` as UTF-8 text, a `dict` or `list` as JSON, or `None` for none; at most `MAX_WEBHOOK_RESPONSE_BYTES`.
- `content_type`: JSON, plain text or XML. Left out, it follows the body: `application/json` for JSON, `text/plain` for text. Bytes need one.

### WebhookMessage

```python
@dataclass(frozen=True)
class WebhookMessage
```

One stored webhook request, leased to this pull.

**Attributes**

- `lease_id`: Pass to [`WebhooksBinding.ack`](#webhooksbindingack) to finish or retry it.
- `timestamp`: When the host received it.
- `attempts`: How many pulls have leased it, this one included.
- `headers`: The kept headers, lowercase names.
- `body`: The request body as sent.

### WebhookPullResult

```python
@dataclass(frozen=True)
class WebhookPullResult
```

One pull's leased requests.

**Attributes**

- `messages`: Leased requests, oldest first.
- `missed`: True when requests expired or were dropped since the last pull, so the plugin should resynchronize another way.

### WebhooksBinding

```python
class WebhooksBinding
```

`[[webhooks]]` binding (`env.WEBHOOKS`).

Requests outside services send to the webhook's URL wait in the library
until the plugin pulls them; each pull leases a batch, and `ack`
finishes or retries each lease.

#### WebhooksBinding.__init__

```python
def __init__(self, stub: Any) -> None
```

#### WebhooksBinding.url

```python
async def url(self, name: str) -> str | None
```

The URL an outside service should call for webhook `name`.

**Returns**

The URL, or `None` when the library cannot be reached from the
Internet or webhooks are turned off.

#### WebhooksBinding.pull

```python
async def pull(
    self,
    name: str,
    *,
    batch_size: int=DEFAULT_WEBHOOK_PULL_BATCH,
    visibility_timeout_ms: int=0,
) -> WebhookPullResult
```

Lease up to `batch_size` waiting requests, oldest first.

**Args**

- `name`: The `[[webhooks]]` row.
- `batch_size`: 1 to `MAX_WEBHOOK_PULL_BATCH`.
- `visibility_timeout_ms`: How long leased requests stay hidden from the next pull; 0 means one minute.

**Returns**

The leased requests and whether any were missed.

**Raises**

- `PluginError`: `invalid_params` for an out-of-range option.

#### WebhooksBinding.ack

```python
async def ack(
    self,
    name: str,
    *,
    acks: list[str] | None=None,
    retries: list[str] | None=None,
) -> None
```

Finish or retry leased requests.

**Args**

- `name`: The `[[webhooks]]` row.
- `acks`: Leases whose requests are done and deleted.
- `retries`: Leases whose requests the next pull offers again.

**Raises**

- `PluginError`: `invalid_params` for a malformed lease, too many leases, or a lease in both lists.

## Functions

### provisioned

```python
def provisioned(
    settings: dict[str, str | int | float | bool] | None=None,
    secrets: dict[str, str] | None=None,
    summary: list[str] | None=None,
) -> abi.Provisioned
```

Build a `Provisioned` answer from plain values.

**Args**

- `settings`: Settings to store, by setting key.
- `secrets`: Credentials to seal, by `secret` setting key.
- `summary`: Lines for the setup screen.

**Returns**

The wire shape [`ProvisioningEntrypoint.provision`](#provisioningentrypointprovision) returns.

### gzip_body

```python
def gzip_body(body: bytes) -> bytes
```

Compress a body with gzip, for `Content-Encoding: gzip`.

**Args**

- `body`: The bytes to compress.

**Returns**

The gzip stream's bytes.

### observability_failed

```python
def observability_failed(message: str) -> abi.ObservabilityOutcome
```

The batch was refused for good.

**Args**

- `message`: Why.

**Returns**

The `failed` outcome.

### observability_ok

```python
def observability_ok() -> abi.ObservabilityOutcome
```

The platform took every record.

**Returns**

The `ok` outcome.

### observability_partial

```python
def observability_partial(
    rejected_records: int,
    message: str | None=None,
) -> abi.ObservabilityOutcome
```

The platform took the batch but refused some records for good.

**Args**

- `rejected_records`: Records the platform refused.
- `message`: The platform's reason.

**Returns**

The `partial` outcome; never retried.

### observability_retry

```python
def observability_retry(
    retry_after_ms: int | None=None,
    message: str | None=None,
) -> abi.ObservabilityOutcome
```

The batch was not taken and may succeed later.

**Args**

- `retry_after_ms`: The platform's `Retry-After` in milliseconds; `None` lets the host back off on its own.
- `message`: Why.

**Returns**

The `retry` outcome.

### otlp_outcome

```python
def otlp_outcome(
    status: int,
    retry_after: str | None,
    content_type: str | None,
    body: bytes,
    now: float | None=None,
) -> abi.ObservabilityOutcome
```

Turn one OTLP/HTTP answer into an outcome.

`2xx` is `ok`, or `partial` when its `partial_success` rejected
records; `408`, `429`, `502`, `503` and `504` are `retry`
with the receiver's `Retry-After`; anything else is `failed` with the
receiver's message.

**Args**

- `status`: The HTTP status code.
- `retry_after`: The `Retry-After` header, or `None`.
- `content_type`: The `Content-Type` header, or `None`.
- `body`: The response body.
- `now`: The current Unix time in seconds, for an HTTP-date `Retry-After`; defaults to the clock.

**Returns**

What became of the batch.

### outcome_from_network_error

```python
def outcome_from_network_error(error: BaseException) -> abi.ObservabilityOutcome
```

Turn a failed `fetch` (no answer at all) into a `retry`.

**Args**

- `error`: What `fetch` raised.

**Returns**

A `retry` outcome that lets the host back off.

### outcome_from_otlp_response

```python
async def outcome_from_otlp_response(resp: Any) -> abi.ObservabilityOutcome
```

Read a `fetch` answer from an OTLP/HTTP receiver; see [`otlp_outcome`](#otlp_outcome).

**Args**

- `resp`: The receiver's response (a JS `Response` or anything with `status`, `headers.get` and `arrayBuffer()`). Its body is consumed.

**Returns**

What became of the batch.

### parse_partial_success

```python
def parse_partial_success(content_type: str | None, body: bytes) -> tuple[int, str] | None
```

Read the `partial_success` of an OTLP export response.

The three signals share its layout: field 1 holds the rejected count,
field 2 the message.

**Args**

- `content_type`: The `Content-Type` header, or `None`.
- `body`: The response body.

**Returns**

`(rejected, message)`, or `None` when the body has none or cannot
be read (an unreadable `2xx` body still means the batch was taken).

### parse_retry_after

```python
def parse_retry_after(value: str | None, now: float) -> int | None
```

Parse a `Retry-After` header: delay seconds or an HTTP date.

**Args**

- `value`: The header, or `None`.
- `now`: The current Unix time in seconds.

**Returns**

The wait in milliseconds, capped at `MAX_OBSERVABILITY_RETRY_AFTER_MS`,
or `None` when the header is absent or unreadable.

### body_text

```python
def body_text(record: Mapping[str, Any]) -> str
```

The text of a record's body; an absent body is empty.

**Args**

- `record`: The record.

**Returns**

The message text.

### epoch_seconds

```python
def epoch_seconds(nanos: int) -> float
```

Seconds since the Unix epoch with millisecond precision (HEC, GELF).

**Args**

- `nanos`: Nanoseconds since the Unix epoch.

**Returns**

Seconds, with three decimals at most.

### gelf_field_name

```python
def gelf_field_name(name: str) -> str
```

A GELF additional field name for an attribute, with its leading `_`.

**Args**

- `name`: The attribute name.

**Returns**

Characters outside `[A-Za-z0-9_.-]` as `_`; `id` (GELF reserves
`_id`) as `id_`.

### gelf_message

```python
def gelf_message(
    record: Mapping[str, Any],
    resource: Mapping[str, Any],
    host: str | None=None,
) -> dict[str, Any]
```

Format one record as a GELF 1.1 message.

**Args**

- `record`: The record.
- `resource`: The batch's resource attributes.
- `host`: `host`; default the resource's `host.name`, then `service.instance.id`, `service.name`, then `bookclerk`.

**Returns**

The message, with `_trace_id`, `_span_id`, `_scope`,
`_severity` and each attribute (numbers as numbers, anything else
as text) as additional fields.

### hec_body

```python
def hec_body(events: Sequence[Mapping[str, Any]]) -> str
```

Join HEC events into one request body, one JSON object per line.

### hec_events

```python
def hec_events(
    doc: Mapping[str, Any],
    index: str | None=None,
    host: str | None=None,
    source: str | None=None,
    sourcetype: str='bookclerk:log',
) -> list[dict[str, Any]]
```

Turn a records document into Splunk HEC events, one per record.

**Args**

- `doc`: The parsed batch.
- `index`: The index; the token's default when `None`.
- `host`: `host`; default the resource's `host.name`, else `service.instance.id`.
- `source`: `source`; default the resource's `service.name`.
- `sourcetype`: `sourcetype`.

**Returns**

Events with `time`, `event` (body text) and `fields`
(`severity`, `trace_id`, `span_id`, `scope` and every
attribute that is not `null`, as text); see [`hec_body`](#hec_body).

### level_name

```python
def level_name(record: Mapping[str, Any]) -> str
```

The lower-case level name of a record.

**Args**

- `record`: The record.

**Returns**

Its severity text in lower case, else `trace`, `debug`, `info`,
`warn`, `error`, `fatal` or `unknown` from its number.

### loki_label_name

```python
def loki_label_name(name: str) -> str
```

A name made safe for a Loki label or structured metadata key.

**Args**

- `name`: The attribute name.

**Returns**

Characters outside `[A-Za-z0-9_]` as `_`, with a `_` before a
leading digit; `_` for an empty name.

### loki_push

```python
def loki_push(
    doc: Mapping[str, Any],
    labels: Sequence[str]=(),
    structured_metadata: bool=True,
) -> dict[str, Any]
```

Turn a records document into a Loki push request (JSON).

Each record becomes one line (its body text) in the stream of its
labels: `service_name` from the resource, `level` and any of
`labels` the record or resource carries. Other attributes,
`trace_id`, `span_id` and `scope_name` go into structured metadata.

**Args**

- `doc`: The parsed batch.
- `labels`: Attribute names to send as stream labels; keep them few.
- `structured_metadata`: Whether to send structured metadata (Loki 3).

**Returns**

`{"streams": [...]}`, streams in order of their first record.

### parse_records

```python
def parse_records(body: bytes) -> dict[str, Any]
```

Parse a `records` batch body.

**Args**

- `body`: The batch's `body`, at most `MAX_OBSERVABILITY_BATCH_BYTES`.

**Returns**

`{"resource": {...}, "records": [...]}`; each record has
`timeUnixNano` and `observedTimeUnixNano` (decimal text),
`severityNumber`, `severityText`, `body`, `attributes`,
`scope` and, when set, `traceId`, `spanId` and `eventName`.

**Raises**

- `ValueError`: The body is larger than a batch may be or is not a records document.

### parse_tail_items

```python
def parse_tail_items(body: bytes) -> list[dict[str, Any]]
```

Parse a `tail` batch body: one finished unit of work per item.

A tail consumer (a destination the library's `tail_consumers` names)
receives every finished request, job, event delivery, service pass and
plugin call with the logs and exceptions recorded while it ran, after
redaction. The shapes follow Cloudflare's `TailItem` and match the
Rust and TypeScript SDKs (shared fixture `tail-items.json`).

**Args**

- `body`: The batch's `body`, at most `MAX_OBSERVABILITY_BATCH_BYTES`.

**Returns**

The items, in order: `scriptName`, `event` (`kind` and the
fields its kind has), `eventTimestamp` and `wallTimeMs` (ms),
`outcome`, `logs` (`timestamp`, `level`, `message`,
`fields`), `exceptions` (`timestamp`, `name`, `message`),
`traceId`, `spanId` and `truncated`; missing lists, fields and
flags filled in, unknown fields dropped.

**Raises**

- `ValueError`: The body is larger than a batch may be, is not a JSON array, or an item lacks a field or has one of the wrong type.

### record_time

```python
def record_time(record: Mapping[str, Any]) -> int
```

A record's time in nanoseconds: its own, else when the host saw it.

**Args**

- `record`: The record.

**Returns**

Nanoseconds since the Unix epoch; 0 when neither is set.

### syslog_frame

```python
def syslog_frame(line: str) -> bytes
```

Frame a syslog message for a stream (RFC 6587 octet counting).

**Args**

- `line`: The message.

**Returns**

Its length in bytes, a space and the message.

### syslog_line

```python
def syslog_line(
    record: Mapping[str, Any],
    resource: Mapping[str, Any],
    facility: int=1,
    hostname: str | None=None,
    app_name: str | None=None,
    msgid: str | None=None,
    structured_data_id: str=SYSLOG_DEFAULT_SD_ID,
    bom: bool=False,
    max_bytes: int=SYSLOG_DEFAULT_MAX_BYTES,
) -> str
```

Format one record as an RFC 5424 syslog message.

`<PRI>1 TIMESTAMP HOSTNAME APP-NAME - MSGID [SD] MSG`: one structured
data element with `trace_id`, `span_id`, `scope` and each
attribute; MSG the body text. A message longer than `max_bytes` loses
the end of MSG, then the structured data if the header leaves no room.

**Args**

- `record`: The record.
- `resource`: The batch's resource attributes.
- `facility`: Facility, 0 to 23 (1, user-level, by default).
- `hostname`: HOSTNAME; default the resource's `host.name`, else `service.instance.id`.
- `app_name`: APP-NAME; default the resource's `service.name`.
- `msgid`: MSGID; default `-`.
- `structured_data_id`: The SD-ID.
- `bom`: Whether MSG starts with a byte order mark.
- `max_bytes`: Longest message in bytes, at least `SYSLOG_MIN_MAX_BYTES`.

**Returns**

The message, without framing (see [`syslog_frame`](#syslog_frame)).

**Raises**

- `ValueError`: `facility` is not 0 to 23 or `max_bytes` is too small.

### syslog_sd_name

```python
def syslog_sd_name(name: str) -> str
```

An SD-NAME: printable US-ASCII except `=`, space, `]`, `"`; 32 at most.

**Args**

- `name`: The name.

**Returns**

The name with other characters as `_`; `_` for an empty name.

### syslog_severity

```python
def syslog_severity(severity_number: int) -> int
```

The syslog severity (RFC 5424) of an OTel severity number.

**Args**

- `severity_number`: The OTel severity number.

**Returns**

7 for TRACE and DEBUG, 6 for INFO or unset, 4 for WARN, 3 for ERROR,
2 for FATAL.

### syslog_timestamp

```python
def syslog_timestamp(nanos: int) -> str
```

An RFC 3339 UTC time with microseconds, as RFC 5424 takes it.

**Args**

- `nanos`: Nanoseconds since the Unix epoch.

**Returns**

`YYYY-MM-DDTHH:MM:SS.ffffffZ`.

### value_text

```python
def value_text(value: Any) -> str | None
```

A value as text.

**Args**

- `value`: A plain JSON value.

**Returns**

A string as it is, `true`/`false`, a number in its shortest form,
arrays and objects as compact JSON, or `None` for `null`.

### pack_embedding_vectors

```python
def pack_embedding_vectors(vectors: Sequence[Sequence[float]]) -> bytes
```

Pack embedding vectors into the wire form of `AiTextEmbeddingsOutput["vectors"]`.

**Args**

- `vectors`: One vector per input text, all of one length.

**Returns**

Little-endian 32-bit floats, concatenated.

**Raises**

- `PluginError`: `internal` when the vectors differ in length.

### unpack_embedding_vectors

```python
def unpack_embedding_vectors(data: bytes, dimensions: int) -> list[list[float]]
```

Split the wire form of `AiTextEmbeddingsOutput["vectors"]` into vectors.

**Args**

- `data`: Little-endian 32-bit floats, concatenated.
- `dimensions`: Numbers per vector.

**Returns**

One vector per `dimensions` numbers.

**Raises**

- `PluginError`: `internal` when the bytes are not whole vectors.

### pack_speech_samples

```python
def pack_speech_samples(samples: Sequence[int]) -> bytes
```

Pack audio samples into the wire form of `AiSpeechToTextInput["audio"]`.

**Args**

- `samples`: One channel of signed 16-bit samples at `AI_SPEECH_SAMPLE_RATE_HZ`.

**Returns**

Signed 16-bit little-endian samples, concatenated.

**Raises**

- `PluginError`: `invalid_params` when a sample does not fit 16 bits.

### unpack_speech_samples

```python
def unpack_speech_samples(data: bytes) -> list[int]
```

Split the wire form of `AiSpeechToTextInput["audio"]` into samples.

**Args**

- `data`: Signed 16-bit little-endian samples, concatenated.

**Returns**

The samples.

**Raises**

- `PluginError`: `invalid_params` when the bytes are not whole samples.

### cli_args

```python
def cli_args(params: Any) -> dict[str, str]
```

Turn `CliInvokeParams.args` (`[{name, value}]`) into a `{name: value}` dict.

**Args**

- `params`: `CliInvokeParams` (JS or Python).

**Returns**

Argument values keyed by name.

### decode_extensible_config

```python
def decode_extensible_config(cfg: Any) -> Any
```

Decode an `ExtensibleConfig` into the plain value on `env.CONFIG`.

**Args**

- `cfg`: `{"schemaVersion", "mediaType", "payload"}` (JS or Python).

**Returns**

The parsed JSON object for JSON media types (`{}` when empty or
malformed); `{"mediaType", "text"}` for other media types.

### decode_socket_attachment

```python
def decode_socket_attachment(data: bytes) -> Any
```

Decode stored socket attachment bytes.

**Args**

- `data`: Bytes the host kept.

**Returns**

The JSON value, `None` when empty, or the text itself when the bytes
are not JSON (an attachment another SDK stored).

### encode_socket_attachment

```python
def encode_socket_attachment(value: Any) -> bytes
```

Encode a socket attachment as the host stores it: UTF-8 JSON.

**Args**

- `value`: JSON-serializable value; `None` stores no bytes.

**Returns**

At most `MAX_SOCKET_ATTACHMENT_BYTES` bytes.

**Raises**

- `PluginError`: `invalid_params` when JSON cannot encode the value, `payload_too_large` when it does not fit.

### event_batch_results

```python
def event_batch_results(
    batch: EventBatch,
    failed: BaseException | None,
) -> list[dict[str, Any]]
```

Translate recorded outcomes into the wire `EventResult` list.

**Args**

- `batch`: The delivered batch.
- `failed`: Exception raised by the author's `event()`, if any; undecided messages then retry instead of ack.

**Returns**

One flat `{"kind": ...}` result per message, in delivery order.

### granted_databases

```python
def granted_databases(
    granted: _GrantedFetcher,
    database_tokens: dict[str, str],
    *,
    signal: Any | None=None,
) -> dict[str, DatabaseBinding]
```

Build named [`DatabaseBinding`](db_value.md#databasebinding) objects over `POST /db/execute`.

Each entry of `database_tokens` (binding name → per-invocation grant
token) becomes an isolated D1-shaped binding whose terminal methods
(`first`, `run`, `all`, `batch`) are async and route through the
granted transport — the same objects the adapter installs on `env`.

**Args**

- `granted`: Granted-channel fetcher (`GRANTED` service binding).
- `database_tokens`: Binding name → grant token.
- `signal`: Optional `AbortSignal` forwarded to every request.

**Returns**

Binding name → [`DatabaseBinding`](db_value.md#databasebinding).

### job_outcome_for

```python
def job_outcome_for(
    job: JobController,
    returned: Any,
    failed: BaseException | None,
) -> dict[str, Any]
```

Translate a `job()` return / raise into the wire `JobOutcome`.

**Args**

- `job`: The controller handed to the author.
- `returned`: The author's return value (`{"message", "bytesCopied"}` or `None`).
- `failed`: Exception raised by the author, if any.

**Returns**

A flat `{"kind": ...}` outcome record.

### js

```python
def js(value: Any) -> Any
```

Convert a Python value to a JS value for Workers RPC results.

Inside the isolate this uses `pyodide.ffi.to_js` with plain-object
dictionaries (`bytes` become `Uint8Array`); when `to_js` is not
available it falls back to `JSON.parse(json.dumps(value))`. Under the
authoring stubs the value is returned unchanged.

**Args**

- `value`: JSON-serializable Python value (`bytes` allowed for `Data`).

**Returns**

The JS value (or the original Python value under the authoring stubs).

### json_payload

```python
def json_payload(value: Any) -> dict[str, Any]
```

Wrap a JSON-serializable value as an `application/json` `ExtensibleConfig`.

This is the shape of `CliInvokeResult.payload` and every other extensible
payload on the wire (schema version 1).

**Args**

- `value`: JSON-serializable Python value.

**Returns**

`{"schemaVersion": 1, "mediaType": "application/json", "payload": bytes}`.

### py

```python
def py(value: Any) -> Any
```

Convert a JS value delivered over Workers RPC into plain Python.

`JsProxy` objects are converted with `to_py()` (`Uint8Array` →
`bytes` at any depth). The Workers runtime converts the arguments of a
call before the handler sees them, so a `dict` or `list` may hold
`memoryview` values too, and those become `bytes` the same way. Other
Python values pass through unchanged.

**Args**

- `value`: A JsProxy or Python value.

**Returns**

A plain Python value (`dict` / `list` / `bytes` / scalars).

### queue_batch_results

```python
def queue_batch_results(
    batch: QueueBatch,
    failed: BaseException | None,
) -> list[dict[str, Any]]
```

Translate recorded outcomes into the wire `QueueResult` list.

**Args**

- `batch`: The delivered batch.
- `failed`: Exception raised by the author's `queue()`, if any; undecided messages then retry instead of ack.

**Returns**

One flat `{"kind": ...}` result per message, in delivery order.

### socket_message_data

```python
def socket_message_data(frame: Any) -> str | bytes
```

The message a handler receives for one wire frame.

**Args**

- `frame`: Decoded wire `SocketFrame` (`{"kind", "value"}`).

**Returns**

`str` for a text frame, `bytes` for a binary one.

### transport_database

```python
def transport_database(transport: Any) -> DatabaseBinding
```

Wrap an adapter `GrantedDatabaseTransport` stub as a [`DatabaseBinding`](db_value.md#databasebinding).

**Args**

- `transport`: Stub exposing `executeBytes(bytes) -> bytes`, `executeStreamedBytes(bytes) -> bytes` and `limitsBytes() -> bytes`.

**Returns**

D1-shaped binding whose terminal methods route through the transport.

### transport_events

```python
def transport_events(stub: Any, scopes: Sequence[str]=()) -> EventsBinding
```

Wrap the adapter's granted events stub as an [`EventsBinding`](#eventsbinding).

**Args**

- `stub`: `SettledTransport` JS stub from the granted context.
- `scopes`: Approved consent scopes, for [`EventsBinding.granted`](#eventsbindinggranted).

**Returns**

The author-facing binding.

### transport_bucket

```python
def transport_bucket(stub: Any) -> Bucket
```

Wrap the adapter's granted bucket stub as a [`Bucket`](#bucket).

**Args**

- `stub`: `SettledTransport` JS stub from the granted context.

**Returns**

The author-facing binding.

### transport_metrics_dataset

```python
def transport_metrics_dataset(
    stub: Any,
    budget: _DataPointBudget | None=None,
) -> MetricsDataset
```

Wrap the adapter's granted dataset stub as a [`MetricsDataset`](#metricsdataset).

**Args**

- `stub`: `SettledTransport` JS stub from the granted context.
- `budget`: The invocation's shared point count; a fresh one when omitted.

**Returns**

The author-facing binding.

### wire_data_point

```python
def wire_data_point(point: Mapping[str, Any] | None) -> dict[str, list[Any]]
```

Check one data point against the per-point limits and put it in wire form.

**Args**

- `point`: `{"blobs", "doubles", "indexes"}`, each optional.

**Returns**

`{"blobs", "doubles", "indexes"}` as the host's `/metrics/write`
route reads them (bytes as `{"b64": ...}`).

**Raises**

- `PluginError`: `invalid_params` naming the first limit broken.

### transport_kv

```python
def transport_kv(stub: Any) -> KvNamespace
```

Wrap the adapter's granted KV stub as a [`KvNamespace`](#kvnamespace).

**Args**

- `stub`: `SettledTransport` JS stub from the granted context.

**Returns**

The author-facing binding.

### transport_queue

```python
def transport_queue(stub: Any) -> QueueBinding
```

Wrap the adapter's granted queue stub as a [`QueueBinding`](#queuebinding).

**Args**

- `stub`: `SettledTransport` JS stub from the granted context.

**Returns**

The author-facing binding.

### transport_sockets

```python
def transport_sockets(stub: Any) -> SocketsBinding
```

Wrap the adapter's granted sockets stub as a [`SocketsBinding`](#socketsbinding).

**Args**

- `stub`: `SocketsTransport`-shaped JS stub from the granted context.

**Returns**

The author-facing binding.

### transport_webhooks

```python
def transport_webhooks(stub: Any) -> WebhooksBinding
```

Wrap the adapter's granted webhooks stub as a [`WebhooksBinding`](#webhooksbinding).

**Args**

- `stub`: `WebhooksTransport`-shaped JS stub from the granted context.

**Returns**

The author-facing binding.

### stream_copy

```python
async def stream_copy(job: JobController) -> dict[str, Any]
```

Run one `stream_copy` job, as the Rust and TypeScript SDKs do.

Opens `from` on the job's input, stages it on the output under
[`stream_copy_commit_token`](#stream_copy_commit_token), checks for cancellation, then commits.
Cancellation, or a failed put, progress report or commit, aborts the
stage (best effort) before the error goes back. Call it from the default
entrypoint's `job`:

```
async def job(self, job: JobController) -> dict:
    return await stream_copy(job)
```

**Args**

- `job`: The job invocation.

**Returns**

The completion, carrying the bytes written.

**Raises**

- `PluginError`: `unsupported` for another command type, `invalid_params` for a bad payload, `unavailable` when the host granted no input or output, `cancelled` when the host cancelled the job, or the input's or output's own error.

### stream_copy_commit_token

```python
def stream_copy_commit_token(idempotency_key: str, step_id: str, dest_key: str) -> str
```

The retry-stable commit token for one stream-copy step.

`sc-` and 32 hex digits of SHA-256 over the idempotency key, a zero
byte, the step id (`stream_copy` when empty), a zero byte and the
destination key, as the Rust and TypeScript SDKs write it. It leaves out
the invocation id and attempt: publishing is at-least-once, so a
reclaimed attempt stages and commits the same token.

**Args**

- `idempotency_key`: The job's durable idempotency key.
- `step_id`: The step id; empty for a single-step job.
- `dest_key`: The destination object key.

**Returns**

The token (letters, digits and `-` only).

## Constants

### FEATURE_SCALAR_LIMITS

```python
FEATURE_SCALAR_LIMITS: str = 'rpc.scalarLimits'
```

Guest honors scalar / stream-window / list-page caps (`rpc.scalarLimits`).

### FEATURE_STORAGE_CHANGES

```python
FEATURE_STORAGE_CHANGES: str = 'storage.changes'
```

Guest implements `Destination.changes` (`storage.changes`).

### FEATURE_STORAGE_CHECKED_WRITE

```python
FEATURE_STORAGE_CHECKED_WRITE: str = 'storage.checkedWrite'
```

Guest enforces `WriteOptions.ifMatch` / `ifNoneMatch` by writing, then
checking and withdrawing its write when another got in first
(`storage.checkedWrite`); a reader may briefly see the losing write.

### FEATURE_STORAGE_CONDITIONAL_WRITE

```python
FEATURE_STORAGE_CONDITIONAL_WRITE: str = 'storage.conditionalWrite'
```

Guest enforces `WriteOptions.ifMatch` / `ifNoneMatch` (`storage.conditionalWrite`).

### FEATURE_STORAGE_CONDITIONED_MOVE

```python
FEATURE_STORAGE_CONDITIONED_MOVE: str = 'storage.conditionedMove'
```

Guest enforces `MoveOptions.ifSourceMatch` on `Destination.move` itself:
it moves only the listed object and refuses a changed source with
`conflict` (`storage.conditionedMove`). Where it cannot rename atomically
it may copy the listed bytes to the target, keep the source and still
answer `conflict`, so a caller must expect a published target after a
conflict. Without it a host that needs the guarantee copies and then
calls `deleteIfMatch`.

### FEATURE_STORAGE_COPY

```python
FEATURE_STORAGE_COPY: str = 'storage.copy'
```

Guest implements server-side `Destination.copy` (`storage.copy`).

### FEATURE_STORAGE_DELETE_IF_MATCH

```python
FEATURE_STORAGE_DELETE_IF_MATCH: str = 'storage.deleteIfMatch'
```

Guest enforces object identity in the provider delete operation. One that
cannot tell until it asks the instance's service declares it and answers
`deleteIfMatch` with `unsupported` where the service does not enforce it.

### FEATURE_STORAGE_DELETE_MANY

```python
FEATURE_STORAGE_DELETE_MANY: str = 'storage.deleteMany'
```

Guest implements `Destination.deleteMany` (`storage.deleteMany`).

### FEATURE_STORAGE_HEAD_MANY

```python
FEATURE_STORAGE_HEAD_MANY: str = 'storage.headMany'
```

Guest implements `Destination.headMany` (`storage.headMany`).

### FEATURE_STORAGE_MOVE

```python
FEATURE_STORAGE_MOVE: str = 'storage.move'
```

Guest implements `Destination.move` (`storage.move`).

### FEATURE_STORAGE_MOVE_MANY

```python
FEATURE_STORAGE_MOVE_MANY: str = 'storage.moveMany'
```

Guest implements `Destination.moveMany` (`storage.moveMany`).

### FEATURE_STREAMS

```python
FEATURE_STREAMS: str = 'rpc.streams'
```

Media moves through transferred `ByteRange` / `ByteSource` streams (`rpc.streams`).

### MAX_BATCH_KEYS

```python
MAX_BATCH_KEYS: int = 256
```

Maximum keys or key pairs in one `Destination.moveMany`, `deleteMany` or
`headMany` call, and maximum outcomes in one reply.

### MAX_CHANGES_CURSOR_BYTES

```python
MAX_CHANGES_CURSOR_BYTES: int = 4096
```

Maximum bytes of a `Destination.changes` cursor.

### MAX_CHANGES_PAGE

```python
MAX_CHANGES_PAGE: int = 256
```

Maximum changes in one `Destination.changes` page.

### MAX_CHECKPOINT_BYTES

```python
MAX_CHECKPOINT_BYTES: int = 65536
```

Maximum job / event checkpoint payload size (bytes).

### MAX_LIST_PAGE

```python
MAX_LIST_PAGE: int = 256
```

Maximum objects in one `Destination.list` page.

### MAX_PLUGIN_MIGRATION_OPS

```python
MAX_PLUGIN_MIGRATION_OPS: int = 256
```

Maximum already-separated operations in one plugin-owned migration.

### MAX_PLUGIN_MIGRATION_REGISTRATION_BYTES

```python
MAX_PLUGIN_MIGRATION_REGISTRATION_BYTES: int = 262144
```

Maximum aggregate UTF-8 bytes of plugin migration ids plus SQL in one `databaseMigrations` registration.

### MAX_PLUGIN_MIGRATION_TOTAL_OPS

```python
MAX_PLUGIN_MIGRATION_TOTAL_OPS: int = 2048
```

Maximum already-separated operations across one `databaseMigrations` registration.

### MAX_SCALAR_BYTES

```python
MAX_SCALAR_BYTES: int = 262144
```

Maximum decoded size of an ordinary RPC scalar value (not a stream window).

### MAX_SOCKET_ATTACHMENT_BYTES

```python
MAX_SOCKET_ATTACHMENT_BYTES: int = 2048
```

Largest per-socket attachment the host keeps for a sleeping guest.

### MAX_TAIL_ITEM_LOGS

```python
MAX_TAIL_ITEM_LOGS = 1000
```

### MAX_SOCKET_FRAME_BYTES

```python
MAX_SOCKET_FRAME_BYTES: int = 262144
```

Largest WebSocket message, text or binary, that `Sockets.send` accepts or
`SocketHandler.message` delivers.

### MAX_STREAM_WINDOW_BYTES

```python
MAX_STREAM_WINDOW_BYTES: int = 1048576
```

Maximum bytes returned by one `ByteSource.pull` (flow-control window).

### MAX_WEBHOOK_LEASE_ID_BYTES

```python
MAX_WEBHOOK_LEASE_ID_BYTES: int = 128
```

Longest `WebhookDelivery.leaseId`, in bytes.

### MAX_WEBHOOK_NAME_BYTES

```python
MAX_WEBHOOK_NAME_BYTES: int = 32
```

Longest `[[webhooks]]` name, in bytes.

### MAX_WEBHOOK_PULL_BATCH

```python
MAX_WEBHOOK_PULL_BATCH: int = 100
```

Most deliveries one `Webhooks.pull` returns.

### MAX_WEBHOOK_VISIBILITY_MS

```python
MAX_WEBHOOK_VISIBILITY_MS: int = 43200000
```

Longest `Webhooks.pull` visibility timeout, in milliseconds (12 hours).

### OBSERVABILITY_DATA_POINT_EVENT

```python
OBSERVABILITY_DATA_POINT_EVENT: str = 'bookclerk.data_point'
```

The event name of every log record in a `dataPoints` batch: one record
is one custom data point, its time the point's, its attributes
`bookclerk.plugin`, `bookclerk.dataset`, `index1`, `blob1` onwards,
`double1` onwards and `_sample_interval`.

### PRODUCT_API_VERSION

```python
PRODUCT_API_VERSION: int = 3
```

Product ABI version (`plugin.toml` `api_version` / `describe().apiVersion`).

### DataPointValue

```python
DataPointValue = str | bytes | bytearray | memoryview | None
```

A blob or index value: text, bytes, or `None`.

### SYSLOG_DEFAULT_MAX_BYTES

```python
SYSLOG_DEFAULT_MAX_BYTES = 8192
```

### SYSLOG_DEFAULT_SD_ID

```python
SYSLOG_DEFAULT_SD_ID = 'bookclerk@32473'
```

### SYSLOG_MIN_MAX_BYTES

```python
SYSLOG_MIN_MAX_BYTES = 480
```

### TAIL_HOST_SCRIPT_NAME

```python
TAIL_HOST_SCRIPT_NAME = 'bookclerkd'
```

### STREAM_COPY_COMMAND

```python
STREAM_COPY_COMMAND = 'stream_copy'
```

The job command type [`stream_copy`](#stream_copy) runs.
