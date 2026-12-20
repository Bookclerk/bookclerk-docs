# bookclerk_cover::fingerprint

A cover's perceptual fingerprint: 64 bits that stay nearly the same when
the picture is rescaled, recompressed or slightly recoloured, so two
copies of one cover can be told apart from two different covers by
counting the bits that differ.

The method is the usual DCT hash (pHash): the image is reduced to a
32 × 32 greyscale grid, a 2-D discrete cosine transform keeps its 8 × 8
lowest frequencies, and each of those 64 coefficients becomes one bit,
set when it is above their median. Everything is integer arithmetic over
a fixed coefficient table, so every platform computes the same bits.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CoverFingerprint`](#coverfingerprint) | struct | A cover's 64-bit perceptual hash. |
| [`Likeness`](#likeness) | enum | What two fingerprints' distance says about the pictures. |
| [`fingerprint_rgb`](#fingerprint_rgb) | function | The fingerprint of an RGB image. |

## Structs

### CoverFingerprint

```rust
pub struct CoverFingerprint(/* private */);
```

A cover's 64-bit perceptual hash.

Bit `8u + v` (from the least significant) is frequency `(u, v)` of the
8 × 8 block, set when the coefficient is above the block's median.

#### CoverFingerprint::SAME_MAX_DISTANCE

```rust
pub const SAME_MAX_DISTANCE: u32 = 8
```

Most bits two fingerprints may differ by to be read as the same
picture (a starting threshold, to be tuned on real libraries).

#### CoverFingerprint::DIFFERENT_MIN_DISTANCE

```rust
pub const DIFFERENT_MIN_DISTANCE: u32 = 21
```

Fewest bits two fingerprints must differ by to be read as different
pictures; between the two thresholds the answer is unsure.

#### CoverFingerprint::from_bits

```rust
pub const fn from_bits(bits: u64) -> Self
```

The fingerprint whose bits are `bits`.

#### CoverFingerprint::bits

```rust
pub const fn bits(self) -> u64
```

The 64 bits.

#### CoverFingerprint::to_stored

```rust
pub const fn to_stored(self) -> i64
```

The bits as a signed integer, the form a database column holds:
the same 64 bits, reinterpreted.

#### CoverFingerprint::from_stored

```rust
pub const fn from_stored(stored: i64) -> Self
```

The fingerprint a database column holds ([`Self::to_stored`](#coverfingerprintto_stored)).

#### CoverFingerprint::bands

```rust
pub const fn bands(self) -> [u16; 4]
```

The four 16-bit bands, lowest bits first. Two fingerprints at most
three bits apart share at least one band exactly, so an equality
lookup on each band finds every near-duplicate.

#### CoverFingerprint::distance

```rust
pub const fn distance(self, other: Self) -> u32
```

How many bits differ (the Hamming distance), 0 to 64.

#### CoverFingerprint::likeness

```rust
pub const fn likeness(self, other: Self) -> Likeness
```

What `distance` says about two covers.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

## Enums

### Likeness

```rust
pub enum Likeness {
    Same,
    Unsure,
    Different,
}
```

What two fingerprints' distance says about the pictures.

**Variants**

- `Same`: The same picture, rescaled or recompressed.
- `Unsure`: Too close to call either way.
- `Different`: Different pictures.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### fingerprint_rgb

```rust
pub fn fingerprint_rgb(width: u32, height: u32, pixels: &[u8]) -> CoverFingerprint
```

The fingerprint of an RGB image.

#### Arguments

* `width`, `height` - The image's size in pixels; both at least one.
* `pixels` - `width * height * 3` bytes, row-major RGB.

#### Returns

The fingerprint; all zeros when `pixels` is shorter than the size says.
