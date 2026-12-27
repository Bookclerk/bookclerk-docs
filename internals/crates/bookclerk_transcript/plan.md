# bookclerk_transcript::plan

Which parts of a file a transcript covers.

A **sampled** transcript covers 16 windows of two minutes spread evenly
over the file: enough text for vectors of what a book says, for about a
twentieth of the work of a ten-hour book. A **full** transcript covers
the whole file. A file no longer than the windows together is covered
whole either way.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Window`](#window) | struct | A span of a file's audio, in milliseconds from its start. |
| [`FileSpan`](#filespan) | struct | A span of one file of a copy that plays as several files. |
| [`Mode`](#mode) | enum | How much of a file a transcript covers. |
| [`windows`](#windows) | function | The windows a transcript of `mode` covers in a file of `duration_ms`. |
| [`copy_spans`](#copy_spans) | function | The spans a transcript of `mode` covers in a copy made of several files: the windows of `windows` over the copy's whole running time, each given to the file or files it falls in. |
| [`SAMPLE_WINDOWS`](#sample_windows) | constant | Windows in a sampled transcript. |
| [`SAMPLE_WINDOW_MS`](#sample_window_ms) | constant | Length of each window of a sampled transcript, in milliseconds. |
| [`MAX_AUDIO_MS`](#max_audio_ms) | constant | Longest audio a transcript covers, in milliseconds: 1,000 hours. |

## Structs

### Window

```rust
pub struct Window {
    pub start_ms: u64,
    pub end_ms: u64,
}
```

A span of a file's audio, in milliseconds from its start.

**Fields**

- `start_ms`: Where the span starts.
- `end_ms`: Where it ends; more than `start_ms`.

#### Window::len_ms

```rust
pub fn len_ms(self) -> u64
```

How long the span is, in milliseconds.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### FileSpan

```rust
pub struct FileSpan {
    pub file: usize,
    pub window: Window,
}
```

A span of one file of a copy that plays as several files.

**Fields**

- `file`: Which file, by its place in playing order, from 0.
- `window`: The span, in milliseconds from the start of that file.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

## Enums

### Mode

```rust
pub enum Mode {
    Sample,
    Full,
}
```

How much of a file a transcript covers.

**Variants**

- `Sample`: [`SAMPLE_WINDOWS`](#sample_windows) windows of [`SAMPLE_WINDOW_MS`](#sample_window_ms) spread over the
  file.
- `Full`: The whole file.

#### Mode::as_str

```rust
pub fn as_str(self) -> &'static str
```

The stored spelling.

#### Mode::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Reads the stored spelling.

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`

## Functions

### windows

```rust
pub fn windows(mode: Mode, duration_ms: Option<u64>) -> Vec<Window>
```

The windows a transcript of `mode` covers in a file of `duration_ms`.

#### Arguments

* `mode` - Sampled or full.
* `duration_ms` - The file's length, when it is known. Audio past
  [`MAX_AUDIO_MS`](#max_audio_ms) is not covered.

#### Returns

The windows in order, none overlapping. A file of unknown length is
covered from its start: for as long as the windows of a sample
together, or to its end. A file of no length has no window.

### copy_spans

```rust
pub fn copy_spans(mode: Mode, durations_ms: &[u64]) -> Vec<FileSpan>
```

The spans a transcript of `mode` covers in a copy made of several
files: the windows of [`windows`](#windows) over the copy's whole running time,
each given to the file or files it falls in.

#### Arguments

* `mode` - Sampled or full.
* `durations_ms` - The length of each file, in playing order. A file
  of no length gets no span.

#### Returns

The spans in playing order, none overlapping. Audio past
[`MAX_AUDIO_MS`](#max_audio_ms) of the copy is not covered.

## Constants

### SAMPLE_WINDOWS

```rust
pub const SAMPLE_WINDOWS: u64 = 16;
```

Windows in a sampled transcript.

### SAMPLE_WINDOW_MS

```rust
pub const SAMPLE_WINDOW_MS: u64 = 120_000;
```

Length of each window of a sampled transcript, in milliseconds.

### MAX_AUDIO_MS

```rust
pub const MAX_AUDIO_MS: u64 = 3_600_000_000;
```

Longest audio a transcript covers, in milliseconds: 1,000 hours.
