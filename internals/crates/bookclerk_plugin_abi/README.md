# bookclerk_plugin_abi

Authoritative Bookclerk plugin ABI (`api_version` 3).

Version 3 is the capability-driven object-capability ABI (Cap'n Proto RPC,
transferred byte streams). The guest root is [`PluginWorker`]:
`describe()` advertises typed [`PluginCapabilities`](../bookclerk_plugin_abi_wire/generated.md#plugincapabilities), then
`open(invocation, bindings)` returns the exported [`Entrypoints`](#entrypoints)
(`storefront`, `storage`, `databaseAdapter`, `remoteLibrary`, `cli`,
`oidc`, `metadata`, `covers`, `metadataFiles`, `notifier`, `ai`, `provisioning`, `observabilityDestination`, plus the `eventConsumer` / `jobRunner` triggers). Host-granted
[`Bindings`](#bindings) carry `CONFIG` / `SECRETS`, the `EVENTS` publisher, and named
`[[databases]]` sessions — the Workers `env` idiom.

## Audience

- **Guest authors** — implement [`PluginWorker`](#pluginworker) and the entrypoint traits
  against these DTOs (via `bookclerk-plugin-sdk`, `@bookclerk/plugin-sdk`,
  or a language binding generated from the same schema).
- **Host / SDK maintainers** — drive entrypoint capabilities, seal
  credentials, and upsert library rows without depending on store-specific
  crates.

Product narrative (jail, consent, install layout) lives in
[`docs/plugins/README.md`](https://github.com/bookclerk/bookclerk/blob/main/docs/plugins/README.md).
This crate is the typed wire contract only.

## Schema

The Cap'n Proto schema at
[`schema/plugin.capnp`](https://github.com/bookclerk/bookclerk/blob/main/crates/bookclerk-plugin-abi/schema/plugin.capnp)
is the single source of truth: RPC interfaces, product constants, database
enums, and the "Typed method payloads" section. Types here are the Rust
projection; the TypeScript and
Python SDK projections are generated from the same schema by
`scripts/gen-plugin-abi.py`, which also drift-checks this crate. Wire DTO
fields serialize as **camelCase**.

Install manifests validate against [`PLUGIN_TOML_SCHEMA_JSON`](#plugin_toml_schema_json)
(`schema/plugin-toml.json`).

## Versioning

[`PRODUCT_API_VERSION`](#product_api_version) is `3` (capability-driven Cap'n Proto / Workers
RPC). Product spawn requires `plugin.toml` `api_version = 3`. There is no
`protocol` key.

## Modules

| Module | Contents |
| --- | --- |
| [`ai`](ai.md) | Checks on model listings, model runs and their replies |
| [`metadata_files`](metadata_files.md) | Checks on `metadataFiles` requests and the records dialects return |
| [`methods`](methods/README.md) | Capability / consent method name constants (`login`, `event`, …) |
| [`notifications`](notifications.md) | Checks on notification messages, addresses, raises and notifier replies |
| [`provision`](provision.md) | Checks on what a guided setup (`provisioning`) returns |
| [`observability`](observability.md) | Checks on what an observability destination answers |
| Crate-root DTOs | [`PluginDescribe`](#plugindescribe), health, CLI, destination objects |
| [`kind`](kind.md) | Kind-specific DTOs (source / integration / output) |
| [`settings_schema`](settings_schema.md) | `[[settings]]` operator settings schema shared by manifest and host |
| [`package_version`](package_version.md) | `plugin.toml` `version` parsing and ordering for schema pinning |
| [`db`](db.md) | Host-private database connect params (feature `host`) |
| [`error`](../bookclerk_plugin_abi_wire/error.md) | [`PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror) / [`PluginErrorCode`](../bookclerk_plugin_abi_wire/error.md#pluginerrorcode) |
| [`guest_sql`](../bookclerk_plugin_abi_sql/guest_sql.md) | SQL-v1 grammar / guest admission |
| [`sql_desugar`](../bookclerk_plugin_abi_sql/sql_desugar.md) | Host-only semantic desugars (`NULLS`, `NULLIF`) |
| [`plugin_capnp`](../bookclerk_plugin_abi_wire/plugin_capnp/README.md) | Generated Cap'n Proto RPC interfaces |

| Item | Kind | Summary |
| --- | --- | --- |
| [`HostAdapterDatabaseSession`](#hostadapterdatabasesession) | trait | Host-only view of an open adapter session. |
| [`Activity`](#activity) | trait | What patrons do with books, granted on `Bindings::activity`. |
| [`AdapterDatabaseSession`](#adapterdatabasesession) | trait | Host ↔ database adapter session (`capabilities` + typed `execute`). |
| [`AiModels`](#aimodels) | trait | `ai` entrypoint: serves models to the host and, through the `AI` binding, to every plugin with the grant. |
| [`AiRunner`](#airunner) | trait | `AI` binding: runs a model served by a deployed model plugin (`Bindings::ai`). |
| [`Cancellation`](#cancellation) | trait | Transport cancellation. SDKs project this into a locally created `AbortSignal` (AbortSignal is not a serializable Workers RPC value). |
| [`ContentSource`](#contentsource) | trait | Storefront content source (not byte `Source`). |
| [`Database`](#database) | trait | Database factory. Sessions cannot survive suspension. |
| [`Destination`](#destination) | trait | Destination capability (storage). |
| [`Discover`](#discover) | trait | Books in the stores and a patron's recommendations, granted on `Bindings::discover`. Only `Self::matches` answers prices, to a patron who may see them. |
| [`EventConsumer`](#eventconsumer) | trait | `[[events.consumers]]` handler (`Entrypoints::event_consumer`). |
| [`EventPublisher`](#eventpublisher) | trait | `EVENTS` binding: host-served outbox publisher (`Bindings::events`). |
| [`GuestDatabase`](#guestdatabase) | trait | Host-granted SQL transport for job plugin authors (no `capabilities`). |
| [`Ingress`](#ingress) | trait | `ingress` entrypoint: a public address provider (a relay, or a dynamic DNS name). The library runs at most one at a time. |
| [`JobRunner`](#jobrunner) | trait | `[triggers] jobs` handler (`Entrypoints::job_runner`). |
| [`KvNamespace`](#kvnamespace) | trait | Durable key/value namespace: Workers `KVNamespace`-shaped binding the host serves from the library database, scoped to the plugin and the namespace a `[[kv_namespaces]]` row names. Values live in the library, so an instance moved to another host reads its own keys. |
| [`Library`](#library) | trait | The books the library knows, granted on `Bindings::library`. |
| [`MediaDownloader`](#mediadownloader) | trait | `mediaDownload` entrypoint: downloads cover images on the host's behalf. |
| [`MetadataFiles`](#metadatafiles) | trait | `metadataFiles` entrypoint: converts metadata files (sidecars) next to an edition's media to and from `crate::MetadataFileRecord`s. |
| [`MetadataProvider`](#metadataprovider) | trait | `metadata` entrypoint: bibliographic lookups against a public catalog. |
| [`MetricsDataset`](#metricsdataset) | trait | `[[metrics.datasets]]` binding: writes custom metrics data points (`Bindings::metrics_datasets`). |
| [`NotificationRaiser`](#notificationraiser) | trait | `NOTIFY` binding: raises the notification types the plugin declares in `[[notifications.types]]` and takes a notifier's delivery reports (`Bindings::notify`). |
| [`Notifier`](#notifier) | trait | `notifier` entrypoint: delivers one host-rendered notification to one destination. |
| [`ObservabilityDestination`](#observabilitydestination) | trait | `observabilityDestination` entrypoint: sends one signal's batches to an observability platform. |
| [`Oidc`](#oidc) | trait | `oidc` entrypoint: relying-party client templates and credential verification on behalf of the host authorization server. |
| [`Origin`](#origin) | trait | The library as a relay `ingress` plugin reaches it, granted on `Bindings::origin` (`ORIGIN` in the Workers idiom). |
| [`Patrons`](#patrons) | trait | The library's patrons, granted on `Bindings::patrons`. |
| [`PluginCli`](#plugincli) | trait | `cli` entrypoint: guest commands under `bookclerk plugins <id> <command>`. |
| [`PluginWorker`](#pluginworker) | trait | Root `PluginWorker` capability (`describe` / `open` / `shutdown`). |
| [`ProgressSink`](#progresssink) | trait | Progress reports for a job invocation (never carries media). |
| [`Provisioning`](#provisioning) | trait | `provisioning` entrypoint: guided setup at a cloud provider. |
| [`QueueConsumer`](#queueconsumer) | trait | `[[queues.consumers]]` handler (`Entrypoints::queue_consumer`). |
| [`QueueProducer`](#queueproducer) | trait | Queue producer binding: host-served send into the queue a `[[queues.producers]]` row names (`Bindings::queues`). |
| [`RemoteLibrary`](#remotelibrary) | trait | `remoteLibrary` entrypoint: long-running remote-library lifecycle. |
| [`ScheduledHandler`](#scheduledhandler) | trait | `[triggers] crons` handler (`Entrypoints::scheduled_handler`), the Workers `scheduled(controller)` trigger. |
| [`SocketHandler`](#sockethandler) | trait | `[sockets]` handler: what arrives on host-brokered sockets. |
| [`Sockets`](#sockets) | trait | Host-brokered outbound WebSockets granted on `Bindings::sockets`. |
| [`Source`](#source) | trait | Source capability that can open a named object as a stream. |
| [`WebhookHandler`](#webhookhandler) | trait | `[[webhooks]]` handler: told when the host stored deliveries, and asked to answer requests to a row that sets `respond`. |
| [`Webhooks`](#webhooks) | trait | Host-served inbound webhooks granted on `Bindings::webhooks`. |
| [`GuestReceiptPersist`](#guestreceiptpersist) | struct | Host-stamped hint for adapters to persist guest replay payload before COMMIT. |
| [`AdapterExecuteRequest`](#adapterexecuterequest) | struct | Adapter execute payload: canonical SQL, structured proofs, optional receipt. |
| [`CanonicalExecuteRequest`](#canonicalexecuterequest) | struct | Host-desugared canonical SQL. Proofs are not yet bound. |
| [`UnresolvedExecuteRequest`](#unresolvedexecuterequest) | struct | Source SQL that has not been host-canonicalized. |
| [`PluginMigration`](#pluginmigration) | struct | One plugin-owned migration application in registration order. |
| [`HostAdapterDatabaseSessionClient`](#hostadapterdatabasesessionclient) | struct | Host-side client for the host-private envelope `execute` on an open adapter session capability. |
| [`ReplySizeMeter`](#replysizemeter) | struct | Counts the encoded size of an execute reply fed to it part by part: the operation id, each statement's columns and rows, then the timing. |
| [`RpcFeature`](#rpcfeature) | struct | Known RPC feature names. |
| [`StreamCopyHandler`](#streamcopyhandler) | struct | Default `JobRunner` for the stream-copy vertical slice. |
| [`StreamCopySpec`](#streamcopyspec) | struct | JSON body for a `stream_copy` `JobInvocation`. |
| [`ScalarLimits`](#scalarlimits) | struct | Negotiated numeric limits advertised at `super::PluginDescribe`. |
| [`BindingValues`](#bindingvalues) | struct | Plain-data portion of `Bindings`: every granted value that is not a capability. Hosts build this off the vat thread and attach capabilities when they call `open`. |
| [`Bindings`](#bindings) | struct | Host-granted bindings for one `PluginWorker::open` (`env` in the Workers idiom). Capability fields are `None` when the manifest does not declare (or the operator did not grant) the binding. |
| [`ByteRange`](#byterange) | struct | Inclusive byte range for a streamed read. |
| [`Entrypoints`](#entrypoints) | struct | Exported entrypoints returned by `PluginWorker::open`: one capability per `plugin.toml` `entrypoints` entry / trigger, `None` when not exported. |
| [`JobController`](#jobcontroller) | struct | Everything one `JobRunner::job` invocation may touch. |
| [`NamedBucketBinding`](#namedbucketbinding) | struct | One bucket binding delivered on `Bindings::buckets`. |
| [`NamedKvBinding`](#namedkvbinding) | struct | One granted `[[kv_namespaces]]` binding on `Bindings::kv`. |
| [`NamedMetricsDatasetBinding`](#namedmetricsdatasetbinding) | struct | One granted `[[metrics.datasets]]` binding on `Bindings::metrics_datasets`. |
| [`NamedQueueBinding`](#namedqueuebinding) | struct | One granted `[[queues.producers]]` binding on `Bindings::queues`. |
| [`NeverCancel`](#nevercancel) | struct | Cancellation that never fires (tests / hosts without a fence). |
| [`OriginReply`](#originreply) | struct | The library's answer to one `Origin::fetch`: its response head and streamed body. |
| [`ReadResult`](#readresult) | struct | Streamed read result. `body` ownership is transferred to the caller. |
| [`AdapterSessionHandle`](#adaptersessionhandle) | struct | Public adapter session plus its host-private envelope client. |
| [`ActivityClient`](#activityclient) | struct | Guest-side client for the host `Activity` binding. |
| [`AiModelsClient`](#aimodelsclient) | struct | Cap'n Proto client for `AiModels`. |
| [`AiRunnerClient`](#airunnerclient) | struct | Guest-side client for the host `AI` binding (`AiRunner`). Runs are checked before they leave, so a plugin learns of a malformed run without a round trip; the host checks again. |
| [`ContentSourceClient`](#contentsourceclient) | struct | Cap'n Proto client for `ContentSource`. |
| [`DatabaseClient`](#databaseclient) | struct | Cap'n Proto client for `Database`. |
| [`DestinationClient`](#destinationclient) | struct | Host-side `Destination` over a capnp destination stub. |
| [`DestinationServer`](#destinationserver) | struct | Cap'n Proto server wrapping a `Destination` trait object. |
| [`DiscoverClient`](#discoverclient) | struct | Guest-side client for the host `Discover` binding. |
| [`EventConsumerClient`](#eventconsumerclient) | struct | Cap'n Proto client for `EventConsumer` (host → guest delivery). |
| [`EventPublisherClient`](#eventpublisherclient) | struct | Guest-side client for the host `EVENTS` binding (`EventPublisher`). |
| [`HostBindings`](#hostbindings) | struct | Host-side `Bindings`: plain values plus host-served capabilities the guest receives on `open`. |
| [`IngressClient`](#ingressclient) | struct | Host-side client for a plugin's `ingress` entrypoint. |
| [`JobRunnerClient`](#jobrunnerclient) | struct | Cap'n Proto client for `JobRunner` (host → guest job dispatch). |
| [`KvNamespaceClient`](#kvnamespaceclient) | struct | Guest-side client for a host KV namespace binding (`KvNamespace`). |
| [`LibraryClient`](#libraryclient) | struct | Guest-side client for the host `Library` binding. |
| [`MediaDownloaderClient`](#mediadownloaderclient) | struct | Cap'n Proto client for `MediaDownloader`. |
| [`MetadataFilesClient`](#metadatafilesclient) | struct | Cap'n Proto client for `MetadataFiles`. |
| [`MetadataProviderClient`](#metadataproviderclient) | struct | Cap'n Proto client for `MetadataProvider`. |
| [`MetricsDatasetClient`](#metricsdatasetclient) | struct | Guest-side client for a host `[[metrics.datasets]]` binding (`MetricsDataset`). Points are checked before they leave. |
| [`NoOrigin`](#noorigin) | struct | Fails closed: an `Origin` that refuses everything, for hosts that grant no relay ingress. Kept for tests and in-process hosts. |
| [`NotificationRaiserClient`](#notificationraiserclient) | struct | Guest-side client for the host `NOTIFY` binding (`NotificationRaiser`). Raises are checked before they leave, so a plugin learns of a malformed raise without a round trip; the host checks again. |
| [`NotifierClient`](#notifierclient) | struct | Cap'n Proto client for `Notifier`. |
| [`ObservabilityDestinationClient`](#observabilitydestinationclient) | struct | Host-side client for a plugin's `observabilityDestination` entrypoint. |
| [`OidcClient`](#oidcclient) | struct | Cap'n Proto client for `Oidc`. |
| [`OpenedEntrypoints`](#openedentrypoints) | struct | Typed clients for the entrypoints a guest exported from `open`. `None` means the guest did not export that entrypoint. |
| [`OriginClient`](#originclient) | struct | Guest-side client for the `Origin` binding (what a native relay plugin calls). |
| [`PatronsClient`](#patronsclient) | struct | Guest-side client for the host `Patrons` binding. |
| [`PluginCliClient`](#plugincliclient) | struct | Cap'n Proto client for `PluginCli`. |
| [`PluginClient`](#pluginclient) | struct | Host bootstrap client for a plugin vat. |
| [`PluginServer`](#pluginserver) | struct | Cap'n Proto server wrapping `PluginWorker`. |
| [`ProvisioningClient`](#provisioningclient) | struct | Host-side client for a plugin's `provisioning` entrypoint. |
| [`QueueConsumerClient`](#queueconsumerclient) | struct | Cap'n Proto client for `QueueConsumer` (host → guest delivery). |
| [`QueueProducerClient`](#queueproducerclient) | struct | Guest-side client for a host queue producer binding (`QueueProducer`). |
| [`RemoteLibraryClient`](#remotelibraryclient) | struct | Cap'n Proto client for `RemoteLibrary`. |
| [`ScheduledHandlerClient`](#scheduledhandlerclient) | struct | Cap'n Proto client for `ScheduledHandler` (host → guest cron fire). |
| [`SocketHandlerClient`](#sockethandlerclient) | struct | Host-side client for a guest's `SocketHandler`. |
| [`SocketsClient`](#socketsclient) | struct | Guest-side client for the host `Sockets` binding. |
| [`SourceClient`](#sourceclient) | struct | Host-side `Source` over a capnp source stub. |
| [`SourceServer`](#sourceserver) | struct | Cap'n Proto server wrapping a `Source`. |
| [`WebhookHandlerClient`](#webhookhandlerclient) | struct | Host-side client for a guest's `WebhookHandler`. |
| [`WebhooksClient`](#webhooksclient) | struct | Guest-side client for the host `Webhooks` binding. |
| [`CopyResult`](#copyresult) | struct | Result of a server-side copy. |
| [`DomainEvent`](#domainevent) | struct | Domain event (not a job). Outbox-produced, at-least-once, idempotent consume. |
| [`HealthOk`](#healthok) | struct | Health payload. |
| [`JobCheckpoint`](#jobcheckpoint) | struct | Bounded, versioned checkpoint attached to an invocation or suspension. |
| [`JobInvocation`](#jobinvocation) | struct | Versioned durable command envelope (not a domain event). |
| [`JobInvocationLease`](#jobinvocationlease) | struct | Claimed-lease fields used to populate a `JobInvocation`. |
| [`ListOptions`](#listoptions) | struct | Paginated list request. |
| [`ListPage`](#listpage) | struct | One page of keys. |
| [`ObjectInfo`](#objectinfo) | struct | Object listing entry. |
| [`ObjectMetadata`](#objectmetadata) | struct | Metadata without a body. |
| [`OidcClientTemplate`](#oidcclienttemplate) | struct | Plugin-declared Bookclerk-as-IdP relying-party template. |
| [`PluginDescribe`](#plugindescribe) | struct | Guest identity returned by `PluginWorker.describe` (the adapter merges the manifest projection over the author `describe()`). |
| [`PutResult`](#putresult) | struct | Result of a streamed put. |
| [`QueryPage`](#querypage) | struct | Bounded query page for host-internal SeaORM session helpers (not Cap'n ABI). |
| [`ScalarLimitsDto`](#scalarlimitsdto) | struct | Wire form of `ScalarLimits`. |
| [`WriteOptions`](#writeoptions) | struct | Write options for `Destination.put`. |
| [`ChangesPage`](#changespage) | struct | One page of `crate::Destination::changes`. |
| [`ChangesRequest`](#changesrequest) | struct | Argument of `crate::Destination::changes`. |
| [`KeyOutcome`](#keyoutcome) | struct | Outcome for one key of a batch call. |
| [`KeyPair`](#keypair) | struct | One source and target key (or prefix). |
| [`MoveManyPage`](#movemanypage) | struct | One page of `crate::Destination::move_many` progress. |
| [`MoveManyRequest`](#movemanyrequest) | struct | Argument of `crate::Destination::move_many`. |
| [`MoveOptions`](#moveoptions) | struct | Options for `crate::Destination::move_object` and `crate::Destination::move_many`. Fields are only ever appended. |
| [`MoveResult`](#moveresult) | struct | How a single move was done. |
| [`ObjectChange`](#objectchange) | struct | One entry of a change feed. |
| [`PluginMigrationOp`](#pluginmigrationop) | enum | One already-separated BookclerkSQL operation in a registered migration. |
| [`ActivityCodec`](#activitycodec) | enum | Which Cap'n Proto struct `roundtrip_activity_message` decodes. |
| [`ActivityWireMessage`](#activitywiremessage) | enum | A value `roundtrip_activity_message` decoded. |
| [`EventReadCodec`](#eventreadcodec) | enum | Which `EVENTS.read` Cap'n Proto struct `roundtrip_event_read_message` decodes. |
| [`EventReadMessage`](#eventreadmessage) | enum | A value `roundtrip_event_read_message` decoded. |
| [`SocketCodec`](#socketcodec) | enum | Which socket Cap'n Proto struct `roundtrip_socket_message` decodes. |
| [`SocketWireMessage`](#socketwiremessage) | enum | A value `roundtrip_socket_message` decoded. |
| [`WebhookCodec`](#webhookcodec) | enum | Which webhook Cap'n Proto struct `roundtrip_webhook_message` decodes. |
| [`WebhookWireMessage`](#webhookwiremessage) | enum | A value `roundtrip_webhook_message` decoded. |
| [`EventResult`](#eventresult) | enum | Per-event result of `crate::EventConsumer::event`. |
| [`JobOutcome`](#joboutcome) | enum | Outcome of `crate::JobRunner::job`. |
| [`MoveManyTarget`](#movemanytarget) | enum | What a `MoveManyRequest` moves. |
| [`ObjectChangeKind`](#objectchangekind) | enum | What happened to an object in a change feed. |
| [`StorageReply`](#storagereply) | enum | A guest reply the `storage_reply` fuzz target decodes. |
| [`StorageReplyKind`](#storagereplykind) | enum | Which reply `decode_storage_reply_bytes` reads. |
| [`capnp_u32_len`](#capnp_u32_len) | function | Converts a Rust list length into a Cap'n Proto `UInt32` list size. |
| [`plugin_migration_registration_bytes`](#plugin_migration_registration_bytes) | function | Aggregate UTF-8 bytes of ids plus SQL across a complete registration. |
| [`require_plugin_migration_apply_fits`](#require_plugin_migration_apply_fits) | function | Rejects a plugin migration whose apply batch does not fit an adapter's advertised `maxStatements`. |
| [`require_plugin_migration_json_lists`](#require_plugin_migration_json_lists) | function | Rejects JSON `databaseMigrations` list sizes before deserializing operations. |
| [`require_plugin_migration_registration`](#require_plugin_migration_registration) | function | Rejects a plugin migration registration that exceeds RPC resource limits. |
| [`canonical_execute_request_hash`](#canonical_execute_request_hash) | function | SHA-256 hex of the Cap'n-encoded request with transport metadata cleared. |
| [`decode_db_capabilities_reply_bytes`](#decode_db_capabilities_reply_bytes) | function | Decodes a standalone Cap'n `DbCapabilitiesReply` message. |
| [`decode_db_value_bytes`](#decode_db_value_bytes) | function | Decodes a standalone Cap'n `DbValue` message. |
| [`decode_execute_request_bytes`](#decode_execute_request_bytes) | function | Decodes a standalone Cap'n `ExecuteRequest` message. |
| [`decode_execute_result_reply_bytes`](#decode_execute_result_reply_bytes) | function | Decodes a standalone Cap'n `ExecuteAtomicReply` message. |
| [`decode_execute_stream_frame_bytes`](#decode_execute_stream_frame_bytes) | function | Decodes one standalone `ExecuteStreamFrame` message whose traversal is capped at `max_bytes` (at least the scalar ceiling). |
| [`decode_notifications_reply_bytes`](#decode_notifications_reply_bytes) | function | Decodes a standalone Cap'n `DbNotificationsReply` message, as the host reads a guest's `awaitNotifications` answer. |
| [`decode_staged_commit_reply_bytes`](#decode_staged_commit_reply_bytes) | function | Decodes a standalone Cap'n `StagedUnitCommitReply` message, as the host reads a guest's `commitStagedUnit` answer. |
| [`decode_subscription_reply_bytes`](#decode_subscription_reply_bytes) | function | Decodes a standalone Cap'n `DbSubscriptionReply` message, as the host reads a guest's `subscribe` answer. |
| [`decode_unit_handle_reply_bytes`](#decode_unit_handle_reply_bytes) | function | Decodes a standalone Cap'n `DbUnitHandleReply` message, as the host reads a guest's `openReadView` / `openStagedUnit` answer. |
| [`encoded_db_capabilities_reply_bytes`](#encoded_db_capabilities_reply_bytes) | function | Encodes a standalone Cap'n `DbCapabilitiesReply` (`ok` or `err`). |
| [`encoded_db_value_bytes`](#encoded_db_value_bytes) | function | Encodes a standalone Cap'n `DbValue` message (unpacked stream). |
| [`encoded_db_value_len`](#encoded_db_value_len) | function | Length in bytes of `encoded_db_value_bytes`'s output, worked out from the value instead of encoding it. |
| [`encoded_execute_reply_bytes`](#encoded_execute_reply_bytes) | function | Encodes a standalone Cap'n `ExecuteReply` message (unpacked stream). |
| [`encoded_execute_request_bytes`](#encoded_execute_request_bytes) | function | Encodes a standalone Cap'n `ExecuteRequest` message (unpacked stream). |
| [`encoded_execute_result_reply_bytes`](#encoded_execute_result_reply_bytes) | function | Encodes a standalone Cap'n `ExecuteAtomicReply` (`ok` or `err`). |
| [`encoded_execute_stream_frame_bytes`](#encoded_execute_stream_frame_bytes) | function | Encodes one standalone `ExecuteStreamFrame` message (unpacked stream, one segment). |
| [`encoded_notifications_reply_bytes`](#encoded_notifications_reply_bytes) | function | Encodes a standalone Cap'n `DbNotificationsReply` message (fuzz seeds and tests). |
| [`encoded_staged_commit_reply_bytes`](#encoded_staged_commit_reply_bytes) | function | Encodes a standalone Cap'n `StagedUnitCommitReply` message (fuzz seeds and tests). |
| [`encoded_statement_result_bytes`](#encoded_statement_result_bytes) | function | Encodes a standalone Cap'n `StatementResult` message (unpacked stream). |
| [`encoded_subscription_reply_bytes`](#encoded_subscription_reply_bytes) | function | Encodes a standalone Cap'n `DbSubscriptionReply` message (fuzz seeds and tests). |
| [`encoded_unit_handle_reply_bytes`](#encoded_unit_handle_reply_bytes) | function | Encodes a standalone Cap'n `DbUnitHandleReply` message (fuzz seeds and tests). |
| [`negotiate_rpc_features`](#negotiate_rpc_features) | function | Intersects host-offered and guest-accepted feature lists. |
| [`read_all`](#read_all) | function | Reads a small transferred body, stopping at `crate::MAX_SCALAR_BYTES`. |
| [`stream_copy_keys`](#stream_copy_keys) | function | Copies `from` → `to` through granted source/destination streams. |
| [`download_sink_slot`](#download_sink_slot) | function | Parses a `MediaDownloader.downloadMedia` sink key into the URL index it names. |
| [`max_download_bytes`](#max_download_bytes) | function | Largest body one `MediaDownloader.downloadMedia` URL of `media` may return: `MAX_IMAGE_BYTES` for images, `MAX_AUDIO_BYTES` for audio. |
| [`hint_result`](#hint_result) | function | A bare hint as a `PurchaseHintResult` with no records. |
| [`scope_granted`](#scope_granted) | function | Whether `granted` approves the consent scope `scope`: by name, or for a scope limited to one publisher (`plugins.price_dropped@<plugin key>:read`) through the one for every publisher. |
| [`untried_result`](#untried_result) | function | The answer for a title the guest did not get to, or whose lookup the store did not answer: nothing found, and marked `incomplete`, so the host asks again instead of taking the title for one the store does not sell. |
| [`byte_source_from_async_read`](#byte_source_from_async_read) | function | Returns a `ByteSource` client that pulls from `reader`. |
| [`connect_plugin`](#connect_plugin) | function | Connects as the client side of a two-party vat. |
| [`connect_socket_broker`](#connect_socket_broker) | function | Connects the host's side of the host-to-broker link (see `serve_socket_broker`). |
| [`decode_commit_reply_bytes`](#decode_commit_reply_bytes) | function | Decodes a standalone `commitTransaction` results message the way the host decodes an adapter's commit answer, for the `abi_decode` fuzz target and its corpus replay. |
| [`decode_empty_reply_bytes`](#decode_empty_reply_bytes) | function | Decodes a standalone `EmptyReply` message the way the host decodes a guest's payload-free reply, for the `abi_decode` fuzz target and its corpus replay. |
| [`decode_plugin_error_bytes`](#decode_plugin_error_bytes) | function | Decodes a standalone `PluginError` message the way the host decodes a guest's error, for the `abi_decode` fuzz target and its corpus replay. |
| [`pull_byte_source_to_writer`](#pull_byte_source_to_writer) | function | Pulls `source` into `writer` using bounded windows. |
| [`read_delete_if_match`](#read_delete_if_match) | function | Reads the exact object key and provider identity for a conditional deletion. Both fields must be present as nonempty UTF-8. The delegate receives their original contents, including quotes and other provider-specific syntax. |
| [`roundtrip_activity_message`](#roundtrip_activity_message) | function | Decodes one unpacked message with the codec the RPC server and client use, then checks that writing and reading it again changes nothing. The `activity_rpc` fuzz target and its replay test drive this, so they reach the decoder a peer's bytes do; the caller then applies the `crate::activity` checks to the value. |
| [`roundtrip_event_read_message`](#roundtrip_event_read_message) | function | Decodes one unpacked single-segment `EventReadRequest` or `EventReadPage` message with the codec the RPC server and client use, then checks `read(write(v)) == v`. The fuzz target and its replay test drive this, so they reach the same bounds checks a peer's bytes do. |
| [`roundtrip_socket_message`](#roundtrip_socket_message) | function | Decodes one unpacked single-segment `SocketConnectRequest`, `SocketMessage` or `SocketHeartbeat` with the codec the RPC server and client use, then checks `read(write(v)) == v`. The `socket_request` fuzz target and its replay test drive this, so they reach the same decoder a peer's bytes do; the caller then applies `crate::sockets` checks to the value. |
| [`roundtrip_webhook_message`](#roundtrip_webhook_message) | function | Decodes one unpacked single-segment webhook message with the codec the RPC server and client use, then checks `read(write(v)) == v`. The `webhook_rpc` fuzz target and its replay test drive this, so they reach the same decoder a peer's bytes do; the caller then applies the `crate::webhooks` checks to the value. |
| [`serve_plugin`](#serve_plugin) | function | Serves `plugin` as the bootstrap object on a two-party vat over `reader`/`writer`. |
| [`serve_plugin_stdio`](#serve_plugin_stdio) | function | Serves `plugin` on stdin/stdout. Must run on a current-thread runtime + `LocalSet`. |
| [`serve_socket_broker`](#serve_socket_broker) | function | Serves the socket broker's side of the host-to-broker link. |
| [`decode_storage_reply_bytes`](#decode_storage_reply_bytes) | function | Decodes one guest storage reply from an unpacked Cap'n Proto message, under the same caps the host applies to a live reply. |
| [`encode_storage_reply_bytes`](#encode_storage_reply_bytes) | function | Encodes one storage reply as an unpacked single-segment message, the inverse of `decode_storage_reply_bytes`. |
| [`require_batch_len`](#require_batch_len) | function | Rejects a batch request the guest is not obliged to serve. |
| [`validate_changes_page`](#validate_changes_page) | function | Checks a guest's change feed page against the cursor the host sent. |
| [`validate_head_many`](#validate_head_many) | function | Checks a guest's `headMany` probes against the keys the host sent. |
| [`validate_key_outcomes`](#validate_key_outcomes) | function | Checks a guest's per-key outcomes against the keys the host sent. |
| [`validate_move_many_page`](#validate_move_many_page) | function | Checks a guest's `moveMany` page against the request it answers. |
| [`validate_translated_keys`](#validate_translated_keys) | function | Checks a guest's `translateKeys` answer against the host keys it was sent. |
| [`MAX_PLUGIN_MIGRATION_ID_BYTES`](#max_plugin_migration_id_bytes) | constant | Maximum UTF-8 bytes of one plugin-chosen migration id. |
| [`PLUGIN_MIGRATIONS_TABLE`](#plugin_migrations_table) | constant | Host-private plugin-binding migration journal (not a plugin-owned table). |
| [`PLUGIN_MIGRATION_APPLY_OVERHEAD`](#plugin_migration_apply_overhead) | constant | Statements the host adds around a plugin migration's operations when it applies the migration: the two serialization-slot statements before them and the journal insert after them. |
| [`FEATURE_SCALAR_LIMITS`](#feature_scalar_limits) | constant | Guest honors scalar / stream-window / list-page caps. |
| [`FEATURE_STORAGE_CHANGES`](#feature_storage_changes) | constant | Guest implements `super::Destination::changes`. |
| [`FEATURE_STORAGE_CHECKED_WRITE`](#feature_storage_checked_write) | constant | Guest enforces `super::WriteOptions::if_match` and `super::WriteOptions::if_none_match` without an atomic primitive: it writes, then checks and withdraws its write when another got in first, so a reader may briefly see the losing write. The host reports such a write as not atomic. |
| [`FEATURE_STORAGE_CONDITIONAL_WRITE`](#feature_storage_conditional_write) | constant | Guest enforces `super::WriteOptions::if_match` and `super::WriteOptions::if_none_match`. |
| [`FEATURE_STORAGE_CONDITIONED_MOVE`](#feature_storage_conditioned_move) | constant | Guest enforces `super::MoveOptions::if_source_match` on `super::Destination::move_object` itself, so the host moves a listed object natively instead of copying it and calling `super::Destination::delete_if_match`. |
| [`FEATURE_STORAGE_COPY`](#feature_storage_copy) | constant | Guest implements server-side `super::Destination::copy`. |
| [`FEATURE_STORAGE_DELETE_IF_MATCH`](#feature_storage_delete_if_match) | constant | Guest deletes the specified object identity, with the precondition enforced by storage. |
| [`FEATURE_STORAGE_DELETE_MANY`](#feature_storage_delete_many) | constant | Guest implements `super::Destination::delete_many`. |
| [`FEATURE_STORAGE_HEAD_MANY`](#feature_storage_head_many) | constant | Guest implements `super::Destination::head_many`. |
| [`FEATURE_STORAGE_MOVE`](#feature_storage_move) | constant | Guest implements `super::Destination::move_object`. |
| [`FEATURE_STORAGE_MOVE_MANY`](#feature_storage_move_many) | constant | Guest implements `super::Destination::move_many`. |
| [`FEATURE_STORAGE_TRANSLATE_KEYS`](#feature_storage_translate_keys) | constant | Guest implements `super::Destination::translate_keys`. |
| [`FEATURE_STREAMS`](#feature_streams) | constant | Media moves through transferred `crate::roles::ByteRange` / `ByteSource` streams. |
| [`STORAGE_OPERATION_FEATURES`](#storage_operation_features) | constant | Every optional storage operation a host offers a storage guest, beside `FEATURE_STORAGE_COPY`. Each one the guest accepts replaces the host's fallback for that operation. |
| [`ACTIVITY_CALLS_PER_MINUTE`](#activity_calls_per_minute) | constant | Most calls to the `ACTIVITY` binding in one minute, for one plugin. |
| [`AI_SPEECH_SAMPLE_RATE_HZ`](#ai_speech_sample_rate_hz) | constant | Samples per second of the audio in a speech-to-text run: one channel of signed 16-bit little-endian samples. |
| [`DELIVERABILITY_CHECK_DEADLINE_MS`](#deliverability_check_deadline_ms) | constant | Longest a notifier's deliverability check may run, in milliseconds. |
| [`DISCOVER_CALLS_PER_MINUTE`](#discover_calls_per_minute) | constant | Most calls to the `DISCOVER` binding in one minute, for one plugin. |
| [`LIBRARY_CALLS_PER_MINUTE`](#library_calls_per_minute) | constant | Most calls to the `LIBRARY` binding in one minute, for one plugin. |
| [`LINK_CODE_CHARS`](#link_code_chars) | constant | Characters of a link code, in Crockford's base 32 and without the hyphen the web app shows in the middle. |
| [`LINK_CODE_LIFETIME_MS`](#link_code_lifetime_ms) | constant | How long a link code works, in milliseconds. |
| [`MAX_ACTIVITY_CURSOR_BYTES`](#max_activity_cursor_bytes) | constant | Longest cursor of the `ACTIVITY` and `PATRONS` bindings, in UTF-8 bytes. |
| [`MAX_ACTIVITY_ID_BYTES`](#max_activity_id_bytes) | constant | Longest id of a book, series or person on the `ACTIVITY` binding, in UTF-8 bytes. |
| [`MAX_ACTIVITY_PAGE`](#max_activity_page) | constant | Most entries on one page of the `ACTIVITY` or `PATRONS` binding. |
| [`MAX_AI_EMBED_DIMENSIONS`](#max_ai_embed_dimensions) | constant | Most numbers in one embedding vector. |
| [`MAX_AI_EMBED_TEXTS`](#max_ai_embed_texts) | constant | Most texts in one text-embedding run. |
| [`MAX_AI_EMBED_TEXT_BYTES`](#max_ai_embed_text_bytes) | constant | Longest text in a text-embedding run, in UTF-8 bytes. |
| [`MAX_AI_LANGUAGES`](#max_ai_languages) | constant | Most language tags on one listed model. |
| [`MAX_AI_MODELS`](#max_ai_models) | constant | Most models one plugin lists on its `ai` entrypoint. |
| [`MAX_AI_MODEL_NAME_BYTES`](#max_ai_model_name_bytes) | constant | Longest model name on the `AI` binding (`@<plugin id>/<model id>`), in UTF-8 bytes. |
| [`MAX_AI_SPEECH_AUDIO_BYTES`](#max_ai_speech_audio_bytes) | constant | Longest audio in one speech-to-text run, in bytes: 60 seconds. |
| [`MAX_AI_SPEECH_HINTS`](#max_ai_speech_hints) | constant | Most hints in one speech-to-text run. |
| [`MAX_AI_SPEECH_HINT_BYTES`](#max_ai_speech_hint_bytes) | constant | Longest hint in a speech-to-text run, in UTF-8 bytes. |
| [`MAX_AI_SPEECH_TEXT_BYTES`](#max_ai_speech_text_bytes) | constant | Longest text of one speech-to-text reply, in UTF-8 bytes. |
| [`MAX_AI_SPEECH_WORDS`](#max_ai_speech_words) | constant | Most words in one speech-to-text reply. |
| [`MAX_AI_SPEECH_WORD_BYTES`](#max_ai_speech_word_bytes) | constant | Longest word in a speech-to-text reply, in UTF-8 bytes. |
| [`MAX_AUDIO_BYTES`](#max_audio_bytes) | constant | Largest audio body one `MediaDownloader.downloadMedia` URL may return (`media = audio`): a storefront's sample. |
| [`MAX_CRON_BYTES`](#max_cron_bytes) | constant | Longest `[triggers] crons` source in bytes (`ScheduledController.cron`). |
| [`MAX_DELIVERABILITY_ADVICE`](#max_deliverability_advice) | constant | Most pieces of advice one notifier deliverability report lists. |
| [`MAX_DELIVERABILITY_CHECKS`](#max_deliverability_checks) | constant | Most checks one notifier deliverability report lists. |
| [`MAX_DOWNLOAD_HEADER_BYTES`](#max_download_header_bytes) | constant | Longest cache header value one `MediaDownloader.downloadMedia` call carries in either direction, in bytes. |
| [`MAX_DOWNLOAD_URLS`](#max_download_urls) | constant | Most URLs in one `MediaDownloader.downloadMedia` call. |
| [`MAX_EVENT_CURSOR_BYTES`](#max_event_cursor_bytes) | constant | Longest `EventPublisher.read` cursor in bytes. |
| [`MAX_EVENT_PAYLOAD_BYTES`](#max_event_payload_bytes) | constant | Maximum decoded size of a domain-event scalar payload (not a stream). |
| [`MAX_FETCHED_FILES`](#max_fetched_files) | constant | Most files in one `fetchTitle` reply (`PlainFetch.files`). |
| [`MAX_FETCH_KEY_BYTES`](#max_fetch_key_bytes) | constant | Longest fetched-file key (`FetchedStream.key`, `FetchResume.key`), in bytes. |
| [`MAX_FETCH_VALIDATOR_BYTES`](#max_fetch_validator_bytes) | constant | Longest fetched-file validator (`FetchedStream.validator`), in bytes. |
| [`MAX_FINGERPRINT_FILES`](#max_fingerprint_files) | constant | Most audio files in one `crate::FingerprintedCopy`. |
| [`MAX_FINGERPRINT_READ_BYTES`](#max_fingerprint_read_bytes) | constant | Most bytes one read of a fingerprint on the `LIBRARY` binding answers. |
| [`MAX_GENRE_LABELS`](#max_genre_labels) | constant | Most genre label paths one title record carries; the host keeps the first this many. |
| [`MAX_GENRE_LABEL_PIECES`](#max_genre_label_pieces) | constant | Most pieces one genre label path holds; the host keeps the broadest this many. |
| [`MAX_GENRE_LABEL_PIECE_BYTES`](#max_genre_label_piece_bytes) | constant | Longest genre label piece name or source id, in UTF-8 bytes; the host drops a longer piece. |
| [`MAX_IMAGE_BYTES`](#max_image_bytes) | constant | Largest image body one `MediaDownloader.downloadMedia` URL may return (`media = image`). |
| [`MAX_INGRESS_ORIGIN_BYTES`](#max_ingress_origin_bytes) | constant | Longest host name in `IngressStarted.origin`, in bytes. |
| [`MAX_KV_KEY_BYTES`](#max_kv_key_bytes) | constant | Longest `KvNamespace` key in UTF-8 bytes. |
| [`MAX_KV_METADATA_BYTES`](#max_kv_metadata_bytes) | constant | Largest `KvNamespace` metadata JSON text in bytes. |
| [`MAX_KV_VALUE_BYTES`](#max_kv_value_bytes) | constant | Largest `KvNamespace` value in bytes (a `[[kv_namespaces]]` row may lower its own cap but never raise it past this). |
| [`MAX_LIST_PAGE`](#max_list_page) | constant | Maximum objects in one `Destination.list` page. |
| [`MAX_MATCH_BOOKS`](#max_match_books) | constant | Most books one `matches` call of the `DISCOVER` binding asks about. |
| [`MAX_MATCH_TEXT_BYTES`](#max_match_text_bytes) | constant | Most UTF-8 bytes the text of all books of one `matches` call takes. |
| [`MAX_MESSAGE_THEME_LOGO_BYTES`](#max_message_theme_logo_bytes) | constant | Largest `MessageThemeLogo.png`, in bytes. |
| [`MAX_METADATA_AUDIO_FILES`](#max_metadata_audio_files) | constant | Most audio files a `MetadataFiles.render` request names. |
| [`MAX_METADATA_FILE_BYTES`](#max_metadata_file_bytes) | constant | Largest metadata file `MetadataFiles.parse` reads and `MetadataFiles.render` returns, in bytes. |
| [`MAX_METADATA_FILE_CHAPTERS`](#max_metadata_file_chapters) | constant | Most chapters in a `MetadataFileRecord`. |
| [`MAX_METADATA_FILE_DESCRIPTION_BYTES`](#max_metadata_file_description_bytes) | constant | Longest description a `MetadataFileRecord` carries, in UTF-8 bytes. |
| [`MAX_METADATA_FILE_LIST_ENTRIES`](#max_metadata_file_list_entries) | constant | Most entries in each non-chapter list of a `MetadataFileRecord`. |
| [`MAX_METADATA_FILE_TEXT_BYTES`](#max_metadata_file_text_bytes) | constant | Longest other text value in a `MetadataFileRecord`, in UTF-8 bytes. |
| [`MAX_NOTIFICATION_FIELDS`](#max_notification_fields) | constant | Most labelled fields on one notification message or raise. |
| [`MAX_NOTIFICATION_FIELD_BYTES`](#max_notification_field_bytes) | constant | Longest notification field value, link, group key or alert key, in UTF-8 bytes. |
| [`MAX_NOTIFICATION_HTML_BYTES`](#max_notification_html_bytes) | constant | Longest notification HTML body, in UTF-8 bytes. |
| [`MAX_NOTIFICATION_TEXT_BYTES`](#max_notification_text_bytes) | constant | Longest notification plain-text or markdown body, in UTF-8 bytes. |
| [`MAX_NOTIFICATION_TITLE_BYTES`](#max_notification_title_bytes) | constant | Longest notification title or field name, in UTF-8 bytes. |
| [`MAX_NOTIFIER_ADDRESS_BYTES`](#max_notifier_address_bytes) | constant | Longest notifier destination address document, in UTF-8 bytes. |
| [`MAX_NOTIFY_CODE_BYTES`](#max_notify_code_bytes) | constant | Longest diagnostic code (`550 5.1.1`) of a recipient or a delivery report, in bytes. |
| [`MAX_NOTIFY_RECIPIENTS`](#max_notify_recipients) | constant | Most recipients one `Notifier.send` answers, and most recipient keys `crate::NotifySendParams::recipients` names. |
| [`MAX_NOTIFY_RECIPIENT_KEY_BYTES`](#max_notify_recipient_key_bytes) | constant | Longest recipient key, in bytes. |
| [`MAX_NOTIFY_REPORTS`](#max_notify_reports) | constant | Most reports one `NotificationRaiser.report` takes. |
| [`MAX_OBSERVABILITY_BATCH_BYTES`](#max_observability_batch_bytes) | constant | Largest observability batch body the host sends, in bytes. |
| [`MAX_OBSERVABILITY_HOT_ROWS_BYTES`](#max_observability_hot_rows_bytes) | constant | Largest Parquet payload of one `hotRows` answer, in bytes. |
| [`MAX_OBSERVABILITY_HOT_SKIP_KEYS`](#max_observability_hot_skip_keys) | constant | Most in-flight file keys one `hotRows` answer names. |
| [`MAX_OBSERVABILITY_MESSAGE_BYTES`](#max_observability_message_bytes) | constant | Longest message in an observability outcome, in UTF-8 bytes. |
| [`MAX_OBSERVABILITY_QUERY_COLUMNS`](#max_observability_query_columns) | constant | Most columns one observability query answer carries. |
| [`MAX_OBSERVABILITY_QUERY_EXTRA_TABLES`](#max_observability_query_extra_tables) | constant | Most `extraRows` entries one observability query carries. |
| [`MAX_OBSERVABILITY_QUERY_PAGED_OUT_KEYS`](#max_observability_query_paged_out_keys) | constant | Most `pagedOutKeys` one observability query carries, and most `omittedKeys` its answer names. |
| [`MAX_OBSERVABILITY_QUERY_REPLY_BYTES`](#max_observability_query_reply_bytes) | constant | Largest JSON rows body of one observability query answer, in bytes. |
| [`MAX_OBSERVABILITY_QUERY_ROWS`](#max_observability_query_rows) | constant | Most rows one observability query answer carries. |
| [`MAX_OBSERVABILITY_QUERY_SKIP_KEYS`](#max_observability_query_skip_keys) | constant | Most `skipKeys` one observability query carries. |
| [`MAX_OBSERVABILITY_QUERY_SQL_BYTES`](#max_observability_query_sql_bytes) | constant | Largest observability query SQL text, in UTF-8 bytes. |
| [`MAX_OBSERVABILITY_RETRY_AFTER_MS`](#max_observability_retry_after_ms) | constant | Longest wait an observability retry may ask for, in milliseconds. |
| [`MAX_OFFER_BOOKS`](#max_offer_books) | constant | Most books one `matches` call asks about with offers. |
| [`MAX_ORIGIN_HEADERS`](#max_origin_headers) | constant | Most header fields on one `Origin.fetch` request, and separately on its response. |
| [`MAX_ORIGIN_HEADER_BYTES`](#max_origin_header_bytes) | constant | Largest total UTF-8 bytes of header names and values on one `Origin.fetch` request, and separately on its response. |
| [`MAX_ORIGIN_REFUSAL_BODY_BYTES`](#max_origin_refusal_body_bytes) | constant | Largest body of an `crate::OriginRefusal`: the library's answer to a WebSocket upgrade it did not accept. A longer body is cut to this. |
| [`MAX_ORIGIN_SOCKETS_PER_INSTANCE`](#max_origin_sockets_per_instance) | constant | Most sockets into the library (accepted `Origin.connect` upgrades) one relay ingress instance may hold, apart from `MAX_SOCKETS_PER_INSTANCE`. |
| [`MAX_ORIGIN_TARGET_BYTES`](#max_origin_target_bytes) | constant | Longest `OriginRequest.target` (path and query), in bytes. |
| [`MAX_PATRON_EXTERNAL_ID_BYTES`](#max_patron_external_id_bytes) | constant | Longest id of an outside account on the `PATRONS` binding, in UTF-8 bytes. |
| [`MAX_PATRON_LINK_LABEL_BYTES`](#max_patron_link_label_bytes) | constant | Longest label of an outside account on the `PATRONS` binding, in UTF-8 bytes. |
| [`MAX_PLUGIN_MIGRATION_OPS`](#max_plugin_migration_ops) | constant | Maximum already-separated operations in one plugin-owned migration. |
| [`MAX_PLUGIN_MIGRATION_REGISTRATION_BYTES`](#max_plugin_migration_registration_bytes) | constant | Maximum aggregate UTF-8 bytes of plugin migration ids plus SQL in one `databaseMigrations` registration (Cap'n Proto framing is not counted). |
| [`MAX_PLUGIN_MIGRATION_TOTAL_OPS`](#max_plugin_migration_total_ops) | constant | Maximum already-separated operations across one `databaseMigrations` registration (independent of the per-migration cap and of id+SQL UTF-8 bytes). |
| [`MAX_PROVISION_SECRETS`](#max_provision_secrets) | constant | Most credentials one `crate::Provisioned` returns. |
| [`MAX_PROVISION_SECRET_BYTES`](#max_provision_secret_bytes) | constant | Longest `crate::ProvisionedSecret` value, in bytes. |
| [`MAX_PROVISION_SETTINGS_BYTES`](#max_provision_settings_bytes) | constant | Largest provisioning settings or inputs JSON text, in bytes. |
| [`MAX_PROVISION_SUMMARY_LINES`](#max_provision_summary_lines) | constant | Most lines in `crate::Provisioned::summary`. |
| [`MAX_PROVISION_SUMMARY_LINE_BYTES`](#max_provision_summary_line_bytes) | constant | Longest line of `crate::Provisioned::summary`, in bytes. |
| [`MAX_PROVISION_TOKEN_BYTES`](#max_provision_token_bytes) | constant | Longest `crate::ProvisionGrant` token, in bytes. |
| [`MAX_REFRESHED_CREDENTIAL_BYTES`](#max_refreshed_credential_bytes) | constant | Longest refreshed credential blob a storefront may hand back in bytes (`ScanPage.refreshedCredentials`, `PlainFetch.refreshedCredentials`). |
| [`MAX_SCALAR_BYTES`](#max_scalar_bytes) | constant | Maximum decoded size of an ordinary RPC scalar value (not a stream window). |
| [`MAX_SCAN_CURSOR_BYTES`](#max_scan_cursor_bytes) | constant | Longest scan cursor or sync token in bytes. |
| [`MAX_SCAN_PAGE_BOOKS`](#max_scan_page_books) | constant | Most titles, and separately most removed product ids, in one `ContentSource.scan` page. |
| [`MAX_SEARCH_TEXT_BYTES`](#max_search_text_bytes) | constant | Longest text of a search on the `LIBRARY` and `DISCOVER` bindings, in UTF-8 bytes. |
| [`MAX_SIGN_IN_FIELD_OPTIONS`](#max_sign_in_field_options) | constant | Most options on one `SignInField`. |
| [`MAX_SIGN_IN_FORM_FIELDS`](#max_sign_in_form_fields) | constant | Most fields on one `SignInForm`. |
| [`MAX_SIGN_IN_FORM_TEXT_BYTES`](#max_sign_in_form_text_bytes) | constant | Longest text on one `SignInForm`, in bytes. |
| [`MAX_SIGN_IN_HEADERS`](#max_sign_in_headers) | constant | Most header fields on one sign-in request, and separately its answer. |
| [`MAX_SIGN_IN_HEADER_BYTES`](#max_sign_in_header_bytes) | constant | Largest total header bytes on one sign-in request, and separately its answer. |
| [`MAX_SIGN_IN_PATH_BYTES`](#max_sign_in_path_bytes) | constant | Longest `SignInOffer.path`, in bytes. |
| [`MAX_SIGN_IN_REQUEST_BODY_BYTES`](#max_sign_in_request_body_bytes) | constant | Largest `SignInRequest.body` the host forwards, in bytes (1 MiB). |
| [`MAX_SIGN_IN_RESPONSE_BODY_BYTES`](#max_sign_in_response_body_bytes) | constant | Largest `SignInResponse.body` the host serves, in bytes (8 MiB). |
| [`MAX_SIGN_IN_TARGET_BYTES`](#max_sign_in_target_bytes) | constant | Longest `SignInRequest.target` (path and query), in bytes. |
| [`MAX_SOCKETS_PER_INSTANCE`](#max_sockets_per_instance) | constant | Most host-brokered sockets one plugin instance may hold open at once. |
| [`MAX_SOCKET_ATTACHMENT_BYTES`](#max_socket_attachment_bytes) | constant | Largest per-socket attachment the host keeps, in bytes. |
| [`MAX_SOCKET_AUTO_RESPONSES`](#max_socket_auto_responses) | constant | Most heartbeat pairs one `Sockets.connect` may declare. |
| [`MAX_SOCKET_AUTO_RESPONSE_BYTES`](#max_socket_auto_response_bytes) | constant | Largest heartbeat request or response frame, in bytes. |
| [`MAX_SOCKET_FRAME_BYTES`](#max_socket_frame_bytes) | constant | Largest WebSocket message `Sockets.send` accepts or `SocketHandler.message` delivers, in bytes. |
| [`MAX_SOCKET_HEADERS`](#max_socket_headers) | constant | Most request headers, and separately subprotocols, on one `Sockets.connect`. |
| [`MAX_SOCKET_HEARTBEAT_MATCHES`](#max_socket_heartbeat_matches) | constant | Most matchers in `crate::SocketHeartbeat::acks`, and separately in `crate::SocketHeartbeat::requests`. |
| [`MAX_SOCKET_HEARTBEAT_MS`](#max_socket_heartbeat_ms) | constant | Longest `crate::SocketHeartbeat::interval_ms`, in milliseconds. |
| [`MAX_SOCKET_SERVER_NAME_BYTES`](#max_socket_server_name_bytes) | constant | Longest server name a `tls://` `Sockets.connect` may send as SNI, in bytes (a DNS name's limit). |
| [`MAX_SOCKET_TRUST_ANCHORS`](#max_socket_trust_anchors) | constant | Most trust anchors one `tls://` `Sockets.connect` may supply. |
| [`MAX_SOCKET_TRUST_ANCHOR_BYTES`](#max_socket_trust_anchor_bytes) | constant | Largest DER certificate a `tls://` `Sockets.connect` may supply as a trust anchor, in bytes. |
| [`MAX_SOCKET_URL_BYTES`](#max_socket_url_bytes) | constant | Longest `Sockets.connect` URL, in bytes. |
| [`MAX_STORE_BOOK_PAGE`](#max_store_book_page) | constant | Most books on one page of the `DISCOVER` binding. |
| [`MAX_STREAM_WINDOW_BYTES`](#max_stream_window_bytes) | constant | Maximum bytes returned by one `ByteSource.pull` (flow-control window). |
| [`MAX_WEBHOOK_BODY_BYTES`](#max_webhook_body_bytes) | constant | Largest stored webhook request body, in bytes (1 MiB). |
| [`MAX_WEBHOOK_HEADERS`](#max_webhook_headers) | constant | Most request headers a `[[webhooks]]` row keeps. |
| [`MAX_WEBHOOK_HEADER_VALUE_BYTES`](#max_webhook_header_value_bytes) | constant | Longest kept request header value, in bytes. |
| [`MAX_WEBHOOK_LEASE_ID_BYTES`](#max_webhook_lease_id_bytes) | constant | Longest `WebhookDelivery.leaseId`, in bytes. |
| [`MAX_WEBHOOK_NAME_BYTES`](#max_webhook_name_bytes) | constant | Longest `[[webhooks]]` name, in bytes. |
| [`MAX_WEBHOOK_PULL_BATCH`](#max_webhook_pull_batch) | constant | Most deliveries one `Webhooks.pull` returns. |
| [`MAX_WEBHOOK_RESPONSE_BYTES`](#max_webhook_response_bytes) | constant | Largest `crate::WebhookResponse::body`, in bytes. |
| [`MAX_WEBHOOK_RESPONSE_MS`](#max_webhook_response_ms) | constant | Longest a `[[webhooks]]` row may give its plugin to answer a request, in milliseconds. |
| [`MAX_WEBHOOK_VISIBILITY_MS`](#max_webhook_visibility_ms) | constant | Longest `Webhooks.pull` visibility timeout, in milliseconds (12 hours). |
| [`MAX_WISH_TEXT_BYTES`](#max_wish_text_bytes) | constant | Longest title or list of authors on a wish, in UTF-8 bytes. |
| [`MIN_SOCKET_HEARTBEAT_MS`](#min_socket_heartbeat_ms) | constant | Shortest `crate::SocketHeartbeat::interval_ms`, in milliseconds. |
| [`OBSERVABILITY_CALL_DEADLINE_MS`](#observability_call_deadline_ms) | constant | Longest one observability destination handler call may run, in milliseconds. |
| [`PATRON_CALLS_PER_MINUTE`](#patron_calls_per_minute) | constant | Most calls to the `PATRONS` binding in one minute, for one plugin. |
| [`PRODUCT_API_VERSION`](#product_api_version) | constant | Product ABI version (`apiVersion` / `plugin.toml` `api_version`). |
| [`PURCHASE_HINTS_BUDGET`](#purchase_hints_budget) | constant | How long the default `ContentSource::purchase_hints_results` keeps starting one-title lookups before answering with what it has. Well under the host's 10 s batch deadline, so even a slow last lookup lands before it and a store without a bulk endpoint still returns the titles it priced. |
| [`PURCHASE_HINTS_CONCURRENCY`](#purchase_hints_concurrency) | constant | How many one-title lookups the default `ContentSource::purchase_hints_results` keeps in flight at once. A store without a bulk endpoint answers a page of cards in about a quarter of the time one lookup after another takes, while staying a polite handful of requests rather than a burst. |
| [`MAX_CHECKPOINT_BYTES`](#max_checkpoint_bytes) | constant | Maximum checkpoint payload size (bytes). |
| [`MAX_BATCH_KEYS`](#max_batch_keys) | constant | Maximum keys or key pairs in one `moveMany`, `deleteMany` or `headMany` call, and maximum outcomes in one reply. |
| [`MAX_CHANGES_CURSOR_BYTES`](#max_changes_cursor_bytes) | constant | Maximum bytes of a `Destination.changes` cursor. |
| [`MAX_CHANGES_PAGE`](#max_changes_page) | constant | Maximum changes in one `Destination.changes` page. |
| [`MAX_TRANSLATED_KEY_BYTES`](#max_translated_key_bytes) | constant | Longest key a guest may translate a host key into, in UTF-8 bytes. Generous next to any store's own limit (S3 keys stop at 1024 bytes, file-system paths usually at 4096). |
| [`PLUGIN_TOML_SCHEMA_JSON`](#plugin_toml_schema_json) | constant | Embedded JSON Schema for install `plugin.toml` files (shared with language SDK author tools and `bookclerk plugins` validation). |

## Re-exports

- [`bookclerk_plugin_abi_sql::db_execute`](../bookclerk_plugin_abi_sql/db_execute.md)
- [`bookclerk_plugin_abi_sql::db_execute_many`](../bookclerk_plugin_abi_sql/db_execute_many.md)
- [`bookclerk_plugin_abi_sql::db_handles`](../bookclerk_plugin_abi_sql/db_handles.md)
- [`bookclerk_plugin_abi_sql::db_locks`](../bookclerk_plugin_abi_sql/db_locks.md)
- [`bookclerk_plugin_abi_sql::db_notify`](../bookclerk_plugin_abi_sql/db_notify.md)
- [`bookclerk_plugin_abi_sql::db_value`](../bookclerk_plugin_abi_sql/db_value.md)
- [`bookclerk_plugin_abi_wire::account_permission`](../bookclerk_plugin_abi_wire/account_permission.md)
- [`bookclerk_plugin_abi_wire::error`](../bookclerk_plugin_abi_wire/error.md)
- [`bookclerk_plugin_abi_sql::guest_sql`](../bookclerk_plugin_abi_sql/guest_sql.md)
- [`bookclerk_plugin_abi_wire::generated`](../bookclerk_plugin_abi_wire/generated.md)
- [`bookclerk_plugin_abi_wire::genre_labels`](../bookclerk_plugin_abi_wire/genre_labels.md)
- [`bookclerk_plugin_abi_wire::json_bytes`](../bookclerk_plugin_abi_wire/json_bytes/README.md)
- [`bookclerk_plugin_abi_sql::sql_desugar`](../bookclerk_plugin_abi_sql/sql_desugar.md)
- [`bookclerk_plugin_abi_sql::sql_types`](../bookclerk_plugin_abi_sql/sql_types.md)
- [`bookclerk_plugin_abi_wire::plugin_capnp`](../bookclerk_plugin_abi_wire/plugin_capnp/README.md)
- [`bookclerk_plugin_abi_wire::plugin_host_capnp`](../bookclerk_plugin_abi_wire/plugin_host_capnp/README.md)
- [`account_permission::AccountPermission`](../bookclerk_plugin_abi_wire/account_permission.md#accountpermission)
- [`account_permission::PermissionKey`](../bookclerk_plugin_abi_wire/account_permission.md#permissionkey)
- [`account_permission::ServiceName`](../bookclerk_plugin_abi_wire/account_permission.md#servicename)
- [`backup_ops::AdapterBackupOps`](backup_ops.md#adapterbackupops)
- [`backup_ops::SharedAdapterBackupOps`](backup_ops.md#sharedadapterbackupops)
- [`db::binding_values_from_adapter_config`](db.md#binding_values_from_adapter_config)
- [`db::database_adapter_config_from_bindings`](db.md#database_adapter_config_from_bindings)
- [`db::GUEST_RECEIPT_CLAIM_LOST`](db.md#guest_receipt_claim_lost)
- [`db::GUEST_RECEIPT_RESULT_LOST`](db.md#guest_receipt_result_lost)
- [`db::binding_values_from_params`](db.md#binding_values_from_params)
- [`db::connect_params_from_bindings`](db.md#connect_params_from_bindings)
- [`db::DbConnectParams`](db.md#dbconnectparams)
- [`db::PostgresConnectionBudget`](db.md#postgresconnectionbudget)
- [`db::MIN_POOL_CONNECTIONS`](db.md#min_pool_connections)
- [`db::SQLITE_PREVIEW_PATH_ENV`](db.md#sqlite_preview_path_env)
- [`db_execute::sql_payload_bytes`](../bookclerk_plugin_abi_sql/db_execute.md#sql_payload_bytes)
- [`db_execute::sql_payload_exceeds`](../bookclerk_plugin_abi_sql/db_execute.md#sql_payload_exceeds)
- [`db_execute::DbBootstrap`](../bookclerk_plugin_abi_sql/db_execute.md#dbbootstrap)
- [`db_execute::DbCapabilities`](../bookclerk_plugin_abi_sql/db_execute.md#dbcapabilities)
- [`db_execute::DbColumn`](../bookclerk_plugin_abi_sql/db_execute.md#dbcolumn)
- [`db_execute::DbIdentityHighWater`](../bookclerk_plugin_abi_sql/db_execute.md#dbidentityhighwater)
- [`db_execute::DbPlanStatementKind`](../bookclerk_plugin_abi_sql/db_execute.md#dbplanstatementkind)
- [`db_execute::DbResultSelection`](../bookclerk_plugin_abi_sql/db_execute.md#dbresultselection)
- [`db_execute::DbRow`](../bookclerk_plugin_abi_sql/db_execute.md#dbrow)
- [`db_execute::DbTiming`](../bookclerk_plugin_abi_sql/db_execute.md#dbtiming)
- [`db_execute::DbUnitHandle`](../bookclerk_plugin_abi_sql/db_execute.md#dbunithandle)
- [`db_execute::ExecuteReply`](../bookclerk_plugin_abi_sql/db_execute.md#executereply)
- [`db_execute::ExecuteRequest`](../bookclerk_plugin_abi_sql/db_execute.md#executerequest)
- [`db_execute::IsolationReq`](../bookclerk_plugin_abi_sql/db_execute.md#isolationreq)
- [`db_execute::StagedUnitCommit`](../bookclerk_plugin_abi_sql/db_execute.md#stagedunitcommit)
- [`db_execute::StatementResult`](../bookclerk_plugin_abi_sql/db_execute.md#statementresult)
- [`db_execute::TypedDbStatement`](../bookclerk_plugin_abi_sql/db_execute.md#typeddbstatement)
- [`db_execute::FIRST_PARTY_MAX_CELL_BYTES`](../bookclerk_plugin_abi_sql/db_execute.md#first_party_max_cell_bytes)
- [`db_execute::FIRST_PARTY_MAX_PAYLOAD_BYTES`](../bookclerk_plugin_abi_sql/db_execute.md#first_party_max_payload_bytes)
- [`db_execute::FIRST_PARTY_MAX_RESULT_BYTES`](../bookclerk_plugin_abi_sql/db_execute.md#first_party_max_result_bytes)
- [`db_execute::FIRST_PARTY_MAX_RESULT_ROWS`](../bookclerk_plugin_abi_sql/db_execute.md#first_party_max_result_rows)
- [`db_execute::FIRST_PARTY_MAX_STATEMENTS`](../bookclerk_plugin_abi_sql/db_execute.md#first_party_max_statements)
- [`db_execute::FIRST_PARTY_MAX_STREAMED_RESULT_BYTES`](../bookclerk_plugin_abi_sql/db_execute.md#first_party_max_streamed_result_bytes)
- [`db_execute::FIRST_PARTY_MAX_STREAMED_RESULT_ROWS`](../bookclerk_plugin_abi_sql/db_execute.md#first_party_max_streamed_result_rows)
- [`db_execute::HOST_MAX_STREAMED_RESULT_BYTES`](../bookclerk_plugin_abi_sql/db_execute.md#host_max_streamed_result_bytes)
- [`db_execute::HOST_MAX_STREAMED_RESULT_ROWS`](../bookclerk_plugin_abi_sql/db_execute.md#host_max_streamed_result_rows)
- [`db_execute::HOST_MIN_BINDS`](../bookclerk_plugin_abi_sql/db_execute.md#host_min_binds)
- [`db_execute::HOST_MIN_CELL_BYTES`](../bookclerk_plugin_abi_sql/db_execute.md#host_min_cell_bytes)
- [`db_execute::HOST_MIN_FUNCTION_ARGS`](../bookclerk_plugin_abi_sql/db_execute.md#host_min_function_args)
- [`db_execute::HOST_MIN_PATTERN_BYTES`](../bookclerk_plugin_abi_sql/db_execute.md#host_min_pattern_bytes)
- [`db_execute::HOST_MIN_PAYLOAD_BYTES`](../bookclerk_plugin_abi_sql/db_execute.md#host_min_payload_bytes)
- [`db_execute::HOST_MIN_REQUEST_BYTES`](../bookclerk_plugin_abi_sql/db_execute.md#host_min_request_bytes)
- [`db_execute::HOST_MIN_RESULT_BYTES`](../bookclerk_plugin_abi_sql/db_execute.md#host_min_result_bytes)
- [`db_execute::HOST_MIN_RESULT_ROWS`](../bookclerk_plugin_abi_sql/db_execute.md#host_min_result_rows)
- [`db_execute::HOST_MIN_SCHEMA_COLUMNS`](../bookclerk_plugin_abi_sql/db_execute.md#host_min_schema_columns)
- [`db_execute::HOST_MIN_STATEMENTS`](../bookclerk_plugin_abi_sql/db_execute.md#host_min_statements)
- [`db_execute::HOST_MIN_STREAMED_RESULT_BYTES`](../bookclerk_plugin_abi_sql/db_execute.md#host_min_streamed_result_bytes)
- [`db_execute::HOST_MIN_STREAMED_RESULT_ROWS`](../bookclerk_plugin_abi_sql/db_execute.md#host_min_streamed_result_rows)
- [`db_execute::POSTGRES_MAX_BINDS`](../bookclerk_plugin_abi_sql/db_execute.md#postgres_max_binds)
- [`db_execute::POSTGRES_MAX_FUNCTION_ARGS`](../bookclerk_plugin_abi_sql/db_execute.md#postgres_max_function_args)
- [`db_execute::POSTGRES_MAX_SCHEMA_COLUMNS`](../bookclerk_plugin_abi_sql/db_execute.md#postgres_max_schema_columns)
- [`db_execute::SQLITE_MAX_BINDS`](../bookclerk_plugin_abi_sql/db_execute.md#sqlite_max_binds)
- [`db_execute::SQLITE_MAX_FUNCTION_ARGS`](../bookclerk_plugin_abi_sql/db_execute.md#sqlite_max_function_args)
- [`db_execute::SQLITE_MAX_PATTERN_BYTES`](../bookclerk_plugin_abi_sql/db_execute.md#sqlite_max_pattern_bytes)
- [`db_execute::SQLITE_MAX_SCHEMA_COLUMNS`](../bookclerk_plugin_abi_sql/db_execute.md#sqlite_max_schema_columns)
- [`db_execute::SQL_CONTRACT_VERSION`](../bookclerk_plugin_abi_sql/db_execute.md#sql_contract_version)
- [`db_execute_many::bind_type_template`](../bookclerk_plugin_abi_sql/db_execute_many.md#bind_type_template)
- [`db_execute_many::merge_bind_template`](../bookclerk_plugin_abi_sql/db_execute_many.md#merge_bind_template)
- [`db_execute_many::validate_execute_many_shape`](../bookclerk_plugin_abi_sql/db_execute_many.md#validate_execute_many_shape)
- [`db_execute_many::FIRST_PARTY_MAX_PARAMETER_SETS`](../bookclerk_plugin_abi_sql/db_execute_many.md#first_party_max_parameter_sets)
- [`db_execute_many::HOST_MIN_PARAMETER_SETS`](../bookclerk_plugin_abi_sql/db_execute_many.md#host_min_parameter_sets)
- [`db_handles::granted_lifetime`](../bookclerk_plugin_abi_sql/db_handles.md#granted_lifetime)
- [`db_handles::validate_handle_id`](../bookclerk_plugin_abi_sql/db_handles.md#validate_handle_id)
- [`db_handles::SnapshotOptions`](../bookclerk_plugin_abi_sql/db_handles.md#snapshotoptions)
- [`db_handles::TransactionOptions`](../bookclerk_plugin_abi_sql/db_handles.md#transactionoptions)
- [`db_handles::DEFAULT_SNAPSHOT_MILLIS`](../bookclerk_plugin_abi_sql/db_handles.md#default_snapshot_millis)
- [`db_handles::DEFAULT_TRANSACTION_MILLIS`](../bookclerk_plugin_abi_sql/db_handles.md#default_transaction_millis)
- [`db_handles::FIRST_PARTY_MAX_ADAPTER_HANDLES`](../bookclerk_plugin_abi_sql/db_handles.md#first_party_max_adapter_handles)
- [`db_handles::FIRST_PARTY_MAX_SESSION_HANDLES`](../bookclerk_plugin_abi_sql/db_handles.md#first_party_max_session_handles)
- [`db_handles::HOST_MAX_SNAPSHOT_MILLIS`](../bookclerk_plugin_abi_sql/db_handles.md#host_max_snapshot_millis)
- [`db_handles::HOST_MAX_TRANSACTION_MILLIS`](../bookclerk_plugin_abi_sql/db_handles.md#host_max_transaction_millis)
- [`db_handles::HOST_MIN_SNAPSHOT_MILLIS`](../bookclerk_plugin_abi_sql/db_handles.md#host_min_snapshot_millis)
- [`db_handles::HOST_MIN_TRANSACTION_MILLIS`](../bookclerk_plugin_abi_sql/db_handles.md#host_min_transaction_millis)
- [`db_handles::MAX_HANDLE_ID_BYTES`](../bookclerk_plugin_abi_sql/db_handles.md#max_handle_id_bytes)
- [`db_locks::TxnLockName`](../bookclerk_plugin_abi_sql/db_locks.md#txnlockname)
- [`db_notify::DbCommitNotice`](../bookclerk_plugin_abi_sql/db_notify.md#dbcommitnotice)
- [`db_notify::DbNotifications`](../bookclerk_plugin_abi_sql/db_notify.md#dbnotifications)
- [`db_notify::DbSubscriptionId`](../bookclerk_plugin_abi_sql/db_notify.md#dbsubscriptionid)
- [`db_notify::SubscriptionChannel`](../bookclerk_plugin_abi_sql/db_notify.md#subscriptionchannel)
- [`db_value::db_type_from_declared`](../bookclerk_plugin_abi_sql/db_value.md#db_type_from_declared)
- [`db_value::normalize_db_value_for_column`](../bookclerk_plugin_abi_sql/db_value.md#normalize_db_value_for_column)
- [`db_value::DbType`](../bookclerk_plugin_abi_sql/db_value.md#dbtype)
- [`db_value::DbValue`](../bookclerk_plugin_abi_sql/db_value.md#dbvalue)
- [`error::LimitExceeded`](../bookclerk_plugin_abi_wire/error.md#limitexceeded)
- [`error::PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror)
- [`error::PluginErrorCode`](../bookclerk_plugin_abi_wire/error.md#pluginerrorcode)
- [`error::Result`](../bookclerk_plugin_abi_wire/error.md#result)
- [`error::ACCOUNT_PERMISSION_NEEDED`](../bookclerk_plugin_abi_wire/error.md#account_permission_needed)
- [`error::REFRESH_KEPT_ELSEWHERE`](../bookclerk_plugin_abi_wire/error.md#refresh_kept_elsewhere)
- [`event_read::is_cursor_event_id`](event_read.md#is_cursor_event_id)
- [`event_read::parse_event_read_json`](event_read.md#parse_event_read_json)
- [`event_read::validate_event_read_request`](event_read.md#validate_event_read_request)
- [`event_read::EventCursor`](event_read.md#eventcursor)
- [`event_read::EventReadPage`](event_read.md#eventreadpage)
- [`event_read::EventReadQuery`](event_read.md#eventreadquery)
- [`event_read::EventReadRequest`](event_read.md#eventreadrequest)
- [`event_read::EventReadStart`](event_read.md#eventreadstart)
- [`event_read::MAX_CURSOR_CREATED_AT_BYTES`](event_read.md#max_cursor_created_at_bytes)
- [`event_read::MAX_CURSOR_EVENT_ID_BYTES`](event_read.md#max_cursor_event_id_bytes)
- [`fetch_format::extension_for`](fetch_format.md#extension_for)
- [`fetch_format::looks_like_pdf`](fetch_format.md#looks_like_pdf)
- [`fetch_format::sniff_extension`](fetch_format.md#sniff_extension)
- [`fetch_format::FETCHED_EXTENSIONS`](fetch_format.md#fetched_extensions)
- [`fetch_format::PDF_HEAD_BYTES`](fetch_format.md#pdf_head_bytes)
- [`fetch_format::SNIFF_HEAD_BYTES`](fetch_format.md#sniff_head_bytes)
- [`fetch_resume::check_resume_start`](fetch_resume.md#check_resume_start)
- [`fetch_resume::BodyLength`](fetch_resume.md#bodylength)
- [`fetch_resume::BodyStart`](fetch_resume.md#bodystart)
- [`fetch_resume::HeldFile`](fetch_resume.md#heldfile)
- [`fetch_resume::LengthBroken`](fetch_resume.md#lengthbroken)
- [`fetch_resume::StartRefused`](fetch_resume.md#startrefused)
- [`fetch_stream::FetchBody`](fetch_stream.md#fetchbody)
- [`fetch_stream::FetchOpenFuture`](fetch_stream.md#fetchopenfuture)
- [`fetch_stream::FetchReader`](fetch_stream.md#fetchreader)
- [`fetch_stream::FetchedStream`](fetch_stream.md#fetchedstream)
- [`fetch_stream::PlainFetch`](fetch_stream.md#plainfetch)
- [`guest_sql::authorize_guest_sql_policy`](../bookclerk_plugin_abi_sql/guest_sql.md#authorize_guest_sql_policy)
- [`guest_sql::guest_statement_kind`](../bookclerk_plugin_abi_sql/guest_sql.md#guest_statement_kind)
- [`guest_sql::is_reserved_binding_name`](../bookclerk_plugin_abi_sql/guest_sql.md#is_reserved_binding_name)
- [`guest_sql::parse_guest_sql_refs`](../bookclerk_plugin_abi_sql/guest_sql.md#parse_guest_sql_refs)
- [`guest_sql::returning_single_row_proven`](../bookclerk_plugin_abi_sql/guest_sql.md#returning_single_row_proven)
- [`guest_sql::statement_is_ddl`](../bookclerk_plugin_abi_sql/guest_sql.md#statement_is_ddl)
- [`guest_sql::validate_guest_execute_request`](../bookclerk_plugin_abi_sql/guest_sql.md#validate_guest_execute_request)
- [`guest_sql::validate_guest_execute_request_for_policy`](../bookclerk_plugin_abi_sql/guest_sql.md#validate_guest_execute_request_for_policy)
- [`guest_sql::validate_sql_v1_grammar`](../bookclerk_plugin_abi_sql/guest_sql.md#validate_sql_v1_grammar)
- [`guest_sql::GuestSqlPolicy`](../bookclerk_plugin_abi_sql/guest_sql.md#guestsqlpolicy)
- [`guest_sql::GuestSqlRefs`](../bookclerk_plugin_abi_sql/guest_sql.md#guestsqlrefs)
- [`guest_sql::BOOKCLERK_RESERVED_PREFIX`](../bookclerk_plugin_abi_sql/guest_sql.md#bookclerk_reserved_prefix)
- [`methods::METHOD_NAMES`](methods/README.md#method_names)
- [`sql_desugar::desugar_canonical_sql`](../bookclerk_plugin_abi_sql/sql_desugar.md#desugar_canonical_sql)
- [`sql_desugar::desugar_execute_request`](../bookclerk_plugin_abi_sql/sql_desugar.md#desugar_execute_request)
- `sql_overflow::apply_integer_overflow`
- `sql_overflow::OverflowDialect`
- `sql_proof::assert_proof_matches_sql`
- `sql_proof::IntegerArithKind`
- `sql_proof::IntegerArithSite`
- `sql_proof::PhysicalAccess`
- `sql_proof::ResolvedAssignment`
- `sql_proof::ResolvedStatement`
- `sql_proof::SchemaAction`
- `sql_proof::SqlSpan`
- `sql_proof::TextCollateSite`
- `sql_proof::PHYSICAL_STAR_COLUMN`
- `sql_text::admitted_bookclerk_sql_samples`
- `sql_text::canonical_statements_checksum`
- `sql_text::glob_expanded_like_pattern_bytes`
- `sql_text::like_pattern_sources`
- `sql_text::require_function_args_within`
- `sql_text::require_like_patterns_within`
- `sql_text::require_like_patterns_within_sets`
- `sql_text::require_portable_text`
- `sql_text::require_portable_text_binds`
- `sql_text::sql_v1_function_calls`
- `sql_text::sql_v1_helper_is_chunkable`
- `sql_text::sql_v1_pack_statements`
- `sql_text::sqlite_family_like_divmod_insert_upper_bound`
- `sql_text::sqlite_family_mechanical_len_upper_bound`
- `sql_text::text_contains_nul`
- `sql_text::LikePatternSrc`
- `sql_text::SqlFnCall`
- `sql_text::LIKE_GLOB_PATTERN_WRAP_BYTES`
- `sql_text::LIKE_GLOB_REWRITE_OVERHEAD`
- `sql_text::LIKE_GLOB_WRAP_PREFIX`
- `sql_text::LIKE_GLOB_WRAP_SUFFIX`
- `sql_text::LIKE_TO_GLOB_KEYWORD_EXTRA`
- `sql_text::SQLITE_FAMILY_DIV_MOD_NULLIF_EXTRA`
- `sql_text::SQLITE_FAMILY_INSERT_OR_IGNORE_MAX_EXTRA`
- [`sql_types::apply_schema_action_to_env`](../bookclerk_plugin_abi_sql/sql_types.md#apply_schema_action_to_env)
- [`sql_types::apply_schema_sql_to_env`](../bookclerk_plugin_abi_sql/sql_types.md#apply_schema_sql_to_env)
- [`sql_types::catalog_companions`](../bookclerk_plugin_abi_sql/sql_types.md#catalog_companions)
- [`sql_types::catalog_page_statement`](../bookclerk_plugin_abi_sql/sql_types.md#catalog_page_statement)
- [`sql_types::parse_create_index_sql`](../bookclerk_plugin_abi_sql/sql_types.md#parse_create_index_sql)
- [`sql_types::parse_create_table_schema`](../bookclerk_plugin_abi_sql/sql_types.md#parse_create_table_schema)
- [`sql_types::parse_drop_index_name`](../bookclerk_plugin_abi_sql/sql_types.md#parse_drop_index_name)
- [`sql_types::parse_drop_table_name`](../bookclerk_plugin_abi_sql/sql_types.md#parse_drop_table_name)
- [`sql_types::postgres_identity_function_name`](../bookclerk_plugin_abi_sql/sql_types.md#postgres_identity_function_name)
- [`sql_types::postgres_identity_object_digest`](../bookclerk_plugin_abi_sql/sql_types.md#postgres_identity_object_digest)
- [`sql_types::postgres_identity_trigger_name`](../bookclerk_plugin_abi_sql/sql_types.md#postgres_identity_trigger_name)
- [`sql_types::require_sql_v1_helper_arity`](../bookclerk_plugin_abi_sql/sql_types.md#require_sql_v1_helper_arity)
- [`sql_types::reserved_catalog_relation_missing`](../bookclerk_plugin_abi_sql/sql_types.md#reserved_catalog_relation_missing)
- [`sql_types::sql_catalog_create_table_sql`](../bookclerk_plugin_abi_sql/sql_types.md#sql_catalog_create_table_sql)
- [`sql_types::sql_catalog_page_rows`](../bookclerk_plugin_abi_sql/sql_types.md#sql_catalog_page_rows)
- [`sql_types::sql_ddl_create_table_sql`](../bookclerk_plugin_abi_sql/sql_types.md#sql_ddl_create_table_sql)
- [`sql_types::sql_host_bookkeeping_type_env`](../bookclerk_plugin_abi_sql/sql_types.md#sql_host_bookkeeping_type_env)
- [`sql_types::sql_type_env_from_canonical_ddl`](../bookclerk_plugin_abi_sql/sql_types.md#sql_type_env_from_canonical_ddl)
- [`sql_types::sql_type_env_from_canonical_statements`](../bookclerk_plugin_abi_sql/sql_types.md#sql_type_env_from_canonical_statements)
- [`sql_types::sql_v1_helper_arity`](../bookclerk_plugin_abi_sql/sql_types.md#sql_v1_helper_arity)
- [`sql_types::sql_v1_helper_arity_ok`](../bookclerk_plugin_abi_sql/sql_types.md#sql_v1_helper_arity_ok)
- [`sql_types::sql_v1_ident_in_bounds`](../bookclerk_plugin_abi_sql/sql_types.md#sql_v1_ident_in_bounds)
- [`sql_types::statement_sql_hash`](../bookclerk_plugin_abi_sql/sql_types.md#statement_sql_hash)
- [`sql_types::typecheck_create_index_sql`](../bookclerk_plugin_abi_sql/sql_types.md#typecheck_create_index_sql)
- [`sql_types::typecheck_execute_request`](../bookclerk_plugin_abi_sql/sql_types.md#typecheck_execute_request)
- [`sql_types::ColumnReference`](../bookclerk_plugin_abi_sql/sql_types.md#columnreference)
- [`sql_types::CreateIndexSchema`](../bookclerk_plugin_abi_sql/sql_types.md#createindexschema)
- [`sql_types::CreateTableSchema`](../bookclerk_plugin_abi_sql/sql_types.md#createtableschema)
- [`sql_types::SqlType`](../bookclerk_plugin_abi_sql/sql_types.md#sqltype)
- [`sql_types::SqlTypeEnv`](../bookclerk_plugin_abi_sql/sql_types.md#sqltypeenv)
- [`sql_types::INSERT_SELECT_WRAP_ALIAS`](../bookclerk_plugin_abi_sql/sql_types.md#insert_select_wrap_alias)
- [`sql_types::POSTGRES_IDENT_FN_PREFIX`](../bookclerk_plugin_abi_sql/sql_types.md#postgres_ident_fn_prefix)
- [`sql_types::POSTGRES_IDENT_TRIGGER_PREFIX`](../bookclerk_plugin_abi_sql/sql_types.md#postgres_ident_trigger_prefix)
- [`sql_types::SQL_CATALOG_TABLE`](../bookclerk_plugin_abi_sql/sql_types.md#sql_catalog_table)
- [`sql_types::SQL_DDL_TABLE`](../bookclerk_plugin_abi_sql/sql_types.md#sql_ddl_table)
- [`sql_types::SQL_IDENTITY_TABLE`](../bookclerk_plugin_abi_sql/sql_types.md#sql_identity_table)
- [`sql_types::SQL_SCHEMA_TABLE`](../bookclerk_plugin_abi_sql/sql_types.md#sql_schema_table)
- [`sql_types::SQL_V1_JSON_OBJECT_MAX_ARGS`](../bookclerk_plugin_abi_sql/sql_types.md#sql_v1_json_object_max_args)
- [`sql_types::SQL_V1_MAX_IDENT_BYTES`](../bookclerk_plugin_abi_sql/sql_types.md#sql_v1_max_ident_bytes)
- [`sql_types::catalog_companions_for_action`](../bookclerk_plugin_abi_sql/sql_types.md#catalog_companions_for_action)
- [`sql_types::sql_schema_create_table_sql`](../bookclerk_plugin_abi_sql/sql_types.md#sql_schema_create_table_sql)
- [`sql_types::typecheck_execute_request_proofs`](../bookclerk_plugin_abi_sql/sql_types.md#typecheck_execute_request_proofs)
- [`db_stream::decode_execute_stream`](db_stream.md#decode_execute_stream)
- [`db_stream::encode_execute_stream`](db_stream.md#encode_execute_stream)
- [`db_stream::encode_execute_stream_error`](db_stream.md#encode_execute_stream_error)
- [`db_stream::encode_rows_frames`](db_stream.md#encode_rows_frames)
- [`db_stream::ExecuteFrameMeter`](db_stream.md#executeframemeter)
- [`db_stream::ExecuteStream`](db_stream.md#executestream)
- [`db_stream::ExecuteStreamBody`](db_stream.md#executestreambody)
- [`db_stream::ExecuteStreamDecoder`](db_stream.md#executestreamdecoder)
- [`db_stream::ExecuteStreamFrame`](db_stream.md#executestreamframe)
- [`db_stream::ExecuteStreamLimits`](db_stream.md#executestreamlimits)
- [`db_stream::FINAL_ERR_ALLOWANCE_BYTES`](db_stream.md#final_err_allowance_bytes)
- [`db_stream::STREAM_FRAME_TARGET_BYTES`](db_stream.md#stream_frame_target_bytes)
- [`db_stream_pipe::execute_stream_channel`](db_stream_pipe.md#execute_stream_channel)
- [`db_stream_pipe::stream_deadline_unix_ms`](db_stream_pipe.md#stream_deadline_unix_ms)
- [`db_stream_pipe::EncodedRows`](db_stream_pipe.md#encodedrows)
- [`db_stream_pipe::ExecuteFrames`](db_stream_pipe.md#executeframes)
- [`db_stream_pipe::ExecuteStreamRelay`](db_stream_pipe.md#executestreamrelay)
- [`db_stream_pipe::ExecuteStreamWriter`](db_stream_pipe.md#executestreamwriter)
- [`db_stream_pipe::DB_STREAM_BUFFERED_FRAMES`](db_stream_pipe.md#db_stream_buffered_frames)
- [`db_stream_pipe::DB_STREAM_MAX_LIFE`](db_stream_pipe.md#db_stream_max_life)
- [`db_stream_pipe::DB_STREAM_WINDOW_BYTES`](db_stream_pipe.md#db_stream_window_bytes)
- [`entity_listing::decode_entity_listing_bytes`](entity_listing.md#decode_entity_listing_bytes)
- [`entity_listing::encode_entity_listing_bytes`](entity_listing.md#encode_entity_listing_bytes)
- [`entity_listing::validate_entity_listing`](entity_listing.md#validate_entity_listing)
- [`entity_listing::EntityListingError`](entity_listing.md#entitylistingerror)
- [`entity_listing::ProfileField`](entity_listing.md#profilefield)
- [`entity_listing::MAX_ENTITY_DESCRIPTION_BYTES`](entity_listing.md#max_entity_description_bytes)
- [`entity_listing::MAX_ENTITY_NAME_BYTES`](entity_listing.md#max_entity_name_bytes)
- [`entity_listing::MAX_ENTITY_PAGE`](entity_listing.md#max_entity_page)
- [`entity_listing::MAX_ENTITY_URL_BYTES`](entity_listing.md#max_entity_url_bytes)
- [`feed::decode_feed_list_bytes`](feed.md#decode_feed_list_bytes)
- [`feed::decode_feed_page_bytes`](feed.md#decode_feed_page_bytes)
- [`feed::encode_feed_list_bytes`](feed.md#encode_feed_list_bytes)
- [`feed::encode_feed_page_bytes`](feed.md#encode_feed_page_bytes)
- [`feed::is_valid_feed_id`](feed.md#is_valid_feed_id)
- [`feed::validate_feed_list`](feed.md#validate_feed_list)
- [`feed::validate_feed_page`](feed.md#validate_feed_page)
- [`feed::FeedField`](feed.md#feedfield)
- [`feed::FeedReplyError`](feed.md#feedreplyerror)
- [`feed::MAX_FEEDS`](feed.md#max_feeds)
- [`feed::MAX_FEED_CODES`](feed.md#max_feed_codes)
- [`feed::MAX_FEED_CODE_BYTES`](feed.md#max_feed_code_bytes)
- [`feed::MAX_FEED_CURSOR_BYTES`](feed.md#max_feed_cursor_bytes)
- [`feed::MAX_FEED_ID_BYTES`](feed.md#max_feed_id_bytes)
- [`feed::MAX_FEED_PAGE`](feed.md#max_feed_page)
- [`feed::MAX_FEED_TEXT_BYTES`](feed.md#max_feed_text_bytes)
- [`feed::MAX_FEED_TITLE_BYTES`](feed.md#max_feed_title_bytes)
- [`feed::MAX_FEED_URL_BYTES`](feed.md#max_feed_url_bytes)
- [`host_values::bound_host_env`](host_values.md#bound_host_env)
- [`host_values::bound_host_files`](host_values.md#bound_host_files)
- [`host_values::HostValues`](host_values.md#hostvalues)
- [`host_values::MAX_HOST_ENV_ENTRIES`](host_values.md#max_host_env_entries)
- [`host_values::MAX_HOST_ENV_VALUE_BYTES`](host_values.md#max_host_env_value_bytes)
- [`host_values::MAX_HOST_FILES_TOTAL_BYTES`](host_values.md#max_host_files_total_bytes)
- [`host_values::MAX_HOST_FILE_BYTES`](host_values.md#max_host_file_bytes)
- [`host_values::MAX_HOST_FILE_ENTRIES`](host_values.md#max_host_file_entries)
- [`listening_history::decode_listening_sessions_bytes`](listening_history.md#decode_listening_sessions_bytes)
- [`listening_history::encode_listening_sessions_bytes`](listening_history.md#encode_listening_sessions_bytes)
- [`listening_history::read_listening_history`](listening_history.md#read_listening_history)
- [`listening_history::HeardPage`](listening_history.md#heardpage)
- [`listening_history::HeardSession`](listening_history.md#heardsession)
- [`listening_history::MAX_LISTENING_IDENTIFIER_BYTES`](listening_history.md#max_listening_identifier_bytes)
- [`listening_history::MAX_LISTENING_ID_BYTES`](listening_history.md#max_listening_id_bytes)
- [`listening_history::MAX_LISTENING_TIME_MS`](listening_history.md#max_listening_time_ms)
- [`media::check_record_kinds`](media.md#check_record_kinds)
- [`media::decode_plain_fetch_bytes`](media.md#decode_plain_fetch_bytes)
- [`media::encode_plain_fetch_bytes`](media.md#encode_plain_fetch_bytes)
- [`media::media_support_is_empty`](media.md#media_support_is_empty)
- [`media::same_media_support`](media.md#same_media_support)
- [`media::valid_fetch_key`](media.md#valid_fetch_key)
- [`media::validate_media_support`](media.md#validate_media_support)
- [`media::validate_plain_fetch`](media.md#validate_plain_fetch)
- [`media::validate_store_records`](media.md#validate_store_records)
- [`media::FetchError`](media.md#fetcherror)
- [`media::MediaError`](media.md#mediaerror)
- [`metadata_editions::decode_metadata_editions_bytes`](metadata_editions.md#decode_metadata_editions_bytes)
- [`metadata_editions::encode_metadata_editions_bytes`](metadata_editions.md#encode_metadata_editions_bytes)
- [`metadata_editions::validate_metadata_editions`](metadata_editions.md#validate_metadata_editions)
- [`metadata_editions::EditionsField`](metadata_editions.md#editionsfield)
- [`metadata_editions::EditionsReplyError`](metadata_editions.md#editionsreplyerror)
- [`metadata_editions::MAX_METADATA_EDITION_IDS`](metadata_editions.md#max_metadata_edition_ids)
- [`metadata_editions::MAX_METADATA_GROUP_EDITIONS`](metadata_editions.md#max_metadata_group_editions)
- [`metadata_editions::MAX_METADATA_GROUP_IDENTIFIERS`](metadata_editions.md#max_metadata_group_identifiers)
- [`metadata_files::check_parse_params`](metadata_files.md#check_parse_params)
- [`metadata_files::check_record_against_dialect`](metadata_files.md#check_record_against_dialect)
- [`metadata_files::check_render_against_dialect`](metadata_files.md#check_render_against_dialect)
- [`metadata_files::check_render_params`](metadata_files.md#check_render_params)
- [`metadata_files::check_rendered`](metadata_files.md#check_rendered)
- [`metadata_files::decode_metadata_file_record_bytes`](metadata_files.md#decode_metadata_file_record_bytes)
- [`metadata_files::encode_metadata_file_record_bytes`](metadata_files.md#encode_metadata_file_record_bytes)
- [`metadata_files::validate_metadata_file_record`](metadata_files.md#validate_metadata_file_record)
- [`metadata_files::MetadataFileDialect`](metadata_files.md#metadatafiledialect)
- [`metadata_files::MetadataFileError`](metadata_files.md#metadatafileerror)
- [`metadata_passages::decode_metadata_passages_bytes`](metadata_passages.md#decode_metadata_passages_bytes)
- [`metadata_passages::encode_metadata_passages_bytes`](metadata_passages.md#encode_metadata_passages_bytes)
- [`metadata_passages::primary_language`](metadata_passages.md#primary_language)
- [`metadata_passages::validate_metadata_passages`](metadata_passages.md#validate_metadata_passages)
- [`metadata_passages::PassagesField`](metadata_passages.md#passagesfield)
- [`metadata_passages::PassagesReplyError`](metadata_passages.md#passagesreplyerror)
- [`metadata_passages::MAX_PASSAGES`](metadata_passages.md#max_passages)
- [`metadata_passages::MAX_PASSAGE_BYTES`](metadata_passages.md#max_passage_bytes)
- [`metadata_passages::MAX_PASSAGE_FIELD_BYTES`](metadata_passages.md#max_passage_field_bytes)
- [`metadata_passages::MAX_PASSAGE_IDS`](metadata_passages.md#max_passage_ids)
- [`metadata_passages::MAX_PASSAGE_LANGUAGES`](metadata_passages.md#max_passage_languages)
- [`metadata_person::decode_metadata_person_bytes`](metadata_person.md#decode_metadata_person_bytes)
- [`metadata_person::encode_metadata_person_bytes`](metadata_person.md#encode_metadata_person_bytes)
- [`metadata_person::validate_metadata_person`](metadata_person.md#validate_metadata_person)
- [`metadata_person::validate_metadata_person_params`](metadata_person.md#validate_metadata_person_params)
- [`metadata_person::PersonField`](metadata_person.md#personfield)
- [`metadata_person::PersonList`](metadata_person.md#personlist)
- [`metadata_person::PersonReplyError`](metadata_person.md#personreplyerror)
- [`metadata_person::MAX_BIOGRAPHY_BYTES`](metadata_person.md#max_biography_bytes)
- [`metadata_person::MAX_PERSON_ENTRIES`](metadata_person.md#max_person_entries)
- [`metadata_person::MAX_PERSON_FIELD_BYTES`](metadata_person.md#max_person_field_bytes)
- [`metadata_person::MAX_PERSON_IDS`](metadata_person.md#max_person_ids)
- [`metadata_person::MAX_PERSON_LABEL_BYTES`](metadata_person.md#max_person_label_bytes)
- [`metadata_person::MAX_PERSON_LANGUAGES`](metadata_person.md#max_person_languages)
- [`metadata_person::MAX_PERSON_WORK_IDS`](metadata_person.md#max_person_work_ids)
- [`network_grant::NetworkGrant`](network_grant.md#networkgrant)
- [`network_grant::SettingGrantState`](network_grant.md#settinggrantstate)
- [`network_grant::SettingNetworkGrant`](network_grant.md#settingnetworkgrant)
- [`network_grant::MAX_NETWORK_GRANT_ENTRIES`](network_grant.md#max_network_grant_entries)
- [`personal_state::any_personal_field`](personal_state.md#any_personal_field)
- [`personal_state::decode_read_personal_state_bytes`](personal_state.md#decode_read_personal_state_bytes)
- [`personal_state::decode_write_personal_state_bytes`](personal_state.md#decode_write_personal_state_bytes)
- [`personal_state::encode_read_personal_state_bytes`](personal_state.md#encode_read_personal_state_bytes)
- [`personal_state::encode_write_personal_state_bytes`](personal_state.md#encode_write_personal_state_bytes)
- [`personal_state::is_valid_personal_product_id`](personal_state.md#is_valid_personal_product_id)
- [`personal_state::is_valid_reading_day`](personal_state.md#is_valid_reading_day)
- [`personal_state::validate_read_personal_state`](personal_state.md#validate_read_personal_state)
- [`personal_state::validate_write_personal_state`](personal_state.md#validate_write_personal_state)
- [`personal_state::PersonalStateField`](personal_state.md#personalstatefield)
- [`personal_state::PersonalStateReplyError`](personal_state.md#personalstatereplyerror)
- [`personal_state::MAX_PERSONAL_OUTCOME_TEXT_BYTES`](personal_state.md#max_personal_outcome_text_bytes)
- [`personal_state::MAX_PERSONAL_PRODUCT_ID_BYTES`](personal_state.md#max_personal_product_id_bytes)
- [`personal_state::MAX_PERSONAL_STATE_BATCH`](personal_state.md#max_personal_state_batch)
- [`personal_state::MAX_PERSONAL_STORE_REF_BYTES`](personal_state.md#max_personal_store_ref_bytes)
- [`personal_state::MAX_PERSONAL_TIMELINE_MS`](personal_state.md#max_personal_timeline_ms)
- [`personal_state::MAX_PERSONAL_TITLE_IDENTIFIERS`](personal_state.md#max_personal_title_identifiers)
- [`personal_state::MAX_RATING_STEPS`](personal_state.md#max_rating_steps)
- [`personal_state::MAX_REVIEW_TEXT_BYTES`](personal_state.md#max_review_text_bytes)
- [`personal_state::MAX_REVIEW_TITLE_BYTES`](personal_state.md#max_review_title_bytes)
- [`personal_state::MAX_STAR_RATING`](personal_state.md#max_star_rating)
- [`quality_offers::decode_quality_offers_bytes`](quality_offers.md#decode_quality_offers_bytes)
- [`quality_offers::encode_quality_offers_bytes`](quality_offers.md#encode_quality_offers_bytes)
- [`quality_offers::validate_quality_offers`](quality_offers.md#validate_quality_offers)
- [`quality_offers::OfferField`](quality_offers.md#offerfield)
- [`quality_offers::QualityOffersError`](quality_offers.md#qualityofferserror)
- [`quality_offers::MAX_OFFER_BITRATE_KBPS`](quality_offers.md#max_offer_bitrate_kbps)
- [`quality_offers::MAX_OFFER_CHANNELS`](quality_offers.md#max_offer_channels)
- [`quality_offers::MAX_OFFER_SAMPLE_RATE_HZ`](quality_offers.md#max_offer_sample_rate_hz)
- [`rpc_types::ExtensibleConfig`](../bookclerk_plugin_abi_wire/extensible_config.md#extensibleconfig)
- [`rpc_types::JSON_MEDIA_TYPE`](../bookclerk_plugin_abi_wire/extensible_config.md#json_media_type)
- [`scan_page::decode_scan_page_bytes`](scan_page.md#decode_scan_page_bytes)
- [`scan_page::encode_scan_page_bytes`](scan_page.md#encode_scan_page_bytes)
- [`scan_page::validate_refreshed_credentials`](scan_page.md#validate_refreshed_credentials)
- [`scan_page::validate_scan_page`](scan_page.md#validate_scan_page)
- [`scan_page::ScanPageError`](scan_page.md#scanpageerror)
- [`scan_page::RESERVED_JSON_KEY_PREFIX`](scan_page.md#reserved_json_key_prefix)
- [`settings_schema::is_valid_setting_key`](settings_schema.md#is_valid_setting_key)
- [`settings_schema::EffectiveConfig`](settings_schema.md#effectiveconfig)
- [`settings_schema::SettingKind`](settings_schema.md#settingkind)
- [`settings_schema::SettingNetwork`](settings_schema.md#settingnetwork)
- [`settings_schema::SettingSpec`](settings_schema.md#settingspec)
- [`settings_schema::SettingValueSpec`](settings_schema.md#settingvaluespec)
- [`settings_schema::SettingsSchema`](settings_schema.md#settingsschema)
- [`settings_schema::GENERATED_SECRET_BYTES`](settings_schema.md#generated_secret_bytes)
- [`settings_schema::MAX_SETTINGS`](settings_schema.md#max_settings)
- [`settings_schema::MAX_SETTING_STRING_BYTES`](settings_schema.md#max_setting_string_bytes)
- [`settings_schema::MAX_TABLE_COLUMNS`](settings_schema.md#max_table_columns)
- [`settings_schema::MAX_TABLE_ROWS`](settings_schema.md#max_table_rows)
- [`settings_schema::SETTINGS_SCHEMA_VERSION`](settings_schema.md#settings_schema_version)
- [`wanted_titles::decode_wanted_titles_bytes`](wanted_titles.md#decode_wanted_titles_bytes)
- [`wanted_titles::encode_wanted_titles_bytes`](wanted_titles.md#encode_wanted_titles_bytes)
- [`wanted_titles::validate_wanted_titles`](wanted_titles.md#validate_wanted_titles)
- [`wanted_titles::WantedField`](wanted_titles.md#wantedfield)
- [`wanted_titles::WantedTitlesError`](wanted_titles.md#wantedtitleserror)
- [`wanted_titles::MAX_WANTED_TITLES`](wanted_titles.md#max_wanted_titles)
- [`wanted_titles::MAX_WANTED_TITLE_AUTHORS`](wanted_titles.md#max_wanted_title_authors)
- [`wanted_titles::MAX_WANTED_TITLE_AUTHOR_BYTES`](wanted_titles.md#max_wanted_title_author_bytes)
- [`wanted_titles::MAX_WANTED_TITLE_BYTES`](wanted_titles.md#max_wanted_title_bytes)
- [`generated::*`](../bookclerk_plugin_abi_wire/generated.md)
- [`kind::OutputLocalContextDto`](kind.md#outputlocalcontextdto)

## Modules

- [`activity`](activity.md): Sans-IO checks for the `ACTIVITY` and `PATRONS` bindings.
- [`ai`](ai.md): The checks the host runs on model listings, model runs and their replies.
- [`backup_ops`](backup_ops.md): Host-facing backup/restore primitives (Send + Sync).
- [`bucket`](bucket.md): Keys of a bucket binding (`[[buckets]]`), checked before the host touches storage.
- [`db`](db.md): Database-adapter binding payloads (host connect params + public adapter config).
- [`library`](library.md): Sans-IO checks for the `LIBRARY` and `DISCOVER` bindings.
- [`db_stream`](db_stream.md): Streamed execute replies (`executeStreamed`).
- [`db_stream_pipe`](db_stream_pipe.md): Incremental streamed execute replies.
- [`entity_listing`](entity_listing.md): Validation of one `ContentSource.listSeries` / `listContributor` reply before the host pools its books or stores the entity's profile.
- [`event_read`](event_read.md): Validation of one `EventPublisher.read` request and its opaque cursor.
- [`feed`](feed.md): Validation of `ContentSource.listFeeds` and `readFeed` replies before the host stores a storefront's feeds or their entries.
- [`fetch_format`](fetch_format.md): The host's rules for naming a streamed file's format from what the guest sent.
- [`fetch_resume`](fetch_resume.md): The host's rules for appending a guest's streamed bytes to a file it kept from an earlier attempt.
- [`fetch_stream`](fetch_stream.md): Streamed `fetchTitle` results: each fetched file travels as metadata plus a lazy `ByteSource` body, which the host drains into its own work folder.
- [`host_values`](host_values.md): Read-only host values a guest sees at `open`: `HOST_ENV` (`Bindings.hostEnv`) and `HOST_FILES` (`Bindings.hostFiles`).
- [`kind`](kind.md): Output-plugin configuration DTOs carried as `application/json` inside `crate::ExtensibleConfig` (`Bindings.config` for the `storage` entrypoint).
- [`listening_history`](listening_history.md): What the host takes from a `RemoteLibrary.listeningSessions` reply.
- [`media`](media.md): The media a plugin declares it works with, and the checks the host runs against that declaration.
- [`metadata_editions`](metadata_editions.md): Validation of `MetadataProvider.editions` replies before the host records a work or its editions from them.
- [`metadata_files`](metadata_files.md): The checks the host runs on what a `metadataFiles` plugin returns and on what it sends one.
- [`metadata_passages`](metadata_passages.md): Validation of `MetadataProvider.passages` replies before the host embeds a passage into a work's narrative vector.
- [`metadata_person`](metadata_person.md): Validation of `MetadataProvider.person` replies before the host keeps a biography or picture of an author or narrator.
- [`methods`](methods/README.md): Role capability method names (camelCase on the wire).
- [`metrics_datasets`](metrics_datasets.md): Custom metrics datasets: the limits on a `[[metrics.datasets]]` binding's data points and the checks that apply them.
- [`network_grant`](network_grant.md): The network grant a guest sees at `open` (`Bindings.network`).
- [`notifications`](notifications.md): The checks the host runs on notification requests and replies.
- [`observability`](observability.md): Checks on what an `observabilityDestination` handler answers.
- [`origin`](origin.md): Sans-IO checks for the `ORIGIN` binding and the `ingress` entrypoint.
- [`package_version`](package_version.md): `plugin.toml` `version` as a semantic version.
- [`personal_state`](personal_state.md): Validation of `ContentSource.readPersonalState` and `writePersonalState` replies before the host merges an account holder's own state (listening position, finished flag, ratings, review) from a storefront.
- [`provision`](provision.md): The checks the host runs on what a plugin's guided setup returns.
- [`quality_offers`](quality_offers.md): Validation of one `ContentSource.qualityOffers` reply before the host compares it with the files it holds.
- [`scan_page`](scan_page.md): Validation of one `ContentSource.scan` page before the host writes it.
- [`settings_schema`](settings_schema.md): Operator-facing plugin settings schema (`[[settings]]` in `plugin.toml`).
- [`sign_in`](sign_in.md): Sans-IO rules for the browser sign-in the host serves on the library's own origin (`SignInOffer`, `ContentSource.loginRequest`).
- [`sockets`](sockets.md): Sans-IO checks for host-brokered sockets (`Bindings.sockets`).
- [`source_ids`](source_ids.md): Labels of the ids a plugin reports for sources without a scheme of their own (`IdentifierScheme::SourceEdition` and `SourceWork`, whose values are `label:value`).
- [`tail`](tail.md): Tail items: the body of an `ObservabilityDestination.tail` batch.
- [`wanted_titles`](wanted_titles.md): Validation of `ContentSource.listWantedTitles` replies before the host turns an account holder's want-to-read list into wishes.
- [`webhooks`](webhooks.md): Sans-IO checks for host-served inbound webhooks (`Bindings.webhooks`).

## Traits

### HostAdapterDatabaseSession

```rust
pub trait HostAdapterDatabaseSession {
    fn execute<'life0, 'async_trait>(
        &'life0 self,
        request: AdapterExecuteRequest,
    ) -> Pin<Box<dyn Future<Output = Result<ExecuteReply>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Host-only view of an open adapter session.

#### HostAdapterDatabaseSession::execute

```rust
fn execute<'life0, 'async_trait>(
    &'life0 self,
    request: AdapterExecuteRequest,
) -> Pin<Box<dyn Future<Output = Result<ExecuteReply>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Typed atomic execute on this host-private session.

Implemented by: `HostAdapterDatabaseSessionClient`

### Activity

```rust
pub trait Activity {
    fn list<'life0, 'async_trait>(
        &'life0 self,
        query: ActivityQuery,
    ) -> Pin<Box<dyn Future<Output = Result<ActivityPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn change<'life0, 'async_trait>(
        &'life0 self,
        edit: ActivityEdit,
    ) -> Pin<Box<dyn Future<Output = Result<ActivityChanged>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

What patrons do with books, granted on [`Bindings::activity`](#bindings).

The host answers a call only when the operator approved its scope
([`crate::activity::ActivityArea`](activity.md#activityarea) names them), and makes a change as the
patron it names would: within what that patron may see, and with the
event for it published with the plugin as its origin.

#### Activity::list

```rust
fn list<'life0, 'async_trait>(
    &'life0 self,
    query: ActivityQuery,
) -> Pin<Box<dyn Future<Output = Result<ActivityPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Looks up entries of one kind. Without the kind's `.identity` scope the
entries name nobody, and a query for one patron is `forbidden`.

#### Activity::change

```rust
fn change<'life0, 'async_trait>(
    &'life0 self,
    edit: ActivityEdit,
) -> Pin<Box<dyn Future<Output = Result<ActivityChanged>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Makes one change for one patron. Repeating a change is safe: it
answers `unchanged` and publishes nothing.

Implemented by: `ActivityClient`

### AdapterDatabaseSession

```rust
pub trait AdapterDatabaseSession {
    fn capabilities<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<DbCapabilities>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn bootstrap<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<DbBootstrap>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn execute<'life0, 'async_trait>(
        &'life0 self,
        request: AdapterExecuteRequest,
    ) -> Pin<Box<dyn Future<Output = Result<ExecuteReply>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn execute_streamed<'life0, 'async_trait>(
        &'life0 self,
        request: AdapterExecuteRequest,
    ) -> Pin<Box<dyn Future<Output = Result<ExecuteStream>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn close<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn export_identity<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<DbIdentityHighWater>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn import_identity<'life0, 'life1, 'async_trait>(
        &'life0 self,
        _rows: &'life1 [DbIdentityHighWater],
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn list_user_relations<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<String>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn prepare_unit_restore<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn drop_user_relations<'life0, 'life1, 'async_trait>(
        &'life0 self,
        _names: &'life1 [String],
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn assert_restore_constraints<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn open_read_view<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<DbUnitHandle>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn open_staged_unit<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<DbUnitHandle>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn execute_on_handle<'life0, 'life1, 'async_trait>(
        &'life0 self,
        handle: &'life1 str,
        request: AdapterExecuteRequest,
    ) -> Pin<Box<dyn Future<Output = Result<ExecuteReply>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn export_handle_identity<'life0, 'life1, 'async_trait>(
        &'life0 self,
        handle: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<DbIdentityHighWater>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn import_handle_identity<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        handle: &'life1 str,
        rows: &'life2 [DbIdentityHighWater],
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
    fn assert_handle_constraints<'life0, 'life1, 'async_trait>(
        &'life0 self,
        handle: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn commit_staged_unit<'life0, 'life1, 'async_trait>(
        &'life0 self,
        handle: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<StagedUnitCommit>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn close_handle<'life0, 'life1, 'async_trait>(
        &'life0 self,
        handle: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn subscribe<'life0, 'life1, 'async_trait>(
        &'life0 self,
        channels: &'life1 [SubscriptionChannel],
    ) -> Pin<Box<dyn Future<Output = Result<DbSubscriptionId>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn await_notifications<'life0, 'life1, 'async_trait>(
        &'life0 self,
        subscription: &'life1 DbSubscriptionId,
        wait_ms: u32,
    ) -> Pin<Box<dyn Future<Output = Result<DbNotifications>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn unsubscribe<'life0, 'life1, 'async_trait>(
        &'life0 self,
        subscription: &'life1 DbSubscriptionId,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn open_snapshot<'life0, 'async_trait>(
        &'life0 self,
        options: SnapshotOptions,
    ) -> Pin<Box<dyn Future<Output = Result<DbUnitHandle>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn begin_transaction<'life0, 'async_trait>(
        &'life0 self,
        options: TransactionOptions,
    ) -> Pin<Box<dyn Future<Output = Result<DbUnitHandle>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn commit_transaction<'life0, 'life1, 'async_trait>(
        &'life0 self,
        handle: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn rollback_transaction<'life0, 'life1, 'async_trait>(
        &'life0 self,
        handle: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
}
```

Host ↔ database adapter session (`capabilities` + typed `execute`).

#### AdapterDatabaseSession::capabilities

```rust
fn capabilities<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<DbCapabilities>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Typed SQL-contract advertisement.

#### AdapterDatabaseSession::bootstrap

```rust
fn bootstrap<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<DbBootstrap>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Bootstrap-only SeaORM proxy metadata for the open session.

#### AdapterDatabaseSession::execute

```rust
fn execute<'life0, 'async_trait>(
    &'life0 self,
    request: AdapterExecuteRequest,
) -> Pin<Box<dyn Future<Output = Result<ExecuteReply>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Typed atomic batch (`execute`). Canonical SQL plus required 1:1 proofs.

#### AdapterDatabaseSession::execute_streamed

```rust
fn execute_streamed<'life0, 'async_trait>(
    &'life0 self,
    request: AdapterExecuteRequest,
) -> Pin<Box<dyn Future<Output = Result<ExecuteStream>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

`execute` whose reply is framed and counted against the streamed
budget (`maxStreamedResultBytes` / `maxStreamedResultRows`) instead
of the inline caps. One transaction, one snapshot.

##### Errors

The default fails with `unsupported`; adapters that advertise a
streamed budget answer with the framed reply.

#### AdapterDatabaseSession::close

```rust
fn close<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Close the session.

#### AdapterDatabaseSession::export_identity

```rust
fn export_identity<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<Vec<DbIdentityHighWater>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Identity high-water from adapter catalogs.

#### AdapterDatabaseSession::import_identity

```rust
fn import_identity<'life0, 'life1, 'async_trait>(
    &'life0 self,
    _rows: &'life1 [DbIdentityHighWater],
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Restore identity high-water into adapter catalogs.

#### AdapterDatabaseSession::list_user_relations

```rust
fn list_user_relations<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<Vec<String>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

User-visible relation names (excludes engine catalogs).

#### AdapterDatabaseSession::prepare_unit_restore

```rust
fn prepare_unit_restore<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Prepare an open restore transaction (deferred FK checks).

#### AdapterDatabaseSession::drop_user_relations

```rust
fn drop_user_relations<'life0, 'life1, 'async_trait>(
    &'life0 self,
    _names: &'life1 [String],
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Drop named user relations (adapter-owned CASCADE / identity companions).

#### AdapterDatabaseSession::assert_restore_constraints

```rust
fn assert_restore_constraints<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Fail closed when the restore transaction still has FK violations.

#### AdapterDatabaseSession::open_read_view

```rust
fn open_read_view<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<DbUnitHandle>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Opens one consistent, read-only view of this unit for backup capture.

Every read through [`Self::execute_on_handle`](#adapterdatabasesessionexecute_on_handle) and
[`Self::export_handle_identity`](#adapterdatabasesessionexport_handle_identity) sees the same point in time. The
adapter realizes it its own way (a read transaction, an exported
copy); the host never holds a transaction across calls.

##### Errors

The default fails with `unsupported`; adapters that advertise
`consistentBackupRead` implement it.

#### AdapterDatabaseSession::open_staged_unit

```rust
fn open_staged_unit<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<DbUnitHandle>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Opens a fresh, empty staging unit beside the live one for restore.

Writes through [`Self::execute_on_handle`](#adapterdatabasesessionexecute_on_handle) land only in the staging
unit until [`Self::commit_staged_unit`](#adapterdatabasesessioncommit_staged_unit); the live unit is untouched.

##### Errors

The default fails with `unsupported`; adapters that advertise
`atomicUnitRestore` implement it.

#### AdapterDatabaseSession::execute_on_handle

```rust
fn execute_on_handle<'life0, 'life1, 'async_trait>(
    &'life0 self,
    handle: &'life1 str,
    request: AdapterExecuteRequest,
) -> Pin<Box<dyn Future<Output = Result<ExecuteReply>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Runs one atomic batch on a read view (reads only) or a staged unit.

##### Errors

`not_found` for an unknown handle, `invalid_params` for a write on a
read view; the default fails with `unsupported`.

#### AdapterDatabaseSession::export_handle_identity

```rust
fn export_handle_identity<'life0, 'life1, 'async_trait>(
    &'life0 self,
    handle: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<Vec<DbIdentityHighWater>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Identity high-water marks as the handle sees them.

##### Errors

`not_found` for an unknown handle; the default fails with
`unsupported`.

#### AdapterDatabaseSession::import_handle_identity

```rust
fn import_handle_identity<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    handle: &'life1 str,
    rows: &'life2 [DbIdentityHighWater],
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Applies identity high-water marks to a staged unit.

##### Errors

`not_found` for an unknown handle; the default fails with
`unsupported`.

#### AdapterDatabaseSession::assert_handle_constraints

```rust
fn assert_handle_constraints<'life0, 'life1, 'async_trait>(
    &'life0 self,
    handle: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Fails unless every constraint of the staged unit holds.

##### Errors

`conflict` when a constraint is violated, `not_found` for an unknown
handle; the default fails with `unsupported`.

#### AdapterDatabaseSession::commit_staged_unit

```rust
fn commit_staged_unit<'life0, 'life1, 'async_trait>(
    &'life0 self,
    handle: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<StagedUnitCommit>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Atomically makes the staged unit the live unit and closes the handle.

Afterwards either the whole restored unit is live or the old one
still is.

##### Errors

Fails when the swap cannot be made; the live unit is then unchanged.
The default fails with `unsupported`.

#### AdapterDatabaseSession::close_handle

```rust
fn close_handle<'life0, 'life1, 'async_trait>(
    &'life0 self,
    handle: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Releases a read view, a snapshot or a transaction (rolling it back),
or discards an uncommitted staged unit.

Unknown or already-closed handles are success.

##### Errors

Fails when the adapter cannot release the handle's resources.

#### AdapterDatabaseSession::subscribe

```rust
fn subscribe<'life0, 'life1, 'async_trait>(
    &'life0 self,
    channels: &'life1 [SubscriptionChannel],
) -> Pin<Box<dyn Future<Output = Result<DbSubscriptionId>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Starts listening for commit hints on `channels` of this unit.

Answers once the listener is active, so a subscriber that reads the
database afterwards misses no commit that follows its read
([`crate::db_notify`](../bookclerk_plugin_abi_sql/db_notify.md)).

##### Errors

The default fails with `unsupported`; adapters that advertise
`nativeSubscriptions` implement it.

#### AdapterDatabaseSession::await_notifications

```rust
fn await_notifications<'life0, 'life1, 'async_trait>(
    &'life0 self,
    subscription: &'life1 DbSubscriptionId,
    wait_ms: u32,
) -> Pin<Box<dyn Future<Output = Result<DbNotifications>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Waits up to `wait_ms` (at most `maxNotificationWaitMs`) for hints on
`subscription`, answering at once when some are pending.

##### Errors

`not_found` for an unknown subscription; the default fails with
`unsupported`.

#### AdapterDatabaseSession::unsubscribe

```rust
fn unsubscribe<'life0, 'life1, 'async_trait>(
    &'life0 self,
    subscription: &'life1 DbSubscriptionId,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Stops a subscription. Unknown or already-stopped ids are success.

##### Errors

Fails when the adapter cannot release the subscription.

#### AdapterDatabaseSession::open_snapshot

```rust
fn open_snapshot<'life0, 'async_trait>(
    &'life0 self,
    options: SnapshotOptions,
) -> Pin<Box<dyn Future<Output = Result<DbUnitHandle>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Opens a read-only snapshot fixed at one point in time before this
returns; batches on it through [`Self::execute_on_handle`](#adapterdatabasesessionexecute_on_handle) see that
point, and anything but a `SELECT` is refused. The adapter closes it
when its lifetime passes.

##### Arguments

* `options` - Requested lifetime (clamped to `maxSnapshotMillis`).

##### Errors

`unavailable` when the session or adapter handle budget stays full;
the default fails with `unsupported` (adapters that advertise
`maxSnapshotMillis` implement it).

#### AdapterDatabaseSession::begin_transaction

```rust
fn begin_transaction<'life0, 'async_trait>(
    &'life0 self,
    options: TransactionOptions,
) -> Pin<Box<dyn Future<Output = Result<DbUnitHandle>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Begins a serializable read-write transaction pinned to one
connection. Batches through [`Self::execute_on_handle`](#adapterdatabasesessionexecute_on_handle) run in order
inside it; nothing is visible to others until
[`Self::commit_transaction`](#adapterdatabasesessioncommit_transaction). Past its lifetime, if commit was not
yet sent, the adapter cancels running work, rolls back and refuses
further calls; a commit sent before the lifetime ended may finish
after it, so elapsed time alone does not prove a rollback.

##### Arguments

* `options` - Requested lifetime (clamped to `maxTransactionMillis`)
  and a label for logs.

##### Errors

`unavailable` or `deadline_exceeded` when no connection or writer
frees up within the lifetime; the default fails with `unsupported`
(adapters that advertise `maxTransactionMillis` implement it).

#### AdapterDatabaseSession::commit_transaction

```rust
fn commit_transaction<'life0, 'life1, 'async_trait>(
    &'life0 self,
    handle: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Commits a transaction and closes its handle.

##### Errors

`outcome_unknown` when the commit was sent without a confirmation
(also when the reply never arrives or its error carries no ABI error
code); `transaction_aborted` for a retryable confirmed rollback
(serialization failure, deadlock, busy); any other ABI error code is
a confirmed rollback of this commit. A
handle the adapter no longer holds answers `not_found`, which never
resolves an earlier `outcome_unknown` for it: the caller reconciles
that from its receipt. The default fails with `unsupported`.

#### AdapterDatabaseSession::rollback_transaction

```rust
fn rollback_transaction<'life0, 'life1, 'async_trait>(
    &'life0 self,
    handle: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Rolls a transaction back and closes its handle. An unknown, expired
or already-closed transaction is success.

##### Errors

Fails when the adapter cannot confirm the rollback; it then never
reuses the connection while the transaction may be open (it closes
it, or keeps SQLite's single writer held). The default fails with
`unsupported`.

### AiModels

```rust
pub trait AiModels {
    fn health<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn models<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<AiModelList>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn run<'life0, 'async_trait>(
        &'life0 self,
        _params: AiRunParams,
    ) -> Pin<Box<dyn Future<Output = Result<AiRunOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`ai` entrypoint: serves models to the host and, through the `AI`
binding, to every plugin with the grant.

The host checks the listing ([`crate::ai::check_models`](ai.md#check_models)), each run
before it reaches the plugin
([`crate::ai::check_entrypoint_run_params`](ai.md#check_entrypoint_run_params)) and each reply
([`crate::ai::check_run_output`](ai.md#check_run_output)). Outputs are comparable only while
the model's revision stays the same, so a plugin changes the revision
whenever weights, tokenizer or loaded language packs change.

#### AiModels::health

```rust
fn health<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Liveness / readiness probe: model files present and loadable.

#### AiModels::models

```rust
fn models<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<AiModelList>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Lists the models this plugin serves now. Cheap: it must not load a
model.

#### AiModels::run

```rust
fn run<'life0, 'async_trait>(
    &'life0 self,
    _params: AiRunParams,
) -> Pin<Box<dyn Future<Output = Result<AiRunOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Runs the plugin's model `params.model` on `params.input`.
`not_found` for a model it does not serve, `invalid_params` for an
input of another task.

Implemented by: `AiModelsClient`

### AiRunner

```rust
pub trait AiRunner {
    fn run<'life0, 'async_trait>(
        &'life0 self,
        params: AiRunParams,
    ) -> Pin<Box<dyn Future<Output = Result<AiRunOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`AI` binding: runs a model served by a deployed model plugin
([`Bindings::ai`](#bindings)).

The host routes the run to the plugin that serves the named model, or
to the model the library chose when the name is a task alias
(`@library/text-embeddings`). The caller must hold a grant for the
model's task. Each run has a deadline and counts against the calling
plugin's budget; work over many items belongs in a job.

#### AiRunner::run

```rust
fn run<'life0, 'async_trait>(
    &'life0 self,
    params: AiRunParams,
) -> Pin<Box<dyn Future<Output = Result<AiRunOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Runs `params.model` on `params.input`. `not_found` when nothing
deployed serves the model, `forbidden` without the grant for its
task, `rate_limited` over budget, `unavailable` when the model
plugin cannot answer in time.

Implemented by: `AiRunnerClient`

### Cancellation

```rust
pub trait Cancellation {
    fn poll<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<bool>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Transport cancellation. SDKs project this into a locally created
`AbortSignal` (AbortSignal is not a serializable Workers RPC value).

#### Cancellation::poll

```rust
fn poll<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<bool>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Returns true when the host has cancelled this invocation.

Transport or capability failures must surface as `Err`. Callers must
fail closed (abort the invocation) rather than treating a failed poll as
"not cancelled".

Implemented by: `NeverCancel`

### ContentSource

```rust
pub trait ContentSource {
    fn login<'life0, 'async_trait>(
        &'life0 self,
        _params: LoginParams,
    ) -> Pin<Box<dyn Future<Output = Result<LoginResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn scan<'life0, 'async_trait>(
        &'life0 self,
        _params: ScanParams,
    ) -> Pin<Box<dyn Future<Output = Result<ScanPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn fetch_title<'life0, 'async_trait>(
        &'life0 self,
        _params: FetchTitleParams,
    ) -> Pin<Box<dyn Future<Output = Result<PlainFetch>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn list_accounts<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<SourceAccount>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn login_start<'life0, 'async_trait>(
        &'life0 self,
        _params: LoginParams,
    ) -> Pin<Box<dyn Future<Output = Result<LoginStartResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn login_complete<'life0, 'async_trait>(
        &'life0 self,
        _params: LoginCompleteParams,
    ) -> Pin<Box<dyn Future<Output = Result<LoginResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn login_request<'life0, 'async_trait>(
        &'life0 self,
        _params: SignInRequest,
    ) -> Pin<Box<dyn Future<Output = Result<SignInResponse>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn search_catalog<'life0, 'async_trait>(
        &'life0 self,
        _params: SearchCatalogParams,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<CatalogHit>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn expand_candidates<'life0, 'async_trait>(
        &'life0 self,
        _params: ExpandCandidatesParams,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<CatalogHit>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn purchase_hint<'life0, 'async_trait>(
        &'life0 self,
        _params: PurchaseHintParams,
    ) -> Pin<Box<dyn Future<Output = Result<Option<PurchaseHint>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn purchase_hint_result<'life0, 'async_trait>(
        &'life0 self,
        params: PurchaseHintParams,
    ) -> Pin<Box<dyn Future<Output = Result<PurchaseHintResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn purchase_hints_results<'life0, 'async_trait>(
        &'life0 self,
        params: PurchaseHintsParams,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<PurchaseHintResult>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn list_deals<'life0, 'async_trait>(
        &'life0 self,
        _params: ListDealsParams,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<CatalogHit>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn catalog_detail<'life0, 'async_trait>(
        &'life0 self,
        _params: CatalogDetailParams,
    ) -> Pin<Box<dyn Future<Output = Result<Option<CatalogHit>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn list_series<'life0, 'async_trait>(
        &'life0 self,
        _params: ListSeriesParams,
    ) -> Pin<Box<dyn Future<Output = Result<EntityListing>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn list_contributor<'life0, 'async_trait>(
        &'life0 self,
        _params: ListContributorParams,
    ) -> Pin<Box<dyn Future<Output = Result<EntityListing>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn list_feeds<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<FeedList>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn read_feed<'life0, 'async_trait>(
        &'life0 self,
        _params: ReadFeedParams,
    ) -> Pin<Box<dyn Future<Output = Result<FeedPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn read_personal_state<'life0, 'async_trait>(
        &'life0 self,
        _params: ReadPersonalStateParams,
    ) -> Pin<Box<dyn Future<Output = Result<ReadPersonalStateResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn write_personal_state<'life0, 'async_trait>(
        &'life0 self,
        _params: WritePersonalStateParams,
    ) -> Pin<Box<dyn Future<Output = Result<WritePersonalStateResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn list_wanted_titles<'life0, 'async_trait>(
        &'life0 self,
        _params: ListWantedTitlesParams,
    ) -> Pin<Box<dyn Future<Output = Result<WantedTitles>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn quality_offers<'life0, 'async_trait>(
        &'life0 self,
        _params: QualityOffersParams,
    ) -> Pin<Box<dyn Future<Output = Result<QualityOffersResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn refresh_credentials<'life0, 'async_trait>(
        &'life0 self,
        _params: RefreshCredentialsParams,
    ) -> Pin<Box<dyn Future<Output = Result<RefreshCredentialsResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn revoke_account<'life0, 'async_trait>(
        &'life0 self,
        _params: RevokeAccountParams,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn health<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn diagnose<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<String>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Storefront content source (not byte [`Source`](#source)).

Every method takes and returns the typed Cap'n Proto payload structs from
[`crate::generated`](../bookclerk_plugin_abi_wire/generated.md); absent methods return
`PluginError::unsupported`.

#### ContentSource::login

```rust
fn login<'life0, 'async_trait>(
    &'life0 self,
    _params: LoginParams,
) -> Pin<Box<dyn Future<Output = Result<LoginResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Password or one-shot OAuth login. The host seals
`LoginResult::credentials` into `encrypted_secrets`.

#### ContentSource::scan

```rust
fn scan<'life0, 'async_trait>(
    &'life0 self,
    _params: ScanParams,
) -> Pin<Box<dyn Future<Output = Result<ScanPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

One page of one account's library scan pass; the host upserts
`ScanPage::books` and drives the pass by `next_cursor`.

#### ContentSource::fetch_title

```rust
fn fetch_title<'life0, 'async_trait>(
    &'life0 self,
    _params: FetchTitleParams,
) -> Pin<Box<dyn Future<Output = Result<PlainFetch>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Fetch one title into `params.cache_dir` and return plain media paths.

#### ContentSource::list_accounts

```rust
fn list_accounts<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<Vec<SourceAccount>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Accounts the guest knows about.

#### ContentSource::login_start

```rust
fn login_start<'life0, 'async_trait>(
    &'life0 self,
    _params: LoginParams,
) -> Pin<Box<dyn Future<Output = Result<LoginStartResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Begin an interactive OAuth login.

#### ContentSource::login_complete

```rust
fn login_complete<'life0, 'async_trait>(
    &'life0 self,
    _params: LoginCompleteParams,
) -> Pin<Box<dyn Future<Output = Result<LoginResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Finish an interactive OAuth login started by [`Self::login_start`](#contentsourcelogin_start).

#### ContentSource::login_request

```rust
fn login_request<'life0, 'async_trait>(
    &'life0 self,
    _params: SignInRequest,
) -> Pin<Box<dyn Future<Output = Result<SignInResponse>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Answers one browser request of a sign-in started by
[`Self::login_start`](#contentsourcelogin_start). The host serves
`crate::SignInOffer::path` on the library's own origin and forwards
every request under it here, in the manner of a Workers `fetch`
handler.

##### Errors

The default answers `unsupported`; the host then answers the browser
`502`.

#### ContentSource::search_catalog

```rust
fn search_catalog<'life0, 'async_trait>(
    &'life0 self,
    _params: SearchCatalogParams,
) -> Pin<Box<dyn Future<Output = Result<Vec<CatalogHit>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Free-text storefront catalog search.

#### ContentSource::expand_candidates

```rust
fn expand_candidates<'life0, 'async_trait>(
    &'life0 self,
    _params: ExpandCandidatesParams,
) -> Pin<Box<dyn Future<Output = Result<Vec<CatalogHit>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Related-title expansion from a seed title.

A store that declares `CatalogCapabilities.related_listing` answers a
seed naming only one of its own product ids (no title, people or
series) with that product's related list and nothing else; the
host's catalog fill sends such seeds for the books the library holds
or wishes for.

#### ContentSource::purchase_hint

```rust
fn purchase_hint<'life0, 'async_trait>(
    &'life0 self,
    _params: PurchaseHintParams,
) -> Pin<Box<dyn Future<Output = Result<Option<PurchaseHint>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Purchase link / price hint; `Ok(None)` when the title is unknown.

#### ContentSource::purchase_hint_result

```rust
fn purchase_hint_result<'life0, 'async_trait>(
    &'life0 self,
    params: PurchaseHintParams,
) -> Pin<Box<dyn Future<Output = Result<PurchaseHintResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

[`Self::purchase_hint`](#contentsourcepurchase_hint) with the priced records a title search
matched (`PurchaseHintResult.records`), for a host that asked with
`lookup = title`, and with `PurchaseHintResult.incomplete` for a
lookup the store did not answer.

The default wraps [`Self::purchase_hint`](#contentsourcepurchase_hint) and returns no records, so
the host falls back to the bare hint. A guest that can tell its
search results apart (identifiers, credits, kinds) overrides this.

#### ContentSource::purchase_hints_results

```rust
fn purchase_hints_results<'life0, 'async_trait>(
    &'life0 self,
    params: PurchaseHintsParams,
) -> Pin<Box<dyn Future<Output = Result<Vec<PurchaseHintResult>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Purchase links / price hints for several titles in one call, one
answer per query in order, each as [`Self::purchase_hint_result`](#contentsourcepurchase_hint_result)
gives it.

The default asks [`Self::purchase_hint_result`](#contentsourcepurchase_hint_result) for each query,
[`PURCHASE_HINTS_CONCURRENCY`](#purchase_hints_concurrency) at a time, queries that already name
a product id first (one lookup each) and title searches after, and
stops at the first error. It starts no lookup once
[`PURCHASE_HINTS_BUDGET`](#purchase_hints_budget) has passed and answers [`untried_result`](#untried_result)
for the rest, so the host's batch gets what the store managed and
asks for the others again. A guest whose backend prices many products
per request overrides this to make one request, and marks the titles
it did not finish the same way. A `rate_limited` error applies to the
whole batch.

#### ContentSource::list_deals

```rust
fn list_deals<'life0, 'async_trait>(
    &'life0 self,
    _params: ListDealsParams,
) -> Pin<Box<dyn Future<Output = Result<Vec<CatalogHit>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Current storefront deals.

#### ContentSource::catalog_detail

```rust
fn catalog_detail<'life0, 'async_trait>(
    &'life0 self,
    _params: CatalogDetailParams,
) -> Pin<Box<dyn Future<Output = Result<Option<CatalogHit>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Full catalog record for one product; `Ok(None)` when unknown.

#### ContentSource::list_series

```rust
fn list_series<'life0, 'async_trait>(
    &'life0 self,
    _params: ListSeriesParams,
) -> Pin<Box<dyn Future<Output = Result<EntityListing>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

One page of the books of a series, by the store's own series id, with
the store's text for the series. The host asks only when the guest
declares `CatalogCapabilities.series_listing`.

##### Errors

The default answers `unsupported`.

#### ContentSource::list_contributor

```rust
fn list_contributor<'life0, 'async_trait>(
    &'life0 self,
    _params: ListContributorParams,
) -> Pin<Box<dyn Future<Output = Result<EntityListing>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

One page of the books of a contributor, by the store's own id for
them, with the store's biography and photo. The host asks only when
the guest declares `CatalogCapabilities.contributor_listing`.

##### Errors

The default answers `unsupported`.

#### ContentSource::list_feeds

```rust
fn list_feeds<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<FeedList>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

The feeds this install offers, given its settings: ranked lists of
books the host shows as Discover shelves. The host asks only when the
guest declares `CatalogCapabilities.feeds`.

##### Errors

The default answers `unsupported`.

#### ContentSource::read_feed

```rust
fn read_feed<'life0, 'async_trait>(
    &'life0 self,
    _params: ReadFeedParams,
) -> Pin<Box<dyn Future<Output = Result<FeedPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

One page of one feed named by [`Self::list_feeds`](#contentsourcelist_feeds), in list order.
The host asks only when the guest declares `CatalogCapabilities.feeds`.

##### Errors

The default answers `unsupported`; an unknown `feed_id` answers
`not_found`.

#### ContentSource::read_personal_state

```rust
fn read_personal_state<'life0, 'async_trait>(
    &'life0 self,
    _params: ReadPersonalStateParams,
) -> Pin<Box<dyn Future<Output = Result<ReadPersonalStateResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

The account holder's own state on the store (listening position,
finished flag, ratings, review) for `params.product_ids`, or every
title that changed since `params.sync_token` when the list is empty.
It must not download, license or change anything; the host asks only
when the guest declares `CatalogCapabilities.personal_reads`. An
entry without a position says the store has none and may get
Bookclerk's: leave a title that could not be looked up out.

##### Errors

The default answers `unsupported`.

#### ContentSource::write_personal_state

```rust
fn write_personal_state<'life0, 'async_trait>(
    &'life0 self,
    _params: WritePersonalStateParams,
) -> Pin<Box<dyn Future<Output = Result<WritePersonalStateResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Save the account holder's own state on the store, one outcome per
change. The host sends only fields the guest declares in
`CatalogCapabilities.personal_writes`.

A store that throttles or refuses the sign-in part-way answers the
outcomes it has with `stop_code` (and `stop_message`,
`stop_retry_after_ms`): the host keeps them and, after
`rate_limited`, sends the other changes again.

##### Errors

The default answers `unsupported`; a failure of the whole call (bad
sign-in, store down) before any change was answered is an error, a
refusal of one title is its outcome.

#### ContentSource::list_wanted_titles

```rust
fn list_wanted_titles<'life0, 'async_trait>(
    &'life0 self,
    _params: ListWantedTitlesParams,
) -> Pin<Box<dyn Future<Output = Result<WantedTitles>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

One page of the titles the account holder wants to read. The host
keeps the list and that patron's wishlist the same,
and asks only when the guest declares
`CatalogCapabilities.wanted_titles`. Every page must be of one list:
a title missing from all of them reads as no longer wanted.

##### Errors

The default answers `unsupported`.

#### ContentSource::quality_offers

```rust
fn quality_offers<'life0, 'async_trait>(
    &'life0 self,
    _params: QualityOffersParams,
) -> Pin<Box<dyn Future<Output = Result<QualityOffersResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

The audio quality `params.account_id` would download for each title
today, one answer per title id in order. It must not license or
download anything; the host asks only when the guest declares
`CatalogCapabilities.quality_offers`.

##### Errors

The default answers `unsupported`; a store's own error fails the
whole batch.

#### ContentSource::refresh_credentials

```rust
fn refresh_credentials<'life0, 'async_trait>(
    &'life0 self,
    _params: RefreshCredentialsParams,
) -> Pin<Box<dyn Future<Output = Result<RefreshCredentialsResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Refreshes `params.account_id`'s sign-in when its access token
expires within `params.refresh_within_ms`, and says until when the
token it now holds is good. The install that keeps a single-keeper
account calls this ahead of expiry; it must not download or license.

##### Errors

The default answers `unsupported`; the host then refreshes the
account only as a side effect of its other calls.

#### ContentSource::revoke_account

```rust
fn revoke_account<'life0, 'async_trait>(
    &'life0 self,
    _params: RevokeAccountParams,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Undo store-side state for one account before the host deletes its
stored credentials, such as deregistering the device registered at
login.

The default does nothing, which is right for stores that keep no
per-login state.

##### Errors

Returns an error when the store rejects the sign-out. The host logs it
and revokes the account anyway.

#### ContentSource::health

```rust
fn health<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Storefront health.

#### ContentSource::diagnose

```rust
fn diagnose<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<Vec<String>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Operator-facing diagnostic lines.

Implemented by: `ContentSourceClient`

### Database

```rust
pub trait Database {
    fn open_session<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<Box<dyn AdapterDatabaseSession>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn drop_unit<'life0, 'life1, 'async_trait>(
        &'life0 self,
        _unit_ref: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn host_session(&self) -> Option<Box<dyn HostAdapterDatabaseSession>>;
}
```

Database factory. Sessions cannot survive suspension.

#### Database::open_session

```rust
fn open_session<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<Box<dyn AdapterDatabaseSession>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Opens an invocation-scoped adapter session.

#### Database::drop_unit

```rust
fn drop_unit<'life0, 'life1, 'async_trait>(
    &'life0 self,
    _unit_ref: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Physically deletes one provisioned binding unit.

`unit_ref` is the adapter-native identity recorded in
`plugin_databases` (SQLite file path, PostgreSQL database name, D1
database name, or a third-party instance id). Missing units are
success so the host can remove the registry row. The default is
unsupported: adapters that cannot prove deletion must fail closed.

#### Database::host_session

```rust
fn host_session(&self) -> Option<Box<dyn HostAdapterDatabaseSession>>
```

Host-private view of the adapter connection (the envelope execute).

First-party adapters override this. The default advertises no host
machinery; hosts then fall back to the public typed `execute` plane.

Implemented by: `DatabaseClient`

### Destination

```rust
pub trait Destination {
    fn head<'life0, 'life1, 'async_trait>(
        &'life0 self,
        key: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<Option<ObjectMetadata>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn list<'life0, 'async_trait>(
        &'life0 self,
        options: ListOptions,
    ) -> Pin<Box<dyn Future<Output = Result<ListPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn get<'life0, 'life1, 'async_trait>(
        &'life0 self,
        key: &'life1 str,
        range: Option<ByteRange>,
    ) -> Pin<Box<dyn Future<Output = Result<ReadResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn put<'life0, 'life1, 'async_trait>(
        &'life0 self,
        key: &'life1 str,
        body: Pin<Box<dyn AsyncRead + Send>>,
        options: WriteOptions,
    ) -> Pin<Box<dyn Future<Output = Result<PutResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn copy<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        from: &'life1 str,
        to: &'life2 str,
    ) -> Pin<Box<dyn Future<Output = Result<CopyResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
    fn delete<'life0, 'life1, 'async_trait>(
        &'life0 self,
        key: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn delete_if_match<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        _key: &'life1 str,
        _etag: &'life2 str,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
    fn commit<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        _key: &'life1 str,
        _commit_token: &'life2 str,
    ) -> Pin<Box<dyn Future<Output = Result<PutResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
    fn abort_stage<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        _key: &'life1 str,
        _commit_token: &'life2 str,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
    fn move_object<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        _from: &'life1 str,
        _to: &'life2 str,
        _options: MoveOptions,
    ) -> Pin<Box<dyn Future<Output = Result<MoveResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
    fn move_many<'life0, 'async_trait>(
        &'life0 self,
        _request: MoveManyRequest,
    ) -> Pin<Box<dyn Future<Output = Result<MoveManyPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn delete_many<'life0, 'async_trait>(
        &'life0 self,
        _keys: Vec<String>,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<KeyOutcome>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn head_many<'life0, 'async_trait>(
        &'life0 self,
        _keys: Vec<String>,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<Option<ObjectMetadata>>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn changes<'life0, 'async_trait>(
        &'life0 self,
        _request: ChangesRequest,
    ) -> Pin<Box<dyn Future<Output = Result<ChangesPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn translate_keys<'life0, 'async_trait>(
        &'life0 self,
        _keys: Vec<String>,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<String>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Destination capability (storage).

Cap'n Proto stubs are `!Send`; call these traits from a `LocalSet`.

#### Destination::head

```rust
fn head<'life0, 'life1, 'async_trait>(
    &'life0 self,
    key: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<Option<ObjectMetadata>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Metadata without a body; `Ok(None)` when the key is missing.

#### Destination::list

```rust
fn list<'life0, 'async_trait>(
    &'life0 self,
    options: ListOptions,
) -> Pin<Box<dyn Future<Output = Result<ListPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

One page of keys under `options.prefix`.

#### Destination::get

```rust
fn get<'life0, 'life1, 'async_trait>(
    &'life0 self,
    key: &'life1 str,
    range: Option<ByteRange>,
) -> Pin<Box<dyn Future<Output = Result<ReadResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Streamed read. The body is a transferred stream, not a scalar.

#### Destination::put

```rust
fn put<'life0, 'life1, 'async_trait>(
    &'life0 self,
    key: &'life1 str,
    body: Pin<Box<dyn AsyncRead + Send>>,
    options: WriteOptions,
) -> Pin<Box<dyn Future<Output = Result<PutResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Streamed write. `body` ownership is transferred to the destination.

When [`WriteOptions::stage_only`](#writeoptions) is true, bytes stream into
destination-managed temporary/multipart storage and are not published
until [`Self::commit`](#destinationcommit). Hosts, adapters, brokers, and guests must not
spool the complete object locally.

#### Destination::copy

```rust
fn copy<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    from: &'life1 str,
    to: &'life2 str,
) -> Pin<Box<dyn Future<Output = Result<CopyResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Server-side copy when the backend supports it.

#### Destination::delete

```rust
fn delete<'life0, 'life1, 'async_trait>(
    &'life0 self,
    key: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Delete a key (no-op if missing).

#### Destination::delete_if_match

```rust
fn delete_if_match<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    _key: &'life1 str,
    _etag: &'life2 str,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Remove only the object identified by this key and nonempty ETag.
An unsupported guest must fail before issuing any delete.

#### Destination::commit

```rust
fn commit<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    _key: &'life1 str,
    _commit_token: &'life2 str,
) -> Pin<Box<dyn Future<Output = Result<PutResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Finalize a destination-side staged object using `commit_token`.

#### Destination::abort_stage

```rust
fn abort_stage<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    _key: &'life1 str,
    _commit_token: &'life2 str,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Abort a destination-side staged object.

#### Destination::move_object

```rust
fn move_object<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    _from: &'life1 str,
    _to: &'life2 str,
    _options: MoveOptions,
) -> Pin<Box<dyn Future<Output = Result<MoveResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Move one object (`storage.move`). Repeating a finished move succeeds
with [`crate::MoveResult::already_moved`](#moveresult).

#### Destination::move_many

```rust
fn move_many<'life0, 'async_trait>(
    &'life0 self,
    _request: MoveManyRequest,
) -> Pin<Box<dyn Future<Output = Result<MoveManyPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Move a set of objects or a whole prefix (`storage.moveMany`), one
page per call. Safe to repeat.

#### Destination::delete_many

```rust
fn delete_many<'life0, 'async_trait>(
    &'life0 self,
    _keys: Vec<String>,
) -> Pin<Box<dyn Future<Output = Result<Vec<KeyOutcome>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Remove up to [`crate::MAX_BATCH_KEYS`](#max_batch_keys) objects (`storage.deleteMany`),
one outcome per key in order. A missing key succeeds.

#### Destination::head_many

```rust
fn head_many<'life0, 'async_trait>(
    &'life0 self,
    _keys: Vec<String>,
) -> Pin<Box<dyn Future<Output = Result<Vec<Option<ObjectMetadata>>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Probe up to [`crate::MAX_BATCH_KEYS`](#max_batch_keys) objects (`storage.headMany`),
one entry per key in order; `None` when the key is missing.

#### Destination::changes

```rust
fn changes<'life0, 'async_trait>(
    &'life0 self,
    _request: ChangesRequest,
) -> Pin<Box<dyn Future<Output = Result<ChangesPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Keys changed since a cursor (`storage.changes`).

#### Destination::translate_keys

```rust
fn translate_keys<'life0, 'async_trait>(
    &'life0 self,
    _keys: Vec<String>,
) -> Pin<Box<dyn Future<Output = Result<Vec<String>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Translate up to [`crate::MAX_BATCH_KEYS`](#max_batch_keys) host keys into the keys
this destination stores them under (`storage.translateKeys`), one
per host key in order. The same host key must always translate to
the same key.

Implemented by: `DestinationClient`

### Discover

```rust
pub trait Discover {
    fn search<'life0, 'async_trait>(
        &'life0 self,
        params: StoreSearch,
    ) -> Pin<Box<dyn Future<Output = Result<StoreBookPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn shelves<'life0, 'async_trait>(
        &'life0 self,
        patron_id: String,
    ) -> Pin<Box<dyn Future<Output = Result<ShelfList>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn shelf<'life0, 'async_trait>(
        &'life0 self,
        params: ShelfQuery,
    ) -> Pin<Box<dyn Future<Output = Result<StoreBookPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn matches<'life0, 'async_trait>(
        &'life0 self,
        params: MatchQuery,
    ) -> Pin<Box<dyn Future<Output = Result<BookMatches>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Books in the stores and a patron's recommendations, granted on
[`Bindings::discover`](#bindings). Only [`Self::matches`](#discovermatches) answers prices, to a patron
who may see them.

#### Discover::search

```rust
fn search<'life0, 'async_trait>(
    &'life0 self,
    params: StoreSearch,
) -> Pin<Box<dyn Future<Output = Result<StoreBookPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Searches the stores. Needs `discover.search:read`.

#### Discover::shelves

```rust
fn shelves<'life0, 'async_trait>(
    &'life0 self,
    patron_id: String,
) -> Pin<Box<dyn Future<Output = Result<ShelfList>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

The shelves recommended to a patron. Needs `discover.shelves:read`.

#### Discover::shelf

```rust
fn shelf<'life0, 'async_trait>(
    &'life0 self,
    params: ShelfQuery,
) -> Pin<Box<dyn Future<Output = Result<StoreBookPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

The books on one of them. Needs `discover.shelves:read`.

#### Discover::matches

```rust
fn matches<'life0, 'async_trait>(
    &'life0 self,
    params: MatchQuery,
) -> Pin<Box<dyn Future<Output = Result<BookMatches>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

How well books go with a patron's taste, and whether they have them.
Needs `discover.matches:read`.

Implemented by: `DiscoverClient`

### EventConsumer

```rust
pub trait EventConsumer {
    fn event<'life0, 'async_trait>(
        &'life0 self,
        batch: Vec<DomainEvent>,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<EventResult>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`[[events.consumers]]` handler ([`Entrypoints::event_consumer`](#entrypoints)).

Delivery is at-least-once; consume idempotently on
[`DomainEvent::deduplication_key`](#domainevent).

#### EventConsumer::event

```rust
fn event<'life0, 'async_trait>(
    &'life0 self,
    batch: Vec<DomainEvent>,
) -> Pin<Box<dyn Future<Output = Result<Vec<EventResult>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Handles one ordered batch and returns exactly one [`EventResult`](#eventresult) per
input event, in order. A short reply is a host-side error: the
missing tail is redelivered.

Implemented by: `EventConsumerClient`

### EventPublisher

```rust
pub trait EventPublisher {
    fn publish<'life0, 'async_trait>(
        &'life0 self,
        event: PluginEvent,
    ) -> Pin<Box<dyn Future<Output = Result<PublishOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn read<'life0, 'async_trait>(
        &'life0 self,
        request: EventReadRequest,
    ) -> Pin<Box<dyn Future<Output = Result<EventReadPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`EVENTS` binding: host-served outbox publisher ([`Bindings::events`](#bindings)).

#### EventPublisher::publish

```rust
fn publish<'life0, 'async_trait>(
    &'life0 self,
    event: PluginEvent,
) -> Pin<Box<dyn Future<Output = Result<PublishOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Appends `event` to the host outbox. The host stamps `source` (this
plugin id) and the invocation account; `event_type` must be listed in
`[[events.producers]]`.

#### EventPublisher::read

```rust
fn read<'life0, 'async_trait>(
    &'life0 self,
    request: EventReadRequest,
) -> Pin<Box<dyn Future<Output = Result<EventReadPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Reads one page of past outbox events the instance subscribes to,
oldest first, so a plugin can catch up after a gap.

Only types the instance's consented `[[events.consumers]]` rows
subscribe to come back, through the same schema-version and filter
match as delivery, and only back to `[events].retention_days`.

##### Errors

The default refuses with `unsupported`; the host publisher validates
the request with [`crate::validate_event_read_request`](event_read.md#validate_event_read_request).

Implemented by: `EventPublisherClient`

### GuestDatabase

```rust
pub trait GuestDatabase {
    fn execute<'life0, 'async_trait>(
        &'life0 self,
        request: ExecuteRequest,
    ) -> Pin<Box<dyn Future<Output = Result<ExecuteReply>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn close<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn limits<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<DbCapabilities>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn execute_streamed<'life0, 'async_trait>(
        &'life0 self,
        request: ExecuteRequest,
    ) -> Pin<Box<dyn Future<Output = Result<ExecuteStream>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Host-granted SQL transport for job plugin authors (no `capabilities`).

#### GuestDatabase::execute

```rust
fn execute<'life0, 'async_trait>(
    &'life0 self,
    request: ExecuteRequest,
) -> Pin<Box<dyn Future<Output = Result<ExecuteReply>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Host-mediated typed batch (`execute`).

#### GuestDatabase::close

```rust
fn close<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Close the grant.

#### GuestDatabase::limits

```rust
fn limits<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<DbCapabilities>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Negotiated limits of this session (`DbCapabilities`), so a guest can
size requests and reads before sending.

##### Errors

Hosts answer with the adapter's advertisement; the default fails with
`unsupported` for sessions that predate the method.

#### GuestDatabase::execute_streamed

```rust
fn execute_streamed<'life0, 'async_trait>(
    &'life0 self,
    request: ExecuteRequest,
) -> Pin<Box<dyn Future<Output = Result<ExecuteStream>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

`execute` whose reply is framed and counted against the session's
streamed budget, so a result past the inline caps still arrives whole.

##### Errors

The default fails with `unsupported` for sessions that predate the
method or advertise no streamed budget.

### Ingress

```rust
pub trait Ingress {
    fn start<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<IngressStarted>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn health<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<IngressHealth>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn stop<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`ingress` entrypoint: a public address provider (a relay, or a dynamic
DNS name). The library runs at most one at a time.

#### Ingress::start

```rust
fn start<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<IngressStarted>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Brings the public address up and answers the origin it serves.

#### Ingress::health

```rust
fn health<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<IngressHealth>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Whether the public address is serving now.

#### Ingress::stop

```rust
fn stop<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Takes the public address down; stopping a stopped one is not an
error.

Implemented by: `IngressClient`

### JobRunner

```rust
pub trait JobRunner {
    fn job<'life0, 'async_trait>(
        &'life0 self,
        controller: JobController,
    ) -> Pin<Box<dyn Future<Output = Result<JobOutcome>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`[triggers] jobs` handler ([`Entrypoints::job_runner`](#entrypoints)).

#### JobRunner::job

```rust
fn job<'life0, 'async_trait>(
    &'life0 self,
    controller: JobController,
) -> Pin<Box<dyn Future<Output = Result<JobOutcome>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Runs `controller.invocation` using the granted capabilities until
completion, suspension, or cancellation.

Implemented by: `JobRunnerClient`, `StreamCopyHandler`

### KvNamespace

```rust
pub trait KvNamespace {
    fn get<'life0, 'async_trait>(
        &'life0 self,
        key: String,
    ) -> Pin<Box<dyn Future<Output = Result<KvGetOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn put<'life0, 'async_trait>(
        &'life0 self,
        key: String,
        value: Vec<u8>,
        options: KvPutOptions,
    ) -> Pin<Box<dyn Future<Output = Result<KvPutOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn delete<'life0, 'async_trait>(
        &'life0 self,
        key: String,
    ) -> Pin<Box<dyn Future<Output = Result<KvDeleteOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn list<'life0, 'async_trait>(
        &'life0 self,
        options: KvListOptions,
    ) -> Pin<Box<dyn Future<Output = Result<KvListOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Durable key/value namespace: Workers `KVNamespace`-shaped binding the host
serves from the library database, scoped to the plugin and the namespace a
`[[kv_namespaces]]` row names. Values live in the library, so an instance
moved to another host reads its own keys.

#### KvNamespace::get

```rust
fn get<'life0, 'async_trait>(
    &'life0 self,
    key: String,
) -> Pin<Box<dyn Future<Output = Result<KvGetOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Reads one key; `found = false` when absent or expired.

#### KvNamespace::put

```rust
fn put<'life0, 'async_trait>(
    &'life0 self,
    key: String,
    value: Vec<u8>,
    options: KvPutOptions,
) -> Pin<Box<dyn Future<Output = Result<KvPutOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Writes one key, replacing any previous value and metadata.

#### KvNamespace::delete

```rust
fn delete<'life0, 'async_trait>(
    &'life0 self,
    key: String,
) -> Pin<Box<dyn Future<Output = Result<KvDeleteOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Deletes one key; a missing key is not an error.

#### KvNamespace::list

```rust
fn list<'life0, 'async_trait>(
    &'life0 self,
    options: KvListOptions,
) -> Pin<Box<dyn Future<Output = Result<KvListOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Lists keys in lexical order, one page at a time.

Implemented by: `KvNamespaceClient`

### Library

```rust
pub trait Library {
    fn search<'life0, 'async_trait>(
        &'life0 self,
        params: BookSearch,
    ) -> Pin<Box<dyn Future<Output = Result<BookPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn get<'life0, 'async_trait>(
        &'life0 self,
        params: BookLookup,
    ) -> Pin<Box<dyn Future<Output = Result<LibraryBook>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn names<'life0, 'async_trait>(
        &'life0 self,
        params: NameQuery,
    ) -> Pin<Box<dyn Future<Output = Result<NamePage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn downloads<'life0, 'async_trait>(
        &'life0 self,
        params: DownloadQuery,
    ) -> Pin<Box<dyn Future<Output = Result<DownloadPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn request_download<'life0, 'async_trait>(
        &'life0 self,
        params: DownloadAsk,
    ) -> Pin<Box<dyn Future<Output = Result<DownloadAsked>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn holdings<'life0, 'async_trait>(
        &'life0 self,
        params: HoldingQuery,
    ) -> Pin<Box<dyn Future<Output = Result<HoldingPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn fingerprints<'life0, 'async_trait>(
        &'life0 self,
        params: FingerprintQuery,
    ) -> Pin<Box<dyn Future<Output = Result<FingerprintPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn fingerprint<'life0, 'async_trait>(
        &'life0 self,
        params: FingerprintRead,
    ) -> Pin<Box<dyn Future<Output = Result<FingerprintBytes>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn listings<'life0, 'async_trait>(
        &'life0 self,
        params: ListingQuery,
    ) -> Pin<Box<dyn Future<Output = Result<ListingPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

The books the library knows, granted on [`Bindings::library`](#bindings).

Each call needs the scope of its own part of the library
([`crate::library::LibraryArea`](library.md#libraryarea) names them). A lookup for one patron
answers what that patron may see.

#### Library::search

```rust
fn search<'life0, 'async_trait>(
    &'life0 self,
    params: BookSearch,
) -> Pin<Box<dyn Future<Output = Result<BookPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Finds books by words, or walks all of them. Needs
`library.books:read`.

#### Library::get

```rust
fn get<'life0, 'async_trait>(
    &'life0 self,
    params: BookLookup,
) -> Pin<Box<dyn Future<Output = Result<LibraryBook>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

One book with its editions, series and people. Needs
`library.books:read`.

#### Library::names

```rust
fn names<'life0, 'async_trait>(
    &'life0 self,
    params: NameQuery,
) -> Pin<Box<dyn Future<Output = Result<NamePage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

The series, authors or narrators of the library's books. Needs
`library.books:read`.

#### Library::downloads

```rust
fn downloads<'life0, 'async_trait>(
    &'life0 self,
    params: DownloadQuery,
) -> Pin<Box<dyn Future<Output = Result<DownloadPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

How far downloads are. Needs `library.downloads:read`.

#### Library::request_download

```rust
fn request_download<'life0, 'async_trait>(
    &'life0 self,
    params: DownloadAsk,
) -> Pin<Box<dyn Future<Output = Result<DownloadAsked>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Asks for a download of a book an account holds. Needs
`library.downloads:write`.

#### Library::holdings

```rust
fn holdings<'life0, 'async_trait>(
    &'life0 self,
    params: HoldingQuery,
) -> Pin<Box<dyn Future<Output = Result<HoldingPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Who has which editions. Without `library.holdings.identity:read` the
entries name nobody. Needs `library.holdings:read`.

#### Library::fingerprints

```rust
fn fingerprints<'life0, 'async_trait>(
    &'life0 self,
    params: FingerprintQuery,
) -> Pin<Box<dyn Future<Output = Result<FingerprintPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

The stored copies whose every audio file has a fingerprint. Needs
`library.fingerprints:read`.

#### Library::fingerprint

```rust
fn fingerprint<'life0, 'async_trait>(
    &'life0 self,
    params: FingerprintRead,
) -> Pin<Box<dyn Future<Output = Result<FingerprintBytes>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

One fingerprint's bytes, a stretch at a time. Needs
`library.fingerprints:read`.

#### Library::listings

```rust
fn listings<'life0, 'async_trait>(
    &'life0 self,
    params: ListingQuery,
) -> Pin<Box<dyn Future<Output = Result<ListingPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

What the stores say about the editions the library's store accounts
hold. Needs `library.listings:read`.

Implemented by: `LibraryClient`

### MediaDownloader

```rust
pub trait MediaDownloader {
    fn health<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn download_media<'life0, 'async_trait>(
        &'life0 self,
        _params: MediaDownloadParams,
        _sink: Box<dyn Destination>,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<DownloadResult>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`mediaDownload` entrypoint: downloads cover images on the host's behalf.

The fetcher only transports bytes. Each body goes into `sink` under its
index in `params.urls` (`"0"`, `"1"`, ...), and the host sniffs, decodes and
re-encodes it before anything stores or serves it.

#### MediaDownloader::health

```rust
fn health<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Liveness / readiness probe.

#### MediaDownloader::download_media

```rust
fn download_media<'life0, 'async_trait>(
    &'life0 self,
    _params: MediaDownloadParams,
    _sink: Box<dyn Destination>,
) -> Pin<Box<dyn Future<Output = Result<Vec<DownloadResult>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Fetches every URL in `params.urls` and puts each body into `sink` under
its index. Returns one [`DownloadResult`](../bookclerk_plugin_abi_wire/generated.md#downloadresult) per URL, in request order; a URL
that failed carries `error` and `stored = false` rather than failing the
whole call.

Implemented by: `MediaDownloaderClient`

### MetadataFiles

```rust
pub trait MetadataFiles {
    fn health<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn parse<'life0, 'async_trait>(
        &'life0 self,
        _params: MetadataFileParseParams,
    ) -> Pin<Box<dyn Future<Output = Result<MetadataFileParsed>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn render<'life0, 'async_trait>(
        &'life0 self,
        _params: MetadataFileRenderParams,
    ) -> Pin<Box<dyn Future<Output = Result<MetadataFileRendered>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`metadataFiles` entrypoint: converts metadata files (sidecars) next to an
edition's media to and from [`crate::MetadataFileRecord`](../bookclerk_plugin_abi_wire/generated.md#metadatafilerecord)s.

The plugin only converts bytes; the host reads and writes every file and
checks every record it returns (see [`crate::metadata_files`](metadata_files.md)). Methods a
plugin does not serve keep the default, which returns typed
`unsupported`.

#### MetadataFiles::health

```rust
fn health<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Liveness / readiness probe.

#### MetadataFiles::parse

```rust
fn parse<'life0, 'async_trait>(
    &'life0 self,
    _params: MetadataFileParseParams,
) -> Pin<Box<dyn Future<Output = Result<MetadataFileParsed>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

What the file in `params.bytes` says, read as `params.dialect`. A file
the dialect cannot read is an `invalid_params` error.

#### MetadataFiles::render

```rust
fn render<'life0, 'async_trait>(
    &'life0 self,
    _params: MetadataFileRenderParams,
) -> Pin<Box<dyn Future<Output = Result<MetadataFileRendered>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

`params.existing` with the fields in `params.fields` set to the
record's values, everything else kept.

Implemented by: `MetadataFilesClient`

### MetadataProvider

```rust
pub trait MetadataProvider {
    fn health<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn lookup<'life0, 'async_trait>(
        &'life0 self,
        _params: MetadataLookupParams,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<MetadataRecord>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn search<'life0, 'async_trait>(
        &'life0 self,
        _params: MetadataSearchParams,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<MetadataRecord>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn chapters<'life0, 'async_trait>(
        &'life0 self,
        _params: MetadataChaptersParams,
    ) -> Pin<Box<dyn Future<Output = Result<MetadataChapters>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn editions<'life0, 'async_trait>(
        &'life0 self,
        _params: MetadataEditionsParams,
    ) -> Pin<Box<dyn Future<Output = Result<MetadataEditions>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn passages<'life0, 'async_trait>(
        &'life0 self,
        _params: MetadataPassagesParams,
    ) -> Pin<Box<dyn Future<Output = Result<MetadataPassages>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn person<'life0, 'async_trait>(
        &'life0 self,
        _params: MetadataPersonParams,
    ) -> Pin<Box<dyn Future<Output = Result<MetadataPerson>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`metadata` entrypoint: bibliographic lookups against a public catalog.

A provider describes the editions it finds as [`MetadataRecord`](../bookclerk_plugin_abi_wire/generated.md#metadatarecord)s; the host
decides identity. Methods a provider does not serve keep the default,
which returns typed `unsupported`.

#### MetadataProvider::health

```rust
fn health<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Liveness / readiness probe.

#### MetadataProvider::lookup

```rust
fn lookup<'life0, 'async_trait>(
    &'life0 self,
    _params: MetadataLookupParams,
) -> Pin<Box<dyn Future<Output = Result<Vec<MetadataRecord>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Records for the editions `params.identifiers` name, in relevance order.

#### MetadataProvider::search

```rust
fn search<'life0, 'async_trait>(
    &'life0 self,
    _params: MetadataSearchParams,
) -> Pin<Box<dyn Future<Output = Result<Vec<MetadataRecord>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Records matching `params.title` (and `params.author` when set), in
relevance order.

#### MetadataProvider::chapters

```rust
fn chapters<'life0, 'async_trait>(
    &'life0 self,
    _params: MetadataChaptersParams,
) -> Pin<Box<dyn Future<Output = Result<MetadataChapters>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Chapter layout of the edition `params.identifiers` name; `found` is
false when the provider has none.

#### MetadataProvider::editions

```rust
fn editions<'life0, 'async_trait>(
    &'life0 self,
    _params: MetadataEditionsParams,
) -> Pin<Box<dyn Future<Output = Result<MetadataEditions>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

For each identifier in `params`, the work it belongs to and that
work's other editions, so the host can place a print or ebook ISBN
under a work and find the work's audio editions.

##### Errors

The default answers `unsupported`; the host then treats the provider
as knowing no editions.

#### MetadataProvider::passages

```rust
fn passages<'life0, 'async_trait>(
    &'life0 self,
    _params: MetadataPassagesParams,
) -> Pin<Box<dyn Future<Output = Result<MetadataPassages>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Free-licensed text about the work `params.identifiers` name, such as
an encyclopedia article's plot summary, in the asked languages. The
host embeds it into the work's narrative vector and keeps the text
with its title, source URL, revision and licence.

##### Errors

The default answers `unsupported`; the host then asks no further.

#### MetadataProvider::person

```rust
fn person<'life0, 'async_trait>(
    &'life0 self,
    _params: MetadataPersonParams,
) -> Pin<Box<dyn Future<Output = Result<MetadataPerson>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Biographies and pictures of the author or narrator `params` names,
found by the person's own ids or through their works, each with the
source and licence its credit line needs.

##### Errors

The default answers `unsupported`; the host then treats the provider
as knowing no people.

Implemented by: `MetadataProviderClient`

### MetricsDataset

```rust
pub trait MetricsDataset {
    fn write_data_points<'life0, 'async_trait>(
        &'life0 self,
        points: Vec<DataPoint>,
    ) -> Pin<Box<dyn Future<Output = Result<DataPointsWritten>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`[[metrics.datasets]]` binding: writes custom metrics data points
([`Bindings::metrics_datasets`](#bindings)).

The call, its limits and its sampling are Workers Analytics Engine's
`writeDataPoint`; see [`crate::metrics_datasets`](metrics_datasets.md). The host aggregates
kept points into OTLP metrics named `<dataset>.<double name>`.

#### MetricsDataset::write_data_points

```rust
fn write_data_points<'life0, 'async_trait>(
    &'life0 self,
    points: Vec<DataPoint>,
) -> Pin<Box<dyn Future<Output = Result<DataPointsWritten>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Writes `points`, in order. A point past a per-point limit refuses
the call (`invalid_params`) and writes none; points past the
invocation's limit refuse it with `limit_exceeded`. Sampling never
refuses a point.

Implemented by: `MetricsDatasetClient`

### NotificationRaiser

```rust
pub trait NotificationRaiser {
    fn raise<'life0, 'async_trait>(
        &'life0 self,
        params: NotifyRaiseParams,
    ) -> Pin<Box<dyn Future<Output = Result<NotifyRaised>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn report<'life0, 'async_trait>(
        &'life0 self,
        params: NotifyReportParams,
    ) -> Pin<Box<dyn Future<Output = Result<NotifyReported>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`NOTIFY` binding: raises the notification types the plugin declares in
`[[notifications.types]]` and takes a notifier's delivery reports
([`Bindings::notify`](#bindings)).

The host router applies the administrators' routing rules and each
patron's preferences; the raising plugin never learns where the
notification went.

#### NotificationRaiser::raise

```rust
fn raise<'life0, 'async_trait>(
    &'life0 self,
    params: NotifyRaiseParams,
) -> Pin<Box<dyn Future<Output = Result<NotifyRaised>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Raises one notification. The type must be one the plugin declared
(without the plugin prefix the host adds); a patron-audience type
names a patron inside the invocation's account scope. Raises are
rate-limited per instance (`rate_limited`).

#### NotificationRaiser::report

```rust
fn report<'life0, 'async_trait>(
    &'life0 self,
    params: NotifyReportParams,
) -> Pin<Box<dyn Future<Output = Result<NotifyReported>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Reports what became of messages this instance sent, as its service
told it later (a signed webhook, a status poll). Only a notifier
that lists the kind in `[notifier].delivery_reports` may call it
(`forbidden`), and only its own instance's messages match; the rest
come back in `NotifyReported::unmatched`. Rate-limited per
instance.

##### Errors

The default refuses with `unsupported`.

Implemented by: `NotificationRaiserClient`

### Notifier

```rust
pub trait Notifier {
    fn health<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn send<'life0, 'async_trait>(
        &'life0 self,
        _params: NotifySendParams,
    ) -> Pin<Box<dyn Future<Output = Result<NotifySent>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn validate_destination<'life0, 'async_trait>(
        &'life0 self,
        params: NotifyValidateParams,
    ) -> Pin<Box<dyn Future<Output = Result<NotifyValidated>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn check_deliverability<'life0, 'async_trait>(
        &'life0 self,
        _params: NotifyDeliverabilityParams,
    ) -> Pin<Box<dyn Future<Output = Result<NotifyDeliverabilityReport>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`notifier` entrypoint: delivers one host-rendered notification to one
destination.

The host decides what is worth a notification, who gets it and which
instance carries it, renders the message, and checks it
([`crate::notifications::check_send_params`](notifications.md#check_send_params)) before it reaches the
plugin. Each send is one claimed `notify.send` job, so the host owns
retries: answer `rate_limited` (with the service's `Retry-After`) or
`unavailable` to be retried; any other error fails that destination.

#### Notifier::health

```rust
fn health<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Liveness / readiness probe: credentials and reachability.

#### Notifier::send

```rust
fn send<'life0, 'async_trait>(
    &'life0 self,
    _params: NotifySendParams,
) -> Pin<Box<dyn Future<Output = Result<NotifySent>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Delivers `params.message` to `params.destination`.

#### Notifier::validate_destination

```rust
fn validate_destination<'life0, 'async_trait>(
    &'life0 self,
    params: NotifyValidateParams,
) -> Pin<Box<dyn Future<Output = Result<NotifyValidated>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Normalises and checks a patron's address document before the host
saves it; an address the plugin refuses is `invalid_params`. The
default accepts the document unchanged.

#### Notifier::check_deliverability

```rust
fn check_deliverability<'life0, 'async_trait>(
    &'life0 self,
    _params: NotifyDeliverabilityParams,
) -> Pin<Box<dyn Future<Output = Result<NotifyDeliverabilityReport>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Runs the operator's deliverability check on `params.message`: sends
it the way real messages go, asks checker services how it scores and
merges their findings into advice. Only plugins that declare
`[notifier].deliverability_check` implement it; the default is
`unsupported`.

Implemented by: `NotifierClient`

### ObservabilityDestination

```rust
pub trait ObservabilityDestination {
    fn health<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn logs<'life0, 'async_trait>(
        &'life0 self,
        _batch: ObservabilityBatch,
    ) -> Pin<Box<dyn Future<Output = Result<ObservabilityOutcome>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn traces<'life0, 'async_trait>(
        &'life0 self,
        _batch: ObservabilityBatch,
    ) -> Pin<Box<dyn Future<Output = Result<ObservabilityOutcome>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn metrics<'life0, 'async_trait>(
        &'life0 self,
        _batch: ObservabilityBatch,
    ) -> Pin<Box<dyn Future<Output = Result<ObservabilityOutcome>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn query<'life0, 'async_trait>(
        &'life0 self,
        _request: ObservabilityQuery,
    ) -> Pin<Box<dyn Future<Output = Result<ObservabilityRows>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn hot_rows<'life0, 'async_trait>(
        &'life0 self,
        _request: ObservabilityHotRequest,
    ) -> Pin<Box<dyn Future<Output = Result<ObservabilityHotReply>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn data_points<'life0, 'async_trait>(
        &'life0 self,
        _batch: ObservabilityBatch,
    ) -> Pin<Box<dyn Future<Output = Result<ObservabilityOutcome>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn tail<'life0, 'async_trait>(
        &'life0 self,
        _batch: ObservabilityBatch,
    ) -> Pin<Box<dyn Future<Output = Result<ObservabilityOutcome>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`observabilityDestination` entrypoint: sends one signal's batches to an
observability platform.

The host taps its own logs, traces and metrics after redaction, buffers
them in memory per destination and signal, and calls the handler for
each batch's signal. Each batch is one OTLP export request in the
encoding the manifest's `[observability] encoding` asked for. The host
owns retries ([`crate::observability::outcome_after_reply`](observability.md#outcome_after_reply)); a handler
the plugin does not implement answers `unsupported`, which the host
treats as a permanent failure of the batch.

#### ObservabilityDestination::health

```rust
fn health<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Liveness / readiness probe: credentials and reachability.

#### ObservabilityDestination::logs

```rust
fn logs<'life0, 'async_trait>(
    &'life0 self,
    _batch: ObservabilityBatch,
) -> Pin<Box<dyn Future<Output = Result<ObservabilityOutcome>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Sends one batch of log records.

#### ObservabilityDestination::traces

```rust
fn traces<'life0, 'async_trait>(
    &'life0 self,
    _batch: ObservabilityBatch,
) -> Pin<Box<dyn Future<Output = Result<ObservabilityOutcome>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Sends one batch of spans.

#### ObservabilityDestination::metrics

```rust
fn metrics<'life0, 'async_trait>(
    &'life0 self,
    _batch: ObservabilityBatch,
) -> Pin<Box<dyn Future<Output = Result<ObservabilityOutcome>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Sends one batch of metric data points.

#### ObservabilityDestination::query

```rust
fn query<'life0, 'async_trait>(
    &'life0 self,
    _request: ObservabilityQuery,
) -> Pin<Box<dyn Future<Output = Result<ObservabilityRows>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Answers a read-only query over what a local store keeps; a
destination that is not a store keeps this default.

#### ObservabilityDestination::hot_rows

```rust
fn hot_rows<'life0, 'async_trait>(
    &'life0 self,
    _request: ObservabilityHotRequest,
) -> Pin<Box<dyn Future<Output = Result<ObservabilityHotReply>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Hands over the rows a local store holds in memory, or writes them to
its files and answers [`ObservabilityHotReply::PagedOutFiles`](../bookclerk_plugin_abi_wire/generated.md#observabilityhotreply) when
they do not fit `request.max_bytes`; a destination that is not a store
keeps this default. An `Err` travels as
[`ObservabilityHotReply::Err`](../bookclerk_plugin_abi_wire/generated.md#observabilityhotreply).

#### ObservabilityDestination::data_points

```rust
fn data_points<'life0, 'async_trait>(
    &'life0 self,
    _batch: ObservabilityBatch,
) -> Pin<Box<dyn Future<Output = Result<ObservabilityOutcome>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Keeps one batch of plugins' custom data points as written: an OTLP
logs request in which every log record is one point
([`crate::observability::DATA_POINT_EVENT`](observability.md#data_point_event)). Only a local store
receives it; a destination that is not a store keeps this default.

#### ObservabilityDestination::tail

```rust
fn tail<'life0, 'async_trait>(
    &'life0 self,
    _batch: ObservabilityBatch,
) -> Pin<Box<dyn Future<Output = Result<ObservabilityOutcome>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Receives one batch of tail items: a JSON array in which each item is
one finished unit of work (a request, job, event delivery, pass or
plugin call) with the logs and exceptions recorded while it ran
([`crate::tail::TailItem`](tail.md#tailitem)). Only destinations the library's
`tail_consumers` name receive it; others keep this default.

Implemented by: `ObservabilityDestinationClient`

### Oidc

```rust
pub trait Oidc {
    fn clients<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<OidcClientTemplate>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn authenticate_user<'life0, 'async_trait>(
        &'life0 self,
        _params: AuthenticateUserParams,
    ) -> Pin<Box<dyn Future<Output = Result<ExternalUser>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`oidc` entrypoint: relying-party client templates and credential
verification on behalf of the host authorization server.

#### Oidc::clients

```rust
fn clients<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<Vec<OidcClientTemplate>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Plugin-provided OIDC authorization-server client templates. Empty when
the guest only verifies credentials.

#### Oidc::authenticate_user

```rust
fn authenticate_user<'life0, 'async_trait>(
    &'life0 self,
    _params: AuthenticateUserParams,
) -> Pin<Box<dyn Future<Output = Result<ExternalUser>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Verify remote credentials on behalf of the host.

Implemented by: `OidcClient`

### Origin

```rust
pub trait Origin {
    fn fetch<'life0, 'async_trait>(
        &'life0 self,
        request: CheckedOriginRequest,
        body: Option<Pin<Box<dyn AsyncRead + Send>>>,
    ) -> Pin<Box<dyn Future<Output = Result<OriginReply>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn connect<'life0, 'async_trait>(
        &'life0 self,
        request: CheckedOriginRequest,
        attachment: Vec<u8>,
    ) -> Pin<Box<dyn Future<Output = Result<OriginConnected>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

The library as a relay `ingress` plugin reaches it, granted on
[`Bindings::origin`](#bindings) (`ORIGIN` in the Workers idiom).

The host serves it and treats every request as the `tunnel` transport:
public `https`, never loopback, with the client address the plugin
reports. The guest calls it for each request its provider delivers.

#### Origin::fetch

```rust
fn fetch<'life0, 'async_trait>(
    &'life0 self,
    request: CheckedOriginRequest,
    body: Option<Pin<Box<dyn AsyncRead + Send>>>,
) -> Pin<Box<dyn Future<Output = Result<OriginReply>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Serves one request and answers once the response head is ready; the
body streams after.

##### Arguments

* `request` - The checked head ([`crate::origin::check_origin_request`](origin.md#check_origin_request)).
* `body` - The request body; `None` when the request has none.

##### Errors

`invalid_params` for a request refused before the library saw it;
`unavailable` when the library cannot serve now. Any HTTP status,
errors included, is an `Ok` answer.

#### Origin::connect

```rust
fn connect<'life0, 'async_trait>(
    &'life0 self,
    request: CheckedOriginRequest,
    attachment: Vec<u8>,
) -> Pin<Box<dyn Future<Output = Result<OriginConnected>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Opens a WebSocket to the library for one upgrade request and makes
it a socket of the plugin instance's `SOCKETS` binding.

##### Arguments

* `request` - The checked head ([`crate::origin::check_origin_connect`](origin.md#check_origin_connect)).
* `attachment` - The socket's initial attachment.

##### Returns

The open socket, or the library's answer when it did not upgrade.

##### Errors

`invalid_params` for a request refused before the library saw it;
`forbidden` when the instance has no `SOCKETS` binding;
`limit_exceeded` when it holds its most sockets; `unavailable` when
the library cannot serve now or does not carry upgrades (the default).

Implemented by: `NoOrigin`, `OriginClient`

### Patrons

```rust
pub trait Patrons {
    fn list<'life0, 'async_trait>(
        &'life0 self,
        params: PatronListParams,
    ) -> Pin<Box<dyn Future<Output = Result<PatronPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn link_url<'life0, 'async_trait>(
        &'life0 self,
        params: PatronLinkParams,
    ) -> Pin<Box<dyn Future<Output = Result<PatronLinkUrl>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn linked<'life0, 'async_trait>(
        &'life0 self,
        external_id: String,
    ) -> Pin<Box<dyn Future<Output = Result<Option<String>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn unlink<'life0, 'async_trait>(
        &'life0 self,
        external_id: String,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn redeem_code<'life0, 'async_trait>(
        &'life0 self,
        params: RedeemCodeParams,
    ) -> Pin<Box<dyn Future<Output = Result<Option<String>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

The library's patrons, granted on [`Bindings::patrons`](#bindings).

A link is made only by the patron: they open a one-time address, sign in
and confirm, so an outside account can never claim to be someone else.

#### Patrons::list

```rust
fn list<'life0, 'async_trait>(
    &'life0 self,
    params: PatronListParams,
) -> Pin<Box<dyn Future<Output = Result<PatronPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Active patrons by name. Needs `patrons:read`.

#### Patrons::link_url

```rust
fn link_url<'life0, 'async_trait>(
    &'life0 self,
    params: PatronLinkParams,
) -> Pin<Box<dyn Future<Output = Result<PatronLinkUrl>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

A one-time address that links an outside account to the patron who
opens and confirms it. Needs `patrons:write`.

#### Patrons::linked

```rust
fn linked<'life0, 'async_trait>(
    &'life0 self,
    external_id: String,
) -> Pin<Box<dyn Future<Output = Result<Option<String>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

The patron one of the plugin's outside accounts is linked to. Needs
`patrons:write`.

#### Patrons::unlink

```rust
fn unlink<'life0, 'async_trait>(
    &'life0 self,
    external_id: String,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Removes a link; removing one that does not exist succeeds. Needs
`patrons:write`.

#### Patrons::redeem_code

```rust
fn redeem_code<'life0, 'async_trait>(
    &'life0 self,
    params: RedeemCodeParams,
) -> Pin<Box<dyn Future<Output = Result<Option<String>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Uses up a link code someone made in the web app. A patron's code links
`external_id` to them and answers who they are; a library's code
answers `None`. Needs `patrons:write`.

Implemented by: `PatronsClient`

### PluginCli

```rust
pub trait PluginCli {
    fn describe<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<CliSchema>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn invoke<'life0, 'async_trait>(
        &'life0 self,
        _params: CliInvokeParams,
    ) -> Pin<Box<dyn Future<Output = Result<CliInvokeResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`cli` entrypoint: guest commands under `bookclerk plugins <id> <command>`.

#### PluginCli::describe

```rust
fn describe<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<CliSchema>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Declared CLI surface. Empty when the guest exposes no commands.

#### PluginCli::invoke

```rust
fn invoke<'life0, 'async_trait>(
    &'life0 self,
    _params: CliInvokeParams,
) -> Pin<Box<dyn Future<Output = Result<CliInvokeResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Runs one plugin CLI command.

Implemented by: `PluginCliClient`

### PluginWorker

```rust
pub trait PluginWorker: 'static {
    fn describe<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<PluginDescribe>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn open<'life0, 'async_trait>(
        &'life0 self,
        invocation: Invocation,
        bindings: Bindings,
    ) -> Pin<Box<dyn Future<Output = Result<Entrypoints>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn database_migrations<'life0, 'life1, 'async_trait>(
        &'life0 self,
        _binding: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<PluginMigration>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn shutdown<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Root `PluginWorker` capability (`describe` / `open` / `shutdown`).

`describe()` advertises typed capabilities; the verified install receipt plus the
operator grant is the host allowlist. `open()` returns the exported
[`Entrypoints`](#entrypoints) for one invocation.

#### PluginWorker::describe

```rust
fn describe<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<PluginDescribe>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Advertises identity, features, and scalar limits.

#### PluginWorker::open

```rust
fn open<'life0, 'async_trait>(
    &'life0 self,
    invocation: Invocation,
    bindings: Bindings,
) -> Pin<Box<dyn Future<Output = Result<Entrypoints>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Opens the exported entrypoints for `invocation` with the granted
`bindings`.

#### PluginWorker::database_migrations

```rust
fn database_migrations<'life0, 'life1, 'async_trait>(
    &'life0 self,
    _binding: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<Vec<PluginMigration>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Complete ordered plugin-owned migration sequence for one named binding.

Called while the host provisions `[[databases]]`, before the binding
session is handed out on [`Bindings::databases`](#bindings). Empty means the
binding has no plugin-owned migrations. `id` values are opaque
plugin-chosen identities; registration order is the forward sequence.

#### PluginWorker::shutdown

```rust
fn shutdown<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Releases guest resources.

### ProgressSink

```rust
pub trait ProgressSink {
    fn report<'life0, 'life1, 'async_trait>(
        &'life0 self,
        percent: f32,
        message: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
}
```

Progress reports for a job invocation (never carries media).

#### ProgressSink::report

```rust
fn report<'life0, 'life1, 'async_trait>(
    &'life0 self,
    percent: f32,
    message: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Reports `percent` in `0..=100` and an operator-facing `message`.

### Provisioning

```rust
pub trait Provisioning {
    fn provision<'life0, 'async_trait>(
        &'life0 self,
        request: ProvisionRequest,
    ) -> Pin<Box<dyn Future<Output = Result<Provisioned>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn deprovision<'life0, 'async_trait>(
        &'life0 self,
        request: DeprovisionRequest,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`provisioning` entrypoint: guided setup at a cloud provider.

The host opens the instance with
[`InvocationPurpose::Provision`](../bookclerk_plugin_abi_wire/generated.md#invocationpurpose):
`CONFIG` and `SECRETS` hold what is stored so far, and required settings
may be missing. The host checks what [`Provisioning::provision`](#provisioningprovision) returns
([`crate::provision::check_provisioned`](provision.md#check_provisioned)) against the manifest's
`[provisioning] outputs` and the pinned settings schema before it writes
the settings and seals the credentials. The grant is dropped after the
call; a plugin that needs a lasting credential returns one it created.

#### Provisioning::provision

```rust
fn provision<'life0, 'async_trait>(
    &'life0 self,
    request: ProvisionRequest,
) -> Pin<Box<dyn Future<Output = Result<Provisioned>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Creates what the instance needs with `request.grant`, or updates and
rotates what an earlier run created (its outputs are in `CONFIG` and
`SECRETS`). `invalid_params` for a refused choice in
`request.inputs_json`; `unauthorized` or `forbidden` when the grant
cannot do what is needed.

#### Provisioning::deprovision

```rust
fn deprovision<'life0, 'async_trait>(
    &'life0 self,
    request: DeprovisionRequest,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Removes what [`Self::provision`](#provisioningprovision) created, with `request.grant` or,
when its kind is `none`, the stored secrets. Removing what is already
gone is not an error; `unauthorized` when no usable credential is at
hand.

Implemented by: `ProvisioningClient`

### QueueConsumer

```rust
pub trait QueueConsumer {
    fn queue<'life0, 'async_trait>(
        &'life0 self,
        batch: QueueBatch,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<QueueResult>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`[[queues.consumers]]` handler ([`Entrypoints::queue_consumer`](#entrypoints)).

Delivery is at-least-once; consume idempotently on
`QueueMessage::id`.

#### QueueConsumer::queue

```rust
fn queue<'life0, 'async_trait>(
    &'life0 self,
    batch: QueueBatch,
) -> Pin<Box<dyn Future<Output = Result<Vec<QueueResult>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Handles one ordered batch from one queue and returns exactly one
[`QueueResult`](../bookclerk_plugin_abi_wire/generated.md#queueresult) per message, in order. A short
reply is a host-side error: the missing tail is redelivered.

Implemented by: `QueueConsumerClient`

### QueueProducer

```rust
pub trait QueueProducer {
    fn send<'life0, 'async_trait>(
        &'life0 self,
        message: QueueSendMessage,
    ) -> Pin<Box<dyn Future<Output = Result<QueueSendOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn send_batch<'life0, 'async_trait>(
        &'life0 self,
        messages: Vec<QueueSendMessage>,
        delay_seconds: u32,
    ) -> Pin<Box<dyn Future<Output = Result<QueueSendOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Queue producer binding: host-served send into the queue a
`[[queues.producers]]` row names ([`Bindings::queues`](#bindings)).

#### QueueProducer::send

```rust
fn send<'life0, 'async_trait>(
    &'life0 self,
    message: QueueSendMessage,
) -> Pin<Box<dyn Future<Output = Result<QueueSendOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Sends one message; the host stamps `source` and assigns the id.

#### QueueProducer::send_batch

```rust
fn send_batch<'life0, 'async_trait>(
    &'life0 self,
    messages: Vec<QueueSendMessage>,
    delay_seconds: u32,
) -> Pin<Box<dyn Future<Output = Result<QueueSendOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Sends up to `MAX_LIST_PAGE` messages in order. `delay_seconds` applies
to every message whose own delay is zero.

Implemented by: `QueueProducerClient`

### RemoteLibrary

```rust
pub trait RemoteLibrary {
    fn health<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn start<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn stop<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn diagnose<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<String>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn scan_library<'life0, 'async_trait>(
        &'life0 self,
        _params: ScanLibraryParams,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn sync_listening<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<ListeningProgress>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn poll_events<'life0, 'async_trait>(
        &'life0 self,
        _params: EventPollParams,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<ExternalUser>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn ack_events<'life0, 'async_trait>(
        &'life0 self,
        _params: EventAckParams,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn listening_sessions<'life0, 'async_trait>(
        &'life0 self,
        _params: ListeningSessionsParams,
    ) -> Pin<Box<dyn Future<Output = Result<ListeningSessionsResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`remoteLibrary` entrypoint: long-running remote-library lifecycle.

Event delivery is [`EventConsumer`](#eventconsumer); credential verification is [`Oidc`](#oidc).

#### RemoteLibrary::health

```rust
fn health<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<HealthOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Liveness.

#### RemoteLibrary::start

```rust
fn start<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Start long-running work after the host has granted bindings.

#### RemoteLibrary::stop

```rust
fn stop<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Stop long-running work.

#### RemoteLibrary::diagnose

```rust
fn diagnose<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<Vec<String>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Operator-facing diagnostic lines.

#### RemoteLibrary::scan_library

```rust
fn scan_library<'life0, 'async_trait>(
    &'life0 self,
    _params: ScanLibraryParams,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Re-sync the remote library.

#### RemoteLibrary::sync_listening

```rust
fn sync_listening<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<Vec<ListeningProgress>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Push / pull listening progress; the host upserts the rows.

#### RemoteLibrary::poll_events

```rust
fn poll_events<'life0, 'async_trait>(
    &'life0 self,
    _params: EventPollParams,
) -> Pin<Box<dyn Future<Output = Result<Vec<ExternalUser>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

External users observed and not yet acknowledged.

With `params.ack_follows` the host acknowledges every user it passes
on through [`Self::ack_events`](#remotelibraryack_events); keep returning a user until then, so
a lost reply does not lose it. Without it (a host that predates
`ackEvents`), a returned user counts as delivered.

#### RemoteLibrary::ack_events

```rust
fn ack_events<'life0, 'async_trait>(
    &'life0 self,
    _params: EventAckParams,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Acknowledges users a [`Self::poll_events`](#remotelibrarypoll_events) reply handed over; stop
returning them. The default does nothing, which suits a guest that
treats every returned user as delivered.

#### RemoteLibrary::listening_sessions

```rust
fn listening_sessions<'life0, 'async_trait>(
    &'life0 self,
    _params: ListeningSessionsParams,
) -> Pin<Box<dyn Future<Output = Result<ListeningSessionsResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

One page of the listening sessions the remote library recorded: what
is new or changed since `params.cursor`, which the host stores and
sends back. A session sent again under its id replaces the stored
one. Leave it out when the remote library keeps no sessions.

Implemented by: `RemoteLibraryClient`

### ScheduledHandler

```rust
pub trait ScheduledHandler {
    fn scheduled<'life0, 'async_trait>(
        &'life0 self,
        controller: ScheduledController,
        cancel: Box<dyn Cancellation>,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`[triggers] crons` handler ([`Entrypoints::scheduled_handler`](#entrypoints)), the
Workers `scheduled(controller)` trigger.

Each fire is delivered at least once: an error is retried with backoff,
keeping `ScheduledController::fire_id`
and `scheduled_time`, so dedupe on the fire id.

#### ScheduledHandler::scheduled

```rust
fn scheduled<'life0, 'async_trait>(
    &'life0 self,
    controller: ScheduledController,
    cancel: Box<dyn Cancellation>,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Runs one cron fire to completion.

##### Arguments

* `controller` - The fire being delivered.
* `cancel` - Host cancellation probe for this fire; it reports
  `true` once the host stops awaiting the fire (fence loss or
  operator cancel), after which side effects should stop.

Implemented by: `ScheduledHandlerClient`

### SocketHandler

```rust
pub trait SocketHandler {
    fn message<'life0, 'async_trait>(
        &'life0 self,
        _event: SocketMessage,
    ) -> Pin<Box<dyn Future<Output = Result<SocketMessageOk>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn closed<'life0, 'async_trait>(
        &'life0 self,
        _event: SocketClosed,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`[sockets]` handler: what arrives on host-brokered sockets.

#### SocketHandler::message

```rust
fn message<'life0, 'async_trait>(
    &'life0 self,
    _event: SocketMessage,
) -> Pin<Box<dyn Future<Output = Result<SocketMessageOk>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

One message arrived on an open socket.

The reply may ask the host to poll the plugin's events now
(`SocketMessageOk::poll_events`), when the message announced
something the poll hands over.

#### SocketHandler::closed

```rust
fn closed<'life0, 'async_trait>(
    &'life0 self,
    _event: SocketClosed,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

A socket closed. The default ignores it.

Implemented by: `SocketHandlerClient`

### Sockets

```rust
pub trait Sockets {
    fn connect<'life0, 'async_trait>(
        &'life0 self,
        request: SocketConnectRequest,
    ) -> Pin<Box<dyn Future<Output = Result<SocketInfo>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn send<'life0, 'async_trait>(
        &'life0 self,
        socket: String,
        frame: SocketFrame,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn close<'life0, 'async_trait>(
        &'life0 self,
        socket: String,
        code: u16,
        reason: String,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn set_attachment<'life0, 'async_trait>(
        &'life0 self,
        socket: String,
        attachment: Vec<u8>,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn list<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<SocketInfo>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn set_heartbeat<'life0, 'async_trait>(
        &'life0 self,
        socket: String,
        heartbeat: SocketHeartbeat,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Host-brokered outbound WebSockets granted on [`Bindings::sockets`](#bindings).

A broker the host runs for the plugin instance holds each socket, so a
socket outlives the invocation that opened it and stays open while the
guest sleeps. Messages arrive on [`Entrypoints::socket_handler`](#entrypoints).

#### Sockets::connect

```rust
fn connect<'life0, 'async_trait>(
    &'life0 self,
    request: SocketConnectRequest,
) -> Pin<Box<dyn Future<Output = Result<SocketInfo>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Opens a socket to `request.url`, which must be on the plugin's
network grant, and returns it once the handshake finished.

#### Sockets::send

```rust
fn send<'life0, 'async_trait>(
    &'life0 self,
    socket: String,
    frame: SocketFrame,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Sends one message on an open socket.

#### Sockets::close

```rust
fn close<'life0, 'async_trait>(
    &'life0 self,
    socket: String,
    code: u16,
    reason: String,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Closes a socket; closing an unknown or closed socket is not an error.
A zero `code` sends 1000.

#### Sockets::set_attachment

```rust
fn set_attachment<'life0, 'async_trait>(
    &'life0 self,
    socket: String,
    attachment: Vec<u8>,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Replaces the attachment the host keeps for a socket.

#### Sockets::list

```rust
fn list<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<Vec<SocketInfo>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

The instance's open sockets, oldest first.

#### Sockets::set_heartbeat

```rust
fn set_heartbeat<'life0, 'async_trait>(
    &'life0 self,
    socket: String,
    heartbeat: SocketHeartbeat,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Sets, replaces or (with a zero interval) stops the heartbeat the
broker sends on a socket while the guest sleeps.

Implemented by: `SocketsClient`

### Source

```rust
pub trait Source {
    fn open<'life0, 'life1, 'async_trait>(
        &'life0 self,
        key: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<ReadResult>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
}
```

Source capability that can open a named object as a stream.

#### Source::open

```rust
fn open<'life0, 'life1, 'async_trait>(
    &'life0 self,
    key: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<ReadResult>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Opens `key` for streamed reading.

Implemented by: `SourceClient`

### WebhookHandler

```rust
pub trait WebhookHandler {
    fn delivered<'life0, 'async_trait>(
        &'life0 self,
        _event: WebhookDelivered,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn respond<'life0, 'async_trait>(
        &'life0 self,
        _request: WebhookRequest,
    ) -> Pin<Box<dyn Future<Output = Result<WebhookResponse>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

`[[webhooks]]` handler: told when the host stored deliveries, and asked
to answer requests to a row that sets `respond`.

#### WebhookHandler::delivered

```rust
fn delivered<'life0, 'async_trait>(
    &'life0 self,
    _event: WebhookDelivered,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

The host stored deliveries for one webhook; the guest pulls them
through [`Bindings::webhooks`](#bindings). The default ignores the call, and the
plugin reads deliveries on its own schedule.

#### WebhookHandler::respond

```rust
fn respond<'life0, 'async_trait>(
    &'life0 self,
    _request: WebhookRequest,
) -> Pin<Box<dyn Future<Output = Result<WebhookResponse>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Answers one checked request to a webhook whose row sets `respond`,
before `WebhookRequest::deadline_unix_ms`. The host sends the
response to the waiting caller and stores nothing.

Implemented by: `WebhookHandlerClient`

### Webhooks

```rust
pub trait Webhooks {
    fn url<'life0, 'async_trait>(
        &'life0 self,
        name: String,
    ) -> Pin<Box<dyn Future<Output = Result<Option<String>>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn pull<'life0, 'async_trait>(
        &'life0 self,
        request: WebhookPullRequest,
    ) -> Pin<Box<dyn Future<Output = Result<WebhookPullPage>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn ack<'life0, 'async_trait>(
        &'life0 self,
        request: WebhookAckRequest,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Host-served inbound webhooks granted on [`Bindings::webhooks`](#bindings).

The host serves each `[[webhooks]]` row at a secret URL under the
library's public origin, checks and stores each request, and keeps it
until the guest acknowledges it or it expires. The methods are shaped
like a pulled queue so a feed can treat webhook deliveries and queue
messages alike.

#### Webhooks::url

```rust
fn url<'life0, 'async_trait>(
    &'life0 self,
    name: String,
) -> Pin<Box<dyn Future<Output = Result<Option<String>>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

The URL an outside service should call for webhook `name`; `None`
when the library cannot be reached from the Internet or webhooks are
turned off.

#### Webhooks::pull

```rust
fn pull<'life0, 'async_trait>(
    &'life0 self,
    request: WebhookPullRequest,
) -> Pin<Box<dyn Future<Output = Result<WebhookPullPage>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Leases up to `request.batch_size` waiting deliveries, oldest first.

#### Webhooks::ack

```rust
fn ack<'life0, 'async_trait>(
    &'life0 self,
    request: WebhookAckRequest,
) -> Pin<Box<dyn Future<Output = Result<()>> + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Deletes acknowledged deliveries and offers retried ones again.

Implemented by: `WebhooksClient`

## Structs

### GuestReceiptPersist

```rust
pub struct GuestReceiptPersist {
    pub guest_statement_len: u32,
    pub guest_request_hash: String,
}
```

Host-stamped hint for adapters to persist guest replay payload before COMMIT.

**Fields**

- `guest_statement_len`: Guest statement count inside the receipt wrap (excluding the prior-receipt select and claim stub).
- `guest_request_hash`: Guest `requestHash` compared on replay.

#### GuestReceiptPersist::is_absent

```rust
pub fn is_absent(&self) -> bool
```

True when the host did not stamp a guest-receipt finalize hint.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AdapterExecuteRequest

```rust
pub struct AdapterExecuteRequest {
    pub request: ExecuteRequest,
    pub guest_receipt: GuestReceiptPersist,
    pub proofs: Vec<ResolvedStatement>,
    pub isolation: IsolationReq,
    pub commit_notices: Vec<DbCommitNotice>,
    pub locks: Vec<TxnLockName>,
    pub skip_locked_statements: Vec<u32>,
}
```

Adapter execute payload: canonical SQL, structured proofs, optional receipt.

This is the trust boundary. Transport and adapter execution must call
[`Self::require_proofs`](#adapterexecuterequestrequire_proofs) and must not regenerate, repair, or substitute
proofs.

**Fields**

- `request`: Canonical execute payload (no proofs).
- `guest_receipt`: Host-stamped finalize hint for guest replay.
- `proofs`: One resolved proof per statement, bound to that statement's SQL.
- `isolation`: Isolation the adapter must realize.
- `commit_notices`: Wake-up hints to publish when the transaction commits
  ([`crate::db_notify`](../bookclerk_plugin_abi_sql/db_notify.md)); empty unless the session advertises
  `nativeSubscriptions`.
- `locks`: Named transaction-scoped locks taken before the first statement
  ([`crate::db_locks`](../bookclerk_plugin_abi_sql/db_locks.md)), at most
  [`crate::db_locks::MAX_TXN_LOCKS_PER_REQUEST`](../bookclerk_plugin_abi_sql/db_locks.md#max_txn_locks_per_request), none repeated.
- `skip_locked_statements`: Indexes of the statements that are skip-locked claims
  ([`crate::db_locks::claim_subquery_end`](../bookclerk_plugin_abi_sql/db_locks.md#claim_subquery_end)).

#### AdapterExecuteRequest::new

```rust
pub fn new(request: ExecuteRequest, guest_receipt: GuestReceiptPersist) -> Self
```

Builds an adapter execute request without proofs.

Prefer [`UnresolvedExecuteRequest::canonicalize`](#unresolvedexecuterequestcanonicalize) plus
[`CanonicalExecuteRequest::bind_proofs`](#canonicalexecuterequestbind_proofs). This constructor exists for
staged host assembly; [`Self::require_proofs`](#adapterexecuterequestrequire_proofs) must still succeed before
the request crosses the adapter boundary.

#### AdapterExecuteRequest::with_proofs

```rust
pub fn with_proofs(self, proofs: Vec<ResolvedStatement>) -> Self
```

Stamps 1:1 proofs (including receipt wrappers).

#### AdapterExecuteRequest::with_commit_notices

```rust
pub fn with_commit_notices(self, notices: Vec<DbCommitNotice>) -> Self
```

Sets the commit notices ([`Self::commit_notices`](#adapterexecuterequest)).

#### AdapterExecuteRequest::with_locks

```rust
pub fn with_locks(self, locks: Vec<TxnLockName>) -> Self
```

Sets the named transaction locks ([`Self::locks`](#adapterexecuterequest)).

#### AdapterExecuteRequest::with_skip_locked_statements

```rust
pub fn with_skip_locked_statements(self, indexes: Vec<u32>) -> Self
```

Sets the skip-locked claim statements ([`Self::skip_locked_statements`](#adapterexecuterequest)).

#### AdapterExecuteRequest::validate_concurrency

```rust
pub fn validate_concurrency(&self) -> Result<()>
```

Checks [`Self::locks`](#adapterexecuterequest) and [`Self::skip_locked_statements`](#adapterexecuterequest)
([`crate::db_locks::validate_txn_locks`](../bookclerk_plugin_abi_sql/db_locks.md#validate_txn_locks),
[`crate::db_locks::validate_skip_locked_statements`](../bookclerk_plugin_abi_sql/db_locks.md#validate_skip_locked_statements)).

##### Errors

`invalid_params` when either list is malformed.

#### AdapterExecuteRequest::with_isolation

```rust
pub fn with_isolation(self, isolation: IsolationReq) -> Self
```

Sets isolation (default [`IsolationReq::AtomicBatch`](../bookclerk_plugin_abi_sql/db_execute.md#isolationreq)).

#### AdapterExecuteRequest::require_proofs

```rust
pub fn require_proofs(&self) -> Result<()>
```

Fail closed unless proofs are 1:1 and hash-bound to each statement.

##### Errors

Returns when the proof count differs or a proof is not bound to its SQL.

Implements: `Clone`, `Debug`

### CanonicalExecuteRequest

```rust
pub struct CanonicalExecuteRequest {
    pub request: ExecuteRequest,
    pub guest_receipt: GuestReceiptPersist,
    pub isolation: IsolationReq,
}
```

Host-desugared canonical SQL. Proofs are not yet bound.

The SQL strings here are the exact text that must cross the adapter
boundary and that proofs must hash.

**Fields**

- `request`: Already-desugared canonical statements (`?` placeholders).
- `guest_receipt`: Host-stamped finalize hint for guest replay.
- `isolation`: Isolation the adapter must realize.

#### CanonicalExecuteRequest::from_desugared

```rust
pub fn from_desugared(request: ExecuteRequest) -> Self
```

Wraps already-desugared SQL (for example after [`crate::desugar_execute_request`](../bookclerk_plugin_abi_sql/sql_desugar.md#desugar_execute_request)).

#### CanonicalExecuteRequest::with_guest_receipt

```rust
pub fn with_guest_receipt(self, guest_receipt: GuestReceiptPersist) -> Self
```

Host-stamped finalize hint for guest replay.

#### CanonicalExecuteRequest::with_isolation

```rust
pub fn with_isolation(self, isolation: IsolationReq) -> Self
```

Isolation the adapter must realize.

#### CanonicalExecuteRequest::bind_proofs

```rust
pub fn bind_proofs(self, proofs: Vec<ResolvedStatement>) -> Result<AdapterExecuteRequest>
```

Binds 1:1 proofs to the canonical SQL. Fail closed on mismatch.

##### Errors

Returns when the proof count differs or a proof is not bound to its SQL.

Implements: `Clone`, `Debug`

### UnresolvedExecuteRequest

```rust
pub struct UnresolvedExecuteRequest {
    pub request: ExecuteRequest,
    pub guest_receipt: GuestReceiptPersist,
    pub isolation: IsolationReq,
}
```

Source SQL that has not been host-canonicalized.

Construct this from planner output or SeaORM SQL, then
[`Self::canonicalize`](#unresolvedexecuterequestcanonicalize) exactly once before proof generation.

**Fields**

- `request`: Source statements (may still need `NULLS` / `NULLIF` desugar).
- `guest_receipt`: Host-stamped finalize hint for guest replay.
- `isolation`: Isolation the adapter must realize.

#### UnresolvedExecuteRequest::new

```rust
pub fn new(request: ExecuteRequest) -> Self
```

Wraps source SQL with default isolation and no receipt hint.

#### UnresolvedExecuteRequest::with_guest_receipt

```rust
pub fn with_guest_receipt(self, guest_receipt: GuestReceiptPersist) -> Self
```

Host-stamped finalize hint for guest replay.

#### UnresolvedExecuteRequest::with_isolation

```rust
pub fn with_isolation(self, isolation: IsolationReq) -> Self
```

Isolation the adapter must realize.

#### UnresolvedExecuteRequest::canonicalize

```rust
pub fn canonicalize(self) -> CanonicalExecuteRequest
```

Applies Bookclerk semantic desugars exactly once.

Implements: `Clone`, `Debug`

### PluginMigration

```rust
pub struct PluginMigration {
    pub id: String,
    pub operations: Vec<PluginMigrationOp>,
}
```

One plugin-owned migration application in registration order.

**Fields**

- `id`: Opaque plugin-chosen stable identity.
- `operations`: Ordered already-separated BookclerkSQL operations.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### HostAdapterDatabaseSessionClient

```rust
pub struct HostAdapterDatabaseSessionClient {
    /* private fields */
}
```

Host-side client for the host-private envelope `execute` on an open
adapter session capability.

#### HostAdapterDatabaseSessionClient::from_session_client

```rust
pub fn from_session_client(client: Client) -> Self
```

Casts a public adapter session capability to the host-private interface.

Implements: `HostAdapterDatabaseSession`

### ReplySizeMeter

```rust
pub struct ReplySizeMeter {
    /* private fields */
}
```

Counts the encoded size of an execute reply fed to it part by part: the
operation id, each statement's columns and rows, then the timing.

After every part the sizes are those of the reply made of the parts so
far (with an empty timing until [`Self::end`](#replysizemeterend)), exactly as the encoders
would measure it. A size never shrinks as parts are added, so a size
past a cap means the whole reply is past it too.

#### ReplySizeMeter::new

```rust
pub fn new(operation_id: &str) -> Self
```

Starts a reply that echoes `operation_id`.

#### ReplySizeMeter::statement

```rust
pub fn statement(&mut self, columns: &[DbColumn])
```

Opens the next statement result, with `columns` and no rows yet.

#### ReplySizeMeter::rows

```rust
pub fn rows(&mut self, rows: &[DbRow])
```

Adds `rows` to the open statement.

#### ReplySizeMeter::end

```rust
pub fn end(&mut self, timing: &DbTiming)
```

Ends the reply with `timing`.

#### ReplySizeMeter::statement_bytes

```rust
pub fn statement_bytes(&self) -> u64
```

Bytes of the open statement's encoding
([`crate::encoded_statement_result_bytes`](#encoded_statement_result_bytes)).

#### ReplySizeMeter::reply_bytes

```rust
pub fn reply_bytes(&self) -> u64
```

Bytes of the reply's encoding ([`crate::encoded_execute_reply_bytes`](#encoded_execute_reply_bytes)).

Implements: `Clone`, `Debug`

### RpcFeature

```rust
pub struct RpcFeature {
    pub name: &'static str,
}
```

Known RPC feature names.

**Fields**

- `name`: Wire name (`rpc.streams`, …).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### StreamCopyHandler

```rust
pub struct StreamCopyHandler;
```

Default [`JobRunner`](#jobrunner) for the stream-copy vertical slice.

Implements: `JobRunner`

### StreamCopySpec

```rust
pub struct StreamCopySpec {
    pub from: String,
    pub to: String,
}
```

JSON body for a `stream_copy` [`JobInvocation`](#jobinvocation).

**Fields**

- `from`: Source object key.
- `to`: Destination object key.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ScalarLimits

```rust
pub struct ScalarLimits {
    pub max_scalar_bytes: u32,
    pub max_stream_window_bytes: u32,
    pub max_list_page: u32,
}
```

Negotiated numeric limits advertised at [`super::PluginDescribe`](#plugindescribe).

**Fields**

- `max_scalar_bytes`: [`MAX_SCALAR_BYTES`](#max_scalar_bytes) (or a host-clamped lower value).
- `max_stream_window_bytes`: [`MAX_STREAM_WINDOW_BYTES`](#max_stream_window_bytes) (or a host-clamped lower value).
- `max_list_page`: [`MAX_LIST_PAGE`](#max_list_page) (or a host-clamped lower value).

#### ScalarLimits::validate

```rust
pub fn validate(self) -> Result<Self>
```

Rejects zero or above-product-maxima limits.

##### Errors

Returns `crate::PluginError::invalid_params` when any component is
zero or larger than the product constant.

#### ScalarLimits::intersect

```rust
pub fn intersect(self, other: Self) -> Self
```

Intersection of host-offered and guest-accepted limits (component-wise min).

#### ScalarLimits::clamp_list_limit

```rust
pub fn clamp_list_limit(self, limit: u32) -> u32
```

Clamps a list page `limit` into `(0, max_list_page]`.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `From<ScalarLimits>`, `From<ScalarLimitsDto>`, `PartialEq`

### BindingValues

```rust
pub struct BindingValues {
    pub config: ExtensibleConfig,
    pub secrets: ExtensibleConfig,
    pub adapter: DatabaseAdapterConfig,
    pub network: NetworkGrant,
    pub host_env: HostValues,
    pub host_files: HostValues,
    pub scopes: Vec<String>,
    pub purpose: InvocationPurpose,
}
```

Plain-data portion of [`Bindings`]: every granted value that is not a
capability. Hosts build this off the vat thread and attach capabilities
when they call `open`.

**Fields**

- `config`: `CONFIG`: granted plugin settings as `application/json`.
- `secrets`: `SECRETS`: granted secret values as `application/json`; empty payload
  when the manifest declares no `[secrets]`.
- `adapter`: Database-adapter bootstrap for the `databaseAdapter` entrypoint.
  First-party host-managed adapters receive host-private connect params
  in [`Self::config`](#bindingvaluesconfig); third-party adapters receive this typed bootstrap
  (and an empty `config`). `plugin_data_dir` is empty when `config`
  carries host-private params instead.
- `network`: `NETWORK`: the network grant in effect, with each network setting's
  destination and approval state. Read-only feedback for the guest.
- `host_env`: `HOST_ENV`: approved `[capabilities.host_env]` values that are set,
  keyed by short name (see [`crate::host_values`](host_values.md)).
- `host_files`: `HOST_FILES`: approved `[capabilities.host_files]` contents keyed by
  manifest path (see [`crate::host_values`](host_values.md)).
- `scopes`: Consent scopes the operator approved, sorted (see [`scope_granted`](#scope_granted)).
- `purpose`: Not a binding: why the host opens the entrypoints, carried to the
  guest as `Invocation.purpose`. A provision open may lack required
  settings and exports only `provisioning`.

#### BindingValues::config

```rust
pub fn config(config: ExtensibleConfig) -> Self
```

Bindings carrying only `CONFIG`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### Bindings

```rust
pub struct Bindings {
    pub config: ExtensibleConfig,
    pub secrets: ExtensibleConfig,
    pub adapter: DatabaseAdapterConfig,
    pub events: Option<Box<dyn EventPublisher>>,
    pub databases: Vec<(String, Box<dyn GuestDatabase>)>,
    pub cancel: Box<dyn Cancellation>,
    pub storage: Option<Box<dyn Destination>>,
    pub queues: Vec<NamedQueueBinding>,
    pub kv: Vec<NamedKvBinding>,
    pub buckets: Vec<NamedBucketBinding>,
    pub metrics_datasets: Vec<NamedMetricsDatasetBinding>,
    pub sockets: Option<Box<dyn Sockets>>,
    pub webhooks: Option<Box<dyn Webhooks>>,
    pub network: NetworkGrant,
    pub host_env: HostValues,
    pub host_files: HostValues,
    pub scopes: Vec<String>,
    pub notify: Option<Box<dyn NotificationRaiser>>,
    pub origin: Option<Box<dyn Origin>>,
    pub ai: Option<Box<dyn AiRunner>>,
    pub activity: Option<Box<dyn Activity>>,
    pub patrons: Option<Box<dyn Patrons>>,
    pub library: Option<Box<dyn Library>>,
    pub discover: Option<Box<dyn Discover>>,
}
```

Host-granted bindings for one [`PluginWorker::open`](#pluginworkeropen) (`env` in the
Workers idiom). Capability fields are `None` when the manifest does not
declare (or the operator did not grant) the binding.

**Fields**

- `config`: `CONFIG`: granted plugin settings as `application/json`.
- `secrets`: `SECRETS`: granted secret values; empty payload when none.
- `adapter`: Database-adapter bootstrap (see [`BindingValues::adapter`](#bindingvalues)).
- `events`: `EVENTS`: outbox publisher; `None` unless `[[events.producers]]` is
  granted.
- `databases`: Named plugin-owned `[[databases]]` bindings: isolated databases
  separate from the Bookclerk library and from every other plugin.
- `cancel`: Host cancellation for the whole invocation (fence / lease loss).
- `storage`: `WORK_FS`: host-granted object storage for durable plugin files;
  `None` unless `[work_fs]` is granted. Job input/output travel on
  [`JobController`](#jobcontroller), never here.
- `queues`: Named `[[queues.producers]]` bindings; empty when none is granted.
- `kv`: Named `[[kv_namespaces]]` bindings; empty when none is granted.
- `buckets`: Named `[[buckets]]` bindings; empty when none is granted or mapped.
- `metrics_datasets`: Named `[[metrics.datasets]]` bindings; empty when none is granted.
- `sockets`: `SOCKETS`: host-brokered WebSockets; `None` unless `[sockets]` is
  granted.
- `webhooks`: `WEBHOOKS`: the instance's inbound webhooks; `None` unless the
  manifest declares `[[webhooks]]`.
- `network`: `NETWORK`: the network grant in effect (see
  [`BindingValues::network`](#bindingvalues)).
- `host_env`: `HOST_ENV`: approved host variables (see [`BindingValues::host_env`](#bindingvalues)).
- `host_files`: `HOST_FILES`: approved host files (see [`BindingValues::host_files`](#bindingvalues)).
- `scopes`: Consent scopes the operator approved (see [`Self::granted`](#bindingsgranted)).
- `notify`: `NOTIFY`: raises declared notification types; `None` unless the
  manifest declares `[[notifications.types]]`.
- `origin`: `ORIGIN`: the library, for the active relay `ingress` plugin; `None`
  for every other plugin.
- `ai`: `AI`: runs models served by model plugins; `None` unless the
  manifest declares `[ai] calls` and the operator approved it.
- `activity`: `ACTIVITY`: what patrons do with books; `None` unless a scope of
  `[bindings.activity.*]` was approved.
- `patrons`: `PATRONS`: the library's patrons and their links; `None` unless a
  scope of `[bindings.patrons]` was approved.
- `library`: `LIBRARY`: the books the library knows; `None` unless a scope of
  `[bindings.library.*]` was approved.
- `discover`: `DISCOVER`: the stores and a patron's shelves; `None` unless a scope
  of `[bindings.discover.*]` was approved.

#### Bindings::from_values

```rust
pub fn from_values(values: BindingValues) -> Self
```

Bindings with only plain values (no capabilities); tests and
in-process hosts.

#### Bindings::granted

```rust
pub fn granted(&self, scope: &str) -> bool
```

Whether the operator approved the consent scope `scope`, such as
`activity.progress.identity:read`. The host enforces the scopes
either way; this lets a guest turn off what it cannot do.

#### Bindings::take_named_queue

```rust
pub fn take_named_queue(&mut self, name: &str) -> Option<NamedQueueBinding>
```

Takes the named queue producer binding `name`, if granted.

#### Bindings::take_named_kv

```rust
pub fn take_named_kv(&mut self, name: &str) -> Option<NamedKvBinding>
```

Takes the named KV namespace binding `name`, if granted.

#### Bindings::take_named_bucket

```rust
pub fn take_named_bucket(&mut self, name: &str) -> Option<NamedBucketBinding>
```

Takes the bucket binding `name`, if granted and mapped.

#### Bindings::take_named_metrics_dataset

```rust
pub fn take_named_metrics_dataset(
    &mut self,
    name: &str,
) -> Option<NamedMetricsDatasetBinding>
```

Takes the metrics dataset binding `name`, if granted.

#### Bindings::values

```rust
pub fn values(&self) -> BindingValues
```

Plain-data view (`config` / `secrets` / `adapter`).

#### Bindings::take_named_database

```rust
pub fn take_named_database(&mut self, name: &str) -> Option<Box<dyn GuestDatabase>>
```

Takes the named plugin database binding `name`, if granted.

### ByteRange

```rust
pub struct ByteRange {
    pub offset: u64,
    pub length: Option<u64>,
}
```

Inclusive byte range for a streamed read.

**Fields**

- `offset`: Starting offset.
- `length`: Number of bytes; `None` means to end of object.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### Entrypoints

```rust
pub struct Entrypoints {
    pub event_consumer: Option<Box<dyn EventConsumer>>,
    pub job_runner: Option<Box<dyn JobRunner>>,
    pub storefront: Option<Box<dyn ContentSource>>,
    pub storage: Option<Box<dyn Destination>>,
    pub database_adapter: Option<Box<dyn Database>>,
    pub remote_library: Option<Box<dyn RemoteLibrary>>,
    pub cli: Option<Box<dyn PluginCli>>,
    pub oidc: Option<Box<dyn Oidc>>,
    pub queue_consumer: Option<Box<dyn QueueConsumer>>,
    pub scheduled_handler: Option<Box<dyn ScheduledHandler>>,
    pub metadata: Option<Box<dyn MetadataProvider>>,
    pub media_download: Option<Box<dyn MediaDownloader>>,
    pub socket_handler: Option<Box<dyn SocketHandler>>,
    pub webhook_handler: Option<Box<dyn WebhookHandler>>,
    pub metadata_files: Option<Box<dyn MetadataFiles>>,
    pub notifier: Option<Box<dyn Notifier>>,
    pub ingress: Option<Box<dyn Ingress>>,
    pub ai: Option<Box<dyn AiModels>>,
    pub provisioning: Option<Box<dyn Provisioning>>,
    pub observability_destination: Option<Box<dyn ObservabilityDestination>>,
}
```

Exported entrypoints returned by [`PluginWorker::open`]: one capability
per `plugin.toml` `entrypoints` entry / trigger, `None` when not exported.

The host refuses an entrypoint the manifest or operator grant did not
allow, so a guest cannot widen its surface here.

**Fields**

- `event_consumer`: `[[events.consumers]]` trigger.
- `job_runner`: `[triggers] jobs` trigger.
- `storefront`: `storefront` entrypoint.
- `storage`: `storage` entrypoint.
- `database_adapter`: `databaseAdapter` entrypoint.
- `remote_library`: `remoteLibrary` entrypoint.
- `cli`: `cli` entrypoint.
- `oidc`: `oidc` entrypoint.
- `queue_consumer`: `[[queues.consumers]]` trigger.
- `scheduled_handler`: `[triggers] crons` trigger.
- `metadata`: `metadata` entrypoint.
- `media_download`: `mediaDownload` entrypoint.
- `socket_handler`: `[sockets]` handler.
- `webhook_handler`: `[[webhooks]]` handler.
- `metadata_files`: `metadataFiles` entrypoint.
- `notifier`: `notifier` entrypoint.
- `ingress`: `ingress` entrypoint.
- `ai`: `ai` entrypoint.
- `provisioning`: `provisioning` entrypoint.
- `observability_destination`: `observabilityDestination` entrypoint.

Implements: `Default`

### JobController

```rust
pub struct JobController {
    pub invocation: JobInvocation,
    pub input: Box<dyn Source>,
    pub output: Box<dyn Destination>,
    pub progress: Box<dyn ProgressSink>,
    pub cancel: Box<dyn Cancellation>,
}
```

Everything one [`JobRunner::job`](#jobrunnerjob) invocation may touch.

Named database bindings are not per job: they arrive on
[`Bindings::databases`](#bindings) at [`PluginWorker::open`](#pluginworkeropen).

**Fields**

- `invocation`: Durable command envelope.
- `input`: Input source capability.
- `output`: Output destination capability.
- `progress`: Progress sink (durable job row).
- `cancel`: Cancellation capability (host fence / lease).

### NamedBucketBinding

```rust
pub struct NamedBucketBinding {
    pub name: String,
    pub bucket: Box<dyn Destination>,
}
```

One bucket binding delivered on [`Bindings::buckets`](#bindings).

The objects of one storage destination under the prefix the operator
chose. Keys are relative to that prefix. Only `head`, `list`, `get`,
`put` (not staged) and `delete` are served; every other [`Destination`](#destination)
method fails with `unsupported`.

**Fields**

- `name`: Binding name on `env` (`[[buckets]] binding`).
- `bucket`: Host-served bucket.

### NamedKvBinding

```rust
pub struct NamedKvBinding {
    pub name: String,
    pub namespace: String,
    pub kv: Box<dyn KvNamespace>,
}
```

One granted `[[kv_namespaces]]` binding on [`Bindings::kv`](#bindings).

**Fields**

- `name`: Binding name on `env` (`[[kv_namespaces]] binding`).
- `namespace`: Namespace the binding is scoped to.
- `kv`: Host-served namespace.

### NamedMetricsDatasetBinding

```rust
pub struct NamedMetricsDatasetBinding {
    pub name: String,
    pub dataset: Box<dyn MetricsDataset>,
}
```

One granted `[[metrics.datasets]]` binding on [`Bindings::metrics_datasets`](#bindings).

**Fields**

- `name`: Binding name on `env` (`[[metrics.datasets]] binding`).
- `dataset`: Host-served dataset writer.

### NamedQueueBinding

```rust
pub struct NamedQueueBinding {
    pub name: String,
    pub queue: String,
    pub producer: Box<dyn QueueProducer>,
}
```

One granted `[[queues.producers]]` binding on [`Bindings::queues`](#bindings).

**Fields**

- `name`: Binding name on `env` (`[[queues.producers]] binding`).
- `queue`: Queue the binding sends to.
- `producer`: Host-served producer.

### NeverCancel

```rust
pub struct NeverCancel;
```

Cancellation that never fires (tests / hosts without a fence).

Implements: `Cancellation`

### OriginReply

```rust
pub struct OriginReply {
    pub status: u16,
    pub headers: Vec<OriginHeader>,
    pub body: Option<Pin<Box<dyn AsyncRead + Send>>>,
}
```

The library's answer to one [`Origin::fetch`]: its response head and
streamed body.

**Fields**

- `status`: HTTP status code, 100 to 599.
- `headers`: Response header fields in order; repeated names stay separate.
- `body`: Response body; `None` when the response has none. Dropping it
  abandons the rest of the body.

### ReadResult

```rust
pub struct ReadResult {
    pub meta: ObjectMetadata,
    pub body: Pin<Box<dyn AsyncRead + Send>>,
}
```

Streamed read result. `body` ownership is transferred to the caller.

**Fields**

- `meta`: Object metadata (size, type, checksums).
- `body`: Byte stream; drop/cancel aborts the read.

### AdapterSessionHandle

```rust
pub struct AdapterSessionHandle {
    pub session: Box<dyn AdapterDatabaseSession>,
    pub host: HostAdapterDatabaseSessionClient,
}
```

Public adapter session plus its host-private envelope client.

**Fields**

- `session`: Typed `capabilities` / `execute` / `close`.
- `host`: Host-only typed atomic `execute` of a host envelope (capability cast
  on the same session object).

### ActivityClient

```rust
pub struct ActivityClient {
    /* private fields */
}
```

Guest-side client for the host [`Activity`](#activity) binding.

#### ActivityClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps an `Activity` capability client.

Implements: `Activity`, `Clone`

### AiModelsClient

```rust
pub struct AiModelsClient {
    /* private fields */
}
```

Cap'n Proto client for [`AiModels`](#aimodels).

The client checks each listing before the caller sees it
([`crate::ai::check_models`](ai.md#check_models)) and each run before it leaves
([`crate::ai::check_entrypoint_run_params`](ai.md#check_entrypoint_run_params)): a malformed listing is an
`internal` error. A run's reply comes back as the plugin said it; the
caller, which knows the model's listing, checks it with
[`crate::ai::check_run_output`](ai.md#check_run_output).

#### AiModelsClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps an `AiModels` capability client (any transport that yields
one, including the bookclerk-workerd `/invoke` hook).

##### Arguments

* `client` - The guest's `AiModels` capability.

##### Returns

The typed client.

Implements: `AiModels`, `Clone`

### AiRunnerClient

```rust
pub struct AiRunnerClient {
    /* private fields */
}
```

Guest-side client for the host `AI` binding ([`AiRunner`](#airunner)). Runs are
checked before they leave, so a plugin learns of a malformed run
without a round trip; the host checks again.

#### AiRunnerClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps an `AiRunner` capability client.

##### Arguments

* `client` - The host's `AiRunner` capability.

##### Returns

The typed client.

Implements: `AiRunner`, `Clone`

### ContentSourceClient

```rust
pub struct ContentSourceClient {
    /* private fields */
}
```

Cap'n Proto client for [`ContentSource`](#contentsource).

#### ContentSourceClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `ContentSource` capability client (any transport that yields one, including
the bookclerk-workerd `/invoke` hook).

Implements: `Clone`, `ContentSource`

### DatabaseClient

```rust
pub struct DatabaseClient {
    /* private fields */
}
```

Cap'n Proto client for [`Database`](#database).

#### DatabaseClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `Database` capability client (any transport that yields one, including
the bookclerk-workerd `/invoke` hook).

#### DatabaseClient::open_session_handle

```rust
pub async fn open_session_handle(&self) -> Result<AdapterSessionHandle>
```

Opens a session and its host-private envelope client on one capability.

##### Errors

Returns when `openSession` fails on the guest.

Implements: `Clone`, `Database`

### DestinationClient

```rust
pub struct DestinationClient {
    /* private fields */
}
```

Host-side [`Destination`](#destination) over a capnp destination stub.

#### DestinationClient::new

```rust
pub fn new(client: Client, window: u32) -> Self
```

Wraps a capnp destination client.

#### DestinationClient::with_max_list_page

```rust
pub fn with_max_list_page(self, max_list_page: u32) -> Self
```

Applies negotiated list-page cardinality.

Implements: `Clone`, `Destination`

### DestinationServer

```rust
pub struct DestinationServer {
    /* private fields */
}
```

Cap'n Proto server wrapping a [`Destination`](#destination) trait object.

#### DestinationServer::new

```rust
pub fn new(inner: Arc<dyn Destination>, window: u32) -> Self
```

Serves `inner` with the given stream window.

Implements: `Server`

### DiscoverClient

```rust
pub struct DiscoverClient {
    /* private fields */
}
```

Guest-side client for the host [`Discover`](#discover) binding.

#### DiscoverClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `Discover` capability client.

Implements: `Clone`, `Discover`

### EventConsumerClient

```rust
pub struct EventConsumerClient {
    /* private fields */
}
```

Cap'n Proto client for [`EventConsumer`](#eventconsumer) (host → guest delivery).

#### EventConsumerClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `EventConsumer` capability client (any transport that yields one, including
the bookclerk-workerd `/invoke` hook).

Implements: `Clone`, `EventConsumer`

### EventPublisherClient

```rust
pub struct EventPublisherClient {
    /* private fields */
}
```

Guest-side client for the host `EVENTS` binding ([`EventPublisher`](#eventpublisher)).

Implements: `Clone`, `EventPublisher`

### HostBindings

```rust
pub struct HostBindings {
    pub values: BindingValues,
    pub events: Option<Arc<dyn EventPublisher>>,
    pub databases: Vec<(String, Arc<dyn GuestDatabase>)>,
    pub cancel: Arc<dyn Cancellation>,
    pub storage: Option<Arc<dyn Destination>>,
    pub queues: Vec<(String, String, Arc<dyn QueueProducer>)>,
    pub kv: Vec<(String, String, Arc<dyn KvNamespace>)>,
    pub buckets: Vec<(String, Arc<dyn Destination>)>,
    pub metrics_datasets: Vec<(String, Arc<dyn MetricsDataset>)>,
    pub sockets: Option<Arc<dyn Sockets>>,
    pub webhooks: Option<Arc<dyn Webhooks>>,
    pub notify: Option<Arc<dyn NotificationRaiser>>,
    pub origin: Option<Arc<dyn Origin>>,
    pub ai: Option<Arc<dyn AiRunner>>,
    pub activity: Option<Arc<dyn Activity>>,
    pub patrons: Option<Arc<dyn Patrons>>,
    pub library: Option<Arc<dyn Library>>,
    pub discover: Option<Arc<dyn Discover>>,
}
```

Host-side [`Bindings`]: plain values plus host-served capabilities the
guest receives on `open`.

**Fields**

- `values`: `CONFIG` / `SECRETS` / adapter bootstrap.
- `events`: `EVENTS` publisher; `None` unless `[[events.producers]]` is granted.
- `databases`: Named plugin-owned `[[databases]]` sessions.
- `cancel`: Invocation-wide cancellation (fence / lease loss).
- `storage`: `WORK_FS` object storage; `None` unless `[work_fs]` is granted.
- `queues`: Named `[[queues.producers]]` producers as `(binding, queue, producer)`.
- `kv`: Named `[[kv_namespaces]]` namespaces as `(binding, namespace, kv)`.
- `buckets`: Named `[[buckets]]` bindings as `(binding, bucket)`; the host wraps
  each destination so the guest sees only the operator's prefix.
- `metrics_datasets`: Named `[[metrics.datasets]]` writers as `(binding, dataset)`.
- `sockets`: `SOCKETS` broker link; `None` unless `[sockets]` is granted.
- `webhooks`: `WEBHOOKS` store; `None` unless the manifest declares `[[webhooks]]`.
- `notify`: `NOTIFY` raiser; `None` unless the manifest declares
  `[[notifications.types]]`.
- `origin`: `ORIGIN`: the library; `None` unless the plugin is the active relay
  ingress.
- `ai`: `AI` model runner; `None` unless the manifest declares `[ai] calls`
  and the operator approved it.
- `activity`: `ACTIVITY`; `None` unless a scope of `[bindings.activity.*]` was
  approved.
- `patrons`: `PATRONS`; `None` unless a scope of `[bindings.patrons]` was
  approved.
- `library`: `LIBRARY`; `None` unless a scope of `[bindings.library.*]` was
  approved.
- `discover`: `DISCOVER`; `None` unless a scope of `[bindings.discover.*]` was
  approved.

#### HostBindings::from_values

```rust
pub fn from_values(values: BindingValues) -> Self
```

Bindings with only plain values and no cancellation source.

Implements: `Default`

### IngressClient

```rust
pub struct IngressClient {
    /* private fields */
}
```

Host-side client for a plugin's `ingress` entrypoint.

#### IngressClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps the `Entrypoints.ingress` capability.

#### IngressClient::start_checked

```rust
pub async fn start_checked(&self) -> Result<IngressOrigin>
```

Asks the plugin to bring its public address up and checks the origin
it reports.

##### Returns

The origin it serves ([`parse_ingress_origin`](origin.md#parse_ingress_origin)).

##### Errors

The plugin's error, the RPC error, or `invalid_params` when the
reported origin is not an `https://` host name.

Implements: `Clone`, `Ingress`

### JobRunnerClient

```rust
pub struct JobRunnerClient {
    /* private fields */
}
```

Cap'n Proto client for [`JobRunner`](#jobrunner) (host → guest job dispatch).

#### JobRunnerClient::new

```rust
pub fn new(client: Client, window: u32) -> Self
```

Wraps a `JobRunner` capability client with the negotiated stream window.

#### JobRunnerClient::job

```rust
pub async fn job(
    &self,
    invocation: &JobInvocation,
    input: Arc<dyn Source>,
    output: Arc<dyn Destination>,
    progress: Arc<dyn ProgressSink>,
    cancel: Arc<dyn Cancellation>,
) -> Result<JobOutcome>
```

Runs one job with host-served input / output / progress / cancel
capabilities.

##### Errors

Returns a plugin error when the runner fails.

#### JobRunnerClient::job_with_capabilities

```rust
pub async fn job_with_capabilities(
    &self,
    invocation: &JobInvocation,
    input: Client,
    output: Client,
    progress: Client,
    cancel: Client,
) -> Result<JobOutcome>
```

Runs one job with caller-built `JobController` capability clients.

Transports that do not host a local vat (the bookclerk-workerd
`/invoke` hook, where each capability is a grant-token descriptor)
build the four clients themselves and reuse the typed envelope here.

##### Errors

Returns a plugin error when the runner fails.

Implements: `Clone`, `JobRunner`

### KvNamespaceClient

```rust
pub struct KvNamespaceClient {
    /* private fields */
}
```

Guest-side client for a host KV namespace binding ([`KvNamespace`](#kvnamespace)).

#### KvNamespaceClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `KvNamespace` capability client.

Implements: `Clone`, `KvNamespace`

### LibraryClient

```rust
pub struct LibraryClient {
    /* private fields */
}
```

Guest-side client for the host [`Library`](#library) binding.

#### LibraryClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `Library` capability client.

Implements: `Clone`, `Library`

### MediaDownloaderClient

```rust
pub struct MediaDownloaderClient {
    /* private fields */
}
```

Cap'n Proto client for [`MediaDownloader`](#mediadownloader).

The client checks the guest's reply against the request: exactly one
[`DownloadResult`](../bookclerk_plugin_abi_wire/generated.md#downloadresult) per requested URL, in order, each naming its URL. Anything
else is an `internal` error, so callers can index the reply by request
position.

#### MediaDownloaderClient::new

```rust
pub fn new(client: Client, window: u32) -> Self
```

Wraps a `MediaDownloader` capability client (any transport that yields
one, including the bookclerk-workerd `/invoke` hook).

##### Arguments

* `client` - The guest's `MediaDownloader` capability.
* `window` - Stream window for the host sink, clamped to
  `1..=MAX_STREAM_WINDOW_BYTES`.

#### MediaDownloaderClient::download_media_with_sink

```rust
pub async fn download_media_with_sink(
    &self,
    params: MediaDownloadParams,
    sink: Client,
) -> Result<Vec<DownloadResult>>
```

`downloadMedia` with a ready-made sink capability, for transports that
pass the sink by reference rather than serving it here (the
bookclerk-workerd launcher hands the isolate a grant capability).

##### Arguments

* `params` - URLs and the per-image byte cap.
* `sink` - The `Destination` capability the guest puts bodies into.

##### Returns

One answer per URL, in request order.

##### Errors

`invalid_params` when `params` breaks the ABI bounds, the guest's own
error, or `internal` when the reply does not answer the request one
for one.

Implements: `Clone`, `MediaDownloader`

### MetadataFilesClient

```rust
pub struct MetadataFilesClient {
    /* private fields */
}
```

Cap'n Proto client for [`MetadataFiles`](#metadatafiles).

The client checks each request before it leaves
([`crate::check_parse_params`](metadata_files.md#check_parse_params), [`crate::check_render_params`](metadata_files.md#check_render_params)) and each
reply before the caller sees it: a parsed record must pass
[`crate::validate_metadata_file_record`](metadata_files.md#validate_metadata_file_record) and rendered bytes
[`crate::check_rendered`](metadata_files.md#check_rendered). A reply that fails is an `internal` error, so
a misbehaving dialect never hands the host a record outside the caps.
Checks against the dialect's manifest declaration are the caller's
([`crate::check_record_against_dialect`](metadata_files.md#check_record_against_dialect)), since only it knows the
manifest.

#### MetadataFilesClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `MetadataFiles` capability client (any transport that yields
one, including the bookclerk-workerd `/invoke` hook).

##### Arguments

* `client` - The guest's `MetadataFiles` capability.

##### Returns

The typed client.

Implements: `Clone`, `MetadataFiles`

### MetadataProviderClient

```rust
pub struct MetadataProviderClient {
    /* private fields */
}
```

Cap'n Proto client for [`MetadataProvider`](#metadataprovider).

#### MetadataProviderClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `MetadataProvider` capability client (any transport that yields
one, including the bookclerk-workerd `/invoke` hook).

Implements: `Clone`, `MetadataProvider`

### MetricsDatasetClient

```rust
pub struct MetricsDatasetClient {
    /* private fields */
}
```

Guest-side client for a host `[[metrics.datasets]]` binding
([`MetricsDataset`](#metricsdataset)). Points are checked before they leave.

#### MetricsDatasetClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `MetricsDataset` capability client.

##### Arguments

* `client` - The host's `MetricsDataset` capability.

##### Returns

The typed client.

Implements: `Clone`, `MetricsDataset`

### NoOrigin

```rust
pub struct NoOrigin;
```

Fails closed: an `Origin` that refuses everything, for hosts that grant
no relay ingress. Kept for tests and in-process hosts.

Implements: `Origin`

### NotificationRaiserClient

```rust
pub struct NotificationRaiserClient {
    /* private fields */
}
```

Guest-side client for the host `NOTIFY` binding
([`NotificationRaiser`](#notificationraiser)). Raises are checked before they leave, so a
plugin learns of a malformed raise without a round trip; the host
checks again.

#### NotificationRaiserClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `NotificationRaiser` capability client.

##### Arguments

* `client` - The host's `NotificationRaiser` capability.

##### Returns

The typed client.

Implements: `Clone`, `NotificationRaiser`

### NotifierClient

```rust
pub struct NotifierClient {
    /* private fields */
}
```

Cap'n Proto client for [`Notifier`](#notifier).

The client checks each request before it leaves
([`crate::notifications::check_send_params`](notifications.md#check_send_params)) and each
`validateDestination` answer before the caller sees it
([`crate::notifications::check_validated`](notifications.md#check_validated)): a malformed address is an
`internal` error. A deliverability report is bounded and cut
([`crate::notifications::check_deliverability_report`](notifications.md#check_deliverability_report)) the same way. A `send` reply comes back as the notifier said it;
the caller turns it into an outcome with
[`crate::notifications::classify_send_reply`](notifications.md#classify_send_reply).

#### NotifierClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `Notifier` capability client (any transport that yields one,
including the bookclerk-workerd `/invoke` hook).

##### Arguments

* `client` - The guest's `Notifier` capability.

##### Returns

The typed client.

Implements: `Clone`, `Notifier`

### ObservabilityDestinationClient

```rust
pub struct ObservabilityDestinationClient {
    /* private fields */
}
```

Host-side client for a plugin's `observabilityDestination` entrypoint.

#### ObservabilityDestinationClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps the `Entrypoints.observabilityDestination` capability.

Implements: `Clone`, `ObservabilityDestination`

### OidcClient

```rust
pub struct OidcClient {
    /* private fields */
}
```

Cap'n Proto client for [`Oidc`](#oidc).

#### OidcClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `Oidc` capability client (any transport that yields one, including
the bookclerk-workerd `/invoke` hook).

Implements: `Clone`, `Oidc`

### OpenedEntrypoints

```rust
pub struct OpenedEntrypoints {
    pub event_consumer: Option<EventConsumerClient>,
    pub job_runner: Option<JobRunnerClient>,
    pub storefront: Option<ContentSourceClient>,
    pub storage: Option<DestinationClient>,
    pub database_adapter: Option<DatabaseClient>,
    pub remote_library: Option<RemoteLibraryClient>,
    pub cli: Option<PluginCliClient>,
    pub oidc: Option<OidcClient>,
    pub queue_consumer: Option<QueueConsumerClient>,
    pub scheduled_handler: Option<ScheduledHandlerClient>,
    pub metadata: Option<MetadataProviderClient>,
    pub media_download: Option<MediaDownloaderClient>,
    pub socket_handler: Option<SocketHandlerClient>,
    pub webhook_handler: Option<WebhookHandlerClient>,
    pub metadata_files: Option<MetadataFilesClient>,
    pub notifier: Option<NotifierClient>,
    pub ingress: Option<IngressClient>,
    pub ai: Option<AiModelsClient>,
    pub provisioning: Option<ProvisioningClient>,
    pub observability_destination: Option<ObservabilityDestinationClient>,
}
```

Typed clients for the entrypoints a guest exported from `open`. `None`
means the guest did not export that entrypoint.

**Fields**

- `event_consumer`: `[[events.consumers]]` trigger.
- `job_runner`: `[triggers] jobs` trigger.
- `storefront`: `storefront` entrypoint.
- `storage`: `storage` entrypoint.
- `database_adapter`: `databaseAdapter` entrypoint.
- `remote_library`: `remoteLibrary` entrypoint.
- `cli`: `cli` entrypoint.
- `oidc`: `oidc` entrypoint.
- `queue_consumer`: `[[queues.consumers]]` trigger.
- `scheduled_handler`: `[triggers] crons` trigger.
- `metadata`: `metadata` entrypoint.
- `media_download`: `mediaDownload` entrypoint.
- `socket_handler`: `[sockets]` handler.
- `webhook_handler`: `[[webhooks]]` handler.
- `metadata_files`: `metadataFiles` entrypoint.
- `notifier`: `notifier` entrypoint.
- `ingress`: `ingress` entrypoint.
- `ai`: `ai` entrypoint.
- `provisioning`: `provisioning` entrypoint.
- `observability_destination`: `observabilityDestination` entrypoint.

Implements: `Default`

### OriginClient

```rust
pub struct OriginClient {
    /* private fields */
}
```

Guest-side client for the [`Origin`](#origin) binding (what a native relay plugin
calls).

#### OriginClient::new

```rust
pub fn new(client: Client, window: u32) -> Self
```

Wraps the `Bindings.origin` capability.

Implements: `Origin`

### PatronsClient

```rust
pub struct PatronsClient {
    /* private fields */
}
```

Guest-side client for the host [`Patrons`](#patrons) binding.

#### PatronsClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `Patrons` capability client.

Implements: `Clone`, `Patrons`

### PluginCliClient

```rust
pub struct PluginCliClient {
    /* private fields */
}
```

Cap'n Proto client for [`PluginCli`](#plugincli).

#### PluginCliClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `PluginCli` capability client (any transport that yields one, including
the bookclerk-workerd `/invoke` hook).

Implements: `Clone`, `PluginCli`

### PluginClient

```rust
pub struct PluginClient {
    pub window: u32,
    pub limits: ScalarLimits,
    /* private fields */
}
```

Host bootstrap client for a plugin vat.

**Fields**

- `window`: Negotiated stream window.
- `limits`: Negotiated scalar / list limits.

#### PluginClient::new

```rust
pub fn new(client: Client, window: u32) -> Self
```

Wraps a bootstrap client.

#### PluginClient::with_limits

```rust
pub fn with_limits(self, limits: ScalarLimits) -> Self
```

Applies negotiated limits (stream window + list page).

#### PluginClient::describe

```rust
pub async fn describe(&self) -> Result<PluginDescribe>
```

Calls `describe`.

##### Errors

Returns a plugin error when the RPC fails or `apiVersion` is not
[`crate::limits::PRODUCT_API_VERSION`](#product_api_version).

#### PluginClient::open

```rust
pub async fn open(
    &self,
    invocation: &Invocation,
    bindings: HostBindings,
) -> Result<OpenedEntrypoints>
```

Opens the exported entrypoints for `invocation` with host-granted
`bindings`.

##### Errors

Returns a plugin error when the RPC fails or the guest refuses the open.

#### PluginClient::database_migrations

```rust
pub async fn database_migrations(&self, binding: &str) -> Result<Vec<PluginMigration>>
```

Complete ordered plugin-owned migration sequence for one named binding.

##### Errors

Returns a plugin error when the RPC fails.

#### PluginClient::shutdown

```rust
pub async fn shutdown(&self) -> Result<()>
```

Asks the guest to release its resources (`PluginWorker.shutdown`).

##### Errors

Returns a plugin error when the RPC fails or the guest reports one.

Implements: `Clone`

### PluginServer

```rust
pub struct PluginServer {
    /* private fields */
}
```

Cap'n Proto server wrapping [`PluginWorker`](#pluginworker).

#### PluginServer::new

```rust
pub fn new(inner: Arc<dyn PluginWorker>, window: u32) -> Self
```

Serves `inner`.

Implements: `Server`

### ProvisioningClient

```rust
pub struct ProvisioningClient {
    /* private fields */
}
```

Host-side client for a plugin's `provisioning` entrypoint.

#### ProvisioningClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps the `Entrypoints.provisioning` capability.

Implements: `Clone`, `Provisioning`

### QueueConsumerClient

```rust
pub struct QueueConsumerClient {
    /* private fields */
}
```

Cap'n Proto client for [`QueueConsumer`](#queueconsumer) (host → guest delivery).

#### QueueConsumerClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `QueueConsumer` capability client (any transport that yields
one, including the bookclerk-workerd `/invoke` hook).

Implements: `Clone`, `QueueConsumer`

### QueueProducerClient

```rust
pub struct QueueProducerClient {
    /* private fields */
}
```

Guest-side client for a host queue producer binding ([`QueueProducer`](#queueproducer)).

#### QueueProducerClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `QueueProducer` capability client.

Implements: `Clone`, `QueueProducer`

### RemoteLibraryClient

```rust
pub struct RemoteLibraryClient {
    /* private fields */
}
```

Cap'n Proto client for [`RemoteLibrary`](#remotelibrary).

#### RemoteLibraryClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `RemoteLibrary` capability client (any transport that yields one, including
the bookclerk-workerd `/invoke` hook).

Implements: `Clone`, `RemoteLibrary`

### ScheduledHandlerClient

```rust
pub struct ScheduledHandlerClient {
    /* private fields */
}
```

Cap'n Proto client for [`ScheduledHandler`](#scheduledhandler) (host → guest cron fire).

#### ScheduledHandlerClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `ScheduledHandler` capability client (any transport that
yields one, including the bookclerk-workerd `/invoke` hook).

#### ScheduledHandlerClient::scheduled_with_cancel

```rust
pub async fn scheduled_with_cancel(
    &self,
    controller: &ScheduledController,
    cancel: Client,
) -> Result<()>
```

Delivers one fire with a caller-built cancellation client.

Transports that do not host a local vat (the bookclerk-workerd
`/invoke` hook, where the probe is a grant-token descriptor) build
the client themselves.

##### Errors

Returns `PluginError::payload_too_large` when the cron is longer
than [`crate::MAX_CRON_BYTES`](#max_cron_bytes), or the handler's error.

Implements: `Clone`, `ScheduledHandler`

### SocketHandlerClient

```rust
pub struct SocketHandlerClient {
    /* private fields */
}
```

Host-side client for a guest's [`SocketHandler`](#sockethandler).

#### SocketHandlerClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `SocketHandler` capability client.

Implements: `Clone`, `SocketHandler`

### SocketsClient

```rust
pub struct SocketsClient {
    /* private fields */
}
```

Guest-side client for the host [`Sockets`](#sockets) binding.

#### SocketsClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `Sockets` capability client.

Implements: `Clone`, `Sockets`

### SourceClient

```rust
pub struct SourceClient {
    /* private fields */
}
```

Host-side [`Source`](#source) over a capnp source stub.

#### SourceClient::new

```rust
pub fn new(client: Client, window: u32) -> Self
```

Wraps a capnp source client.

Implements: `Clone`, `Source`

### SourceServer

```rust
pub struct SourceServer {
    /* private fields */
}
```

Cap'n Proto server wrapping a [`Source`](#source).

#### SourceServer::new

```rust
pub fn new(inner: Arc<dyn Source>, window: u32) -> Self
```

Serves `inner`.

Implements: `Server`

### WebhookHandlerClient

```rust
pub struct WebhookHandlerClient {
    /* private fields */
}
```

Host-side client for a guest's [`WebhookHandler`](#webhookhandler).

#### WebhookHandlerClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `WebhookHandler` capability client.

Implements: `Clone`, `WebhookHandler`

### WebhooksClient

```rust
pub struct WebhooksClient {
    /* private fields */
}
```

Guest-side client for the host [`Webhooks`](#webhooks) binding.

#### WebhooksClient::new

```rust
pub fn new(client: Client) -> Self
```

Wraps a `Webhooks` capability client.

Implements: `Clone`, `Webhooks`

### CopyResult

```rust
pub struct CopyResult {
    pub bytes_copied: u64,
}
```

Result of a server-side copy.

**Fields**

- `bytes_copied`: Bytes copied when known.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DomainEvent

```rust
pub struct DomainEvent {
    pub event_id: String,
    pub event_type: String,
    pub schema_version: u32,
    pub occurred_at_unix_ms: u64,
    pub account_id: String,
    pub source: String,
    pub correlation_id: String,
    pub causation_id: String,
    pub deduplication_key: String,
    pub delivery_attempt: u32,
    pub payload: Vec<u8>,
    pub checkpoint_json: String,
    pub checkpoint_schema_version: u32,
    pub invocation_sequence: u32,
    pub resume_pending: bool,
}
```

Domain event (not a job). Outbox-produced, at-least-once, idempotent consume.

**Fields**

- `event_id`: Unique event id.
- `event_type`: Event type name.
- `schema_version`: Payload schema version.
- `occurred_at_unix_ms`: UTC unix milliseconds.
- `account_id`: Tenant / account id.
- `source`: Producer plugin id; empty when unknown.
- `correlation_id`: Trace correlation id.
- `causation_id`: Prior event or invocation that caused this one.
- `deduplication_key`: Idempotent consume key.
- `delivery_attempt`: 1-based delivery attempt.
- `payload`: Bounded payload.
- `checkpoint_json`: Checkpoint JSON from a prior [`EventResult::Suspended`](#eventresult) (≤ [`MAX_CHECKPOINT_BYTES`](#max_checkpoint_bytes)).
- `checkpoint_schema_version`: Schema version of [`Self::checkpoint_json`](#domainevent).
- `invocation_sequence`: Resume ordinal copied from the delivery row.
- `resume_pending`: True when this invocation continues a prior `suspended` result.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### HealthOk

```rust
pub struct HealthOk {
    pub ok: bool,
    pub detail: String,
}
```

Health payload.

**Fields**

- `ok`: True when the role is ready.
- `detail`: Operator-facing detail.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### JobCheckpoint

```rust
pub struct JobCheckpoint {
    pub schema_version: u32,
    pub json: String,
}
```

Bounded, versioned checkpoint attached to an invocation or suspension.

**Fields**

- `schema_version`: Checkpoint payload schema version. Unknown versions fail closed.
- `json`: JSON checkpoint bytes (must be ≤ [`MAX_CHECKPOINT_BYTES`](#max_checkpoint_bytes)).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### JobInvocation

```rust
pub struct JobInvocation {
    pub payload_schema_version: u32,
    pub invocation_id: String,
    pub command_type: String,
    pub payload_json: String,
    pub idempotency_key: String,
    pub attempt: u32,
    pub correlation_id: String,
    pub causation_id: Option<String>,
    pub deadline_unix_ms: u64,
    pub checkpoint: Option<JobCheckpoint>,
    pub invocation_sequence: u32,
    pub step_id: Option<String>,
}
```

Versioned durable command envelope (not a domain event).

Idempotency keys are scoped to `(account, plugin, commandType)` until a
terminal fenced outcome is committed. They are not reusable across accounts.
`deadline_unix_ms` is a guest hint; the host fence/lease is authoritative
and must not be outlived (clock skew across VPS nodes).
The envelope is not independently persisted as opaque bytes across ABI
majors; command `payload_schema_version` and checkpoint schema versions
version the stored pieces.

**Fields**

- `payload_schema_version`: Command payload schema version for [`Self::command_type`](#jobinvocation).
- `invocation_id`: Unique id for this attempt envelope.
- `command_type`: Command type (`stream_copy`, …).
- `payload_json`: JSON payload for that command type.
- `idempotency_key`: Idempotency key (see struct docs for scope).
- `attempt`: 1-based attempt counter.
- `correlation_id`: Correlation id for traces.
- `causation_id`: Optional causation id (prior invocation that produced this one).
- `deadline_unix_ms`: Guest-visible UTC deadline as unix milliseconds.
- `checkpoint`: Bounded, versioned checkpoint from a prior suspension.
- `invocation_sequence`: Resume ordinal; distinct from failure [`Self::attempt`](#jobinvocation).
- `step_id`: Deterministic step identifier within this invocation.

#### JobInvocation::stream_copy

```rust
pub fn stream_copy(job_id: impl Into<String>, payload_json: impl Into<String>) -> Self
```

Builds a v1 `stream_copy` invocation with a far-future deadline.

Tests and accountless helpers use this. Production copy jobs should call
[`Self::stream_copy_from_lease`](#jobinvocationstream_copy_from_lease) so attempt, deadline, and idempotency
come from the claimed fence.

#### JobInvocation::stream_copy_from_lease

```rust
pub fn stream_copy_from_lease(
    lease: JobInvocationLease,
    payload_json: impl Into<String>,
) -> Self
```

Builds a `stream_copy` envelope from a claimed job lease.

`invocation_id` is unique per attempt (`job_id:attempt:generation`).
`idempotency_key` is the durable dedup key and stays stable across
reclaim. `invocation_sequence` is the resume ordinal from the lease
(distinct from failure `attempt`). `deadline_unix_ms` is the lease
expiry as unix milliseconds.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### JobInvocationLease

```rust
pub struct JobInvocationLease {
    pub job_id: String,
    pub attempt: u32,
    pub generation: i64,
    pub dedup_key: String,
    pub deadline_unix_ms: u64,
    pub checkpoint: Option<JobCheckpoint>,
    pub invocation_sequence: u32,
}
```

Claimed-lease fields used to populate a [`JobInvocation`](#jobinvocation).

**Fields**

- `job_id`: Durable job id (`jobs.id`).
- `attempt`: 1-based attempt counter from the claim.
- `generation`: Lease generation from the successful claim.
- `dedup_key`: Queue dedup key; stable across reclaim of the same command.
- `deadline_unix_ms`: Lease expiry as UTC unix milliseconds (guest deadline hint).
- `checkpoint`: Checkpoint restored from a prior [`JobOutcome::Suspended`](#joboutcome).
- `invocation_sequence`: Resume ordinal from the durable payload; distinct from [`Self::attempt`](#jobinvocationlease).

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ListOptions

```rust
pub struct ListOptions {
    pub prefix: String,
    pub cursor: Option<String>,
    pub limit: u32,
    pub with_signatures: bool,
    pub modified_since_ms: Option<u64>,
}
```

Paginated list request.

**Fields**

- `prefix`: Key prefix filter.
- `cursor`: Opaque continuation token.
- `limit`: Requested page size (0 = default).
- `with_signatures`: Hint: fill the signature fields of each [`ObjectInfo`](#objectinfo). The reply's
  [`ListPage::signatures_included`](#listpage) says whether the guest did.
- `modified_since_ms`: Hint: only objects modified at or after this UTC unix millisecond.
  The reply's [`ListPage::modified_since_applied`](#listpage) says whether the
  guest filtered; when it did not, the page is unfiltered.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ListPage

```rust
pub struct ListPage {
    pub objects: Vec<ObjectInfo>,
    pub next_cursor: Option<String>,
    pub signatures_included: bool,
    pub modified_since_applied: bool,
}
```

One page of keys.

Cursors are opaque. Missing/stale cursors must return `invalid_cursor`,
never silently restart at page one. Concurrent mutation is weakly
consistent unless a backend snapshot is documented.

**Fields**

- `objects`: Objects in this page.
- `next_cursor`: Continuation token; `None` when this is the last page.
- `signatures_included`: True when every entry carries the signature fields the backend has
  ([`ListOptions::with_signatures`](#listoptions) honoured).
- `modified_since_applied`: True when the guest left out objects modified before
  [`ListOptions::modified_since_ms`](#listoptions); false means the page is unfiltered.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObjectInfo

```rust
pub struct ObjectInfo {
    pub key: String,
    pub size: u64,
    pub etag: Option<String>,
    pub modified_at_ms: Option<u64>,
    pub version_id: Option<String>,
    pub signature: Option<String>,
}
```

Object listing entry.

The signature fields are filled only when the listing was asked for them
([`ListOptions::with_signatures`](#listoptions)) and the backend has them
([`ListPage::signatures_included`](#listpage)).

**Fields**

- `key`: Object key.
- `size`: Size in bytes.
- `etag`: Opaque backend entity tag, when the backend has one.
- `modified_at_ms`: Last modification time in UTC unix milliseconds, when known.
- `version_id`: Backend object version id (versioned buckets), when there is one.
- `signature`: Opaque change signature: an unchanged value means the object did not
  change. Backend-defined; compare only values from the same backend.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObjectMetadata

```rust
pub struct ObjectMetadata {
    pub key: String,
    pub size: u64,
    pub content_type: Option<String>,
    pub etag: Option<String>,
    pub sha256: Option<Vec<u8>>,
    pub modified_at_ms: Option<u64>,
    pub version_id: Option<String>,
    pub signature: Option<String>,
}
```

Metadata without a body.

**Fields**

- `key`: Object key.
- `size`: Size in bytes.
- `content_type`: MIME type when known.
- `etag`: Opaque etag when the backend provides one.
- `sha256`: SHA-256 digest when computed.
- `modified_at_ms`: Last modification time in UTC unix milliseconds, when known.
- `version_id`: Backend object version id (versioned buckets), when there is one.
- `signature`: Opaque change signature, as [`ObjectInfo::signature`](#objectinfo).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### OidcClientTemplate

```rust
pub struct OidcClientTemplate {
    pub client_id: String,
    pub display_name: String,
    pub callback_path: String,
    pub public_client: bool,
    pub default_scopes: Vec<String>,
    pub issue_refresh_token: bool,
    pub origin_config_key: String,
}
```

Plugin-declared Bookclerk-as-IdP relying-party template.

The host materializes `oidc_clients` rows. Plugins never mint tokens.
`origin_config_key` is a dotted config path such as
`integrations.audiobookshelf.base_url`.

**Fields**

- `client_id`: Stable OAuth `client_id` registered with Bookclerk's authorization server.
- `display_name`: Operator-facing card title.
- `callback_path`: Path appended to the plugin origin (e.g. `/auth/openid/callback`).
- `public_client`: When true, the client is public PKCE (no secret).
- `default_scopes`: Scopes offered on first materialization (`openid` / `profile` typical).
- `issue_refresh_token`: When true, `/oidc/token` may issue refresh tokens for new rows.
- `origin_config_key`: Dotted config key that supplies the player origin.

#### OidcClientTemplate::scopes_or_default

```rust
pub fn scopes_or_default(&self) -> Vec<String>
```

Scopes used when the guest omitted `defaultScopes`.

#### OidcClientTemplate::display_name_or_id

```rust
pub fn display_name_or_id(&self) -> &str
```

Card title, falling back to `client_id`.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PluginDescribe

```rust
pub struct PluginDescribe {
    pub api_version: u32,
    pub id: String,
    pub display_name: Option<String>,
    pub rpc_features: Vec<String>,
    pub scalar_limits: ScalarLimitsDto,
    pub capabilities: PluginCapabilities,
    pub portal_auth_mode: PortalAuthMode,
    pub password_env_var: Option<String>,
    pub aliases: Vec<String>,
    pub sort_key: u32,
    pub brand: Option<Brand>,
    pub config_options: Vec<ConfigOption>,
    pub cli: CliSchema,
    pub catalog: CatalogCapabilities,
    pub media: MediaSupport,
}
```

Guest identity returned by `PluginWorker.describe` (the adapter merges the manifest projection over the author `describe()`).

Every field is a typed Cap'n Proto field of `PluginDescribe`; there is no
side-channel JSON. Storefront UI extras (`brand`, `config_options`,
`portal_auth_mode`, ...) are empty / default for kinds that do not use them.

**Fields**

- `api_version`: Must equal [`crate::limits::PRODUCT_API_VERSION`](#product_api_version).
- `id`: Plugin id matching `plugin.toml`.
- `display_name`: Optional UI name.
- `rpc_features`: Accepted RPC features (intersection with the host offer).
- `scalar_limits`: Effective numeric limits.
- `capabilities`: Typed capability declaration (entrypoints, event consumers/producers,
  jobs, database and named bindings). The host compares it with the
  verified `plugin.toml` and the operator grant; widening is rejected.
- `portal_auth_mode`: Portal Accounts connect mode for storefronts.
- `password_env_var`: Reserved wire field: hosts ignore it. Passwords reach a guest only as
  sealed secrets from Accounts, never from the environment.
- `aliases`: Alternate ids accepted for config / CLI targeting.
- `sort_key`: UI sort weight among peers of the same kind; lower sorts first.
- `brand`: Portal brand; `None` when the guest has no brand (wire `brand.id` is
  empty) and the host renders a neutral fallback.
- `config_options`: Discoverable config option groups for source UIs.
- `cli`: Embedded CLI schema (same shape as `cliDescribe`); empty when unused.
- `catalog`: Catalog behaviours a storefront declares (ISBN detail lookup, ...);
  all false for other kinds and for storefronts that declare none.
- `media`: The work kinds and carriers the plugin lists and fetches. Required
  (non-empty) for storefronts and metadata providers and equal to the
  manifest's `[media]` table; empty for every other plugin.

#### PluginDescribe::has_entrypoint

```rust
pub fn has_entrypoint(&self, entrypoint: Entrypoint) -> bool
```

True when the guest exports the named [`Entrypoint`](../bookclerk_plugin_abi_wire/generated.md#entrypoint).

#### PluginDescribe::consumes_event

```rust
pub fn consumes_event(&self, event_type: &str) -> bool
```

True when the guest's default entrypoint consumes `event_type`.

#### PluginDescribe::runs_job

```rust
pub fn runs_job(&self, job_type: &str) -> bool
```

True when the guest's default entrypoint runs jobs of `job_type`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PutResult

```rust
pub struct PutResult {
    pub key: String,
    pub bytes_written: u64,
    pub etag: Option<String>,
    pub sha256: Option<Vec<u8>>,
    pub modified_at_ms: Option<u64>,
    pub version_id: Option<String>,
    pub signature: Option<String>,
    pub condition_checked_first: bool,
}
```

Result of a streamed put.

**Fields**

- `key`: Object key written.
- `bytes_written`: Bytes accepted.
- `etag`: Backend etag when available.
- `sha256`: Digest of the written body when computed.
- `modified_at_ms`: Modification time of the stored object in UTC unix milliseconds,
  when known.
- `version_id`: Version id of the stored object, when there is one.
- `signature`: Change signature of the stored object, so the host can recognise its
  own write in a later listing.
- `condition_checked_first`: True when a conditional write's condition was checked by a probe
  before an unconditional write instead of being enforced by the
  service, so the write was not atomic (a writer in between can be
  overwritten). False for plain writes and enforced conditions.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### QueryPage

```rust
pub struct QueryPage {
    pub rows_json: String,
    pub next_cursor: Option<String>,
}
```

Bounded query page for host-internal SeaORM session helpers (not Cap'n ABI).

**Fields**

- `rows_json`: JSON-encoded rows.
- `next_cursor`: Continuation token.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ScalarLimitsDto

```rust
pub struct ScalarLimitsDto {
    pub max_scalar_bytes: u32,
    pub max_stream_window_bytes: u32,
    pub max_list_page: u32,
}
```

Wire form of [`ScalarLimits`](#scalarlimits).

**Fields**

- `max_scalar_bytes`: Max ordinary RPC value size in bytes.
- `max_stream_window_bytes`: Max `ByteSource.pull` window in bytes.
- `max_list_page`: Max objects per list page.

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `From<ScalarLimits>`, `From<ScalarLimitsDto>`, `PartialEq`, `Serialize`

### WriteOptions

```rust
pub struct WriteOptions {
    pub content_type: Option<String>,
    pub content_length: Option<u64>,
    pub sha256: Option<Vec<u8>>,
    pub commit_token: Option<String>,
    pub stage_only: bool,
    pub if_match: Option<String>,
    pub if_none_match: bool,
}
```

Write options for `Destination.put`.

**Fields**

- `content_type`: MIME type.
- `content_length`: Known length; omit when unknown.
- `sha256`: Expected SHA-256 of the body.
- `commit_token`: Destination-side stage-and-publish token. Empty means a one-shot put.
- `stage_only`: When true, `put` stages remotely and does not publish until `commit`.
- `if_match`: Conditional write: publish only while the stored object's etag equals
  this value, else fail with `conflict`. Sent only to a guest that
  declares `storage.conditionalWrite`.
- `if_none_match`: Conditional write: publish only when no object exists at the key,
  else fail with `conflict`. Sent only to a guest that declares
  `storage.conditionalWrite`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ChangesPage

```rust
pub struct ChangesPage {
    pub changes: Vec<ObjectChange>,
    pub cursor: String,
    pub more: bool,
    pub complete: bool,
    pub live_watch: bool,
    pub feed_off: bool,
}
```

One page of [`crate::Destination::changes`](#destinationchanges).

**Fields**

- `changes`: Changes since the request's cursor, oldest first. A key may repeat.
- `cursor`: Cursor for the next call; never empty.
- `more`: True when more changes are ready now.
- `complete`: False when the feed may have missed changes since the request's
  cursor; the host then backs it with a full listing.
- `live_watch`: True when the running guest produces the feed itself (a filesystem
  watcher), so stopping it would lose changes. The host keeps such a
  guest awake while `complete` stays true, and honours this only from
  the first-party storage plugins it starts on demand. Durable feeds
  leave it false.
- `feed_off`: True when the destination has no change feed or its feed is off:
  the page carries no changes, and the host lists on its regular
  schedule instead of treating the page as a gap.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ChangesRequest

```rust
pub struct ChangesRequest {
    pub cursor: Option<String>,
    pub limit: u32,
}
```

Argument of [`crate::Destination::changes`](#destinationchanges).

**Fields**

- `cursor`: [`ChangesPage::cursor`](#changespage) from the previous call; `None` asks for the
  current position (a page with a cursor and no changes).
- `limit`: Requested changes per page, clamped to [`MAX_CHANGES_PAGE`](#max_changes_page); zero
  means guest default.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### KeyOutcome

```rust
pub struct KeyOutcome {
    pub key: String,
    pub error: Option<PluginError>,
}
```

Outcome for one key of a batch call.

**Fields**

- `key`: The key this outcome is for (the source key for moves).
- `error`: The failure for this key; `None` when it succeeded.

#### KeyOutcome::ok

```rust
pub fn ok(key: impl Into<String>) -> Self
```

A successful outcome for `key`.

#### KeyOutcome::failed

```rust
pub fn failed(key: impl Into<String>, error: PluginError) -> Self
```

A failed outcome for `key`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### KeyPair

```rust
pub struct KeyPair {
    pub from: String,
    pub to: String,
}
```

One source and target key (or prefix).

**Fields**

- `from`: Source key or prefix.
- `to`: Target key or prefix.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MoveManyPage

```rust
pub struct MoveManyPage {
    pub results: Vec<KeyOutcome>,
    pub next_cursor: Option<String>,
    pub atomic: bool,
    pub objects_moved: u64,
}
```

One page of [`crate::Destination::move_many`](#destinationmove_many) progress.

**Fields**

- `results`: Outcomes in request order. A prefix move done in one step may report
  a single outcome keyed by the source prefix.
- `next_cursor`: Prefix form: cursor for the next call; `None` when every object moved.
- `atomic`: True when every move in this page was atomic.
- `objects_moved`: Objects moved in this page.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### MoveManyRequest

```rust
pub struct MoveManyRequest {
    pub target: MoveManyTarget,
    pub cursor: Option<String>,
    pub limit: u32,
    pub options: MoveOptions,
}
```

Argument of [`crate::Destination::move_many`](#destinationmove_many).

**Fields**

- `target`: Explicit pairs or a prefix.
- `cursor`: Prefix form: [`MoveManyPage::next_cursor`](#movemanypage) from the previous call;
  `None` starts. Ignored for pairs.
- `limit`: Prefix form: objects to move in this call, clamped to
  [`MAX_BATCH_KEYS`](#max_batch_keys); zero means guest default.
- `options`: Overwrite rule applied to every move (`if_source_match` is ignored).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MoveOptions

```rust
pub struct MoveOptions {
    pub no_overwrite: bool,
    pub if_source_match: Option<String>,
}
```

Options for [`crate::Destination::move_object`](#destinationmove_object) and
[`crate::Destination::move_many`](#destinationmove_many). Fields are only ever appended.

**Fields**

- `no_overwrite`: Fail with `conflict` instead of replacing an object at the target.
- `if_source_match`: Single moves only: move only while the source's etag equals this
  value, else fail with `conflict`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MoveResult

```rust
pub struct MoveResult {
    pub atomic: bool,
    pub already_moved: bool,
}
```

How a single move was done.

**Fields**

- `atomic`: True when the backend moved atomically (a rename): no reader saw the
  object at both keys or at neither.
- `already_moved`: True when the source was already gone and the target present, as
  when a move is repeated after a restart. The move counts as done.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObjectChange

```rust
pub struct ObjectChange {
    pub key: String,
    pub kind: ObjectChangeKind,
    pub info: Option<ObjectInfo>,
}
```

One entry of a change feed.

**Fields**

- `key`: Object key, relative to the destination root.
- `kind`: What happened to it.
- `info`: Listing fields after the change when the feed carries them.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Enums

### PluginMigrationOp

```rust
pub enum PluginMigrationOp {
    Schema(String),
    Data(String),
}
```

One already-separated BookclerkSQL operation in a registered migration.

**Variants**

- `Schema`: Admitted schema DDL (`CREATE` / `DROP` / index).
- `Data`: Admitted data DML (`INSERT` / `UPDATE` / `DELETE`).

#### PluginMigrationOp::sql

```rust
pub fn sql(&self) -> &str
```

Canonical BookclerkSQL for this operation.

#### PluginMigrationOp::is_schema

```rust
pub fn is_schema(&self) -> bool
```

True when this operation is classified as schema DDL.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ActivityCodec

```rust
pub enum ActivityCodec {
    Edit,
    Query,
    Page,
    PatronList,
    PatronLink,
    RedeemCode,
}
```

Which Cap'n Proto struct [`roundtrip_activity_message`](#roundtrip_activity_message) decodes.

**Variants**

- `Edit`: `ActivityEdit`, which the host decodes from a guest.
- `Query`: `ActivityQuery`, which the host decodes from a guest.
- `Page`: `ActivityPage`, which a guest decodes from the host.
- `PatronList`: `PatronListParams`, which the host decodes from a guest.
- `PatronLink`: `PatronLinkParams`, which the host decodes from a guest.
- `RedeemCode`: `RedeemCodeParams`, which the host decodes from a guest.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### ActivityWireMessage

```rust
pub enum ActivityWireMessage {
    Edit(ActivityEdit),
    Query(ActivityQuery),
    Page(ActivityPage),
    PatronList(PatronListParams),
    PatronLink(PatronLinkParams),
    RedeemCode(RedeemCodeParams),
}
```

A value [`roundtrip_activity_message`](#roundtrip_activity_message) decoded.

**Variants**

- `Edit`: A decoded `ActivityEdit`.
- `Query`: A decoded `ActivityQuery`.
- `Page`: A decoded `ActivityPage`.
- `PatronList`: A decoded `PatronListParams`.
- `PatronLink`: A decoded `PatronLinkParams`.
- `RedeemCode`: A decoded `RedeemCodeParams`.

Implements: `Clone`, `Debug`, `PartialEq`

### EventReadCodec

```rust
pub enum EventReadCodec {
    Request,
    Page,
}
```

Which `EVENTS.read` Cap'n Proto struct [`roundtrip_event_read_message`](#roundtrip_event_read_message)
decodes.

**Variants**

- `Request`: `EventReadRequest`, which the host decodes from a guest.
- `Page`: `EventReadPage`, which a guest decodes from the host.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### EventReadMessage

```rust
pub enum EventReadMessage {
    Request(EventReadRequest),
    Page(EventReadPage),
}
```

A value [`roundtrip_event_read_message`](#roundtrip_event_read_message) decoded.

**Variants**

- `Request`: A decoded `EventReadRequest`.
- `Page`: A decoded `EventReadPage`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### SocketCodec

```rust
pub enum SocketCodec {
    ConnectRequest,
    Message,
    Heartbeat,
}
```

Which socket Cap'n Proto struct [`roundtrip_socket_message`](#roundtrip_socket_message) decodes.

**Variants**

- `ConnectRequest`: `SocketConnectRequest`, which the host decodes from a guest.
- `Message`: `SocketMessage`, which a guest decodes from the host (and the host
  decodes from the broker before delivery).
- `Heartbeat`: `SocketHeartbeat`, which the host decodes from a guest and the broker
  from the host.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### SocketWireMessage

```rust
pub enum SocketWireMessage {
    ConnectRequest(SocketConnectRequest),
    Message(SocketMessage),
    Heartbeat(SocketHeartbeat),
}
```

A value [`roundtrip_socket_message`](#roundtrip_socket_message) decoded.

**Variants**

- `ConnectRequest`: A decoded `SocketConnectRequest`.
- `Message`: A decoded `SocketMessage`.
- `Heartbeat`: A decoded `SocketHeartbeat`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### WebhookCodec

```rust
pub enum WebhookCodec {
    PullRequest,
    AckRequest,
    Delivery,
    Request,
    Response,
}
```

Which webhook Cap'n Proto struct [`roundtrip_webhook_message`](#roundtrip_webhook_message) decodes.

**Variants**

- `PullRequest`: `WebhookPullRequest`, which the host decodes from a guest.
- `AckRequest`: `WebhookAckRequest`, which the host decodes from a guest.
- `Delivery`: `WebhookDelivery`, which a guest decodes from the host.
- `Request`: `WebhookRequest`, which a guest decodes from the host.
- `Response`: `WebhookResponse`, which the host decodes from a guest.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### WebhookWireMessage

```rust
pub enum WebhookWireMessage {
    PullRequest(WebhookPullRequest),
    AckRequest(WebhookAckRequest),
    Delivery(WebhookDelivery),
    Request(WebhookRequest),
    Response(WebhookResponse),
}
```

A value [`roundtrip_webhook_message`](#roundtrip_webhook_message) decoded.

**Variants**

- `PullRequest`: A decoded `WebhookPullRequest`.
- `AckRequest`: A decoded `WebhookAckRequest`.
- `Delivery`: A decoded `WebhookDelivery`.
- `Request`: A decoded `WebhookRequest`.
- `Response`: A decoded `WebhookResponse`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### EventResult

```rust
pub enum EventResult {
    Ack,
    Retry { retry_at_unix_ms: u64, reason: String },
    Reject { reason: String },
    DeadLetter { reason: String },
    Suspended { checkpoint_json: String, checkpoint_schema_version: u32, wake_at_unix_ms: u64, wake_on_event_type: String, wake_on_filter_json: String },
}
```

Per-event result of [`crate::EventConsumer::event`](#eventconsumerevent).

**Variants**

- `Ack`: Event processed.
- `Retry`: Transient failure; retry after `retry_at_unix_ms`.
  - `retry_at_unix_ms`: UTC unix-ms hint.
  - `reason`: Operator-facing reason.
- `Reject`: Permanent rejection.
  - `reason`: Operator-facing reason.
- `DeadLetter`: Poison; do not redeliver.
  - `reason`: Operator-facing reason.
- `Suspended`: Durable sleep: persist checkpoint, release the process, resume later.
  - `checkpoint_json`: Bounded checkpoint JSON (must be ≤ [`MAX_CHECKPOINT_BYTES`](#max_checkpoint_bytes)).
  - `checkpoint_schema_version`: Checkpoint schema version.
  - `wake_at_unix_ms`: UTC unix-ms wake hint.
  - `wake_on_event_type`: Event type that can wake this sleep; empty = timestamp-only.
  - `wake_on_filter_json`: Host-owned payload object filter JSON; empty = type only.

#### EventResult::from_json_value

```rust
pub fn from_json_value(value: &Value) -> Result<Self>
```

Decode JSON `{"kind":"ack"|…}`. Missing or unknown `kind` is an error.

##### Errors

Returns [`crate::PluginErrorCode::InvalidParams`](../bookclerk_plugin_abi_wire/error.md#pluginerrorcode) when the payload is not
a tagged [`EventResult`](#eventresult), or [`crate::PluginErrorCode::PayloadTooLarge`](../bookclerk_plugin_abi_wire/error.md#pluginerrorcode)
when a `suspended` checkpoint exceeds [`MAX_CHECKPOINT_BYTES`](#max_checkpoint_bytes).

#### EventResult::from_json_str

```rust
pub fn from_json_str(raw: &str) -> Result<Self>
```

Decode a JSON object string as [`EventResult`](#eventresult).

##### Errors

Same as [`Self::from_json_value`](#eventresultfrom_json_value).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### JobOutcome

```rust
pub enum JobOutcome {
    Completed { message: String, bytes_copied: u64 },
    Retryable { message: String, retry_after_unix_ms: Option<u64> },
    Rejected { message: String },
    Cancelled { message: String },
    Suspended { checkpoint: JobCheckpoint, wake_at_unix_ms: u64 },
}
```

Outcome of [`crate::JobRunner::job`](#jobrunnerjob).

Suspension is durable only after Bookclerk atomically commits the fenced
outcome. Open streams and process memory do not survive.

**Variants**

- `Completed`: Handler finished successfully.
  - `message`: Operator-facing summary.
  - `bytes_copied`: Bytes copied when this was a stream copy.
- `Retryable`: Transient failure; host may retry after `retry_after_unix_ms`.
  - `message`: Operator-facing summary.
  - `retry_after_unix_ms`: Optional UTC unix-ms hint for the next attempt.
- `Rejected`: Permanent rejection (do not retry the same payload).
  - `message`: Operator-facing summary.
- `Cancelled`: Cancelled by host fence / guest abort.
  - `message`: Operator-facing summary.
- `Suspended`: Durable pause; resume with `checkpoint` after `wake_at_unix_ms`.
  - `checkpoint`: Checkpoint to restore on wake.
  - `wake_at_unix_ms`: UTC unix-ms wake hint.

#### JobOutcome::is_terminal

```rust
pub fn is_terminal(&self) -> bool
```

True when the host should treat the invocation as finished.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MoveManyTarget

```rust
pub enum MoveManyTarget {
    Pairs(Vec<KeyPair>),
    Prefix(KeyPair),
}
```

What a [`MoveManyRequest`](#movemanyrequest) moves.

**Variants**

- `Pairs`: Explicit, independent moves; at most [`MAX_BATCH_KEYS`](#max_batch_keys).
- `Prefix`: Every object under `from` moves under `to`, keeping the rest of its
  key. Paged through [`MoveManyRequest::cursor`](#movemanyrequest).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObjectChangeKind

```rust
pub enum ObjectChangeKind {
    Changed,
    Upserted,
    Removed,
}
```

What happened to an object in a change feed.

**Variants**

- `Changed`: Something changed; probe the key to learn what. Unknown wire codes
  read as this.
- `Upserted`: The object was created or rewritten.
- `Removed`: The object was removed.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### StorageReply

```rust
pub enum StorageReply {
    MoveMany(MoveManyPage),
    DeleteMany(Vec<KeyOutcome>),
    HeadMany(Vec<Option<ObjectMetadata>>),
    Changes(ChangesPage),
    List(ListPage),
    TranslateKeys(Vec<String>),
    Put(PutResult),
}
```

A guest reply the `storage_reply` fuzz target decodes.

**Variants**

- `MoveMany`: A `moveMany` page.
- `DeleteMany`: `deleteMany` outcomes.
- `HeadMany`: `headMany` probes.
- `Changes`: A `changes` page.
- `List`: A `list` page.
- `TranslateKeys`: `translateKeys` keys.
- `Put`: A streamed `put` result.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### StorageReplyKind

```rust
pub enum StorageReplyKind {
    MoveMany,
    DeleteMany,
    HeadMany,
    Changes,
    List,
    TranslateKeys,
    Put,
}
```

Which reply [`decode_storage_reply_bytes`](#decode_storage_reply_bytes) reads.

**Variants**

- `MoveMany`: `MoveManyPage`.
- `DeleteMany`: `DeleteManyResult`.
- `HeadMany`: `HeadManyResult`.
- `Changes`: `ChangesPage`.
- `List`: `ListPage`.
- `TranslateKeys`: `TranslateKeysResult`.
- `Put`: `PutResult`.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### capnp_u32_len

```rust
pub fn capnp_u32_len(len: usize, what: &str) -> Result<u32>
```

Converts a Rust list length into a Cap'n Proto `UInt32` list size.

#### Errors

Returns `PluginError::payload_too_large` when `len` cannot fit in `u32`.

### plugin_migration_registration_bytes

```rust
pub fn plugin_migration_registration_bytes(migrations: &[PluginMigration]) -> usize
```

Aggregate UTF-8 bytes of ids plus SQL across a complete registration.

### require_plugin_migration_apply_fits

```rust
pub fn require_plugin_migration_apply_fits(
    migration_id: &str,
    operations: usize,
    max_statements: u32,
) -> Result<()>
```

Rejects a plugin migration whose apply batch does not fit an adapter's
advertised `maxStatements`.

The host applies each pending migration as one atomic batch of its
`operations` plus [`PLUGIN_MIGRATION_APPLY_OVERHEAD`](#plugin_migration_apply_overhead) statements, so a
migration with more than `max_statements - 3` operations cannot run as
one transaction on that adapter. `max_statements` of `0` means the adapter
sets no cap.

#### Arguments

* `migration_id` - The migration's registered id, named in the error.
* `operations` - How many operations the migration has.
* `max_statements` - The adapter's advertised `maxStatements`.

#### Errors

Returns `PluginError::limit_exceeded` for `maxStatements`, whose message
tells the author to split the migration.

### require_plugin_migration_json_lists

```rust
pub fn require_plugin_migration_json_lists(value: &Value) -> Result<()>
```

Rejects JSON `databaseMigrations` list sizes before deserializing operations.

Walks nested `operations` array lengths only; does not construct
[`PluginMigration`](#pluginmigration) values. Call this before `serde_json::from_value`.

#### Errors

Returns `PluginError::payload_too_large` when migration count, operations
per migration, or total operations exceed ABI limits.

### require_plugin_migration_registration

```rust
pub fn require_plugin_migration_registration(migrations: &[PluginMigration]) -> Result<()>
```

Rejects a plugin migration registration that exceeds RPC resource limits.

Call this before encoding a Cap'n Proto / JSON reply and while decoding,
before semantic BookclerkSQL proof. Limits:

- migration count: [`MAX_LIST_PAGE`](#max_list_page)
- operations per migration: [`MAX_PLUGIN_MIGRATION_OPS`](#max_plugin_migration_ops)
- total operations: [`MAX_PLUGIN_MIGRATION_TOTAL_OPS`](#max_plugin_migration_total_ops)
- each SQL text: [`MAX_SCALAR_BYTES`](#max_scalar_bytes)
- aggregate id + SQL bytes: [`MAX_PLUGIN_MIGRATION_REGISTRATION_BYTES`](#max_plugin_migration_registration_bytes)

Total operations are checked before walking SQL text so a registration of
many tiny operations is rejected without treating the 256 KiB text budget
as a heap bound.

#### Errors

Returns `PluginError::payload_too_large` when any limit is exceeded.

### canonical_execute_request_hash

```rust
pub fn canonical_execute_request_hash(req: &ExecuteRequest) -> Result<String>
```

SHA-256 hex of the Cap'n-encoded request with transport metadata cleared.

`operationId`, `requestHash`, and `deadlineUnixMs` are not part of the
digest: a retry of the same mutation may mint a remaining deadline without
hash-conflicting. The trusted host stamps `requestHash` after validation
so guests cannot collide unrelated mutations on one idempotency key.

#### Errors

Returns `PluginError::internal` when the message cannot be serialized.

### decode_db_capabilities_reply_bytes

```rust
pub fn decode_db_capabilities_reply_bytes(bytes: &[u8]) -> Result<DbCapabilities>
```

Decodes a standalone Cap'n `DbCapabilitiesReply` message.

#### Errors

Returns the guest [`PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror) on `err`, or a decode failure on `ok`.

### decode_db_value_bytes

```rust
pub fn decode_db_value_bytes(bytes: &[u8]) -> Result<DbValue>
```

Decodes a standalone Cap'n `DbValue` message.

#### Errors

Returns when the buffer is not a valid unpacked `DbValue`.

### decode_execute_request_bytes

```rust
pub fn decode_execute_request_bytes(bytes: &[u8]) -> Result<ExecuteRequest>
```

Decodes a standalone Cap'n `ExecuteRequest` message.

#### Errors

Returns when the buffer is not a valid unpacked `ExecuteRequest`.

### decode_execute_result_reply_bytes

```rust
pub fn decode_execute_result_reply_bytes(bytes: &[u8]) -> Result<ExecuteReply>
```

Decodes a standalone Cap'n `ExecuteAtomicReply` message.

#### Errors

Returns the guest [`PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror) on `err`, or a decode failure on `ok`.

### decode_execute_stream_frame_bytes

```rust
pub fn decode_execute_stream_frame_bytes(
    bytes: &[u8],
    max_bytes: u32,
) -> Result<ExecuteStreamFrame>
```

Decodes one standalone `ExecuteStreamFrame` message whose traversal is
capped at `max_bytes` (at least the scalar ceiling).

#### Errors

Returns when the buffer is not one valid unpacked frame.

### decode_notifications_reply_bytes

```rust
pub fn decode_notifications_reply_bytes(bytes: &[u8]) -> Result<DbNotifications>
```

Decodes a standalone Cap'n `DbNotificationsReply` message, as the host
reads a guest's `awaitNotifications` answer.

#### Errors

Returns the guest [`PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror) on `err`, or a decode failure on `ok`.

### decode_staged_commit_reply_bytes

```rust
pub fn decode_staged_commit_reply_bytes(bytes: &[u8]) -> Result<StagedUnitCommit>
```

Decodes a standalone Cap'n `StagedUnitCommitReply` message, as the host
reads a guest's `commitStagedUnit` answer.

#### Errors

Returns the guest [`PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror) on `err`, or a decode failure on `ok`.

### decode_subscription_reply_bytes

```rust
pub fn decode_subscription_reply_bytes(bytes: &[u8]) -> Result<DbSubscriptionId>
```

Decodes a standalone Cap'n `DbSubscriptionReply` message, as the host
reads a guest's `subscribe` answer.

#### Errors

Returns the guest [`PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror) on `err`, or a decode failure (an empty
or oversized id included) on `ok`.

### decode_unit_handle_reply_bytes

```rust
pub fn decode_unit_handle_reply_bytes(bytes: &[u8]) -> Result<DbUnitHandle>
```

Decodes a standalone Cap'n `DbUnitHandleReply` message, as the host reads
a guest's `openReadView` / `openStagedUnit` answer.

#### Errors

Returns the guest [`PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror) on `err`, or a decode failure (an empty
handle id included) on `ok`.

### encoded_db_capabilities_reply_bytes

```rust
pub fn encoded_db_capabilities_reply_bytes(
    outcome: Result<DbCapabilities>,
) -> Result<Vec<u8>>
```

Encodes a standalone Cap'n `DbCapabilitiesReply` (`ok` or `err`).

Carries a `GuestDatabase.limits` answer over the workerd granted HTTP
channel (`GET /db/limits`).

#### Errors

Returns `PluginError::internal` when the message cannot be serialized.

### encoded_db_value_bytes

```rust
pub fn encoded_db_value_bytes(v: &DbValue) -> Result<Vec<u8>>
```

Encodes a standalone Cap'n `DbValue` message (unpacked stream).

#### Errors

Returns `PluginError::invalid_params` when a [`DbValue::Text`](../bookclerk_plugin_abi_sql/db_value.md#dbvalue) contains
U+0000, or `PluginError::internal` when the message cannot be serialized.

### encoded_db_value_len

```rust
pub fn encoded_db_value_len(v: &DbValue) -> Result<usize>
```

Length in bytes of [`encoded_db_value_bytes`](#encoded_db_value_bytes)'s output, worked out from
the value instead of encoding it.

A bind's payload size is checked against `maxPayloadBytes` for every
statement, so this runs once per bind. Encoding each value allocated
and zeroed a fresh 8 KiB first segment; the layout is fixed, so the
size follows from the value alone: the one-segment table (8 bytes), the
root pointer (one word), the `DbValue` struct (its data and pointer
words), and for TEXT the bytes plus their NUL terminator, or for BLOB
the bytes, each rounded up to whole words.

#### Errors

Returns `PluginError::invalid_params` when a [`DbValue::Text`](../bookclerk_plugin_abi_sql/db_value.md#dbvalue) contains
U+0000, as [`encoded_db_value_bytes`](#encoded_db_value_bytes) does.

### encoded_execute_reply_bytes

```rust
pub fn encoded_execute_reply_bytes(reply: &ExecuteReply) -> Result<Vec<u8>>
```

Encodes a standalone Cap'n `ExecuteReply` message (unpacked stream).

#### Errors

Returns `PluginError::invalid_params` when a TEXT cell contains U+0000,
or `PluginError::internal` when the message cannot be serialized.

### encoded_execute_request_bytes

```rust
pub fn encoded_execute_request_bytes(req: &ExecuteRequest) -> Result<Vec<u8>>
```

Encodes a standalone Cap'n `ExecuteRequest` message (unpacked stream).

#### Errors

Returns `PluginError::invalid_params` when SQL or TEXT binds contain
U+0000, or `PluginError::internal` when the message cannot be serialized.

### encoded_execute_result_reply_bytes

```rust
pub fn encoded_execute_result_reply_bytes(
    outcome: Result<ExecuteReply>,
) -> Result<Vec<u8>>
```

Encodes a standalone Cap'n `ExecuteAtomicReply` (`ok` or `err`).

#### Errors

Returns `PluginError::internal` when the message cannot be serialized.

### encoded_execute_stream_frame_bytes

```rust
pub fn encoded_execute_stream_frame_bytes(frame: &ExecuteStreamFrame) -> Result<Vec<u8>>
```

Encodes one standalone `ExecuteStreamFrame` message (unpacked stream, one
segment).

#### Errors

Returns `PluginError::invalid_params` when a TEXT cell contains U+0000,
or `PluginError::internal` when the message cannot be serialized.

### encoded_notifications_reply_bytes

```rust
pub fn encoded_notifications_reply_bytes(
    outcome: Result<DbNotifications>,
) -> Result<Vec<u8>>
```

Encodes a standalone Cap'n `DbNotificationsReply` message (fuzz seeds and
tests).

#### Errors

Returns `PluginError::internal` when the message cannot be serialized.

### encoded_staged_commit_reply_bytes

```rust
pub fn encoded_staged_commit_reply_bytes(
    outcome: Result<StagedUnitCommit>,
) -> Result<Vec<u8>>
```

Encodes a standalone Cap'n `StagedUnitCommitReply` message (fuzz seeds and
tests).

#### Errors

Returns `PluginError::internal` when the message cannot be serialized.

### encoded_statement_result_bytes

```rust
pub fn encoded_statement_result_bytes(stmt: &StatementResult) -> Result<Vec<u8>>
```

Encodes a standalone Cap'n `StatementResult` message (unpacked stream).

Used to enforce negotiated `maxResultBytes` against the actual wire size of
one statement before COMMIT.

#### Errors

Returns `PluginError::invalid_params` when a TEXT cell contains U+0000,
or `PluginError::internal` when the message cannot be serialized.

### encoded_subscription_reply_bytes

```rust
pub fn encoded_subscription_reply_bytes(
    outcome: Result<DbSubscriptionId>,
) -> Result<Vec<u8>>
```

Encodes a standalone Cap'n `DbSubscriptionReply` message (fuzz seeds and
tests).

#### Errors

Returns `PluginError::internal` when the message cannot be serialized.

### encoded_unit_handle_reply_bytes

```rust
pub fn encoded_unit_handle_reply_bytes(outcome: Result<DbUnitHandle>) -> Result<Vec<u8>>
```

Encodes a standalone Cap'n `DbUnitHandleReply` message (fuzz seeds and
tests).

#### Errors

Returns `PluginError::internal` when the message cannot be serialized.

### negotiate_rpc_features

```rust
pub fn negotiate_rpc_features(
    host_offers: &[&str],
    guest_accepts: &[String],
) -> Result<Vec<String>>
```

Intersects host-offered and guest-accepted feature lists.

#### Errors

Returns a message when a required feature is missing or the guest offers an
unsafe combination (streams without scalar limits).

### read_all

```rust
pub async fn read_all(body: Pin<Box<dyn AsyncRead + Send>>) -> Result<Vec<u8>>
```

Reads a small transferred body, stopping at [`crate::MAX_SCALAR_BYTES`](#max_scalar_bytes).

This is not a media reader. A longer body is `PluginError::payload_too_large`
and the extra bytes are not retained.

#### Errors

Returns `PluginError::payload_too_large` or an I/O error mapped as
`PluginError::internal`.

### stream_copy_keys

```rust
pub async fn stream_copy_keys(
    input: &dyn Source,
    output: &dyn Destination,
    spec: &StreamCopySpec,
    invocation: &JobInvocation,
    progress: &dyn ProgressSink,
    cancel: &dyn Cancellation,
) -> Result<JobOutcome>
```

Copies `from` → `to` through granted source/destination streams.

Bytes are staged under a retry-stable `commit_token` then committed after a
best-effort fence check. Publication is at-least-once and idempotent on that
token. Cancellation, a failed cancellation poll, or put/commit failure
aborts the stage. A poll error is not treated as "still running".

#### Errors

Returns a plugin error when open, put, commit, progress reporting, or
cancellation polling fails.

### download_sink_slot

```rust
pub fn download_sink_slot(key: &str, slots: usize) -> Option<usize>
```

Parses a `MediaDownloader.downloadMedia` sink key into the URL index it names.

The guest puts the body for `urls[i]` under the key `i`. Only the
canonical decimal spelling is accepted (`0`, `7`, `31`; never `07`, `+7`,
` 7` or `7.0`), so each index has exactly one key.

#### Arguments

* `key` - The key the guest wrote under (untrusted).
* `slots` - Number of URLs in the request; valid indexes are `0..slots`.

#### Returns

The index, or `None` when `key` is not a canonical index below `slots`.

### max_download_bytes

```rust
pub const fn max_download_bytes(media: RemoteMedia) -> u32
```

Largest body one `MediaDownloader.downloadMedia` URL of `media` may return:
[`MAX_IMAGE_BYTES`](#max_image_bytes) for images, [`MAX_AUDIO_BYTES`](#max_audio_bytes) for audio.

### hint_result

```rust
pub fn hint_result(hint: Option<PurchaseHint>) -> PurchaseHintResult
```

A bare hint as a [`PurchaseHintResult`](../bookclerk_plugin_abi_wire/generated.md#purchasehintresult) with no records.

#### Arguments

* `hint` - The store's answer; `None` when it did not find the title.

### scope_granted

```rust
pub fn scope_granted(granted: &[String], scope: &str) -> bool
```

Whether `granted` approves the consent scope `scope`: by name, or for a
scope limited to one publisher (`plugins.price_dropped@<plugin key>:read`)
through the one for every publisher.

### untried_result

```rust
pub fn untried_result() -> PurchaseHintResult
```

The answer for a title the guest did not get to, or whose lookup the
store did not answer: nothing found, and marked `incomplete`, so the host
asks again instead of taking the title for one the store does not sell.

#### Returns

A result with `incomplete` set and no hint or records.

### byte_source_from_async_read

```rust
pub fn byte_source_from_async_read(
    reader: Pin<Box<dyn AsyncRead + Send>>,
    window: u32,
) -> Client
```

Returns a `ByteSource` client that pulls from `reader`.

### connect_plugin

```rust
pub fn connect_plugin<R, W>(
    reader: R,
    writer: W,
    window: u32,
) -> (PluginClient, RpcSystem<Side>)
where
    R: AsyncRead + Unpin + 'static,
    W: AsyncWrite + Unpin + 'static,
```

Connects as the client side of a two-party vat.

Must run inside a `tokio::task::LocalSet`. The returned [`RpcSystem`](https://docs.rs/capnp_rpc/latest/capnp_rpc/struct.RpcSystem.html) must be
spawned with `tokio::task::spawn_local`.

### connect_socket_broker

```rust
pub fn connect_socket_broker<R, W>(
    reader: R,
    writer: W,
    handler: Arc<dyn SocketHandler>,
) -> (SocketsClient, RpcSystem<Side>)
where
    R: AsyncRead + Unpin + 'static,
    W: AsyncWrite + Unpin + 'static,
```

Connects the host's side of the host-to-broker link (see
[`serve_socket_broker`](#serve_socket_broker)).

Must run inside a `tokio::task::LocalSet`. The returned [`capnp_rpc::RpcSystem`](https://docs.rs/capnp_rpc/latest/capnp_rpc/struct.RpcSystem.html) must
be spawned with `tokio::task::spawn_local`; the link lasts as long as it
runs.

#### Arguments

* `reader` / `writer` - The link to the broker.
* `handler` - Where the broker delivers messages and closes.

#### Returns

The broker's [`Sockets`](#sockets) and the link's RPC system.

### decode_commit_reply_bytes

```rust
pub fn decode_commit_reply_bytes(bytes: &[u8]) -> Result<()>
```

Decodes a standalone `commitTransaction` results message the way the
host decodes an adapter's commit answer, for the `abi_decode` fuzz
target and its corpus replay.

#### Errors

The adapter's typed error, `outcome_unknown` for an answer that says
nothing legible about the engine (see `read_commit_reply`), or
`invalid_params` when the buffer is not a valid unpacked single-segment
message (every framing failure, so none reads as an adapter's answer).

### decode_empty_reply_bytes

```rust
pub fn decode_empty_reply_bytes(bytes: &[u8]) -> Result<()>
```

Decodes a standalone `EmptyReply` message the way the host decodes a
guest's payload-free reply, for the `abi_decode` fuzz target and its
corpus replay.

#### Errors

Returns the guest's [`PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror) for an `err` reply, or a decode
failure when the buffer is not a valid unpacked single-segment message.

### decode_plugin_error_bytes

```rust
pub fn decode_plugin_error_bytes(bytes: &[u8]) -> Result<PluginError>
```

Decodes a standalone `PluginError` message the way the host decodes a
guest's error, for the `abi_decode` fuzz target and its corpus replay.

#### Errors

Returns a decode failure when the buffer is not a valid unpacked
single-segment message; the error itself is the `Ok` value.

### pull_byte_source_to_writer

```rust
pub async fn pull_byte_source_to_writer<W: AsyncWrite + Unpin>(
    source: Client,
    writer: &mut W,
    window: u32,
) -> Result<u64>
```

Pulls `source` into `writer` using bounded windows.

A failed `ByteSource.pull` is returned as [`PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror) — never as a clean
EOF. Destinations must abort rather than commit.

#### Errors

Returns a plugin error when the stream or writer fails.

### read_delete_if_match

```rust
pub fn read_delete_if_match(params: Reader<'_>) -> Result<(String, String)>
```

Reads the exact object key and provider identity for a conditional deletion.
Both fields must be present as nonempty UTF-8. The delegate receives their
original contents, including quotes and other provider-specific syntax.

#### Errors

Returns a plugin error if either field cannot be read or is empty.

### roundtrip_activity_message

```rust
pub fn roundtrip_activity_message(
    codec: ActivityCodec,
    bytes: &[u8],
) -> Result<ActivityWireMessage, RoundTripFailure>
```

Decodes one unpacked message with the codec the RPC server and client
use, then checks that writing and reading it again changes nothing. The
`activity_rpc` fuzz target and its replay test drive this, so they reach
the decoder a peer's bytes do; the caller then applies the
[`crate::activity`](activity.md) checks to the value.

#### Arguments

* `codec` - Which struct the message holds.
* `bytes` - The message, as `capnp::serialize` writes it.

#### Returns

The decoded value.

#### Errors

[`RoundTripFailure::Rejected`](../bookclerk_plugin_abi_wire/generated.md#roundtripfailure) when the bytes do not decode;
[`RoundTripFailure::Codec`](../bookclerk_plugin_abi_wire/generated.md#roundtripfailure) when a decoded value does not survive `write`
then `read` intact.

### roundtrip_event_read_message

```rust
pub fn roundtrip_event_read_message(
    codec: EventReadCodec,
    bytes: &[u8],
) -> Result<EventReadMessage, RoundTripFailure>
```

Decodes one unpacked single-segment `EventReadRequest` or
`EventReadPage` message with the codec the RPC server and client use,
then checks `read(write(v)) == v`. The fuzz target and its replay test
drive this, so they reach the same bounds checks a peer's bytes do.

#### Arguments

* `codec` - Which struct the message holds.
* `bytes` - The message, as `capnp::serialize` writes it.

#### Returns

The decoded value, for the caller to check against its own bounds.

#### Errors

[`RoundTripFailure::Rejected`](../bookclerk_plugin_abi_wire/generated.md#roundtripfailure) when the bytes do not decode or break a
bound; [`RoundTripFailure::Codec`](../bookclerk_plugin_abi_wire/generated.md#roundtripfailure) when a decoded value does not survive
`write` then `read` intact.

### roundtrip_socket_message

```rust
pub fn roundtrip_socket_message(
    codec: SocketCodec,
    bytes: &[u8],
) -> Result<SocketWireMessage, RoundTripFailure>
```

Decodes one unpacked single-segment `SocketConnectRequest`,
`SocketMessage` or `SocketHeartbeat` with the codec the RPC server and client use, then checks
`read(write(v)) == v`. The `socket_request` fuzz target and its replay
test drive this, so they reach the same decoder a peer's bytes do; the
caller then applies [`crate::sockets`](sockets.md) checks to the value.

#### Arguments

* `codec` - Which struct the message holds.
* `bytes` - The message, as `capnp::serialize` writes it.

#### Returns

The decoded value.

#### Errors

[`RoundTripFailure::Rejected`](../bookclerk_plugin_abi_wire/generated.md#roundtripfailure) when the bytes do not decode;
[`RoundTripFailure::Codec`](../bookclerk_plugin_abi_wire/generated.md#roundtripfailure) when a decoded value does not survive `write`
then `read` intact.

### roundtrip_webhook_message

```rust
pub fn roundtrip_webhook_message(
    codec: WebhookCodec,
    bytes: &[u8],
) -> Result<WebhookWireMessage, RoundTripFailure>
```

Decodes one unpacked single-segment webhook message with the codec the
RPC server and client use, then checks `read(write(v)) == v`. The
`webhook_rpc` fuzz target and its replay test drive this, so they reach
the same decoder a peer's bytes do; the caller then applies the
[`crate::webhooks`](webhooks.md) checks to the value.

#### Arguments

* `codec` - Which struct the message holds.
* `bytes` - The message, as `capnp::serialize` writes it.

#### Returns

The decoded value.

#### Errors

[`RoundTripFailure::Rejected`](../bookclerk_plugin_abi_wire/generated.md#roundtripfailure) when the bytes do not decode;
[`RoundTripFailure::Codec`](../bookclerk_plugin_abi_wire/generated.md#roundtripfailure) when a decoded value does not survive `write`
then `read` intact.

### serve_plugin

```rust
pub async fn serve_plugin<R, W>(
    plugin: Arc<dyn PluginWorker>,
    reader: R,
    writer: W,
    window: u32,
) -> Result<()>
where
    R: AsyncRead + Unpin + 'static,
    W: AsyncWrite + Unpin + 'static,
```

Serves `plugin` as the bootstrap object on a two-party vat over `reader`/`writer`.

Must run inside a `tokio::task::LocalSet`.

#### Errors

Returns a plugin error when the vat fails.

### serve_plugin_stdio

```rust
pub async fn serve_plugin_stdio(plugin: Arc<dyn PluginWorker>, window: u32) -> Result<()>
```

Serves `plugin` on stdin/stdout. Must run on a current-thread runtime + `LocalSet`.

#### Errors

Returns a plugin error when the vat fails.

### serve_socket_broker

```rust
pub async fn serve_socket_broker<R, W>(
    reader: R,
    writer: W,
    make: impl FnOnce(SocketHandlerClient) -> Arc<dyn Sockets>,
) -> Result<()>
where
    R: AsyncRead + Unpin + 'static,
    W: AsyncWrite + Unpin + 'static,
```

Serves the socket broker's side of the host-to-broker link.

The broker is a separate jailed process that holds a plugin instance's
sockets while its guest sleeps. On this one connection each side serves
the other: the broker's bootstrap capability is `Sockets` (the host
forwards a guest's calls to it), and the host's is `SocketHandler` (the
broker delivers messages and closes through it). The broker is the
two-party server side; [`connect_socket_broker`](#connect_socket_broker) is the host's half.

Must run inside a `tokio::task::LocalSet`. Returns when the host hangs
up.

#### Arguments

* `reader` / `writer` - The link to the host.
* `make` - Builds the broker's [`Sockets`](#sockets) from the host's handler.

#### Errors

Returns an internal error when the link fails.

### decode_storage_reply_bytes

```rust
pub fn decode_storage_reply_bytes(
    kind: StorageReplyKind,
    bytes: &[u8],
) -> Result<StorageReply>
```

Decodes one guest storage reply from an unpacked Cap'n Proto message,
under the same caps the host applies to a live reply.

#### Arguments

* `kind` - Which reply struct the message holds.
* `bytes` - The message.

#### Returns

The decoded reply.

#### Errors

Returns [`PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror) when the framing, the codec or a cap rejects it.

### encode_storage_reply_bytes

```rust
pub fn encode_storage_reply_bytes(reply: &StorageReply) -> Result<Vec<u8>>
```

Encodes one storage reply as an unpacked single-segment message, the
inverse of [`decode_storage_reply_bytes`](#decode_storage_reply_bytes).

#### Errors

Returns [`PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror) when a list cannot be encoded.

### require_batch_len

```rust
pub fn require_batch_len(what: &str, len: usize) -> Result<()>
```

Rejects a batch request the guest is not obliged to serve.

#### Arguments

* `what` - The operation name, for the error.
* `len` - Keys or pairs in the request.

#### Errors

Returns `invalid_params` for an empty batch and `payload_too_large` for
one above [`MAX_BATCH_KEYS`](#max_batch_keys).

### validate_changes_page

```rust
pub fn validate_changes_page(sent: Option<&str>, page: &ChangesPage) -> Result<()>
```

Checks a guest's change feed page against the cursor the host sent.

#### Errors

Returns `internal` when the page holds more than [`MAX_CHANGES_PAGE`](#max_changes_page)
changes, a change names an implausible key, the cursor is empty or longer
than [`MAX_CHANGES_CURSOR_BYTES`](#max_changes_cursor_bytes), or the page says more changes are
ready without advancing the cursor.

### validate_head_many

```rust
pub fn validate_head_many(
    sent: &[String],
    objects: &[Option<ObjectMetadata>],
) -> Result<()>
```

Checks a guest's `headMany` probes against the keys the host sent.

#### Errors

Returns `internal` unless there is one probe per key, in order, and every
found object names the key it was asked for.

### validate_key_outcomes

```rust
pub fn validate_key_outcomes(
    what: &str,
    sent: &[String],
    results: &[KeyOutcome],
) -> Result<()>
```

Checks a guest's per-key outcomes against the keys the host sent.

#### Arguments

* `what` - The operation name, for the error.
* `sent` - Keys the host sent, in order.
* `results` - Outcomes the guest returned.

#### Errors

Returns `internal` unless there is exactly one outcome per key, in the
same order and naming the same key.

### validate_move_many_page

```rust
pub fn validate_move_many_page(
    request: &MoveManyRequest,
    page: &MoveManyPage,
) -> Result<()>
```

Checks a guest's `moveMany` page against the request it answers.

Pairs get one outcome per pair, keyed by its source, and no cursor. A
prefix page carries at most [`MAX_BATCH_KEYS`](#max_batch_keys) outcomes, each keyed by a
source under the prefix (or the prefix itself), and a cursor that is at
most [`MAX_CHANGES_CURSOR_BYTES`](#max_changes_cursor_bytes) and not the one the host sent.

#### Errors

Returns `internal` describing the first broken rule.

### validate_translated_keys

```rust
pub fn validate_translated_keys(sent: &[String], translated: &[String]) -> Result<()>
```

Checks a guest's `translateKeys` answer against the host keys it was sent.

#### Errors

Returns `internal` unless there is one key per host key and every key is
relative (no leading `/`), at most [`MAX_TRANSLATED_KEY_BYTES`](#max_translated_key_bytes) long, free
of control characters, and has no empty, `.` or `..` segment between `/`
or `\` separators: a key the host can store and read back without
leaving the destination.

## Constants

### MAX_PLUGIN_MIGRATION_ID_BYTES

```rust
pub const MAX_PLUGIN_MIGRATION_ID_BYTES: usize = 128;
```

Maximum UTF-8 bytes of one plugin-chosen migration id.

### PLUGIN_MIGRATIONS_TABLE

```rust
pub const PLUGIN_MIGRATIONS_TABLE: &str = "bookclerk_plugin_migrations";
```

Host-private plugin-binding migration journal (not a plugin-owned table).

### PLUGIN_MIGRATION_APPLY_OVERHEAD

```rust
pub const PLUGIN_MIGRATION_APPLY_OVERHEAD: usize = 3;
```

Statements the host adds around a plugin migration's operations when it
applies the migration: the two serialization-slot statements before them
and the journal insert after them.

### FEATURE_SCALAR_LIMITS

```rust
pub const FEATURE_SCALAR_LIMITS: &str = crate::plugin_capnp::FEATURE_SCALAR_LIMITS;
```

Guest honors scalar / stream-window / list-page caps.

### FEATURE_STORAGE_CHANGES

```rust
pub const FEATURE_STORAGE_CHANGES: &str = crate::plugin_capnp::FEATURE_STORAGE_CHANGES;
```

Guest implements [`super::Destination::changes`](#destinationchanges).

### FEATURE_STORAGE_CHECKED_WRITE

```rust
pub const FEATURE_STORAGE_CHECKED_WRITE: &str = crate::plugin_capnp::FEATURE_STORAGE_CHECKED_WRITE;
```

Guest enforces [`super::WriteOptions::if_match`](#writeoptions) and
[`super::WriteOptions::if_none_match`](#writeoptions) without an atomic primitive: it
writes, then checks and withdraws its write when another got in first,
so a reader may briefly see the losing write. The host reports such a
write as not atomic.

### FEATURE_STORAGE_CONDITIONAL_WRITE

```rust
pub const FEATURE_STORAGE_CONDITIONAL_WRITE: &str = crate::plugin_capnp::FEATURE_STORAGE_CONDITIONAL_WRITE;
```

Guest enforces [`super::WriteOptions::if_match`](#writeoptions) and
[`super::WriteOptions::if_none_match`](#writeoptions).

### FEATURE_STORAGE_CONDITIONED_MOVE

```rust
pub const FEATURE_STORAGE_CONDITIONED_MOVE: &str = crate::plugin_capnp::FEATURE_STORAGE_CONDITIONED_MOVE;
```

Guest enforces [`super::MoveOptions::if_source_match`](#moveoptions) on
[`super::Destination::move_object`](#destinationmove_object) itself, so the host moves a listed
object natively instead of copying it and calling
[`super::Destination::delete_if_match`](#destinationdelete_if_match).

Where the guest cannot rename atomically it may copy the listed bytes to
the target, keep the source and still answer `conflict`, so a caller
must expect a published target after a conflict.

### FEATURE_STORAGE_COPY

```rust
pub const FEATURE_STORAGE_COPY: &str = crate::plugin_capnp::FEATURE_STORAGE_COPY;
```

Guest implements server-side [`super::Destination::copy`](#destinationcopy).

### FEATURE_STORAGE_DELETE_IF_MATCH

```rust
pub const FEATURE_STORAGE_DELETE_IF_MATCH: &str = crate::plugin_capnp::FEATURE_STORAGE_DELETE_IF_MATCH;
```

Guest deletes the specified object identity, with the precondition enforced by storage.

### FEATURE_STORAGE_DELETE_MANY

```rust
pub const FEATURE_STORAGE_DELETE_MANY: &str = crate::plugin_capnp::FEATURE_STORAGE_DELETE_MANY;
```

Guest implements [`super::Destination::delete_many`](#destinationdelete_many).

### FEATURE_STORAGE_HEAD_MANY

```rust
pub const FEATURE_STORAGE_HEAD_MANY: &str = crate::plugin_capnp::FEATURE_STORAGE_HEAD_MANY;
```

Guest implements [`super::Destination::head_many`](#destinationhead_many).

### FEATURE_STORAGE_MOVE

```rust
pub const FEATURE_STORAGE_MOVE: &str = crate::plugin_capnp::FEATURE_STORAGE_MOVE;
```

Guest implements [`super::Destination::move_object`](#destinationmove_object).

### FEATURE_STORAGE_MOVE_MANY

```rust
pub const FEATURE_STORAGE_MOVE_MANY: &str = crate::plugin_capnp::FEATURE_STORAGE_MOVE_MANY;
```

Guest implements [`super::Destination::move_many`](#destinationmove_many).

### FEATURE_STORAGE_TRANSLATE_KEYS

```rust
pub const FEATURE_STORAGE_TRANSLATE_KEYS: &str = crate::plugin_capnp::FEATURE_STORAGE_TRANSLATE_KEYS;
```

Guest implements [`super::Destination::translate_keys`](#destinationtranslate_keys).

### FEATURE_STREAMS

```rust
pub const FEATURE_STREAMS: &str = crate::plugin_capnp::FEATURE_STREAMS;
```

Media moves through transferred [`crate::roles::ByteRange`](#byterange) / `ByteSource` streams.

### STORAGE_OPERATION_FEATURES

```rust
pub const STORAGE_OPERATION_FEATURES: &[&str] = _;
```

Every optional storage operation a host offers a storage guest, beside
[`FEATURE_STORAGE_COPY`](#feature_storage_copy). Each one the guest accepts replaces the host's
fallback for that operation.

### ACTIVITY_CALLS_PER_MINUTE

```rust
pub const ACTIVITY_CALLS_PER_MINUTE: u32 = crate::plugin_capnp::ACTIVITY_CALLS_PER_MINUTE;
```

Most calls to the `ACTIVITY` binding in one minute, for one plugin.

### AI_SPEECH_SAMPLE_RATE_HZ

```rust
pub const AI_SPEECH_SAMPLE_RATE_HZ: u32 = crate::plugin_capnp::AI_SPEECH_SAMPLE_RATE_HZ;
```

Samples per second of the audio in a speech-to-text run: one channel
of signed 16-bit little-endian samples.

### DELIVERABILITY_CHECK_DEADLINE_MS

```rust
pub const DELIVERABILITY_CHECK_DEADLINE_MS: u32 = crate::plugin_capnp::DELIVERABILITY_CHECK_DEADLINE_MS;
```

Longest a notifier's deliverability check may run, in milliseconds.

### DISCOVER_CALLS_PER_MINUTE

```rust
pub const DISCOVER_CALLS_PER_MINUTE: u32 = crate::plugin_capnp::DISCOVER_CALLS_PER_MINUTE;
```

Most calls to the `DISCOVER` binding in one minute, for one plugin.

### LIBRARY_CALLS_PER_MINUTE

```rust
pub const LIBRARY_CALLS_PER_MINUTE: u32 = crate::plugin_capnp::LIBRARY_CALLS_PER_MINUTE;
```

Most calls to the `LIBRARY` binding in one minute, for one plugin.

### LINK_CODE_CHARS

```rust
pub const LINK_CODE_CHARS: u32 = crate::plugin_capnp::LINK_CODE_CHARS;
```

Characters of a link code, in Crockford's base 32 and without the hyphen
the web app shows in the middle.

### LINK_CODE_LIFETIME_MS

```rust
pub const LINK_CODE_LIFETIME_MS: u32 = crate::plugin_capnp::LINK_CODE_LIFETIME_MS;
```

How long a link code works, in milliseconds.

### MAX_ACTIVITY_CURSOR_BYTES

```rust
pub const MAX_ACTIVITY_CURSOR_BYTES: u32 = crate::plugin_capnp::MAX_ACTIVITY_CURSOR_BYTES;
```

Longest cursor of the `ACTIVITY` and `PATRONS` bindings, in UTF-8 bytes.

### MAX_ACTIVITY_ID_BYTES

```rust
pub const MAX_ACTIVITY_ID_BYTES: u32 = crate::plugin_capnp::MAX_ACTIVITY_ID_BYTES;
```

Longest id of a book, series or person on the `ACTIVITY` binding, in
UTF-8 bytes.

### MAX_ACTIVITY_PAGE

```rust
pub const MAX_ACTIVITY_PAGE: u32 = crate::plugin_capnp::MAX_ACTIVITY_PAGE;
```

Most entries on one page of the `ACTIVITY` or `PATRONS` binding.

### MAX_AI_EMBED_DIMENSIONS

```rust
pub const MAX_AI_EMBED_DIMENSIONS: u32 = crate::plugin_capnp::MAX_AI_EMBED_DIMENSIONS;
```

Most numbers in one embedding vector.

### MAX_AI_EMBED_TEXTS

```rust
pub const MAX_AI_EMBED_TEXTS: u32 = crate::plugin_capnp::MAX_AI_EMBED_TEXTS;
```

Most texts in one text-embedding run.

### MAX_AI_EMBED_TEXT_BYTES

```rust
pub const MAX_AI_EMBED_TEXT_BYTES: u32 = crate::plugin_capnp::MAX_AI_EMBED_TEXT_BYTES;
```

Longest text in a text-embedding run, in UTF-8 bytes.

### MAX_AI_LANGUAGES

```rust
pub const MAX_AI_LANGUAGES: u32 = crate::plugin_capnp::MAX_AI_LANGUAGES;
```

Most language tags on one listed model.

### MAX_AI_MODELS

```rust
pub const MAX_AI_MODELS: u32 = crate::plugin_capnp::MAX_AI_MODELS;
```

Most models one plugin lists on its `ai` entrypoint.

### MAX_AI_MODEL_NAME_BYTES

```rust
pub const MAX_AI_MODEL_NAME_BYTES: u32 = crate::plugin_capnp::MAX_AI_MODEL_NAME_BYTES;
```

Longest model name on the `AI` binding (`@<plugin id>/<model id>`), in
UTF-8 bytes.

### MAX_AI_SPEECH_AUDIO_BYTES

```rust
pub const MAX_AI_SPEECH_AUDIO_BYTES: u32 = crate::plugin_capnp::MAX_AI_SPEECH_AUDIO_BYTES;
```

Longest audio in one speech-to-text run, in bytes: 60 seconds.

### MAX_AI_SPEECH_HINTS

```rust
pub const MAX_AI_SPEECH_HINTS: u32 = crate::plugin_capnp::MAX_AI_SPEECH_HINTS;
```

Most hints in one speech-to-text run.

### MAX_AI_SPEECH_HINT_BYTES

```rust
pub const MAX_AI_SPEECH_HINT_BYTES: u32 = crate::plugin_capnp::MAX_AI_SPEECH_HINT_BYTES;
```

Longest hint in a speech-to-text run, in UTF-8 bytes.

### MAX_AI_SPEECH_TEXT_BYTES

```rust
pub const MAX_AI_SPEECH_TEXT_BYTES: u32 = crate::plugin_capnp::MAX_AI_SPEECH_TEXT_BYTES;
```

Longest text of one speech-to-text reply, in UTF-8 bytes.

### MAX_AI_SPEECH_WORDS

```rust
pub const MAX_AI_SPEECH_WORDS: u32 = crate::plugin_capnp::MAX_AI_SPEECH_WORDS;
```

Most words in one speech-to-text reply.

### MAX_AI_SPEECH_WORD_BYTES

```rust
pub const MAX_AI_SPEECH_WORD_BYTES: u32 = crate::plugin_capnp::MAX_AI_SPEECH_WORD_BYTES;
```

Longest word in a speech-to-text reply, in UTF-8 bytes.

### MAX_AUDIO_BYTES

```rust
pub const MAX_AUDIO_BYTES: u32 = crate::plugin_capnp::MAX_AUDIO_BYTES;
```

Largest audio body one `MediaDownloader.downloadMedia` URL may return
(`media = audio`): a storefront's sample.

### MAX_CRON_BYTES

```rust
pub const MAX_CRON_BYTES: u32 = crate::plugin_capnp::MAX_CRON_BYTES;
```

Longest `[triggers] crons` source in bytes (`ScheduledController.cron`).

### MAX_DELIVERABILITY_ADVICE

```rust
pub const MAX_DELIVERABILITY_ADVICE: u32 = crate::plugin_capnp::MAX_DELIVERABILITY_ADVICE;
```

Most pieces of advice one notifier deliverability report lists.

### MAX_DELIVERABILITY_CHECKS

```rust
pub const MAX_DELIVERABILITY_CHECKS: u32 = crate::plugin_capnp::MAX_DELIVERABILITY_CHECKS;
```

Most checks one notifier deliverability report lists.

### MAX_DOWNLOAD_HEADER_BYTES

```rust
pub const MAX_DOWNLOAD_HEADER_BYTES: u32 = crate::plugin_capnp::MAX_DOWNLOAD_HEADER_BYTES;
```

Longest cache header value one `MediaDownloader.downloadMedia` call carries in
either direction, in bytes.

### MAX_DOWNLOAD_URLS

```rust
pub const MAX_DOWNLOAD_URLS: u32 = crate::plugin_capnp::MAX_DOWNLOAD_URLS;
```

Most URLs in one `MediaDownloader.downloadMedia` call.

### MAX_EVENT_CURSOR_BYTES

```rust
pub const MAX_EVENT_CURSOR_BYTES: u32 = crate::plugin_capnp::MAX_EVENT_CURSOR_BYTES;
```

Longest `EventPublisher.read` cursor in bytes.

### MAX_EVENT_PAYLOAD_BYTES

```rust
pub const MAX_EVENT_PAYLOAD_BYTES: u32 = crate::plugin_capnp::MAX_EVENT_PAYLOAD_BYTES;
```

Maximum decoded size of a domain-event scalar payload (not a stream).

### MAX_FETCHED_FILES

```rust
pub const MAX_FETCHED_FILES: u32 = crate::plugin_capnp::MAX_FETCHED_FILES;
```

Most files in one `fetchTitle` reply (`PlainFetch.files`).

### MAX_FETCH_KEY_BYTES

```rust
pub const MAX_FETCH_KEY_BYTES: u32 = crate::plugin_capnp::MAX_FETCH_KEY_BYTES;
```

Longest fetched-file key (`FetchedStream.key`, `FetchResume.key`), in bytes.

### MAX_FETCH_VALIDATOR_BYTES

```rust
pub const MAX_FETCH_VALIDATOR_BYTES: u32 = crate::plugin_capnp::MAX_FETCH_VALIDATOR_BYTES;
```

Longest fetched-file validator (`FetchedStream.validator`), in bytes.

### MAX_FINGERPRINT_FILES

```rust
pub const MAX_FINGERPRINT_FILES: u32 = crate::plugin_capnp::MAX_FINGERPRINT_FILES;
```

Most audio files in one [`crate::FingerprintedCopy`](../bookclerk_plugin_abi_wire/generated.md#fingerprintedcopy).

### MAX_FINGERPRINT_READ_BYTES

```rust
pub const MAX_FINGERPRINT_READ_BYTES: u32 = crate::plugin_capnp::MAX_FINGERPRINT_READ_BYTES;
```

Most bytes one read of a fingerprint on the `LIBRARY` binding answers.

### MAX_GENRE_LABELS

```rust
pub const MAX_GENRE_LABELS: u32 = crate::plugin_capnp::MAX_GENRE_LABELS;
```

Most genre label paths one title record carries; the host keeps the first
this many.

### MAX_GENRE_LABEL_PIECES

```rust
pub const MAX_GENRE_LABEL_PIECES: u32 = crate::plugin_capnp::MAX_GENRE_LABEL_PIECES;
```

Most pieces one genre label path holds; the host keeps the broadest this
many.

### MAX_GENRE_LABEL_PIECE_BYTES

```rust
pub const MAX_GENRE_LABEL_PIECE_BYTES: u32 = crate::plugin_capnp::MAX_GENRE_LABEL_PIECE_BYTES;
```

Longest genre label piece name or source id, in UTF-8 bytes; the host
drops a longer piece.

### MAX_IMAGE_BYTES

```rust
pub const MAX_IMAGE_BYTES: u32 = crate::plugin_capnp::MAX_IMAGE_BYTES;
```

Largest image body one `MediaDownloader.downloadMedia` URL may return
(`media = image`).

### MAX_INGRESS_ORIGIN_BYTES

```rust
pub const MAX_INGRESS_ORIGIN_BYTES: u32 = crate::plugin_capnp::MAX_INGRESS_ORIGIN_BYTES;
```

Longest host name in `IngressStarted.origin`, in bytes.

### MAX_KV_KEY_BYTES

```rust
pub const MAX_KV_KEY_BYTES: u32 = crate::plugin_capnp::MAX_KV_KEY_BYTES;
```

Longest `KvNamespace` key in UTF-8 bytes.

### MAX_KV_METADATA_BYTES

```rust
pub const MAX_KV_METADATA_BYTES: u32 = crate::plugin_capnp::MAX_KV_METADATA_BYTES;
```

Largest `KvNamespace` metadata JSON text in bytes.

### MAX_KV_VALUE_BYTES

```rust
pub const MAX_KV_VALUE_BYTES: u32 = crate::plugin_capnp::MAX_KV_VALUE_BYTES;
```

Largest `KvNamespace` value in bytes (a `[[kv_namespaces]]` row may lower
its own cap but never raise it past this).

### MAX_LIST_PAGE

```rust
pub const MAX_LIST_PAGE: u32 = crate::plugin_capnp::MAX_LIST_PAGE;
```

Maximum objects in one `Destination.list` page.

### MAX_MATCH_BOOKS

```rust
pub const MAX_MATCH_BOOKS: u32 = crate::plugin_capnp::MAX_MATCH_BOOKS;
```

Most books one `matches` call of the `DISCOVER` binding asks about.

### MAX_MATCH_TEXT_BYTES

```rust
pub const MAX_MATCH_TEXT_BYTES: u32 = crate::plugin_capnp::MAX_MATCH_TEXT_BYTES;
```

Most UTF-8 bytes the text of all books of one `matches` call takes.

### MAX_MESSAGE_THEME_LOGO_BYTES

```rust
pub const MAX_MESSAGE_THEME_LOGO_BYTES: u32 = crate::plugin_capnp::MAX_MESSAGE_THEME_LOGO_BYTES;
```

Largest `MessageThemeLogo.png`, in bytes.

### MAX_METADATA_AUDIO_FILES

```rust
pub const MAX_METADATA_AUDIO_FILES: u32 = crate::plugin_capnp::MAX_METADATA_AUDIO_FILES;
```

Most audio files a `MetadataFiles.render` request names.

### MAX_METADATA_FILE_BYTES

```rust
pub const MAX_METADATA_FILE_BYTES: u32 = crate::plugin_capnp::MAX_METADATA_FILE_BYTES;
```

Largest metadata file `MetadataFiles.parse` reads and `MetadataFiles.render`
returns, in bytes.

### MAX_METADATA_FILE_CHAPTERS

```rust
pub const MAX_METADATA_FILE_CHAPTERS: u32 = crate::plugin_capnp::MAX_METADATA_FILE_CHAPTERS;
```

Most chapters in a `MetadataFileRecord`.

### MAX_METADATA_FILE_DESCRIPTION_BYTES

```rust
pub const MAX_METADATA_FILE_DESCRIPTION_BYTES: u32 = crate::plugin_capnp::MAX_METADATA_FILE_DESCRIPTION_BYTES;
```

Longest description a `MetadataFileRecord` carries, in UTF-8 bytes.

### MAX_METADATA_FILE_LIST_ENTRIES

```rust
pub const MAX_METADATA_FILE_LIST_ENTRIES: u32 = crate::plugin_capnp::MAX_METADATA_FILE_LIST_ENTRIES;
```

Most entries in each non-chapter list of a `MetadataFileRecord`.

### MAX_METADATA_FILE_TEXT_BYTES

```rust
pub const MAX_METADATA_FILE_TEXT_BYTES: u32 = crate::plugin_capnp::MAX_METADATA_FILE_TEXT_BYTES;
```

Longest other text value in a `MetadataFileRecord`, in UTF-8 bytes.

### MAX_NOTIFICATION_FIELDS

```rust
pub const MAX_NOTIFICATION_FIELDS: u32 = crate::plugin_capnp::MAX_NOTIFICATION_FIELDS;
```

Most labelled fields on one notification message or raise.

### MAX_NOTIFICATION_FIELD_BYTES

```rust
pub const MAX_NOTIFICATION_FIELD_BYTES: u32 = crate::plugin_capnp::MAX_NOTIFICATION_FIELD_BYTES;
```

Longest notification field value, link, group key or alert key, in UTF-8
bytes.

### MAX_NOTIFICATION_HTML_BYTES

```rust
pub const MAX_NOTIFICATION_HTML_BYTES: u32 = crate::plugin_capnp::MAX_NOTIFICATION_HTML_BYTES;
```

Longest notification HTML body, in UTF-8 bytes.

### MAX_NOTIFICATION_TEXT_BYTES

```rust
pub const MAX_NOTIFICATION_TEXT_BYTES: u32 = crate::plugin_capnp::MAX_NOTIFICATION_TEXT_BYTES;
```

Longest notification plain-text or markdown body, in UTF-8 bytes.

### MAX_NOTIFICATION_TITLE_BYTES

```rust
pub const MAX_NOTIFICATION_TITLE_BYTES: u32 = crate::plugin_capnp::MAX_NOTIFICATION_TITLE_BYTES;
```

Longest notification title or field name, in UTF-8 bytes.

### MAX_NOTIFIER_ADDRESS_BYTES

```rust
pub const MAX_NOTIFIER_ADDRESS_BYTES: u32 = crate::plugin_capnp::MAX_NOTIFIER_ADDRESS_BYTES;
```

Longest notifier destination address document, in UTF-8 bytes.

### MAX_NOTIFY_CODE_BYTES

```rust
pub const MAX_NOTIFY_CODE_BYTES: u32 = crate::plugin_capnp::MAX_NOTIFY_CODE_BYTES;
```

Longest diagnostic code (`550 5.1.1`) of a recipient or a delivery
report, in bytes.

### MAX_NOTIFY_RECIPIENTS

```rust
pub const MAX_NOTIFY_RECIPIENTS: u32 = crate::plugin_capnp::MAX_NOTIFY_RECIPIENTS;
```

Most recipients one `Notifier.send` answers, and most recipient keys
`crate::NotifySendParams::recipients` names.

### MAX_NOTIFY_RECIPIENT_KEY_BYTES

```rust
pub const MAX_NOTIFY_RECIPIENT_KEY_BYTES: u32 = crate::plugin_capnp::MAX_NOTIFY_RECIPIENT_KEY_BYTES;
```

Longest recipient key, in bytes.

### MAX_NOTIFY_REPORTS

```rust
pub const MAX_NOTIFY_REPORTS: u32 = crate::plugin_capnp::MAX_NOTIFY_REPORTS;
```

Most reports one `NotificationRaiser.report` takes.

### MAX_OBSERVABILITY_BATCH_BYTES

```rust
pub const MAX_OBSERVABILITY_BATCH_BYTES: u32 = crate::plugin_capnp::MAX_OBSERVABILITY_BATCH_BYTES;
```

Largest observability batch body the host sends, in bytes.

### MAX_OBSERVABILITY_HOT_ROWS_BYTES

```rust
pub const MAX_OBSERVABILITY_HOT_ROWS_BYTES: u32 = crate::plugin_capnp::MAX_OBSERVABILITY_HOT_ROWS_BYTES;
```

Largest Parquet payload of one `hotRows` answer, in bytes.

### MAX_OBSERVABILITY_HOT_SKIP_KEYS

```rust
pub const MAX_OBSERVABILITY_HOT_SKIP_KEYS: u32 = crate::plugin_capnp::MAX_OBSERVABILITY_HOT_SKIP_KEYS;
```

Most in-flight file keys one `hotRows` answer names.

### MAX_OBSERVABILITY_MESSAGE_BYTES

```rust
pub const MAX_OBSERVABILITY_MESSAGE_BYTES: u32 = crate::plugin_capnp::MAX_OBSERVABILITY_MESSAGE_BYTES;
```

Longest message in an observability outcome, in UTF-8 bytes.

### MAX_OBSERVABILITY_QUERY_COLUMNS

```rust
pub const MAX_OBSERVABILITY_QUERY_COLUMNS: u32 = crate::plugin_capnp::MAX_OBSERVABILITY_QUERY_COLUMNS;
```

Most columns one observability query answer carries.

### MAX_OBSERVABILITY_QUERY_EXTRA_TABLES

```rust
pub const MAX_OBSERVABILITY_QUERY_EXTRA_TABLES: u32 = crate::plugin_capnp::MAX_OBSERVABILITY_QUERY_EXTRA_TABLES;
```

Most `extraRows` entries one observability query carries.

### MAX_OBSERVABILITY_QUERY_PAGED_OUT_KEYS

```rust
pub const MAX_OBSERVABILITY_QUERY_PAGED_OUT_KEYS: u32 = crate::plugin_capnp::MAX_OBSERVABILITY_QUERY_PAGED_OUT_KEYS;
```

Most `pagedOutKeys` one observability query carries, and most
`omittedKeys` its answer names.

### MAX_OBSERVABILITY_QUERY_REPLY_BYTES

```rust
pub const MAX_OBSERVABILITY_QUERY_REPLY_BYTES: u32 = crate::plugin_capnp::MAX_OBSERVABILITY_QUERY_REPLY_BYTES;
```

Largest JSON rows body of one observability query answer, in bytes.

### MAX_OBSERVABILITY_QUERY_ROWS

```rust
pub const MAX_OBSERVABILITY_QUERY_ROWS: u32 = crate::plugin_capnp::MAX_OBSERVABILITY_QUERY_ROWS;
```

Most rows one observability query answer carries.

### MAX_OBSERVABILITY_QUERY_SKIP_KEYS

```rust
pub const MAX_OBSERVABILITY_QUERY_SKIP_KEYS: u32 = crate::plugin_capnp::MAX_OBSERVABILITY_QUERY_SKIP_KEYS;
```

Most `skipKeys` one observability query carries.

### MAX_OBSERVABILITY_QUERY_SQL_BYTES

```rust
pub const MAX_OBSERVABILITY_QUERY_SQL_BYTES: u32 = crate::plugin_capnp::MAX_OBSERVABILITY_QUERY_SQL_BYTES;
```

Largest observability query SQL text, in UTF-8 bytes.

### MAX_OBSERVABILITY_RETRY_AFTER_MS

```rust
pub const MAX_OBSERVABILITY_RETRY_AFTER_MS: u32 = crate::plugin_capnp::MAX_OBSERVABILITY_RETRY_AFTER_MS;
```

Longest wait an observability retry may ask for, in milliseconds.

### MAX_OFFER_BOOKS

```rust
pub const MAX_OFFER_BOOKS: u32 = crate::plugin_capnp::MAX_OFFER_BOOKS;
```

Most books one `matches` call asks about with offers.

### MAX_ORIGIN_HEADERS

```rust
pub const MAX_ORIGIN_HEADERS: u32 = crate::plugin_capnp::MAX_ORIGIN_HEADERS;
```

Most header fields on one `Origin.fetch` request, and separately on its
response.

### MAX_ORIGIN_HEADER_BYTES

```rust
pub const MAX_ORIGIN_HEADER_BYTES: u32 = crate::plugin_capnp::MAX_ORIGIN_HEADER_BYTES;
```

Largest total UTF-8 bytes of header names and values on one
`Origin.fetch` request, and separately on its response.

### MAX_ORIGIN_REFUSAL_BODY_BYTES

```rust
pub const MAX_ORIGIN_REFUSAL_BODY_BYTES: u32 = crate::plugin_capnp::MAX_ORIGIN_REFUSAL_BODY_BYTES;
```

Largest body of an [`crate::OriginRefusal`]: the library's answer to a
WebSocket upgrade it did not accept. A longer body is cut to this.

### MAX_ORIGIN_SOCKETS_PER_INSTANCE

```rust
pub const MAX_ORIGIN_SOCKETS_PER_INSTANCE: u32 = crate::plugin_capnp::MAX_ORIGIN_SOCKETS_PER_INSTANCE;
```

Most sockets into the library (accepted `Origin.connect` upgrades) one
relay ingress instance may hold, apart from [`MAX_SOCKETS_PER_INSTANCE`](#max_sockets_per_instance).

### MAX_ORIGIN_TARGET_BYTES

```rust
pub const MAX_ORIGIN_TARGET_BYTES: u32 = crate::plugin_capnp::MAX_ORIGIN_TARGET_BYTES;
```

Longest `OriginRequest.target` (path and query), in bytes.

### MAX_PATRON_EXTERNAL_ID_BYTES

```rust
pub const MAX_PATRON_EXTERNAL_ID_BYTES: u32 = crate::plugin_capnp::MAX_PATRON_EXTERNAL_ID_BYTES;
```

Longest id of an outside account on the `PATRONS` binding, in UTF-8
bytes.

### MAX_PATRON_LINK_LABEL_BYTES

```rust
pub const MAX_PATRON_LINK_LABEL_BYTES: u32 = crate::plugin_capnp::MAX_PATRON_LINK_LABEL_BYTES;
```

Longest label of an outside account on the `PATRONS` binding, in UTF-8
bytes.

### MAX_PLUGIN_MIGRATION_OPS

```rust
pub const MAX_PLUGIN_MIGRATION_OPS: u32 = crate::plugin_capnp::MAX_PLUGIN_MIGRATION_OPS;
```

Maximum already-separated operations in one plugin-owned migration.

### MAX_PLUGIN_MIGRATION_REGISTRATION_BYTES

```rust
pub const MAX_PLUGIN_MIGRATION_REGISTRATION_BYTES: u32 = crate::plugin_capnp::MAX_PLUGIN_MIGRATION_REGISTRATION_BYTES;
```

Maximum aggregate UTF-8 bytes of plugin migration ids plus SQL in one
`databaseMigrations` registration (Cap'n Proto framing is not counted).

### MAX_PLUGIN_MIGRATION_TOTAL_OPS

```rust
pub const MAX_PLUGIN_MIGRATION_TOTAL_OPS: u32 = crate::plugin_capnp::MAX_PLUGIN_MIGRATION_TOTAL_OPS;
```

Maximum already-separated operations across one `databaseMigrations`
registration (independent of the per-migration cap and of id+SQL UTF-8 bytes).

### MAX_PROVISION_SECRETS

```rust
pub const MAX_PROVISION_SECRETS: u32 = crate::plugin_capnp::MAX_PROVISION_SECRETS;
```

Most credentials one [`crate::Provisioned`](../bookclerk_plugin_abi_wire/generated.md#provisioned) returns.

### MAX_PROVISION_SECRET_BYTES

```rust
pub const MAX_PROVISION_SECRET_BYTES: u32 = crate::plugin_capnp::MAX_PROVISION_SECRET_BYTES;
```

Longest [`crate::ProvisionedSecret`](../bookclerk_plugin_abi_wire/generated.md#provisionedsecret) value, in bytes.

### MAX_PROVISION_SETTINGS_BYTES

```rust
pub const MAX_PROVISION_SETTINGS_BYTES: u32 = crate::plugin_capnp::MAX_PROVISION_SETTINGS_BYTES;
```

Largest provisioning settings or inputs JSON text, in bytes.

### MAX_PROVISION_SUMMARY_LINES

```rust
pub const MAX_PROVISION_SUMMARY_LINES: u32 = crate::plugin_capnp::MAX_PROVISION_SUMMARY_LINES;
```

Most lines in `crate::Provisioned::summary`.

### MAX_PROVISION_SUMMARY_LINE_BYTES

```rust
pub const MAX_PROVISION_SUMMARY_LINE_BYTES: u32 = crate::plugin_capnp::MAX_PROVISION_SUMMARY_LINE_BYTES;
```

Longest line of `crate::Provisioned::summary`, in bytes.

### MAX_PROVISION_TOKEN_BYTES

```rust
pub const MAX_PROVISION_TOKEN_BYTES: u32 = crate::plugin_capnp::MAX_PROVISION_TOKEN_BYTES;
```

Longest [`crate::ProvisionGrant`](../bookclerk_plugin_abi_wire/generated.md#provisiongrant) token, in bytes.

### MAX_REFRESHED_CREDENTIAL_BYTES

```rust
pub const MAX_REFRESHED_CREDENTIAL_BYTES: u32 = crate::plugin_capnp::MAX_REFRESHED_CREDENTIAL_BYTES;
```

Longest refreshed credential blob a storefront may hand back in bytes
(`ScanPage.refreshedCredentials`, `PlainFetch.refreshedCredentials`).

### MAX_SCALAR_BYTES

```rust
pub const MAX_SCALAR_BYTES: u32 = crate::plugin_capnp::MAX_SCALAR_BYTES;
```

Maximum decoded size of an ordinary RPC scalar value (not a stream window).

### MAX_SCAN_CURSOR_BYTES

```rust
pub const MAX_SCAN_CURSOR_BYTES: u32 = crate::plugin_capnp::MAX_SCAN_CURSOR_BYTES;
```

Longest scan cursor or sync token in bytes.

### MAX_SCAN_PAGE_BOOKS

```rust
pub const MAX_SCAN_PAGE_BOOKS: u32 = crate::plugin_capnp::MAX_SCAN_PAGE_BOOKS;
```

Most titles, and separately most removed product ids, in one
`ContentSource.scan` page.

### MAX_SEARCH_TEXT_BYTES

```rust
pub const MAX_SEARCH_TEXT_BYTES: u32 = crate::plugin_capnp::MAX_SEARCH_TEXT_BYTES;
```

Longest text of a search on the `LIBRARY` and `DISCOVER` bindings, in
UTF-8 bytes.

### MAX_SIGN_IN_FIELD_OPTIONS

```rust
pub const MAX_SIGN_IN_FIELD_OPTIONS: u32 = crate::plugin_capnp::MAX_SIGN_IN_FIELD_OPTIONS;
```

Most options on one `SignInField`.

### MAX_SIGN_IN_FORM_FIELDS

```rust
pub const MAX_SIGN_IN_FORM_FIELDS: u32 = crate::plugin_capnp::MAX_SIGN_IN_FORM_FIELDS;
```

Most fields on one `SignInForm`.

### MAX_SIGN_IN_FORM_TEXT_BYTES

```rust
pub const MAX_SIGN_IN_FORM_TEXT_BYTES: u32 = crate::plugin_capnp::MAX_SIGN_IN_FORM_TEXT_BYTES;
```

Longest text on one `SignInForm`, in bytes.

### MAX_SIGN_IN_HEADERS

```rust
pub const MAX_SIGN_IN_HEADERS: u32 = crate::plugin_capnp::MAX_SIGN_IN_HEADERS;
```

Most header fields on one sign-in request, and separately its answer.

### MAX_SIGN_IN_HEADER_BYTES

```rust
pub const MAX_SIGN_IN_HEADER_BYTES: u32 = crate::plugin_capnp::MAX_SIGN_IN_HEADER_BYTES;
```

Largest total header bytes on one sign-in request, and separately its answer.

### MAX_SIGN_IN_PATH_BYTES

```rust
pub const MAX_SIGN_IN_PATH_BYTES: u32 = crate::plugin_capnp::MAX_SIGN_IN_PATH_BYTES;
```

Longest `SignInOffer.path`, in bytes.

### MAX_SIGN_IN_REQUEST_BODY_BYTES

```rust
pub const MAX_SIGN_IN_REQUEST_BODY_BYTES: u32 = crate::plugin_capnp::MAX_SIGN_IN_REQUEST_BODY_BYTES;
```

Largest `SignInRequest.body` the host forwards, in bytes (1 MiB).

### MAX_SIGN_IN_RESPONSE_BODY_BYTES

```rust
pub const MAX_SIGN_IN_RESPONSE_BODY_BYTES: u32 = crate::plugin_capnp::MAX_SIGN_IN_RESPONSE_BODY_BYTES;
```

Largest `SignInResponse.body` the host serves, in bytes (8 MiB).

### MAX_SIGN_IN_TARGET_BYTES

```rust
pub const MAX_SIGN_IN_TARGET_BYTES: u32 = crate::plugin_capnp::MAX_SIGN_IN_TARGET_BYTES;
```

Longest `SignInRequest.target` (path and query), in bytes.

### MAX_SOCKETS_PER_INSTANCE

```rust
pub const MAX_SOCKETS_PER_INSTANCE: u32 = crate::plugin_capnp::MAX_SOCKETS_PER_INSTANCE;
```

Most host-brokered sockets one plugin instance may hold open at once.

### MAX_SOCKET_ATTACHMENT_BYTES

```rust
pub const MAX_SOCKET_ATTACHMENT_BYTES: u32 = crate::plugin_capnp::MAX_SOCKET_ATTACHMENT_BYTES;
```

Largest per-socket attachment the host keeps, in bytes.

### MAX_SOCKET_AUTO_RESPONSES

```rust
pub const MAX_SOCKET_AUTO_RESPONSES: u32 = crate::plugin_capnp::MAX_SOCKET_AUTO_RESPONSES;
```

Most heartbeat pairs one `Sockets.connect` may declare.

### MAX_SOCKET_AUTO_RESPONSE_BYTES

```rust
pub const MAX_SOCKET_AUTO_RESPONSE_BYTES: u32 = crate::plugin_capnp::MAX_SOCKET_AUTO_RESPONSE_BYTES;
```

Largest heartbeat request or response frame, in bytes.

### MAX_SOCKET_FRAME_BYTES

```rust
pub const MAX_SOCKET_FRAME_BYTES: u32 = crate::plugin_capnp::MAX_SOCKET_FRAME_BYTES;
```

Largest WebSocket message `Sockets.send` accepts or
`SocketHandler.message` delivers, in bytes.

### MAX_SOCKET_HEADERS

```rust
pub const MAX_SOCKET_HEADERS: u32 = crate::plugin_capnp::MAX_SOCKET_HEADERS;
```

Most request headers, and separately subprotocols, on one
`Sockets.connect`.

### MAX_SOCKET_HEARTBEAT_MATCHES

```rust
pub const MAX_SOCKET_HEARTBEAT_MATCHES: u32 = crate::plugin_capnp::MAX_SOCKET_HEARTBEAT_MATCHES;
```

Most matchers in `crate::SocketHeartbeat::acks`, and separately in
`crate::SocketHeartbeat::requests`.

### MAX_SOCKET_HEARTBEAT_MS

```rust
pub const MAX_SOCKET_HEARTBEAT_MS: u32 = crate::plugin_capnp::MAX_SOCKET_HEARTBEAT_MS;
```

Longest `crate::SocketHeartbeat::interval_ms`, in milliseconds.

### MAX_SOCKET_SERVER_NAME_BYTES

```rust
pub const MAX_SOCKET_SERVER_NAME_BYTES: u32 = crate::plugin_capnp::MAX_SOCKET_SERVER_NAME_BYTES;
```

Longest server name a `tls://` `Sockets.connect` may send as SNI, in bytes
(a DNS name's limit).

### MAX_SOCKET_TRUST_ANCHORS

```rust
pub const MAX_SOCKET_TRUST_ANCHORS: u32 = crate::plugin_capnp::MAX_SOCKET_TRUST_ANCHORS;
```

Most trust anchors one `tls://` `Sockets.connect` may supply.

### MAX_SOCKET_TRUST_ANCHOR_BYTES

```rust
pub const MAX_SOCKET_TRUST_ANCHOR_BYTES: u32 = crate::plugin_capnp::MAX_SOCKET_TRUST_ANCHOR_BYTES;
```

Largest DER certificate a `tls://` `Sockets.connect` may supply as a trust
anchor, in bytes.

### MAX_SOCKET_URL_BYTES

```rust
pub const MAX_SOCKET_URL_BYTES: u32 = crate::plugin_capnp::MAX_SOCKET_URL_BYTES;
```

Longest `Sockets.connect` URL, in bytes.

### MAX_STORE_BOOK_PAGE

```rust
pub const MAX_STORE_BOOK_PAGE: u32 = crate::plugin_capnp::MAX_STORE_BOOK_PAGE;
```

Most books on one page of the `DISCOVER` binding.

### MAX_STREAM_WINDOW_BYTES

```rust
pub const MAX_STREAM_WINDOW_BYTES: u32 = crate::plugin_capnp::MAX_STREAM_WINDOW_BYTES;
```

Maximum bytes returned by one `ByteSource.pull` (flow-control window).

### MAX_WEBHOOK_BODY_BYTES

```rust
pub const MAX_WEBHOOK_BODY_BYTES: u32 = crate::plugin_capnp::MAX_WEBHOOK_BODY_BYTES;
```

Largest stored webhook request body, in bytes (1 MiB).

### MAX_WEBHOOK_HEADERS

```rust
pub const MAX_WEBHOOK_HEADERS: u32 = crate::plugin_capnp::MAX_WEBHOOK_HEADERS;
```

Most request headers a `[[webhooks]]` row keeps.

### MAX_WEBHOOK_HEADER_VALUE_BYTES

```rust
pub const MAX_WEBHOOK_HEADER_VALUE_BYTES: u32 = crate::plugin_capnp::MAX_WEBHOOK_HEADER_VALUE_BYTES;
```

Longest kept request header value, in bytes.

### MAX_WEBHOOK_LEASE_ID_BYTES

```rust
pub const MAX_WEBHOOK_LEASE_ID_BYTES: u32 = crate::plugin_capnp::MAX_WEBHOOK_LEASE_ID_BYTES;
```

Longest `WebhookDelivery.leaseId`, in bytes.

### MAX_WEBHOOK_NAME_BYTES

```rust
pub const MAX_WEBHOOK_NAME_BYTES: u32 = crate::plugin_capnp::MAX_WEBHOOK_NAME_BYTES;
```

Longest `[[webhooks]]` name, in bytes.

### MAX_WEBHOOK_PULL_BATCH

```rust
pub const MAX_WEBHOOK_PULL_BATCH: u32 = crate::plugin_capnp::MAX_WEBHOOK_PULL_BATCH;
```

Most deliveries one `Webhooks.pull` returns.

### MAX_WEBHOOK_RESPONSE_BYTES

```rust
pub const MAX_WEBHOOK_RESPONSE_BYTES: u32 = crate::plugin_capnp::MAX_WEBHOOK_RESPONSE_BYTES;
```

Largest `crate::WebhookResponse::body`, in bytes.

### MAX_WEBHOOK_RESPONSE_MS

```rust
pub const MAX_WEBHOOK_RESPONSE_MS: u32 = crate::plugin_capnp::MAX_WEBHOOK_RESPONSE_MS;
```

Longest a `[[webhooks]]` row may give its plugin to answer a request, in
milliseconds.

### MAX_WEBHOOK_VISIBILITY_MS

```rust
pub const MAX_WEBHOOK_VISIBILITY_MS: u32 = crate::plugin_capnp::MAX_WEBHOOK_VISIBILITY_MS;
```

Longest `Webhooks.pull` visibility timeout, in milliseconds (12 hours).

### MAX_WISH_TEXT_BYTES

```rust
pub const MAX_WISH_TEXT_BYTES: u32 = crate::plugin_capnp::MAX_WISH_TEXT_BYTES;
```

Longest title or list of authors on a wish, in UTF-8 bytes.

### MIN_SOCKET_HEARTBEAT_MS

```rust
pub const MIN_SOCKET_HEARTBEAT_MS: u32 = crate::plugin_capnp::MIN_SOCKET_HEARTBEAT_MS;
```

Shortest `crate::SocketHeartbeat::interval_ms`, in milliseconds.

### OBSERVABILITY_CALL_DEADLINE_MS

```rust
pub const OBSERVABILITY_CALL_DEADLINE_MS: u32 = crate::plugin_capnp::OBSERVABILITY_CALL_DEADLINE_MS;
```

Longest one observability destination handler call may run, in
milliseconds.

### PATRON_CALLS_PER_MINUTE

```rust
pub const PATRON_CALLS_PER_MINUTE: u32 = crate::plugin_capnp::PATRON_CALLS_PER_MINUTE;
```

Most calls to the `PATRONS` binding in one minute, for one plugin.

### PRODUCT_API_VERSION

```rust
pub const PRODUCT_API_VERSION: u32 = crate::plugin_capnp::API_VERSION;
```

Product ABI version (`apiVersion` / `plugin.toml` `api_version`).

### PURCHASE_HINTS_BUDGET

```rust
pub const PURCHASE_HINTS_BUDGET: Duration = _;
```

How long the default [`ContentSource::purchase_hints_results`](#contentsourcepurchase_hints_results) keeps
starting one-title lookups before answering with what it has. Well under
the host's 10 s batch deadline, so even a slow last lookup lands before it
and a store without a bulk endpoint still returns the titles it priced.

### PURCHASE_HINTS_CONCURRENCY

```rust
pub const PURCHASE_HINTS_CONCURRENCY: usize = 4;
```

How many one-title lookups the default
[`ContentSource::purchase_hints_results`](#contentsourcepurchase_hints_results) keeps in flight at once. A store
without a bulk endpoint answers a page of cards in about a quarter of the
time one lookup after another takes, while staying a polite handful of
requests rather than a burst.

### MAX_CHECKPOINT_BYTES

```rust
pub const MAX_CHECKPOINT_BYTES: u32 = crate::plugin_capnp::MAX_CHECKPOINT_BYTES;
```

Maximum checkpoint payload size (bytes).

### MAX_BATCH_KEYS

```rust
pub const MAX_BATCH_KEYS: u32 = crate::plugin_capnp::MAX_BATCH_KEYS;
```

Maximum keys or key pairs in one `moveMany`, `deleteMany` or `headMany`
call, and maximum outcomes in one reply.

### MAX_CHANGES_CURSOR_BYTES

```rust
pub const MAX_CHANGES_CURSOR_BYTES: u32 = crate::plugin_capnp::MAX_CHANGES_CURSOR_BYTES;
```

Maximum bytes of a `Destination.changes` cursor.

### MAX_CHANGES_PAGE

```rust
pub const MAX_CHANGES_PAGE: u32 = crate::plugin_capnp::MAX_CHANGES_PAGE;
```

Maximum changes in one `Destination.changes` page.

### MAX_TRANSLATED_KEY_BYTES

```rust
pub const MAX_TRANSLATED_KEY_BYTES: usize = 4096;
```

Longest key a guest may translate a host key into, in UTF-8 bytes.
Generous next to any store's own limit (S3 keys stop at 1024 bytes,
file-system paths usually at 4096).

### PLUGIN_TOML_SCHEMA_JSON

```rust
pub const PLUGIN_TOML_SCHEMA_JSON: &str = "{\n  \"$schema\": \"https://json-schema.org/draft/2020-12/schema\",\n  \"$id\": \"https://bookclerk.dev/schemas/plugin-toml.json\",\n  \"title\": \"BookclerkPluginToml\",\n  \"description\": \"Install descriptor for a Bookclerk plugin (plugin.toml), api_version = 3. Keys use TOML/snake_case. There is no plugin `kind`; handler family is derived from entrypoints and triggers. The `id` is a display/CLI alias, not a globally unique security identity. Durable identity is the host-computed provenance-qualified PluginKey. capabilities.network.domains is workerd-only (hostname allowlist for isolate fetch()). Native guests omit domains and declare capabilities.network.tcp for mediated connect(); ambient AF_INET is denied.\",\n  \"type\": \"object\",\n  \"additionalProperties\": false,\n  \"required\": [\"api_version\", \"id\", \"capabilities\"],\n  \"properties\": {\n    \"api_version\": { \"type\": \"integer\", \"enum\": [3] },\n    \"id\": {\n      \"type\": \"string\",\n      \"minLength\": 2,\n      \"maxLength\": 32,\n      \"pattern\": \"^[a-z0-9]+(?:_[a-z0-9]+)*$\",\n      \"description\": \"Display / CLI alias. Not globally unique and not a privilege. Lowercase letters, digits, and single underscores only (2\u{2013}32 chars); no leading/trailing or doubled `_`. When two installs share an alias, address them with a provenance-qualified PluginKey.\"\n    },\n    \"name\": { \"type\": \"string\" },\n    \"description\": {\n      \"type\": \"string\",\n      \"minLength\": 1,\n      \"maxLength\": 300,\n      \"pattern\": \"^[^\\\\u0000-\\\\u001f\\\\u007f-\\\\u009f\\\\u2028\\\\u2029]*$\",\n      \"description\": \"Optional sentence saying what the plugin is for, shown under its name in Settings: one line of plain text, at most 300 characters.\"\n    },\n    \"version\": { \"type\": \"string\" },\n    \"logo\": {\n      \"type\": \"string\",\n      \"description\": \"Optional Settings/UI logo: https:// or http:// URL (browser loads directly), or a relative image path under the plugin install root (host serves via GET /api/plugins/{id}/logo when the alias is unambiguous). Embedded paths must not contain \'..\' and must end with .png/.jpg/.jpeg/.gif/.webp/.svg/.ico.\"\n    },\n    \"runtime\": {\n      \"type\": \"string\",\n      \"enum\": [\"native\", \"workerd\", \"data\"],\n      \"default\": \"native\"\n    },\n    \"command\": { \"type\": \"string\", \"minLength\": 1 },\n    \"args\": {\n      \"type\": \"array\",\n      \"items\": { \"type\": \"string\" }\n    },\n    \"entrypoints\": {\n      \"type\": \"array\",\n      \"description\": \"Named capabilities this plugin exports from PluginWorker.open.\",\n      \"items\": {\n        \"type\": \"string\",\n        \"enum\": [\"storefront\", \"storage\", \"databaseAdapter\", \"remoteLibrary\", \"cli\", \"oidc\", \"metadata\", \"mediaDownload\", \"metadataFiles\", \"notifier\", \"ingress\", \"ai\", \"provisioning\"]\n      }\n    },\n    \"media\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"description\": \"Work kinds and edition carriers the plugin works with. Required, with non-empty works and lists, for a plugin exporting the storefront or metadata entrypoint; forbidden for every other plugin. describe() must declare the same kinds.\",\n      \"properties\": {\n        \"works\": {\n          \"type\": \"array\",\n          \"description\": \"Work kinds the plugin reports.\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"book\", \"podcast\"] }\n        },\n        \"lists\": {\n          \"type\": \"array\",\n          \"description\": \"Edition carriers the plugin reports in scans, catalog search and metadata records.\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"audio\", \"ebook\", \"print\"] }\n        },\n        \"fetches\": {\n          \"type\": \"array\",\n          \"description\": \"Edition carriers fetchTitle can deliver; a subset of lists. Storefronts only.\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"audio\", \"ebook\", \"print\"] }\n        }\n      }\n    },\n    \"source_ids\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"minProperties\": 1,\n      \"description\": \"Sources whose own public ids the plugin reports for a book, by label. The host drops a source id whose label is not declared. Only for plugins exporting the storefront, metadata or metadataFiles entrypoint. isbn, asin, oclc, lccn, olid, openlibrary, hardcover and catalog are reserved.\",\n      \"properties\": {\n        \"editions\": {\n          \"type\": \"array\",\n          \"maxItems\": 32,\n          \"uniqueItems\": true,\n          \"description\": \"Labels whose ids name an edition.\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1, \"maxLength\": 64, \"pattern\": \"^[a-z0-9_-]+$\" }\n        },\n        \"works\": {\n          \"type\": \"array\",\n          \"maxItems\": 32,\n          \"uniqueItems\": true,\n          \"description\": \"Labels whose ids name a work.\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1, \"maxLength\": 64, \"pattern\": \"^[a-z0-9_-]+$\" }\n        }\n      }\n    },\n    \"metadata_files\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"dialects\"],\n      \"description\": \"Metadata file dialects (sidecars such as metadata.json, OPF, NFO, CUE) the plugin reads and writes. Required, with at least one dialect, for a plugin exporting the metadataFiles entrypoint; forbidden for every other plugin.\",\n      \"properties\": {\n        \"dialects\": {\n          \"type\": \"array\",\n          \"minItems\": 1,\n          \"items\": { \"$ref\": \"#/$defs/MetadataFileDialect\" }\n        }\n      }\n    },\n    \"notifier\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"destinations\"],\n      \"description\": \"What a notifier sends to and in which formats. Required for a plugin exporting the notifier entrypoint; forbidden for every other plugin.\",\n      \"properties\": {\n        \"destinations\": {\n          \"type\": \"array\",\n          \"minItems\": 1,\n          \"uniqueItems\": true,\n          \"description\": \"Destination kinds: channel (one shared target the operator sets up) and personal (a patron\'s own address).\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"channel\", \"personal\"] }\n        },\n        \"account_mail\": {\n          \"type\": \"boolean\",\n          \"description\": \"Whether the plugin can carry account mail (invites, password resets, recovery). Needs a required, non-secret email address field. Defaults to false.\"\n        },\n        \"deliverability_check\": {\n          \"type\": \"boolean\",\n          \"description\": \"Whether the plugin implements checkDeliverability, so the instance\'s settings offer the operator a deliverability check. Defaults to false.\"\n        },\n        \"delivery_reports\": {\n          \"type\": \"array\",\n          \"uniqueItems\": true,\n          \"description\": \"What the plugin can report about a message after its service accepted it, through env.NOTIFY.report. Declaring any grants the NOTIFY binding. Defaults to none: the message stays accepted, never delivered.\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"delivered\", \"delayed\", \"bounced\", \"complaint\"] }\n        },\n        \"formats\": {\n          \"type\": \"array\",\n          \"minItems\": 1,\n          \"uniqueItems\": true,\n          \"contains\": { \"const\": \"text\" },\n          \"description\": \"Body formats the service shows; must include text. Defaults to [\\\"text\\\"].\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"text\", \"markdown\", \"html\"] }\n        },\n        \"address_fields\": {\n          \"type\": \"array\",\n          \"maxItems\": 16,\n          \"description\": \"Fields of a personal address; required exactly when destinations names personal, with at least one required field.\",\n          \"items\": { \"$ref\": \"#/$defs/NotifierAddressField\" }\n        }\n      }\n    },\n    \"notifications\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"description\": \"Notification types the plugin raises through env.NOTIFY. Declaring any grants the NOTIFY binding.\",\n      \"properties\": {\n        \"types\": {\n          \"type\": \"array\",\n          \"maxItems\": 64,\n          \"items\": { \"$ref\": \"#/$defs/NotificationType\" }\n        }\n      }\n    },\n    \"ingress\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"kind\"],\n      \"description\": \"How an ingress plugin serves the library publicly. Required for a plugin exporting the ingress entrypoint; forbidden for every other plugin.\",\n      \"properties\": {\n        \"kind\": {\n          \"type\": \"string\",\n          \"enum\": [\"relay\", \"direct\"],\n          \"description\": \"relay: the provider relays each request to the plugin, which hands it to the library through ORIGIN. direct: the public address points at the daemon; the plugin only keeps it current.\"\n        }\n      }\n    },\n    \"theme\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"file\"],\n      \"description\": \"Where a theme package keeps its theme. Required with runtime = \\\"data\\\"; forbidden otherwise.\",\n      \"properties\": {\n        \"file\": {\n          \"type\": \"string\",\n          \"maxLength\": 200,\n          \"pattern\": \"^(?:[A-Za-z0-9_-][A-Za-z0-9._-]*/)*[A-Za-z0-9_-][A-Za-z0-9._-]*\\\\.json$\",\n          \"description\": \"Relative path of the theme document inside the package.\"\n        }\n      }\n    },\n    \"provisioning\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"provider\", \"grants\", \"outputs\"],\n      \"description\": \"The guided setup a provisioning plugin offers. Required for a plugin exporting the provisioning entrypoint; forbidden for every other plugin.\",\n      \"properties\": {\n        \"provider\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[a-z][a-z0-9-]{0,31}$\",\n          \"description\": \"The provider the grant is for (cloudflare); the account-linking screen groups plugins by it.\"\n        },\n        \"grants\": {\n          \"type\": \"array\",\n          \"minItems\": 1,\n          \"uniqueItems\": true,\n          \"description\": \"The grants the plugin accepts.\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"api_token\"] }\n        },\n        \"token_url\": {\n          \"type\": \"string\",\n          \"pattern\": \"^https://\",\n          \"maxLength\": 2048,\n          \"description\": \"Where the operator creates a token at the provider.\"\n        },\n        \"token_permissions\": {\n          \"type\": \"array\",\n          \"maxItems\": 16,\n          \"description\": \"The permissions a pasted token needs, one line each, shown on the setup screen.\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1, \"maxLength\": 120 }\n        },\n        \"inputs\": {\n          \"type\": \"array\",\n          \"uniqueItems\": true,\n          \"description\": \"Non-secret setting keys the screen asks for before running.\",\n          \"items\": { \"type\": \"string\" }\n        },\n        \"outputs\": {\n          \"type\": \"array\",\n          \"minItems\": 1,\n          \"uniqueItems\": true,\n          \"description\": \"Setting keys, secret or not, the plugin may write; the host refuses any other key in its answer.\",\n          \"items\": { \"type\": \"string\" }\n        },\n        \"deprovision\": {\n          \"type\": \"boolean\",\n          \"description\": \"Whether the plugin can remove what it created; the host offers it before the instance is deleted.\"\n        }\n      }\n    },\n    \"ai\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"description\": \"Model tasks the plugin serves on its ai entrypoint and the tasks it calls through env.AI.\",\n      \"properties\": {\n        \"serves\": {\n          \"type\": \"array\",\n          \"uniqueItems\": true,\n          \"description\": \"Tasks the plugin\'s models perform. Required, with at least one task, for a plugin exporting the ai entrypoint; forbidden for every other plugin.\",\n          \"items\": { \"$ref\": \"#/$defs/AiTask\" }\n        },\n        \"calls\": {\n          \"type\": \"array\",\n          \"uniqueItems\": true,\n          \"description\": \"Tasks the plugin runs through env.AI. Declaring any asks the operator for the AI binding.\",\n          \"items\": { \"$ref\": \"#/$defs/AiTask\" }\n        }\n      }\n    },\n    \"workerd\": { \"$ref\": \"#/$defs/WorkerdRuntime\" },\n    \"modules\": {\n      \"type\": \"array\",\n      \"items\": { \"$ref\": \"#/$defs/ModuleSpec\" }\n    },\n    \"triggers\": { \"$ref\": \"#/$defs/Triggers\" },\n    \"events\": { \"$ref\": \"#/$defs/Events\" },\n    \"bindings\": { \"$ref\": \"#/$defs/Bindings\" },\n    \"databases\": {\n      \"type\": \"array\",\n      \"description\": \"Named plugin-owned database bindings (Workers-style).\",\n      \"maxItems\": 8,\n      \"items\": { \"$ref\": \"#/$defs/DatabaseBinding\" }\n    },\n    \"vars\": {\n      \"type\": \"object\",\n      \"description\": \"Operator config binding (`CONFIG`). Declares that the guest receives CONFIG; values come from [[settings]] defaults and the plugin instance document. An empty table is the usual form.\"\n    },\n    \"settings\": {\n      \"type\": \"array\",\n      \"description\": \"Operator settings schema ([[settings]]): keys an instance document may set, their types, enum values, and defaults. The host validates documents against it and renders it in Settings. Non-secret entries require [vars]; type = \\\"secret\\\" entries require [secrets].\",\n      \"maxItems\": 32,\n      \"items\": { \"$ref\": \"#/$defs/SettingSpec\" }\n    },\n    \"secrets\": { \"$ref\": \"#/$defs/NamedBinding\" },\n    \"kv_namespaces\": {\n      \"type\": \"array\",\n      \"description\": \"Durable KV bindings (default name KV) served from the library database: Workers KVNamespace-shaped get/put/delete/list with expiration and metadata, scoped to the plugin and the row\'s namespace. Distinct from [[databases]].\",\n      \"items\": { \"$ref\": \"#/$defs/KvNamespace\" }\n    },\n    \"buckets\": {\n      \"type\": \"array\",\n      \"description\": \"Bucket bindings, shaped after Workers\' R2 binding: env.<BINDING> put/get/head/list/delete over the objects under one prefix of a storage destination the operator chooses when approving bucket:<BINDING>.\",\n      \"maxItems\": 8,\n      \"items\": { \"$ref\": \"#/$defs/BucketBinding\" }\n    },\n    \"metrics\": { \"$ref\": \"#/$defs/Metrics\" },\n    \"queues\": { \"$ref\": \"#/$defs/Queues\" },\n    \"link_codes\": { \"$ref\": \"#/$defs/LinkCodes\" },\n    \"work_fs\": { \"$ref\": \"#/$defs/NamedBinding\" },\n    \"oauth\": { \"$ref\": \"#/$defs/NamedBinding\" },\n    \"capabilities\": { \"$ref\": \"#/$defs/Capabilities\" },\n    \"cli\": { \"$ref\": \"#/$defs/CliSchema\" },\n    \"oidc\": { \"$ref\": \"#/$defs/OidcManifest\" }\n  },\n  \"allOf\": [\n    {\n      \"if\": {\n        \"properties\": { \"runtime\": { \"const\": \"workerd\" } },\n        \"required\": [\"runtime\"]\n      },\n      \"then\": { \"required\": [\"workerd\"], \"properties\": { \"work_fs\": false } }\n    },\n    {\n      \"if\": {\n        \"properties\": { \"runtime\": { \"const\": \"data\" } },\n        \"required\": [\"runtime\"]\n      },\n      \"then\": { \"required\": [\"theme\"] },\n      \"else\": { \"not\": { \"required\": [\"theme\"] } }\n    },\n    {\n      \"if\": {\n        \"anyOf\": [\n          { \"properties\": { \"runtime\": { \"const\": \"native\" } } },\n          { \"not\": { \"required\": [\"runtime\"] } }\n        ]\n      },\n      \"then\": {\n        \"required\": [\"command\"],\n        \"properties\": {\n          \"capabilities\": {\n            \"properties\": {\n              \"network\": {\n                \"properties\": {\n                  \"domains\": false\n                }\n              }\n            }\n          }\n        }\n      }\n    },\n    {\n      \"if\": {\n        \"properties\": {\n          \"runtime\": { \"const\": \"workerd\" },\n          \"capabilities\": {\n            \"properties\": {\n              \"network\": {\n                \"properties\": { \"mode\": { \"const\": \"outbound\" } },\n                \"required\": [\"mode\"]\n              }\n            },\n            \"required\": [\"network\"]\n          }\n        },\n        \"required\": [\"runtime\", \"capabilities\"]\n      },\n      \"then\": {\n        \"properties\": {\n          \"capabilities\": {\n            \"properties\": {\n              \"network\": {\n                \"required\": [\"domains\"],\n                \"properties\": {\n                  \"domains\": {\n                    \"type\": \"array\",\n                    \"minItems\": 1,\n                    \"items\": { \"type\": \"string\", \"minLength\": 1 }\n                  }\n                }\n              }\n            }\n          }\n        }\n      }\n    },\n    {\n      \"if\": {\n        \"properties\": {\n          \"entrypoints\": {\n            \"anyOf\": [{ \"contains\": { \"const\": \"storefront\" } }, { \"contains\": { \"const\": \"metadata\" } }]\n          }\n        },\n        \"required\": [\"entrypoints\"]\n      },\n      \"then\": {\n        \"required\": [\"media\"],\n        \"properties\": {\n          \"media\": {\n            \"required\": [\"works\", \"lists\"],\n            \"properties\": { \"works\": { \"minItems\": 1 }, \"lists\": { \"minItems\": 1 } }\n          }\n        }\n      },\n      \"else\": { \"properties\": { \"media\": false } }\n    },\n    {\n      \"if\": {\n        \"properties\": { \"entrypoints\": { \"contains\": { \"const\": \"metadataFiles\" } } },\n        \"required\": [\"entrypoints\"]\n      },\n      \"then\": { \"required\": [\"metadata_files\"] },\n      \"else\": { \"properties\": { \"metadata_files\": false } }\n    },\n    {\n      \"if\": {\n        \"properties\": { \"entrypoints\": { \"contains\": { \"const\": \"notifier\" } } },\n        \"required\": [\"entrypoints\"]\n      },\n      \"then\": { \"required\": [\"notifier\"] },\n      \"else\": { \"properties\": { \"notifier\": false } }\n    },\n    {\n      \"if\": {\n        \"properties\": { \"entrypoints\": { \"contains\": { \"const\": \"ingress\" } } },\n        \"required\": [\"entrypoints\"]\n      },\n      \"then\": { \"required\": [\"ingress\"] },\n      \"else\": { \"properties\": { \"ingress\": false } }\n    },\n    {\n      \"if\": {\n        \"properties\": { \"entrypoints\": { \"contains\": { \"const\": \"ai\" } } },\n        \"required\": [\"entrypoints\"]\n      },\n      \"then\": {\n        \"required\": [\"ai\"],\n        \"properties\": { \"ai\": { \"required\": [\"serves\"], \"properties\": { \"serves\": { \"minItems\": 1 } } } }\n      },\n      \"else\": { \"properties\": { \"ai\": { \"properties\": { \"serves\": { \"maxItems\": 0 } } } } }\n    }\n  ],\n  \"$defs\": {\n    \"AiTask\": {\n      \"type\": \"string\",\n      \"enum\": [\"textEmbeddings\", \"speechToText\"],\n      \"description\": \"What a model does: textEmbeddings turns each text into one vector; speechToText writes down what is said in a stretch of audio.\"\n    },\n    \"NotifierAddressField\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"key\", \"label\"],\n      \"description\": \"One field of a patron\'s personal address, such as an email address or a chat id.\",\n      \"properties\": {\n        \"key\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[a-z][a-z0-9_]{0,63}$\",\n          \"description\": \"Key in the address document; unique within the plugin.\"\n        },\n        \"label\": { \"type\": \"string\", \"minLength\": 1, \"description\": \"Label shown to the patron.\" },\n        \"required\": { \"type\": \"boolean\", \"description\": \"Whether the patron must fill it in. Defaults to false.\" },\n        \"secret\": {\n          \"type\": \"boolean\",\n          \"description\": \"Whether the value is a secret (a personal token): sealed at rest and never shown again. Defaults to false.\"\n        }\n      }\n    },\n    \"NotificationType\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"id\", \"audience\", \"severity\", \"title\"],\n      \"description\": \"One notification type the plugin raises; the host names it <plugin>:<id>.\",\n      \"properties\": {\n        \"id\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[a-z][a-z0-9_]{0,63}$\",\n          \"description\": \"Type id, unique within the plugin.\"\n        },\n        \"audience\": {\n          \"type\": \"string\",\n          \"enum\": [\"operational\", \"patron\"],\n          \"description\": \"operational goes to administrators\' channels; patron goes to the one patron a raise names. account is reserved to Bookclerk.\"\n        },\n        \"severity\": { \"type\": \"string\", \"enum\": [\"info\", \"warning\", \"critical\"] },\n        \"title\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 256,\n          \"description\": \"One-line name shown in notification settings.\"\n        }\n      }\n    },\n    \"MetadataFileDialect\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"id\", \"name\", \"fields\"],\n      \"anyOf\": [\n        { \"required\": [\"file_names\"], \"properties\": { \"file_names\": { \"minItems\": 1 } } },\n        { \"required\": [\"suffixes\"], \"properties\": { \"suffixes\": { \"minItems\": 1 } } }\n      ],\n      \"if\": { \"required\": [\"fields\"], \"properties\": { \"fields\": { \"contains\": { \"const\": \"credits\" } } } },\n      \"then\": { \"required\": [\"credit_roles\"], \"properties\": { \"credit_roles\": { \"minItems\": 1 } } },\n      \"else\": { \"properties\": { \"credit_roles\": { \"maxItems\": 0 } } },\n      \"description\": \"One metadata file format. The host routes a file by exact name first, then by the longest matching suffix, both compared without ASCII case.\",\n      \"properties\": {\n        \"id\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[a-z][a-z0-9_]{0,63}$\",\n          \"description\": \"Dialect id, unique within the plugin; passed back in parse and render.\"\n        },\n        \"name\": { \"type\": \"string\", \"minLength\": 1, \"description\": \"Name shown in settings and on a book\'s files list.\" },\n        \"file_names\": {\n          \"type\": \"array\",\n          \"description\": \"Exact file names the dialect reads (metadata.json).\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1 }\n        },\n        \"suffixes\": {\n          \"type\": \"array\",\n          \"description\": \"File name endings the dialect reads (.opf, .metadata.json); each starts with a dot.\",\n          \"items\": { \"type\": \"string\", \"pattern\": \"^\\\\..+\" }\n        },\n        \"fields\": {\n          \"type\": \"array\",\n          \"minItems\": 1,\n          \"description\": \"Fields the format carries.\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"title\", \"subtitle\", \"description\", \"publisher\", \"publishedAt\", \"language\", \"genres\", \"tags\", \"abridgement\", \"expressionKind\", \"identifiers\", \"credits\", \"series\", \"chapters\", \"duration\"] }\n        },\n        \"credit_roles\": {\n          \"type\": \"array\",\n          \"description\": \"Credit roles the format carries; required exactly when fields names credits.\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"author\", \"narrator\", \"translator\", \"editor\", \"illustrator\", \"publisher\", \"host\", \"cast\", \"adaptor\"] }\n        },\n        \"writes\": { \"type\": \"boolean\", \"description\": \"Whether the dialect also writes files (render). Defaults to false.\" }\n      }\n    },\n    \"Capabilities\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"network\"],\n      \"properties\": {\n        \"network\": { \"$ref\": \"#/$defs/NetworkCapabilities\" },\n        \"media_hosts\": { \"$ref\": \"#/$defs/MediaHosts\" }\n      }\n    },\n    \"MediaHosts\": {\n      \"type\": \"object\",\n      \"description\": \"Hosts beyond the plugin\'s network grant that its cover, picture and sample addresses may name. The plugin itself never reaches them. Shown on the consent form; the operator may refuse.\",\n      \"additionalProperties\": false,\n      \"required\": [\"hosts\", \"reason\"],\n      \"properties\": {\n        \"hosts\": {\n          \"type\": \"array\",\n          \"description\": \"Exact hosts or *. wildcards (never *).\",\n          \"minItems\": 1,\n          \"maxItems\": 32,\n          \"uniqueItems\": true,\n          \"items\": {\n            \"type\": \"string\",\n            \"minLength\": 1,\n            \"pattern\": \"^(\\\\*\\\\.)?[^*\\\\s,/:%@?#\\\\\\\\]+$\"\n          }\n        },\n        \"reason\": {\n          \"type\": \"string\",\n          \"description\": \"One line for the operator on what these hosts serve.\",\n          \"minLength\": 1,\n          \"maxLength\": 300,\n          \"pattern\": \"^[^\\\\r\\\\n]+$\"\n        }\n      }\n    },\n    \"NetworkCapabilities\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"mode\"],\n      \"properties\": {\n        \"mode\": { \"type\": \"string\", \"enum\": [\"deny\", \"outbound\"] },\n        \"domains\": {\n          \"type\": \"array\",\n          \"description\": \"Workerd-only: initial-request host allowlist for isolate egress. Forbidden on runtime=native. The operator may add destinations beyond this list; the guest cannot.\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1 }\n        },\n        \"tcp\": {\n          \"type\": \"array\",\n          \"description\": \"Raw TCP connect grants (host + ports). Fetch domain grants do not imply TCP.\",\n          \"items\": { \"$ref\": \"#/$defs/TcpCapability\" }\n        },\n        \"allow_undeclared_public_redirects\": {\n          \"type\": \"boolean\",\n          \"description\": \"When true, fetch redirects may target undeclared public hosts. Address-space policy still applies.\"\n        },\n        \"address_cidrs\": {\n          \"type\": \"array\",\n          \"description\": \"Explicit CIDR grants beyond the public Internet. No blanket private=true.\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1 }\n        },\n        \"own_user_agent\": { \"$ref\": \"#/$defs/OwnUserAgent\" }\n      },\n      \"if\": { \"properties\": { \"mode\": { \"const\": \"deny\" } } },\n      \"then\": { \"not\": { \"required\": [\"own_user_agent\"] } }\n    },\n    \"OwnUserAgent\": {\n      \"type\": \"object\",\n      \"description\": \"Hosts that receive the plugin\'s own User-Agent instead of the host\'s bookclerk/<version> agent. Shown on the consent form; the operator may refuse.\",\n      \"additionalProperties\": false,\n      \"required\": [\"hosts\", \"reason\"],\n      \"properties\": {\n        \"hosts\": {\n          \"type\": \"array\",\n          \"description\": \"Exact hosts or *. wildcards (never *).\",\n          \"minItems\": 1,\n          \"maxItems\": 32,\n          \"items\": {\n            \"type\": \"string\",\n            \"minLength\": 1,\n            \"pattern\": \"^(\\\\*\\\\.)?[^*\\\\s,/:%@?#\\\\\\\\]+$\"\n          }\n        },\n        \"reason\": {\n          \"type\": \"string\",\n          \"description\": \"One line for the operator on why these hosts need the plugin\'s own agent, such as the app API contract it follows.\",\n          \"minLength\": 1,\n          \"maxLength\": 300,\n          \"pattern\": \"^[^\\\\r\\\\n]+$\"\n        }\n      }\n    },\n    \"TcpCapability\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"host\", \"ports\"],\n      \"properties\": {\n        \"host\": { \"type\": \"string\", \"minLength\": 1 },\n        \"ports\": {\n          \"type\": \"array\",\n          \"items\": { \"type\": \"integer\", \"minimum\": 1, \"maximum\": 65535 },\n          \"minItems\": 1\n        }\n      }\n    },\n    \"Triggers\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"properties\": {\n        \"crons\": {\n          \"type\": \"array\",\n          \"description\": \"Five-field UTC cron schedules (minute hour day-of-month month day-of-week) for the default entrypoint\'s scheduled(controller) handler, as in Workers. Values, ranges, lists, */step and JAN-DEC / SUN-SAT names; no L, W, # or @macros. At most 8, no duplicates.\",\n          \"maxItems\": 8,\n          \"uniqueItems\": true,\n          \"items\": {\n            \"type\": \"string\",\n            \"minLength\": 9,\n            \"maxLength\": 128,\n            \"pattern\": \"^\\\\s*\\\\S+(\\\\s+\\\\S+){4}\\\\s*$\"\n          }\n        },\n        \"jobs\": {\n          \"type\": \"array\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1 }\n        }\n      }\n    },\n    \"Events\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"properties\": {\n        \"consumers\": {\n          \"type\": \"array\",\n          \"items\": { \"$ref\": \"#/$defs/EventConsumer\" }\n        },\n        \"producers\": {\n          \"type\": \"array\",\n          \"items\": { \"$ref\": \"#/$defs/EventProducer\" }\n        }\n      }\n    },\n    \"EventConsumer\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"type\"],\n      \"properties\": {\n        \"type\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"pattern\": \"^[a-z][a-z0-9_]*$\"\n        },\n        \"schema_versions\": {\n          \"type\": \"array\",\n          \"items\": { \"type\": \"integer\", \"minimum\": 1 },\n          \"minItems\": 1\n        },\n        \"supports_suspend\": { \"type\": \"boolean\", \"default\": false },\n        \"resource_class\": { \"type\": \"string\", \"enum\": [\"network\"], \"default\": \"network\" },\n        \"filter\": { \"type\": \"object\" },\n        \"max_retries\": { \"type\": \"integer\", \"minimum\": 0 },\n        \"message_retention_period\": { \"type\": \"integer\", \"minimum\": 60, \"maximum\": 1209600 },\n        \"required\": {\n          \"type\": \"boolean\",\n          \"default\": false,\n          \"description\": \"True when the plugin cannot run without this event; needs a reason.\"\n        },\n        \"identity\": {\n          \"type\": \"object\",\n          \"additionalProperties\": false,\n          \"description\": \"Ask to learn who the event is about; without it the host leaves those fields out.\",\n          \"properties\": {\n            \"required\": { \"type\": \"boolean\", \"default\": false },\n            \"reason\": { \"type\": \"string\", \"minLength\": 1, \"maxLength\": 300 }\n          }\n        },\n        \"reason\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 300,\n          \"description\": \"Why the plugin wants the event, shown on the consent screen (one line).\"\n        },\n        \"from\": {\n          \"type\": \"array\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1, \"maxLength\": 512 },\n          \"maxItems\": 16,\n          \"uniqueItems\": true,\n          \"description\": \"Plugin keys to accept the event from (`platform:bookclerk/source-chirp`); only for events plugins publish.\"\n        }\n      }\n    },\n    \"EventProducer\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"type\"],\n      \"properties\": {\n        \"type\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"pattern\": \"^[a-z][a-z0-9_]*$\"\n        },\n        \"binding\": { \"type\": \"string\", \"minLength\": 1 },\n        \"required\": {\n          \"type\": \"boolean\",\n          \"default\": false,\n          \"description\": \"True when the plugin cannot run without publishing this event; needs a reason.\"\n        },\n        \"reason\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 300,\n          \"description\": \"Why the plugin publishes the event, shown on the consent screen (one line).\"\n        }\n      }\n    },\n    \"Bindings\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"description\": \"What the plugin looks up and changes through `env.LIBRARY`, `env.ACTIVITY`, `env.DISCOVER` and `env.PATRONS`. Each row asks an Administrator for the consent scope of the same name.\",\n      \"properties\": {\n        \"library\": {\n          \"type\": \"object\",\n          \"additionalProperties\": false,\n          \"properties\": {\n            \"books\": { \"$ref\": \"#/$defs/LookupBindingRow\" },\n            \"downloads\": { \"$ref\": \"#/$defs/BindingRow\" },\n            \"holdings\": {\n              \"allOf\": [{ \"$ref\": \"#/$defs/IdentityBindingRow\" }],\n              \"properties\": { \"access\": { \"items\": { \"const\": \"read\" } } }\n            },\n            \"fingerprints\": { \"$ref\": \"#/$defs/LookupBindingRow\" },\n            \"listings\": { \"$ref\": \"#/$defs/LookupBindingRow\" }\n          }\n        },\n        \"activity\": {\n          \"type\": \"object\",\n          \"additionalProperties\": false,\n          \"properties\": {\n            \"wishlist\": { \"$ref\": \"#/$defs/IdentityBindingRow\" },\n            \"follows\": { \"$ref\": \"#/$defs/IdentityBindingRow\" },\n            \"progress\": { \"$ref\": \"#/$defs/IdentityBindingRow\" },\n            \"ratings\": { \"$ref\": \"#/$defs/IdentityBindingRow\" },\n            \"reviews\": { \"$ref\": \"#/$defs/IdentityBindingRow\" }\n          }\n        },\n        \"discover\": {\n          \"type\": \"object\",\n          \"additionalProperties\": false,\n          \"properties\": {\n            \"search\": { \"$ref\": \"#/$defs/LookupBindingRow\" },\n            \"shelves\": { \"$ref\": \"#/$defs/LookupBindingRow\" }\n          }\n        },\n        \"patrons\": { \"$ref\": \"#/$defs/BindingRow\" }\n      }\n    },\n    \"BindingAccess\": {\n      \"type\": \"array\",\n      \"items\": { \"enum\": [\"read\", \"write\"] },\n      \"minItems\": 1,\n      \"uniqueItems\": true,\n      \"description\": \"`read` looks things up, `write` changes them.\"\n    },\n    \"BindingRow\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"access\"],\n      \"properties\": {\n        \"access\": { \"$ref\": \"#/$defs/BindingAccess\" },\n        \"required\": {\n          \"type\": \"boolean\",\n          \"default\": false,\n          \"description\": \"True when the plugin cannot run without all of `access`; needs a reason.\"\n        },\n        \"reason\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 300,\n          \"description\": \"Why the plugin asks, shown on the consent screen (one line).\"\n        }\n      }\n    },\n    \"LookupBindingRow\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"access\"],\n      \"properties\": {\n        \"access\": { \"type\": \"array\", \"items\": { \"const\": \"read\" }, \"minItems\": 1, \"maxItems\": 1 },\n        \"required\": {\n          \"type\": \"boolean\",\n          \"default\": false,\n          \"description\": \"True when the plugin cannot run without all of `access`; needs a reason.\"\n        },\n        \"reason\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 300,\n          \"description\": \"Why the plugin asks, shown on the consent screen (one line).\"\n        }\n      }\n    },\n    \"IdentityBindingRow\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"access\"],\n      \"properties\": {\n        \"access\": { \"$ref\": \"#/$defs/BindingAccess\" },\n        \"required\": {\n          \"type\": \"boolean\",\n          \"default\": false,\n          \"description\": \"True when the plugin cannot run without all of `access`; needs a reason.\"\n        },\n        \"reason\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 300,\n          \"description\": \"Why the plugin asks, shown on the consent screen (one line).\"\n        },\n        \"identity\": {\n          \"type\": \"object\",\n          \"additionalProperties\": false,\n          \"description\": \"Ask to learn who each looked-up entry is about; only with `read`.\",\n          \"properties\": {\n            \"required\": { \"type\": \"boolean\", \"default\": false },\n            \"reason\": { \"type\": \"string\", \"minLength\": 1, \"maxLength\": 300 }\n          }\n        }\n      }\n    },\n    \"Queues\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"description\": \"Workers Queues: producers are `env` send bindings, consumers are `queue(batch)` triggers. Queue names are `[a-z0-9][a-z0-9._-]*` (at most 63 chars); the `core.` and `host.` prefixes are reserved for the host.\",\n      \"properties\": {\n        \"producers\": { \"type\": \"array\", \"items\": { \"$ref\": \"#/$defs/QueueProducer\" } },\n        \"consumers\": { \"type\": \"array\", \"items\": { \"$ref\": \"#/$defs/QueueConsumer\" } }\n      }\n    },\n    \"QueueProducer\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"queue\", \"binding\"],\n      \"properties\": {\n        \"queue\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 63,\n          \"pattern\": \"^[a-z0-9][a-z0-9._-]*$\"\n        },\n        \"binding\": { \"type\": \"string\", \"minLength\": 1, \"pattern\": \"^[A-Z][A-Z0-9_]*$\" }\n      }\n    },\n    \"QueueConsumer\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"queue\"],\n      \"properties\": {\n        \"queue\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 63,\n          \"pattern\": \"^[a-z0-9][a-z0-9._-]*$\"\n        },\n        \"max_batch_size\": { \"type\": \"integer\", \"minimum\": 1, \"maximum\": 100, \"default\": 10 },\n        \"max_batch_timeout\": { \"type\": \"integer\", \"minimum\": 0, \"maximum\": 60, \"default\": 5 },\n        \"max_retries\": { \"type\": \"integer\", \"minimum\": 0, \"maximum\": 100, \"default\": 3 },\n        \"dead_letter_queue\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 63,\n          \"pattern\": \"^[a-z0-9][a-z0-9._-]*$\"\n        },\n        \"retry_delay\": { \"type\": \"integer\", \"minimum\": 0, \"maximum\": 43200, \"default\": 0 },\n        \"max_concurrency\": { \"type\": \"integer\", \"minimum\": 1 },\n        \"message_retention_period\": { \"type\": \"integer\", \"minimum\": 60, \"maximum\": 1209600 }\n      }\n    },\n    \"LinkCodes\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"description\": \"Codes a person makes in the web app and types where the plugin serves them. Needs `write` in `[bindings.patrons]`.\",\n      \"required\": [\"queue\"],\n      \"anyOf\": [{ \"required\": [\"patron\"] }, { \"required\": [\"library\"] }],\n      \"properties\": {\n        \"queue\": {\n          \"type\": \"string\",\n          \"description\": \"The plugin\'s queue the host announces each code on: one of its `[[queues.consumers]]`.\"\n        },\n        \"patron\": { \"$ref\": \"#/$defs/LinkCodeKind\", \"description\": \"Codes that link a patron\'s account elsewhere to them.\" },\n        \"library\": { \"$ref\": \"#/$defs/LinkCodeKind\", \"description\": \"Codes an Administrator makes, that connect something for everyone.\" }\n      }\n    },\n    \"LinkCodeKind\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"name\", \"hint\"],\n      \"properties\": {\n        \"name\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 40,\n          \"description\": \"What is linked, such as `Discord` (one line).\"\n        },\n        \"hint\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 200,\n          \"description\": \"Where to type the code (one line).\"\n        }\n      }\n    },\n    \"SettingSpec\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"key\", \"type\"],\n      \"properties\": {\n        \"key\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[a-z][a-z0-9_]{0,63}$\",\n          \"description\": \"Setting key, unique within the plugin; the CONFIG / SECRETS property name.\"\n        },\n        \"label\": { \"type\": \"string\", \"description\": \"Operator-facing label; defaults to the key.\" },\n        \"type\": {\n          \"type\": \"string\",\n          \"enum\": [\"string\", \"bool\", \"integer\", \"enum\", \"secret\"],\n          \"description\": \"Value type. `secret` values are sealed by the host and delivered in SECRETS, never stored in the instance document.\"\n        },\n        \"values\": {\n          \"type\": \"array\",\n          \"maxItems\": 64,\n          \"description\": \"Allowed values for type = \\\"enum\\\"; forbidden otherwise.\",\n          \"items\": {\n            \"type\": \"object\",\n            \"additionalProperties\": false,\n            \"required\": [\"id\"],\n            \"properties\": {\n              \"id\": { \"type\": \"string\", \"minLength\": 1, \"maxLength\": 1024 },\n              \"label\": { \"type\": \"string\" }\n            }\n          }\n        },\n        \"default\": {\n          \"type\": [\"string\", \"boolean\", \"integer\"],\n          \"description\": \"Default applied when the instance document omits the key. Not allowed for secrets.\"\n        },\n        \"required\": { \"type\": \"boolean\", \"default\": false },\n        \"description\": { \"type\": \"string\" }\n      }\n    },\n    \"DatabaseBinding\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"binding\"],\n      \"properties\": {\n        \"binding\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[A-Z][A-Z0-9_]*$\",\n          \"maxLength\": 32\n        }\n      }\n    },\n    \"BucketBinding\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"binding\"],\n      \"properties\": {\n        \"binding\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[A-Z][A-Z0-9_]*$\",\n          \"maxLength\": 32\n        }\n      }\n    },\n    \"Metrics\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"description\": \"Custom metrics: dataset bindings with Workers Analytics Engine\'s writeDataPoint({ blobs, doubles, indexes }), aggregated into OTLP metrics named <dataset>.<double name> with the blobs as attributes. The operator approves metrics:<BINDING>.\",\n      \"properties\": {\n        \"datasets\": {\n          \"type\": \"array\",\n          \"maxItems\": 8,\n          \"items\": { \"$ref\": \"#/$defs/MetricsDataset\" }\n        }\n      }\n    },\n    \"MetricsDataset\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"binding\", \"dataset\"],\n      \"properties\": {\n        \"binding\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[A-Z][A-Z0-9_]*$\",\n          \"maxLength\": 32\n        },\n        \"dataset\": { \"$ref\": \"#/$defs/DatasetName\" },\n        \"blobs\": {\n          \"type\": \"array\",\n          \"description\": \"Attribute names of blob1 onwards.\",\n          \"maxItems\": 20,\n          \"uniqueItems\": true,\n          \"items\": { \"$ref\": \"#/$defs/DatasetName\" }\n        },\n        \"doubles\": {\n          \"type\": \"array\",\n          \"description\": \"What double1 onwards mean; an undeclared double is summed as double<N>.\",\n          \"maxItems\": 20,\n          \"items\": { \"$ref\": \"#/$defs/DatasetDouble\" }\n        }\n      }\n    },\n    \"DatasetDouble\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"name\"],\n      \"properties\": {\n        \"name\": {\n          \"allOf\": [\n            { \"$ref\": \"#/$defs/DatasetName\" },\n            { \"not\": { \"const\": \"data_points\" } }\n          ]\n        },\n        \"aggregation\": {\n          \"enum\": [\"sum\", \"histogram\", \"last_value\", \"max\"],\n          \"default\": \"sum\"\n        },\n        \"unit\": {\n          \"type\": \"string\",\n          \"description\": \"UCUM unit such as By, s or {download}.\",\n          \"pattern\": \"^[!-~]*$\",\n          \"maxLength\": 31\n        }\n      }\n    },\n    \"DatasetName\": {\n      \"type\": \"string\",\n      \"pattern\": \"^[a-z][a-z0-9_]*$\",\n      \"maxLength\": 63\n    },\n    \"NamedBinding\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"properties\": {\n        \"binding\": { \"type\": \"string\", \"minLength\": 1 }\n      }\n    },\n    \"KvNamespace\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"properties\": {\n        \"binding\": { \"type\": \"string\", \"minLength\": 1 },\n        \"namespace\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 63,\n          \"pattern\": \"^[a-z0-9][a-z0-9._-]*$\"\n        },\n        \"max_value_bytes\": { \"type\": \"integer\", \"minimum\": 1, \"maximum\": 1048576, \"default\": 65536 },\n        \"max_keys\": { \"type\": \"integer\", \"minimum\": 1, \"maximum\": 1000000, \"default\": 10000 }\n      }\n    },\n    \"WorkerdRuntime\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"compatibility_date\", \"main_module\"],\n      \"properties\": {\n        \"compatibility_date\": {\n          \"type\": \"string\",\n          \"minLength\": 10,\n          \"maxLength\": 10,\n          \"pattern\": \"^[0-9]{4}-[0-9]{2}-[0-9]{2}$\",\n          \"description\": \"Calendar YYYY-MM-DD. A date newer than the pinned workerd compatibility date 2026-12-17 warns and falls back to that pin when the isolate loads. The pattern checks shape only; checkers reject impossible days such as 2026-02-31.\"\n        },\n        \"compatibility_flags\": {\n          \"type\": \"array\",\n          \"description\": \"Exact allowlist: python_workers and disable_python_external_sdk. Both are required together when the guest is Python and forbidden otherwise. The host does not append missing flags.\",\n          \"items\": {\n            \"type\": \"string\",\n            \"enum\": [\"python_workers\", \"disable_python_external_sdk\"]\n          }\n        },\n        \"main_module\": { \"type\": \"string\", \"minLength\": 1 },\n        \"modules_dir\": { \"type\": \"string\", \"default\": \"modules\" },\n        \"entrypoint\": { \"type\": \"string\", \"default\": \"default\" },\n        \"limits\": { \"$ref\": \"#/$defs/WorkerdLimits\" }\n      }\n    },\n    \"WorkerdLimits\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"properties\": {\n        \"cpu_ms\": { \"type\": \"integer\", \"minimum\": 0 },\n        \"subrequests\": { \"type\": \"integer\", \"minimum\": 0 }\n      }\n    },\n    \"ModuleSpec\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"name\"],\n      \"properties\": {\n        \"name\": { \"type\": \"string\" },\n        \"path\": {\n          \"type\": \"string\",\n          \"description\": \"Source file relative to the plugin root. When path is omitted or empty, name is the modules-directory source.\"\n        },\n        \"type\": { \"type\": \"string\", \"default\": \"js\" }\n      }\n    },\n    \"CliSchema\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"properties\": {\n        \"commands\": {\n          \"type\": \"array\",\n          \"items\": { \"$ref\": \"#/$defs/CliCommandSpec\" }\n        }\n      }\n    },\n    \"CliCommandSpec\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"name\"],\n      \"properties\": {\n        \"name\": { \"type\": \"string\" },\n        \"about\": { \"type\": \"string\" },\n        \"args\": {\n          \"type\": \"array\",\n          \"items\": { \"$ref\": \"#/$defs/CliArgSpec\" }\n        }\n      }\n    },\n    \"CliArgSpec\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"name\"],\n      \"properties\": {\n        \"name\": { \"type\": \"string\" },\n        \"long\": { \"type\": \"string\" },\n        \"short\": { \"type\": \"string\", \"maxLength\": 1 },\n        \"kind\": {\n          \"type\": \"string\",\n          \"enum\": [\"string\", \"bool\", \"int\", \"path\"],\n          \"default\": \"string\"\n        },\n        \"required\": { \"type\": \"boolean\" },\n        \"default\": { \"type\": \"string\" },\n        \"about\": { \"type\": \"string\" },\n        \"positional\": { \"type\": \"boolean\" }\n      }\n    },\n    \"OidcManifest\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"properties\": {\n        \"clients\": {\n          \"type\": \"array\",\n          \"items\": { \"$ref\": \"#/$defs/OidcClient\" }\n        }\n      }\n    },\n    \"OidcClient\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"client_id\", \"callback_path\", \"origin_config_key\"],\n      \"properties\": {\n        \"client_id\": { \"type\": \"string\", \"minLength\": 1 },\n        \"display_name\": { \"type\": \"string\" },\n        \"callback_path\": { \"type\": \"string\", \"pattern\": \"^/\" },\n        \"public_client\": { \"type\": \"boolean\", \"default\": true },\n        \"default_scopes\": {\n          \"type\": \"array\",\n          \"items\": { \"type\": \"string\" }\n        },\n        \"issue_refresh_token\": { \"type\": \"boolean\", \"default\": true },\n        \"origin_config_key\": { \"type\": \"string\", \"minLength\": 1 }\n      }\n    }\n  }\n}\n";
```

Embedded JSON Schema for install `plugin.toml` files (shared with language
SDK author tools and `bookclerk plugins` validation).
