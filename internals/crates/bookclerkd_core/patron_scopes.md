# bookclerkd_core::patron_scopes

Patron scope routes: an Administrator reads and sets which part of the
library a patron sees and what they may do in it (the member controls),
per patron and as the library's default (see
`docs/adr/patron-scopes.md`).

The scope and the controls live in `bookclerk_library::control_plane`;
the library pages apply the scope (see `library_works`), and each
guarded route checks its control.
