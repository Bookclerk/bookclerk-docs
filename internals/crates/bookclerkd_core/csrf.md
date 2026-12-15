# bookclerkd_core::csrf

CSRF Origin checks for cookie-authenticated mutating `/api/*` requests.

## Functions

### require_csrf_for_cookie_api

```rust
pub async fn require_csrf_for_cookie_api(
    __arg0: State<Arc<AppState>>,
    req: Request,
    next: Next,
) -> Result<Response, StatusCode>
```

Require `Origin` (or `Referer`) matching `integrations.public_origin` host,
or same-origin `Host`, for cookie-authenticated state-changing `/api/*`
requests. Exempts login / redeem / password / bootstrap paths and the
Apple `form_post` OIDC callback (cross-site POST; bound by the
`bookclerk_oidc_tx` cookie + `state`, not Origin). Requests the desktop
window routes in-process carry [`crate::embedded::WindowRequest`](embedded.md#windowrequest) and are
exempt: the window refuses other origins itself before routing, and
rewrites `Origin` to its loopback address.

#### Errors

Returns `403 Forbidden` when a cookie-authenticated state-changing
request comes from another origin.
