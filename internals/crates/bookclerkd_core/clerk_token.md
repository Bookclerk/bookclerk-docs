# bookclerkd_core::clerk_token

Where a library card is accepted.

A clerk signs in to this library as a person
(`crate::node_api::clerk`) and sends its session token as
`Authorization: Bookclerk-Clerk <token>`. The token is accepted only on
the route group a library session may use for the person's own books
(`Access::OperatorOrPortal`), never on administration, never on routes
that check a session themselves, and never as a cookie:

1. `hold_clerk_token` runs before routing, on every request. It takes
   a `Bookclerk-Clerk` value out of the headers, so no route sees it,
   and keeps a well-formed token as a `HeldClerkToken` extension.
2. `admit_clerk_token` runs only in front of that one route group. It
   checks the node API transport policy (TLS except on loopback) and
   puts the header back, so the group's auth layer and its handlers
   resolve the session through `clerk_token_from_headers`.

Routes that take nothing but a card read the held token themselves: the
clerk socket, the sign-out, and the store sign-in routes behind
`admit_store_card`. Every other route sees a request with no
credential and refuses it as signed out.
