# bookclerk_plugin_source_audible::catalog

Public Audible catalog helpers for Discover (`search_catalog` / expand / purchase).

Uses [`bookclerk_audible_catalog`](../bookclerk_audible_catalog/README.md) public catalog HTTP — no account required.

| Item | Kind | Summary |
| --- | --- | --- |
| [`search_catalog`](#search_catalog) | function | Search the public Audible catalog for Discover typeahead / paged browse. |
| [`expand_candidates`](#expand_candidates) | function | Expand author / series / narrator / series-ASIN candidates from a taste seed. |
| [`purchase_hint`](#purchase_hint) | function | Resolve a purchase / catalog URL (optionally with live price). |
| [`purchase_answer`](#purchase_answer) | function | Resolve a title's Audible product and price, with every listing a title search found. |
| [`purchase_answers`](#purchase_answers) | function | Resolves several titles, pricing them together, with each title search's records. |
| [`catalog_detail`](#catalog_detail) | function | The public catalog record for one ASIN (`catalogDetail` by product id): its bibliographic fields, cover and audio sample. |
| [`list_series`](#list_series) | function | One page of a series' books, by Audible's series ASIN, in series order, each placed in the series at its position. |
| [`list_author`](#list_author) | function | One page of an author's books, by Audible's author ASIN. |
| [`price_hint`](#price_hint) | function | The purchase hint a catalog `price` object makes, without its product. Public so the `audible_price` fuzz target and its replay test drive the code a price lookup runs. |
| [`TITLE_RECORDS`](#title_records) | constant | Most listings one title search answers as records. A page of cards stays within a couple of `PRICE_BATCH_ASINS` price requests. |
| [`PRICE_BATCH_ASINS`](#price_batch_asins) | constant | Most ASINs the public catalog prices in one `products` request. |
| [`RESOLVE_BUDGET`](#resolve_budget) | constant | How long `purchase_answers` spends on catalog searches for titles without an ASIN. Well under the host's 10 s batch deadline, so the price request for every resolved title still lands in time. |

## Functions

### search_catalog

```rust
pub async fn search_catalog(opts: &CatalogSearchOpts) -> Result<Vec<CatalogHit>>
```

Search the public Audible catalog for Discover typeahead / paged browse.

When `CatalogSearchOpts::field` is set, uses storefront-native filters
(`author=` / `narrator=` / series-name filter / Genres `category_id`) so facet
links return the right catalog slice. General queries use `keywords=` only
and preserve Audible relevance order (host merge soft-prefers language).

#### Errors

Returns an error when the operation fails.

### expand_candidates

```rust
pub async fn expand_candidates(seed: &ExpandSeed, limit: usize) -> Result<Vec<CatalogHit>>
```

Expand author / series / narrator / series-ASIN candidates from a taste seed.

The seed's series comes first, then its author's books (at most a
third of `limit`), the best sellers of its narrowest genres by other
authors (at most a third), the titles Audible's listeners also enjoyed, and
its narrator's books.

Soft-fails individual HTTP calls; budgets returned hits by `limit`.

#### Errors

Returns an error when the operation fails.

### purchase_hint

```rust
pub async fn purchase_hint(opts: &PurchaseHintOpts) -> Result<Option<SourcePurchaseHint>>
```

Resolve a purchase / catalog URL (optionally with live price).

The bare-hint form of [`purchase_answer`]: its pick, without the
title-search records.

#### Errors

As [`purchase_answer`](#purchase_answer).

### purchase_answer

```rust
pub async fn purchase_answer(opts: &PurchaseHintOpts) -> Result<PricedAnswer>
```

Resolve a title's Audible product and price, with every listing a title
search found.

- A known ASIN (the query's `asin`, else an ASIN-shaped `product_id`) is
  priced as it is, with no search. This is the exact ASIN lookup the
  store declares ([`bookclerk_storefront::PriceLookup::Asin`](../bookclerk_plugin_abi_wire/generated.md#pricelookup)).
- Otherwise the title and author are searched (the ISBN as keywords
  when that misses or there is no title), and up to [`TITLE_RECORDS`](#title_records)
  listings are returned as priced records, each with its own ASIN,
  credits and series, for the host to place. The first is also the
  store's pick, so a host that reads only the hint still gets one.

#### Errors

Returns [`SourceError::RateLimited`](../bookclerk_storefront/README.md#sourceerror) when Audible asks to slow down
while pricing. A failed search answers what else was found, marked
`incomplete` when that is nothing.

### purchase_answers

```rust
pub async fn purchase_answers(opts: &[PurchaseHintOpts]) -> Result<Vec<PricedAnswer>>
```

Resolves several titles, pricing them together, with each title
search's records.

Titles whose ASIN is known need no search. The rest are searched (as
[`purchase_answer`](#purchase_answer) does), four at a time, until
[`RESOLVE_BUDGET`](#resolve_budget) runs out; a title whose search did not finish by then
is answered as `incomplete`, so the host asks for it again. Then every ASIN
found (picks and records) is priced per marketplace, each query in its
own region, one catalog request per [`PRICE_BATCH_ASINS`](#price_batch_asins), so a page of
cards costs one or two price requests per region instead of one per
card.

#### Errors

Returns [`SourceError::RateLimited`](../bookclerk_storefront/README.md#sourceerror) when Audible asks to slow down;
a search that fails otherwise leaves that title `incomplete`.

### catalog_detail

```rust
pub async fn catalog_detail(product_id: &str) -> Result<Option<CatalogHit>>
```

The public catalog record for one ASIN (`catalogDetail` by product id):
its bibliographic fields, cover and audio sample.

#### Arguments

* `product_id` - The ASIN.

#### Returns

`None` when `product_id` is not an ASIN, or every marketplace answered
within eight seconds and none lists it.

#### Errors

Returns an error when no HTTP client can be built, or when no
marketplace listed the product and one of them failed or the eight
seconds ran out first, so the product's absence is not settled.

### list_series

```rust
pub async fn list_series(
    series_asin: &str,
    region: &str,
    page: u32,
    limit: u32,
) -> Result<EntityPage>
```

One page of a series' books, by Audible's series ASIN, in series order,
each placed in the series at its position.

#### Arguments

* `series_asin` - Audible's ASIN for the series.
* `region` - Marketplace (`us`, `uk`, ...).
* `page` - 1-based page.
* `limit` - Books per page; 0 is `ENTITY_PAGE`.

#### Errors

Returns [`SourceError::Api`](../bookclerk_storefront/README.md#sourceerror) when a catalog request fails.

### list_author

```rust
pub async fn list_author(
    author_asin: &str,
    name: Option<&str>,
    region: &str,
    page: u32,
    limit: u32,
) -> Result<EntityPage>
```

One page of an author's books, by Audible's author ASIN.

Audible's public catalog searches authors by name, so this searches by
the name the host knows and keeps only the books that credit the author
with that ASIN; without a name nothing can be listed.

#### Arguments

* `author_asin` - Audible's ASIN for the author.
* `name` - The author's name, as the host knows it.
* `region` - Marketplace (`us`, `uk`, ...).
* `page` - 1-based page.
* `limit` - Books per page; 0 is `ENTITY_PAGE`.

#### Errors

Returns [`SourceError::Api`](../bookclerk_storefront/README.md#sourceerror) when the catalog search fails.

### price_hint

```rust
pub fn price_hint(price: &Value) -> Option<SourcePurchaseHint>
```

The purchase hint a catalog `price` object makes, without its product.
Public so the `audible_price` fuzz target and its replay test drive the
code a price lookup runs.

#### Arguments

* `price` - The `price` object of one catalog product.

#### Returns

`None` when the object states no readable price.

## Constants

### TITLE_RECORDS

```rust
pub const TITLE_RECORDS: usize = 10;
```

Most listings one title search answers as records. A page of cards
stays within a couple of [`PRICE_BATCH_ASINS`](#price_batch_asins) price requests.

### PRICE_BATCH_ASINS

```rust
pub const PRICE_BATCH_ASINS: usize = 50;
```

Most ASINs the public catalog prices in one `products` request.

### RESOLVE_BUDGET

```rust
pub const RESOLVE_BUDGET: Duration = _;
```

How long [`purchase_answers`](#purchase_answers) spends on catalog searches for titles
without an ASIN. Well under the host's 10 s batch deadline, so the price
request for every resolved title still lands in time.
