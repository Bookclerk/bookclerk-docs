# bookclerkd_works::work_tags

Library tags on a work: `GET`/`PUT /api/library/works/{id}/tags`.

Library tags are labels everyone sees, set by an Administrator (or read
from a sidecar file), which the Library filters by and a patron scope
can include or exclude (`docs/adr/patron-scopes.md`). Because a tag can
decide what a scoped patron sees, setting them falls under the "Set
patron limits" Administrator switch.
