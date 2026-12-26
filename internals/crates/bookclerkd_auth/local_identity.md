# bookclerkd_auth::local_identity

The identity route: how a program on this computer checks that the
daemon on a loopback port is its own library's.

The CLI sends the operator token to a loopback port, where any program
could be listening while the daemon is not. So it asks here first, with
a fresh random challenge and without the token, and only a daemon with
the same library key gives the right answer. The proof and what it
covers are [`bookclerk_library::local_identity`](../bookclerk_secrets/local_identity.md).
