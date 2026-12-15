# bookclerkd_core::http_error

Branded HTTP error responses (HTML or JSON) for the daemon control plane.

| Item | Kind | Summary |
| --- | --- | --- |
| [`brand_error_responses`](#brand_error_responses) | function | Rewrite empty 4xx/5xx responses into Bookclerk-branded HTML or JSON. |
| [`document_error`](#document_error) | function | Branded HTML error for browser document routes (`GET /invite`, …). |

## Functions

### brand_error_responses

```rust
pub async fn brand_error_responses(req: Request, next: Next) -> Response
```

Rewrite empty 4xx/5xx responses into Bookclerk-branded HTML or JSON.

Negotiation prefers the request `Content-Type`, then `Accept`, then whether
the path looks like an API route (`/api/…` and legacy control-plane paths).
Responses that already set `Content-Type` (JSON handlers, static files, SPA)
are left unchanged.

### document_error

```rust
pub fn document_error(status: StatusCode, message: &'static str) -> Response
```

Branded HTML error for browser document routes (`GET /invite`, …).

#### Arguments

* `status` - HTTP status written on the response.
* `message` - Operator-facing explanation shown in the page body.

#### Returns

HTML response with `Content-Type: text/html`.
