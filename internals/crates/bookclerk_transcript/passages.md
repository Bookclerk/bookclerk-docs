# bookclerk_transcript::passages

The passages of a transcript a text-embedding model reads
(`docs/adr/transcripts.md`, *Vectors*).

A copy's transcript becomes one vector for each two-minute window of
what was listened to and one for the book. [`windows`](#windows) says which
windows a copy has and what text each holds, in pieces short enough
for a model to read whole; [`mean`](#mean) makes one vector of several, the
way a window's vector is made of its pieces' and the book's of its
windows'.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CopyFile`](#copyfile) | struct | One audio file's transcript with its place in the copy. |
| [`Window`](#window) | struct | One window of a copy with the text heard in it. |
| [`piece_chars`](#piece_chars) | function | Most characters in one piece of text for a model that reads at most `max_tokens` tokens of a text: `CHARS_PER_TOKEN` for each token, between `MIN_PIECE_CHARS` and `PIECE_CHARS`; `PIECE_CHARS` for a model that lists no limit. |
| [`windows`](#windows) | function | The windows of a copy that hold text, in order. |
| [`windows_with`](#windows_with) | function | `windows` of a copy some of whose files were listened to and hold no speech. |
| [`mean`](#mean) | function | One vector of several: each at length 1, added, and made length 1, so a long vector counts no more than a short one. |
| [`WINDOW_MS`](#window_ms) | constant | Length of a window, in milliseconds: two minutes. |
| [`MIN_WINDOW_MS`](#min_window_ms) | constant | The shortest end of a listened span that is a window of its own, in milliseconds. A shorter end joins the window before it, so half a sentence does not count as much in the book's vector as two minutes. |
| [`PIECE_CHARS`](#piece_chars-1) | constant | Most characters in one piece of a window's text, whatever the model: a model that reads 512 tokens of a text reads about 2,000 characters of English, so a piece of this length is read whole. |
| [`CHARS_PER_TOKEN`](#chars_per_token) | constant | Characters counted for each token a model reads. English runs to about four characters a token; three leaves room for the other languages written in an alphabet. A script that takes a token or more for every character needs a count of its own, which no speech model the library ships writes yet. |
| [`MIN_PIECE_CHARS`](#min_piece_chars) | constant | Fewest characters in a piece, however little a model says it reads. |
| [`MAX_WINDOWS`](#max_windows) | constant | Most windows one copy is given: more than 1,000 hours of audio. What follows them is left out. |
| [`VECTOR_FORMAT`](#vector_format) | constant | Version of how a transcript's vectors are made: how long a window is, which text it holds, how the text is cut into pieces and how the pieces' vectors are put together. A vector is comparable only with vectors made the same way. Raise it with any change to `windows`, `piece_chars` or `mean`, together with a migration that removes the stored `transcript` and `section` vectors, which do not say which version made them. |

## Structs

### CopyFile

```rust
pub struct CopyFile<'a> {
    pub offset_ms: u64,
    pub transcript: &'a Transcript,
}
```

One audio file's transcript with its place in the copy.

**Fields**

- `offset_ms`: Where the file starts in the copy's running time, in milliseconds.
- `transcript`: What was heard in the file.

Implements: `Clone`, `Copy`, `Debug`

### Window

```rust
pub struct Window {
    pub start_ms: u64,
    pub end_ms: u64,
    pub pieces: Vec<String>,
}
```

One window of a copy with the text heard in it.

**Fields**

- `start_ms`: Where the window starts in the copy's running time, in
  milliseconds.
- `end_ms`: Where it ends; after it starts.
- `pieces`: The text of the stretches that start in the window, in spoken
  order, in pieces of at most the characters [`windows`](#windows) was given;
  never empty, and no piece is empty.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Functions

### piece_chars

```rust
pub fn piece_chars(max_tokens: Option<u32>) -> usize
```

Most characters in one piece of text for a model that reads at most
`max_tokens` tokens of a text: [`CHARS_PER_TOKEN`](#chars_per_token) for each token,
between [`MIN_PIECE_CHARS`](#min_piece_chars) and [`PIECE_CHARS`](#piece_chars-1); [`PIECE_CHARS`](#piece_chars-1) for a
model that lists no limit.

### windows

```rust
pub fn windows(files: &[CopyFile<'_>], piece_chars: usize) -> Vec<Window>
```

The windows of a copy that hold text, in order.

What was listened to is cut into windows of [`WINDOW_MS`](#window_ms) from the
start of each listened span, so a sampled copy has a window for each
two minutes it was sampled at and a copy heard whole has one for every
two minutes of it. A stretch belongs to the window it starts in. A
window in which nothing was said is left out.

#### Arguments

* `files` - The copy's transcripts, each with where its file starts.
  Any order.
* `piece_chars` - Most characters in one piece of a window's text
  ([`piece_chars`](#piece_chars)); at least 1 is used.

### windows_with

```rust
pub fn windows_with(
    files: &[CopyFile<'_>],
    silent: &[(u64, u64)],
    piece_chars: usize,
) -> Vec<Window>
```

[`windows`](#windows) of a copy some of whose files were listened to and hold
no speech.

Such a file has no transcript, but it was listened to all the same:
were it left out, the span around it would start elsewhere, and the
windows after it would hold other text than in a copy whose every
file has speech.

#### Arguments

* `files` - The copy's transcripts, each with where its file starts.
  Any order.
* `silent` - Spans of the copy's running time, in milliseconds, that
  were listened to and are in no transcript. Any order; a span that
  does not end after it starts is left out.
* `piece_chars` - Most characters in one piece of a window's text
  ([`piece_chars`](#piece_chars)); at least 1 is used.

### mean

```rust
pub fn mean<'a>(vectors: impl IntoIterator<Item = &'a [f32]>) -> Option<(Vec<f32>, usize)>
```

One vector of several: each at length 1, added, and made length 1, so
a long vector counts no more than a short one.

#### Arguments

* `vectors` - The vectors. One that is all zeros, holds a number that
  is not finite, or is of another size than the first usable one is
  left out; one that points somewhere counts, however long or short.

#### Returns

The vector and how many went into it; `None` when none could, or they
cancel each other out.

## Constants

### WINDOW_MS

```rust
pub const WINDOW_MS: u64 = 120_000;
```

Length of a window, in milliseconds: two minutes.

### MIN_WINDOW_MS

```rust
pub const MIN_WINDOW_MS: u64 = _;
```

The shortest end of a listened span that is a window of its own, in
milliseconds. A shorter end joins the window before it, so half a
sentence does not count as much in the book's vector as two minutes.

### PIECE_CHARS

```rust
pub const PIECE_CHARS: usize = 1600;
```

Most characters in one piece of a window's text, whatever the model:
a model that reads 512 tokens of a text reads about 2,000 characters
of English, so a piece of this length is read whole.

### CHARS_PER_TOKEN

```rust
pub const CHARS_PER_TOKEN: usize = 3;
```

Characters counted for each token a model reads. English runs to
about four characters a token; three leaves room for the other
languages written in an alphabet. A script that takes a token or more
for every character needs a count of its own, which no speech model
the library ships writes yet.

### MIN_PIECE_CHARS

```rust
pub const MIN_PIECE_CHARS: usize = 64;
```

Fewest characters in a piece, however little a model says it reads.

### MAX_WINDOWS

```rust
pub const MAX_WINDOWS: usize = 32_768;
```

Most windows one copy is given: more than 1,000 hours of audio. What
follows them is left out.

### VECTOR_FORMAT

```rust
pub const VECTOR_FORMAT: u32 = 1;
```

Version of how a transcript's vectors are made: how long a window is,
which text it holds, how the text is cut into pieces and how the
pieces' vectors are put together. A vector is comparable only with
vectors made the same way. Raise it with any change to [`windows`](#windows),
[`piece_chars`](#piece_chars) or [`mean`](#mean), together with a migration that removes the stored
`transcript` and `section` vectors, which do not say which version
made them.
