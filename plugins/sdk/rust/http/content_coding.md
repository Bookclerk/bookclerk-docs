# bookclerk_plugin_sdk::http::content_coding

Decoding of compressed response bodies on the socket-proxy path.

The ambient path gets this from reqwest; the proxied path speaks hyper
directly, so it asks for [`ACCEPT_ENCODING`](#accept_encoding) codings itself and decodes
each body chunk as it arrives. Only codings a pure-Rust decoder handles
are offered (`gzip`, `deflate`, `br`); an answer in any other coding is
left as the origin sent it, with its `Content-Encoding` intact.

The body is the origin's, so this is an untrusted-input boundary: the
`content_coding` fuzz target checks [`Decoder`](#decoder) against whole-buffer
readers (`fuzz/oracles/content_coding.rs`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`Decoder`](#decoder) | enum | A streaming decoder for one supported content coding. Each writes its output into a `Vec` that `Decoder::feed` and `Decoder::finish` drain. |
| [`strip_encoding_headers`](#strip_encoding_headers) | function | Drops the headers a decoded body no longer matches: its coding and its encoded length. |
| [`ACCEPT_ENCODING`](#accept_encoding) | constant | The `Accept-Encoding` the proxied client sends when the caller set none. |

## Enums

### Decoder

```rust
pub enum Decoder {
    Gzip(MultiGzDecoder<Vec<u8>>),
    Deflate(ZlibDecoder<Vec<u8>>),
    Brotli(Box<DecompressorWriter<Vec<u8>>>),
}
```

A streaming decoder for one supported content coding. Each writes its
output into a `Vec` that [`Decoder::feed`](#decoderfeed) and [`Decoder::finish`](#decoderfinish) drain.

**Variants**

- `Gzip`: `gzip` / `x-gzip` (RFC 1952), every member of a multi-member stream.
- `Deflate`: `deflate`, which HTTP defines as the zlib format (RFC 1950).
- `Brotli`: `br` (RFC 7932).

#### Decoder::for_headers

```rust
pub fn for_headers(headers: &HeaderMap) -> Option<Self>
```

The decoder for a response's `Content-Encoding`, or `None` when the
body is not encoded or uses a coding this module does not decode
(several stacked codings included).

##### Arguments

* `headers` - The response headers.

#### Decoder::feed

```rust
pub fn feed(&mut self, chunk: &[u8]) -> Result<Bytes>
```

Decodes one chunk of the encoded body and returns the output it
produced so far (possibly empty).

##### Errors

Returns when the chunk is not valid data for the coding.

#### Decoder::finish

```rust
pub fn finish(&mut self) -> Result<Bytes>
```

Ends the stream and returns the decoded output still held back.

##### Errors

Returns when the encoded body stopped before its end.

## Functions

### strip_encoding_headers

```rust
pub fn strip_encoding_headers(headers: &mut HeaderMap)
```

Drops the headers a decoded body no longer matches: its coding and its
encoded length.

#### Arguments

* `headers` - The response headers, changed in place.

## Constants

### ACCEPT_ENCODING

```rust
pub const ACCEPT_ENCODING: &str = "gzip, deflate, br";
```

The `Accept-Encoding` the proxied client sends when the caller set none.
