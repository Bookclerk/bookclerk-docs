# bookclerkd_auth::notifications_api

The notifications web API (`docs/server/notifications.md`).

Administrator routes (`/api/notifications/*`, the operator or an Owner
or Administrator) list what can be sent and through what, manage the
library's channels, decide which types reach which channels and which
notifiers patrons may pick, and read the delivery log. Patron routes
(`/api/me/notifications/*`, any signed-in user, for themselves) manage
their own destinations, choose what reaches them, and read their inbox.

The rules live in [`bookclerk_library::notifications`](../bookclerk_library/notifications.md); these handlers
only check who may call and translate the bodies.
