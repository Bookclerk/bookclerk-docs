# bookclerk_integrations

Outbound integrations and SPA portal APIs.

Host binaries should depend on [`Integration`](#integration) / [`IntegrationRegistry`](#integrationregistry) only.
First-party adapters (e.g. Audiobookshelf) live in
`bookclerk-plugin-integration-*` crates and run as staged external guests.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CountedAttempt`](#countedattempt) | trait | An attempt `SignInGate::begin` let through. Dropped unsettled, it stays counted as refused. |
| [`SignInGate`](#signingate) | trait | Holds back repeated attempts to sign in; the daemon's sign-in throttle. |
| [`Integration`](#integration) | trait | Downstream consumer of acquired books / identity signals (e.g. Audiobookshelf). |
| [`AiRouter`](#airouter) | struct | Routes model runs to the deployed model plugins. |
| [`RoutedModel`](#routedmodel) | struct | One model a deployed plugin serves, as the router lists it. |
| [`Brand`](#brand) | struct | Visual identity for a store or integration in the portal UI. |
| [`CardIdentity`](#cardidentity) | struct | The portal identity of the library card a request came with. The daemon adds it once it has checked the card; the routes here answer 500 without it, never a request with no card. |
| [`ConnectedAccount`](#connectedaccount) | struct | A store account a sign-in connected. |
| [`PortalState`](#portalstate) | struct | Shared state for portal handlers. |
| [`RawSignInTarget`](#rawsignintarget) | struct | The request target as the browser sent it, before the daemon trims a trailing slash. The daemon puts it on requests under `SIGN_IN_MOUNT`; without it the handler uses the routed URI. |
| [`SignInRoutes`](#signinroutes) | struct | The sign-ins the library serves now, by token. Cheap to clone. |
| [`IntegrationRegistry`](#integrationregistry) | struct | Fan-out registry for configured integrations. |
| [`MintedClaimTicket`](#mintedclaimticket) | struct | Freshly minted claim ticket (includes plaintext once). |
| [`EventSubscription`](#eventsubscription) | struct | Declared durable `onEvent` subscription (mirrors `plugin.toml`). |
| [`IntegrationContext`](#integrationcontext) | struct | Context passed when starting background watchers. |
| [`ProvidedOidcClient`](#providedoidcclient) | struct | Host-side copy of a guest `oidcClients` template (no ABI crate dependency). |
| [`QueueSubscription`](#queuesubscription) | struct | Declared `[[queues.consumers]]` row (mirrors `plugin.toml`): the queue the integration's `queue(batch)` trigger consumes and its redelivery policy. |
| [`ScheduledInvocation`](#scheduledinvocation) | struct | One fire of a `[triggers] crons` schedule, as the host delivers it to the `scheduled(controller)` trigger. |
| [`CoverHeaders`](#coverheaders) | struct | The caching headers an image server sent with one answer, verbatim as the `media_download` plugin passed them on (each at most the ABI's `maxDownloadHeaderBytes`); `None` for a header it did not send. |
| [`ExternalUser`](#externaluser) | struct | External user resolved via integration credential login or watcher. |
| [`FetchedMedia`](#fetchedmedia) | struct | One image a `media_download` plugin downloaded, or why it could not. |
| [`HistoryPage`](#historypage) | struct | One page of an integration's listening history. |
| [`HistorySession`](#historysession) | struct | One stretch of listening an integration's server recorded. |
| [`IntegrationHealth`](#integrationhealth-1) | struct | Health snapshot for one integration. |
| [`ListeningProgressSnapshot`](#listeningprogresssnapshot) | struct | One listening / progress row from any integration (ABS, plugins, …). |
| [`SyncListeningProviderResult`](#synclisteningproviderresult) | struct | Per-integration outcome from `crate::IntegrationRegistry::sync_listening_progress_all`. |
| [`SyncListeningSummary`](#synclisteningsummary) | struct | Result of syncing listening progress across one or more integrations. |
| [`SignInAdmission`](#signinadmission) | enum | What the host does with a request for a sign-in's page. |
| [`SignInVisit`](#signinvisit) | enum | What a request for a sign-in's page needs before its answer is shown. |
| [`IntegrationError`](#integrationerror) | enum | Errors from outbound integrations and the connect portal. |
| [`AttemptOutcome`](#attemptoutcome) | enum | How a counted attempt ended. |
| [`GateRefusal`](#gaterefusal) | enum | Why a `SignInGate` did not let an attempt through, or did not check a password. |
| [`PortalAttempt`](#portalattempt) | enum | What an attempt at a public portal route tries to prove. |
| [`SignInBrowser`](#signinbrowser) | enum | Where the person who starts a sign-in has a browser that can open it. |
| [`MediaBodyEvent`](#mediabodyevent) | enum | What a `mediaDownload` plugin streaming one body to the host (`crate::Integration::stream_media`) has sent so far. The bytes are untrusted, as in `FetchedMedia`. |
| [`carries_page_cookie`](#carries_page_cookie) | function | Whether a request carries the page cookie of one sign-in. |
| [`opens_kept_answer`](#opens_kept_answer) | function | Whether a request opens an answer that was kept for it (`SignInAdmission::FetchAgain`): a `GET` of the very target the form was posted to, with the sign-in's page cookie. |
| [`sign_in_visit`](#sign_in_visit) | function | Decides what a browser's request for a sign-in's page needs. |
| [`from_config`](#from_config) | function | Construct an empty registry (no in-process adapters). |
| [`register_builtins`](#register_builtins) | function | Register first-party integrations into an existing registry. |
| [`import_listening_history`](#import_listening_history) | function | Reads what is new in an integration's listening history into the hours the stats count (`LibraryStore::record_history_sessions`). |
| [`upsert_listening_snapshots`](#upsert_listening_snapshots) | function | Upsert provider-agnostic listening snapshots into `listening_progress`. |
| [`clerk_store_router`](#clerk_store_router) | function | The clerk store routes with their state, ready to nest. |
| [`clerk_store_routes`](#clerk_store_routes) | function | The clerk store routes, before state: the daemon nests them at `CLERK_STORES_MOUNT` behind its library card check and lists them in its OpenAPI document. |
| [`mint_for_external_user`](#mint_for_external_user) | function | Mint a claim ticket for an external user (daemon watcher / CLI). |
| [`portal_identity_from_headers`](#portal_identity_from_headers) | function | Resolve a portal identity from the request cookie, if present and valid. |
| [`portal_spa_router`](#portal_spa_router) | function | The SPA Accounts / claim routes with their state, ready to nest. |
| [`portal_spa_routes`](#portal_spa_routes) | function | The SPA Accounts / claim routes, before state: the daemon nests them at `/api/portal` and lists them in its OpenAPI document. |
| [`redeem_lose_next_responses`](#redeem_lose_next_responses) | function | Drop the next N successful redeem HTTP responses after the DB commit. |
| [`generate_token`](#generate_token) | function | Generate a URL-safe random token. |
| [`identity_from_session`](#identity_from_session) | function | Resolve identity from a portal session cookie value. |
| [`mint_claim_ticket`](#mint_claim_ticket) | function | Ensure identity exists and mint a claim ticket. |
| [`redeem_ticket_to_session`](#redeem_ticket_to_session) | function | Redeem a claim ticket into a portal session cookie value (plaintext). |
| [`redeem_ticket_to_session_with_client`](#redeem_ticket_to_session_with_client) | function | Redeem a claim ticket and mint a portal session with optional client metadata. |
| [`session_for_identity`](#session_for_identity) | function | Create a portal session for an already-resolved identity (credential login). |
| [`session_for_identity_until`](#session_for_identity_until) | function | Creates a portal session for an identity that ends at a given time, whatever the configured session lifetime. |
| [`session_for_identity_with_client`](#session_for_identity_with_client) | function | Create a portal session for an identity with optional client metadata. |
| [`ticket_portal_url`](#ticket_portal_url) | function | Build a shareable SPA claim URL when `public_origin` is configured. |
| [`Result`](#result) | type alias | Result alias for this crate. |
| [`ImageSrc`](#imagesrc) | type alias | See `PortalState::image_src`. |
| [`SignInBrowserHook`](#signinbrowserhook) | type alias | See `PortalState::sign_in_browser`. It runs inside the request it answers for. |
| [`SignInEndHook`](#signinendhook) | type alias | See `PortalState::on_sign_in_end`. The account is `None` when a browser sign-in failed, ran out of time or was not allowed to connect. |
| [`ExternalUserAccepted`](#externaluseraccepted) | type alias | Future an `OnExternalUser` hook returns: it resolves once the user is durably accepted (its claim ticket minted), or with the failure. |
| [`OnExternalUser`](#onexternaluser) | type alias | Daemon hook for an observed external user (claim minting). |
| [`AI_LIST_TIMEOUT`](#ai_list_timeout) | constant | Longest a model plugin may take to list its models. Listing loads no model, so this mostly covers waking a sleeping plugin. |
| [`AI_RUN_TIMEOUT`](#ai_run_timeout) | constant | Longest one model run may take before the router gives up on it. A full batch on the largest first-party model on one slow core fits; a caller with a shorter deadline passes its own. |
| [`CLAIM_REDEEM_TIMEOUT`](#claim_redeem_timeout) | constant | Longest the redeem of a claim ticket may take. It ends before the API's default deadline would cut it off, so a slow library is answered as a fault and does not count as a refused ticket. |
| [`CLERK_STORES_MOUNT`](#clerk_stores_mount) | constant | Where the daemon nests `clerk_store_routes`. |
| [`INTEGRATION_SIGN_IN_TIMEOUT`](#integration_sign_in_timeout) | constant | Longest the portal waits for an integration to check a username and password, a cold start of its plugin included. The daemon's API deadline for the route is longer, so a slow answer is told as an outage and does not count as a wrong password. |
| [`SIGN_IN_MOUNT`](#sign_in_mount) | constant | Where browser sign-ins are served on the library's origin; each one is `{SIGN_IN_MOUNT}/{token}`. |
| [`MAX_REGISTERED_INTEGRATIONS`](#max_registered_integrations) | constant | Hard ceiling on registered integrations (plugin discovery is user-influenced). |

## Re-exports

- [`bookclerk_plugin_abi::DomainEvent`](../bookclerk_plugin_abi/README.md#domainevent)
- [`bookclerk_plugin_abi::EventResult`](../bookclerk_plugin_abi/README.md#eventresult)
- [`bookclerk_plugin_abi::QueueBatch`](../bookclerk_plugin_abi_wire/generated.md#queuebatch)
- [`bookclerk_plugin_abi::QueueMessage`](../bookclerk_plugin_abi_wire/generated.md#queuemessage)
- [`bookclerk_plugin_abi::QueueResult`](../bookclerk_plugin_abi_wire/generated.md#queueresult)
- [`bookclerk_plugin_abi::QueueRetry`](../bookclerk_plugin_abi_wire/generated.md#queueretry)
- [`tickets::hash_token`](../bookclerk_secrets/token_hash.md#hash_token)

## Traits

### CountedAttempt

```rust
pub trait CountedAttempt: Send + Sync {
    fn settle<'async_trait>(
        self: Box<Self>,
        outcome: AttemptOutcome,
    ) -> Pin<Box<dyn Future<Output = ()> + Send + 'async_trait>>
    where
        Self: 'async_trait,;
}
```

An attempt [`SignInGate::begin`](#signingatebegin) let through. Dropped unsettled, it stays
counted as refused.

#### CountedAttempt::settle

```rust
fn settle<'async_trait>(
    self: Box<Self>,
    outcome: AttemptOutcome,
) -> Pin<Box<dyn Future<Output = ()> + Send + 'async_trait>>
where
    Self: 'async_trait,
```

Settles the attempt's count.

### SignInGate

```rust
pub trait SignInGate: Send + Sync {
    fn begin<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        request: &'life1 Parts,
        attempt: PortalAttempt<'life2>,
    ) -> Pin<Box<dyn Future<Output = Result<Box<dyn CountedAttempt>, GateRefusal>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
    fn is_library_login<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        identity_id: i64,
        username: Option<&'life1 str>,
        password: &'life2 str,
    ) -> Pin<Box<dyn Future<Output = Result<bool, GateRefusal>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
}
```

Holds back repeated attempts to sign in; the daemon's sign-in throttle.

#### SignInGate::begin

```rust
fn begin<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    request: &'life1 Parts,
    attempt: PortalAttempt<'life2>,
) -> Pin<Box<dyn Future<Output = Result<Box<dyn CountedAttempt>, GateRefusal>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Counts an attempt as refused before it is checked, so attempts made
at once cannot all pass.

##### Arguments

* `request` - The request's head, which tells the client's address.
* `attempt` - What the attempt tries to prove.

##### Returns

The counted attempt, to settle once it was checked.

##### Errors

Returns why the attempt must not be checked.

#### SignInGate::is_library_login

```rust
fn is_library_login<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    identity_id: i64,
    username: Option<&'life1 str>,
    password: &'life2 str,
) -> Pin<Box<dyn Future<Output = Result<bool, GateRefusal>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Whether a password typed into a store's sign-in form is one of the
library's own: a browser may have filled in the login it saved for
the library's address, which no plugin may get.

Every call is counted for the person, so the answer cannot be used to
guess someone's password.

##### Arguments

* `identity_id` - The portal identity whose store sign-in it is.
* `username` - The username sent with it, if any.
* `password` - The password; never logged or stored.

##### Errors

[`GateRefusal`](#gaterefusal) when it was not checked; the password must not
be handed on then.

### Integration

```rust
pub trait Integration: Send + Sync {
    fn id(&self) -> &str;
    fn plugin_key(&self) -> &str;
    fn plugin_instance_id(&self) -> Option<&str>;
    fn display_name(&self) -> &str;
    fn start<'life0, 'async_trait>(
        &'life0 self,
        ctx: IntegrationContext,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn stop<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn deliver_domain_event<'life0, 'async_trait>(
        &'life0 self,
        event: DomainEvent,
    ) -> Pin<Box<dyn Future<Output = Result<EventResult>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn deliver_domain_event_cancelable<'life0, 'async_trait>(
        &'life0 self,
        event: DomainEvent,
        cancel: Arc<AtomicBool>,
    ) -> Pin<Box<dyn Future<Output = Result<EventResult>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn event_subscriptions(&self) -> Vec<EventSubscription>;
    fn queue_subscriptions(&self) -> Vec<QueueSubscription>;
    fn cron_schedules(&self) -> Vec<CronSchedule>;
    fn run_scheduled_cancelable<'life0, 'async_trait>(
        &'life0 self,
        invocation: ScheduledInvocation,
        _cancel: Arc<AtomicBool>,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn deliver_queue_batch_cancelable<'life0, 'async_trait>(
        &'life0 self,
        batch: QueueBatch,
        _cancel: Arc<AtomicBool>,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<QueueResult>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn health<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<IntegrationHealth>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn supports_credential_login(&self) -> bool;
    fn authenticate_user<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        _username: &'life1 str,
        _password: &'life2 str,
    ) -> Pin<Box<dyn Future<Output = Result<ExternalUser>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
    fn supports_library_scan(&self) -> bool;
    fn scan_library<'life0, 'async_trait>(
        &'life0 self,
        _force: bool,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn supports_listening_sync(&self) -> bool;
    fn sync_listening_progress<'life0, 'life1, 'async_trait>(
        &'life0 self,
        _library: &'life1 LibraryStore,
    ) -> Pin<Box<dyn Future<Output = Result<usize>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn supports_metadata(&self) -> bool;
    fn metadata_lookup<'life0, 'async_trait>(
        &'life0 self,
        _params: MetadataLookupParams,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<MetadataRecord>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn metadata_search<'life0, 'async_trait>(
        &'life0 self,
        _params: MetadataSearchParams,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<MetadataRecord>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn metadata_chapters<'life0, 'async_trait>(
        &'life0 self,
        _params: MetadataChaptersParams,
    ) -> Pin<Box<dyn Future<Output = Result<MetadataChapters>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn metadata_editions<'life0, 'async_trait>(
        &'life0 self,
        _params: MetadataEditionsParams,
    ) -> Pin<Box<dyn Future<Output = Result<Option<MetadataEditions>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn metadata_passages<'life0, 'async_trait>(
        &'life0 self,
        _params: MetadataPassagesParams,
    ) -> Pin<Box<dyn Future<Output = Result<Option<MetadataPassages>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn metadata_person<'life0, 'async_trait>(
        &'life0 self,
        _params: MetadataPersonParams,
    ) -> Pin<Box<dyn Future<Output = Result<Option<MetadataPerson>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn metadata_unsupported(&self) -> IntegrationError;
    fn supports_media_download(&self) -> bool;
    fn download_media<'life0, 'async_trait>(
        &'life0 self,
        _params: MediaDownloadParams,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<FetchedMedia>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn stream_media<'life0, 'async_trait>(
        &'life0 self,
        _params: MediaDownloadParams,
        _body: Sender<MediaBodyEvent>,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<FetchedMedia>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn supports_ai(&self) -> bool;
    fn ai_models<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<AiModelList, PluginError>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn ai_run<'life0, 'async_trait>(
        &'life0 self,
        _params: AiRunParams,
    ) -> Pin<Box<dyn Future<Output = Result<AiRunOk, PluginError>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn supports_notifier(&self) -> bool;
    fn plain_address_fields(&self) -> Vec<String>;
    fn observability_destination(&self) -> Option<ObservabilityManifest>;
    fn is_asleep(&self) -> bool;
    fn observability_send<'life0, 'async_trait>(
        &'life0 self,
        _batch: ObservabilityBatch,
    ) -> Pin<Box<dyn Future<Output = Result<Result<ObservabilityOutcome, PluginError>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn observability_query<'life0, 'async_trait>(
        &'life0 self,
        _request: ObservabilityQuery,
        _until: Instant,
    ) -> Pin<Box<dyn Future<Output = Result<Result<CheckedQueryRows, PluginError>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn observability_hot_rows<'life0, 'async_trait>(
        &'life0 self,
        _request: ObservabilityHotRequest,
        _until: Instant,
    ) -> Pin<Box<dyn Future<Output = Result<Result<CheckedHotRows, PluginError>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn notify_send<'life0, 'async_trait>(
        &'life0 self,
        _params: NotifySendParams,
    ) -> Pin<Box<dyn Future<Output = Result<Result<NotifySent, PluginError>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn notify_validate_destination<'life0, 'async_trait>(
        &'life0 self,
        _params: NotifyValidateParams,
    ) -> Pin<Box<dyn Future<Output = Result<Result<NotifyValidated, PluginError>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn notify_check_deliverability<'life0, 'async_trait>(
        &'life0 self,
        _params: NotifyDeliverabilityParams,
    ) -> Pin<Box<dyn Future<Output = Result<Result<NotifyDeliverabilityReport, PluginError>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn notifier_unsupported(&self) -> IntegrationError;
    fn diagnose<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<String>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn portal_brand(&self) -> Option<Brand>;
    fn provided_oidc_clients<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<ProvidedOidcClient>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Downstream consumer of acquired books / identity signals (e.g. Audiobookshelf).

#### Integration::id

```rust
fn id(&self) -> &str
```

Display / CLI alias (`audiobookshelf`, …). Globally unique within one
installation; durable identity is [`Self::plugin_key`](#integrationplugin_key).

#### Integration::plugin_key

```rust
fn plugin_key(&self) -> &str
```

Provenance-qualified PluginKey when this adapter is an external guest.

Defaults to [`Self::id`](#integrationid) for in-crate test doubles.

#### Integration::plugin_instance_id

```rust
fn plugin_instance_id(&self) -> Option<&str>
```

Plugin instance that owns this deployed integration.

`None` for transitional startup and in-crate adapters. Two deployed
instances of one key each return their own id. Reload keeps a session
only when this id is a present deployment.

#### Integration::display_name

```rust
fn display_name(&self) -> &str
```

Human-facing name for portal / CLI (defaults to [`Self::id`](#integrationid)).

#### Integration::start

```rust
fn start<'life0, 'async_trait>(
    &'life0 self,
    ctx: IntegrationContext,
) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Start background tasks (user watchers, etc.).

#### Integration::stop

```rust
fn stop<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Stop background tasks started by [`Self::start`](#integrationstart).

Default: no-op. Implementations that spawn poll loops should cancel them
idempotently so config reload can replace the registry safely.

#### Integration::deliver_domain_event

```rust
fn deliver_domain_event<'life0, 'async_trait>(
    &'life0 self,
    event: DomainEvent,
) -> Pin<Box<dyn Future<Output = Result<EventResult>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Deliver one versioned outbox [`DomainEvent`](../bookclerk_plugin_abi/README.md#domainevent) and return a durable
[`EventResult`](../bookclerk_plugin_abi/README.md#eventresult).

Delivery is at-least-once: consume idempotently on
[`DomainEvent::deduplication_key`](../bookclerk_plugin_abi/README.md#domainevent). Return `Reject` for event types or
schema versions this integration does not understand, `Retry` for
transient downstream failures, and `Ack` once the effect is durable.
Returning `Err` is treated like a retryable transport failure.

#### Integration::deliver_domain_event_cancelable

```rust
fn deliver_domain_event_cancelable<'life0, 'async_trait>(
    &'life0 self,
    event: DomainEvent,
    cancel: Arc<AtomicBool>,
) -> Pin<Box<dyn Future<Output = Result<EventResult>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Like [`Self::deliver_domain_event`](#integrationdeliver_domain_event), aborting when `cancel` is set (fence loss).

##### Errors

Returns [`IntegrationError::Message`](#integrationerror) `"fence lost"` when `cancel` is set,
or whatever [`Self::deliver_domain_event`](#integrationdeliver_domain_event) returns.

#### Integration::event_subscriptions

```rust
fn event_subscriptions(&self) -> Vec<EventSubscription>
```

Durable outbox subscriptions. Empty means this integration is not a subscriber.

#### Integration::queue_subscriptions

```rust
fn queue_subscriptions(&self) -> Vec<QueueSubscription>
```

Declared `[[queues.consumers]]` rows. Empty means this integration
consumes no plugin-owned queue.

#### Integration::cron_schedules

```rust
fn cron_schedules(&self) -> Vec<CronSchedule>
```

Declared `[triggers] crons` schedules. Empty means this integration
has no `scheduled(controller)` trigger.

#### Integration::run_scheduled_cancelable

```rust
fn run_scheduled_cancelable<'life0, 'async_trait>(
    &'life0 self,
    invocation: ScheduledInvocation,
    _cancel: Arc<AtomicBool>,
) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Run one cron fire through the `scheduled(controller)` trigger,
aborting when `cancel` is set (fence loss or operator cancel).

##### Errors

Returns an error when the handler throws or the call fails; the host
retries the fire with backoff. The default returns
[`IntegrationError::Message`](#integrationerror) because the integration declares no
crons.

#### Integration::deliver_queue_batch_cancelable

```rust
fn deliver_queue_batch_cancelable<'life0, 'async_trait>(
    &'life0 self,
    batch: QueueBatch,
    _cancel: Arc<AtomicBool>,
) -> Pin<Box<dyn Future<Output = Result<Vec<QueueResult>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Deliver one ordered [`QueueBatch`](../bookclerk_plugin_abi_wire/generated.md#queuebatch) to the `queue(batch)` trigger and
return exactly one [`QueueResult`](../bookclerk_plugin_abi_wire/generated.md#queueresult) per message, aborting when `cancel`
is set (fence loss).

Delivery is at-least-once: consume idempotently on
`bookclerk_plugin_abi::QueueMessage::id`. Returning `Err` is treated
like a retryable transport failure.

##### Errors

The default returns [`IntegrationError::Message`](#integrationerror) because the
integration declares no queue consumers.

#### Integration::health

```rust
fn health<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<IntegrationHealth>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Probes connectivity and configuration for this integration.

##### Returns

A health snapshot suitable for CLI / SPA status views.

##### Errors

Returns an error when the probe itself fails unexpectedly (transports);
soft failures should usually set [`IntegrationHealth::ok`](#integrationhealth-1) to `false`.

#### Integration::supports_credential_login

```rust
fn supports_credential_login(&self) -> bool
```

Whether this integration may appear as a portal username/password login.

Default: `false`. Integrations that implement credential login override
this (typically gated by a config flag such as `allow_credential_login`).

#### Integration::authenticate_user

```rust
fn authenticate_user<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    _username: &'life1 str,
    _password: &'life2 str,
) -> Pin<Box<dyn Future<Output = Result<ExternalUser>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Validate end-user credentials (portal return visits / self-service).

Default: returns an error. Only called when
[`Self::supports_credential_login`](#integrationsupports_credential_login) is `true`.

#### Integration::supports_library_scan

```rust
fn supports_library_scan(&self) -> bool
```

Whether this integration can trigger a remote library scan.

#### Integration::scan_library

```rust
fn scan_library<'life0, 'async_trait>(
    &'life0 self,
    _force: bool,
) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Trigger a remote library scan (optional force rescan).

Default: unsupported. Hosts (CLI / daemon) call this via the registry
instead of talking to a specific adapter client.

#### Integration::supports_listening_sync

```rust
fn supports_listening_sync(&self) -> bool
```

Whether this integration can sync listening / progress into the library DB.

Default: `false`. Ranking treats listening as optional — when no
integration syncs (or recommend filters exclude it), discovery still
runs on owned-library taste alone.

#### Integration::sync_listening_progress

```rust
fn sync_listening_progress<'life0, 'life1, 'async_trait>(
    &'life0 self,
    _library: &'life1 LibraryStore,
) -> Pin<Box<dyn Future<Output = Result<usize>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Pull listening / progress rows into the generic `listening_progress` table.

Implementations must tag rows with [`Self::id`](#integrationid) as `provider`. Hosts
fan this out via [`crate::IntegrationRegistry::sync_listening_progress_all`](#integrationregistrysync_listening_progress_all)
so one or more integrations can contribute.

Default: unsupported.

#### Integration::supports_metadata

```rust
fn supports_metadata(&self) -> bool
```

Whether this integration exports the `metadata` entrypoint
(bibliographic lookups, searches and chapter layouts).

Default: `false`.

#### Integration::metadata_lookup

```rust
fn metadata_lookup<'life0, 'async_trait>(
    &'life0 self,
    _params: MetadataLookupParams,
) -> Pin<Box<dyn Future<Output = Result<Vec<MetadataRecord>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Edition records for a set of identifiers (`MetadataProvider.lookup`).

Default: unsupported.

#### Integration::metadata_search

```rust
fn metadata_search<'life0, 'async_trait>(
    &'life0 self,
    _params: MetadataSearchParams,
) -> Pin<Box<dyn Future<Output = Result<Vec<MetadataRecord>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Edition records matching a title and author (`MetadataProvider.search`).

Default: unsupported.

#### Integration::metadata_chapters

```rust
fn metadata_chapters<'life0, 'async_trait>(
    &'life0 self,
    _params: MetadataChaptersParams,
) -> Pin<Box<dyn Future<Output = Result<MetadataChapters>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Chapter layout of one edition (`MetadataProvider.chapters`).

Default: unsupported.

#### Integration::metadata_editions

```rust
fn metadata_editions<'life0, 'async_trait>(
    &'life0 self,
    _params: MetadataEditionsParams,
) -> Pin<Box<dyn Future<Output = Result<Option<MetadataEditions>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

The work each identifier belongs to and that work's other editions
(`MetadataProvider.editions`), already checked against `params`.

##### Returns

`None` when the provider does not answer the method (its plugin
keeps the SDK's `unsupported` default), which is not a failure.

Default: `None`.

#### Integration::metadata_passages

```rust
fn metadata_passages<'life0, 'async_trait>(
    &'life0 self,
    _params: MetadataPassagesParams,
) -> Pin<Box<dyn Future<Output = Result<Option<MetadataPassages>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Free-licensed text about one work (`MetadataProvider.passages`),
already checked against `params`.

##### Returns

`None` when the provider does not answer the method (its plugin
keeps the SDK's `unsupported` default), which is not a failure.

Default: `None`.

#### Integration::metadata_person

```rust
fn metadata_person<'life0, 'async_trait>(
    &'life0 self,
    _params: MetadataPersonParams,
) -> Pin<Box<dyn Future<Output = Result<Option<MetadataPerson>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Biographies and pictures of one author or narrator
(`MetadataProvider.person`), already checked against `params`.

##### Returns

`None` when the provider does not answer the method (its plugin
keeps the SDK's `unsupported` default), which is not a failure.

Default: `None`.

#### Integration::metadata_unsupported

```rust
fn metadata_unsupported(&self) -> IntegrationError
```

The error the default metadata methods return.

#### Integration::supports_media_download

```rust
fn supports_media_download(&self) -> bool
```

Whether this integration exports the `mediaDownload` entrypoint (downloads
cover images on the host's behalf).

Default: `false`.

#### Integration::download_media

```rust
fn download_media<'life0, 'async_trait>(
    &'life0 self,
    _params: MediaDownloadParams,
) -> Pin<Box<dyn Future<Output = Result<Vec<FetchedMedia>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Downloads `params.urls` through the `mediaDownload` entrypoint
(`MediaDownloader.downloadMedia`), refusing any body over
`params.max_bytes` and sending each URL's conditions, when it has
any, as conditional request headers.

Returns one [`FetchedMedia`](#fetchedmedia) per URL, in request order; a URL that
failed carries `error` instead of failing the call, and one the
server answered `304 Not Modified` carries `not_modified`.

Default: unsupported.

#### Integration::stream_media

```rust
fn stream_media<'life0, 'async_trait>(
    &'life0 self,
    _params: MediaDownloadParams,
    _body: Sender<MediaBodyEvent>,
) -> Pin<Box<dyn Future<Output = Result<Vec<FetchedMedia>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Downloads the single URL in `params` like [`Self::download_media`](#integrationdownload_media),
but hands its body to `body` as it arrives instead of keeping it:
a [`crate::MediaBodyEvent::Begin`](#mediabodyevent) when the plugin starts storing it, then
its bytes. The channel is bounded, so a slow reader slows the
download. The body is still refused past `params.max_bytes`.

Returns the one [`FetchedMedia`](#fetchedmedia) answer once the plugin's call ends;
its `body` is `None` (the bytes went to `body`), and a body that was
cut off or refused carries `error`.

Default: unsupported.

#### Integration::supports_ai

```rust
fn supports_ai(&self) -> bool
```

Whether this integration exports the `ai` entrypoint (serves models).

Default: `false`.

#### Integration::ai_models

```rust
fn ai_models<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<AiModelList, PluginError>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

The models this integration serves now (`AiModels.models`), already
checked and limited to the tasks its manifest declares.

Errors keep the plugin's code, so the model router can tell a
missing model from a plugin that is down.

Default: unsupported.

#### Integration::ai_run

```rust
fn ai_run<'life0, 'async_trait>(
    &'life0 self,
    _params: AiRunParams,
) -> Pin<Box<dyn Future<Output = Result<AiRunOk, PluginError>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Runs one of this integration's models (`AiModels.run`);
`params.model` is the plugin's own model id. The reply is as the
plugin sent it: the model router checks it against the listing.

Default: unsupported.

#### Integration::supports_notifier

```rust
fn supports_notifier(&self) -> bool
```

Whether this integration exports the `notifier` entrypoint (delivers
notifications to destinations).

Default: `false`.

#### Integration::plain_address_fields

```rust
fn plain_address_fields(&self) -> Vec<String>
```

Keys of a patron's address on this notifier that are not secrets.
The value of any other key is scrubbed from logs and reasons.

Default: none, so every field counts as a secret.

#### Integration::observability_destination

```rust
fn observability_destination(&self) -> Option<ObservabilityManifest>
```

The `[observability]` table of an observability destination, cut to
the signals its grant allows; `None` for any other integration.

Default: `None`.

#### Integration::is_asleep

```rust
fn is_asleep(&self) -> bool
```

Whether the guest is asleep behind the on-demand proxy, so a call
would start it. The observability pipeline holds batches for a
sleeping destination until they are full or a minute old.

Default: `false` (a resident guest).

#### Integration::observability_send

```rust
fn observability_send<'life0, 'async_trait>(
    &'life0 self,
    _batch: ObservabilityBatch,
) -> Pin<Box<dyn Future<Output = Result<Result<ObservabilityOutcome, PluginError>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Hands one batch to the destination's handler for `batch.signal`
(`ObservabilityDestination.logs`, `traces` or `metrics`).

The guest's own error travels inside the successful result, as for
[`Self::notify_send`](#integrationnotify_send), so the pipeline can classify it.

##### Errors

Returns an error when the call cannot be made (the guest did not
start or its session ended). The default returns
[`IntegrationError::Message`]: not a destination.

#### Integration::observability_query

```rust
fn observability_query<'life0, 'async_trait>(
    &'life0 self,
    _request: ObservabilityQuery,
    _until: Instant,
) -> Pin<Box<dyn Future<Output = Result<Result<CheckedQueryRows, PluginError>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Runs one read-only query on a local observability store
(`[observability] store = true`) through
`ObservabilityDestination.query`.

The outer result is whether the call could be made; the inner one
is the store's answer, already checked against the ABI's shape and
size limits ([`bookclerk_plugin_abi::observability::checked_query_rows`](../bookclerk_plugin_abi/observability.md#checked_query_rows)).

##### Arguments

* `request` - The query.
* `until` - When the caller stops waiting. The call to the store
  ends then too (or at the ABI's own call deadline, when that is
  sooner), so it does not hold the store's session for an answer
  nobody reads.

##### Errors

Returns an error when the call cannot be made (the guest did not
start or its session ended). The default returns
[`IntegrationError::Message`]: not a store.

#### Integration::observability_hot_rows

```rust
fn observability_hot_rows<'life0, 'async_trait>(
    &'life0 self,
    _request: ObservabilityHotRequest,
    _until: Instant,
) -> Pin<Box<dyn Future<Output = Result<Result<CheckedHotRows, PluginError>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Asks a local observability store for the rows it holds in memory
through `ObservabilityDestination.hotRows`, for a query another
node's store runs.

The outer result is whether the call could be made; the inner one
is the store's answer, already checked
([`bookclerk_plugin_abi::observability::checked_hot_rows`](../bookclerk_plugin_abi/observability.md#checked_hot_rows)), or its
error.

##### Arguments

* `request` - The tables, the range and the byte cap.
* `until` - When the caller stops waiting, as for
  [`Self::observability_query`](#integrationobservability_query).

##### Errors

Returns an error when the call cannot be made. The default returns
[`IntegrationError::Message`]: not a store.

#### Integration::notify_send

```rust
fn notify_send<'life0, 'async_trait>(
    &'life0 self,
    _params: NotifySendParams,
) -> Pin<Box<dyn Future<Output = Result<Result<NotifySent, PluginError>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Delivers one checked notification through `Notifier.send`.

##### Returns

The guest's own answer: a [`bookclerk_plugin_abi::NotifySent`](../bookclerk_plugin_abi_wire/generated.md#notifysent) or
the [`bookclerk_plugin_abi::PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror) it raised, which the send
job classifies (`rate_limited` and `unavailable` are retried).

##### Errors

An [`IntegrationError`](#integrationerror) when the guest could not be reached, or by
default (the integration is not a notifier).

#### Integration::notify_validate_destination

```rust
fn notify_validate_destination<'life0, 'async_trait>(
    &'life0 self,
    _params: NotifyValidateParams,
) -> Pin<Box<dyn Future<Output = Result<Result<NotifyValidated, PluginError>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Normalises a patron's address document through
`Notifier.validateDestination`.

##### Returns

The guest's own answer: the normalised document or the error it
raised (`invalid_params` for an address it refuses).

##### Errors

An [`IntegrationError`](#integrationerror) when the guest could not be reached, or by
default.

#### Integration::notify_check_deliverability

```rust
fn notify_check_deliverability<'life0, 'async_trait>(
    &'life0 self,
    _params: NotifyDeliverabilityParams,
) -> Pin<Box<dyn Future<Output = Result<Result<NotifyDeliverabilityReport, PluginError>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Runs the operator's deliverability check through
`Notifier.checkDeliverability`.

##### Returns

The guest's own answer: the checked report, or the error it raised
(`unsupported` when it has no check).

##### Errors

An [`IntegrationError`](#integrationerror) when the guest could not be reached, or by
default.

#### Integration::notifier_unsupported

```rust
fn notifier_unsupported(&self) -> IntegrationError
```

The error the default notifier methods return.

#### Integration::diagnose

```rust
fn diagnose<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<Vec<String>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Human-readable connectivity probe for CLI / ops (`integrations test`).

Default: summarizes [`Self::health`](#integrationhealth).

#### Integration::portal_brand

```rust
fn portal_brand(&self) -> Option<Brand>
```

Optional portal brand for credential-login / connection UI.

Owned by the integration plugin; hosts must not hardcode provider colors.

#### Integration::provided_oidc_clients

```rust
fn provided_oidc_clients<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<Vec<ProvidedOidcClient>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Plugin-provided Bookclerk-as-IdP client templates (`oidcClients` RPC).

Empty when the guest is not a relying party or the method is unsupported.

## Structs

### AiRouter

```rust
pub struct AiRouter {
    /* private fields */
}
```

Routes model runs to the deployed model plugins.

#### AiRouter::new

```rust
pub fn new(integrations: Arc<RwLock<IntegrationRegistry>>) -> Self
```

A router over the node's live integrations.

##### Arguments

* `integrations` - The registry the deployment reconciler keeps.

##### Returns

The router, with no model chosen for any task.

#### AiRouter::choose

```rust
pub fn choose(&self, task: AiTask, model: Option<(String, String)>)
```

Sets or clears the model a task alias resolves to.

##### Arguments

* `task` - The task (`@library/text-embeddings` for text embeddings).
* `model` - The chosen model as `(plugin id, model id)`, or `None`
  to fall back to the first deployed model of the task.

#### AiRouter::forget_listings

```rust
pub async fn forget_listings(&self)
```

Drops every cached listing, so the next run or listing asks each
plugin again. The host calls this after it installed or removed a
model's files, which changes what a running plugin lists.

#### AiRouter::changes

```rust
pub fn changes(&self) -> Receiver<u64>
```

A receiver that changes each time the models served on this node
may have changed: a model was installed or removed
([`Self::forget_listings`](#airouterforget_listings)).

##### Returns

The receiver; its value is a count with no meaning of its own.

#### AiRouter::models

```rust
pub async fn models(&self) -> Vec<RoutedModel>
```

Every model the deployed model plugins serve. A plugin that cannot
list is left out and logged.

##### Returns

The models, by plugin in registration order.

#### AiRouter::model_for

```rust
pub async fn model_for(&self, task: AiTask) -> Option<RoutedModel>
```

The model a task alias names now.

##### Arguments

* `task` - The task.

##### Returns

The chosen model when it is deployed, else the first deployed model
of the task; `None` when nothing deployed performs the task.

#### AiRouter::run

```rust
pub async fn run(
    &self,
    caller: Option<&str>,
    params: AiRunParams,
    timeout: Duration,
) -> Result<AiRunOk, PluginError>
```

Runs a model by name and returns its checked output.

##### Arguments

* `caller` - Id of the plugin that asks, or `None` for the host's
  own features. A plugin cannot run its own models through the
  router: it would wait on itself.
* `params` - The model name (`@<plugin id>/<model id>` or a task
  alias) and the input.
* `timeout` - Longest the run may take; capped at
  [`AI_RUN_TIMEOUT`](#ai_run_timeout).

##### Returns

The output with `model` set to the full name of the model that ran.

##### Errors

`invalid_params` for a malformed run, an input of another task
than the model's or audio longer than the model takes, `not_found`
when nothing deployed serves the
model, `deadline_exceeded` when the plugin does not answer in time,
`unavailable` when it fails or sends a reply that fails
[`check_run_output`](../bookclerk_plugin_abi/ai.md#check_run_output), and the plugin's own `invalid_params`,
`not_found`, `rate_limited` and `unavailable`.

### RoutedModel

```rust
pub struct RoutedModel {
    pub plugin: String,
    pub model: AiModel,
}
```

One model a deployed plugin serves, as the router lists it.

**Fields**

- `plugin`: Id of the plugin that serves the model (`plugin.toml` `id`).
- `model`: The model as the plugin listed it.

#### RoutedModel::name

```rust
pub fn name(&self) -> String
```

The name callers use for this model: `@<plugin id>/<model id>`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Brand

```rust
pub struct Brand {
    pub id: &'static str,
    pub name: &'static str,
    pub bg: &'static str,
    pub fg: &'static str,
    pub accent: &'static str,
    pub icon_url: &'static str,
}
```

Visual identity for a store or integration in the portal UI.

**Fields**

- `id`: Stable identifier for this item.
- `name`: Operator-facing brand name shown on portal connect buttons.
- `bg`: CSS background color for portal connect buttons (`#RRGGBB`).
- `fg`: CSS foreground / text color for portal connect buttons.
- `accent`: Optional accent (border / focus).
- `icon_url`: Remote favicon / app-icon URL (not stored in-repo).

#### Brand::logo_href

```rust
pub fn logo_href(&self) -> &'static str
```

Favicon URL for `<img src>`.

Implements: `Clone`, `Copy`, `Debug`, `From<SourceBrand>`, `Serialize`

### CardIdentity

```rust
pub struct CardIdentity(pub i64);
```

The portal identity of the library card a request came with. The daemon
adds it once it has checked the card; the routes here answer 500 without
it, never a request with no card.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### ConnectedAccount

```rust
pub struct ConnectedAccount {
    pub plugin_key: String,
    pub account_id: String,
}
```

A store account a sign-in connected.

**Fields**

- `plugin_key`: The storefront's PluginKey.
- `account_id`: The store account id, unique within the storefront.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### PortalState

```rust
pub struct PortalState {
    pub config: Arc<RwLock<Config>>,
    pub library: Arc<RwLock<LibraryStore>>,
    pub integrations: Arc<RwLock<IntegrationRegistry>>,
    pub sources: Arc<RwLock<SourceRegistry>>,
    pub image_src: ImageSrc,
    pub sign_ins: SignInRoutes,
    pub on_sign_in_end: SignInEndHook,
    pub sign_in_browser: SignInBrowserHook,
    pub sign_in_gate: Arc<dyn SignInGate>,
}
```

Shared state for portal handlers.

**Fields**

- `config`: Loaded Bookclerk configuration shared with portal handlers.
- `library`: Open library store used for identity / ticket / session rows.
- `integrations`: Configured outbound integration registry.
- `sources`: Content-source registry used for portal store connect / OAuth.
- `image_src`: Turns a brand's remote logo URL into a source the web app may load
  from its own origin, or `None` when it cannot; the daemon signs it
  through its cover service.
- `sign_ins`: Browser sign-ins served on the library's origin, by token.
- `on_sign_in_end`: Runs when a store sign-in ends, connected or not; the daemon tells
  the open pages and scans a connected account.
- `sign_in_browser`: Says where the request being answered can have a sign-in opened.
- `sign_in_gate`: Holds back repeated attempts at the routes that need no session.

Implements: `Clone`

### RawSignInTarget

```rust
pub struct RawSignInTarget(pub String);
```

The request target as the browser sent it, before the daemon trims a
trailing slash. The daemon puts it on requests under [`SIGN_IN_MOUNT`](#sign_in_mount);
without it the handler uses the routed URI.

Implements: `Clone`, `Debug`

### SignInRoutes

```rust
pub struct SignInRoutes {
    /* private fields */
}
```

The sign-ins the library serves now, by token. Cheap to clone.

Implements: `Clone`, `Default`

### IntegrationRegistry

```rust
pub struct IntegrationRegistry {
    /* private fields */
}
```

Fan-out registry for configured integrations.

#### IntegrationRegistry::new

```rust
pub fn new() -> Self
```

Creates an empty registry with no integrations registered.

##### Returns

Newly constructed `new` value.

#### IntegrationRegistry::register

```rust
pub fn register(&mut self, integration: Arc<dyn Integration>)
```

Adds an integration to this registry (later entries keep their order).

Silently refuses registration once [`MAX_REGISTERED_INTEGRATIONS`](#max_registered_integrations) is
reached so health fan-out cannot allocate from an unbounded discovery set.

##### Arguments

* `integration` - Integration instance to register.

#### IntegrationRegistry::take_instance

```rust
pub fn take_instance(&mut self, plugin_instance_id: &str) -> Vec<Arc<dyn Integration>>
```

Removes every registration of `plugin_instance_id`.

Other instances of the same plugin key stay. The caller stops each
returned integration before publishing a replacement.

#### IntegrationRegistry::get

```rust
pub fn get(&self, id: &str) -> Option<Arc<dyn Integration>>
```

Returns the integration with this id, if registered.

##### Arguments

* `id` - Stable id to look up.

##### Returns

`Some(...)` when found / applicable; otherwise `None`.

#### IntegrationRegistry::all

```rust
pub fn all(&self) -> &[Arc<dyn Integration>]
```

Returns every registered integration in registration order.

#### IntegrationRegistry::is_empty

```rust
pub fn is_empty(&self) -> bool
```

Returns true when no integrations are registered.

#### IntegrationRegistry::start_all

```rust
pub async fn start_all(&self, ctx: IntegrationContext) -> Result<()>
```

Start all integrations (background watchers).

##### Arguments

* `ctx` - Lifecycle context (e.g. external-user callback).

##### Returns

The successful result value for this operation.

##### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

#### IntegrationRegistry::stop_all

```rust
pub async fn stop_all(&self)
```

Stop all integrations (background watchers). Errors are logged, not fatal.

#### IntegrationRegistry::stop_except

```rust
pub async fn stop_except(&self, keep: &BTreeSet<String>)
```

Stops integrations that are not a present deployed instance.

`keep` is plugin instance ids. Config reload reattaches those guests
onto the replacement registry and leaves them running. A transitional
integration is stopped even when its plugin key has a deployment.
Errors are logged, not fatal.

#### IntegrationRegistry::health_all

```rust
pub async fn health_all(&self) -> Vec<IntegrationHealth>
```

Probes every registered integration and returns one health row each.

#### IntegrationRegistry::credential_login_providers

```rust
pub fn credential_login_providers(&self) -> Vec<Arc<dyn Integration>>
```

Integrations that currently offer portal username/password login.

#### IntegrationRegistry::listening_sync_providers

```rust
pub fn listening_sync_providers(&self) -> Vec<Arc<dyn Integration>>
```

Integrations that can sync listening / progress.

#### IntegrationRegistry::metadata_providers

```rust
pub fn metadata_providers(&self) -> Vec<Arc<dyn Integration>>
```

Integrations that export the `metadata` entrypoint, in registration order.

#### IntegrationRegistry::model_plugins

```rust
pub fn model_plugins(&self) -> Vec<Arc<dyn Integration>>
```

Integrations that export the `ai` entrypoint, in registration order.

#### IntegrationRegistry::media_downloaders

```rust
pub fn media_downloaders(&self) -> Vec<Arc<dyn Integration>>
```

Integrations that export the `mediaDownload` entrypoint, in registration order.

#### IntegrationRegistry::sync_listening_progress_all

```rust
pub async fn sync_listening_progress_all(
    &self,
    library: &LibraryStore,
) -> SyncListeningSummary
```

Sync listening progress from every capable integration into the library DB.

Individual failures are recorded in the summary and do not abort siblings.

##### Arguments

* `library` - Open library store used for reads/writes.

##### Returns

`crate::types::SyncListeningSummary` result.

Implements: `Clone`, `Default`, `MetadataProviders`

### MintedClaimTicket

```rust
pub struct MintedClaimTicket {
    pub record: ClaimTicketRecord,
    pub token: String,
    pub identity: PortalIdentity,
    pub portal_url: Option<String>,
}
```

Freshly minted claim ticket (includes plaintext once).

**Fields**

- `record`: Persisted claim-ticket row (hash only; no plaintext token).
- `token`: Plaintext secret shown once at mint time; only a hash is persisted.
- `identity`: Portal identity bound to this ticket.
- `portal_url`: Shareable SPA claim URL when `public_origin` is configured.

Implements: `Clone`, `Debug`

### EventSubscription

```rust
pub struct EventSubscription {
    pub event_type: String,
    pub schema_versions: Vec<u32>,
    pub supports_suspend: bool,
    pub resource_class: String,
    pub filter: Option<Value>,
    pub message_retention_secs: Option<u32>,
    pub identity: bool,
    pub from: Vec<String>,
}
```

Declared durable `onEvent` subscription (mirrors `plugin.toml`).

**Fields**

- `event_type`: Event type (`book_acquired`).
- `schema_versions`: Schema versions this guest can consume.
- `supports_suspend`: Whether `EventResult::Suspended` is advertised for this type.
- `resource_class`: Concurrency class copied onto deliveries (default `"network"`).
- `filter`: Optional host-owned payload object filter (top-level key equality).
- `message_retention_secs`: Seconds a due delivery may wait unleased before the host expires it;
  `None` uses the host default.
- `identity`: Whether the integration may learn who an event is about; its filter
  is matched without that otherwise.
- `from`: Plugin keys whose events are accepted; empty accepts any publisher.

#### EventSubscription::new

```rust
pub fn new(event_type: impl Into<String>, schema_versions: Vec<u32>) -> Self
```

Type + schema subscription with the default `network` resource class.

Implements: `Clone`, `Debug`, `PartialEq`

### IntegrationContext

```rust
pub struct IntegrationContext {
    pub on_external_user: Option<OnExternalUser>,
}
```

Context passed when starting background watchers.

**Fields**

- `on_external_user`: Optional callback when an external user is observed (claim minting).

Implements: `Clone`, `Default`

### ProvidedOidcClient

```rust
pub struct ProvidedOidcClient {
    pub client_id: String,
    pub display_name: String,
    pub callback_path: String,
    pub public_client: bool,
    pub default_scopes: Vec<String>,
    pub issue_refresh_token: bool,
    pub origin_config_key: String,
}
```

Host-side copy of a guest `oidcClients` template (no ABI crate dependency).

**Fields**

- `client_id`: OAuth `client_id`.
- `display_name`: Operator-facing card title.
- `callback_path`: Path appended to the plugin origin.
- `public_client`: Public PKCE when true.
- `default_scopes`: Scopes for first materialization.
- `issue_refresh_token`: Whether new rows may issue refresh tokens.
- `origin_config_key`: Dotted config key for the player origin.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### QueueSubscription

```rust
pub struct QueueSubscription {
    pub queue: String,
    pub max_retries: u32,
    pub dead_letter_queue: Option<String>,
    pub retry_delay_secs: u32,
    pub message_retention_secs: Option<u32>,
}
```

Declared `[[queues.consumers]]` row (mirrors `plugin.toml`): the queue the
integration's `queue(batch)` trigger consumes and its redelivery policy.

**Fields**

- `queue`: Queue name.
- `max_retries`: Redeliveries before a message is dead-lettered.
- `dead_letter_queue`: Queue that receives a copy once `max_retries` is exhausted.
- `retry_delay_secs`: Seconds a retried message waits when the consumer names no delay.
- `message_retention_secs`: Seconds a due message may wait unleased before the host expires it;
  `None` uses the host default.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ScheduledInvocation

```rust
pub struct ScheduledInvocation {
    pub cron: CronSchedule,
    pub scheduled_time_ms: i64,
    pub job_id: String,
    pub attempt: u32,
    pub deadline_unix_ms: u64,
}
```

One fire of a `[triggers] crons` schedule, as the host delivers it to
the `scheduled(controller)` trigger.

**Fields**

- `cron`: The schedule that fired (normalized source is the handler's `cron`).
- `scheduled_time_ms`: Fire time in Unix milliseconds (a whole UTC minute): the handler's
  `scheduledTime`. Retries of one fire keep it.
- `job_id`: Durable job id of this fire; stable across retries.
- `attempt`: Failure attempt, starting at 1.
- `deadline_unix_ms`: Lease expiry hint in Unix milliseconds; the host fence is
  authoritative.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### CoverHeaders

```rust
pub struct CoverHeaders {
    pub etag: Option<String>,
    pub last_modified: Option<String>,
    pub cache_control: Option<String>,
    pub expires: Option<String>,
    pub date: Option<String>,
    pub age: Option<String>,
}
```

The caching headers an image server sent with one answer, verbatim as
the `media_download` plugin passed them on (each at most the ABI's
`maxDownloadHeaderBytes`); `None` for a header it did not send.

**Fields**

- `etag`: `ETag`.
- `last_modified`: `Last-Modified`.
- `cache_control`: `Cache-Control`.
- `expires`: `Expires`.
- `date`: `Date`.
- `age`: `Age`.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### ExternalUser

```rust
pub struct ExternalUser {
    pub provider: String,
    pub external_user_id: String,
    pub display_name: Option<String>,
    pub access_token: Option<String>,
}
```

External user resolved via integration credential login or watcher.

**Fields**

- `provider`: Integration / storefront id that owns this external identity.
- `external_user_id`: Remote system's user id (never a Bookclerk user id).
- `display_name`: Optional human-facing name from the remote system.
- `access_token`: Ephemeral token from the remote system (e.g. ABS JWT). Never persisted.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Serialize`

### FetchedMedia

```rust
pub struct FetchedMedia {
    pub url: String,
    pub body: Option<Vec<u8>>,
    pub content_type: Option<String>,
    pub error: Option<String>,
    pub not_modified: bool,
    pub missing: bool,
    pub complete_length: Option<u64>,
    pub headers: CoverHeaders,
}
```

One image a `media_download` plugin downloaded, or why it could not.

The body is untrusted bytes as the remote server sent them: callers must
sniff, decode and re-encode it before storing or serving it.

**Fields**

- `url`: The requested URL, verbatim.
- `body`: Response body, at most the `max_bytes` the call asked for; `None` when
  nothing was stored.
- `content_type`: `Content-Type` the server sent. Advisory only.
- `error`: Why there is no body, as the plugin or the host sink reported it;
  `None` when there is a body or the image was not modified.
- `not_modified`: The server answered `304 Not Modified` to the URL's conditions:
  there is no body and the caller's copy is still current.
- `missing`: The server answered that the media does not exist (HTTP `404 Not
  Found` or `410 Gone`), so there is no body. Only set together with
  `error`; a caller can treat it as an expected miss rather than a
  failed download.
- `complete_length`: Length of the complete body in bytes, when the call asked for a range
  of it and the server sent just that; untrusted.
- `headers`: Upstream's caching headers, verbatim and untrusted: the caller parses
  and bounds them.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### HistoryPage

```rust
pub struct HistoryPage {
    pub sessions: Vec<HistorySession>,
    pub cursor: String,
    pub more: bool,
}
```

One page of an integration's listening history.

**Fields**

- `sessions`: The sessions that could be read.
- `cursor`: The plugin's mark after them, to ask from next.
- `more`: Whether more is waiting right now.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### HistorySession

```rust
pub struct HistorySession {
    pub session_id: String,
    pub external_user_id: String,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub started_at: DateTime<Utc>,
    pub ended_at: DateTime<Utc>,
    pub listened: PlaybackMs,
}
```

One stretch of listening an integration's server recorded.

**Fields**

- `session_id`: The server's id for the session.
- `external_user_id`: The server's id for the listener.
- `asin`: Amazon ASIN of the book when known.
- `isbn`: ISBN of the book when known.
- `started_at`: When listening began.
- `ended_at`: When it last moved on.
- `listened`: Time spent listening in between.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### IntegrationHealth

```rust
pub struct IntegrationHealth {
    pub id: String,
    pub enabled: bool,
    pub ok: bool,
    pub detail: Option<String>,
}
```

Health snapshot for one integration.

**Fields**

- `id`: Integration id this health row describes (`audiobookshelf`, …).
- `enabled`: When true, this feature or account is active.
- `ok`: When true, the last health probe succeeded.
- `detail`: Optional human-readable health or error detail.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Serialize`

### ListeningProgressSnapshot

```rust
pub struct ListeningProgressSnapshot {
    pub external_user_id: String,
    pub external_item_id: String,
    pub identity_id: Option<i64>,
    pub title: Option<String>,
    pub authors: Option<String>,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub progress: Option<f64>,
    pub current_time_seconds: Option<f64>,
    pub duration_seconds: Option<f64>,
    pub is_finished: bool,
    pub last_listened_at: Option<DateTime<Utc>>,
}
```

One listening / progress row from any integration (ABS, plugins, …).

Hosts upsert these into the generic `listening_progress` table; ranking never
sees the originating adapter—only these fields.

**Fields**

- `external_user_id`: Remote system's user id (never a Bookclerk user id).
- `external_item_id`: Remote library item id for progress matching.
- `identity_id`: Bookclerk portal identity row id when already linked.
- `title`: Display title as shown on the storefront or library card.
- `authors`: Comma-separated author names when the storefront provides them.
- `asin`: Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn`: Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `progress`: Fraction complete in `[0.0, 1.0]` when the remote reports it.
- `current_time_seconds`: Playback position in seconds from the start of the title.
- `duration_seconds`: Total title duration in seconds when known.
- `is_finished`: When true, the remote marks this title as finished.
- `last_listened_at`: UTC timestamp of the last playback event when known.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Serialize`

### SyncListeningProviderResult

```rust
pub struct SyncListeningProviderResult {
    pub id: String,
    pub upserted: usize,
    pub error: Option<String>,
}
```

Per-integration outcome from [`crate::IntegrationRegistry::sync_listening_progress_all`](#integrationregistrysync_listening_progress_all).

**Fields**

- `id`: Stable identifier for this item.
- `upserted`: Number of listening_progress rows written or updated.
- `error`: Operator-facing error text when this step failed; `None` on success.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Serialize`

### SyncListeningSummary

```rust
pub struct SyncListeningSummary {
    pub upserted: usize,
    pub by_provider: Vec<SyncListeningProviderResult>,
}
```

Result of syncing listening progress across one or more integrations.

**Fields**

- `upserted`: Number of listening_progress rows written or updated.
- `by_provider`: Per-integration breakdown of upsert counts and errors.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Serialize`

## Enums

### SignInAdmission

```rust
pub enum SignInAdmission {
    Answer,
    AnswerWithCookie,
    FetchAgain,
    Refuse,
}
```

What the host does with a request for a sign-in's page.

**Variants**

- `Answer`: Answer it.
- `AnswerWithCookie`: Answer it and give the browser the page cookie.
- `FetchAgain`: Send it to the store, but keep a page it answers with until the
  browser fetches it with the page cookie ([`opens_kept_answer`](#opens_kept_answer)).
- `Refuse`: Refuse it before the store sees it.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### SignInVisit

```rust
pub enum SignInVisit {
    Open,
    StarterOnly,
    StarterOrFetchAgain,
}
```

What a request for a sign-in's page needs before its answer is shown.

A sign-in connects a store account to the person who started it, so only
that person may be led through its pages. [`sign_in_visit`](#sign_in_visit) settles what
the request itself says; whether it comes from the person's own session is
the host's to look up, and [`SignInVisit::settle`](#signinvisitsettle) takes that answer.

**Variants**

- `Open`: The browser carries the page cookie, or asks for a part of a page (a
  script, an image, a fetch), which is never shown as a page.
- `StarterOnly`: Only the person who started the sign-in may see the answer.
- `StarterOrFetchAgain`: A form from a page with an opaque origin, as a sign-in's own pages
  have. It carries no cookie whoever sent it, so it reaches the store,
  but its answer waits for a request that carries the cookie.

#### SignInVisit::settle

```rust
pub fn settle(self, starter: bool) -> SignInAdmission
```

The admission, once the host knows whether the request comes from the
person who started the sign-in.

##### Arguments

* `starter` - Whether the browser is signed in to the library as that
  person. Not read for [`SignInVisit::Open`](#signinvisit).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### IntegrationError

```rust
pub enum IntegrationError {
    Api { status: u16, message: String },
    Library(LibraryError),
    Config(ConfigError),
    Other(Error),
    Message(String),
    Unavailable(String),
    RateLimited { message: String, retry_after: Option<Duration> },
}
```

Errors from outbound integrations and the connect portal.

**Variants**

- `Api`: Remote HTTP API returned a non-success status.
  - `status`: HTTP status code from the remote API.
  - `message`: Response body or summarized error text.
- `Library`: Error propagated from [`bookclerk_library`](../bookclerk_library/README.md).
- `Config`: Error propagated from [`bookclerk_config`](../bookclerk_config/README.md).
- `Other`: Opaque error wrapped from `anyhow`.
- `Message`: Operator-facing error text with no structured code.
- `Unavailable`: The plugin, or the service behind it, did not answer; asking again
  later may work.
- `RateLimited`: The plugin's service asked to be called less often (ABI
  `rate_limited`).
  - `message`: Operator-facing explanation from the plugin.
  - `retry_after`: How long the service asked to be left alone, when it said.

#### IntegrationError::message

```rust
pub fn message(msg: impl Into<String>) -> Self
```

Builds an error from a human-readable message string.

##### Arguments

* `msg` - Operator-facing error text.

##### Returns

Updated `Self` for chaining.

#### IntegrationError::api

```rust
pub fn api(status: u16, message: impl Into<String>) -> Self
```

Builds an [`IntegrationError::Api`](#integrationerror) from an HTTP status and response text.

##### Arguments

* `status` - HTTP status code from the remote API.
* `message` - Response body or summarized error text.

##### Returns

Updated `Self` for chaining.

Implements: `Debug`, `Display`, `Error`, `From<ConfigError>`, `From<Error>`, `From<KeyError>`, `From<LibraryError>`

### AttemptOutcome

```rust
pub enum AttemptOutcome {
    Succeeded,
    Refused,
    NotChecked,
}
```

How a counted attempt ended.

**Variants**

- `Succeeded`: What it presented was right.
- `Refused`: What it presented was refused.
- `NotChecked`: A fault kept it from being checked, so it does not count.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### GateRefusal

```rust
pub enum GateRefusal {
    TooMany(Duration),
    Unavailable,
}
```

Why a [`SignInGate`](#signingate) did not let an attempt through, or did not check a
password.

**Variants**

- `TooMany`: There were too many refusals, or too many passwords to check; how long
  to wait.
- `Unavailable`: The attempt could not be counted, or a fault kept the password from
  being checked.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### PortalAttempt

```rust
pub enum PortalAttempt<'a> {
    Claim,
    Integration { provider: &'a str, username: &'a str },
}
```

What an attempt at a public portal route tries to prove.

**Variants**

- `Claim`: Redeeming a claim ticket. Tickets are random, so only the client is
  counted, apart from its other sign-ins.
- `Integration`: A username and password an integration checks with its own system;
  counted for the client and for the account.
  - `provider`: The integration that checks them: its instance id, or its id
    without one. Never the spelling the caller typed, which would
    give each spelling a count of its own.
  - `username`: The username as typed.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### SignInBrowser

```rust
pub enum SignInBrowser {
    Here,
    System(String),
    Unreachable,
}
```

Where the person who starts a sign-in has a browser that can open it.

**Variants**

- `Here`: The request came from a browser already on the library's address.
- `System`: The request came from the desktop app's window, which shows no
  store's page: the system browser opens it on this origin, such as
  `http://localhost:8787`.
- `Unreachable`: The request came from the desktop app's window, and the app serves
  no address on this computer for a browser to open.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### MediaBodyEvent

```rust
pub enum MediaBodyEvent {
    Begin { content_length: Option<u64> },
    Bytes(Vec<u8>),
}
```

What a `mediaDownload` plugin streaming one body to the host
([`crate::Integration::stream_media`](#integrationstream_media)) has sent so far. The bytes are
untrusted, as in [`FetchedMedia`](#fetchedmedia).

**Variants**

- `Begin`: The body starts: the length the plugin stated for it (the server's
  `Content-Length`), when it stated one. Untrusted: the bytes that
  follow may run short or long of it.
  - `content_length`: Stated length in bytes; `None` when unknown.
- `Bytes`: The next bytes of the body, in order.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Functions

### carries_page_cookie

```rust
pub fn carries_page_cookie(headers: &[(&str, &[u8])], cookie: &str, proof: &str) -> bool
```

Whether a request carries the page cookie of one sign-in.

#### Arguments

* `headers` - The browser's fields, in order, as name and raw value.
* `cookie` - The cookie's name.
* `proof` - The value that sign-in gave out; an empty one is never
  carried.

### opens_kept_answer

```rust
pub fn opens_kept_answer(
    method: &str,
    target: &str,
    kept_for: &str,
    headers: &[(&str, &[u8])],
    cookie: &str,
    proof: &str,
) -> bool
```

Whether a request opens an answer that was kept for it
([`SignInAdmission::FetchAgain`](#signinadmission)): a `GET` of the very target the form was
posted to, with the sign-in's page cookie.

#### Arguments

* `method` - The request's method.
* `target` - The request's target.
* `kept_for` - The target the kept answer belongs to.
* `headers` - The browser's fields, in order, as name and raw value.
* `cookie` - The page cookie's name.
* `proof` - The page cookie's value for this sign-in.

### sign_in_visit

```rust
pub fn sign_in_visit(
    method: &str,
    headers: &[(&str, &[u8])],
    cookie: &str,
    proof: &str,
) -> SignInVisit
```

Decides what a browser's request for a sign-in's page needs.

A form another site posts here names that site in `Origin`, so a store
can't return to somebody else's browser with a `POST`: only `null`, the
opaque origin of the sandboxed pages, is let through to the store.

#### Arguments

* `method` - The request's method.
* `headers` - The browser's fields, in order, as name and raw value.
* `cookie` - The page cookie's name.
* `proof` - The page cookie's value for this sign-in.

### from_config

```rust
pub fn from_config(_config: &Config) -> Result<IntegrationRegistry>
```

Construct an empty registry (no in-process adapters).

Hosts that also load plugins should prefer
`bookclerk_plugin_host::load_integrations`.

#### Arguments

* `config` - Loaded Bookclerk configuration.

#### Returns

On success, the inner `IntegrationRegistry` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### register_builtins

```rust
pub fn register_builtins(
    _config: &Config,
    _registry: &mut IntegrationRegistry,
) -> Result<()>
```

Register first-party integrations into an existing registry.

This function is intentionally a no-op; ABS and other adapters load as
external guests through `bookclerk_plugin_host::load_integrations`.

#### Arguments

* `config` - Loaded Bookclerk configuration.
* `registry` - Configured content-source or integration registry.

#### Returns

The successful result value for this operation.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### import_listening_history

```rust
pub async fn import_listening_history<F, Fut>(
    library: &LibraryStore,
    provider: &str,
    page: F,
) -> Result<usize>
where
    F: FnMut(String) -> Fut,
    Fut: Future<Output = Result<Option<HistoryPage>>>,
```

Reads what is new in an integration's listening history into the hours
the stats count (`LibraryStore::record_history_sessions`).

A session is stored when its listener is linked to a patron and an
identifier names a book in the library, by the same matching as
[`upsert_listening_snapshots`](#upsert_listening_snapshots). The plugin's cursor is kept after each
page, so a failure loses nothing that was stored.

#### Arguments

* `library` - Open library store.
* `provider` - Integration id.
* `page` - Asks the plugin for the page after a cursor; `None` when the
  plugin keeps no history.

#### Returns

How many sessions were written; unchanged ones are not counted.

#### Errors

Returns the plugin's failure or a store failure.

### upsert_listening_snapshots

```rust
pub async fn upsert_listening_snapshots(
    library: &LibraryStore,
    provider: &str,
    items: &[ListeningProgressSnapshot],
) -> Result<usize>
```

Upsert provider-agnostic listening snapshots into `listening_progress`.

`provider` should be the integration id (`audiobookshelf`, plugin id, …).
The whole sync costs a few bulk statements, not a round trip chain per
item: portal identities and stored rows are read in chunks, each item's
ASIN and ISBN resolve to a work through the indexed `edition_identifiers`
table (titles are never compared), and the rows are written as atomic
batches sized to the database plugin's limits
(`LibraryStore::upsert_listening_progress_batch`).

A row is keyed by the work its identifiers resolved to. An item whose
identifiers name no work in the library is not stored: there is no work
to hold its progress, and the next sync stores it once the library has
one.

When the sync changes what Discover reads from any stored row (see
`TasteState`: who the row belongs to, which work it is about, and how far
they got), publishes one `progress_synced`; a sync that changes nothing
Discover reads queues no refresh.

#### Arguments

* `library` - Open library store used for reads/writes.
* `provider` - Integration id.
* `items` - Snapshots the integration reported, in its order.

#### Returns

How many snapshots were stored: the items whose identifiers resolved
to a work (reports of one row merge).

#### Errors

Returns an error when a store read or write fails. Batches written
before the failure stay, so a failed write still publishes
`progress_synced` (naming no identity: everyone refreshes).

### clerk_store_router

```rust
pub fn clerk_store_router(state: PortalState) -> Router
```

The clerk store routes with their state, ready to nest.

#### Arguments

* `state` - Shared portal state; the sign-ins it holds must be the ones
  the portal routes serve.

### clerk_store_routes

```rust
pub fn clerk_store_routes() -> OpenApiRouter<PortalState>
```

The clerk store routes, before state: the daemon nests them at
[`CLERK_STORES_MOUNT`](#clerk_stores_mount) behind its library card check and lists them in
its OpenAPI document.

#### Returns

The routes, relative to their mount point.

### mint_for_external_user

```rust
pub async fn mint_for_external_user(
    library: &LibraryStore,
    config: &Config,
    user: &ExternalUser,
    created_by: &str,
) -> Result<MintedClaimTicket>
```

Mint a claim ticket for an external user (daemon watcher / CLI).

#### Arguments

* `library` - Open library store used for reads/writes.
* `config` - Loaded Bookclerk configuration.
* `user` - External user identity from an integration login/watcher.
* `created_by` - Actor string recorded on the claim ticket (`daemon`, CLI user, …).

#### Returns

On success, `crate::Result<crate::tickets::MintedClaimTicket>`.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### portal_identity_from_headers

```rust
pub async fn portal_identity_from_headers(
    library: &LibraryStore,
    headers: &HeaderMap,
) -> Option<PortalIdentity>
```

Resolve a portal identity from the request cookie, if present and valid.

#### Arguments

* `library` - Open library store used for reads/writes.
* `headers` - Incoming HTTP headers (cookie lookup).

#### Returns

`Some(...)` when found / applicable; otherwise `None`.

### portal_spa_router

```rust
pub fn portal_spa_router(state: PortalState) -> Router
```

The SPA Accounts / claim routes with their state, ready to nest.

#### Arguments

* `state` - Shared portal state.

### portal_spa_routes

```rust
pub fn portal_spa_routes() -> OpenApiRouter<PortalState>
```

The SPA Accounts / claim routes, before state: the daemon nests them at
`/api/portal` and lists them in its OpenAPI document.

#### Returns

The routes, relative to their mount point.

### redeem_lose_next_responses

```rust
pub fn redeem_lose_next_responses(n: i32)
```

Drop the next N successful redeem HTTP responses after the DB commit.

Production stays at 0. Tests inject a committed-but-lost first reply so the
retry can recover the receipt through the real handler.

### generate_token

```rust
pub fn generate_token() -> String
```

Generate a URL-safe random token.

### identity_from_session

```rust
pub async fn identity_from_session(
    library: &LibraryStore,
    raw_session: &str,
) -> Result<Option<PortalIdentity>>
```

Resolve identity from a portal session cookie value.

#### Arguments

* `library` - Open library store used for reads/writes.
* `raw_session` - Plaintext portal session cookie value.

#### Returns

On success, the inner `Option<PortalIdentity>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### mint_claim_ticket

```rust
pub async fn mint_claim_ticket(
    library: &LibraryStore,
    integrations: &IntegrationsConfig,
    user: &ExternalUser,
    created_by: &str,
) -> Result<MintedClaimTicket>
```

Ensure identity exists and mint a claim ticket.

#### Arguments

* `library` - Open library store used for reads/writes.
* `integrations` - Integrations config (TTL, public origin, …).
* `user` - External user identity from an integration login/watcher.
* `created_by` - Actor string recorded on the claim ticket (`daemon`, CLI user, …).

#### Returns

On success, the inner `MintedClaimTicket` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### redeem_ticket_to_session

```rust
pub async fn redeem_ticket_to_session(
    library: &LibraryStore,
    integrations: &IntegrationsConfig,
    raw_ticket: &str,
    nonce: &str,
) -> Result<(String, PortalIdentity)>
```

Redeem a claim ticket into a portal session cookie value (plaintext).

#### Arguments

* `library` - Open library store used for reads/writes.
* `integrations` - Integrations config (TTL, public origin, …).
* `raw_ticket` - Plaintext claim ticket from the SPA / share URL.

#### Returns

The successful result value for this operation.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### redeem_ticket_to_session_with_client

```rust
pub async fn redeem_ticket_to_session_with_client(
    library: &LibraryStore,
    integrations: &IntegrationsConfig,
    raw_ticket: &str,
    nonce: &str,
    client: Option<&SessionClientInfo>,
    password_hash: Option<&str>,
    password_fingerprint: Option<&str>,
) -> Result<(String, PortalIdentity)>
```

Redeem a claim ticket and mint a portal session with optional client metadata.

`password_hash` is applied in the same transaction as ticket consume and
session insert, and only while the ticket-bound local user has no password.
`password_fingerprint` is hashed into the atomic request so a retry with
a freshly salted Argon2id encoding still matches the receipt.

The raw session token is derived from the claim ticket, browser nonce, and
process DEK so a lost atomic reply plus a new HTTP request reuse the
same operation id. Possession of the used magic link without the nonce
cannot recover the session.

#### Errors

Returns an error when the operation fails.

### session_for_identity

```rust
pub async fn session_for_identity(
    library: &LibraryStore,
    integrations: &IntegrationsConfig,
    identity: &PortalIdentity,
) -> Result<String>
```

Create a portal session for an already-resolved identity (credential login).

#### Arguments

* `library` - Open library store used for reads/writes.
* `integrations` - Integrations config (TTL, public origin, …).
* `identity` - Already-resolved portal identity.

#### Returns

On success, the inner `String` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### session_for_identity_until

```rust
pub async fn session_for_identity_until(
    library: &LibraryStore,
    identity: &PortalIdentity,
    expires: DateTime<Utc>,
    client: Option<&SessionClientInfo>,
) -> Result<String>
```

Creates a portal session for an identity that ends at a given time,
whatever the configured session lifetime.

#### Arguments

* `library` - Library that stores the session.
* `identity` - Already-resolved portal identity.
* `expires` - When the session stops working.
* `client` - What the user's session list says about the device, if known.

#### Returns

The raw session token, for the cookie.

#### Errors

Returns an error when a pending recovery cannot be cancelled or the
session cannot be stored.

### session_for_identity_with_client

```rust
pub async fn session_for_identity_with_client(
    library: &LibraryStore,
    integrations: &IntegrationsConfig,
    identity: &PortalIdentity,
    client: Option<&SessionClientInfo>,
) -> Result<String>
```

Create a portal session for an identity with optional client metadata.

#### Errors

Returns an error when the operation fails.

### ticket_portal_url

```rust
pub fn ticket_portal_url(integrations: &IntegrationsConfig, token: &str) -> Option<String>
```

Build a shareable SPA claim URL when `public_origin` is configured.

Opens the Bookclerk GUI invite page (`/invite?ticket=`).

#### Arguments

* `integrations` - Integrations config (TTL, public origin, …).
* `token` - Plaintext claim or session token.

#### Returns

`Some(...)` when found / applicable; otherwise `None`.

## Type aliases

### Result

```rust
pub type Result<T> = Result<T, IntegrationError>;
```

Result alias for this crate.

### ImageSrc

```rust
pub type ImageSrc = Arc<dyn Fn(&str) -> Option<String> + Send + Sync>;
```

See [`PortalState::image_src`](#portalstate).

### SignInBrowserHook

```rust
pub type SignInBrowserHook = Arc<dyn Fn() -> Pin<Box<dyn Future<Output = SignInBrowser> + Send>> + Send + Sync>;
```

See [`PortalState::sign_in_browser`](#portalstate). It runs inside the request it
answers for.

### SignInEndHook

```rust
pub type SignInEndHook = Arc<dyn Fn(Option<ConnectedAccount>) + Send + Sync>;
```

See [`PortalState::on_sign_in_end`](#portalstate). The account is `None` when a
browser sign-in failed, ran out of time or was not allowed to connect.

### ExternalUserAccepted

```rust
pub type ExternalUserAccepted = Pin<Box<dyn Future<Output = Result<()>> + Send>>;
```

Future an [`OnExternalUser`](#onexternaluser) hook returns: it resolves once the user is
durably accepted (its claim ticket minted), or with the failure.

### OnExternalUser

```rust
pub type OnExternalUser = Arc<dyn Fn(ExternalUser) -> ExternalUserAccepted + Send + Sync>;
```

Daemon hook for an observed external user (claim minting).

A remote library poll acknowledges a user only after its hook resolved
`Ok`, so a user whose ticket could not be minted stays pending on the
guest and is handed over again on the next poll.

## Constants

### AI_LIST_TIMEOUT

```rust
pub const AI_LIST_TIMEOUT: Duration = _;
```

Longest a model plugin may take to list its models. Listing loads no
model, so this mostly covers waking a sleeping plugin.

### AI_RUN_TIMEOUT

```rust
pub const AI_RUN_TIMEOUT: Duration = _;
```

Longest one model run may take before the router gives up on it. A
full batch on the largest first-party model on one slow core fits; a
caller with a shorter deadline passes its own.

### CLAIM_REDEEM_TIMEOUT

```rust
pub const CLAIM_REDEEM_TIMEOUT: Duration = _;
```

Longest the redeem of a claim ticket may take. It ends before the API's
default deadline would cut it off, so a slow library is answered as a
fault and does not count as a refused ticket.

### CLERK_STORES_MOUNT

```rust
pub const CLERK_STORES_MOUNT: &str = "/api/clerk/v1";
```

Where the daemon nests [`clerk_store_routes`](#clerk_store_routes).

### INTEGRATION_SIGN_IN_TIMEOUT

```rust
pub const INTEGRATION_SIGN_IN_TIMEOUT: Duration = _;
```

Longest the portal waits for an integration to check a username and
password, a cold start of its plugin included. The daemon's API deadline
for the route is longer, so a slow answer is told as an outage and does
not count as a wrong password.

### SIGN_IN_MOUNT

```rust
pub const SIGN_IN_MOUNT: &str = bookclerk_node_proto::STORE_SIGN_IN_MOUNT;
```

Where browser sign-ins are served on the library's origin; each one is
`{SIGN_IN_MOUNT}/{token}`.

### MAX_REGISTERED_INTEGRATIONS

```rust
pub const MAX_REGISTERED_INTEGRATIONS: usize = 256;
```

Hard ceiling on registered integrations (plugin discovery is user-influenced).
