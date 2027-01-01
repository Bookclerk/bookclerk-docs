# bookclerk_plugin_sdk.abi

GENERATED FILE - do not edit. Run `python3 scripts/gen-plugin-abi.py --write` after changing crates/bookclerk-plugin-abi/schema/plugin.capnp.

Author-facing Python projection of every struct, union, enum, and
interface in `crates/bookclerk-plugin-abi/schema/plugin.capnp`.
TypedDict keys are the schema names (camelCase). Cap'n Proto unions
become `{"kind": ..., "value": ...}` TypedDict unions; `Void`
members carry no `value`. 64-bit integers are Python `int`; `Data`
is `bytes`. Interfaces are `Protocol` classes with `async` methods.

| Name | Kind | Summary |
| --- | --- | --- |
| [`ScalarLimits`](#scalarlimits) | class | Guest-advertised caps for `rpc.scalarLimits`; never above the file constants. |
| [`PluginError`](#pluginerror) | class | `code` is a snake_case string (`not_found`, `invalid_cursor`, …). Unknown codes are forwarded as-is; SDKs surface them as PluginErrorCode.unknown while retaining the raw wire code. |
| [`ObjectMetadata`](#objectmetadata) | class | Full metadata of one stored object. |
| [`ObjectInfo`](#objectinfo) | class | Compact object entry in a list page. |
| [`ListOptions`](#listoptions) | class | Paging options for `Destination.list`. |
| [`ListPage`](#listpage) | class | One page of `Destination.list` results. |
| [`ByteRange`](#byterange) | class | Half-open byte window `[offset, offset + length)`. |
| [`ReadOptions`](#readoptions) | class | Options for `Destination.get`. |
| [`WriteOptions`](#writeoptions) | class | Options for `Destination.put`. |
| [`PutResult`](#putresult) | class | Summary of a stored (or committed) object. |
| [`CopyResult`](#copyresult) | class | Summary of a server-side copy. |
| [`MoveOptions`](#moveoptions) | class | Options for `Destination.move` and `Destination.moveMany`. Fields are only ever appended. |
| [`MoveResult`](#moveresult) | class | Summary of `Destination.move`. |
| [`MoveManyTargetPairs`](#movemanytargetpairs) | class | `MoveManyTarget` member `pairs`. |
| [`MoveManyTargetPrefix`](#movemanytargetprefix) | class | `MoveManyTarget` member `prefix`. |
| [`MoveManyRequest`](#movemanyrequest) | class | Argument of `Destination.moveMany`. Fields are only ever appended. |
| [`KeyOutcome`](#keyoutcome) | class | Outcome for one key of a batch call. |
| [`MoveManyPage`](#movemanypage) | class | One page of `Destination.moveMany` progress. |
| [`DeleteManyResult`](#deletemanyresult) | class | Result of `Destination.deleteMany`. |
| [`HeadManyResult`](#headmanyresult) | class | Result of `Destination.headMany`. |
| [`TranslateKeysResult`](#translatekeysresult) | class | Success payload of `Destination.translateKeys`. |
| [`ChangesRequest`](#changesrequest) | class | Argument of `Destination.changes`. Fields are only ever appended. |
| [`ObjectChange`](#objectchange) | class | One entry of a change feed. |
| [`ChangesPage`](#changespage) | class | One page of `Destination.changes`. |
| [`PluginDescribe`](#plugindescribe) | class | Guest identity and negotiation surface returned by `describe()`. |
| [`OidcClientTemplate`](#oidcclienttemplate) | class | Bookclerk-as-IdP relying-party template. Plugins declare callback path and client id; the host materializes `oidc_clients` rows and remains the AS. `originConfigKey` is a dotted config path (e.g. integrations.audiobookshelf.base_url). |
| [`OidcClientsOk`](#oidcclientsok) | class | Success payload of `Oidc.clients`. |
| [`OidcClientsReplyOk`](#oidcclientsreplyok) | class | `OidcClientsReply` member `ok`. |
| [`OidcClientsReplyErr`](#oidcclientsreplyerr) | class | `OidcClientsReply` member `err`. |
| [`ExtensibleConfig`](#extensibleconfig) | class | Plugin-specific extensible config. Not a substitute for typed ABI fields. |
| [`Bindings`](#bindings) | class | Host-granted bindings for one `PluginWorker.open` (`env` in the Workers idiom). OS paths, FDs, and sockets are transport-private. Capability fields are null when the manifest does not declare (or the operator did not grant) the binding. |
| [`HostValue`](#hostvalue) | class | One read-only value the host hands a guest: a `HOST_ENV` variable or a `HOST_FILES` file. |
| [`NetworkGrant`](#networkgrant) | class | The network grant in effect for one `PluginWorker.open`. Read-only feedback: the host enforces the grant whatever the guest does with this. |
| [`SettingNetworkGrant`](#settingnetworkgrant) | class | One network setting and the destination its value names. |
| [`Entrypoints`](#entrypoints) | class | Exported entrypoints returned by `PluginWorker.open`. One capability per `plugin.toml` `entrypoints` entry / trigger; null when not exported. The host refuses an entrypoint the manifest or operator grant did not allow. |
| [`EntrypointsReplyOk`](#entrypointsreplyok) | class | `EntrypointsReply` member `ok`. |
| [`EntrypointsReplyErr`](#entrypointsreplyerr) | class | `EntrypointsReply` member `err`. |
| [`JobInvocation`](#jobinvocation) | class | Durable command envelope (not a domain event). Command payload schema version and checkpoint schema versions are independent of the plugin ABI. The envelope itself is not persisted as opaque bytes across ABI majors. Idempotency keys are scoped to (account, plugin, commandType) until a terminal fenced outcome is committed. |
| [`CompletedOutcome`](#completedoutcome) | class | Job finished successfully. |
| [`RetryableOutcome`](#retryableoutcome) | class | Job failed transiently; the host reschedules it. |
| [`RejectedOutcome`](#rejectedoutcome) | class | Job failed permanently; no retry. |
| [`CancelledOutcome`](#cancelledoutcome) | class | Job observed cancellation and stopped. |
| [`SuspendedOutcome`](#suspendedoutcome) | class | Job released the process and asks to be resumed later. |
| [`JobOutcomeCompleted`](#joboutcomecompleted) | class | `JobOutcome` member `completed`. |
| [`JobOutcomeRetryable`](#joboutcomeretryable) | class | `JobOutcome` member `retryable`. |
| [`JobOutcomeRejected`](#joboutcomerejected) | class | `JobOutcome` member `rejected`. |
| [`JobOutcomeCancelled`](#joboutcomecancelled) | class | `JobOutcome` member `cancelled`. |
| [`JobOutcomeSuspended`](#joboutcomesuspended) | class | `JobOutcome` member `suspended`. |
| [`DomainEvent`](#domainevent) | class | Domain event (not a job). Outbox-produced, at-least-once, idempotent consume. |
| [`EventAck`](#eventack) | class | Event handled; the host marks it delivered. |
| [`EventRetry`](#eventretry) | class | Redeliver later. |
| [`EventReject`](#eventreject) | class | Event rejected; the host records the reason and stops delivering. |
| [`EventDeadLetter`](#eventdeadletter) | class | Event moved to the dead-letter queue for operator review. |
| [`EventSuspended`](#eventsuspended) | class | Append-only. Mirrors job SuspendedOutcome; event handlers persist a bounded checkpoint and release the process until wakeAtUnixMs. Optional wake-on-matching-event fields (empty = timestamp-only). |
| [`EventResultAck`](#eventresultack) | class | `EventResult` member `ack`. |
| [`EventResultRetry`](#eventresultretry) | class | `EventResult` member `retry`. |
| [`EventResultReject`](#eventresultreject) | class | `EventResult` member `reject`. |
| [`EventResultDeadLetter`](#eventresultdeadletter) | class | `EventResult` member `deadLetter`. |
| [`EventResultSuspended`](#eventresultsuspended) | class | `EventResult` member `suspended`. |
| [`EventBatch`](#eventbatch) | class | One `EventConsumer.event` delivery: at most `maxListPage` events, each bounded by `maxEventPayloadBytes` / `maxCheckpointBytes`. |
| [`EventBatchReplyOk`](#eventbatchreplyok) | class | `EventBatchReply` member `ok`. |
| [`EventBatchReplyErr`](#eventbatchreplyerr) | class | `EventBatchReply` member `err`. |
| [`EventReadRequest`](#eventreadrequest) | class | Request of `EventPublisher.read`: one page of past outbox events, oldest first. Only types the instance's consented `[[events.consumers]]` rows subscribe to are returned, through the same schema-version and filter match as delivery, and only back to `[events].retention_days`. |
| [`EventReadPage`](#eventreadpage) | class | Success payload of `EventPublisher.read`. |
| [`EventReadReplyOk`](#eventreadreplyok) | class | `EventReadReply` member `ok`. |
| [`EventReadReplyErr`](#eventreadreplyerr) | class | `EventReadReply` member `err`. |
| [`JobController`](#jobcontroller) | class | Everything one `JobRunner.job` invocation may touch. Capabilities are host-served; the guest never sees OS paths or sockets. |
| [`HeadOk`](#headok) | class | Success payload of `Destination.head`. |
| [`HeadReplyOk`](#headreplyok) | class | `HeadReply` member `ok`. |
| [`HeadReplyErr`](#headreplyerr) | class | `HeadReply` member `err`. |
| [`ListReplyOk`](#listreplyok) | class | `ListReply` member `ok`. |
| [`ListReplyErr`](#listreplyerr) | class | `ListReply` member `err`. |
| [`GetOk`](#getok) | class | Success payload of `Destination.get`. |
| [`GetReplyOk`](#getreplyok) | class | `GetReply` member `ok`. |
| [`GetReplyErr`](#getreplyerr) | class | `GetReply` member `err`. |
| [`PutReplyOk`](#putreplyok) | class | `PutReply` member `ok`. |
| [`PutReplyErr`](#putreplyerr) | class | `PutReply` member `err`. |
| [`CopyReplyOk`](#copyreplyok) | class | `CopyReply` member `ok`. |
| [`CopyReplyErr`](#copyreplyerr) | class | `CopyReply` member `err`. |
| [`MoveReplyOk`](#movereplyok) | class | `MoveReply` member `ok`. |
| [`MoveReplyErr`](#movereplyerr) | class | `MoveReply` member `err`. |
| [`MoveManyReplyOk`](#movemanyreplyok) | class | `MoveManyReply` member `ok`. |
| [`MoveManyReplyErr`](#movemanyreplyerr) | class | `MoveManyReply` member `err`. |
| [`DeleteManyReplyOk`](#deletemanyreplyok) | class | `DeleteManyReply` member `ok`. |
| [`DeleteManyReplyErr`](#deletemanyreplyerr) | class | `DeleteManyReply` member `err`. |
| [`HeadManyReplyOk`](#headmanyreplyok) | class | `HeadManyReply` member `ok`. |
| [`HeadManyReplyErr`](#headmanyreplyerr) | class | `HeadManyReply` member `err`. |
| [`TranslateKeysReplyOk`](#translatekeysreplyok) | class | `TranslateKeysReply` member `ok`. |
| [`TranslateKeysReplyErr`](#translatekeysreplyerr) | class | `TranslateKeysReply` member `err`. |
| [`ChangesReplyOk`](#changesreplyok) | class | `ChangesReply` member `ok`. |
| [`ChangesReplyErr`](#changesreplyerr) | class | `ChangesReply` member `err`. |
| [`EmptyReplyOk`](#emptyreplyok) | class | `EmptyReply` member `ok`. |
| [`EmptyReplyErr`](#emptyreplyerr) | class | `EmptyReply` member `err`. |
| [`PullOk`](#pullok) | class | Success payload of `ByteSource.pull`. |
| [`PullReplyOk`](#pullreplyok) | class | `PullReply` member `ok`. |
| [`PullReplyErr`](#pullreplyerr) | class | `PullReply` member `err`. |
| [`OpenOk`](#openok) | class | Success payload of `Source.open`. |
| [`OpenReplyOk`](#openreplyok) | class | `OpenReply` member `ok`. |
| [`OpenReplyErr`](#openreplyerr) | class | `OpenReply` member `err`. |
| [`DescribeReplyOk`](#describereplyok) | class | `DescribeReply` member `ok`. |
| [`DescribeReplyErr`](#describereplyerr) | class | `DescribeReply` member `err`. |
| [`HandleReplyOk`](#handlereplyok) | class | `HandleReply` member `ok`. |
| [`HandleReplyErr`](#handlereplyerr) | class | `HandleReply` member `err`. |
| [`HealthOk`](#healthok) | class | Typed liveness report. |
| [`HealthReplyOk`](#healthreplyok) | class | `HealthReply` member `ok`. |
| [`HealthReplyErr`](#healthreplyerr) | class | `HealthReply` member `err`. |
| [`AdapterSessionReplyOk`](#adaptersessionreplyok) | class | `AdapterSessionReply` member `ok`. |
| [`AdapterSessionReplyErr`](#adaptersessionreplyerr) | class | `AdapterSessionReply` member `err`. |
| [`GuestDatabaseReplyOk`](#guestdatabasereplyok) | class | `GuestDatabaseReply` member `ok`. |
| [`GuestDatabaseReplyErr`](#guestdatabasereplyerr) | class | `GuestDatabaseReply` member `err`. |
| [`ByteSource`](#bytesource) | class | Transferred readable byte stream. The capability *is* the stream; callers pull bounded windows. Abort is capability drop / RPC cancel. A failed pull MUST set `err` — never a successful empty EOF. |
| [`OriginResponse`](#originresponse) | class | Success payload of `Origin.fetch`: the library's response head and its streamed body. |
| [`OriginFetchReplyOk`](#originfetchreplyok) | class | `OriginFetchReply` member `ok`. |
| [`OriginFetchReplyErr`](#originfetchreplyerr) | class | `OriginFetchReply` member `err`. |
| [`Destination`](#destination) | class | Object store the host writes acquired media into (`output.*` plugins). Keys are relative object paths; the plugin owns the physical layout. |
| [`Source`](#source) | class | Read-only byte source for job inputs (not a storefront). |
| [`ProgressSink`](#progresssink) | class | Host-side progress reporter handed to job handlers. |
| [`Cancellation`](#cancellation) | class | Transport cancellation. SDKs project this into a locally created AbortSignal (AbortSignal is not a serializable Workers RPC value). |
| [`JobRunner`](#jobrunner) | class | `[triggers] jobs` handler (`Entrypoints.jobRunner`); runs one durable command. |
| [`EventConsumer`](#eventconsumer) | class | `[[events.consumers]]` handler (`Entrypoints.eventConsumer`). Delivery is at-least-once; consumers must be idempotent on `deduplicationKey`. |
| [`EventPublisher`](#eventpublisher) | class | `EVENTS` binding: host-served outbox publisher granted through `Bindings.events`. Event types must be listed in `[[events.producers]]`. |
| [`NamedDatabase`](#nameddatabase) | class | One named plugin-owned database binding delivered on `Bindings.databases`. |
| [`ScheduledHandler`](#scheduledhandler) | class | `[triggers] crons` handler (`Entrypoints.scheduledHandler`), the Workers `scheduled(controller)` trigger. Each fire is delivered at least once; a fire that throws is retried with backoff, keeping `scheduledTime` and `fireId`, so handlers dedupe on `fireId`. |
| [`QueueConsumer`](#queueconsumer) | class | `[[queues.consumers]]` handler (`Entrypoints.queueConsumer`). Delivery is at-least-once; consumers must be idempotent on `QueueMessage.id`. |
| [`QueueProducer`](#queueproducer) | class | Queue producer binding: host-served send into the queue a `[[queues.producers]]` row names, granted through `Bindings.queues`. |
| [`NamedQueue`](#namedqueue) | class | One named queue producer delivered on `Bindings.queues`. |
| [`KvNamespace`](#kvnamespace) | class | Durable key/value namespace: a Workers `KVNamespace`-shaped binding the host serves from the library database, scoped to the plugin and the namespace a `[[kv_namespaces]]` row names, granted through `Bindings.kv`. Values live in the library, so an instance moved to another host reads its own keys. |
| [`NamedBucket`](#namedbucket) | class | One bucket binding delivered on `Bindings.buckets`. |
| [`MetricsDataset`](#metricsdataset) | class | `[[metrics.datasets]]` binding: writes custom metrics data points. The host checks each point against the `maxDataPoint*` limits, keeps an equitable sample past `dataPointsPerMinute`, and aggregates the kept points into OTLP metrics named `<dataset>.<double name>` with the blobs as attributes. Points are written only while observability collects metrics; otherwise the call succeeds and keeps nothing. |
| [`NamedMetricsDataset`](#namedmetricsdataset) | class | One metrics dataset binding delivered on `Bindings.metricsDatasets`. |
| [`NamedKv`](#namedkv) | class | One named durable namespace delivered on `Bindings.kv`. |
| [`Sockets`](#sockets) | class | Host-brokered outbound WebSockets, granted through `Bindings.sockets`. |
| [`SocketHandler`](#sockethandler) | class | Guest handler for host-brokered sockets (`Entrypoints.socketHandler`). |
| [`Origin`](#origin) | class | The library, as a relay `ingress` plugin reaches it (`Bindings.origin`, `ORIGIN` in the Workers idiom). The plugin turns each request its provider delivers into a `fetch` and streams the response back. The host treats every request as the `tunnel` transport: public `https`, never loopback, with the client address the plugin reports. |
| [`Ingress`](#ingress) | class | A public address provider (`Entrypoints.ingress`): the one `ingress` family instance the library runs. A relay provider carries traffic to `Bindings.origin`; a direct provider keeps a DNS name pointing at this install. |
| [`Provisioning`](#provisioning) | class | Guided setup (`Entrypoints.provisioning`). The host collects a short-lived grant from the operator (a pasted API token, or an OAuth access token), opens the instance with `Invocation.purpose = provision` and hands the grant over. The plugin creates what it needs at the provider and returns settings and narrowly scoped credentials; the host checks them against `[provisioning] outputs` and the pinned settings schema, writes the settings, seals the credentials and drops the grant. |
| [`ObservabilityDestination`](#observabilitydestination) | class | `observabilityDestination` entrypoint: sends one signal's batches to one observability platform, in the manner of a Cloudflare Workers observability destination. The host taps its own logs, traces and metrics after redaction, buffers them in memory per destination and signal, and calls one handler per batch; the plugin only sends. A batch is OTLP in the encoding the plugin's `[observability] encoding` asked for. The host owns retries: `ObservabilityOutcome.retry` is sent again after its wait (or the host's backoff), and every other outcome ends the batch. Each call may run `observabilityCallDeadlineMs`. |
| [`Webhooks`](#webhooks) | class | Host-served inbound webhooks, granted through `Bindings.webhooks`. |
| [`WebhookHandler`](#webhookhandler) | class | Guest handler for inbound webhooks (`Entrypoints.webhookHandler`). |
| [`ContentSource`](#contentsource) | class | Storefront content source (not byte Source). Every method takes and returns typed structs from the "Typed method payloads" section. |
| [`RemoteLibrary`](#remotelibrary) | class | `remoteLibrary` entrypoint: long-running remote-library lifecycle (start / stop, library rescan, listening sync, external-user polling). Event delivery is `EventConsumer`; credential verification is `Oidc`. |
| [`PluginCli`](#plugincli) | class | `cli` entrypoint: guest commands under `bookclerk plugins <id> <command>`. |
| [`Oidc`](#oidc) | class | `oidc` entrypoint: relying-party client templates and credential verification on behalf of the host authorization server. |
| [`MetadataProvider`](#metadataprovider) | class | `metadata` entrypoint: bibliographic lookups against a public catalog (OpenLibrary, Audnexus, ...). A provider describes what it finds as edition records; the host decides identity and never trusts a record to name an existing library row. Network access is limited to the domains the manifest's `[capabilities.network]` declares. |
| [`MediaDownloader`](#mediadownloader) | class | `mediaDownload` entrypoint: downloads public media (cover images and storefronts' audio samples) on the host's behalf, so the host itself never makes an outbound request to a URL a plugin or a store supplied. The downloader only transports bytes: the host sniffs, decodes and re-encodes every body in its media worker before anything stores or serves it. Network access is limited to what the manifest's `[capabilities.network]` declares. |
| [`MetadataFiles`](#metadatafiles) | class | `metadataFiles` entrypoint: reads and writes metadata files that sit next to an edition's media (sidecars such as `metadata.json`, OPF, NFO or CUE), one dialect per format. The plugin only converts bytes: the host reads the file, chooses every path and writes the result, so a dialect plugin needs no network or file grants. The manifest's `[metadata_files]` table names each dialect, the file names it reads and the fields it carries, so the host routes a file to a sleeping plugin without starting it. |
| [`Notifier`](#notifier) | class | `notifier` entrypoint: delivers one host-rendered message to one destination (an email address, a chat webhook, a push subscription). The host decides what is worth a notification, who gets it and which instance carries it; the plugin only sends. Each send is one claimed `notify.send` job, so the host owns retries: a reply of `rate_limited`, `unavailable`, `deadline_exceeded` or `cancelled` is retried (`rate_limited` honouring `details.retryAfterMs`), any other error is a permanent failure for that destination. |
| [`NotificationRaiser`](#notificationraiser) | class | `NOTIFY` binding: raises a notification type the plugin declared in `[[notifications.types]]`, and takes a notifier's delivery reports. The host router applies the administrators' routing and each patron's preferences; the raising plugin never learns where the notification went. |
| [`AiModels`](#aimodels) | class | `ai` entrypoint: serves models. The plugin lists the models it serves, each with one task, and runs one model on one input. The host routes every call (its own and other plugins' through the `AI` binding) to the deployed plugin that serves the named model; a model plugin never learns who asked. Bulk work arrives as many `run` calls from a host job, each within the per-call caps. |
| [`AiRunner`](#airunner) | class | `AI` binding: runs a model by name, as `env.AI.run(model, input)` does on Cloudflare Workers. The host checks the caller's `[ai]` grant for the model's task, applies the call's deadline and the caller's budget, and forwards to the serving plugin's `AiModels.run`. |
| [`Activity`](#activity) | class | `ACTIVITY` binding: looks up and changes what patrons do with books: wishes, follows, progress, reading status, ratings and reviews. The host makes each change as the patron would, within what that patron may see, and publishes the event for it with this plugin as its origin. Each kind belongs to one consent scope (`activity.wishlist`, `activity.follows`, `activity.progress`, `activity.ratings`, `activity.reviews`); a call whose scope the operator did not approve answers `forbidden`. |
| [`Patrons`](#patrons) | class | `PATRONS` binding: the library's patrons, and links between them and accounts elsewhere. A link is made only by the patron, who opens a one-time address, signs in and confirms, so nobody can claim to be someone else. |
| [`Library`](#library) | class | `LIBRARY` binding: looks up the books the library knows, how far their downloads are, who has them, what their stored audio sounds like and what the stores say about them, and asks for a download. Each part belongs to one consent scope (`library.books`, `library.downloads`, `library.holdings`, `library.fingerprints`, `library.listings`); a call whose scope the operator did not approve answers `forbidden`. |
| [`Discover`](#discover) | class | `DISCOVER` binding: books in the stores the library is connected to, and what the library recommends to a patron. Only `matches` answers prices, and only to a patron who may see them. |
| [`EventConsumerSpec`](#eventconsumerspec) | class | One declared event consumer: a `[[events.consumers]]` row the default entrypoint's `event(batch)` handler accepts. |
| [`PluginCapabilities`](#plugincapabilities) | class | Typed capability declaration returned by `describe()`. The host compares it with `plugin.toml` and the operator grant; widening is rejected at spawn. |
| [`CatalogCapabilities`](#catalogcapabilities) | class | Catalog behaviours a storefront declares in `describe()`. Catalog search reads them instead of special-casing plugin ids; every flag defaults to false, so a guest that says nothing keeps the plain behaviour. |
| [`RatingScale`](#ratingscale) | class | The scale a store rates titles on. |
| [`PersonalTitleRef`](#personaltitleref) | class | One title the host asks a store about by its identifiers (`PersonalMatch.identifiers`, or a wish on a store with `CatalogCapabilities.wantedTitles`). |
| [`Brand`](#brand) | class | Portal brand crossing the RPC boundary. Distinct from `plugin.toml` `logo`: `iconUrl` is the live URL or data URI the SPA renders. |
| [`ConfigOption`](#configoption) | class | One discoverable config option group advertised for sources. |
| [`ConfigOptionValue`](#configoptionvalue) | class | One selectable value under a `ConfigOption`. |
| [`CliSchema`](#clischema) | class | Declared plugin CLI surface (`PluginCli.describe` / `describe().cli`). |
| [`CliCommandSpec`](#clicommandspec) | class | One plugin CLI command under `CliSchema`. |
| [`CliArgSpec`](#cliargspec) | class | One CLI argument or flag under a `CliCommandSpec`. |
| [`CliArg`](#cliarg) | class | One named argument value passed to `PluginCli.invoke`. |
| [`CliInvokeParams`](#cliinvokeparams) | class | Params of `PluginCli.invoke`. |
| [`CliInvokeResult`](#cliinvokeresult) | class | Result of `PluginCli.invoke`. |
| [`CliSchemaReplyOk`](#clischemareplyok) | class | `CliSchemaReply` member `ok`. |
| [`CliSchemaReplyErr`](#clischemareplyerr) | class | `CliSchemaReply` member `err`. |
| [`CliInvokeReplyOk`](#cliinvokereplyok) | class | `CliInvokeReply` member `ok`. |
| [`CliInvokeReplyErr`](#cliinvokereplyerr) | class | `CliInvokeReply` member `err`. |
| [`DatabaseAdapterConfig`](#databaseadapterconfig) | class | Author-facing database adapter configuration carried in `DatabaseContext.adapter`. This is the generic bootstrap mechanism for third-party adapters: the operator's granted `[database.<id>]` table plus the scoped writable data dir. First-party host-managed adapters receive host-private connect params in `DatabaseContext.config` instead. |
| [`DiagnoseResult`](#diagnoseresult) | class | Operator-facing diagnostic lines printed by `bookclerk plugins diagnose`. |
| [`DiagnoseReplyOk`](#diagnosereplyok) | class | `DiagnoseReply` member `ok`. |
| [`DiagnoseReplyErr`](#diagnosereplyerr) | class | `DiagnoseReply` member `err`. |
| [`SourceAccount`](#sourceaccount) | class | Source account metadata returned from login and stored by the host. |
| [`LoginParams`](#loginparams) | class | Params of `ContentSource.login` and `ContentSource.loginStart`. Password sources fill email/password; OAuth sources use callback / external fields. There is no files-dir root or library DB path -- only `pluginDataDir`. |
| [`SignInOffer`](#signinoffer) | class | The host's offer for one browser sign-in (`LoginParams.signIn`). |
| [`SignInRequest`](#signinrequest) | class | One browser request under `SignInOffer.path`, for `ContentSource.loginRequest`. |
| [`SignInResponse`](#signinresponse) | class | The guest's answer to one `SignInRequest`. |
| [`SignInForm`](#signinform) | class | A sign-in form the host writes for the guest (`SignInResponse.form`). Every text is plain text of at most `maxSignInFormTextBytes`, never HTML. |
| [`SignInField`](#signinfield) | class | One field of a `SignInForm`. |
| [`SignInFieldOption`](#signinfieldoption) | class | One choice of a `SignInField`. |
| [`SignInResponseReplyOk`](#signinresponsereplyok) | class | `SignInResponseReply` member `ok`. |
| [`SignInResponseReplyErr`](#signinresponsereplyerr) | class | `SignInResponseReply` member `err`. |
| [`LoginResult`](#loginresult) | class | Result of `ContentSource.login` / `loginComplete`: account metadata plus opaque credentials for the host to seal into `encrypted_secrets` (`provider = plugin id`). Guests never write secrets into the library DB. |
| [`LoginStartResult`](#loginstartresult) | class | Result of `ContentSource.loginStart` (interactive OAuth). The person opens `url`; the host forwards each request under `LoginParams.signIn.path` to `loginRequest` with `sessionId`, and `loginComplete` later uses it too. |
| [`LoginCompleteParams`](#logincompleteparams) | class | Params of `ContentSource.loginComplete`. |
| [`LoginReplyOk`](#loginreplyok) | class | `LoginReply` member `ok`. |
| [`LoginReplyErr`](#loginreplyerr) | class | `LoginReply` member `err`. |
| [`LoginStartReplyOk`](#loginstartreplyok) | class | `LoginStartReply` member `ok`. |
| [`LoginStartReplyErr`](#loginstartreplyerr) | class | `LoginStartReply` member `err`. |
| [`AccountCredential`](#accountcredential) | class | Host-sealed credentials for one account, delivered on `scan`. |
| [`ScanParams`](#scanparams) | class | Params of `ContentSource.scan`: one page of one account's scan pass. The host injects that account's sealed credentials so the plugin does not need a private credential store under `pluginDataDir`, and drives the pass page by page: the first call of a pass sends an empty `cursor`, every later call echoes the previous page's `nextCursor`. |
| [`MediaSupport`](#mediasupport) | class | Media a plugin works with, declared in `describe()` and in the manifest's `[media]` table. Required for plugins that export the storefront or metadata entrypoint: the host refuses to spawn one whose `workKinds` or `lists` is empty, holds `unspecified`, or is wider than its manifest, and refuses any record whose kinds fall outside the declaration. |
| [`Identifier`](#identifier) | class | One external identifier a storefront or metadata provider reports. |
| [`Credit`](#credit) | class | One credited contributor. Credits are listed in billing order. |
| [`GenreLabelPiece`](#genrelabelpiece) | class | One piece of a genre label path, as the source names it. |
| [`GenreLabel`](#genrelabel) | class | One genre label as the source gives it. A store with a category tree sends the whole ladder, broadest first ("Science Fiction & Fantasy" > "Fantasy" > "Epic"); a flat tag is a one-piece path. Plugins split combined strings into labels but never map them: the host matches every label to the library's genre vocabulary (docs/adr/genre-vocabulary.md). |
| [`SeriesEntry`](#seriesentry) | class | A work's place in one series. |
| [`ScanBook`](#scanbook) | class | One library title returned by `ContentSource.scan`. The host forces `source` to the plugin id and, until the library stores works, expressions and editions, maps the record onto one flat library row. |
| [`ScanPage`](#scanpage) | class | One page of an account's scan pass, the result of `ContentSource.scan`. A pass is the run of pages from an empty `cursor` to the page whose `nextCursor` is empty; `syncToken` and `complete` are read from that last page only. A guest that does not page answers the first call with every title, an empty `nextCursor` and `complete = true`. |
| [`ScanReplyOk`](#scanreplyok) | class | `ScanReply` member `ok`. |
| [`ScanReplyErr`](#scanreplyerr) | class | `ScanReply` member `err`. |
| [`FetchOptions`](#fetchoptions) | class | Fetch-relevant acquire knobs the host forwards so external load matches in-process. Packaging / naming knobs stay host-side. |
| [`FetchTitleParams`](#fetchtitleparams) | class | Params of `ContentSource.fetchTitle`. The plugin answers with plain (DRM-free) streams, which the host drains into its own work folder. The host injects credentials; guests must not open `library.db` or `master.key`. |
| [`AccountPermissionGrant`](#accountpermissiongrant) | class | One outside service an account's owner allows (`FetchTitleParams.accountPermissions`). |
| [`FetchResume`](#fetchresume) | class | How far an earlier attempt got with one file (`FetchTitleParams.resume`). |
| [`ChapterMarker`](#chaptermarker) | class | One chapter marker of a fetched title. |
| [`SourceAccounts`](#sourceaccounts) | class | Success payload of `ContentSource.listAccounts`. |
| [`SourceAccountsReplyOk`](#sourceaccountsreplyok) | class | `SourceAccountsReply` member `ok`. |
| [`SourceAccountsReplyErr`](#sourceaccountsreplyerr) | class | `SourceAccountsReply` member `err`. |
| [`SearchCatalogParams`](#searchcatalogparams) | class | Params of `ContentSource.searchCatalog`. |
| [`ExpandCandidatesParams`](#expandcandidatesparams) | class | Params of `ContentSource.expandCandidates`. Seed fields identify a known title; the guest returns related catalog hits. |
| [`PurchaseHintParams`](#purchasehintparams) | class | Params of `ContentSource.purchaseHint`. At least one identity field (`productId` / `asin` / `isbn` / title+authors) should be set; guests may return `invalid_params` when none are usable. |
| [`ListDealsParams`](#listdealsparams) | class | Params of `ContentSource.listDeals`. |
| [`CatalogDetailParams`](#catalogdetailparams) | class | Params of `ContentSource.catalogDetail`. |
| [`RevokeAccountParams`](#revokeaccountparams) | class | Params of `ContentSource.revokeAccount`. The host sends the credentials it is about to delete so the guest can sign the device out at the store. |
| [`CatalogHit`](#cataloghit) | class | One catalog / candidate hit returned by `searchCatalog`, `expandCandidates`, `listDeals`, and `catalogDetail`. |
| [`CatalogHits`](#cataloghits) | class | Success payload of the catalog list methods. |
| [`CatalogHitsReplyOk`](#cataloghitsreplyok) | class | `CatalogHitsReply` member `ok`. |
| [`CatalogHitsReplyErr`](#cataloghitsreplyerr) | class | `CatalogHitsReply` member `err`. |
| [`CatalogDetail`](#catalogdetail) | class | Success payload of `ContentSource.catalogDetail`. |
| [`CatalogDetailReplyOk`](#catalogdetailreplyok) | class | `CatalogDetailReply` member `ok`. |
| [`CatalogDetailReplyErr`](#catalogdetailreplyerr) | class | `CatalogDetailReply` member `err`. |
| [`ListSeriesParams`](#listseriesparams) | class | Params of `ContentSource.listSeries`. |
| [`ListContributorParams`](#listcontributorparams) | class | Params of `ContentSource.listContributor`. |
| [`EntityProfile`](#entityprofile) | class | What a store says about a series or contributor itself. |
| [`EntityListing`](#entitylisting) | class | Success payload of `listSeries` and `listContributor`. |
| [`EntityListingReplyOk`](#entitylistingreplyok) | class | `EntityListingReply` member `ok`. |
| [`EntityListingReplyErr`](#entitylistingreplyerr) | class | `EntityListingReply` member `err`. |
| [`FeedAttribution`](#feedattribution) | class | Who publishes a feed's list, as its shelf credits it. |
| [`FeedDescriptor`](#feeddescriptor) | class | One feed a storefront offers. |
| [`FeedList`](#feedlist) | class | Success payload of `listFeeds`. |
| [`FeedListReplyOk`](#feedlistreplyok) | class | `FeedListReply` member `ok`. |
| [`FeedListReplyErr`](#feedlistreplyerr) | class | `FeedListReply` member `err`. |
| [`ReadFeedParams`](#readfeedparams) | class | Params of `ContentSource.readFeed`. |
| [`FeedEntry`](#feedentry) | class | One book on a feed. |
| [`FeedPage`](#feedpage) | class | Success payload of `readFeed`. |
| [`FeedPageReplyOk`](#feedpagereplyok) | class | `FeedPageReply` member `ok`. |
| [`FeedPageReplyErr`](#feedpagereplyerr) | class | `FeedPageReply` member `err`. |
| [`PurchaseHint`](#purchasehint) | class | Purchase hint for SPA / CLI purchase deep-links. |
| [`PurchaseHintResult`](#purchasehintresult) | class | Success payload of `ContentSource.purchaseHint`. |
| [`PricedRecord`](#pricedrecord) | class | One priced listing returned by a title search. |
| [`PurchaseHintReplyOk`](#purchasehintreplyok) | class | `PurchaseHintReply` member `ok`. |
| [`PurchaseHintReplyErr`](#purchasehintreplyerr) | class | `PurchaseHintReply` member `err`. |
| [`PurchaseHintsParams`](#purchasehintsparams) | class | Params of `ContentSource.purchaseHints`: the titles to price together. |
| [`PurchaseHintsResult`](#purchasehintsresult) | class | Success payload of `ContentSource.purchaseHints`. |
| [`PurchaseHintsReplyOk`](#purchasehintsreplyok) | class | `PurchaseHintsReply` member `ok`. |
| [`PurchaseHintsReplyErr`](#purchasehintsreplyerr) | class | `PurchaseHintsReply` member `err`. |
| [`QualityOffer`](#qualityoffer) | class | The stream one account would download for a title today. |
| [`QualityOffersParams`](#qualityoffersparams) | class | Params of `ContentSource.qualityOffers`: the titles one account holds. |
| [`TitleQualityOffer`](#titlequalityoffer) | class | One title's answer in `QualityOffersResult`. |
| [`QualityOffersResult`](#qualityoffersresult) | class | Success payload of `ContentSource.qualityOffers`. |
| [`QualityOffersReplyOk`](#qualityoffersreplyok) | class | `QualityOffersReply` member `ok`. |
| [`QualityOffersReplyErr`](#qualityoffersreplyerr) | class | `QualityOffersReply` member `err`. |
| [`ScanLibraryParams`](#scanlibraryparams) | class | Params of `RemoteLibrary.scanLibrary` (remote library sync). |
| [`AuthenticateUserParams`](#authenticateuserparams) | class | Params of `Oidc.authenticateUser`. |
| [`ExternalUser`](#externaluser) | class | One external user observed by an integration. The host may mint claim tickets without exposing portal details to the guest. |
| [`ExternalUserReplyOk`](#externaluserreplyok) | class | `ExternalUserReply` member `ok`. |
| [`ExternalUserReplyErr`](#externaluserreplyerr) | class | `ExternalUserReply` member `err`. |
| [`EventPollResult`](#eventpollresult) | class | Success payload of `RemoteLibrary.pollEvents`: signals for the host to kick off workflows. |
| [`EventPollReplyOk`](#eventpollreplyok) | class | `EventPollReply` member `ok`. |
| [`EventPollReplyErr`](#eventpollreplyerr) | class | `EventPollReply` member `err`. |
| [`ListeningProgress`](#listeningprogress) | class | One listening-progress row. The host upserts into `listening_progress` tagged with the plugin id; plugins never open the library DB. |
| [`SyncListeningResult`](#synclisteningresult) | class | Success payload of `RemoteLibrary.syncListening`. |
| [`SyncListeningReplyOk`](#synclisteningreplyok) | class | `SyncListeningReply` member `ok`. |
| [`SyncListeningReplyErr`](#synclisteningreplyerr) | class | `SyncListeningReply` member `err`. |
| [`PluginEvent`](#pluginevent) | class | Guest-published domain event (`EventPublisher.publish`). The host stamps `eventId`, `source` (the plugin id), and `accountId` from the invocation; guests cannot forge either. |
| [`PublishOk`](#publishok) | class | Success payload of `EventPublisher.publish`. |
| [`PublishReplyOk`](#publishreplyok) | class | `PublishReply` member `ok`. |
| [`PublishReplyErr`](#publishreplyerr) | class | `PublishReply` member `err`. |
| [`Invocation`](#invocation) | class | Identity of one `PluginWorker.open` invocation. The host issues ids; guests echo `correlationId` / `causationId` onto published events. |
| [`QueueMessage`](#queuemessage) | class | One message on a Workers-style queue, delivered by `QueueConsumer.queue`. |
| [`QueueBatch`](#queuebatch) | class | One `QueueConsumer.queue` delivery: messages from one queue in send order. |
| [`QueueRetry`](#queueretry) | class | Redeliver a queue message later. |
| [`QueueResultAck`](#queueresultack) | class | `QueueResult` member `ack`. |
| [`QueueResultRetry`](#queueresultretry) | class | `QueueResult` member `retry`. |
| [`QueueBatchOk`](#queuebatchok) | class | Success payload of `QueueConsumer.queue`: exactly one entry per `QueueBatch.messages` entry, in order. A short list is a host-side error and the missing tail is retried. |
| [`QueueBatchReplyOk`](#queuebatchreplyok) | class | `QueueBatchReply` member `ok`. |
| [`QueueBatchReplyErr`](#queuebatchreplyerr) | class | `QueueBatchReply` member `err`. |
| [`QueueSendMessage`](#queuesendmessage) | class | One message to send through a `[[queues.producers]]` binding. |
| [`QueueSendOk`](#queuesendok) | class | Success payload of `QueueProducer.send` / `sendBatch`. |
| [`QueueSendReplyOk`](#queuesendreplyok) | class | `QueueSendReply` member `ok`. |
| [`QueueSendReplyErr`](#queuesendreplyerr) | class | `QueueSendReply` member `err`. |
| [`KvPutOptions`](#kvputoptions) | class | Expiration and metadata for `KvNamespace.put`. |
| [`KvGetOk`](#kvgetok) | class | Success payload of `KvNamespace.get`. |
| [`KvGetReplyOk`](#kvgetreplyok) | class | `KvGetReply` member `ok`. |
| [`KvGetReplyErr`](#kvgetreplyerr) | class | `KvGetReply` member `err`. |
| [`KvPutOk`](#kvputok) | class | Success payload of `KvNamespace.put`. |
| [`KvDeleteOk`](#kvdeleteok) | class | Success payload of `KvNamespace.delete`. |
| [`KvPutReplyOk`](#kvputreplyok) | class | `KvPutReply` member `ok`. |
| [`KvPutReplyErr`](#kvputreplyerr) | class | `KvPutReply` member `err`. |
| [`KvDeleteReplyOk`](#kvdeletereplyok) | class | `KvDeleteReply` member `ok`. |
| [`KvDeleteReplyErr`](#kvdeletereplyerr) | class | `KvDeleteReply` member `err`. |
| [`KvListOptions`](#kvlistoptions) | class | Page request for `KvNamespace.list`. |
| [`KvListKey`](#kvlistkey) | class | One key on a `KvNamespace.list` page. |
| [`KvListOk`](#kvlistok) | class | Success payload of `KvNamespace.list`. |
| [`KvListReplyOk`](#kvlistreplyok) | class | `KvListReply` member `ok`. |
| [`KvListReplyErr`](#kvlistreplyerr) | class | `KvListReply` member `err`. |
| [`ScheduledController`](#scheduledcontroller) | class | One fire of a `[triggers] crons` schedule (`scheduled(controller)`). |
| [`MetadataLookupParams`](#metadatalookupparams) | class | Params of `MetadataProvider.lookup`. |
| [`MetadataSearchParams`](#metadatasearchparams) | class | Params of `MetadataProvider.search`. |
| [`MetadataChaptersParams`](#metadatachaptersparams) | class | Params of `MetadataProvider.chapters`. |
| [`MetadataRecord`](#metadatarecord) | class | One edition as a metadata provider describes it: the same structured fields as `CatalogHit`, without store pricing. |
| [`MetadataRecords`](#metadatarecords) | class | Success payload of `MetadataProvider.lookup` / `search`. |
| [`MetadataRecordsReplyOk`](#metadatarecordsreplyok) | class | `MetadataRecordsReply` member `ok`. |
| [`MetadataRecordsReplyErr`](#metadatarecordsreplyerr) | class | `MetadataRecordsReply` member `err`. |
| [`MetadataChapter`](#metadatachapter) | class | One chapter in a provider's chapter layout. Chapters are listed in pre-order: a chapter with `depth` n + 1 is nested under the nearest earlier chapter with `depth` n. |
| [`MetadataChapters`](#metadatachapters) | class | Success payload of `MetadataProvider.chapters`. |
| [`MetadataChaptersReplyOk`](#metadatachaptersreplyok) | class | `MetadataChaptersReply` member `ok`. |
| [`MetadataChaptersReplyErr`](#metadatachaptersreplyerr) | class | `MetadataChaptersReply` member `err`. |
| [`MetadataEditionsParams`](#metadataeditionsparams) | class | Params of `MetadataProvider.editions`. |
| [`MetadataEditionGroup`](#metadataeditiongroup) | class | What a provider knows about the work one asked identifier belongs to. |
| [`MetadataEditions`](#metadataeditions) | class | Success payload of `MetadataProvider.editions`. |
| [`MetadataEditionsReplyOk`](#metadataeditionsreplyok) | class | `MetadataEditionsReply` member `ok`. |
| [`MetadataEditionsReplyErr`](#metadataeditionsreplyerr) | class | `MetadataEditionsReply` member `err`. |
| [`MetadataPassagesParams`](#metadatapassagesparams) | class | Params of `MetadataProvider.passages`. |
| [`MetadataPassage`](#metadatapassage) | class | One passage of free-licensed text about a work, with what its licence needs to credit it. |
| [`MetadataPassages`](#metadatapassages) | class | Success payload of `MetadataProvider.passages`. |
| [`MetadataPassagesReplyOk`](#metadatapassagesreplyok) | class | `MetadataPassagesReply` member `ok`. |
| [`MetadataPassagesReplyErr`](#metadatapassagesreplyerr) | class | `MetadataPassagesReply` member `err`. |
| [`PersonId`](#personid) | class | One id a store or catalog gives a person. |
| [`MetadataPersonParams`](#metadatapersonparams) | class | Params of `MetadataProvider.person`. |
| [`PersonBiography`](#personbiography) | class | One biography of a person, with what its credit line needs. |
| [`PersonPicture`](#personpicture) | class | One picture of a person, with what its credit line needs. |
| [`MetadataPerson`](#metadataperson) | class | Success payload of `MetadataProvider.person`. |
| [`MetadataPersonReplyOk`](#metadatapersonreplyok) | class | `MetadataPersonReply` member `ok`. |
| [`MetadataPersonReplyErr`](#metadatapersonreplyerr) | class | `MetadataPersonReply` member `err`. |
| [`MediaDownloadParams`](#mediadownloadparams) | class | Params of `MediaDownloader.downloadMedia`. |
| [`DownloadCondition`](#downloadcondition) | class | Validators the host already holds for one URL, sent as conditional request headers so an unchanged image costs a `304` instead of its body. |
| [`DownloadResult`](#downloadresult) | class | What happened to one requested URL. |
| [`DownloadResults`](#downloadresults) | class | Success payload of `MediaDownloader.downloadMedia`. |
| [`DownloadResultsReplyOk`](#downloadresultsreplyok) | class | `DownloadResultsReply` member `ok`. |
| [`DownloadResultsReplyErr`](#downloadresultsreplyerr) | class | `DownloadResultsReply` member `err`. |
| [`MetadataFileRecord`](#metadatafilerecord) | class | What one metadata file says about the edition it sits beside. A field the file does not state is left out of `present` and means "unknown", never "cleared"; a field in `present` with an empty value means the file states that it is empty. The host checks every value against the `maxMetadataFile*` caps and refuses a record that states a field its dialect does not carry. |
| [`MetadataFileParseParams`](#metadatafileparseparams) | class | Params of `MetadataFiles.parse`. |
| [`MetadataFileParsed`](#metadatafileparsed) | class | Success payload of `MetadataFiles.parse`. |
| [`MetadataFileParseReplyOk`](#metadatafileparsereplyok) | class | `MetadataFileParseReply` member `ok`. |
| [`MetadataFileParseReplyErr`](#metadatafileparsereplyerr) | class | `MetadataFileParseReply` member `err`. |
| [`MetadataAudioFile`](#metadataaudiofile) | class | One audio file of the edition a sidecar describes, for formats that name their audio (a CUE sheet's `FILE` lines). |
| [`MetadataFileRenderParams`](#metadatafilerenderparams) | class | Params of `MetadataFiles.render`. |
| [`MetadataFileRendered`](#metadatafilerendered) | class | Success payload of `MetadataFiles.render`. |
| [`MetadataFileRenderReplyOk`](#metadatafilerenderreplyok) | class | `MetadataFileRenderReply` member `ok`. |
| [`MetadataFileRenderReplyErr`](#metadatafilerenderreplyerr) | class | `MetadataFileRenderReply` member `err`. |
| [`NotificationField`](#notificationfield) | class | One labelled value shown with a notification. |
| [`NotificationMessage`](#notificationmessage) | class | A message the host rendered for one notification. Every link is built from the library's public origin, never from a request. |
| [`NotifyDestination`](#notifydestination) | class | Where a `Notifier.send` goes. |
| [`MessageThemeLogo`](#messagethemelogo) | class | Logo of a `MessageTheme`: a lockup drawn in place of the Bookclerk mark and name at the top of a message. |
| [`MessageTheme`](#messagetheme) | class | How the library's administrator wants messages to look: values the host read from the library's theme and checked, for a notifier that lays its messages out. It is the same for every recipient and says nothing about them. |
| [`NotifySendParams`](#notifysendparams) | class | Params of `Notifier.send`. |
| [`NotifyRecipientResult`](#notifyrecipientresult) | class | What happened to one recipient of a message with several. |
| [`NotifySent`](#notifysent) | class | Success payload of `Notifier.send`. |
| [`NotifyDeliveryReport`](#notifydeliveryreport) | class | One report about one message. |
| [`NotifyReportParams`](#notifyreportparams) | class | Params of `NotificationRaiser.report`. |
| [`NotifyReported`](#notifyreported) | class | Success payload of `NotificationRaiser.report`. |
| [`NotifyReportReplyOk`](#notifyreportreplyok) | class | `NotifyReportReply` member `ok`. |
| [`NotifyReportReplyErr`](#notifyreportreplyerr) | class | `NotifyReportReply` member `err`. |
| [`NotifySendReplyOk`](#notifysendreplyok) | class | `NotifySendReply` member `ok`. |
| [`NotifySendReplyErr`](#notifysendreplyerr) | class | `NotifySendReply` member `err`. |
| [`NotifyValidateParams`](#notifyvalidateparams) | class | Params of `Notifier.validateDestination`. |
| [`NotifyValidated`](#notifyvalidated) | class | Success payload of `Notifier.validateDestination`. |
| [`NotifyValidateReplyOk`](#notifyvalidatereplyok) | class | `NotifyValidateReply` member `ok`. |
| [`NotifyValidateReplyErr`](#notifyvalidatereplyerr) | class | `NotifyValidateReply` member `err`. |
| [`NotifyDeliverabilityParams`](#notifydeliverabilityparams) | class | Params of `Notifier.checkDeliverability`. |
| [`NotifyDeliverabilityCheck`](#notifydeliverabilitycheck) | class | One checker's result. |
| [`NotifyDeliverabilityAdvice`](#notifydeliverabilityadvice) | class | One thing the operator can do, merged from every check. |
| [`NotifyDeliverabilityReport`](#notifydeliverabilityreport) | class | Success payload of `Notifier.checkDeliverability`. |
| [`NotifyDeliverabilityReplyOk`](#notifydeliverabilityreplyok) | class | `NotifyDeliverabilityReply` member `ok`. |
| [`NotifyDeliverabilityReplyErr`](#notifydeliverabilityreplyerr) | class | `NotifyDeliverabilityReply` member `err`. |
| [`NotifyRaiseParams`](#notifyraiseparams) | class | Params of `NotificationRaiser.raise`. |
| [`NotifyRaised`](#notifyraised) | class | Success payload of `NotificationRaiser.raise`. |
| [`NotifyRaiseReplyOk`](#notifyraisereplyok) | class | `NotifyRaiseReply` member `ok`. |
| [`NotifyRaiseReplyErr`](#notifyraisereplyerr) | class | `NotifyRaiseReply` member `err`. |
| [`DataPoint`](#datapoint) | class | One data point, shaped like Workers Analytics Engine's `writeDataPoint({ blobs, doubles, indexes })`. |
| [`DataPointValueNull`](#datapointvaluenull) | class | `DataPointValue` member `null`. |
| [`DataPointValueText`](#datapointvaluetext) | class | `DataPointValue` member `text`. |
| [`DataPointValueBytes`](#datapointvaluebytes) | class | `DataPointValue` member `bytes`. |
| [`DataPointsWritten`](#datapointswritten) | class | Success payload of `MetricsDataset.writeDataPoints`. |
| [`WriteDataPointsReplyOk`](#writedatapointsreplyok) | class | `WriteDataPointsReply` member `ok`. |
| [`WriteDataPointsReplyErr`](#writedatapointsreplyerr) | class | `WriteDataPointsReply` member `err`. |
| [`AiModel`](#aimodel) | class | One model an `ai` plugin serves. |
| [`AiModelList`](#aimodellist) | class | Success payload of `AiModels.models`. |
| [`AiModelsReplyOk`](#aimodelsreplyok) | class | `AiModelsReply` member `ok`. |
| [`AiModelsReplyErr`](#aimodelsreplyerr) | class | `AiModelsReply` member `err`. |
| [`AiEmbedText`](#aiembedtext) | class | One text to embed. |
| [`AiTextEmbeddingsInput`](#aitextembeddingsinput) | class | Input of the `textEmbeddings` task. |
| [`AiTextEmbeddingsOutput`](#aitextembeddingsoutput) | class | Output of the `textEmbeddings` task. |
| [`AiSpeechToTextInput`](#aispeechtotextinput) | class | Input of the `speechToText` task: one stretch of audio. |
| [`AiSpeechWord`](#aispeechword) | class | One word of an `AiSpeechToTextOutput`, with when it was spoken. |
| [`AiSpeechToTextOutput`](#aispeechtotextoutput) | class | Output of the `speechToText` task. |
| [`AiInput`](#aiinput) | class | Input to one model run: one field per `AiTask`, and exactly one is set (the others are null). A new task appends a field. |
| [`AiOutput`](#aioutput) | class | Output of one model run: one field per `AiTask`, and exactly one is set (the others are null). A new task appends a field. |
| [`AiRunParams`](#airunparams) | class | Params of `AiModels.run` and `AiRunner.run`. |
| [`AiRunOk`](#airunok) | class | Success payload of a model run. |
| [`AiRunReplyOk`](#airunreplyok) | class | `AiRunReply` member `ok`. |
| [`AiRunReplyErr`](#airunreplyerr) | class | `AiRunReply` member `err`. |
| [`BookRef`](#bookref) | class | Names one book. Exactly one of `workId`, `editionId`, `productId`, `asin` and `isbn` is set; a title never names a book, as two books can share one. |
| [`WishAdd`](#wishadd) | class | Wishes for a book. The one change that may name a book the library does not know: by `asin`, `isbn` or `productId`, which the host then looks up in the stores. |
| [`ActivityFollowRef`](#activityfollowref) | class | One followed series or person. |
| [`PositionSet`](#positionset) | class | Sets how far a patron is in an edition. |
| [`FinishedSet`](#finishedset) | class | Marks a book finished, or not finished again. |
| [`ReadingStatusSet`](#readingstatusset) | class | Puts a book on a shelf, or takes it off. |
| [`RatingSet`](#ratingset) | class | Rates a book in stars: 0.5 to 5 in half steps. A rating left out is kept; at least one is set. |
| [`ReviewSet`](#reviewset) | class | Writes a patron's review. It stays in the library: a plugin can never turn on "Also post on" for a store. |
| [`ActivityRemove`](#activityremove) | class | Removes a patron's ratings or review of a book. |
| [`ActivityChangeAddWish`](#activitychangeaddwish) | class | `ActivityChange` member `addWish`. |
| [`ActivityChangeRemoveWish`](#activitychangeremovewish) | class | `ActivityChange` member `removeWish`. |
| [`ActivityChangeAddFollow`](#activitychangeaddfollow) | class | `ActivityChange` member `addFollow`. |
| [`ActivityChangeRemoveFollow`](#activitychangeremovefollow) | class | `ActivityChange` member `removeFollow`. |
| [`ActivityChangeSetPosition`](#activitychangesetposition) | class | `ActivityChange` member `setPosition`. |
| [`ActivityChangeSetFinished`](#activitychangesetfinished) | class | `ActivityChange` member `setFinished`. |
| [`ActivityChangeSetReadingStatus`](#activitychangesetreadingstatus) | class | `ActivityChange` member `setReadingStatus`. |
| [`ActivityChangeSetRating`](#activitychangesetrating) | class | `ActivityChange` member `setRating`. |
| [`ActivityChangeRemoveRating`](#activitychangeremoverating) | class | `ActivityChange` member `removeRating`. |
| [`ActivityChangeSetReview`](#activitychangesetreview) | class | `ActivityChange` member `setReview`. |
| [`ActivityChangeRemoveReview`](#activitychangeremovereview) | class | `ActivityChange` member `removeReview`. |
| [`ActivityEdit`](#activityedit) | class | Params of `Activity.change`. |
| [`ActivityChanged`](#activitychanged) | class | Success payload of `Activity.change`. |
| [`ActivityChangeReplyOk`](#activitychangereplyok) | class | `ActivityChangeReply` member `ok`. |
| [`ActivityChangeReplyErr`](#activitychangereplyerr) | class | `ActivityChangeReply` member `err`. |
| [`ActivityQuery`](#activityquery) | class | Params of `Activity.list`. |
| [`WishEntry`](#wishentry) | class | An open wish. |
| [`FollowEntry`](#followentry) | class | A follow. |
| [`ProgressEntry`](#progressentry) | class | How far a patron is in one edition. |
| [`ReadingStatusEntry`](#readingstatusentry) | class | The shelf a book is on for a patron. |
| [`RatingEntry`](#ratingentry) | class | A patron's ratings of a book, in stars. |
| [`ReviewEntry`](#reviewentry) | class | That a patron reviewed a book. The words stay in the library. |
| [`ActivityEntryWish`](#activityentrywish) | class | `ActivityEntry` member `wish`. |
| [`ActivityEntryFollow`](#activityentryfollow) | class | `ActivityEntry` member `follow`. |
| [`ActivityEntryProgress`](#activityentryprogress) | class | `ActivityEntry` member `progress`. |
| [`ActivityEntryReadingStatus`](#activityentryreadingstatus) | class | `ActivityEntry` member `readingStatus`. |
| [`ActivityEntryRating`](#activityentryrating) | class | `ActivityEntry` member `rating`. |
| [`ActivityEntryReview`](#activityentryreview) | class | `ActivityEntry` member `review`. |
| [`ActivityPage`](#activitypage) | class | Success payload of `Activity.list`. |
| [`ActivityListReplyOk`](#activitylistreplyok) | class | `ActivityListReply` member `ok`. |
| [`ActivityListReplyErr`](#activitylistreplyerr) | class | `ActivityListReply` member `err`. |
| [`PatronListParams`](#patronlistparams) | class | Params of `Patrons.list`. |
| [`PatronEntry`](#patronentry) | class | One patron of the library. |
| [`PatronPage`](#patronpage) | class | Success payload of `Patrons.list`. |
| [`PatronListReplyOk`](#patronlistreplyok) | class | `PatronListReply` member `ok`. |
| [`PatronListReplyErr`](#patronlistreplyerr) | class | `PatronListReply` member `err`. |
| [`PatronLinkParams`](#patronlinkparams) | class | Params of `Patrons.linkUrl`. |
| [`PatronLinkUrl`](#patronlinkurl) | class | Success payload of `Patrons.linkUrl`. |
| [`PatronLinkUrlReplyOk`](#patronlinkurlreplyok) | class | `PatronLinkUrlReply` member `ok`. |
| [`PatronLinkUrlReplyErr`](#patronlinkurlreplyerr) | class | `PatronLinkUrlReply` member `err`. |
| [`PatronLinked`](#patronlinked) | class | Success payload of `Patrons.linked`. |
| [`PatronLinkedReplyOk`](#patronlinkedreplyok) | class | `PatronLinkedReply` member `ok`. |
| [`PatronLinkedReplyErr`](#patronlinkedreplyerr) | class | `PatronLinkedReply` member `err`. |
| [`LinkCodeMade`](#linkcodemade) | class | JSON body of the message the host puts on the queue `[link_codes]` names when someone makes a code. It never carries the code itself: a plugin whose service must recognize the code compares hashes. |
| [`RedeemCodeParams`](#redeemcodeparams) | class | Params of `Patrons.redeemCode`. Exactly one of `code` and `codeHash` is set. |
| [`CodeRedeemed`](#coderedeemed) | class | Success payload of `Patrons.redeemCode`. |
| [`RedeemCodeReplyOk`](#redeemcodereplyok) | class | `RedeemCodeReply` member `ok`. |
| [`RedeemCodeReplyErr`](#redeemcodereplyerr) | class | `RedeemCodeReply` member `err`. |
| [`SocketFrameText`](#socketframetext) | class | `SocketFrame` member `text`. |
| [`SocketFrameBinary`](#socketframebinary) | class | `SocketFrame` member `binary`. |
| [`SocketHeader`](#socketheader) | class | One request header on `Sockets.connect`. |
| [`SocketAutoResponse`](#socketautoresponse) | class | A heartbeat the broker answers itself: when `request` arrives byte for byte, it sends `response` and does not wake the guest. |
| [`SocketFrameMatchExact`](#socketframematchexact) | class | `SocketFrameMatch` member `exact`. |
| [`SocketFrameMatchJson`](#socketframematchjson) | class | `SocketFrameMatch` member `json`. |
| [`SocketHeartbeat`](#socketheartbeat) | class | A heartbeat the broker sends on a timer (`Sockets.setHeartbeat`). |
| [`SocketConnectRequest`](#socketconnectrequest) | class | Arguments of `Sockets.connect`. |
| [`SocketInfo`](#socketinfo) | class | One open host-brokered socket. |
| [`SocketConnectReplyOk`](#socketconnectreplyok) | class | `SocketConnectReply` member `ok`. |
| [`SocketConnectReplyErr`](#socketconnectreplyerr) | class | `SocketConnectReply` member `err`. |
| [`SocketList`](#socketlist) | class | Success payload of `Sockets.list`. |
| [`SocketListReplyOk`](#socketlistreplyok) | class | `SocketListReply` member `ok`. |
| [`SocketListReplyErr`](#socketlistreplyerr) | class | `SocketListReply` member `err`. |
| [`SocketMessageReplyOk`](#socketmessagereplyok) | class | `SocketMessageReply` member `ok`. |
| [`SocketMessageReplyErr`](#socketmessagereplyerr) | class | `SocketMessageReply` member `err`. |
| [`SocketMessageOk`](#socketmessageok) | class | What a guest asks of the host after handling one pushed message. |
| [`SocketMessage`](#socketmessage) | class | Argument of `SocketHandler.message`. |
| [`SocketClosed`](#socketclosed) | class | Argument of `SocketHandler.closed`. |
| [`OriginHeader`](#originheader) | class | One header field on an `Origin.fetch` request or response. |
| [`OriginRequest`](#originrequest) | class | The head of one public request a relay `ingress` plugin carries (`Origin.fetch`). Its scheme is `https` and its authority is the library's public origin; neither is the plugin's to choose. |
| [`OriginRefusal`](#originrefusal) | class | The library's answer to an `Origin.connect` it did not upgrade: an ordinary response (`401`, `403`, `404`, ...) for the plugin to hand back to the client. |
| [`OriginConnectedSocket`](#originconnectedsocket) | class | `OriginConnected` member `socket`. |
| [`OriginConnectedRefused`](#originconnectedrefused) | class | `OriginConnected` member `refused`. |
| [`OriginConnectReplyOk`](#originconnectreplyok) | class | `OriginConnectReply` member `ok`. |
| [`OriginConnectReplyErr`](#originconnectreplyerr) | class | `OriginConnectReply` member `err`. |
| [`IngressStarted`](#ingressstarted) | class | Success payload of `Ingress.start`. |
| [`IngressStartReplyOk`](#ingressstartreplyok) | class | `IngressStartReply` member `ok`. |
| [`IngressStartReplyErr`](#ingressstartreplyerr) | class | `IngressStartReply` member `err`. |
| [`WebhookUrl`](#webhookurl) | class | Success payload of `Webhooks.url`. |
| [`WebhookUrlReplyOk`](#webhookurlreplyok) | class | `WebhookUrlReply` member `ok`. |
| [`WebhookUrlReplyErr`](#webhookurlreplyerr) | class | `WebhookUrlReply` member `err`. |
| [`WebhookPullRequest`](#webhookpullrequest) | class | Arguments of `Webhooks.pull`. |
| [`WebhookHeader`](#webhookheader) | class | One request header kept with a delivery. |
| [`WebhookDelivery`](#webhookdelivery) | class | One stored request, leased to the guest. |
| [`WebhookPullPage`](#webhookpullpage) | class | Success payload of `Webhooks.pull`. |
| [`WebhookPullReplyOk`](#webhookpullreplyok) | class | `WebhookPullReply` member `ok`. |
| [`WebhookPullReplyErr`](#webhookpullreplyerr) | class | `WebhookPullReply` member `err`. |
| [`IngressHealth`](#ingresshealth) | class | Success payload of `Ingress.health`. |
| [`IngressHealthReplyOk`](#ingresshealthreplyok) | class | `IngressHealthReply` member `ok`. |
| [`IngressHealthReplyErr`](#ingresshealthreplyerr) | class | `IngressHealthReply` member `err`. |
| [`WebhookAckRequest`](#webhookackrequest) | class | Arguments of `Webhooks.ack`. |
| [`WebhookDelivered`](#webhookdelivered) | class | Argument of `WebhookHandler.delivered`. |
| [`WebhookRequest`](#webhookrequest) | class | Argument of `WebhookHandler.respond`. |
| [`WebhookResponse`](#webhookresponse) | class | What the host sends back to a webhook's caller. The host adds headers that keep a browser from running or sniffing it, since the route shares the library's origin. |
| [`WebhookRespondReplyOk`](#webhookrespondreplyok) | class | `WebhookRespondReply` member `ok`. |
| [`WebhookRespondReplyErr`](#webhookrespondreplyerr) | class | `WebhookRespondReply` member `err`. |
| [`ProvisionGrant`](#provisiongrant) | class | A short-lived credential for one guided setup run. The host never stores or logs it; the plugin uses it only during the call. |
| [`ProvisionRequest`](#provisionrequest) | class | Arguments of `Provisioning.provision`. |
| [`ProvisionedSecret`](#provisionedsecret) | class | One credential a guided setup returns for the host to seal. |
| [`Provisioned`](#provisioned) | class | Success payload of `Provisioning.provision`. |
| [`ProvisionReplyOk`](#provisionreplyok) | class | `ProvisionReply` member `ok`. |
| [`ProvisionReplyErr`](#provisionreplyerr) | class | `ProvisionReply` member `err`. |
| [`RefreshCredentialsParams`](#refreshcredentialsparams) | class | Params of `ContentSource.refreshCredentials`. |
| [`RefreshCredentialsResult`](#refreshcredentialsresult) | class | Success payload of `ContentSource.refreshCredentials`. |
| [`RefreshCredentialsReplyOk`](#refreshcredentialsreplyok) | class | `RefreshCredentialsReply` member `ok`. |
| [`RefreshCredentialsReplyErr`](#refreshcredentialsreplyerr) | class | `RefreshCredentialsReply` member `err`. |
| [`DeprovisionRequest`](#deprovisionrequest) | class | Arguments of `Provisioning.deprovision`. |
| [`EventPollParams`](#eventpollparams) | class | Params of `RemoteLibrary.pollEvents`. |
| [`EventAckParams`](#eventackparams) | class | Params of `RemoteLibrary.ackEvents`. |
| [`ListeningSessionsParams`](#listeningsessionsparams) | class | Params of `RemoteLibrary.listeningSessions`. |
| [`ListeningSession`](#listeningsession) | class | One stretch of listening the remote library recorded. |
| [`ListeningSessionsResult`](#listeningsessionsresult) | class | Success payload of `RemoteLibrary.listeningSessions`. |
| [`ListeningSessionsReplyOk`](#listeningsessionsreplyok) | class | `ListeningSessionsReply` member `ok`. |
| [`ListeningSessionsReplyErr`](#listeningsessionsreplyerr) | class | `ListeningSessionsReply` member `err`. |
| [`ObservabilityBatch`](#observabilitybatch) | class | One batch of one signal, handed to an `ObservabilityDestination` handler. |
| [`ObservabilityPartial`](#observabilitypartial) | class | Some records of a batch were refused for good (OTLP partial success). |
| [`ObservabilityRetry`](#observabilityretry) | class | The platform asked for the batch again later. |
| [`ObservabilityOutcomeOk`](#observabilityoutcomeok) | class | `ObservabilityOutcome` member `ok`. |
| [`ObservabilityOutcomePartial`](#observabilityoutcomepartial) | class | `ObservabilityOutcome` member `partial`. |
| [`ObservabilityOutcomeRetry`](#observabilityoutcomeretry) | class | `ObservabilityOutcome` member `retry`. |
| [`ObservabilityOutcomeFailed`](#observabilityoutcomefailed) | class | `ObservabilityOutcome` member `failed`. |
| [`ObservabilityReplyOk`](#observabilityreplyok) | class | `ObservabilityReply` member `ok`. |
| [`ObservabilityReplyErr`](#observabilityreplyerr) | class | `ObservabilityReply` member `err`. |
| [`ObservabilityQuery`](#observabilityquery) | class | One read-only query of a local store's logs, spans and metrics. |
| [`ObservabilityHotRequest`](#observabilityhotrequest) | class | What `ObservabilityDestination.hotRows` asks a local store for. |
| [`ObservabilityHotTable`](#observabilityhottable) | class | One table's rows, as one zstd-compressed Parquet file in the table's columns. |
| [`ObservabilityHotRows`](#observabilityhotrows) | class | The rows a store held in memory. |
| [`ObservabilityHotReplyRows`](#observabilityhotreplyrows) | class | `ObservabilityHotReply` member `rows`. |
| [`ObservabilityHotReplyPagedOut`](#observabilityhotreplypagedout) | class | `ObservabilityHotReply` member `pagedOut`. |
| [`ObservabilityHotReplyErr`](#observabilityhotreplyerr) | class | `ObservabilityHotReply` member `err`. |
| [`ObservabilityHotReplyPagedOutFiles`](#observabilityhotreplypagedoutfiles) | class | `ObservabilityHotReply` member `pagedOutFiles`. |
| [`ObservabilityPagedOutFiles`](#observabilitypagedoutfiles) | class | The files a store wrote its rows to for one query. |
| [`ObservabilityRows`](#observabilityrows) | class | The rows a query answered. |
| [`ObservabilityQueryReplyOk`](#observabilityqueryreplyok) | class | `ObservabilityQueryReply` member `ok`. |
| [`ObservabilityQueryReplyErr`](#observabilityqueryreplyerr) | class | `ObservabilityQueryReply` member `err`. |
| [`PersonalFields`](#personalfields) | class | Which parts of an account holder's own state a call or capability covers. |
| [`ReadPersonalStateParams`](#readpersonalstateparams) | class | Params of `ContentSource.readPersonalState`. |
| [`PersonalStateEntry`](#personalstateentry) | class | One title's own state for the account holder on the store. Every change time is unix milliseconds (UTC) when the store said when the value last changed, and 0 when it did not (the host then treats a changed value as changed when it read it). |
| [`ReadPersonalStateResult`](#readpersonalstateresult) | class | Success payload of `ContentSource.readPersonalState`. |
| [`ReadPersonalStateReplyOk`](#readpersonalstatereplyok) | class | `ReadPersonalStateReply` member `ok`. |
| [`ReadPersonalStateReplyErr`](#readpersonalstatereplyerr) | class | `ReadPersonalStateReply` member `err`. |
| [`ListWantedTitlesParams`](#listwantedtitlesparams) | class | Params of `ContentSource.listWantedTitles`. |
| [`WantedTitle`](#wantedtitle) | class | One title the account holder wants to read, with what the host needs to find it in the library or to wish for it. |
| [`WantedTitles`](#wantedtitles) | class | Success payload of `ContentSource.listWantedTitles`. |
| [`WantedTitlesReplyOk`](#wantedtitlesreplyok) | class | `WantedTitlesReply` member `ok`. |
| [`WantedTitlesReplyErr`](#wantedtitlesreplyerr) | class | `WantedTitlesReply` member `err`. |
| [`PersonalStateChange`](#personalstatechange) | class | One title's change in `ContentSource.writePersonalState`. |
| [`WritePersonalStateParams`](#writepersonalstateparams) | class | Params of `ContentSource.writePersonalState`. |
| [`PersonalWriteOutcome`](#personalwriteoutcome) | class | The outcome of one change of `ContentSource.writePersonalState`. |
| [`WritePersonalStateResult`](#writepersonalstateresult) | class | Success payload of `ContentSource.writePersonalState`. |
| [`WritePersonalStateReplyOk`](#writepersonalstatereplyok) | class | `WritePersonalStateReply` member `ok`. |
| [`WritePersonalStateReplyErr`](#writepersonalstatereplyerr) | class | `WritePersonalStateReply` member `err`. |
| [`BookSearch`](#booksearch) | class | Params of `Library.search`. |
| [`BookSummary`](#booksummary) | class | A book in a list. |
| [`BookPage`](#bookpage) | class | Success payload of `Library.search`. |
| [`BookPageReplyOk`](#bookpagereplyok) | class | `BookPageReply` member `ok`. |
| [`BookPageReplyErr`](#bookpagereplyerr) | class | `BookPageReply` member `err`. |
| [`BookLookup`](#booklookup) | class | Params of `Library.get`. |
| [`LibraryEdition`](#libraryedition) | class | One edition of a book. |
| [`LibraryName`](#libraryname) | class | A series, author or narrator. |
| [`LibraryBook`](#librarybook) | class | Success payload of `Library.get`. |
| [`LibraryBookReplyOk`](#librarybookreplyok) | class | `LibraryBookReply` member `ok`. |
| [`LibraryBookReplyErr`](#librarybookreplyerr) | class | `LibraryBookReply` member `err`. |
| [`NameQuery`](#namequery) | class | Params of `Library.names`. |
| [`NamePage`](#namepage) | class | Success payload of `Library.names`. |
| [`NamePageReplyOk`](#namepagereplyok) | class | `NamePageReply` member `ok`. |
| [`NamePageReplyErr`](#namepagereplyerr) | class | `NamePageReply` member `err`. |
| [`DownloadQuery`](#downloadquery) | class | Params of `Library.downloads`. |
| [`DownloadEntry`](#downloadentry) | class | The download of one edition. |
| [`DownloadPage`](#downloadpage) | class | Success payload of `Library.downloads`. |
| [`DownloadPageReplyOk`](#downloadpagereplyok) | class | `DownloadPageReply` member `ok`. |
| [`DownloadPageReplyErr`](#downloadpagereplyerr) | class | `DownloadPageReply` member `err`. |
| [`DownloadAsk`](#downloadask) | class | Params of `Library.requestDownload`. |
| [`DownloadAsked`](#downloadasked) | class | Success payload of `Library.requestDownload`. |
| [`DownloadAskReplyOk`](#downloadaskreplyok) | class | `DownloadAskReply` member `ok`. |
| [`DownloadAskReplyErr`](#downloadaskreplyerr) | class | `DownloadAskReply` member `err`. |
| [`HoldingQuery`](#holdingquery) | class | Params of `Library.holdings`. |
| [`HoldingEntry`](#holdingentry) | class | That someone has an edition. |
| [`HoldingPage`](#holdingpage) | class | Success payload of `Library.holdings`. |
| [`HoldingPageReplyOk`](#holdingpagereplyok) | class | `HoldingPageReply` member `ok`. |
| [`HoldingPageReplyErr`](#holdingpagereplyerr) | class | `HoldingPageReply` member `err`. |
| [`FingerprintQuery`](#fingerprintquery) | class | Params of `Library.fingerprints`. |
| [`AudioFingerprint`](#audiofingerprint) | class | The fingerprint of one audio file: what it sounds like, not its bytes. Two files of the same recording have nearly the same one. |
| [`FingerprintedCopy`](#fingerprintedcopy) | class | One stored copy of an edition's audio, every file of which has a fingerprint. |
| [`FingerprintPage`](#fingerprintpage) | class | Success payload of `Library.fingerprints`. |
| [`FingerprintPageReplyOk`](#fingerprintpagereplyok) | class | `FingerprintPageReply` member `ok`. |
| [`FingerprintPageReplyErr`](#fingerprintpagereplyerr) | class | `FingerprintPageReply` member `err`. |
| [`FingerprintRead`](#fingerprintread) | class | Params of `Library.fingerprint`. |
| [`FingerprintBytes`](#fingerprintbytes) | class | Success payload of `Library.fingerprint`. |
| [`FingerprintBytesReplyOk`](#fingerprintbytesreplyok) | class | `FingerprintBytesReply` member `ok`. |
| [`FingerprintBytesReplyErr`](#fingerprintbytesreplyerr) | class | `FingerprintBytesReply` member `err`. |
| [`ListingQuery`](#listingquery) | class | Params of `Library.listings`. |
| [`EditionListing`](#editionlisting) | class | What one store says about an edition of a book. It says neither who holds the edition nor when they got it. |
| [`ListingPage`](#listingpage) | class | Success payload of `Library.listings`. |
| [`ListingPageReplyOk`](#listingpagereplyok) | class | `ListingPageReply` member `ok`. |
| [`ListingPageReplyErr`](#listingpagereplyerr) | class | `ListingPageReply` member `err`. |
| [`StoreSearch`](#storesearch) | class | Params of `Discover.search`. |
| [`StoreListing`](#storelisting) | class | A store's listing of a book, named as `BookRef` names one. |
| [`StoreBook`](#storebook) | class | A book in the stores. |
| [`StoreBookPage`](#storebookpage) | class | Success payload of `Discover.search` and `Discover.shelf`. |
| [`StoreBookPageReplyOk`](#storebookpagereplyok) | class | `StoreBookPageReply` member `ok`. |
| [`StoreBookPageReplyErr`](#storebookpagereplyerr) | class | `StoreBookPageReply` member `err`. |
| [`ShelfInfo`](#shelfinfo) | class | One shelf recommended to a patron. |
| [`ShelfList`](#shelflist) | class | Success payload of `Discover.shelves`. |
| [`ShelfListReplyOk`](#shelflistreplyok) | class | `ShelfListReply` member `ok`. |
| [`ShelfListReplyErr`](#shelflistreplyerr) | class | `ShelfListReply` member `err`. |
| [`ShelfQuery`](#shelfquery) | class | Params of `Discover.shelf`. |
| [`MatchBook`](#matchbook) | class | A book to match with a patron's taste, by what the plugin knows of it. The more it says, the better the match: a title alone says little. |
| [`MatchQuery`](#matchquery) | class | Params of `Discover.matches`. |
| [`BookOffer`](#bookoffer) | class | Where a book is sold. |
| [`BookMatch`](#bookmatch) | class | How one book goes with a patron. |
| [`BookMatches`](#bookmatches) | class | Success payload of `Discover.matches`. |
| [`BookMatchesReplyOk`](#bookmatchesreplyok) | class | `BookMatchesReply` member `ok`. |
| [`BookMatchesReplyErr`](#bookmatchesreplyerr) | class | `BookMatchesReply` member `err`. |
| [`BookRadarAxis`](#bookradaraxis) | class | One dimension of a patron's taste compared with the matched book. |
| [`FetchedStream`](#fetchedstream) | class | One file of a fetched title, streamed to the host. The host drains the files one at a time in list order, each to `done`, so a guest holds at most one open transfer. |
| [`PlainFetch`](#plainfetch) | class | Plain (DRM-free) fetch result. Sources always return decrypted media; DRM guests decrypt before responding. |
| [`FetchTitleReplyOk`](#fetchtitlereplyok) | class | `FetchTitleReply` member `ok`. |
| [`FetchTitleReplyErr`](#fetchtitlereplyerr) | class | `FetchTitleReply` member `err`. |
| [`DbValueNull`](#dbvaluenull) | class | `DbValue` member `null`. |
| [`DbValueBoolean`](#dbvalueboolean) | class | `DbValue` member `boolean`. |
| [`DbValueInt64`](#dbvalueint64) | class | `DbValue` member `int64`. |
| [`DbValueFloat64`](#dbvaluefloat64) | class | `DbValue` member `float64`. |
| [`DbValueText`](#dbvaluetext) | class | `DbValue` member `text`. |
| [`DbValueBytes`](#dbvaluebytes) | class | `DbValue` member `bytes`. |
| [`DbColumn`](#dbcolumn) | class | Result column descriptor. |
| [`DbRow`](#dbrow) | class | One result row. |
| [`DbStatement`](#dbstatement) | class | One guest statement in an `ExecuteRequest`. |
| [`DbParameterSet`](#dbparameterset) | class | One row of binds for an execute-many statement (`parameterSets`). |
| [`ExecuteRequest`](#executerequest) | class | Guest statement batch for `GuestDatabase.execute`; runs atomically. |
| [`SqlSpan`](#sqlspan) | class | Byte span in the exact canonical SQL string a proof is bound to. |
| [`TextCollateSite`](#textcollatesite) | class | One TEXT expression the adapter must collate bytewise (`COLLATE "C"`). |
| [`IntegerArithSite`](#integerarithsite) | class | One INTEGER arithmetic expression that must not wrap or error on overflow. |
| [`PhysicalAccess`](#physicalaccess) | class | Physical table/column access used for authorization. |
| [`ResolvedAssignment`](#resolvedassignment) | class | Destination assignment `lhs = rhs` (INSERT, UPDATE, ...). |
| [`NamedSqlType`](#namedsqltype) | class | Column name paired with its resolved type. |
| [`ColumnReference`](#columnreference) | class | `REFERENCES` target of one column. |
| [`OptionalColumnReferenceNone`](#optionalcolumnreferencenone) | class | `OptionalColumnReference` member `none`. |
| [`OptionalColumnReferenceSome`](#optionalcolumnreferencesome) | class | `OptionalColumnReference` member `some`. |
| [`ForeignKeyConstraint`](#foreignkeyconstraint) | class | Table-level `FOREIGN KEY` constraint. |
| [`TableConstraintPrimaryKey`](#tableconstraintprimarykey) | class | `TableConstraint` member `primaryKey`. |
| [`TableConstraintUnique`](#tableconstraintunique) | class | `TableConstraint` member `unique`. |
| [`TableConstraintCheck`](#tableconstraintcheck) | class | `TableConstraint` member `check`. |
| [`TableConstraintForeignKey`](#tableconstraintforeignkey) | class | `TableConstraint` member `foreignKey`. |
| [`CreateTableSchema`](#createtableschema) | class | Parsed `CREATE TABLE` (canonical SQL v1). Per-column lists align with `columns`. |
| [`SchemaCreate`](#schemacreate) | class | `CREATE TABLE` action with its durable fingerprint. |
| [`SchemaActionNone`](#schemaactionnone) | class | `SchemaAction` member `none`. |
| [`SchemaActionCreate`](#schemaactioncreate) | class | `SchemaAction` member `create`. |
| [`SchemaActionDrop`](#schemaactiondrop) | class | `SchemaAction` member `drop`. |
| [`ResolvedStatement`](#resolvedstatement) | class | Host-produced typed proof bound to one exact canonical statement. |
| [`AdapterReceipt`](#adapterreceipt) | class | Replay receipt the host asks the adapter to persist with the batch. |
| [`AdapterStatement`](#adapterstatement) | class | One host-lowered statement with its proof. |
| [`AdapterExecuteRequest`](#adapterexecuterequest) | class | Host -> adapter batch: proven statements plus isolation and receipt. |
| [`DbCommitNotice`](#dbcommitnotice) | class | One post-commit wake-up hint carried by an `AdapterExecuteRequest`. |
| [`DbSubscription`](#dbsubscription) | class | Success payload of `AdapterDatabaseSession.subscribe`. |
| [`DbSubscriptionReplyOk`](#dbsubscriptionreplyok) | class | `DbSubscriptionReply` member `ok`. |
| [`DbSubscriptionReplyErr`](#dbsubscriptionreplyerr) | class | `DbSubscriptionReply` member `err`. |
| [`DbNotifications`](#dbnotifications) | class | Success payload of `AdapterDatabaseSession.awaitNotifications`. |
| [`DbNotificationsReplyOk`](#dbnotificationsreplyok) | class | `DbNotificationsReply` member `ok`. |
| [`DbNotificationsReplyErr`](#dbnotificationsreplyerr) | class | `DbNotificationsReply` member `err`. |
| [`StatementResult`](#statementresult) | class | Outcome of one statement. |
| [`DbTiming`](#dbtiming) | class | Engine timing on `ExecuteReply`. |
| [`ExecuteReply`](#executereply) | class | Success payload of `execute`. |
| [`ExecuteResultReplyOk`](#executeresultreplyok) | class | `ExecuteResultReply` member `ok`. |
| [`ExecuteResultReplyErr`](#executeresultreplyerr) | class | `ExecuteResultReply` member `err`. |
| [`ExecuteStreamHead`](#executestreamhead) | class | First frame of a streamed execute reply: what the reply is about. |
| [`ExecuteStreamStatement`](#executestreamstatement) | class | Opens one statement result inside a streamed execute reply. Its rows, if any, follow in `rows` frames until the next `statement`, `end` or `err`. |
| [`ExecuteStreamFrameHead`](#executestreamframehead) | class | `ExecuteStreamFrame` member `head`. |
| [`ExecuteStreamFrameStatement`](#executestreamframestatement) | class | `ExecuteStreamFrame` member `statement`. |
| [`ExecuteStreamFrameRows`](#executestreamframerows) | class | `ExecuteStreamFrame` member `rows`. |
| [`ExecuteStreamFrameEnd`](#executestreamframeend) | class | `ExecuteStreamFrame` member `end`. |
| [`ExecuteStreamFrameErr`](#executestreamframeerr) | class | `ExecuteStreamFrame` member `err`. |
| [`ExecuteStreamReplyInline`](#executestreamreplyinline) | class | `ExecuteStreamReply` member `inline`. |
| [`ExecuteStreamReplyStream`](#executestreamreplystream) | class | `ExecuteStreamReply` member `stream`. |
| [`ExecuteStreamReplyErr`](#executestreamreplyerr) | class | `ExecuteStreamReply` member `err`. |
| [`DbCapabilities`](#dbcapabilities) | class | Semantic SQL-contract advertisement. Diagnostic engine identity is not part of the capability plane — see `DbBootstrap`. |
| [`DbBootstrapReplyOk`](#dbbootstrapreplyok) | class | `DbBootstrapReply` member `ok`. |
| [`DbBootstrapReplyErr`](#dbbootstrapreplyerr) | class | `DbBootstrapReply` member `err`. |
| [`DbBootstrap`](#dbbootstrap) | class | Bootstrap-only diagnostic metadata (not a capability). |
| [`DbCapabilitiesReplyOk`](#dbcapabilitiesreplyok) | class | `DbCapabilitiesReply` member `ok`. |
| [`DbCapabilitiesReplyErr`](#dbcapabilitiesreplyerr) | class | `DbCapabilitiesReply` member `err`. |
| [`Database`](#database) | class | `databaseAdapter` entrypoint (`Entrypoints.databaseAdapter`). |
| [`IdentityHighWater`](#identityhighwater) | class | Adapter-private identity high-water (sqlite_sequence / bookclerk_identity). Column names live in the canonical backup schema, not this catalog. |
| [`IdentityExportReplyOk`](#identityexportreplyok) | class | `IdentityExportReply` member `ok`. |
| [`IdentityExportReplyErr`](#identityexportreplyerr) | class | `IdentityExportReply` member `err`. |
| [`DbUnitHandle`](#dbunithandle) | class | Handle to an adapter-held read view, snapshot, transaction or staged unit, from `AdapterDatabaseSession.openReadView` / `openSnapshot` / `beginTransaction` / `openStagedUnit`. |
| [`DbUnitHandleReplyOk`](#dbunithandlereplyok) | class | `DbUnitHandleReply` member `ok`. |
| [`DbUnitHandleReplyErr`](#dbunithandlereplyerr) | class | `DbUnitHandleReply` member `err`. |
| [`StagedUnitCommit`](#stagedunitcommit) | class | Outcome of `AdapterDatabaseSession.commitStagedUnit`. |
| [`StagedUnitCommitReplyOk`](#stagedunitcommitreplyok) | class | `StagedUnitCommitReply` member `ok`. |
| [`StagedUnitCommitReplyErr`](#stagedunitcommitreplyerr) | class | `StagedUnitCommitReply` member `err`. |
| [`UserRelationsReplyOk`](#userrelationsreplyok) | class | `UserRelationsReply` member `ok`. |
| [`UserRelationsReplyErr`](#userrelationsreplyerr) | class | `UserRelationsReply` member `err`. |
| [`AdapterDatabaseSession`](#adapterdatabasesession) | class | Host ↔ database adapter plugin. Capability negotiation + typed execute only. |
| [`GuestDatabase`](#guestdatabase) | class | Host-granted SQL for job plugin authors. SDK `DatabaseBinding` mirrors the Cloudflare Workers D1 surface (`prepare`/`bind`/`run`/`first`/`all`/`raw`, `batch`, `exec`) over this typed `execute` transport; wire types stay Cap'n `ExecuteRequest`/`ExecuteReply`. |
| [`PluginMigrationOpSchema`](#pluginmigrationopschema) | class | `PluginMigrationOp` member `schema`. |
| [`PluginMigrationOpData`](#pluginmigrationopdata) | class | `PluginMigrationOp` member `data`. |
| [`PluginMigration`](#pluginmigration) | class | One plugin-owned migration application. `id` is an opaque plugin-chosen stable identity (name, UUID, timestamp-like string, or digits-as-text). Bookclerk assigns no order, version, or predecessor meaning to `id`. Registration order is the forward sequence. |
| [`PluginMigrationsOk`](#pluginmigrationsok) | class | Success payload of `PluginWorker.databaseMigrations`. |
| [`PluginMigrationsReplyOk`](#pluginmigrationsreplyok) | class | `PluginMigrationsReply` member `ok`. |
| [`PluginMigrationsReplyErr`](#pluginmigrationsreplyerr) | class | `PluginMigrationsReply` member `err`. |
| [`PluginWorker`](#pluginworker) | class | Plugin bootstrap capability: the guest's root object (Workers `default` export analogue). `describe()` first; `open()` once per invocation. |
| [`ObjectChangeKind`](#objectchangekind) | constant | What happened to an object in a change feed. Unknown codes are kept and treated as `changed`. |
| [`SettingNetworkKind`](#settingnetworkkind) | constant | How a setting's destination is reached. |
| [`SettingGrantState`](#settinggrantstate) | constant | Where a network setting's destination stands. |
| [`PluginErrorCode`](#pluginerrorcode) | constant | Stable `PluginError.code` strings. Unknown future codes are forwarded as-is; SDKs surface them as a local `unknown` while keeping the raw wire code. |
| [`Entrypoint`](#entrypoint) | constant | Named entrypoint a plugin exports (Cloudflare Workers named-entrypoint analogue). Each value is a capability the host calls over RPC; triggers on the default entrypoint (`event`, `job`) are declared separately. |
| [`PersonalMatch`](#personalmatch) | constant | How `readPersonalState` and `writePersonalState` name titles. |
| [`RatingScaleKind`](#ratingscalekind) | constant | What kind of scale a store rates titles on. |
| [`ReadingStatus`](#readingstatus) | constant | Where the account holder is with a title on a store that tracks reading. |
| [`PortalAuthMode`](#portalauthmode) | constant | Portal Accounts connect mode for storefronts. |
| [`CliArgKind`](#cliargkind) | constant | Value kind for a `CliArgSpec`. |
| [`SignInFieldKind`](#signinfieldkind) | constant | What a `SignInField` holds. |
| [`WorkKind`](#workkind) | constant | What family of creative work a record describes (FRBR work). Every record names one: `unspecified` is refused by the host, so a guest that forgets the field fails instead of silently describing a book. Whether a podcast work is a show or an episode is structural, not a kind: an episode names its show through `parentProductId`, a show names no parent. |
| [`ExpressionKind`](#expressionkind) | constant | How a work is realised (FRBR expression): the kind of content you get, independent of the carrier. A translation is not a kind: the expression's language and its translator credits say it. `unspecified` is refused. |
| [`MediaKind`](#mediakind) | constant | Carrier of an edition (FRBR manifestation): what form you receive. Whether the host acquires an edition depends on the storefront's `MediaSupport.fetches` and what the host supports, not on this value alone. `unspecified` is refused. |
| [`IdentifierScheme`](#identifierscheme) | constant | Scheme of an external identifier. The scheme fixes whether the id names a work or an edition, and whether it is strong (unique) or weak (shared). |
| [`CreditRole`](#creditrole) | constant | A contributor's responsibility for a work, expression or edition. |
| [`CreditLevel`](#creditlevel) | constant | Which level a credit attaches to. Ordinal 0 is the role's usual level, so a guest sets this only when a credit departs from it. |
| [`ScanEntitlement`](#scanentitlement) | constant | On what terms an account holds a scanned title (`ScanBook.entitlement`). |
| [`HoldingAccess`](#holdingaccess) | constant | Whether an account can download or play a scanned title now (`ScanBook.access`). |
| [`FetchedFileRole`](#fetchedfilerole) | constant | What one fetched file is to the edition it belongs to. |
| [`ChapterKind`](#chapterkind) | constant | What a storefront's chapter markers mark (`PlainFetch.chapterKind`). |
| [`CatalogSort`](#catalogsort) | constant | Catalog search ordering. |
| [`CatalogField`](#catalogfield) | constant | Catalog search facet restricting which field the query matches. |
| [`PriceLookup`](#pricelookup) | constant | How a purchase-hint query names the title to price. |
| [`Abridgement`](#abridgement) | constant | Whether an edition is abridged. |
| [`CreditSale`](#creditsale) | constant | Whether a store sells an edition for its membership credits. |
| [`Explicitness`](#explicitness) | constant | Whether an edition is marked as explicit (adult) content. A patron scope can hide explicit editions; `unknown` and `clean` editions stay visible. |
| [`FeedKind`](#feedkind) | constant | What kind of list a feed is, so the host can word and place its shelf. |
| [`OfferedCodec`](#offeredcodec) | constant | Audio codec of a stream a store offers (`QualityOffer.codec`). Spelled as the host's probed codecs are, so an offer compares with a held file. |
| [`OfferedAacProfile`](#offeredaacprofile) | constant | AAC profile of an offered AAC stream (`QualityOffer.aacProfile`). |
| [`InvocationPurpose`](#invocationpurpose) | constant | Why the host opens a plugin's entrypoints (`Invocation.purpose`). |
| [`PassageKind`](#passagekind) | constant | What a passage tells about its work. |
| [`RemoteMedia`](#remotemedia) | constant | The kind of public media `MediaDownloader.downloadMedia` downloads. |
| [`MetadataField`](#metadatafield) | constant | A field of a `MetadataFileRecord`. Dialects declare in the manifest which fields their format carries; a parsed record lists the ones its file states, and a render request lists the ones to write. |
| [`NotificationSeverity`](#notificationseverity) | constant | How urgent a notification is. Routing rules carry a minimum severity. |
| [`NotificationAudience`](#notificationaudience) | constant | Who a notification type is for. The account audience is reserved to the host; a plugin may declare only operational and patron types. |
| [`NotificationAlertAction`](#notificationalertaction) | constant | Lifecycle step of an alert, for services such as PagerDuty that open and close incidents. |
| [`NotifyDestinationKind`](#notifydestinationkind) | constant | Kind of destination a `Notifier` sends to. |
| [`NotifySendState`](#notifysendstate) | constant | How far a message, or one recipient's copy, got when `send` returned. |
| [`NotifyReportKind`](#notifyreportkind) | constant | What a service reported about a message after it was accepted. |
| [`NotifyCheckOutcome`](#notifycheckoutcome) | constant | How one deliverability check or piece of advice came out. |
| [`AiTask`](#aitask) | constant | What a model does. A model has exactly one task, and the task fixes the shape of `AiRunParams.input` and of the reply. |
| [`AiTextRole`](#aitextrole) | constant | What a text is to an embedding model. Some models embed a search query differently from the documents it is matched against. |
| [`ActivityKind`](#activitykind) | constant | What an `ACTIVITY` entry or change is about. Each kind belongs to one consent scope. |
| [`ActivityFollowKind`](#activityfollowkind) | constant | What a follow follows. |
| [`ActivityOutcome`](#activityoutcome) | constant | What came of a change. |
| [`LinkCodeKind`](#linkcodekind) | constant | Whom a link code is for. |
| [`ProvisionGrantKind`](#provisiongrantkind) | constant | What kind of grant the operator gave a guided setup (`ProvisionGrant`). |
| [`ObservabilitySignal`](#observabilitysignal) | constant | One of the three observability signals, as Cloudflare Workers Observability separates them. |
| [`ObservabilityEncoding`](#observabilityencoding) | constant | How `ObservabilityBatch.body` is encoded. |
| [`MetricsTemporality`](#metricstemporality) | constant | Aggregation temporality of the sums and histograms in a metrics batch. |
| [`FinishedState`](#finishedstate) | constant | Whether the account holder marked a title finished on the store. |
| [`PersonalWriteStatus`](#personalwritestatus) | constant | What happened to one change of `ContentSource.writePersonalState`. |
| [`LibraryNameKind`](#librarynamekind) | constant | What a name of the library's books is the name of. |
| [`DownloadState`](#downloadstate) | constant | How far the download of an edition is. A download just asked for shows once its account's pace lets it start; until then the edition keeps the state of the attempt before, or has none. |
| [`DownloadFilter`](#downloadfilter) | constant | Which downloads `Library.downloads` answers. |
| [`DownloadAskOutcome`](#downloadaskoutcome) | constant | What came of asking for a download. |
| [`DbType`](#dbtype) | constant | Universal database cell/parameter domain. Engine-native arrays, enums, unsigned integers, and JSON text sentinels are not baseline ABI values. |
| [`DbStatementKind`](#dbstatementkind) | constant | How the host classifies a statement for result handling. |
| [`DbResultSelection`](#dbresultselection) | constant | Which part of a statement's outcome the caller wants back. |
| [`IsolationReq`](#isolationreq) | constant | Host → adapter execute. GuestDatabase stays ExecuteRequest-only. |
| [`ResolvedSqlType`](#resolvedsqltype) | constant | Resolved BookclerkSQL column type after type checking. |
| [`IntegerArithKind`](#integerarithkind) | constant | INTEGER `+` `-` `*` `abs` site lowered to overflow -> NULL. |
| [`KeyPair`](#keypair) | constant | One source and target key. |
| [`MoveManyTarget`](#movemanytarget) | constant | What `Destination.moveMany` moves. |
| [`OidcClientsReply`](#oidcclientsreply) | constant | Result union of `Oidc.clients`. |
| [`EntrypointsReply`](#entrypointsreply) | constant | Result union of `PluginWorker.open`. |
| [`JobOutcome`](#joboutcome) | constant | Terminal or suspended result of `JobRunner.job`. |
| [`EventResult`](#eventresult) | constant | Per-event outcome inside an `EventConsumer.event` batch reply. |
| [`EventBatchReply`](#eventbatchreply) | constant | Result union of `EventConsumer.event`. `ok` has exactly one entry per `EventBatch.events` entry, in order; a short list is a host-side error and the missing tail is retried. |
| [`EventReadReply`](#eventreadreply) | constant | Result union of `EventPublisher.read`. |
| [`HeadReply`](#headreply) | constant | Result union of `Destination.head`. |
| [`ListReply`](#listreply) | constant | Result union of `Destination.list`. |
| [`GetReply`](#getreply) | constant | Result union of `Destination.get`. |
| [`PutReply`](#putreply) | constant | Result union of `Destination.put` / `Destination.commit`. |
| [`CopyReply`](#copyreply) | constant | Result union of `Destination.copy`. |
| [`MoveReply`](#movereply) | constant | Result union of `Destination.move`. |
| [`MoveManyReply`](#movemanyreply) | constant | Result union of `Destination.moveMany`. |
| [`DeleteManyReply`](#deletemanyreply) | constant | Result union of `Destination.deleteMany`. |
| [`HeadManyReply`](#headmanyreply) | constant | Result union of `Destination.headMany`. |
| [`TranslateKeysReply`](#translatekeysreply) | constant | Result union of `Destination.translateKeys`. |
| [`ChangesReply`](#changesreply) | constant | Result union of `Destination.changes`. |
| [`EmptyReply`](#emptyreply) | constant | Result union of `methods without a success payload`. |
| [`PullReply`](#pullreply) | constant | Result union of `ByteSource.pull`. |
| [`OpenReply`](#openreply) | constant | Result union of `Source.open`. |
| [`DescribeReply`](#describereply) | constant | Result union of `PluginWorker.describe`. |
| [`HandleReply`](#handlereply) | constant | Result union of `JobRunner.job`. |
| [`HealthReply`](#healthreply) | constant | Result union of `health`. |
| [`AdapterSessionReply`](#adaptersessionreply) | constant | Result union of `Database.openSession`. |
| [`GuestDatabaseReply`](#guestdatabasereply) | constant | Result union of `guest database opens`. |
| [`OriginFetchReply`](#originfetchreply) | constant | Result union of `Origin.fetch`. |
| [`CliSchemaReply`](#clischemareply) | constant | Result union of `PluginCli.describe`. |
| [`CliInvokeReply`](#cliinvokereply) | constant | Result union of `PluginCli.invoke`. |
| [`DiagnoseReply`](#diagnosereply) | constant | Result union of `diagnose`. |
| [`SignInResponseReply`](#signinresponsereply) | constant | Result union of `ContentSource.loginRequest`. |
| [`LoginReply`](#loginreply) | constant | Result union of `ContentSource.login` / `loginComplete`. |
| [`LoginStartReply`](#loginstartreply) | constant | Result union of `ContentSource.loginStart`. |
| [`ScanReply`](#scanreply) | constant | Result union of `ContentSource.scan`. |
| [`SourceAccountsReply`](#sourceaccountsreply) | constant | Result union of `ContentSource.listAccounts`. |
| [`CatalogHitsReply`](#cataloghitsreply) | constant | Result union of `searchCatalog` / `expandCandidates` / `listDeals`. |
| [`CatalogDetailReply`](#catalogdetailreply) | constant | Result union of `ContentSource.catalogDetail`. |
| [`EntityListingReply`](#entitylistingreply) | constant | Result union of `listSeries` / `listContributor`. |
| [`FeedListReply`](#feedlistreply) | constant | Result union of `listFeeds`. |
| [`FeedPageReply`](#feedpagereply) | constant | Result union of `readFeed`. |
| [`PurchaseHintReply`](#purchasehintreply) | constant | Result union of `ContentSource.purchaseHint`. |
| [`PurchaseHintsReply`](#purchasehintsreply) | constant | Result union of `ContentSource.purchaseHints`. A whole-batch `err` (for example `rateLimited`) applies to every query in it. |
| [`QualityOffersReply`](#qualityoffersreply) | constant | Result union of `ContentSource.qualityOffers`. A whole-batch `err` (for example `rateLimited`) applies to every title in it. |
| [`ExternalUserReply`](#externaluserreply) | constant | Result union of `Oidc.authenticateUser`. |
| [`EventPollReply`](#eventpollreply) | constant | Result union of `RemoteLibrary.pollEvents`. |
| [`SyncListeningReply`](#synclisteningreply) | constant | Result union of `RemoteLibrary.syncListening`. |
| [`PublishReply`](#publishreply) | constant | Result union of `EventPublisher.publish`. |
| [`QueueResult`](#queueresult) | constant | Per-message outcome inside a `QueueConsumer.queue` batch reply. |
| [`QueueBatchReply`](#queuebatchreply) | constant | Result union of `QueueConsumer.queue`. |
| [`QueueSendReply`](#queuesendreply) | constant | Result union of `QueueProducer.send` / `sendBatch`. |
| [`KvGetReply`](#kvgetreply) | constant | Result union of `KvNamespace.get`. |
| [`KvPutReply`](#kvputreply) | constant | Result union of `KvNamespace.put`. |
| [`KvDeleteReply`](#kvdeletereply) | constant | Result union of `KvNamespace.delete`. |
| [`KvListReply`](#kvlistreply) | constant | Result union of `KvNamespace.list`. |
| [`MetadataRecordsReply`](#metadatarecordsreply) | constant | Result union of `MetadataProvider.lookup` / `search`. |
| [`MetadataChaptersReply`](#metadatachaptersreply) | constant | Result union of `MetadataProvider.chapters`. |
| [`MetadataEditionsReply`](#metadataeditionsreply) | constant | Result union of `MetadataProvider.editions`. |
| [`MetadataPassagesReply`](#metadatapassagesreply) | constant | Result union of `MetadataProvider.passages`. |
| [`MetadataPersonReply`](#metadatapersonreply) | constant | Result union of `MetadataProvider.person`. |
| [`DownloadResultsReply`](#downloadresultsreply) | constant | Result union of `MediaDownloader.downloadMedia`. |
| [`MetadataFileParseReply`](#metadatafileparsereply) | constant | Result union of `MetadataFiles.parse`. A file the dialect cannot read is `invalid_params`, so the host records it as unreadable and moves on. |
| [`MetadataFileRenderReply`](#metadatafilerenderreply) | constant | Result union of `MetadataFiles.render`. |
| [`NotifyReportReply`](#notifyreportreply) | constant | Result union of `NotificationRaiser.report`. |
| [`NotifySendReply`](#notifysendreply) | constant | Result union of `Notifier.send`. |
| [`NotifyValidateReply`](#notifyvalidatereply) | constant | Result union of `Notifier.validateDestination`. An address the plugin refuses is `invalid_params`. |
| [`NotifyDeliverabilityReply`](#notifydeliverabilityreply) | constant | Result union of `Notifier.checkDeliverability`. |
| [`NotifyRaiseReply`](#notifyraisereply) | constant | Result union of `NotificationRaiser.raise`. |
| [`DataPointValue`](#datapointvalue) | constant | One blob or index of a `DataPoint`. |
| [`WriteDataPointsReply`](#writedatapointsreply) | constant | Result union of `MetricsDataset.writeDataPoints`. |
| [`AiModelsReply`](#aimodelsreply) | constant | Result union of `AiModels.models`. |
| [`AiRunReply`](#airunreply) | constant | Result union of `AiModels.run` and `AiRunner.run`. A model the plugin does not serve is `not_found`; an input for another task is `invalid_params`; a caller without the grant gets `forbidden`. |
| [`ActivityChange`](#activitychange) | constant | One change to what a patron does. |
| [`ActivityChangeReply`](#activitychangereply) | constant | Result union of `Activity.change`. A book, series or person the library does not know, or the patron may not see, is `not_found`, as is an unknown patron; a disabled patron is `forbidden`. |
| [`ActivityEntry`](#activityentry) | constant | One entry of an `ActivityPage`; its member matches the kind asked for. |
| [`ActivityListReply`](#activitylistreply) | constant | Result union of `Activity.list`. |
| [`PatronListReply`](#patronlistreply) | constant | Result union of `Patrons.list`. |
| [`PatronLinkUrlReply`](#patronlinkurlreply) | constant | Result union of `Patrons.linkUrl`; `unavailable` while the library has no address patrons can open. |
| [`PatronLinkedReply`](#patronlinkedreply) | constant | Result union of `Patrons.linked`. |
| [`RedeemCodeReply`](#redeemcodereply) | constant | Result union of `Patrons.redeemCode`. |
| [`SocketFrame`](#socketframe) | constant | One WebSocket message, or one chunk of a `tls://` stream (always `binary`). |
| [`SocketFrameMatch`](#socketframematch) | constant | How the broker recognizes one incoming frame of at most `maxSocketAutoResponseBytes`; a longer frame never matches. |
| [`SocketConnectReply`](#socketconnectreply) | constant | Result union of `Sockets.connect`. |
| [`SocketListReply`](#socketlistreply) | constant | Result union of `Sockets.list`. |
| [`SocketMessageReply`](#socketmessagereply) | constant | Reply of `SocketHandler.message`. |
| [`OriginConnected`](#originconnected) | constant | Success payload of `Origin.connect`. |
| [`OriginConnectReply`](#originconnectreply) | constant | Result union of `Origin.connect`. |
| [`IngressStartReply`](#ingressstartreply) | constant | Result union of `Ingress.start`. |
| [`WebhookUrlReply`](#webhookurlreply) | constant | Result union of `Webhooks.url`. |
| [`WebhookPullReply`](#webhookpullreply) | constant | Result union of `Webhooks.pull`. |
| [`IngressHealthReply`](#ingresshealthreply) | constant | Result union of `Ingress.health`. |
| [`WebhookRespondReply`](#webhookrespondreply) | constant | Result union of `WebhookHandler.respond`. |
| [`ProvisionReply`](#provisionreply) | constant | Result union of `Provisioning.provision`. |
| [`RefreshCredentialsReply`](#refreshcredentialsreply) | constant | Result union of `ContentSource.refreshCredentials`. |
| [`ListeningSessionsReply`](#listeningsessionsreply) | constant | Result union of `RemoteLibrary.listeningSessions`. |
| [`ObservabilityOutcome`](#observabilityoutcome) | constant | What became of one batch. |
| [`ObservabilityReply`](#observabilityreply) | constant | Result union of the `ObservabilityDestination` handlers. |
| [`ObservabilityHotReply`](#observabilityhotreply) | constant | What `ObservabilityDestination.hotRows` answered. |
| [`ObservabilityQueryReply`](#observabilityqueryreply) | constant | What a query answered. |
| [`ReadPersonalStateReply`](#readpersonalstatereply) | constant | Result union of `ContentSource.readPersonalState`. |
| [`WantedTitlesReply`](#wantedtitlesreply) | constant | Result union of `ContentSource.listWantedTitles`. |
| [`WritePersonalStateReply`](#writepersonalstatereply) | constant | Result union of `ContentSource.writePersonalState`. |
| [`BookPageReply`](#bookpagereply) | constant | Result union of `Library.search`. |
| [`LibraryBookReply`](#librarybookreply) | constant | Result union of `Library.get`. A book the library does not know, or the patron may not see, is `not_found`. |
| [`NamePageReply`](#namepagereply) | constant | Result union of `Library.names`. |
| [`DownloadPageReply`](#downloadpagereply) | constant | Result union of `Library.downloads`. |
| [`DownloadAskReply`](#downloadaskreply) | constant | Result union of `Library.requestDownload`. A book the library does not know, or the patron may not see, is `not_found`; one no account can download with is `forbidden`. |
| [`HoldingPageReply`](#holdingpagereply) | constant | Result union of `Library.holdings`. |
| [`FingerprintPageReply`](#fingerprintpagereply) | constant | Result union of `Library.fingerprints`. |
| [`FingerprintBytesReply`](#fingerprintbytesreply) | constant | Result union of `Library.fingerprint`. One the library no longer stores is `not_found`. |
| [`ListingPageReply`](#listingpagereply) | constant | Result union of `Library.listings`. |
| [`StoreBookPageReply`](#storebookpagereply) | constant | Result union of `Discover.search` and `Discover.shelf`. A shelf the patron does not have is `not_found`. |
| [`ShelfListReply`](#shelflistreply) | constant | Result union of `Discover.shelves`. |
| [`BookMatchesReply`](#bookmatchesreply) | constant | Result union of `Discover.matches`. |
| [`FetchTitleReply`](#fetchtitlereply) | constant | Result union of `ContentSource.fetchTitle`. |
| [`DbValue`](#dbvalue) | constant | One typed SQL cell or bind parameter. |
| [`OptionalColumnReference`](#optionalcolumnreference) | constant | Per-column `REFERENCES` slot in `CreateTableSchema`. |
| [`TableConstraint`](#tableconstraint) | constant | One table-level constraint. |
| [`SchemaAction`](#schemaaction) | constant | CREATE/DROP action recorded on a proof. |
| [`DbSubscriptionReply`](#dbsubscriptionreply) | constant | Result union of `AdapterDatabaseSession.subscribe`. |
| [`DbNotificationsReply`](#dbnotificationsreply) | constant | Result union of `AdapterDatabaseSession.awaitNotifications`. |
| [`ExecuteResultReply`](#executeresultreply) | constant | Result union of `execute`. |
| [`ExecuteStreamFrame`](#executestreamframe) | constant | One frame of a streamed execute reply (`executeStreamed`). Frames are consecutive unpacked single-segment Cap'n Proto messages, each at most `maxScalarBytes` unless it carries one row that alone exceeds it. The sequence is `head`, then for each statement `statement` followed by its `rows` frames in order, then `end`; `err` ends the sequence early. |
| [`ExecuteStreamReply`](#executestreamreply) | constant | Result union of `executeStreamed`. The frames (`ExecuteStreamFrame`) travel inline when they fit one scalar, otherwise as a transferred byte stream in `maxStreamWindowBytes` windows. The adapter counts the reply against `maxStreamedResultBytes` and `maxStreamedResultRows` before it commits, so results still fail closed and are never truncated. |
| [`DbBootstrapReply`](#dbbootstrapreply) | constant | Result union of `AdapterDatabaseSession.bootstrap`. |
| [`DbCapabilitiesReply`](#dbcapabilitiesreply) | constant | Result union of `AdapterDatabaseSession.capabilities`. |
| [`IdentityExportReply`](#identityexportreply) | constant | Result union of `AdapterDatabaseSession.exportIdentity`. |
| [`DbUnitHandleReply`](#dbunithandlereply) | constant | Result union of `AdapterDatabaseSession.openReadView` / `openSnapshot` / `beginTransaction` / `openStagedUnit`. |
| [`StagedUnitCommitReply`](#stagedunitcommitreply) | constant | Result union of `AdapterDatabaseSession.commitStagedUnit`. |
| [`UserRelationsReply`](#userrelationsreply) | constant | Result union of `AdapterDatabaseSession.listUserRelations`. |
| [`PluginMigrationOp`](#pluginmigrationop) | constant | One already-separated BookclerkSQL operation in a plugin-owned migration. `schema` is admitted DDL; `data` is admitted DML. There is no native SQL escape hatch. |
| [`PluginMigrationsReply`](#pluginmigrationsreply) | constant | Result union of `PluginWorker.databaseMigrations`. |

## Classes

### ScalarLimits

```python
class ScalarLimits(TypedDict)
```

Guest-advertised caps for `rpc.scalarLimits`; never above the file constants.

**Attributes**

- `maxScalarBytes`: Largest scalar the guest accepts; at most `maxScalarBytes`.
- `maxStreamWindowBytes`: Largest `ByteSource.pull` window; at most `maxStreamWindowBytes`.
- `maxListPage`: Largest list page; at most `maxListPage`.

### PluginError

```python
class PluginError(TypedDict)
```

`code` is a snake_case string (`not_found`, `invalid_cursor`, …). Unknown
codes are forwarded as-is; SDKs surface them as PluginErrorCode.unknown
while retaining the raw wire code.

**Attributes**

- `code`: Stable snake_case error code (see `PluginErrorCode`).
- `message`: Human-readable detail; never contains secrets.
- `details`: Structured extras as one JSON object (`limitExceeded` carries `limit`, `cap` and `used`; engine failures carry `engineCode`). Empty when none.

### ObjectMetadata

```python
class ObjectMetadata(TypedDict)
```

Full metadata of one stored object.

**Attributes**

- `key`: Object key.
- `size`: Object size in bytes.
- `contentType`: MIME type; empty when unknown.
- `etag`: Backend entity tag; empty when unsupported.
- `sha256`: Raw SHA-256 digest (32 bytes) or empty when unknown.
- `modifiedAtMs`: Last modification time, UTC unix milliseconds; zero when unknown.
- `versionId`: Backend object version id (versioned buckets); empty when none.
- `signature`: Opaque change signature: an unchanged value means the object has not changed. Backend-defined (a local file's inode, size, mtime and ctime; an S3 ETag and version id). Empty when the backend has none.

### ObjectInfo

```python
class ObjectInfo(TypedDict)
```

Compact object entry in a list page.

**Attributes**

- `key`: Object key.
- `size`: Object size in bytes.
- `etag`: Backend entity tag; empty when unsupported or not requested (`ListOptions.withSignatures`).
- `modifiedAtMs`: Last modification time, UTC unix milliseconds; zero when unknown or not requested.
- `versionId`: Backend object version id; empty when none or not requested.
- `signature`: Opaque change signature, as `ObjectMetadata.signature`; empty when unsupported or not requested.

### ListOptions

```python
class ListOptions(TypedDict)
```

Paging options for `Destination.list`.

**Attributes**

- `prefix`: Only keys starting with this prefix; empty lists everything.
- `cursor`: Opaque cursor from a previous `ListPage.nextCursor`; empty starts over.
- `limit`: Requested page size; clamped to `maxListPage`. `0` means guest default.
- `withSignatures`: Hint: fill `etag`, `modifiedAtMs`, `versionId` and `signature` on each entry. `ListPage.signaturesIncluded` says whether the guest did.
- `modifiedSinceMs`: Hint: only objects modified at or after this time (UTC unix milliseconds); zero lists everything. `ListPage.modifiedSinceApplied` says whether the guest filtered; when it did not, the page is unfiltered.

### ListPage

```python
class ListPage(TypedDict)
```

One page of `Destination.list` results.

**Attributes**

- `objects`: Objects in this page, in backend order.
- `nextCursor`: Cursor for the next page; empty when exhausted.
- `signaturesIncluded`: True when every entry carries the signature fields the backend has (`ListOptions.withSignatures` honoured).
- `modifiedSinceApplied`: True when the guest left out objects modified before `ListOptions.modifiedSinceMs`. False means the page is unfiltered.

### ByteRange

```python
class ByteRange(TypedDict)
```

Half-open byte window `[offset, offset + length)`.

**Attributes**

- `offset`: First byte offset.
- `length`: Number of bytes; `0` reads to the end.

### ReadOptions

```python
class ReadOptions(TypedDict)
```

Options for `Destination.get`.

**Attributes**

- `range`: Byte range to read; an all-zero range reads the whole object.

### WriteOptions

```python
class WriteOptions(TypedDict)
```

Options for `Destination.put`.

**Attributes**

- `contentType`: MIME type to record; empty when unknown.
- `contentLength`: Expected body length in bytes; `0` when unknown (chunked).
- `sha256`: Expected raw SHA-256 digest; empty skips verification.
- `commitToken`: Destination-side stage-and-publish. Empty means a one-shot put.
- `stageOnly`: When true, `put` stages remotely and does not publish until `commit`.
- `ifMatch`: Conditional write (`storage.conditionalWrite`): publish only while the stored object's `etag` equals this value, else fail with `conflict`. Empty means unconditional. A staged put checks it at `commit`.
- `ifNoneMatch`: Conditional write (`storage.conditionalWrite`): publish only when no object exists at the key, else fail with `conflict`.

### PutResult

```python
class PutResult(TypedDict)
```

Summary of a stored (or committed) object.

**Attributes**

- `key`: Object key written.
- `bytesWritten`: Bytes persisted.
- `etag`: Backend entity tag; empty when unsupported.
- `sha256`: Raw SHA-256 digest of the stored bytes; empty when not computed.
- `modifiedAtMs`: Modification time of the stored object, UTC unix milliseconds; zero when unknown.
- `versionId`: Version id of the stored object; empty when none.
- `signature`: Change signature of the stored object (`ObjectMetadata.signature`), so the host can recognise its own write in a later listing; empty when none.
- `conditionCheckedFirst`: True when a conditional write (`ifMatch` / `ifNoneMatch`) was kept by a probe before an unconditional write rather than enforced by the service, as on an S3-compatible endpoint that ignores write conditions. A writer between the probe and the write can be overwritten, so the host reports the write as not atomic. False for plain writes and enforced conditions.

### CopyResult

```python
class CopyResult(TypedDict)
```

Summary of a server-side copy.

**Attributes**

- `bytesCopied`: Bytes copied.

### MoveOptions

```python
class MoveOptions(TypedDict)
```

Options for `Destination.move` and `Destination.moveMany`. Fields are only
ever appended.

**Attributes**

- `noOverwrite`: Fail with `conflict` instead of replacing an object at the target key.
- `ifSourceMatch`: `move` only: move only while the source's `etag` equals this value, else fail with `conflict`. Empty skips the check.

### MoveResult

```python
class MoveResult(TypedDict)
```

Summary of `Destination.move`.

**Attributes**

- `atomic`: True when the backend moved atomically (a rename): no reader saw the object at both keys or at neither.
- `alreadyMoved`: True when the source was already gone and the target present, as when a move is repeated after a restart. The move counts as done.

### MoveManyTargetPairs

```python
class MoveManyTargetPairs(TypedDict)
```

`MoveManyTarget` member `pairs`.

Explicit moves, at most `maxBatchKeys`. Each is independent.

**Attributes**

- `kind`: Always `"pairs"`.
- `value`: Explicit moves, at most `maxBatchKeys`. Each is independent.

### MoveManyTargetPrefix

```python
class MoveManyTargetPrefix(TypedDict)
```

`MoveManyTarget` member `prefix`.

Every object under `prefix.from` moves under `prefix.to`, keeping the
rest of its key. Paged through `MoveManyRequest.cursor`.

**Attributes**

- `kind`: Always `"prefix"`.
- `value`: Every object under `prefix.from` moves under `prefix.to`, keeping the rest of its key. Paged through `MoveManyRequest.cursor`.

### MoveManyRequest

```python
class MoveManyRequest(TypedDict)
```

Argument of `Destination.moveMany`. Fields are only ever appended.

**Attributes**

- `target`: Explicit pairs or a prefix.
- `cursor`: Prefix form: `MoveManyPage.nextCursor` from the previous call; empty starts. Ignored for `pairs`.
- `limit`: Prefix form: objects to move in this call, clamped to `maxBatchKeys`; zero means guest default.
- `options`: Overwrite rule applied to every move (`ifSourceMatch` is ignored).

### KeyOutcome

```python
class KeyOutcome(TypedDict)
```

Outcome for one key of a batch call.

**Attributes**

- `key`: The key this outcome is for (the source key for moves).
- `error`: Failure for this key; an empty `code` means it succeeded.

### MoveManyPage

```python
class MoveManyPage(TypedDict)
```

One page of `Destination.moveMany` progress.

**Attributes**

- `results`: Outcomes in request order. A prefix move done in one step (a folder rename) may report a single outcome keyed by the source prefix.
- `nextCursor`: Prefix form: cursor for the next call; empty when every object moved.
- `atomic`: True when every move in this page was atomic.
- `objectsMoved`: Objects moved in this page (a folder rename counts what it carried when known, else the outcomes).

### DeleteManyResult

```python
class DeleteManyResult(TypedDict)
```

Result of `Destination.deleteMany`.

**Attributes**

- `results`: One outcome per requested key, in request order. A missing key succeeds.

### HeadManyResult

```python
class HeadManyResult(TypedDict)
```

Result of `Destination.headMany`.

**Attributes**

- `objects`: One probe per requested key, in request order.

### TranslateKeysResult

```python
class TranslateKeysResult(TypedDict)
```

Success payload of `Destination.translateKeys`.

**Attributes**

- `keys`: One translated key per requested host key, in request order: the key the guest stores that host key under. Each is a relative key with no empty, `.` or `..` segment.

### ChangesRequest

```python
class ChangesRequest(TypedDict)
```

Argument of `Destination.changes`. Fields are only ever appended.

**Attributes**

- `cursor`: `ChangesPage.cursor` from the previous call. Empty asks for the current position: the page carries a cursor and no changes.
- `limit`: Requested changes per page, clamped to `maxChangesPage`; zero means guest default.

### ObjectChange

```python
class ObjectChange(TypedDict)
```

One entry of a change feed.

**Attributes**

- `key`: Object key, relative to the destination root.
- `kind`: What happened to it.
- `info`: Listing fields after the change when the feed carries them (signature fields may be empty); empty for `removed`.

### ChangesPage

```python
class ChangesPage(TypedDict)
```

One page of `Destination.changes`.

**Attributes**

- `changes`: Changes since the request's cursor, oldest first. A key may repeat.
- `cursor`: Cursor for the next call; never empty.
- `more`: True when more changes are ready now; call again with `cursor`.
- `complete`: False when the feed may have missed changes since the request's cursor (an overflowed watcher, expired queue retention, a restart): the host backs it with a full listing. True means these are all the changes.
- `liveWatch`: True when this running guest produces the feed itself (a filesystem watcher) and stopping it would lose changes, so the host keeps it awake while `complete` stays true. Durable feeds (a notification queue) leave it false. The host honours it only from the first-party storage plugins it starts on demand.
- `feedOff`: True when the destination has no change feed, or its feed is off (an object store without a notification queue, a `local` instance with `watch` off). The page then carries no changes and `complete` is false; the host lists the destination on its regular schedule instead of treating the page as a gap that needs a listing at once.

### PluginDescribe

```python
class PluginDescribe(TypedDict)
```

Guest identity and negotiation surface returned by `describe()`.

**Attributes**

- `apiVersion`: ABI version the guest speaks; must equal `apiVersion`.
- `id`: Stable plugin id (`[a-z][a-z0-9_]{0,63}`).
- `displayName`: Human-readable name for UI lists.
- `rpcFeatures`: Negotiable feature names the guest supports (see `feature*` constants).
- `scalarLimits`: Guest caps when `rpc.scalarLimits` is advertised.
- `capabilities`: Exported entrypoints, triggers, and bindings the guest implements. The host rejects anything wider than the manifest and the operator grant.
- `portalAuthMode`: Portal Accounts connect mode for storefronts.
- `passwordEnvVar`: Env var name operators may set for password helpers; never required for Accounts UI connect. Empty when the guest accepts none. Omitted when absent (wire zero value).
- `aliases`: Alternate ids accepted for config / CLI targeting.
- `sortKey`: UI sort weight among peers of the same family; lower sorts first.
- `brand`: Portal brand colors and icon URL; `brand.id` is empty when the guest has no brand and the host renders a neutral fallback.
- `configOptions`: Discoverable config option groups for source UIs.
- `cli`: Embedded CLI schema (same shape as `PluginCli.describe`); empty when unused.
- `catalog`: Catalog behaviours a storefront declares so the host can use any store for catalog search without naming it; all false for other kinds.
- `media`: Work kinds and edition carriers the plugin lists and fetches; required for storefronts and metadata providers, empty lists for every other kind (see `MediaSupport`).

### OidcClientTemplate

```python
class OidcClientTemplate(TypedDict)
```

Bookclerk-as-IdP relying-party template. Plugins declare callback path and
client id; the host materializes `oidc_clients` rows and remains the AS.
`originConfigKey` is a dotted config path (e.g. integrations.audiobookshelf.base_url).

**Attributes**

- `clientId`: OIDC client id the host materializes.
- `displayName`: Name shown on consent / admin screens.
- `callbackPath`: Redirect URI path relative to the integration origin.
- `publicClient`: When true, the client uses PKCE without a client secret.
- `defaultScopes`: Scopes granted by default.
- `issueRefreshToken`: When true, the AS issues refresh tokens to this client.
- `originConfigKey`: Dotted config path holding the client's origin URL.

### OidcClientsOk

```python
class OidcClientsOk(TypedDict)
```

Success payload of `Oidc.clients`.

**Attributes**

- `clients`: Client templates; empty when the plugin is not a relying party.

### OidcClientsReplyOk

```python
class OidcClientsReplyOk(TypedDict)
```

`OidcClientsReply` member `ok`.

Success: OIDC client templates.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: OIDC client templates.

### OidcClientsReplyErr

```python
class OidcClientsReplyErr(TypedDict)
```

`OidcClientsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ExtensibleConfig

```python
class ExtensibleConfig(TypedDict)
```

Plugin-specific extensible config. Not a substitute for typed ABI fields.

**Attributes**

- `schemaVersion`: Version of `payload`'s schema, owned by the plugin.
- `mediaType`: Media type of `payload` (e.g. `application/json`).
- `payload`: Bounded encoded payload; at most `maxConfigPayloadBytes`.

### Bindings

```python
class Bindings(TypedDict)
```

Host-granted bindings for one `PluginWorker.open` (`env` in the Workers
idiom). OS paths, FDs, and sockets are transport-private. Capability fields
are null when the manifest does not declare (or the operator did not grant)
the binding.

**Attributes**

- `config`: `CONFIG`: granted plugin settings (operator `[vars]` plus the family settings table) as `application/json`; at most `maxConfigPayloadBytes`.
- `secrets`: `SECRETS`: granted secret values as `application/json`; empty payload when the manifest declares no `[secrets]`.
- `adapter`: Database-adapter bootstrap for the `databaseAdapter` entrypoint. First- party host-managed adapters receive host-private connect params in `config`; third-party adapters receive this typed bootstrap (and an empty `config`).
- `events`: `EVENTS`: outbox publisher; null unless `[[events.producers]]` is granted. Null when the guest does not export this capability.
- `databases`: Named plugin-owned `[[databases]]` bindings: each entry is an isolated database provisioned by the active adapter, separate from the Bookclerk library and from every other plugin. Empty when the manifest declares none.
- `cancel`: Host cancellation for the whole invocation (fence / lease loss). Null when the guest does not export this capability.
- `storage`: `WORK_FS`: host-granted object storage for durable plugin files (work filesystem); null unless `[work_fs]` is granted. Job input/output travel on `JobRunner.job(controller)`, never here. Null when the guest does not export this capability.
- `queues`: Named `[[queues.producers]]` bindings: one host-served producer per binding, each sending into the queue the row names. Empty when the manifest declares none.
- `kv`: Named `[[kv_namespaces]]` bindings: one host-served durable namespace per binding, scoped to this plugin. Empty when the manifest declares none.
- `sockets`: `SOCKETS`: host-brokered outbound WebSockets that stay open while the guest sleeps; null unless `[sockets]` is declared and granted. Null when the guest does not export this capability.
- `notify`: `NOTIFY`: raises the notification types the plugin declares in `[[notifications.types]]` and takes a notifier's delivery reports; null when it declares neither types nor `[notifier].delivery_reports`. Null when the guest does not export this capability.
- `network`: `NETWORK`: what the operator granted this plugin's network, including the destination each network setting names and whether it is approved, so a guest can tell an unapproved destination from an unreachable one.
- `origin`: `ORIGIN`: the library itself, for a relay `ingress` plugin to send the public requests it carries to; null unless the plugin is the library's active relay ingress. Null when the guest does not export this capability.
- `ai`: `AI`: runs models other plugins serve; null unless `[ai]` names the tasks the plugin calls and the operator granted them. Null when the guest does not export this capability.
- `webhooks`: `WEBHOOKS`: the instance's inbound webhooks, their URLs and the deliveries the host stored; null unless `[[webhooks]]` is declared and granted. Null when the guest does not export this capability.
- `hostEnv`: `HOST_ENV`: the `[capabilities.host_env]` names the operator approved, each with the value of the host variable `BOOKCLERK_PLUGIN_<ID>__<NAME>`; a name whose variable is unset (or longer than `maxHostEnvValueBytes`) is left out. Sorted by `key`; empty when none is declared or approved.
- `hostFiles`: `HOST_FILES`: the contents of the `[capabilities.host_files]` files the operator approved, read by the host at open. `key` is the path as the manifest writes it (a granted folder contributes the regular UTF-8 files directly inside it, as `<folder>/<file>`). Unreadable, non-UTF-8 or oversized files are left out; see `maxHostFileBytes`, `maxHostFilesTotalBytes` and `maxHostFileEntries`. Sorted by `key`; empty when none is declared or approved.
- `buckets`: Named `[[buckets]]` bindings: each is the part of one storage destination under the prefix the operator chose for it. Keys are relative to that prefix; the host refuses keys that would leave it, and serves only `head`, `list`, `get`, `put` (not staged) and `delete` (every other `Destination` method answers `unsupported`). Empty when the manifest declares none or the operator has not mapped a binding.
- `metricsDatasets`: Named `[[metrics.datasets]]` bindings: each writes custom metrics data points into one dataset (Workers Analytics Engine's `writeDataPoint`). Empty when the manifest declares none or the operator did not grant the binding.
- `scopes`: Consent scopes the operator approved, each as plugin.toml's rows ask for it (`activity.progress.identity:read`), so a guest can turn a feature off when the scope it needs was refused (`env.EVENTS.granted(scope)`). The host enforces them either way. Sorted; empty when none is approved.
- `activity`: `ACTIVITY`: what patrons do with books, to look up and to change on their behalf; null unless `[bindings.activity.*]` is declared and the operator approved at least one of its scopes. `scopes` says which. Null when the guest does not export this capability.
- `patrons`: `PATRONS`: the library's patrons, and links between them and accounts elsewhere; null unless `[bindings.patrons]` is declared and the operator approved it. Null when the guest does not export this capability.
- `library`: `LIBRARY`: the books the library knows, their downloads and who has them; null unless `[bindings.library.*]` is declared and the operator approved at least one of its scopes. `scopes` says which. Null when the guest does not export this capability.
- `discover`: `DISCOVER`: books in the stores, and what the library recommends to a patron; null unless `[bindings.discover.*]` is declared and the operator approved at least one of its scopes. Null when the guest does not export this capability.

### HostValue

```python
class HostValue(TypedDict)
```

One read-only value the host hands a guest: a `HOST_ENV` variable or a
`HOST_FILES` file.

**Attributes**

- `key`: The variable's short name, or the file's manifest path.
- `value`: The variable's value, or the file's UTF-8 contents.

### NetworkGrant

```python
class NetworkGrant(TypedDict)
```

The network grant in effect for one `PluginWorker.open`. Read-only
feedback: the host enforces the grant whatever the guest does with this.

**Attributes**

- `outbound`: True when the grant allows outbound connections; false for `deny`.
- `domains`: Fetch destinations in effect, as `plugin.toml` `domains` entries (`host`, `*.host`, `host:port`, or `*` for any public host), including approved setting destinations; at most `maxNetworkGrantEntries`.
- `tcp`: Raw TCP destinations in effect, as `host:port` (IPv6 in brackets), one per granted port; at most `maxNetworkGrantEntries`.
- `settings`: One entry per `[[settings]]` entry that declares `network`, in declaration order; at most `maxNetworkGrantEntries`.

### SettingNetworkGrant

```python
class SettingNetworkGrant(TypedDict)
```

One network setting and the destination its value names.

**Attributes**

- `key`: The setting key.
- `network`: Whether the plugin fetches the destination or opens a socket to it.
- `destination`: The destination as the consent form shows it: `scheme://host:port` for a fetch, `host:port` for TCP (IPv6 in brackets); empty when `state` is `unset` or `invalid`. Omitted when absent (wire zero value).
- `state`: Where the destination stands.
- `error`: Why the value names no destination, when `state` is `invalid`. Omitted when absent (wire zero value).

### Entrypoints

```python
class Entrypoints(TypedDict)
```

Exported entrypoints returned by `PluginWorker.open`. One capability per
`plugin.toml` `entrypoints` entry / trigger; null when not exported. The host
refuses an entrypoint the manifest or operator grant did not allow.

**Attributes**

- `eventConsumer`: `[[events.consumers]]` trigger: `event(batch)` handler. Null when the guest does not export this capability.
- `jobRunner`: `[triggers] jobs` trigger: `job(controller)` handler. Null when the guest does not export this capability.
- `storefront`: `storefront` entrypoint. Null when the guest does not export this capability.
- `storage`: `storage` entrypoint. Null when the guest does not export this capability.
- `databaseAdapter`: `databaseAdapter` entrypoint. Null when the guest does not export this capability.
- `remoteLibrary`: `remoteLibrary` entrypoint. Null when the guest does not export this capability.
- `cli`: `cli` entrypoint. Null when the guest does not export this capability.
- `oidc`: `oidc` entrypoint. Null when the guest does not export this capability.
- `queueConsumer`: `[[queues.consumers]]` trigger: `queue(batch)` handler. Null when the guest does not export this capability.
- `scheduledHandler`: `[triggers] crons` trigger: `scheduled(controller)` handler. Null when the guest does not export this capability.
- `metadata`: `metadata` entrypoint. Null when the guest does not export this capability.
- `mediaDownload`: `mediaDownload` entrypoint. Null when the guest does not export this capability.
- `socketHandler`: `[sockets]` handler: messages and closes on host-brokered sockets. Null when the guest does not export this capability.
- `metadataFiles`: `metadataFiles` entrypoint. Null when the guest does not export this capability.
- `notifier`: `notifier` entrypoint. Null when the guest does not export this capability.
- `ingress`: `ingress` entrypoint. Null when the guest does not export this capability.
- `ai`: `ai` entrypoint. Null when the guest does not export this capability.
- `webhookHandler`: `[[webhooks]]` handler: called after the host stores deliveries. Null when the guest does not export this capability.
- `provisioning`: `provisioning` entrypoint: guided setup. Null when the guest does not export this capability.
- `observabilityDestination`: `observabilityDestination` entrypoint: logs, traces and metrics out. Null when the guest does not export this capability.

### EntrypointsReplyOk

```python
class EntrypointsReplyOk(TypedDict)
```

`EntrypointsReply` member `ok`.

Success: exported entrypoint capabilities.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: exported entrypoint capabilities.

### EntrypointsReplyErr

```python
class EntrypointsReplyErr(TypedDict)
```

`EntrypointsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### JobInvocation

```python
class JobInvocation(TypedDict)
```

Durable command envelope (not a domain event). Command payload schema
version and checkpoint schema versions are independent of the plugin ABI.
The envelope itself is not persisted as opaque bytes across ABI majors.
Idempotency keys are scoped to (account, plugin, commandType) until a
terminal fenced outcome is committed.

**Attributes**

- `payloadSchemaVersion`: Schema version of `payloadJson`, owned by the command type.
- `invocationId`: Unique id of this invocation attempt.
- `commandType`: Command type the handler dispatches on.
- `payloadJson`: Command payload (JSON); at most `maxScalarBytes`.
- `idempotencyKey`: Caller idempotency key scoped to (account, plugin, commandType).
- `attempt`: Failure retry counter, starting at 1.
- `correlationId`: Trace correlation id; empty when none.
- `causationId`: Id of the event or command that caused this one; empty when none.
- `deadlineUnixMs`: UTC Unix milliseconds. Host fence/lease is authoritative; this hint must not outlive the fence (clock skew across VPS nodes).
- `checkpointJson`: Checkpoint persisted by a prior `SuspendedOutcome`; empty on first run.
- `checkpointSchemaVersion`: Schema version of `checkpointJson`.
- `invocationSequence`: Resume ordinal; distinct from failure `attempt`.
- `stepId`: Optional step identifier for multi-step commands.

### CompletedOutcome

```python
class CompletedOutcome(TypedDict)
```

Job finished successfully.

**Attributes**

- `message`: Short human summary.
- `bytesCopied`: Bytes produced, when meaningful.

### RetryableOutcome

```python
class RetryableOutcome(TypedDict)
```

Job failed transiently; the host reschedules it.

**Attributes**

- `message`: Short human reason.
- `retryAfterUnixMs`: Earliest retry time; `0` lets the host choose.

### RejectedOutcome

```python
class RejectedOutcome(TypedDict)
```

Job failed permanently; no retry.

**Attributes**

- `message`: Short human reason.

### CancelledOutcome

```python
class CancelledOutcome(TypedDict)
```

Job observed cancellation and stopped.

**Attributes**

- `message`: Short human note.

### SuspendedOutcome

```python
class SuspendedOutcome(TypedDict)
```

Job released the process and asks to be resumed later.

**Attributes**

- `checkpointJson`: Bounded checkpoint to replay on resume; at most `maxCheckpointBytes`.
- `checkpointSchemaVersion`: Schema version of `checkpointJson`.
- `wakeAtUnixMs`: Earliest resume time.

### JobOutcomeCompleted

```python
class JobOutcomeCompleted(TypedDict)
```

`JobOutcome` member `completed`.

Finished successfully.

**Attributes**

- `kind`: Always `"completed"`.
- `value`: Finished successfully.

### JobOutcomeRetryable

```python
class JobOutcomeRetryable(TypedDict)
```

`JobOutcome` member `retryable`.

Transient failure; retry later.

**Attributes**

- `kind`: Always `"retryable"`.
- `value`: Transient failure; retry later.

### JobOutcomeRejected

```python
class JobOutcomeRejected(TypedDict)
```

`JobOutcome` member `rejected`.

Permanent failure.

**Attributes**

- `kind`: Always `"rejected"`.
- `value`: Permanent failure.

### JobOutcomeCancelled

```python
class JobOutcomeCancelled(TypedDict)
```

`JobOutcome` member `cancelled`.

Stopped on cancellation.

**Attributes**

- `kind`: Always `"cancelled"`.
- `value`: Stopped on cancellation.

### JobOutcomeSuspended

```python
class JobOutcomeSuspended(TypedDict)
```

`JobOutcome` member `suspended`.

Released with a checkpoint.

**Attributes**

- `kind`: Always `"suspended"`.
- `value`: Released with a checkpoint.

### DomainEvent

```python
class DomainEvent(TypedDict)
```

Domain event (not a job). Outbox-produced, at-least-once, idempotent consume.

**Attributes**

- `eventId`: Unique event id (outbox row identity).
- `eventType`: Dotted event type (e.g. `library.title.added`).
- `schemaVersion`: Schema version of `payload`, owned by the event type.
- `occurredAtUnixMs`: When the producer observed the fact.
- `accountId`: Account scope; empty for host-wide events.
- `correlationId`: Trace correlation id; empty when none.
- `causationId`: Id of the command or event that caused this one; empty when none.
- `deduplicationKey`: Consumer-side idempotency key; stable across redeliveries.
- `deliveryAttempt`: Delivery counter, starting at 1.
- `payload`: Encoded event payload; at most `maxEventPayloadBytes`.
- `checkpointJson`: Append-only. Resume a prior EventResult.suspended.
- `checkpointSchemaVersion`: Schema version of `checkpointJson`.
- `invocationSequence`: Resume ordinal; distinct from `deliveryAttempt`.
- `resumePending`: True when this delivery resumes a prior suspension.
- `source`: Append-only. Producer plugin id; empty when unknown.

### EventAck

```python
class EventAck(TypedDict)
```

Event handled; the host marks it delivered.

**Attributes**

- `dummy`: Placeholder; the struct carries no data.

### EventRetry

```python
class EventRetry(TypedDict)
```

Redeliver later.

**Attributes**

- `retryAtUnixMs`: Earliest redelivery time; `0` lets the host choose.
- `reason`: Short human reason.

### EventReject

```python
class EventReject(TypedDict)
```

Event rejected; the host records the reason and stops delivering.

**Attributes**

- `reason`: Short human reason.

### EventDeadLetter

```python
class EventDeadLetter(TypedDict)
```

Event moved to the dead-letter queue for operator review.

**Attributes**

- `reason`: Short human reason.

### EventSuspended

```python
class EventSuspended(TypedDict)
```

Append-only. Mirrors job SuspendedOutcome; event handlers persist a
bounded checkpoint and release the process until wakeAtUnixMs. Optional
wake-on-matching-event fields (empty = timestamp-only).

**Attributes**

- `checkpointJson`: Bounded checkpoint to replay on resume; at most `maxCheckpointBytes`.
- `checkpointSchemaVersion`: Schema version of `checkpointJson`.
- `wakeAtUnixMs`: Earliest resume time.
- `wakeOnEventType`: Also wake when an event of this type arrives; empty disables.
- `wakeOnFilterJson`: JSON filter applied to matching wake events; empty matches all.

### EventResultAck

```python
class EventResultAck(TypedDict)
```

`EventResult` member `ack`.

Handled.

**Attributes**

- `kind`: Always `"ack"`.
- `value`: Handled.

### EventResultRetry

```python
class EventResultRetry(TypedDict)
```

`EventResult` member `retry`.

Redeliver later.

**Attributes**

- `kind`: Always `"retry"`.
- `value`: Redeliver later.

### EventResultReject

```python
class EventResultReject(TypedDict)
```

`EventResult` member `reject`.

Stop delivering.

**Attributes**

- `kind`: Always `"reject"`.
- `value`: Stop delivering.

### EventResultDeadLetter

```python
class EventResultDeadLetter(TypedDict)
```

`EventResult` member `deadLetter`.

Park for operator review.

**Attributes**

- `kind`: Always `"deadLetter"`.
- `value`: Park for operator review.

### EventResultSuspended

```python
class EventResultSuspended(TypedDict)
```

`EventResult` member `suspended`.

Released with a checkpoint.

**Attributes**

- `kind`: Always `"suspended"`.
- `value`: Released with a checkpoint.

### EventBatch

```python
class EventBatch(TypedDict)
```

One `EventConsumer.event` delivery: at most `maxListPage` events, each
bounded by `maxEventPayloadBytes` / `maxCheckpointBytes`.

**Attributes**

- `events`: Events in delivery order; the reply carries one `EventResult` per entry.

### EventBatchReplyOk

```python
class EventBatchReplyOk(TypedDict)
```

`EventBatchReply` member `ok`.

Success: per-event outcomes.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: per-event outcomes.

### EventBatchReplyErr

```python
class EventBatchReplyErr(TypedDict)
```

`EventBatchReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### EventReadRequest

```python
class EventReadRequest(TypedDict)
```

Request of `EventPublisher.read`: one page of past outbox events, oldest
first. Only types the instance's consented `[[events.consumers]]` rows
subscribe to are returned, through the same schema-version and filter match
as delivery, and only back to `[events].retention_days`.

**Attributes**

- `after`: Opaque cursor from an earlier `EventReadPage.cursor`; empty starts at `sinceUnixMs`. At most `maxEventCursorBytes`. Set at most one of `after` and `sinceUnixMs`.
- `sinceUnixMs`: UTC Unix milliseconds to start from when `after` is empty; zero starts at the oldest retained event.
- `types`: Event types to return; empty means every consented subscription. Each entry must be a consented subscription type; at most `maxListPage`.
- `limit`: Most events to return; zero means `maxListPage`. At most `maxListPage`.

### EventReadPage

```python
class EventReadPage(TypedDict)
```

Success payload of `EventPublisher.read`.

**Attributes**

- `events`: Matching events in outbox order. `deliveryAttempt` is zero and `deduplicationKey` is the event id: a read is not a delivery, so dedupe on `eventId`.
- `cursor`: Opaque position after the last event scanned; pass it as `after` to continue. Empty only when nothing was scanned and the request had no cursor. At most `maxEventCursorBytes`.
- `more`: True when more events may follow: the page filled or the host's scan budget ran out before the newest event.
- `expiredEventIds`: Ids of the events on this page whose delivery to this plugin expired unleased: the events the instance missed.
- `truncated`: True when the start position is older than `[events].retention_days`, so events before the retained window may be gone.

### EventReadReplyOk

```python
class EventReadReplyOk(TypedDict)
```

`EventReadReply` member `ok`.

Success: one page.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: one page.

### EventReadReplyErr

```python
class EventReadReplyErr(TypedDict)
```

`EventReadReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### JobController

```python
class JobController(TypedDict)
```

Everything one `JobRunner.job` invocation may touch. Capabilities are
host-served; the guest never sees OS paths or sockets.

**Attributes**

- `invocation`: Durable command envelope.
- `input`: Job input objects. Null when the guest does not export this capability.
- `output`: Job output object store. Null when the guest does not export this capability.
- `progress`: Progress reporter (host coalesces frequent updates). Null when the guest does not export this capability.
- `cancel`: Host cancellation probe for this job (fence / lease). Null when the guest does not export this capability.

### HeadOk

```python
class HeadOk(TypedDict)
```

Success payload of `Destination.head`.

**Attributes**

- `found`: Whether the object exists.
- `meta`: Object metadata; meaningful only when `found`.

### HeadReplyOk

```python
class HeadReplyOk(TypedDict)
```

`HeadReply` member `ok`.

Success: head probe outcome.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: head probe outcome.

### HeadReplyErr

```python
class HeadReplyErr(TypedDict)
```

`HeadReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ListReplyOk

```python
class ListReplyOk(TypedDict)
```

`ListReply` member `ok`.

Success: one list page.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: one list page.

### ListReplyErr

```python
class ListReplyErr(TypedDict)
```

`ListReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### GetOk

```python
class GetOk(TypedDict)
```

Success payload of `Destination.get`.

**Attributes**

- `meta`: Object metadata.
- `body`: Streamed object bytes. Null when the guest does not export this capability.

### GetReplyOk

```python
class GetReplyOk(TypedDict)
```

`GetReply` member `ok`.

Success: object metadata and body stream.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: object metadata and body stream.

### GetReplyErr

```python
class GetReplyErr(TypedDict)
```

`GetReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### PutReplyOk

```python
class PutReplyOk(TypedDict)
```

`PutReply` member `ok`.

Success: stored object summary.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: stored object summary.

### PutReplyErr

```python
class PutReplyErr(TypedDict)
```

`PutReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### CopyReplyOk

```python
class CopyReplyOk(TypedDict)
```

`CopyReply` member `ok`.

Success: copy summary.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: copy summary.

### CopyReplyErr

```python
class CopyReplyErr(TypedDict)
```

`CopyReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### MoveReplyOk

```python
class MoveReplyOk(TypedDict)
```

`MoveReply` member `ok`.

Success: how the move was done.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: how the move was done.

### MoveReplyErr

```python
class MoveReplyErr(TypedDict)
```

`MoveReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### MoveManyReplyOk

```python
class MoveManyReplyOk(TypedDict)
```

`MoveManyReply` member `ok`.

Success: per-key outcomes and the continuation.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: per-key outcomes and the continuation.

### MoveManyReplyErr

```python
class MoveManyReplyErr(TypedDict)
```

`MoveManyReply` member `err`.

Typed failure of the whole call; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure of the whole call; `code` is a `PluginErrorCode` wire string.

### DeleteManyReplyOk

```python
class DeleteManyReplyOk(TypedDict)
```

`DeleteManyReply` member `ok`.

Success: per-key outcomes.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: per-key outcomes.

### DeleteManyReplyErr

```python
class DeleteManyReplyErr(TypedDict)
```

`DeleteManyReply` member `err`.

Typed failure of the whole call; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure of the whole call; `code` is a `PluginErrorCode` wire string.

### HeadManyReplyOk

```python
class HeadManyReplyOk(TypedDict)
```

`HeadManyReply` member `ok`.

Success: one probe per key.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: one probe per key.

### HeadManyReplyErr

```python
class HeadManyReplyErr(TypedDict)
```

`HeadManyReply` member `err`.

Typed failure of the whole call; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure of the whole call; `code` is a `PluginErrorCode` wire string.

### TranslateKeysReplyOk

```python
class TranslateKeysReplyOk(TypedDict)
```

`TranslateKeysReply` member `ok`.

Success: one translated key per host key.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: one translated key per host key.

### TranslateKeysReplyErr

```python
class TranslateKeysReplyErr(TypedDict)
```

`TranslateKeysReply` member `err`.

Typed failure of the whole call; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure of the whole call; `code` is a `PluginErrorCode` wire string.

### ChangesReplyOk

```python
class ChangesReplyOk(TypedDict)
```

`ChangesReply` member `ok`.

Success: one page of changes.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: one page of changes.

### ChangesReplyErr

```python
class ChangesReplyErr(TypedDict)
```

`ChangesReply` member `err`.

Typed failure; `invalid_cursor` means the cursor expired and the host
starts over with a full listing.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `invalid_cursor` means the cursor expired and the host starts over with a full listing.

### EmptyReplyOk

```python
class EmptyReplyOk(TypedDict)
```

`EmptyReply` member `ok`.

Success: no payload.

**Attributes**

- `kind`: Always `"ok"`.

### EmptyReplyErr

```python
class EmptyReplyErr(TypedDict)
```

`EmptyReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### PullOk

```python
class PullOk(TypedDict)
```

Success payload of `ByteSource.pull`.

**Attributes**

- `chunk`: Next bytes; may be shorter than requested.
- `done`: True when the stream is exhausted after `chunk`.

### PullReplyOk

```python
class PullReplyOk(TypedDict)
```

`PullReply` member `ok`.

Success: one stream window.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: one stream window.

### PullReplyErr

```python
class PullReplyErr(TypedDict)
```

`PullReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### OpenOk

```python
class OpenOk(TypedDict)
```

Success payload of `Source.open`.

**Attributes**

- `meta`: Object metadata.
- `body`: Streamed object bytes. Null when the guest does not export this capability.

### OpenReplyOk

```python
class OpenReplyOk(TypedDict)
```

`OpenReply` member `ok`.

Success: object metadata and body stream.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: object metadata and body stream.

### OpenReplyErr

```python
class OpenReplyErr(TypedDict)
```

`OpenReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### DescribeReplyOk

```python
class DescribeReplyOk(TypedDict)
```

`DescribeReply` member `ok`.

Success: plugin identity.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: plugin identity.

### DescribeReplyErr

```python
class DescribeReplyErr(TypedDict)
```

`DescribeReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### HandleReplyOk

```python
class HandleReplyOk(TypedDict)
```

`HandleReply` member `ok`.

Success: job outcome.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: job outcome.

### HandleReplyErr

```python
class HandleReplyErr(TypedDict)
```

`HandleReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### HealthOk

```python
class HealthOk(TypedDict)
```

Typed liveness report.

**Attributes**

- `ok`: True when the guest is healthy enough for traffic.
- `detail`: Short human status line; empty when none.

### HealthReplyOk

```python
class HealthReplyOk(TypedDict)
```

`HealthReply` member `ok`.

Success: health status.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: health status.

### HealthReplyErr

```python
class HealthReplyErr(TypedDict)
```

`HealthReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### AdapterSessionReplyOk

```python
class AdapterSessionReplyOk(TypedDict)
```

`AdapterSessionReply` member `ok`.

Success: opened `AdapterDatabaseSession` capability.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: opened `AdapterDatabaseSession` capability.

### AdapterSessionReplyErr

```python
class AdapterSessionReplyErr(TypedDict)
```

`AdapterSessionReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### GuestDatabaseReplyOk

```python
class GuestDatabaseReplyOk(TypedDict)
```

`GuestDatabaseReply` member `ok`.

Success: opened `GuestDatabase` capability.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: opened `GuestDatabase` capability.

### GuestDatabaseReplyErr

```python
class GuestDatabaseReplyErr(TypedDict)
```

`GuestDatabaseReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ByteSource

```python
class ByteSource(Protocol)
```

Transferred readable byte stream. The capability *is* the stream; callers
pull bounded windows. Abort is capability drop / RPC cancel. A failed pull
MUST set `err` — never a successful empty EOF.

#### ByteSource.pull

```python
async def pull(self, max_bytes: int) -> PullReply
```

Pull the next window of bytes. `done = true` on the final chunk.

**Args**

- `max_bytes`: Upper bound for this window; at most `maxStreamWindowBytes`.

**Returns**

`PullReply`

### OriginResponse

```python
class OriginResponse(TypedDict)
```

Success payload of `Origin.fetch`: the library's response head and its
streamed body.

**Attributes**

- `status`: HTTP status code, 100 to 599.
- `headers`: Response header fields in order, at most `maxOriginHeaders` and `maxOriginHeaderBytes`; repeated names (`set-cookie`) stay separate.
- `body`: Response body; read to `done`. Null when the response has no body. Null when the guest does not export this capability.

### OriginFetchReplyOk

```python
class OriginFetchReplyOk(TypedDict)
```

`OriginFetchReply` member `ok`.

Success: the library answered (any HTTP status).

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the library answered (any HTTP status).

### OriginFetchReplyErr

```python
class OriginFetchReplyErr(TypedDict)
```

`OriginFetchReply` member `err`.

Typed failure: the request was refused before the library saw it
(`invalid_params`) or the library is unavailable.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure: the request was refused before the library saw it (`invalid_params`) or the library is unavailable.

### Destination

```python
class Destination(Protocol)
```

Object store the host writes acquired media into (`output.*` plugins).
Keys are relative object paths; the plugin owns the physical layout.

#### Destination.head

```python
async def head(self, key: str) -> HeadReply
```

Metadata probe. `found = false` is a success, not `not_found`.

**Args**

- `key`: Object key to probe.

**Returns**

`HeadReply`

#### Destination.list

```python
async def list(self, options: ListOptions) -> ListReply
```

Page through objects under a prefix; at most `maxListPage` per page.

**Args**

- `options`: Prefix, cursor, and page size.

**Returns**

`ListReply`

#### Destination.get

```python
async def get(self, key: str, options: ReadOptions) -> GetReply
```

Open an object (or a byte range of it) for reading.

**Args**

- `key`: Object key to read.
- `options`: Optional byte range.

**Returns**

`GetReply`

#### Destination.put

```python
async def put(self, key: str, body: ByteSource, options: WriteOptions) -> PutReply
```

Store an object from a transferred byte stream.

**Args**

- `key`: Object key to write.
- `body`: Streamed object bytes.
- `options`: Content type, length, digest, staging.

**Returns**

`PutReply`

#### Destination.copy

```python
async def copy(self, from_: str, to: str) -> CopyReply
```

Server-side copy (requires `storage.copy`).

**Args**

- `from_`: Source object key.
- `to`: Destination object key.

**Returns**

`CopyReply`

#### Destination.delete

```python
async def delete(self, key: str) -> EmptyReply
```

Remove an object; deleting a missing key is a success.

**Args**

- `key`: Object key to remove.

**Returns**

`EmptyReply`

#### Destination.commit

```python
async def commit(self, key: str, commit_token: str) -> PutReply
```

Finalize a destination-side staged object. Staging itself is `put` with
`stageOnly = true`; bytes must stream into destination-managed temp/multipart
storage, never a complete local spool on host/adapter/broker/guest.

**Args**

- `key`: Object key that was staged.
- `commit_token`: Token from `WriteOptions.commitToken`.

**Returns**

`PutReply`

#### Destination.abort_stage

```python
async def abort_stage(self, key: str, commit_token: str) -> EmptyReply
```

Discard a staged object without publishing it.

**Args**

- `key`: Object key that was staged.
- `commit_token`: Token from `WriteOptions.commitToken`.

**Returns**

`EmptyReply`

#### Destination.move

```python
async def move(self, from_: str, to: str, options: MoveOptions) -> MoveReply
```

Move one object (requires `storage.move`). Repeating a finished move
succeeds with `alreadyMoved`.

**Args**

- `from_`: Source object key.
- `to`: Target object key.
- `options`: Overwrite and source preconditions.

**Returns**

`MoveReply`

#### Destination.move_many

```python
async def move_many(self, request: MoveManyRequest) -> MoveManyReply
```

Move a set of objects or a whole prefix (requires `storage.moveMany`).
Paged and safe to repeat.

**Args**

- `request`: Pairs or prefix, cursor, and options.

**Returns**

`MoveManyReply`

#### Destination.delete_many

```python
async def delete_many(self, keys: list[str]) -> DeleteManyReply
```

Remove up to `maxBatchKeys` objects (requires `storage.deleteMany`).

**Args**

- `keys`: Object keys to remove.

**Returns**

`DeleteManyReply`

#### Destination.head_many

```python
async def head_many(self, keys: list[str]) -> HeadManyReply
```

Probe up to `maxBatchKeys` objects (requires `storage.headMany`).

**Args**

- `keys`: Object keys to probe.

**Returns**

`HeadManyReply`

#### Destination.changes

```python
async def changes(self, request: ChangesRequest) -> ChangesReply
```

Keys changed since a cursor (requires `storage.changes`). A hint for
what to read; a scheduled listing stays the backstop.

**Args**

- `request`: Cursor and page size.

**Returns**

`ChangesReply`

#### Destination.translate_keys

```python
async def translate_keys(self, keys: list[str]) -> TranslateKeysReply
```

Translate up to `maxBatchKeys` host keys into the keys the guest stores
them under (requires `storage.translateKeys`). A host key is `/`-joined
segments, none empty, `.`, `..` or holding a backslash or a control character.
The same host key must always translate to the same key. Without the
feature the host stores each host key as written.

**Args**

- `keys`: Host keys to translate.

**Returns**

`TranslateKeysReply`

#### Destination.delete_if_match

```python
async def delete_if_match(self, key: str, etag: str) -> EmptyReply
```

Remove only the named object identity, using a provider-enforced condition
or immutable version id (requires `storage.deleteIfMatch`). A
guest over a remote service never checks first and then deletes
unconditionally: where the service cannot enforce the identity, it answers
`unsupported` for every key, present or not, and removes nothing.

**Args**

- `key`: Object key.
- `etag`: Nonempty identity from a previous listing or probe.

**Returns**

`EmptyReply`

### Source

```python
class Source(Protocol)
```

Read-only byte source for job inputs (not a storefront).

#### Source.open

```python
async def open(self, key: str) -> OpenReply
```

Open an object for streaming reads.

**Args**

- `key`: Object key to open.

**Returns**

`OpenReply`

### ProgressSink

```python
class ProgressSink(Protocol)
```

Host-side progress reporter handed to job handlers.

#### ProgressSink.report

```python
async def report(self, percent: float, message: str) -> EmptyReply
```

Report progress; the host coalesces frequent updates.

**Args**

- `percent`: Completion in `[0, 100]`.
- `message`: Short human-readable status line.

**Returns**

`EmptyReply`

### Cancellation

```python
class Cancellation(Protocol)
```

Transport cancellation. SDKs project this into a locally created AbortSignal
(AbortSignal is not a serializable Workers RPC value).

#### Cancellation.poll

```python
async def poll(self) -> bool
```

Non-blocking check; `true` once the host has fenced the invocation.

**Returns**

`bool`

### JobRunner

```python
class JobRunner(Protocol)
```

`[triggers] jobs` handler (`Entrypoints.jobRunner`); runs one durable command.

#### JobRunner.job

```python
async def job(self, controller: JobController) -> HandleReply
```

Run one command invocation to a terminal or suspended outcome. Named
database bindings come from `Bindings.databases` at `open`, not per job.

**Args**

- `controller`: Envelope plus host-served capabilities.

**Returns**

`HandleReply`

### EventConsumer

```python
class EventConsumer(Protocol)
```

`[[events.consumers]]` handler (`Entrypoints.eventConsumer`). Delivery is
at-least-once; consumers must be idempotent on `deduplicationKey`.

#### EventConsumer.event

```python
async def event(self, batch: EventBatch) -> EventBatchReply
```

Deliver one ordered batch of domain events.

**Args**

- `batch`: Events in delivery order.

**Returns**

`EventBatchReply`

### EventPublisher

```python
class EventPublisher(Protocol)
```

`EVENTS` binding: host-served outbox publisher granted through
`Bindings.events`. Event types must be listed in `[[events.producers]]`.

#### EventPublisher.publish

```python
async def publish(self, event: PluginEvent) -> PublishReply
```

Append one event to the outbox (idempotent on `deduplicationKey`).

**Args**

- `event`: Event to publish.

**Returns**

`PublishReply`

#### EventPublisher.read

```python
async def read(self, request: EventReadRequest) -> EventReadReply
```

Read one page of past outbox events this instance subscribes to, oldest
first, to catch up after a gap (`env.EVENTS.read`).

**Args**

- `request`: Where to start, which types, how many.

**Returns**

`EventReadReply`

### NamedDatabase

```python
class NamedDatabase(TypedDict)
```

One named plugin-owned database binding delivered on `Bindings.databases`.

**Attributes**

- `name`: Binding name from `plugin.toml` `[[databases]]`.
- `database`: Isolated typed SQL session for this binding (plugin-owned schema). Null when the guest does not export this capability.

### ScheduledHandler

```python
class ScheduledHandler(Protocol)
```

`[triggers] crons` handler (`Entrypoints.scheduledHandler`), the Workers
`scheduled(controller)` trigger. Each fire is delivered at least once;
a fire that throws is retried with backoff, keeping `scheduledTime` and
`fireId`, so handlers dedupe on `fireId`.

#### ScheduledHandler.scheduled

```python
async def scheduled(
    self,
    controller: ScheduledController,
    cancel: Cancellation,
) -> EmptyReply
```

Run one cron fire to completion.

**Args**

- `controller`: The fire being delivered.
- `cancel`: Fires once the host cancels the fire (fence loss or operator cancel); null from hosts that predate it.

**Returns**

`EmptyReply`

### QueueConsumer

```python
class QueueConsumer(Protocol)
```

`[[queues.consumers]]` handler (`Entrypoints.queueConsumer`). Delivery is
at-least-once; consumers must be idempotent on `QueueMessage.id`.

#### QueueConsumer.queue

```python
async def queue(self, batch: QueueBatch) -> QueueBatchReply
```

Deliver one ordered batch of messages from one queue.

**Args**

- `batch`: Messages in delivery order.

**Returns**

`QueueBatchReply`

### QueueProducer

```python
class QueueProducer(Protocol)
```

Queue producer binding: host-served send into the queue a
`[[queues.producers]]` row names, granted through `Bindings.queues`.

#### QueueProducer.send

```python
async def send(self, message: QueueSendMessage) -> QueueSendReply
```

Send one message.

**Args**

- `message`: Body, encoding, and delay.

**Returns**

`QueueSendReply`

#### QueueProducer.send_batch

```python
async def send_batch(
    self,
    messages: list[QueueSendMessage],
    delay_seconds: int,
) -> QueueSendReply
```

Send up to `maxListPage` messages in order; `delaySeconds` applies to
every message that carries no delay of its own.

**Args**

- `messages`: Messages in send order.
- `delay_seconds`: Default delay for the batch.

**Returns**

`QueueSendReply`

### NamedQueue

```python
class NamedQueue(TypedDict)
```

One named queue producer delivered on `Bindings.queues`.

**Attributes**

- `name`: Binding name from `plugin.toml` `[[queues.producers]]`.
- `queue`: Queue the binding sends to.
- `producer`: Host-served producer for that queue. Null when the guest does not export this capability.

### KvNamespace

```python
class KvNamespace(Protocol)
```

Durable key/value namespace: a Workers `KVNamespace`-shaped binding the host
serves from the library database, scoped to the plugin and the namespace a
`[[kv_namespaces]]` row names, granted through `Bindings.kv`. Values live in
the library, so an instance moved to another host reads its own keys.

#### KvNamespace.get

```python
async def get(self, key: str) -> KvGetReply
```

Read one key; `found = false` when absent or expired.

**Args**

- `key`: Key, at most `maxKvKeyBytes` UTF-8 bytes.

**Returns**

`KvGetReply`

#### KvNamespace.put

```python
async def put(self, key: str, value: bytes, options: KvPutOptions) -> KvPutReply
```

Write one key, replacing any previous value and metadata.

**Args**

- `key`: Key, at most `maxKvKeyBytes` UTF-8 bytes.
- `value`: Value, at most the namespace's `max_value_bytes`.
- `options`: Expiration and metadata.

**Returns**

`KvPutReply`

#### KvNamespace.delete

```python
async def delete(self, key: str) -> KvDeleteReply
```

Delete one key; a missing key is not an error.

**Args**

- `key`: Key to delete.

**Returns**

`KvDeleteReply`

#### KvNamespace.list

```python
async def list(self, options: KvListOptions) -> KvListReply
```

List keys in lexical order, one page at a time.

**Args**

- `options`: Prefix, cursor, and page size.

**Returns**

`KvListReply`

### NamedBucket

```python
class NamedBucket(TypedDict)
```

One bucket binding delivered on `Bindings.buckets`.

**Attributes**

- `name`: Binding name from `plugin.toml` `[[buckets]]`.
- `bucket`: The destination's objects under the operator's prefix. Null when the guest does not export this capability.

### MetricsDataset

```python
class MetricsDataset(Protocol)
```

`[[metrics.datasets]]` binding: writes custom metrics data points.
The host checks each point against the `maxDataPoint*` limits, keeps an
equitable sample past `dataPointsPerMinute`, and aggregates the kept
points into OTLP metrics named `<dataset>.<double name>` with the blobs
as attributes. Points are written only while observability collects
metrics; otherwise the call succeeds and keeps nothing.

#### MetricsDataset.write_data_points

```python
async def write_data_points(self, points: list[DataPoint]) -> WriteDataPointsReply
```

Write data points, in order. A point past a per-point limit refuses
the whole call (`invalid_params`) and writes none; points past
`maxDataPointsPerInvocation` refuse it with `limit_exceeded`.

**Args**

- `points`: Points to write, at most `maxDataPointsPerInvocation`.

**Returns**

`WriteDataPointsReply`

### NamedMetricsDataset

```python
class NamedMetricsDataset(TypedDict)
```

One metrics dataset binding delivered on `Bindings.metricsDatasets`.

**Attributes**

- `name`: Binding name from `plugin.toml` `[[metrics.datasets]]`.
- `dataset`: The dataset's writer. Null when the guest does not export this capability.

### NamedKv

```python
class NamedKv(TypedDict)
```

One named durable namespace delivered on `Bindings.kv`.

**Attributes**

- `name`: Binding name from `plugin.toml` `[[kv_namespaces]]`.
- `namespace`: Namespace the binding is scoped to.
- `kv`: Host-served namespace. Null when the guest does not export this capability.

### Sockets

```python
class Sockets(Protocol)
```

Host-brokered outbound WebSockets, granted through `Bindings.sockets`.

The guest asks for a socket; a broker the host runs for the plugin
instance dials it under the plugin's network grant and keeps it open while
the guest sleeps, in the manner of hibernatable Workers WebSockets. Each
incoming message wakes the guest and arrives on
`Entrypoints.socketHandler`. Heartbeat pairs declared at connect are
answered by the broker without waking the guest, and a heartbeat set with
`setHeartbeat` is sent by the broker on its own timer.

#### Sockets.connect

```python
async def connect(self, request: SocketConnectRequest) -> SocketConnectReply
```

Open a socket; it is owned by the plugin instance, not this invocation.

**Args**

- `request`: Target, subprotocols, headers, heartbeats.

**Returns**

`SocketConnectReply`

#### Sockets.send

```python
async def send(self, socket: str, frame: SocketFrame) -> EmptyReply
```

Send one message on an open socket.

**Args**

- `socket`: Socket id from `connect` or `list`.
- `frame`: Message, at most `maxSocketFrameBytes`.

**Returns**

`EmptyReply`

#### Sockets.close

```python
async def close(self, socket: str, code: int, reason: str) -> EmptyReply
```

Close a socket; closing an unknown or closed socket is not an error.

**Args**

- `socket`: Socket id.
- `code`: WebSocket close code; zero sends 1000.
- `reason`: Close reason, at most 123 UTF-8 bytes.

**Returns**

`EmptyReply`

#### Sockets.set_attachment

```python
async def set_attachment(self, socket: str, attachment: bytes) -> EmptyReply
```

Replace the attachment the host keeps for a socket.

**Args**

- `socket`: Socket id.
- `attachment`: Opaque bytes, at most `maxSocketAttachmentBytes`.

**Returns**

`EmptyReply`

#### Sockets.list

```python
async def list(self) -> SocketListReply
```

The instance's open sockets, for a guest that just woke.

**Returns**

`SocketListReply`

#### Sockets.set_heartbeat

```python
async def set_heartbeat(self, socket: str, heartbeat: SocketHeartbeat) -> EmptyReply
```

Set, replace or stop the heartbeat the broker sends on a socket while the
guest sleeps. A WebSocket only: a `tls://` stream and a socket into the
library (`Origin.connect`) refuse it.

**Args**

- `socket`: Socket id.
- `heartbeat`: What to send, how often, and what answers it.

**Returns**

`EmptyReply`

### SocketHandler

```python
class SocketHandler(Protocol)
```

Guest handler for host-brokered sockets (`Entrypoints.socketHandler`).

#### SocketHandler.message

```python
async def message(self, event: SocketMessage) -> SocketMessageReply
```

One message arrived on an open socket.

**Args**

- `event`: Socket, frame, and attachment.

**Returns**

`SocketMessageReply`

#### SocketHandler.closed

```python
async def closed(self, event: SocketClosed) -> EmptyReply
```

A socket closed, by the remote side, the network, or the host.

**Args**

- `event`: Socket, close code, and attachment.

**Returns**

`EmptyReply`

### Origin

```python
class Origin(Protocol)
```

The library, as a relay `ingress` plugin reaches it (`Bindings.origin`,
`ORIGIN` in the Workers idiom). The plugin turns each request its provider
delivers into a `fetch` and streams the response back. The host treats
every request as the `tunnel` transport: public `https`, never loopback,
with the client address the plugin reports.

#### Origin.fetch

```python
async def fetch(self, request: OriginRequest, body: ByteSource) -> OriginFetchReply
```

Serve one request; the response body streams as the library writes it.

**Args**

- `request`: Method, target, headers, client address.
- `body`: Request body; null when the request has none.

**Returns**

`OriginFetchReply`

#### Origin.connect

```python
async def connect(self, request: OriginRequest, attachment: bytes) -> OriginConnectReply
```

Open a WebSocket to the library for one upgrade request the provider
delivers. An accepted upgrade becomes a socket in the instance's
`Bindings.sockets`: its messages arrive on `Entrypoints.socketHandler`
and the plugin answers with `Sockets.send` and `Sockets.close`, as on
any socket it dialed. Needs `[sockets]`. These sockets count toward
`maxOriginSocketsPerInstance`, not `maxSocketsPerInstance`.

**Args**

- `request`: A `GET` with `upgrade: websocket`.
- `attachment`: Initial attachment, at most `maxSocketAttachmentBytes`.

**Returns**

`OriginConnectReply`

### Ingress

```python
class Ingress(Protocol)
```

A public address provider (`Entrypoints.ingress`): the one `ingress`
family instance the library runs. A relay provider carries traffic to
`Bindings.origin`; a direct provider keeps a DNS name pointing at this
install.

#### Ingress.start

```python
async def start(self) -> IngressStartReply
```

Bring the public address up; answers the origin it serves.

**Returns**

`IngressStartReply`

#### Ingress.health

```python
async def health(self) -> IngressHealthReply
```

Whether the public address is serving now.

**Returns**

`IngressHealthReply`

#### Ingress.stop

```python
async def stop(self) -> EmptyReply
```

Take the public address down; stopping a stopped one is not an error.

**Returns**

`EmptyReply`

### Provisioning

```python
class Provisioning(Protocol)
```

Guided setup (`Entrypoints.provisioning`). The host collects a
short-lived grant from the operator (a pasted API token, or an OAuth access
token), opens the instance with `Invocation.purpose = provision` and hands
the grant over. The plugin creates what it needs at the provider and
returns settings and narrowly scoped credentials; the host checks them
against `[provisioning] outputs` and the pinned settings schema, writes the
settings, seals the credentials and drops the grant.

#### Provisioning.provision

```python
async def provision(self, request: ProvisionRequest) -> ProvisionReply
```

Create (or, when `CONFIG` holds earlier outputs, update or rotate) what
the instance needs.

**Args**

- `request`: The grant and the operator's choices.

**Returns**

`ProvisionReply`

#### Provisioning.deprovision

```python
async def deprovision(self, request: DeprovisionRequest) -> EmptyReply
```

Remove what `provision` created. Removing what is already gone is not an
error.

**Args**

- `request`: A grant, or none to use stored secrets.

**Returns**

`EmptyReply`

### ObservabilityDestination

```python
class ObservabilityDestination(Protocol)
```

`observabilityDestination` entrypoint: sends one signal's batches to one
observability platform, in the manner of a Cloudflare Workers
observability destination. The host taps its own logs, traces and
metrics after redaction, buffers them in memory per destination and
signal, and calls one handler per batch; the plugin only sends. A batch
is OTLP in the encoding the plugin's `[observability] encoding` asked
for. The host owns retries: `ObservabilityOutcome.retry` is sent again
after its wait (or the host's backoff), and every other outcome ends the
batch. Each call may run `observabilityCallDeadlineMs`.

#### ObservabilityDestination.health

```python
async def health(self) -> HealthReply
```

Liveness / readiness probe: credentials and reachability.

**Returns**

`HealthReply`

#### ObservabilityDestination.logs

```python
async def logs(self, batch: ObservabilityBatch) -> ObservabilityReply
```

Send one batch of log records (`signal = logs`).

**Args**

- `batch`: OTLP logs and their attempt.

**Returns**

`ObservabilityReply`

#### ObservabilityDestination.traces

```python
async def traces(self, batch: ObservabilityBatch) -> ObservabilityReply
```

Send one batch of spans (`signal = traces`).

**Args**

- `batch`: OTLP traces and their attempt.

**Returns**

`ObservabilityReply`

#### ObservabilityDestination.metrics

```python
async def metrics(self, batch: ObservabilityBatch) -> ObservabilityReply
```

Send one batch of metric data points (`signal = metrics`).

**Args**

- `batch`: OTLP metrics and their attempt.

**Returns**

`ObservabilityReply`

#### ObservabilityDestination.query

```python
async def query(self, request: ObservabilityQuery) -> ObservabilityQueryReply
```

Answer a read-only SQL query over what a local store keeps
(`[observability] store = true`); other destinations answer
`unsupported`.

**Args**

- `request`: The SQL and the time range it reads.

**Returns**

`ObservabilityQueryReply`

#### ObservabilityDestination.hot_rows

```python
async def hot_rows(self, request: ObservabilityHotRequest) -> ObservabilityHotReply
```

Hand over the rows a local store holds in memory, for a query another
node's store runs: the host asks every other live replica of the
store, so the last minutes from every node show at once. A store
whose rows do not fit `maxBytes` writes them to its files instead and
answers `pagedOut`; other destinations answer `unsupported`.

**Args**

- `request`: The tables and the time range.

**Returns**

`ObservabilityHotReply`

#### ObservabilityDestination.data_points

```python
async def data_points(self, batch: ObservabilityBatch) -> ObservabilityReply
```

Keep one batch of plugins' custom data points as written
(`signal = dataPoints`), for a local store: the body is an OTLP logs
request in which every log record is one point, an event named
`bookclerk.data_point`. Other destinations answer `unsupported`.

**Args**

- `batch`: The points and their attempt.

**Returns**

`ObservabilityReply`

#### ObservabilityDestination.tail

```python
async def tail(self, batch: ObservabilityBatch) -> ObservabilityReply
```

Receive one batch of finished units of work (`signal = tail`), for a
tail consumer the settings' `tail_consumers` name: the body is a JSON
array of tail items, each one web request, job, event delivery,
scheduled pass or plugin call with the logs and exceptions recorded
while it ran, already redacted. Other destinations answer
`unsupported`.

**Args**

- `batch`: The tail items and their attempt.

**Returns**

`ObservabilityReply`

### Webhooks

```python
class Webhooks(Protocol)
```

Host-served inbound webhooks, granted through `Bindings.webhooks`.

The host serves each `[[webhooks]]` row at a secret URL under the
library's public origin, checks every request against the row's body cap,
rate limit and signature rule, stores it and answers at once. The guest
takes stored deliveries with `pull` and settles them with `ack`, in the
manner of a Cloudflare Queues HTTP pull consumer: a pulled delivery stays
leased until acknowledged, retried, or its visibility timeout ends.

#### Webhooks.url

```python
async def url(self, name: str) -> WebhookUrlReply
```

The URL an outside service should call for one webhook.

**Args**

- `name`: `[[webhooks]]` name.

**Returns**

`WebhookUrlReply`

#### Webhooks.pull

```python
async def pull(self, request: WebhookPullRequest) -> WebhookPullReply
```

Lease up to `batchSize` stored deliveries, oldest first.

**Args**

- `request`: Webhook, batch size, visibility timeout.

**Returns**

`WebhookPullReply`

#### Webhooks.ack

```python
async def ack(self, request: WebhookAckRequest) -> EmptyReply
```

Acknowledge finished deliveries and offer retried ones again at once.

**Args**

- `request`: Webhook and lease ids.

**Returns**

`EmptyReply`

### WebhookHandler

```python
class WebhookHandler(Protocol)
```

Guest handler for inbound webhooks (`Entrypoints.webhookHandler`).

#### WebhookHandler.delivered

```python
async def delivered(self, event: WebhookDelivered) -> EmptyReply
```

The host stored deliveries for one webhook; the guest pulls them.

**Args**

- `event`: Webhook and how many wait.

**Returns**

`EmptyReply`

#### WebhookHandler.respond

```python
async def respond(self, request: WebhookRequest) -> WebhookRespondReply
```

Answer one request to a webhook whose row sets `respond`. The host has
checked the request's size, rate and signature, holds the caller's
connection open and sends back what the guest returns; it does not store
the request, so nothing is offered again when this fails.

**Args**

- `request`: The request, and when the host stops waiting.

**Returns**

`WebhookRespondReply`

### ContentSource

```python
class ContentSource(Protocol)
```

Storefront content source (not byte Source). Every method takes and
returns typed structs from the "Typed method payloads" section.

#### ContentSource.login

```python
async def login(self, params: LoginParams) -> LoginReply
```

Connect an account (password or one-shot OAuth).

**Args**

- `params`: Credentials, marketplace, callback wiring.

**Returns**

`LoginReply`

#### ContentSource.scan

```python
async def scan(self, params: ScanParams) -> ScanReply
```

One page of one account's library scan pass (see `ScanPage`).

**Args**

- `params`: Account, cursor, sync token, credential.

**Returns**

`ScanReply`

#### ContentSource.fetch_title

```python
async def fetch_title(self, params: FetchTitleParams) -> FetchTitleReply
```

Download and decrypt one title, streaming each file to the host.

**Args**

- `params`: Title, credentials, and fetch options.

**Returns**

`FetchTitleReply`

#### ContentSource.list_accounts

```python
async def list_accounts(self) -> SourceAccountsReply
```

Enumerate accounts the guest knows about.

**Returns**

`SourceAccountsReply`

#### ContentSource.login_start

```python
async def login_start(self, params: LoginParams) -> LoginStartReply
```

Begin an interactive OAuth login; returns a session id.

**Args**

- `params`: Same shape as `login`; host fills callback IPC.

**Returns**

`LoginStartReply`

#### ContentSource.login_complete

```python
async def login_complete(self, params: LoginCompleteParams) -> LoginReply
```

Finish an interactive OAuth login started by `loginStart`.

**Args**

- `params`: Session id from `loginStart`.

**Returns**

`LoginReply`

#### ContentSource.search_catalog

```python
async def search_catalog(self, params: SearchCatalogParams) -> CatalogHitsReply
```

Free-text storefront catalog search.

**Args**

- `params`: Query, region, paging, sort, facet.

**Returns**

`CatalogHitsReply`

#### ContentSource.expand_candidates

```python
async def expand_candidates(self, params: ExpandCandidatesParams) -> CatalogHitsReply
```

Related-title expansion from a seed title.

**Args**

- `params`: Seed identity fields and limit.

**Returns**

`CatalogHitsReply`

#### ContentSource.purchase_hint

```python
async def purchase_hint(self, params: PurchaseHintParams) -> PurchaseHintReply
```

Purchase link / price hint for one title.

**Args**

- `params`: Identity fields and price flag.

**Returns**

`PurchaseHintReply`

#### ContentSource.list_deals

```python
async def list_deals(self, params: ListDealsParams) -> CatalogHitsReply
```

Current storefront deals.

**Args**

- `params`: Optional result cap.

**Returns**

`CatalogHitsReply`

#### ContentSource.health

```python
async def health(self) -> HealthReply
```

Liveness / readiness probe.

**Returns**

`HealthReply`

#### ContentSource.diagnose

```python
async def diagnose(self) -> DiagnoseReply
```

Human-readable diagnostic lines.

**Returns**

`DiagnoseReply`

#### ContentSource.catalog_detail

```python
async def catalog_detail(self, params: CatalogDetailParams) -> CatalogDetailReply
```

Full catalog record for one product.

**Args**

- `params`: Product id and optional ISBN.

**Returns**

`CatalogDetailReply`

#### ContentSource.revoke_account

```python
async def revoke_account(self, params: RevokeAccountParams) -> EmptyReply
```

Undo store-side state for one account before the host deletes its
stored credentials (for example, deregister the device registered at
login). Best effort: the host revokes the account whatever this returns.

**Args**

- `params`: Account id and its stored credentials.

**Returns**

`EmptyReply`

#### ContentSource.purchase_hints

```python
async def purchase_hints(self, params: PurchaseHintsParams) -> PurchaseHintsReply
```

Purchase links / price hints for several titles in one call, so a guest
whose backend prices many products per request makes one request for a
page of cards. A guest that cannot batch answers each query as
`purchaseHint` would, and marks the ones it had no time for
`incomplete`.

**Args**

- `params`: The titles to price, in order.

**Returns**

`PurchaseHintsReply`

#### ContentSource.quality_offers

```python
async def quality_offers(self, params: QualityOffersParams) -> QualityOffersReply
```

The audio quality one account would download for each of several
titles today, so the host can tell when a better file than the one it
holds is on offer. Asked only of guests that declare
`CatalogCapabilities.qualityOffers`; it must not license or download.

**Args**

- `params`: Account, credentials, and title ids.

**Returns**

`QualityOffersReply`

#### ContentSource.refresh_credentials

```python
async def refresh_credentials(
    self,
    params: RefreshCredentialsParams,
) -> RefreshCredentialsReply
```

Refresh one account's sign-in now when its access token expires within
`refreshWithinMs`, and say until when it is good. The install that keeps
a single-keeper account calls this ahead of expiry, so the libraries it
shares the account with get the new sign-in before the old one lapses.
It must not download or license. The SDK default answers `unsupported`.

**Args**

- `params`: Account, credentials, and window.

**Returns**

`RefreshCredentialsReply`

#### ContentSource.login_request

```python
async def login_request(self, params: SignInRequest) -> SignInResponseReply
```

Answer one browser request of a sign-in started by `loginStart`. The
host serves `LoginParams.signIn.path` on the library's own origin and
hands every request under it here, in the manner of a Workers `fetch`
handler; the guest answers with the page, a redirect, or the "you can
close this tab" page once it holds what `loginComplete` needs. The SDK
default answers `unsupported`.

**Args**

- `params`: Session id plus the browser request.

**Returns**

`SignInResponseReply`

#### ContentSource.list_series

```python
async def list_series(self, params: ListSeriesParams) -> EntityListingReply
```

Every book of one series the store lists, by the store's own series id
(`SeriesEntry.storeSeriesId`), with the series' own text. Asked only of a
store that declares `CatalogCapabilities.seriesListing`; the SDK default
answers `unsupported`.

**Args**

- `params`: Store series id, name hint, region, page.

**Returns**

`EntityListingReply`

#### ContentSource.list_contributor

```python
async def list_contributor(self, params: ListContributorParams) -> EntityListingReply
```

The books the store lists for one contributor, by the store's own id for
them (`Credit.storeContributorId`), with the store's biography and photo.
Asked only of a store that declares
`CatalogCapabilities.contributorListing`; the SDK default answers
`unsupported`.

**Args**

- `params`: Store contributor id, hints, page.

**Returns**

`EntityListingReply`

#### ContentSource.list_feeds

```python
async def list_feeds(self) -> FeedListReply
```

The feeds this install offers, given its settings: each one a ranked
list of books the host shows as a Discover shelf. Asked only of a store
that declares `CatalogCapabilities.feeds`; the SDK default answers
`unsupported`.

**Returns**

`FeedListReply`

#### ContentSource.read_feed

```python
async def read_feed(self, params: ReadFeedParams) -> FeedPageReply
```

One page of one feed, in list order. Asked only of a store that
declares `CatalogCapabilities.feeds`, for a `feedId` its `listFeeds`
named; the SDK default answers `unsupported`.

**Args**

- `params`: Feed id, region, cursor and page size.

**Returns**

`FeedPageReply`

#### ContentSource.read_personal_state

```python
async def read_personal_state(
    self,
    params: ReadPersonalStateParams,
) -> ReadPersonalStateReply
```

One account holder's own state on the store for some titles: listening
position, finished flag, ratings and review. Asked only of a store that
declares `CatalogCapabilities.personalReads`; the SDK default answers
`unsupported`. It must not download, license or change anything.

**Args**

- `params`: Account, credential, titles or delta token.

**Returns**

`ReadPersonalStateReply`

#### ContentSource.write_personal_state

```python
async def write_personal_state(
    self,
    params: WritePersonalStateParams,
) -> WritePersonalStateReply
```

Save one account holder's own state on the store: the host sends only
fields it merged as newer than the store's (`docs/adr/store-personal-state.md`).
Asked only of a store that declares `CatalogCapabilities.personalWrites`,
and only for the fields declared there; the SDK default answers
`unsupported`.

**Args**

- `params`: Account, credential, changes.

**Returns**

`WritePersonalStateReply`

#### ContentSource.list_wanted_titles

```python
async def list_wanted_titles(self, params: ListWantedTitlesParams) -> WantedTitlesReply
```

List the titles the account holder wants to read, a page at a time: the
host keeps the list and that patron's wishlist the same
(`docs/adr/store-personal-state.md`). Asked only of a store that
declares `CatalogCapabilities.wantedTitles`; the SDK default answers
`unsupported`.

**Args**

- `params`: Account, credential, page.

**Returns**

`WantedTitlesReply`

### RemoteLibrary

```python
class RemoteLibrary(Protocol)
```

`remoteLibrary` entrypoint: long-running remote-library lifecycle (start /
stop, library rescan, listening sync, external-user polling). Event delivery
is `EventConsumer`; credential verification is `Oidc`.

#### RemoteLibrary.health

```python
async def health(self) -> HealthReply
```

Liveness / readiness probe.

**Returns**

`HealthReply`

#### RemoteLibrary.start

```python
async def start(self) -> EmptyReply
```

Start background work after the host has granted bindings.

**Returns**

`EmptyReply`

#### RemoteLibrary.stop

```python
async def stop(self) -> EmptyReply
```

Stop background work; the host may drop the capability afterwards.

**Returns**

`EmptyReply`

#### RemoteLibrary.diagnose

```python
async def diagnose(self) -> DiagnoseReply
```

Human-readable diagnostic lines.

**Returns**

`DiagnoseReply`

#### RemoteLibrary.scan_library

```python
async def scan_library(self, params: ScanLibraryParams) -> EmptyReply
```

Re-sync the remote library.

**Args**

- `params`: Full-rescan flag.

**Returns**

`EmptyReply`

#### RemoteLibrary.sync_listening

```python
async def sync_listening(self) -> SyncListeningReply
```

Push / pull listening progress.

**Returns**

`SyncListeningReply`

#### RemoteLibrary.poll_events

```python
async def poll_events(self, params: EventPollParams) -> EventPollReply
```

External users the remote side observed and the host has not
acknowledged. Without `params.ackFollows` (hosts that predate
`ackEvents`) a returned user counts as delivered.

**Args**

- `params`: Whether the host acknowledges what it receives.

**Returns**

`EventPollReply`

#### RemoteLibrary.ack_events

```python
async def ack_events(self, params: EventAckParams) -> EmptyReply
```

Acknowledge users a `pollEvents` reply handed over: the host has passed
them on, so the guest stops returning them.

**Args**

- `params`: The acknowledged users.

**Returns**

`EmptyReply`

#### RemoteLibrary.listening_sessions

```python
async def listening_sessions(
    self,
    params: ListeningSessionsParams,
) -> ListeningSessionsReply
```

The listening sessions the remote library recorded, a page at a time,
for the hours on the Stats page. The host keeps the returned cursor and
sends it back, so each call hands over what is new or changed since. A
remote library that keeps no sessions leaves this out; the SDK default
answers `unsupported`.

**Args**

- `params`: Where the last page ended.

**Returns**

`ListeningSessionsReply`

### PluginCli

```python
class PluginCli(Protocol)
```

`cli` entrypoint: guest commands under `bookclerk plugins <id> <command>`.

#### PluginCli.describe

```python
async def describe(self) -> CliSchemaReply
```

Declared CLI surface.

**Returns**

`CliSchemaReply`

#### PluginCli.invoke

```python
async def invoke(self, params: CliInvokeParams) -> CliInvokeReply
```

Run one plugin CLI command.

**Args**

- `params`: Command name and argument values.

**Returns**

`CliInvokeReply`

### Oidc

```python
class Oidc(Protocol)
```

`oidc` entrypoint: relying-party client templates and credential
verification on behalf of the host authorization server.

#### Oidc.clients

```python
async def clients(self) -> OidcClientsReply
```

Plugin-provided OIDC AS client templates. Empty list when unused.

**Returns**

`OidcClientsReply`

#### Oidc.authenticate_user

```python
async def authenticate_user(self, params: AuthenticateUserParams) -> ExternalUserReply
```

Verify remote credentials on behalf of the host.

**Args**

- `params`: Username and password.

**Returns**

`ExternalUserReply`

### MetadataProvider

```python
class MetadataProvider(Protocol)
```

`metadata` entrypoint: bibliographic lookups against a public catalog
(OpenLibrary, Audnexus, ...). A provider describes what it finds as
edition records; the host decides identity and never trusts a record to
name an existing library row. Network access is limited to the domains the
manifest's `[capabilities.network]` declares.

#### MetadataProvider.health

```python
async def health(self) -> HealthReply
```

Liveness / readiness probe.

**Returns**

`HealthReply`

#### MetadataProvider.lookup

```python
async def lookup(self, params: MetadataLookupParams) -> MetadataRecordsReply
```

Records for the editions the given identifiers name.

**Args**

- `params`: Identifiers to resolve and a result cap.

**Returns**

`MetadataRecordsReply`

#### MetadataProvider.search

```python
async def search(self, params: MetadataSearchParams) -> MetadataRecordsReply
```

Records matching a title and, optionally, an author.

**Args**

- `params`: Title, author, language and a result cap.

**Returns**

`MetadataRecordsReply`

#### MetadataProvider.chapters

```python
async def chapters(self, params: MetadataChaptersParams) -> MetadataChaptersReply
```

Chapter layout of the edition the given identifiers name.

**Args**

- `params`: Identifiers of one edition.

**Returns**

`MetadataChaptersReply`

#### MetadataProvider.editions

```python
async def editions(self, params: MetadataEditionsParams) -> MetadataEditionsReply
```

For each asked identifier, the work it belongs to and that work's other
editions: the host uses it to place a print or ebook ISBN from a
bestseller list under a work and find the work's audio editions. A
provider that does not answer it keeps the default `unsupported`.

**Args**

- `params`: Identifiers to place and carriers wanted.

**Returns**

`MetadataEditionsReply`

#### MetadataProvider.passages

```python
async def passages(self, params: MetadataPassagesParams) -> MetadataPassagesReply
```

Free-licensed text about one work, such as an encyclopedia article's
plot summary, found by the work's identifiers and never by its title.
The host embeds the text into the work's narrative vector and keeps
the text with its source URL, revision and licence for its credit. A
provider that does not answer it keeps the default `unsupported`.

**Args**

- `params`: One work's identifiers and the languages wanted.

**Returns**

`MetadataPassagesReply`

#### MetadataProvider.person

```python
async def person(self, params: MetadataPersonParams) -> MetadataPersonReply
```

A biography and a picture of one author or narrator, found by the
person's own ids or through the works credited to them. A name alone
answers only where the source leaves one person it can be
(docs/adr/entity-identity.md). The host keeps each with its source and
licence for the credit line. A provider that does not answer it keeps
the default `unsupported`.

**Args**

- `params`: The person's name, roles, ids and works, and the languages wanted.

**Returns**

`MetadataPersonReply`

### MediaDownloader

```python
class MediaDownloader(Protocol)
```

`mediaDownload` entrypoint: downloads public media (cover images and
storefronts' audio samples) on the host's behalf, so the host itself never
makes an outbound request to a URL a plugin or a store supplied. The
downloader only transports bytes: the host sniffs, decodes and re-encodes
every body in its media worker before anything stores or serves it. Network access is limited to what the manifest's
`[capabilities.network]` declares.

#### MediaDownloader.health

```python
async def health(self) -> HealthReply
```

Liveness / readiness probe.

**Returns**

`HealthReply`

#### MediaDownloader.download_media

```python
async def download_media(
    self,
    params: MediaDownloadParams,
    sink: Destination,
) -> DownloadResultsReply
```

Fetches every URL concurrently and streams each body into `sink` under
its index in `params.urls` (`"0"`, `"1"`, ...). The reply says, per URL,
whether its body was stored.

**Args**

- `params`: URLs, media kind and the per-body byte cap.
- `sink`: Host-served store that accepts only those keys.

**Returns**

`DownloadResultsReply`

### MetadataFiles

```python
class MetadataFiles(Protocol)
```

`metadataFiles` entrypoint: reads and writes metadata files that sit next
to an edition's media (sidecars such as `metadata.json`, OPF, NFO or CUE),
one dialect per format. The plugin only converts bytes: the host reads the
file, chooses every path and writes the result, so a dialect plugin needs
no network or file grants. The manifest's `[metadata_files]` table names
each dialect, the file names it reads and the fields it carries, so the
host routes a file to a sleeping plugin without starting it.

#### MetadataFiles.health

```python
async def health(self) -> HealthReply
```

Liveness / readiness probe.

**Returns**

`HealthReply`

#### MetadataFiles.parse

```python
async def parse(self, params: MetadataFileParseParams) -> MetadataFileParseReply
```

What one metadata file says about its edition.

**Args**

- `params`: Dialect, file name and bytes.

**Returns**

`MetadataFileParseReply`

#### MetadataFiles.render

```python
async def render(self, params: MetadataFileRenderParams) -> MetadataFileRenderReply
```

The bytes of a metadata file with the given fields set to the record's
values and everything else kept from the existing file.

**Args**

- `params`: Dialect, record, fields and existing bytes.

**Returns**

`MetadataFileRenderReply`

### Notifier

```python
class Notifier(Protocol)
```

`notifier` entrypoint: delivers one host-rendered message to one
destination (an email address, a chat webhook, a push subscription). The
host decides what is worth a notification, who gets it and which instance
carries it; the plugin only sends. Each send is one claimed `notify.send`
job, so the host owns retries: a reply of `rate_limited`, `unavailable`,
`deadline_exceeded` or `cancelled` is retried (`rate_limited` honouring
`details.retryAfterMs`), any other error is a permanent failure for that
destination.

#### Notifier.health

```python
async def health(self) -> HealthReply
```

Liveness / readiness probe: credentials and reachability.

**Returns**

`HealthReply`

#### Notifier.send

```python
async def send(self, params: NotifySendParams) -> NotifySendReply
```

Deliver one message to one destination.

**Args**

- `params`: Message and destination.

**Returns**

`NotifySendReply`

#### Notifier.validate_destination

```python
async def validate_destination(self, params: NotifyValidateParams) -> NotifyValidateReply
```

Normalise and check a personal destination's address before the host
saves it.

**Args**

- `params`: Address document to check.

**Returns**

`NotifyValidateReply`

#### Notifier.check_deliverability

```python
async def check_deliverability(
    self,
    params: NotifyDeliverabilityParams,
) -> NotifyDeliverabilityReply
```

Operator's deliverability check: send a sample the way real messages go,
ask checker services how it scores, and merge their findings into
advice. Only plugins that declare `[notifier].deliverability_check`
implement it (others answer `unsupported`); it may run up to
`deliverabilityCheckDeadlineMs`.

**Args**

- `params`: Sample message to check.

**Returns**

`NotifyDeliverabilityReply`

### NotificationRaiser

```python
class NotificationRaiser(Protocol)
```

`NOTIFY` binding: raises a notification type the plugin declared in
`[[notifications.types]]`, and takes a notifier's delivery reports. The
host router applies the administrators' routing and each patron's
preferences; the raising plugin never learns where the notification went.

#### NotificationRaiser.raise_

```python
async def raise_(self, params: NotifyRaiseParams) -> NotifyRaiseReply
```

Raise one notification.

**Args**

- `params`: Declared type, fields and optional patron.

**Returns**

`NotifyRaiseReply`

#### NotificationRaiser.report

```python
async def report(self, params: NotifyReportParams) -> NotifyReportReply
```

Report what became of messages this instance sent, as its service told
it later (a signed webhook, a status poll). Only a notifier that declares
`[notifier].delivery_reports` may call it, only for the kinds it lists,
and only about its own instance's messages.

**Args**

- `params`: Reports, oldest first.

**Returns**

`NotifyReportReply`

### AiModels

```python
class AiModels(Protocol)
```

`ai` entrypoint: serves models. The plugin lists the models it serves,
each with one task, and runs one model on one input. The host routes
every call (its own and other plugins' through the `AI` binding) to the
deployed plugin that serves the named model; a model plugin never learns
who asked. Bulk work arrives as many `run` calls from a host job, each
within the per-call caps.

#### AiModels.health

```python
async def health(self) -> HealthReply
```

Liveness / readiness probe: model files present and loadable.

**Returns**

`HealthReply`

#### AiModels.models

```python
async def models(self) -> AiModelsReply
```

The models this plugin serves right now, under its current settings.

**Returns**

`AiModelsReply`

#### AiModels.run

```python
async def run(self, params: AiRunParams) -> AiRunReply
```

Run one model on one input.

**Args**

- `params`: Model name and the task's input.

**Returns**

`AiRunReply`

### AiRunner

```python
class AiRunner(Protocol)
```

`AI` binding: runs a model by name, as `env.AI.run(model, input)` does on
Cloudflare Workers. The host checks the caller's `[ai]` grant for the
model's task, applies the call's deadline and the caller's budget, and
forwards to the serving plugin's `AiModels.run`.

#### AiRunner.run

```python
async def run(self, params: AiRunParams) -> AiRunReply
```

Run one model on one input.

**Args**

- `params`: Model name or task alias, and the task's input.

**Returns**

`AiRunReply`

### Activity

```python
class Activity(Protocol)
```

`ACTIVITY` binding: looks up and changes what patrons do with books: wishes,
follows, progress, reading status, ratings and reviews. The host makes each
change as the patron would, within what that patron may see, and publishes
the event for it with this plugin as its origin. Each kind belongs to one
consent scope (`activity.wishlist`, `activity.follows`, `activity.progress`,
`activity.ratings`, `activity.reviews`); a call whose scope the operator did
not approve answers `forbidden`.

#### Activity.list

```python
async def list(self, params: ActivityQuery) -> ActivityListReply
```

Look up entries of one kind. Needs the kind's `:read` scope.

**Args**

- `params`: Kind, filters and page.

**Returns**

`ActivityListReply`

#### Activity.change

```python
async def change(self, params: ActivityEdit) -> ActivityChangeReply
```

Make one change for one patron. Needs the kind's `:write` scope. Safe to
repeat: a value already there answers `unchanged` and publishes nothing.

**Args**

- `params`: The patron and the change.

**Returns**

`ActivityChangeReply`

### Patrons

```python
class Patrons(Protocol)
```

`PATRONS` binding: the library's patrons, and links between them and accounts
elsewhere. A link is made only by the patron, who opens a one-time address,
signs in and confirms, so nobody can claim to be someone else.

#### Patrons.list

```python
async def list(self, params: PatronListParams) -> PatronListReply
```

The library's active patrons by name. Needs `patrons:read`.

**Args**

- `params`: Page.

**Returns**

`PatronListReply`

#### Patrons.link_url

```python
async def link_url(self, params: PatronLinkParams) -> PatronLinkUrlReply
```

A one-time address that links an outside account to the patron who opens
and confirms it. Needs `patrons:write`.

**Args**

- `params`: The outside account.

**Returns**

`PatronLinkUrlReply`

#### Patrons.linked

```python
async def linked(self, external_id: str) -> PatronLinkedReply
```

The patron this plugin's outside account is linked to, if any. Needs
`patrons:write`, as it answers only for this plugin's own links.

**Args**

- `external_id`: `PatronLinkParams.externalId` of the link.

**Returns**

`PatronLinkedReply`

#### Patrons.unlink

```python
async def unlink(self, external_id: str) -> EmptyReply
```

Remove this plugin's link of an outside account; removing one that does
not exist is not an error. Needs `patrons:write`.

**Args**

- `external_id`: `PatronLinkParams.externalId` of the link.

**Returns**

`EmptyReply`

#### Patrons.redeem_code

```python
async def redeem_code(self, params: RedeemCodeParams) -> RedeemCodeReply
```

Use up a link code someone made in the web app and typed elsewhere. A
patron's code links the outside account to that patron; a library's code
says that an Administrator wants the plugin connected there. A code that
was used, has expired or was made for another plugin is `not_found`.
Needs `patrons:write`.

**Args**

- `params`: The code, and who typed it.

**Returns**

`RedeemCodeReply`

### Library

```python
class Library(Protocol)
```

`LIBRARY` binding: looks up the books the library knows, how far their
downloads are, who has them, what their stored audio sounds like and what the
stores say about them, and asks for a download. Each part belongs to one
consent scope (`library.books`, `library.downloads`, `library.holdings`,
`library.fingerprints`, `library.listings`); a call whose scope the operator
did not approve answers `forbidden`.

#### Library.search

```python
async def search(self, params: BookSearch) -> BookPageReply
```

Find books by words, or walk all of them. Needs `library.books:read`.

**Args**

- `params`: Words, whose view, and page.

**Returns**

`BookPageReply`

#### Library.get

```python
async def get(self, params: BookLookup) -> LibraryBookReply
```

One book with its editions, series and people. Needs `library.books:read`.

**Args**

- `params`: The book, and whose view.

**Returns**

`LibraryBookReply`

#### Library.names

```python
async def names(self, params: NameQuery) -> NamePageReply
```

The series, authors or narrators of the library's books, by name. Their
ids are what `ActivityFollowRef` takes. Needs `library.books:read`.

**Args**

- `params`: Kind, whose view, and page.

**Returns**

`NamePageReply`

#### Library.downloads

```python
async def downloads(self, params: DownloadQuery) -> DownloadPageReply
```

How far the downloads of editions are. Needs `library.downloads:read`.

**Args**

- `params`: Filters and page.

**Returns**

`DownloadPageReply`

#### Library.request_download

```python
async def request_download(self, params: DownloadAsk) -> DownloadAskReply
```

Download a book an account of the library holds. Needs
`library.downloads:write`. Safe to repeat: a book already downloaded or
waiting answers `unchanged`.

**Args**

- `params`: The book, and for whom.

**Returns**

`DownloadAskReply`

#### Library.holdings

```python
async def holdings(self, params: HoldingQuery) -> HoldingPageReply
```

Who has which editions. Needs `library.holdings:read`.

**Args**

- `params`: Filters and page.

**Returns**

`HoldingPageReply`

#### Library.fingerprints

```python
async def fingerprints(self, params: FingerprintQuery) -> FingerprintPageReply
```

The audio fingerprints of the copies the library stores, copy by copy.
Needs `library.fingerprints:read`.

**Args**

- `params`: The page.

**Returns**

`FingerprintPageReply`

#### Library.fingerprint

```python
async def fingerprint(self, params: FingerprintRead) -> FingerprintBytesReply
```

One fingerprint's bytes, a stretch at a time. Needs
`library.fingerprints:read`.

**Args**

- `params`: Which one, and from where.

**Returns**

`FingerprintBytesReply`

#### Library.listings

```python
async def listings(self, params: ListingQuery) -> ListingPageReply
```

What the stores say about the editions the library's store accounts hold,
store by store. Needs `library.listings:read`.

**Args**

- `params`: The page.

**Returns**

`ListingPageReply`

### Discover

```python
class Discover(Protocol)
```

`DISCOVER` binding: books in the stores the library is connected to, and
what the library recommends to a patron. Only `matches` answers prices, and
only to a patron who may see them.

#### Discover.search

```python
async def search(self, params: StoreSearch) -> StoreBookPageReply
```

Search the stores. Needs `discover.search:read`.

**Args**

- `params`: Words, whose view, and page.

**Returns**

`StoreBookPageReply`

#### Discover.shelves

```python
async def shelves(self, patron_id: str) -> ShelfListReply
```

The shelves recommended to a patron, without their books. Needs
`discover.shelves:read`.

**Args**

- `patron_id`: Whose shelves.

**Returns**

`ShelfListReply`

#### Discover.shelf

```python
async def shelf(self, params: ShelfQuery) -> StoreBookPageReply
```

The books on one shelf. Needs `discover.shelves:read`.

**Args**

- `params`: The shelf and the page.

**Returns**

`StoreBookPageReply`

#### Discover.matches

```python
async def matches(self, params: MatchQuery) -> BookMatchesReply
```

How well books from anywhere, such as a catalog, go with a patron's taste,
and whether they have them. Needs `discover.matches:read`.

**Args**

- `params`: Whose taste, and the books.

**Returns**

`BookMatchesReply`

### EventConsumerSpec

```python
class EventConsumerSpec(TypedDict)
```

One declared event consumer: a `[[events.consumers]]` row the default
entrypoint's `event(batch)` handler accepts.

**Attributes**

- `eventType`: Versioned event type (snake_case, e.g. `book_acquired`).
- `schemaVersions`: Schema versions the guest can consume; never empty.
- `supportsSuspend`: Whether `EventResult.suspended` is supported for this type.

### PluginCapabilities

```python
class PluginCapabilities(TypedDict)
```

Typed capability declaration returned by `describe()`. The host compares
it with `plugin.toml` and the operator grant; widening is rejected at spawn.

**Attributes**

- `entrypoints`: Named entrypoints the guest exports.
- `consumes`: Event types the default entrypoint consumes (`event(batch)` trigger).
- `produces`: Event types the guest may publish through its `EVENTS` binding.
- `jobs`: Command types the default entrypoint runs (`job(controller)` trigger).
- `databases`: Plugin-owned database binding names (`[[databases]]`).
- `bindings`: Other named bindings the guest expects on `env` (`CONFIG`, `SECRETS`, `WORK_FS`, `OAUTH`, `KV`, `EVENTS`, `[[queues.producers]]` names, ...).
- `queueConsumers`: Queues the default entrypoint consumes (`queue(batch)` trigger).
- `queueProducers`: Queues the guest may send to through its `[[queues.producers]]` bindings.
- `crons`: Five-field UTC cron schedules the default entrypoint handles (`scheduled(controller)` trigger, `[triggers] crons`), normalized to single spaces.
- `sockets`: True when the guest declared `[sockets]`: it receives the host-brokered `Sockets` binding and may export a `SocketHandler` for pushed messages.
- `webhooks`: True when the guest declared `[[webhooks]]`: it receives the host- served `Webhooks` binding and may export a `WebhookHandler` the host wakes when it stores deliveries.

### CatalogCapabilities

```python
class CatalogCapabilities(TypedDict)
```

Catalog behaviours a storefront declares in `describe()`. Catalog search
reads them instead of special-casing plugin ids; every flag defaults to
false, so a guest that says nothing keeps the plain behaviour.

**Attributes**

- `detailByIsbn`: True when `catalogDetail` resolves a bare ISBN (sent in both `productId` and `isbn`) to a full bibliographic record. Catalog search then asks this store to fill description, narrators, runtime and genres on lean result rows from any store that carry an ISBN.
- `priceByIsbn`: True when `purchaseHint` / `purchaseHints` price a query by its exact ISBN (`lookup = isbn`): the answer is the store's listing of that ISBN or not found, never a title match. The host then prices a card at this store by the ISBNs of the card's recording before searching by title.
- `priceByAsin`: True when `purchaseHint` / `purchaseHints` price a query by its exact ASIN (`lookup = asin`), as `priceByIsbn` does for ISBNs.
- `detailByProductId`: True when `catalogDetail` resolves this store's own `productId` (an id its search, expand or deals hits gave) to a full bibliographic record. Catalog search then asks this store to fill lean result rows it listed itself, and a book's page asks it for the editions it listed. A store that leaves it false is never woken for a detail lookup by product id.
- `qualityOffers`: True when `qualityOffers` answers which audio quality an account would download for a title. The host's quality-upgrade check asks only stores that declare it.
- `seriesListing`: True when `listSeries` answers the books of a series by the store's own series id. The host fills series from this store's ids only when set.
- `contributorListing`: True when `listContributor` answers the books of a contributor by the store's own contributor id. The host fills people from this store's ids only when set.
- `relatedListing`: True when `expandCandidates`, sent a seed that names only one of this store's own product ids (its `source` and `productId`, with no title, people or series), answers that product's related list as the store shows it ("listeners also enjoyed", "you might also like") and nothing else. The host's catalog fill asks only stores that declare it for the related lists of the books the library holds or wishes for.
- `feeds`: True when `listFeeds` and `readFeed` answer: the store offers ranked lists of books (bestsellers, deals, editors' picks) that the host shows as Discover shelves. The host asks only stores that declare it.
- `personalReads`: The parts of a patron's own state on this store (listening position, finished flag, ratings, review) that `readPersonalState` answers. All false (the default) means the host never asks.
- `personalWrites`: The parts of a patron's own state `writePersonalState` saves on the store. All false (the default) means the host never sends changes.
- `personalMatch`: How the host names the titles it asks about: by the product ids the account's scan listed (the default), or, for a store that keeps a patron's shelves without selling them, by the identifiers of the patron's titles in the library (`ReadPersonalStateParams.titles`).
- `ratingScale`: The scale the store rates on. The host keeps a patron's own rating in half stars and converts at the boundary (`docs/adr/store-personal- state.md`). The default is whole stars.
- `wantedTitles`: True when `listWantedTitles` answers: the store keeps a list of titles the account holder wants to read. The host asks only stores that declare it. When the store is matched by product id and also reads and writes `readingStatus`, that status says only whether a title is on the list: the host asks for it by `ReadPersonalStateParams.titles` to send the patron's wishes, and not for the titles the account holds.
- `openTitles`: True when every title the store lists is free to download and needs no sign-in (public-domain recordings, a publisher's giveaways): the host calls `fetchTitle` for it with empty `credentials`. The host lets a patron add such a title to the library straight from its catalog record (`catalogDetail`, so `detailByProductId` must be true too), and keeps it under an account of its own making that holds no sign-in. Only valid with `portalAuthMode = none`; the store then counts as one that sells, so its titles are listed, priced (`priceCents = 0`) and shown on its feeds' shelves like any store's.
- `storeRecords`: True when `fetchTitle` answers `FetchOptions.recordsOnly`: the store's own records of a title (`catalogRecord`, `annotations`) without its audio. The host then takes the audio from a copy it can reach and asks the store only for the records. A store that leaves it false is never sent `recordsOnly`.

### RatingScale

```python
class RatingScale(TypedDict)
```

The scale a store rates titles on.

**Attributes**

- `kind`: The kind of scale.
- `steps`: The scale's top step for `points` (2 to 100) and `thumbs` (2 or 3); ignored for stars.
- `dimensions`: True when the store rates the performance and the story apart from the overall rating (`PersonalStateEntry.ratingPerformance` and `ratingStory`, whole stars; Audible). Only a `wholeStars` scale may declare it. False (the default) means the store keeps one overall rating, and the host keeps Bookclerk's performance and story ratings whatever the store answers.

### PersonalTitleRef

```python
class PersonalTitleRef(TypedDict)
```

One title the host asks a store about by its identifiers
(`PersonalMatch.identifiers`, or a wish on a store with
`CatalogCapabilities.wantedTitles`).

**Attributes**

- `productId`: The host's key for the title (its work id); entries answer with it as `PersonalStateEntry.productId`.
- `identifiers`: The title's identifiers in the library (ISBN, ASIN, the store's own schemes); at most `maxPersonalTitleIdentifiers`.
- `storeRef`: The store's own reference for the title, as an earlier entry's `storeRef` gave it; empty before the store first matched it.

### Brand

```python
class Brand(TypedDict)
```

Portal brand crossing the RPC boundary. Distinct from `plugin.toml`
`logo`: `iconUrl` is the live URL or data URI the SPA renders.

**Attributes**

- `id`: Brand id (often matches the plugin id); empty means "no brand".
- `name`: Display name shown next to the brand swatch.
- `bg`: Background CSS color (hex or named).
- `fg`: Foreground CSS color for text on `bg`.
- `accent`: Accent CSS color for highlights / CTAs.
- `iconUrl`: Icon URL or data URI for the portal. Omitted when absent (wire zero value).

### ConfigOption

```python
class ConfigOption(TypedDict)
```

One discoverable config option group advertised for sources.

**Attributes**

- `key`: Config key under the plugin's `config.toml` table.
- `label`: Operator-facing label for the option group.
- `values`: Allowed selectable values for this key.

### ConfigOptionValue

```python
class ConfigOptionValue(TypedDict)
```

One selectable value under a `ConfigOption`.

**Attributes**

- `id`: Value written to config when selected.
- `label`: Operator-facing label for this value.

### CliSchema

```python
class CliSchema(TypedDict)
```

Declared plugin CLI surface (`PluginCli.describe` / `describe().cli`).

**Attributes**

- `commands`: Commands exposed as `bookclerk plugins <id> <command> ...`.

### CliCommandSpec

```python
class CliCommandSpec(TypedDict)
```

One plugin CLI command under `CliSchema`.

**Attributes**

- `name`: Command verb after the plugin id (for example "ping").
- `about`: Short help text for `--help`. Omitted when absent (wire zero value).
- `args`: Argument / flag specs for this command.

### CliArgSpec

```python
class CliArgSpec(TypedDict)
```

One CLI argument or flag under a `CliCommandSpec`.

**Attributes**

- `name`: Internal arg name used as `CliArg.name` on invoke.
- `long`: Long flag without leading dashes (e.g. "message" -> `--message`). Omitted when absent (wire zero value).
- `short`: Short flag character (e.g. "m" -> `-m`). Omitted when absent (wire zero value).
- `kind`: Parsed value kind.
- `required`: When true, the host rejects invoke if the arg is missing.
- `default`: Default string form when the operator omits the arg. Omitted when absent (wire zero value).
- `about`: Help text for this arg. Omitted when absent (wire zero value).
- `positional`: When true, the arg is positional rather than a flagged option.

### CliArg

```python
class CliArg(TypedDict)
```

One named argument value passed to `PluginCli.invoke`.

**Attributes**

- `name`: Arg name matching a `CliArgSpec.name`.
- `value`: String form of the value (the guest parses per `CliArgSpec.kind`).

### CliInvokeParams

```python
class CliInvokeParams(TypedDict)
```

Params of `PluginCli.invoke`.

**Attributes**

- `command`: Command name matching a `CliCommandSpec.name`.
- `args`: Named argument values.

### CliInvokeResult

```python
class CliInvokeResult(TypedDict)
```

Result of `PluginCli.invoke`.

**Attributes**

- `exitCode`: Process-style exit code (0 = success).
- `stdout`: Captured standard output text.
- `stderr`: Captured standard error text.
- `payload`: Structured payload for machine consumers; empty `mediaType` when absent.

### CliSchemaReplyOk

```python
class CliSchemaReplyOk(TypedDict)
```

`CliSchemaReply` member `ok`.

Success: declared CLI surface.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: declared CLI surface.

### CliSchemaReplyErr

```python
class CliSchemaReplyErr(TypedDict)
```

`CliSchemaReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### CliInvokeReplyOk

```python
class CliInvokeReplyOk(TypedDict)
```

`CliInvokeReply` member `ok`.

Success: command output.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: command output.

### CliInvokeReplyErr

```python
class CliInvokeReplyErr(TypedDict)
```

`CliInvokeReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### DatabaseAdapterConfig

```python
class DatabaseAdapterConfig(TypedDict)
```

Author-facing database adapter configuration carried in
`DatabaseContext.adapter`. This is the generic bootstrap mechanism for
third-party adapters: the operator's granted `[database.<id>]` table plus
the scoped writable data dir. First-party host-managed adapters receive
host-private connect params in `DatabaseContext.config` instead.

**Attributes**

- `pluginDataDir`: Scoped writable directory for this plugin (`.../plugins/<id>/data`).
- `settings`: Granted plugin settings (operator `[database.<id>]` table) as `application/json`; `{}` when the operator configured nothing.
- `binding`: Named plugin database binding this open serves; empty for the primary library open. Adapters advertising `DbCapabilities.pluginDatabases` must serve each binding from its own isolated database. Omitted when absent (wire zero value).
- `instanceId`: Host-issued opaque instance id for this (owner plugin, binding) pair. Collision-resistant and stable across re-opens. Empty for the primary library open. Third-party adapters must key isolated databases on this value rather than `binding` alone (two plugins may both declare `DB`). Omitted when absent (wire zero value).
- `openExisting`: When true, open an existing binding unit and do not provision a missing one (read-only backup capture). False lets the adapter create the unit.

### DiagnoseResult

```python
class DiagnoseResult(TypedDict)
```

Operator-facing diagnostic lines printed by `bookclerk plugins diagnose`.

**Attributes**

- `lines`: Human-readable probe lines.

### DiagnoseReplyOk

```python
class DiagnoseReplyOk(TypedDict)
```

`DiagnoseReply` member `ok`.

Success: diagnostic lines.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: diagnostic lines.

### DiagnoseReplyErr

```python
class DiagnoseReplyErr(TypedDict)
```

`DiagnoseReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### SourceAccount

```python
class SourceAccount(TypedDict)
```

Source account metadata returned from login and stored by the host.

**Attributes**

- `accountId`: Stable account id within this source plugin.
- `source`: Source plugin id (the host forces this to the guest's install id).
- `marketplace`: Storefront marketplace / region code (for example `us`, `uk`).
- `label`: Operator-facing label. Omitted when absent (wire zero value).
- `scanEnabled`: When true, bare / scheduled scans include this account. Explicit CLI `--account` bypasses this flag.

### LoginParams

```python
class LoginParams(TypedDict)
```

Params of `ContentSource.login` and `ContentSource.loginStart`. Password
sources fill email/password; OAuth sources use callback / external fields.
There is no files-dir root or library DB path -- only `pluginDataDir`.

**Attributes**

- `pluginDataDir`: Scoped writable directory for this plugin only (`.../plugins/<id>/data`).
- `marketplace`: Marketplace / locale for the storefront; empty means the guest default.
- `label`: Operator label stored on the account row. Omitted when absent (wire zero value).
- `email`: Account email / username for password logins; empty for pure OAuth. Omitted when absent (wire zero value).
- `password`: Account password for password logins; never logged; empty for OAuth. Omitted when absent (wire zero value).
- `force`: When true, overwrite an existing sealed credential for this account.
- `callbackBind`: Unused: hosts leave it empty since browser sign-in moved to `signIn`, and guests ignore it. Kept so the ordinals stay append-only. Omitted when absent (wire zero value).
- `callbackIpc`: Unused: hosts leave it empty since browser sign-in moved to `signIn`, and guests ignore it. Kept so the ordinals stay append-only. Omitted when absent (wire zero value).
- `callbackPublicBase`: Unused: hosts leave it empty since browser sign-in moved to `signIn`, and guests ignore it. Kept so the ordinals stay append-only. Omitted when absent (wire zero value).
- `external`: When true, the operator pastes the store's redirect URL back instead of the host serving the sign-in.
- `responseUrl`: Pre-supplied OAuth redirect URL (paste flow). Omitted when absent (wire zero value).
- `showQr`: Prefer QR output when the guest supports it.
- `timeoutSecs`: Seconds a browser sign-in may take to complete; guest default when 0. Omitted when absent (wire zero value).
- `extra`: Store-specific knobs as `application/json`; guests may ignore unknowns.
- `signIn`: Where the host serves this browser sign-in, on `loginStart` only. Its `path` is empty on `login`, and on a `loginStart` from a host that cannot serve one: the guest then fails with `unsupported` or falls back to `external`.

### SignInOffer

```python
class SignInOffer(TypedDict)
```

The host's offer for one browser sign-in (`LoginParams.signIn`).

The host serves `path` on the library's own origin, the one the person's
browser already reaches it at (a domain name, a local address, a branch,
the hosted demo), and forwards every request under it to the guest's
`ContentSource.loginRequest`. The guest needs no listener of its own. It
answers `loginStart` with a URL under `path` to serve its own pages (a
sign-in proxy), or with the provider's page when the provider redirects
back to `origin` + `path`.

**Attributes**

- `path`: Path prefix on the library's origin, such as `/api/portal/sign- in/3f9c...`: starts with `/`, no trailing slash, at most `maxSignInPathBytes`. Its last segment is a host-chosen token of 128 random bits, the only thing that admits a request, so the guest must not show it to anyone but the person signing in.
- `origin`: The library's public origin (`https://books.example.com`), no path or trailing slash, when the operator pinned one; empty otherwise. A guest whose provider needs an absolute redirect URL refuses with `unsupported` when it is empty. Omitted when absent (wire zero value).

### SignInRequest

```python
class SignInRequest(TypedDict)
```

One browser request under `SignInOffer.path`, for
`ContentSource.loginRequest`.

**Attributes**

- `sessionId`: Session id `loginStart` returned.
- `method`: Request method, an HTTP token (`GET`, `POST`, ...).
- `target`: Path and query in origin form, starting with `SignInOffer.path`, at most `maxSignInTargetBytes`.
- `headers`: Request header fields in order, at most `maxSignInHeaders` and `maxSignInHeaderBytes`. The host removes `cookie`, `authorization`, `host`, hop-by-hop and forwarding fields: the library's own sign-in never reaches the guest.
- `body`: Request body, at most `maxSignInRequestBodyBytes`; empty when none.

### SignInResponse

```python
class SignInResponse(TypedDict)
```

The guest's answer to one `SignInRequest`.

**Attributes**

- `status`: HTTP status code, 200 to 599 and never `101`.
- `headers`: Response header fields, at most `maxSignInHeaders` and `maxSignInHeaderBytes`. The host keeps only `content-type`, `location` (a path under `SignInOffer.path`, or an absolute `https://` URL) and `cache- control`, and sets its own security headers: the page runs in a sandbox with no access to the library's origin, and sets no cookies.
- `body`: Response body, at most `maxSignInResponseBodyBytes`.
- `finished`: True when this answer ends the browser's part: the guest holds what `loginComplete` needs. The host then serves its own finish page in place of `headers` and `body`, so a person who came from a Bookclerk app finds the way back to it. A guest still sends its "you can close this tab" page, for hosts that do not know this field.
- `form`: A form for the host to show in place of `headers` and `body`: empty, or one entry. Password managers refuse to fill a sandboxed page, so a guest that asks for a store's user name and password itself describes the form here and the library writes the page, outside the sandbox. A guest still sends the form as a page in `body`, for hosts that do not know this field. An answer whose form breaks a rule below is refused with `502`.

### SignInForm

```python
class SignInForm(TypedDict)
```

A sign-in form the host writes for the guest (`SignInResponse.form`).
Every text is plain text of at most `maxSignInFormTextBytes`, never HTML.

**Attributes**

- `action`: Where the form posts, as `application/x-www-form-urlencoded`: a path under `SignInOffer.path`.
- `note`: What the form asks for, shown above the fields. Omitted when absent (wire zero value).
- `error`: What went wrong, shown first and announced to screen readers: the store's own error, for example. Omitted when absent (wire zero value).
- `fields`: The fields in order, 1 to `maxSignInFormFields`, each with its own name.
- `submitLabel`: Label of the button that sends the form.
- `otherLabel`: Label of a second button that sends the form without checking that its fields are filled in, to sign in another way. It adds `other=1`. Omitted when absent (wire zero value).

### SignInField

```python
class SignInField(TypedDict)
```

One field of a `SignInForm`.

**Attributes**

- `name`: Form field name: ASCII letters, digits and `_`, and not `other`.
- `label`: Visible label.
- `kind`: What the field holds.
- `value`: What the field starts with, or the chosen option's `value`. Must be empty for `password`. Omitted when absent (wire zero value).
- `options`: The choices of a `choice` field, 1 to `maxSignInFieldOptions`; empty for every other kind.

### SignInFieldOption

```python
class SignInFieldOption(TypedDict)
```

One choice of a `SignInField`.

**Attributes**

- `value`: The value the form sends.
- `label`: What the person reads.

### SignInResponseReplyOk

```python
class SignInResponseReplyOk(TypedDict)
```

`SignInResponseReply` member `ok`.

Success: the answer to serve (any HTTP status).

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the answer to serve (any HTTP status).

### SignInResponseReplyErr

```python
class SignInResponseReplyErr(TypedDict)
```

`SignInResponseReply` member `err`.

Typed failure; the host answers `502`. `code` is a `PluginErrorCode`
wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; the host answers `502`. `code` is a `PluginErrorCode` wire string.

### LoginResult

```python
class LoginResult(TypedDict)
```

Result of `ContentSource.login` / `loginComplete`: account metadata plus
opaque credentials for the host to seal into `encrypted_secrets`
(`provider = plugin id`). Guests never write secrets into the library DB.

**Attributes**

- `account`: Account row fields for the host to upsert.
- `credentials`: Opaque credential blob the host seals; empty when login only refreshed metadata. Guests choose the encoding (typically JSON bytes). Omitted when absent (wire zero value).

### LoginStartResult

```python
class LoginStartResult(TypedDict)
```

Result of `ContentSource.loginStart` (interactive OAuth). The person
opens `url`; the host forwards each request under `LoginParams.signIn.path`
to `loginRequest` with `sessionId`, and `loginComplete` later uses it too.

**Attributes**

- `sessionId`: Opaque session id for `loginRequest` and `loginComplete`.
- `url`: Browser URL the person should open: a path under `LoginParams.signIn.path` (the host serves it on the library's origin), or an absolute `https://` URL of the provider's own page.

### LoginCompleteParams

```python
class LoginCompleteParams(TypedDict)
```

Params of `ContentSource.loginComplete`.

**Attributes**

- `sessionId`: Session id previously returned by `loginStart`.

### LoginReplyOk

```python
class LoginReplyOk(TypedDict)
```

`LoginReply` member `ok`.

Success: account plus credentials to seal.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: account plus credentials to seal.

### LoginReplyErr

```python
class LoginReplyErr(TypedDict)
```

`LoginReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### LoginStartReplyOk

```python
class LoginStartReplyOk(TypedDict)
```

`LoginStartReply` member `ok`.

Success: session id and browser URL.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: session id and browser URL.

### LoginStartReplyErr

```python
class LoginStartReplyErr(TypedDict)
```

`LoginStartReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### AccountCredential

```python
class AccountCredential(TypedDict)
```

Host-sealed credentials for one account, delivered on `scan`.

**Attributes**

- `accountId`: Account id the blob belongs to.
- `credentials`: Opaque credential bytes exactly as the guest returned them at login.
- `refreshKeptElsewhere`: True when another install keeps this account's sign-in (a branch keeps a `credentials = "single_keeper"` account for this library): use the access token as it is and never refresh it at the store. When it has expired, fail with `unauthorized` and `details.reason = "refresh_kept_elsewhere"`; the host then asks the keeper to refresh.

### ScanParams

```python
class ScanParams(TypedDict)
```

Params of `ContentSource.scan`: one page of one account's scan pass. The
host injects that account's sealed credentials so the plugin does not need a
private credential store under `pluginDataDir`, and drives the pass page by
page: the first call of a pass sends an empty `cursor`, every later call
echoes the previous page's `nextCursor`.

**Attributes**

- `pluginDataDir`: Scoped plugin data directory.
- `accountId`: Account this pass scans; always one of the plugin's connected accounts.
- `pageSize`: Storefront page size; the host always sends an explicit value.
- `importEpisodes`: When true, import podcast/episode-style rows.
- `importPlusTitles`: When true, import Plus/catalog entitlement titles.
- `credential`: Host-loaded credential blob for `accountId`.
- `cursor`: Opaque position the guest returned as `ScanPage.nextCursor`; empty on the first page of a pass. At most `maxScanCursorBytes`.
- `syncToken`: Opaque token the guest returned as `ScanPage.syncToken` at the end of the account's last pass; empty asks for a full pass. At most `maxScanCursorBytes`.

### MediaSupport

```python
class MediaSupport(TypedDict)
```

Media a plugin works with, declared in `describe()` and in the manifest's
`[media]` table. Required for plugins that export the storefront or
metadata entrypoint: the host refuses to spawn one whose `workKinds` or
`lists` is empty, holds `unspecified`, or is wider than its manifest, and
refuses any record whose kinds fall outside the declaration.

**Attributes**

- `workKinds`: Work kinds the plugin reports.
- `lists`: Edition carriers the plugin reports in scans, catalog search and metadata records.
- `fetches`: Edition carriers `ContentSource.fetchTitle` can deliver; a subset of `lists`. Empty for metadata providers and for stores that only list.

### Identifier

```python
class Identifier(TypedDict)
```

One external identifier a storefront or metadata provider reports.

**Attributes**

- `scheme`: Scheme the value belongs to; it decides the identifier's level.
- `value`: The identifier as the source printed it; the host trims and normalises.
- `marketplace`: Marketplace the id is scoped to (ASIN); absent for global schemes. Omitted when absent (wire zero value).

### Credit

```python
class Credit(TypedDict)
```

One credited contributor. Credits are listed in billing order.

**Attributes**

- `name`: Contributor display name as the source prints it, one person or body.
- `role`: What the contributor did.
- `level`: Level the credit attaches to.
- `storeContributorId`: The store's own id for this contributor (an Audible author ASIN) when it has one. Two credits with one store id are one person to the host; a name alone never joins two people (docs/adr/entity-identity.md). Omitted when absent (wire zero value).

### GenreLabelPiece

```python
class GenreLabelPiece(TypedDict)
```

One piece of a genre label path, as the source names it.

**Attributes**

- `name`: The piece's display text as the source prints it ("Epic", "Fantasy", "FIC009000"). Never translated or mapped by the plugin.
- `sourceId`: The source's own id for this node when it has one (an Audible category id, a Thema or BISAC code an ONIX feed carried). Omitted when absent (wire zero value).

### GenreLabel

```python
class GenreLabel(TypedDict)
```

One genre label as the source gives it. A store with a category tree sends
the whole ladder, broadest first ("Science Fiction & Fantasy" > "Fantasy" >
"Epic"); a flat tag is a one-piece path. Plugins split combined strings
into labels but never map them: the host matches every label to the
library's genre vocabulary (docs/adr/genre-vocabulary.md).

**Attributes**

- `path`: The path's pieces, broadest first; never empty.

### SeriesEntry

```python
class SeriesEntry(TypedDict)
```

A work's place in one series.

**Attributes**

- `name`: Series name as the source prints it.
- `position`: Position label as the source prints it (`1`, `2.5`, `1-3`). Omitted when absent (wire zero value).
- `storeSeriesId`: The store's own id for the series (an Audible series ASIN) when known. Omitted when absent (wire zero value).

### ScanBook

```python
class ScanBook(TypedDict)
```

One library title returned by `ContentSource.scan`. The host forces `source`
to the plugin id and, until the library stores works, expressions and
editions, maps the record onto one flat library row.

**Attributes**

- `accountId`: Account that owns this library entry.
- `productId`: Storefront product / SKU id.
- `title`: Primary title string.
- `marketplace`: Marketplace / region when known. Omitted when absent (wire zero value).
- `publisher`: Publisher name when known. Omitted when absent (wire zero value).
- `lengthMinutes`: Runtime in whole minutes when known. Omitted when absent (wire zero value).
- `subtitle`: Subtitle when distinct from `title`. Omitted when absent (wire zero value).
- `workKind`: Kind of work the title is.
- `expressionKind`: How the work is realised in this edition.
- `mediaKind`: Carrier of this edition.
- `identifiers`: External identifiers (ISBN, ASIN, OpenLibrary ids).
- `credits`: Credited contributors in billing order.
- `seriesEntries`: Series the work belongs to.
- `parentProductId`: Product id of the parent podcast show, for a podcast episode. Omitted when absent (wire zero value).
- `language`: Content language code when known. Omitted when absent (wire zero value).
- `abridgement`: Whether the edition is abridged when the storefront says so.
- `publishedAt`: Publication date as RFC 3339 when known. Omitted when absent (wire zero value).
- `purchasedAt`: When the account bought or added the title, as RFC 3339, when known. Omitted when absent (wire zero value).
- `genres`: Genre labels as the source gives them, ladders whole.
- `explicitness`: Whether the storefront marks the edition explicit (adult) content.
- `description`: The store's synopsis of the title (its publisher summary), as the store gives it (it may hold simple HTML), when known. The host keeps it on the listing and fills the work's description with it when the work has none. Omitted when absent (wire zero value).
- `entitlement`: On what terms the account holds the title.
- `access`: Whether the account can download or play the title now. A store that keeps a title listed after its terms end (a membership title that left the catalog) reports `ended`: the host keeps the title in the library and acquires it only while access is `available` or unspecified.
- `coverUrl`: The store's cover image of the title, an absolute `https` URL, when known. The host keeps it on the listing and downloads it through a media downloader only when a page shows it; a client never sees the URL. Send an address that stays the same between scans: one that changes every time makes the title read as changed on every delta scan. Omitted when absent (wire zero value).

### ScanPage

```python
class ScanPage(TypedDict)
```

One page of an account's scan pass, the result of `ContentSource.scan`.
A pass is the run of pages from an empty `cursor` to the page whose
`nextCursor` is empty; `syncToken` and `complete` are read from that last
page only. A guest that does not page answers the first call with every
title, an empty `nextCursor` and `complete = true`.

**Attributes**

- `books`: Titles for the host to upsert; at most `maxScanPageBooks`.
- `removed`: Product ids the storefront reports as gone from the account since the pass's `syncToken` (delta passes only); at most `maxScanPageBooks`.
- `nextCursor`: Opaque position of the next page; empty ends the pass. At most `maxScanCursorBytes`; never equal to the cursor this page answered.
- `syncToken`: On the last page: the opaque token the host sends as `ScanParams.syncToken` on the account's next pass; empty means the next pass is a full one. At most `maxScanCursorBytes`.
- `complete`: On the last page: true when the pass listed every title the account holds (a full pass), false for a delta pass that listed only changes.
- `storePages`: Storefront requests this page took.
- `refreshedCredentials`: The account's credentials as the guest holds them after refreshing them while producing this page (for example a renewed access token): the same encoding login returned, a JSON object of at most `maxRefreshedCredentialBytes`. The host stores them in place of the credentials it sent, unless the account was signed in again meanwhile, and sends them on the pass's later pages. Empty when nothing changed. Omitted when absent (wire zero value).

### ScanReplyOk

```python
class ScanReplyOk(TypedDict)
```

`ScanReply` member `ok`.

Success: one page of the pass.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: one page of the pass.

### ScanReplyErr

```python
class ScanReplyErr(TypedDict)
```

`ScanReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### FetchOptions

```python
class FetchOptions(TypedDict)
```

Fetch-relevant acquire knobs the host forwards so external load matches
in-process. Packaging / naming knobs stay host-side.

**Attributes**

- `downloadCover`: When true, download a cover image alongside audio.
- `downloadPdf`: When true, hand back the title's companion PDF as a `companionPdf` file when the store has one.
- `coverSize`: Cover image size request (`500`, `1215`, or `native`).
- `chapterLayout`: Preferred chapter API layout when fetching (`tree` or `flat`).
- `downloadClipsBookmarks`: When true, hand back the account's clips and bookmarks for the title as an `annotations` file when the store keeps them.
- `retainAaxFile`: Retired: hosts always send false and guests ignore it. A kept encrypted download plays only with its keys, which the host does not store.
- `downloadSpeedLimitKbps`: Fetch speed cap in KB/s (`0` = unlimited).
- `saveMetadataJson`: When true, hand back the store's catalog record of the title as a `catalogRecord` file.
- `recordsOnly`: When true, hand back only the records `saveMetadataJson` and `downloadClipsBookmarks` ask for, and download no audio, cover or PDF: `PlainFetch.files` then holds at most one `catalogRecord` and one `annotations` file, or none when the store has neither, and `mediaKind`, the chapters and the cuts are ignored. A reply with any other file is refused. Answer with an error when the store did not answer, so the host can tell that from a title without records. Sent only to a storefront that declares `CatalogCapabilities.storeRecords`.

### FetchTitleParams

```python
class FetchTitleParams(TypedDict)
```

Params of `ContentSource.fetchTitle`. The plugin answers with plain
(DRM-free) streams, which the host drains into its own work folder. The
host injects credentials; guests must not open `library.db` or
`master.key`.

**Attributes**

- `pluginDataDir`: Scoped plugin data directory.
- `accountId`: Account whose credentials apply.
- `titleId`: Library / storefront title id to download.
- `credentials`: Host-loaded credential blob for this account; empty when unavailable. Omitted when absent (wire zero value).
- `sourceConfig`: Granted `[sources.<id>]` table as `application/json`.
- `fetch`: Fetch-relevant acquire options.
- `refreshKeptElsewhere`: As `AccountCredential.refreshKeptElsewhere`, for `credentials`.
- `resume`: Bytes the host already holds from an earlier attempt at this title, per file key. Empty on a fresh start. The guest may begin those files' bodies at the given offsets (`FetchedStream.startOffset`).
- `accountPermissions`: The outside services this account's owner allows, among the permissions the plugin declares in `[[account_permissions]]`. A permission that is not here is not allowed: send nothing to its service, and when the download needs it fail with `forbidden`, `details.reason = "account_permission_needed"`, `details.permission` (the declared key) and `details.service`; the host then asks the owner.

### AccountPermissionGrant

```python
class AccountPermissionGrant(TypedDict)
```

One outside service an account's owner allows
(`FetchTitleParams.accountPermissions`).

**Attributes**

- `permission`: Key of the permission, from the plugin's `[[account_permissions]]`.
- `service`: The service the owner was shown and allowed, spelled as the guest named it in `details.service`. The answer covers no other service.

### FetchResume

```python
class FetchResume(TypedDict)
```

How far an earlier attempt got with one file (`FetchTitleParams.resume`).

**Attributes**

- `key`: The file's `FetchedStream.key` from the earlier attempt.
- `offset`: Bytes of the file the host holds, from the start of the file.
- `validator`: The earlier attempt's `FetchedStream.validator`, echoed; empty when it had none. A guest whose current validator differs restarts the file. Omitted when absent (wire zero value).

### ChapterMarker

```python
class ChapterMarker(TypedDict)
```

One chapter marker of a fetched title.

**Attributes**

- `title`: Chapter title.
- `startMs`: Chapter start offset in milliseconds from the beginning of the title.

### SourceAccounts

```python
class SourceAccounts(TypedDict)
```

Success payload of `ContentSource.listAccounts`.

**Attributes**

- `accounts`: Accounts the guest knows about.

### SourceAccountsReplyOk

```python
class SourceAccountsReplyOk(TypedDict)
```

`SourceAccountsReply` member `ok`.

Success: account list.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: account list.

### SourceAccountsReplyErr

```python
class SourceAccountsReplyErr(TypedDict)
```

`SourceAccountsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### SearchCatalogParams

```python
class SearchCatalogParams(TypedDict)
```

Params of `ContentSource.searchCatalog`.

**Attributes**

- `query`: Free-text search query.
- `region`: Storefront region / marketplace code; empty means the guest default.
- `limit`: Maximum hits to return; 0 means the storefront default (20 hits).
- `page`: 1-based page for storefronts that page.
- `sort`: Sort order.
- `field`: Facet restriction.
- `language`: Preferred content language (soft-prioritize; e.g. `en`). Omitted when absent (wire zero value).

### ExpandCandidatesParams

```python
class ExpandCandidatesParams(TypedDict)
```

Params of `ContentSource.expandCandidates`. Seed fields identify a known
title; the guest returns related catalog hits.

**Attributes**

- `source`: Source plugin id hint when expanding across storefronts.
- `productId`: Seed storefront product id.
- `title`: Seed title text.
- `authors`: Seed authors string. Omitted when absent (wire zero value).
- `narrators`: Seed narrators string. Omitted when absent (wire zero value).
- `series`: Seed series name. Omitted when absent (wire zero value).
- `seriesAsin`: Seed series ASIN when known. Omitted when absent (wire zero value).
- `asin`: Seed Amazon ASIN. Omitted when absent (wire zero value).
- `isbn`: Seed ISBN. Omitted when absent (wire zero value).
- `region`: Storefront region / marketplace code.
- `limit`: Maximum candidates to return; the host always sends an explicit value.

### PurchaseHintParams

```python
class PurchaseHintParams(TypedDict)
```

Params of `ContentSource.purchaseHint`. At least one identity field
(`productId` / `asin` / `isbn` / title+authors) should be set; guests may
return `invalid_params` when none are usable.

**Attributes**

- `productId`: Storefront product id when known. Omitted when absent (wire zero value).
- `title`: Title text for fuzzy lookup. Omitted when absent (wire zero value).
- `authors`: Authors string for fuzzy lookup. Omitted when absent (wire zero value).
- `asin`: Amazon ASIN when known. Omitted when absent (wire zero value).
- `isbn`: ISBN when known. Omitted when absent (wire zero value).
- `region`: Storefront region / marketplace code.
- `withPrice`: When true, guests should include live price fields when available.
- `lookup`: How the host asks the store to find the title. `unspecified` (an older host) leaves the guest free to use any field, as before.

### ListDealsParams

```python
class ListDealsParams(TypedDict)
```

Params of `ContentSource.listDeals`.

**Attributes**

- `limit`: Maximum number of deals to return; guest default when 0. Omitted when absent (wire zero value).

### CatalogDetailParams

```python
class CatalogDetailParams(TypedDict)
```

Params of `ContentSource.catalogDetail`.

**Attributes**

- `productId`: Store product id (Libro ISBN or ISBN-slug).
- `isbn`: ISBN when it differs from `productId`. Omitted when absent (wire zero value).

### RevokeAccountParams

```python
class RevokeAccountParams(TypedDict)
```

Params of `ContentSource.revokeAccount`. The host sends the credentials it
is about to delete so the guest can sign the device out at the store.

**Attributes**

- `accountId`: Account being revoked.
- `credentials`: Decrypted credential blob for this account, exactly as login returned it; never log it. Empty when none is stored. Omitted when absent (wire zero value).

### CatalogHit

```python
class CatalogHit(TypedDict)
```

One catalog / candidate hit returned by `searchCatalog`,
`expandCandidates`, `listDeals`, and `catalogDetail`.

**Attributes**

- `productId`: Storefront product / SKU id.
- `title`: Primary title.
- `url`: Storefront product page URL. Omitted when absent (wire zero value).
- `coverUrl`: Cover image URL. Omitted when absent (wire zero value).
- `origin`: Hit origin label (plugin id or storefront name).
- `subtitle`: Subtitle when distinct from `title`. Omitted when absent (wire zero value).
- `description`: Long description / blurb when fetched. Omitted when absent (wire zero value).
- `publisher`: Publisher name when known. Omitted when absent (wire zero value).
- `lengthMinutes`: Runtime in whole minutes. Omitted when absent (wire zero value).
- `publishedAt`: Publication date string as provided by the storefront. Omitted when absent (wire zero value).
- `genres`: Genre labels as the source gives them, ladders whole.
- `language`: Content language code when known. Omitted when absent (wire zero value).
- `priceCents`: What someone without an account at the store pays now, in minor units of `currency`: cents for most, whole yen for `JPY`, which has none. Omitted when absent (wire zero value).
- `currency`: ISO currency code for `priceCents`. Omitted when absent (wire zero value).
- `priceLabel`: Pre-formatted price for display. Omitted when absent (wire zero value).
- `ratingOverall`: Aggregate rating when known. Omitted when absent (wire zero value).
- `ratingCount`: Number of ratings when known. Omitted when absent (wire zero value).
- `abridgement`: Whether the edition is abridged when the storefront says so.
- `workKind`: Kind of work the hit is.
- `expressionKind`: How the work is realised in this edition.
- `mediaKind`: Carrier of this edition.
- `identifiers`: External identifiers (ISBN, ASIN, OpenLibrary ids).
- `credits`: Credited contributors in billing order.
- `seriesEntries`: Series the work belongs to.
- `parentProductId`: Product id of the parent podcast show, for a podcast episode. Omitted when absent (wire zero value).
- `rankHint`: The storefront's own rank for this hit in `searchCatalog` results 1-based position in the store's ordering for the requested sort across all pages (page 2 of 20-hit pages starts at 21), or a store-wide popularity rank when the store has one. 0 means unranked. Catalog search merges stores by it for relevance and popularity sorts and puts unranked hits after ranked ones. Other catalog methods leave it 0. Omitted when absent (wire zero value).
- `explicitness`: Whether the storefront marks the edition explicit (adult) content.
- `sampleUrl`: Absolute `https://` URL of a short audio sample of this edition that the storefront offers publicly (a few minutes, in any format the media worker decodes). The host never hands it to a client: a book's details play it through a same-origin path, fetched by a `mediaDownload` plugin with `media = audio` and re-encoded in the media worker. Empty when the store has none. Omitted when absent (wire zero value).
- `regularPriceCents`: What `priceCents` is reduced from while a sale open to everyone runs, in minor units. Absent when the price is the store's usual one. A member price is not a sale. Omitted when absent (wire zero value).
- `regularPriceLabel`: Pre-formatted regular price. Omitted when absent (wire zero value).
- `saleEndsAt`: When the sale ends, as an RFC 3339 time, when the store says. Omitted when absent (wire zero value).
- `creditPrice`: Whole credits the store takes for the edition. Set it only from what the store reports, never as an assumed 1. Omitted when absent (wire zero value).
- `creditSale`: Whether the store sells the edition for credits. A `creditPrice` counts as `accepted`. Omitted when absent (wire zero value).
- `memberPriceCents`: Member or cart price in minor units, when the store tells it apart from `priceCents`. Omitted when absent (wire zero value).
- `memberPriceLabel`: Pre-formatted member price. Omitted when absent (wire zero value).

### CatalogHits

```python
class CatalogHits(TypedDict)
```

Success payload of the catalog list methods.

**Attributes**

- `hits`: Hits in storefront order.

### CatalogHitsReplyOk

```python
class CatalogHitsReplyOk(TypedDict)
```

`CatalogHitsReply` member `ok`.

Success: catalog hits.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: catalog hits.

### CatalogHitsReplyErr

```python
class CatalogHitsReplyErr(TypedDict)
```

`CatalogHitsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### CatalogDetail

```python
class CatalogDetail(TypedDict)
```

Success payload of `ContentSource.catalogDetail`.

**Attributes**

- `found`: False when the product is unknown to the storefront (`hit` is empty).
- `hit`: Full catalog record when `found`.

### CatalogDetailReplyOk

```python
class CatalogDetailReplyOk(TypedDict)
```

`CatalogDetailReply` member `ok`.

Success: detail record or not-found marker.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: detail record or not-found marker.

### CatalogDetailReplyErr

```python
class CatalogDetailReplyErr(TypedDict)
```

`CatalogDetailReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ListSeriesParams

```python
class ListSeriesParams(TypedDict)
```

Params of `ContentSource.listSeries`.

**Attributes**

- `storeSeriesId`: The store's own id for the series, as its `SeriesEntry.storeSeriesId` gave it; never empty.
- `name`: The series name the host knows it by; a hint only. Omitted when absent (wire zero value).
- `region`: Storefront region / marketplace code.
- `page`: 1-based page; 0 means the first.
- `limit`: Maximum books per page; 0 means the storefront default.

### ListContributorParams

```python
class ListContributorParams(TypedDict)
```

Params of `ContentSource.listContributor`.

**Attributes**

- `storeContributorId`: The store's own id for the contributor, as its `Credit.storeContributorId` gave it; never empty.
- `name`: The name the host knows the contributor by; a hint only. Omitted when absent (wire zero value).
- `role`: The role the host is filling (an author's or a narrator's books); a hint for stores that list them apart.
- `region`: Storefront region / marketplace code.
- `page`: 1-based page; 0 means the first.
- `limit`: Maximum books per page; 0 means the storefront default.

### EntityProfile

```python
class EntityProfile(TypedDict)
```

What a store says about a series or contributor itself.

**Attributes**

- `name`: The name as the store prints it. Omitted when absent (wire zero value).
- `description`: The store's description of a series, or biography of a person. Omitted when absent (wire zero value).
- `imageUrl`: Absolute `https://` URL of the series' artwork or the person's photo. Omitted when absent (wire zero value).
- `url`: The store's page for the series or person. Omitted when absent (wire zero value).

### EntityListing

```python
class EntityListing(TypedDict)
```

Success payload of `listSeries` and `listContributor`.

**Attributes**

- `found`: False when the store does not know the id (`hits` is empty).
- `profile`: The store's text for the series or person.
- `hits`: One page of the entity's books, in the store's order (series order for a series). Each hit carries its credits and series entries, so the host places it in the series or under the person.
- `nextPage`: The next page to ask for; 0 when this is the last. Omitted when absent (wire zero value).
- `total`: How many books the store lists for the entity, when it says. Omitted when absent (wire zero value).

### EntityListingReplyOk

```python
class EntityListingReplyOk(TypedDict)
```

`EntityListingReply` member `ok`.

Success: one page of the entity's books.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: one page of the entity's books.

### EntityListingReplyErr

```python
class EntityListingReplyErr(TypedDict)
```

`EntityListingReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### FeedAttribution

```python
class FeedAttribution(TypedDict)
```

Who publishes a feed's list, as its shelf credits it.

**Attributes**

- `label`: The credit line shown under the shelf heading ("Data from ...") as its subtitle.
- `url`: Absolute `https://` URL of the list's own page: a host name (no IP address, so the last label is not a number), an optional port up to 65535, no user info. The host stores it with the feed; Discover does not link it yet. Omitted when absent (wire zero value).

### FeedDescriptor

```python
class FeedDescriptor(TypedDict)
```

One feed a storefront offers.

**Attributes**

- `feedId`: The store's stable id for the feed, unique within the plugin (for example `hardcover-fiction`); the host keys the shelf by it. Never empty.
- `title`: Shelf heading, as readers know the list.
- `subtitle`: One-line description of the list. The host stores it; a feed shelf's subtitle is the attribution label for now. Omitted when absent (wire zero value).
- `kind`: What kind of list it is.
- `regions`: Region / marketplace codes the feed is published for (`us`, `de`, ...); empty when it is not regional.
- `languages`: Content language codes the list's books are mostly in; empty when mixed or unknown.
- `refreshEveryHours`: How often the list changes, in hours: the host reuses its last answer for this long before reading the list again. The host honours 24 to 720 hours: shorter is read as 24 (never more often than daily), longer as 720 (30 days). Absent or 0 means 24. Omitted when absent (wire zero value).
- `attribution`: The credit the shelf shows.
- `mediaKinds`: Carriers the list's entries are (print, ebook, audio). The host places print and ebook entries, and every entry of a catalog-only storefront, under their works by ISBN and shows the audio editions found there.

### FeedList

```python
class FeedList(TypedDict)
```

Success payload of `listFeeds`.

**Attributes**

- `feeds`: Feeds in the order the store suggests showing them.

### FeedListReplyOk

```python
class FeedListReplyOk(TypedDict)
```

`FeedListReply` member `ok`.

Success: the feeds this install offers.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the feeds this install offers.

### FeedListReplyErr

```python
class FeedListReplyErr(TypedDict)
```

`FeedListReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ReadFeedParams

```python
class ReadFeedParams(TypedDict)
```

Params of `ContentSource.readFeed`.

**Attributes**

- `feedId`: A `FeedDescriptor.feedId` from `listFeeds`; never empty.
- `region`: Region / marketplace code to answer for; empty for the feed's default.
- `cursor`: Opaque cursor from the previous page's `nextCursor`; empty for the first.
- `limit`: Maximum entries per page; 0 means the store default.

### FeedEntry

```python
class FeedEntry(TypedDict)
```

One book on a feed.

**Attributes**

- `rank`: 1-based position on the list as published. Entries with the same rank are tied.
- `previousRank`: The book's rank on the previous edition of the list; 0 when it is new or the list does not say. Omitted when absent (wire zero value).
- `weeksOnList`: Weeks (or editions) the book has been on the list; 0 when unknown. Omitted when absent (wire zero value).
- `hit`: The book as the list describes it. The shelf places it by its store edition (this storefront and `productId`). An audio entry is recorded as a catalog listing like any search hit, so the catalog resolver joins it to a work by its identifiers (ISBN, ASIN, Open Library ids) or, with none that match, by a unique title and author match. Matching print or ebook entries to audio editions goes by identifiers only and is not done yet.

### FeedPage

```python
class FeedPage(TypedDict)
```

Success payload of `readFeed`.

**Attributes**

- `listDate`: Publication date of this edition of the list (`YYYY-MM-DD`); empty when the list is not dated. Omitted when absent (wire zero value).
- `entries`: Entries in list order.
- `nextCursor`: Cursor for the next page; empty when this is the last. Omitted when absent (wire zero value).

### FeedPageReplyOk

```python
class FeedPageReplyOk(TypedDict)
```

`FeedPageReply` member `ok`.

Success: one page of the feed.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: one page of the feed.

### FeedPageReplyErr

```python
class FeedPageReplyErr(TypedDict)
```

`FeedPageReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### PurchaseHint

```python
class PurchaseHint(TypedDict)
```

Purchase hint for SPA / CLI purchase deep-links.

**Attributes**

- `productId`: Storefront product id.
- `title`: Title when resolved. Omitted when absent (wire zero value).
- `url`: Purchase or product-page URL. Omitted when absent (wire zero value).
- `priceCents`: Current price in minor units of `currency`: cents for most, whole yen for `JPY`, which has none. Omitted when absent (wire zero value).
- `currency`: ISO currency code for price fields. Omitted when absent (wire zero value).
- `priceLabel`: Pre-formatted current price. Omitted when absent (wire zero value).
- `listPriceCents`: What someone without an account at the store pays, in minor units: the sale price while a sale open to everyone runs. Omitted when absent (wire zero value).
- `listPriceLabel`: Pre-formatted list price. Omitted when absent (wire zero value).
- `memberPriceCents`: Member / Plus price in minor units. Omitted when absent (wire zero value).
- `memberPriceLabel`: Pre-formatted member price. Omitted when absent (wire zero value).
- `regularPriceCents`: What `listPriceCents` is reduced from while a sale open to everyone runs, in minor units. Absent when the price is the store's usual one. A member price is not a sale. Omitted when absent (wire zero value).
- `regularPriceLabel`: Pre-formatted regular price. Omitted when absent (wire zero value).
- `saleEndsAt`: When the sale ends, as an RFC 3339 time, when the store says. Omitted when absent (wire zero value).
- `creditPrice`: Whole credits the store takes for the edition. Set it only from what the store reports, never as an assumed 1. Omitted when absent (wire zero value).
- `creditSale`: Whether the store sells the edition for credits. A `creditPrice` counts as `accepted`. Omitted when absent (wire zero value).

### PurchaseHintResult

```python
class PurchaseHintResult(TypedDict)
```

Success payload of `ContentSource.purchaseHint`.

**Attributes**

- `found`: False when the guest could not resolve the title (`hint` is empty).
- `hint`: Purchase hint when `found`.
- `records`: Every priced listing a title search matched (`lookup = title`), each with its full catalog record, so the host can tell recordings apart by identifiers, credits and kinds rather than by title. Empty for other lookups and for guests that do not return records; `hint` then stays the answer.
- `incomplete`: True when the guest did not finish looking this title up: it ran out of time before starting, or the store did not answer. Not the same as `found = false`, which says the store does not sell the title. The host shows what is here and asks again later. A batch answers the titles it did not reach with `incomplete` alone set.

### PricedRecord

```python
class PricedRecord(TypedDict)
```

One priced listing returned by a title search.

**Attributes**

- `record`: The listing's catalog record: identifiers, credits, kinds, language.
- `hint`: Its purchase link and prices, as `PurchaseHint` carries them.

### PurchaseHintReplyOk

```python
class PurchaseHintReplyOk(TypedDict)
```

`PurchaseHintReply` member `ok`.

Success: hint or not-found marker.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: hint or not-found marker.

### PurchaseHintReplyErr

```python
class PurchaseHintReplyErr(TypedDict)
```

`PurchaseHintReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### PurchaseHintsParams

```python
class PurchaseHintsParams(TypedDict)
```

Params of `ContentSource.purchaseHints`: the titles to price together.

**Attributes**

- `queries`: One query per title, each as for `purchaseHint`; at most `maxListPage`.

### PurchaseHintsResult

```python
class PurchaseHintsResult(TypedDict)
```

Success payload of `ContentSource.purchaseHints`.

**Attributes**

- `results`: One answer per query, in the order the queries were sent.

### PurchaseHintsReplyOk

```python
class PurchaseHintsReplyOk(TypedDict)
```

`PurchaseHintsReply` member `ok`.

Success: an answer per query.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: an answer per query.

### PurchaseHintsReplyErr

```python
class PurchaseHintsReplyErr(TypedDict)
```

`PurchaseHintsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### QualityOffer

```python
class QualityOffer(TypedDict)
```

The stream one account would download for a title today.

**Attributes**

- `codec`: Codec of the offered stream.
- `aacProfile`: AAC profile when `codec` is `aac`; `unknown` otherwise.
- `bitrateKbps`: Average bitrate in kbit/s; zero when unknown. Omitted when absent (wire zero value).
- `sampleRateHz`: Sample rate in Hz; zero when unknown. Omitted when absent (wire zero value).
- `channels`: Channel count; zero when unknown. Omitted when absent (wire zero value).

### QualityOffersParams

```python
class QualityOffersParams(TypedDict)
```

Params of `ContentSource.qualityOffers`: the titles one account holds.

**Attributes**

- `accountId`: Account whose download would be made.
- `credentials`: Decrypted credential blob for this account; never log it. Empty when none is stored. Omitted when absent (wire zero value).
- `sourceConfig`: The instance's settings as `application/json` (bitrate tier and the like, which change what a download gets).
- `titleIds`: Store product ids, as the account's scan listed them; at most `maxListPage`.
- `fetch`: The fetch options a download would carry, so the answer names what that download would get.
- `refreshKeptElsewhere`: As `AccountCredential.refreshKeptElsewhere`, for `credentials`.

### TitleQualityOffer

```python
class TitleQualityOffer(TypedDict)
```

One title's answer in `QualityOffersResult`.

**Attributes**

- `found`: False when the store could not say for this title (`offer` is empty).
- `offer`: What a download would get, when `found`.

### QualityOffersResult

```python
class QualityOffersResult(TypedDict)
```

Success payload of `ContentSource.qualityOffers`.

**Attributes**

- `offers`: One answer per title id, in the order they were sent. A short list leaves the rest unanswered.
- `refreshedCredentials`: The account's credentials as the guest holds them after refreshing them during the call, as in `ScanPage.refreshedCredentials`. Empty when nothing changed. Omitted when absent (wire zero value).

### QualityOffersReplyOk

```python
class QualityOffersReplyOk(TypedDict)
```

`QualityOffersReply` member `ok`.

Success: an answer per title.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: an answer per title.

### QualityOffersReplyErr

```python
class QualityOffersReplyErr(TypedDict)
```

`QualityOffersReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ScanLibraryParams

```python
class ScanLibraryParams(TypedDict)
```

Params of `RemoteLibrary.scanLibrary` (remote library sync).

**Attributes**

- `force`: When true, force a full rescan even if the guest would otherwise incremental-sync.

### AuthenticateUserParams

```python
class AuthenticateUserParams(TypedDict)
```

Params of `Oidc.authenticateUser`.

**Attributes**

- `username`: Integration username / login id.
- `password`: Integration password; never logged by the host.

### ExternalUser

```python
class ExternalUser(TypedDict)
```

One external user observed by an integration. The host may mint claim
tickets without exposing portal details to the guest.

**Attributes**

- `provider`: Integration provider id (often the plugin id).
- `externalUserId`: Provider-scoped user id.
- `displayName`: Display name for UI. Omitted when absent (wire zero value).
- `accessToken`: Ephemeral remote token (e.g. ABS JWT). Guest-to-host only; never persisted. Omitted when absent (wire zero value).

### ExternalUserReplyOk

```python
class ExternalUserReplyOk(TypedDict)
```

`ExternalUserReply` member `ok`.

Success: verified external user.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: verified external user.

### ExternalUserReplyErr

```python
class ExternalUserReplyErr(TypedDict)
```

`ExternalUserReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### EventPollResult

```python
class EventPollResult(TypedDict)
```

Success payload of `RemoteLibrary.pollEvents`: signals for the host to kick
off workflows.

**Attributes**

- `users`: Newly observed external users since the last poll.

### EventPollReplyOk

```python
class EventPollReplyOk(TypedDict)
```

`EventPollReply` member `ok`.

Success: observed users.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: observed users.

### EventPollReplyErr

```python
class EventPollReplyErr(TypedDict)
```

`EventPollReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ListeningProgress

```python
class ListeningProgress(TypedDict)
```

One listening-progress row. The host upserts into `listening_progress`
tagged with the plugin id; plugins never open the library DB.

**Attributes**

- `externalUserId`: Provider-scoped user id.
- `externalItemId`: Provider-scoped item / library id.
- `identityId`: Bookclerk identity row id when already linked. Omitted when absent (wire zero value).
- `title`: Title text when known. Omitted when absent (wire zero value).
- `authors`: Authors string when known. Omitted when absent (wire zero value).
- `asin`: Amazon ASIN when known. Omitted when absent (wire zero value).
- `isbn`: ISBN when known. Omitted when absent (wire zero value).
- `progress`: Fractional progress in `0.0..=1.0` when the provider reports it. Omitted when absent (wire zero value).
- `currentTimeSeconds`: Current playback position in seconds. Omitted when absent (wire zero value).
- `durationSeconds`: Total duration in seconds when known. Omitted when absent (wire zero value).
- `isFinished`: When true, the provider marks the item finished.
- `lastListenedAtUnixMs`: Last listen timestamp as unix milliseconds (UTC). Omitted when absent (wire zero value).

### SyncListeningResult

```python
class SyncListeningResult(TypedDict)
```

Success payload of `RemoteLibrary.syncListening`.

**Attributes**

- `items`: Progress snapshots to upsert.

### SyncListeningReplyOk

```python
class SyncListeningReplyOk(TypedDict)
```

`SyncListeningReply` member `ok`.

Success: progress snapshots.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: progress snapshots.

### SyncListeningReplyErr

```python
class SyncListeningReplyErr(TypedDict)
```

`SyncListeningReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### PluginEvent

```python
class PluginEvent(TypedDict)
```

Guest-published domain event (`EventPublisher.publish`). The host stamps
`eventId`, `source` (the plugin id), and `accountId` from the invocation;
guests cannot forge either.

**Attributes**

- `eventType`: Snake_case event type; must be listed in `[[events.producers]]`.
- `schemaVersion`: Schema version of `payload`, owned by the event type.
- `deduplicationKey`: Producer idempotency key, unique per (account, source, eventType) in the outbox; a repeat returns `PublishOk.duplicate = true` with the earlier id. Empty publishes unconditionally.
- `payload`: Encoded event payload; at most `maxEventPayloadBytes`.
- `occurredAtUnixMs`: When the producer observed the fact; zero means "now" on the host clock.
- `correlationId`: Trace correlation id; empty inherits `Invocation.correlationId`.
- `causationId`: Id of the event or command that caused this one; empty inherits `Invocation.causationId`.

### PublishOk

```python
class PublishOk(TypedDict)
```

Success payload of `EventPublisher.publish`.

**Attributes**

- `eventId`: Outbox event id (new or the earlier row when `duplicate`).
- `duplicate`: True when `deduplicationKey` matched an existing outbox row.

### PublishReplyOk

```python
class PublishReplyOk(TypedDict)
```

`PublishReply` member `ok`.

Success: outbox row identity.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: outbox row identity.

### PublishReplyErr

```python
class PublishReplyErr(TypedDict)
```

`PublishReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### Invocation

```python
class Invocation(TypedDict)
```

Identity of one `PluginWorker.open` invocation. The host issues ids; guests
echo `correlationId` / `causationId` onto published events.

**Attributes**

- `id`: Unique host-issued invocation id.
- `accountId`: Account scope; empty for operator / host-wide invocations.
- `deadlineUnixMs`: UTC Unix milliseconds; zero when the invocation has no deadline. The host fence is authoritative.
- `correlationId`: Trace correlation id; empty when none.
- `causationId`: Id of the event or command that caused this invocation; empty when none.
- `purpose`: What the host opens the entrypoints for. `provision` opens an instance that may not be configured yet: `CONFIG` and `SECRETS` hold what is stored so far, required settings may be missing, and the host calls only `Entrypoints.provisioning`.

### QueueMessage

```python
class QueueMessage(TypedDict)
```

One message on a Workers-style queue, delivered by `QueueConsumer.queue`.

**Attributes**

- `id`: Outbox row id; stable across redeliveries.
- `timestampUnixMs`: When the producer sent the message (UTC Unix milliseconds).
- `body`: Encoded body; at most `maxEventPayloadBytes`.
- `contentType`: Body encoding: `json`, `text`, or `bytes`.
- `attempts`: Delivery counter, starting at 1.
- `source`: Producer plugin id; empty when the host sent it.

### QueueBatch

```python
class QueueBatch(TypedDict)
```

One `QueueConsumer.queue` delivery: messages from one queue in send order.

**Attributes**

- `queue`: Queue the messages were sent to.
- `messages`: Messages in delivery order; the reply carries one `QueueResult` per entry.

### QueueRetry

```python
class QueueRetry(TypedDict)
```

Redeliver a queue message later.

**Attributes**

- `delaySeconds`: Seconds before redelivery; zero applies the consumer's `retry_delay`.
- `reason`: Short human reason.

### QueueResultAck

```python
class QueueResultAck(TypedDict)
```

`QueueResult` member `ack`.

Handled; the host marks the message delivered.

**Attributes**

- `kind`: Always `"ack"`.

### QueueResultRetry

```python
class QueueResultRetry(TypedDict)
```

`QueueResult` member `retry`.

Redeliver later.

**Attributes**

- `kind`: Always `"retry"`.
- `value`: Redeliver later.

### QueueBatchOk

```python
class QueueBatchOk(TypedDict)
```

Success payload of `QueueConsumer.queue`: exactly one entry per
`QueueBatch.messages` entry, in order. A short list is a host-side error
and the missing tail is retried.

**Attributes**

- `results`: Per-message outcomes in delivery order.

### QueueBatchReplyOk

```python
class QueueBatchReplyOk(TypedDict)
```

`QueueBatchReply` member `ok`.

Success: per-message outcomes.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: per-message outcomes.

### QueueBatchReplyErr

```python
class QueueBatchReplyErr(TypedDict)
```

`QueueBatchReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### QueueSendMessage

```python
class QueueSendMessage(TypedDict)
```

One message to send through a `[[queues.producers]]` binding.

**Attributes**

- `body`: Encoded body; at most `maxEventPayloadBytes`.
- `contentType`: Body encoding: `json` (default when empty), `text`, or `bytes`.
- `delaySeconds`: Seconds before the message may be delivered; zero means now.

### QueueSendOk

```python
class QueueSendOk(TypedDict)
```

Success payload of `QueueProducer.send` / `sendBatch`.

**Attributes**

- `messageIds`: Outbox row ids in send order.

### QueueSendReplyOk

```python
class QueueSendReplyOk(TypedDict)
```

`QueueSendReply` member `ok`.

Success: the ids the host assigned.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the ids the host assigned.

### QueueSendReplyErr

```python
class QueueSendReplyErr(TypedDict)
```

`QueueSendReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### KvPutOptions

```python
class KvPutOptions(TypedDict)
```

Expiration and metadata for `KvNamespace.put`.

**Attributes**

- `expirationUnixMs`: Absolute expiry (UTC Unix milliseconds); zero means none.
- `expirationTtlSeconds`: Relative expiry in seconds from the write; zero means none. Ignored when `expirationUnixMs` is set.
- `metadata`: Opaque JSON metadata text, at most `maxKvMetadataBytes`; empty means none.

### KvGetOk

```python
class KvGetOk(TypedDict)
```

Success payload of `KvNamespace.get`.

**Attributes**

- `found`: True when the key exists and has not expired.
- `value`: Stored value; empty when not found.
- `metadata`: Stored metadata JSON text; empty when none.
- `expirationUnixMs`: Absolute expiry (UTC Unix milliseconds); zero means none.

### KvGetReplyOk

```python
class KvGetReplyOk(TypedDict)
```

`KvGetReply` member `ok`.

Success: the value, when found.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the value, when found.

### KvGetReplyErr

```python
class KvGetReplyErr(TypedDict)
```

`KvGetReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### KvPutOk

```python
class KvPutOk(TypedDict)
```

Success payload of `KvNamespace.put`.

**Attributes**

- `expirationUnixMs`: Effective absolute expiry (UTC Unix milliseconds); zero means none.

### KvDeleteOk

```python
class KvDeleteOk(TypedDict)
```

Success payload of `KvNamespace.delete`.

**Attributes**

- `existed`: True when a live value existed before the delete.

### KvPutReplyOk

```python
class KvPutReplyOk(TypedDict)
```

`KvPutReply` member `ok`.

Success: the write is durable.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the write is durable.

### KvPutReplyErr

```python
class KvPutReplyErr(TypedDict)
```

`KvPutReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### KvDeleteReplyOk

```python
class KvDeleteReplyOk(TypedDict)
```

`KvDeleteReply` member `ok`.

Success: the key is gone (or never existed).

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the key is gone (or never existed).

### KvDeleteReplyErr

```python
class KvDeleteReplyErr(TypedDict)
```

`KvDeleteReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### KvListOptions

```python
class KvListOptions(TypedDict)
```

Page request for `KvNamespace.list`.

**Attributes**

- `prefix`: Only keys starting with this prefix; empty means all.
- `cursor`: Opaque cursor from a previous page; empty means the first page.
- `limit`: Most keys to return; zero means the host default, at most `maxListPage`.

### KvListKey

```python
class KvListKey(TypedDict)
```

One key on a `KvNamespace.list` page.

**Attributes**

- `key`: Key name.
- `metadata`: Stored metadata JSON text; empty when none.
- `expirationUnixMs`: Absolute expiry (UTC Unix milliseconds); zero means none.

### KvListOk

```python
class KvListOk(TypedDict)
```

Success payload of `KvNamespace.list`.

**Attributes**

- `keys`: Keys in lexical order.
- `listComplete`: True when no further page exists.
- `cursor`: Cursor for the next page; empty when `listComplete`.

### KvListReplyOk

```python
class KvListReplyOk(TypedDict)
```

`KvListReply` member `ok`.

Success: one page of keys.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: one page of keys.

### KvListReplyErr

```python
class KvListReplyErr(TypedDict)
```

`KvListReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ScheduledController

```python
class ScheduledController(TypedDict)
```

One fire of a `[triggers] crons` schedule (`scheduled(controller)`).

**Attributes**

- `cron`: The schedule that fired, normalized to single spaces (`0 3 * * MON`).
- `scheduledTime`: Fire time, UTC unix milliseconds (always a whole minute). Retries of one fire keep it.
- `fireId`: Durable id of this fire, stable across retries; dedupe on it.
- `attempt`: Failure attempt, starting at 1.
- `deadlineUnixMs`: UTC unix milliseconds. Host fence/lease is authoritative; this hint must not outlive the fence.

### MetadataLookupParams

```python
class MetadataLookupParams(TypedDict)
```

Params of `MetadataProvider.lookup`.

**Attributes**

- `identifiers`: Identifiers naming the wanted edition or work; never empty. A provider ignores schemes it does not serve.
- `marketplace`: Marketplace to answer for (`us`, `uk`, ...) when the provider is regional. Omitted when absent (wire zero value).
- `limit`: Most records to return; the provider picks a small default when absent. Omitted when absent (wire zero value).
- `credential`: The account this provider looks up as, for a provider whose manifest declares `[metadata] account = "lookup"`: the sealed credential of the account its `type = "account"` setting names. Empty (`accountId` "") for every other provider and when no account is chosen; never log it.

### MetadataSearchParams

```python
class MetadataSearchParams(TypedDict)
```

Params of `MetadataProvider.search`.

**Attributes**

- `title`: Title to match; never empty.
- `author`: Author display name to narrow the match when known. Omitted when absent (wire zero value).
- `language`: Preferred content language code when known. Omitted when absent (wire zero value).
- `marketplace`: Marketplace to answer for when the provider is regional. Omitted when absent (wire zero value).
- `limit`: Most records to return; the provider picks a small default when absent. Omitted when absent (wire zero value).
- `credential`: The account this provider looks up as, for a provider whose manifest declares `[metadata] account = "lookup"`: the sealed credential of the account its `type = "account"` setting names. Empty (`accountId` "") for every other provider and when no account is chosen; never log it.

### MetadataChaptersParams

```python
class MetadataChaptersParams(TypedDict)
```

Params of `MetadataProvider.chapters`.

**Attributes**

- `identifiers`: Identifiers of one edition (an ASIN for Audnexus); never empty.
- `marketplace`: Marketplace to answer for when the provider is regional. Omitted when absent (wire zero value).
- `credential`: The account this provider looks up as, for a provider whose manifest declares `[metadata] account = "lookup"`: the sealed credential of the account its `type = "account"` setting names. Empty (`accountId` "") for every other provider and when no account is chosen; never log it.

### MetadataRecord

```python
class MetadataRecord(TypedDict)
```

One edition as a metadata provider describes it: the same structured
fields as `CatalogHit`, without store pricing.

**Attributes**

- `title`: Primary title.
- `subtitle`: Subtitle when distinct from `title`. Omitted when absent (wire zero value).
- `description`: Long description / blurb when known. Omitted when absent (wire zero value).
- `coverUrl`: Cover image URL. Omitted when absent (wire zero value).
- `url`: The provider's page for this record. Omitted when absent (wire zero value).
- `publisher`: Publisher name when known. Omitted when absent (wire zero value).
- `lengthMinutes`: Runtime in whole minutes when known. Omitted when absent (wire zero value).
- `publishedAt`: Publication date string as the provider prints it. Omitted when absent (wire zero value).
- `genres`: Genre labels as the source gives them, ladders whole.
- `language`: Content language code when known. Omitted when absent (wire zero value).
- `abridgement`: Whether the edition is abridged when the provider says so.
- `workKind`: Kind of work the record describes.
- `expressionKind`: How the work is realised in this edition.
- `mediaKind`: Carrier of this edition.
- `identifiers`: External identifiers (ISBN, ASIN, OpenLibrary ids).
- `credits`: Credited contributors in billing order.
- `seriesEntries`: Series the work belongs to.
- `ratingOverall`: Aggregate rating when the provider publishes one; a finite number (the host refuses an `editions` reply carrying NaN or an infinity). Omitted when absent (wire zero value).
- `ratingCount`: Number of ratings behind `ratingOverall` when known. Omitted when absent (wire zero value).

### MetadataRecords

```python
class MetadataRecords(TypedDict)
```

Success payload of `MetadataProvider.lookup` / `search`.

**Attributes**

- `records`: Records in the provider's relevance order; empty when nothing matched.

### MetadataRecordsReplyOk

```python
class MetadataRecordsReplyOk(TypedDict)
```

`MetadataRecordsReply` member `ok`.

Success: matching records.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: matching records.

### MetadataRecordsReplyErr

```python
class MetadataRecordsReplyErr(TypedDict)
```

`MetadataRecordsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### MetadataChapter

```python
class MetadataChapter(TypedDict)
```

One chapter in a provider's chapter layout. Chapters are listed in
pre-order: a chapter with `depth` n + 1 is nested under the nearest
earlier chapter with `depth` n.

**Attributes**

- `title`: Chapter title.
- `startMs`: Start offset in milliseconds from the beginning of the title.
- `lengthMs`: Length in milliseconds when known. Omitted when absent (wire zero value).
- `depth`: Nesting depth; 0 for a top-level chapter.

### MetadataChapters

```python
class MetadataChapters(TypedDict)
```

Success payload of `MetadataProvider.chapters`.

**Attributes**

- `found`: False when the provider has no chapter layout for the edition.
- `chapters`: Chapters in pre-order; empty when not `found`.
- `brandIntroMs`: Length of the store's spoken brand intro in milliseconds when known. Omitted when absent (wire zero value).
- `brandOutroMs`: Length of the store's spoken brand outro in milliseconds when known. Omitted when absent (wire zero value).
- `runtimeMs`: Total runtime the layout was measured against, in milliseconds. Omitted when absent (wire zero value).
- `accurate`: Whether the provider marks the offsets as exact rather than estimated.

### MetadataChaptersReplyOk

```python
class MetadataChaptersReplyOk(TypedDict)
```

`MetadataChaptersReply` member `ok`.

Success: chapter layout or not-found marker.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: chapter layout or not-found marker.

### MetadataChaptersReplyErr

```python
class MetadataChaptersReplyErr(TypedDict)
```

`MetadataChaptersReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### MetadataEditionsParams

```python
class MetadataEditionsParams(TypedDict)
```

Params of `MetadataProvider.editions`.

**Attributes**

- `identifiers`: Identifiers to place, at most `maxMetadataEditionIds`; never empty. A provider answers the schemes it serves (ISBN for Open Library) and leaves the rest out of its reply.
- `mediaKinds`: Carriers the host wants listed in `MetadataEditionGroup.editions`; empty means every carrier.
- `credential`: The account this provider looks up as, for a provider whose manifest declares `[metadata] account = "lookup"`: the sealed credential of the account its `type = "account"` setting names. Empty (`accountId` "") for every other provider and when no account is chosen; never log it.

### MetadataEditionGroup

```python
class MetadataEditionGroup(TypedDict)
```

What a provider knows about the work one asked identifier belongs to.

**Attributes**

- `identifier`: The asked identifier this group answers, as the host sent it.
- `workIdentifiers`: Identifiers naming the work (an Open Library or catalog work id); empty when the provider knows the identifier but not its work. At most `maxMetadataGroupIdentifiers`.
- `editions`: Editions of that work in a wanted carrier, each with its `mediaKind` set and its own identifiers; at most `maxMetadataGroupEditions`. The asked edition itself may be among them.
- `otherIdentifiers`: Identifiers of the work's other editions whose carrier the provider does not know; the host may ask storefronts about them. At most `maxMetadataGroupIdentifiers`.

### MetadataEditions

```python
class MetadataEditions(TypedDict)
```

Success payload of `MetadataProvider.editions`.

**Attributes**

- `groups`: One group per asked identifier the provider could place, in any order; an identifier it knows nothing about has no group.

### MetadataEditionsReplyOk

```python
class MetadataEditionsReplyOk(TypedDict)
```

`MetadataEditionsReply` member `ok`.

Success: the groups the provider could place.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the groups the provider could place.

### MetadataEditionsReplyErr

```python
class MetadataEditionsReplyErr(TypedDict)
```

`MetadataEditionsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### MetadataPassagesParams

```python
class MetadataPassagesParams(TypedDict)
```

Params of `MetadataProvider.passages`.

**Attributes**

- `identifiers`: Identifiers of one work: its editions' ISBNs and store ids and the work's own ids (an Open Library work id); at most `maxPassageIds`, never empty. A provider uses the schemes it can resolve and ignores the rest.
- `languages`: Language tags the library reads (`en`, `de`), most preferred first; at most `maxPassageLanguages`. Empty means any language.

### MetadataPassage

```python
class MetadataPassage(TypedDict)
```

One passage of free-licensed text about a work, with what its licence
needs to credit it.

**Attributes**

- `kind`: What the passage tells; `unspecified` is refused.
- `language`: Language tag of the text; one of the asked languages when any were asked.
- `text`: Plain text without markup, 1 to `maxPassageBytes` bytes.
- `sourceUrl`: `https://` address of the page the text comes from, at most `maxPassageFieldBytes` bytes.
- `revision`: The source's id of the page version the text was read from, 1 to `maxPassageFieldBytes` bytes; another value means the text changed.
- `licence`: SPDX identifier of the text's licence, such as `CC-BY-SA-4.0`.
- `title`: Title of the source page, for the credit line; at most `maxPassageFieldBytes` bytes.

### MetadataPassages

```python
class MetadataPassages(TypedDict)
```

Success payload of `MetadataProvider.passages`.

**Attributes**

- `passages`: Passages about the work, at most `maxPassages`, best first; empty when the provider found none.

### MetadataPassagesReplyOk

```python
class MetadataPassagesReplyOk(TypedDict)
```

`MetadataPassagesReply` member `ok`.

Success: the passages found.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the passages found.

### MetadataPassagesReplyErr

```python
class MetadataPassagesReplyErr(TypedDict)
```

`MetadataPassagesReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### PersonId

```python
class PersonId(TypedDict)
```

One id a store or catalog gives a person.

**Attributes**

- `source`: Key of the plugin that issued the id (`audible`), as the host records it; a provider uses the issuers it knows and ignores the rest.
- `value`: The id as the issuer prints it (an Audible author ASIN); never empty.
- `marketplace`: Marketplace the id is scoped to; absent for global ids. Omitted when absent (wire zero value).

### MetadataPersonParams

```python
class MetadataPersonParams(TypedDict)
```

Params of `MetadataProvider.person`.

**Attributes**

- `name`: The person's name as the library shows it, 1 to `maxPersonFieldBytes` bytes.
- `roles`: What the person does in the library (`author`, `narrator`, or both); never empty.
- `ids`: Ids stores and catalogs give the person, at most `maxPersonIds`; empty when none is known.
- `workIdentifiers`: Identifiers of works credited to the person and of their editions, at most `maxPersonWorkIds`. A provider may follow a work to its author or narrator and accept the one whose name this is.
- `languages`: Language tags the library reads, most preferred first, at most `maxPersonLanguages`. Empty means any language.

### PersonBiography

```python
class PersonBiography(TypedDict)
```

One biography of a person, with what its credit line needs.

**Attributes**

- `language`: Language tag of the text; one of the asked languages when any were asked.
- `text`: Plain text without markup, 1 to `maxBiographyBytes` bytes; a blank line separates paragraphs.
- `sourceName`: Name of the source, as a reader knows it (`Wikipedia`); 1 to `maxPersonLabelBytes` bytes.
- `sourceUrl`: `https://` address of the page the text comes from; absent when the source has no page for the person. Omitted when absent (wire zero value).
- `revision`: The source's id of the page version the text was read from; absent when the source keeps none. Omitted when absent (wire zero value).
- `licence`: SPDX identifier of the text's licence, such as `CC-BY-SA-4.0`; absent when the source states none. Omitted when absent (wire zero value).

### PersonPicture

```python
class PersonPicture(TypedDict)
```

One picture of a person, with what its credit line needs.

**Attributes**

- `imageUrl`: `https://` address of the image; the host downloads and re-encodes it.
- `sourceName`: Name of the source, as a reader knows it (`Wikimedia Commons`); 1 to `maxPersonLabelBytes` bytes.
- `sourceUrl`: `https://` address of the page that describes the image; absent when there is none. Omitted when absent (wire zero value).
- `credit`: Who made the image, as plain text; absent when the source does not say. Omitted when absent (wire zero value).
- `licence`: The image's licence as a reader knows it (`CC BY-SA 4.0`, `Public domain`), at most `maxPersonLabelBytes` bytes; absent when the source states none. Omitted when absent (wire zero value).

### MetadataPerson

```python
class MetadataPerson(TypedDict)
```

Success payload of `MetadataProvider.person`.

**Attributes**

- `biographies`: Biographies, at most `maxPersonEntries`, best first; empty when the provider found none.
- `pictures`: Pictures, at most `maxPersonEntries`, best first; empty when the provider found none.

### MetadataPersonReplyOk

```python
class MetadataPersonReplyOk(TypedDict)
```

`MetadataPersonReply` member `ok`.

Success: what the provider found.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: what the provider found.

### MetadataPersonReplyErr

```python
class MetadataPersonReplyErr(TypedDict)
```

`MetadataPersonReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### MediaDownloadParams

```python
class MediaDownloadParams(TypedDict)
```

Params of `MediaDownloader.downloadMedia`.

**Attributes**

- `urls`: Absolute `https://` URLs to fetch, at most `maxDownloadUrls`; never empty. The host has already checked each one against its URL policy.
- `maxBytes`: Largest body, in bytes, the host accepts for one URL; at most `maxImageBytes` for images and `maxAudioBytes` for audio. The sink refuses a larger body, which fails that URL only.
- `conditions`: Conditional request headers per URL, in the same order as `urls`, from the host's cached copy. Empty, or shorter than `urls`, means the remaining URLs are fetched unconditionally.
- `media`: What the URLs name: cover art (the default) or a storefront's audio sample (`CatalogHit.sampleUrl`). A fetcher sends a matching `Accept` header and refuses a body whose `Content-Type` names something else; the host checks and re-encodes either kind regardless.
- `rangeStart`: First byte to fetch of each body, when `rangeLength` is not zero.
- `rangeLength`: How many bytes to fetch of each body from `rangeStart` on; `0` (the default) fetches whole bodies. At most `maxBytes`. A fetcher sends a `Range` header and stores only a `206` for exactly these bytes, with `DownloadResult.completeLength`; it stores nothing when the server answers with the whole body. The host then does without the range.

### DownloadCondition

```python
class DownloadCondition(TypedDict)
```

Validators the host already holds for one URL, sent as conditional request
headers so an unchanged image costs a `304` instead of its body.

**Attributes**

- `ifNoneMatch`: `If-None-Match` value: the `ETag` the host stored, verbatim; empty for none. Omitted when absent (wire zero value).
- `ifModifiedSince`: `If-Modified-Since` value: the `Last-Modified` the host stored, verbatim; empty for none. Omitted when absent (wire zero value).

### DownloadResult

```python
class DownloadResult(TypedDict)
```

What happened to one requested URL.

**Attributes**

- `url`: The requested URL, verbatim.
- `stored`: Whether the body was put into the sink under this URL's index.
- `contentType`: `Content-Type` the server sent. Advisory: the host sniffs the bytes. Omitted when absent (wire zero value).
- `error`: Why nothing was stored (HTTP status, size cap, timeout, refused host). Omitted when absent (wire zero value).
- `notModified`: The server answered `304 Not Modified` to the URL's conditions nothing was put into the sink and the host's copy is still current.
- `etag`: `ETag` the server sent, verbatim. Advisory: the host parses and caps it. Omitted when absent (wire zero value).
- `lastModified`: `Last-Modified` the server sent, verbatim. Omitted when absent (wire zero value).
- `cacheControl`: `Cache-Control` the server sent, verbatim (several lines joined with `, `). Omitted when absent (wire zero value).
- `expires`: `Expires` the server sent, verbatim. Omitted when absent (wire zero value).
- `date`: `Date` the server sent, verbatim. Omitted when absent (wire zero value).
- `age`: `Age` the server (or a cache in front of it) sent, verbatim. Omitted when absent (wire zero value).
- `status`: HTTP status of the final response when the server answered but nothing was stored because of that answer (for example `404` for an image that does not exist). Absent when something else stopped the download (a timeout, a refused host, the size cap) or a body was stored. The host answers its own clients `404` for a `404` or `410` here instead of a gateway failure. Omitted when absent (wire zero value).
- `completeLength`: Length of the complete body in bytes, from the `Content-Range` of a stored range (`MediaDownloadParams.rangeLength`); absent for a whole body. The host refuses a range of a body of another length than the one it is reading. Omitted when absent (wire zero value).

### DownloadResults

```python
class DownloadResults(TypedDict)
```

Success payload of `MediaDownloader.downloadMedia`.

**Attributes**

- `downloads`: One entry per requested URL, in request order.

### DownloadResultsReplyOk

```python
class DownloadResultsReplyOk(TypedDict)
```

`DownloadResultsReply` member `ok`.

Success: one entry per requested URL.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: one entry per requested URL.

### DownloadResultsReplyErr

```python
class DownloadResultsReplyErr(TypedDict)
```

`DownloadResultsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### MetadataFileRecord

```python
class MetadataFileRecord(TypedDict)
```

What one metadata file says about the edition it sits beside. A field the
file does not state is left out of `present` and means "unknown", never
"cleared"; a field in `present` with an empty value means the file states
that it is empty. The host checks every value against the `maxMetadataFile*`
caps and refuses a record that states a field its dialect does not carry.

**Attributes**

- `present`: Fields the file states, each at most once; at most the fields the dialect declares.
- `title`: Primary title. Omitted when absent (wire zero value).
- `subtitle`: Subtitle when distinct from `title`. Omitted when absent (wire zero value).
- `description`: Long description / blurb; at most `maxMetadataFileDescriptionBytes`. Omitted when absent (wire zero value).
- `publisher`: Publisher name. Omitted when absent (wire zero value).
- `publishedAt`: Publication date as `YYYY`, `YYYY-MM` or `YYYY-MM-DD`. Omitted when absent (wire zero value).
- `language`: Content language as the file prints it (a code or a name). Omitted when absent (wire zero value).
- `genres`: Genre labels in file order.
- `tags`: Free tags in file order.
- `abridgement`: Whether the edition is abridged; `unknown` when the file does not say.
- `expressionKind`: How the work is realised; `unspecified` when the file does not say.
- `identifiers`: External identifiers the file carries.
- `credits`: Credited contributors in billing order, only in the roles `creditRoles` names.
- `creditRoles`: Credit roles the file states, each at most once. A role listed here with no credit means the file states nobody in that role; a role left out is unknown. Empty unless `present` holds `credits`.
- `seriesEntries`: Series the work belongs to.
- `chapters`: Chapter layout in pre-order (see `MetadataChapter`); at most `maxMetadataFileChapters`, starts never decreasing.
- `durationMs`: Running time in milliseconds. Omitted when absent (wire zero value).
- `explicitness`: Whether the edition is explicit (adult) content; `unknown` when the file does not say.

### MetadataFileParseParams

```python
class MetadataFileParseParams(TypedDict)
```

Params of `MetadataFiles.parse`.

**Attributes**

- `dialect`: Dialect id from the manifest's `[[metadata_files.dialects]]` that the host routed the file to.
- `fileName`: The file's name without any folder (`metadata.json`, `Book.opf`).
- `bytes`: The whole file; at most `maxMetadataFileBytes`.

### MetadataFileParsed

```python
class MetadataFileParsed(TypedDict)
```

Success payload of `MetadataFiles.parse`.

**Attributes**

- `record`: What the file says.

### MetadataFileParseReplyOk

```python
class MetadataFileParseReplyOk(TypedDict)
```

`MetadataFileParseReply` member `ok`.

Success: the parsed record.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the parsed record.

### MetadataFileParseReplyErr

```python
class MetadataFileParseReplyErr(TypedDict)
```

`MetadataFileParseReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### MetadataAudioFile

```python
class MetadataAudioFile(TypedDict)
```

One audio file of the edition a sidecar describes, for formats that name
their audio (a CUE sheet's `FILE` lines).

**Attributes**

- `name`: The file's name without any folder, as it sits next to the sidecar.
- `durationMs`: Running time in milliseconds; 0 when the host does not know it.

### MetadataFileRenderParams

```python
class MetadataFileRenderParams(TypedDict)
```

Params of `MetadataFiles.render`.

**Attributes**

- `dialect`: Dialect id from the manifest; one that declares `writes = true`.
- `record`: Values to write. Only the fields in `fields` are read from it.
- `fields`: Fields to set, each at most once and all declared by the dialect. A listed field with an empty value removes it from the file.
- `existing`: The file as it is now; empty when the host is creating it. Everything the dialect does not change (unknown keys, comments, other fields) is kept. At most `maxMetadataFileBytes`.
- `audioFiles`: The edition's audio files in playback order, at most `maxMetadataAudioFiles`; empty when the host has none or does not know them. Chapter starts in `record` count from the start of the first file.

### MetadataFileRendered

```python
class MetadataFileRendered(TypedDict)
```

Success payload of `MetadataFiles.render`.

**Attributes**

- `bytes`: The new file; at most `maxMetadataFileBytes`. Empty when the dialect has nothing left to write; the host decides whether to remove the file.

### MetadataFileRenderReplyOk

```python
class MetadataFileRenderReplyOk(TypedDict)
```

`MetadataFileRenderReply` member `ok`.

Success: the new file.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the new file.

### MetadataFileRenderReplyErr

```python
class MetadataFileRenderReplyErr(TypedDict)
```

`MetadataFileRenderReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### NotificationField

```python
class NotificationField(TypedDict)
```

One labelled value shown with a notification.

**Attributes**

- `name`: Label; at most `maxNotificationTitleBytes`.
- `value`: Value; at most `maxNotificationFieldBytes`.

### NotificationMessage

```python
class NotificationMessage(TypedDict)
```

A message the host rendered for one notification. Every link is built
from the library's public origin, never from a request.

**Attributes**

- `notificationId`: Host-assigned id, the same on every destination's copy; plugins use it as an idempotency key where the service takes one.
- `notificationType`: Notification type id (`job_failed`, `<plugin>:sync_failed`).
- `severity`: How urgent it is.
- `title`: Short title; at most `maxNotificationTitleBytes`.
- `text`: Plain-text body; at most `maxNotificationTextBytes`.
- `markdown`: Markdown body for chat services; at most `maxNotificationTextBytes`. Omitted when absent (wire zero value).
- `html`: Minimal HTML body for email; at most `maxNotificationHtmlBytes`. Omitted when absent (wire zero value).
- `link`: Absolute `https` (or loopback `http`) link into the library. Omitted when absent (wire zero value).
- `fields`: Labelled values, at most `maxNotificationFields`.
- `groupKey`: Messages with one group key may be threaded or collapsed together. Omitted when absent (wire zero value).
- `alertAction`: Alert lifecycle step; `none` for a one-off message.
- `alertKey`: Alert this message opens or closes; required unless `alertAction` is `none`. Omitted when absent (wire zero value).
- `sensitive`: True when the body carries a secret (an account-mail link): the plugin and SDKs must never log it.
- `libraryOrigin`: The library's home page (`https://library.example.com/`), built from its public origin like `link`; absent when no public origin is set. Email footers link to it. Omitted when absent (wire zero value).
- `unsubscribeUrl`: One-click unsubscribe link (RFC 8058) for a patron notification sent to one patron's personal address, built from the public origin like `link`: a POST of `List-Unsubscribe=One-Click` to it turns this notification type off at this address, and a GET shows a confirmation page. Absent for channel destinations, account mail and when the public origin is not set or not `https`. Email notifiers put it in `List-Unsubscribe` with `List- Unsubscribe-Post` and link it from the footer. The URL is a credential (its token turns the type off without signing in): the plugin and SDKs must never log it, even when `sensitive` is false. Omitted when absent (wire zero value).

### NotifyDestination

```python
class NotifyDestination(TypedDict)
```

Where a `Notifier.send` goes.

**Attributes**

- `kind`: Channel or personal destination.
- `destinationId`: Host id of the destination, stable across sends.
- `addressJson`: Personal address as a JSON object of the fields the manifest's `[[notifier.address_fields]]` declare; empty for a channel. At most `maxNotifierAddressBytes`. May hold secrets; never logged.

### MessageThemeLogo

```python
class MessageThemeLogo(TypedDict)
```

Logo of a `MessageTheme`: a lockup drawn in place of the Bookclerk mark and
name at the top of a message.

**Attributes**

- `png`: The PNG, at most `maxMessageThemeLogoBytes`; empty when the theme has no logo. The host checked that it is one still image of `width` by `height` pixels. Send it inside the message; there is no URL to link to.
- `width`: Width in pixels, at most 1024.
- `height`: Height in pixels, 30 to 1024.
- `alt`: What the logo says, for readers that do not show it.

### MessageTheme

```python
class MessageTheme(TypedDict)
```

How the library's administrator wants messages to look: values the host
read from the library's theme and checked, for a notifier that lays its
messages out. It is the same for every recipient and says nothing about
them.

Colours are `#rrggbb` in lower case. Font stacks are CSS `font-family`
lists that end in a generic family; no font is fetched for them.

**Attributes**

- `revision`: SHA-256 of the frozen theme, in lower-case hex. Empty when the host gives no theme: every other value is then unset, and the notifier uses its own look.
- `name`: The theme's name.
- `page`: Behind everything.
- `card`: Behind the message.
- `panel`: Behind an introduction or aside.
- `text`: Body text and headings.
- `mutedText`: Secondary text and the footer.
- `accent`: The rule across the card's top.
- `line`: Hairlines between fields.
- `buttonBackground`: The button's fill.
- `buttonText`: The button's label.
- `headingFont`: Font stack of headings.
- `bodyFont`: Font stack of everything else.
- `cornerRadiusPx`: Corner radius of cards and buttons, in pixels.
- `logo`: Logo, when the theme has one.

### NotifySendParams

```python
class NotifySendParams(TypedDict)
```

Params of `Notifier.send`.

**Attributes**

- `message`: What to send.
- `destination`: Where to send it.
- `recipients`: Recipient keys this attempt is for: the ones an earlier `NotifySent` said were deferred or left unanswered. Empty sends to every recipient. A plugin that never answers recipients never gets any.
- `theme`: How the library's messages look.

### NotifyRecipientResult

```python
class NotifyRecipientResult(TypedDict)
```

What happened to one recipient of a message with several.

**Attributes**

- `recipient`: The plugin's own stable key for the recipient, at most `maxNotifyRecipientKeyBytes` of printable ASCII without spaces. Never the address itself: it is stored in the delivery log.
- `label`: Masked name for administrators (`a***@example.com`); at most `maxNotificationTitleBytes`.
- `state`: How far this recipient's copy got.
- `code`: Short machine code of the answer (`550 5.1.1`), at most `maxNotifyCodeBytes` of letters, digits, spaces, `.`, `_` and `-`; never the service's own text. Omitted when absent (wire zero value).

### NotifySent

```python
class NotifySent(TypedDict)
```

Success payload of `Notifier.send`.

**Attributes**

- `providerId`: The service's id for the message, when it gives one. Delivery reports name the message by it or by `messageId`. Omitted when absent (wire zero value).
- `place`: Where the message landed, as `service:kind:id` (`discord:channel:1234`), when the service says. The library keeps it so another plugin that posts there can tell what is already there. Never a secret, and never the address the message was sent through. Omitted when absent (wire zero value).
- `state`: How far the message got. Ignored when `recipients` is not empty. `deferred` and `rejected` are not valid here.
- `messageId`: The id the plugin itself gave the message (an email's `Message-ID`), the same on every attempt with one `notificationId`. It correlates copies and reports; it does not stop a service from delivering twice. Omitted when absent (wire zero value).
- `recipients`: One entry per recipient tried, at most `maxNotifyRecipients`; empty when the destination is a single recipient the plugin does not name.

### NotifyDeliveryReport

```python
class NotifyDeliveryReport(TypedDict)
```

One report about one message.

**Attributes**

- `eventId`: The service's id for this report, at most `maxNotificationFieldBytes`; the host applies each id once per instance.
- `kind`: What happened.
- `message`: The `providerId` or `messageId` the send answered.
- `recipient`: The recipient key it is about; absent for the whole message. Omitted when absent (wire zero value).
- `code`: Short machine code, as `NotifyRecipientResult.code`. Omitted when absent (wire zero value).
- `occurredAtMs`: When the service says it happened, in Unix milliseconds; zero when it does not say. The host never stores a time in the future.

### NotifyReportParams

```python
class NotifyReportParams(TypedDict)
```

Params of `NotificationRaiser.report`.

**Attributes**

- `reports`: 1 to `maxNotifyReports` reports.

### NotifyReported

```python
class NotifyReported(TypedDict)
```

Success payload of `NotificationRaiser.report`.

**Attributes**

- `recorded`: Reports that changed the delivery log.
- `ignored`: Reports that changed nothing: repeats, or older news than the log has.
- `unmatched`: `eventId`s that name no message this instance sent. A report can outrun the `send` it is about, so offer these again later (leave the webhook delivery unacknowledged) before giving up.

### NotifyReportReplyOk

```python
class NotifyReportReplyOk(TypedDict)
```

`NotifyReportReply` member `ok`.

The reports were read.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: The reports were read.

### NotifyReportReplyErr

```python
class NotifyReportReplyErr(TypedDict)
```

`NotifyReportReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### NotifySendReplyOk

```python
class NotifySendReplyOk(TypedDict)
```

`NotifySendReply` member `ok`.

Delivered.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Delivered.

### NotifySendReplyErr

```python
class NotifySendReplyErr(TypedDict)
```

`NotifySendReply` member `err`.

Typed failure; `rate_limited`, `unavailable`, `deadline_exceeded` and `cancelled` are retried.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `rate_limited`, `unavailable`, `deadline_exceeded` and `cancelled` are retried.

### NotifyValidateParams

```python
class NotifyValidateParams(TypedDict)
```

Params of `Notifier.validateDestination`.

**Attributes**

- `addressJson`: Address document as the patron entered it; at most `maxNotifierAddressBytes`.

### NotifyValidated

```python
class NotifyValidated(TypedDict)
```

Success payload of `Notifier.validateDestination`.

**Attributes**

- `addressJson`: Normalised address document the host saves; at most `maxNotifierAddressBytes`.
- `label`: Short label shown to the patron (`a***@example.com`); never a secret. Omitted when absent (wire zero value).

### NotifyValidateReplyOk

```python
class NotifyValidateReplyOk(TypedDict)
```

`NotifyValidateReply` member `ok`.

Accepted, normalised address.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Accepted, normalised address.

### NotifyValidateReplyErr

```python
class NotifyValidateReplyErr(TypedDict)
```

`NotifyValidateReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### NotifyDeliverabilityParams

```python
class NotifyDeliverabilityParams(TypedDict)
```

Params of `Notifier.checkDeliverability`.

**Attributes**

- `message`: The host's `test` notification, rendered as a real one is, so the checkers score the plugin's real output.
- `theme`: How the library's messages look, as `Notifier.send` gets it.

### NotifyDeliverabilityCheck

```python
class NotifyDeliverabilityCheck(TypedDict)
```

One checker's result.

**Attributes**

- `service`: Service name (`Postmark spam check`); at most `maxNotificationTitleBytes`.
- `outcome`: How it came out.
- `summary`: One-line result (`SpamAssassin score 0.8; under 5 passes`); at most `maxNotificationFieldBytes`.
- `reportUrl`: Absolute `https` link to the service's full report, when it has one. Omitted when absent (wire zero value).

### NotifyDeliverabilityAdvice

```python
class NotifyDeliverabilityAdvice(TypedDict)
```

One thing the operator can do, merged from every check.

**Attributes**

- `outcome`: `failed` is a fix, `warning` an improvement, `passed` what is already right; never `skipped`.
- `title`: Short heading; at most `maxNotificationTitleBytes`.
- `detail`: What to change and where; at most `maxNotificationFieldBytes`.
- `sources`: The `service` names of the checks that raised it.

### NotifyDeliverabilityReport

```python
class NotifyDeliverabilityReport(TypedDict)
```

Success payload of `Notifier.checkDeliverability`.

**Attributes**

- `checks`: One entry per checker, at most `maxDeliverabilityChecks`.
- `advice`: Merged advice, most urgent first; at most `maxDeliverabilityAdvice`.

### NotifyDeliverabilityReplyOk

```python
class NotifyDeliverabilityReplyOk(TypedDict)
```

`NotifyDeliverabilityReply` member `ok`.

The report.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: The report.

### NotifyDeliverabilityReplyErr

```python
class NotifyDeliverabilityReplyErr(TypedDict)
```

`NotifyDeliverabilityReply` member `err`.

Typed failure; `unsupported` when the plugin has no check.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `unsupported` when the plugin has no check.

### NotifyRaiseParams

```python
class NotifyRaiseParams(TypedDict)
```

Params of `NotificationRaiser.raise`.

**Attributes**

- `notificationType`: Type id from the plugin's `[[notifications.types]]` (without the plugin prefix the host adds).
- `fields`: Labelled values, at most `maxNotificationFields`.
- `patronId`: Patron the notification is for; required for a patron-audience type and must be inside the invocation's account scope; empty otherwise. Omitted when absent (wire zero value).
- `linkPath`: Path inside the library the notification links to (starts with `/`); the host prefixes the public origin. Omitted when absent (wire zero value).
- `groupKey`: Messages with one group key may be threaded or collapsed together. Omitted when absent (wire zero value).
- `alertAction`: Alert lifecycle step; `none` for a one-off notification.
- `alertKey`: Alert this raise opens or closes; required unless `alertAction` is `none`. Omitted when absent (wire zero value).

### NotifyRaised

```python
class NotifyRaised(TypedDict)
```

Success payload of `NotificationRaiser.raise`.

**Attributes**

- `notificationId`: Host-assigned notification id.

### NotifyRaiseReplyOk

```python
class NotifyRaiseReplyOk(TypedDict)
```

`NotifyRaiseReply` member `ok`.

Accepted by the router.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Accepted by the router.

### NotifyRaiseReplyErr

```python
class NotifyRaiseReplyErr(TypedDict)
```

`NotifyRaiseReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### DataPoint

```python
class DataPoint(TypedDict)
```

One data point, shaped like Workers Analytics Engine's
`writeDataPoint({ blobs, doubles, indexes })`.

**Attributes**

- `blobs`: Dimensions, `blob1` onwards; at most `maxDataPointBlobs`, together at most `maxDataPointBlobBytes`.
- `doubles`: Numeric values, `double1` onwards; at most `maxDataPointDoubles`, each finite.
- `indexes`: The sampling key; at most `maxDataPointIndexes`, at most `maxDataPointIndexBytes`.

### DataPointValueNull

```python
class DataPointValueNull(TypedDict)
```

`DataPointValue` member `null`.

No value (JavaScript `null`).

**Attributes**

- `kind`: Always `"null"`.

### DataPointValueText

```python
class DataPointValueText(TypedDict)
```

`DataPointValue` member `text`.

A UTF-8 string.

**Attributes**

- `kind`: Always `"text"`.
- `value`: A UTF-8 string.

### DataPointValueBytes

```python
class DataPointValueBytes(TypedDict)
```

`DataPointValue` member `bytes`.

Bytes (JavaScript `ArrayBuffer`).

**Attributes**

- `kind`: Always `"bytes"`.
- `value`: Bytes (JavaScript `ArrayBuffer`).

### DataPointsWritten

```python
class DataPointsWritten(TypedDict)
```

Success payload of `MetricsDataset.writeDataPoints`.

**Attributes**

- `accepted`: Points accepted: kept, sampled out, or dropped because metrics are off.

### WriteDataPointsReplyOk

```python
class WriteDataPointsReplyOk(TypedDict)
```

`WriteDataPointsReply` member `ok`.

The points were accepted.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: The points were accepted.

### WriteDataPointsReplyErr

```python
class WriteDataPointsReplyErr(TypedDict)
```

`WriteDataPointsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### AiModel

```python
class AiModel(TypedDict)
```

One model an `ai` plugin serves.

**Attributes**

- `modelId`: Model id within the plugin (`bekko-a8m`): lowercase letters, digits, `.`, `_` and `-`. Callers name it `@<plugin id>/<model id>`; the whole name is at most `maxAiModelNameBytes`.
- `task`: The model's one task.
- `revision`: Digest of everything that decides the output: weights, tokenizer and the language packs loaded. Outputs are comparable only when it matches.
- `dimensions`: Text embeddings: numbers per vector, at most `maxAiEmbedDimensions`. Omitted when absent (wire zero value).
- `maxTokens`: Text embeddings: tokens read from one text; the rest is cut off. Omitted when absent (wire zero value).
- `languages`: BCP 47 tags of the languages the model is loaded for, at most `maxAiLanguages`; empty when it has no language packs. For speech to text, the languages the model transcribes; empty when it does not say.
- `maxAudioMs`: Speech to text: longest audio one run takes, in milliseconds, at most the length `maxAiSpeechAudioBytes` holds. A caller cuts longer audio into pieces. Omitted when absent (wire zero value).
- `wordTimes`: Speech to text: whether a reply carries `AiSpeechToTextOutput.words`.

### AiModelList

```python
class AiModelList(TypedDict)
```

Success payload of `AiModels.models`.

**Attributes**

- `models`: Served models, at most `maxAiModels`, each `modelId` once.

### AiModelsReplyOk

```python
class AiModelsReplyOk(TypedDict)
```

`AiModelsReply` member `ok`.

The served models.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: The served models.

### AiModelsReplyErr

```python
class AiModelsReplyErr(TypedDict)
```

`AiModelsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### AiEmbedText

```python
class AiEmbedText(TypedDict)
```

One text to embed.

**Attributes**

- `text`: The text, at most `maxAiEmbedTextBytes`; never empty.
- `role`: Document or query.

### AiTextEmbeddingsInput

```python
class AiTextEmbeddingsInput(TypedDict)
```

Input of the `textEmbeddings` task.

**Attributes**

- `texts`: Texts to embed, 1 to `maxAiEmbedTexts`.

### AiTextEmbeddingsOutput

```python
class AiTextEmbeddingsOutput(TypedDict)
```

Output of the `textEmbeddings` task.

**Attributes**

- `dimensions`: Numbers per vector; equals the model's `AiModel.dimensions`.
- `vectors`: One vector per input text, in input order: `dimensions` little-endian IEEE 754 32-bit floats each, concatenated. Every number is finite.
- `revision`: `AiModel.revision` of the model that made the vectors.
- `fallbacks`: Indexes (into the input texts, ascending, each once) of the texts where the tokenizer met text outside the loaded language packs and fell back to smaller pieces; such a vector should be recomputed after the missing pack is added.

### AiSpeechToTextInput

```python
class AiSpeechToTextInput(TypedDict)
```

Input of the `speechToText` task: one stretch of audio.

**Attributes**

- `audio`: The audio: one channel of signed 16-bit little-endian samples at `aiSpeechSampleRateHz`. At least one sample, a whole number of samples, at most `maxAiSpeechAudioBytes` and no longer than the model's `AiModel.maxAudioMs`.
- `language`: BCP 47 tag of the language spoken, when the caller knows it. Empty lets the model decide. A model may ignore it. Omitted when absent (wire zero value).
- `hints`: Names and unusual words likely to be spoken (an author, a character), to help the model spell them. At most `maxAiSpeechHints`, each 1 to `maxAiSpeechHintBytes` bytes with no control character. A model may ignore them.

### AiSpeechWord

```python
class AiSpeechWord(TypedDict)
```

One word of an `AiSpeechToTextOutput`, with when it was spoken.

**Attributes**

- `text`: The word as written, with any punctuation attached to it: 1 to `maxAiSpeechWordBytes` bytes, no control character.
- `startMs`: When the word starts, in milliseconds from the start of the audio.
- `endMs`: When the word ends, in milliseconds from the start of the audio; not before `startMs` and not after the end of the audio.

### AiSpeechToTextOutput

```python
class AiSpeechToTextOutput(TypedDict)
```

Output of the `speechToText` task.

**Attributes**

- `text`: What was said, as one line: at most `maxAiSpeechTextBytes` bytes, no control character. Empty when the audio holds no speech.
- `words`: The words of `text` in spoken order, at most `maxAiSpeechWords`, with start times that never go back. Empty when the model's `AiModel.wordTimes` is false.
- `language`: BCP 47 tag of the language the model wrote; empty when it does not say. Omitted when absent (wire zero value).
- `revision`: `AiModel.revision` of the model that wrote the text.
- `confidence`: How sure the model is of the text, 1 (a guess) to 100 (certain); absent when the model gives no figure. Omitted when absent (wire zero value).

### AiInput

```python
class AiInput(TypedDict)
```

Input to one model run: one field per `AiTask`, and exactly one is set
(the others are null). A new task appends a field.

**Attributes**

- `textEmbeddings`: `textEmbeddings` task.
- `speechToText`: `speechToText` task.

### AiOutput

```python
class AiOutput(TypedDict)
```

Output of one model run: one field per `AiTask`, and exactly one is set
(the others are null). A new task appends a field.

**Attributes**

- `textEmbeddings`: `textEmbeddings` task.
- `speechToText`: `speechToText` task.

### AiRunParams

```python
class AiRunParams(TypedDict)
```

Params of `AiModels.run` and `AiRunner.run`.

**Attributes**

- `model`: On `AiModels.run`, the plugin's own `AiModel.modelId`. On `AiRunner.run`, `@<plugin id>/<model id>` or a task alias (`@library/text-embeddings`: the model the library chose for the task).
- `input`: The input; the field set must match the model's task.

### AiRunOk

```python
class AiRunOk(TypedDict)
```

Success payload of a model run.

**Attributes**

- `output`: The output; the field set matches the model's task.
- `model`: Full name of the model that ran (`@<plugin id>/<model id>`), so a caller that used a task alias knows what answered. Set by the host on `AiRunner.run`; empty on `AiModels.run`. Omitted when absent (wire zero value).

### AiRunReplyOk

```python
class AiRunReplyOk(TypedDict)
```

`AiRunReply` member `ok`.

The model ran.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: The model ran.

### AiRunReplyErr

```python
class AiRunReplyErr(TypedDict)
```

`AiRunReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### BookRef

```python
class BookRef(TypedDict)
```

Names one book. Exactly one of `workId`, `editionId`, `productId`, `asin` and
`isbn` is set; a title never names a book, as two books can share one.

**Attributes**

- `workId`: The library's work id, as events carry it. Omitted when absent (wire zero value).
- `editionId`: The library's edition id, as events carry it. Omitted when absent (wire zero value).
- `productId`: A store's product id. Omitted when absent (wire zero value).
- `pluginKey`: With `productId`: plugin key of the store it belongs to (`platform:bookclerk/source-chirp`); absent means the calling plugin. Omitted when absent (wire zero value).
- `asin`: Audible ASIN of an edition. Omitted when absent (wire zero value).
- `isbn`: ISBN-10 or ISBN-13 of an edition. One that sits on several works names none of them. Omitted when absent (wire zero value).

### WishAdd

```python
class WishAdd(TypedDict)
```

Wishes for a book. The one change that may name a book the library does not
know: by `asin`, `isbn` or `productId`, which the host then looks up in the
stores.

**Attributes**

- `book`: The book.
- `title`: Title to show until the stores answer, at most `maxWishTextBytes`; ignored for a book the library knows. Stores are asked by the book's ids only. Omitted when absent (wire zero value).
- `authors`: Authors to show until the stores answer, at most `maxWishTextBytes`; ignored for a book the library knows. Omitted when absent (wire zero value).

### ActivityFollowRef

```python
class ActivityFollowRef(TypedDict)
```

One followed series or person.

**Attributes**

- `kind`: Whether it is a series or a person.
- `id`: The library's series or person id, as events carry it.

### PositionSet

```python
class PositionSet(TypedDict)
```

Sets how far a patron is in an edition.

**Attributes**

- `book`: The book. An edition is the clearest name; for a work, the host takes the edition the patron last played, or else its first.
- `positionMs`: Milliseconds from the start of the library's copy.
- `changedAtUnixMs`: When the patron got there; 0 or a time in the future means now. Omitted when absent (wire zero value).

### FinishedSet

```python
class FinishedSet(TypedDict)
```

Marks a book finished, or not finished again.

**Attributes**

- `book`: The book.
- `finished`: Whether the patron finished it.
- `changedAtUnixMs`: When that changed; 0 or a time in the future means now. Omitted when absent (wire zero value).

### ReadingStatusSet

```python
class ReadingStatusSet(TypedDict)
```

Puts a book on a shelf, or takes it off.

**Attributes**

- `book`: The book.
- `status`: The shelf; `none` takes the book off every shelf, and `unknown` is refused. `read` also marks the book finished.
- `startedOn`: The day the patron started, `YYYY-MM-DD`; absent keeps the one stored. Omitted when absent (wire zero value).
- `finishedOn`: The day the patron finished, `YYYY-MM-DD`; absent keeps the one stored. Omitted when absent (wire zero value).
- `changedAtUnixMs`: When that changed; 0 or a time in the future means now. Omitted when absent (wire zero value).

### RatingSet

```python
class RatingSet(TypedDict)
```

Rates a book in stars: 0.5 to 5 in half steps. A rating left out is kept; at
least one is set.

**Attributes**

- `book`: The book.
- `overall`: The book overall. Omitted when absent (wire zero value).
- `performance`: The narration. Omitted when absent (wire zero value).
- `story`: The story. Omitted when absent (wire zero value).
- `changedAtUnixMs`: When the patron rated it; 0 or a time in the future means now. Omitted when absent (wire zero value).

### ReviewSet

```python
class ReviewSet(TypedDict)
```

Writes a patron's review. It stays in the library: a plugin can never turn
on "Also post on" for a store.

**Attributes**

- `book`: The book.
- `title`: Headline, plain text, at most `maxReviewTitleBytes`. Omitted when absent (wire zero value).
- `text`: The review, plain text, at most `maxReviewTextBytes`.
- `changedAtUnixMs`: When the patron wrote it; 0 or a time in the future means now. Omitted when absent (wire zero value).

### ActivityRemove

```python
class ActivityRemove(TypedDict)
```

Removes a patron's ratings or review of a book.

**Attributes**

- `book`: The book.
- `changedAtUnixMs`: When it was removed; 0 or a time in the future means now. Omitted when absent (wire zero value).

### ActivityChangeAddWish

```python
class ActivityChangeAddWish(TypedDict)
```

`ActivityChange` member `addWish`.

Wish for a book (`activity.wishlist:write`).

**Attributes**

- `kind`: Always `"addWish"`.
- `value`: Wish for a book (`activity.wishlist:write`).

### ActivityChangeRemoveWish

```python
class ActivityChangeRemoveWish(TypedDict)
```

`ActivityChange` member `removeWish`.

Stop wishing for a book (`activity.wishlist:write`).

**Attributes**

- `kind`: Always `"removeWish"`.
- `value`: Stop wishing for a book (`activity.wishlist:write`).

### ActivityChangeAddFollow

```python
class ActivityChangeAddFollow(TypedDict)
```

`ActivityChange` member `addFollow`.

Follow a series or a person (`activity.follows:write`).

**Attributes**

- `kind`: Always `"addFollow"`.
- `value`: Follow a series or a person (`activity.follows:write`).

### ActivityChangeRemoveFollow

```python
class ActivityChangeRemoveFollow(TypedDict)
```

`ActivityChange` member `removeFollow`.

Stop following one (`activity.follows:write`).

**Attributes**

- `kind`: Always `"removeFollow"`.
- `value`: Stop following one (`activity.follows:write`).

### ActivityChangeSetPosition

```python
class ActivityChangeSetPosition(TypedDict)
```

`ActivityChange` member `setPosition`.

Set how far the patron is (`activity.progress:write`).

**Attributes**

- `kind`: Always `"setPosition"`.
- `value`: Set how far the patron is (`activity.progress:write`).

### ActivityChangeSetFinished

```python
class ActivityChangeSetFinished(TypedDict)
```

`ActivityChange` member `setFinished`.

Mark a book finished or not (`activity.progress:write`).

**Attributes**

- `kind`: Always `"setFinished"`.
- `value`: Mark a book finished or not (`activity.progress:write`).

### ActivityChangeSetReadingStatus

```python
class ActivityChangeSetReadingStatus(TypedDict)
```

`ActivityChange` member `setReadingStatus`.

Put a book on a shelf (`activity.progress:write`).

**Attributes**

- `kind`: Always `"setReadingStatus"`.
- `value`: Put a book on a shelf (`activity.progress:write`).

### ActivityChangeSetRating

```python
class ActivityChangeSetRating(TypedDict)
```

`ActivityChange` member `setRating`.

Rate a book (`activity.ratings:write`).

**Attributes**

- `kind`: Always `"setRating"`.
- `value`: Rate a book (`activity.ratings:write`).

### ActivityChangeRemoveRating

```python
class ActivityChangeRemoveRating(TypedDict)
```

`ActivityChange` member `removeRating`.

Remove the ratings of a book (`activity.ratings:write`).

**Attributes**

- `kind`: Always `"removeRating"`.
- `value`: Remove the ratings of a book (`activity.ratings:write`).

### ActivityChangeSetReview

```python
class ActivityChangeSetReview(TypedDict)
```

`ActivityChange` member `setReview`.

Write a review (`activity.reviews:write`).

**Attributes**

- `kind`: Always `"setReview"`.
- `value`: Write a review (`activity.reviews:write`).

### ActivityChangeRemoveReview

```python
class ActivityChangeRemoveReview(TypedDict)
```

`ActivityChange` member `removeReview`.

Remove a review (`activity.reviews:write`).

**Attributes**

- `kind`: Always `"removeReview"`.
- `value`: Remove a review (`activity.reviews:write`).

### ActivityEdit

```python
class ActivityEdit(TypedDict)
```

Params of `Activity.change`.

**Attributes**

- `patronId`: The patron to act for, as events and `Patrons` name them. A patron that is disabled or does not exist is refused.
- `change`: The change.

### ActivityChanged

```python
class ActivityChanged(TypedDict)
```

Success payload of `Activity.change`.

**Attributes**

- `outcome`: What came of it.

### ActivityChangeReplyOk

```python
class ActivityChangeReplyOk(TypedDict)
```

`ActivityChangeReply` member `ok`.

What came of the change.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: What came of the change.

### ActivityChangeReplyErr

```python
class ActivityChangeReplyErr(TypedDict)
```

`ActivityChangeReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ActivityQuery

```python
class ActivityQuery(TypedDict)
```

Params of `Activity.list`.

**Attributes**

- `kind`: The kind of entry.
- `patronId`: Only this patron's entries. Needs the kind's `.identity` scope. Omitted when absent (wire zero value).
- `workId`: Only entries about this work (`ActivityPage` entries carry the id); not for follows. Omitted when absent (wire zero value).
- `cursor`: `ActivityPage.cursor` of the page before; absent starts over. Omitted when absent (wire zero value).
- `limit`: Most entries to return, at most `maxActivityPage`; 0 means that many. Omitted when absent (wire zero value).

### WishEntry

```python
class WishEntry(TypedDict)
```

An open wish.

**Attributes**

- `patronId`: Who wishes; absent without `activity.wishlist.identity:read`, and for a wish of the library's own. Omitted when absent (wire zero value).
- `workId`: The library's work id.
- `editionId`: The edition wished for, when the wish names one. Omitted when absent (wire zero value).
- `title`: The book's title.
- `authors`: Its authors, comma-separated. Omitted when absent (wire zero value).
- `asin`: Its Audible ASIN. Omitted when absent (wire zero value).
- `isbn`: Its ISBN. Omitted when absent (wire zero value).
- `createdAtUnixMs`: When the wish was made.

### FollowEntry

```python
class FollowEntry(TypedDict)
```

A follow.

**Attributes**

- `patronId`: Who follows; absent without `activity.follows.identity:read`, and for a follow of the library's own. Omitted when absent (wire zero value).
- `follow`: What is followed.
- `name`: Its name.
- `createdAtUnixMs`: When the follow was made.

### ProgressEntry

```python
class ProgressEntry(TypedDict)
```

How far a patron is in one edition.

**Attributes**

- `patronId`: Who; absent without `activity.progress.identity:read`. Omitted when absent (wire zero value).
- `workId`: The edition's work; absent only while the edition moves between works. Omitted when absent (wire zero value).
- `editionId`: The edition.
- `positionMs`: Milliseconds from the start of the library's copy.
- `durationMs`: The copy's length in milliseconds, when known. Omitted when absent (wire zero value).
- `finished`: Whether they reached its end.
- `changedAtUnixMs`: When it last changed.

### ReadingStatusEntry

```python
class ReadingStatusEntry(TypedDict)
```

The shelf a book is on for a patron.

**Attributes**

- `patronId`: Who; absent without `activity.progress.identity:read`. Omitted when absent (wire zero value).
- `workId`: The book.
- `status`: The shelf; `none` when it is on none.
- `finished`: Whether they finished the book.
- `startedOn`: The day they started, `YYYY-MM-DD`. Omitted when absent (wire zero value).
- `finishedOn`: The day they finished, `YYYY-MM-DD`. Omitted when absent (wire zero value).
- `changedAtUnixMs`: When any of these last changed.

### RatingEntry

```python
class RatingEntry(TypedDict)
```

A patron's ratings of a book, in stars.

**Attributes**

- `patronId`: Who; absent without `activity.ratings.identity:read`. Omitted when absent (wire zero value).
- `workId`: The book.
- `overall`: The book overall. Omitted when absent (wire zero value).
- `performance`: The narration. Omitted when absent (wire zero value).
- `story`: The story. Omitted when absent (wire zero value).
- `changedAtUnixMs`: When they last changed.

### ReviewEntry

```python
class ReviewEntry(TypedDict)
```

That a patron reviewed a book. The words stay in the library.

**Attributes**

- `patronId`: Who; absent without `activity.reviews.identity:read`. Omitted when absent (wire zero value).
- `workId`: The book.
- `changedAtUnixMs`: When the review last changed.

### ActivityEntryWish

```python
class ActivityEntryWish(TypedDict)
```

`ActivityEntry` member `wish`.

`ActivityKind.wish`.

**Attributes**

- `kind`: Always `"wish"`.
- `value`: `ActivityKind.wish`.

### ActivityEntryFollow

```python
class ActivityEntryFollow(TypedDict)
```

`ActivityEntry` member `follow`.

`ActivityKind.follow`.

**Attributes**

- `kind`: Always `"follow"`.
- `value`: `ActivityKind.follow`.

### ActivityEntryProgress

```python
class ActivityEntryProgress(TypedDict)
```

`ActivityEntry` member `progress`.

`ActivityKind.progress`.

**Attributes**

- `kind`: Always `"progress"`.
- `value`: `ActivityKind.progress`.

### ActivityEntryReadingStatus

```python
class ActivityEntryReadingStatus(TypedDict)
```

`ActivityEntry` member `readingStatus`.

`ActivityKind.readingStatus`.

**Attributes**

- `kind`: Always `"readingStatus"`.
- `value`: `ActivityKind.readingStatus`.

### ActivityEntryRating

```python
class ActivityEntryRating(TypedDict)
```

`ActivityEntry` member `rating`.

`ActivityKind.rating`.

**Attributes**

- `kind`: Always `"rating"`.
- `value`: `ActivityKind.rating`.

### ActivityEntryReview

```python
class ActivityEntryReview(TypedDict)
```

`ActivityEntry` member `review`.

`ActivityKind.review`.

**Attributes**

- `kind`: Always `"review"`.
- `value`: `ActivityKind.review`.

### ActivityPage

```python
class ActivityPage(TypedDict)
```

Success payload of `Activity.list`.

**Attributes**

- `entries`: The entries, in a stable order that says nothing about who they belong to.
- `cursor`: Pass it to read the next page; absent on the last one. Omitted when absent (wire zero value).

### ActivityListReplyOk

```python
class ActivityListReplyOk(TypedDict)
```

`ActivityListReply` member `ok`.

One page.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: One page.

### ActivityListReplyErr

```python
class ActivityListReplyErr(TypedDict)
```

`ActivityListReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### PatronListParams

```python
class PatronListParams(TypedDict)
```

Params of `Patrons.list`.

**Attributes**

- `cursor`: `PatronPage.cursor` of the page before; absent starts over. Omitted when absent (wire zero value).
- `limit`: Most patrons to return, at most `maxActivityPage`; 0 means that many. Omitted when absent (wire zero value).

### PatronEntry

```python
class PatronEntry(TypedDict)
```

One patron of the library.

**Attributes**

- `patronId`: Their id, as events and `Activity` name them.
- `name`: The name the library shows for them.

### PatronPage

```python
class PatronPage(TypedDict)
```

Success payload of `Patrons.list`.

**Attributes**

- `patrons`: Active patrons, in id order.
- `cursor`: Pass it to read the next page; absent on the last one. Omitted when absent (wire zero value).

### PatronListReplyOk

```python
class PatronListReplyOk(TypedDict)
```

`PatronListReply` member `ok`.

One page.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: One page.

### PatronListReplyErr

```python
class PatronListReplyErr(TypedDict)
```

`PatronListReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### PatronLinkParams

```python
class PatronLinkParams(TypedDict)
```

Params of `Patrons.linkUrl`.

**Attributes**

- `externalId`: The outside account's own id, such as a Discord user id; at most `maxPatronExternalIdBytes`. The patron never sees it.
- `label`: How the patron knows that account, such as a user name; at most `maxPatronLinkLabelBytes`. Shown where they confirm.

### PatronLinkUrl

```python
class PatronLinkUrl(TypedDict)
```

Success payload of `Patrons.linkUrl`.

**Attributes**

- `url`: The address to hand to the person, privately: whoever opens it first and signs in is linked. It works once.
- `expiresAtUnixMs`: When it stops working.

### PatronLinkUrlReplyOk

```python
class PatronLinkUrlReplyOk(TypedDict)
```

`PatronLinkUrlReply` member `ok`.

The address.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: The address.

### PatronLinkUrlReplyErr

```python
class PatronLinkUrlReplyErr(TypedDict)
```

`PatronLinkUrlReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### PatronLinked

```python
class PatronLinked(TypedDict)
```

Success payload of `Patrons.linked`.

**Attributes**

- `patronId`: The linked patron; absent when the account is linked to nobody, or to a patron who is disabled. Omitted when absent (wire zero value).

### PatronLinkedReplyOk

```python
class PatronLinkedReplyOk(TypedDict)
```

`PatronLinkedReply` member `ok`.

The link, or none.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: The link, or none.

### PatronLinkedReplyErr

```python
class PatronLinkedReplyErr(TypedDict)
```

`PatronLinkedReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### LinkCodeMade

```python
class LinkCodeMade(TypedDict)
```

JSON body of the message the host puts on the queue `[link_codes]` names
when someone makes a code. It never carries the code itself: a plugin whose
service must recognize the code compares hashes.

**Attributes**

- `kind`: Whom the code is for.
- `codeHash`: SHA-256 of the code's `linkCodeChars` capital characters, as unpadded base64url.
- `expiresAtUnixMs`: When the code stops working.

### RedeemCodeParams

```python
class RedeemCodeParams(TypedDict)
```

Params of `Patrons.redeemCode`. Exactly one of `code` and `codeHash` is set.

**Attributes**

- `kind`: Whom the code must be for; one for the other is `not_found`.
- `code`: The code as the person typed it: spaces, hyphens and small letters do not matter, and `O`, `I` and `L` read as digits. Omitted when absent (wire zero value).
- `codeHash`: The code's hash instead, as `LinkCodeMade.codeHash`. Omitted when absent (wire zero value).
- `externalId`: For a patron's code, the own id of the account it was typed from (`PatronLinkParams.externalId`); absent for a library's. Omitted when absent (wire zero value).
- `label`: For a patron's code, how the patron knows that account (`PatronLinkParams.label`); absent for a library's. Omitted when absent (wire zero value).

### CodeRedeemed

```python
class CodeRedeemed(TypedDict)
```

Success payload of `Patrons.redeemCode`.

**Attributes**

- `patronId`: The patron the account is now linked to; absent for a library's code. Omitted when absent (wire zero value).

### RedeemCodeReplyOk

```python
class RedeemCodeReplyOk(TypedDict)
```

`RedeemCodeReply` member `ok`.

The code was used up.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: The code was used up.

### RedeemCodeReplyErr

```python
class RedeemCodeReplyErr(TypedDict)
```

`RedeemCodeReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### SocketFrameText

```python
class SocketFrameText(TypedDict)
```

`SocketFrame` member `text`.

Text message, UTF-8.

**Attributes**

- `kind`: Always `"text"`.
- `value`: Text message, UTF-8.

### SocketFrameBinary

```python
class SocketFrameBinary(TypedDict)
```

`SocketFrame` member `binary`.

Binary message.

**Attributes**

- `kind`: Always `"binary"`.
- `value`: Binary message.

### SocketHeader

```python
class SocketHeader(TypedDict)
```

One request header on `Sockets.connect`.

**Attributes**

- `name`: Header name; the broker refuses hop-by-hop and WebSocket handshake names.
- `value`: Header value. May carry a credential: the host never logs it.

### SocketAutoResponse

```python
class SocketAutoResponse(TypedDict)
```

A heartbeat the broker answers itself: when `request` arrives byte for byte,
it sends `response` and does not wake the guest.

**Attributes**

- `request`: Frame to match, at most `maxSocketAutoResponseBytes`.
- `response`: Frame to send back, at most `maxSocketAutoResponseBytes`.

### SocketFrameMatchExact

```python
class SocketFrameMatchExact(TypedDict)
```

`SocketFrameMatch` member `exact`.

The same frame, byte for byte.

**Attributes**

- `kind`: Always `"exact"`.
- `value`: The same frame, byte for byte.

### SocketFrameMatchJson

```python
class SocketFrameMatchJson(TypedDict)
```

`SocketFrameMatch` member `json`.

A JSON object, as text. A text frame matches when it is a JSON object
whose top-level members include every member given here with an equal
value, whatever else it holds: `{"type":"pong"}` matches
`{"type":"pong","at":1700000000}`.

**Attributes**

- `kind`: Always `"json"`.
- `value`: A JSON object, as text. A text frame matches when it is a JSON object whose top-level members include every member given here with an equal value, whatever else it holds: `{"type":"pong"}` matches `{"type":"pong","at":1700000000}`.

### SocketHeartbeat

```python
class SocketHeartbeat(TypedDict)
```

A heartbeat the broker sends on a timer (`Sockets.setHeartbeat`).

The first beat goes out after a random part of the interval, then one every
interval. Setting a heartbeat again with the same interval replaces what is
sent and keeps the timer, so a guest may update a sequence number after
each message; a different interval starts the timer again.

**Attributes**

- `frame`: Frame to send, 1 to `maxSocketAutoResponseBytes` bytes. Ignored when `intervalMs` is zero.
- `intervalMs`: Time between beats, `minSocketHeartbeatMs` to `maxSocketHeartbeatMs`; zero stops the heartbeat.
- `acks`: Frames that acknowledge a beat, at most `maxSocketHeartbeatMatches`. The broker keeps them from the guest. With any here, a beat still unacknowledged when the next one is due ends the socket: the broker drops the connection and `closed` reports 1006. Empty checks nothing.
- `requests`: Frames by which the server asks for a beat at once, at most `maxSocketHeartbeatMatches`. The broker answers with `frame`, keeps them from the guest and leaves the timer alone.

### SocketConnectRequest

```python
class SocketConnectRequest(TypedDict)
```

Arguments of `Sockets.connect`.

**Attributes**

- `url`: `wss://` or `ws://` URL, at most `maxSocketUrlBytes`, or `tls://host:port` for a raw TLS byte stream (port required, nothing after it). The host must be on the plugin's network grant; a `tls://` stream needs a `tcp` grant for that host and port.
- `protocols`: Requested subprotocols, at most `maxSocketHeaders`; on a `tls://` stream, the ALPN protocol ids to offer (visible ASCII, 1 to 255 bytes).
- `headers`: Extra request headers, at most `maxSocketHeaders`; none on `tls://`.
- `autoResponses`: Heartbeats the broker answers, at most `maxSocketAutoResponses`; none on `tls://`.
- `attachment`: Initial attachment, at most `maxSocketAttachmentBytes`.
- `trustAnchors`: `tls://` only: DER root certificates, at most `maxSocketTrustAnchors` of at most `maxSocketTrustAnchorBytes` each, that the server's chain must end in instead of Mozilla's roots, for a service that signs its own (an ngrok or Cloudflare Tunnel agent endpoint). Empty uses Mozilla's.
- `serverName`: `tls://` only: the DNS name to send as SNI and to check the server's certificate against, for an endpoint reached at one name that answers for another (a Cloudflare Tunnel edge, dialed at `region1.v2.argotunnel.com` and serving `h2.cftunnel.com`). It must be on a `tcp` grant for the URL's port too, so it can't route past the grant by name. At most `maxSocketServerNameBytes`; empty uses the URL's host.

### SocketInfo

```python
class SocketInfo(TypedDict)
```

One open host-brokered socket.

**Attributes**

- `socket`: Host-minted socket id, stable for the socket's life.
- `url`: URL the socket was opened to, without credentials.
- `protocol`: Subprotocol the server chose (on `tls://`, the negotiated ALPN id); empty when none. Omitted when absent (wire zero value).
- `attachment`: Current attachment.

### SocketConnectReplyOk

```python
class SocketConnectReplyOk(TypedDict)
```

`SocketConnectReply` member `ok`.

Success: the handshake finished and the socket is open.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the handshake finished and the socket is open.

### SocketConnectReplyErr

```python
class SocketConnectReplyErr(TypedDict)
```

`SocketConnectReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### SocketList

```python
class SocketList(TypedDict)
```

Success payload of `Sockets.list`.

**Attributes**

- `sockets`: Open sockets, oldest first.

### SocketListReplyOk

```python
class SocketListReplyOk(TypedDict)
```

`SocketListReply` member `ok`.

Success: the open sockets.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the open sockets.

### SocketListReplyErr

```python
class SocketListReplyErr(TypedDict)
```

`SocketListReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### SocketMessageReplyOk

```python
class SocketMessageReplyOk(TypedDict)
```

`SocketMessageReply` member `ok`.

Success: what the guest asks of the host after the message.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: what the guest asks of the host after the message.

### SocketMessageReplyErr

```python
class SocketMessageReplyErr(TypedDict)
```

`SocketMessageReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### SocketMessageOk

```python
class SocketMessageOk(TypedDict)
```

What a guest asks of the host after handling one pushed message.

**Attributes**

- `pollEvents`: True asks the host to call `Integration.pollEvents` now, while the guest is awake, instead of at the next scheduled poll: the message announced something the poll hands over (a new user). The host ignores it for a plugin whose host schedules no poll.

### SocketMessage

```python
class SocketMessage(TypedDict)
```

Argument of `SocketHandler.message`.

**Attributes**

- `socket`: Socket the message arrived on.
- `frame`: The message.
- `attachment`: The socket's attachment when the message arrived.

### SocketClosed

```python
class SocketClosed(TypedDict)
```

Argument of `SocketHandler.closed`.

**Attributes**

- `socket`: Socket that closed; its id is not reused.
- `code`: WebSocket close code; 1006 when the connection dropped without one.
- `reason`: Close reason the peer sent; empty when none. Omitted when absent (wire zero value).
- `clean`: True when the close handshake completed.
- `attachment`: The socket's last attachment.

### OriginHeader

```python
class OriginHeader(TypedDict)
```

One header field on an `Origin.fetch` request or response.

**Attributes**

- `name`: Field name, an HTTP token; the host refuses hop-by-hop names.
- `value`: Field value, visible ASCII, spaces and tabs. May carry a credential (a cookie, an authorization): the host never logs it.

### OriginRequest

```python
class OriginRequest(TypedDict)
```

The head of one public request a relay `ingress` plugin carries
(`Origin.fetch`). Its scheme is `https` and its authority is the library's
public origin; neither is the plugin's to choose.

**Attributes**

- `method`: Request method, an HTTP token (`GET`, `PUT`, ...).
- `target`: Path and query in origin form (`/api/status?x=1`), at most `maxOriginTargetBytes`.
- `headers`: Request header fields in order, at most `maxOriginHeaders` and `maxOriginHeaderBytes`. `host` and forwarding headers are ignored.
- `clientAddress`: IP address of the client, from the provider's own connection metadata; empty when the provider gives none. Omitted when absent (wire zero value).

### OriginRefusal

```python
class OriginRefusal(TypedDict)
```

The library's answer to an `Origin.connect` it did not upgrade: an
ordinary response (`401`, `403`, `404`, ...) for the plugin to hand back
to the client.

**Attributes**

- `status`: HTTP status code, 200 to 599 and never `101`.
- `headers`: Response header fields in order, at most `maxOriginHeaders` and `maxOriginHeaderBytes`.
- `body`: Response body, at most `maxOriginRefusalBodyBytes`.

### OriginConnectedSocket

```python
class OriginConnectedSocket(TypedDict)
```

`OriginConnected` member `socket`.

The library accepted the upgrade; the socket is open in
`Bindings.sockets`. Its `protocol` is the subprotocol the library
chose.

**Attributes**

- `kind`: Always `"socket"`.
- `value`: The library accepted the upgrade; the socket is open in `Bindings.sockets`. Its `protocol` is the subprotocol the library chose.

### OriginConnectedRefused

```python
class OriginConnectedRefused(TypedDict)
```

`OriginConnected` member `refused`.

The library answered without upgrading.

**Attributes**

- `kind`: Always `"refused"`.
- `value`: The library answered without upgrading.

### OriginConnectReplyOk

```python
class OriginConnectReplyOk(TypedDict)
```

`OriginConnectReply` member `ok`.

Success: an open socket or the library's refusal.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: an open socket or the library's refusal.

### OriginConnectReplyErr

```python
class OriginConnectReplyErr(TypedDict)
```

`OriginConnectReply` member `err`.

Typed failure: the request was refused before the library saw it
(`invalid_params`, `forbidden` without `[sockets]`, `limit_exceeded`
when the instance holds `maxOriginSocketsPerInstance`) or the library
is unavailable.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure: the request was refused before the library saw it (`invalid_params`, `forbidden` without `[sockets]`, `limit_exceeded` when the instance holds `maxOriginSocketsPerInstance`) or the library is unavailable.

### IngressStarted

```python
class IngressStarted(TypedDict)
```

Success payload of `Ingress.start`.

**Attributes**

- `origin`: The public origin now serving: `https://` and a host name, no port, path or trailing slash, at most `maxIngressOriginBytes` after the scheme.

### IngressStartReplyOk

```python
class IngressStartReplyOk(TypedDict)
```

`IngressStartReply` member `ok`.

Success: the address is up.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the address is up.

### IngressStartReplyErr

```python
class IngressStartReplyErr(TypedDict)
```

`IngressStartReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### WebhookUrl

```python
class WebhookUrl(TypedDict)
```

Success payload of `Webhooks.url`.

**Attributes**

- `url`: Absolute `https://` URL; empty when the library cannot be reached from the Internet or webhooks are turned off, and the plugin should use its fallback. Omitted when absent (wire zero value).

### WebhookUrlReplyOk

```python
class WebhookUrlReplyOk(TypedDict)
```

`WebhookUrlReply` member `ok`.

Success: the URL, or none.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the URL, or none.

### WebhookUrlReplyErr

```python
class WebhookUrlReplyErr(TypedDict)
```

`WebhookUrlReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### WebhookPullRequest

```python
class WebhookPullRequest(TypedDict)
```

Arguments of `Webhooks.pull`.

**Attributes**

- `name`: `[[webhooks]]` name.
- `batchSize`: Most deliveries to lease, 1 to `maxWebhookPullBatch`.
- `visibilityTimeoutMs`: How long leased deliveries stay hidden from the next pull, in milliseconds, at most `maxWebhookVisibilityMs`; zero means one minute.

### WebhookHeader

```python
class WebhookHeader(TypedDict)
```

One request header kept with a delivery.

**Attributes**

- `name`: Lowercase header name, one the row's `headers` names or `content-type`.
- `value`: Header value as received.

### WebhookDelivery

```python
class WebhookDelivery(TypedDict)
```

One stored request, leased to the guest.

**Attributes**

- `leaseId`: Lease id for `ack`, at most `maxWebhookLeaseIdBytes`; a new one each time the delivery is pulled.
- `receivedAtUnixMs`: When the host stored the request, in Unix milliseconds.
- `attempt`: How many times this delivery has been pulled, counting this one.
- `headers`: Kept request headers, in the order the row names them.
- `body`: Request body as received, at most the row's `max_body_bytes`.

### WebhookPullPage

```python
class WebhookPullPage(TypedDict)
```

Success payload of `Webhooks.pull`.

**Attributes**

- `deliveries`: Leased deliveries, oldest first.
- `missed`: True when the host dropped deliveries for this webhook since the last pull (the waiting cap was full or a delivery expired unacknowledged): the guest should treat what it follows as incomplete.

### WebhookPullReplyOk

```python
class WebhookPullReplyOk(TypedDict)
```

`WebhookPullReply` member `ok`.

Success: the leased deliveries.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the leased deliveries.

### WebhookPullReplyErr

```python
class WebhookPullReplyErr(TypedDict)
```

`WebhookPullReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### IngressHealth

```python
class IngressHealth(TypedDict)
```

Success payload of `Ingress.health`.

**Attributes**

- `serving`: True when the address is serving.
- `detail`: Why it is not serving, for the operator; empty when serving. Omitted when absent (wire zero value).

### IngressHealthReplyOk

```python
class IngressHealthReplyOk(TypedDict)
```

`IngressHealthReply` member `ok`.

Success: the provider's view of the address.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the provider's view of the address.

### IngressHealthReplyErr

```python
class IngressHealthReplyErr(TypedDict)
```

`IngressHealthReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### WebhookAckRequest

```python
class WebhookAckRequest(TypedDict)
```

Arguments of `Webhooks.ack`.

**Attributes**

- `name`: `[[webhooks]]` name.
- `acks`: Leases whose deliveries are done and are deleted.
- `retries`: Leases whose deliveries the next pull offers again.

### WebhookDelivered

```python
class WebhookDelivered(TypedDict)
```

Argument of `WebhookHandler.delivered`.

**Attributes**

- `name`: `[[webhooks]]` name.
- `waiting`: Deliveries waiting for this webhook when the host called.

### WebhookRequest

```python
class WebhookRequest(TypedDict)
```

Argument of `WebhookHandler.respond`.

**Attributes**

- `name`: `[[webhooks]]` name.
- `receivedAtUnixMs`: When the host received the request, in Unix milliseconds.
- `deadlineUnixMs`: When the host stops waiting for the answer, in Unix milliseconds.
- `headers`: Kept request headers, in the order the row names them.
- `body`: Request body as received, at most the row's `max_body_bytes`.

### WebhookResponse

```python
class WebhookResponse(TypedDict)
```

What the host sends back to a webhook's caller. The host adds headers that
keep a browser from running or sniffing it, since the route shares the
library's origin.

**Attributes**

- `status`: HTTP status, 200 to 299 or 400 to 599.
- `contentType`: `application/json`, `text/plain`, `application/xml` or `text/xml`, with at most a `charset=utf-8` parameter. Empty only without a body. Omitted when absent (wire zero value).
- `body`: Response body, at most `maxWebhookResponseBytes`; empty for status 204.

### WebhookRespondReplyOk

```python
class WebhookRespondReplyOk(TypedDict)
```

`WebhookRespondReply` member `ok`.

Success: the response to send.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the response to send.

### WebhookRespondReplyErr

```python
class WebhookRespondReplyErr(TypedDict)
```

`WebhookRespondReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string. The caller
gets status 503 and none of the message.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string. The caller gets status 503 and none of the message.

### ProvisionGrant

```python
class ProvisionGrant(TypedDict)
```

A short-lived credential for one guided setup run. The host never stores
or logs it; the plugin uses it only during the call.

**Attributes**

- `kind`: Kind of grant.
- `token`: The token; empty for `none`. At most `maxProvisionTokenBytes`. Omitted when absent (wire zero value).
- `expiresAtUnixMs`: When the token expires (UTC Unix milliseconds); zero when unknown or it does not expire. Omitted when absent (wire zero value).

### ProvisionRequest

```python
class ProvisionRequest(TypedDict)
```

Arguments of `Provisioning.provision`.

**Attributes**

- `grant`: The operator's grant; never `none`.
- `inputsJson`: The operator's choices as a JSON object keyed by `[provisioning] inputs` setting keys (`{"bucket": "books"}`); `{}` when none were asked for.

### ProvisionedSecret

```python
class ProvisionedSecret(TypedDict)
```

One credential a guided setup returns for the host to seal.

**Attributes**

- `key`: A `secret` setting key listed in `[provisioning] outputs`.
- `value`: The credential, at most `maxProvisionSecretBytes`.

### Provisioned

```python
class Provisioned(TypedDict)
```

Success payload of `Provisioning.provision`.

**Attributes**

- `settingsJson`: Non-secret settings to store, as a JSON object keyed by setting keys listed in `[provisioning] outputs`; at most `maxProvisionSettingsBytes`.
- `secrets`: Credentials to seal; each key at most once.
- `summary`: Short lines for the setup screen ("Created bucket books"), at most `maxProvisionSummaryLines` of `maxProvisionSummaryLineBytes`. Never a credential.

### ProvisionReplyOk

```python
class ProvisionReplyOk(TypedDict)
```

`ProvisionReply` member `ok`.

Success: what to store.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: what to store.

### ProvisionReplyErr

```python
class ProvisionReplyErr(TypedDict)
```

`ProvisionReply` member `err`.

Typed failure: `invalid_params` for a refused choice, `unauthorized`
or `forbidden` when the grant cannot do what is needed.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure: `invalid_params` for a refused choice, `unauthorized` or `forbidden` when the grant cannot do what is needed.

### RefreshCredentialsParams

```python
class RefreshCredentialsParams(TypedDict)
```

Params of `ContentSource.refreshCredentials`.

**Attributes**

- `accountId`: Account whose sign-in to refresh.
- `credentials`: Decrypted credential blob for this account; never log it.
- `sourceConfig`: The instance's settings as `application/json`.
- `refreshWithinMs`: Refresh when the access token expires within this many milliseconds (`0` refreshes only an expired token; the largest value always refreshes).

### RefreshCredentialsResult

```python
class RefreshCredentialsResult(TypedDict)
```

Success payload of `ContentSource.refreshCredentials`.

**Attributes**

- `refreshedCredentials`: The account's credentials after the refresh, as in `ScanPage.refreshedCredentials`; empty when nothing changed. At most `maxRefreshedCredentialBytes`. Omitted when absent (wire zero value).
- `validUntilUnixMs`: When the access token the guest now holds expires, UTC Unix milliseconds; absent when the store does not say. Omitted when absent (wire zero value).

### RefreshCredentialsReplyOk

```python
class RefreshCredentialsReplyOk(TypedDict)
```

`RefreshCredentialsReply` member `ok`.

Success: the refreshed credentials, if any, and their expiry.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the refreshed credentials, if any, and their expiry.

### RefreshCredentialsReplyErr

```python
class RefreshCredentialsReplyErr(TypedDict)
```

`RefreshCredentialsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### DeprovisionRequest

```python
class DeprovisionRequest(TypedDict)
```

Arguments of `Provisioning.deprovision`.

**Attributes**

- `grant`: The operator's grant, or kind `none` to use the stored secrets.

### EventPollParams

```python
class EventPollParams(TypedDict)
```

Params of `RemoteLibrary.pollEvents`.

**Attributes**

- `ackFollows`: The host calls `ackEvents` with every user it passes on, so the guest keeps returning a user until it is acknowledged. False from hosts that predate `ackEvents`: the guest then treats a returned user as delivered.

### EventAckParams

```python
class EventAckParams(TypedDict)
```

Params of `RemoteLibrary.ackEvents`.

**Attributes**

- `externalUserIds`: `ExternalUser.externalUserId` of each user the host passed on.

### ListeningSessionsParams

```python
class ListeningSessionsParams(TypedDict)
```

Params of `RemoteLibrary.listeningSessions`.

**Attributes**

- `cursor`: The cursor of the last page the host stored, as the guest wrote it. Empty asks from the beginning of the history.

### ListeningSession

```python
class ListeningSession(TypedDict)
```

One stretch of listening the remote library recorded.

**Attributes**

- `sessionId`: Provider-scoped session id. The host stores one session per id: the same id sent again replaces what was stored.
- `externalUserId`: Provider-scoped user id, as `ListeningProgress.externalUserId` names it.
- `asin`: Amazon ASIN when known. Omitted when absent (wire zero value).
- `isbn`: ISBN when known. A session with no identifier the library holds is not stored. Omitted when absent (wire zero value).
- `startedAtUnixMs`: When listening began, as unix milliseconds (UTC).
- `endedAtUnixMs`: When it last moved on, as unix milliseconds (UTC); never before `startedAtUnixMs`.
- `listenedSeconds`: Time spent listening in between, in seconds; pauses do not count.

### ListeningSessionsResult

```python
class ListeningSessionsResult(TypedDict)
```

Success payload of `RemoteLibrary.listeningSessions`.

**Attributes**

- `items`: Sessions that are new or changed since the cursor; at most `maxListPage`.
- `cursor`: Opaque position after this page, at most `maxScalarBytes`. The host stores it once the page is written.
- `more`: True when the host should ask again now with the new cursor.

### ListeningSessionsReplyOk

```python
class ListeningSessionsReplyOk(TypedDict)
```

`ListeningSessionsReply` member `ok`.

Success: one page of sessions.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: one page of sessions.

### ListeningSessionsReplyErr

```python
class ListeningSessionsReplyErr(TypedDict)
```

`ListeningSessionsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ObservabilityBatch

```python
class ObservabilityBatch(TypedDict)
```

One batch of one signal, handed to an `ObservabilityDestination`
handler.

**Attributes**

- `signal`: Which signal the body carries; matches the handler called.
- `encoding`: How the body is encoded: the plugin's `[observability] encoding`.
- `body`: One OTLP export request (`ExportLogsServiceRequest`, `ExportTraceServiceRequest` or `ExportMetricsServiceRequest`) in `encoding`, or a records document for `records`, or for `tail` a JSON array of tail items whatever the encoding; already redacted. At most `maxObservabilityBatchBytes`.
- `recordCount`: Log records, spans or metric data points in `body`.
- `attempt`: Which send of this batch this is: 1 for the first, higher on a retry.
- `droppedRecords`: Records of this signal the host dropped for this destination since its previous batch (buffer full, record too large, batch given up); zero when none. Omitted when absent (wire zero value).
- `temporality`: Temporality of the sums and histograms in a metrics batch; `cumulative` for logs and traces.
- `firstTimeUnixNano`: Time of the batch's oldest record (a log's time, a span's start, a data point's time), in nanoseconds since the Unix epoch.
- `lastTimeUnixNano`: Time of the batch's newest record, in nanoseconds since the Unix epoch.

### ObservabilityPartial

```python
class ObservabilityPartial(TypedDict)
```

Some records of a batch were refused for good (OTLP partial success).

**Attributes**

- `rejectedRecords`: Records the platform refused.
- `message`: The platform's reason, at most `maxObservabilityMessageBytes`. Omitted when absent (wire zero value).

### ObservabilityRetry

```python
class ObservabilityRetry(TypedDict)
```

The platform asked for the batch again later.

**Attributes**

- `retryAfterMs`: How long to wait first, in milliseconds (an HTTP `Retry-After`); zero when the platform did not say, and the host backs off on its own. At most `maxObservabilityRetryAfterMs`. Omitted when absent (wire zero value).
- `message`: Why, at most `maxObservabilityMessageBytes`. Omitted when absent (wire zero value).

### ObservabilityOutcomeOk

```python
class ObservabilityOutcomeOk(TypedDict)
```

`ObservabilityOutcome` member `ok`.

The platform took every record.

**Attributes**

- `kind`: Always `"ok"`.

### ObservabilityOutcomePartial

```python
class ObservabilityOutcomePartial(TypedDict)
```

`ObservabilityOutcome` member `partial`.

The platform took the batch but refused some records; never retried.

**Attributes**

- `kind`: Always `"partial"`.
- `value`: The platform took the batch but refused some records; never retried.

### ObservabilityOutcomeRetry

```python
class ObservabilityOutcomeRetry(TypedDict)
```

`ObservabilityOutcome` member `retry`.

The batch was not taken and may succeed later (OTLP 408, 429, 502,
503, 504 or a network failure).

**Attributes**

- `kind`: Always `"retry"`.
- `value`: The batch was not taken and may succeed later (OTLP 408, 429, 502, 503, 504 or a network failure).

### ObservabilityOutcomeFailed

```python
class ObservabilityOutcomeFailed(TypedDict)
```

`ObservabilityOutcome` member `failed`.

The batch was refused for good; the reason, at most
`maxObservabilityMessageBytes`.

**Attributes**

- `kind`: Always `"failed"`.
- `value`: The batch was refused for good; the reason, at most `maxObservabilityMessageBytes`.

### ObservabilityReplyOk

```python
class ObservabilityReplyOk(TypedDict)
```

`ObservabilityReply` member `ok`.

The batch's outcome.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: The batch's outcome.

### ObservabilityReplyErr

```python
class ObservabilityReplyErr(TypedDict)
```

`ObservabilityReply` member `err`.

Typed failure of the plugin itself (the host treats `unavailable`,
`rate_limited`, `deadline_exceeded` and `cancelled` as a retry, any
other code as `failed`).

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure of the plugin itself (the host treats `unavailable`, `rate_limited`, `deadline_exceeded` and `cancelled` as a retry, any other code as `failed`).

### ObservabilityQuery

```python
class ObservabilityQuery(TypedDict)
```

One read-only query of a local store's logs, spans and metrics.

**Attributes**

- `sql`: One SQL `SELECT` (or `WITH ... SELECT`) over the `logs`, `spans` and `metrics` tables, at most `maxObservabilityQuerySqlBytes`.
- `startTimeUnixNano`: Oldest record time the query reads, in nanoseconds since the Unix epoch; the store skips files wholly older.
- `endTimeUnixNano`: Record time the query reads up to (exclusive), in nanoseconds since the Unix epoch; the store skips files wholly newer.
- `maxRows`: Most rows to answer, 1 to `maxObservabilityQueryRows`.
- `extraRows`: Rows other nodes' stores hold in memory (`hotRows` answers), read as part of their tables; at most `maxObservabilityQueryExtraTables`.
- `skipKeys`: Files the store skips because `extraRows` already holds their rows (other stores' page-outs in flight); at most `maxObservabilityQuerySkipKeys`.
- `pagedOutKeys`: Files other nodes' stores wrote for this query instead of handing their rows over (`ObservabilityHotReply.pagedOutFiles`), spelled as there; at most `maxObservabilityQueryPagedOutKeys`. The store reads them after everything else and leaves out those that pass what one query may read, naming them in `ObservabilityRows.omittedKeys`, rather than refuse the query as it does for any other file.

### ObservabilityHotRequest

```python
class ObservabilityHotRequest(TypedDict)
```

What `ObservabilityDestination.hotRows` asks a local store for.

**Attributes**

- `tables`: Table names (`logs`, `spans`, `metrics`) whose rows to hand over.
- `startTimeUnixNano`: Oldest record time wanted, in nanoseconds since the Unix epoch.
- `endTimeUnixNano`: Record time wanted up to (exclusive), in nanoseconds since the Unix epoch; 0 for no end.
- `maxBytes`: Most bytes the answer may carry, Parquet and `skipKeys` together, at most `maxObservabilityHotRowsBytes`.

### ObservabilityHotTable

```python
class ObservabilityHotTable(TypedDict)
```

One table's rows, as one zstd-compressed Parquet file in the table's
columns.

**Attributes**

- `table`: The table (`logs`, `spans` or `metrics`).
- `parquet`: The Parquet bytes.

### ObservabilityHotRows

```python
class ObservabilityHotRows(TypedDict)
```

The rows a store held in memory.

**Attributes**

- `tables`: One entry per table that held rows in range.
- `skipKeys`: Keys of the store's files being written now, whose rows `tables` already holds; at most `maxObservabilityHotSkipKeys`, each 1 to 1,024 visible ASCII bytes (no space, quote or backslash), and counted in `maxBytes`.

### ObservabilityHotReplyRows

```python
class ObservabilityHotReplyRows(TypedDict)
```

`ObservabilityHotReply` member `rows`.

The rows in memory.

**Attributes**

- `kind`: Always `"rows"`.
- `value`: The rows in memory.

### ObservabilityHotReplyPagedOut

```python
class ObservabilityHotReplyPagedOut(TypedDict)
```

`ObservabilityHotReply` member `pagedOut`.

The rows did not fit `maxBytes`, so the store wrote them to its
files, where the asking store reads them like any other file. A store
that can name those files answers `pagedOutFiles` instead.

**Attributes**

- `kind`: Always `"pagedOut"`.

### ObservabilityHotReplyErr

```python
class ObservabilityHotReplyErr(TypedDict)
```

`ObservabilityHotReply` member `err`.

Why the store could not answer (`unsupported` for a destination that
is not a store).

**Attributes**

- `kind`: Always `"err"`.
- `value`: Why the store could not answer (`unsupported` for a destination that is not a store).

### ObservabilityHotReplyPagedOutFiles

```python
class ObservabilityHotReplyPagedOutFiles(TypedDict)
```

`ObservabilityHotReply` member `pagedOutFiles`.

As `pagedOut`, with the files named, so the asking store can leave
them out when they pass what its query may read.

**Attributes**

- `kind`: Always `"pagedOutFiles"`.
- `value`: As `pagedOut`, with the files named, so the asking store can leave them out when they pass what its query may read.

### ObservabilityPagedOutFiles

```python
class ObservabilityPagedOutFiles(TypedDict)
```

The files a store wrote its rows to for one query.

**Attributes**

- `keys`: Their keys, at most `maxObservabilityHotSkipKeys`, each 1 to 1,024 visible ASCII bytes (no space, quote or backslash), and together at most `maxBytes`. An `observabilityHotRowsAfter` mark names every file its writer wrote from a sequence number on. A file merged since is named by what named the files it covers.

### ObservabilityRows

```python
class ObservabilityRows(TypedDict)
```

The rows a query answered.

**Attributes**

- `columns`: Column names in result order, at most `maxObservabilityQueryColumns`.
- `rows`: The rows as one UTF-8 JSON array of arrays, one value per column (a string, number, boolean or null), at most `maxObservabilityQueryReplyBytes`.
- `truncated`: Whether rows were left out (more matched than `maxRows`, or the rows did not fit `maxObservabilityQueryReplyBytes`).
- `omittedKeys`: The entries of `ObservabilityQuery.pagedOutKeys` whose files the store left out, wholly or in part, because the query would have read too much; the host names the nodes that wrote them partial.

### ObservabilityQueryReplyOk

```python
class ObservabilityQueryReplyOk(TypedDict)
```

`ObservabilityQueryReply` member `ok`.

The rows.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: The rows.

### ObservabilityQueryReplyErr

```python
class ObservabilityQueryReplyErr(TypedDict)
```

`ObservabilityQueryReply` member `err`.

Why the query was refused or failed (`invalid_params` for SQL the
store does not run, `unsupported` for a destination that is not a
store).

**Attributes**

- `kind`: Always `"err"`.
- `value`: Why the query was refused or failed (`invalid_params` for SQL the store does not run, `unsupported` for a destination that is not a store).

### PersonalFields

```python
class PersonalFields(TypedDict)
```

Which parts of an account holder's own state a call or capability covers.

**Attributes**

- `position`: Listening position and runtime.
- `finished`: Finished flag.
- `ratings`: Overall, performance and story star ratings.
- `review`: Review title and text.
- `readingStatus`: Reading status (want to read, reading, read, did not finish).
- `readingDates`: The dates the account holder started and finished the title.

### ReadPersonalStateParams

```python
class ReadPersonalStateParams(TypedDict)
```

Params of `ContentSource.readPersonalState`.

**Attributes**

- `accountId`: Account whose holder's state is read; always one of the plugin's connected accounts.
- `credential`: Host-loaded credential blob for `accountId`.
- `productIds`: Store product ids, as the account's scan listed them; at most `maxPersonalStateBatch`. Empty asks for every title whose state changed since `syncToken` (all titles with any state when `syncToken` is empty).
- `syncToken`: Opaque token from the previous reply's `syncToken`; empty for a full read. Ignored when `productIds` is not empty.
- `cursor`: Opaque position from the previous reply's `nextCursor`; empty on the first page. At most `maxScanCursorBytes`.
- `fields`: The fields the host wants; the guest may leave the rest unknown.
- `titles`: For a store matched by identifiers (`PersonalMatch.identifiers`): the titles in `productIds`, in the same order, with their identifiers. Empty for a store matched by product id, except when the host asks whether wished titles are on its want-to-read list (`CatalogCapabilities.wantedTitles`): the account holds none of them, so `productIds` then holds the host's keys and not the store's ids.

### PersonalStateEntry

```python
class PersonalStateEntry(TypedDict)
```

One title's own state for the account holder on the store. Every change
time is unix milliseconds (UTC) when the store said when the value last
changed, and 0 when it did not (the host then treats a changed value as
changed when it read it).

**Attributes**

- `productId`: Store product id, as the account's scan listed it.
- `positionMs`: Listening position in milliseconds from the start; 0 with `positionChangedAtUnixMs` 0 means unknown. Omitted when absent (wire zero value).
- `positionChangedAtUnixMs`: When the position last changed. Omitted when absent (wire zero value).
- `runtimeMs`: The recording's runtime in milliseconds when known, so the host can check the position belongs to the same timeline. Omitted when absent (wire zero value).
- `finished`: Finished flag.
- `finishedChangedAtUnixMs`: When the finished flag last changed. Omitted when absent (wire zero value).
- `ratingOverall`: Overall rating, 1 to 5 whole stars, for a store whose scale declares `RatingScale.dimensions` (any other store uses `ratingSteps`); 0 means unrated. Omitted when absent (wire zero value).
- `ratingPerformance`: Performance (narration) rating, 1 to 5, only with `RatingScale.dimensions`; 0 means unrated. Omitted when absent (wire zero value).
- `ratingStory`: Story rating, 1 to 5, only with `RatingScale.dimensions`; 0 means unrated. Omitted when absent (wire zero value).
- `ratingsChangedAtUnixMs`: When any rating last changed. Three ratings of 0 with this 0 read as not reported (the host keeps its own); send it with a cleared rating. Omitted when absent (wire zero value).
- `reviewTitle`: Review headline; at most `maxReviewTitleBytes`. Plain text. Omitted when absent (wire zero value).
- `reviewText`: Review body; at most `maxReviewTextBytes`. Plain text, never HTML. Omitted when absent (wire zero value).
- `reviewChangedAtUnixMs`: When the review last changed. Omitted when absent (wire zero value).
- `ratingSteps`: Overall rating in the store's declared `RatingScale` steps, for every store whose scale does not declare `dimensions`, whole stars included (a store that declares it uses `ratingOverall`, `ratingPerformance` and `ratingStory`); 0 means unrated. Shares `ratingsChangedAtUnixMs`. Omitted when absent (wire zero value).
- `readingStatus`: Reading status.
- `readingStatusChangedAtUnixMs`: When the reading status last changed. Omitted when absent (wire zero value).
- `startedOn`: The day the account holder started the title, `YYYY-MM-DD`; absent when not set. Omitted when absent (wire zero value).
- `finishedOn`: The day the account holder finished the title, `YYYY-MM-DD`; absent when not set. Omitted when absent (wire zero value).
- `readingDatesChangedAtUnixMs`: When either date last changed. Omitted when absent (wire zero value).
- `storeRef`: The store's own reference for the title (for example its book id), for a title asked for by its identifiers: the host sends it back in `PersonalTitleRef.storeRef`. At most `maxPersonalStoreRefBytes`. Omitted when absent (wire zero value).

### ReadPersonalStateResult

```python
class ReadPersonalStateResult(TypedDict)
```

Success payload of `ContentSource.readPersonalState`.

**Attributes**

- `entries`: One entry per title with state; at most `maxPersonalStateBatch`. A title asked for by id with no state on the store may be left out.
- `nextCursor`: Opaque cursor for the next page; empty on the last page. At most `maxScanCursorBytes`.
- `syncToken`: Opaque token for the next delta read, returned on the last page of a delta or full read; empty when the store has none. At most `maxScanCursorBytes`.
- `refreshedCredentials`: New credentials when the guest refreshed the sign-in during the call; empty otherwise. At most `maxRefreshedCredentialBytes`. Omitted when absent (wire zero value).

### ReadPersonalStateReplyOk

```python
class ReadPersonalStateReplyOk(TypedDict)
```

`ReadPersonalStateReply` member `ok`.

Success: entries and paging.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: entries and paging.

### ReadPersonalStateReplyErr

```python
class ReadPersonalStateReplyErr(TypedDict)
```

`ReadPersonalStateReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ListWantedTitlesParams

```python
class ListWantedTitlesParams(TypedDict)
```

Params of `ContentSource.listWantedTitles`.

**Attributes**

- `accountId`: Account whose holder's list is read; always one of the plugin's connected accounts.
- `credential`: Host-loaded credential blob for `accountId`.
- `cursor`: Opaque position from the previous reply's `nextCursor`; empty on the first page. At most `maxScanCursorBytes`.

### WantedTitle

```python
class WantedTitle(TypedDict)
```

One title the account holder wants to read, with what the host needs to
find it in the library or to wish for it.

**Attributes**

- `storeRef`: The store's own reference for the title (for example its book id), the same on every read and unique in the list. At most `maxPersonalStoreRefBytes`.
- `title`: The title's name, never blank; at most `maxWantedTitleBytes`.
- `authors`: The authors' names, first author first; at most `maxWantedTitleAuthors` of `maxWantedTitleAuthorBytes` each.
- `identifiers`: Identifiers of the work itself and of its audiobook editions, the best first; at most `maxPersonalTitleIdentifiers`. A wish names the first ISBN and the first ASIN.
- `otherIdentifiers`: Identifiers of the work's other editions (print, ebook), used only to find the work in the library; at most `maxPersonalTitleIdentifiers`.
- `coverUrl`: An `https` URL of the cover, when known; at most `maxWantedTitleBytes`. Omitted when absent (wire zero value).

### WantedTitles

```python
class WantedTitles(TypedDict)
```

Success payload of `ContentSource.listWantedTitles`.

**Attributes**

- `titles`: The page's titles, at most `maxWantedTitles`. Leave out a title that is no longer wanted; the whole list, over all pages, is what the account holder wants now.
- `nextCursor`: Opaque cursor for the next page; empty on the last page. At most `maxScanCursorBytes`.
- `refreshedCredentials`: New credentials when the guest refreshed the sign-in during the call; empty otherwise. At most `maxRefreshedCredentialBytes`. Omitted when absent (wire zero value).

### WantedTitlesReplyOk

```python
class WantedTitlesReplyOk(TypedDict)
```

`WantedTitlesReply` member `ok`.

Success: titles and paging.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: titles and paging.

### WantedTitlesReplyErr

```python
class WantedTitlesReplyErr(TypedDict)
```

`WantedTitlesReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### PersonalStateChange

```python
class PersonalStateChange(TypedDict)
```

One title's change in `ContentSource.writePersonalState`.

**Attributes**

- `fields`: The fields to save; the others in `entry` are ignored. Only fields the store declares in `CatalogCapabilities.personalWrites`.
- `entry`: The values to save; `entry.productId` names the title. A rating of 0 clears that rating; an empty review clears the review; a position of 0 with a change time is a restart (the patron started the book over).

### WritePersonalStateParams

```python
class WritePersonalStateParams(TypedDict)
```

Params of `ContentSource.writePersonalState`.

**Attributes**

- `accountId`: Account whose holder's state is saved.
- `credential`: Host-loaded credential blob for `accountId`.
- `changes`: The changes; at most `maxPersonalStateBatch`, one per product id.

### PersonalWriteOutcome

```python
class PersonalWriteOutcome(TypedDict)
```

The outcome of one change of `ContentSource.writePersonalState`.

**Attributes**

- `productId`: Store product id of the change.
- `status`: What happened.
- `code`: `PluginErrorCode` wire string when refused or failed; empty when applied. Omitted when absent (wire zero value).
- `message`: Human-readable reason; never a credential or the review text. Omitted when absent (wire zero value).

### WritePersonalStateResult

```python
class WritePersonalStateResult(TypedDict)
```

Success payload of `ContentSource.writePersonalState`.

**Attributes**

- `outcomes`: One outcome per change, in any order; a change left out is `unknown`.
- `refreshedCredentials`: New credentials when the guest refreshed the sign-in during the call; empty otherwise. At most `maxRefreshedCredentialBytes`. Omitted when absent (wire zero value).
- `stopCode`: Why the store took no more changes part-way through the batch, as a `PluginErrorCode` wire string: `rate_limited` when it asked to slow down, `unauthorized` when it refused the sign-in. Empty when every change was tried. The outcomes still count; the host sends the changes that are neither applied nor refused again, after `stopRetryAfterMs` for `rate_limited`, and ends the sync for any other code. When nothing was saved, fail the call with the error instead. Omitted when absent (wire zero value).
- `stopMessage`: Human-readable reason for `stopCode`; never a credential. Omitted when absent (wire zero value).
- `stopRetryAfterMs`: How long the store asked to be left alone, in milliseconds, with a `stopCode` of `rate_limited`; 0 when it did not say. Omitted when absent (wire zero value).

### WritePersonalStateReplyOk

```python
class WritePersonalStateReplyOk(TypedDict)
```

`WritePersonalStateReply` member `ok`.

Success: per-change outcomes.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: per-change outcomes.

### WritePersonalStateReplyErr

```python
class WritePersonalStateReplyErr(TypedDict)
```

`WritePersonalStateReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### BookSearch

```python
class BookSearch(TypedDict)
```

Params of `Library.search`.

**Attributes**

- `query`: Words of a title, author, narrator or series, at most `maxSearchTextBytes`; absent walks every book by title. Omitted when absent (wire zero value).
- `forPatron`: Only what this patron may see; a patron that is disabled or does not exist is refused. Absent means everything in the library. Omitted when absent (wire zero value).
- `cursor`: The page's cursor of the call before; absent starts over. Omitted when absent (wire zero value).
- `limit`: Most entries to return, at most `maxActivityPage`; 0 means that many. Omitted when absent (wire zero value).

### BookSummary

```python
class BookSummary(TypedDict)
```

A book in a list.

**Attributes**

- `workId`: The library's work id.
- `kind`: Book or podcast.
- `title`: Its title.
- `authors`: Its authors, comma-separated. Omitted when absent (wire zero value).
- `series`: The first series it is in. Omitted when absent (wire zero value).
- `seriesPosition`: Its place in `series`, as the store writes it. Omitted when absent (wire zero value).
- `lengthMinutes`: Length of the longest edition held, in minutes. Omitted when absent (wire zero value).
- `addedAtUnixMs`: When the library last got a copy of it.

### BookPage

```python
class BookPage(TypedDict)
```

Success payload of `Library.search`.

**Attributes**

- `books`: The books: the best matches first, or by title without a query.
- `cursor`: Pass it to read the next page; absent on the last one. Omitted when absent (wire zero value).

### BookPageReplyOk

```python
class BookPageReplyOk(TypedDict)
```

`BookPageReply` member `ok`.

One page.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: One page.

### BookPageReplyErr

```python
class BookPageReplyErr(TypedDict)
```

`BookPageReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### BookLookup

```python
class BookLookup(TypedDict)
```

Params of `Library.get`.

**Attributes**

- `book`: The book.
- `forPatron`: Only what this patron may see; a patron that is disabled or does not exist is refused. Absent means everything in the library. Omitted when absent (wire zero value).

### LibraryEdition

```python
class LibraryEdition(TypedDict)
```

One edition of a book.

**Attributes**

- `editionId`: The library's edition id, as events carry it.
- `title`: Its title.
- `mediaKind`: Audio, ebook or print.
- `language`: Language as a BCP 47 tag. Omitted when absent (wire zero value).
- `durationMinutes`: Length in minutes. Omitted when absent (wire zero value).
- `publishedAt`: When it was published, as the store writes it. Omitted when absent (wire zero value).
- `asin`: Its Audible ASIN. Omitted when absent (wire zero value).
- `isbn`: Its ISBN. Omitted when absent (wire zero value).
- `coverUrl`: The public `https` address of its cover, as the store or a metadata source gave it. It names no one, but whoever loads it is seen by that site. Omitted when absent (wire zero value).

### LibraryName

```python
class LibraryName(TypedDict)
```

A series, author or narrator.

**Attributes**

- `kind`: What it is.
- `id`: The library's id for it, as `ActivityFollowRef` takes it. A person has one id, whether they are named as an author or as a narrator.
- `name`: Its name.

### LibraryBook

```python
class LibraryBook(TypedDict)
```

Success payload of `Library.get`.

**Attributes**

- `workId`: The library's work id.
- `kind`: Book or podcast.
- `title`: Its title.
- `description`: What it is about, plain text. Omitted when absent (wire zero value).
- `seriesPosition`: Its place in the first series of `names`, as the store writes it. Omitted when absent (wire zero value).
- `genres`: Its genres, as the library names them.
- `names`: Its series, authors and narrators.
- `editions`: Its editions the library knows.
- `held`: Whether an account, a branch or a patron here has it. The library also knows books it does not have, such as one a patron wishes for.
- `libraryUrl`: Public HTTPS book page for this patron, only on a visible holding. Contains no sign-in token. Absent without a public web app. Omitted when absent (wire zero value).

### LibraryBookReplyOk

```python
class LibraryBookReplyOk(TypedDict)
```

`LibraryBookReply` member `ok`.

The book.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: The book.

### LibraryBookReplyErr

```python
class LibraryBookReplyErr(TypedDict)
```

`LibraryBookReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### NameQuery

```python
class NameQuery(TypedDict)
```

Params of `Library.names`.

**Attributes**

- `kind`: Series, authors or narrators.
- `forPatron`: Only what this patron may see; a patron that is disabled or does not exist is refused. Absent means everything in the library. Omitted when absent (wire zero value).
- `cursor`: The page's cursor of the call before; absent starts over. Omitted when absent (wire zero value).
- `limit`: Most entries to return, at most `maxActivityPage`; 0 means that many. Omitted when absent (wire zero value).

### NamePage

```python
class NamePage(TypedDict)
```

Success payload of `Library.names`.

**Attributes**

- `names`: The entries, by name.
- `cursor`: Pass it to read the next page; absent on the last one. Omitted when absent (wire zero value).

### NamePageReplyOk

```python
class NamePageReplyOk(TypedDict)
```

`NamePageReply` member `ok`.

One page.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: One page.

### NamePageReplyErr

```python
class NamePageReplyErr(TypedDict)
```

`NamePageReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### DownloadQuery

```python
class DownloadQuery(TypedDict)
```

Params of `Library.downloads`.

**Attributes**

- `state`: Which states.
- `workId`: Only the editions of this book. Omitted when absent (wire zero value).
- `cursor`: The page's cursor of the call before; absent starts over. Omitted when absent (wire zero value).
- `limit`: Most entries to return, at most `maxActivityPage`; 0 means that many. Omitted when absent (wire zero value).

### DownloadEntry

```python
class DownloadEntry(TypedDict)
```

The download of one edition.

**Attributes**

- `workId`: The book; absent only while the edition moves between works. Omitted when absent (wire zero value).
- `editionId`: The edition.
- `title`: The edition's title.
- `state`: How far it is.
- `changedAtUnixMs`: When that last changed.

### DownloadPage

```python
class DownloadPage(TypedDict)
```

Success payload of `Library.downloads`.

**Attributes**

- `downloads`: The downloads, by edition id.
- `cursor`: Pass it to read the next page; absent on the last one. Omitted when absent (wire zero value).

### DownloadPageReplyOk

```python
class DownloadPageReplyOk(TypedDict)
```

`DownloadPageReply` member `ok`.

One page.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: One page.

### DownloadPageReplyErr

```python
class DownloadPageReplyErr(TypedDict)
```

`DownloadPageReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### DownloadAsk

```python
class DownloadAsk(TypedDict)
```

Params of `Library.requestDownload`.

**Attributes**

- `book`: The book. For a work, the host takes an edition an account holds.
- `forPatron`: The patron who asks: only a book they may see, and only while their controls let them ask for books. Absent asks for the library itself. Omitted when absent (wire zero value).

### DownloadAsked

```python
class DownloadAsked(TypedDict)
```

Success payload of `Library.requestDownload`.

**Attributes**

- `outcome`: What came of it.

### DownloadAskReplyOk

```python
class DownloadAskReplyOk(TypedDict)
```

`DownloadAskReply` member `ok`.

What came of it.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: What came of it.

### DownloadAskReplyErr

```python
class DownloadAskReplyErr(TypedDict)
```

`DownloadAskReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### HoldingQuery

```python
class HoldingQuery(TypedDict)
```

Params of `Library.holdings`.

**Attributes**

- `workId`: Only holdings of this book. Omitted when absent (wire zero value).
- `patronId`: Only what this patron has. Needs `library.holdings.identity:read`. Omitted when absent (wire zero value).
- `cursor`: The page's cursor of the call before; absent starts over. Omitted when absent (wire zero value).
- `limit`: Most entries to return, at most `maxActivityPage`; 0 means that many. Omitted when absent (wire zero value).

### HoldingEntry

```python
class HoldingEntry(TypedDict)
```

That someone has an edition.

**Attributes**

- `patronId`: The patron who has it, or whose store account does; absent without `library.holdings.identity:read`, and for a copy of the library's own. Omitted when absent (wire zero value).
- `workId`: The book; absent only while the edition moves between works. Omitted when absent (wire zero value).
- `editionId`: The edition.
- `pluginKey`: Plugin key of the store it comes from.
- `downloadable`: Whether the store still lets the account download it; false for a copy without a store account, such as an upload.
- `addedAtUnixMs`: When the library learned of it.

### HoldingPage

```python
class HoldingPage(TypedDict)
```

Success payload of `Library.holdings`.

**Attributes**

- `holdings`: The holdings, in an order that says nothing about who they belong to.
- `cursor`: Pass it to read the next page; absent on the last one. Omitted when absent (wire zero value).

### HoldingPageReplyOk

```python
class HoldingPageReplyOk(TypedDict)
```

`HoldingPageReply` member `ok`.

One page.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: One page.

### HoldingPageReplyErr

```python
class HoldingPageReplyErr(TypedDict)
```

`HoldingPageReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### FingerprintQuery

```python
class FingerprintQuery(TypedDict)
```

Params of `Library.fingerprints`.

**Attributes**

- `cursor`: The page's cursor of the call before; absent starts over. Omitted when absent (wire zero value).
- `limit`: Most copies to return, at most `maxActivityPage`; 0 means that many. A page can hold fewer while more follow. Omitted when absent (wire zero value).

### AudioFingerprint

```python
class AudioFingerprint(TypedDict)
```

The fingerprint of one audio file: what it sounds like, not its bytes. Two
files of the same recording have nearly the same one.

**Attributes**

- `algorithm`: How it was made (`chromaprint-1`); fingerprints of different algorithms cannot be compared.
- `digest`: Lowercase hex SHA-256 of its bytes, which names it.
- `hashes`: Number of 32-bit hashes in it.
- `durationMs`: Length of the audio it covers.

### FingerprintedCopy

```python
class FingerprintedCopy(TypedDict)
```

One stored copy of an edition's audio, every file of which has a
fingerprint.

**Attributes**

- `workId`: The book; absent only while the edition moves between works. Omitted when absent (wire zero value).
- `editionId`: The edition.
- `identifiers`: The edition's own identifiers, without those of its work.
- `store`: The store the copy was downloaded from, as its plugin's plain id (`libro`); absent for an upload or when the library does not know. Omitted when absent (wire zero value).
- `files`: Its audio files in playing order, at most `maxFingerprintFiles`.
- `storeIdentifiers`: Those of `identifiers` that are the product id of the edition at the store this copy came from (`store`); empty when `store` is absent or it numbers its products with ids of its own. The rest may be another store's, or come from a lookup that found them by the title, so only these say for certain what the audio is a copy of.

### FingerprintPage

```python
class FingerprintPage(TypedDict)
```

Success payload of `Library.fingerprints`.

**Attributes**

- `copies`: The copies, by edition id. Copies of one edition with the same fingerprints are listed once.
- `cursor`: Pass it to read the next page; absent on the last one. Omitted when absent (wire zero value).

### FingerprintPageReplyOk

```python
class FingerprintPageReplyOk(TypedDict)
```

`FingerprintPageReply` member `ok`.

One page.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: One page.

### FingerprintPageReplyErr

```python
class FingerprintPageReplyErr(TypedDict)
```

`FingerprintPageReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### FingerprintRead

```python
class FingerprintRead(TypedDict)
```

Params of `Library.fingerprint`.

**Attributes**

- `digest`: `AudioFingerprint.digest`.
- `offset`: First byte to answer; one past the end answers none.

### FingerprintBytes

```python
class FingerprintBytes(TypedDict)
```

Success payload of `Library.fingerprint`.

**Attributes**

- `bytes`: At most `maxFingerprintReadBytes` of the fingerprint: a byte with the algorithm's number, then every hash in time order, big-endian. All of them hash to its digest.
- `size`: How long the whole fingerprint is.

### FingerprintBytesReplyOk

```python
class FingerprintBytesReplyOk(TypedDict)
```

`FingerprintBytesReply` member `ok`.

The bytes asked for.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: The bytes asked for.

### FingerprintBytesReplyErr

```python
class FingerprintBytesReplyErr(TypedDict)
```

`FingerprintBytesReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ListingQuery

```python
class ListingQuery(TypedDict)
```

Params of `Library.listings`.

**Attributes**

- `cursor`: The page's cursor of the call before; absent starts over. Omitted when absent (wire zero value).
- `limit`: Most listings to return, at most `maxActivityPage`; 0 means that many. Omitted when absent (wire zero value).

### EditionListing

```python
class EditionListing(TypedDict)
```

What one store says about an edition of a book. It says neither who holds
the edition nor when they got it.

**Attributes**

- `workId`: The book; absent only while the edition moves between works. Omitted when absent (wire zero value).
- `editionId`: The edition. An edition several stores sell has a listing of each, and one of each marketplace of a store.
- `identifiers`: The edition's identifiers this store gives. One the library may have from another store or a lookup is left out.
- `sourcePackage`: The published package the store's plugin comes from `bookclerk/<package>` for one Bookclerk ships, else `npm/<package>`, `cargo/<package>` or `pypi/<package>`. Absent for a plugin installed from a folder or from another registry, whose name says something about this library. Omitted when absent (wire zero value).
- `mediaKind`: Audio, ebook or print.
- `title`: Title as the store lists it.
- `subtitle`: Subtitle as the store lists it. Omitted when absent (wire zero value).
- `authors`: Authors as the store credits them, in its order.
- `narrators`: Narrators as the store credits them, in its order.
- `series`: The series the store lists it in.
- `publisher`: Publisher or imprint. Omitted when absent (wire zero value).
- `publishedAt`: When it was published, as the store writes it. Omitted when absent (wire zero value).
- `lengthMinutes`: Length in minutes. Omitted when absent (wire zero value).
- `language`: Language code as the store gives it. Omitted when absent (wire zero value).
- `abridgement`: Whether the store marks it abridged.

### ListingPage

```python
class ListingPage(TypedDict)
```

Success payload of `Library.listings`.

**Attributes**

- `listings`: The listings, in an order that says nothing about them.
- `cursor`: Pass it to read the next page; absent on the last one. Omitted when absent (wire zero value).

### ListingPageReplyOk

```python
class ListingPageReplyOk(TypedDict)
```

`ListingPageReply` member `ok`.

One page.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: One page.

### ListingPageReplyErr

```python
class ListingPageReplyErr(TypedDict)
```

`ListingPageReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### StoreSearch

```python
class StoreSearch(TypedDict)
```

Params of `Discover.search`.

**Attributes**

- `query`: What to look for, 2 bytes to `maxSearchTextBytes`.
- `forPatron`: Only what this patron may see; a patron that is disabled or does not exist is refused. Absent means everything the stores answer. Omitted when absent (wire zero value).
- `cursor`: The page's cursor of the call before; absent starts over. Omitted when absent (wire zero value).
- `limit`: Most entries to return, at most `maxStoreBookPage`; 0 means that many. Omitted when absent (wire zero value).

### StoreListing

```python
class StoreListing(TypedDict)
```

A store's listing of a book, named as `BookRef` names one.

**Attributes**

- `pluginKey`: Plugin key of the store.
- `productId`: The store's id of the book.

### StoreBook

```python
class StoreBook(TypedDict)
```

A book in the stores.

**Attributes**

- `workId`: The library's work id, when the library knows the book and the plugin has the scope `library.books:read`. Omitted when absent (wire zero value).
- `title`: Its title.
- `authors`: Its authors, comma-separated. Omitted when absent (wire zero value).
- `narrators`: Its narrators, comma-separated. Omitted when absent (wire zero value).
- `series`: The first series it is in. Omitted when absent (wire zero value).
- `seriesPosition`: Its place in `series`, as the store writes it. Omitted when absent (wire zero value).
- `asin`: Its Audible ASIN. Omitted when absent (wire zero value).
- `isbn`: Its ISBN. Omitted when absent (wire zero value).
- `lengthMinutes`: Length in minutes. Omitted when absent (wire zero value).
- `listings`: The stores that list it.

### StoreBookPage

```python
class StoreBookPage(TypedDict)
```

Success payload of `Discover.search` and `Discover.shelf`.

**Attributes**

- `books`: The books, the best first.
- `cursor`: Pass it to read the next page; absent on the last one. Omitted when absent (wire zero value).

### StoreBookPageReplyOk

```python
class StoreBookPageReplyOk(TypedDict)
```

`StoreBookPageReply` member `ok`.

One page.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: One page.

### StoreBookPageReplyErr

```python
class StoreBookPageReplyErr(TypedDict)
```

`StoreBookPageReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ShelfInfo

```python
class ShelfInfo(TypedDict)
```

One shelf recommended to a patron.

**Attributes**

- `shelfId`: Its id, as `ShelfQuery.shelfId` takes it.
- `title`: Its heading.
- `books`: How many books are on it.

### ShelfList

```python
class ShelfList(TypedDict)
```

Success payload of `Discover.shelves`.

**Attributes**

- `shelves`: The shelves, in the order the patron sees them; empty while the library has not worked them out yet.

### ShelfListReplyOk

```python
class ShelfListReplyOk(TypedDict)
```

`ShelfListReply` member `ok`.

The shelves.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: The shelves.

### ShelfListReplyErr

```python
class ShelfListReplyErr(TypedDict)
```

`ShelfListReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ShelfQuery

```python
class ShelfQuery(TypedDict)
```

Params of `Discover.shelf`.

**Attributes**

- `patronId`: Whose shelf. A patron that is disabled or does not exist is refused.
- `shelfId`: `ShelfInfo.shelfId` of the shelf.
- `cursor`: The page's cursor of the call before; absent starts over. Omitted when absent (wire zero value).
- `limit`: Most entries to return, at most `maxStoreBookPage`; 0 means that many. Omitted when absent (wire zero value).

### MatchBook

```python
class MatchBook(TypedDict)
```

A book to match with a patron's taste, by what the plugin knows of it. The
more it says, the better the match: a title alone says little.

**Attributes**

- `asin`: Its Audible ASIN. Omitted when absent (wire zero value).
- `isbn`: Its ISBN. Omitted when absent (wire zero value).
- `title`: Its title, never empty.
- `authors`: Its authors, comma-separated. Omitted when absent (wire zero value).
- `series`: Its series, comma-separated. Omitted when absent (wire zero value).
- `genres`: Its genres, comma-separated. Omitted when absent (wire zero value).
- `description`: Its synopsis. Omitted when absent (wire zero value).
- `format`: Selected edition format (audio, ebook or print). When supplied, only offers for this edition are returned. Omitted when absent (wire zero value).

### MatchQuery

```python
class MatchQuery(TypedDict)
```

Params of `Discover.matches`.

**Attributes**

- `patronId`: Whose taste. A patron that is disabled or does not exist is refused.
- `books`: The books, 1 to `maxMatchBooks`, or 1 to `maxOfferBooks` with `withOffers`. Their text takes at most `maxMatchTextBytes` together.
- `withOffers`: Whether to look up where the patron can buy or hear each book, which asks the stores and takes some seconds.
- `radarLimit`: For a single book, request 1 to 6 taste axes for this patron alone. Omit for the match score alone. Requires library.books:read. Omitted when absent (wire zero value).

### BookOffer

```python
class BookOffer(TypedDict)
```

Where a book is sold.

**Attributes**

- `pluginKey`: Plugin key of the store.
- `priceCents`: What the patron pays there in minor units of `currency`, the member price where they have an account; 0 is free.
- `currency`: ISO 4217 code of the currency.
- `url`: The store's `https` page of the book. Omitted when absent (wire zero value).
- `audience`: Who may pay this price: public or member. Absent on older hosts. Omitted when absent (wire zero value).
- `credits`: Credits the store accepts for this edition for a linked member. Never the patron's balance. Absent without confirmed eligibility. Omitted when absent (wire zero value).
- `observedAt`: When the store quoted this amount, in RFC 3339. Omitted when absent (wire zero value).

### BookMatch

```python
class BookMatch(TypedDict)
```

How one book goes with a patron.

**Attributes**

- `known`: Whether `percent` is known. It is not without a taste of the patron's own or before the library could read the book's text.
- `percent`: How well the book goes with their taste, 0 to 100; 0 when not known.
- `held`: Whether the library has it where this patron can see it. Told by ASIN and ISBN alone, so `false` can also mean it is there as another edition.
- `offers`: Up to six quotes for the selected edition, or the best price alone without a selected format. Empty for holdings, without `withOffers`, when no store answered or when the patron may not see prices.
- `sampleUrl`: A store's public `https` address of an audio sample, when asked `withOffers`. Never a part of the library's own copy. Omitted when absent (wire zero value).
- `libraryUrl`: Public HTTPS book page for a visible holding. Requires library.books:read and a public web app. No sign-in token. For the asking patron only. Omitted when absent (wire zero value).
- `discoverUrl`: Public HTTPS Discover page for a matching store edition the patron does not hold. Requires withOffers, library.books:read and a public web app. No sign-in token. For the asking patron only. Omitted when absent (wire zero value).
- `radar`: Up to radarLimit taste axes comparing this book with the patron. Empty unless requested for a known score with library.books:read. Keep private to the asking patron.

### BookMatches

```python
class BookMatches(TypedDict)
```

Success payload of `Discover.matches`.

**Attributes**

- `books`: One for each book, in the order asked.

### BookMatchesReplyOk

```python
class BookMatchesReplyOk(TypedDict)
```

`BookMatchesReply` member `ok`.

The matches.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: The matches.

### BookMatchesReplyErr

```python
class BookMatchesReplyErr(TypedDict)
```

`BookMatchesReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### BookRadarAxis

```python
class BookRadarAxis(TypedDict)
```

One dimension of a patron's taste compared with the matched book.

**Attributes**

- `name`: Display label of 1 to 64 UTF-8 bytes without control characters.
- `share`: Patron's strength on this axis, from 0 to 1000.
- `bookShare`: Book's strength on this axis, from 0 to 1000.

### FetchedStream

```python
class FetchedStream(TypedDict)
```

One file of a fetched title, streamed to the host. The host drains the
files one at a time in list order, each to `done`, so a guest holds at
most one open transfer.

**Attributes**

- `key`: Stable name of the file across attempts at the same title (`part-003`, `cover`): 1 to `maxFetchKeyBytes` of `[a-z0-9-]`, unique in the list, never a path, and not a name Windows keeps for a device (`con`, `prn`, `aux`, `nul`, `com0`-`com9`, `lpt0`-`lpt9`). The host names its own files and refuses the whole reply on a bad or repeated key.
- `role`: What the file is to the edition.
- `contentType`: MIME type when the guest knows it (`audio/mp4`, `application/epub+zip`, `image/jpeg`); the host sniffs the file either way. Omitted when absent (wire zero value).
- `title`: Part title (disc or chapter label), for a `part`. Omitted when absent (wire zero value).
- `durationMs`: Playing time of the file in milliseconds, for audio, when known. Omitted when absent (wire zero value).
- `size`: Total length of the file in bytes, when known. The host refuses a file larger than its remaining scratch budget before reading it, and treats a body that ends short of it as a retryable failure. Omitted when absent (wire zero value).
- `startOffset`: Byte offset of the file where `body` begins: `0`, or the offset the host asked for in `FetchTitleParams.resume`. The host refuses any other value; `0` for a file it asked to resume restarts that file.
- `body`: The file's bytes from `startOffset` to the end. Lazy: the guest starts the transfer on the first `pull`. Null when the guest does not export this capability.
- `validator`: Version of the file at the store (an ETag, a Last-Modified value, or a guest-chosen token), at most `maxFetchValidatorBytes`; empty when unknown. Echoed in the next attempt's `FetchResume.validator`. Without one, the host resumes only when `size` matches the earlier attempt's. Omitted when absent (wire zero value).

### PlainFetch

```python
class PlainFetch(TypedDict)
```

Plain (DRM-free) fetch result. Sources always return decrypted media; DRM
guests decrypt before responding.

**Attributes**

- `mediaKind`: Carrier of what was fetched. Must be one of the storefront's declared `MediaSupport.fetches`; `unspecified` is refused.
- `files`: The title's files, streamed: the edition's ordered `part`s or one `whole` file, plus an optional `cover` and the other single files of `FetchedFileRole`, at most `maxFetchedFiles`.
- `chapters`: Chapter markers; empty when unknown.
- `pdfUrl`: Retired: hosts ignore it and never fetch an address a guest names. Hand the PDF back as a `companionPdf` file. Omitted when absent (wire zero value).
- `refreshedCredentials`: The account's credentials as the guest holds them after refreshing them during the fetch, as in `ScanPage.refreshedCredentials`. Empty when nothing changed. Omitted when absent (wire zero value).
- `chapterKind`: What `chapters` marks. The host ranks literary chapters above track boundaries when it decides an edition's chapters.
- `leadInCutMs`: Milliseconds of the store's own timeline cut from the start of these files (a brand intro the guest trimmed); 0 when nothing was cut. The host adds it to a position on the files before it sends the position to the store, and takes it off a position the store reports. Omitted when absent (wire zero value).
- `tailCutMs`: Milliseconds of the store's own timeline cut from the end of these files (a brand outro the guest trimmed); 0 when nothing was cut. Omitted when absent (wire zero value).

### FetchTitleReplyOk

```python
class FetchTitleReplyOk(TypedDict)
```

`FetchTitleReply` member `ok`.

Success: plain media streams.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: plain media streams.

### FetchTitleReplyErr

```python
class FetchTitleReplyErr(TypedDict)
```

`FetchTitleReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### DbValueNull

```python
class DbValueNull(TypedDict)
```

`DbValue` member `null`.

SQL NULL with its declared type.

**Attributes**

- `kind`: Always `"null"`.
- `value`: SQL NULL with its declared type.

### DbValueBoolean

```python
class DbValueBoolean(TypedDict)
```

`DbValue` member `boolean`.

Boolean.

**Attributes**

- `kind`: Always `"boolean"`.
- `value`: Boolean.

### DbValueInt64

```python
class DbValueInt64(TypedDict)
```

`DbValue` member `int64`.

Signed 64-bit integer.

**Attributes**

- `kind`: Always `"int64"`.
- `value`: Signed 64-bit integer.

### DbValueFloat64

```python
class DbValueFloat64(TypedDict)
```

`DbValue` member `float64`.

IEEE-754 double.

**Attributes**

- `kind`: Always `"float64"`.
- `value`: IEEE-754 double.

### DbValueText

```python
class DbValueText(TypedDict)
```

`DbValue` member `text`.

UTF-8 text.

**Attributes**

- `kind`: Always `"text"`.
- `value`: UTF-8 text.

### DbValueBytes

```python
class DbValueBytes(TypedDict)
```

`DbValue` member `bytes`.

Raw bytes.

**Attributes**

- `kind`: Always `"bytes"`.
- `value`: Raw bytes.

### DbColumn

```python
class DbColumn(TypedDict)
```

Result column descriptor.

**Attributes**

- `name`: Column name as projected.
- `dbType`: Declared or inferred column type.

### DbRow

```python
class DbRow(TypedDict)
```

One result row.

**Attributes**

- `values`: Cells in `columns` order.

### DbStatement

```python
class DbStatement(TypedDict)
```

One guest statement in an `ExecuteRequest`.

**Attributes**

- `sql`: BookclerkSQL text; at most `maxScalarBytes`.
- `parameters`: Positional bind values.
- `kind`: Statement classification.
- `maxRows`: Row cap for queries; `0` means adapter default.
- `resultSelection`: Which outcome parts to return.
- `parameterSets`: Execute-many: when non-empty the statement runs once per set, in order, inside the batch's transaction, and `parameters` must be empty. Each set binds the statement's placeholders the way `parameters` would. Only `execute` and `returning` statements take sets. The result sums `rowsAffected` and concatenates returned rows in set order. At most `maxParameterSets` sets.

### DbParameterSet

```python
class DbParameterSet(TypedDict)
```

One row of binds for an execute-many statement (`parameterSets`).

**Attributes**

- `values`: Positional bind values, one per placeholder.

### ExecuteRequest

```python
class ExecuteRequest(TypedDict)
```

Guest statement batch for `GuestDatabase.execute`; runs atomically.

**Attributes**

- `operationId`: Caller-chosen idempotency key.
- `requestHash`: SHA-256 hex of the idempotency-relevant request; empty when omitted.
- `statements`: Statements in execution order; at most `maxStatements`.
- `deadlineUnixMs`: Deadline hint; `0` means none.

### SqlSpan

```python
class SqlSpan(TypedDict)
```

Byte span in the exact canonical SQL string a proof is bound to.

**Attributes**

- `start`: Inclusive start byte offset.
- `end`: Exclusive end byte offset.

### TextCollateSite

```python
class TextCollateSite(TypedDict)
```

One TEXT expression the adapter must collate bytewise (`COLLATE "C"`).

**Attributes**

- `span`: Identifier or string-literal span in canonical SQL.

### IntegerArithSite

```python
class IntegerArithSite(TypedDict)
```

One INTEGER arithmetic expression that must not wrap or error on overflow.

**Attributes**

- `full`: Full expression span (`a + b` or `abs(n)`).
- `lhs`: Left operand (or `abs` argument).
- `rhs`: Right operand (`abs` repeats `lhs`).
- `kind`: Operator.

### PhysicalAccess

```python
class PhysicalAccess(TypedDict)
```

Physical table/column access used for authorization.

**Attributes**

- `table`: Physical table name.
- `column`: Empty = table presence only; "*" = projection wildcard.

### ResolvedAssignment

```python
class ResolvedAssignment(TypedDict)
```

Destination assignment `lhs = rhs` (INSERT, UPDATE, ...).

**Attributes**

- `table`: Target table.
- `column`: Target column.
- `dest`: Declared column type.
- `source`: Resolved type of the assigned expression.

### NamedSqlType

```python
class NamedSqlType(TypedDict)
```

Column name paired with its resolved type.

**Attributes**

- `name`: Column name.
- `sqlType`: Resolved type.

### ColumnReference

```python
class ColumnReference(TypedDict)
```

`REFERENCES` target of one column.

**Attributes**

- `refTable`: Referenced table.
- `refColumns`: Referenced columns.

### OptionalColumnReferenceNone

```python
class OptionalColumnReferenceNone(TypedDict)
```

`OptionalColumnReference` member `none`.

Column has no reference.

**Attributes**

- `kind`: Always `"none"`.

### OptionalColumnReferenceSome

```python
class OptionalColumnReferenceSome(TypedDict)
```

`OptionalColumnReference` member `some`.

Column references another table.

**Attributes**

- `kind`: Always `"some"`.
- `value`: Column references another table.

### ForeignKeyConstraint

```python
class ForeignKeyConstraint(TypedDict)
```

Table-level `FOREIGN KEY` constraint.

**Attributes**

- `columns`: Local columns.
- `refTable`: Referenced table.
- `refColumns`: Referenced columns.

### TableConstraintPrimaryKey

```python
class TableConstraintPrimaryKey(TypedDict)
```

`TableConstraint` member `primaryKey`.

`PRIMARY KEY (...)` columns.

**Attributes**

- `kind`: Always `"primaryKey"`.
- `value`: `PRIMARY KEY (...)` columns.

### TableConstraintUnique

```python
class TableConstraintUnique(TypedDict)
```

`TableConstraint` member `unique`.

`UNIQUE (...)` columns.

**Attributes**

- `kind`: Always `"unique"`.
- `value`: `UNIQUE (...)` columns.

### TableConstraintCheck

```python
class TableConstraintCheck(TypedDict)
```

`TableConstraint` member `check`.

`CHECK (...)` expression text.

**Attributes**

- `kind`: Always `"check"`.
- `value`: `CHECK (...)` expression text.

### TableConstraintForeignKey

```python
class TableConstraintForeignKey(TypedDict)
```

`TableConstraint` member `foreignKey`.

`FOREIGN KEY (...) REFERENCES ...`.

**Attributes**

- `kind`: Always `"foreignKey"`.
- `value`: `FOREIGN KEY (...) REFERENCES ...`.

### CreateTableSchema

```python
class CreateTableSchema(TypedDict)
```

Parsed `CREATE TABLE` (canonical SQL v1). Per-column lists align with `columns`.

**Attributes**

- `table`: Table name.
- `columns`: Columns with resolved types, in order.
- `identityColumn`: `INTEGER PRIMARY KEY AUTOINCREMENT` column; empty when none.
- `columnNotNull`: Per-column NOT NULL flags.
- `columnUnique`: Per-column UNIQUE flags.
- `columnPrimaryKey`: Per-column PRIMARY KEY flags.
- `columnDefaults`: Per-column DEFAULT expression text; empty when none.
- `columnChecks`: Per-column CHECK expression text; empty when none.
- `columnReferences`: Per-column REFERENCES targets.
- `tableConstraints`: Table-level constraints, in order.

### SchemaCreate

```python
class SchemaCreate(TypedDict)
```

`CREATE TABLE` action with its durable fingerprint.

**Attributes**

- `schema`: Parsed table schema.
- `fingerprint`: Structured schema fingerprint (hex SHA-256).
- `noop`: True when the catalog already holds this exact fingerprint.

### SchemaActionNone

```python
class SchemaActionNone(TypedDict)
```

`SchemaAction` member `none`.

Not DDL.

**Attributes**

- `kind`: Always `"none"`.

### SchemaActionCreate

```python
class SchemaActionCreate(TypedDict)
```

`SchemaAction` member `create`.

`CREATE TABLE`.

**Attributes**

- `kind`: Always `"create"`.
- `value`: `CREATE TABLE`.

### SchemaActionDrop

```python
class SchemaActionDrop(TypedDict)
```

`SchemaAction` member `drop`.

`DROP TABLE` of the named table.

**Attributes**

- `kind`: Always `"drop"`.
- `value`: `DROP TABLE` of the named table.

### ResolvedStatement

```python
class ResolvedStatement(TypedDict)
```

Host-produced typed proof bound to one exact canonical statement.

**Attributes**

- `statementHash`: SHA-256 hex of the exact canonical SQL this proof claims.
- `outputColumns`: SELECT / RETURNING / VALUES output columns in order.
- `physicalAccesses`: Physical tables/columns referenced (authorization).
- `assignments`: Mutation destination assignments.
- `textCollateSites`: TEXT expression spans needing bytewise collation.
- `integerArithSites`: INTEGER overflow sites (`+` `-` `*` `abs`).
- `functions`: Function names invoked (folded), for authorization.
- `schemaAction`: DDL action + fingerprint.

### AdapterReceipt

```python
class AdapterReceipt(TypedDict)
```

Replay receipt the host asks the adapter to persist with the batch.

**Attributes**

- `guestLen`: Guest statement count inside the receipt wrap (excluding host prune/select).
- `guestHash`: Guest `requestHash` compared on replay.

### AdapterStatement

```python
class AdapterStatement(TypedDict)
```

One host-lowered statement with its proof.

**Attributes**

- `sql`: Canonical SQL text.
- `parameters`: Positional bind values.
- `kind`: Statement classification.
- `maxRows`: Row cap for queries; `0` means adapter default.
- `resultSelection`: Which outcome parts to return.
- `proof`: Typed proof bound to `sql`.
- `parameterSets`: Execute-many bind sets, as `DbStatement.parameterSets`. The proof covers every set: each set binds the same type at each position, or NULL.

### AdapterExecuteRequest

```python
class AdapterExecuteRequest(TypedDict)
```

Host -> adapter batch: proven statements plus isolation and receipt.

**Attributes**

- `operationId`: Host-chosen idempotency key.
- `requestHash`: SHA-256 hex of the idempotency-relevant request.
- `statements`: Statements in execution order.
- `deadlineUnixMs`: Deadline hint; `0` means none.
- `isolation`: Transaction isolation the adapter must realize.
- `receipt`: Replay receipt to persist; zero/empty when not required.
- `commitNotices`: Wake-up hints to publish when this request's transaction commits. Sent only to a session that advertises `nativeSubscriptions`; an adapter that does not advertise it ignores them. At most `maxCommitNoticesPerRequest` entries.
- `locks`: Named, transaction-scoped locks the adapter takes before the request's first statement and holds until its transaction ends (the request's own transaction, or the open transaction an `executeOnHandle` runs in). The adapter takes them in one fixed order, ascending by engine lock key, so the locks of one request never wait on each other in a cycle. A handle keeps the locks its earlier requests took, so handles that take locks over several requests can still deadlock. A wait is bounded by the request's deadline; a deadlock is a confirmed abort (`transactionAborted`). A lock gives exclusion only: it never refreshes a snapshot the transaction already took. Every adapter honours them: one with `nativeTransactionLocks` maps each name to an engine lock, and a single-writer engine meets them with its writer lock. Refused with `invalidParams` on a read view or snapshot. Each name is 1 to `maxTxnLockNameBytes` bytes of `a`-`z`, `0`-`9`, `_`, `-`, `.` and `:`, starting with a letter; at most `maxTxnLocksPerRequest` names, no repeats. Host requests only: guest batches carry none.
- `skipLockedStatements`: Zero-based indexes of `statements` that are skip-locked claims. Each is an `UPDATE` of one table whose `WHERE` starts with `<column> IN (SELECT <column> FROM <same table> ...)`: the subquery chooses candidates and the update claims them in one statement. An adapter with `skipLockedClaims` makes the subquery pass over rows another open transaction holds (PostgreSQL `FOR UPDATE SKIP LOCKED`) instead of waiting for them; any other adapter runs the statement as written, which is still one atomic choose-and-claim. A claim may therefore find nothing while a held candidate's holder is still deciding; the caller tries again later. Each index is below the statement count, no repeats, at most `maxTxnLocksPerRequest` entries.

### DbCommitNotice

```python
class DbCommitNotice(TypedDict)
```

One post-commit wake-up hint carried by an `AdapterExecuteRequest`.

The adapter publishes `channel` to every subscriber of this unit when the
request's transaction commits, and only if at least one of `statements`
changed a row. Nothing is published for a transaction that rolls back.
Subscribers of one channel see one hint per commit at most, and hints
from one commit may fold together; they are never a message log.

**Attributes**

- `channel`: Channel name: 1 to 32 bytes of `a`-`z`, `0`-`9` and `_`, starting with a letter. The adapter maps it to an engine channel of its own.
- `statements`: Zero-based indexes into the request's `statements` whose changed rows fire the hint. Each index is below the statement count.

### DbSubscription

```python
class DbSubscription(TypedDict)
```

Success payload of `AdapterDatabaseSession.subscribe`.

**Attributes**

- `id`: Opaque adapter-chosen id, valid only on the session that opened it.

### DbSubscriptionReplyOk

```python
class DbSubscriptionReplyOk(TypedDict)
```

`DbSubscriptionReply` member `ok`.

Success: the subscription, already listening.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the subscription, already listening.

### DbSubscriptionReplyErr

```python
class DbSubscriptionReplyErr(TypedDict)
```

`DbSubscriptionReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### DbNotifications

```python
class DbNotifications(TypedDict)
```

Success payload of `AdapterDatabaseSession.awaitNotifications`.

**Attributes**

- `channels`: Subscribed channels published by another process's commit since the previous answer, each at most once, in any order. Empty when the wait ended with nothing to report.
- `resynced`: True when the adapter may have missed hints since the previous answer (its listener connection was lost and has been re-established). The subscriber then re-reads everything it waits on, as at start.

### DbNotificationsReplyOk

```python
class DbNotificationsReplyOk(TypedDict)
```

`DbNotificationsReply` member `ok`.

Success: hints since the previous answer.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: hints since the previous answer.

### DbNotificationsReplyErr

```python
class DbNotificationsReplyErr(TypedDict)
```

`DbNotificationsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### StatementResult

```python
class StatementResult(TypedDict)
```

Outcome of one statement.

**Attributes**

- `rows`: Result rows (empty unless `rows` selected).
- `columns`: Result column descriptors.
- `rowsAffected`: Rows changed by a mutation.

### DbTiming

```python
class DbTiming(TypedDict)
```

Engine timing on `ExecuteReply`.

**Attributes**

- `attemptElapsedUs`: Monotonic duration of this handler attempt (microseconds).
- `dbExecutionUs`: Engine-reported SQL/transaction time when available (`0` = omitted).
- `dbTimingSource`: How `dbExecutionUs` was measured.

### ExecuteReply

```python
class ExecuteReply(TypedDict)
```

Success payload of `execute`.

**Attributes**

- `operationId`: Echo of the request `operationId`.
- `statements`: Per-statement results in request order.
- `timing`: Engine timing.

### ExecuteResultReplyOk

```python
class ExecuteResultReplyOk(TypedDict)
```

`ExecuteResultReply` member `ok`.

Success: statement results.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: statement results.

### ExecuteResultReplyErr

```python
class ExecuteResultReplyErr(TypedDict)
```

`ExecuteResultReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### ExecuteStreamHead

```python
class ExecuteStreamHead(TypedDict)
```

First frame of a streamed execute reply: what the reply is about.

**Attributes**

- `operationId`: Echo of the request `operationId`.
- `statementCount`: Number of `statement` frames that follow, one per request statement.

### ExecuteStreamStatement

```python
class ExecuteStreamStatement(TypedDict)
```

Opens one statement result inside a streamed execute reply. Its rows, if
any, follow in `rows` frames until the next `statement`, `end` or `err`.

**Attributes**

- `index`: Request statement index, `0`-based and increasing by one per frame.
- `columns`: Result column descriptors.
- `rowsAffected`: Rows changed by a mutation.

### ExecuteStreamFrameHead

```python
class ExecuteStreamFrameHead(TypedDict)
```

`ExecuteStreamFrame` member `head`.

First frame.

**Attributes**

- `kind`: Always `"head"`.
- `value`: First frame.

### ExecuteStreamFrameStatement

```python
class ExecuteStreamFrameStatement(TypedDict)
```

`ExecuteStreamFrame` member `statement`.

Opens the next statement result.

**Attributes**

- `kind`: Always `"statement"`.
- `value`: Opens the next statement result.

### ExecuteStreamFrameRows

```python
class ExecuteStreamFrameRows(TypedDict)
```

`ExecuteStreamFrame` member `rows`.

Rows of the open statement, in order.

**Attributes**

- `kind`: Always `"rows"`.
- `value`: Rows of the open statement, in order.

### ExecuteStreamFrameEnd

```python
class ExecuteStreamFrameEnd(TypedDict)
```

`ExecuteStreamFrame` member `end`.

Last frame: the batch committed; engine timing.

**Attributes**

- `kind`: Always `"end"`.
- `value`: Last frame: the batch committed; engine timing.

### ExecuteStreamFrameErr

```python
class ExecuteStreamFrameErr(TypedDict)
```

`ExecuteStreamFrame` member `err`.

Last frame: the batch failed; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Last frame: the batch failed; `code` is a `PluginErrorCode` wire string.

### ExecuteStreamReplyInline

```python
class ExecuteStreamReplyInline(TypedDict)
```

`ExecuteStreamReply` member `inline`.

Success: every frame, concatenated, at most `maxScalarBytes`.

**Attributes**

- `kind`: Always `"inline"`.
- `value`: Success: every frame, concatenated, at most `maxScalarBytes`.

### ExecuteStreamReplyStream

```python
class ExecuteStreamReplyStream(TypedDict)
```

`ExecuteStreamReply` member `stream`.

Success: the frames as a byte stream.

**Attributes**

- `kind`: Always `"stream"`.
- `value`: Success: the frames as a byte stream.

### ExecuteStreamReplyErr

```python
class ExecuteStreamReplyErr(TypedDict)
```

`ExecuteStreamReply` member `err`.

Typed failure before any frame; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure before any frame; `code` is a `PluginErrorCode` wire string.

### DbCapabilities

```python
class DbCapabilities(TypedDict)
```

Semantic SQL-contract advertisement. Diagnostic engine identity is not
part of the capability plane — see `DbBootstrap`.

**Attributes**

- `sqlContractVersion`: Bookclerk SQL contract version.
- `atomicBatch`: Guest can run a bounded statement list as one SQL transaction.
- `returning`: Guest SQL supports `RETURNING`.
- `affectedRows`: Guest reports `rowsAffected`.
- `schemaMigrations`: Guest versions schema with a `bookclerk_schema_migrations` table.
- `cancellation`: Guest honors RPC/session cancellation.
- `timing`: Guest can fill `DbTiming.dbExecutionUs`. Not a host connect minimum.
- `maxBinds`: Maximum bound parameters per statement.
- `maxStatements`: Maximum statements in one atomic batch.
- `maxResultRows`: Maximum rows a query statement may return.
- `maxPayloadBytes`: Maximum UTF-8 bytes of SQL plus binds per statement.
- `maxResultBytes`: Maximum encoded bytes of one statement's result rows.
- `maxCellBytes`: Maximum UTF-8 / blob bytes of one result cell.
- `maxRequestBytes`: Maximum encoded bytes of one `ExecuteRequest`.
- `maxAtomicResultBytes`: Maximum encoded bytes of one `ExecuteReply`.
- `pluginDatabases`: Append-only. Adapter can open additional isolated sessions for plugin-owned database bindings (per-binding file / schema / database).
- `maxFunctionArgs`: Maximum arguments in one physical function call after adapter hiding (nested min / max / coalesce). Portable json_object is already ≤ 32 arguments (16 pairs). `0` is unspecified.
- `maxSchemaColumns`: Maximum columns in one CREATE TABLE / result row. `0` is unspecified.
- `maxPatternBytes`: Maximum UTF-8 bytes of a BookclerkSQL LIKE pattern value (literals and TEXT binds). Adapters that expand LIKE into GLOB must advertise a conservative value that still fits the physical pattern cap. `0` is unspecified.
- `maxLoweredStatementBytes`: Retired in BookclerkSQL v2: hosts no longer read it, and adapters send `0`. It bounded the lowered SQL of an engine with a physical statement-length cap. The ordinal stays reserved.
- `consistentBackupRead`: Adapter can expose one stable logical database state while the host reads schema, rows, and identity.
- `atomicUnitRestore`: Adapter can destructively replace one logical database unit so an ordinary restore failure does not leave that unit partially replaced.
- `maxStreamedResultBytes`: Maximum encoded bytes of one `ExecuteReply` answered through `executeStreamed` (the sum of its frames' statement results). `0` means the adapter does not stream and callers stay under the inline caps. When set it is at least `maxAtomicResultBytes`.
- `maxStreamedResultRows`: Maximum rows one statement may return through `executeStreamed`. `0` means the adapter does not stream. When set it is at least `maxResultRows`.
- `nativeSubscriptions`: The session publishes `commitNotices` when their transaction commits and serves `subscribe` / `awaitNotifications` / `unsubscribe` (post-commit wake-up hints across processes, such as PostgreSQL `LISTEN`/`NOTIFY`). Hints never replace reading the database: a subscriber still re-reads on start, on `resynced` and on a slow safety sweep.
- `maxSessionHandles`: Most snapshot and transaction handles one `AdapterDatabaseSession` may hold open at once (`openSnapshot`, `beginTransaction`). `0` means the adapter offers no handles; a BookclerkSQL v2 adapter offers at least 2.
- `maxTransactionMillis`: Longest lifetime, in milliseconds, `beginTransaction` accepts. A request for more is clamped to it. `0` means the adapter offers no read-write transactions.
- `maxSnapshotMillis`: Longest lifetime, in milliseconds, `openSnapshot` accepts. A request for more is clamped to it. `0` means the adapter offers no snapshots.
- `maxAdapterHandles`: Most snapshot and transaction handles open at once across every session of this adapter process. A begin past it waits for one to close, within the begin's lifetime, then fails with `unavailable`. `0` means the adapter offers no handles.
- `maxParameterSets`: Most parameter sets one execute-many statement may carry (`DbStatement.parameterSets`). `0` means the adapter takes no execute-many statements. Each set is still held to `maxBinds` and `maxPayloadBytes`, and the whole request to `maxRequestBytes`.
- `bulkInsert`: The adapter lowers a qualifying execute-many `INSERT` to fewer physical statements (multi-row `INSERT`) instead of one per set. Results are the same either way; this only advertises the acceleration.
- `nativeTransactionLocks`: The adapter maps `AdapterExecuteRequest.locks` to engine locks (PostgreSQL `pg_advisory_xact_lock`), so transactions that name different locks still write at the same time. Without it the adapter meets every lock with its single writer lock. Locks are honoured either way; this only advertises how.
- `skipLockedClaims`: The adapter lowers `AdapterExecuteRequest.skipLockedStatements` so a claim passes over candidates another transaction holds (PostgreSQL `FOR UPDATE SKIP LOCKED`). Without it the claim runs as written, under the engine's own row or writer locks. Results are correct either way; this only advertises the optimization.

### DbBootstrapReplyOk

```python
class DbBootstrapReplyOk(TypedDict)
```

`DbBootstrapReply` member `ok`.

Success: bootstrap metadata.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: bootstrap metadata.

### DbBootstrapReplyErr

```python
class DbBootstrapReplyErr(TypedDict)
```

`DbBootstrapReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### DbBootstrap

```python
class DbBootstrap(TypedDict)
```

Bootstrap-only diagnostic metadata (not a capability).

**Attributes**

- `engine`: Diagnostic physical engine name. Hosts must not admit or generate SQL from this value. Any string is valid.

### DbCapabilitiesReplyOk

```python
class DbCapabilitiesReplyOk(TypedDict)
```

`DbCapabilitiesReply` member `ok`.

Success: capability advertisement.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: capability advertisement.

### DbCapabilitiesReplyErr

```python
class DbCapabilitiesReplyErr(TypedDict)
```

`DbCapabilitiesReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### Database

```python
class Database(Protocol)
```

`databaseAdapter` entrypoint (`Entrypoints.databaseAdapter`).

#### Database.open_session

```python
async def open_session(self) -> AdapterSessionReply
```

Open one adapter session (capability negotiation + typed execute).

**Returns**

`AdapterSessionReply`

#### Database.drop_unit

```python
async def drop_unit(self, unit_ref: str) -> EmptyReply
```

Physically drop one provisioned binding unit (`unitRef` is adapter-owned).

**Args**

- `unit_ref`: Adapter-native unit (sqlite path or postgres database).

**Returns**

`EmptyReply`

### IdentityHighWater

```python
class IdentityHighWater(TypedDict)
```

Adapter-private identity high-water (sqlite_sequence / bookclerk_identity).
Column names live in the canonical backup schema, not this catalog.

**Attributes**

- `table`: Table whose identity column the mark belongs to.
- `last`: Highest generated or stored value that must not be reused.

### IdentityExportReplyOk

```python
class IdentityExportReplyOk(TypedDict)
```

`IdentityExportReply` member `ok`.

Success: identity high-water rows.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: identity high-water rows.

### IdentityExportReplyErr

```python
class IdentityExportReplyErr(TypedDict)
```

`IdentityExportReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### DbUnitHandle

```python
class DbUnitHandle(TypedDict)
```

Handle to an adapter-held read view, snapshot, transaction or staged unit,
from `AdapterDatabaseSession.openReadView` / `openSnapshot` /
`beginTransaction` / `openStagedUnit`.

**Attributes**

- `id`: Opaque, unguessable adapter-chosen id, valid only on the session that opened it and only while the handle is open. 1 to 128 bytes of ASCII letters, digits, `-`, `_`, `.` or `:`; the host refuses any other id.
- `replacesInPlace`: Staged units only: true when `commitStagedUnit` replaces the live unit under its existing identity; false when it answers a new `unitRef` the host must rebind to. Always false for read views, snapshots and transactions.

### DbUnitHandleReplyOk

```python
class DbUnitHandleReplyOk(TypedDict)
```

`DbUnitHandleReply` member `ok`.

Success: the opened handle.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: the opened handle.

### DbUnitHandleReplyErr

```python
class DbUnitHandleReplyErr(TypedDict)
```

`DbUnitHandleReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### StagedUnitCommit

```python
class StagedUnitCommit(TypedDict)
```

Outcome of `AdapterDatabaseSession.commitStagedUnit`.

**Attributes**

- `unitRef`: Empty when the staged unit replaced the live unit in place; otherwise the adapter-native identity of the new unit (the old one is left untouched for the host to drop after it rebinds).

### StagedUnitCommitReplyOk

```python
class StagedUnitCommitReplyOk(TypedDict)
```

`StagedUnitCommitReply` member `ok`.

Success: where the restored unit now lives.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: where the restored unit now lives.

### StagedUnitCommitReplyErr

```python
class StagedUnitCommitReplyErr(TypedDict)
```

`StagedUnitCommitReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### UserRelationsReplyOk

```python
class UserRelationsReplyOk(TypedDict)
```

`UserRelationsReply` member `ok`.

Success: user relation names.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: user relation names.

### UserRelationsReplyErr

```python
class UserRelationsReplyErr(TypedDict)
```

`UserRelationsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### AdapterDatabaseSession

```python
class AdapterDatabaseSession(Protocol)
```

Host ↔ database adapter plugin. Capability negotiation + typed execute only.

#### AdapterDatabaseSession.capabilities

```python
async def capabilities(self) -> DbCapabilitiesReply
```

Semantic SQL-contract advertisement for this session.

**Returns**

`DbCapabilitiesReply`

#### AdapterDatabaseSession.execute

```python
async def execute(self, request: AdapterExecuteRequest) -> ExecuteResultReply
```

Canonical SQL + required structured proofs (not JSON).

**Args**

- `request`: Proven statements plus isolation and receipt.

**Returns**

`ExecuteResultReply`

#### AdapterDatabaseSession.close

```python
async def close(self) -> EmptyReply
```

Release the session; further calls fail.

**Returns**

`EmptyReply`

#### AdapterDatabaseSession.bootstrap

```python
async def bootstrap(self) -> DbBootstrapReply
```

Bootstrap-only SeaORM proxy metadata (not part of DbCapabilities).

**Returns**

`DbBootstrapReply`

#### AdapterDatabaseSession.export_identity

```python
async def export_identity(self) -> IdentityExportReply
```

Snapshot/identity/restore primitives (not a SQL dialect API).

**Returns**

`IdentityExportReply`

#### AdapterDatabaseSession.import_identity

```python
async def import_identity(self, rows: list[IdentityHighWater]) -> EmptyReply
```

Restore identity high-water marks captured by `exportIdentity`.

**Args**

- `rows`: High-water rows to apply.

**Returns**

`EmptyReply`

#### AdapterDatabaseSession.list_user_relations

```python
async def list_user_relations(self) -> UserRelationsReply
```

Names of user relations present in the logical database unit.

**Returns**

`UserRelationsReply`

#### AdapterDatabaseSession.prepare_unit_restore

```python
async def prepare_unit_restore(self) -> EmptyReply
```

Enter restore mode for one logical unit (`atomicUnitRestore`).

**Returns**

`EmptyReply`

#### AdapterDatabaseSession.drop_user_relations

```python
async def drop_user_relations(self, names: list[str]) -> EmptyReply
```

Drop the named user relations during restore.

**Args**

- `names`: Relation names from `listUserRelations`.

**Returns**

`EmptyReply`

#### AdapterDatabaseSession.assert_restore_constraints

```python
async def assert_restore_constraints(self) -> EmptyReply
```

Verify constraints hold after restore rows were written.

**Returns**

`EmptyReply`

#### AdapterDatabaseSession.execute_streamed

```python
async def execute_streamed(self, request: AdapterExecuteRequest) -> ExecuteStreamReply
```

`execute` whose reply is framed (`ExecuteStreamFrame`) and counted against
`maxStreamedResultBytes` / `maxStreamedResultRows` instead of the inline
caps. One transaction, one snapshot; `unsupported` when the adapter
advertises no streamed budget.

**Args**

- `request`: Proven statements plus isolation and receipt.

**Returns**

`ExecuteStreamReply`

#### AdapterDatabaseSession.open_read_view

```python
async def open_read_view(self) -> DbUnitHandleReply
```

Open one consistent, read-only view of this unit for backup capture.
Every read through `executeOnHandle` and `exportHandleIdentity` sees the
same point in time; the adapter realizes it its own way (a read
transaction, an exported copy). `unsupported` unless the adapter
advertises `consistentBackupRead`.

**Returns**

`DbUnitHandleReply`

#### AdapterDatabaseSession.open_staged_unit

```python
async def open_staged_unit(self) -> DbUnitHandleReply
```

Open a fresh, empty staging unit beside the live one for restore. Writes
through `executeOnHandle` land only in the staging unit until
`commitStagedUnit`; the live unit is untouched until then. `unsupported`
unless the adapter advertises `atomicUnitRestore`.

**Returns**

`DbUnitHandleReply`

#### AdapterDatabaseSession.execute_on_handle

```python
async def execute_on_handle(
    self,
    handle: str,
    request: AdapterExecuteRequest,
) -> ExecuteResultReply
```

Run one atomic batch on a read view or snapshot (reads only), inside an
open transaction (no commit of its own), or on a staged unit.

**Args**

- `handle`: `DbUnitHandle.id` from this session.
- `request`: Proven statements plus isolation and receipt.

**Returns**

`ExecuteResultReply`

#### AdapterDatabaseSession.export_handle_identity

```python
async def export_handle_identity(self, handle: str) -> IdentityExportReply
```

Identity high-water marks as the handle sees them.

**Args**

- `handle`: `DbUnitHandle.id` from this session.

**Returns**

`IdentityExportReply`

#### AdapterDatabaseSession.import_handle_identity

```python
async def import_handle_identity(
    self,
    handle: str,
    rows: list[IdentityHighWater],
) -> EmptyReply
```

Apply identity high-water marks to a staged unit.

**Args**

- `handle`: Staged `DbUnitHandle.id` from this session.
- `rows`: High-water rows to apply.

**Returns**

`EmptyReply`

#### AdapterDatabaseSession.assert_handle_constraints

```python
async def assert_handle_constraints(self, handle: str) -> EmptyReply
```

Fail unless every constraint of the staged unit holds.

**Args**

- `handle`: Staged `DbUnitHandle.id` from this session.

**Returns**

`EmptyReply`

#### AdapterDatabaseSession.commit_staged_unit

```python
async def commit_staged_unit(self, handle: str) -> StagedUnitCommitReply
```

Atomically make the staged unit the live unit: afterwards either the
whole restored unit is live or the old one still is. Closes the handle.

**Args**

- `handle`: Staged `DbUnitHandle.id` from this session.

**Returns**

`StagedUnitCommitReply`

#### AdapterDatabaseSession.close_handle

```python
async def close_handle(self, handle: str) -> EmptyReply
```

Release a read view, a snapshot or a transaction (rolling it back), or
discard an uncommitted staged unit. Unknown or already-closed handles
are success.

**Args**

- `handle`: `DbUnitHandle.id` from this session.

**Returns**

`EmptyReply`

#### AdapterDatabaseSession.subscribe

```python
async def subscribe(self, channels: list[str]) -> DbSubscriptionReply
```

Start listening for commit hints on `channels` of this unit. Answers
once the listener is active, so a subscriber that reads the database
after this returns misses no commit that follows its read. `unsupported`
unless the session advertises `nativeSubscriptions`.

**Args**

- `channels`: 1 to `maxSubscriptionChannels` channel names.

**Returns**

`DbSubscriptionReply`

#### AdapterDatabaseSession.await_notifications

```python
async def await_notifications(
    self,
    subscription: str,
    wait_ms: int,
) -> DbNotificationsReply
```

Wait up to `waitMs` (at most `maxNotificationWaitMs`) for hints on a
subscription, answering at once when some are pending. Hints that arrive
between two calls fold into the next answer. One call at a time per
subscription.

**Args**

- `subscription`: `DbSubscription.id` from this session.
- `wait_ms`: Longest wait in milliseconds; `0` answers at once.

**Returns**

`DbNotificationsReply`

#### AdapterDatabaseSession.unsubscribe

```python
async def unsubscribe(self, subscription: str) -> EmptyReply
```

Stop a subscription. Unknown or already-stopped ids are success.

**Args**

- `subscription`: `DbSubscription.id` from this session.

**Returns**

`EmptyReply`

#### AdapterDatabaseSession.open_snapshot

```python
async def open_snapshot(self, lifetime_millis: int) -> DbUnitHandleReply
```

Open a read-only snapshot: every batch through `executeOnHandle` sees
the one point in time fixed before this call returns, and anything but
a `SELECT` is refused. The adapter ends the snapshot itself when its
lifetime passes. `unsupported` when `maxSnapshotMillis` is `0`;
`unavailable` when the session or adapter handle budget stays full.

**Args**

- `lifetime_millis`: Requested lifetime; `0` means 30 s; clamped to `maxSnapshotMillis`.

**Returns**

`DbUnitHandleReply`

#### AdapterDatabaseSession.begin_transaction

```python
async def begin_transaction(self, lifetime_millis: int, label: str) -> DbUnitHandleReply
```

Begin a serializable read-write transaction pinned to one connection.
Batches through `executeOnHandle` run in order inside it; nothing is
visible to others until `commitTransaction`. When the lifetime passes
before commit is sent, the adapter cancels running work, rolls back and
refuses further calls (a commit already sent may still finish after the
lifetime, so elapsed time alone does not prove a rollback).
`unsupported` when `maxTransactionMillis` is `0`; `unavailable` or
`deadline_exceeded` when no connection or writer frees up within the
lifetime.

**Args**

- `lifetime_millis`: Requested lifetime; `0` means 2 s; clamped to `maxTransactionMillis`.
- `label`: Host operation name, for the adapter's logs only.

**Returns**

`DbUnitHandleReply`

#### AdapterDatabaseSession.commit_transaction

```python
async def commit_transaction(self, handle: str) -> EmptyReply
```

Commit a transaction and close its handle. `ok` means committed;
`outcome_unknown` means commit was sent without confirmation (also an
absent result or an error whose code is not an ABI error code);
`transaction_aborted` means a retryable confirmed rollback; any other
ABI error code means a confirmed rollback of this commit. A handle the adapter no longer holds answers
`not_found`, which says nothing about an earlier commit of that handle
(its reply may have been lost after the engine committed), so it never
resolves an earlier `outcome_unknown`: the caller reconciles that from
its own receipt.

**Args**

- `handle`: Transaction `DbUnitHandle.id` from this session.

**Returns**

`EmptyReply`

#### AdapterDatabaseSession.rollback_transaction

```python
async def rollback_transaction(self, handle: str) -> EmptyReply
```

Roll a transaction back and close its handle. An unknown, expired or
already-closed transaction is success.

**Args**

- `handle`: Transaction `DbUnitHandle.id` from this session.

**Returns**

`EmptyReply`

### GuestDatabase

```python
class GuestDatabase(Protocol)
```

Host-granted SQL for job plugin authors. SDK `DatabaseBinding` mirrors the
Cloudflare Workers D1 surface (`prepare`/`bind`/`run`/`first`/`all`/`raw`,
`batch`, `exec`) over this typed `execute` transport; wire types stay Cap'n
`ExecuteRequest`/`ExecuteReply`.

#### GuestDatabase.execute

```python
async def execute(self, request: ExecuteRequest) -> ExecuteResultReply
```

Run one typed statement batch.

**Args**

- `request`: Statements, binds, and deadline.

**Returns**

`ExecuteResultReply`

#### GuestDatabase.close

```python
async def close(self) -> EmptyReply
```

Release the session; further calls fail.

**Returns**

`EmptyReply`

#### GuestDatabase.limits

```python
async def limits(self) -> DbCapabilitiesReply
```

Negotiated limits of this session, so guests size requests and reads
before sending instead of discovering caps from errors.

**Returns**

`DbCapabilitiesReply`

#### GuestDatabase.execute_streamed

```python
async def execute_streamed(self, request: ExecuteRequest) -> ExecuteStreamReply
```

`execute` whose reply is framed (`ExecuteStreamFrame`) and counted against
the session's `maxStreamedResultBytes` / `maxStreamedResultRows`, so a
result past the inline caps still arrives whole. `unsupported` when the
session advertises no streamed budget.

**Args**

- `request`: Statements, binds, and deadline.

**Returns**

`ExecuteStreamReply`

### PluginMigrationOpSchema

```python
class PluginMigrationOpSchema(TypedDict)
```

`PluginMigrationOp` member `schema`.

Admitted DDL statement text.

**Attributes**

- `kind`: Always `"schema"`.
- `value`: Admitted DDL statement text.

### PluginMigrationOpData

```python
class PluginMigrationOpData(TypedDict)
```

`PluginMigrationOp` member `data`.

Admitted DML statement text.

**Attributes**

- `kind`: Always `"data"`.
- `value`: Admitted DML statement text.

### PluginMigration

```python
class PluginMigration(TypedDict)
```

One plugin-owned migration application. `id` is an opaque plugin-chosen
stable identity (name, UUID, timestamp-like string, or digits-as-text).
Bookclerk assigns no order, version, or predecessor meaning to `id`.
Registration order is the forward sequence.

**Attributes**

- `id`: Opaque plugin-chosen stable identity.
- `operations`: Operations in forward order; at most `maxPluginMigrationOps`.

### PluginMigrationsOk

```python
class PluginMigrationsOk(TypedDict)
```

Success payload of `PluginWorker.databaseMigrations`.

**Attributes**

- `migrations`: At most `maxListPage` entries; aggregate id+SQL bytes at most `maxPluginMigrationRegistrationBytes`; total operations at most `maxPluginMigrationTotalOps`.

### PluginMigrationsReplyOk

```python
class PluginMigrationsReplyOk(TypedDict)
```

`PluginMigrationsReply` member `ok`.

Success: ordered migration sequence.

**Attributes**

- `kind`: Always `"ok"`.
- `value`: Success: ordered migration sequence.

### PluginMigrationsReplyErr

```python
class PluginMigrationsReplyErr(TypedDict)
```

`PluginMigrationsReply` member `err`.

Typed failure; `code` is a `PluginErrorCode` wire string.

**Attributes**

- `kind`: Always `"err"`.
- `value`: Typed failure; `code` is a `PluginErrorCode` wire string.

### PluginWorker

```python
class PluginWorker(Protocol)
```

Plugin bootstrap capability: the guest's root object (Workers `default`
export analogue). `describe()` first; `open()` once per invocation.

#### PluginWorker.describe

```python
async def describe(self) -> DescribeReply
```

Identity, ABI version, negotiated features, and typed capabilities.

**Returns**

`DescribeReply`

#### PluginWorker.open

```python
async def open(self, invocation: Invocation, bindings: Bindings) -> EntrypointsReply
```

Open the exported entrypoints for one invocation with host-granted
bindings. Entrypoints the manifest does not export are null.

**Args**

- `invocation`: Host-issued invocation identity.
- `bindings`: Granted `env` bindings.

**Returns**

`EntrypointsReply`

#### PluginWorker.shutdown

```python
async def shutdown(self) -> EmptyReply
```

Flush and release resources before the process exits.

**Returns**

`EmptyReply`

#### PluginWorker.database_migrations

```python
async def database_migrations(self, binding: str) -> PluginMigrationsReply
```

Complete ordered plugin-owned migration sequence for one named binding.
The host calls this before `open` while provisioning `[[databases]]`
(a binding must be migrated before any `Bindings.databases` session is
handed out). Empty list means the binding has no plugin-owned migrations.
Bounded by `maxListPage` / `maxPluginMigrationOps` /
`maxPluginMigrationTotalOps` / `maxScalarBytes` /
`maxPluginMigrationRegistrationBytes`.

**Args**

- `binding`: Binding name from `plugin.toml`.

**Returns**

`PluginMigrationsReply`

## Constants

### ObjectChangeKind

```python
ObjectChangeKind = Literal['changed', 'upserted', 'removed']
```

What happened to an object in a change feed. Unknown codes are kept and
treated as `changed`.

### SettingNetworkKind

```python
SettingNetworkKind = Literal['fetch', 'tcp']
```

How a setting's destination is reached.

### SettingGrantState

```python
SettingGrantState = Literal['approved', 'pending', 'unset', 'invalid']
```

Where a network setting's destination stands.

### PluginErrorCode

```python
PluginErrorCode = Literal['invalid_params', 'unauthorized', 'forbidden', 'not_found', 'unavaila...
```

Stable `PluginError.code` strings. Unknown future codes are forwarded
as-is; SDKs surface them as a local `unknown` while keeping the raw wire
code.

### Entrypoint

```python
Entrypoint = Literal['storefront', 'storage', 'databaseAdapter', 'remoteLibrary', 'cli', '...
```

Named entrypoint a plugin exports (Cloudflare Workers named-entrypoint
analogue). Each value is a capability the host calls over RPC; triggers on
the default entrypoint (`event`, `job`) are declared separately.

### PersonalMatch

```python
PersonalMatch = Literal['products', 'identifiers']
```

How `readPersonalState` and `writePersonalState` name titles.

### RatingScaleKind

```python
RatingScaleKind = Literal['wholeStars', 'halfStars', 'points', 'thumbs']
```

What kind of scale a store rates titles on.

### ReadingStatus

```python
ReadingStatus = Literal['unknown', 'none', 'wantToRead', 'reading', 'read', 'didNotFinish']
```

Where the account holder is with a title on a store that tracks reading.

### PortalAuthMode

```python
PortalAuthMode = Literal['unspecified', 'password', 'oauth', 'none']
```

Portal Accounts connect mode for storefronts.

### CliArgKind

```python
CliArgKind = Literal['string', 'bool', 'int', 'path']
```

Value kind for a `CliArgSpec`.

### SignInFieldKind

```python
SignInFieldKind = Literal['username', 'password', 'choice', 'hidden']
```

What a `SignInField` holds.

### WorkKind

```python
WorkKind = Literal['unspecified', 'book', 'podcast']
```

What family of creative work a record describes (FRBR work). Every record
names one: `unspecified` is refused by the host, so a guest that forgets
the field fails instead of silently describing a book. Whether a podcast
work is a show or an episode is structural, not a kind: an episode names
its show through `parentProductId`, a show names no parent.

### ExpressionKind

```python
ExpressionKind = Literal['unspecified', 'text', 'narration', 'dramatisation', 'graphic', 'orig...
```

How a work is realised (FRBR expression): the kind of content you get,
independent of the carrier. A translation is not a kind: the expression's
language and its translator credits say it. `unspecified` is refused.

### MediaKind

```python
MediaKind = Literal['unspecified', 'audio', 'ebook', 'print']
```

Carrier of an edition (FRBR manifestation): what form you receive.
Whether the host acquires an edition depends on the storefront's
`MediaSupport.fetches` and what the host supports, not on this value
alone. `unspecified` is refused.

### IdentifierScheme

```python
IdentifierScheme = Literal['isbn', 'asin', 'openLibraryEdition', 'openLibraryWork', 'hardcoverBo...
```

Scheme of an external identifier. The scheme fixes whether the id names a
work or an edition, and whether it is strong (unique) or weak (shared).

### CreditRole

```python
CreditRole = Literal['author', 'narrator', 'translator', 'editor', 'illustrator', 'publish...
```

A contributor's responsibility for a work, expression or edition.

### CreditLevel

```python
CreditLevel = Literal['roleDefault', 'work', 'expression', 'edition']
```

Which level a credit attaches to. Ordinal 0 is the role's usual level, so
a guest sets this only when a credit departs from it.

### ScanEntitlement

```python
ScanEntitlement = Literal['unspecified', 'purchase', 'membership', 'loan', 'free']
```

On what terms an account holds a scanned title (`ScanBook.entitlement`).

### HoldingAccess

```python
HoldingAccess = Literal['unspecified', 'available', 'ended']
```

Whether an account can download or play a scanned title now
(`ScanBook.access`).

### FetchedFileRole

```python
FetchedFileRole = Literal['unspecified', 'part', 'whole', 'cover', 'catalogRecord', 'annotation...
```

What one fetched file is to the edition it belongs to.

### ChapterKind

```python
ChapterKind = Literal['unknown', 'chapters', 'tracks']
```

What a storefront's chapter markers mark (`PlainFetch.chapterKind`).

### CatalogSort

```python
CatalogSort = Literal['relevance', 'popularity', 'rating', 'title', 'author']
```

Catalog search ordering.

### CatalogField

```python
CatalogField = Literal['any', 'author', 'narrator', 'series', 'genre']
```

Catalog search facet restricting which field the query matches.

### PriceLookup

```python
PriceLookup = Literal['unspecified', 'product', 'isbn', 'asin', 'title']
```

How a purchase-hint query names the title to price.

### Abridgement

```python
Abridgement = Literal['unknown', 'unabridged', 'abridged']
```

Whether an edition is abridged.

### CreditSale

```python
CreditSale = Literal['unknown', 'accepted', 'refused']
```

Whether a store sells an edition for its membership credits.

### Explicitness

```python
Explicitness = Literal['unknown', 'clean', 'explicit']
```

Whether an edition is marked as explicit (adult) content. A patron scope
can hide explicit editions; `unknown` and `clean` editions stay visible.

### FeedKind

```python
FeedKind = Literal['unspecified', 'bestseller', 'deals', 'editorial', 'award']
```

What kind of list a feed is, so the host can word and place its shelf.

### OfferedCodec

```python
OfferedCodec = Literal['unknown', 'aac', 'alac', 'flac', 'mp3', 'opus', 'vorbis', 'eac3', 'a...
```

Audio codec of a stream a store offers (`QualityOffer.codec`). Spelled as
the host's probed codecs are, so an offer compares with a held file.

### OfferedAacProfile

```python
OfferedAacProfile = Literal['unknown', 'lc', 'he', 'heV2', 'xhe']
```

AAC profile of an offered AAC stream (`QualityOffer.aacProfile`).

### InvocationPurpose

```python
InvocationPurpose = Literal['serve', 'provision']
```

Why the host opens a plugin's entrypoints (`Invocation.purpose`).

### PassageKind

```python
PassageKind = Literal['unspecified', 'plot']
```

What a passage tells about its work.

### RemoteMedia

```python
RemoteMedia = Literal['image', 'audio']
```

The kind of public media `MediaDownloader.downloadMedia` downloads.

### MetadataField

```python
MetadataField = Literal['title', 'subtitle', 'description', 'publisher', 'publishedAt', 'lang...
```

A field of a `MetadataFileRecord`. Dialects declare in the manifest which
fields their format carries; a parsed record lists the ones its file
states, and a render request lists the ones to write.

### NotificationSeverity

```python
NotificationSeverity = Literal['info', 'warning', 'critical']
```

How urgent a notification is. Routing rules carry a minimum severity.

### NotificationAudience

```python
NotificationAudience = Literal['operational', 'patron', 'account']
```

Who a notification type is for. The account audience is reserved to the
host; a plugin may declare only operational and patron types.

### NotificationAlertAction

```python
NotificationAlertAction = Literal['none', 'trigger', 'resolve']
```

Lifecycle step of an alert, for services such as PagerDuty that open and
close incidents.

### NotifyDestinationKind

```python
NotifyDestinationKind = Literal['channel', 'personal']
```

Kind of destination a `Notifier` sends to.

### NotifySendState

```python
NotifySendState = Literal['accepted', 'delivered', 'ambiguous', 'deferred', 'rejected']
```

How far a message, or one recipient's copy, got when `send` returned.

### NotifyReportKind

```python
NotifyReportKind = Literal['delivered', 'delayed', 'bounced', 'complaint']
```

What a service reported about a message after it was accepted.

### NotifyCheckOutcome

```python
NotifyCheckOutcome = Literal['passed', 'warning', 'failed', 'skipped']
```

How one deliverability check or piece of advice came out.

### AiTask

```python
AiTask = Literal['textEmbeddings', 'speechToText']
```

What a model does. A model has exactly one task, and the task fixes the
shape of `AiRunParams.input` and of the reply.

### AiTextRole

```python
AiTextRole = Literal['document', 'query']
```

What a text is to an embedding model. Some models embed a search query
differently from the documents it is matched against.

### ActivityKind

```python
ActivityKind = Literal['wish', 'follow', 'progress', 'readingStatus', 'rating', 'review']
```

What an `ACTIVITY` entry or change is about. Each kind belongs to one
consent scope.

### ActivityFollowKind

```python
ActivityFollowKind = Literal['series', 'person']
```

What a follow follows.

### ActivityOutcome

```python
ActivityOutcome = Literal['saved', 'unchanged', 'outdated']
```

What came of a change.

### LinkCodeKind

```python
LinkCodeKind = Literal['patron', 'library']
```

Whom a link code is for.

### ProvisionGrantKind

```python
ProvisionGrantKind = Literal['none', 'apiToken', 'oauthAccessToken']
```

What kind of grant the operator gave a guided setup (`ProvisionGrant`).

### ObservabilitySignal

```python
ObservabilitySignal = Literal['logs', 'traces', 'metrics', 'dataPoints', 'tail']
```

One of the three observability signals, as Cloudflare Workers
Observability separates them.

### ObservabilityEncoding

```python
ObservabilityEncoding = Literal['otlpJson', 'otlpProtobuf', 'records']
```

How `ObservabilityBatch.body` is encoded.

### MetricsTemporality

```python
MetricsTemporality = Literal['cumulative', 'delta']
```

Aggregation temporality of the sums and histograms in a metrics batch.

### FinishedState

```python
FinishedState = Literal['unknown', 'unfinished', 'finished']
```

Whether the account holder marked a title finished on the store.

### PersonalWriteStatus

```python
PersonalWriteStatus = Literal['unknown', 'applied', 'refused', 'failed']
```

What happened to one change of `ContentSource.writePersonalState`.

### LibraryNameKind

```python
LibraryNameKind = Literal['series', 'author', 'narrator']
```

What a name of the library's books is the name of.

### DownloadState

```python
DownloadState = Literal['queued', 'downloading', 'acquired', 'failed']
```

How far the download of an edition is. A download just asked for shows once
its account's pace lets it start; until then the edition keeps the state of
the attempt before, or has none.

### DownloadFilter

```python
DownloadFilter = Literal['all', 'queued', 'downloading', 'acquired', 'failed']
```

Which downloads `Library.downloads` answers.

### DownloadAskOutcome

```python
DownloadAskOutcome = Literal['queued', 'unchanged']
```

What came of asking for a download.

### DbType

```python
DbType = Literal['unspecified', 'bool', 'int64', 'float64', 'text', 'bytes']
```

Universal database cell/parameter domain. Engine-native arrays, enums,
unsigned integers, and JSON text sentinels are not baseline ABI values.

### DbStatementKind

```python
DbStatementKind = Literal['execute', 'select', 'returning']
```

How the host classifies a statement for result handling.

### DbResultSelection

```python
DbResultSelection = Literal['discard', 'affectedRows', 'rows']
```

Which part of a statement's outcome the caller wants back.

### IsolationReq

```python
IsolationReq = Literal['atomicBatch', 'nestedSavepoint', 'consistentSnapshot']
```

Host → adapter execute. GuestDatabase stays ExecuteRequest-only.

### ResolvedSqlType

```python
ResolvedSqlType = Literal['integer', 'real', 'text', 'blob', 'boolean', 'null']
```

Resolved BookclerkSQL column type after type checking.

### IntegerArithKind

```python
IntegerArithKind = Literal['add', 'sub', 'mul', 'abs']
```

INTEGER `+` `-` `*` `abs` site lowered to overflow -> NULL.

### KeyPair

```python
KeyPair = TypedDict('KeyPair', {'from': str, 'to': str})
```

One source and target key.

**Attributes**

- `from`: Source object key (or source prefix).
- `to`: Target object key (or target prefix).

### MoveManyTarget

```python
MoveManyTarget = Union[MoveManyTargetPairs, MoveManyTargetPrefix]
```

What `Destination.moveMany` moves.

### OidcClientsReply

```python
OidcClientsReply = Union[OidcClientsReplyOk, OidcClientsReplyErr]
```

Result union of `Oidc.clients`.

### EntrypointsReply

```python
EntrypointsReply = Union[EntrypointsReplyOk, EntrypointsReplyErr]
```

Result union of `PluginWorker.open`.

### JobOutcome

```python
JobOutcome = Union[JobOutcomeCompleted, JobOutcomeRetryable, JobOutcomeRejected, JobOutcom...
```

Terminal or suspended result of `JobRunner.job`.

### EventResult

```python
EventResult = Union[EventResultAck, EventResultRetry, EventResultReject, EventResultDeadLet...
```

Per-event outcome inside an `EventConsumer.event` batch reply.

### EventBatchReply

```python
EventBatchReply = Union[EventBatchReplyOk, EventBatchReplyErr]
```

Result union of `EventConsumer.event`. `ok` has exactly one entry per
`EventBatch.events` entry, in order; a short list is a host-side error and
the missing tail is retried.

### EventReadReply

```python
EventReadReply = Union[EventReadReplyOk, EventReadReplyErr]
```

Result union of `EventPublisher.read`.

### HeadReply

```python
HeadReply = Union[HeadReplyOk, HeadReplyErr]
```

Result union of `Destination.head`.

### ListReply

```python
ListReply = Union[ListReplyOk, ListReplyErr]
```

Result union of `Destination.list`.

### GetReply

```python
GetReply = Union[GetReplyOk, GetReplyErr]
```

Result union of `Destination.get`.

### PutReply

```python
PutReply = Union[PutReplyOk, PutReplyErr]
```

Result union of `Destination.put` / `Destination.commit`.

### CopyReply

```python
CopyReply = Union[CopyReplyOk, CopyReplyErr]
```

Result union of `Destination.copy`.

### MoveReply

```python
MoveReply = Union[MoveReplyOk, MoveReplyErr]
```

Result union of `Destination.move`.

### MoveManyReply

```python
MoveManyReply = Union[MoveManyReplyOk, MoveManyReplyErr]
```

Result union of `Destination.moveMany`.

### DeleteManyReply

```python
DeleteManyReply = Union[DeleteManyReplyOk, DeleteManyReplyErr]
```

Result union of `Destination.deleteMany`.

### HeadManyReply

```python
HeadManyReply = Union[HeadManyReplyOk, HeadManyReplyErr]
```

Result union of `Destination.headMany`.

### TranslateKeysReply

```python
TranslateKeysReply = Union[TranslateKeysReplyOk, TranslateKeysReplyErr]
```

Result union of `Destination.translateKeys`.

### ChangesReply

```python
ChangesReply = Union[ChangesReplyOk, ChangesReplyErr]
```

Result union of `Destination.changes`.

### EmptyReply

```python
EmptyReply = Union[EmptyReplyOk, EmptyReplyErr]
```

Result union of `methods without a success payload`.

### PullReply

```python
PullReply = Union[PullReplyOk, PullReplyErr]
```

Result union of `ByteSource.pull`.

### OpenReply

```python
OpenReply = Union[OpenReplyOk, OpenReplyErr]
```

Result union of `Source.open`.

### DescribeReply

```python
DescribeReply = Union[DescribeReplyOk, DescribeReplyErr]
```

Result union of `PluginWorker.describe`.

### HandleReply

```python
HandleReply = Union[HandleReplyOk, HandleReplyErr]
```

Result union of `JobRunner.job`.

### HealthReply

```python
HealthReply = Union[HealthReplyOk, HealthReplyErr]
```

Result union of `health`.

### AdapterSessionReply

```python
AdapterSessionReply = Union[AdapterSessionReplyOk, AdapterSessionReplyErr]
```

Result union of `Database.openSession`.

### GuestDatabaseReply

```python
GuestDatabaseReply = Union[GuestDatabaseReplyOk, GuestDatabaseReplyErr]
```

Result union of `guest database opens`.

### OriginFetchReply

```python
OriginFetchReply = Union[OriginFetchReplyOk, OriginFetchReplyErr]
```

Result union of `Origin.fetch`.

### CliSchemaReply

```python
CliSchemaReply = Union[CliSchemaReplyOk, CliSchemaReplyErr]
```

Result union of `PluginCli.describe`.

### CliInvokeReply

```python
CliInvokeReply = Union[CliInvokeReplyOk, CliInvokeReplyErr]
```

Result union of `PluginCli.invoke`.

### DiagnoseReply

```python
DiagnoseReply = Union[DiagnoseReplyOk, DiagnoseReplyErr]
```

Result union of `diagnose`.

### SignInResponseReply

```python
SignInResponseReply = Union[SignInResponseReplyOk, SignInResponseReplyErr]
```

Result union of `ContentSource.loginRequest`.

### LoginReply

```python
LoginReply = Union[LoginReplyOk, LoginReplyErr]
```

Result union of `ContentSource.login` / `loginComplete`.

### LoginStartReply

```python
LoginStartReply = Union[LoginStartReplyOk, LoginStartReplyErr]
```

Result union of `ContentSource.loginStart`.

### ScanReply

```python
ScanReply = Union[ScanReplyOk, ScanReplyErr]
```

Result union of `ContentSource.scan`.

### SourceAccountsReply

```python
SourceAccountsReply = Union[SourceAccountsReplyOk, SourceAccountsReplyErr]
```

Result union of `ContentSource.listAccounts`.

### CatalogHitsReply

```python
CatalogHitsReply = Union[CatalogHitsReplyOk, CatalogHitsReplyErr]
```

Result union of `searchCatalog` / `expandCandidates` / `listDeals`.

### CatalogDetailReply

```python
CatalogDetailReply = Union[CatalogDetailReplyOk, CatalogDetailReplyErr]
```

Result union of `ContentSource.catalogDetail`.

### EntityListingReply

```python
EntityListingReply = Union[EntityListingReplyOk, EntityListingReplyErr]
```

Result union of `listSeries` / `listContributor`.

### FeedListReply

```python
FeedListReply = Union[FeedListReplyOk, FeedListReplyErr]
```

Result union of `listFeeds`.

### FeedPageReply

```python
FeedPageReply = Union[FeedPageReplyOk, FeedPageReplyErr]
```

Result union of `readFeed`.

### PurchaseHintReply

```python
PurchaseHintReply = Union[PurchaseHintReplyOk, PurchaseHintReplyErr]
```

Result union of `ContentSource.purchaseHint`.

### PurchaseHintsReply

```python
PurchaseHintsReply = Union[PurchaseHintsReplyOk, PurchaseHintsReplyErr]
```

Result union of `ContentSource.purchaseHints`. A whole-batch `err` (for
example `rateLimited`) applies to every query in it.

### QualityOffersReply

```python
QualityOffersReply = Union[QualityOffersReplyOk, QualityOffersReplyErr]
```

Result union of `ContentSource.qualityOffers`. A whole-batch `err` (for
example `rateLimited`) applies to every title in it.

### ExternalUserReply

```python
ExternalUserReply = Union[ExternalUserReplyOk, ExternalUserReplyErr]
```

Result union of `Oidc.authenticateUser`.

### EventPollReply

```python
EventPollReply = Union[EventPollReplyOk, EventPollReplyErr]
```

Result union of `RemoteLibrary.pollEvents`.

### SyncListeningReply

```python
SyncListeningReply = Union[SyncListeningReplyOk, SyncListeningReplyErr]
```

Result union of `RemoteLibrary.syncListening`.

### PublishReply

```python
PublishReply = Union[PublishReplyOk, PublishReplyErr]
```

Result union of `EventPublisher.publish`.

### QueueResult

```python
QueueResult = Union[QueueResultAck, QueueResultRetry]
```

Per-message outcome inside a `QueueConsumer.queue` batch reply.

### QueueBatchReply

```python
QueueBatchReply = Union[QueueBatchReplyOk, QueueBatchReplyErr]
```

Result union of `QueueConsumer.queue`.

### QueueSendReply

```python
QueueSendReply = Union[QueueSendReplyOk, QueueSendReplyErr]
```

Result union of `QueueProducer.send` / `sendBatch`.

### KvGetReply

```python
KvGetReply = Union[KvGetReplyOk, KvGetReplyErr]
```

Result union of `KvNamespace.get`.

### KvPutReply

```python
KvPutReply = Union[KvPutReplyOk, KvPutReplyErr]
```

Result union of `KvNamespace.put`.

### KvDeleteReply

```python
KvDeleteReply = Union[KvDeleteReplyOk, KvDeleteReplyErr]
```

Result union of `KvNamespace.delete`.

### KvListReply

```python
KvListReply = Union[KvListReplyOk, KvListReplyErr]
```

Result union of `KvNamespace.list`.

### MetadataRecordsReply

```python
MetadataRecordsReply = Union[MetadataRecordsReplyOk, MetadataRecordsReplyErr]
```

Result union of `MetadataProvider.lookup` / `search`.

### MetadataChaptersReply

```python
MetadataChaptersReply = Union[MetadataChaptersReplyOk, MetadataChaptersReplyErr]
```

Result union of `MetadataProvider.chapters`.

### MetadataEditionsReply

```python
MetadataEditionsReply = Union[MetadataEditionsReplyOk, MetadataEditionsReplyErr]
```

Result union of `MetadataProvider.editions`.

### MetadataPassagesReply

```python
MetadataPassagesReply = Union[MetadataPassagesReplyOk, MetadataPassagesReplyErr]
```

Result union of `MetadataProvider.passages`.

### MetadataPersonReply

```python
MetadataPersonReply = Union[MetadataPersonReplyOk, MetadataPersonReplyErr]
```

Result union of `MetadataProvider.person`.

### DownloadResultsReply

```python
DownloadResultsReply = Union[DownloadResultsReplyOk, DownloadResultsReplyErr]
```

Result union of `MediaDownloader.downloadMedia`.

### MetadataFileParseReply

```python
MetadataFileParseReply = Union[MetadataFileParseReplyOk, MetadataFileParseReplyErr]
```

Result union of `MetadataFiles.parse`. A file the dialect cannot read is
`invalid_params`, so the host records it as unreadable and moves on.

### MetadataFileRenderReply

```python
MetadataFileRenderReply = Union[MetadataFileRenderReplyOk, MetadataFileRenderReplyErr]
```

Result union of `MetadataFiles.render`.

### NotifyReportReply

```python
NotifyReportReply = Union[NotifyReportReplyOk, NotifyReportReplyErr]
```

Result union of `NotificationRaiser.report`.

### NotifySendReply

```python
NotifySendReply = Union[NotifySendReplyOk, NotifySendReplyErr]
```

Result union of `Notifier.send`.

### NotifyValidateReply

```python
NotifyValidateReply = Union[NotifyValidateReplyOk, NotifyValidateReplyErr]
```

Result union of `Notifier.validateDestination`. An address the plugin
refuses is `invalid_params`.

### NotifyDeliverabilityReply

```python
NotifyDeliverabilityReply = Union[NotifyDeliverabilityReplyOk, NotifyDeliverabilityReplyErr]
```

Result union of `Notifier.checkDeliverability`.

### NotifyRaiseReply

```python
NotifyRaiseReply = Union[NotifyRaiseReplyOk, NotifyRaiseReplyErr]
```

Result union of `NotificationRaiser.raise`.

### DataPointValue

```python
DataPointValue = Union[DataPointValueNull, DataPointValueText, DataPointValueBytes]
```

One blob or index of a `DataPoint`.

### WriteDataPointsReply

```python
WriteDataPointsReply = Union[WriteDataPointsReplyOk, WriteDataPointsReplyErr]
```

Result union of `MetricsDataset.writeDataPoints`.

### AiModelsReply

```python
AiModelsReply = Union[AiModelsReplyOk, AiModelsReplyErr]
```

Result union of `AiModels.models`.

### AiRunReply

```python
AiRunReply = Union[AiRunReplyOk, AiRunReplyErr]
```

Result union of `AiModels.run` and `AiRunner.run`. A model the plugin
does not serve is `not_found`; an input for another task is
`invalid_params`; a caller without the grant gets `forbidden`.

### ActivityChange

```python
ActivityChange = Union[ActivityChangeAddWish, ActivityChangeRemoveWish, ActivityChangeAddFollo...
```

One change to what a patron does.

### ActivityChangeReply

```python
ActivityChangeReply = Union[ActivityChangeReplyOk, ActivityChangeReplyErr]
```

Result union of `Activity.change`. A book, series or person the library does
not know, or the patron may not see, is `not_found`, as is an unknown
patron; a disabled patron is `forbidden`.

### ActivityEntry

```python
ActivityEntry = Union[ActivityEntryWish, ActivityEntryFollow, ActivityEntryProgress, Activity...
```

One entry of an `ActivityPage`; its member matches the kind asked for.

### ActivityListReply

```python
ActivityListReply = Union[ActivityListReplyOk, ActivityListReplyErr]
```

Result union of `Activity.list`.

### PatronListReply

```python
PatronListReply = Union[PatronListReplyOk, PatronListReplyErr]
```

Result union of `Patrons.list`.

### PatronLinkUrlReply

```python
PatronLinkUrlReply = Union[PatronLinkUrlReplyOk, PatronLinkUrlReplyErr]
```

Result union of `Patrons.linkUrl`; `unavailable` while the library has no
address patrons can open.

### PatronLinkedReply

```python
PatronLinkedReply = Union[PatronLinkedReplyOk, PatronLinkedReplyErr]
```

Result union of `Patrons.linked`.

### RedeemCodeReply

```python
RedeemCodeReply = Union[RedeemCodeReplyOk, RedeemCodeReplyErr]
```

Result union of `Patrons.redeemCode`.

### SocketFrame

```python
SocketFrame = Union[SocketFrameText, SocketFrameBinary]
```

One WebSocket message, or one chunk of a `tls://` stream (always
`binary`).

### SocketFrameMatch

```python
SocketFrameMatch = Union[SocketFrameMatchExact, SocketFrameMatchJson]
```

How the broker recognizes one incoming frame of at most
`maxSocketAutoResponseBytes`; a longer frame never matches.

### SocketConnectReply

```python
SocketConnectReply = Union[SocketConnectReplyOk, SocketConnectReplyErr]
```

Result union of `Sockets.connect`.

### SocketListReply

```python
SocketListReply = Union[SocketListReplyOk, SocketListReplyErr]
```

Result union of `Sockets.list`.

### SocketMessageReply

```python
SocketMessageReply = Union[SocketMessageReplyOk, SocketMessageReplyErr]
```

Reply of `SocketHandler.message`.

### OriginConnected

```python
OriginConnected = Union[OriginConnectedSocket, OriginConnectedRefused]
```

Success payload of `Origin.connect`.

### OriginConnectReply

```python
OriginConnectReply = Union[OriginConnectReplyOk, OriginConnectReplyErr]
```

Result union of `Origin.connect`.

### IngressStartReply

```python
IngressStartReply = Union[IngressStartReplyOk, IngressStartReplyErr]
```

Result union of `Ingress.start`.

### WebhookUrlReply

```python
WebhookUrlReply = Union[WebhookUrlReplyOk, WebhookUrlReplyErr]
```

Result union of `Webhooks.url`.

### WebhookPullReply

```python
WebhookPullReply = Union[WebhookPullReplyOk, WebhookPullReplyErr]
```

Result union of `Webhooks.pull`.

### IngressHealthReply

```python
IngressHealthReply = Union[IngressHealthReplyOk, IngressHealthReplyErr]
```

Result union of `Ingress.health`.

### WebhookRespondReply

```python
WebhookRespondReply = Union[WebhookRespondReplyOk, WebhookRespondReplyErr]
```

Result union of `WebhookHandler.respond`.

### ProvisionReply

```python
ProvisionReply = Union[ProvisionReplyOk, ProvisionReplyErr]
```

Result union of `Provisioning.provision`.

### RefreshCredentialsReply

```python
RefreshCredentialsReply = Union[RefreshCredentialsReplyOk, RefreshCredentialsReplyErr]
```

Result union of `ContentSource.refreshCredentials`.

### ListeningSessionsReply

```python
ListeningSessionsReply = Union[ListeningSessionsReplyOk, ListeningSessionsReplyErr]
```

Result union of `RemoteLibrary.listeningSessions`.

### ObservabilityOutcome

```python
ObservabilityOutcome = Union[ObservabilityOutcomeOk, ObservabilityOutcomePartial, ObservabilityOutco...
```

What became of one batch.

### ObservabilityReply

```python
ObservabilityReply = Union[ObservabilityReplyOk, ObservabilityReplyErr]
```

Result union of the `ObservabilityDestination` handlers.

### ObservabilityHotReply

```python
ObservabilityHotReply = Union[ObservabilityHotReplyRows, ObservabilityHotReplyPagedOut, Observability...
```

What `ObservabilityDestination.hotRows` answered.

### ObservabilityQueryReply

```python
ObservabilityQueryReply = Union[ObservabilityQueryReplyOk, ObservabilityQueryReplyErr]
```

What a query answered.

### ReadPersonalStateReply

```python
ReadPersonalStateReply = Union[ReadPersonalStateReplyOk, ReadPersonalStateReplyErr]
```

Result union of `ContentSource.readPersonalState`.

### WantedTitlesReply

```python
WantedTitlesReply = Union[WantedTitlesReplyOk, WantedTitlesReplyErr]
```

Result union of `ContentSource.listWantedTitles`.

### WritePersonalStateReply

```python
WritePersonalStateReply = Union[WritePersonalStateReplyOk, WritePersonalStateReplyErr]
```

Result union of `ContentSource.writePersonalState`.

### BookPageReply

```python
BookPageReply = Union[BookPageReplyOk, BookPageReplyErr]
```

Result union of `Library.search`.

### LibraryBookReply

```python
LibraryBookReply = Union[LibraryBookReplyOk, LibraryBookReplyErr]
```

Result union of `Library.get`. A book the library does not know, or the
patron may not see, is `not_found`.

### NamePageReply

```python
NamePageReply = Union[NamePageReplyOk, NamePageReplyErr]
```

Result union of `Library.names`.

### DownloadPageReply

```python
DownloadPageReply = Union[DownloadPageReplyOk, DownloadPageReplyErr]
```

Result union of `Library.downloads`.

### DownloadAskReply

```python
DownloadAskReply = Union[DownloadAskReplyOk, DownloadAskReplyErr]
```

Result union of `Library.requestDownload`. A book the library does not know,
or the patron may not see, is `not_found`; one no account can download with
is `forbidden`.

### HoldingPageReply

```python
HoldingPageReply = Union[HoldingPageReplyOk, HoldingPageReplyErr]
```

Result union of `Library.holdings`.

### FingerprintPageReply

```python
FingerprintPageReply = Union[FingerprintPageReplyOk, FingerprintPageReplyErr]
```

Result union of `Library.fingerprints`.

### FingerprintBytesReply

```python
FingerprintBytesReply = Union[FingerprintBytesReplyOk, FingerprintBytesReplyErr]
```

Result union of `Library.fingerprint`. One the library no longer stores is
`not_found`.

### ListingPageReply

```python
ListingPageReply = Union[ListingPageReplyOk, ListingPageReplyErr]
```

Result union of `Library.listings`.

### StoreBookPageReply

```python
StoreBookPageReply = Union[StoreBookPageReplyOk, StoreBookPageReplyErr]
```

Result union of `Discover.search` and `Discover.shelf`. A shelf the patron
does not have is `not_found`.

### ShelfListReply

```python
ShelfListReply = Union[ShelfListReplyOk, ShelfListReplyErr]
```

Result union of `Discover.shelves`.

### BookMatchesReply

```python
BookMatchesReply = Union[BookMatchesReplyOk, BookMatchesReplyErr]
```

Result union of `Discover.matches`.

### FetchTitleReply

```python
FetchTitleReply = Union[FetchTitleReplyOk, FetchTitleReplyErr]
```

Result union of `ContentSource.fetchTitle`.

### DbValue

```python
DbValue = Union[DbValueNull, DbValueBoolean, DbValueInt64, DbValueFloat64, DbValueText,...
```

One typed SQL cell or bind parameter.

### OptionalColumnReference

```python
OptionalColumnReference = Union[OptionalColumnReferenceNone, OptionalColumnReferenceSome]
```

Per-column `REFERENCES` slot in `CreateTableSchema`.

### TableConstraint

```python
TableConstraint = Union[TableConstraintPrimaryKey, TableConstraintUnique, TableConstraintCheck,...
```

One table-level constraint.

### SchemaAction

```python
SchemaAction = Union[SchemaActionNone, SchemaActionCreate, SchemaActionDrop]
```

CREATE/DROP action recorded on a proof.

### DbSubscriptionReply

```python
DbSubscriptionReply = Union[DbSubscriptionReplyOk, DbSubscriptionReplyErr]
```

Result union of `AdapterDatabaseSession.subscribe`.

### DbNotificationsReply

```python
DbNotificationsReply = Union[DbNotificationsReplyOk, DbNotificationsReplyErr]
```

Result union of `AdapterDatabaseSession.awaitNotifications`.

### ExecuteResultReply

```python
ExecuteResultReply = Union[ExecuteResultReplyOk, ExecuteResultReplyErr]
```

Result union of `execute`.

### ExecuteStreamFrame

```python
ExecuteStreamFrame = Union[ExecuteStreamFrameHead, ExecuteStreamFrameStatement, ExecuteStreamFrame...
```

One frame of a streamed execute reply (`executeStreamed`). Frames are
consecutive unpacked single-segment Cap'n Proto messages, each at most
`maxScalarBytes` unless it carries one row that alone exceeds it. The
sequence is `head`, then for each statement `statement` followed by its
`rows` frames in order, then `end`; `err` ends the sequence early.

### ExecuteStreamReply

```python
ExecuteStreamReply = Union[ExecuteStreamReplyInline, ExecuteStreamReplyStream, ExecuteStreamReplyErr]
```

Result union of `executeStreamed`. The frames (`ExecuteStreamFrame`) travel
inline when they fit one scalar, otherwise as a transferred byte stream in
`maxStreamWindowBytes` windows. The adapter counts the reply against
`maxStreamedResultBytes` and `maxStreamedResultRows` before it commits, so
results still fail closed and are never truncated.

### DbBootstrapReply

```python
DbBootstrapReply = Union[DbBootstrapReplyOk, DbBootstrapReplyErr]
```

Result union of `AdapterDatabaseSession.bootstrap`.

### DbCapabilitiesReply

```python
DbCapabilitiesReply = Union[DbCapabilitiesReplyOk, DbCapabilitiesReplyErr]
```

Result union of `AdapterDatabaseSession.capabilities`.

### IdentityExportReply

```python
IdentityExportReply = Union[IdentityExportReplyOk, IdentityExportReplyErr]
```

Result union of `AdapterDatabaseSession.exportIdentity`.

### DbUnitHandleReply

```python
DbUnitHandleReply = Union[DbUnitHandleReplyOk, DbUnitHandleReplyErr]
```

Result union of `AdapterDatabaseSession.openReadView` / `openSnapshot` /
`beginTransaction` / `openStagedUnit`.

### StagedUnitCommitReply

```python
StagedUnitCommitReply = Union[StagedUnitCommitReplyOk, StagedUnitCommitReplyErr]
```

Result union of `AdapterDatabaseSession.commitStagedUnit`.

### UserRelationsReply

```python
UserRelationsReply = Union[UserRelationsReplyOk, UserRelationsReplyErr]
```

Result union of `AdapterDatabaseSession.listUserRelations`.

### PluginMigrationOp

```python
PluginMigrationOp = Union[PluginMigrationOpSchema, PluginMigrationOpData]
```

One already-separated BookclerkSQL operation in a plugin-owned migration.
`schema` is admitted DDL; `data` is admitted DML. There is no native SQL
escape hatch.

### PluginMigrationsReply

```python
PluginMigrationsReply = Union[PluginMigrationsReplyOk, PluginMigrationsReplyErr]
```

Result union of `PluginWorker.databaseMigrations`.
