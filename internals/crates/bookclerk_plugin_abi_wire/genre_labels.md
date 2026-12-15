# bookclerk_plugin_abi_wire::genre_labels

Helpers for genre label paths: building them in plugins, bounding them at
the host boundary, and the interim flat text the library stores.

Plugins send genres as [`GenreLabel`](generated.md#genrelabel) paths, ladders whole and never
mapped (see `docs/adr/genre-vocabulary.md`). Until the library stores
matched genre concepts, the host keeps each record's labels as one text
value: every path's pieces joined with `" > "`, paths joined with `"; "`.
That text keeps the ladders, so the genre resolver can read them back
with [`genre_labels_from_text`](#genre_labels_from_text), and the library's shared splitter still
yields one facet value per piece.

| Item | Kind | Summary |
| --- | --- | --- |
| [`bounded_genre_labels`](#bounded_genre_labels) | function | Brings a record's genre labels within the ABI limits. |
| [`genre_labels_text`](#genre_labels_text) | function | Renders a record's genre labels as the text the library stores. |
| [`genre_labels_from_text`](#genre_labels_from_text) | function | Reads stored genre text back into label paths. |
| [`MAX_GENRE_TEXT_BYTES`](#max_genre_text_bytes) | constant | Longest stored genre text, in bytes: the listing resolver's text limit, so a record with many long ladders keeps its first paths rather than being refused whole. |

## Functions

### bounded_genre_labels

```rust
pub fn bounded_genre_labels(labels: &[GenreLabel]) -> Vec<GenreLabel>
```

Brings a record's genre labels within the ABI limits.

Piece names and source ids are trimmed; a piece with an empty name, or a
name or source id longer than [`MAX_GENRE_LABEL_PIECE_BYTES`](plugin_capnp/README.md#max_genre_label_piece_bytes), is
dropped, as is an empty source id. Each path keeps its broadest
[`MAX_GENRE_LABEL_PIECES`](plugin_capnp/README.md#max_genre_label_pieces) pieces, empty paths and repeated paths are
dropped, and the first [`MAX_GENRE_LABELS`](plugin_capnp/README.md#max_genre_labels) paths are kept.

#### Arguments

* `labels` - The labels as a plugin sent them.

#### Returns

The bounded labels, in their original order.

### genre_labels_text

```rust
pub fn genre_labels_text(labels: &[GenreLabel]) -> Option<String>
```

Renders a record's genre labels as the text the library stores.

The labels are bounded first (see [`bounded_genre_labels`](#bounded_genre_labels)). Each piece
name is spelled as stored (HTML entities decoded,
separators neutralized, trimmed; a piece left empty is dropped), each
path's pieces are joined with `" > "` and paths with `"; "`, and a path
spelled like an earlier one is dropped. Paths are kept in order while
the text, with room for one closing `;`, fits in
[`MAX_GENRE_TEXT_BYTES`](#max_genre_text_bytes). A single one-piece label holding a comma
("Mystery, Thriller & Suspense") gets a trailing `;`, so readers that
split comma lists keep it whole. Source ids are not part of the text.

#### Arguments

* `labels` - The labels as a plugin sent them.

#### Returns

The text, or `None` when no label survives.

### genre_labels_from_text

```rust
pub fn genre_labels_from_text(text: &str) -> Vec<GenreLabel>
```

Reads stored genre text back into label paths.

Text written by [`genre_labels_text`](#genre_labels_text) reads back to the paths it kept,
spelled as stored and without source ids. Older text, written before stores sent paths, is
read with the library's splitting rule: split on `;` or `|` when either
appears, otherwise on commas, each part a one-piece path.

#### Arguments

* `text` - The stored text.

#### Returns

The label paths, bounded like [`bounded_genre_labels`](#bounded_genre_labels).

## Constants

### MAX_GENRE_TEXT_BYTES

```rust
pub const MAX_GENRE_TEXT_BYTES: usize = 4096;
```

Longest stored genre text, in bytes: the listing resolver's text limit,
so a record with many long ladders keeps its first paths rather than
being refused whole.
