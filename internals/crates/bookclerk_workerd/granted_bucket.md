# bookclerk_workerd::granted_bucket

`/bucket/<op>` on the granted reverse channel: a workerd isolate's
`env.<BUCKET>` calls (`[[buckets]]`), parsed over plain byte slices.

The isolate holds a bucket-only grant token minted at `open`, one per
binding. `head`, `list` and `delete` are `POST` with that operation's
fields as JSON; `get` is `GET /bucket/get?key=…[&offset=…][&length=…]`
and answers with the object streamed; `put` is
`PUT /bucket/put?key=…` with the body streamed. Every key and list
prefix is checked with [`bookclerk_plugin_abi::bucket`](../bookclerk_plugin_abi/bucket.md), the rules the
host applies again before it joins the key to the operator's prefix, so
a call that would leave the bucket fails here with a typed error and
never reaches the host. Keeping parsing sans-IO lets the
`bucket_request` fuzz target drive the code the bridge runs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`RouteKey`](#routekey) | struct | `POST /bucket/head` and `POST /bucket/delete` body. |
| [`RouteList`](#routelist) | struct | `POST /bucket/list` body. |
| [`BucketCall`](#bucketcall) | enum | One checked JSON bucket call. |
| [`parse_bucket_call`](#parse_bucket_call) | function | Parses a `POST /bucket/<op>` body. |
| [`parse_bucket_query`](#parse_bucket_query) | function | Parses the query of `GET /bucket/get` or `PUT /bucket/put`. |
| [`MAX_BUCKET_ROUTE_BODY_BYTES`](#max_bucket_route_body_bytes) | constant | Largest `/bucket/*` JSON body: a key or list prefix at its longest with JSON escaping, a cursor and the page size. The checks bound each field once decoded; this only bounds the read. |
| [`BUCKET_JSON_OPS`](#bucket_json_ops) | constant | Operations served as `POST` with a JSON body, in path spelling. |
| [`MAX_BUCKET_CURSOR_BYTES`](#max_bucket_cursor_bytes) | constant | Longest list cursor the route forwards, in bytes; cursors are opaque to the guest and come back from the host's own replies. |

## Structs

### RouteKey

```rust
pub struct RouteKey {
    pub key: String,
}
```

`POST /bucket/head` and `POST /bucket/delete` body.

**Fields**

- `key`: Key inside the bucket.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### RouteList

```rust
pub struct RouteList {
    pub prefix: String,
    pub cursor: Option<String>,
    pub limit: u32,
}
```

`POST /bucket/list` body.

**Fields**

- `prefix`: Prefix inside the bucket; empty lists everything.
- `cursor`: Cursor from the previous page.
- `limit`: Page size, 1 to `maxListPage`; zero or absent means the most.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Enums

### BucketCall

```rust
pub enum BucketCall {
    Head(BucketKey),
    List(ListOptions),
    Delete(BucketKey),
}
```

One checked JSON bucket call.

**Variants**

- `Head`: Metadata for one key.
- `List`: One page of keys.
- `Delete`: Remove one key.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Functions

### parse_bucket_call

```rust
pub fn parse_bucket_call(op: &str, body: &[u8]) -> Result<BucketCall, PluginError>
```

Parses a `POST /bucket/<op>` body.

#### Arguments

* `op` - The path's operation (`head`, `list` or `delete`).
* `body` - The request body, at most [`MAX_BUCKET_ROUTE_BODY_BYTES`](#max_bucket_route_body_bytes).

#### Returns

The checked call.

#### Errors

`invalid_params` for an unknown operation, a body that is not that
operation's JSON, a key or list prefix the bucket rules refuse, a cursor
over [`MAX_BUCKET_CURSOR_BYTES`](#max_bucket_cursor_bytes), or a page size over `maxListPage`.

### parse_bucket_query

```rust
pub fn parse_bucket_query(
    query: &str,
    ranged: bool,
) -> Result<(BucketKey, Option<ByteRange>), PluginError>
```

Parses the query of `GET /bucket/get` or `PUT /bucket/put`.

#### Arguments

* `query` - The text after `?`, percent-encoded.
* `ranged` - Whether `offset` and `length` may appear (`get` only).

#### Returns

The checked key, and the byte range when one was asked for.

#### Errors

`invalid_params` when `key` is missing or refused by the bucket rules,
when `offset` or `length` is not a whole number (or appears on `put`),
or when `length` is zero.

## Constants

### MAX_BUCKET_ROUTE_BODY_BYTES

```rust
pub const MAX_BUCKET_ROUTE_BODY_BYTES: u32 = _;
```

Largest `/bucket/*` JSON body: a key or list prefix at its longest with
JSON escaping, a cursor and the page size. The checks bound each field
once decoded; this only bounds the read.

### BUCKET_JSON_OPS

```rust
pub const BUCKET_JSON_OPS: [&str; 3] = _;
```

Operations served as `POST` with a JSON body, in path spelling.

### MAX_BUCKET_CURSOR_BYTES

```rust
pub const MAX_BUCKET_CURSOR_BYTES: usize = 4096;
```

Longest list cursor the route forwards, in bytes; cursors are opaque to
the guest and come back from the host's own replies.
