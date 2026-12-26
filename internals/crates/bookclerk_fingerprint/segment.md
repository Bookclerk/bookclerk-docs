# bookclerk_fingerprint::segment

One stored piece of a print: up to [`MAX_HASHES`](#max_hashes) hashes in
Chromaprint's compressed encoding, the one `fpcalc` prints (before its
base64) and AcoustID accepts.

The bytes are:

| Part | Bytes |
| --- | --- |
| Algorithm | 1: [`crate::ALGORITHM_ID`](README.md#algorithm_id) |
| Count | 3: the number of hashes, big-endian |
| Normal values | 3 bits each, packed from the low bit of each byte |
| Exceptional values | 5 bits each, packed the same way |

Each hash is combined by exclusive-or with the one before it (the first
with zero), and the set bits of the result are written as the distances
from one set bit to the next, counted from 1, then a 0 that ends the
hash. A distance of 7 or more is written as 7 in the normal values and
the rest (0 to 31) in the exceptional ones. Neighbouring hashes of
speech differ in a few bits, so a hash takes about two bytes.

Segments reach other libraries and the catalog, so [`decode`](#decode) treats
its input as untrusted: it accepts exactly the bytes [`encode`](#encode) writes
for some hashes and nothing else (no spare bytes, no set padding bits,
no distance past bit 32), which makes the encoding of a run of hashes
unique.

| Item | Kind | Summary |
| --- | --- | --- |
| [`SegmentError`](#segmenterror) | enum | Why bytes are not a segment. |
| [`encode`](#encode) | function | Encodes `hashes` as one segment. |
| [`decode`](#decode) | function | Decodes one segment. |
| [`MAX_HASHES`](#max_hashes) | constant | Most hashes one segment holds: a little over four minutes. At the encoding's worst (every bit flipping at every hash) such a segment is under 25 KiB, so it fits the 64 KiB a database cell is always allowed even in a text encoding a third larger. |
| [`MAX_BYTES`](#max_bytes) | constant | Most bytes `encode` writes: the header, 33 normal values for every hash and no exceptional ones. |

## Enums

### SegmentError

```rust
pub enum SegmentError {
    Truncated,
    Algorithm(u8),
    TooManyHashes,
    BitOutOfRange,
    Trailing,
}
```

Why bytes are not a segment.

**Variants**

- `Truncated`: The bytes end before the header, or before every hash is ended.
- `Algorithm`: The first byte names another algorithm.
- `TooManyHashes`: The count is zero or over [`MAX_HASHES`](#max_hashes), or a print's segments
  hold more hashes together than a print may.
- `BitOutOfRange`: A distance points past the 32nd bit of a hash.
- `Trailing`: Bytes follow the last value, or the unused bits of a last byte are
  set.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Functions

### encode

```rust
pub fn encode(hashes: &[u32]) -> Vec<u8>
```

Encodes `hashes` as one segment.

#### Arguments

* `hashes` - 1 to [`MAX_HASHES`](#max_hashes) hashes; a longer run is cut to
  [`MAX_HASHES`](#max_hashes), since a caller splits a print with
  [`crate::Print::segments`](README.md#printsegments).

#### Returns

The segment's bytes, at most [`MAX_BYTES`](#max_bytes).

### decode

```rust
pub fn decode(bytes: &[u8]) -> Result<Vec<u32>, SegmentError>
```

Decodes one segment.

#### Arguments

* `bytes` - Untrusted bytes.

#### Returns

The segment's hashes: 1 to [`MAX_HASHES`](#max_hashes).

#### Errors

A [`SegmentError`](#segmenterror) for anything [`encode`](#encode) would not have written.

## Constants

### MAX_HASHES

```rust
pub const MAX_HASHES: usize = 2048;
```

Most hashes one segment holds: a little over four minutes. At the
encoding's worst (every bit flipping at every hash) such a segment is
under 25 KiB, so it fits the 64 KiB a database cell is always allowed
even in a text encoding a third larger.

### MAX_BYTES

```rust
pub const MAX_BYTES: usize = _;
```

Most bytes [`encode`](#encode) writes: the header, 33 normal values for every
hash and no exceptional ones.
