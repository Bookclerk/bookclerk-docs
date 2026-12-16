# bookclerkd_media::library_chapters

An edition's chapters: read the list it plays, and, for an
Administrator, read every claim, set or clear the chapters by hand, and
pin a claim (`docs/adr/edition-chapters.md`).

Anyone who may see the edition's work may read its chapters. Only the
operator, an Owner or an Administrator may read the claims or change
them, as with every other metadata edit. A change publishes
`edition_updated` with `fields: ["chapters"]` when the list the edition
plays changes.
