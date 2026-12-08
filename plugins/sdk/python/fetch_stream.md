# bookclerk_plugin_sdk.fetch_stream

Streamed `fetchTitle` files for Python storefronts.

A storefront returns each file with a `body`, the way a Worker returns a
`Response`; the host drains the bodies into its own cache one file at a
time, in list order. A `body` is `bytes`, or a function (sync or async)
returning `bytes` or a JavaScript `Response` or `ReadableStream` (from
`js.fetch`). The function is called only when the host reads that file,
inside the request that reads it; an already-made `Response` is refused,
because workerd does not let one request read I/O another request opened.

The bodies stay in the storefront's isolate: [`prepare_fetch_reply`](#prepare_fetch_reply)
registers them and hands the adapter plain markers, and the adapter opens
one through the entrypoint's `openFetchStream` on the host's first read.
This matches the TypeScript SDK's `fetch-stream` module and the Rust SDK's
`FetchBody`: the same keys, offsets and checks.

| Name | Kind | Summary |
| --- | --- | --- |
| [`register_fetch_reply`](#register_fetch_reply) | function | Register one reply's bodies together and return their ids, in order. |
| [`register_fetch_stream`](#register_fetch_stream) | function | Register one body as a reply of its own and return its id. |
| [`open_fetch_stream`](#open_fetch_stream) | function | Open a registered body; each id opens once. |
| [`release_fetch_streams`](#release_fetch_streams) | function | Drop the named bodies that are still pending; other ids are left alone. |
| [`clear_fetch_streams`](#clear_fetch_streams) | function | Drop every pending body (tests). |
| [`is_valid_fetch_key`](#is_valid_fetch_key) | function | Whether `key` is 1 to `MAX_FETCH_KEY_BYTES` of `[a-z0-9-]`. |
| [`answer_step`](#answer_step) | function | Decide what to do with a store's answer to a body request (sans-IO). |
| [`response_validator`](#response_validator) | function | A strong `ETag`, else `Last-Modified`, if it fits the limit. |
| [`fetch_resume`](#fetch_resume) | function | The resume entry the host sent for `key`. |
| [`resumable_body`](#resumable_body) | function | A lazy body that downloads `url` from where the host left off. |
| [`prepare_fetch_reply`](#prepare_fetch_reply) | function | Check a streamed fetch, register each body and replace it with a marker. |
| [`FETCH_STREAM_TTL_SECONDS`](#fetch_stream_ttl_seconds) | constant | How long a registered body waits for the host's first read of its reply. |
| [`MAX_PENDING_FETCH_STREAMS`](#max_pending_fetch_streams) | constant | Most bodies one isolate holds waiting for the host. |
| [`Opener`](#opener) | constant | Makes one body (may return an awaitable). |

## Functions

### register_fetch_reply

```python
def register_fetch_reply(openers: list[Opener], *, pinned: bool=False) -> list[str]
```

Register one reply's bodies together and return their ids, in order.

Either every body registers or none does. When the registry is full, the
oldest replies the host never started reading are dropped to make room
(a host that gave up on a reply never opens the rest of it), but only
when that makes enough room: a refused reply drops nothing.

**Args**

- `openers`: The reply's bodies.
- `pinned`: The reply answers work that already committed (a database write's frames): it is registered even past [`MAX_PENDING_FETCH_STREAMS`](#max_pending_fetch_streams) and never dropped to make room, so the host is not told a committed batch failed. It still expires unread after [`FETCH_STREAM_TTL_SECONDS`](#fetch_stream_ttl_seconds).

**Returns**

One id per opener.

**Raises**

- `PluginError`: `unavailable` when replies the host is reading leave too little room (never for a pinned reply).

### register_fetch_stream

```python
def register_fetch_stream(open_body: Opener) -> str
```

Register one body as a reply of its own and return its id.

**Args**

- `open_body`: Makes the body on the host's first read.

**Returns**

The registry id.

**Raises**

- `PluginError`: `unavailable` when the registry is full.

### open_fetch_stream

```python
async def open_fetch_stream(stream_id: str) -> Any
```

Open a registered body; each id opens once.

The host reads a reply's files one after another, so once it opens one,
the rest of that reply are kept until it opens or releases them. A body
that fails to open ends the host's drain, so the rest of its reply are
dropped with it.

**Args**

- `stream_id`: The marker id.

**Returns**

The body value (`bytes`, a JS `Response` or `ReadableStream`).

**Raises**

- `PluginError`: `not_found` for an unknown or expired id.

### release_fetch_streams

```python
def release_fetch_streams(stream_ids: list[str]) -> None
```

Drop the named bodies that are still pending; other ids are left alone.

**Args**

- `stream_ids`: Registry ids (a drain that ended before opening them).

### clear_fetch_streams

```python
def clear_fetch_streams() -> None
```

Drop every pending body (tests).

### is_valid_fetch_key

```python
def is_valid_fetch_key(key: str) -> bool
```

Whether `key` is 1 to `MAX_FETCH_KEY_BYTES` of `[a-z0-9-]`.

A name Windows keeps for a device (`con`, `prn`, `aux`, `nul`,
`com0`-`com9`, `lpt0`-`lpt9`) is refused on every platform.

**Args**

- `key`: Candidate key.

**Returns**

`True` when the host accepts it.

### answer_step

```python
def answer_step(
    status: int,
    content_range: str | None,
    answer_validator: str | None,
    start_offset: int,
    validator: str | None=None,
) -> dict[str, Any]
```

Decide what to do with a store's answer to a body request (sans-IO).

The same rules as the TypeScript SDK's `answerStep`, in order:

1. For a resumed request, an answer whose validator differs from the
   reply's (both present) is another version of the file and fails.
2. A `416` with `Content-Range: bytes */<start_offset>` for a resumed
   request is `empty`: the host already holds the whole file.
3. Only a `200` (from byte 0) or a `206` with a valid
   `bytes start-end/total` range carries a body; anything else fails.
   The `bytes` unit matches in any letter case.
4. A `206` must run to the file's end (`end + 1 == total`, or a
   total of `*`).
5. A body from byte 0 for a resumed request whose validator equals the
   reply's (or neither has one) is the same file again: `skip` the
   bytes the host holds.
6. Otherwise the body must start exactly at `start_offset`.

A `206` also states the `length` of what follows (after a skip): a
body that ends sooner or runs longer is refused.

**Args**

- `status`: HTTP status.
- `content_range`: The `Content-Range` value as sent, or `None`.
- `answer_validator`: The answer's validator (`response_validator`).
- `start_offset`: Offset the reply promised.
- `validator`: The file's validator in the reply, if any.

**Returns**

`{"kind": "body", "length"?: n}`,
`{"kind": "skip", "count": n, "length"?: m}`, `{"kind": "empty"}`
or `{"kind": "fail", "message": why}`.

### response_validator

```python
def response_validator(response: Any) -> str | None
```

A strong `ETag`, else `Last-Modified`, if it fits the limit.

**Args**

- `response`: The store's answer.

**Returns**

The validator or `None`.

### fetch_resume

```python
def fetch_resume(params: dict[str, Any], key: str) -> dict[str, Any] | None
```

The resume entry the host sent for `key`.

**Args**

- `params`: The `fetchTitle` params.
- `key`: File key.

**Returns**

`{"key", "offset", "validator"?}` or `None`.

### resumable_body

```python
def resumable_body(
    params: dict[str, Any],
    key: str,
    url: str,
    headers: dict[str, str] | None=None,
    validator: str | None=None,
    fetch: Callable[..., Awaitable[Any]] | None=None,
) -> dict[str, Any]
```

A lazy body that downloads `url` from where the host left off.

When the host holds part of `key` and the echoed validator equals
`validator` (or neither has one), the request asks for
`Range: bytes=<offset>-` (with `If-Range` when there is a validator)
and `startOffset` is that offset; otherwise it starts at 0.

**Args**

- `params`: The `fetchTitle` params.
- `key`: File key.
- `url`: Where the file is.
- `headers`: Extra request headers.
- `validator`: The store's current validator, when known.
- `fetch`: `fetch(url, headers=...)` override (tests); defaults to `js.fetch`.

**Returns**

`{"startOffset": ..., "body": <async callable>}`, and
`"validator"` when one was given, to merge into a file.

### prepare_fetch_reply

```python
def prepare_fetch_reply(fetched: dict[str, Any]) -> dict[str, Any]
```

Check a streamed fetch, register each body and replace it with a marker.

**Args**

- `fetched`: What `fetchTitle` returned.

**Returns**

The reply with `{"fetchStream": id}` bodies.

**Raises**

- `PluginError`: `invalid_params` for a bad or repeated key, too many files, or a body that is neither bytes nor a function.

## Constants

### FETCH_STREAM_TTL_SECONDS

```python
FETCH_STREAM_TTL_SECONDS = 60 * 60
```

How long a registered body waits for the host's first read of its reply.

Once the host has opened one of a reply's bodies, the rest wait until the
host opens them or lets them go (`releaseFetchStreams`), however long one
file takes.

### MAX_PENDING_FETCH_STREAMS

```python
MAX_PENDING_FETCH_STREAMS = 4 * MAX_FETCHED_FILES
```

Most bodies one isolate holds waiting for the host.

### Opener

```python
Opener = Callable[[], Any]
```

Makes one body (may return an awaitable).
