# bookclerk_resolve::listing

The validated listing a storefront reports, and who holds it.

[`ListingDraft`](#listingdraft) is what a plugin said, unchecked. [`Listing::from_draft`](#listingfrom_draft)
is the boundary: it trims and normalises every field, drops blank
identifiers, credits and series, removes duplicates, and refuses records
that are empty or too large. The resolver only ever sees a [`Listing`](#listing).

| Item | Kind | Summary |
| --- | --- | --- |
| [`DraftStoreId`](#draftstoreid) | struct | A store's own id for one of a draft's series or credited contributors, matched to it by cleaned name. |
| [`ListingKey`](#listingkey) | struct | What a store sells, keyed the way `store_listings` is. |
| [`Credit`](#credit) | struct | One credited contributor on a listing, with its resolved level. |
| [`SeriesEntry`](#seriesentry) | struct | A work's place in one series, as a listing reports it. |
| [`ListingDraft`](#listingdraft) | struct | An unchecked listing, field for field as a plugin reported it. |
| [`Listing`](#listing) | struct | A validated, normalised listing: the resolver's only input record. |
| [`HoldingDraft`](#holdingdraft) | struct | Ownership details a scan reports with a listing. |
| [`StoreEntityKind`](#storeentitykind) | enum | Which kind of entity a store's own id names. |
| [`Holder`](#holder) | enum | Who owns a listing (`holdings.holder`). |
| [`Reporter`](#reporter) | enum | Whose word a listing is. |
| [`ListingError`](#listingerror) | enum | Why a draft listing was refused. |
| [`stored_marketplace`](#stored_marketplace) | function | The stored spelling of a marketplace a source reported: trimmed, lower-cased, and `DEFAULT_MARKETPLACE` when blank. |
| [`stored_product_id`](#stored_product_id) | function | The stored spelling of a product id a source reported: its words joined by single spaces, as a listing keeps it, so a title row holding the raw value still finds its listing. |
| [`work_match_key`](#work_match_key) | function | The work matcher's key for a title and its authors. |
| [`canonical_language`](#canonical_language) | function | The one spelling the resolver stores and compares for a language. |
| [`DEFAULT_MARKETPLACE`](#default_marketplace) | constant | The marketplace a listing that names none is sold in. |
| [`MAX_TEXT_BYTES`](#max_text_bytes) | constant | Longest text field accepted, in bytes. |
| [`MAX_IDENTIFIERS`](#max_identifiers) | constant | Most identifiers one listing may carry; keeps one listing's link batch within every database engine's statement cap. |
| [`MAX_CREDITS`](#max_credits) | constant | Most credits one listing may carry. |
| [`MAX_SERIES`](#max_series) | constant | Most series entries one listing may carry; small enough that a work's series and series entries are written in one credit batch, so they are never left part-written. |
| [`MAX_STORE_IDS`](#max_store_ids) | constant | Most store ids one listing may carry for its credits and series. |
| [`MAX_STORE_ID_BYTES`](#max_store_id_bytes) | constant | Longest store id for a series or contributor kept, in bytes; a longer one is dropped (the entity then joins by a shared work only). |

## Structs

### DraftStoreId

```rust
pub struct DraftStoreId {
    pub kind: Option<StoreEntityKind>,
    pub name: String,
    pub value: String,
}
```

A store's own id for one of a draft's series or credited contributors,
matched to it by cleaned name.

**Fields**

- `kind`: Which kind of entity it names; `None` is refused as missing.
- `name`: The series or contributor name the id belongs to, as on the draft.
- `value`: The id as the store reports it.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### ListingKey

```rust
pub struct ListingKey {
    pub plugin_key: String,
    pub marketplace: String,
    pub product_id: String,
}
```

What a store sells, keyed the way `store_listings` is.

**Fields**

- `plugin_key`: Provenance-qualified PluginKey of the storefront.
- `marketplace`: Lower-cased marketplace (`us`, `uk`, …).
- `product_id`: The store's own product id.

Implements: `Clone`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### Credit

```rust
pub struct Credit {
    pub name: String,
    pub role: CreditRole,
    pub level: Level,
    pub store_id: Option<String>,
}
```

One credited contributor on a listing, with its resolved level.

**Fields**

- `name`: Display name, whitespace collapsed.
- `role`: What the contributor did.
- `level`: The level the credit attaches to.
- `store_id`: The store's own id for the contributor, when it reported one.

#### Credit::name_key

```rust
pub fn name_key(&self) -> String
```

The cleaned name contributors are matched by.

Implements: `Clone`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### SeriesEntry

```rust
pub struct SeriesEntry {
    pub name: String,
    pub position: Option<String>,
    pub store_id: Option<String>,
}
```

A work's place in one series, as a listing reports it.

**Fields**

- `name`: Series name, whitespace collapsed.
- `position`: Position label (`1`, `2.5`, `1-3`) when known.
- `store_id`: The store's own id for the series, when it reported one.

#### SeriesEntry::name_key

```rust
pub fn name_key(&self) -> String
```

The cleaned name series are matched by (see [`crate::series_key`](labels.md#series_key)),
so `King & Maxwell` and `King and Maxwell` are one series.

#### SeriesEntry::sort_position

```rust
pub fn sort_position(&self) -> Option<f64>
```

The position as a sortable number: the leading decimal of the label.

`1-3` sorts as 1 and `Book 2` as 2; a label without digits has none.

Implements: `Clone`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### ListingDraft

```rust
pub struct ListingDraft {
    pub reported_by: Reporter,
    pub plugin_key: String,
    pub marketplace: Option<String>,
    pub product_id: String,
    pub work_kind: Option<WorkKind>,
    pub expression_kind: Option<ExpressionKind>,
    pub media_kind: Option<MediaKind>,
    pub language: Option<String>,
    pub abridgement: Option<Abridgement>,
    pub title: String,
    pub subtitle: Option<String>,
    pub published_at: Option<String>,
    pub duration_minutes: Option<i64>,
    pub categories: Option<String>,
    pub identifiers: Vec<(IdentifierScheme, String, Option<String>)>,
    pub credits: Vec<(String, CreditRole, Option<Level>)>,
    pub series: Vec<(String, Option<String>)>,
    pub store_ids: Vec<DraftStoreId>,
    pub parent_product_id: Option<String>,
}
```

An unchecked listing, field for field as a plugin reported it.

**Fields**

- `reported_by`: Whose word the listing is; the host sets it, never the reporter.
- `plugin_key`: PluginKey of the storefront; the host sets it, never the guest.
- `marketplace`: Marketplace when known; blank reads as `us`.
- `product_id`: The store's own product id.
- `work_kind`: Kind of work.
- `expression_kind`: How the work is realised.
- `media_kind`: Carrier of the edition.
- `language`: Content language code when known.
- `abridgement`: Abridgement as reported.
- `title`: Title.
- `subtitle`: Subtitle when distinct from the title.
- `published_at`: Publication date (RFC 3339) when known.
- `duration_minutes`: Runtime in whole minutes when known.
- `categories`: Category labels as one string when known.
- `identifiers`: Identifiers: scheme, raw value, and the marketplace the source gave.
- `credits`: Credits in billing order: name, role, and a level when the source
  departs from the role's usual one.
- `series`: Series entries: name and position label.
- `store_ids`: The store's own ids for the series and credited contributors above,
  each matched to its entry by cleaned name.
- `parent_product_id`: Parent show's product id, for a podcast episode (a podcast that names
  its show).

Implements: `Clone`, `Debug`, `Default`, `PartialEq`

### Listing

```rust
pub struct Listing {
    pub reported_by: Reporter,
    pub key: ListingKey,
    pub work_kind: WorkKind,
    pub expression_kind: ExpressionKind,
    pub media_kind: MediaKind,
    pub language: Option<String>,
    pub abridgement: Abridgement,
    pub title: String,
    pub subtitle: Option<String>,
    pub published_at: Option<String>,
    pub duration_minutes: Option<i64>,
    pub categories: Option<String>,
    pub identifiers: Vec<IdentifierKey>,
    pub credits: Vec<Credit>,
    pub series: Vec<SeriesEntry>,
    pub parent_product_id: Option<String>,
}
```

A validated, normalised listing: the resolver's only input record.

**Fields**

- `reported_by`: Whose word the listing is.
- `key`: The store, marketplace and product it is.
- `work_kind`: Kind of work.
- `expression_kind`: How the work is realised.
- `media_kind`: Carrier of the edition.
- `language`: Language code in one spelling per language (see
  [`canonical_language`](#canonical_language)); `None` when unknown.
- `abridgement`: Abridgement; [`Abridgement::Unknown`](kinds.md#abridgement) when the source did not say.
- `title`: Title, whitespace collapsed.
- `subtitle`: Subtitle, whitespace collapsed.
- `published_at`: Publication date (RFC 3339) when known.
- `duration_minutes`: Runtime in whole minutes when known.
- `categories`: Category labels when known.
- `identifiers`: Normalised identifiers, duplicates removed, in reported order.
- `credits`: Credits in billing order, duplicates removed.
- `series`: Series entries, duplicates removed.
- `parent_product_id`: The parent show's product id, for a podcast episode only.

#### Listing::said_by

```rust
pub fn said_by(self, reporter: Reporter) -> Self
```

The same listing as `reporter`'s word.

Outside word loses its store ids for people and series: they name
rows every work shares, and two of them on one name merge two people.

#### Listing::from_draft

```rust
pub fn from_draft(draft: &ListingDraft) -> Result<Self, ListingError>
```

Validates and normalises a draft.

##### Arguments

* `draft` - The listing as the plugin reported it.

##### Returns

The normalised listing. A podcast keeps its parent id (an episode
names its show); a book drops it.

##### Errors

Returns [`ListingError`](#listingerror) when a kind is absent, the plugin key,
product id or title is blank, a text field is too long, or a list is
over its limit.

#### Listing::is_episode

```rust
pub fn is_episode(&self) -> bool
```

Whether this listing is a podcast episode: a podcast that names its
show. A podcast without a parent is the show.

#### Listing::parent_key

```rust
pub fn parent_key(&self) -> Option<ListingKey>
```

The listing of this one's parent show, for an episode with a parent id.

#### Listing::credits_at

```rust
pub fn credits_at(&self, level: Level) -> impl Iterator<Item = &Credit>
```

Credits attached at `level`, in billing order.

#### Listing::edition_identifiers

```rust
pub fn edition_identifiers(&self) -> impl Iterator<Item = &IdentifierKey>
```

Identifiers whose scheme names an edition, in reported order.

#### Listing::work_identifiers

```rust
pub fn work_identifiers(&self) -> impl Iterator<Item = &IdentifierKey>
```

Identifiers whose scheme names a work, in reported order.

#### Listing::work_match_key

```rust
pub fn work_match_key(&self) -> String
```

The work matcher's key: cleaned title and sorted author names.

Empty when the cleaned title is empty or no author is credited at
the work level, so such a listing is never matched by text alone.

#### Listing::expression_credit_key

```rust
pub fn expression_credit_key(&self) -> String
```

The expression's credit key: its credits as sorted, cleaned
`role:name` pairs, so two realisations whose people swap roles
(narrator and translator, say) never compare equal.

Implements: `Clone`, `Debug`, `PartialEq`

### HoldingDraft

```rust
pub struct HoldingDraft {
    pub holder: Holder,
    pub entitlement: Entitlement,
    pub access: Option<HoldingAccess>,
    pub purchased_at: Option<String>,
}
```

Ownership details a scan reports with a listing.

**Fields**

- `holder`: Who holds the listing.
- `entitlement`: How they hold it.
- `access`: Whether they can download or play it now, as a store scan reports
  it; `None` from any other writer, which does not know: a new holding
  is then available, and a stored one keeps its access and its
  entitlement (only a scan knows the terms it is held on).
- `purchased_at`: When they bought or added it (RFC 3339), when known.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### StoreEntityKind

```rust
pub enum StoreEntityKind {
    Series,
    Contributor,
}
```

Which kind of entity a store's own id names.

**Variants**

- `Series`: A series (an Audible series ASIN).
- `Contributor`: A contributor (an Audible author ASIN).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### Holder

```rust
pub enum Holder {
    Account(String),
    Node(String),
    Patron(i64),
}
```

Who owns a listing (`holdings.holder`).

**Variants**

- `Account`: A store account of the listing's plugin, by account id.
- `Node`: A branch library, by node id (`node:<node_id>` provenance).
- `Patron`: A patron who uploaded the book, by user id (`patron:<user id>`).

#### Holder::stored

```rust
pub fn stored(&self) -> String
```

The stored text: `account:<id>`, `node:<id>` or `patron:<user id>`.

#### Holder::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Parses stored holder text; `None` for any other shape.

Implements: `Clone`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### Reporter

```rust
pub enum Reporter {
    Library,
    Outside,
}
```

Whose word a listing is.

The library's own word is what its stores answer to it (a scan, a
catalog search) or to a branch it trusts with everybody's work.
Anything a patron, their own branch or another library says is outside
word: the resolver files it, but never lets it change or widen a row the
library vouches for (see [`crate::resolve()`](README.md#resolve)).

**Variants**

- `Library`: The library itself, or a branch trusted with everybody's work.
- `Outside`: A patron, a patron's own branch, or another library.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

### ListingError

```rust
pub enum ListingError {
    Blank(&'static str),
    TooLong(&'static str),
    TooMany(&'static str),
    NegativeDuration,
    MissingKind(&'static str),
}
```

Why a draft listing was refused.

**Variants**

- `Blank`: A required field (plugin key, product id or title) is blank.
- `TooLong`: A text field is longer than [`MAX_TEXT_BYTES`](#max_text_bytes).
- `TooMany`: A list holds more entries than its limit.
- `NegativeDuration`: The runtime is negative.
- `MissingKind`: A kind (work, expression or media) is absent: every record names
  all three, so a plugin that leaves one unspecified is refused.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Functions

### stored_marketplace

```rust
pub fn stored_marketplace(raw: &str) -> String
```

The stored spelling of a marketplace a source reported: trimmed,
lower-cased, and [`DEFAULT_MARKETPLACE`](#default_marketplace) when blank.

### stored_product_id

```rust
pub fn stored_product_id(raw: &str) -> String
```

The stored spelling of a product id a source reported: its words
joined by single spaces, as a listing keeps it, so a title row holding
the raw value still finds its listing.

### work_match_key

```rust
pub fn work_match_key<'a>(title: &str, authors: impl Iterator<Item = &'a str>) -> String
```

The work matcher's key for a title and its authors.

#### Arguments

* `title` - Work title (decoded, any case).
* `authors` - Author display names.

#### Returns

The `clean_title` of the title without its trailing edition markers
(see [`crate::strip_edition_marker`]: `First Family - Abridged` keys as
`First Family`) and the sorted, de-duplicated `clean_author` names
joined with unit separators; empty when either side is empty.

### canonical_language

```rust
pub fn canonical_language(raw: &str) -> String
```

The one spelling the resolver stores and compares for a language.

A language [`crate::normalize_language`](../bookclerk_language/README.md#normalize_language) recognises becomes its short
code (`English`, `eng` and `en-US` are all `en`), so the same recording
sold by two stores lands in one expression. Anything else is kept,
lower-cased, rather than dropped: an unrecognised language still only
matches itself.

#### Arguments

* `raw` - The language as a store or a stored row spells it.

#### Returns

The canonical code.

## Constants

### DEFAULT_MARKETPLACE

```rust
pub const DEFAULT_MARKETPLACE: &str = "us";
```

The marketplace a listing that names none is sold in.

### MAX_TEXT_BYTES

```rust
pub const MAX_TEXT_BYTES: usize = 4096;
```

Longest text field accepted, in bytes.

### MAX_IDENTIFIERS

```rust
pub const MAX_IDENTIFIERS: usize = 12;
```

Most identifiers one listing may carry; keeps one listing's link
batch within every database engine's statement cap.

### MAX_CREDITS

```rust
pub const MAX_CREDITS: usize = 128;
```

Most credits one listing may carry.

### MAX_SERIES

```rust
pub const MAX_SERIES: usize = 12;
```

Most series entries one listing may carry; small enough that a work's
series and series entries are written in one credit batch, so they are
never left part-written.

### MAX_STORE_IDS

```rust
pub const MAX_STORE_IDS: usize = _;
```

Most store ids one listing may carry for its credits and series.

### MAX_STORE_ID_BYTES

```rust
pub const MAX_STORE_ID_BYTES: usize = 128;
```

Longest store id for a series or contributor kept, in bytes; a longer
one is dropped (the entity then joins by a shared work only).
