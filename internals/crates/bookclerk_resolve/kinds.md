# bookclerk_resolve::kinds

Closed vocabularies of the library data model.

Each enum is matched exhaustively in Rust, carried as a capnp enum on the
plugin wire, and stored as text under a `CHECK` constraint in SQL. The
[`as_str`](#workkindas_str) spellings are those stored values; a new
variant is appended to all three at once.

| Item | Kind | Summary |
| --- | --- | --- |
| [`WorkKind`](#workkind) | enum | What family of creative work a work is (`works.kind`). |
| [`ExpressionKind`](#expressionkind) | enum | How a work is realised (`expressions.kind`). |
| [`MediaKind`](#mediakind) | enum | Carrier of an edition (`editions.media_kind`). |
| [`WorkFormat`](#workformat) | enum | What a patron reads or listens to a work as: the tabs of the Library and the switch on a book's page. |
| [`Abridgement`](#abridgement) | enum | Whether an expression is abridged (`expressions.abridgement`). |
| [`IdentifierScheme`](#identifierscheme) | enum | Scheme of an external identifier; it fixes level and strength. |
| [`Strength`](#strength) | enum | Whether an edition identifier names exactly one edition. |
| [`Level`](#level) | enum | The bibliographic level a credit or identifier attaches to. |
| [`CreditRole`](#creditrole) | enum | What a contributor did (`credits.role`). |
| [`Entitlement`](#entitlement) | enum | How a holder came to own a listing (`holdings.entitlement`). |
| [`HoldingAccess`](#holdingaccess) | enum | Whether a holder can download or play a listing now (`holdings.access`). |
| [`sql_check_list`](#sql_check_list) | function | SQL `CHECK` list of an enum's stored values: `'a', 'b', 'c'`. |

## Enums

### WorkKind

```rust
pub enum WorkKind {
    Book,
    Podcast,
}
```

What family of creative work a work is (`works.kind`).

Whether a podcast work is a show or an episode is structural: an
episode has a parent work (`works.parent_work_id`), a show has none.

**Variants**

- `Book`: A book, in any expression and on any carrier.
- `Podcast`: A podcast: the show, or one episode of it when it has a parent.

#### WorkKind::ALL

```rust
pub const ALL: &'static [Self] = _
```

Every variant, in declaration order.

#### WorkKind::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The text stored for this value in SQL.

#### WorkKind::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Parses a stored value; `None` for text that names no variant.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### ExpressionKind

```rust
pub enum ExpressionKind {
    Text,
    Narration,
    Dramatisation,
    Graphic,
    OriginalAudio,
}
```

How a work is realised (`expressions.kind`).

A translation is not a kind: the expression's language and its
translator credits say it.

**Variants**

- `Text`: The written text, as sold in print and ebook editions.
- `Narration`: A reading of the text by one or more narrators.
- `Dramatisation`: A full-cast dramatisation or performance.
- `Graphic`: Sequential art: comics, graphic novels, manga.
- `OriginalAudio`: Audio that is itself the first realisation: podcast episodes,
  lectures, single-voice originals.

#### ExpressionKind::ALL

```rust
pub const ALL: &'static [Self] = _
```

Every variant, in declaration order.

#### ExpressionKind::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The text stored for this value in SQL.

#### ExpressionKind::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Parses a stored value; `None` for text that names no variant.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### MediaKind

```rust
pub enum MediaKind {
    Audio,
    Ebook,
    Print,
}
```

Carrier of an edition (`editions.media_kind`).

**Variants**

- `Audio`: Downloadable audio: audiobooks and podcast episodes.
- `Ebook`: A downloadable document: EPUB, PDF, CBZ and similar.
- `Print`: A printed edition.

#### MediaKind::ALL

```rust
pub const ALL: &'static [Self] = _
```

Every variant, in declaration order.

#### MediaKind::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The text stored for this value in SQL.

#### MediaKind::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Parses a stored value; `None` for text that names no variant.

#### MediaKind::acquirable

```rust
pub const fn acquirable(self) -> bool
```

Whether the host acquires editions of this carrier today.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### WorkFormat

```rust
pub enum WorkFormat {
    Audiobook,
    Podcast,
    Ebook,
    Comic,
    Print,
}
```

What a patron reads or listens to a work as: the tabs of the Library
and the switch on a book's page.

No table says an edition's format. [`WorkFormat::of`](#workformatof) derives it from
the kinds of its work, its expression and its carrier, so no source
of works has to name one. Declaration order is the order of the tabs.

**Variants**

- `Audiobook`: A book to listen to: a reading, a dramatisation or a lecture.
- `Podcast`: A podcast, whatever its episodes come as.
- `Ebook`: The text of a book, as a file.
- `Comic`: Sequential art, on paper or as a file.
- `Print`: The text of a book, on paper.

#### WorkFormat::ALL

```rust
pub const ALL: &'static [Self] = _
```

Every variant, in declaration order.

#### WorkFormat::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The text stored for this value in SQL.

#### WorkFormat::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Parses a stored value; `None` for text that names no variant.

#### WorkFormat::of

```rust
pub const fn of(work: WorkKind, expression: ExpressionKind, media: MediaKind) -> Self
```

The format of one edition.

##### Arguments

* `work` - The kind of the work it belongs to.
* `expression` - How that work is realised in it.
* `media` - What it comes on.

#### WorkFormat::is_audio

```rust
pub const fn is_audio(self) -> bool
```

Whether it is listened to, so the player can play it.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### Abridgement

```rust
pub enum Abridgement {
    Unknown,
    Unabridged,
    Abridged,
}
```

Whether an expression is abridged (`expressions.abridgement`).

**Variants**

- `Unknown`: The source did not say. Never matches any value, itself included.
- `Unabridged`: The full text.
- `Abridged`: A shortened text.

#### Abridgement::ALL

```rust
pub const ALL: &'static [Self] = _
```

Every variant, in declaration order.

#### Abridgement::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The text stored for this value in SQL.

#### Abridgement::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Parses a stored value; `None` for text that names no variant.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### IdentifierScheme

```rust
pub enum IdentifierScheme {
    Isbn,
    Asin,
    OpenLibraryEdition,
    OpenLibraryWork,
    HardcoverBook,
    HardcoverEdition,
    CatalogEdition,
    CatalogWork,
    SourceEdition,
    SourceWork,
}
```

Scheme of an external identifier; it fixes level and strength.

**Variants**

- `Isbn`: ISBN, normalised to ISBN-13; a weak edition identifier.
- `Asin`: Amazon ASIN in one marketplace; a strong edition identifier.
- `OpenLibraryEdition`: OpenLibrary edition id (`OL…M`); a strong edition identifier.
- `OpenLibraryWork`: OpenLibrary work id (`OL…W`); names a work.
- `HardcoverBook`: Hardcover book id (decimal); names a work.
- `HardcoverEdition`: Hardcover edition id (decimal); a strong edition identifier.
- `CatalogEdition`: Global catalog id of an edition (`E…`); a strong edition identifier.
- `CatalogWork`: Global catalog id of a work (`W…`); names a work.
- `SourceEdition`: Another source's id of an edition, as `label:value`; a strong
  edition identifier.
- `SourceWork`: Another source's id of a work, as `label:value`; names a work.

#### IdentifierScheme::ALL

```rust
pub const ALL: &'static [Self] = _
```

Every variant, in declaration order.

#### IdentifierScheme::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The text stored for this value in SQL.

#### IdentifierScheme::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Parses a stored value; `None` for text that names no variant.

#### IdentifierScheme::level

```rust
pub const fn level(self) -> Level
```

The level whose identifier table this scheme lands in.

#### IdentifierScheme::strength

```rust
pub const fn strength(self) -> Strength
```

Whether an edition identifier of this scheme is strong or weak.

Work identifiers report [`Strength::Strong`]: one names one work.

#### IdentifierScheme::marketplace_scoped

```rust
pub const fn marketplace_scoped(self) -> bool
```

Whether a value of this scheme is scoped to a marketplace.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### Strength

```rust
pub enum Strength {
    Strong,
    Weak,
}
```

Whether an edition identifier names exactly one edition.

**Variants**

- `Strong`: Names exactly one edition; unique across the library.
- `Weak`: Shared in practice; only proposes a candidate edition.

#### Strength::ALL

```rust
pub const ALL: &'static [Self] = _
```

Every variant, in declaration order.

#### Strength::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The text stored for this value in SQL.

#### Strength::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Parses a stored value; `None` for text that names no variant.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### Level

```rust
pub enum Level {
    Work,
    Expression,
    Edition,
}
```

The bibliographic level a credit or identifier attaches to.

**Variants**

- `Work`: The work.
- `Expression`: The expression.
- `Edition`: The edition.

#### Level::ALL

```rust
pub const ALL: &'static [Self] = _
```

Every variant, in declaration order.

#### Level::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The text stored for this value in SQL.

#### Level::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Parses a stored value; `None` for text that names no variant.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### CreditRole

```rust
pub enum CreditRole {
    Author,
    Narrator,
    Translator,
    Editor,
    Illustrator,
    Publisher,
    Host,
    Cast,
    Adaptor,
}
```

What a contributor did (`credits.role`).

**Variants**

- `Author`: Wrote the work.
- `Narrator`: Reads the text in a narration.
- `Translator`: Translated the text.
- `Editor`: Edited the work or edition.
- `Illustrator`: Illustrated the work or edition.
- `Publisher`: Published the edition.
- `Host`: Hosts a podcast.
- `Cast`: Performs a part in a dramatisation.
- `Adaptor`: Adapted the work into a dramatisation.

#### CreditRole::ALL

```rust
pub const ALL: &'static [Self] = _
```

Every variant, in declaration order.

#### CreditRole::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The text stored for this value in SQL.

#### CreditRole::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Parses a stored value; `None` for text that names no variant.

#### CreditRole::default_level

```rust
pub const fn default_level(self) -> Level
```

The level this role attaches to unless a source says otherwise.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### Entitlement

```rust
pub enum Entitlement {
    Purchase,
    Plus,
    Loan,
    Free,
    Own,
}
```

How a holder came to own a listing (`holdings.entitlement`).

**Variants**

- `Purchase`: Bought outright.
- `Plus`: Included with a store membership while it lasts.
- `Loan`: Borrowed for a time.
- `Free`: Given away by the store.
- `Own`: The holder's own copy, uploaded by them rather than bought from
  a store (a `core.import` listing).

#### Entitlement::ALL

```rust
pub const ALL: &'static [Self] = _
```

Every variant, in declaration order.

#### Entitlement::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The text stored for this value in SQL.

#### Entitlement::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Parses a stored value; `None` for text that names no variant.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### HoldingAccess

```rust
pub enum HoldingAccess {
    Available,
    Ended,
}
```

Whether a holder can download or play a listing now
(`holdings.access`).

A store can keep a title in a holder's library after its terms end,
such as a membership title that left the catalog: the holding stays,
so the title still counts as theirs, but nothing can acquire it.

**Variants**

- `Available`: The holder can download and play the title now.
- `Ended`: The title stays in the holder's library, but the store does not
  let them download or play it now.

#### HoldingAccess::ALL

```rust
pub const ALL: &'static [Self] = _
```

Every variant, in declaration order.

#### HoldingAccess::as_str

```rust
pub const fn as_str(self) -> &'static str
```

The text stored for this value in SQL.

#### HoldingAccess::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Parses a stored value; `None` for text that names no variant.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

## Functions

### sql_check_list

```rust
pub fn sql_check_list(values: impl IntoIterator<Item = &'static str>) -> String
```

SQL `CHECK` list of an enum's stored values: `'a', 'b', 'c'`.

#### Arguments

* `values` - The stored spellings, usually `Enum::ALL` mapped through `as_str`.

#### Returns

The comma-separated, single-quoted list for an `IN (…)` clause.
