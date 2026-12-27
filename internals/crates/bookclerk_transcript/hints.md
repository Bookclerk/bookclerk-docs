# bookclerk_transcript::hints

The hints a speech-to-text run of a book carries.

A speech model writes the names in a book right more often when it is
told them. The job gives the edition's title, series, authors and
narrators, in that order, as plain lines the host's run check accepts.

## Functions

### hints

```rust
pub fn hints<'a>(names: impl IntoIterator<Item = &'a str>) -> Vec<String>
```

The hints for a book.

#### Arguments

* `names` - The title, then the series, the authors and the narrators,
  as the library holds them.

#### Returns

At most 64 hints of at most 128 bytes each, in the order given, none
empty and none said twice (whatever its capitals).
