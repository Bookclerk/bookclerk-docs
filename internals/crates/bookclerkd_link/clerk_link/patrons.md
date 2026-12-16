# bookclerkd_link::clerk_link::patrons

Patron API for patron links: Settings → Account → Linked libraries on a
branch (`docs/adr/person-state.md`).

The branch's link to a library keeps the state of one person in step:
the Owner who ran the join. Any other patron links their own account
on that library here, so their listening, wishes, follows and ratings
follow them too:

- `GET /api/me/linked-libraries`: the libraries this branch joined and,
  for each, whether the signed-in patron's state follows them there.
- `POST /api/me/linked-libraries/start` `{library_id}`: reads the
  library again at the branch link's address (it must still be the
  library the branch joined, with the same pinned certificate), makes
  the PKCE verifier and `state`, keeps them in memory for
  [`PENDING_PATRON_TTL`](#pending_patron_ttl), and answers the authorize URL with the scope
  [`bookclerk_node_proto::PERSON_SYNC_SCOPE`](../../bookclerk_node_proto/README.md#person_sync_scope). The redirect URI is this
  branch's own [`PATRON_CALLBACK_PATH`](../../bookclerk_node_proto/README.md#patron_callback_path).
- `POST /api/me/linked-libraries/callback` `{code, state, error?}`: the
  browser came back. The daemon matches `state` to the patron's pending
  link, redeems the code with the verifier only it holds, seals the
  token, and starts the patron's reader
  ([`super::CardHolder::Patron`](README.md#cardholder)).
- `POST /api/me/linked-libraries/unlink` `{library_id}`: deletes the
  token and what crossed on the link here first, then ends the link's
  session at the library when it can be reached.

The bodies are read by `bookclerk-node-proto`'s checked parsers
([`parse_patron_link_library`](../../bookclerk_node_proto/README.md#parse_patron_link_library), [`parse_patron_link_callback`](../../bookclerk_node_proto/README.md#parse_patron_link_callback)), which
the `patron_link_request` fuzz target drives too.

Every route is for a signed-in patron, about their own links only; the
operator session has no person and gets 403 `user_required`. When the
branch leaves a library, every patron link to it ends too
(`retire_patron_links_of`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`LinkedLibraryView`](#linkedlibraryview) | struct | One library this branch joined, as the patron's list shows it. |
| [`LinkedLibraries`](#linkedlibraries) | struct | JSON body for `GET /api/me/linked-libraries`. |
| [`LinkStartBody`](#linkstartbody) | struct | `POST /api/me/linked-libraries/start` body. |
| [`LinkStarted`](#linkstarted) | struct | JSON body for `POST /api/me/linked-libraries/start`. |
| [`LinkCallbackBody`](#linkcallbackbody) | struct | `POST /api/me/linked-libraries/callback` body. |
| [`UnlinkBody`](#unlinkbody) | struct | `POST /api/me/linked-libraries/unlink` body. |
| [`Unlinked`](#unlinked) | struct | JSON body for `POST /api/me/linked-libraries/unlink`. |
| [`LinkedLibraryState`](#linkedlibrarystate) | enum | Whether a patron's state follows them to one library. |
| [`get_linked_libraries`](#get_linked_libraries) | function | `GET /api/me/linked-libraries`. |
| [`post_linked_library_start`](#post_linked_library_start) | function | `POST /api/me/linked-libraries/start`. |
| [`post_linked_library_callback`](#post_linked_library_callback) | function | `POST /api/me/linked-libraries/callback`: redeems the library's code with the link's verifier, seals the token and starts keeping the patron's state in step. The pending link is ended whatever the outcome. |
| [`post_linked_library_unlink`](#post_linked_library_unlink) | function | `POST /api/me/linked-libraries/unlink`: deletes the token and what crossed on the patron's link here, then asks the library to end the link's session when it can be reached. |
| [`PENDING_PATRON_TTL`](#pending_patron_ttl) | constant | How long a started link waits for the browser to come back. |

## Structs

### LinkedLibraryView

```rust
pub struct LinkedLibraryView {
    pub library_id: String,
    pub name: String,
    pub state: LinkedLibraryState,
    pub display_name: Option<String>,
    pub linked_at: Option<String>,
}
```

One library this branch joined, as the patron's list shows it.

**Fields**

- `library_id`: The library id.
- `name`: What this branch calls the library (the host of its address).
- `state`: Whether the patron's state follows them there.
- `display_name`: The patron's display name on the library, once linked.
- `linked_at`: RFC 3339 time of the link, once linked.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### LinkedLibraries

```rust
pub struct LinkedLibraries {
    pub libraries: Vec<LinkedLibraryView>,
}
```

JSON body for `GET /api/me/linked-libraries`.

**Fields**

- `libraries`: The libraries this branch joined, by id.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### LinkStartBody

```rust
pub struct LinkStartBody {
    /* private fields */
}
```

`POST /api/me/linked-libraries/start` body.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### LinkStarted

```rust
pub struct LinkStarted {
    pub authorize_url: String,
    pub expires_in_secs: u64,
}
```

JSON body for `POST /api/me/linked-libraries/start`.

**Fields**

- `authorize_url`: The library's sign-in URL to open in the browser.
- `expires_in_secs`: Seconds the pending link stays valid.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### LinkCallbackBody

```rust
pub struct LinkCallbackBody {
    /* private fields */
}
```

`POST /api/me/linked-libraries/callback` body.

Implements: `ComposeSchema`, `Deserialize<'de>`, `ToSchema`

### UnlinkBody

```rust
pub struct UnlinkBody {
    /* private fields */
}
```

`POST /api/me/linked-libraries/unlink` body.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### Unlinked

```rust
pub struct Unlinked {
    pub library_id: String,
    pub library_signed_out: bool,
}
```

JSON body for `POST /api/me/linked-libraries/unlink`.

**Fields**

- `library_id`: The library unlinked.
- `library_signed_out`: True when the library confirmed the link's session is gone there.
  False when it gave no such confirmation (it could not be reached,
  or the link had already ended): a session it still holds stays in
  the patron's session list there until it idles out or they sign it
  out.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

## Enums

### LinkedLibraryState

```rust
pub enum LinkedLibraryState {
    Linked,
    SignedOut,
    NotLinked,
    ThisBranch,
}
```

Whether a patron's state follows them to one library.

**Variants**

- `Linked`: The patron linked their account there; their state follows them.
- `SignedOut`: The patron linked it once and the library ended it; link again.
- `NotLinked`: Not linked.
- `ThisBranch`: The branch's own link binds the patron, so their state already
  follows them; there is nothing to link.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

## Functions

### get_linked_libraries

```rust
pub async fn get_linked_libraries(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
) -> Response
```

`GET /api/me/linked-libraries`.

### post_linked_library_start

```rust
pub async fn post_linked_library_start(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    headers: HeaderMap,
    body: Body,
) -> Response
```

`POST /api/me/linked-libraries/start`.

### post_linked_library_callback

```rust
pub async fn post_linked_library_callback(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    headers: HeaderMap,
    body: Body,
) -> Response
```

`POST /api/me/linked-libraries/callback`: redeems the library's code
with the link's verifier, seals the token and starts keeping the
patron's state in step. The pending link is ended whatever the outcome.

### post_linked_library_unlink

```rust
pub async fn post_linked_library_unlink(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    headers: HeaderMap,
    body: Body,
) -> Response
```

`POST /api/me/linked-libraries/unlink`: deletes the token and what
crossed on the patron's link here, then asks the library to end the
link's session when it can be reached.

## Constants

### PENDING_PATRON_TTL

```rust
pub const PENDING_PATRON_TTL: Duration = _;
```

How long a started link waits for the browser to come back.
