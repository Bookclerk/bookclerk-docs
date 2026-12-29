# bookclerk_enrich

Source-agnostic Audible metadata enrichment.

Matches library rows that lack an Audible ASIN using public Audible catalog
search and the deployed metadata-provider plugins (AudioBookshelf-style
confidence scoring). Intended for Libro.fm, Chirp, GraphicAudio, and any
future non-Audible sources.

A confident match stores the Audible ASIN and catalog fields on the row;
acquire then overlays the provider's chapter layout (and related tags) onto
plain audio that lacks Audible brand intro/outro.

| Item | Kind | Summary |
| --- | --- | --- |
| [`MetadataProviders`](#metadataproviders) | trait | Deployed metadata providers the host asks for bibliographic records. |
| [`Enrichment`](#enrichment) | struct | Metadata pulled from the Audible catalog and a metadata provider for a confident match. |
| [`ScoredMatch`](#scoredmatch) | struct | A scored Audible match candidate. |
| [`MatchQuery`](#matchquery) | struct | Owned-title (e.g. Libro) metadata used as the match query. |
| [`ScoreInput`](#scoreinput) | struct | Candidate metadata used for confidence scoring. |
| [`ChaptersAnswer`](#chaptersanswer) | struct | The first chapter layout any deployed provider had for one edition. |
| [`EditionsAnswer`](#editionsanswer) | struct | What every deployed provider answered for one `editions` call. |
| [`MetadataAnswer`](#metadataanswer) | struct | What every deployed provider answered for one lookup or search. |
| [`NoMetadataProviders`](#nometadataproviders) | struct | No providers: every answer is empty. For callers with no plugin host. |
| [`PassagesAnswer`](#passagesanswer) | struct | What every deployed provider answered for one `passages` call. |
| [`PersonAnswer`](#personanswer) | struct | What every deployed provider answered for one `person` call. |
| [`ProvidedChapters`](#providedchapters) | struct | A chapter layout and the provider plugin that returned it. |
| [`ProvidedEditionGroup`](#providededitiongroup) | struct | One work placement and the provider plugin that returned it. |
| [`ProvidedPassage`](#providedpassage) | struct | One passage of text about a work and the provider plugin that returned it. |
| [`ProvidedPerson`](#providedperson) | struct | What one provider plugin knows about an author or narrator. |
| [`ProvidedRecord`](#providedrecord) | struct | One record and the provider plugin that returned it. |
| [`ProviderFailure`](#providerfailure) | struct | A provider call that failed, so its records are missing from the answer. |
| [`AudibleMatch`](#audiblematch) | enum | How the Audible match of one edition ended. |
| [`EnrichError`](#enricherror) | enum | Errors from public-catalog enrichment and match scoring. |
| [`ProviderCoverage`](#providercoverage) | enum | Whether every metadata provider asked during a lookup answered. |
| [`apply_enrichment_to_edition`](#apply_enrichment_to_edition) | function | Apply a confident Audible catalog match to a held edition. |
| [`confidence_percent_to_fraction`](#confidence_percent_to_fraction) | function | Convert a 0–100 percent threshold to a 0.0–1.0 fraction. |
| [`enrichment_for_asin`](#enrichment_for_asin) | function | Provider metadata for a known ASIN (no confidence scoring). |
| [`enrichment_for_asin_checked`](#enrichment_for_asin_checked) | function | `enrichment_for_asin`, also saying whether every provider answered. |
| [`enrichment_from_record`](#enrichment_from_record) | function | Maps a provider record into enrichment fields. |
| [`lookup_by_metadata`](#lookup_by_metadata) | function | Look up the best Audible match for the given query metadata. |
| [`lookup_by_metadata_checked`](#lookup_by_metadata_checked) | function | `lookup_by_metadata`, also saying whether every provider answered. |
| [`lookup_by_metadata_with_client`](#lookup_by_metadata_with_client) | function | Catalog search + provider lookup against an already-built HTTP client. |
| [`match_edition_to_audible`](#match_edition_to_audible) | function | Matches one held edition to the Audible catalog through the deployed metadata providers, and records a confident match on it. |
| [`wants_audible_match`](#wants_audible_match) | function | Whether the Audible match considers `edition`. |
| [`calculate_match_confidence`](#calculate_match_confidence) | function | Calculate match confidence in `[0.0, 1.0]`. |
| [`canonicalize_isbn`](#canonicalize_isbn) | function | Normalize then convert ISBN-10 → ISBN-13 (`978…`) when possible. |
| [`clean_author_for_compares`](#clean_author_for_compares) | function | Clean an author string for fuzzy compares (AudioBookshelf `cleanAuthorForCompares`). |
| [`clean_title_for_compares`](#clean_title_for_compares) | function | Clean a title for fuzzy compares (AudioBookshelf `cleanTitleForCompares`). |
| [`is_asin_title`](#is_asin_title) | function | True when a title field holds an Audible ASIN rather than a real title. |
| [`isbn_exact_match`](#isbn_exact_match) | function | Returns true when both sides normalize to the same ISBN-13 (or matching ISBN-10). |
| [`levenshtein_distance`](#levenshtein_distance) | function | Levenshtein distance (case-insensitive by default, matching ABS). |
| [`levenshtein_similarity`](#levenshtein_similarity) | function | Similarity in `[0.0, 1.0]` from Levenshtein distance. |
| [`normalize_isbn`](#normalize_isbn) | function | Digits-only ISBN for exact matching (strips hyphens / spaces / `ISBN` prefix). |
| [`asin_identifier`](#asin_identifier) | function | An ASIN identifier scoped to `marketplace`. |
| [`chapter_info_from_layout`](#chapter_info_from_layout) | function | Rebuilds a provider's flat pre-order chapter list as the nested Audible `chapter_info` object the acquire pipeline reads. |
| [`isbn_identifier`](#isbn_identifier) | function | An ISBN identifier. |
| [`record_identifier`](#record_identifier) | function | The first value of `scheme` among a record's identifiers. |
| [`Result`](#result) | type alias | Result alias for this crate's error type. |
| [`DEFAULT_ENRICH_MIN_CONFIDENCE`](#default_enrich_min_confidence) | constant | Default minimum confidence percent (AudioBookshelf-style 0–100 scale). |
| [`MAX_CHAPTER_DEPTH`](#max_chapter_depth) | constant | Deepest chapter nesting `chapter_info_from_layout` builds. A provider's layout is plugin output and the tree is later walked recursively, so a deeper `depth` is clamped to this level. Audible itself nests at most a few levels. |

## Re-exports

- [`bookclerk_audible_catalog::fetch_audible_catalog_rating`](../bookclerk_audible_catalog/README.md#fetch_audible_catalog_rating)
- [`bookclerk_audible_catalog::fetch_audible_catalog_reviews`](../bookclerk_audible_catalog/README.md#fetch_audible_catalog_reviews)
- [`bookclerk_audible_catalog::fetch_audible_catalog_reviews_page`](../bookclerk_audible_catalog/README.md#fetch_audible_catalog_reviews_page)
- [`bookclerk_audible_catalog::is_audible_podcast_product`](../bookclerk_audible_catalog/README.md#is_audible_podcast_product)
- [`bookclerk_audible_catalog::normalize_region`](../bookclerk_audible_catalog/README.md#normalize_region)
- [`bookclerk_audible_catalog::normalize_review_body`](../bookclerk_audible_catalog/README.md#normalize_review_body)
- [`bookclerk_audible_catalog::public_http_client`](../bookclerk_audible_catalog/README.md#public_http_client)
- [`bookclerk_audible_catalog::region_tld`](../bookclerk_audible_catalog/README.md#region_tld)
- [`bookclerk_audible_catalog::resolve_genre_category_id`](../bookclerk_audible_catalog/README.md#resolve_genre_category_id)
- [`bookclerk_audible_catalog::search_catalog_asins`](../bookclerk_audible_catalog/README.md#search_catalog_asins)
- [`bookclerk_audible_catalog::search_catalog_by_genre_name`](../bookclerk_audible_catalog/README.md#search_catalog_by_genre_name)
- [`bookclerk_audible_catalog::search_catalog_by_narrator`](../bookclerk_audible_catalog/README.md#search_catalog_by_narrator)
- [`bookclerk_audible_catalog::search_catalog_by_series_asin`](../bookclerk_audible_catalog/README.md#search_catalog_by_series_asin)
- [`bookclerk_audible_catalog::search_catalog_by_series_name`](../bookclerk_audible_catalog/README.md#search_catalog_by_series_name)
- [`bookclerk_audible_catalog::search_catalog_keywords`](../bookclerk_audible_catalog/README.md#search_catalog_keywords)
- [`bookclerk_audible_catalog::search_catalog_products`](../bookclerk_audible_catalog/README.md#search_catalog_products)
- [`bookclerk_audible_catalog::search_catalog_products_ex`](../bookclerk_audible_catalog/README.md#search_catalog_products_ex)
- [`bookclerk_audible_catalog::search_catalog_products_ex2`](../bookclerk_audible_catalog/README.md#search_catalog_products_ex2)
- [`bookclerk_audible_catalog::search_catalog_products_paged`](../bookclerk_audible_catalog/README.md#search_catalog_products_paged)
- [`bookclerk_audible_catalog::search_catalog_products_rich`](../bookclerk_audible_catalog/README.md#search_catalog_products_rich)
- [`bookclerk_audible_catalog::search_catalog_storefront`](../bookclerk_audible_catalog/README.md#search_catalog_storefront)
- [`bookclerk_audible_catalog::CatalogError`](../bookclerk_audible_catalog/README.md#catalogerror)
- [`bookclerk_audible_catalog::CatalogProduct`](../bookclerk_audible_catalog/README.md#catalogproduct)
- [`bookclerk_audible_catalog::CatalogRating`](../bookclerk_audible_catalog/README.md#catalograting)
- [`bookclerk_audible_catalog::CatalogReview`](../bookclerk_audible_catalog/README.md#catalogreview)
- [`bookclerk_audible_catalog::CatalogReviewsPage`](../bookclerk_audible_catalog/README.md#catalogreviewspage)
- [`bookclerk_audible_catalog::CatalogReviewsSort`](../bookclerk_audible_catalog/README.md#catalogreviewssort)
- [`bookclerk_library::decode_html_entities`](../bookclerk_storefront/text.md#decode_html_entities)
- [`match_score::is_valid_asin`](../bookclerk_audible_catalog/README.md#is_valid_asin)

## Traits

### MetadataProviders

```rust
pub trait MetadataProviders: Send + Sync {
    fn provider_keys(&self) -> Vec<String>;
    fn lookup<'life0, 'life1, 'async_trait>(
        &'life0 self,
        params: &'life1 MetadataLookupParams,
    ) -> Pin<Box<dyn Future<Output = MetadataAnswer> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn lookup_within<'life0, 'life1, 'async_trait>(
        &'life0 self,
        params: &'life1 MetadataLookupParams,
        limit: Duration,
    ) -> Pin<Box<dyn Future<Output = MetadataAnswer> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn search<'life0, 'life1, 'async_trait>(
        &'life0 self,
        params: &'life1 MetadataSearchParams,
    ) -> Pin<Box<dyn Future<Output = MetadataAnswer> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn chapters<'life0, 'life1, 'async_trait>(
        &'life0 self,
        params: &'life1 MetadataChaptersParams,
    ) -> Pin<Box<dyn Future<Output = ChaptersAnswer> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn editions<'life0, 'life1, 'async_trait>(
        &'life0 self,
        _params: &'life1 MetadataEditionsParams,
    ) -> Pin<Box<dyn Future<Output = EditionsAnswer> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn passages<'life0, 'life1, 'async_trait>(
        &'life0 self,
        _params: &'life1 MetadataPassagesParams,
    ) -> Pin<Box<dyn Future<Output = PassagesAnswer> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn person<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        _providers: &'life1 [String],
        _params: &'life2 MetadataPersonParams,
    ) -> Pin<Box<dyn Future<Output = PersonAnswer> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
}
```

Deployed metadata providers the host asks for bibliographic records.

Implementations ask every provider in a stable order. A provider that
fails is reported in the answer's `failures` and does not stop the others.

#### MetadataProviders::provider_keys

```rust
fn provider_keys(&self) -> Vec<String>
```

The plugin keys of the providers asked, in the order they are asked.

Empty when no provider is deployed: every answer is then empty, so
a caller can skip work whose only use is to score a provider record
(and a cache can key on the set, so deploying a provider is seen).

#### MetadataProviders::lookup

```rust
fn lookup<'life0, 'life1, 'async_trait>(
    &'life0 self,
    params: &'life1 MetadataLookupParams,
) -> Pin<Box<dyn Future<Output = MetadataAnswer> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Records for a set of identifiers.

##### Arguments

* `params` - Identifiers (never empty), marketplace and limit.

##### Returns

Every provider's records plus the providers that failed.

#### MetadataProviders::lookup_within

```rust
fn lookup_within<'life0, 'life1, 'async_trait>(
    &'life0 self,
    params: &'life1 MetadataLookupParams,
    limit: Duration,
) -> Pin<Box<dyn Future<Output = MetadataAnswer> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Records for a set of identifiers, for a caller that cannot wait: the
providers are asked together and each has `limit` to itself, so one
that is slow loses only its own records.

##### Arguments

* `params` - As for [`MetadataProviders::lookup`](#metadataproviderslookup).
* `limit` - Longest each provider may take.

##### Returns

The records of the providers that answered in time, in provider
order; the late ones are among the failures. The default asks through
[`MetadataProviders::lookup`](#metadataproviderslookup), so a set that cannot tell its providers
apart is late as a whole.

#### MetadataProviders::search

```rust
fn search<'life0, 'life1, 'async_trait>(
    &'life0 self,
    params: &'life1 MetadataSearchParams,
) -> Pin<Box<dyn Future<Output = MetadataAnswer> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Records matching a title and author.

##### Arguments

* `params` - Title (never empty), author, language, marketplace and limit.

##### Returns

Every provider's records plus the providers that failed.

#### MetadataProviders::chapters

```rust
fn chapters<'life0, 'life1, 'async_trait>(
    &'life0 self,
    params: &'life1 MetadataChaptersParams,
) -> Pin<Box<dyn Future<Output = ChaptersAnswer> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

The chapter layout of one edition.

##### Arguments

* `params` - Identifiers of the edition (never empty) and marketplace.

##### Returns

The first layout a provider found, plus the providers that failed
before it.

#### MetadataProviders::editions

```rust
fn editions<'life0, 'life1, 'async_trait>(
    &'life0 self,
    _params: &'life1 MetadataEditionsParams,
) -> Pin<Box<dyn Future<Output = EditionsAnswer> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

The work each identifier belongs to and that work's other editions.

##### Arguments

* `params` - Up to `maxMetadataEditionIds` identifiers and the wanted
  carriers.

##### Returns

Every answering provider's groups plus the providers that failed.
The default answers nothing, for host views with no providers.

#### MetadataProviders::passages

```rust
fn passages<'life0, 'life1, 'async_trait>(
    &'life0 self,
    _params: &'life1 MetadataPassagesParams,
) -> Pin<Box<dyn Future<Output = PassagesAnswer> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Free-licensed text about the work the identifiers name, such as an
encyclopedia plot summary.

##### Arguments

* `params` - One work's identifiers and the languages wanted.

##### Returns

Every answering provider's passages plus the providers that failed.
The default answers nothing, for host views with no providers.

#### MetadataProviders::person

```rust
fn person<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    _providers: &'life1 [String],
    _params: &'life2 MetadataPersonParams,
) -> Pin<Box<dyn Future<Output = PersonAnswer> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Biographies and pictures of one author or narrator.

##### Arguments

* `providers` - PluginKeys of the providers to ask; the others are
  left alone.
* `params` - The person's name, roles, ids and works, and the
  languages wanted.

##### Returns

What each answering provider knows plus the providers that failed.
The default answers nothing, for host views with no providers.

Implemented by: `NoMetadataProviders`

## Structs

### Enrichment

```rust
pub struct Enrichment {
    pub asin: String,
    pub title: String,
    pub authors: Option<String>,
    pub narrators: Option<String>,
    pub series: Option<String>,
    pub series_index: Option<String>,
    pub series_asin: Option<String>,
    pub length_minutes: Option<i64>,
    pub publisher: Option<String>,
    pub subtitle: Option<String>,
    pub cover_url: Option<String>,
    pub isbn: Option<String>,
    pub published_at: Option<String>,
    pub categories: Option<String>,
    pub description: Option<String>,
    pub language: Option<String>,
    pub confidence: Option<f64>,
}
```

Metadata pulled from the Audible catalog and a metadata provider for a confident match.

**Fields**

- `asin`: Audible / Amazon ASIN when this edition is sold on Audible.
- `title`: Display title as shown on the storefront or library card.
- `authors`: Comma-separated author names when the storefront provides them.
- `narrators`: Comma-separated narrator names when known.
- `series`: Series name when the title belongs to a named series.
- `series_index`: Position within the series (e.g. `1`, `1.5`) when known.
- `series_asin`: Audible series ASIN when the catalog associates one.
- `length_minutes`: Audiobook runtime in whole minutes when known.
- `publisher`: Publisher imprint as reported by the catalog.
- `subtitle`: Optional subtitle when the catalog distinguishes it from the title.
- `cover_url`: HTTPS URL for cover art when the catalog exposes one.
- `isbn`: Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `published_at`: ISO-8601 / RFC3339 timestamp when known (`releaseDate`).
- `categories`: ABS-style genre string (`;`-separated).
- `description`: Publisher or storefront synopsis; may be truncated for embeddings.
- `language`: BCP-47 / storefront language code (`en`, `de`, …) when known.
- `confidence`: Match confidence in `[0.0, 1.0]` (omit/`None` for legacy callers).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### ScoredMatch

```rust
pub struct ScoredMatch {
    pub enrichment: Enrichment,
    pub confidence: f64,
}
```

A scored Audible match candidate.

**Fields**

- `enrichment`: Filled metadata fields from the public catalog match.
- `confidence`: Match confidence in `[0.0, 1.0]`; higher means a stronger ASIN match.

Implements: `Clone`, `Debug`

### MatchQuery

```rust
pub struct MatchQuery<'a> {
    pub title: &'a str,
    pub subtitle: Option<&'a str>,
    pub author: Option<&'a str>,
    pub narrator: Option<&'a str>,
    pub isbn: Option<&'a str>,
    pub duration_minutes: Option<f64>,
}
```

Owned-title (e.g. Libro) metadata used as the match query.

**Fields**

- `title`: Display title as shown on the storefront or library card.
- `subtitle`: Optional subtitle when the catalog distinguishes it from the title.
- `author`: Primary author name used for fuzzy matching.
- `narrator`: Primary narrator name used for fuzzy matching.
- `isbn`: Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `duration_minutes`: Candidate runtime in minutes for scoring against the seed.

Implements: `Clone`, `Debug`, `Default`

### ScoreInput

```rust
pub struct ScoreInput<'a> {
    pub title: &'a str,
    pub subtitle: Option<&'a str>,
    pub author: Option<&'a str>,
    pub narrator: Option<&'a str>,
    pub isbn: Option<&'a str>,
    pub duration_minutes: Option<f64>,
}
```

Candidate metadata used for confidence scoring.

**Fields**

- `title`: Display title as shown on the storefront or library card.
- `subtitle`: Optional subtitle when the catalog distinguishes it from the title.
- `author`: Primary author name used for fuzzy matching.
- `narrator`: Primary narrator name used for fuzzy matching.
- `isbn`: Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `duration_minutes`: Runtime in minutes (Audible / Audnexus `runtimeLengthMin`).

Implements: `Clone`, `Debug`

### ChaptersAnswer

```rust
pub struct ChaptersAnswer {
    pub found: Option<ProvidedChapters>,
    pub failures: Vec<ProviderFailure>,
}
```

The first chapter layout any deployed provider had for one edition.

**Fields**

- `found`: The first `found` layout in provider order, if any.
- `failures`: Providers whose call failed before a layout was found.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### EditionsAnswer

```rust
pub struct EditionsAnswer {
    pub groups: Vec<ProvidedEditionGroup>,
    pub failures: Vec<ProviderFailure>,
}
```

What every deployed provider answered for one `editions` call.

**Fields**

- `groups`: Groups in provider order; one identifier may have a group from
  several providers.
- `failures`: Providers whose call failed; their groups are missing, so a caller
  should not remember "not found" for the identifiers while this is
  non-empty. A provider that does not answer the method is not here.

Implements: `Clone`, `Debug`, `Default`, `PartialEq`

### MetadataAnswer

```rust
pub struct MetadataAnswer {
    pub records: Vec<ProvidedRecord>,
    pub failures: Vec<ProviderFailure>,
}
```

What every deployed provider answered for one lookup or search.

**Fields**

- `records`: Records in provider order, each provider's own relevance order kept.
- `failures`: Providers whose call failed. A caller that caches "nothing found"
  should not do so while this is non-empty, since the missing provider
  may have had a record.

#### MetadataAnswer::incomplete

```rust
pub fn incomplete(&self) -> bool
```

True when at least one provider failed.

#### MetadataAnswer::coverage

```rust
pub fn coverage(&self) -> ProviderCoverage
```

Whether every provider answered this call (see [`ProviderCoverage`](#providercoverage)).

Implements: `Clone`, `Debug`, `Default`, `PartialEq`

### NoMetadataProviders

```rust
pub struct NoMetadataProviders;
```

No providers: every answer is empty. For callers with no plugin host.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `MetadataProviders`

### PassagesAnswer

```rust
pub struct PassagesAnswer {
    pub passages: Vec<ProvidedPassage>,
    pub answered: bool,
    pub failures: Vec<ProviderFailure>,
}
```

What every deployed provider answered for one `passages` call.

**Fields**

- `passages`: Passages in provider order, each provider's best first.
- `answered`: Whether any provider answers the method at all. A library whose
  providers all keep the SDK default has nobody to ask.
- `failures`: Providers whose call failed; a caller should not remember "none
  found" for the work while this is non-empty.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### PersonAnswer

```rust
pub struct PersonAnswer {
    pub people: Vec<ProvidedPerson>,
    pub failures: Vec<ProviderFailure>,
}
```

What every deployed provider answered for one `person` call.

**Fields**

- `people`: One entry per provider that answered, in provider order, "not
  known" included. A provider that does not answer the method at all
  has neither an entry here nor a failure.
- `failures`: Providers whose call failed; what they know is still open.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### ProvidedChapters

```rust
pub struct ProvidedChapters {
    pub provider: String,
    pub chapters: MetadataChapters,
}
```

A chapter layout and the provider plugin that returned it.

**Fields**

- `provider`: PluginKey of the provider that answered.
- `chapters`: The layout; always `found`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ProvidedEditionGroup

```rust
pub struct ProvidedEditionGroup {
    pub provider: String,
    pub group: MetadataEditionGroup,
}
```

One work placement and the provider plugin that returned it.

**Fields**

- `provider`: PluginKey of the provider that answered.
- `group`: The group as the provider described it, already checked against the
  request.

Implements: `Clone`, `Debug`, `PartialEq`

### ProvidedPassage

```rust
pub struct ProvidedPassage {
    pub provider: String,
    pub passage: MetadataPassage,
}
```

One passage of text about a work and the provider plugin that returned
it.

**Fields**

- `provider`: PluginKey of the provider that answered.
- `passage`: The passage, already checked against the request.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ProvidedPerson

```rust
pub struct ProvidedPerson {
    pub provider: String,
    pub person: MetadataPerson,
}
```

What one provider plugin knows about an author or narrator.

**Fields**

- `provider`: PluginKey of the provider that answered.
- `person`: Its biographies and pictures, already checked against the request;
  both lists are empty when it does not know the person.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ProvidedRecord

```rust
pub struct ProvidedRecord {
    pub provider: String,
    pub record: MetadataRecord,
}
```

One record and the provider plugin that returned it.

**Fields**

- `provider`: PluginKey of the provider that answered.
- `record`: The record as the provider described it.

Implements: `Clone`, `Debug`, `PartialEq`

### ProviderFailure

```rust
pub struct ProviderFailure {
    pub provider: String,
    pub message: String,
    pub retry_after: Option<Duration>,
}
```

A provider call that failed, so its records are missing from the answer.

**Fields**

- `provider`: PluginKey of the provider that failed.
- `message`: Error text from the plugin call.
- `retry_after`: Set when the provider asked to be called less often, or is still
  inside such a pause: how long until it may be asked again. A
  caller working through a queue stops asking until then rather
  than move on to the next item.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### AudibleMatch

```rust
pub enum AudibleMatch {
    Matched { pause: Option<Duration> },
    Unmatched,
    Unsettled,
    Unanswered,
    Paused(Duration),
    Superseded,
}
```

How the Audible match of one edition ended.

**Variants**

- `Matched`: A confident match was recorded on the edition.
  - `pause`: Set when a provider asked to be left alone for this long.
- `Unmatched`: No candidate was sure enough, and every provider answered.
- `Unsettled`: No candidate was sure enough, but some provider failed, which might
  have known better.
- `Unanswered`: The catalog search failed, or every provider did.
- `Paused`: No candidate was sure enough, and a provider that might have known
  better asked to be left alone for this long.
- `Superseded`: The library came to vouch for the work after outside word led the
  search, so the edition is to be matched again by what the library
  says.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### EnrichError

```rust
pub enum EnrichError {
    Sync(String),
    Io(Error),
    Catalog(CatalogError),
    Library(LibraryError),
}
```

Errors from public-catalog enrichment and match scoring.

**Variants**

- `Sync`: Failure during a blocking / sync enrich step.
- `Io`: Underlying filesystem or stream I/O failure.
- `Catalog`: The public Audible catalog request failed.
- `Library`: Error propagated from [`bookclerk_library`](../bookclerk_library/README.md).

Implements: `Debug`, `Display`, `Error`, `From<CatalogError>`, `From<Error>`, `From<LibraryError>`

### ProviderCoverage

```rust
pub enum ProviderCoverage {
    Complete,
    Partial,
}
```

Whether every metadata provider asked during a lookup answered.

A caller that remembers an answer for a long time (a "nothing found" or
a sparse record) should do so only when the coverage is
[`Complete`](#providercoverage): a provider that failed may
have had a better record, and asking again later may find it.

**Variants**

- `Complete`: Every provider asked answered (with a record or with none).
- `Partial`: At least one provider call failed, so its records are missing.

#### ProviderCoverage::and

```rust
pub fn and(self, other: Self) -> Self
```

The coverage of two steps together: complete only when both are.

##### Arguments

* `other` - The coverage of the other step.

##### Returns

[`ProviderCoverage::Complete`](#providercoverage) when both are complete, otherwise
[`ProviderCoverage::Partial`](#providercoverage).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### apply_enrichment_to_edition

```rust
pub async fn apply_enrichment_to_edition(
    library: &LibraryStore,
    edition_id: &str,
    marketplace: &str,
    matched: &ScoredMatch,
    led_by: Reporter,
) -> Result<bool>
```

Apply a confident Audible catalog match to a held edition.

The edition records the matched ASIN as its identifier (in the
edition's marketplace; an ASIN another edition already holds stays
there), its work takes the description, genres and cover it lacks, its
expression the language it lacks, and its own cover when it has none.
The edition then records `audible` as its enrichment source.

Each held title of the edition's listings also takes the match: catalog
fields win for display metadata
(title, contributors, series, ISBN, genres, publish date), an existing
`asin` is kept, and a store-native `length_minutes` is kept because
Audible runtimes include brand intro/outro that plain Acquire files
omit.

#### Arguments

* `library` - Open library store used for reads/writes.
* `edition_id` - The held edition matched (`editions.id`).
* `marketplace` - The marketplace the ASIN was matched in (such as `us`).
* `matched` - The catalog match and its confidence.
* `led_by` - Whose word the search followed
  (`bookclerk_library::EnrichCandidate::led_by`). After outside word
  the match is outside word too: it confirms nothing, and changes
  nothing of a work the library vouches for by the time of a write.

#### Returns

Whether the edition is marked filled; `false` when the library came to
vouch for its work meanwhile, so the next run looks it up again.

#### Errors

Returns an error when the edition is gone or a store read or write
fails.

### confidence_percent_to_fraction

```rust
pub fn confidence_percent_to_fraction(percent: u8) -> f64
```

Convert a 0–100 percent threshold to a 0.0–1.0 fraction.

#### Arguments

* `percent` - Confidence threshold expressed as 0–100.

#### Returns

`f64` result.

### enrichment_for_asin

```rust
pub async fn enrichment_for_asin(
    providers: &dyn MetadataProviders,
    asin: &str,
    region: &str,
) -> Option<Enrichment>
```

Provider metadata for a known ASIN (no confidence scoring).

Used by Discover / Wishlist / Library detail views to surface description,
runtime, publisher, and related fields without requiring a library row.
The first provider record that carries a title wins.

#### Arguments

* `providers` - Deployed metadata providers.
* `asin` - Audible / Amazon ASIN.
* `region` - Marketplace / region code (`us`, `uk`, …).

#### Returns

The record's fields, or `None` when the ASIN is malformed or no provider
has a record. A provider failure is logged and treated as no record.

### enrichment_for_asin_checked

```rust
pub async fn enrichment_for_asin_checked(
    providers: &dyn MetadataProviders,
    asin: &str,
    region: &str,
) -> (Option<Enrichment>, ProviderCoverage)
```

[`enrichment_for_asin`](#enrichment_for_asin), also saying whether every provider answered.

#### Arguments

* `providers` - Deployed metadata providers.
* `asin` - Audible / Amazon ASIN.
* `region` - Marketplace / region code (`us`, `uk`, …).

#### Returns

The record's fields (or `None`), and [`ProviderCoverage::Partial`](#providercoverage) when
a provider call failed. A malformed ASIN is `None` with complete
coverage: no provider is asked and asking again changes nothing.

### enrichment_from_record

```rust
pub fn enrichment_from_record(record: &MetadataRecord, asin: &str) -> Option<Enrichment>
```

Maps a provider record into enrichment fields.

#### Arguments

* `record` - The provider's record.
* `asin` - ASIN asked for; used when the record does not name one.

#### Returns

`None` when the record has no title.

### lookup_by_metadata

```rust
pub async fn lookup_by_metadata(
    providers: &dyn MetadataProviders,
    query: &MatchQuery<'_>,
    region: &str,
    min_confidence: f64,
) -> Result<Option<ScoredMatch>>
```

Look up the best Audible match for the given query metadata.

Candidate ASINs come from the public Audible catalog search; each one's
record comes from the deployed metadata providers. Returns `None` when
no candidate meets `min_confidence` (0.0–1.0), or when no provider has a
record for any candidate.

#### Arguments

* `providers` - Deployed metadata providers asked for each candidate.
* `query` - Title, author, ISBN and runtime of the row to match.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `min_confidence` - Minimum match confidence in `[0.0, 1.0]` to apply enrichment.

#### Returns

The highest-scoring candidate at or above `min_confidence`.

#### Errors

Returns an error when the HTTP client cannot be built or a catalog search fails.

### lookup_by_metadata_checked

```rust
pub async fn lookup_by_metadata_checked(
    providers: &dyn MetadataProviders,
    query: &MatchQuery<'_>,
    region: &str,
    min_confidence: f64,
) -> Result<(Option<ScoredMatch>, ProviderCoverage)>
```

[`lookup_by_metadata`](#lookup_by_metadata), also saying whether every provider answered.

#### Arguments

* `providers` - Deployed metadata providers asked for each candidate.
* `query` - Title, author, ISBN and runtime of the row to match.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `min_confidence` - Minimum match confidence in `[0.0, 1.0]` to apply enrichment.

#### Returns

The highest-scoring candidate at or above `min_confidence`, and
[`ProviderCoverage::Partial`](#providercoverage) when a provider call failed for any
candidate (that provider may have had a better record).

#### Errors

Returns an error when the HTTP client cannot be built or a catalog search fails.

### lookup_by_metadata_with_client

```rust
pub async fn lookup_by_metadata_with_client(
    http: &Client,
    providers: &dyn MetadataProviders,
    query: &MatchQuery<'_>,
    region: &str,
    min_confidence: f64,
) -> Result<Option<ScoredMatch>>
```

Catalog search + provider lookup against an already-built HTTP client.

#### Arguments

* `http` - Client for the public Audible catalog search.
* `providers` - Deployed metadata providers asked for each candidate.
* `query` - Title, author, ISBN and runtime of the row to match.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `min_confidence` - Minimum match confidence in `[0.0, 1.0]` to apply enrichment.

#### Returns

The highest-scoring candidate at or above `min_confidence`; `None`
without any catalog search when no metadata provider is deployed.

#### Errors

Returns an error when a catalog search fails.

### match_edition_to_audible

```rust
pub async fn match_edition_to_audible(
    library: &LibraryStore,
    http: &Client,
    providers: &dyn MetadataProviders,
    edition: &EnrichCandidate,
    min_confidence_percent: u8,
) -> Result<AudibleMatch>
```

Matches one held edition to the Audible catalog through the deployed
metadata providers, and records a confident match on it.

Source-agnostic: a store's edition and an uploaded one are matched
alike, and no Audible account is needed. Uses title, subtitle, author,
narrator, ISBN, and running time when present, and searches the
marketplace of the edition's first listing.

#### Arguments

* `library` - Open library store used for writes.
* `http` - Client for the public Audible catalog search.
* `providers` - Deployed metadata providers asked for each candidate ASIN.
* `edition` - The edition, one [`wants_audible_match`](#wants_audible_match) accepts.
* `min_confidence_percent` - Minimum match confidence, 0–100 (default
  [`DEFAULT_ENRICH_MIN_CONFIDENCE`](#default_enrich_min_confidence)).

#### Returns

How the match ended. A failed catalog search is
[`AudibleMatch::Unanswered`](#audiblematch), not an error.

#### Errors

Returns an error when a store operation fails.

### wants_audible_match

```rust
pub fn wants_audible_match(edition: &EnrichCandidate) -> bool
```

Whether the Audible match considers `edition`.

An edition with an ASIN needs no match, which leaves out every edition
an Audible listing sells (its scan records the ASIN). One an earlier
match marked is not matched again, even when the ASIN it found stayed
with another edition. One with neither a title nor an ISBN has nothing
to search by.

### calculate_match_confidence

```rust
pub fn calculate_match_confidence(book: &ScoreInput<'_>, query: &MatchQuery<'_>) -> f64
```

Calculate match confidence in `[0.0, 1.0]`.

Base score follows AudioBookshelf (duration / title / author). When Libro
(or other) query metadata is richer:
- **Narrator** (both sides present): small extra weight in the blend
- **Exact ISBN** (normalized digits): boost by closing
  `ISBN_MATCH_GAP_CLOSE` of the remaining gap to 1.0 (not a forced accept)

When the query title (without its subtitle) is an ASIN (see
[`is_asin_title`](#is_asin_title)), returns `1.0`: the lookup fetched the candidate by
that ASIN. A plain ten-letter title such as `Foundation` is not an ASIN
and is scored like any other title.

#### Arguments

* `book` - Library book row to update.
* `query` - Query vector or free-text search string.

#### Returns

`f64` result.

### canonicalize_isbn

```rust
pub fn canonicalize_isbn(raw: &str) -> String
```

Normalize then convert ISBN-10 → ISBN-13 (`978…`) when possible.

ISBN is **not** available from every storefront (Chirp / GraphicAudio / Audible
public catalog often omit it). When present, prefer this canonical form so
10- and 13-digit variants of the same book share one key.

#### Arguments

* `raw` - String `raw` for this call.

#### Returns

String result for this operation.

### clean_author_for_compares

```rust
pub fn clean_author_for_compares(author: &str) -> String
```

Clean an author string for fuzzy compares (AudioBookshelf `cleanAuthorForCompares`).

Decodes HTML entities, then cleans with
[`bookclerk_resolve::normalize::clean_author`](../bookclerk_resolve/normalize.md#clean_author).

#### Arguments

* `author` - Author name or comma-separated names.

#### Returns

The cleaned, lower-cased name.

### clean_title_for_compares

```rust
pub fn clean_title_for_compares(title: &str, keep_subtitle: bool) -> String
```

Clean a title for fuzzy compares (AudioBookshelf `cleanTitleForCompares`).

Decodes HTML entities (Libro.fm and others ship entity-encoded titles),
then cleans with [`bookclerk_resolve::normalize::clean_title`](../bookclerk_resolve/normalize.md#clean_title).

#### Arguments

* `title` - Display title.
* `keep_subtitle` - When true, retain subtitle text for soft compares.

#### Returns

The cleaned, lower-cased title.

### is_asin_title

```rust
pub fn is_asin_title(title: &str) -> bool
```

True when a title field holds an Audible ASIN rather than a real title.

[`is_valid_asin`](../bookclerk_audible_catalog/README.md#is_valid_asin) accepts any ten ASCII alphanumerics, which every
ten-letter title (`Foundation`, `Persuasion`) also satisfies. A title is
only treated as an ASIN when it also has an ASIN's shape: `B0` followed by
eight letters or digits (Audible's own ids), or an ISBN-10 (nine digits
and a digit or `X` check character), which older numeric ASINs use.
Case and surrounding whitespace are ignored.

#### Arguments

* `title` - Title text from a match query, possibly an ASIN typed or
  stored in place of a title.

#### Returns

`true` when the title should be looked up and scored as an ASIN.

### isbn_exact_match

```rust
pub fn isbn_exact_match(query_isbn: Option<&str>, book_isbn: Option<&str>) -> bool
```

Returns true when both sides normalize to the same ISBN-13 (or matching ISBN-10).

#### Arguments

* `query_isbn` - String `query_isbn` for this call.
* `book_isbn` - String `book_isbn` for this call.

#### Returns

`true` when the predicate holds.

### levenshtein_distance

```rust
pub fn levenshtein_distance(a: &str, b: &str) -> usize
```

Levenshtein distance (case-insensitive by default, matching ABS).

#### Arguments

* `a` - Left-hand vector.
* `b` - Right-hand vector.

#### Returns

`usize` result.

### levenshtein_similarity

```rust
pub fn levenshtein_similarity(a: &str, b: &str) -> f64
```

Similarity in `[0.0, 1.0]` from Levenshtein distance.

#### Arguments

* `a` - Left-hand vector.
* `b` - Right-hand vector.

#### Returns

`f64` result.

### normalize_isbn

```rust
pub fn normalize_isbn(raw: &str) -> String
```

Digits-only ISBN for exact matching (strips hyphens / spaces / `ISBN` prefix).

#### Arguments

* `raw` - String `raw` for this call.

#### Returns

String result for this operation.

### asin_identifier

```rust
pub fn asin_identifier(asin: &str, marketplace: &str) -> Identifier
```

An ASIN identifier scoped to `marketplace`.

#### Arguments

* `asin` - The ASIN as the library stores it.
* `marketplace` - Marketplace code (`us`, `uk`, …); blank means none.

### chapter_info_from_layout

```rust
pub fn chapter_info_from_layout(layout: &MetadataChapters) -> Value
```

Rebuilds a provider's flat pre-order chapter list as the nested Audible
`chapter_info` object the acquire pipeline reads.

Each node carries both the camelCase keys Audnexus uses and the
snake_case keys of Audible's own API, as the pipeline accepts either.
A chapter whose `depth` skips a level is attached to the deepest open
shallower chapter, so a malformed list still nests without losing a
chapter, chapters of equal depth stay siblings, and
nesting stops at [`MAX_CHAPTER_DEPTH`](#max_chapter_depth) levels.

#### Arguments

* `layout` - The provider's chapter layout.

#### Returns

An object with `chapters`, the brand intro/outro and runtime lengths when
known, and `isAccurate`.

### isbn_identifier

```rust
pub fn isbn_identifier(isbn: &str) -> Identifier
```

An ISBN identifier.

#### Arguments

* `isbn` - ISBN-10 or ISBN-13, already normalized by the caller.

### record_identifier

```rust
pub fn record_identifier(
    record: &MetadataRecord,
    scheme: IdentifierScheme,
) -> Option<&str>
```

The first value of `scheme` among a record's identifiers.

#### Arguments

* `record` - The provider record.
* `scheme` - The scheme wanted.

## Type aliases

### Result

```rust
pub type Result<T> = Result<T, EnrichError>;
```

Result alias for this crate's error type.

## Constants

### DEFAULT_ENRICH_MIN_CONFIDENCE

```rust
pub const DEFAULT_ENRICH_MIN_CONFIDENCE: u8 = 90;
```

Default minimum confidence percent (AudioBookshelf-style 0–100 scale).

### MAX_CHAPTER_DEPTH

```rust
pub const MAX_CHAPTER_DEPTH: usize = 8;
```

Deepest chapter nesting [`chapter_info_from_layout`](#chapter_info_from_layout) builds. A provider's
layout is plugin output and the tree is later walked recursively, so a
deeper `depth` is clamped to this level. Audible itself nests at most a few
levels.
