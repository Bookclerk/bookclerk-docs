# bookclerkd_works::collections

The library's collections: `GET`/`PUT /api/library/collections`.

A collection is a named part of the library, defined by storage key
prefixes, which the Library filters by and a patron scope can include
or exclude (`docs/adr/patron-scopes.md`). Because collections decide
what a scoped patron sees, changing them falls under the "Set patron
limits" Administrator switch. A change rebuilds the page index.
