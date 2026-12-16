# bookclerkd_auth::unsubscribe

One-click unsubscribe (RFC 8058): the routes a patron notification's
unsubscribe link points at.

The link carries a token ([`bookclerk_library::unsubscribe`](../bookclerk_library/unsubscribe.md)) naming one
patron, one of their personal addresses and one notification type, and
the token is the only proof: these routes need no session, cookie or
CSRF check, and they sit outside `/api/` so a mail provider can `POST`
to the exact URL in the `List-Unsubscribe` header.

- `GET /unsubscribe/{token}` never writes. It shows a page that asks
  for the click, so a link scanner or preview opening the URL turns
  nothing off.
- `POST /unsubscribe/{token}` with the body `List-Unsubscribe=One-Click`
  turns the type off at that address. It is safe to repeat.

A token that does not open, or names an address that is gone, gets the
same neutral page, and counts against the client's sign-in throttle (in
a bucket of its own) so tokens cannot be guessed at speed.
