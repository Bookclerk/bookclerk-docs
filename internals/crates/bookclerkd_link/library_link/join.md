# bookclerkd_link::library_link::join

Operator API for joining a library from the web UI, and for leaving one
(the welcome screen, the Join wizard and its "I have an invite" tab, and
Settings → Branches → Leave library).

- `GET /api/config/join`: whether this is a fresh install (no Owner,
  no Administrator, no library link, no library card), and the links it
  has.
- `POST /api/config/join/inspect` `{address}`: reads the library's
  `GET /api/node/v1/info` from this daemon (never from the browser)
  under the transport policy; a self-signed library's fingerprint comes
  back for the operator to confirm.
- `POST /api/config/join/start` `{address, fingerprint?, branch_name?,
  shared branch?}`: reads the library again, checks the confirmed fingerprint,
  makes the PKCE verifier, `state` and node keys, keeps them sealed in a
  pending join (10 minutes), and answers the authorize URL to send the
  browser to. The redirect URI is this install's own `/join/callback`.
  With `shared_branch: true` the sign-in also offers to join as a shared branch; only an
  empty install may ([`bookclerk_node_client::install_problem`](../../bookclerk_node_client/README.md#install_problem)).
  With `{from_card}` instead of an address, the branch replaces this
  install's library card for that library: the address and pin come
  from the card, and the branch name defaults to the card's.
- `POST /api/config/join/callback` `{code, state, connection?}`: the
  browser came back. The daemon matches `state` to its pending join and
  redeems the code with the verifier only it holds. As a branch it
  records the link and starts its client at once; a library card this
  install held for the library is signed out, as the branch replaces it
  (`replaced_card` says whether that worked; if it did not, the card
  stays listed and the branch stands; an invite join does the same). As a shared branch (only for
  a pending join that offered it, and only while the install is still
  empty) it opens the sealed bootstrap with the node key, checks the
  library's database guest is installed here, writes the bootstrap as
  this install's own (`[database]`, `master.key` wrapped with this
  install's password, `node-identity.json`), answers, and restarts on it
  ([`crate::restart`](../../bookclerkd_core/restart.md)): this install is then a shared node of the
  library.
- `POST /api/config/join/invite` `{link}`: joins with a pasted branch
  invite; the link is used once and not kept.
- `POST /api/config/join/leave` `{library_id}`: Leave library.
- `GET /api/config/join/sharing`: the libraries this install is a
  branch of, with their sharing and work settings.
- `POST /api/config/join/sharing` `{library_id, share_books,
  include_branches, work_for_members?, keep_member_copies?,
  list_members_books?, keep_copies?}`: Settings → Branches' "Share this
  branch's books with *library*" and "Include books from my own
  branches" (the catalog sync reports them to the library at once),
  "Download for other members of *library*" and "Keep copies of other
  members' books", which the link's client claims and copies under from
  its next consent check, "List my members' books to *library*", which
  the next catalog lookup answer follows, and "Keep copies on this
  computer" (whether the branch takes the library's copies of its
  person's books; it takes the library's work either way).

Inspect and start refuse a library whose ancestry names this library's
own library id (409 `join_cycle`), so a tree of libraries never loops;
a branch's redeem checks it again before the code is spent.

- `GET /api/config/join/window`: the libraries this install is a branch
  of (active links), those it holds an active library card for
  (`crate::clerk_link`), and their books, merged by work, each edition
  marked where it is this install's person's.

The sharing and window routes are for the operator or an Owner (the stored role is
read on every call; anyone else gets 403); all the others are
operator-only. Answers carrying a URL with `state` are
`Cache-Control: no-store`; nothing secret is logged.

| Item | Kind | Summary |
| --- | --- | --- |
| [`JoinStatus`](#joinstatus) | struct | JSON body for `GET /api/config/join`. |
| [`InspectedLibraryView`](#inspectedlibraryview) | struct | A library as `POST /api/config/join/inspect` saw it. |
| [`InspectedLibraryResponse`](#inspectedlibraryresponse) | struct | JSON body for `POST /api/config/join/inspect`. |
| [`JoinStarted`](#joinstarted) | struct | JSON body for `POST /api/config/join/start`. |
| [`BranchJoined`](#branchjoined) | struct | JSON body once this install joined a library as a branch. |
| [`ReplacedCard`](#replacedcard) | struct | The library card a branch join replaced. |
| [`BroughtConnectionsView`](#broughtconnectionsview) | struct | The store connections a library sent with its person, as this install kept them. |
| [`SharedBranchJoined`](#sharedbranchjoined) | struct | JSON body once this install joined a library as a shared branch. |
| [`LeaveStarted`](#leavestarted) | struct | JSON body once leaving a library started. |
| [`SharingSettings`](#sharingsettings) | struct | JSON body for `GET /api/config/join/sharing`. |
| [`SharingChanged`](#sharingchanged) | struct | JSON body after `POST /api/config/join/sharing`. |
| [`OriginMismatch`](#originmismatch) | struct | `409 origin_mismatch`: the library's canonical address is not the one the join was started with. An `crate::http_error::ErrorDetail` that also carries the address to use. |
| [`InspectBody`](#inspectbody) | struct | `POST /api/config/join/inspect` body. |
| [`StartBody`](#startbody) | struct | `POST /api/config/join/start` body. |
| [`CallbackBody`](#callbackbody) | struct | `POST /api/config/join/callback` body. |
| [`InviteBody`](#invitebody) | struct | `POST /api/config/join/invite` body. |
| [`LeaveBody`](#leavebody) | struct | `POST /api/config/join/leave` body. |
| [`WindowEditionView`](#windoweditionview) | struct | One edition in `WindowBooks`, and the library that holds it. |
| [`WindowRequestView`](#windowrequestview) | struct | How a clerk asks a library for a copy of one edition in `WindowBooks`. |
| [`WindowEntryView`](#windowentryview) | struct | One work in `WindowBooks`: every edition its libraries hold for the person. |
| [`WindowQuery`](#windowquery) | struct | Optional bounded selection for linked works. |
| [`WindowBooks`](#windowbooks) | struct | JSON body for `GET /api/config/join/window`. |
| [`JoinCompleted`](#joincompleted) | enum | JSON body once a join completed: as a branch, or as a shared branch. |
| [`InstallKind`](#installkind) | enum | What this install is set up as. |
| [`get_join_status`](#get_join_status) | function | `GET /api/config/join`. |
| [`post_join_inspect`](#post_join_inspect) | function | `POST /api/config/join/inspect`. |
| [`post_join_start`](#post_join_start) | function | `POST /api/config/join/start`. |
| [`post_join_callback`](#post_join_callback) | function | `POST /api/config/join/callback`: redeems the library's code with the sign-in's sealed verifier and keys. The pending sign-in is kept when the redeem fails for a reason a retry can fix (answered as 502 `join_retry`; the page offers Try again with the same code), and ended on success, refusal, or anything else. |
| [`post_join_invite`](#post_join_invite) | function | `POST /api/config/join/invite`: join with a pasted branch invite. The link is redeemed once and dropped; it is never logged or echoed. A library slower than `REDEEM_TIMEOUT` is answered 504 `join_pending` while the join carries on and starts its client when it lands. |
| [`post_join_leave`](#post_join_leave) | function | `POST /api/config/join/leave`: Leave library. The leave runs on its own task, so a request cut short (the client gone, or the API deadline) still records it once the library has been told. |
| [`post_join_capacity`](#post_join_capacity) | function | `POST /api/config/join/capacity`: Settings → Branches' job cap for one library this install is a branch of. The operator or an Owner (verified from the stored role); anyone else gets 403. The running link's share changes at once: its claims stop at the new share and its next heartbeat reports the library the new part of the machine. Jobs it already runs finish. |
| [`get_join_sharing`](#get_join_sharing) | function | `GET /api/config/join/sharing`: Settings → Branches for the operator or an Owner: every library this install is a branch of, with its two sharing settings (`{libraries: [...]}`). |
| [`post_join_sharing`](#post_join_sharing) | function | `POST /api/config/join/sharing`: Settings → Branches' sharing and work settings for one library this install is a branch of (the two book-sharing settings, the two work settings, and optionally "List my members' books"). The operator or an Owner (verified from the stored role); anyone else gets 403. |
| [`get_join_window`](#get_join_window) | function | `GET /api/config/join/window`: "Books in other libraries" for the operator or an Owner: every book of each library this install is a branch of, or holds a library card for, merged by work, each edition marked when it is this install's person's (`{libraries, cards, books}`). |

## Structs

### JoinStatus

```rust
pub struct JoinStatus {
    pub fresh: bool,
    pub has_owner: bool,
    pub shared_branch_eligible: bool,
    pub shared_branch_problem: Option<String>,
    pub default_branch_name: String,
    pub links: Vec<LibraryLinkView>,
}
```

JSON body for `GET /api/config/join`.

**Fields**

- `fresh`: Whether this install has no users, no libraries and no library cards
  yet.
- `has_owner`: Whether an Owner (or legacy administrator) exists here.
- `shared_branch_eligible`: Whether this install could still join a library as a shared branch.
- `shared_branch_problem`: Why it cannot join as a shared branch, when it cannot.
- `default_branch_name`: The name a join is offered under by default (this machine's name).
- `links`: Every library this install is a branch of, with whether its client runs.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### InspectedLibraryView

```rust
pub struct InspectedLibraryView {
    pub library_id: String,
    pub library_name: String,
    pub origin: String,
    pub transport: String,
    pub enrollment: bool,
    pub fingerprint: Option<String>,
    pub needs_fingerprint: bool,
    pub library_key: LibraryKey,
}
```

A library as `POST /api/config/join/inspect` saw it.

**Fields**

- `library_id`: The library id.
- `library_name`: A name to show for the library.
- `origin`: Its canonical origin.
- `transport`: The node API transport mode (`acme`, `proxy`, `self_signed`, `loopback`).
- `enrollment`: Whether it lets new branches join.
- `fingerprint`: The SPKI fingerprint to confirm (self-signed libraries only).
- `needs_fingerprint`: Whether the operator must confirm `fingerprint` before joining.
- `library_key`: The library's own identity key, which this install pins when it
  joins. A person can compare it with the library's Settings →
  Branches page.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### InspectedLibraryResponse

```rust
pub struct InspectedLibraryResponse {
    pub library: InspectedLibraryView,
}
```

JSON body for `POST /api/config/join/inspect`.

**Fields**

- `library`: What the library said about itself.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### JoinStarted

```rust
pub struct JoinStarted {
    pub authorize_url: String,
    pub library: InspectedLibraryView,
    pub branch_name: String,
    pub shared_branch_offered: bool,
    pub expires_in_secs: u64,
}
```

JSON body for `POST /api/config/join/start`.

**Fields**

- `authorize_url`: The library's sign-in URL to open in the browser.
- `library`: What the library said about itself.
- `branch_name`: The name this install asked to join as.
- `shared_branch_offered`: Whether joining as a shared branch was offered.
- `expires_in_secs`: Seconds the pending sign-in stays valid.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### BranchJoined

```rust
pub struct BranchJoined {
    pub library: LibraryLinkView,
    pub library_name: Option<String>,
    pub running: bool,
    pub connections: Option<BroughtConnectionsView>,
    pub replaced_card: Option<ReplacedCard>,
}
```

JSON body once this install joined a library as a branch.

**Fields**

- `library`: The new link.
- `library_name`: The library's name, when the join came from a sign-in (not an invite link).
- `running`: Whether the link's client is running now.
- `connections`: What became of the store connections the library's user chose to
  bring to this branch; left out when none came.
- `replaced_card`: Set when this install held a library card for the library: the
  branch replaced it. Whether the card is gone here and whether the
  library ended its session are in [`ReplacedCard`](#replacedcard). Left out when
  there was none.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### ReplacedCard

```rust
pub struct ReplacedCard {
    pub card_removed: bool,
    pub library_signed_out: bool,
}
```

The library card a branch join replaced.

**Fields**

- `card_removed`: Whether the card was dropped here. False when it could not be read
  or dropped: it is then still listed under Library cards, and the
  person signs it out there. The branch join stands either way.
- `library_signed_out`: Whether the library ended the card's session too. False when it
  could not be reached, or the card was not dropped here.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### BroughtConnectionsView

```rust
pub struct BroughtConnectionsView {
    pub offered: usize,
    pub added: usize,
    pub already_here: usize,
    pub taken: usize,
    pub failed: usize,
    pub not_kept: Option<&'static str>,
}
```

The store connections a library sent with its person, as this install
kept them.

**Fields**

- `offered`: How many came with the join.
- `added`: How many are now connected here for the person.
- `already_here`: How many the person had already connected here (left as they are).
- `taken`: How many are connected to someone else here (left as they are).
- `failed`: How many could not be kept: no secret came with them, or their
  write failed.
- `not_kept`: Why none were kept, when none were: `not_allowed` (this install's
  operator does not let the person connect store accounts),
  `no_owner` (no single Owner here to keep them for) or `failed`.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### SharedBranchJoined

```rust
pub struct SharedBranchJoined {
    pub connection: &'static str,
    pub library_id: String,
    pub node_id: String,
    pub library_name: String,
    pub database: String,
    pub master_key_wrapped: bool,
    pub restarting: bool,
}
```

JSON body once this install joined a library as a shared branch.

**Fields**

- `connection`: Always `shared_branch`.
- `library_id`: The library id.
- `node_id`: The node id the library minted for this install.
- `library_name`: The library's name.
- `database`: The database plugin this install now runs (`postgres`).
- `master_key_wrapped`: Whether the shared master key was wrapped with this install's password.
- `restarting`: Always `true`: the daemon restarts as a shared node right after answering.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### LeaveStarted

```rust
pub struct LeaveStarted {
    pub library: LibraryLinkView,
    pub owner_notified: bool,
}
```

JSON body once leaving a library started.

**Fields**

- `library`: The link, now `left`.
- `owner_notified`: Whether the library was told (otherwise it notices the missed heartbeats).

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### SharingSettings

```rust
pub struct SharingSettings {
    pub libraries: Vec<LibraryLinkView>,
}
```

JSON body for `GET /api/config/join/sharing`.

**Fields**

- `libraries`: Every library this install is a branch of, with its sharing and work settings.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### SharingChanged

```rust
pub struct SharingChanged {
    pub library: LibraryLinkView,
}
```

JSON body after `POST /api/config/join/sharing`.

**Fields**

- `library`: The link with its settings as stored now.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### OriginMismatch

```rust
pub struct OriginMismatch {
    pub error: &'static str,
    pub detail: String,
    pub origin: String,
}
```

`409 origin_mismatch`: the library's canonical address is not the one
the join was started with. An `crate::http_error::ErrorDetail` that
also carries the address to use.

**Fields**

- `error`: Always `origin_mismatch`.
- `detail`: Why, naming the address to join with instead.
- `origin`: The library's canonical origin, to join with instead.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### InspectBody

```rust
pub struct InspectBody {
    /* private fields */
}
```

`POST /api/config/join/inspect` body.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### StartBody

```rust
pub struct StartBody {
    /* private fields */
}
```

`POST /api/config/join/start` body.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### CallbackBody

```rust
pub struct CallbackBody {
    /* private fields */
}
```

`POST /api/config/join/callback` body.

Implements: `ComposeSchema`, `Deserialize<'de>`, `ToSchema`

### InviteBody

```rust
pub struct InviteBody {
    /* private fields */
}
```

`POST /api/config/join/invite` body.

Implements: `ComposeSchema`, `Deserialize<'de>`, `ToSchema`

### LeaveBody

```rust
pub struct LeaveBody {
    /* private fields */
}
```

`POST /api/config/join/leave` body.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### WindowEditionView

```rust
pub struct WindowEditionView {
    pub library_id: String,
    pub owner_origin: String,
    pub store: String,
    pub marketplace: String,
    pub product_id: String,
    pub formats: Vec<String>,
    pub title: String,
    pub subtitle: Option<String>,
    pub authors: Option<String>,
    pub narrators: Option<String>,
    pub series: Option<String>,
    pub series_index: Option<String>,
    pub length_minutes: Option<i64>,
    pub yours: bool,
    pub request: Option<WindowRequestView>,
}
```

One edition in [`WindowBooks`](#windowbooks), and the library that holds it.

**Fields**

- `library_id`: The library (parent library id) that holds it.
- `owner_origin`: The library's origin.
- `store`: The store's plain id.
- `marketplace`: Lower-cased store marketplace; empty when the store has none.
- `product_id`: The store's product id.
- `formats`: Formats that library has (`audio`, `pdf`); empty when unknown.
- `title`: The edition's title.
- `subtitle`: Subtitle, when known.
- `authors`: Authors as one display string, when known.
- `narrators`: Narrators as one display string, when known.
- `series`: Series name, when known.
- `series_index`: Position in the series, when known.
- `length_minutes`: Length in minutes, when known.
- `yours`: True when this install's person holds it there through a store
  account of their own; false for a book only other people there
  hold.
- `request`: How to ask the library for a copy of this edition
  (`POST /api/config/clerk/request`): set when this install holds a
  card for the library and the library holds no copy, while one of
  its branches lists it (`from` is `branch`) or one of its own store
  accounts holds it (`from` is `library`). Absent otherwise.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### WindowRequestView

```rust
pub struct WindowRequestView {
    pub work_id: String,
    pub from: ClerkRequestFrom,
}
```

How a clerk asks a library for a copy of one edition in [`WindowBooks`](#windowbooks).

**Fields**

- `work_id`: The library's own work id to ask for.
- `from`: Where the copy would come from.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### WindowEntryView

```rust
pub struct WindowEntryView {
    pub key: String,
    pub work_id: Option<String>,
    pub editions: Vec<WindowEditionView>,
}
```

One work in [`WindowBooks`]: every edition its libraries hold for the person.

**Fields**

- `key`: A key that stays the same while the entry's editions do.
- `work_id`: The work of this install's own library the entry was placed on, by
  identifier; absent when none was.
- `editions`: The editions, in library then store order; the first names the entry.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### WindowQuery

```rust
pub struct WindowQuery {
    /* private fields */
}
```

Optional bounded selection for linked works.

The parameters pick one of three modes, in this order of precedence:

1. **Attachments**: `work_ids` is present. The answer holds the linked
   editions attached to those local works and no `next_cursor`; every
   other parameter is ignored. A list with no ids (empty, or only
   commas) answers the links alone.
2. **Pages**: any of `after`, `limit`, `sort`, `q`, `library_id`, `host` or
   `yours` is present. The answer is one keyset page (40 entries unless
   `limit` says otherwise) in `sort` order, filtered by `library_id`,
   `host` and `yours`, with `next_cursor` while more remain.
3. **Legacy**: no parameter. The answer is the whole merged view, by
   title, with no cursor.

Implements: `Default`, `Deserialize<'de>`, `IntoParams`

### WindowBooks

```rust
pub struct WindowBooks {
    pub revision: Option<String>,
    pub libraries: Vec<LibraryLinkView>,
    pub cards: Vec<ClerkLinkView>,
    pub next_cursor: Option<String>,
    pub books: Vec<WindowEntryView>,
}
```

JSON body for `GET /api/config/join/window`.

**Fields**

- `revision`: Opaque revision shared by pages and attachments for the same authorized inventory.
  Omitted for the full legacy view or when the read could not establish a stable revision.
- `libraries`: The libraries this install is an active branch of.
- `cards`: The libraries this install holds an active library card for.
- `next_cursor`: Exclusive key for the next page; omitted at the end.
- `books`: Linked works selected by the request: the ordered page, attachments for the
  requested ids, or every linked work in title order for the full legacy view.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

## Enums

### JoinCompleted

```rust
pub enum JoinCompleted {
    Branch(BranchJoined),
    SharedBranch(SharedBranchJoined),
}
```

JSON body once a join completed: as a branch, or as a shared branch.

**Variants**

- `Branch`: Joined as a branch; the link's client starts at once.
- `SharedBranch`: Joined as a shared branch: this install restarts as a shared node of the library.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### InstallKind

```rust
pub enum InstallKind {
    Fresh,
    Clerk,
    Branch,
}
```

What this install is set up as.

**Variants**

- `Fresh`: Nobody set it up yet: no Owner or Administrator, no library joined
  and no library card.
- `Clerk`: A client of other libraries only: it holds a library card, and
  nothing of its own.
- `Branch`: A branch: a library of its own, or a branch of another one.

#### InstallKind::of

```rust
pub fn of(has_owner: bool, joined: bool, holds_card: bool) -> Self
```

The kind of an install with what the arguments say it has.

##### Arguments

* `has_owner` - An Owner or Administrator exists here.
* `joined` - It is a branch of another library.
* `holds_card` - It holds a library card.

#### InstallKind::read

```rust
pub async fn read(library: &LibraryStore) -> Result<Self>
```

Reads what the install over `library` is set up as.

##### Errors

Returns an error when the library database cannot be read.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### get_join_status

```rust
pub async fn get_join_status(__arg0: State<Arc<AppState>>) -> Response
```

`GET /api/config/join`.

### post_join_inspect

```rust
pub async fn post_join_inspect(
    __arg0: State<Arc<AppState>>,
    __arg1: Json<InspectBody>,
) -> Response
```

`POST /api/config/join/inspect`.

### post_join_start

```rust
pub async fn post_join_start(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
    __arg2: Json<StartBody>,
) -> Response
```

`POST /api/config/join/start`.

### post_join_callback

```rust
pub async fn post_join_callback(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
    __arg2: Json<CallbackBody>,
) -> Response
```

`POST /api/config/join/callback`: redeems the library's code with the
sign-in's sealed verifier and keys. The pending sign-in is kept when the
redeem fails for a reason a retry can fix (answered as 502
`join_retry`; the page offers Try again with the same code), and ended
on success, refusal, or anything else.

### post_join_invite

```rust
pub async fn post_join_invite(
    __arg0: State<Arc<AppState>>,
    __arg1: Json<InviteBody>,
) -> Response
```

`POST /api/config/join/invite`: join with a pasted branch invite. The
link is redeemed once and dropped; it is never logged or echoed. A
library slower than `REDEEM_TIMEOUT` is answered 504 `join_pending`
while the join carries on and starts its client when it lands.

### post_join_leave

```rust
pub async fn post_join_leave(
    __arg0: State<Arc<AppState>>,
    __arg1: Json<LeaveBody>,
) -> Response
```

`POST /api/config/join/leave`: Leave library. The leave runs on its own
task, so a request cut short (the client gone, or the API deadline)
still records it once the library has been told.

### post_join_capacity

```rust
pub async fn post_join_capacity(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Json<CapacityBody>,
) -> Response
```

`POST /api/config/join/capacity`: Settings → Branches' job cap for one
library this install is a branch of. The operator or an Owner (verified
from the stored role); anyone else gets 403. The running link's share
changes at once: its claims stop at the new share and its next
heartbeat reports the library the new part of the machine. Jobs it
already runs finish.

### get_join_sharing

```rust
pub async fn get_join_sharing(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
) -> Response
```

`GET /api/config/join/sharing`: Settings → Branches for the operator or
an Owner: every library this install is a branch of, with its two
sharing settings (`{libraries: [...]}`).

### post_join_sharing

```rust
pub async fn post_join_sharing(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Json<SharingBody>,
) -> Response
```

`POST /api/config/join/sharing`: Settings → Branches' sharing and work
settings for one library this install is a branch of (the two
book-sharing settings, the two work settings, and optionally "List my
members' books"). The operator or
an Owner (verified from the stored role); anyone else gets 403.

### get_join_window

```rust
pub async fn get_join_window(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    query: Result<Query<WindowQuery>, QueryRejection>,
) -> Response
```

`GET /api/config/join/window`: "Books in other libraries" for the
operator or an Owner: every book of each library this install is a
branch of, or holds a library card for, merged by work, each edition marked when it
is this install's person's (`{libraries, cards, books}`).

With no query parameters the response includes every linked work. With
`work_ids` it includes only attachments for those exact ids, regardless
of paging or filtering options, and omits `next_cursor`. Any other listed
parameter, including `sort` alone, requests a page of up to 40 entries
by default.
