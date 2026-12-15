# bookclerkd_core::cross_origin

Cross-origin and browser-hardening headers for every response the daemon
sends.

The daemon's web app, API, covers and downloads belong to one origin and
carry per-user data behind a session cookie or bearer token, so every
response is closed to other origins, and says so with explicit headers
rather than leaving each browser to assume a policy from a missing one:

| Header | Value | Effect |
| --- | --- | --- |
| `Cross-Origin-Resource-Policy` | `same-origin` | No other site can load a response as an image, script, style or media. |
| `Cross-Origin-Opener-Policy` | `same-origin` | A page that opens the app, or that it opens, gets no window handle. |
| `Cross-Origin-Embedder-Policy` | `require-corp` | The app's pages load only resources that opt in; they load only their own. |
| `X-Frame-Options` | `DENY` | No framing, beside the CSP's `frame-ancestors 'none'`. |
| `X-Content-Type-Options` | `nosniff` | Browsers keep to the declared `Content-Type`. |
| `Referrer-Policy` | `strict-origin-when-cross-origin`, unless the handler chose a stricter one | Other sites see at most the origin, never a path. |
| `Origin-Agent-Cluster` | `?1` | The origin gets its own agent cluster. |
| `X-Permitted-Cross-Domain-Policies` | `none` | No legacy cross-domain policy files. |
| `X-XSS-Protection` | `0` | Turns off old browsers' XSS filter, which could leak page content; the CSP is what stops injected script. |

No response carries an `Access-Control-*` grant: `apply` removes any a
handler set, so scripts on other origins can never read an answer.
Clients that are not browsers (the CLI, other nodes, integrations) do not
apply these headers and are unaffected.
