# bookclerk_plugin_sdk.scan_page

Paging and hash-delta helpers for a storefront's `scan`.

A store page can hold more titles than one reply may carry
(`MAX_SCAN_PAGE_BOOKS`). [`scan_page`](#scan_page) fetches the store page the cursor
names, returns the next slice of it, and writes a cursor that names both the
store page and the slice, so the plugin pages once and stays stateless
between calls. Cursors match the TypeScript SDK's `scanPage`. Inside a
workerd isolate, import it as ``from bookclerk_plugin_sdk.scan_page import
scan_page``.

[`ScanDelta`](#scandelta) sends the host only the titles that changed since the
account's last pass, for a store with no "changed since" query. The plugin
declares a `SCAN_STATE` database, returns [`scan_delta_migrations`](#scan_delta_migrations)
from `databaseMigrations`, opens a [`ScanDelta`](#scandelta) at the top of
`scan` and runs each store page through [`ScanDelta.page`](#scandeltapage) inside
[`scan_page`](#scan_page). Tokens, generations and column keys match the Rust
`bookclerk-scan-delta` crate and the TypeScript SDK's `ScanDelta`; a
fingerprint only has to match the same plugin's earlier passes.

| Name | Kind | Summary |
| --- | --- | --- |
| [`DeltaPage`](#deltapage) | class | One store page after the delta filter. |
| [`ScanDelta`](#scandelta) | class | One pass of one account's scan, with or without the scan-state database. |
| [`StorePage`](#storepage) | class | One page of a storefront's own library listing, as the plugin fetched it. |
| [`parse_scan_delta_token`](#parse_scan_delta_token) | function | The generation a sync token names, if it is one `ScanDelta` writes. |
| [`read_keyed`](#read_keyed) | function | Read every row of a keyset-paged query, in pages the binding can return. |
| [`scan_book_fingerprint`](#scan_book_fingerprint) | function | A title's fingerprint: any change to any field changes it. |
| [`scan_delta_generation`](#scan_delta_generation) | function | The generation of the pass that starts from `sync_token` for `account_id`. |
| [`scan_delta_key`](#scan_delta_key) | function | The column key stored for raw text, so the database never holds it. |
| [`scan_delta_migrations`](#scan_delta_migrations) | function | The schema of the `SCAN_STATE` database, as one migration. |
| [`scan_delta_migrations_for`](#scan_delta_migrations_for) | function | `scan_delta_migrations` for `binding`, or none for any other. |
| [`scan_page`](#scan_page) | function | Answers one `scan` call from the storefront's own pages. |
| [`SCAN_DELTA_RETENTION_SECONDS`](#scan_delta_retention_seconds) | constant | How long, in seconds, an idle account's passes are kept: 21 days. |
| [`SCAN_STATE_BINDING`](#scan_state_binding) | constant | Binding name a storefront declares for its scan fingerprints. |
| [`FetchStorePage`](#fetchstorepage) | constant | Fetches the store page a storefront cursor names (empty for the first). |

## Classes

### DeltaPage

```python
class DeltaPage(TypedDict)
```

One store page after the delta filter.

**Attributes**

- `books`: Titles to send: all on a full pass, the changed ones on a delta pass.
- `removed`: On a delta pass's last page, product ids gone since the base pass.
- `syncToken`: On the last page with the binding granted, the next sync token.
- `complete`: True when the reply replaces the whole listing (a full pass's last page).

### ScanDelta

```python
class ScanDelta
```

One pass of one account's scan, with or without the scan-state database.

#### ScanDelta.__init__

```python
def __init__(
    self,
    db: DatabaseBinding | None,
    account: str,
    base: str | None,
    generation: str,
) -> None
```

Hold one pass; use `open` instead.

**Args**

- `db`: The `SCAN_STATE` binding, or `None` when not granted.
- `account`: Hashed account column key (16 hex digits).
- `base`: Generation of the pass this one compares against, if any.
- `generation`: This pass's generation (32 hex digits).

#### ScanDelta.open

```python
@classmethod
async def open(cls, db: DatabaseBinding | None, params: ScanParams) -> ScanDelta
```

Open the pass `params` names, recording it on its first page.

**Args**

- `db`: The `SCAN_STATE` binding, or `None` when not granted.
- `params`: The host's scan request.

**Returns**

The pass.

**Raises**

- `PluginError`: `invalid_cursor` when the sync token is not one this plugin can use (malformed, unfinished, expired, or issued while the binding was granted and it no longer is).

#### ScanDelta.page

```python
async def page(self, store_cursor: str, books: list[ScanBook], last: bool) -> DeltaPage
```

Record one store page's titles and filter them to what changed.

**Args**

- `store_cursor`: The store's own cursor for this page (`""` for the first).
- `books`: Every title the store listed on this page.
- `last`: True on the account's last store page.

**Returns**

The titles to send, and on the last page the removals and token.

**Raises**

- `PluginError`: `invalid_cursor` when another pass of the account started meanwhile and cleared this one.

### StorePage

```python
class StorePage(_StorePageRequired, total=False)
```

One page of a storefront's own library listing, as the plugin fetched it.

**Attributes**

- `removed`: Product ids gone from the account since `ScanParams.syncToken`, on a delta pass only; any number.
- `next`: The storefront's own cursor for the store page after this one; empty or absent when this is the last store page.
- `syncToken`: On the last store page, the token the host sends as `ScanParams.syncToken` on the account's next pass.
- `complete`: On the last store page, whether the pass listed every title the account holds (a full pass).
- `storePages`: Storefront requests this fetch took; 1 when absent.

## Functions

### parse_scan_delta_token

```python
def parse_scan_delta_token(token: str) -> str
```

The generation a sync token names, if it is one [`ScanDelta`](#scandelta) writes.

**Args**

- `token`: `ScanParams.syncToken` (non-empty).

**Returns**

32 lowercase hex digits.

**Raises**

- `PluginError`: `invalid_cursor` for any other text.

### read_keyed

```python
async def read_keyed(
    db: DatabaseBinding,
    sql: str,
    binds: list[DbValue],
    key: str,
) -> list[dict[str, Any]]
```

Read every row of a keyset-paged query, in pages the binding can return.

`sql` ends with `AND <key> > ? ORDER BY <key> LIMIT ?`; this appends
those two binds. On a database that streams results it reads once with no
limit; otherwise it pages by `maxResultRows`, halving the page when a
page runs into `maxResultBytes`.

**Args**

- `db`: The binding to read.
- `sql`: The query, ending in the key comparison and limit.
- `binds`: Binds before the two this appends.
- `key`: The text column the query orders and pages by.

**Returns**

Every row, in key order.

**Raises**

- `PluginError`: From the database, or `internal` for a row without a text `key`.

### scan_book_fingerprint

```python
def scan_book_fingerprint(book: ScanBook) -> int
```

A title's fingerprint: any change to any field changes it.

**Args**

- `book`: The title as the scan lists it.

**Returns**

The first 8 bytes of a domain-separated SHA-256 of its JSON, as a
signed big-endian 64-bit integer.

### scan_delta_generation

```python
def scan_delta_generation(account_id: str, sync_token: str) -> str
```

The generation of the pass that starts from `sync_token` for `account_id`.

**Args**

- `account_id`: The store account.
- `sync_token`: The token the pass starts from (`""` on a full pass).

**Returns**

32 lowercase hex digits: the first 16 bytes of a domain-separated SHA-256.

### scan_delta_key

```python
def scan_delta_key(raw: bytes) -> str
```

The column key stored for raw text, so the database never holds it.

**Args**

- `raw`: The bytes to key (an account id or a store cursor).

**Returns**

16 lowercase hex digits: the first 8 bytes of a domain-separated SHA-256.

### scan_delta_migrations

```python
def scan_delta_migrations() -> list[dict[str, Any]]
```

The schema of the `SCAN_STATE` database, as one migration.

**Returns**

The migration list `databaseMigrations("SCAN_STATE")` returns.

### scan_delta_migrations_for

```python
def scan_delta_migrations_for(binding: str) -> list[dict[str, Any]]
```

[`scan_delta_migrations`](#scan_delta_migrations) for `binding`, or none for any other.

**Args**

- `binding`: The binding name the host asked about.

**Returns**

The scan-state migrations for `SCAN_STATE`, else an empty list.

### scan_page

```python
async def scan_page(params: ScanParams, fetch_store_page: FetchStorePage) -> ScanPage
```

Answers one `scan` call from the storefront's own pages.

Fetches the store page `params["cursor"]` names and returns at most
`MAX_SCAN_PAGE_BOOKS` of its titles and removed ids. A larger store page
is returned over several calls, each fetching it again. The pass ends on
the last slice of the store page whose `next` is empty, which carries
that page's `syncToken` and `complete`.

**Args**

- `params`: The scan call's params.
- `fetch_store_page`: Fetches one store page from its storefront cursor.

**Returns**

The reply for this call.

**Raises**

- `PluginError`: `invalid_cursor` when the cursor was not written by this helper or no longer fits the store page (the store changed mid-pass), so the host restarts the pass; `internal` when a store cursor is too long for a scan cursor.

## Constants

### SCAN_DELTA_RETENTION_SECONDS

```python
SCAN_DELTA_RETENTION_SECONDS = 21 * 24 * 60 * 60
```

How long, in seconds, an idle account's passes are kept: 21 days.

### SCAN_STATE_BINDING

```python
SCAN_STATE_BINDING = 'SCAN_STATE'
```

Binding name a storefront declares for its scan fingerprints.

### FetchStorePage

```python
FetchStorePage = Callable[[str, 'ScanParams'], Awaitable[StorePage]]
```

Fetches the store page a storefront cursor names (empty for the first).
