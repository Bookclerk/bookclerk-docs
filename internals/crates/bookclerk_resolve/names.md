# bookclerk_resolve::names

Reading the names a store credits: splitting a display string of several
names, and the notes a store appends to a name to say what the person
did (`Louise Maude - translator`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`split_display_names`](#split_display_names) | function | Splits a display string of contributor names into one name per entry. |
| [`without_role_note`](#without_role_note) | function | A contributor's name without the note a store appended to say what the person did (`Louise Maude - translator`, `Jane Doe (editor)`). |
| [`read_role_notes`](#read_role_notes) | function | Reads the role notes in a listing's author and narrator credits. |
| [`NAME_SEPARATOR`](#name_separator) | constant | Separator between names in a flat display string, and between a name and its suffix (`Martin Luther King, Jr.`). |

## Functions

### split_display_names

```rust
pub fn split_display_names(display: &str) -> Vec<String>
```

Splits a display string of contributor names into one name per entry.

Splits on `,`, `;`, `&` and the word `and`, and keeps a name suffix such
as `Jr.` with the name before it. A role note that joins several (`Jane
Doe - editor and foreword`) stays with its name too. The caller decodes
HTML entities first.

#### Arguments

* `display` - Names as one string (`"Jane Doe, John Roe & Ann Poe"`).

#### Returns

The trimmed, non-empty names in the order they appear.

### without_role_note

```rust
pub fn without_role_note(name: &str) -> &str
```

A contributor's name without the note a store appended to say what the
person did (`Louise Maude - translator`, `Jane Doe (editor)`).

#### Returns

The name itself, trimmed, when nothing after it is a known note: a
stage name with a dash or parentheses stays whole.

### read_role_notes

```rust
pub fn read_role_notes<'a>(
    credits: &[(&'a str, CreditRole)],
) -> Vec<Option<(&'a str, CreditRole)>>
```

Reads the role notes in a listing's author and narrator credits.

Some stores list everyone behind a book as its authors and say what each
person did only in a note after the name. The note is dropped from the
name and decides the role. Whoever only wrote something beside the text,
such as a foreword, is not credited. When that would leave a book with
no author, as for an anthology that names only its editors, the people
the store named as its authors stay its authors.

#### Arguments

* `credits` - The names with the role the store gave each, in billing
  order. A role other than author or narrator is taken as it is.

#### Returns

One entry per credit, in the same order: the name and role to keep, or
`None` for a person who is not credited.

## Constants

### NAME_SEPARATOR

```rust
pub const NAME_SEPARATOR: &str = ", ";
```

Separator between names in a flat display string, and between a name and
its suffix (`Martin Luther King, Jr.`).
