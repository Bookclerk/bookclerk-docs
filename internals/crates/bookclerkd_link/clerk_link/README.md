# bookclerkd_link::clerk_link

On a clerk: the libraries this install holds a library card for, and
the books it reads from them for its person.

A clerk signs in to a library as a person ([`api`]: Settings → Other libraries → Library
cards) and is not a node of it: it claims no work, runs none
of that library's plugins, and holds a card instead of node keys
(`bookclerk_control_plane::record_clerk_link`).

For every active clerk link, one [`ClerkReader`](#clerkreader) keeps the library's
clerk socket (`GET /api/clerk/v1/connect`) open with the card:

- on each connection, on every `changed` frame naming the `library`
  topic, and every [`READ_POLL`](#read_poll), it reads every page of the person's
  books (`books` → `books.page`) into the window books rows
  (`control_plane::window_books`), keyed by the library id,
  so "Your books in other libraries" merges them with those of window
  links. Once the last page is in, the books the read no longer named
  are dropped; a read cut short drops nothing.
- while the socket is welcomed, this install's acquires may ask the
  reader for the library's copy of a title (`copies`): it sends
  `copy.grant` and hands the acquire the `copy.granted` answer, or
  nothing when the library answers `error`. The library answers frames
  in the order they were asked, so each answer goes to the oldest
  frame still waiting for one.
- a library that ends the card (close [`CLOSE_UNAUTHORIZED`](../../bookclerkd_core/live.md#close_unauthorized), or 401 on
  the upgrade) signs the link out here: its card and books are dropped
  and the link stays listed as signed out, to sign in again.
- a lost connection is dialed again with a growing delay
  ([`RECONNECT_MIN`](#reconnect_min) to [`RECONNECT_MAX`](#reconnect_max)).

On a branch, a patron's own link to their account on a library the
branch joined ([`patrons`](patrons.md), `bookclerk_control_plane`'s patron
links) runs the same reader with [`CardHolder::Patron`]: it dials the
library's clerk socket with the patron's token at the branch link's
address and only keeps that patron's own state and Discover picks in
step. It reads no books and asks for no copies, and a link whose
branch link is gone is ended at the library and signed out here.

[`spawn_clerk_links`](#spawn_clerk_links) starts one reader per active link of the live
library (cards and patron links alike), starts readers for links
signed in later ([`notify_clerk_links_changed`](#notify_clerk_links_changed)), stops those signed
out, and restarts the set on the new store after a database swap.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ClerkReader`](#clerkreader) | struct | Reads one library's books for this install's person over its clerk socket. |
| [`CardHolder`](#cardholder) | enum | Whose card a reader dials with. |
| [`SessionEnd`](#sessionend) | enum | How one connection to the library ended. |
| [`notify_clerk_links_changed`](#notify_clerk_links_changed) | function | Tells the supervisor the clerk links changed (a sign-in or a sign-out here), so a reader starts or stops at once. |
| [`spawn_clerk_links`](#spawn_clerk_links) | function | Starts the clerk-link supervisor. |
| [`READ_POLL`](#read_poll) | constant | Between reads while connected, besides the library's `changed` frames. |
| [`RECONNECT_MIN`](#reconnect_min) | constant | First delay before a lost clerk socket is dialed again. |
| [`RECONNECT_MAX`](#reconnect_max) | constant | Longest delay between attempts to dial a clerk socket. |

## Modules

- [`api`](api.md): Operator API for library cards: Settings → Other libraries → Library cards and the "Sign in with a library card" wizard.
- [`linked_feed`](linked_feed.md): On a clerk: trading Discover feeds for the card's person with the library (`docs/adr/person-state.md`, *Linked recommendations*).
- [`patrons`](patrons.md): Patron API for patron links: Settings → Other libraries on a branch (`docs/adr/person-state.md`).
- [`person`](person.md): On a clerk: keeping the card's person's own state in step with the library (`docs/adr/person-state.md`).
- [`requests`](requests.md): On a clerk: asking a library this install holds a card for to get a copy of a book, from one of its branches or by downloading it on one of its own store accounts.
- [`stores`](stores.md): On a clerk: connecting store accounts on a library this install holds a card for.

## Structs

### ClerkReader

```rust
pub struct ClerkReader {
    pub library: LibraryStore,
    pub library_id: String,
    pub holder: CardHolder,
    pub daemon: Option<Arc<AppState>>,
}
```

Reads one library's books for this install's person over its clerk
socket.

**Fields**

- `library`: This install's library.
- `library_id`: The library the card is for.
- `holder`: Whose card: this install's, or a patron's (which reads no books and
  asks for no copies).
- `daemon`: The daemon, to queue the person's ranking after a feed exchange;
  `None` queues none.

#### ClerkReader::run

```rust
pub async fn run(self, shutdown: Receiver<bool>)
```

Dials the library until the link is signed out, gone, or `shutdown`
turns true.

#### ClerkReader::session

```rust
pub async fn session(&self, shutdown: &mut Receiver<bool>) -> Result<SessionEnd>
```

Dials the clerk socket once and serves it until it ends.

##### Errors

Returns an error when the card cannot be read, the library cannot
be reached or refuses (other than ending the card), it sends a frame
the clerk cannot read, or a local write fails.

## Enums

### CardHolder

```rust
pub enum CardHolder {
    Install,
    Patron(i64),
}
```

Whose card a reader dials with.

**Variants**

- `Install`: This install's library card (a clerk link), bound to the Owner who
  signed in.
- `Patron`: A patron's link to their own account on a library this branch
  joined; the local user id.

#### CardHolder::person_link

```rust
pub fn person_link(self, library_id: &str) -> String
```

The person link the card's state goes over here.

#### CardHolder::run_held

```rust
pub async fn run_held<T, F>(self, work: F) -> Result<T>
where
    F: Future<Output = Result<T>> + Send + 'static,
    T: Send + 'static,
```

Runs `work`, for a patron's card while holding patron links still
([`hold_patron_links`](../../bookclerk_control_plane/README.md#hold_patron_links)),
so a generation check and the local writes after it see no relink
or unlink in between. The held work runs in a task of its own that
owns the hold: if the reader is aborted meanwhile, the work still
runs to its end before a relink or unlink can start, since a
database call already sent finishes anyway. This install's card
needs no hold.

##### Errors

Returns `work`'s error, or the held task's panic.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### SessionEnd

```rust
pub enum SessionEnd {
    Shutdown,
    Inactive,
    SignedOut,
    Lost,
}
```

How one connection to the library ended.

**Variants**

- `Shutdown`: The reader was told to stop.
- `Inactive`: The link is gone or signed out here; nothing more to dial.
- `SignedOut`: The library ended the card; the link is now signed out.
- `Lost`: The connection was lost after it was welcomed; dial again soon.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### notify_clerk_links_changed

```rust
pub fn notify_clerk_links_changed()
```

Tells the supervisor the clerk links changed (a sign-in or a sign-out
here), so a reader starts or stops at once.

### spawn_clerk_links

```rust
pub fn spawn_clerk_links(state: Arc<AppState>)
```

Starts the clerk-link supervisor.

## Constants

### READ_POLL

```rust
pub const READ_POLL: Duration = _;
```

Between reads while connected, besides the library's `changed` frames.

### RECONNECT_MIN

```rust
pub const RECONNECT_MIN: Duration = _;
```

First delay before a lost clerk socket is dialed again.

### RECONNECT_MAX

```rust
pub const RECONNECT_MAX: Duration = _;
```

Longest delay between attempts to dial a clerk socket.
