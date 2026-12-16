# bookclerkd_node::node_api::clerk

Clerk sign-in: the library side of the OAuth code + PKCE flow of the
built-in public client [`CLERK_CLIENT_ID`](../../bookclerk_node_proto/README.md#clerk_client_id).

A clerk is an install that shows a person's books from this library
without joining it as a node. It signs in as the person and holds a
session token, never node keys:

- `/oidc/authorize` sends a [`CLERK_CLIENT_ID`](../../bookclerk_node_proto/README.md#clerk_client_id) request (checked by
  [`clerk_request_problem`](../../bookclerk_node_proto/README.md#clerk_request_problem)) to the SPA page `/clerk/approve`, which
  signs the user in and asks "Let *clerk* show your books from
  *library*?", or, for a patron link (scope
  [`bookclerk_node_proto::PERSON_SYNC_SCOPE`](../../bookclerk_node_proto/README.md#person_sync_scope)), "Keep your listening
  in step with *branch*?".
- `GET|POST /api/auth/clerk-consent` ([`get_clerk_consent`](#get_clerk_consent),
  [`post_clerk_consent`](#post_clerk_consent)): the consent page's API. Approving needs an
  active signed-in user and a connection the node API transport policy
  allows, then issues a single-use code that lives
  [`CLERK_CODE_TTL_SECS`](../../bookclerk_node_proto/README.md#clerk_code_ttl_secs). It does not need "Let new branches join":
  a clerk adds no machine to the library.
- `POST /api/clerk/v1/token` ([`post_clerk_token`](#post_clerk_token)): the clerk's daemon
  redeems the code with its PKCE verifier for a `clerk` session
  ([`bookclerk_library::PortalSessionKind::Clerk`](../../bookclerk_library/README.md#portalsessionkind)), or a
  `person_sync` session for a patron link
  ([`bookclerk_library::PortalSessionKind::PersonSync`](../../bookclerk_library/README.md#portalsessionkind)), in the user's
  session list. Each use keeps it signed in for another
  [`CLERK_IDLE_DAYS`](../../bookclerk_node_proto/README.md#clerk_idle_days) days.
- `POST /api/clerk/v1/sign-out` ([`post_clerk_session_sign_out`](#post_clerk_session_sign_out)): ends the
  session of the token sent, a card's or a patron link's. It is how a
  branch ends a patron link, whose token no other route takes.

The token is accepted only as `Authorization: Bookclerk-Clerk` and only
on the route group a library session may use for the person's own
books (see [`crate::clerk_token`](../../bookclerkd_core/clerk_token.md)). A patron link's token is accepted
only on the clerk socket, and there only for the person's own records
and Discover picks (`super::clerk_socket`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`ClerkConsentPage`](#clerkconsentpage) | struct | JSON body for `GET /api/auth/clerk-consent`: what the consent page shows. |
| [`ClerkConsentBody`](#clerkconsentbody) | struct | `POST /api/auth/clerk-consent` body. |
| [`get_clerk_consent`](#get_clerk_consent) | function | `GET /api/auth/clerk-consent?<authorize params>`: what the consent page shows. 400 `invalid_request` for a malformed request (the page then shows the problem and never redirects). |
| [`post_clerk_consent`](#post_clerk_consent) | function | `POST /api/auth/clerk-consent`: approve or deny. Answers `{redirect}`, the URL to send the browser to: the clerk's callback with a code (or `error=access_denied`). |
| [`post_clerk_session_sign_out`](#post_clerk_session_sign_out) | function | `POST /api/clerk/v1/sign-out`: ends the session of the `Authorization: Bookclerk-Clerk` token sent, a library card's or a patron link's. An unknown or already ended token is answered the same, so the caller learns nothing about other tokens. |
| [`post_clerk_token`](#post_clerk_token) | function | `POST /api/clerk/v1/token`: redeem an approved clerk sign-in for a session token. The code is spent by any attempt, matching or not. |

## Structs

### ClerkConsentPage

```rust
pub struct ClerkConsentPage {
    pub library_name: String,
    pub clerk_name: String,
    pub redirect_origin: String,
    pub user: ConsentingUser,
    pub scope: ClerkScope,
}
```

JSON body for `GET /api/auth/clerk-consent`: what the consent page shows.

**Fields**

- `library_name`: This library's name.
- `clerk_name`: The name the clerk gives itself.
- `redirect_origin`: Origin of the clerk's redirect URI, for the page to name.
- `user`: The signed-in user the clerk would sign in as.
- `scope`: What the clerk asks for: a library card (`member`), or a patron
  link that only keeps the user's own state in step (`person_sync`).

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### ClerkConsentBody

```rust
pub struct ClerkConsentBody {
    pub params: ClerkAuthorizeParams,
    pub approve: bool,
}
```

`POST /api/auth/clerk-consent` body.

**Fields**

- `params`: The authorization request.
- `approve`: True to let the clerk sign in; false to deny.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

## Functions

### get_clerk_consent

```rust
pub async fn get_clerk_consent(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Query<ClerkAuthorizeParams>,
) -> Response
```

`GET /api/auth/clerk-consent?<authorize params>`: what the consent page
shows. 400 `invalid_request` for a malformed request (the page then
shows the problem and never redirects).

### post_clerk_consent

```rust
pub async fn post_clerk_consent(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    request: Request,
) -> Response
```

`POST /api/auth/clerk-consent`: approve or deny. Answers `{redirect}`,
the URL to send the browser to: the clerk's callback with a code (or
`error=access_denied`).

### post_clerk_session_sign_out

```rust
pub async fn post_clerk_session_sign_out(
    __arg0: State<Arc<AppState>>,
    request: Request,
) -> Response
```

`POST /api/clerk/v1/sign-out`: ends the session of the
`Authorization: Bookclerk-Clerk` token sent, a library card's or a
patron link's. An unknown or already ended token is answered the same,
so the caller learns nothing about other tokens.

### post_clerk_token

```rust
pub async fn post_clerk_token(__arg0: State<Arc<AppState>>, request: Request) -> Response
```

`POST /api/clerk/v1/token`: redeem an approved clerk sign-in for a
session token. The code is spent by any attempt, matching or not.
