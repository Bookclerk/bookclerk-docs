# bookclerkd_link::clerk_link::api

Operator API for library cards: Settings → Other libraries → Library cards and
the "Sign in with a library card" wizard.

- `GET /api/config/clerk`: the libraries this install holds (or held)
  a library card for, and the name it signs in as by default.
- `POST /api/config/clerk/inspect` `{address}`: reads the library's
  `GET /api/node/v1/info` from this daemon (never from the browser)
  under the transport policy; a self-signed library's fingerprint comes
  back for the person to confirm.
- `POST /api/config/clerk/start` `{address, fingerprint?, clerk_name?}`:
  reads the library again, checks the confirmed fingerprint, makes the
  PKCE verifier and `state`, keeps them in memory for
  [`PENDING_CLERK_TTL`](#pending_clerk_ttl), and answers the authorize URL to send the
  browser to. The redirect URI is this install's own `/clerk/callback`.
  A library this install is already an active branch of is
  refused (409 `already_joined`): its books are read through that link.
  With `{from_branch}` instead of an address (the operator only), the
  card replaces this install's branch link to that library: the
  address and pin come from the link, and the callback leaves the
  branch once the library has handed over the card.
- `POST /api/config/clerk/callback` `{code, state, error?}`: the browser
  came back. The daemon matches `state` to its pending sign-in, redeems
  the code with the verifier only it holds, seals the card, and starts
  reading the person's books at once. For a sign-in that replaces a
  branch it leaves the branch first (`left_branch` in the answer).

A branch join of a library this install holds a card for replaces the
card (`retire_card_for_branch`): the card is signed out as below, and
when that fails it stays listed for the person to sign out.
- `POST /api/config/clerk/sign-out` `{library_id}`: ends the card at the
  library (`POST /api/clerk/v1/sign-out` with the card) when it can be
  reached, then drops the card and the books read with it, and removes
  the library from the list, whatever the library answered.

Every route is for the operator or an Owner (the stored role is read on
every call; anyone else gets 403). Answers carrying a URL with `state`
are `Cache-Control: no-store`; nothing secret is logged.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ClerkLinkView`](#clerklinkview) | struct | A library this install holds (or held) a library card for, without the card. |
| [`ClerkCards`](#clerkcards) | struct | JSON body for `GET /api/config/clerk`. |
| [`ClerkInspectBody`](#clerkinspectbody) | struct | `POST /api/config/clerk/inspect` body. |
| [`ClerkStartBody`](#clerkstartbody) | struct | `POST /api/config/clerk/start` body. |
| [`ClerkStarted`](#clerkstarted) | struct | JSON body for `POST /api/config/clerk/start`. |
| [`ClerkCallbackBody`](#clerkcallbackbody) | struct | `POST /api/config/clerk/callback` body. |
| [`ClerkSignedIn`](#clerksignedin) | struct | JSON body for `POST /api/config/clerk/callback`. |
| [`LeftBranch`](#leftbranch) | struct | The branch a card sign-in left. |
| [`ClerkSignOutBody`](#clerksignoutbody) | struct | `POST /api/config/clerk/sign-out` body. |
| [`ClerkSignedOut`](#clerksignedout) | struct | JSON body for `POST /api/config/clerk/sign-out`. |
| [`get_clerk_cards`](#get_clerk_cards) | function | `GET /api/config/clerk`. |
| [`post_clerk_inspect`](#post_clerk_inspect) | function | `POST /api/config/clerk/inspect`. |
| [`post_clerk_start`](#post_clerk_start) | function | `POST /api/config/clerk/start`. |
| [`post_clerk_callback`](#post_clerk_callback) | function | `POST /api/config/clerk/callback`: redeems the library's code with the sign-in's verifier, seals the card and starts reading the person's books. The pending sign-in is ended whatever the outcome; a failed one is started again. |
| [`post_clerk_sign_out`](#post_clerk_sign_out) | function | `POST /api/config/clerk/sign-out`: ends a library card at the library when it can be reached, then drops the card, the books read with it, and the library from the list here whatever the library answered. |
| [`PENDING_CLERK_TTL`](#pending_clerk_ttl) | constant | How long a started sign-in waits for the browser to come back. |

## Structs

### ClerkLinkView

```rust
pub struct ClerkLinkView {
    pub library_id: String,
    pub origin: String,
    pub library_name: String,
    pub pinned: bool,
    pub display_name: Option<String>,
    pub clerk_name: String,
    pub state: String,
    pub signed_in_at: String,
}
```

A library this install holds (or held) a library card for, without the
card.

**Fields**

- `library_id`: The library id.
- `origin`: The library's canonical origin.
- `library_name`: The library's name at sign-in.
- `pinned`: Whether the card's connection pins the library's self-signed
  certificate.
- `display_name`: The person's display name on the library, when it has one.
- `clerk_name`: The name this install signed in as.
- `state`: `active`, or `signed_out` once the library ended the card.
- `signed_in_at`: RFC 3339 sign-in time.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### ClerkCards

```rust
pub struct ClerkCards {
    pub cards: Vec<ClerkLinkView>,
    pub default_clerk_name: String,
}
```

JSON body for `GET /api/config/clerk`.

**Fields**

- `cards`: The libraries this install holds (or held) a card for, oldest
  sign-in first.
- `default_clerk_name`: The name this install signs in as unless another is given.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### ClerkInspectBody

```rust
pub struct ClerkInspectBody {
    /* private fields */
}
```

`POST /api/config/clerk/inspect` body.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### ClerkStartBody

```rust
pub struct ClerkStartBody {
    /* private fields */
}
```

`POST /api/config/clerk/start` body.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### ClerkStarted

```rust
pub struct ClerkStarted {
    pub authorize_url: String,
    pub library: InspectedLibraryView,
    pub clerk_name: String,
    pub expires_in_secs: u64,
}
```

JSON body for `POST /api/config/clerk/start`.

**Fields**

- `authorize_url`: The library's sign-in URL to open in the browser.
- `library`: What the library said about itself.
- `clerk_name`: The name this install signs in as.
- `expires_in_secs`: Seconds the pending sign-in stays valid.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### ClerkCallbackBody

```rust
pub struct ClerkCallbackBody {
    /* private fields */
}
```

`POST /api/config/clerk/callback` body.

Implements: `ComposeSchema`, `Deserialize<'de>`, `ToSchema`

### ClerkSignedIn

```rust
pub struct ClerkSignedIn {
    pub card: ClerkLinkView,
    pub left_branch: Option<LeftBranch>,
}
```

JSON body for `POST /api/config/clerk/callback`.

**Fields**

- `card`: The library this install now holds a card for.
- `left_branch`: Set when the card replaced this install's branch link to the
  library (a sign-in started `from_branch`): the branch was left.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### LeftBranch

```rust
pub struct LeftBranch {
    pub owner_notified: bool,
}
```

The branch a card sign-in left.

**Fields**

- `owner_notified`: Whether the library accepted the leave notice. False when it could
  not be told: the branch then stays in its list until it is removed
  there.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### ClerkSignOutBody

```rust
pub struct ClerkSignOutBody {
    /* private fields */
}
```

`POST /api/config/clerk/sign-out` body.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### ClerkSignedOut

```rust
pub struct ClerkSignedOut {
    pub library_id: String,
    pub library_signed_out: bool,
}
```

JSON body for `POST /api/config/clerk/sign-out`.

**Fields**

- `library_id`: The library id.
- `library_signed_out`: Whether the library ended the card's session too. False when it
  could not be reached (or the card had already ended): the session
  then stays in the person's session list there until it idles out
  or they revoke it.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

## Functions

### get_clerk_cards

```rust
pub async fn get_clerk_cards(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
) -> Response
```

`GET /api/config/clerk`.

### post_clerk_inspect

```rust
pub async fn post_clerk_inspect(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Json<ClerkInspectBody>,
) -> Response
```

`POST /api/config/clerk/inspect`.

### post_clerk_start

```rust
pub async fn post_clerk_start(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    headers: HeaderMap,
    __arg3: Json<ClerkStartBody>,
) -> Response
```

`POST /api/config/clerk/start`.

### post_clerk_callback

```rust
pub async fn post_clerk_callback(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Json<ClerkCallbackBody>,
) -> Response
```

`POST /api/config/clerk/callback`: redeems the library's code with the
sign-in's verifier, seals the card and starts reading the person's
books. The pending sign-in is ended whatever the outcome; a failed one
is started again.

### post_clerk_sign_out

```rust
pub async fn post_clerk_sign_out(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Json<ClerkSignOutBody>,
) -> Response
```

`POST /api/config/clerk/sign-out`: ends a library card at the library
when it can be reached, then drops the card, the books read with it,
and the library from the list here whatever the library answered.

## Constants

### PENDING_CLERK_TTL

```rust
pub const PENDING_CLERK_TTL: Duration = _;
```

How long a started sign-in waits for the browser to come back.
