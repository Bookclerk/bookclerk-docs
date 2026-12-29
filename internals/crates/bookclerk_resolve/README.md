# bookclerk_resolve

Sans-IO resolver for the library data model.

Storefronts describe what they sell; the host decides identity. This
crate maps one store listing to an FRBR edition, expression and work
([library data model ADR](https://github.com/Bookclerk/bookclerk/blob/main/docs/adr/library-data-model.md)):

1. [`Listing::from_draft`](listing.md#listingfrom_draft) validates and normalises what a plugin
   reported. It is the untrusted-input boundary.
2. The caller reads a [`Snapshot`](model.md#snapshot) of the stored rows that bear on the
   listing (the store from SQL, [`memory::MemoryCatalog`](memory.md#memorycatalog) from memory).
3. [`resolve`](#resolve) returns a [`Plan`]: the rows to insert, the identifiers to
   attach, the conflicts to record for an Administrator and the events
   to publish. The caller applies it as one atomic batch.

Nothing here performs I/O, so the fuzz target (`library_resolve`), the
replay test and the store all drive the same code.

| Item | Kind | Summary |
| --- | --- | --- |
| [`IdSource`](#idsource) | trait | Mints ids for new rows; the store uses UUIDs, tests use counters. |
| [`BookTitle`](#booktitle) | struct | A listing's title, read for which book of its series it names. |
| [`EntityKind`](#entitykind) | enum | The kind of row a new id is minted for. |
| [`Place`](#place) | enum | What a position label says about where in its series a listing stands. |
| [`resolve`](#resolve) | function | Resolves one listing against a snapshot of the stored rows. |
| [`resolve_catalog`](#resolve_catalog) | function | Resolves a catalog listing (a title a store sells that nobody in the library holds) against a snapshot of the stored rows. |
| [`title_with_subtitle`](#title_with_subtitle) | function | A listing's title with the subtitle the store gives apart from it, as `BookTitle::read` takes it. |

## Re-exports

- [`bookclerk_language::normalize_language`](../bookclerk_language/README.md#normalize_language)
- [`identifiers::is_source_label`](identifiers.md#is_source_label)
- [`identifiers::normalize_identifier`](identifiers.md#normalize_identifier)
- [`identifiers::IdentifierKey`](identifiers.md#identifierkey)
- [`identifiers::RESERVED_SOURCE_LABELS`](identifiers.md#reserved_source_labels)
- [`kinds::Abridgement`](kinds.md#abridgement)
- [`kinds::CreditRole`](kinds.md#creditrole)
- [`kinds::Entitlement`](kinds.md#entitlement)
- [`kinds::ExpressionKind`](kinds.md#expressionkind)
- [`kinds::HoldingAccess`](kinds.md#holdingaccess)
- [`kinds::IdentifierScheme`](kinds.md#identifierscheme)
- [`kinds::Level`](kinds.md#level)
- [`kinds::MediaKind`](kinds.md#mediakind)
- [`kinds::Strength`](kinds.md#strength)
- [`kinds::WorkFormat`](kinds.md#workformat)
- [`kinds::WorkKind`](kinds.md#workkind)
- [`labels::clean_series_name`](labels.md#clean_series_name)
- [`labels::series_key`](labels.md#series_key)
- [`labels::strip_edition_marker`](labels.md#strip_edition_marker)
- [`listing::stored_marketplace`](listing.md#stored_marketplace)
- [`listing::stored_product_id`](listing.md#stored_product_id)
- [`listing::work_match_key`](listing.md#work_match_key)
- [`listing::Credit`](listing.md#credit)
- [`listing::DraftStoreId`](listing.md#draftstoreid)
- [`listing::Holder`](listing.md#holder)
- [`listing::HoldingDraft`](listing.md#holdingdraft)
- [`listing::Listing`](listing.md#listing)
- [`listing::ListingDraft`](listing.md#listingdraft)
- [`listing::ListingError`](listing.md#listingerror)
- [`listing::ListingKey`](listing.md#listingkey)
- [`listing::Reporter`](listing.md#reporter)
- [`listing::SeriesEntry`](listing.md#seriesentry)
- [`listing::StoreEntityKind`](listing.md#storeentitykind)
- [`model::Conflict`](model.md#conflict)
- [`model::CreditWrite`](model.md#creditwrite)
- [`model::EditionIdentifierRow`](model.md#editionidentifierrow)
- [`model::EditionRow`](model.md#editionrow)
- [`model::Event`](model.md#event)
- [`model::ExpressionRow`](model.md#expressionrow)
- [`model::HoldingRow`](model.md#holdingrow)
- [`model::LinkReason`](model.md#linkreason)
- [`model::ListingRow`](model.md#listingrow)
- [`model::Override`](model.md#override)
- [`model::Plan`](model.md#plan)
- [`model::SeriesWrite`](model.md#serieswrite)
- [`model::Snapshot`](model.md#snapshot)
- [`model::WorkConfirmation`](model.md#workconfirmation)
- [`model::WorkIdentifierRow`](model.md#workidentifierrow)
- [`model::WorkMatchKey`](model.md#workmatchkey)
- [`model::WorkParent`](model.md#workparent)
- [`model::WorkReason`](model.md#workreason)
- [`model::WorkRow`](model.md#workrow)

## Modules

- [`fuzzing`](fuzzing.md): Fuzz input decoding and the oracle the `library_resolve` target checks.
- [`identifiers`](identifiers.md): External identifiers: normalisation and the key they are stored under.
- [`kinds`](kinds.md): Closed vocabularies of the library data model.
- [`labels`](labels.md): Store labels that name the same thing in different spellings.
- [`listing`](listing.md): The validated listing a storefront reports, and who holds it.
- [`memory`](memory.md): An in-memory library that reads snapshots and applies plans.
- [`model`](model.md): Stored rows the resolver reads, the snapshot of them it is given, and the plan of writes it returns.
- [`names`](names.md): Reading the names a store credits: splitting a display string of several names, and the notes a store appends to a name to say what the person did (`Louise Maude - translator`).
- [`normalize`](normalize.md): Title and author cleaning for compares.

## Traits

### IdSource

```rust
pub trait IdSource {
    fn next_id(&mut self, kind: EntityKind) -> String;
    fn edition_id(&mut self, key: &ListingKey) -> String;
}
```

Mints ids for new rows; the store uses UUIDs, tests use counters.

#### IdSource::next_id

```rust
fn next_id(&mut self, kind: EntityKind) -> String
```

A fresh id, never returned before, for a new row of `kind`.

#### IdSource::edition_id

```rust
fn edition_id(&mut self, key: &ListingKey) -> String
```

The id for a new edition first seen through the listing `key`.

The store derives it from `key`, so every node that resolves the same
listing first mints the same edition id. The resolver mints an
edition only for a listing with no stored edition, but that
listing's first edition can outlive it (holding other listings), so
a caller deriving ids must check the id is free; the store mints a
random one when it is not. The default is [`IdSource::next_id`](#idsourcenext_id).

Implemented by: `CounterIds`

## Structs

### BookTitle

```rust
pub struct BookTitle {
    /* private fields */
}
```

A listing's title, read for which book of its series it names.

#### BookTitle::read

```rust
pub fn read(title: &str, series: &str) -> Self
```

Reads `title`, a book of the series named `series`.

##### Arguments

* `title` - The display title, HTML entities decoded.
* `series` - The series' name.

#### BookTitle::is_box_set

```rust
pub fn is_box_set(&self) -> bool
```

Whether it names several books sold as one.

#### BookTitle::detail

```rust
pub fn detail(&self) -> usize
```

How many things beside its name narrow it down. A title with fewer
can name the same book as each of two that differ
([`Self::same_book`](#booktitlesame_book)), so read those with most first when gathering
copies.

#### BookTitle::same_book

```rust
pub fn same_book(&self, other: &Self) -> bool
```

Whether this and `other`, at one place in one series by one author,
name one book.

##### Returns

`false` when either is a box set, when only one is a dramatisation or
a given part of a longer recording, when their titles differ, and
when each says something in a subtitle, a note in parentheses or a
number that the other does not.

#### BookTitle::contradicts

```rust
pub fn contradicts(&self, other: &Self) -> bool
```

Whether this and `other` share a name but say different things
beside it, as `Star Wars: Alliances` and `Star Wars: Treason` do: two
books, also when a third title (`Star Wars`) fits both.

#### BookTitle::all_name_one_book

```rust
pub fn all_name_one_book<'a>(
    pairs: impl IntoIterator<Item = (&'a Self, &'a Self)>,
) -> bool
```

Whether the titles of two books, at one place in one series, name one
book: some two of them do ([`Self::same_book`](#booktitlesame_book)) and no two
contradict each other ([`Self::contradicts`](#booktitlecontradicts)).

Each may have several titles, as when stores title it differently.
Titles for different parts of a longer recording say that they are
two, unless both books have a title for the same part: then each is
the whole, sold in parts. A title that names a box set is one of
several books, so nothing beside it makes them one.

##### Arguments

* `pairs` - Each title of the one with each of the other.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### EntityKind

```rust
pub enum EntityKind {
    Work,
    Expression,
    Edition,
    Listing,
}
```

The kind of row a new id is minted for.

**Variants**

- `Work`: A work.
- `Expression`: An expression.
- `Edition`: An edition.
- `Listing`: A store listing.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### Place

```rust
pub enum Place {
    One(f64),
    Several(Vec<(f64, f64)>),
}
```

What a position label says about where in its series a listing stands.

**Variants**

- `One`: One place, such as `2`, `2.5` or `Book 2`.
- `Several`: Several places, such as `1-3` or `1 & 3`: a box set. Each is a run
  from its first to its last place, which are equal for a single one.

#### Place::read

```rust
pub fn read(label: &str) -> Option<Self>
```

Reads a position label.

##### Arguments

* `label` - The position as a store gave it (`1`, `2.5`, `1-3`,
  `1 & 3`).

##### Returns

`None` when the label has no number.

#### Place::named

```rust
pub fn named(&self) -> Vec<f64>
```

The places it names one by one: the ends of each run and the whole
numbers between them. A run of more than a hundred places is left
out, as no set of books is that long.

#### Place::covers

```rust
pub fn covers(&self, at: f64) -> bool
```

Whether `at` is this place or one of these.

Implements: `Clone`, `Debug`, `PartialEq`

## Functions

### resolve

```rust
pub fn resolve(
    listing: &Listing,
    holding: &HoldingDraft,
    snapshot: &Snapshot,
    ids: &mut dyn IdSource,
) -> Plan
```

Resolves one listing against a snapshot of the stored rows.

#### Arguments

* `listing` - The validated listing.
* `holding` - Who holds it and how.
* `snapshot` - The stored rows that bear on it ([`Snapshot`](model.md#snapshot) states
  what the caller must include).
* `ids` - Mints ids for the rows the plan creates.

#### Returns

The plan of writes. Resolving the same listing again after applying
the plan returns a plan for which [`Plan::is_noop`](model.md#planis_noop) holds.

### resolve_catalog

```rust
pub fn resolve_catalog(
    listing: &Listing,
    snapshot: &Snapshot,
    ids: &mut dyn IdSource,
) -> Plan
```

Resolves a catalog listing (a title a store sells that nobody in the
library holds) against a snapshot of the stored rows.

The listing reaches a work, an expression and an edition exactly as
[`resolve`](#resolve) would place it, so a later scan of the same product finds
the same rows; the plan carries no holding, so the library does not
hold the edition.

#### Arguments

* `listing` - The validated listing.
* `snapshot` - The stored rows that bear on it.
* `ids` - Mints ids for the rows the plan creates.

#### Returns

The plan of writes, with [`Plan::holding`](model.md#plan) set to `None`.

### title_with_subtitle

```rust
pub fn title_with_subtitle(title: &str, subtitle: Option<&str>) -> String
```

A listing's title with the subtitle the store gives apart from it, as
[`BookTitle::read`](#booktitleread) takes it.

#### Arguments

* `title` - The display title.
* `subtitle` - The subtitle, when the store has one.

#### Returns

`title` alone when it ends in that subtitle already.
