# bookclerk_resolve::labels

Store labels that name the same thing in different spellings.

Stores label one series and one recording differently: Audible files the
abridged First Family under "King and Maxwell (abridged)", Chirp under
"King & Maxwell" and Libro.fm under "King & Maxwell Series", and Libro.fm
titles that recording "First Family - Abridged". These helpers remove the
edition markers and generic words a store adds, so one series is one
series row and one book matches its own work, whichever store reported it.

| Item | Kind | Summary |
| --- | --- | --- |
| [`strip_edition_marker`](#strip_edition_marker) | function | A title or series name without the edition markers a store appended. |
| [`clean_series_name`](#clean_series_name) | function | A series name as Bookclerk shows and stores it. |
| [`series_key`](#series_key) | function | The key series names are matched by. |
| [`names_dramatisation`](#names_dramatisation) | function | Whether a title or subtitle says its recording is a dramatisation, which covers every full-cast production. |
| [`strip_dramatisation_note`](#strip_dramatisation_note) | function | A title without the bracketed note that says its recording is a dramatisation. |
| [`is_full_cast_credit`](#is_full_cast_credit) | function | Whether one narrator credit is `Full Cast`, which stores print in place of a cast's names and which names nobody. |
| [`credits_full_cast`](#credits_full_cast) | function | Whether a narrator line credits a full cast (`is_full_cast_credit`), alone or beside named performers: a full-cast production. |

## Functions

### strip_edition_marker

```rust
pub fn strip_edition_marker(text: &str) -> &str
```

A title or series name without the edition markers a store appended.

Removes trailing `(Abridged)`, `[Unabridged]`, ` - Abridged`,
`: Unabridged Edition` and the like, so `First Family - Abridged` and
`First Family (Abridged)` both read `First Family`. A marker inside the
text, or one that is the whole text, is kept.

#### Arguments

* `text` - A display title or series name.

#### Returns

The text without trailing edition markers, trimmed.

### clean_series_name

```rust
pub fn clean_series_name(name: &str) -> String
```

A series name as Bookclerk shows and stores it.

Collapses whitespace, removes a trailing edition marker
(`King and Maxwell (abridged)` reads `King and Maxwell`) and a trailing
generic word (`King & Maxwell Series` reads `King & Maxwell`). The word
stays when only an article would be left (`The Series`). `&` and `and`
are kept as the store spelled them; [`series_key`](#series_key) compares them equal.

#### Arguments

* `name` - The series name a store reported.

#### Returns

The cleaned name; empty only when `name` is blank.

### series_key

```rust
pub fn series_key(name: &str) -> String
```

The key series names are matched by.

The [`clean_series_name`](#clean_series_name) of `name`, with `&` read as `and`, then
lowercased without accents, apostrophes or parenthesised text, so
`King & Maxwell Series`, `King and Maxwell` and
`King and Maxwell (abridged)` share one key.

#### Arguments

* `name` - A series name, as a store reported it or as stored.

#### Returns

The key; empty when `name` is blank.

### names_dramatisation

```rust
pub fn names_dramatisation(text: &str) -> bool
```

Whether a title or subtitle says its recording is a dramatisation,
which covers every full-cast production.

Stores that sell full-cast productions beside narrations often type
both as narrations and tell them apart only in the title: Audible sells
`The Final Empire (1 of 3) [Dramatized Adaptation]`. The words
`dramatized` and `dramatization` (either spelling) count anywhere, and
so do pairs such as `audio drama`, `radio play` and `full cast`.
`Drama` alone does not: it is a genre. A store may also say it in the
narrator line only ([`credits_full_cast`](#credits_full_cast)).

#### Arguments

* `text` - A title or subtitle as the store prints it.

#### Returns

`true` when the text names a dramatisation; `false` says nothing about
the recording.

### strip_dramatisation_note

```rust
pub fn strip_dramatisation_note(title: &str) -> Option<&str>
```

A title without the bracketed note that says its recording is a
dramatisation.

`The Final Empire (1 of 3) [Dramatized Adaptation]` reads `The Final
Empire (1 of 3)`, whose match key is that of the book it adapts. A note
in parentheses needs no removing, since match keys leave those out.

#### Arguments

* `title` - A display title.

#### Returns

The title before the note, or `None` when it ends in no such note or
is nothing else.

### is_full_cast_credit

```rust
pub fn is_full_cast_credit(credit: &str) -> bool
```

Whether one narrator credit is `Full Cast`, which stores print in place
of a cast's names and which names nobody.

#### Arguments

* `credit` - One narrator, as a store credits it.

### credits_full_cast

```rust
pub fn credits_full_cast(narrators: &str) -> bool
```

Whether a narrator line credits a full cast ([`is_full_cast_credit`](#is_full_cast_credit)),
alone or beside named performers: a full-cast production.

#### Arguments

* `narrators` - The narrators as the store prints them, separated by
  commas or semicolons.
