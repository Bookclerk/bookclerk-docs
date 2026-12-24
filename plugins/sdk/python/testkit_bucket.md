# bookclerk_plugin_sdk.testkit_bucket

In-memory `[[buckets]]` bindings for plugin tests.

They check keys by the rules the host runs and refuse what the host refuses
(a byte range past the object, a body that is not its declared length), so
code that passes against them does not first meet those errors on a deployed
host. The TypeScript testkit's `createTestBucket` and the Rust testkit's
`TestBucket` behave the same way; all three are held to one set of cases
with the host's own binding.

**Example**

```python
>>> from pathlib import Path
>>> from bookclerk_plugin_sdk.testkit import create_test_buckets
>>> env = {**create_test_buckets(Path("plugin.toml").read_text())}
>>> env["FILES"].snapshot()  # what the plugin stored
{}
```

| Name | Kind | Summary |
| --- | --- | --- |
| [`TestBucket`](#testbucket) | class | A `Bucket` held in memory that answers as the host's does. |
| [`create_test_buckets`](#create_test_buckets) | function | Create an empty `TestBucket` for each `[[buckets]]` row of a manifest. |
| [`TestBucketOperation`](#testbucketoperation) | constant | Operations a test can make fail once with `TestBucket.fail_next`. |

## Classes

### TestBucket

```python
class TestBucket
```

A `Bucket` held in memory that answers as the host's does.

A list cursor is opaque and stands for the last key of its page: once
that key is deleted the cursor answers `invalid_cursor`, as on a
local-disk destination, so a plugin that deletes while it lists has to
start over.

#### TestBucket.__init__

```python
def __init__(self, *, now: Callable[[], int] | None=None) -> None
```

Start empty.

**Args**

- `now`: Clock in milliseconds since the Unix epoch.

#### TestBucket.fail_next

```python
def fail_next(self, op: TestBucketOperation, error: PluginError) -> None
```

Make the next call of `op` raise `error` instead of running.

**Args**

- `op`: The operation.
- `error`: What it raises, such as `unavailable` for a destination that is not deployed.

#### TestBucket.snapshot

```python
def snapshot(self) -> dict[str, bytes]
```

Return every object's bytes, for assertions.

**Returns**

Key to bytes, in key order.

#### TestBucket.head

```python
async def head(self, key: str) -> dict[str, Any] | None
```

Metadata for one key.

**Args**

- `key`: Key inside the bucket.

**Returns**

`{"key", "size", "contentType"?, "etag", "modifiedAtMs"}`, or
`None` when the key does not exist.

#### TestBucket.list

```python
async def list(self, *, prefix: str='', cursor: str='', limit: int=0) -> dict[str, Any]
```

List keys in lexical order, one page at a time.

**Args**

- `prefix`: Only keys starting with this prefix (may end mid-segment).
- `cursor`: `nextCursor` from the previous page.
- `limit`: Most keys to return (`MAX_LIST_PAGE` when 0).

**Returns**

`{"objects": [{"key", "size", ...}], "nextCursor"?: str}`.

**Raises**

- `PluginError`: `invalid_params` for a limit over `MAX_LIST_PAGE`, `invalid_cursor` for a cursor whose key is gone.

#### TestBucket.get

```python
async def get(
    self,
    key: str,
    *,
    offset: int | None=None,
    length: int | None=None,
) -> dict[str, Any]
```

Stream one object, or a byte range of it.

**Args**

- `key`: Key inside the bucket.
- `offset`: First byte to read.
- `length`: Bytes to read from `offset`.

**Returns**

`{"meta": {"key", "size", ...}, "body": AsyncIterator[bytes]}`.

**Raises**

- `PluginError`: `not_found` when the key does not exist, `invalid_params` for a range past the object.

#### TestBucket.put

```python
async def put(
    self,
    key: str,
    body: bytes | str | AsyncIterator[bytes],
    *,
    content_type: str | None=None,
    content_length: int | None=None,
) -> dict[str, Any]
```

Write one object, replacing any previous one.

**Args**

- `key`: Key inside the bucket.
- `body`: `bytes`, `str` (UTF-8) or an async iterator of `bytes`.
- `content_type`: MIME type to store with the object.
- `content_length`: Exact length, when known ahead of a stream.

**Returns**

`{"key", "bytesWritten", "etag"}`.

**Raises**

- `PluginError`: `invalid_params` when the body is not `content_length` bytes long.

#### TestBucket.delete

```python
async def delete(self, key: str) -> None
```

Delete one key; a missing key is not an error.

**Args**

- `key`: Key inside the bucket.

## Functions

### create_test_buckets

```python
def create_test_buckets(
    plugin_toml: str,
    *,
    now: Callable[[], int] | None=None,
) -> dict[str, TestBucket]
```

Create an empty [`TestBucket`](#testbucket) for each `[[buckets]]` row of a manifest.

**Args**

- `plugin_toml`: The text of the plugin's `plugin.toml`.
- `now`: Clock every bucket gets, in milliseconds since the Unix epoch.

**Returns**

The buckets by binding name; empty when the manifest declares none.

**Raises**

- `ValueError`: When the host would refuse the manifest.

## Constants

### TestBucketOperation

```python
TestBucketOperation = Literal['head', 'list', 'get', 'put', 'delete']
```

Operations a test can make fail once with [`TestBucket.fail_next`](#testbucketfail_next).
