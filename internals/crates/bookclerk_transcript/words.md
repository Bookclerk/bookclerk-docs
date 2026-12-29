# bookclerk_transcript::words

The words of a transcript and how often each is said, for a search by
word (`docs/adr/transcripts.md`, *Words*).

A library's search index is kept by every node, and the transcript
files only by the node whose destination holds the audio. So the words
go into the library's database, where every node reads them:
[`SpokenWords`](#spokenwords) counts them, [`SpokenWords::to_segments`](#spokenwordsto_segments) writes them
small and [`SpokenWords::read_segment`](#spokenwordsread_segment) reads them back. The order in
which they were said is not kept, so the text cannot be made from them.

The words are kept as they were written, in lowercase, and not as the
index looks them up: an index that folds or stems words another way is
built again from the same rows. What such a reader has to see together
is one entry: a word with its apostrophes and hyphens, a run of initials
(`J. R. R.` is `j.r.r`) and a number in groups (`2,000`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`SpokenWords`](#spokenwords) | struct | Distinct words with how often each is said. |
| [`WordsError`](#wordserror) | enum | Why a stored segment was refused. |
| [`FORMAT`](#format) | constant | Layout of a segment, its first byte. |
| [`MAX_SEGMENT_BYTES`](#max_segment_bytes) | constant | Most bytes in one segment, so a row of it stays well under the smallest value a database plugin accepts. |
| [`MAX_WORD_BYTES`](#max_word_bytes) | constant | Longest word kept, in bytes: 40 characters of any script. What is longer is no word. |
| [`MAX_WORDS`](#max_words) | constant | Most distinct words one transcript keeps, more than any book has. Words first said after that many are left out. |

## Structs

### SpokenWords

```rust
pub struct SpokenWords {
    /* private fields */
}
```

Distinct words with how often each is said.

#### SpokenWords::of

```rust
pub fn of<'a>(transcripts: impl IntoIterator<Item = &'a Transcript>) -> Self
```

The words of `transcripts`, the files of one copy.

#### SpokenWords::add_text

```rust
pub fn add_text(&mut self, text: &str)
```

Counts the words of `text`. Letters that stand alone one after
another are the initials of one name and count as one word, unless a
mark stands alone between them (`X & Y`); so do digits with a period
or a comma between them.

#### SpokenWords::merge

```rust
pub fn merge(&mut self, other: Self)
```

Counts every word of `other` as said here too.

#### SpokenWords::is_empty

```rust
pub fn is_empty(&self) -> bool
```

Whether no word was said.

#### SpokenWords::iter

```rust
pub fn iter(&self) -> impl Iterator<Item = (&str, u32)> + Clone
```

Each word with how often it is said, in byte order of the words.

#### SpokenWords::to_segments

```rust
pub fn to_segments(&self) -> Vec<Vec<u8>>
```

The words in segments of at most [`MAX_SEGMENT_BYTES`](#max_segment_bytes), each
readable on its own; one segment without words when there are none.

A segment is [`FORMAT`](#format) and then each word, in byte order: how many
bytes it starts with in common with the word before it in the
segment, how many bytes follow, those bytes, and the count.

#### SpokenWords::read_segment

```rust
pub fn read_segment(&mut self, segment: &[u8]) -> Result<(), WordsError>
```

Adds the words of one stored `segment` to these.

##### Errors

Returns what is wrong with a segment [`Self::to_segments`](#spokenwordsto_segments) did not
write; no word of it is added then.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

## Enums

### WordsError

```rust
pub enum WordsError {
    Length,
    Format,
    CutOff,
    Word,
    Count,
}
```

Why a stored segment was refused.

**Variants**

- `Length`: The segment is empty or longer than [`MAX_SEGMENT_BYTES`](#max_segment_bytes).
- `Format`: The segment has another layout than [`FORMAT`](#format).
- `CutOff`: The segment ends inside a word or its count.
- `Word`: A word is empty, too long, no text, holds a space or a control
  character, or is not after the one before it.
- `Count`: A count is zero or no 32-bit number.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Constants

### FORMAT

```rust
pub const FORMAT: u8 = 1;
```

Layout of a segment, its first byte.

### MAX_SEGMENT_BYTES

```rust
pub const MAX_SEGMENT_BYTES: usize = _;
```

Most bytes in one segment, so a row of it stays well under the smallest
value a database plugin accepts.

### MAX_WORD_BYTES

```rust
pub const MAX_WORD_BYTES: usize = 160;
```

Longest word kept, in bytes: 40 characters of any script. What is
longer is no word.

### MAX_WORDS

```rust
pub const MAX_WORDS: usize = _;
```

Most distinct words one transcript keeps, more than any book has. Words
first said after that many are left out.
