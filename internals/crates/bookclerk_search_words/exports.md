# bookclerk_search_words::exports

The Wasm module's functions.

A caller asks [`words_input`](#words_input) for room, writes its bytes there and calls
the function they are for. A call returns 0 and leaves its answer in the
output, or returns 1 and leaves the reason there as text;
[`words_output`](#words_output) and [`words_output_len`](#words_output_len) say where it is. The next call
may move or replace both buffers, so the caller copies what it needs.

Nothing here keeps a text between calls, so calls for different texts may
interleave while the caller waits for its reads.

| Item | Kind | Summary |
| --- | --- | --- |
| [`words_input`](#words_input) | function | Makes room for the next call's input. |
| [`words_output`](#words_output) | function | Where the last call's answer starts. |
| [`words_output_len`](#words_output_len) | function | Bytes of the last call's answer. |
| [`words_load`](#words_load) | function | Takes one part of a model from the input: 0 `model.json`, 1 the first 16 bytes of the base rows, 2 their head, 3 the tokenizer, 4 the graph, 5 nothing, to finish. |
| [`words_plan`](#words_plan) | function | Answers the blocks of the base rows the text in the input needs, as JSON `[{"offset", "bytes"}]`. `as_role` is 0 for search words, 1 for a text to be found. |
| [`words_vector`](#words_vector) | function | Answers a text's vector as little-endian 32-bit floats. The input is the text's length in bytes as a little-endian `u32`, the text, then the blocks `words_plan` named for the same role, in its order. |

## Functions

### words_input

```rust
pub extern "C" fn words_input(length: usize) -> *mut u8
```

Makes room for the next call's input.

#### Arguments

* `length` - Bytes the caller will write.

#### Returns

Where to write them.

### words_output

```rust
pub extern "C" fn words_output() -> *const u8
```

Where the last call's answer starts.

### words_output_len

```rust
pub extern "C" fn words_output_len() -> usize
```

Bytes of the last call's answer.

### words_load

```rust
pub extern "C" fn words_load(part: u32) -> u32
```

Takes one part of a model from the input: 0 `model.json`, 1 the first
16 bytes of the base rows, 2 their head, 3 the tokenizer, 4 the graph,
5 nothing, to finish.

#### Returns

0, or 1 when the part was refused.

### words_plan

```rust
pub extern "C" fn words_plan(as_role: u32) -> u32
```

Answers the blocks of the base rows the text in the input needs, as JSON
`[{"offset", "bytes"}]`. `as_role` is 0 for search words, 1 for a text to
be found.

#### Returns

0, or 1 when there is no model, no such role or the input is not UTF-8.

### words_vector

```rust
pub extern "C" fn words_vector(as_role: u32) -> u32
```

Answers a text's vector as little-endian 32-bit floats. The input is the
text's length in bytes as a little-endian `u32`, the text, then the
blocks [`words_plan`](#words_plan) named for the same role, in its order.

#### Returns

0, or 1 when the input is not that or the model fails.
