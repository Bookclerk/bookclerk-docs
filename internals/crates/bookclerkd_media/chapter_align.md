# bookclerkd_media::chapter_align

The `chapter_align` job: align a metadata provider's chapter layout to
one edition's stored copy (`docs/adr/edition-chapters.md`, decision 3).

An upload with an ASIN queues one once its files are stored, and an
Administrator queues one from the edition's chapters
(`POST /api/library/editions/{id}/chapters/realign`). The job asks the
providers for the edition's layout by its ASIN, reads the copy's audio
from the first of this node's destinations that holds every file with a
known running time, aligns the layout to it
([`bookclerk_acquire::realign_copy`](../bookclerk_acquire/README.md#realign_copy)) and records the provider and
processed claims; the resolver decides what the edition plays.
