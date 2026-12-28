# bookclerkd_node::node_api::branch

Join a library with a sign-in: the owner side of the OAuth code + PKCE
flow of the built-in public client [`BRANCH_CLIENT_ID`](../../bookclerk_node_proto/README.md#branch_client_id).

- `GET /api/node/v1/info` ([`get_info`](#get_info)): the library id, a library
  name, the canonical origin, the node API transport mode, whether new
  branches may join, and in `self_signed` mode the SPKI fingerprint the
  joining operator confirms. Outside the cookie and auth layers, after
  the transport policy.
- `GET|POST /api/auth/branch-consent` ([`get_branch_consent`](#get_branch_consent),
  [`post_branch_consent`](#post_branch_consent)): the consent page's API. `/oidc/authorize`
  sends a [`BRANCH_CLIENT_ID`](../../bookclerk_node_proto/README.md#branch_client_id) request to the SPA page `/join/approve`,
  which signs the user in and asks "Let *branch* join *library* as
  yours?". Approving checks the signed-in user is active, host
  enrollment is on and the connection passes the transport policy, then
  issues a single-use code that lives [`BRANCH_CODE_TTL_SECS`](../../bookclerk_node_proto/README.md#branch_code_ttl_secs).
- `POST /api/node/v1/enroll/oauth` ([`post_enroll_oauth`](#post_enroll_oauth)): the joining
  daemon redeems the code with its PKCE verifier and the node's public
  keys. The code is read and checked (client, redirect URI, scope and
  the consented name and type it holds, S256 verifier), its link
  recorded under the consented name, and only then consumed. The
  redeem is the same canonical batch a minted link takes
  ([`redeem_enrollment_link_as`](../../bookclerk_control_plane/README.md#redeem_enrollment_link_as)), through a link whose id derives from
  the code and whose secret from the code, verifier and node kind
  ([`authorized_enrollment_link`](../../bookclerk_control_plane/README.md#authorized_enrollment_link)):
  one node row, `node_credentials`,
  a receipt, idempotent retries, and one node under concurrency.
- `GET|PUT /api/config/branches` ([`get_branches`](#get_branches), [`put_branches`](#put_branches)):
  the owner's Settings → Branches (operator or Owner): the fingerprint,
  "Let new branches join", and each branch with its two sharing
  settings as it last reported them (read-only here; the branch's
  operator sets them) and counts of the titles it shared.
- `POST /api/config/branches/titles/remove` `{node_id?}`
  ([`post_remove_branch_titles`](#post_remove_branch_titles)): removes, in bulk, the entries of
  titles from a branch that stopped sharing or left (of one branch, or
  all). Files already delivered stay in this library's outputs.

**Shared branches.** When the joining install offers it ([`bookclerk_node_proto::SHARED_BRANCH_OFFER_PARAM`]:
it is empty) and the signed-in user is an Owner (the stored role, read
at consent and again at redeem), the consent page also offers "Join as
a shared branch of this library": a shared node (`kind = shared`) that shares
this library's database and DEK. That needs a database more than one
server can open (PostgreSQL, never the SQLite file:
`shared_database`) and a fresh second factor on the consent page
(TOTP or a user-verified passkey, [`post_branch_consent_step_up`](#post_branch_consent_step_up)); an
Owner with neither is refused. The code is bound to the type chosen (the
granted scope, `ConnectionType::granted_scope`, stored with the
consented branch name), so a branch code is never redeemed as a shared branch. A shared branch's redeem answer carries the
`[database]` bootstrap and the DEK sealed to the joining node's box key
([`seal_shared_branch_bootstrap`](../../bookclerk_node_proto/README.md#seal_shared_branch_bootstrap)); never the `master.key` file, never through
the browser, never logged. Both the consent and the redeem run under the
node API transport policy: TLS, or loopback when both ends are on this
machine.

| Item | Kind | Summary |
| --- | --- | --- |
| [`BranchConsentPage`](#branchconsentpage) | struct | JSON body for `GET /api/auth/branch-consent`: what the consent page shows. |
| [`ConsentConnection`](#consentconnection) | struct | One of the consenting user's store connections, as the consent page lists it. |
| [`ConsentingUser`](#consentinguser) | struct | The user a branch consent is for. |
| [`BranchOnlyChoice`](#branchonlychoice) | struct | The consent page's connection block when only a branch is offered. |
| [`OwnerChoice`](#ownerchoice) | struct | The consent page's connection block for an Owner, who may pick shared branch. |
| [`ConsentRedirect`](#consentredirect) | struct | JSON body after a branch consent was answered. |
| [`BranchesResponse`](#branchesresponse) | struct | JSON body for `GET /api/config/branches`. |
| [`BranchView`](#branchview) | struct | One branch (branch node) of this library. |
| [`BranchTitlesRemoved`](#branchtitlesremoved) | struct | JSON body after detached branch titles were removed. |
| [`BranchJoinSetting`](#branchjoinsetting) | struct | JSON body after `PUT /api/config/branches`. |
| [`BranchConsentBody`](#branchconsentbody) | struct | `POST /api/auth/branch-consent` body. |
| [`RemoveBranchTitles`](#removebranchtitles) | struct | `POST /api/config/branches/titles/remove` body. |
| [`BranchMembersBooks`](#branchmembersbooks) | struct | JSON body after `PUT /api/config/branches/members-books`. |
| [`PutBranches`](#putbranches) | struct | `PUT /api/config/branches` body. |
| [`ConnectionChoice`](#connectionchoice) | enum | What the consent page may offer: branch only, or a choice between branch and shared branch for an Owner. |
| [`StepUpMethod`](#stepupmethod) | enum | A way to confirm a branch consent is really the signed-in user's. |
| [`get_info`](#get_info) | function | `GET /api/node/v1/info`. |
| [`post_enroll_oauth`](#post_enroll_oauth) | function | `POST /api/node/v1/enroll/oauth`: redeem an approved branch sign-in. Answers `{library_id, node_id}` for a branch, plus `connection` and the sealed `bootstrap` for a shared branch; 403 `transport_insecure` for a refused connection, 403 `enrollment_refused` for a code that does not redeem (unknown, used, expired, another client's, a wrong verifier or redirect URI, enrollment off, or the user no longer active). |
| [`get_branch_consent`](#get_branch_consent) | function | `GET /api/auth/branch-consent?<authorize params>`: what the consent page shows. 400 `invalid_request` for a malformed request (the page then shows the problem and never redirects). |
| [`post_branch_consent`](#post_branch_consent) | function | `POST /api/auth/branch-consent`: approve or deny. Answers `{redirect}`, the URL to send the browser to: the branch's callback with a code (or `error=access_denied`). Approving needs an active signed-in user, host enrollment on, a connection the transport policy allows, and, for a shared branch or any branch of an Owner or Administrator, a fresh confirmation. |
| [`post_branch_consent_step_up`](#post_branch_consent_step_up) | function | `POST /api/auth/branch-consent/step-up`: starts a passkey step-up for a branch or shared branch consent, or for making a branch invite (an Owner or Administrator with a passkey). Answers the WebAuthn request options with a `challenge_id` to send back in the request's `step_up`. |
| [`get_branches`](#get_branches) | function | `GET /api/config/branches`: this library's join settings: whether new branches may join, the transport mode, and the SPKI fingerprint a joining operator confirms in `self_signed` mode. |
| [`post_remove_branch_titles`](#post_remove_branch_titles) | function | `POST /api/config/branches/titles/remove`: removes the entries of titles from a branch that stopped sharing or left. Delivered files stay. |
| [`put_branch_members_books`](#put_branch_members_books) | function | `PUT /api/config/branches/members-books`: turn this library's "Acquire all of this branch's members' books" on or off for one branch. |
| [`put_branches`](#put_branches) | function | `PUT /api/config/branches`: turn "Let new branches join" on or off. |

## Structs

### BranchConsentPage

```rust
pub struct BranchConsentPage {
    pub library_name: String,
    pub branch_name: String,
    pub redirect_origin: String,
    pub redirect_loopback: bool,
    pub enrollment: bool,
    pub user: ConsentingUser,
    pub branch_step_up: Option<Vec<StepUpMethod>>,
    pub connection: ConnectionChoice,
    pub connections: Vec<ConsentConnection>,
}
```

JSON body for `GET /api/auth/branch-consent`: what the consent page shows.

**Fields**

- `library_name`: This library's name.
- `branch_name`: The name the branch asks to join as.
- `redirect_origin`: Origin of the branch's redirect URI, for the page to name.
- `redirect_loopback`: True when that origin is the person's own computer (a loopback
  address). Any other origin receives the approval over the network,
  so the page asks the person to check it.
- `enrollment`: Whether this library lets new branches join right now.
- `user`: The signed-in user the branch would belong to.
- `branch_step_up`: What approving it as a branch must be confirmed with. `null` when
  the branch may run only the user's own work, which needs no
  confirmation. An Owner's or Administrator's branch is trusted with
  every patron's work, so it lists the second factors the user can
  confirm with. Empty when they have none and must set one up first.
- `connection`: The connection types the page may offer.
- `connections`: The user's store connections here, and whether each would travel
  to the branch if the user chooses to bring them.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### ConsentConnection

```rust
pub struct ConsentConnection {
    pub source: String,
    pub account_id: String,
    pub label: Option<String>,
    pub travels: bool,
}
```

One of the consenting user's store connections, as the consent page
lists it.

**Fields**

- `source`: Display alias of the storefront.
- `account_id`: Store account id.
- `label`: The account's display label, when it has one.
- `travels`: True when the connection travels: a shareable storefront's, or a
  single-keeper one's that no other branch keeps yet (the branch then
  keeps its login fresh for this library). False when another branch
  already keeps it, or it does not fit one join's bundle.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### ConsentingUser

```rust
pub struct ConsentingUser {
    pub id: i64,
    pub display_name: Option<String>,
}
```

The user a branch consent is for.

**Fields**

- `id`: `users.id`.
- `display_name`: Display name, when set.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### BranchOnlyChoice

```rust
pub struct BranchOnlyChoice {
    pub choice: bool,
    pub default: &'static str,
}
```

The consent page's connection block when only a branch is offered.

**Fields**

- `choice`: Always `false`.
- `default`: Always `branch`.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### OwnerChoice

```rust
pub struct OwnerChoice {
    pub choice: bool,
    pub default: &'static str,
    pub shared_branch_available: bool,
    pub shared_branch_reason: Option<String>,
    pub step_up: Vec<StepUpMethod>,
}
```

The consent page's connection block for an Owner, who may pick shared branch.

**Fields**

- `choice`: Always `true`.
- `default`: Always `branch`.
- `shared_branch_available`: Whether shared branch may be chosen right now.
- `shared_branch_reason`: Why shared branch is shown disabled, when it is.
- `step_up`: The second factors the Owner can step up with (`totp`, `passkey`).

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### ConsentRedirect

```rust
pub struct ConsentRedirect {
    pub redirect: String,
}
```

JSON body after a branch consent was answered.

**Fields**

- `redirect`: Where to send the browser: the branch's callback with a code, or with `error=access_denied`.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### BranchesResponse

```rust
pub struct BranchesResponse {
    pub library_name: String,
    pub origin: String,
    pub transport: String,
    pub enrollment: bool,
    pub spki_fingerprint: Option<String>,
    pub library_key: LibraryKey,
    pub branches: Vec<BranchView>,
}
```

JSON body for `GET /api/config/branches`.

**Fields**

- `library_name`: This library's name.
- `origin`: The canonical origin branches connect to.
- `transport`: The node API transport mode (`acme`, `proxy`, `self_signed`, `loopback`).
- `enrollment`: Whether new branches may join.
- `spki_fingerprint`: In `self_signed` mode, the fingerprint a joining operator confirms.
- `library_key`: The library's own identity key, which its branches pin. A person who
  joins with a sign-in can compare it with the one shown there.
- `branches`: Every branch, newest first.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### BranchView

```rust
pub struct BranchView {
    pub node_id: String,
    pub created_at: String,
    pub owner_user_id: Option<i64>,
    pub owner_name: Option<String>,
    pub joined: bool,
    pub live: bool,
    pub last_heard_at: Option<String>,
    pub share_books: Option<bool>,
    pub include_branches: Option<bool>,
    pub acquire_members_books: bool,
    pub titles: BranchTitleCounts,
}
```

One branch (branch node) of this library.

**Fields**

- `node_id`: The branch's node id.
- `created_at`: RFC 3339 time the node was created.
- `owner_user_id`: The user who owns the branch.
- `owner_name`: That user's display or login name.
- `joined`: Whether its credential is still valid (it has not left or been revoked).
- `live`: Whether it is online: it reported within the last few heartbeats.
- `last_heard_at`: RFC 3339 time it was last heard from; `null` when it never was.
- `share_books`: "Share this branch's books" as it last reported it; `null` until its first catalog sync.
- `include_branches`: "Include books from my own branches" as it last reported it; `null` until its first catalog sync.
- `acquire_members_books`: This library's "Acquire all of this branch's members' books": the
  branch also sends the books its members acquired that it lists here,
  not only its owner's.
- `titles`: Counts of the titles it shared.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### BranchTitlesRemoved

```rust
pub struct BranchTitlesRemoved {
    pub removed: u64,
}
```

JSON body after detached branch titles were removed.

**Fields**

- `removed`: How many title entries were removed.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### BranchJoinSetting

```rust
pub struct BranchJoinSetting {
    pub enrollment: bool,
}
```

JSON body after `PUT /api/config/branches`.

**Fields**

- `enrollment`: "Let new branches join", as stored.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### BranchConsentBody

```rust
pub struct BranchConsentBody {
    pub params: BranchAuthorizeParams,
    pub approve: bool,
    pub connection: Option<String>,
    pub step_up: Option<StepUp>,
    pub bring_connections: bool,
}
```

`POST /api/auth/branch-consent` body.

**Fields**

- `params`: The authorization request.
- `approve`: True to let the branch join; false to deny.
- `connection`: `branch` (default) or `shared_branch`.
- `step_up`: The fresh confirmation that a shared branch, and any branch of an
  Owner or Administrator, needs.
- `bring_connections`: True to send the user's store connections that may travel to the
  branch when it joins. Ignored for a shared branch. Defaults to false.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### RemoveBranchTitles

```rust
pub struct RemoveBranchTitles {
    pub node_id: Option<String>,
}
```

`POST /api/config/branches/titles/remove` body.

**Fields**

- `node_id`: Only this branch's entries; every branch's when absent.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### BranchMembersBooks

```rust
pub struct BranchMembersBooks {
    pub node_id: String,
    pub acquire_members_books: bool,
}
```

JSON body after `PUT /api/config/branches/members-books`.

**Fields**

- `node_id`: The branch.
- `acquire_members_books`: "Acquire all of this branch's members' books", as stored.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### PutBranches

```rust
pub struct PutBranches {
    pub enrollment: bool,
}
```

`PUT /api/config/branches` body.

**Fields**

- `enrollment`: "Let new branches join" (`core.branch_enrollment.enabled`).

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

## Enums

### ConnectionChoice

```rust
pub enum ConnectionChoice {
    BranchOnly(BranchOnlyChoice),
    Owner(OwnerChoice),
}
```

What the consent page may offer: branch only, or a choice between
branch and shared branch for an Owner.

The schema is written by hand as an `anyOf`: an Owner's answer also
satisfies [`BranchOnlyChoice`](#branchonlychoice) (that schema admits extra properties),
so the derived `oneOf` would reject it.

**Variants**

- `BranchOnly`: Only a branch (the user is not an Owner).
- `Owner`: An Owner may pick shared branch, when it is available.

Implements: `Debug`, `PartialSchema`, `Serialize`, `ToSchema`

### StepUpMethod

```rust
pub enum StepUpMethod {
    Totp,
    Passkey,
}
```

A way to confirm a branch consent is really the signed-in user's.

**Variants**

- `Totp`: A code from the user's authenticator app.
- `Passkey`: One of the user's passkeys.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

## Functions

### get_info

```rust
pub async fn get_info(__arg0: State<Arc<AppState>>, request: Request) -> Response
```

`GET /api/node/v1/info`.

### post_enroll_oauth

```rust
pub async fn post_enroll_oauth(__arg0: State<Arc<AppState>>, request: Request) -> Response
```

`POST /api/node/v1/enroll/oauth`: redeem an approved branch sign-in.
Answers `{library_id, node_id}` for a branch, plus `connection` and the
sealed `bootstrap` for a shared branch; 403 `transport_insecure` for a refused
connection, 403 `enrollment_refused` for a code that does not redeem
(unknown, used, expired, another client's, a wrong verifier or
redirect URI, enrollment off, or the user no longer active).

### get_branch_consent

```rust
pub async fn get_branch_consent(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Query<BranchAuthorizeParams>,
) -> Response
```

`GET /api/auth/branch-consent?<authorize params>`: what the consent page
shows. 400 `invalid_request` for a malformed request (the page then
shows the problem and never redirects).

### post_branch_consent

```rust
pub async fn post_branch_consent(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    request: Request,
) -> Response
```

`POST /api/auth/branch-consent`: approve or deny. Answers `{redirect}`,
the URL to send the browser to: the branch's callback with a code (or
`error=access_denied`). Approving needs an active signed-in user, host
enrollment on, a connection the transport policy allows, and, for a shared
branch or any branch of an Owner or Administrator, a fresh confirmation.

### post_branch_consent_step_up

```rust
pub async fn post_branch_consent_step_up(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    headers: HeaderMap,
) -> Response
```

`POST /api/auth/branch-consent/step-up`: starts a passkey step-up for a
branch or shared branch consent, or for making a branch invite (an Owner
or Administrator with a passkey). Answers the WebAuthn request options
with a `challenge_id` to send back in the request's `step_up`.

### get_branches

```rust
pub async fn get_branches(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
) -> Response
```

`GET /api/config/branches`: this library's join settings: whether new
branches may join, the transport mode, and the SPKI fingerprint a
joining operator confirms in `self_signed` mode.

### post_remove_branch_titles

```rust
pub async fn post_remove_branch_titles(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Json<RemoveBranchTitles>,
) -> Response
```

`POST /api/config/branches/titles/remove`: removes the entries of
titles from a branch that stopped sharing or left. Delivered files stay.

### put_branch_members_books

```rust
pub async fn put_branch_members_books(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Json<MembersBooksBody>,
) -> Response
```

`PUT /api/config/branches/members-books`: turn this library's "Acquire
all of this branch's members' books" on or off for one branch.

While on, the branch's catalog sync also sends the books its members
acquired that it lists to this library (its "List my members' books"
setting and each member's opt-out still decide), not only its owner's.
A change restarts the branch's catalog pass, so books it no longer sends
are withdrawn when that pass ends; files already delivered stay.

### put_branches

```rust
pub async fn put_branches(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Json<PutBranches>,
) -> Response
```

`PUT /api/config/branches`: turn "Let new branches join" on or off.
