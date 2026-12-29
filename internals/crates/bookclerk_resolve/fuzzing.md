# bookclerk_resolve::fuzzing

Fuzz input decoding and the oracle the `library_resolve` target checks.

[`run_case`](#run_case) turns arbitrary bytes into a sequence of plugin-reported
listings drawn from small pools (so identifiers, titles and authors
collide often), records each one into a [`MemoryCatalog`](memory.md#memorycatalog), and checks
the resolver's invariants after every step:

- one strong identifier never maps to two editions, and no edition holds
  two values of one strong scheme in one marketplace;
- a weak identifier alone never joins an edition of another media kind,
  work kind or an incompatible expression;
- strong identifiers that name different editions never merge them;
  the listing reaches one and the conflict is recorded;
- a work found by identifier or matcher has the listing's kind, and an
  episode matched by text shares its parent show, while a book or a show
  never matches an episode by text, and no work becomes its own parent;
- a catalog listing (recorded with no holding) never gains a holding
  and never announces a holding or its own new link;
- resolving the same input twice changes nothing.

[`run_reporters_case`](#run_reporters_case) replays the same bytes with some listings as
outside word ([`Reporter::Outside`](listing.md#reporter)) and checks that:

- outside word changes no work, identifier, credit or series the library
  vouches for;
- two of the library's own listings only share a vouched work when what
  the library itself said ties them (one product, a shared identifier,
  or the same title and authors).

The fuzz target and the replay test in `tests/fuzz_corpus.rs` call both
functions, so a corpus file replays exactly what the fuzzer ran.

| Item | Kind | Summary |
| --- | --- | --- |
| [`run_case`](#run_case) | function | Resolves the listings `data` decodes to and checks every invariant. |
| [`reported_listings`](#reported_listings) | function | The listings `data` decodes to, some of them as outside word: every byte before a listing also says who reports it. The store's own tests replay them, so its SQL is held to what the resolver does in memory. |
| [`run_reporters_case`](#run_reporters_case) | function | Resolves the listings `data` decodes to, some of them as outside word, and checks that outside word never decides what the library believes. |

## Functions

### run_case

```rust
pub fn run_case(data: &[u8]) -> Result<usize, String>
```

Resolves the listings `data` decodes to and checks every invariant.

#### Arguments

* `data` - Arbitrary bytes: a fuzz input or a corpus file.

#### Returns

The number of listings recorded.

#### Errors

Returns a description of the first broken invariant.

### reported_listings

```rust
pub fn reported_listings(data: &[u8]) -> Vec<(Listing, Option<HoldingDraft>)>
```

The listings `data` decodes to, some of them as outside word: every byte
before a listing also says who reports it. The store's own tests replay
them, so its SQL is held to what the resolver does in memory.

#### Arguments

* `data` - Arbitrary bytes: a fuzz input or a corpus file.

#### Returns

Each listing with its holding, `None` for a catalog listing.

### run_reporters_case

```rust
pub fn run_reporters_case(data: &[u8]) -> Result<usize, String>
```

Resolves the listings `data` decodes to, some of them as outside word,
and checks that outside word never decides what the library believes.

#### Arguments

* `data` - Arbitrary bytes, read by [`reported_listings`](#reported_listings).

#### Returns

The number of listings recorded.

#### Errors

Returns a description of the first broken invariant.
