# bookclerkd_link::library_link::person_sync

On a branch: keeping its Owner's own state in step with the library it
joined (`docs/adr/person-state.md`).

One [`PersonSync`](#personsync) runs beside each link's client, for the person the
link is bound to (the Owner who ran the join,
`LibraryLink::person_user_id`).
On every welcomed connection, when this install commits a change to a
person's state or a record waiting to go out (the `person` commit
topic, local or heard from another node of this library), on each
`person.changed` wake, and every [`PERSON_POLL`](#person_poll), it:

1. turns this install's change markers into records and pushes the
   records waiting for this link (`person.push`), a page at a time,
   confirming each page once the library stored it;
2. pulls the records the library has for this branch (`person.pull`),
   stores the newer ones, and writes them into the person's tables,
   then confirms the page with the next pull.

Records the library sends are forwarded onward to this install's other
links (its own branches, other libraries it joined) only when they were
newer than what it held, so a copy that changes nothing stops here.

| Item | Kind | Summary |
| --- | --- | --- |
| [`PersonSync`](#personsync) | struct | Keeps one link's person in step. |
| [`library_link`](#library_link) | function | The person link of a branch's link to the library `library_id`. |
| [`PERSON_POLL`](#person_poll) | constant | Between passes while connected, in case a signal or wake was missed. |

## Structs

### PersonSync

```rust
pub struct PersonSync {
    pub library: LibraryStore,
    pub library_id: String,
    pub handle: HostClientHandle,
}
```

Keeps one link's person in step.

**Fields**

- `library`: This install's library.
- `library_id`: The library this link joined.
- `handle`: The link's client.

#### PersonSync::run

```rust
pub async fn run(self, shutdown: Receiver<bool>)
```

Runs passes until `shutdown` turns true.

#### PersonSync::sync_once

```rust
pub async fn sync_once(&self) -> Result<(usize, usize)>
```

One push and one pull.

##### Returns

How many records were pushed and how many pulled.

##### Errors

Returns an error when the library cannot be reached or refuses, or
a local read or write fails.

## Functions

### library_link

```rust
pub fn library_link(library_id: &str) -> String
```

The person link of a branch's link to the library `library_id`.

## Constants

### PERSON_POLL

```rust
pub const PERSON_POLL: Duration = _;
```

Between passes while connected, in case a signal or wake was missed.
