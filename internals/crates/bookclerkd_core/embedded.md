# bookclerkd_core::embedded

What the desktop window's in-process host marks on the requests it
routes ([`WindowRequest`](#windowrequest)); the host itself lives in the daemon's
`embedded` module.

## Structs

### WindowRequest

```rust
pub struct WindowRequest;
```

Marks a request the window handed to the router. The window refuses
pages from other origins itself, before routing, so the cookie CSRF
check (`csrf::require_csrf_for_cookie_api`), which compares `Origin` with
`integrations.public_origin`, does not apply. Starting to impersonate
leaves the patron's own session alone, because the window keeps it
sealed for its next launch. Only the embedded host can set the mark: it
is a request extension, not a header.

Implements: `Clone`, `Copy`, `Debug`
