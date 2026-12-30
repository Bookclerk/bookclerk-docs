# bookclerk_audible_catalog

Unauthenticated Audible catalog HTTP: keyword, author, narrator, series
and genre search, plus ratings and reviews, from the public
`api.audible{tld}` catalog. No Audible login is involved there; the
[`personal`](personal.md) module only builds and parses the bodies of the signed
personal-state calls (position, finished marks, the account holder's own
ratings and review, their wishlist), which the guest sends itself.

The Audible storefront guest uses it for Discover search, expand and
purchase hints; host enrichment (`bookclerk-enrich`) uses it to match
titles from other stores to an ASIN. It links only the plugin SDK's HTTP
client and `bookclerk-storefront`, so the guest does not pull in the host's
library stack.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CatalogPrice`](#catalogprice) | struct | List, sale and member prices from the Audible catalog `price` object. |
| [`CatalogProduct`](#catalogproduct) | struct | One Audible catalog product (public search hit). |
| [`CatalogRating`](#catalograting) | struct | Community ratings from a single Audible catalog product (`response_groups=rating`). |
| [`CatalogReview`](#catalogreview) | struct | One customer review from Audible's public catalog reviews endpoint. |
| [`CatalogReviewsPage`](#catalogreviewspage) | struct | One page of helpful Audible customer reviews (public; no account). |
| [`ContributorProfile`](#contributorprofile) | struct | What Audible says about an author itself. |
| [`GenreRung`](#genrerung) | struct | One rung of an Audible genre ladder. |
| [`SeriesListing`](#serieslisting) | struct | A series as Audible's catalog lists it: its own text and its books. |
| [`CatalogError`](#catalogerror) | enum | Failures talking to the public Audible catalog. |
| [`CatalogList`](#cataloglist) | enum | Which product list of an Audible catalog answer to read. |
| [`CatalogReviewsSort`](#catalogreviewssort) | enum | Audible catalog reviews sort (`MostHelpful` or `MostRecent`). |
| [`marketplace_for_languages`](#marketplace_for_languages) | function | The marketplace a browser's `Accept-Language` points to. |
| [`parse_catalog_price`](#parse_catalog_price) | function | Reads a catalog `price` object: what everyone pays, what members pay when that differs, the list price a sale lowers, and the price in credits. |
| [`catalog_origin`](#catalog_origin) | function | The public catalog's origin for a marketplace, without a trailing slash (`https://api.audible.co.uk` for `uk`). |
| [`fetch_audible_catalog_rating`](#fetch_audible_catalog_rating) | function | Fetch Audible community ratings for one ASIN (public catalog; no account). |
| [`fetch_audible_catalog_reviews`](#fetch_audible_catalog_reviews) | function | Fetch a short list of helpful Audible customer reviews (public; no account). |
| [`fetch_audible_catalog_reviews_page`](#fetch_audible_catalog_reviews_page) | function | Paginated Audible catalog reviews (`page` is 1-based). |
| [`fetch_audible_catalog_reviews_page_at`](#fetch_audible_catalog_reviews_page_at) | function | `fetch_audible_catalog_reviews_page` against the catalog at `origin`. |
| [`fetch_contributor`](#fetch_contributor) | function | What Audible says about the author `author_asin` names. |
| [`fetch_products_by_asins`](#fetch_products_by_asins) | function | Looks titles up by ASIN in the public catalog, with their genre ladders and audio sample. |
| [`fetch_series_listing`](#fetch_series_listing) | function | The series `series_asin` names, with its books in series order. |
| [`genre_ladders`](#genre_ladders) | function | Reads a product's or library item's `category_ladders` whole. |
| [`is_audible_podcast_product`](#is_audible_podcast_product) | function | True for Audible podcast shows / episodes (`content_type` / delivery type). |
| [`is_series_placeholder_product`](#is_series_placeholder_product) | function | True for a placeholder product Audible files under a series ahead of a real edition: its publisher reads `ZZZ – Series Advisor Placeholder`, or its release date is in year 2199 or later (Audible uses 2199-12-31 and 2200-01-01). It is no title anyone can buy or hold, so catalog answers leave it out. |
| [`normalize_region`](#normalize_region) | function | Normalize a marketplace string to an Audible / Audnexus `region` value. |
| [`normalize_review_body`](#normalize_review_body) | function | Normalize review text for clients: decode HTML entities and preserve Audible guided questionnaire JSON (`[{ type, question, id, answer }, …]`) so the UI can render Q&A sections. Unrelated JSON arrays are left unchanged. |
| [`parse_catalog_products`](#parse_catalog_products) | function | Parses one Audible catalog answer into its titles, without any I/O. |
| [`parse_contributor`](#parse_contributor) | function | Reads a contributor reply (`contributor`) into the author's profile. |
| [`parse_series_listing`](#parse_series_listing) | function | Reads a series product reply (`product`) into its text and books. |
| [`product_cover_url`](#product_cover_url) | function | The cover URL of a catalog product or library item: its `product_images` entry (keys are pixel sizes as strings) closest to 500 px. |
| [`public_http_client`](#public_http_client) | function | Shared HTTP client for public metadata calls. |
| [`region_locale`](#region_locale) | function | The locale a marketplace's own pages use, which the contributor reply needs to pick the biography's language. |
| [`region_tld`](#region_tld) | function | Map marketplace / region code to Audible API TLD (AudioBookshelf `regionMap`). |
| [`resolve_genre_category_id`](#resolve_genre_category_id) | function | Map a genre display name to an Audible `category_id` under the Genres root. |
| [`search_catalog_asins`](#search_catalog_asins) | function | Search the public Audible catalog by title/author; returns ASINs (relevance order). |
| [`search_catalog_by_genre_name`](#search_catalog_by_genre_name) | function | Resolve an Audible Genres browse-node id for a category display name, then list products. |
| [`search_catalog_by_narrator`](#search_catalog_by_narrator) | function | Narrator-focused public catalog search. |
| [`search_catalog_by_series_asin`](#search_catalog_by_series_asin) | function | List products in an Audible series by parent series ASIN (public catalog). |
| [`search_catalog_by_series_name`](#search_catalog_by_series_name) | function | Keyword/title search, then keep products whose series name matches `series`. |
| [`search_catalog_keywords`](#search_catalog_keywords) | function | Keyword catalog search (e.g. ISBN) — useful when title search misses a hit. |
| [`search_catalog_products`](#search_catalog_products) | function | Public Audible catalog search returning product metadata (not just ASINs). |
| [`search_catalog_products_ex`](#search_catalog_products_ex) | function | Public catalog search with optional narrator, series ASIN, and/or category filters. |
| [`search_catalog_products_ex2`](#search_catalog_products_ex2) | function | Like `search_catalog_products_ex` with optional `category_id` and result cap. |
| [`search_catalog_products_paged`](#search_catalog_products_paged) | function | Paged public catalog search with explicit `products_sort_by` and optional rating. |
| [`search_catalog_products_paged_at`](#search_catalog_products_paged_at) | function | `search_catalog_products_paged` against the catalog at `origin`. |
| [`search_catalog_products_rich`](#search_catalog_products_rich) | function | Same as `search_catalog_products` but requests list price / category ladders. |
| [`search_catalog_storefront`](#search_catalog_storefront) | function | Storefront catalog search (`GET /1.0/catalog/search`) — the same index the Storefront catalog search (`GET /1.0/catalog/search`) — the same index the Audible website uses. |
| [`search_category_bestsellers_at`](#search_category_bestsellers_at) | function | The best-selling titles filed in one Audible category node, such as a leaf genre (*Alternate History*) a title's ladder ends in. |
| [`search_similar_products`](#search_similar_products) | function | Titles Audible lists as similar to one title (its "listeners also enjoyed" recommendations), from the public catalog. |
| [`search_similar_products_at`](#search_similar_products_at) | function | `search_similar_products` against a given catalog origin, such as a test server. |
| [`is_valid_asin`](#is_valid_asin) | function | True when `s` (trimmed) has the shape of an Audible ASIN: ten ASCII letters or digits. |
| [`Result`](#result) | type alias | Result alias for catalog lookups. |
| [`MARKETPLACES`](#marketplaces) | constant | Every Audible marketplace code the reader can answer, matching the sign-in page's choices. |

## Modules

- [`personal`](personal.md): The account holder's own state on Audible (listening position, finished marks, star ratings, review and wishlist), read from and written to Audible's signed API by the `audible` guest's `readPersonalState`, `writePersonalState` and `listWantedTitles` (`docs/adr/store-personal-state.md`).

## Structs

### CatalogPrice

```rust
pub struct CatalogPrice {
    pub currency: String,
    pub list_cents: Option<i64>,
    pub list_label: Option<String>,
    pub member_cents: Option<i64>,
    pub member_label: Option<String>,
    pub terms: OfferTerms,
}
```

List, sale and member prices from the Audible catalog `price` object.

**Fields**

- `currency`: ISO 4217 code from `list_price` / `lowest_price`, defaulting to USD.
- `list_cents`: What someone who is not a member pays, in minor units: the sale price
  while a sale runs, else the list price.
- `list_label`: Formatted list price (`$25.22`) when list cents are known.
- `member_cents`: Member price in minor units when distinct from list.
- `member_label`: Formatted member price when member cents are known.
- `terms`: The list price a sale lowers, and the price in credits.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### CatalogProduct

```rust
pub struct CatalogProduct {
    pub asin: String,
    pub title: Option<String>,
    pub authors: Option<String>,
    pub narrators: Option<String>,
    pub series: Option<String>,
    pub series_asin: Option<String>,
    pub series_sequence: Option<String>,
    pub cover_url: Option<String>,
    pub subtitle: Option<String>,
    pub description: Option<String>,
    pub publisher: Option<String>,
    pub length_minutes: Option<i64>,
    pub published_at: Option<String>,
    pub categories: Option<String>,
    pub genre_roots: Vec<String>,
    pub genre_ladders: Vec<Vec<GenreRung>>,
    pub language: Option<String>,
    pub isbn: Option<String>,
    pub is_abridged: Option<bool>,
    pub price: Option<CatalogPrice>,
    pub rating_overall: Option<f64>,
    pub rating_count: Option<i64>,
    pub is_explicit: Option<bool>,
    pub sample_url: Option<String>,
    pub author_asins: Vec<(String, String)>,
}
```

One Audible catalog product (public search hit).

**Fields**

- `asin`: Audible / Amazon ASIN when this edition is sold on Audible.
- `title`: Display title as shown on the storefront or library card.
- `authors`: Comma-separated author names when the storefront provides them.
- `narrators`: Comma-separated narrator names when known.
- `series`: Series name when the title belongs to a named series.
- `series_asin`: Parent series ASIN when the catalog returns series metadata.
- `series_sequence`: Series sequence / position when present (string form from Audible).
- `cover_url`: Cover URL from `product_images` when the `media` response group is present.
- `subtitle`: Optional subtitle when the catalog distinguishes it from the title.
- `description`: Publisher summary / blurb (`product_extended_attrs`).
- `publisher`: Publisher imprint as reported by the catalog.
- `length_minutes`: Audiobook runtime in whole minutes when known.
- `published_at`: Publication date string from the catalog (ISO or storefront format).
- `categories`: Genre / subject labels (`;`-separated).
- `genre_roots`: The top-level genre of each of the title's genre ladders
  (`Science Fiction & Fantasy`, `Children's Audiobooks`), each once,
  in ladder order; empty when the catalog gave no ladders. Unlike
  [`Self::categories`](#catalogproduct), which joins every rung, this tells an adult
  "Action & Adventure" from a children's one.
- `genre_ladders`: The title's genre ladders whole, each broadest first, with Audible's
  category node ids; empty when the catalog gave no ladders.
- `language`: BCP-47 / storefront language code (`en`, `de`, …) when known.
- `isbn`: The edition's ISBN as the catalog's `isbn` attribute (in
  `product_attrs`) reports it, digits and a final `X` only; `None` when
  the catalog gives none or the value is not ten or thirteen of them.
  Audible gives one for many publisher titles, the same audio ISBN
  other stores list, so the host can tell their listings are one
  recording.
- `is_abridged`: Whether this edition is abridged, from the catalog's `format_type`
  (`abridged` / `unabridged`); `None` when it gave no format the
  parser knows.
- `price`: What it costs when the `price` response group is present.
- `rating_overall`: Overall community rating when the `rating` response group is present.
- `rating_count`: Count of star ratings (`rating.num_ratings`) when present.
- `is_explicit`: Audible's adult flag (`is_adult_product`, in `product_attrs`):
  `Some(true)` for explicit content, `None` when the reply omits it.
- `sample_url`: Public `https` URL of the title's audio sample (`sample_url`, sent
  only with the `sample` response group, which by-ASIN lookups ask
  for); `None` when the reply has none or it is not an absolute
  `https` URL.
- `author_asins`: Each credited author's name with Audible's author ASIN, in billing
  order, for the authors the reply gives one (`authors[].asin`).

Implements: `Clone`, `Debug`, `PartialEq`

### CatalogRating

```rust
pub struct CatalogRating {
    pub overall: Option<f64>,
    pub performance: Option<f64>,
    pub story: Option<f64>,
    pub num_ratings: Option<i64>,
    pub num_reviews: Option<i64>,
}
```

Community ratings from a single Audible catalog product (`response_groups=rating`).

Kept off bulk Discover catalog calls (see `CATALOG_RESPONSE_GROUPS`); use from
title-detail paths only.

**Fields**

- `overall`: Aggregate star rating across listeners.
- `performance`: Narration / performance sub-score.
- `story`: Story / content sub-score.
- `num_ratings`: Total number of ratings contributing to the averages.
- `num_reviews`: Total number of written reviews when distinct from ratings.

Implements: `Clone`, `Debug`, `PartialEq`

### CatalogReview

```rust
pub struct CatalogReview {
    pub id: Option<String>,
    pub title: Option<String>,
    pub body: String,
    pub author_name: Option<String>,
    pub overall_rating: Option<i64>,
    pub performance_rating: Option<i64>,
    pub story_rating: Option<i64>,
    pub submitted_at: Option<String>,
}
```

One customer review from Audible's public catalog reviews endpoint.

**Fields**

- `id`: Stable identifier for this item.
- `title`: Display title as shown on the storefront or library card.
- `body`: Full review text from the storefront.
- `author_name`: Display name of the review author on the storefront.
- `overall_rating`: Overall star rating for this review when present.
- `performance_rating`: Narration sub-rating for this review when present.
- `story_rating`: Story sub-rating for this review when present.
- `submitted_at`: When the review was submitted (storefront timestamp string).

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### CatalogReviewsPage

```rust
pub struct CatalogReviewsPage {
    pub reviews: Vec<CatalogReview>,
    pub page: u32,
    pub page_size: usize,
    pub has_more: bool,
    pub sort_by: CatalogReviewsSort,
}
```

One page of helpful Audible customer reviews (public; no account).

**Fields**

- `reviews`: Review rows on this page.
- `page`: 1-based page index for this reviews / list request.
- `page_size`: Maximum number of items returned in this page.
- `has_more`: When true, another page is available by incrementing [`Self::page`](#catalogreviewspage).
- `sort_by`: Remote sort key for reviews (`most_helpful`, `most_recent`, …).

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ContributorProfile

```rust
pub struct ContributorProfile {
    pub name: Option<String>,
    pub biography: Option<String>,
    pub image_url: Option<String>,
}
```

What Audible says about an author itself.

**Fields**

- `name`: The author's name as Audible prints it in the asked locale.
- `biography`: The author's biography as plain text; blank lines separate
  paragraphs.
- `image_url`: Absolute `https` address of the author's photo.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### GenreRung

```rust
pub struct GenreRung {
    pub id: Option<String>,
    pub name: String,
}
```

One rung of an Audible genre ladder.

**Fields**

- `id`: Audible's category node id for the rung, when the catalog gave one.
- `name`: The rung's name as Audible prints it ("Epic"), trimmed and never
  empty.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### SeriesListing

```rust
pub struct SeriesListing {
    pub title: Option<String>,
    pub description: Option<String>,
    pub image_url: Option<String>,
    pub books: Vec<(String, Option<String>)>,
}
```

A series as Audible's catalog lists it: its own text and its books.

**Fields**

- `title`: The series title.
- `description`: The series' summary.
- `image_url`: The series' artwork.
- `books`: The series' books in series order: ASIN and the position label.

Implements: `Clone`, `Debug`, `Default`, `PartialEq`

## Enums

### CatalogError

```rust
pub enum CatalogError {
    Http(String),
    RateLimited(Option<String>),
}
```

Failures talking to the public Audible catalog.

**Variants**

- `Http`: The HTTP client could not be built, the request failed, or the
  response did not decode; the message says which.
- `RateLimited`: Audible answered 429: slow down, for the `Retry-After` it sent
  (its raw header value) when it sent one.

Implements: `Debug`, `Display`, `Error`

### CatalogList

```rust
pub enum CatalogList {
    Products,
    SimilarProducts,
}
```

Which product list of an Audible catalog answer to read.

**Variants**

- `Products`: `products`, the list a search (`/1.0/catalog/products`,
  `/1.0/catalog/search`) answers with.
- `SimilarProducts`: `similar_products`, the list `/1.0/catalog/products/{asin}/sims`
  answers with.

#### CatalogList::key

```rust
pub fn key(self) -> &'static str
```

The JSON key of this list in the answer's top-level object.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### CatalogReviewsSort

```rust
pub enum CatalogReviewsSort {
    MostHelpful,
    MostRecent,
}
```

Audible catalog reviews sort (`MostHelpful` or `MostRecent`).

**Variants**

- `MostHelpful`: Sort reviews by helpfulness (storefront default).
- `MostRecent`: Sort reviews by newest submission first.

#### CatalogReviewsSort::as_str

```rust
pub fn as_str(self) -> &'static str
```

Returns the wire / FourCC string form of this value.

#### CatalogReviewsSort::parse

```rust
pub fn parse(raw: &str) -> Self
```

Parses this value from its wire string form.

##### Arguments

* `raw` - String `raw` for this call.

##### Returns

Updated `Self` for chaining.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### marketplace_for_languages

```rust
pub fn marketplace_for_languages(header: &str) -> Option<&'static str>
```

The marketplace a browser's `Accept-Language` points to.

Takes the first language tag, in the header's order and ignoring
weights, that names a known marketplace: by its first two-letter region
subtag (`en-GB` is `uk`, `de-AT` is `de`), else by its language alone
(`ja` is `jp`). Tags split on `-` or `_`.

#### Arguments

* `header` - The `Accept-Language` value, as the browser sent it.

#### Returns

One of [`MARKETPLACES`](#marketplaces), or `None` when no tag names one.

### parse_catalog_price

```rust
pub fn parse_catalog_price(price: &Value) -> Option<CatalogPrice>
```

Reads a catalog `price` object: what everyone pays, what members pay when
that differs, the list price a sale lowers, and the price in credits.

#### Arguments

* `price` - The `price` object of one catalog product.

#### Returns

`None` when the object states no readable price.

### catalog_origin

```rust
pub fn catalog_origin(region: &str) -> String
```

The public catalog's origin for a marketplace, without a trailing slash
(`https://api.audible.co.uk` for `uk`).

#### Arguments

* `region` - Marketplace / region code (`us`, `uk`, …); an unknown code
  gets the US origin.

#### Returns

The origin to pass to [`fetch_products_by_asins`](#fetch_products_by_asins).

### fetch_audible_catalog_rating

```rust
pub async fn fetch_audible_catalog_rating(
    http: &Client,
    asin: &str,
    region: &str,
) -> Result<Option<CatalogRating>>
```

Fetch Audible community ratings for one ASIN (public catalog; no account).

#### Arguments

* `http` - `http` input for this call.
* `asin` - Optional Audible / Amazon ASIN.
* `region` - Marketplace / region code (`us`, `uk`, …).

#### Returns

On success, the inner `Option<CatalogRating>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### fetch_audible_catalog_reviews

```rust
pub async fn fetch_audible_catalog_reviews(
    http: &Client,
    asin: &str,
    region: &str,
    limit: usize,
) -> Result<Vec<CatalogReview>>
```

Fetch a short list of helpful Audible customer reviews (public; no account).

Convenience wrapper around [`fetch_audible_catalog_reviews_page`](#fetch_audible_catalog_reviews_page) (page 1).
`limit` is clamped to `1..=50` (Audible's reviews endpoint max).

#### Arguments

* `http` - `http` input for this call.
* `asin` - Optional Audible / Amazon ASIN.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `limit` - Maximum number of results to return.

#### Returns

On success, the inner `Vec<CatalogReview>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### fetch_audible_catalog_reviews_page

```rust
pub async fn fetch_audible_catalog_reviews_page(
    http: &Client,
    asin: &str,
    region: &str,
    page: u32,
    page_size: usize,
    sort_by: CatalogReviewsSort,
) -> Result<CatalogReviewsPage>
```

Paginated Audible catalog reviews (`page` is 1-based).

#### Arguments

* `http` - `http` input for this call.
* `asin` - Optional Audible / Amazon ASIN.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `page` - Numeric `page` value for this call.
* `page_size` - Maximum items to return in this page.
* `sort_by` - `sort_by` input for this call.

#### Returns

On success, the inner `CatalogReviewsPage` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### fetch_audible_catalog_reviews_page_at

```rust
pub async fn fetch_audible_catalog_reviews_page_at(
    http: &Client,
    origin: &str,
    asin: &str,
    page: u32,
    page_size: usize,
    sort_by: CatalogReviewsSort,
) -> Result<CatalogReviewsPage>
```

[`fetch_audible_catalog_reviews_page`](#fetch_audible_catalog_reviews_page) against the catalog at `origin`.

#### Arguments

* `http` - Client from [`public_http_client`](#public_http_client).
* `origin` - Catalog origin without a trailing slash
  ([`catalog_origin`](#catalog_origin)).
* `asin` - The title's ASIN.
* `page` - 1-based page.
* `page_size` - Reviews per page (1 to 50).
* `sort_by` - Order of the reviews.

#### Returns

The page's reviews. Audible names no total, so a full page says more
follow; the page after the last one is then empty.

#### Errors

Returns an error when the request fails or the answer is not JSON.

### fetch_contributor

```rust
pub async fn fetch_contributor(
    http: &Client,
    origin: &str,
    region: &str,
    author_asin: &str,
) -> Result<Option<ContributorProfile>>
```

What Audible says about the author `author_asin` names.

#### Arguments

* `http` - Public catalog client.
* `origin` - Catalog origin for the marketplace ([`catalog_origin`](#catalog_origin)).
* `region` - Marketplace, which picks the biography's language.
* `author_asin` - Audible's ASIN for the author.

#### Returns

`None` when the ASIN is invalid or Audible does not know it.

#### Errors

Returns the request or parse error.

### fetch_products_by_asins

```rust
pub async fn fetch_products_by_asins(
    http: &Client,
    origin: &str,
    asins: &[&str],
) -> Result<Vec<CatalogProduct>>
```

Looks titles up by ASIN in the public catalog, with their genre ladders
and audio sample.

#### Arguments

* `http` - Client from [`public_http_client`](#public_http_client).
* `origin` - Catalog origin without a trailing slash, from
  [`catalog_origin`](#catalog_origin) (or a test server).
* `asins` - ASINs to look up; values that are not ASINs are skipped.

#### Returns

The titles the catalog knows, in its order; none when no value is an ASIN.

#### Errors

Returns an error when the request fails or the answer is not JSON.

### fetch_series_listing

```rust
pub async fn fetch_series_listing(
    http: &Client,
    origin: &str,
    series_asin: &str,
) -> Result<Option<SeriesListing>>
```

The series `series_asin` names, with its books in series order.

#### Arguments

* `http` - Public catalog client.
* `origin` - Catalog origin for the marketplace ([`catalog_origin`](#catalog_origin)).
* `series_asin` - Audible's ASIN for the series.

#### Returns

`None` when the ASIN is invalid or names no series with books.

#### Errors

Returns the request or parse error.

### genre_ladders

```rust
pub fn genre_ladders(p: &Value) -> Vec<Vec<GenreRung>>
```

Reads a product's or library item's `category_ladders` whole.

Each ladder is either `{"ladder": [rung, …]}` or a bare rung array; a
rung is `{"id": "…", "name": "…"}`. Rungs without a name are skipped,
ladders left empty are dropped, and a ladder repeating an earlier one is
dropped.

#### Arguments

* `p` - The product or library item JSON.

#### Returns

The ladders, each broadest first, in the order Audible lists them.

### is_audible_podcast_product

```rust
pub fn is_audible_podcast_product(p: &Value) -> bool
```

True for Audible podcast shows / episodes (`content_type` / delivery type).

#### Arguments

* `p` - `p` input for this call.

#### Returns

`true` when the predicate holds.

### is_series_placeholder_product

```rust
pub fn is_series_placeholder_product(p: &Value) -> bool
```

True for a placeholder product Audible files under a series ahead of a
real edition: its publisher reads `ZZZ – Series Advisor Placeholder`, or
its release date is in year 2199 or later (Audible uses 2199-12-31 and
2200-01-01). It is no title anyone can buy or hold, so catalog answers
leave it out.

#### Arguments

* `p` - One product object of a catalog or library answer.

#### Returns

`true` when the product is a series placeholder.

### normalize_region

```rust
pub fn normalize_region(region: &str) -> String
```

Normalize a marketplace string to an Audible / Audnexus `region` value.

#### Arguments

* `region` - Marketplace / region code (`us`, `uk`, …).

#### Returns

String result for this operation.

### normalize_review_body

```rust
pub fn normalize_review_body(body: &str) -> String
```

Normalize review text for clients: decode HTML entities and preserve Audible
guided questionnaire JSON (`[{ type, question, id, answer }, …]`) so the UI
can render Q&A sections. Unrelated JSON arrays are left unchanged.

#### Arguments

* `body` - HTTP request body bytes.

#### Returns

String result for this operation.

### parse_catalog_products

```rust
pub fn parse_catalog_products(
    body: &[u8],
    list: CatalogList,
) -> Result<Vec<CatalogProduct>>
```

Parses one Audible catalog answer into its titles, without any I/O.

The bytes come from the store, so this is the boundary the
`audible_catalog` fuzz target drives. Rows that are podcasts or carry no
ASIN are dropped; an answer without the list (or whose list is not an
array) has no titles.

#### Arguments

* `body` - The answer body as the store sent it.
* `list` - Which product list to read.

#### Returns

The titles of the list, in the store's order.

#### Errors

Returns [`CatalogError::Http`](#catalogerror) when the body is not JSON.

### parse_contributor

```rust
pub fn parse_contributor(contributor: &Value) -> ContributorProfile
```

Reads a contributor reply (`contributor`) into the author's profile.

The biography keeps its line breaks as `\n`, at most one blank line in a
row, and drops other control characters. The photo is kept only when it
looks like an absolute `https` URL.

#### Arguments

* `contributor` - The `contributor` object of the reply.

#### Returns

The profile; every field is absent when the reply has none of them.

### parse_series_listing

```rust
pub fn parse_series_listing(product: &Value) -> Option<SeriesListing>
```

Reads a series product reply (`product`) into its text and books.

Children are the `relationships` whose `relationship_to_product` is
`child` and `relationship_type` is `series`, ordered by their numeric
`sort` (then as listed); a child without a valid ASIN is skipped.

#### Arguments

* `product` - The `product` object of the reply.

#### Returns

The series, or `None` when the product is not a series with books.

### product_cover_url

```rust
pub fn product_cover_url(p: &Value) -> Option<String>
```

The cover URL of a catalog product or library item: its `product_images`
entry (keys are pixel sizes as strings) closest to 500 px.

#### Arguments

* `p` - The product or item, as Audible returned it with the `media`
  response group.

#### Returns

`None` when it names no image.

### public_http_client

```rust
pub fn public_http_client() -> Result<Client>
```

Shared HTTP client for public metadata calls.

Built once per process and cloned, so every public lookup reuses one
connection pool (and its TLS connections) instead of handshaking per
call. The client holds no cookies and only a fixed `User-Agent`, so
sharing it carries nothing between calls; in a plugin guest it lives in
that guest's own process.

#### Returns

On success, the inner `Client` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### region_locale

```rust
pub fn region_locale(region: &str) -> &'static str
```

The locale a marketplace's own pages use, which the contributor reply
needs to pick the biography's language.

#### Arguments

* `region` - Marketplace / region code (`us`, `uk`, …).

### region_tld

```rust
pub fn region_tld(region: &str) -> &'static str
```

Map marketplace / region code to Audible API TLD (AudioBookshelf `regionMap`).

#### Arguments

* `region` - Marketplace / region code (`us`, `uk`, …).

#### Returns

`&'static str` result.

### resolve_genre_category_id

```rust
pub async fn resolve_genre_category_id(
    http: &Client,
    region: &str,
    genre: &str,
) -> Result<Option<String>>
```

Map a genre display name to an Audible `category_id` under the Genres root.

Fetches `GET …/catalog/categories?categories_num_levels=3&root=Genres`, flattens
the tree, and picks the best case-insensitive name match (deeper nodes and
Science Fiction & Fantasy paths preferred; Children’s / Teen deprioritized).

#### Arguments

* `http` - `http` input for this call.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `genre` - String `genre` for this call.

#### Returns

On success, the inner `Option<String>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### search_catalog_asins

```rust
pub async fn search_catalog_asins(
    http: &Client,
    region: &str,
    title: &str,
    author: Option<&str>,
) -> Result<Vec<String>>
```

Search the public Audible catalog by title/author; returns ASINs (relevance order).

#### Arguments

* `http` - `http` input for this call.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `title` - Display title.
* `author` - String `author` for this call.

#### Returns

On success, the inner `Vec<String>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### search_catalog_by_genre_name

```rust
pub async fn search_catalog_by_genre_name(
    http: &Client,
    region: &str,
    genre: &str,
    page: u32,
    products_sort_by: &str,
    limit: usize,
    with_rating: bool,
) -> Result<Vec<CatalogProduct>>
```

Resolve an Audible Genres browse-node id for a category display name, then list products.

`page` is 1-based, matching
[`search_catalog_products_paged`](#search_catalog_products_paged).

#### Arguments

* `http` - `http` input for this call.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `genre` - String `genre` for this call.
* `page` - Numeric `page` value for this call.
* `products_sort_by` - String `products_sort_by` for this call.
* `limit` - Maximum number of results to return.
* `with_rating` - Boolean flag `with_rating`.

#### Returns

On success, the inner `Vec<CatalogProduct>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### search_catalog_by_narrator

```rust
pub async fn search_catalog_by_narrator(
    http: &Client,
    region: &str,
    narrator: &str,
) -> Result<Vec<CatalogProduct>>
```

Narrator-focused public catalog search.

#### Arguments

* `http` - `http` input for this call.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `narrator` - String `narrator` for this call.

#### Returns

On success, the inner `Vec<CatalogProduct>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### search_catalog_by_series_asin

```rust
pub async fn search_catalog_by_series_asin(
    http: &Client,
    region: &str,
    series_asin: &str,
) -> Result<Vec<CatalogProduct>>
```

List products in an Audible series by parent series ASIN (public catalog).

#### Arguments

* `http` - `http` input for this call.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `series_asin` - String `series_asin` for this call.

#### Returns

On success, the inner `Vec<CatalogProduct>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### search_catalog_by_series_name

```rust
pub async fn search_catalog_by_series_name(
    http: &Client,
    region: &str,
    series: &str,
    limit: usize,
) -> Result<Vec<CatalogProduct>>
```

Keyword/title search, then keep products whose series name matches `series`.

#### Arguments

* `http` - `http` input for this call.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `series` - Optional series name.
* `limit` - Maximum number of results to return.

#### Returns

On success, the inner `Vec<CatalogProduct>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### search_catalog_keywords

```rust
pub async fn search_catalog_keywords(
    http: &Client,
    region: &str,
    keywords: &str,
) -> Result<Vec<String>>
```

Keyword catalog search (e.g. ISBN) — useful when title search misses a hit.

#### Arguments

* `http` - `http` input for this call.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `keywords` - String `keywords` for this call.

#### Returns

On success, the inner `Vec<String>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### search_catalog_products

```rust
pub async fn search_catalog_products(
    http: &Client,
    region: &str,
    title: &str,
    author: Option<&str>,
    keywords: Option<&str>,
) -> Result<Vec<CatalogProduct>>
```

Public Audible catalog search returning product metadata (not just ASINs).

Pass `title` and/or `author` and/or `keywords`. Empty title is allowed when
keywords or author alone are set.

#### Arguments

* `http` - `http` input for this call.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `title` - Display title.
* `author` - String `author` for this call.
* `keywords` - String `keywords` for this call.

#### Returns

On success, the inner `Vec<CatalogProduct>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### search_catalog_products_ex

```rust
pub async fn search_catalog_products_ex(
    http: &Client,
    region: &str,
    title: &str,
    author: Option<&str>,
    keywords: Option<&str>,
    narrator: Option<&str>,
    series_asin: Option<&str>,
    rich: bool,
) -> Result<Vec<CatalogProduct>>
```

Public catalog search with optional narrator, series ASIN, and/or category filters.

#### Arguments

* `http` - `http` input for this call.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `title` - Display title.
* `author` - String `author` for this call.
* `keywords` - String `keywords` for this call.
* `narrator` - String `narrator` for this call.
* `series_asin` - String `series_asin` for this call.
* `rich` - Boolean flag `rich`.

#### Returns

On success, the inner `Vec<CatalogProduct>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### search_catalog_products_ex2

```rust
pub async fn search_catalog_products_ex2(
    http: &Client,
    region: &str,
    title: &str,
    author: Option<&str>,
    keywords: Option<&str>,
    narrator: Option<&str>,
    series_asin: Option<&str>,
    category_id: Option<&str>,
    rich: bool,
    num_results: usize,
) -> Result<Vec<CatalogProduct>>
```

Like [`search_catalog_products_ex`](#search_catalog_products_ex) with optional `category_id` and result cap.

Note: Audible's public catalog ignores `language=` query params; prefer
local re-rank on [`CatalogProduct::language`](#catalogproduct) after fetch.

#### Arguments

* `http` - `http` input for this call.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `title` - Display title.
* `author` - String `author` for this call.
* `keywords` - String `keywords` for this call.
* `narrator` - String `narrator` for this call.
* `series_asin` - String `series_asin` for this call.
* `category_id` - String `category_id` for this call.
* `rich` - Boolean flag `rich`.
* `num_results` - Numeric `num_results` value for this call.

#### Returns

On success, the inner `Vec<CatalogProduct>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### search_catalog_products_paged

```rust
pub async fn search_catalog_products_paged(
    http: &Client,
    region: &str,
    title: &str,
    author: Option<&str>,
    keywords: Option<&str>,
    narrator: Option<&str>,
    series_asin: Option<&str>,
    category_id: Option<&str>,
    page: u32,
    products_sort_by: &str,
    rich: bool,
    num_results: usize,
    with_rating: bool,
) -> Result<Vec<CatalogProduct>>
```

Paged public catalog search with explicit `products_sort_by` and optional rating.

#### Arguments

* `http` - `http` input for this call.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `title` - Display title.
* `author` - String `author` for this call.
* `keywords` - String `keywords` for this call.
* `narrator` - String `narrator` for this call.
* `series_asin` - String `series_asin` for this call.
* `category_id` - String `category_id` for this call.
* `page` - 1-based page of `num_results` titles.
* `products_sort_by` - String `products_sort_by` for this call.
* `rich` - Boolean flag `rich`.
* `num_results` - Numeric `num_results` value for this call.
* `with_rating` - Boolean flag `with_rating`.

#### Returns

On success, the inner `Vec<CatalogProduct>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### search_catalog_products_paged_at

```rust
pub async fn search_catalog_products_paged_at(
    http: &Client,
    origin: &str,
    title: &str,
    author: Option<&str>,
    keywords: Option<&str>,
    narrator: Option<&str>,
    series_asin: Option<&str>,
    category_id: Option<&str>,
    page: u32,
    products_sort_by: &str,
    rich: bool,
    num_results: usize,
    with_rating: bool,
) -> Result<Vec<CatalogProduct>>
```

[`search_catalog_products_paged`](#search_catalog_products_paged) against the catalog at `origin`.

#### Arguments

* `origin` - Catalog origin without a trailing slash
  ([`catalog_origin`](#catalog_origin)).

The rest are those of [`search_catalog_products_paged`](#search_catalog_products_paged).

#### Returns

The page's titles in the store's order; none past the last page.

#### Errors

Returns an error when the request fails or the answer is not JSON.

### search_catalog_products_rich

```rust
pub async fn search_catalog_products_rich(
    http: &Client,
    region: &str,
    title: &str,
    author: Option<&str>,
    keywords: Option<&str>,
) -> Result<Vec<CatalogProduct>>
```

Same as [`search_catalog_products`](#search_catalog_products) but requests list price / category ladders.

#### Arguments

* `http` - `http` input for this call.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `title` - Display title.
* `author` - String `author` for this call.
* `keywords` - String `keywords` for this call.

#### Returns

On success, the inner `Vec<CatalogProduct>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### search_catalog_storefront

```rust
pub async fn search_catalog_storefront(
    http: &Client,
    region: &str,
    keywords: &str,
    page: u32,
    sort: &str,
    rich: bool,
    num_results: usize,
    with_rating: bool,
) -> Result<Vec<CatalogProduct>>
```

Storefront catalog search (`GET /1.0/catalog/search`) — the same index the
Storefront catalog search (`GET /1.0/catalog/search`) — the same index the
Audible website uses.

Prefer this over [`search_catalog_products_paged`](#search_catalog_products_paged) for Discover keyword browse:
`/catalog/products?keywords=` frequently omits titles that still resolve via
`/catalog/products/{asin}` (e.g. English *A Game of Thrones* `B002UZZ93G`).

#### Arguments

* `http` - `http` input for this call.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `keywords` - String `keywords` for this call.
* `page` - Numeric `page` value for this call.
* `sort` - Sort field for the merged result set.
* `rich` - Boolean flag `rich`.
* `num_results` - Numeric `num_results` value for this call.
* `with_rating` - Boolean flag `with_rating`.

#### Returns

On success, the inner `Vec<CatalogProduct>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### search_category_bestsellers_at

```rust
pub async fn search_category_bestsellers_at(
    http: &Client,
    origin: &str,
    category_id: &str,
    num_results: usize,
) -> Result<Vec<CatalogProduct>>
```

The best-selling titles filed in one Audible category node, such as a
leaf genre (*Alternate History*) a title's ladder ends in.

#### Arguments

* `http` - Client from [`public_http_client`](#public_http_client).
* `origin` - Catalog origin without a trailing slash
  ([`catalog_origin`](#catalog_origin)).
* `category_id` - Audible's category node id ([`GenreRung::id`](#genrerung)).
* `num_results` - Most titles to ask for (1 to 50).

#### Returns

The titles in the store's best-seller order; none when `category_id`
is blank.

#### Errors

Returns an error when the request fails or the answer is not JSON.

### search_similar_products

```rust
pub async fn search_similar_products(
    http: &Client,
    region: &str,
    asin: &str,
    num_results: usize,
) -> Result<Vec<CatalogProduct>>
```

Titles Audible lists as similar to one title (its "listeners also
enjoyed" recommendations), from the public catalog.

Unlike a keyword search on the title, these are chosen by what listeners
of the title go on to listen to, so a title shares no words with them by
chance (a search for *The Great Hunt* returns hunting guides).

#### Arguments

* `http` - Client from [`public_http_client`](#public_http_client).
* `region` - Marketplace / region code (`us`, `uk`, …).
* `asin` - ASIN of the title to find neighbours of.
* `num_results` - Most titles to ask for (1 to 50).

#### Returns

The similar titles in Audible's order, without the title itself; none
when `asin` is not an ASIN.

#### Errors

Returns an error when the request fails or the answer is not JSON.

### search_similar_products_at

```rust
pub async fn search_similar_products_at(
    http: &Client,
    origin: &str,
    asin: &str,
    num_results: usize,
) -> Result<Vec<CatalogProduct>>
```

[`search_similar_products`](#search_similar_products) against a given catalog origin, such as a
test server.

#### Arguments

* `http` - Client from [`public_http_client`](#public_http_client).
* `origin` - Catalog origin without a trailing slash
  (`https://api.audible.com`).
* `asin` - ASIN of the title to find neighbours of.
* `num_results` - Most titles to ask for (1 to 50).

#### Returns

The similar titles in the store's order, without the title itself; none
when `asin` is not an ASIN.

#### Errors

Returns an error when the request fails or the answer is not JSON.

### is_valid_asin

```rust
pub fn is_valid_asin(s: &str) -> bool
```

True when `s` (trimmed) has the shape of an Audible ASIN: ten ASCII
letters or digits.

Any ten-letter word also passes; callers that must tell a title from an
ASIN need a stricter check (see `bookclerk_enrich::is_asin_title`).

#### Arguments

* `s` - Candidate ASIN, possibly with surrounding whitespace.

## Type aliases

### Result

```rust
pub type Result<T> = Result<T, CatalogError>;
```

Result alias for catalog lookups.

## Constants

### MARKETPLACES

```rust
pub const MARKETPLACES: [&str; 11] = _;
```

Every Audible marketplace code the reader can answer, matching the
sign-in page's choices.
