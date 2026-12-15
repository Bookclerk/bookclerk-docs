# bookclerkd_core::catalog_lookup

On a library: asking the branches that joined it which of the works its
people are looking at they can supply (`control_plane::catalog_lookup`).

Each Discover candidate fetch ends with [`ask_branches_if_due`]: at most
once per [`ASK_INTERVAL`](#ask_interval) per daemon, the works of open wishes and
Discover candidates are asked about. Asking is idempotent (a question
already waiting, or answered within a day, is left alone), so the
interval only bounds the reads.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ask_branches_if_due`](#ask_branches_if_due) | function | Asks this library's branches about the works of open wishes and Discover candidates, when `ASK_INTERVAL` has passed since this daemon last did. A failure is logged and gives the slot back, so the next fetch asks again. |
| [`ASK_INTERVAL`](#ask_interval) | constant | Least time between two asks on one daemon. |

## Functions

### ask_branches_if_due

```rust
pub async fn ask_branches_if_due(library: &LibraryStore)
```

Asks this library's branches about the works of open wishes and Discover
candidates, when [`ASK_INTERVAL`](#ask_interval) has passed since this daemon last did.
A failure is logged and gives the slot back, so the next fetch asks
again.

## Constants

### ASK_INTERVAL

```rust
pub const ASK_INTERVAL: Duration = _;
```

Least time between two asks on one daemon.
