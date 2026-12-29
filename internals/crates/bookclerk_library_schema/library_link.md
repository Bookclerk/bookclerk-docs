# bookclerk_library_schema::library_link

Named-atomic parameters for writing a resolved listing.

[`bookclerk_resolve::resolve`](../bookclerk_resolve/README.md#resolve) decides what a listing links to; these
types carry its plan to the database as host-compiled SQL batches
(`crate::DbAtomicParams::LinkListing` and
`crate::DbAtomicParams::WriteCredits`). The link is one atomic batch,
never a read-modify-write across statements, so it needs no interactive
transaction: every insert is guarded in its own `WHERE`
clause, and the batch answers `retry` when another writer got there
first, so the caller resolves again against the new rows.

| Item | Kind | Summary |
| --- | --- | --- |
| [`LinkWorkRow`](#linkworkrow) | struct | A new `works` row. |
| [`LinkExpressionRow`](#linkexpressionrow) | struct | A new `expressions` row. |
| [`LinkEditionRow`](#linkeditionrow) | struct | A new `editions` row. |
| [`LinkWorkParent`](#linkworkparent) | struct | The show a stored, show-less episode work gains. |
| [`LinkWorkMatchKey`](#linkworkmatchkey) | struct | The matcher key a stored work without one gains. |
| [`LinkEditionFill`](#linkeditionfill) | struct | Fields a listing fills on a stored edition that lacks them. |
| [`LinkExpressionFill`](#linkexpressionfill) | struct | Fields a listing fills on a stored expression that lacks them. |
| [`LinkIdentifierRow`](#linkidentifierrow) | struct | An `edition_identifiers` row to attach. |
| [`LinkWorkIdentifierRow`](#linkworkidentifierrow) | struct | A `work_identifiers` row to attach. |
| [`LinkConflictRow`](#linkconflictrow) | struct | A `resolution_conflicts` row to record. |
| [`LinkEvent`](#linkevent) | struct | A `core.events` row the link publishes when it commits. |
| [`LinkWorkConfirmation`](#linkworkconfirmation) | struct | The library's word for a stored work only outside word had made (`bookclerk_resolve::WorkConfirmation`). |
| [`ListingLinkParams`](#listinglinkparams) | struct | Everything one listing's link writes, as one atomic batch. |
| [`LinkHoldingRow`](#linkholdingrow) | struct | A `holdings` row a link batch inserts or refreshes. |
| [`EntityStoreIdRow`](#entitystoreidrow) | struct | A store's own id for a series or contributor, keyed as `series_identifiers` and `contributor_identifiers` key it. |
| [`ContributorRow`](#contributorrow) | struct | A contributor one listing credits, and how its row is found. |
| [`CreditRow`](#creditrow) | struct | A `credits` row. |
| [`SeriesRow`](#seriesrow) | struct | A series one listing names, and how its row is found: as for `ContributorRow`, by store id, then by an entry of `work_id` with the same `name_key`, else a new row with `id`. |
| [`SeriesEntryRow`](#seriesentryrow) | struct | A `series_entries` row. |
| [`CreditBatchParams`](#creditbatchparams) | struct | One batch of idempotent credit and series inserts. |
| [`MERGE_STATEMENTS`](#merge_statements) | constant | Statements a merge of two series or contributors takes: the merge record, moving the loser's credits or entries (two), its store ids and earlier merges, and deleting the loser. |

## Structs

### LinkWorkRow

```rust
pub struct LinkWorkRow {
    pub id: String,
    pub kind: String,
    pub title: String,
    pub match_key: String,
    pub parent_work_id: Option<String>,
}
```

A new `works` row.

**Fields**

- `id`: Work id.
- `kind`: Stored work kind (`book`, …).
- `title`: Display title.
- `match_key`: The work matcher's key; empty when never matched by text.
- `parent_work_id`: Parent show, for a podcast episode.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LinkExpressionRow

```rust
pub struct LinkExpressionRow {
    pub id: String,
    pub work_id: String,
    pub kind: String,
    pub language: Option<String>,
    pub abridgement: String,
    pub credit_key: String,
}
```

A new `expressions` row.

**Fields**

- `id`: Expression id.
- `work_id`: The work it realises.
- `kind`: Stored expression kind.
- `language`: Lower-cased language code when known.
- `abridgement`: Stored abridgement.
- `credit_key`: Sorted, cleaned performer names.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LinkEditionRow

```rust
pub struct LinkEditionRow {
    pub id: String,
    pub expression_id: String,
    pub media_kind: String,
    pub title: String,
    pub subtitle: Option<String>,
    pub published_at: Option<String>,
    pub duration_minutes: Option<i64>,
}
```

A new `editions` row.

**Fields**

- `id`: Edition id.
- `expression_id`: The expression it releases.
- `media_kind`: Stored media kind.
- `title`: Display title.
- `subtitle`: Subtitle.
- `published_at`: Publication date (RFC 3339).
- `duration_minutes`: Runtime in whole minutes.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LinkWorkParent

```rust
pub struct LinkWorkParent {
    pub work_id: String,
    pub parent_work_id: String,
}
```

The show a stored, show-less episode work gains.

**Fields**

- `work_id`: The episode work.
- `parent_work_id`: The show work.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LinkWorkMatchKey

```rust
pub struct LinkWorkMatchKey {
    pub work_id: String,
    pub kind: String,
    pub parent_work_id: Option<String>,
    pub match_key: String,
}
```

The matcher key a stored work without one gains.

**Fields**

- `work_id`: The work, whose stored key is empty.
- `kind`: Its stored kind; only works of this kind compete for the key.
- `parent_work_id`: Its show, for an episode; episodes only compete within one show.
- `match_key`: The key it gains.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LinkEditionFill

```rust
pub struct LinkEditionFill {
    pub subtitle: Option<String>,
    pub published_at: Option<String>,
    pub duration_minutes: Option<i64>,
}
```

Fields a listing fills on a stored edition that lacks them.

**Fields**

- `subtitle`: Subtitle.
- `published_at`: Publication date (RFC 3339).
- `duration_minutes`: Runtime in whole minutes.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LinkExpressionFill

```rust
pub struct LinkExpressionFill {
    pub expression_id: String,
    pub kind: String,
    pub language: Option<String>,
    pub abridgement: String,
    pub credit_key: String,
}
```

Fields a listing fills on a stored expression that lacks them.

Each value is written only where the stored one is unknown: a NULL
language, an `unknown` abridgement or an empty performer key.

**Fields**

- `expression_id`: The stored expression to fill.
- `kind`: Stored expression kind; a row of another kind is left alone.
- `language`: BCP 47 language tag.
- `abridgement`: Stored abridgement (`unknown` fills nothing).
- `credit_key`: Normalised performer credit key (empty fills nothing).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LinkIdentifierRow

```rust
pub struct LinkIdentifierRow {
    pub scheme: String,
    pub value: String,
    pub marketplace: String,
    pub strength: String,
    pub strong_key: Option<String>,
}
```

An `edition_identifiers` row to attach.

**Fields**

- `scheme`: Stored scheme.
- `value`: Normalised value.
- `marketplace`: Lower-cased marketplace for a scoped scheme; empty otherwise.
- `strength`: `strong` or `weak`.
- `strong_key`: Unique key of a strong identifier.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LinkWorkIdentifierRow

```rust
pub struct LinkWorkIdentifierRow {
    pub scheme: String,
    pub value: String,
}
```

A `work_identifiers` row to attach.

**Fields**

- `scheme`: Stored scheme.
- `value`: Normalised value.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LinkConflictRow

```rust
pub struct LinkConflictRow {
    pub kind: String,
    pub subject_ids: String,
}
```

A `resolution_conflicts` row to record.

**Fields**

- `kind`: Stored conflict kind (`strong_identifiers`, …).
- `subject_ids`: JSON array of the edition or work ids involved.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LinkEvent

```rust
pub struct LinkEvent {
    pub id: String,
    pub event_type: String,
    pub account_id: String,
    pub source: String,
    pub dedup_key: String,
    pub payload: String,
    pub ordering_key: String,
}
```

A `core.events` row the link publishes when it commits.

**Fields**

- `id`: Event id (UUID).
- `event_type`: Event type (`edition_linked`, `edition_updated`, `holding_added`).
- `account_id`: Tenant account id; empty for library-wide events.
- `source`: PluginKey of the storefront that reported the listing.
- `dedup_key`: Unique with the event type; a replay never publishes twice.
- `payload`: Bounded JSON payload.
- `ordering_key`: FIFO key copied onto deliveries.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LinkWorkConfirmation

```rust
pub struct LinkWorkConfirmation {
    pub work_id: String,
    pub title: String,
    pub match_key: String,
    pub parent_work_id: Option<String>,
    pub edition_identifiers: Vec<LinkIdentifierRow>,
    pub work_identifiers: Vec<LinkWorkIdentifierRow>,
    pub edition: LinkEditionRow,
    pub expression: Option<LinkExpressionRow>,
}
```

The library's word for a stored work only outside word had made
(`bookclerk_resolve::WorkConfirmation`).

**Fields**

- `work_id`: The work.
- `title`: Its title from now on.
- `match_key`: The matcher key it must have for the confirmation to apply.
- `parent_work_id`: The show it must belong to, or `None` when it must have none.
- `edition_identifiers`: The identifiers of outside word the plan accounted for on the work's
  editions. Any other one there was added since, so the confirmation
  does not apply.
- `work_identifiers`: As `edition_identifiers`, on the work itself.
- `edition`: The listing's edition, as the listing describes it.
- `expression`: That edition's expression, as the listing describes it.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ListingLinkParams

```rust
pub struct ListingLinkParams {
    pub outside: bool,
    pub listing_confirmed: bool,
    pub work_confirmed: Option<LinkWorkConfirmation>,
    pub strong_keys_taken: Vec<String>,
    pub work_identifiers_taken: Vec<LinkWorkIdentifierRow>,
    pub listing_id: String,
    pub listing_is_new: bool,
    pub plugin_key: String,
    pub marketplace: String,
    pub product_id: String,
    pub title: String,
    pub categories: Option<String>,
    pub edition_id: String,
    pub stored_edition_id: Option<String>,
    pub gate_strong_keys: Vec<String>,
    pub new_work: Option<LinkWorkRow>,
    pub new_expression: Option<LinkExpressionRow>,
    pub new_edition: Option<LinkEditionRow>,
    pub edition_fill: Option<LinkEditionFill>,
    pub edition_retold: Option<LinkEditionRow>,
    pub expression_fill: Option<LinkExpressionFill>,
    pub expression_retold: Option<LinkExpressionRow>,
    pub work_parent: Option<LinkWorkParent>,
    pub known_rivals: Vec<String>,
    pub work_match_key: Option<LinkWorkMatchKey>,
    pub edition_identifiers: Vec<LinkIdentifierRow>,
    pub work_id: String,
    pub work_identifiers: Vec<LinkWorkIdentifierRow>,
    pub holding: Option<LinkHoldingRow>,
    pub conflicts: Vec<LinkConflictRow>,
    pub events: Vec<LinkEvent>,
    pub taste_mark: Option<String>,
}
```

Everything one listing's link writes, as one atomic batch.

**Fields**

- `outside`: True when the listing is outside word (a patron, their branch,
  another library): what the batch makes is not vouched for, and rows
  the library vouches for keep what they say.
- `listing_confirmed`: True when the batch drops what outside word said about the stored
  listing, because the library now reports it itself.
- `work_confirmed`: The stored work the listing confirms.
- `strong_keys_taken`: Strong keys taken off the doubtful editions outside word put them on.
- `work_identifiers_taken`: Work identifiers taken off doubtful works the same way.
- `listing_id`: Listing id (new or stored).
- `listing_is_new`: True when the batch inserts the listing.
- `plugin_key`: Storefront PluginKey.
- `marketplace`: Lower-cased marketplace.
- `product_id`: The store's product id.
- `title`: Title as the store lists it.
- `categories`: Store category labels.
- `edition_id`: The edition the listing reaches.
- `stored_edition_id`: The edition a stored listing sold when the plan was made; the
  refresh only applies while it still does, so a concurrent relink
  makes the batch answer `retry` instead of being overwritten.
- `gate_strong_keys`: Strong keys that must still be unowned for a new edition to be
  created; another writer taking one makes the batch answer `retry`.
- `new_work`: A new work.
- `new_expression`: A new expression.
- `new_edition`: A new edition.
- `edition_fill`: Fields to fill on a stored edition.
- `edition_retold`: The stored edition as the library's first listing of it describes it,
  in place of what outside word alone had said. Applies only while no
  listing the library vouches for sells the edition.
- `expression_fill`: Fields to fill on the stored edition's expression.
- `expression_retold`: As `edition_retold`, for that edition's expression: applies only
  while no such listing sells any of its editions.
- `work_parent`: A show link for a stored episode work that has none.
- `known_rivals`: Works with the new work's matcher key that the snapshot already
  held; any other same-key work stored since holds the new work back.
- `work_match_key`: A matcher key for a stored work that has none.
- `edition_identifiers`: Edition identifiers to attach.
- `work_id`: The work work identifiers attach to.
- `work_identifiers`: Work identifiers to attach.
- `holding`: The holding to insert or refresh; `None` for a catalog listing
  nobody in the library holds.
- `conflicts`: Conflicts to record.
- `events`: Events to publish.
- `taste_mark`: When set, the batch marks the listing's work for a taste row
  refresh at this time (RFC 3339, microseconds, UTC) once the listing
  sells the planned edition and somebody holds the work: the write
  announces no library event, so its caller refreshes the row next,
  and the mark has the heartbeat do it when that refresh fails.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LinkHoldingRow

```rust
pub struct LinkHoldingRow {
    pub holder: String,
    pub holding_id: String,
    pub entitlement: String,
    pub access: Option<String>,
    pub purchased_at: Option<String>,
}
```

A `holdings` row a link batch inserts or refreshes.

**Fields**

- `holder`: Stored holder (`account:<id>` of an account of the listing's plugin,
  or `node:<id>`); the typed holder columns are derived from it.
- `holding_id`: Id a new holding is inserted with; the `holding_added` event names
  it, so a later holding of the same listing announces itself again.
- `entitlement`: Stored entitlement.
- `access`: Access a store scan reported (`available` or `ended`). `None` when
  the write does not know it (any writer but a scan, or a batch
  written before the field existed): a new holding is then available
  and a stored one keeps its access and its entitlement.
- `purchased_at`: When the holder bought or added it (RFC 3339).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### EntityStoreIdRow

```rust
pub struct EntityStoreIdRow {
    pub scheme: String,
    pub marketplace: String,
    pub value: String,
}
```

A store's own id for a series or contributor, keyed as
`series_identifiers` and `contributor_identifiers` key it.

**Fields**

- `scheme`: The store's plugin key.
- `marketplace`: Lower-cased marketplace the id was reported in.
- `value`: The id, trimmed.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ContributorRow

```rust
pub struct ContributorRow {
    pub id: String,
    pub name: String,
    pub sort_name: String,
    pub name_key: String,
    pub work_id: String,
    pub store_id: Option<EntityStoreIdRow>,
    pub merge_id: Option<String>,
    pub attach: bool,
    pub authors_only: bool,
}
```

A contributor one listing credits, and how its row is found.

The row the credits use is, in order: the contributor `store_id`
already names; the contributor of a credit on `work_id` (or any of its
expressions or editions) with the same `name_key`; or a new row with
`id`. A name alone never joins two works (see
`docs/adr/entity-identity.md`).

**Fields**

- `id`: Id of the row made when no stored contributor is found: derived from
  the store id when there is one, else from the cleaned name and work.
- `name`: Display name.
- `sort_name`: Name for sorting.
- `name_key`: Cleaned name; the shared-work join compares it.
- `work_id`: The work the listing's credits are on.
- `store_id`: The store's own id for the contributor, when it reported one.
- `merge_id`: When set, the batch merges the contributor the shared work names
  into the one the store id names, if the two differ, under this
  `entity_merges` id.
- `attach`: When true, the batch attaches `store_id` to the contributor found
  by the shared work (or the row made for the listing).
- `authors_only`: When true, the shared-work join only finds a contributor credited
  on the work as an author, so an id a catalog gives an author never
  lands on a narrator of the same name.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### CreditRow

```rust
pub struct CreditRow {
    pub target_kind: String,
    pub target_id: String,
    pub contributor_id: String,
    pub role: String,
    pub position: i64,
}
```

A `credits` row.

**Fields**

- `target_kind`: `work`, `expression` or `edition`.
- `target_id`: Target id.
- `contributor_id`: Contributor id.
- `role`: Stored role.
- `position`: Billing position.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SeriesRow

```rust
pub struct SeriesRow {
    pub id: String,
    pub name: String,
    pub name_key: String,
    pub work_id: String,
    pub store_id: Option<EntityStoreIdRow>,
    pub merge_id: Option<String>,
    pub attach: bool,
}
```

A series one listing names, and how its row is found: as for
[`ContributorRow`](#contributorrow), by store id, then by an entry of `work_id` with the
same `name_key`, else a new row with `id`.

**Fields**

- `id`: Id of the row made when no stored series is found: derived from the
  store id when there is one, else from the cleaned name and work.
- `name`: Display name.
- `name_key`: Cleaned name; the shared-work join compares it.
- `work_id`: The work the listing places in the series.
- `store_id`: The store's own id for the series, when it reported one.
- `merge_id`: As [`ContributorRow::merge_id`](#contributorrow).
- `attach`: As [`ContributorRow::attach`](#contributorrow).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SeriesEntryRow

```rust
pub struct SeriesEntryRow {
    pub series_id: String,
    pub work_id: String,
    pub language: String,
    pub position: Option<String>,
    pub sort_position: Option<f64>,
}
```

A `series_entries` row.

**Fields**

- `series_id`: Series id.
- `work_id`: Work id.
- `language`: The language whose recordings are in the series; `""` for any.
- `position`: Position label.
- `sort_position`: Sortable position.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### CreditBatchParams

```rust
pub struct CreditBatchParams {
    pub unless_vouched: Option<String>,
    pub contributors: Vec<ContributorRow>,
    pub credits: Vec<CreditRow>,
    pub series: Vec<SeriesRow>,
    pub series_entries: Vec<SeriesEntryRow>,
    pub events: Vec<LinkEvent>,
}
```

One batch of idempotent credit and series inserts.

Contributors and series precede the rows that reference them, in this
batch or an earlier one.

**Fields**

- `unless_vouched`: Set for outside word: the credits and series entries are written, and
  store ids attached and merged by, only while the library does not
  vouch for this work.
- `contributors`: Contributors to insert when missing.
- `credits`: Credits to insert when missing.
- `series`: Series to insert when missing.
- `series_entries`: Series entries to insert when missing.
- `events`: Events to publish once the rows above are written: the last batch
  of a link carries one `edition_updated` for the listing's edition,
  so consumers that derive from credits and series (the library page
  index, the works search index) refresh after them. Each is
  published only while some listing of any edition of its edition's
  work is held.

#### CreditBatchParams::statement_count

```rust
pub fn statement_count(&self) -> usize
```

The number of statements the batch compiles to.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

## Constants

### MERGE_STATEMENTS

```rust
pub const MERGE_STATEMENTS: usize = 6;
```

Statements a merge of two series or contributors takes: the merge
record, moving the loser's credits or entries (two), its store ids and
earlier merges, and deleting the loser.
