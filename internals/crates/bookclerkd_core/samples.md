# bookclerkd_core::samples

The sample service behind the book sample routes: it signs store
sample URLs into same-origin paths and keeps encoded samples in
`cache/samples/` (`SampleService`). The routes, and what they promise,
are documented on the daemon module that serves them.

## Type aliases

### FetchAhead

```rust
pub type FetchAhead = Arc<dyn Fn(ByteSpan) -> BoxFuture<'static, Option<Vec<u8>>> + Send + Sync>;
```

Fetches one range of a body out of turn; `None` when that is not
possible (the server sends no ranges, or the request failed).
