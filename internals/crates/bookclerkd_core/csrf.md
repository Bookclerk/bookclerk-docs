# bookclerkd_core::csrf

CSRF Origin checks for cookie-authenticated mutating requests.

## Functions

### require_csrf_for_cookies

```rust
pub async fn require_csrf_for_cookies(
    __arg0: State<Arc<AppState>>,
    req: Request,
    next: Next,
) -> Response
```

Require `Origin` (or `Referer`) matching `integrations.public_origin` host,
or same-origin `Host` when that is unset or a loopback address (a sign-in
link names the address the daemon holds, which may not be the configured
spelling), for cookie-authenticated state-changing requests,
whatever their path: the routes outside `/api/` (`/scan`, `/acquire`, the
OpenID consent form) take the same cookies, and `SameSite` lets another
origin of the same site send them. Exempts login / redeem / bootstrap paths
and the Apple `form_post` OIDC callback (cross-site POST; bound by the
`bookclerk_oidc_tx` cookie + `state`, not Origin). Requests the desktop
window routes in-process carry [`crate::embedded::WindowRequest`](embedded.md#windowrequest) and are
exempt: the window refuses other origins itself before routing, and
rewrites `Origin` to its loopback address.

#### Returns

The route's response, or a `403` `forbidden` in the standard JSON error
body when a cookie-authenticated state-changing request comes from
another origin. The refusal is JSON whatever `Accept` asks for.
