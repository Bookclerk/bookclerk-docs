# bookclerk_genres

Bookclerk's genre vocabulary and the matcher that maps store and metadata
genre labels onto it.

Stores and metadata sources describe genres in their own words: Audible
sends category ladders ("Science Fiction & Fantasy > Fantasy > Epic"),
publishers send flat tags, ONIX feeds send BISAC or Thema codes. Plugins
hand those labels to the host unchanged, split into pieces; this crate
turns each ladder into concepts from one curated vocabulary in four facets
(genre, audience, form, theme), so the library and Discover can filter on
a short tree instead of every store's spelling.

The vocabulary is `vocab/vocabulary.toml`, curated by pull request. The
Thema scheme and the BISAC-to-Thema mapping are EDItEUR's own files,
bundled unmodified in `vocab/editeur/` as its licence asks and read on
first use. Everything here is sans-IO: the bundled data is compiled in
and matching is a pure function over label text, so tests
and fuzzing drive the same code the host does. See
`docs/adr/genre-vocabulary.md`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`LabelPiece`](#labelpiece) | struct | One piece of a genre label path, as a plugin sent it. |
| [`PathMatch`](#pathmatch) | struct | The result of matching one label path. |
| [`Concept`](#concept) | struct | One concept of the vocabulary. |
| [`ConceptId`](#conceptid) | struct | A concept's stable identifier, such as `epic-fantasy`. |
| [`InvalidConceptId`](#invalidconceptid) | struct | The error returned when text is not a valid `ConceptId`. |
| [`Vocabulary`](#vocabulary) | struct | The parsed and validated vocabulary, with the lookup tables the matcher reads. |
| [`MatchKind`](#matchkind) | enum | How a concept was matched, strongest first. The resolver weighs a match by its kind and by how much it trusts the source. |
| [`PieceOutcome`](#pieceoutcome) | enum | What happened to one piece of a path. |
| [`Facet`](#facet) | enum | One of the vocabulary's four independent dimensions. A book carries concepts from any number of facets at once. |
| [`VocabularyError`](#vocabularyerror) | enum | The error returned when vocabulary data does not parse or breaks one of the vocabulary's rules. |
| [`label_key`](#label_key) | function | Reduces a genre label to its lookup key. |
| [`similarity`](#similarity) | function | Measures how alike two lookup keys are, from 0 (nothing shared) to 100 (identical). |

## Structs

### LabelPiece

```rust
pub struct LabelPiece<'a> {
    pub name: &'a str,
    pub source_id: Option<&'a str>,
}
```

One piece of a genre label path, as a plugin sent it.

**Fields**

- `name`: The piece's display text, such as "Epic" or "FIC009000".
- `source_id`: The source's own identifier for the piece, when it has one (an
  Audible category id, or a code an ONIX feed carried). Only Thema and
  BISAC codes in it are matched here; the host keys other ids by the
  plugin that sent them.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### PathMatch

```rust
pub struct PathMatch {
    pub pieces: Vec<PieceOutcome>,
    pub concepts: Vec<(ConceptId, MatchKind, usize)>,
}
```

The result of matching one label path.

**Fields**

- `pieces`: One outcome per input piece, in input order.
- `concepts`: The concepts the path stands for, most specific only: a concept is
  left out when a descendant also matched, and a composite category's
  other concepts are left out once a later piece narrowed it. Each
  comes with how it was matched and the index of the piece that
  matched it.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Concept

```rust
pub struct Concept {
    pub id: ConceptId,
    pub facet: Facet,
    pub parent: Option<ConceptId>,
    pub label: String,
    pub thema: Vec<String>,
}
```

One concept of the vocabulary.

**Fields**

- `id`: The concept's stable id.
- `facet`: The facet the concept belongs to.
- `parent`: The concept one level up in the same facet, or `None` for a root.
- `label`: The English name shown to patrons.
- `thema`: The Thema codes this concept stands for. A code below one of these
  in Thema's tree maps here too unless a deeper concept in the same
  facet lists it.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ConceptId

```rust
pub struct ConceptId(/* private */);
```

A concept's stable identifier, such as `epic-fantasy`.

Ids are lower-case ASCII letters, digits and single hyphens, never start
or end with a hyphen, and never change once released: stored genre
assignments, patron scopes and admin overrides refer to them.

#### ConceptId::parse

```rust
pub fn parse(text: &str) -> Result<Self, InvalidConceptId>
```

Parses a concept id.

##### Arguments

* `text` - The id as stored or written in the vocabulary file.

##### Returns

The validated id.

##### Errors

[`InvalidConceptId`](#invalidconceptid) when the text is empty, longer than 64 bytes, or
holds anything but lower-case ASCII letters, digits and single inner
hyphens.

#### ConceptId::as_str

```rust
pub fn as_str(&self) -> &str
```

Returns the id's text.

##### Returns

The id as stored.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### InvalidConceptId

```rust
pub struct InvalidConceptId(pub String);
```

The error returned when text is not a valid [`ConceptId`](#conceptid).

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `From<InvalidConceptId>`, `PartialEq`

### Vocabulary

```rust
pub struct Vocabulary {
    /* private fields */
}
```

The parsed and validated vocabulary, with the lookup tables the matcher
reads.

#### Vocabulary::match_path

```rust
pub fn match_path(&self, path: &[LabelPiece<'_>]) -> PathMatch
```

Matches one genre label path against the vocabulary.

##### Arguments

* `path` - The pieces, broadest first. A flat tag is a one-piece
  path.

##### Returns

Each piece's outcome and the most specific concepts the whole path
stands for.

#### Vocabulary::record_concepts

```rust
pub fn record_concepts(&self, paths: &[Vec<LabelPiece<'_>>]) -> Vec<&Concept>
```

Resolves all of one record's genre label paths.

Each path is matched on its own first. A one-piece path nothing
matched is then tried again with the concepts the record's other
paths matched as context, so a flat "Epic" beside "Fantasy" (a store
that sends a ladder as separate tags) finds Epic Fantasy. Concepts
another resolved concept sits below are left out.

##### Arguments

* `paths` - The record's label paths, each broadest first.

##### Returns

The record's most specific concepts, in first-matched order, each
once.

#### Vocabulary::settled_concepts

```rust
pub fn settled_concepts(&self, paths: &[Vec<LabelPiece<'_>>]) -> Vec<&Concept>
```

Resolves a record's genre label paths as [`Self::record_concepts`](#vocabularyrecord_concepts)
does, and lets one path settle what another leaves open.

A composite label ("Science Fiction & Fantasy") names each of its
members. When another label of the record names one of them, or a
concept below it, that is the one the record means, and the members
only the composite named are left out.

##### Arguments

* `paths` - The record's label paths, each broadest first.

##### Returns

The record's most specific concepts, in first-matched order, each
once.

#### Vocabulary::with_ancestors

```rust
pub fn with_ancestors<'a>(&'a self, concepts: &[&'a Concept]) -> Vec<&'a Concept>
```

Expands concepts with all their ancestors.

##### Arguments

* `concepts` - Concepts, such as [`Self::record_concepts`](#vocabularyrecord_concepts) returns.

##### Returns

Each concept followed by its ancestors nearest first, every concept
once.

#### Vocabulary::find

```rust
pub fn find(&self, value: &str) -> Option<&Concept>
```

Finds the concept a filter or scope value names.

##### Arguments

* `value` - A concept id, or a concept's label in any case and
  punctuation ("Epic Fantasy", "epic-fantasy").

##### Returns

The concept, or `None` when the value names none.

#### Vocabulary::value_concepts

```rust
pub fn value_concepts(&self, value: &str) -> Vec<&Concept>
```

The concepts a filter or rule value names: the concept with that id
or label; else whatever the value matches as a flat store label
(aliases, codes and composite labels, which name several); else
every concept the value names under some ancestor ("Epic" names
Epic Fantasy, since a store says it under "Fantasy").

##### Arguments

* `value` - The value as a client or a saved rule wrote it.

##### Returns

The concepts, most specific first and without duplicates; empty when
the value names none.

#### Vocabulary::bundled

```rust
pub fn bundled() -> &'static Vocabulary
```

Returns the vocabulary compiled into this crate.

The bundled data is parsed once, on first use.

##### Returns

The shared bundled vocabulary.

##### Panics

Never in a released build: the `bundled_vocabulary_is_valid` test
parses the same compiled-in data.

#### Vocabulary::version

```rust
pub fn version(&self) -> u32
```

Returns the vocabulary file's format version.

##### Returns

The `version` the file declares.

#### Vocabulary::concepts

```rust
pub fn concepts(&self) -> &[Concept]
```

Returns every concept, in vocabulary file order.

##### Returns

The concepts; parents may come after their children.

#### Vocabulary::concept

```rust
pub fn concept(&self, id: &ConceptId) -> Option<&Concept>
```

Looks up a concept by id.

##### Arguments

* `id` - The concept's id.

##### Returns

The concept, or `None` when the vocabulary has no such id.

#### Vocabulary::ancestors

```rust
pub fn ancestors(&self, id: &ConceptId) -> Vec<&Concept>
```

Lists a concept's ancestors, nearest first.

##### Arguments

* `id` - The concept's id.

##### Returns

The parent, then the grandparent; empty for a root or an unknown id.

#### Vocabulary::children

```rust
pub fn children(&self, id: &ConceptId) -> Vec<&Concept>
```

Lists a concept's direct children.

##### Arguments

* `id` - The concept's id.

##### Returns

The children in vocabulary file order; empty for a leaf or an
unknown id.

#### Vocabulary::label_keys

```rust
pub fn label_keys(&self, id: &ConceptId) -> Vec<&str>
```

Lists the lookup keys whose label names a concept: its own label and
aliases, and the composite aliases it is one of the targets of.
Aliases that name it only below one parent are left out.

##### Arguments

* `id` - The concept's id.

##### Returns

The keys as [`crate::label_key`](#label_key) writes them, sorted; empty for an
unknown id.

#### Vocabulary::thema_heading

```rust
pub fn thema_heading(&self, code: &str) -> Option<&str>
```

Returns Thema's English heading for a code.

##### Arguments

* `code` - A Thema code, such as `FMB`.

##### Returns

The heading, or `None` for a code Thema does not define.

Implements: `Debug`

## Enums

### MatchKind

```rust
pub enum MatchKind {
    ThemaCode,
    BisacCode,
    Alias,
    CompositeAlias,
    LocalAlias,
    ThemaHeading,
    Fuzzy { similarity: u8 },
}
```

How a concept was matched, strongest first. The resolver weighs a match
by its kind and by how much it trusts the source.

**Variants**

- `ThemaCode`: A Thema code, in the piece's source id or name.
- `BisacCode`: A BISAC code, read through EDItEUR's BISAC-to-Thema mapping.
- `Alias`: A concept's label or one of its aliases.
- `CompositeAlias`: A combined store category naming several concepts at once.
- `LocalAlias`: An alias that names the concept only under a label that matched one
  of its ancestors earlier in the same path.
- `ThemaHeading`: A Thema heading no other Thema code shares.
- `Fuzzy`: A near spelling of an alias.
  - `similarity`: How alike the label and the alias are, in percent (85 to 99).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

### PieceOutcome

```rust
pub enum PieceOutcome {
    Matched(Vec<(ConceptId, MatchKind)>),
    Dropped,
    Unmatched,
}
```

What happened to one piece of a path.

**Variants**

- `Matched`: The piece matched these concepts.
- `Dropped`: The piece says nothing about genre ("Audiobooks", "award:...").
- `Unmatched`: Nothing in the vocabulary matched; the host may try its embedding
  matcher and keeps the label for review.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Facet

```rust
pub enum Facet {
    Genre,
    Audience,
    Form,
    Theme,
}
```

One of the vocabulary's four independent dimensions. A book carries
concepts from any number of facets at once.

**Variants**

- `Genre`: What kind of story or subject the book is: the browsable tree
  (Fantasy > Epic fantasy, History > Military history).
- `Audience`: Who the book is written for: children, teens or adults.
- `Form`: How the book is made: short stories, dramatized, graphic novel.
- `Theme`: What the book is about or does inside its genre: tropes, settings,
  representation (found family, enemies to lovers, LGBTQ+).

#### Facet::as_str

```rust
pub fn as_str(self) -> &'static str
```

Returns the facet's stored name.

##### Returns

`genre`, `audience`, `form` or `theme`, as the vocabulary file and
the database spell it.

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### VocabularyError

```rust
pub enum VocabularyError {
    Toml(Error),
    UnsupportedVersion(u32),
    InvalidId(InvalidConceptId),
    DuplicateId(ConceptId),
    UnknownParent { concept: ConceptId, parent: ConceptId },
    ParentInOtherFacet { concept: ConceptId, parent: ConceptId },
    TooDeep(ConceptId),
    UnknownThemaCode { concept: ConceptId, code: String },
    DuplicateThemaCode { code: String, first: ConceptId, second: ConceptId },
    EmptyAlias { owner: String },
    AliasCollision { key: String, first: String, second: String },
    BadComposite(String),
    MalformedThema(String),
    MalformedMapping(String),
}
```

The error returned when vocabulary data does not parse or breaks one of
the vocabulary's rules.

**Variants**

- `Toml`: The vocabulary file is not valid TOML of the expected shape.
- `UnsupportedVersion`: The vocabulary file declares a format this crate does not read.
- `InvalidId`: A concept id is malformed.
- `DuplicateId`: Two concepts share an id.
- `UnknownParent`: A concept names a parent that is not defined.
  - `concept`: The concept with the bad parent.
  - `parent`: The parent it names.
- `ParentInOtherFacet`: A concept's parent belongs to another facet.
  - `concept`: The concept with the bad parent.
  - `parent`: The parent it names.
- `TooDeep`: A concept sits deeper than three levels, or its parents form a loop.
- `UnknownThemaCode`: A concept lists a Thema code that Thema does not define.
  - `concept`: The concept listing the code.
  - `code`: The code.
- `DuplicateThemaCode`: Two concepts in one facet list the same Thema code.
  - `code`: The code.
  - `first`: The first concept listing it.
  - `second`: The second concept listing it.
- `EmptyAlias`: A label normalizes to nothing.
  - `owner`: The concept or composite alias text that owns the alias.
- `AliasCollision`: One label key names two different targets.
  - `key`: The label key.
  - `first`: The first target, as concept ids joined by `+`.
  - `second`: The second target, as concept ids joined by `+`.
- `BadComposite`: A composite alias names an unknown concept or fewer than two.
- `MalformedThema`: EDItEUR's Thema file does not have the expected shape.
- `MalformedMapping`: EDItEUR's BISAC-to-Thema workbook does not have the expected shape.

Implements: `Debug`, `Display`, `Error`, `From<Error>`, `From<InvalidConceptId>`

## Functions

### label_key

```rust
pub fn label_key(label: &str) -> String
```

Reduces a genre label to its lookup key.

The key is lower case, with typographic apostrophes and plain apostrophes
removed (so "Children’s" and "childrens" meet), `&` spelled "and", every
other run of non-alphanumeric characters turned into one
space, and no leading or trailing space. "Sci-Fi & Fantasy" becomes
"sci fi and fantasy".

#### Arguments

* `label` - A label as a store, a metadata source or the vocabulary
  file wrote it.

#### Returns

The lookup key; empty when the label holds no letters or digits.

### similarity

```rust
pub fn similarity(a: &str, b: &str) -> u8
```

Measures how alike two lookup keys are, from 0 (nothing shared) to 100
(identical).

The score is one minus the Levenshtein distance over the longer key's
length, counted in characters, rounded down to a whole percent.

#### Arguments

* `a` - One lookup key.
* `b` - The other lookup key.

#### Returns

The similarity percentage; 100 for two empty keys.
