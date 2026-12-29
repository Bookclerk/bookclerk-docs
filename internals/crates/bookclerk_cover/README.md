# bookclerk_cover

Cover image pipeline for untrusted cover art.

A cover reaches the host as bytes a plugin downloaded from some public
website. Nothing about them is trusted: not the `Content-Type`, not the
extension, not the dimensions the header claims. [`process`](#process) turns such
bytes into JPEGs the host can store and serve, in the [`CoverSizes`](#coversizes) it
asks for:

1. [`sniff`](#sniff) reads the file signature and accepts only JPEG, PNG and WebP.
2. The `image` crate decodes it with that format forced (never guessed)
   and with [`MAX_DIMENSION`](#max_dimension) and [`MAX_DECODE_ALLOC`](#max_decode_alloc) as hard limits.
3. Transparency is flattened onto white, so every output is plain RGB,
   and [`fingerprint`](fingerprint.md) hashes the picture for cover similarity.
4. `fast_image_resize` (Lanczos3) fits the image into each
   [`CoverSize`](#coversize), never enlarging it. A client asks for the smallest one
   that covers the pixels it draws on. An image that already fits a size
   is not encoded again for it: the full one is served instead.
5. `jpeg-encoder` writes each size as a 4:4:4 JPEG (no chroma
   subsampling), at quality [`THUMB_QUALITY`](#thumb_quality) for the small sizes and
   [`FULL_QUALITY`](#full_quality) for the full one.

A host makes the full image once, when it downloads a cover, and any other
size from that full image the first time somebody asks for it.

Every codec here is pure Rust, and the function works on a byte slice with
no I/O, so the fuzzer and the tests drive exactly what the media worker
runs. [`wire`](wire.md) is the frame format the host and the worker exchange,
[`token`](token.md) signs the cover URLs the daemon serves, and [`http_cache`](http_cache.md)
holds the validators those answers carry.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CoverSizes`](#coversizes) | struct | The sizes to make of one cover. |
| [`CoverSet`](#coverset) | struct | The JPEGs `process` produced for one cover. |
| [`CoverFormat`](#coverformat) | enum | An image format `sniff` recognizes. |
| [`CoverSize`](#coversize) | enum | One of the sizes `process` can produce. |
| [`Rendition`](#rendition) | enum | What `process` has for one `CoverSize`. |
| [`CoverError`](#covererror) | enum | Why `process` refused a cover. |
| [`sniff`](#sniff) | function | Reads the file signature of `bytes`. |
| [`process`](#process) | function | Sniffs, decodes, resizes and re-encodes one untrusted cover. |
| [`MAX_INPUT_BYTES`](#max_input_bytes) | constant | Largest input accepted, in bytes. Matches the plugin ABI's `maxImageBytes`, the most a media downloader may hand the host. |
| [`MAX_DIMENSION`](#max_dimension) | constant | Widest or tallest image decoded, in pixels. Store covers are at most a few thousand pixels on a side; anything larger is refused before decoding. |
| [`MAX_DECODE_ALLOC`](#max_decode_alloc) | constant | Most memory the decoder may allocate for one image, in bytes. |
| [`FULL_MAX_EDGE`](#full_max_edge) | constant | Longest edge of the `CoverSize::Full` output, in pixels. |
| [`THUMB_QUALITY`](#thumb_quality) | constant | JPEG quality of every output smaller than `CoverSize::Full`. |
| [`FULL_QUALITY`](#full_quality) | constant | JPEG quality of the `CoverSize::Full` output. |

## Re-exports

- [`fingerprint::CoverFingerprint`](fingerprint.md#coverfingerprint)
- [`fingerprint::Likeness`](fingerprint.md#likeness)

## Modules

- [`fingerprint`](fingerprint.md): A cover's perceptual fingerprint: 64 bits that stay nearly the same when the picture is rescaled, recompressed or slightly recoloured, so two copies of one cover can be told apart from two different covers by counting the bits that differ.
- [`http_cache`](http_cache.md): HTTP caching for the images the daemon serves and the ones it fetches.
- [`token`](token.md): Signed cover tokens: the remote URL of a cover plus a truncated HMAC-SHA256 under a per-node key, so the cover route only fetches URLs the API itself handed out.
- [`wire`](wire.md): Frames the host and the cover worker exchange over the worker's stdio.

## Structs

### CoverSizes

```rust
pub struct CoverSizes(/* private */);
```

The sizes to make of one cover.

#### CoverSizes::NONE

```rust
pub const NONE: Self = _
```

No image at all, for a caller that wants only the fingerprint.

#### CoverSizes::only

```rust
pub fn only(size: CoverSize) -> Self
```

Just `size`.

#### CoverSizes::all

```rust
pub fn all() -> Self
```

Every size.

#### CoverSizes::with

```rust
pub fn with(self, size: CoverSize) -> Self
```

These sizes and `size`.

#### CoverSizes::contains

```rust
pub fn contains(self, size: CoverSize) -> bool
```

Whether `size` is one of them.

#### CoverSizes::bits

```rust
pub fn bits(self) -> u8
```

One bit for each size, the smallest size lowest.

#### CoverSizes::from_bits

```rust
pub fn from_bits(bits: u8) -> Option<Self>
```

Reads [`Self::bits`](#coversizesbits).

##### Returns

`None` when a bit stands for no size.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### CoverSet

```rust
pub struct CoverSet {
    pub width: u32,
    pub height: u32,
    pub fingerprint: CoverFingerprint,
    pub source_width: u32,
    pub source_height: u32,
    pub images: [Rendition; 7],
}
```

The JPEGs [`process`](#process) produced for one cover.

**Fields**

- `width`: Width of the [`CoverSize::Full`](#coversize) image, in pixels.
- `height`: Height of the [`CoverSize::Full`](#coversize) image, in pixels.
- `fingerprint`: Perceptual hash of the decoded image, before any resizing.
- `source_width`: Width of the decoded image before any resizing, in pixels; the
  size [`CoverSet::fingerprint`](#coverset) was measured on.
- `source_height`: Height of the decoded image before any resizing, in pixels.
- `images`: What there is of each [`CoverSize`](#coversize), in the order of
  [`CoverSize::ALL`](#coversizeall); never [`Rendition::AsFull`](#rendition) for the full one.

#### CoverSet::get

```rust
pub fn get(&self, size: CoverSize) -> Option<&[u8]>
```

The JPEG to show for `size`: its own, or the full one that stands for
it.

##### Returns

`None` when that JPEG was not asked for.

#### CoverSet::own

```rust
pub fn own(&self, size: CoverSize) -> &Rendition
```

What there is of `size` itself.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### CoverFormat

```rust
pub enum CoverFormat {
    Jpeg,
    Png,
    Webp,
}
```

An image format [`sniff`](#sniff) recognizes.

**Variants**

- `Jpeg`: JPEG (`FF D8 FF`).
- `Png`: PNG (the eight-byte PNG signature).
- `Webp`: WebP (`RIFF` … `WEBP`).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### CoverSize

```rust
pub enum CoverSize {
    Thumb,
    Small,
    Card,
    Medium,
    Large,
    Huge,
    Full,
}
```

One of the sizes [`process`](#process) can produce.

**Variants**

- `Thumb`: Fits in 128 × 128.
- `Small`: Fits in 240 × 240.
- `Card`: Fits in 360 × 360.
- `Medium`: Fits in 540 × 540.
- `Large`: Fits in 720 × 720.
- `Huge`: Fits in 1080 × 1080.
- `Full`: Fits in [`FULL_MAX_EDGE`](#full_max_edge) on its longer edge: the book page and the
  cover embedded into an acquired file.

#### CoverSize::ALL

```rust
pub const ALL: [Self; 7] = _
```

Every size, smallest first.

#### CoverSize::max_edge

```rust
pub fn max_edge(self) -> u32
```

The longest edge this size allows, in pixels.

#### CoverSize::as_str

```rust
pub fn as_str(self) -> &'static str
```

The size's name in URLs and file names (its [`Self::max_edge`](#coversizemax_edge) in
pixels, such as `360`, or `full`).

#### CoverSize::parse

```rust
pub fn parse(name: &str) -> Option<Self>
```

Parses a name [`Self::as_str`](#coversizeas_str) produces.

##### Arguments

* `name` - One of the names, exactly.

##### Returns

The size, or `None` for any other text.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### Rendition

```rust
pub enum Rendition {
    NotMade,
    AsFull,
    Jpeg(Vec<u8>),
}
```

What [`process`](#process) has for one [`CoverSize`](#coversize).

**Variants**

- `NotMade`: The size was not asked for, and the full image is larger than it.
- `AsFull`: The image already fits the size, so the full one stands for it.
- `Jpeg`: The JPEG made for the size.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### CoverError

```rust
pub enum CoverError {
    Empty,
    TooLarge,
    UnknownFormat,
    Decode(String),
    Resize(String),
    Encode(String),
}
```

Why [`process`](#process) refused a cover.

**Variants**

- `Empty`: The input was empty.
- `TooLarge`: The input is larger than [`MAX_INPUT_BYTES`](#max_input_bytes).
- `UnknownFormat`: The signature is not JPEG, PNG or WebP.
- `Decode`: The decoder refused the image or hit a limit.
- `Resize`: Resizing failed.
- `Encode`: Encoding failed.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Functions

### sniff

```rust
pub fn sniff(bytes: &[u8]) -> Option<CoverFormat>
```

Reads the file signature of `bytes`.

#### Arguments

* `bytes` - The start of the file (the whole file is fine).

#### Returns

The format the signature names, or `None` for anything else, including
GIF, SVG, HTML and every text format.

### process

```rust
pub fn process(bytes: &[u8], sizes: CoverSizes) -> Result<CoverSet, CoverError>
```

Sniffs, decodes, resizes and re-encodes one untrusted cover.

#### Arguments

* `bytes` - The downloaded file, untrusted, or a full image an earlier
  call made of it.
* `sizes` - The sizes to make. The full image is needed only once.

#### Returns

The asked [`CoverSizes`](#coversizes) as JPEGs, and which of all sizes the image
already fits.

#### Errors

A [`CoverError`](#covererror) for an empty, oversized or unrecognized input, an image
over the decode limits, or a codec failure.

## Constants

### MAX_INPUT_BYTES

```rust
pub const MAX_INPUT_BYTES: usize = _;
```

Largest input accepted, in bytes. Matches the plugin ABI's
`maxImageBytes`, the most a media downloader may hand the host.

### MAX_DIMENSION

```rust
pub const MAX_DIMENSION: u32 = 5000;
```

Widest or tallest image decoded, in pixels. Store covers are at most a
few thousand pixels on a side; anything larger is refused before decoding.

### MAX_DECODE_ALLOC

```rust
pub const MAX_DECODE_ALLOC: u64 = _;
```

Most memory the decoder may allocate for one image, in bytes.

### FULL_MAX_EDGE

```rust
pub const FULL_MAX_EDGE: u32 = 2400;
```

Longest edge of the [`CoverSize::Full`](#coversize) output, in pixels.

### THUMB_QUALITY

```rust
pub const THUMB_QUALITY: u8 = 85;
```

JPEG quality of every output smaller than [`CoverSize::Full`](#coversize).

### FULL_QUALITY

```rust
pub const FULL_QUALITY: u8 = 90;
```

JPEG quality of the [`CoverSize::Full`](#coversize) output.
