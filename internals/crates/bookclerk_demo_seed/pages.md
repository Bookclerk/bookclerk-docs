# bookclerk_demo_seed::pages

Baking the text and pictures of the pages a visitor opens from a book:
its authors and its series.

bookclerkd reads a person's biography and picture (and a series' text)
from the store that lists them, when their page is opened or in a slow
background fill. A demo container lives half an hour on a quarter of a
CPU, so the bake reads them instead: with bookclerkd stopped, after the
seed, `--fill-pages` asks each storefront about every author and series
of the books the library holds or wishes for ([`fill_pages`](#fill_pages)).

Only the first page of each is read. It carries the
store's text and picture and up to
[`bookclerk_discover::FILL_PAGE_SIZE`](../bookclerk_discover/README.md#fill_page_size) books, plenty for a demo; a
prolific author's whole catalog would only grow the image, the
embedding step and every query a container runs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`FillPagesReport`](#fillpagesreport) | struct | What `fill_pages` read. |
| [`fill_pages`](#fill_pages) | function | Reads the store text and picture of every author and series of the held and wished books, and pools the books each store's first page lists. |
| [`FILL_BUDGET`](#fill_budget) | constant | Longest all storefronts together may take; authors and series not reached by then are read by the container whose visitor opens them. |

## Structs

### FillPagesReport

```rust
pub struct FillPagesReport {
    pub filled: usize,
    pub pictures: usize,
    pub left: usize,
}
```

What [`fill_pages`](#fill_pages) read.

**Fields**

- `filled`: Authors and series whose page text is stored.
- `pictures`: How many of them came with a picture.
- `left`: Authors and series a store failed on, or that were not reached.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

## Functions

### fill_pages

```rust
pub async fn fill_pages(
    store: &LibraryStore,
    sources: &[Arc<dyn ContentSource>],
    budget: Duration,
) -> Result<FillPagesReport>
```

Reads the store text and picture of every author and series of the held
and wished books, and pools the books each store's first page lists.

Best effort towards the stores: one that fails, asks to slow down or
runs past `budget` leaves its remaining pages for the container.

#### Arguments

* `store` - The seeded library, with its books' listings pooled under
  the stores' own author and series ids.
* `sources` - The deployed storefronts.
* `budget` - Longest the whole fill may take.

#### Returns

How many pages were read, and how many were left.

#### Errors

Returns an error when a library read or write fails.

## Constants

### FILL_BUDGET

```rust
pub const FILL_BUDGET: Duration = _;
```

Longest all storefronts together may take; authors and series not
reached by then are read by the container whose visitor opens them.
