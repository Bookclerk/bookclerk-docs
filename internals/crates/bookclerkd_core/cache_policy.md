# bookclerkd_core::cache_policy

`Cache-Control` for every response the daemon sends.

Each response falls in one class, and the `apply` middleware gives it
that class's header unless the handler chose one itself:

| Class | `Cache-Control` |
| --- | --- |
| HTML documents | `no-cache` (`/invite`, `/verify-email`, `/reset-password`, `/cancel-recovery`, `/unsubscribe/…` and browser sign-in pages under `/api/portal/sign-in`: `no-store, no-cache, must-revalidate`) |
| Hashed web app files under `/assets/` | `IMMUTABLE_ASSET` |
| Other web app files (icons, manifest, fonts) | `REVALIDATE` |
| Everything else (API JSON, errors including HTML error pages, legacy routes) | `NO_STORE` |

Handlers with their own policy set the header themselves: cover and
image routes ([`crate::covers`](covers.md)), plugin logos and profile pictures. Image
handlers also answer `If-None-Match` through `image_response`, so a
browser revalidating its copy gets `304 Not Modified` without the body.

The middleware runs outside the branded-error layer, so an error page the
daemon rewrites still gets `NO_STORE`.
