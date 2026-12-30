# bookclerkd_auth::auth

Operator and portal session authentication for the daemon HTTP API.

| Item | Kind | Summary |
| --- | --- | --- |
| [`LoginRequest`](#loginrequest) | struct | JSON body for `POST /api/auth/login` (operator token). |
| [`AuthMeResponse`](#authmeresponse) | struct | JSON body for `GET /api/auth/me`. |
| [`AuthSecondFactor`](#authsecondfactor) | struct | Host MFA policy plus whether this user has TOTP and/or passkeys. |
| [`AuthMeImpersonating`](#authmeimpersonating) | struct | Target user shown while an operator session is impersonating. |
| [`SigninMethods`](#signinmethods) | struct | JSON body for `GET /api/auth/signin`: the ways this library lets people sign in. |
| [`SigninOidcProvider`](#signinoidcprovider) | struct | One OIDC identity provider offered on the sign-in page. |
| [`SigninIntegration`](#signinintegration) | struct | One integration that signs people in with its own credentials. |
| [`Elevated`](#elevated) | struct | JSON body after a successful Owner elevation. |
| [`PortalSessionIssued`](#portalsessionissued) | struct | JSON body after a portal session was minted for a first-party user. |
| [`ImpersonationStarted`](#impersonationstarted) | struct | JSON body after an operator session started impersonating a user. |
| [`OwnerBootstrapped`](#ownerbootstrapped) | struct | JSON body after the first Owner was created. |
| [`PasswordSet`](#passwordset) | struct | JSON body after a password was set. |
| [`SessionsResponse`](#sessionsresponse) | struct | JSON body for `GET /api/auth/sessions`. |
| [`OperatorSessionView`](#operatorsessionview) | struct | An operator session as listed by `GET /api/auth/sessions`. |
| [`PortalSessionView`](#portalsessionview) | struct | A portal (user) session as listed by `GET /api/auth/sessions`. |
| [`ElevateRequest`](#elevaterequest) | struct | JSON body for Owner password re-auth before issuing an elevated operator cookie. |
| [`ImpersonateRequest`](#impersonaterequest) | struct | JSON body naming the first-party user to impersonate. |
| [`PatchUserRequest`](#patchuserrequest) | struct | Partial profile, role, or status patch for a first-party user. |
| [`BootstrapRequest`](#bootstraprequest) | struct | Operator-only body for creating the first Owner when none exist. |
| [`CreateUserRequest`](#createuserrequest) | struct | Provisioner body for creating a user and optional invite ticket. |
| [`PasswordLoginRequest`](#passwordloginrequest) | struct | JSON body for local password login (login name or email plus password). |
| [`SetPasswordRequest`](#setpasswordrequest) | struct | JSON body for setting a password (self or provisioner target). |
| [`UserSummary`](#usersummary) | struct | A first-party user as the Users routes return one: profile, role and status, never the password hash. |
| [`UserIdentitySummary`](#useridentitysummary) | struct | An external sign-in identity linked to a user. |
| [`UserSsoPictureSummary`](#userssopicturesummary) | struct | A profile picture an identity provider supplied for a user. |
| [`UserListEntry`](#userlistentry) | struct | One user in the list `GET /api/users` returns: the summary plus presence, avatar and connection details for administration. |
| [`UserListResponse`](#userlistresponse) | struct | Body of `GET /api/users`. |
| [`UserChangeResponse`](#userchangeresponse) | struct | Body of a user change that succeeded: the user as stored afterwards. |
| [`UserChangeConflict`](#userchangeconflict) | struct | Body of a `409 Conflict` from a user change that would leave the library without an owner or administrator. |
| [`UserChangeInvalid`](#userchangeinvalid) | struct | Body of a `400 Bad Request` from a user change with an invalid email. |
| [`UserCreatedResponse`](#usercreatedresponse) | struct | Body of `POST /api/users`: the new user and, when one was asked for, the invite that lets them claim it. |
| [`UserClaimTicketResponse`](#userclaimticketresponse) | struct | Body of `POST /api/users/{id}/claim-ticket`. |
| [`UserPasswordResetResponse`](#userpasswordresetresponse) | struct | Body of `POST /api/users/{id}/reset-password`. |
| [`UserDeletedResponse`](#userdeletedresponse) | struct | Body of `DELETE /api/users/{id}`. |
| [`PasswordLoginOutcome`](#passwordloginoutcome) | enum | JSON body of a successful `POST /api/auth/password`. |
| [`SessionView`](#sessionview) | enum | One session in the caller's list, told apart by `kind`: an operator session or a portal (user) session. |
| [`login`](#login) | function | Validates the operator token (throttled, constant-time) and issues a hashed session cookie. |
| [`signin_methods`](#signin_methods) | function | Public sign-in picker: operator-token availability, SSO IdPs, integration logins. |
| [`tray_handoff_prepare`](#tray_handoff_prepare) | function | Mint a single-use tray Open Bookclerk ticket (Bearer, direct loopback only). |
| [`tray_handoff`](#tray_handoff) | function | Consume the pending tray ticket and set a localhost operator session cookie. |
| [`own_browser_sign_in`](#own_browser_sign_in) | function | Makes the code the daemon's own tray opens a browser with. |
| [`logout`](#logout) | function | Revokes hashed operator and portal sessions and clears both cookies. |
| [`me`](#me) | function | Resolves the caller and returns `/me` JSON; unauthenticated callers get 401. |
| [`elevate`](#elevate) | function | Owner portal session + password re-auth → short-lived elevated operator cookie. |
| [`elevate_end`](#elevate_end) | function | End elevation by revoking the elevated operator session cookie. |
| [`impersonate`](#impersonate) | function | Operator (or elevated) session starts impersonating a User. |
| [`impersonate_end`](#impersonate_end) | function | Clear impersonation on the current operator session. |
| [`list_users`](#list_users) | function | List first-party users (operator or administrator provisioner). |
| [`patch_user`](#patch_user) | function | Patch role/status/display/login/email for a first-party user (provisioner). |
| [`create_user_claim_ticket`](#create_user_claim_ticket) | function | Mint a fresh local claim ticket for an active first-party user. |
| [`post_user_invite_email`](#post_user_invite_email) | function | Mails a user a new invite through account mail. The invite's ticket is minted when the mail is sent and voids the user's other unredeemed tickets, so only the newest invite works. |
| [`reset_user_password`](#reset_user_password) | function | Invalidate a user's password, revoke sessions, and mint a claim ticket for reset. |
| [`delete_user`](#delete_user) | function | Delete a user and their personal data (wishlist / links / sessions); keep acquired books. |
| [`bootstrap`](#bootstrap) | function | Operator-only bootstrap of the first Owner when none exist. |
| [`create_user`](#create_user) | function | Owner/admin or operator creates a user and optional invite magic link. |
| [`password_login`](#password_login) | function | Local password login → portal session cookie, or a TOTP challenge when enabled. |
| [`set_password`](#set_password) | function | Set password for self (portal) or target user (operator/admin); revokes sessions. |
| [`list_sessions`](#list_sessions) | function | List sessions for the current principal only (not every operator session). |
| [`revoke_session`](#revoke_session) | function | Revoke a session by id. Operators may revoke any operator session, or one of the person they act as; portal users may only revoke their own. |
| [`normalize_default_view`](#normalize_default_view) | function | Maps a prefs string onto a known SPA view; unknown values become `discover`. |
| [`ELEVATION_TTL`](#elevation_ttl) | constant | Elevated Administrator→Operator session lifetime. |
| [`OPERATOR_TOKEN_GRACE`](#operator_token_grace) | constant | How long a previous operator token remains valid after rotate/reload. |

## Re-exports

- [`bookclerkd_core::auth::*`](../bookclerkd_core/auth.md)

## Structs

### LoginRequest

```rust
pub struct LoginRequest {
    pub token: String,
}
```

JSON body for `POST /api/auth/login` (operator token).

**Fields**

- `token`: Operator token from the client; compared in constant time and never persisted.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### AuthMeResponse

```rust
pub struct AuthMeResponse {
    pub authenticated: bool,
    pub role: Option<String>,
    pub default_view: String,
    pub can_acquire: bool,
    pub elevated: bool,
    pub administers_nodes: bool,
    pub impersonating: Option<AuthMeImpersonating>,
    pub portal: Option<PortalMeInfo>,
    pub user: Option<AuthMeUser>,
    pub second_factor: Option<AuthSecondFactor>,
    pub see_prices: bool,
    pub acquires_books: bool,
    pub plays_books: bool,
}
```

JSON body for `GET /api/auth/me`.

**Fields**

- `authenticated`: Whether the request resolved to an operator, portal, or impersonated session.
- `role`: `operator`, `owner`, `administrator`, or `member` (legacy clients may
  still send `portal`).
- `default_view`: Configured post-auth landing view (`discover` / `library` / `accounts` /
  `wishlist`).
  Loaded from per-user DB preferences (not config.toml).
- `can_acquire`: Whether this session may acquire / scan / manage jobs.
  True for operator and administrator.
- `elevated`: True when this operator session was created via Owner elevate.
- `administers_nodes`: Whether this session reaches the node administration routes and the
  library Status page: the operator, an Owner or Administrator, or a
  Member who owns at least one node (a branch they linked).
- `impersonating`: Present when the operator is impersonating a User.
- `portal`: Linked portal identity when the caller is a portal (or impersonated) user.
- `user`: First-party user when the session is linked to a `users` row.
- `second_factor`: Password-login second-factor policy and this user's enrollment.
- `see_prices`: Whether the caller's "See prices and store links" member control
  allows prices and store links. The library already drops them from
  its answers when it does not; the app uses this to show no store
  links of its own either. Always true for the operator.
- `acquires_books`: Whether the library has a storage destination to acquire books to, on
  any node. False says no book can be acquired here by anybody, so the
  app offers it to nobody; `can_acquire` says whether this caller may.
- `plays_books`: Whether this node has a storage destination, so it can hold books to
  play. False says nothing plays from here, in the app or in a player
  app.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### AuthSecondFactor

```rust
pub struct AuthSecondFactor {
    pub required: bool,
    pub totp: bool,
    pub passkey_count: u64,
    pub enrolled: bool,
}
```

Host MFA policy plus whether this user has TOTP and/or passkeys.

**Fields**

- `required`: `daemon.auth.require_second_factor`.
- `totp`: Confirmed authenticator-app TOTP.
- `passkey_count`: Number of registered passkeys.
- `enrolled`: True when TOTP is enabled or at least one passkey exists.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### AuthMeImpersonating

```rust
pub struct AuthMeImpersonating {
    pub user_id: i64,
    pub display_name: Option<String>,
    pub expires_in_secs: u64,
}
```

Target user shown while an operator session is impersonating.

**Fields**

- `user_id`: First-party `users.id` being impersonated.
- `display_name`: Display name of the impersonated user when the row exists.
- `expires_in_secs`: Seconds until the operator session behind the impersonation ends, and
  the impersonation with it. The browser is then signed out.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### SigninMethods

```rust
pub struct SigninMethods {
    pub operator_token: bool,
    pub oidc: Vec<SigninOidcProvider>,
    pub integrations: Vec<SigninIntegration>,
    pub require_second_factor: bool,
}
```

JSON body for `GET /api/auth/signin`: the ways this library lets people sign in.

**Fields**

- `operator_token`: Whether the operator token may be entered in the SPA (only before an Owner exists).
- `oidc`: Enabled OIDC identity providers, in configuration order.
- `integrations`: Integrations that accept their own credentials at sign-in.
- `require_second_factor`: Whether `daemon.auth.require_second_factor` is on, so clients can explain the enrollment step.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### SigninOidcProvider

```rust
pub struct SigninOidcProvider {
    pub id: String,
    pub name: String,
    pub preset: Option<String>,
    pub can_step_up: bool,
}
```

One OIDC identity provider offered on the sign-in page.

**Fields**

- `id`: Provider id from `[auth.oidc.providers]`, used in `/api/auth/oidc/{id}/start`.
- `name`: Button label.
- `preset`: Known social preset the client may style (`google`, `github`, …), when the provider matches one.
- `can_step_up`: Whether an Owner can confirm operator access through it: only a provider that says when the person signed in can.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### SigninIntegration

```rust
pub struct SigninIntegration {
    pub id: String,
    pub name: String,
}
```

One integration that signs people in with its own credentials.

**Fields**

- `id`: Integration id, used in `/api/integrations/{id}/login`.
- `name`: Button label.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### Elevated

```rust
pub struct Elevated {
    pub ok: bool,
    pub elevated: bool,
    pub expires_in_secs: u64,
}
```

JSON body after a successful Owner elevation.

**Fields**

- `ok`: Always `true` on this success path.
- `elevated`: Always `true`: the cookie the response sets is an elevated operator session.
- `expires_in_secs`: Seconds until the elevated session expires.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### PortalSessionIssued

```rust
pub struct PortalSessionIssued {
    pub ok: bool,
    pub role: String,
}
```

JSON body after a portal session was minted for a first-party user.

**Fields**

- `ok`: Always `true` on this success path.
- `role`: The user's role (`owner`, `administrator`, or `member`).

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### ImpersonationStarted

```rust
pub struct ImpersonationStarted {
    pub ok: bool,
    pub impersonating: AuthMeImpersonating,
}
```

JSON body after an operator session started impersonating a user.

**Fields**

- `ok`: Always `true` on this success path.
- `impersonating`: The user the session now acts as.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### OwnerBootstrapped

```rust
pub struct OwnerBootstrapped {
    pub ok: bool,
    pub user_id: i64,
    pub claim_ticket: String,
    pub invite_url: String,
    pub login_name: Option<String>,
    pub has_password: bool,
}
```

JSON body after the first Owner was created.

**Fields**

- `ok`: Always `true` on this success path.
- `user_id`: `users.id` of the new Owner.
- `claim_ticket`: Single-use claim ticket that signs the Owner in once (valid for seven days).
- `invite_url`: Invite link carrying the ticket, for the browser.
- `login_name`: Login name the Owner signs in with, when one was given.
- `has_password`: Whether a password was set, so password sign-in works right away.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### PasswordSet

```rust
pub struct PasswordSet {
    pub ok: bool,
    pub revoked_sessions: u64,
}
```

JSON body after a password was set.

**Fields**

- `ok`: Always `true` on this success path.
- `revoked_sessions`: Portal sessions of that user revoked by the change (the caller signs in again).

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### SessionsResponse

```rust
pub struct SessionsResponse {
    pub sessions: Vec<SessionView>,
}
```

JSON body for `GET /api/auth/sessions`.

**Fields**

- `sessions`: The caller's sessions, newest first; empty for a Bearer-only caller, who has no session rows.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### OperatorSessionView

```rust
pub struct OperatorSessionView {
    pub id: i64,
    pub created_at: String,
    pub last_used_at: Option<String>,
    pub expires_at: String,
    pub elevated: bool,
    pub impersonating_user_id: Option<i64>,
    pub is_current: bool,
    pub client_label: Option<String>,
    pub device_type: Option<String>,
    pub user_agent: Option<String>,
}
```

An operator session as listed by `GET /api/auth/sessions`.

**Fields**

- `id`: Session id, for `DELETE /api/auth/sessions/{id}`.
- `created_at`: RFC 3339 time the session was created.
- `last_used_at`: RFC 3339 time of the last authenticated use, when any.
- `expires_at`: RFC 3339 expiry.
- `elevated`: Whether an Owner elevated into this session (rather than the operator token).
- `impersonating_user_id`: User the session is impersonating, when it is. Never set on the
  session making the request: while that session impersonates, the
  list shows the target's portal sessions instead.
- `is_current`: Whether this is the session making the request.
- `client_label`: Best-effort OS or client label from the User-Agent.
- `device_type`: Best-effort device class (`desktop`, `mobile`, `tablet`, `api`).
- `user_agent`: Raw User-Agent captured when the session was created.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### PortalSessionView

```rust
pub struct PortalSessionView {
    pub id: i64,
    pub created_at: String,
    pub expires_at: String,
    pub last_used_at: Option<String>,
    pub is_current: bool,
    pub client_label: Option<String>,
    pub device_type: Option<String>,
    pub user_agent: Option<String>,
    pub channel: PortalSessionKind,
}
```

A portal (user) session as listed by `GET /api/auth/sessions`.

**Fields**

- `id`: Session id, for `DELETE /api/auth/sessions/{id}`.
- `created_at`: RFC 3339 time the session was created.
- `expires_at`: RFC 3339 expiry.
- `last_used_at`: RFC 3339 time of the last authenticated use, when any.
- `is_current`: Whether this is the session making the request.
- `client_label`: Best-effort OS or client label from the User-Agent.
- `device_type`: Best-effort device class (`desktop`, `mobile`, `tablet`, `api`).
- `user_agent`: Raw User-Agent captured when the session was created.
- `channel`: How the session is used: `browser` for a browser session, `clerk`
  for a library card, whose `client_label` is the name the clerk gave
  itself, `player` for a player app's card (`/player`), whose
  `client_label` is the player password's label or the app's name,
  `person_sync` for a branch's link to the user's account here, which
  only keeps the user's own state in step and whose `client_label`
  is the branch's name.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### ElevateRequest

```rust
pub struct ElevateRequest {
    pub password: String,
}
```

JSON body for Owner password re-auth before issuing an elevated operator cookie.

**Fields**

- `password`: Owner account password (re-authentication).

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### ImpersonateRequest

```rust
pub struct ImpersonateRequest {
    pub user_id: i64,
}
```

JSON body naming the first-party user to impersonate.

**Fields**

- `user_id`: Target `users.id` to impersonate.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### PatchUserRequest

```rust
pub struct PatchUserRequest {
    pub role: Option<String>,
    pub status: Option<String>,
    pub display_name: Option<String>,
    pub login_name: Option<String>,
    pub email: Option<String>,
}
```

Partial profile, role, or status patch for a first-party user.

**Fields**

- `role`: Replacement role (`owner` / `administrator` / `member`) when present.
- `status`: Replacement status (`active` / `disabled`) when present.
- `display_name`: Replacement display name when present.
- `login_name`: Replacement local login name when present.
- `email`: Replacement email when present.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### BootstrapRequest

```rust
pub struct BootstrapRequest {
    pub display_name: Option<String>,
    pub login_name: Option<String>,
    pub email: Option<String>,
    pub password: Option<String>,
}
```

Operator-only body for creating the first Owner when none exist.

**Fields**

- `display_name`: Optional display name; falls back to login or email.
- `login_name`: Optional local login name.
- `email`: Optional email.
- `password`: Optional password (at least 8 characters), used exactly as sent; hashed before persist and never stored in plaintext.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### CreateUserRequest

```rust
pub struct CreateUserRequest {
    pub role: Option<String>,
    pub display_name: Option<String>,
    pub login_name: Option<String>,
    pub email: Option<String>,
    pub password: Option<String>,
    pub mint_invite: bool,
}
```

Provisioner body for creating a user and optional invite ticket.

**Fields**

- `role`: Role to assign when permitted (`member` when omitted).
- `display_name`: Optional display name for the new user.
- `login_name`: Optional local login name for the new user.
- `email`: Optional email for the new user.
- `password`: Optional password (at least 8 characters), used exactly as sent; hashed before persist. Empty or omitted leaves the user passwordless.
- `mint_invite`: When true (default), also invite the user: by mail when account mail
  is ready and an email is given, otherwise as a claim ticket and link
  in the answer.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### PasswordLoginRequest

```rust
pub struct PasswordLoginRequest {
    pub login: String,
    pub password: String,
}
```

JSON body for local password login (login name or email plus password).

**Fields**

- `login`: Login name or email.
- `password`: Password verified against the stored hash; mismatch fails closed and counts toward lockout.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### SetPasswordRequest

```rust
pub struct SetPasswordRequest {
    pub password: String,
    pub current_password: Option<String>,
    pub user_id: Option<i64>,
}
```

JSON body for setting a password (self or provisioner target).

**Fields**

- `password`: New password, used exactly as sent: at least 8 characters and at most 1024 bytes, not blank. Hashed before persist.
- `current_password`: Required when the caller already has a password (not first-time invite setup).
- `user_id`: Target `users.id` when a provisioner sets another user's password.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### UserSummary

```rust
pub struct UserSummary {
    pub id: i64,
    pub role: UserRole,
    pub status: UserStatus,
    pub display_name: Option<String>,
    pub login_name: Option<String>,
    pub email: Option<String>,
    pub has_password: bool,
    pub email_verified: bool,
}
```

A first-party user as the Users routes return one: profile, role and
status, never the password hash.

**Fields**

- `id`: Surrogate primary key assigned by the database.
- `role`: First-party role.
- `status`: Whether the account may sign in.
- `display_name`: Human-readable name shown in the UI, when set.
- `login_name`: Local username for password login, when set.
- `email`: Contact email, when set.
- `has_password`: Whether a local password is stored for the user.
- `email_verified`: Whether the email address was proven by a link mailed to it.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### UserIdentitySummary

```rust
pub struct UserIdentitySummary {
    pub provider: String,
    pub external_user_id: String,
    pub label: Option<String>,
}
```

An external sign-in identity linked to a user.

**Fields**

- `provider`: Identity-broker id (`oidc:google`, `oidc:github`, …).
- `external_user_id`: The user's id at the provider.
- `label`: Operator-facing label for the identity, when one was set.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### UserSsoPictureSummary

```rust
pub struct UserSsoPictureSummary {
    pub identity_id: i64,
    pub provider: String,
    pub picture_url: String,
    pub picture_path: Option<String>,
    pub last_used_at: Option<String>,
}
```

A profile picture an identity provider supplied for a user.

**Fields**

- `identity_id`: The linked identity the picture came from.
- `provider`: Identity-broker id (`oidc:google`, `oidc:github`, …).
- `picture_url`: HTTPS URL of the picture at the provider or its CDN.
- `picture_path`: Same-origin 128 px copy of `picture_url` for the web app to show,
  when this node can sign it.
- `last_used_at`: RFC 3339 time the identity last signed in, when it has.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### UserListEntry

```rust
pub struct UserListEntry {
    pub summary: UserSummary,
    pub email_problem: Option<String>,
    pub online: bool,
    pub last_active_at: Option<String>,
    pub last_seen_at: Option<String>,
    pub has_avatar: bool,
    pub avatar_source: String,
    pub gravatar_hash: Option<String>,
    pub sso_pictures: Vec<UserSsoPictureSummary>,
    pub listening: Option<UserListeningHint>,
    pub integrations: Vec<UserIntegrationHint>,
    pub controls: MemberControls,
    pub identities: Vec<UserIdentitySummary>,
}
```

One user in the list `GET /api/users` returns: the summary plus
presence, avatar and connection details for administration.

**Fields**

- `summary`: The user's profile, role and status.
- `email_problem`: What the mail service reported about the user's address, by the
  newest account mail to it: `bounced` (it takes no mail) or
  `complaint` (the mail was marked as spam). Null when nothing was.
- `online`: Whether the user has a portal session that has not expired.
- `last_active_at`: RFC 3339 time of the most recent activity on an unexpired portal
  session, when the user is online.
- `last_seen_at`: RFC 3339 time of the last authenticated portal activity; kept
  after the session ends.
- `has_avatar`: Whether an uploaded avatar is stored for the user.
- `avatar_source`: Which avatar the user shows: `auto`, `upload`, `gravatar`, or an
  identity's picture.
- `gravatar_hash`: SHA-256 digest of the user's email for Gravatar, when they have one.
- `sso_pictures`: Pictures the user's identity providers supplied.
- `listening`: The most recent unfinished listen within the last 30 minutes, if any.
- `integrations`: Storefront and integration accounts linked to the user.
- `controls`: What the user may do here (the member controls that apply to them;
  see `GET /api/users/{id}/controls` for the default and overrides).
- `identities`: External sign-in identities linked to the user.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### UserListResponse

```rust
pub struct UserListResponse {
    pub users: Vec<UserListEntry>,
}
```

Body of `GET /api/users`.

**Fields**

- `users`: Every first-party user.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### UserChangeResponse

```rust
pub struct UserChangeResponse {
    pub ok: bool,
    pub user: UserSummary,
}
```

Body of a user change that succeeded: the user as stored afterwards.

**Fields**

- `ok`: Always true; the status code says the change was applied.
- `user`: The user after the change.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### UserChangeConflict

```rust
pub struct UserChangeConflict {
    pub error: &'static str,
}
```

Body of a `409 Conflict` from a user change that would leave the
library without an owner or administrator.

**Fields**

- `error`: Why the change was refused: `last_owner` or `last_administrator`.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### UserChangeInvalid

```rust
pub struct UserChangeInvalid {
    pub error: &'static str,
    pub message: &'static str,
}
```

Body of a `400 Bad Request` from a user change with an invalid email.

**Fields**

- `error`: Machine slug for the rejected value.
- `message`: A sentence to show the person who made the request.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### UserCreatedResponse

```rust
pub struct UserCreatedResponse {
    pub ok: bool,
    pub user: UserSummary,
    pub claim_ticket: Option<String>,
    pub invite_url: Option<String>,
    pub invite_emailed: bool,
}
```

Body of `POST /api/users`: the new user and, when one was asked for,
the invite that lets them claim it.

**Fields**

- `ok`: Always true; the status code says the user was created.
- `user`: The user as created.
- `claim_ticket`: Opaque single-use claim ticket, when `mint_invite` was true.
- `invite_url`: Invite link that redeems the claim ticket, when one was minted.
- `invite_emailed`: True when the invite was mailed to the user's address instead of
  returned: account mail is ready and the user has an email address.
  The ticket is minted when the mail is sent, so `claim_ticket` and
  `invite_url` are then empty.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### UserClaimTicketResponse

```rust
pub struct UserClaimTicketResponse {
    pub ok: bool,
    pub claim_ticket: String,
    pub invite_url: String,
}
```

Body of `POST /api/users/{id}/claim-ticket`.

**Fields**

- `ok`: Always true; the status code says the ticket was minted.
- `claim_ticket`: Opaque single-use claim ticket for the user.
- `invite_url`: Invite link that redeems the claim ticket.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### UserPasswordResetResponse

```rust
pub struct UserPasswordResetResponse {
    pub ok: bool,
    pub claim_ticket: String,
    pub revoked_sessions: u64,
}
```

Body of `POST /api/users/{id}/reset-password`.

**Fields**

- `ok`: Always true; the status code says the password was cleared.
- `claim_ticket`: Opaque single-use claim ticket that lets the user set a new password.
- `revoked_sessions`: How many of the user's portal sessions were signed out.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### UserDeletedResponse

```rust
pub struct UserDeletedResponse {
    pub ok: bool,
}
```

Body of `DELETE /api/users/{id}`.

**Fields**

- `ok`: Always true; the status code says the user was deleted.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

## Enums

### PasswordLoginOutcome

```rust
pub enum PasswordLoginOutcome {
    Session(PortalSessionIssued),
    Challenge(TotpChallenge),
}
```

JSON body of a successful `POST /api/auth/password`.

**Variants**

- `Session`: The password was enough; the response sets the portal session cookie.
- `Challenge`: The user has an authenticator app, so a code is needed before a session is issued.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### SessionView

```rust
pub enum SessionView {
    Operator(OperatorSessionView),
    Portal(PortalSessionView),
}
```

One session in the caller's list, told apart by `kind`: an operator
session or a portal (user) session.

**Variants**

- `Operator`: An operator session (`kind` is `operator`).
- `Portal`: A portal session (`kind` is `portal`).

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

## Functions

### login

```rust
pub async fn login(
    __arg0: State<Arc<AppState>>,
    __arg1: ClientIp,
    headers: HeaderMap,
    __arg3: Json<LoginRequest>,
) -> Result<Response, StatusCode>
```

Validates the operator token (throttled, constant-time) and issues a hashed session cookie.

### signin_methods

```rust
pub async fn signin_methods(__arg0: State<Arc<AppState>>) -> Result<Response, StatusCode>
```

Public sign-in picker: operator-token availability, SSO IdPs, integration logins.

#### Errors

Returns 500 when the owner-count query fails.

### tray_handoff_prepare

```rust
pub async fn tray_handoff_prepare(
    __arg0: State<Arc<AppState>>,
    __arg1: ConnectInfo<SocketAddr>,
    __arg2: ClientIp,
    headers: HeaderMap,
) -> Result<Response, StatusCode>
```

Mint a single-use tray Open Bookclerk ticket (Bearer, direct loopback only).

Returns a cryptographically random code and its lifetime. The durable
operator token stays in `Authorization`. Each call replaces any unused
ticket. The code is registered for log redaction (including percent-encoded
form). Lifetime comes from live `[daemon.auth] tray_handoff_ttl_secs`
(default 180, clamped to 30..=900).

#### Errors

Returns 403 when the request is not a direct loopback call, 401 when Bearer
does not match, or 429 when this client is locked out.

### tray_handoff

```rust
pub async fn tray_handoff(
    __arg0: State<Arc<AppState>>,
    __arg1: ConnectInfo<SocketAddr>,
    local: Option<Extension<LocalAddr>>,
    __arg3: Query<TrayHandoffQuery>,
    headers: HeaderMap,
) -> Result<Response, StatusCode>
```

Consume the pending tray ticket and set a localhost operator session cookie.

Direct loopback only (TCP peer, localhost `Host`, no forwarded headers).
Requires the one-time `code` from prepare; `?token=` is ignored and cannot
mint a session. Wrong or missing codes do not consume the slot. On Linux
a code the tray opened a browser with works only for programs of the user
the daemon runs as; another user who read it from the list of running
programs is refused.

#### Errors

Returns 403 when the request is not a direct loopback call or the code does
not match a still-valid ticket.

### own_browser_sign_in

```rust
pub async fn own_browser_sign_in(state: &AppState) -> Option<OwnBrowserSignIn>
```

Makes the code the daemon's own tray opens a browser with.

#### Arguments

* `state` - The daemon.

#### Returns

The code and where to open it, or `None` when operator
authentication is off and no sign-in is needed.

### logout

```rust
pub async fn logout(__arg0: State<Arc<AppState>>, headers: HeaderMap) -> Response
```

Revokes hashed operator and portal sessions and clears both cookies.

### me

```rust
pub async fn me(__arg0: State<Arc<AppState>>, headers: HeaderMap) -> Response
```

Resolves the caller and returns `/me` JSON; unauthenticated callers get 401.

### elevate

```rust
pub async fn elevate(
    __arg0: State<Arc<AppState>>,
    __arg1: ClientIp,
    headers: HeaderMap,
    __arg3: Json<ElevateRequest>,
) -> Result<Response, CallerRefusal>
```

Owner portal session + password re-auth → short-lived elevated operator cookie.

### elevate_end

```rust
pub async fn elevate_end(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
) -> Result<Response, CallerRefusal>
```

End elevation by revoking the elevated operator session cookie.

### impersonate

```rust
pub async fn impersonate(
    __arg0: State<Arc<AppState>>,
    window: Option<Extension<WindowRequest>>,
    headers: HeaderMap,
    __arg3: Json<ImpersonateRequest>,
) -> Result<Response, CallerRefusal>
```

Operator (or elevated) session starts impersonating a User.

### impersonate_end

```rust
pub async fn impersonate_end(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
) -> Result<Response, CallerRefusal>
```

Clear impersonation on the current operator session.

### list_users

```rust
pub async fn list_users(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
) -> Result<Json<UserListResponse>, CallerRefusal>
```

List first-party users (operator or administrator provisioner).

Includes presence extras: non-expired portal sessions (`online` /
`last_active_at`), durable `last_seen_at` (survives logout), unfinished
listening within the last 30 minutes, and linked storefront accounts.

### patch_user

```rust
pub async fn patch_user(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
    __arg2: Path<i64>,
    __arg3: Json<PatchUserRequest>,
) -> Result<Response, CallerRefusal>
```

Patch role/status/display/login/email for a first-party user
(provisioner).

### create_user_claim_ticket

```rust
pub async fn create_user_claim_ticket(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
    __arg2: Path<i64>,
) -> Result<Json<UserClaimTicketResponse>, CallerRefusal>
```

Mint a fresh local claim ticket for an active first-party user.

### post_user_invite_email

```rust
pub async fn post_user_invite_email(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
    __arg2: Path<i64>,
) -> Result<Response, CallerRefusal>
```

Mails a user a new invite through account mail. The invite's ticket is
minted when the mail is sent and voids the user's other unredeemed
tickets, so only the newest invite works.

### reset_user_password

```rust
pub async fn reset_user_password(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
    __arg2: Path<i64>,
) -> Result<Json<UserPasswordResetResponse>, CallerRefusal>
```

Invalidate a user's password, revoke sessions, and mint a claim ticket for reset.

### delete_user

```rust
pub async fn delete_user(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
    __arg2: Path<i64>,
) -> Result<Response, CallerRefusal>
```

Delete a user and their personal data (wishlist / links / sessions); keep acquired books.

Operators/administrators may delete any user. Portal callers may delete
only their own account (self-service).

### bootstrap

```rust
pub async fn bootstrap(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
    __arg2: Json<BootstrapRequest>,
) -> Result<Json<OwnerBootstrapped>, CallerRefusal>
```

Operator-only bootstrap of the first Owner when none exist.

### create_user

```rust
pub async fn create_user(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
    __arg2: Json<CreateUserRequest>,
) -> Result<Json<UserCreatedResponse>, CallerRefusal>
```

Owner/admin or operator creates a user and optional invite magic link.

### password_login

```rust
pub async fn password_login(
    __arg0: State<Arc<AppState>>,
    __arg1: ClientIp,
    headers: HeaderMap,
    __arg3: Json<PasswordLoginRequest>,
) -> Result<Response, StatusCode>
```

Local password login → portal session cookie, or a TOTP challenge when enabled.

### set_password

```rust
pub async fn set_password(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
    __arg2: Json<SetPasswordRequest>,
) -> Result<Json<PasswordSet>, CallerRefusal>
```

Set password for self (portal) or target user (operator/admin); revokes sessions.

### list_sessions

```rust
pub async fn list_sessions(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
) -> Result<Json<SessionsResponse>, CallerRefusal>
```

List sessions for the current principal only (not every operator session).

### revoke_session

```rust
pub async fn revoke_session(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
    __arg2: Path<i64>,
) -> Result<Json<OkResponse>, CallerRefusal>
```

Revoke a session by id. Operators may revoke any operator session, or
one of the person they act as; portal users may only revoke their own.

### normalize_default_view

```rust
pub fn normalize_default_view(raw: &str) -> String
```

Maps a prefs string onto a known SPA view; unknown values become `discover`.

## Constants

### ELEVATION_TTL

```rust
pub const ELEVATION_TTL: Duration = _;
```

Elevated Administrator→Operator session lifetime.

### OPERATOR_TOKEN_GRACE

```rust
pub const OPERATOR_TOKEN_GRACE: Duration = _;
```

How long a previous operator token remains valid after rotate/reload.
