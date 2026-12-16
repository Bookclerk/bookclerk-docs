# bookclerkd_link::clerk_link::person

On a clerk: keeping the card's person's own state in step with the
library (`docs/adr/person-state.md`).

A card bound to a local user (`bookclerk_library::control_plane::ClerkLink::person_user_id`, the Owner
who signed in) exchanges that user's person records with the library
over the clerk socket, on the person link `card:<library id>`
([`bookclerk_library::control_plane::clerk_card_person_link`](../../bookclerk_library/control_plane.md#clerk_card_person_link)). A pass runs on each connection, on every
`changed` frame naming the `person` topic, on each local commit to the
person tables, and every [`PERSON_POLL`](#person_poll), at most once every
[`PERSON_GAP`](#person_gap). It:

1. turns this install's change markers into records and pushes the
   records waiting for the card (`person.push`), a page at a time
   (at most [`MAX_CLERK_PERSON_BYTES`](../../bookclerk_node_proto/README.md#max_clerk_person_bytes) each), confirming each page once
   the library stored it;
2. pulls the records the library has for this clerk (`person.pull`),
   stores the newer ones and writes them into the person's tables, and
   confirms the page with the next pull.

The clerk names itself by this install's library id, so each clerk of
one person has its own queue on the library. Signing the card out, or
in as another person, forgets the person link here (and takes back
what it wrote), as leaving a library does on a branch.

A patron link ([`CardHolder::Patron`](README.md#cardholder)) runs the same pass for that
patron over the person link `patron:<library id>:<user id>`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`PERSON_POLL`](#person_poll) | constant | Between passes while connected, besides the library's `changed` frames and local commits. |
| [`PERSON_GAP`](#person_gap) | constant | Shortest time between the starts of two passes, so a busy library's `changed` frames fold into one pass. |

## Constants

### PERSON_POLL

```rust
pub const PERSON_POLL: Duration = _;
```

Between passes while connected, besides the library's `changed`
frames and local commits.

### PERSON_GAP

```rust
pub const PERSON_GAP: Duration = _;
```

Shortest time between the starts of two passes, so a busy library's
`changed` frames fold into one pass.
