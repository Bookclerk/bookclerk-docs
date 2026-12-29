# bookclerkd_core

`bookclerkd-core`: what every part of the daemon builds on.

The daemon is split into crates in one dependency order (see
`docs/internals/architecture.md`, *Daemon crates*):
`bookclerkd-core` < `bookclerkd-auth` < `bookclerkd-works` <
`bookclerkd-media` < `bookclerkd-node` < `bookclerkd-link` < `bookclerkd`.
A crate may use only those before it. This one is first, so it names no
other daemon crate.

What belongs here: the shared daemon state ([`api::AppState`](api.md#appstate)) and the
types of its fields, who a request's caller is and how a session is
resolved ([`auth`](auth.md)), admitting work to the durable job queue
([`jobs`](jobs.md)) and the context a job handler runs under
([`job_handler::JobExecCtx`](job_handler.md#jobexecctx)), the HTTP error, origin and cache helpers
every handler uses, the OpenAPI pieces handlers name ([`openapi`](openapi.md)), and
shared test support (`test_support`, behind the `test-support`
feature). Route handlers, workers and the job executors live in the
crates above.

Where code here must reach behavior that lives above it, the daemon
registers it on the state as [`hooks::DaemonHooks`](hooks.md#daemonhooks) instead.

## Modules

- [`account_throttle`](account_throttle.md): Failed sign-ins counted per account, whichever client they come from.
- [`api`](api.md): The shared daemon state (`AppState`) and the request helpers every route handler uses: the API deadline middleware, trace continuation, and small answers shared across handlers. The router itself is assembled in the daemon.
- [`auth`](auth.md): The auth kernel every route layer and handler shares: who a request's caller is (`UserCaller`, `CallerSubject`, `caller_subject`), how an operator or portal session and a library card are resolved, the auth middleware each route group runs behind (`require_*`), the refusals they answer with, and the operator token state (`OperatorAuthState`). Sign-in, user administration and enrollment handlers live in the daemon.
- [`avatars`](avatars.md): How a user's profile picture is described on the wire, shared by the account answers the session layers build. Uploading and serving pictures lives in the daemon's `profile` module.
- [`cache_policy`](cache_policy.md): `Cache-Control` for every response the daemon sends.
- [`capacity`](capacity.md): Capacity shares: how a branch of several libraries splits its machine between its own work and each library it joined.
- [`catalog_lookup`](catalog_lookup.md): On a library: asking the branches that joined it which of the works its people are looking at they can supply (`control_plane::catalog_lookup`).
- [`clerk_token`](clerk_token.md): Where a library card is accepted.
- [`config_authority`](config_authority.md): How a library error answers over HTTP (`events_error`), shared by the control-plane handlers in every daemon crate.
- [`consent_scopes`](consent_scopes.md): How the web API shows the consent scopes of a plugin request.
- [`covers`](covers.md): Same-origin cover images: `GET /api/covers/{token}/{size}`.
- [`cross_origin`](cross_origin.md): Cross-origin and browser-hardening headers for every response the daemon sends.
- [`csrf`](csrf.md): CSRF Origin checks for cookie-authenticated mutating requests.
- [`cut_off`](cut_off.md): Connections a listener can end from its side.
- [`discover_options`](discover_options.md): The Discover ranking options built from the live `[discovery]` config, shared by the Discover jobs and the request-queue ranking job.
- [`embedded`](embedded.md): What the desktop window's in-process host marks on the requests it routes (`WindowRequest`, `as_window`); the host itself lives in the daemon's `embedded` module.
- [`event_worker`](event_worker.md): What the event worker shares with the event consumers and the control plane: the catalog lease kept on `crate::api::AppState`, the membership-change wake, and the spans batched deliveries trace in. The dispatcher and the catalog upkeep stay in the daemon.
- [`hooks`](hooks.md): Behavior that lives above this crate, which code here and in the feature crates reaches through the state (`DaemonHooks`).
- [`http_error`](http_error.md): Branded HTTP error responses (HTML or JSON) for the daemon control plane.
- [`idle_wait`](idle_wait.md): How a background worker waits between passes once it found nothing to do: on a commit signal for its tables, on the time its next waiting row comes due, or on a long backstop, never on a short poll.
- [`job_alerts`](job_alerts.md): Alerts for the people who run the library about jobs that failed for good: the host's `job_failed` and `store_sign_in_expired` notifications (`docs/server/notifications.md`).
- [`job_handler`](job_handler.md): The job context a handler runs under (`JobExecCtx`): its fence and cooperative cancel token, and the versioned command (`JobCommand`) a `JobTransport` runs. The in-process transport that dispatches to the handlers stays in the daemon.
- [`job_worker`](job_worker.md): Small helpers the job and event workers share with feature modules.
- [`jobs`](jobs.md): Durable job admission: the queue's client side that feature modules call to admit work (`admit`, `admission_permit`, the `enqueue_*` functions), and the small acquire facts the node API shares with the daemon's acquire runtime (`TakeRefused`, `placement_facts`, `acquire_job_includes_title`). The executors stay in the daemon.
- [`live`](live.md): The SPA's live socket, `GET /api/live` (H-4 design, step 10).
- [`media_capabilities`](media_capabilities.md): `GET /api/status/media`: what this build's media worker reads and writes.
- [`node_gate`](node_gate.md): The node API's mount gate and transport check, shared by every route a node or a clerk reaches: `NodeApiGate` says whether the node API is mounted (the TLS listener that publishes it lives in the daemon), and `check_transport` runs it and `crate::node_transport::classify_transport` for a request.
- [`node_queue`](node_queue.md): Consumer side of this node's `node.<node_id>` queue.
- [`node_sessions`](node_sessions.md): The table of node sessions this shared node holds: each node's live, welcomed connection and those still in the handshake, with a way to ask them to close (`close_node_sessions`). The node socket in the daemon registers and promotes connections here; the node queue closes a revoked node's sessions.
- [`node_transport`](node_transport.md): Transport policy for the node API (H-4 design section 4, as amended by decision 1: TLS everywhere except loopback).
- [`openapi`](openapi.md): The OpenAPI pieces route handlers name: who a route group admits (`Access`), the route group types, and shared schemas such as `BinaryBody`. The document itself is assembled in the daemon.
- [`origin`](origin.md): Public origin used for OIDC issuer, SSO callbacks, and invite URLs.
- [`patron_scopes`](patron_scopes.md): Patron scope routes: an Administrator reads and sets which part of the library a patron sees and what they may do in it (the member controls), per patron and as the library's default (see `docs/adr/patron-scopes.md`).
- [`patron_sharing`](patron_sharing.md): The library-wide switch for what patrons may see of each other. Each patron's own choice, and reading both, are beside the player and the stats (`bookclerkd-media`), which show what is shared.
- [`personal_sync`](personal_sync.md): Store personal-state sync after a patron's change (`docs/adr/store-personal-state.md`).
- [`plugin_names`](plugin_names.md): What to call a plugin wherever a person reads about it.
- [`registry`](registry.md): Source registry access for jobs.
- [`remote_bindings`](remote_bindings.md): What a branch node knows of the instances a library deployed to it, and the bindings a handed job runs with (H-4 design, step 8).
- [`request_queue_job`](request_queue_job.md): The `discover_request_queue` job: ranks the shared request queue and stores the ranking, so `GET /api/request-queue` only reads.
- [`restart`](restart.md): A clean restart of the daemon on new bootstrap files.
- [`route_budgets`](route_budgets.md): The API deadlines of the routes that wait longer than the default (see `crate::api::api_timeout_middleware`), kept here so the middleware can read them wherever the routes are served.
- [`routes`](routes.md): The HTTP routes this crate serves, by who may call them.
- [`samples`](samples.md): The sample service behind the book sample routes: it signs store sample URLs into same-origin paths and keeps encoded samples in `cache/samples/` (`SampleService`). The routes, and what they promise, are documented on the daemon module that serves them.
- [`second_factor`](second_factor.md): The second-factor policy every library session layer applies: whether the host requires a passkey or TOTP, and whether a user who has not enrolled one yet may use a route. Enrollment itself lives in the daemon's `totp` and `passkeys` modules.
- [`single_flight`](single_flight.md): Coalesces identical reads that are in flight at the same moment.
- [`store_sync`](store_sync.md): Store sync's host consumer of a patron's reading and wishlist events, and the job it queues (`docs/adr/store-personal-state.md`).
- [`taste_jobs`](taste_jobs.md): What Discover's event consumer already queued for the whole library, so a burst of changes (a scan adds a holding per book) costs one read per change instead of queueing the same jobs again for each.
- [`taste_profiles`](taste_profiles.md): The taste profiles a node keeps for the subjects asked about lately (`ProfileCache`, held by `crate::work_vectors::WorkVectors`). The taste radar that reads and fills it lives in the daemon.
- [`work_vectors`](work_vectors.md): This node's in-memory index of the library's work vectors.
- [`test_support`](test_support.md): Test support shared with the daemon crates' test suites (the `test-support` feature): a bootstrapped daemon state without the daemon's hooks, the lock that keeps the process data key stable, and a portal session cookie. Never enabled by product builds.
