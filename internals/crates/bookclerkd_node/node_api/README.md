# bookclerkd_node::node_api

Branch-node enrollment over HTTP.

`/api/config/node-invites` lets a signed-in user mint, list, and revoke
enrollment links (the library decides who may act for whom). A minted
link's secret appears once, in the `url` fragment of the mint response;
it is never logged.

The invite list is the SPA's "Add a branch" dialog too; a mint answer is
`Cache-Control: no-store`.

`DELETE /api/config/node-credentials/{node_id}` revokes an enrolled
host's credential: the operator or an Owner for any host, anyone else
for the hosts they own.

`/api/config/branch-enrollment` reads and toggles the library's
branch-enrollment switch (`core.branch_enrollment`). Any signed-in user may
read it; only the operator or an active Owner may change it.

`POST /api/node/v1/enroll` redeems a link. It sits outside the cookie and
operator auth layers (the link secret is the credential) and is never
disabled by `auth.enabled = false`; [`transport::classify_transport`](../../bookclerkd_core/node_transport.md#classify_transport)
runs before the body is read.

`GET /api/clerk/v1/connect` is a clerk's live link (`clerk_socket`),
held with a library card rather than a node key.

`GET /api/node/v1/connect` is the branch-node WebSocket ([`ws`](ws.md)); it also
sits outside those layers and authenticates with the node's enrolled
Ed25519 key. `GET /api/node/v1/artifacts/{sha256}` (`artifacts`)
serves owner plugin archives to nodes on a node-signed request.
`PUT /api/node/v1/uploads/{id}/files/{n}` and `POST .../commit`
(`uploads`) receive a host's acquired files as streams under a sealed
upload token and write them straight to this node's destinations.

| Item | Kind | Summary |
| --- | --- | --- |
| [`EnrollmentLinkView`](#enrollmentlinkview) | struct | An enrollment link as the invites routes list it; never its secret. |
| [`NodeInviteCreated`](#nodeinvitecreated) | struct | JSON body after an enrollment link was minted. |
| [`NodeInvitesResponse`](#nodeinvitesresponse) | struct | JSON body for `GET /api/config/node-invites`. |
| [`NodeInviteRevoked`](#nodeinviterevoked) | struct | JSON body after an enrollment link was revoked. |
| [`NodeCredentialView`](#nodecredentialview) | struct | A host's node credential as the credentials routes show it; never its keys. |
| [`NodeCredentialRevoked`](#nodecredentialrevoked) | struct | JSON body after a host's credential was revoked. |
| [`BranchEnrollment`](#branchenrollment) | struct | The branch-enrollment switch. |
| [`NodeInvitesQuery`](#nodeinvitesquery) | struct | `GET /api/config/node-invites` query. |
| [`BranchConfirmed`](#branchconfirmed) | struct | JSON body after a branch was confirmed. |
| [`post_node_invite`](#post_node_invite) | function | `POST /api/config/node-invites`: mint an enrollment link. Any user may mint one for themselves while branch enrollment is on; the operator or an Owner may mint for any active user. A signed-in Owner or Administrator confirms with a fresh second factor (`step_up`), as approving a branch does. |
| [`get_node_invites`](#get_node_invites) | function | `GET /api/config/node-invites`: every link for the operator or an Owner; the caller's own links for anyone else, and with `?mine=true`. |
| [`delete_node_invite`](#delete_node_invite) | function | `DELETE /api/config/node-invites/{id}`: revoke an unredeemed link. |
| [`node_router`](#node_router) | function | The node API routes, as every listener mounts them: outside the cookie and operator auth layers. |
| [`delete_node_credential`](#delete_node_credential) | function | `DELETE /api/config/node-credentials/{node_id}`: revoke an enrolled host's credential so it can no longer connect. |
| [`post_branch_confirm`](#post_branch_confirm) | function | `POST /api/config/branches/confirm`: trust a branch with every patron's work, as its owner's role allows. A branch that joined while its owner was a Member runs only that owner's work, even after they become an Owner or Administrator, until it is confirmed here: by its owner with a fresh second factor (`step_up`), or by the operator. |
| [`get_branch_enrollment`](#get_branch_enrollment) | function | `GET /api/config/branch-enrollment`: whether branch nodes may enroll. |
| [`put_branch_enrollment`](#put_branch_enrollment) | function | `PUT /api/config/branch-enrollment`: turn branch enrollment on or off. The operator may always; a user only while the stored role is an active Owner. |
| [`post_enroll`](#post_enroll) | function | `POST /api/node/v1/enroll`: redeem an enrollment link. Answers `{library_id, node_id, sig}`; 403 `transport_insecure` when the connection fails the transport policy, 403 `enrollment_refused` for any link that does not redeem. |

## Re-exports

- [`bookclerkd_core::node_transport` as `transport`](../../bookclerkd_core/node_transport.md)

## Modules

- [`branch`](branch.md): Join a library with a sign-in: the owner side of the OAuth code + PKCE flow of the built-in public client `BRANCH_CLIENT_ID`.
- [`clerk`](clerk.md): Clerk sign-in: the library side of the OAuth code + PKCE flow of the built-in public client `CLERK_CLIENT_ID`.
- [`tls`](tls.md): The built-in TLS listener for the node API (`[daemon.node_api] mode = "acme" \| "self_signed"`, H-4 design section 4 and decision 1).
- [`ws`](ws.md): The branch-node socket: `GET /api/node/v1/connect` (H-4 design, section 3).

## Structs

### EnrollmentLinkView

```rust
pub struct EnrollmentLinkView {
    pub link_id: String,
    pub for_user_id: i64,
    pub label: String,
    pub created_by: String,
    pub created_at: String,
    pub expires_at: String,
    pub redeemed_at: Option<String>,
    pub redeemed_node_id: Option<String>,
    pub revoked_at: Option<String>,
    pub state: &'static str,
}
```

An enrollment link as the invites routes list it; never its secret.

**Fields**

- `link_id`: Public link id.
- `for_user_id`: User the enrolled node will belong to.
- `label`: Label shown in listings.
- `created_by`: Audit id of whoever minted it (`operator` or `user:<id>`).
- `created_at`: RFC 3339 mint time.
- `expires_at`: RFC 3339 expiry.
- `redeemed_at`: RFC 3339 redeem time, once a host used it.
- `redeemed_node_id`: Node the redeem created.
- `revoked_at`: RFC 3339 revoke time.
- `state`: `pending`, `redeemed`, `revoked`, or `expired` right now.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### NodeInviteCreated

```rust
pub struct NodeInviteCreated {
    pub link: EnrollmentLinkView,
    pub url: String,
}
```

JSON body after an enrollment link was minted.

**Fields**

- `link`: The link's record.
- `url`: The full enrollment URL with the secret, shown once.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### NodeInvitesResponse

```rust
pub struct NodeInvitesResponse {
    pub links: Vec<EnrollmentLinkView>,
    pub step_up: Option<Vec<StepUpMethod>>,
}
```

JSON body for `GET /api/config/node-invites`.

**Fields**

- `links`: The links the caller may see, newest first.
- `step_up`: How the caller can confirm making a link: empty for an Owner or
  Administrator who must set up a second factor first, `null` when
  nothing is asked.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### NodeInviteRevoked

```rust
pub struct NodeInviteRevoked {
    pub link: EnrollmentLinkView,
}
```

JSON body after an enrollment link was revoked.

**Fields**

- `link`: The link, with `revoked_at` set.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### NodeCredentialView

```rust
pub struct NodeCredentialView {
    pub node_id: String,
    pub link_id: String,
    pub enrolled_at: String,
    pub revoked_at: Option<String>,
    pub last_connected_at: Option<String>,
}
```

A host's node credential as the credentials routes show it; never its keys.

**Fields**

- `node_id`: Branch node.
- `link_id`: Link that enrolled it.
- `enrolled_at`: RFC 3339 enrollment time.
- `revoked_at`: RFC 3339 revoke time.
- `last_connected_at`: RFC 3339 time of the last authenticated connection.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### NodeCredentialRevoked

```rust
pub struct NodeCredentialRevoked {
    pub credential: NodeCredentialView,
}
```

JSON body after a host's credential was revoked.

**Fields**

- `credential`: The credential, with `revoked_at` set (revoking twice keeps the first time).

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### BranchEnrollment

```rust
pub struct BranchEnrollment {
    pub enabled: bool,
    pub revision: Option<i64>,
}
```

The branch-enrollment switch.

**Fields**

- `enabled`: Whether branch nodes may enroll into this library.
- `revision`: Stored revision; `null` while the default (enabled) applies.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### NodeInvitesQuery

```rust
pub struct NodeInvitesQuery {
    /* private fields */
}
```

`GET /api/config/node-invites` query.

Implements: `Debug`, `Default`, `Deserialize<'de>`, `IntoParams`

### BranchConfirmed

```rust
pub struct BranchConfirmed {
    pub node_id: String,
}
```

JSON body after a branch was confirmed.

**Fields**

- `node_id`: The branch, which may now run every patron's work.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

## Functions

### post_node_invite

```rust
pub async fn post_node_invite(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    headers: HeaderMap,
    __arg3: Json<PostNodeInvite>,
) -> Result<Response, Response>
```

`POST /api/config/node-invites`: mint an enrollment link. Any user may
mint one for themselves while branch enrollment is on; the operator or an
Owner may mint for any active user. A signed-in Owner or Administrator
confirms with a fresh second factor (`step_up`), as approving a branch
does.

#### Arguments

* `caller` - Who is asking; decides whose links they may mint.
* `headers` - The request's headers, for the passkey check's origin.
* `body` - Owner, lifetime, and label of the new link, and the
  confirmation.

#### Returns

`{link, url}`; the secret appears once, in `url`.

#### Errors

Returns 503 `node_api_pin_unavailable` in `self_signed` mode while the
certificate's SPKI pin cannot be read (nothing is minted), 403 or 429
when an Owner or Administrator is not confirmed, and an error response
when the library refuses the mint.

### get_node_invites

```rust
pub async fn get_node_invites(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Query<NodeInvitesQuery>,
) -> Result<Json<NodeInvitesResponse>, Response>
```

`GET /api/config/node-invites`: every link for the operator or an
Owner; the caller's own links for anyone else, and with `?mine=true`.

### delete_node_invite

```rust
pub async fn delete_node_invite(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Path<String>,
) -> Result<Json<NodeInviteRevoked>, Response>
```

`DELETE /api/config/node-invites/{id}`: revoke an unredeemed link.

### node_router

```rust
pub fn node_router<S>(state: Arc<AppState>) -> Router<S>
where
    S: Clone + Send + Sync + 'static,
```

The node API routes, as every listener mounts them: outside the cookie
and operator auth layers.

### delete_node_credential

```rust
pub async fn delete_node_credential(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Path<String>,
) -> Result<Json<NodeCredentialRevoked>, Response>
```

`DELETE /api/config/node-credentials/{node_id}`: revoke an enrolled
host's credential so it can no longer connect.

#### Arguments

* `caller` - Who is asking; the operator or an Owner may revoke any host,
  any other active user only the hosts they own.
* `node_id` - The branch node to revoke.

#### Returns

`{credential}` with `revoked_at` set; revoking twice keeps the first
time.

#### Errors

Returns 404 when the node is unknown or not the caller's, 400 when the
node has no host credential, 403 for a disabled user, and an error
response when the write fails.

### post_branch_confirm

```rust
pub async fn post_branch_confirm(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    headers: HeaderMap,
    __arg3: Json<PostBranchConfirm>,
) -> Result<Json<BranchConfirmed>, Response>
```

`POST /api/config/branches/confirm`: trust a branch with every patron's
work, as its owner's role allows. A branch that joined while its owner
was a Member runs only that owner's work, even after they become an
Owner or Administrator, until it is confirmed here: by its owner with a
fresh second factor (`step_up`), or by the operator.

### get_branch_enrollment

```rust
pub async fn get_branch_enrollment(
    __arg0: State<Arc<AppState>>,
) -> Result<Json<BranchEnrollment>, Response>
```

`GET /api/config/branch-enrollment`: whether branch nodes may enroll.

#### Returns

`{enabled, revision}`; `revision` is `null` while the default (enabled)
applies.

#### Errors

Returns an error response when the switch cannot be read.

### put_branch_enrollment

```rust
pub async fn put_branch_enrollment(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Json<PutBranchEnrollment>,
) -> Result<Json<BranchEnrollment>, Response>
```

`PUT /api/config/branch-enrollment`: turn branch enrollment on or off. The
operator may always; a user only while the stored role is an active
Owner.

#### Arguments

* `caller` - Who is asking; a user's role is read from the database.
* `body` - The new switch value.

#### Returns

`{enabled, revision}` as stored.

#### Errors

Returns 403 when the caller is neither the operator nor an active Owner,
and an error response when the switch cannot be written.

### post_enroll

```rust
pub async fn post_enroll(__arg0: State<Arc<AppState>>, request: Request) -> Response
```

`POST /api/node/v1/enroll`: redeem an enrollment link. Answers
`{library_id, node_id, sig}`; 403 `transport_insecure` when the connection
fails the transport policy, 403 `enrollment_refused` for any link that
does not redeem.
