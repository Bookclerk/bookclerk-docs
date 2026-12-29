# bookclerkd_core::covers

Same-origin cover images: `GET /api/covers/{token}/{size}`.

Storefront and metadata responses name covers by remote URL. Next to each,
the API hands out a same-origin path so a client need not load the remote
URL, and this module turns a request for that path into a JPEG.

- **Tokens.** A cover path carries the remote URL and an HMAC of it under a
  key that never leaves this node, so the route only ever fetches URLs the
  server itself put in a response. A forged or edited token is a 404.
- **Fetching.** The first plugin that exports the `mediaDownload` entrypoint
  downloads the image (public HTTPS hosts only, size-capped); the host
  makes no request of its own.
- **Processing.** The media pool's confined cover worker checks the file
  signature, decodes under limits and re-encodes it, so the bytes served
  are never the bytes downloaded. A download makes the full image and the
  [`CoverSize`](../bookclerk_cover/README.md#coversize) that was asked for; another size is made from the full
  image on its first request, so a size nobody draws is never made.
- **Cache.** The JPEGs land in `cache/covers/<sha256(url)>/`, written
  to a temporary directory and renamed into place. The cache's journal
  index (see `index`) records when each entry was fetched, until when
  it is fresh, upstream's validators and when it was last served. One
  request per URL does the work while the others wait for it, and a URL
  that failed is not retried for `FAILURE_TTL`.
- **Retention.** The `Limits` come from the library's `core.cache`
  document and this node's override, re-read at every heartbeat. The
  heartbeat asks `CoverService::maintain` whether a sweep is due and
  queues a `cache_sweep` job pinned to this node when it is (see
  `crate::cache_jobs`); the job runs `CoverService::sweep`. A sweep is
  due when the limits changed, a write took the cache past its budget or
  found the disk low, or `SWEEP_INTERVAL` has passed. Least recently
  served entries are evicted once the cache passes its budget, and
  entries unviewed for longer than the limit are evicted. When the disk
  holding the cache has less free space than `free_floor`, the cache
  shrinks to half its budget and new images are served without being
  kept. An evicted entry is first renamed into `.trash`, so a
  half-deleted entry is never served.
- **Freshness.** Upstream's caching headers decide how long an image is
  fresh (see [`upstream_policy`](../bookclerk_cover/http_cache.md#upstream_policy)); an image sent with `no-store` is
  served but not kept. A cover path always names the same image, so a
  cached cover is never refreshed. Any other image (a profile picture, a
  store icon) is served from the cache while fresh; once stale, the
  cached copy is still served while a background request revalidates it
  with upstream's validators. A `304` extends its lifetime, a new image
  replaces it, and a failure keeps the old copy.

## Functions

### backfill_fingerprints

```rust
pub async fn backfill_fingerprints(state: &AppState, ctx: Option<&JobExecCtx>) -> usize
```

Fingerprints up to 32 covers (`BACKFILL_PER_PASS`) this node cached before
their fingerprints were recorded; the `cache_sweep` job calls it after
the eviction sweep.

#### Arguments

* `state` - The daemon's state.
* `ctx` - The running job, checked for cancellation before each image.

#### Returns

How many fingerprints were recorded.
