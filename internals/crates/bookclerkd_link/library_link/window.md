# bookclerkd_link::library_link::window

On a branch: reading the books of the library a link joined
(`control_plane::window_books`).

One [`WindowReader`](#windowreader) runs beside each link's client. It reads every page
of the library's books (`window.books`), each edition marked where it is
this install's person's, on each welcomed connection and every
[`WINDOW_POLL`](#window_poll). Each page is stored as it arrives; once the last one is
in, the books the read no longer named are dropped. A read cut short (a
lost connection, a refusal) keeps what the previous complete read left
and tries again on the next trigger. A link that is gone or no longer
active has its rows cleared, and a read that finds the link gone
between pages discards what it wrote.

The reader runs whatever the link's "Keep copies on this computer"
setting says: a branch always shows its library's books.

| Item | Kind | Summary |
| --- | --- | --- |
| [`WindowReader`](#windowreader) | struct | Reads one link's window books. |
| [`WindowRead`](#windowread) | enum | What one `WindowReader::read_once` did. |
| [`WINDOW_POLL`](#window_poll) | constant | Between reads while connected. |

## Structs

### WindowReader

```rust
pub struct WindowReader {
    pub library: LibraryStore,
    pub library_id: String,
    pub handle: HostClientHandle,
}
```

Reads one link's window books.

**Fields**

- `library`: This install's library.
- `library_id`: The library this link joined.
- `handle`: The link's client.

#### WindowReader::run

```rust
pub async fn run(self, shutdown: Receiver<bool>)
```

Runs reads until `shutdown` turns true.

#### WindowReader::clear_if_inactive

```rust
pub async fn clear_if_inactive(&self) -> Result<bool>
```

Clears the link's window books when it is gone or no longer
active. Needs no connection.

##### Returns

True when the link is gone or inactive (its books are cleared).

##### Errors

Returns a local read or write error.

#### WindowReader::read_once

```rust
pub async fn read_once(&self) -> Result<WindowRead>
```

One complete read of the library's books, or a clear when the link
is gone or inactive.

##### Errors

Returns an error when the library cannot be reached or refuses, or a
local read or write fails; the rows of the previous complete read
stay.

## Enums

### WindowRead

```rust
pub enum WindowRead {
    Inactive,
    Superseded,
    Read { stored: usize, dropped: u64 },
}
```

What one [`WindowReader::read_once`](#windowreaderread_once) did.

**Variants**

- `Inactive`: The link is gone or no longer active; its window books were
  cleared.
- `Superseded`: The link went while the read ran: what it wrote was discarded.
- `Read`: A complete read stored this many editions and dropped this many rows
  the library no longer names.
  - `stored`: Editions stored.
  - `dropped`: Rows dropped.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Constants

### WINDOW_POLL

```rust
pub const WINDOW_POLL: Duration = _;
```

Between reads while connected.
