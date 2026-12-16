# bookclerkd_link::clerk_link::requests

On a clerk: asking a library this install holds a card for to get a
copy of a book, from one of its branches or by downloading it on one of
its own store accounts.

`POST /api/config/clerk/request` `{library_id, work_id, from, node_id?}`
sends one of the library's own member routes with the library card, as
the person's browser session there would: `POST /api/branch-requests`
when `from` is `branch`, `POST /api/download-requests` when it is
`library`. The library decides everything: whether the person's member
controls allow it, whether a branch it trusts lists the work (and which
branch is asked), or whether one of its accounts holds it.
The clerk reads only the status of the answer, never its body, so
nothing the library writes is parsed here; the request's progress shows
on the library like any other member request.

The work id is the library's own (the grouping key its pages and its
Discover and search answers name), never one of this install's.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ClerkRequestBody`](#clerkrequestbody) | struct | `POST /api/config/clerk/request` body. |
| [`ClerkRequestSent`](#clerkrequestsent) | struct | JSON body for `POST /api/config/clerk/request`. |
| [`ClerkRequestFrom`](#clerkrequestfrom) | enum | Where a clerk's request asks the library to get a copy from. |
| [`post_clerk_request`](#post_clerk_request) | function | `POST /api/config/clerk/request`: asks a library this install holds a card for, with the card, to get a copy of a book: from one of its branches (`from` `branch`) or by downloading it on one of its own store accounts (`from` `library`). |

## Structs

### ClerkRequestBody

```rust
pub struct ClerkRequestBody {
    /* private fields */
}
```

`POST /api/config/clerk/request` body.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### ClerkRequestSent

```rust
pub struct ClerkRequestSent {
    pub library_id: String,
}
```

JSON body for `POST /api/config/clerk/request`.

**Fields**

- `library_id`: The library that took the request.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

## Enums

### ClerkRequestFrom

```rust
pub enum ClerkRequestFrom {
    Branch,
    Library,
}
```

Where a clerk's request asks the library to get a copy from.

**Variants**

- `Branch`: One of the library's branches lists the book; the library asks it
  to send the book.
- `Library`: One of the library's own store accounts holds the book; the library
  downloads it.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

## Functions

### post_clerk_request

```rust
pub async fn post_clerk_request(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Json<ClerkRequestBody>,
) -> Response
```

`POST /api/config/clerk/request`: asks a library this install holds a
card for, with the card, to get a copy of a book: from one of its
branches (`from` `branch`) or by downloading it on one of its own store
accounts (`from` `library`).

Only an active Owner of this install, or its operator, may send it: the
request goes out with this install's library card.
