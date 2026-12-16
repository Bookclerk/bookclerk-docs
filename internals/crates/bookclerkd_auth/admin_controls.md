# bookclerkd_auth::admin_controls

Administrator switch routes: an Owner or the operator reads and sets
what an Administrator may do, per Administrator and as the library's
default (see `docs/adr/owner-and-operator.md`).

The switches live in `bookclerk_library::control_plane`; each guarded
route checks its switch (`crate::auth::require_admin_control`).
