# bookclerk_fingerprint::window

A stretch of a print's bytes, cut from the few stored segments that hold
it.

A print's bytes are what its digest hashes ([`crate::Print::digest`](README.md#printdigest)):
[`ALGORITHM_ID`](README.md#algorithm_id), then every hash, big-endian. A long book's print is
about a megabyte, so a reader takes it a stretch at a time, and only the
segments under each stretch are read and decoded.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Window`](#window) | struct | A stretch of a print's bytes. |
| [`size`](#size) | function | How many bytes a print of `hashes` hashes has; `None` for more hashes than a print holds. |

## Structs

### Window

```rust
pub struct Window {
    /* private fields */
}
```

A stretch of a print's bytes.

#### Window::new

```rust
pub fn new(offset: u32, most: u32) -> Self
```

The `most` bytes from `offset` on.

#### Window::segments

```rust
pub fn segments(&self) -> (u32, u32)
```

The segments that hold the stretch, were the print long enough: the
first one's position from 0, and how many.

#### Window::cut

```rust
pub fn cut(&self, hashes: u64, segments: &[Vec<u8>]) -> Result<Vec<u8>, SegmentError>
```

Cuts the stretch out of a print.

##### Arguments

* `hashes` - Number of hashes in the whole print.
* `segments` - The print's segments that [`Self::segments`](#windowsegments) names, in
  order; fewer where the print ends.

##### Returns

The bytes, fewer than asked at the print's end and none past it.

##### Errors

The [`SegmentError`](segment.md#segmenterror) of a segment that does not decode, or
[`SegmentError::Truncated`](segment.md#segmenterror) when the segments do not hold the hashes
the print should have there.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### size

```rust
pub fn size(hashes: u64) -> Option<u32>
```

How many bytes a print of `hashes` hashes has; `None` for more hashes
than a print holds.
