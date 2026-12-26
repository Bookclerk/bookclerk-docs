# bookclerkd_auth

`bookclerkd-auth`: the daemon's sign-in, sessions and accounts.

What belongs here: who signs in and how: operator and portal login, passkeys and TOTP, OIDC (as provider and relying party), recovery, password reset, profiles, account mail, unsubscribe, master-key recovery, admin controls and notification settings. It registers its own
routes (`routes::route_groups`); the router that mounts them is the
daemon's (`bookclerkd`), so the tests that drive a request through it
live there too.

It may depend on `bookclerkd-core` (the daemon crates before it in the order
`docs/internals/architecture.md` gives under *Daemon crates*), never on
a crate after it.

## Modules

- [`account_mail`](account_mail.md): Account mail (`docs/server/notifications.md#account-mail`): the messages the library sends about a patron's own account, never routed and never patron-chosen.
- [`admin_controls`](admin_controls.md): Administrator switch routes: an Owner or the operator reads and sets what an Administrator may do, per Administrator and as the library's default (see `docs/adr/owner-and-operator.md`).
- [`auth`](auth.md): Operator and portal session authentication for the daemon HTTP API.
- [`branch_authorize`](branch_authorize.md): The authorization request of a joining branch: the query `/oidc/authorize` forwards to the SPA page `/join/approve` for the built-in public client `BRANCH_CLIENT_ID`, how it is parsed and why it may be malformed. The node API's branch enrollment (`bookclerkd::node_api::branch`) serves the flow; the OIDC provider (`crate::oidc`) only checks the request before forwarding it.
- [`connected_services`](connected_services.md): Connected services: the outside accounts a patron linked to themselves for a plugin, and what plugins lately changed for them.
- [`local_identity`](local_identity.md): The identity route: how a program on this computer checks that the daemon on a loopback port is its own library's.
- [`local_wake`](local_wake.md): The local wake route: how a `bookclerk` CLI command on this machine tells the daemon that it committed work the daemon's workers wait for.
- [`master_key_recovery`](master_key_recovery.md): The operator's recovery copy of the library key, from the web app.
- [`notifications_api`](notifications_api.md): The notifications web API (`docs/server/notifications.md`).
- [`notify_jobs`](notify_jobs.md): The `notify_send` job and the sweep that keeps every delivery scheduled.
- [`oidc`](oidc.md): Minimal OIDC authorization server (auth code + PKCE) for Audiobookshelf.
- [`oidc_rp`](oidc_rp.md): OIDC/OAuth relying party (identity broker) for first-party User login.
- [`oidc_signing`](oidc_signing.md): The key the OIDC provider signs access and ID tokens with.
- [`oidc_verify`](oidc_verify.md): ID token verification and provider profile adapters for the OIDC RP.
- [`passkeys`](passkeys.md): WebAuthn passkeys for User login and Owner elevation.
- [`password_reset`](password_reset.md): Self-service password reset (`docs/adr/notifications.md` decision 7, `docs/server/notifications.md#password-reset`).
- [`portal_gate`](portal_gate.md): The daemon's sign-in throttle as the portal routes see it.
- [`profile`](profile.md): Self-service profile (display name, email, avatar) for first-party users.
- [`recovery`](recovery.md): Recovery without a second factor (`docs/adr/notifications.md` decision 8, `docs/server/sign-in.md#recovery-without-a-second-factor`).
- [`recovery_codes`](recovery_codes.md): Second-factor recovery codes (`docs/adr/notifications.md` decision 8, `docs/server/sign-in.md#recovery-codes`).
- [`routes`](routes.md): The HTTP routes this crate serves, by who may call them.
- [`totp`](totp.md): TOTP authenticator-app MFA for local password login.
- [`unsubscribe`](unsubscribe.md): One-click unsubscribe (RFC 8058): the routes a patron notification's unsubscribe link points at.
- [`test_support`](test_support.md): Test support shared with the daemon's router tests (the `test-support` feature): the signed-in Phase 2 harness state the daemon puts its router over, and a mail notifier fixture. Never enabled by product builds.
