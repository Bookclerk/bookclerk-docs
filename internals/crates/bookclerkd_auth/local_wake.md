# bookclerkd_auth::local_wake

The local wake route: how a `bookclerk` CLI command on this machine
tells the daemon that it committed work the daemon's workers wait for.

The daemon's background workers wait on
[`bookclerk_library::commit_signal`](../bookclerk_library_schema/commit_signal.md) watches, which only this process's
own commits move. A job the CLI queues from its own process would
otherwise wait for the workers' backstop (about a minute). After a
write, the CLI sends the topics its commits signalled
([`bookclerk_library::commit_signal::take_local_commits`](../bookclerk_library_schema/commit_signal.md#take_local_commits)) to
`POST /api/local/wake`, and the handler signals them here as if the
daemon had committed the rows itself.

A wake is a hint, never a message: it carries no row, the woken worker
re-reads the database, and a lost wake only delays work until the next
backstop pass. The jobs and events in the database stay the source of
truth.

The route takes the operator token as a Bearer header (never a
session cookie, which a browser could send) and only a direct
loopback connection, like the tray hand-off. Wrong tokens count toward
the sign-in throttle. The body is read with the JSON extractor as a
[`WakeRequest`](../bookclerk_library_schema/commit_signal.md#wakerequest), the type the `local_wake_request` fuzz target drives
through [`commit_signal::parse_wake_request`](../bookclerk_library_schema/commit_signal.md#parse_wake_request).
