# bookclerkd_core::auth

The auth kernel every route layer and handler shares: who a request's
caller is ([`UserCaller`](#usercaller), `CallerSubject`, `caller_subject`), how an
operator or portal session and a library card are resolved, the auth
middleware each route group runs behind (`require_*`), the refusals
they answer with, and the operator token state ([`OperatorAuthState`](#operatorauthstate)).
Sign-in, user administration and enrollment handlers live in the daemon.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ClientAttempt`](#clientattempt) | struct | An attempt `OperatorAuthState::begin_login_attempt` let through. It is already counted as a failure: withdraw it, or leave it counted. |
| [`OperatorAuthState`](#operatorauthstate) | struct | In-memory operator token, session TTL, and login throttle for the daemon. |
| [`AuthMeUser`](#authmeuser) | struct | First-party user snapshot attached to `/me` when a `users` row is linked. |
| [`AuthSsoPicture`](#authssopicture) | struct | HTTPS picture from a linked identity provider. |
| [`PortalMeInfo`](#portalmeinfo) | struct | Portal identity fields exposed on `/me` for SSO / local-portal callers. |
| [`NodeAdminCaller`](#nodeadmincaller) | enum | Who is calling a node-administration route. |
| [`UserCaller`](#usercaller) | enum | Who is calling a route that acts for a user (branch enrollment links). |
| [`UserCallerRefusal`](#usercallerrefusal) | enum | Why `resolve_user_caller` admitted nobody. |
| [`require_operator_auth`](#require_operator_auth) | function | Middleware that admits operator sessions or Bearer tokens; impersonation is forbidden except ending it. |
| [`require_operator_or_owner_auth`](#require_operator_or_owner_auth) | function | Operator token/session **or** an Owner portal session. |
| [`require_operator_or_node_owner_auth`](#require_operator_or_node_owner_auth) | function | Operator token/session **or** a portal user who may administer the nodes they own. Puts a `NodeAdminCaller` in the request extensions; handlers scope what they read and write by it. Impersonating a user acts as that user. A Member who owns no node is refused. |
| [`require_operator_or_user_auth`](#require_operator_or_user_auth) | function | Operator token/session **or** any signed-in portal user with a user account. Puts a `UserCaller` (and the same caller as a `ScanRequester`, for the scan and acquire planners) in the request extensions; handlers pass it to the library, which decides from the stored role what the user may do. Impersonating a user acts as that user. |
| [`resolve_user_caller`](#resolve_user_caller) | function | The `UserCaller` `headers` authenticate for `path`, exactly as `require_operator_or_user_auth` admits it. Long-lived connections (the SPA's `/api/live` socket) call it again while they stay open, so a signed-out or revoked session loses the socket. |
| [`require_operator_or_administrator_auth`](#require_operator_or_administrator_auth) | function | Operator token/session **or** an active Administrator user portal session. |
| [`require_operator_or_portal_auth`](#require_operator_or_portal_auth) | function | Allow operator sessions **or** portal sessions (Discover / read-only library). |
| [`discover_subject`](#discover_subject) | function | The Discover subject a caller's preferences key names. |
| [`prefs_subject_for_caller`](#prefs_subject_for_caller) | function | Subject key + optional portal identity id for the caller's preferences row. |
| [`SESSION_COOKIE`](#session_cookie) | constant | HttpOnly cookie name for the operator session id (hashed before persist). |
| [`PORTAL_SESSION_COOKIE`](#portal_session_cookie) | constant | HttpOnly cookie name for the portal session id (hashed before persist). |

## Re-exports

- [`bookclerk_config::peer_is_trusted`](../bookclerk_config/README.md#peer_is_trusted)

## Structs

### ClientAttempt

```rust
pub struct ClientAttempt {
    /* private fields */
}
```

An attempt [`OperatorAuthState::begin_login_attempt`](#operatorauthstatebegin_login_attempt) let through. It is
already counted as a failure: withdraw it, or leave it counted.

#### ClientAttempt::lockout

```rust
pub const fn lockout(&self) -> Option<Duration>
```

The lockout this attempt starts unless it is withdrawn; `None` below
the cap.

Implements: `Debug`

### OperatorAuthState

```rust
pub struct OperatorAuthState {
    pub token: String,
    pub session_ttl: Duration,
    pub enabled: bool,
    /* private fields */
}
```

In-memory operator token, session TTL, and login throttle for the daemon.

**Fields**

- `token`: Current operator token compared in constant time; mismatch fails closed.
- `session_ttl`: Lifetime of a newly issued operator session cookie (at least one hour).
- `enabled`: When false, operator auth is skipped and handlers treat the caller as operator.

#### OperatorAuthState::new

```rust
pub fn new(
    token: String,
    session_ttl_hours: u64,
    enabled: bool,
    login_max_failures: u32,
    login_lockout_secs: u64,
) -> Self
```

Builds throttle and session settings from config, clamping TTL and lockout to safe minima.

#### OperatorAuthState::install_token_grace_from

```rust
pub fn install_token_grace_from(&mut self, previous: &Self, grace: Duration)
```

Accept `previous`'s token (and any still-valid grace token) for `OPERATOR_TOKEN_GRACE`.

#### OperatorAuthState::take_session_state_from

```rust
pub fn take_session_state_from(&mut self, previous: &Self)
```

Shares `previous`'s sign-in throttle, so a reload keeps its counts.

Operator sessions live in SQLite (`operator_sessions`) and do not need
to be carried over.

#### OperatorAuthState::token_matches

```rust
pub fn token_matches(&self, candidate: &str) -> bool
```

Constant-time compare against the current token or a still-valid grace token.

#### OperatorAuthState::login_throttle_check

```rust
pub async fn login_throttle_check(&self, client_key: &str) -> Option<Duration>
```

`None` = allowed; `Some(retry_after)` = locked out.

#### OperatorAuthState::record_login_failure

```rust
pub async fn record_login_failure(&self, client_key: &str) -> Option<Duration>
```

Increments the client's failure count and returns lockout remaining when the cap is hit.

#### OperatorAuthState::begin_login_attempt

```rust
pub async fn begin_login_attempt(&self, key: &str) -> Result<ClientAttempt, Duration>
```

Counts an attempt as a failure before it is verified, so attempts
made at once cannot all pass the cap. Withdraw it
([`Self::withdraw_login_attempt`](#operatorauthstatewithdraw_login_attempt)) when it turns out right.

##### Arguments

* `key` - The throttle bucket.

##### Returns

The counted attempt.

##### Errors

Returns the time left while the bucket is locked; the attempt is not
counted then and must not be verified.

#### OperatorAuthState::withdraw_login_attempt

```rust
pub async fn withdraw_login_attempt(&self, attempt: &ClientAttempt)
```

Takes back one attempt counted by [`Self::begin_login_attempt`](#operatorauthstatebegin_login_attempt); the
bucket's other failures stay. Does nothing once the count it was in is
over.

#### OperatorAuthState::begin_account_attempt

```rust
pub async fn begin_account_attempt(
    &self,
    library: &LibraryStore,
    account: SignInAccount<'_>,
    step: SignInStep,
    client: &str,
) -> Result<AccountAttempt, AccountRefusal>
```

Counts an attempt to sign in to `account` as a miss before it is
verified. It adds to the account's count for `step`, whichever client
and host it comes from; see [`crate::account_throttle`](account_throttle.md).

##### Arguments

* `library` - The library that keeps the count.
* `account` - The account the attempt names.
* `step` - The step of signing in it is for.
* `client` - The client's throttle key.

##### Returns

The counted attempt, to settle once it is verified.

##### Errors

Returns the time left while the account is locked, or that the
library could not count the attempt; it must not be verified then.

#### OperatorAuthState::account_attempt_succeeded

```rust
pub async fn account_attempt_succeeded(
    &self,
    library: &LibraryStore,
    attempt: &AccountAttempt,
)
```

Clears the count `attempt` went to, once what it presented was right.

#### OperatorAuthState::withdraw_account_attempt

```rust
pub async fn withdraw_account_attempt(
    &self,
    library: &LibraryStore,
    attempt: &AccountAttempt,
)
```

Takes back `attempt`, which a fault kept from being verified.

#### OperatorAuthState::remember_sign_in_client

```rust
pub async fn remember_sign_in_client(
    &self,
    library: &LibraryStore,
    account: SignInAccount<'_>,
    client: &str,
)
```

Remembers that `client` completed a sign-in to `account`, so that
strangers' misses do not lock it out of that account.

#### OperatorAuthState::use_confirming_code_step

```rust
pub async fn use_confirming_code_step(
    &self,
    library: &LibraryStore,
    client_key: &str,
    user_id: i64,
    step: u64,
) -> Result<bool>
```

Uses up the authenticator code of a confirmation counted under
`client_key`; a new code also clears that count. Both happen even when
the caller gives up on it.

##### Arguments

* `library` - The library that remembers used codes.
* `client_key` - The throttle bucket of the confirmation.
* `user_id` - The user whose code it is.
* `step` - The code's time step.

##### Returns

Whether the code was new.

##### Errors

Returns an error when the library could not tell; the code confirms
nothing then.

#### OperatorAuthState::clear_recheck_lockout

```rust
pub async fn clear_recheck_lockout(&self, user_id: i64)
```

Lifts the lockout for password re-checks, which this host keeps in
memory, of a user whose password was just set. The write that set it
also ended the account's sign-in and password-reset lockouts.

#### OperatorAuthState::clear_login_failures

```rust
pub async fn clear_login_failures(&self, client_key: &str)
```

Drops the client's throttle bucket after a successful login.

Implements: `Debug`

### AuthMeUser

```rust
pub struct AuthMeUser {
    pub id: i64,
    pub role: String,
    pub display_name: Option<String>,
    pub email: Option<String>,
    pub has_password: bool,
    pub email_verified: bool,
    pub email_problem: Option<String>,
    pub has_avatar: bool,
    pub avatar_source: String,
    pub gravatar_hash: Option<String>,
    pub sso_pictures: Vec<AuthSsoPicture>,
}
```

First-party user snapshot attached to `/me` when a `users` row is linked.

**Fields**

- `id`: First-party `users.id`.
- `role`: Role string (`owner`, `administrator`, `member`).
- `display_name`: Optional human-readable name from the user row.
- `email`: Optional email; omitted from JSON when unset.
- `has_password`: True when a local password hash is stored (invite users may be false).
- `email_verified`: True when the email address was proven by a link mailed to it.
- `email_problem`: What the mail service reported about the address, by the newest
  account mail to it: `bounced` (it takes no mail) or `complaint` (the
  mail was marked as spam); omitted from JSON when nothing was.
- `has_avatar`: True when a JPEG avatar is stored under `files_dir/avatars/{id}.*`.
- `avatar_source`: Selected picture source (`auto`, `monogram`, `gravatar`, `upload`, `sso:{id}`).
- `gravatar_hash`: SHA-256 hex of the contact email for Gravatar, when an email is set.
- `sso_pictures`: IdP-supplied pictures the user can pick.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### AuthSsoPicture

```rust
pub struct AuthSsoPicture {
    pub identity_id: i64,
    pub provider: String,
    pub picture_url: String,
    pub picture_path: Option<String>,
    pub last_used_at: Option<String>,
}
```

HTTPS picture from a linked identity provider.

**Fields**

- `identity_id`: `portal_identities.id`.
- `provider`: Identity-broker id (`oidc:google`, …).
- `picture_url`: HTTPS URL to display.
- `picture_path`: Same-origin 128 px copy of `picture_url` for the web app to show,
  when this node can sign it.
- `last_used_at`: RFC 3339 last portal-session activity for this identity, when any.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### PortalMeInfo

```rust
pub struct PortalMeInfo {
    pub identity_id: i64,
    pub provider: String,
    pub external_user_id: String,
    pub label: Option<String>,
}
```

Portal identity fields exposed on `/me` for SSO / local-portal callers.

**Fields**

- `identity_id`: `portal_identities.id` for this session.
- `provider`: Identity-broker id (`local`, OIDC provider name, …).
- `external_user_id`: Provider-stable subject / external user id.
- `label`: Optional operator-facing label for the identity.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

## Enums

### NodeAdminCaller

```rust
pub enum NodeAdminCaller {
    Operator,
    NodeOwner { user_id: i64 },
}
```

Who is calling a node-administration route.

**Variants**

- `Operator`: Operator token or session, or auth disabled: every node.
- `NodeOwner`: A portal user who owns nodes, or whose role (Administrator, Owner)
  reaches node administration. Sees and edits only owned nodes.
  - `user_id`: Calling user.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### UserCaller

```rust
pub enum UserCaller {
    Operator,
    User { user_id: i64 },
}
```

Who is calling a route that acts for a user (branch enrollment links).

**Variants**

- `Operator`: Operator token or session, or auth disabled.
- `User`: A signed-in portal user (or the user an operator impersonates). The
  library reads the user's role and status before acting.
  - `user_id`: Calling user.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### UserCallerRefusal

```rust
pub enum UserCallerRefusal {
    Status(StatusCode),
    Response(Response),
}
```

Why [`resolve_user_caller`](#resolve_user_caller) admitted nobody.

**Variants**

- `Status`: Answer with this status (401 signed out, 403 no user account).
- `Response`: Answer with this response (a pending second-factor enrollment, or a
  session that could not be checked).

## Functions

### require_operator_auth

```rust
pub async fn require_operator_auth(
    __arg0: State<Arc<AppState>>,
    req: Request,
    next: Next,
) -> Result<Response, CallerRefusal>
```

Middleware that admits operator sessions or Bearer tokens; impersonation is forbidden except ending it.

#### Errors

Returns the refusal status (`401`, or `403` where the caller is known
but not allowed) when the request is not admitted, and
`CallerRefusal::SessionCheckUnavailable` when the library could not
say who is calling.

### require_operator_or_owner_auth

```rust
pub async fn require_operator_or_owner_auth(
    __arg0: State<Arc<AppState>>,
    req: Request,
    next: Next,
) -> Result<Response, CallerRefusal>
```

Operator token/session **or** an Owner portal session.

Used for reading the sign-in settings (`[auth.oidc]`, OIDC clients, the
second-factor policy), which Owners may see without elevating; changing
them needs the operator. Administrators can't see them.
Impersonating an Owner is treated as that Owner; impersonating anyone else
is refused.

#### Errors

Returns the refusal status (`401`, or `403` where the caller is known
but not allowed) when the request is not admitted, and
`CallerRefusal::SessionCheckUnavailable` when the library could not
say who is calling.

### require_operator_or_node_owner_auth

```rust
pub async fn require_operator_or_node_owner_auth(
    __arg0: State<Arc<AppState>>,
    req: Request,
    next: Next,
) -> Result<Response, CallerRefusal>
```

Operator token/session **or** a portal user who may administer the nodes
they own. Puts a [`NodeAdminCaller`](#nodeadmincaller) in the request extensions; handlers
scope what they read and write by it. Impersonating a user acts as that
user. A Member who owns no node is refused.

#### Errors

Returns the refusal status (`401`, or `403` where the caller is known
but not allowed) when the request is not admitted, and
`CallerRefusal::SessionCheckUnavailable` when the library could not
say who is calling.

### require_operator_or_user_auth

```rust
pub async fn require_operator_or_user_auth(
    __arg0: State<Arc<AppState>>,
    req: Request,
    next: Next,
) -> Result<Response, CallerRefusal>
```

Operator token/session **or** any signed-in portal user with a user
account. Puts a [`UserCaller`](#usercaller) (and the same caller as a
[`ScanRequester`](../bookclerk_control_plane/README.md#scanrequester), for the scan and acquire planners) in the request
extensions; handlers pass it to the library, which decides from the
stored role what the user may do.
Impersonating a user acts as that user.

#### Errors

Returns the refusal status (`401`, or `403` where the caller is known
but not allowed) when the request is not admitted, and
`CallerRefusal::SessionCheckUnavailable` when the library could not
say who is calling.

### resolve_user_caller

```rust
pub async fn resolve_user_caller(
    state: &AppState,
    headers: &HeaderMap,
    path: &str,
) -> Result<UserCaller, UserCallerRefusal>
```

The [`UserCaller`](#usercaller) `headers` authenticate for `path`, exactly as
[`require_operator_or_user_auth`](#require_operator_or_user_auth) admits it. Long-lived connections
(the SPA's `/api/live` socket) call it again while they stay open, so
a signed-out or revoked session loses the socket.

#### Errors

Returns the refusal the middleware would answer with.

### require_operator_or_administrator_auth

```rust
pub async fn require_operator_or_administrator_auth(
    __arg0: State<Arc<AppState>>,
    req: Request,
    next: Next,
) -> Result<Response, CallerRefusal>
```

Operator token/session **or** an active Administrator user portal session.

Used for jobs, status and the legacy `/scan` / `/acquire` aliases
(`/api/library/scan` and `/api/library/acquire` admit any user and
leave the scoping to the planner). Full control-plane settings stay on
[`require_operator_auth`](#require_operator_auth) until Phase 2 elevation. Records who asked as a
[`ScanRequester`](../bookclerk_control_plane/README.md#scanrequester) request extension for the scan planner; a handler that
finds none refuses.

#### Errors

Returns the refusal status (`401`, or `403` where the caller is known
but not allowed) when the request is not admitted, and
`CallerRefusal::SessionCheckUnavailable` when the library could not
say who is calling.

### require_operator_or_portal_auth

```rust
pub async fn require_operator_or_portal_auth(
    __arg0: State<Arc<AppState>>,
    req: Request,
    next: Next,
) -> Result<Response, CallerRefusal>
```

Allow operator sessions **or** portal sessions (Discover / read-only library).

#### Errors

Returns the refusal status (`401`, or `403` where the caller is known
but not allowed) when the request is not admitted, and
`CallerRefusal::SessionCheckUnavailable` when the library could not
say who is calling.

### discover_subject

```rust
pub fn discover_subject(subject_key: &str) -> Result<DiscoverSubject, CallerRefusal>
```

The Discover subject a caller's preferences key names.

A key that names no subject is refused, never read as the operator's:
the operator's taste and shelves are the whole library's, which a
patron may not see.

#### Errors

`CallerRefusal::Status` 403 for a key that is no subject's.

### prefs_subject_for_caller

```rust
pub async fn prefs_subject_for_caller(
    state: &AppState,
    headers: &HeaderMap,
) -> Result<(String, Option<i64>), CallerRefusal>
```

Subject key + optional portal identity id for the caller's preferences row.

Portal callers must resolve to their own prefs key. If the portal-identity
lookup times out or fails after portal auth, this returns an error instead of
falling back to `OPERATOR_PREFS_KEY`.

#### Errors

`CallerRefusal::Status` 401 when the portal session is gone, and
`CallerRefusal::SessionCheckUnavailable` when it could not be checked.

## Constants

### SESSION_COOKIE

```rust
pub const SESSION_COOKIE: &str = bookclerk_config::OPERATOR_SESSION_COOKIE;
```

HttpOnly cookie name for the operator session id (hashed before persist).

### PORTAL_SESSION_COOKIE

```rust
pub const PORTAL_SESSION_COOKIE: &str = bookclerk_config::PORTAL_SESSION_COOKIE;
```

HttpOnly cookie name for the portal session id (hashed before persist).
