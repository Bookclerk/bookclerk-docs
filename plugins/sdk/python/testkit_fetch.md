# bookclerk_plugin_sdk.testkit_fetch

A fake host drain for storefront tests.

Runs a `fetchTitle` reply through the same checks and registry as the
runtime, then reads every body in list order the way the host does,
optionally cutting one mid-stream so a test can exercise
`params["resume"]`. Matches the TypeScript SDK's `drainTestFetch`.

Outside an isolate a body must open to `bytes` or a response-like object
whose `body` is `bytes` (the shape the tests fake).

| Name | Kind | Summary |
| --- | --- | --- |
| [`DrainedFile`](#drainedfile) | class | One drained file. |
| [`DrainedFetch`](#drainedfetch) | class | What `drain_fetch` read. |
| [`drain_fetch`](#drain_fetch) | function | Drain a `fetchTitle` reply like the host. |

## Classes

### DrainedFile

```python
@dataclass
class DrainedFile
```

One drained file.

**Fields**

- `key: str`
- `role: str`
- `start_offset: int`
- `size: int | None`
- `validator: str | None`
- `data: bytes`

### DrainedFetch

```python
@dataclass
class DrainedFetch
```

What [`drain_fetch`](#drain_fetch) read.

**Fields**

- `files: list[DrainedFile] = field(default_factory=list)`
- `cut_at: str | None = None`
- `resume: list[dict[str, Any]] = field(default_factory=list)`

## Functions

### drain_fetch

```python
async def drain_fetch(
    fetched: dict[str, Any],
    cut: tuple[str, int] | None=None,
) -> DrainedFetch
```

Drain a `fetchTitle` reply like the host.

**Args**

- `fetched`: What the storefront's `fetchTitle` returned.
- `cut`: `(key, after_bytes)` to stop reading that file and the drain there.

**Returns**

Every file read and the resume list for a retry.

**Raises**

- `PluginError`: Whatever the runtime would refuse.
