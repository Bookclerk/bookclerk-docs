# bookclerk_transcript::ebook

An ebook of an audiobook, from its transcript.

[`sections`](#sections) lays the text of a copy's transcript out as the chapters
the audiobook plays, each a run of paragraphs, and [`to_epub`](#to_epub) writes
them as an EPUB 3 file any reading app opens. The book holds text
alone: no audio, no cover, nothing fetched when it is opened.

The text is what a speech model heard, so it is written out as
untrusted: every character is escaped, characters XML forbids are
dropped, and a language tag is used only when it is shaped like one.

A paragraph ends where the narrator pauses after a sentence, which is
where a printed page most often starts a new one; a paragraph that
runs long ends at its next sentence, and one with no sentence end at
all is cut at [`PARAGRAPH_MOST_CHARS`](#paragraph_most_chars).

| Item | Kind | Summary |
| --- | --- | --- |
| [`Chapter`](#chapter) | struct | Where a chapter of the audiobook starts. |
| [`Section`](#section) | struct | One chapter of the ebook. |
| [`Book`](#book) | struct | What an ebook says about itself. |
| [`EbookError`](#ebookerror) | enum | Why an ebook could not be written. |
| [`sections`](#sections) | function | Lays a copy's transcript out as the chapters of a book. |
| [`documents`](#documents) | function | The files of the book in the order they are archived, without the `mimetype` entry: each one's path in the archive and its text. |
| [`to_epub`](#to_epub) | function | Writes a book as an EPUB 3 file. |
| [`FORMAT`](#format) | constant | Names the rules below: raised whenever the same transcript would be written as another book, so a caller holding one made by older rules reads it again. |
| [`PARAGRAPH_PAUSE_MS`](#paragraph_pause_ms) | constant | A silence after a sentence, in milliseconds, from which the next word starts a new paragraph. |
| [`PARAGRAPH_CHARS`](#paragraph_chars) | constant | Characters after which a paragraph ends at its next sentence end. |
| [`PARAGRAPH_MOST_CHARS`](#paragraph_most_chars) | constant | Most characters in one paragraph: one that reaches it ends there, sentence or not. |

## Structs

### Chapter

```rust
pub struct Chapter {
    pub title: String,
    pub start_ms: u64,
}
```

Where a chapter of the audiobook starts.

**Fields**

- `title`: The chapter's title.
- `start_ms`: Its start, in milliseconds on the copy's timeline.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Section

```rust
pub struct Section {
    pub title: String,
    pub paragraphs: Vec<String>,
}
```

One chapter of the ebook.

**Fields**

- `title`: The chapter's title.
- `paragraphs`: Its paragraphs in reading order; empty for a chapter nothing is
  said in.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Book

```rust
pub struct Book<'a> {
    pub identifier: &'a str,
    pub title: &'a str,
    pub authors: &'a [String],
    pub language: Option<&'a str>,
    pub modified: &'a str,
}
```

What an ebook says about itself.

**Fields**

- `identifier`: A lasting name of this book among all books, as a URN or URL:
  reading apps keep a reader's place under it.
- `title`: The book's title.
- `authors`: Its authors, in the order they are credited.
- `language`: The language of the text as a BCP 47 tag (`en`, `pt-BR`); anything
  else is written as `und`.
- `modified`: When the text was made, as `YYYY-MM-DDThh:mm:ssZ`; anything else
  is written as the first second of 1970.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### EbookError

```rust
pub enum EbookError {
    Archive(String),
}
```

Why an ebook could not be written.

**Variants**

- `Archive`: The archive writer refused a file; the message is its own.

Implements: `Debug`, `Display`, `Error`

## Functions

### sections

```rust
pub fn sections(
    files: &[(u64, Transcript)],
    chapters: &[Chapter],
    title: &str,
) -> Vec<Section>
```

Lays a copy's transcript out as the chapters of a book.

#### Arguments

* `files` - The transcript of each audio file of the copy in play
  order, with where the file starts on the copy's timeline in
  milliseconds.
* `chapters` - The copy's chapters in play order. Words said before
  the first one starts belong to it.
* `title` - The title of the one section a copy without chapters is
  written as.

#### Returns

One section per chapter, in order, each word of the transcript in
exactly one paragraph and in the order it was said. Characters a page
cannot show (control characters) are left out, and a word of nothing
else with them.

### documents

```rust
pub fn documents(book: &Book<'_>, sections: &[Section]) -> Vec<(String, String)>
```

The files of the book in the order they are archived, without the
`mimetype` entry: each one's path in the archive and its text.

#### Arguments

* `book` - What the book says about itself.
* `sections` - Its chapters ([`sections`](#sections)).

### to_epub

```rust
pub fn to_epub(book: &Book<'_>, sections: &[Section]) -> Result<Vec<u8>, EbookError>
```

Writes a book as an EPUB 3 file.

The same book is the same bytes: nothing of the moment it is written
goes in.

#### Arguments

* `book` - What the book says about itself.
* `sections` - Its chapters ([`sections`](#sections)); at least one.

#### Errors

[`EbookError::Archive`](#ebookerror) when the archive writer refuses a file, which
a book of fewer than 65,535 chapters and under 4 GiB of text is not.

## Constants

### FORMAT

```rust
pub const FORMAT: u32 = 1;
```

Names the rules below: raised whenever the same transcript would be
written as another book, so a caller holding one made by older rules
reads it again.

### PARAGRAPH_PAUSE_MS

```rust
pub const PARAGRAPH_PAUSE_MS: u64 = 1_200;
```

A silence after a sentence, in milliseconds, from which the next word
starts a new paragraph.

### PARAGRAPH_CHARS

```rust
pub const PARAGRAPH_CHARS: usize = 1_200;
```

Characters after which a paragraph ends at its next sentence end.

### PARAGRAPH_MOST_CHARS

```rust
pub const PARAGRAPH_MOST_CHARS: usize = 4_000;
```

Most characters in one paragraph: one that reaches it ends there,
sentence or not.
