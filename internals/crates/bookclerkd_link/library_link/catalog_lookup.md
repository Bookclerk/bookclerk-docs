# bookclerkd_link::library_link::catalog_lookup

On a branch: answering the catalog questions of the library it joined
(`control_plane::catalog_lookup`).

One [`CatalogAnswerer`](#cataloganswerer) runs beside each link's client. On every
welcomed connection, on each `catalog.asked` wake, and every
[`LOOKUP_POLL`](#lookup_poll), it pulls the questions waiting for this branch
(`catalog.questions`), answers them from this install's own library
([`answer_questions`]: the owner's books, and the members' while the
link's "List my members' books" setting is on and they did not opt
out), and sends the answers back (`catalog.found`). With "Share this
branch's books" off it answers that it has none of them. Questions name
works
by identifier only, and answers name no account, user or other library.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CatalogAnswerer`](#cataloganswerer) | struct | Answers one link's catalog questions. |
| [`LOOKUP_POLL`](#lookup_poll) | constant | Between pulls while connected, in case a wake was missed. |

## Structs

### CatalogAnswerer

```rust
pub struct CatalogAnswerer {
    pub library: LibraryStore,
    pub library_id: String,
    pub handle: HostClientHandle,
}
```

Answers one link's catalog questions.

**Fields**

- `library`: This install's library.
- `library_id`: The library this link joined.
- `handle`: The link's client.

#### CatalogAnswerer::run

```rust
pub async fn run(self, shutdown: Receiver<bool>)
```

Runs passes until `shutdown` turns true.

#### CatalogAnswerer::answer_once

```rust
pub async fn answer_once(&self) -> Result<usize>
```

Pulls and answers question batches until none is left (or
`MAX_BATCHES_PER_PASS`).

##### Returns

How many questions were answered.

##### Errors

Returns an error when the library cannot be reached or refuses, or
a local read fails.

## Constants

### LOOKUP_POLL

```rust
pub const LOOKUP_POLL: Duration = _;
```

Between pulls while connected, in case a wake was missed.
