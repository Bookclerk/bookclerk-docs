# bookclerkd_media::stored_files

Streaming a stored file to a reader: the answer of a copy download
(`node_api::copies`) and of a play session's track (`playback`).

## Functions

### serve_file

```rust
pub async fn serve_file(
    destination: &dyn StorageBackend,
    key: &str,
    range: Option<&HeaderValue>,
    content_type: HeaderValue,
) -> Response
```

Streams the file at `key` on `destination`, whole or the one byte
range a `Range` header asks for: the answer of a copy download and of
a play session's track.

The file is streamed from the destination and never staged here. The
caller has already decided the request may read it.

#### Arguments

* `destination` - The destination that holds the file.
* `key` - The file's storage key there.
* `range` - The request's `Range` header, when it sent one
  (`bookclerk_node_proto::parse_copy_range`: one range is honoured,
  anything else reads the whole file).
* `content_type` - The media type to state.

#### Returns

200 or 206 with the bytes, `Accept-Ranges: bytes` and
`Cache-Control: no-store`; 416 `range_not_satisfiable` with the size
in `Content-Range`; or 503 `unavailable` when the destination does not
hold the file or cannot be read.
