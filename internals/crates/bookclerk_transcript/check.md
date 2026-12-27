# bookclerk_transcript::check

Telling when a stretch's text looks wrong.

Speech models fail in a few known ways (`docs/adr/transcripts.md`):
they skip a passage, they write the same words over and over, and a
model that takes a prompt sometimes writes the prompt back. None of
these is an error to the model, so the job looks at what came back and
makes a suspicious stretch again, in shorter pieces or without hints.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Suspicion`](#suspicion) | enum | Why a stretch's text looks wrong. |
| [`suspicion`](#suspicion-1) | function | Says whether a stretch's text looks wrong. |

## Enums

### Suspicion

```rust
pub enum Suspicion {
    LittleText,
    Repeats,
    EchoesHints,
}
```

Why a stretch's text looks wrong.

**Variants**

- `LittleText`: The stretch holds clear speech and the text has few words: a
  passage was probably skipped.
- `Repeats`: The text says the same phrase over and over.
- `EchoesHints`: The text is made of the hints and nothing else.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### suspicion

```rust
pub fn suspicion(voiced_ms: u64, text: &str, hints: &[String]) -> Option<Suspicion>
```

Says whether a stretch's text looks wrong.

#### Arguments

* `voiced_ms` - How much of the stretch is speech
  ([`crate::cut::Stretch::voiced_ms`](cut.md#stretch)).
* `text` - What the model wrote.
* `hints` - The hints the run carried; empty when it carried none.

#### Returns

The first thing wrong, or `None` for text that looks like the stretch.
