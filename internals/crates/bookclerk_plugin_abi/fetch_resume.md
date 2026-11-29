# bookclerk_plugin_abi::fetch_resume

The host's rules for appending a guest's streamed bytes to a file it
kept from an earlier attempt.

A storefront's `fetchTitle` reply says where each body starts
(`startOffset`), how long the whole file is (`size`) and which version it
is (`validator`). All three come from the guest. The host drain asks
[`check_resume_start`](#check_resume_start) whether a body may continue a held file, and feeds
every chunk through a [`BodyLength`](#bodylength) so a body never writes past the size
it declared. Both are sans-IO, so the `fetch_resume` fuzz target drives
the same code the drain runs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`HeldFile`](#heldfile) | struct | What the host recorded about a held file when an earlier attempt wrote it. |
| [`BodyStart`](#bodystart) | struct | A body's claim about where it starts and what it is. |
| [`BodyLength`](#bodylength) | struct | Tracks a body's position in its file against the size it declared. |
| [`StartRefused`](#startrefused) | enum | Why a body may not continue a held file. |
| [`LengthBroken`](#lengthbroken) | enum | How a body's bytes broke its declared size. |
| [`check_resume_start`](#check_resume_start) | function | Whether a body may start where it says. |

## Structs

### HeldFile

```rust
pub struct HeldFile<'a> {
    pub validator: Option<&'a str>,
    pub size: Option<u64>,
}
```

What the host recorded about a held file when an earlier attempt wrote
it.

**Fields**

- `validator`: The guest's validator for the file then, if it sent one.
- `size`: The guest's declared total size of the file then, in bytes.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

### BodyStart

```rust
pub struct BodyStart<'a> {
    pub start_offset: u64,
    pub validator: Option<&'a str>,
    pub size: Option<u64>,
}
```

A body's claim about where it starts and what it is.

**Fields**

- `start_offset`: Byte of the file the body's first byte is (`startOffset`).
- `validator`: The guest's validator for the file now.
- `size`: The guest's declared total size of the file now, in bytes.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

### BodyLength

```rust
pub struct BodyLength {
    /* private fields */
}
```

Tracks a body's position in its file against the size it declared.

#### BodyLength::new

```rust
pub fn new(start_offset: u64, size: Option<u64>) -> Self
```

A tracker for a body starting at `start_offset` of a file declared
`size` bytes long.

##### Arguments

* `start_offset` - Byte of the file the body starts at.
* `size` - The declared total size, if any.

#### BodyLength::position

```rust
pub fn position(&self) -> u64
```

Byte of the file the next chunk starts at.

#### BodyLength::push

```rust
pub fn push(&mut self, len: u64) -> Result<(), LengthBroken>
```

Accepts a chunk of `len` bytes, or refuses it whole when it would
take the file past its declared size. A refused chunk leaves the
position where it was.

##### Errors

Returns [`LengthBroken::Overrun`](#lengthbroken) when the chunk runs past the size.

#### BodyLength::finish

```rust
pub fn finish(&self) -> Result<(), LengthBroken>
```

Checks the body ended at its declared size.

##### Errors

Returns [`LengthBroken::Short`](#lengthbroken) when it ended before it.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Enums

### StartRefused

```rust
pub enum StartRefused {
    PastSize,
    NotOffered,
    OtherOffset,
    NoRecord,
    Changed,
}
```

Why a body may not continue a held file.

**Variants**

- `PastSize`: The body starts past the size it declares for the whole file.
- `NotOffered`: The host offered no resume for the file.
- `OtherOffset`: The host offered another offset than the body starts at.
- `NoRecord`: The host holds no record of the earlier file.
- `Changed`: The validator, or without one the size, differs from the earlier
  file's.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `PartialEq`

### LengthBroken

```rust
pub enum LengthBroken {
    Overrun { size: u64 },
    Short { at: u64, size: u64 },
}
```

How a body's bytes broke its declared size.

**Variants**

- `Overrun`: A chunk would take the file past its declared size; none of that
  chunk may be written.
  - `size`: The declared size, in bytes.
- `Short`: The body ended before the declared size.
  - `at`: Byte of the file the body ended at.
  - `size`: The declared size, in bytes.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### check_resume_start

```rust
pub fn check_resume_start(
    body: BodyStart<'_>,
    offered: Option<u64>,
    held: Option<HeldFile<'_>>,
) -> Result<(), StartRefused>
```

Whether a body may start where it says.

A body may start at 0 (the guest starts the file over, and the held bytes
are dropped) or at exactly the offset the host offered for that file, and
never past the size it declares (the host would keep more bytes than the
whole file has).
Resuming at a nonzero offset also needs the file to be the same one: its
validator must equal the held one, or, when the earlier attempt had no
validator, both attempts must declare the same size.

#### Arguments

* `body` - Where the body starts and what it says the file is.
* `offered` - The offset the host offered for this file, if any.
* `held` - What the host recorded about the held file, if anything.

#### Errors

Returns the reason when the start is refused.
