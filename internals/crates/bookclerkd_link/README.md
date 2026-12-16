# bookclerkd_link

`bookclerkd-link`: the daemon's links between libraries.

What belongs here: library links (joining, consent, the catalog and
person syncs, interlibrary requests, the window mode, the copies a
branch takes from its libraries), clerk links, and branch and download
requests. It registers its own routes (`routes::route_groups`); the
daemon composes them into its router, and the tests that drive that
router stay there (its `router` test target).

It may depend on `bookclerkd-core`, `bookclerkd-auth`, `bookclerkd-works`,
`bookclerkd-media` and `bookclerkd-node` (the daemon crates before it in
the order `docs/internals/architecture.md` gives under *Daemon crates*),
never on a crate after it.

## Modules

- [`branch_requests`](branch_requests.md): Interlibrary requests on this library: `POST /api/branch-requests` asks a branch for a book it listed (`control_plane::branch_requests`).
- [`clerk_link`](clerk_link/README.md): On a clerk: the libraries this install holds a library card for, and the books it reads from them for its person.
- [`download_requests`](download_requests.md): Download requests on this library: `POST /api/download-requests` asks the library to download a book it holds on one of its own store accounts but has no copy of yet (`control_plane::plan_download_request`).
- [`library_link`](library_link/README.md): This daemon as a branch node of libraries (H-4 design, steps 7-8).
- [`routes`](routes.md): The HTTP routes this crate serves, by who may call them.
- [`test_support`](test_support.md): Test support shared with the daemon's router tests (the `test-support` feature): the pause point and switch that `library_link::join` reads in a test build. Never enabled by product builds.
