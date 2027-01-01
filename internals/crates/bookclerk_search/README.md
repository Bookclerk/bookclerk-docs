# bookclerk_search

Tantivy full-text search over the library's works.

## Audience

Host library / GUI code that builds and queries the on-disk search index.
Guest plugins do not depend on this crate.

Style: `docs/contributing/code-documentation.md`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`MeaningMatch`](#meaningmatch) | struct | A work the meaning of a query found. |
| [`WordMatch`](#wordmatch) | struct | A work the words of a query found. |
| [`WordRanking`](#wordranking) | struct | What the words of a query found. |
| [`Alternative`](#alternative) | struct | One side of an `OR`: everything in it has to hold. |
| [`SearchTerm`](#searchterm) | struct | Words that must be found, in one place or anywhere. |
| [`SearchText`](#searchtext) | struct | A query, read. |
| [`WorkHit`](#workhit) | struct | One work a search found. |
| [`WorkSearchIndex`](#worksearchindex) | struct | On-disk Tantivy index of works. |
| [`SavedFilter`](#savedfilter) | struct | A saved filter expression (Bookclerk quick-filter parity). |
| [`SearchField`](#searchfield) | enum | Where a query may ask to look. |
| [`SearchError`](#searcherror) | enum | Errors from opening, writing, or querying the Tantivy index. |
| [`blend`](#blend) | function | Works in the order a search shows them, best first, each with its score. |
| [`Result`](#result) | type alias | Result alias for search index and query helpers in this crate. |
| [`MAX_ALTERNATIVES`](#max_alternatives) | constant | Most sides of `OR` one query has; the rest are ignored. |
| [`MAX_QUERY_WORDS`](#max_query_words) | constant | Most words one query is searched by; the rest are ignored. Each costs a few reads of the term dictionary. |

## Structs

### MeaningMatch

```rust
pub struct MeaningMatch {
    pub work_id: String,
    pub standing: f32,
}
```

A work the meaning of a query found.

**Fields**

- `work_id`: The work.
- `standing`: Standard deviations its similarity stands above the library's mean.

Implements: `Clone`, `Debug`, `PartialEq`

### WordMatch

```rust
pub struct WordMatch {
    pub work_id: String,
    pub score: f32,
}
```

A work the words of a query found.

**Fields**

- `work_id`: The work.
- `score`: How much of the query it holds, 0 to about 1.

Implements: `Clone`, `Debug`, `PartialEq`

### WordRanking

```rust
pub struct WordRanking {
    pub matches: Vec<WordMatch>,
    pub every_word: bool,
    pub in_text: Vec<WordMatch>,
    pub allowed: Option<HashSet<String>>,
}
```

What the words of a query found.

**Fields**

- `matches`: Every work whose names and ids hold the query, best first.
- `every_word`: Whether each of `matches` holds every word of the query. When no work
  does, `matches` are the works that hold some.
- `in_text`: The works whose text (names and description) holds most of the
  query, best first, with the share of the query each holds. Empty for
  a query that asks for names only.
- `allowed`: The works that pass the query's conditions (a field, a phrase,
  something left out), or `None` when it has none.

Implements: `Clone`, `Debug`, `Default`, `PartialEq`

### Alternative

```rust
pub struct Alternative {
    pub words: Vec<String>,
    pub required: Vec<SearchTerm>,
    pub excluded: Vec<SearchTerm>,
}
```

One side of an `OR`: everything in it has to hold.

**Fields**

- `words`: Words looked for anywhere, folded, in the order they were typed.
- `required`: Fielded words and phrases a match must have.
- `excluded`: Fielded words and phrases a match must not have.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### SearchTerm

```rust
pub struct SearchTerm {
    pub field: Option<SearchField>,
    pub words: Vec<String>,
    pub together: bool,
}
```

Words that must be found, in one place or anywhere.

**Fields**

- `field`: The only place to look, or `None` for all of them.
- `words`: The words, folded; never empty.
- `together`: Whether they must stand side by side, in this order.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### SearchText

```rust
pub struct SearchText {
    pub alternatives: Vec<Alternative>,
    pub meaning: Option<String>,
}
```

A query, read.

**Fields**

- `alternatives`: The sides of its `OR`s; one for most queries, none for a query
  without a word.
- `meaning`: The free text, as typed, for a search by meaning. `None` when the
  query names only fields or ids, or has an `OR`: those ask for names,
  not for what a book is about.

#### SearchText::parse

```rust
pub fn parse(query: &str) -> Self
```

Reads `query`. Every text is a query; one without a letter or digit
asks for nothing.

#### SearchText::is_empty

```rust
pub fn is_empty(&self) -> bool
```

Whether the query asks for nothing.

#### SearchText::has_conditions

```rust
pub fn has_conditions(&self) -> bool
```

Whether a match must hold more than free words: a field, a phrase or
something left out. A book found by meaning alone has to pass these
too.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### WorkHit

```rust
pub struct WorkHit {
    pub work_id: String,
    pub title: String,
    pub score: f32,
}
```

One work a search found.

**Fields**

- `work_id`: The top-level work's id.
- `title`: The work's title, as indexed.
- `score`: How well it matches, as [`blend`](#blend) scores it; higher is better.

Implements: `Clone`, `Debug`, `PartialEq`

### WorkSearchIndex

```rust
pub struct WorkSearchIndex {
    /* private fields */
}
```

On-disk Tantivy index of works.

#### WorkSearchIndex::open

```rust
pub fn open(dir: &Path) -> Result<Self>
```

Opens or creates the works index in `dir`, replacing an index of
another layout.

##### Errors

Returns [`SearchError::Index`](#searcherror) when the directory or index cannot be
opened.

#### WorkSearchIndex::open_for_search

```rust
pub fn open_for_search(dir: &Path) -> Result<Self>
```

Opens the index in `dir` for searching only: nothing is created or
replaced, so a search never races a writer over the directory.

##### Errors

Returns [`SearchError::NotReady`](#searcherror) when `dir` holds no index of the
current layout (the rebuild has not run yet), or
[`SearchError::Index`](#searcherror) when it cannot be opened.

#### WorkSearchIndex::is_complete

```rust
pub fn is_complete(dir: &Path) -> bool
```

True when a full rebuild of the current layout has finished in `dir`.

#### WorkSearchIndex::mark_incomplete

```rust
pub fn mark_incomplete(&self) -> Result<()>
```

Forgets that the index was fully rebuilt, so the daemon queues a new
rebuild.

##### Errors

Returns [`SearchError::Index`](#searcherror) when the marker cannot be removed.

#### WorkSearchIndex::refresh_works

```rust
pub async fn refresh_works(
    &self,
    library: &LibraryStore,
    work_ids: &[String],
) -> Result<usize>
```

Replaces the documents of `work_ids` with what the library holds
now: a held work's document is written again, and an unheld or
missing work's is removed.

##### Returns

How many documents were written.

##### Errors

Returns [`SearchError::Busy`](#searcherror) when another writer holds the index,
or the library or index error.

#### WorkSearchIndex::rebuild

```rust
pub async fn rebuild(&self, library: &LibraryStore) -> Result<usize>
```

Rebuilds the whole index from the library, walking every top-level
work in pages, then leaves the rebuild marker.

##### Returns

How many documents were written.

##### Errors

Returns [`SearchError::Busy`](#searcherror) when another writer holds the index,
or the library or index error.

#### WorkSearchIndex::rebuild_waiting

```rust
pub async fn rebuild_waiting(
    &self,
    library: &LibraryStore,
    max_wait: Duration,
) -> Result<usize>
```

[`Self::rebuild`](#worksearchindexrebuild), waiting while another writer holds the index.

A running daemon refreshes this index from library events, and each
refresh holds the writer for a moment. A rebuild that finds the
index busy has written nothing, so it pauses (100 ms, doubling to
2 s) and tries again until `max_wait` has passed.

##### Arguments

* `library` - The library the works are read from.
* `max_wait` - How long to keep trying while the index is busy.

##### Returns

How many documents were written.

##### Errors

Returns [`SearchError::Busy`](#searcherror) when the index is still busy after
`max_wait`, and any other error of [`Self::rebuild`](#worksearchindexrebuild) at once.

#### WorkSearchIndex::replace_with

```rust
pub fn replace_with(&self, works: &[WorkSearchDoc]) -> Result<()>
```

Writes `works` as the whole index, for works that come from
somewhere else than a library.

##### Errors

Returns [`SearchError::Busy`](#searcherror) when another writer holds the index,
or [`SearchError::Index`](#searcherror) when it cannot be written.

#### WorkSearchIndex::cached_ranking

```rust
pub async fn cached_ranking(dir: PathBuf, text: SearchText) -> Result<WordRanking>
```

Everything the words of `text` find, scored, read from the shared
committed reader on a blocking thread.

##### Errors

Returns [`SearchError::NotReady`](#searcherror) before the first build, or
[`SearchError::Index`](#searcherror) when the index cannot be read.

#### WorkSearchIndex::ranking

```rust
pub fn ranking(&self, text: &SearchText) -> Result<WordRanking>
```

Everything the words of `text` find, scored. Blocking.

##### Errors

Returns [`SearchError::Index`](#searcherror) when the index cannot be read.

#### WorkSearchIndex::search

```rust
pub fn search(&self, raw_query: &str, limit: usize) -> Result<Vec<WorkHit>>
```

The best `limit` matches of `raw_query` with their titles, best
first, in the order a search shows when no embedding model answers
([`blend`](#blend) without a meaning); a `limit` of 0 returns every match.
Blocking.

##### Errors

Returns [`SearchError::Index`](#searcherror) when the index cannot be read.

### SavedFilter

```rust
pub struct SavedFilter {
    pub name: String,
    pub query: String,
}
```

A saved filter expression (Bookclerk quick-filter parity).

**Fields**

- `name`: Operator-facing display name for this saved filter.
- `query`: Search text, as typed into the Library's search ([`SearchText`](#searchtext)).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Serialize`

## Enums

### SearchField

```rust
pub enum SearchField {
    Title,
    Author,
    Narrator,
    Series,
    Publisher,
    Genre,
    Subject,
    Language,
    Media,
    Position,
    Identifier,
}
```

Where a query may ask to look.

**Variants**

- `Title`: The work's title and every other title it goes by.
- `Author`: Authors, or a podcast's hosts.
- `Narrator`: Narrators.
- `Series`: Series names.
- `Publisher`: Publisher and imprint names.
- `Genre`: Genre and category labels.
- `Subject`: Subject headings.
- `Language`: Language codes.
- `Media`: Edition formats.
- `Position`: Series ordinals.
- `Identifier`: Product ids, ASINs and ISBNs, whole.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### SearchError

```rust
pub enum SearchError {
    Index(String),
    Busy,
    NotReady,
    Library(LibraryError),
}
```

Errors from opening, writing, or querying the Tantivy index.

**Variants**

- `Index`: Index open / writer / commit failure (operator-facing detail).
- `Busy`: Another writer (a rebuild, an event refresh, or the CLI) holds the
  index lock; the write can be retried shortly.
- `NotReady`: The index has not been built under the current layout yet; the
  daemon's rebuild job is building it.
- `Library`: Failure loading library rows while rebuilding the index.

Implements: `Debug`, `Display`, `Error`, `From<LibraryError>`

## Functions

### blend

```rust
pub fn blend(words: &WordRanking, meaning: &[MeaningMatch]) -> Vec<WordMatch>
```

Works in the order a search shows them, best first, each with its score.

When some work's names hold every word, the names lead and the meaning
parts those that hold them equally well (every one of their texts holds
the words too, so those say nothing); works found only by their text or
their meaning follow when they stand out clearly
(`TEXT_FLOOR_BESIDE_NAMES`, `MEANING_FLOOR_BESIDE_NAMES`). When none
does, what the works are about leads and their names add a little; works
that say little of the query are left out (`NAMES_FLOOR`,
`TEXT_FLOOR`) unless no meaning stands out, when the words are all
there is to go by. A work
found only by its text or its meaning has to pass the query's conditions
too. Ties are in work id order, so two pages of one search agree.

#### Arguments

* `words` - What the words found.
* `meaning` - What the meaning found; the caller has left out works that
  do not stand out at all. Empty when the meaning was not read: the
  words alone order the works then.

## Type aliases

### Result

```rust
pub type Result<T> = Result<T, SearchError>;
```

Result alias for search index and query helpers in this crate.

## Constants

### MAX_ALTERNATIVES

```rust
pub const MAX_ALTERNATIVES: usize = 8;
```

Most sides of `OR` one query has; the rest are ignored.

### MAX_QUERY_WORDS

```rust
pub const MAX_QUERY_WORDS: usize = 32;
```

Most words one query is searched by; the rest are ignored. Each costs a
few reads of the term dictionary.
