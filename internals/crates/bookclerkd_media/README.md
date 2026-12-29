# bookclerkd_media

`bookclerkd-media`: the daemon's playback, samples and uploads.

What belongs here: the player and playback, book sample routes, uploads
and intake, chapter alignment, file probes and library chapters, and
the node's output destinations and the streaming of a stored file that
they and the node routes read through. It registers its own
routes (`routes::route_groups`); the daemon composes them into its router.

It may depend on `bookclerkd-core`, `bookclerkd-auth` and
`bookclerkd-works` (the daemon crates before it in the order
`docs/internals/architecture.md` gives under *Daemon crates*), never on
a crate after it. Codecs run only in the confined media worker
(`bookclerk-media`); nothing here decodes audio in-process.

## Modules

- [`chapter_align`](chapter_align.md): The `chapter_align` job: align a metadata provider's chapter layout to one edition's stored copy (`docs/adr/edition-chapters.md`, decision 3).
- [`destinations`](destinations.md): The output destinations deployed on this node, which playback, samples, uploads and the node routes read and write the library's files through.
- [`edition_match`](edition_match.md): The `edition_match` job: matches held editions with the metadata providers (`bookclerk_discover::match_editions`), so an uploaded book gets its Audible ASIN and missing details without a store scan, and a library without a store account uses its providers at all.
- [`file_fingerprints`](file_fingerprints.md): The `file_fingerprint` job: compute the acoustic fingerprint of the audio files on one node's destinations that have none (`docs/adr/audio-fingerprints.md`).
- [`file_probes`](file_probes.md): The `file_probe` job: probe the audio files on one node's destinations that were never probed.
- [`intake`](intake.md): The drop folder runner (`docs/server/drop-folders.md`).
- [`library_chapters`](library_chapters.md): An edition's chapters: read the list it plays, and, for an Administrator, read every claim, set or clear the chapters by hand, and pin a claim (`docs/adr/edition-chapters.md`).
- [`library_evidence`](library_evidence.md): What a book's own files said against what the library expected, and the review flag a mismatch raises (`docs/adr/audio-streams.md`, decision 5).
- [`library_transcripts`](library_transcripts.md): An edition's transcript: what the library has, and asking for one (`docs/adr/transcripts.md`).
- [`patron_places`](patron_places.md): How far the other patrons are in the book that plays, so the player can show at a glance what is safe to talk about (`docs/server/playback.md`).
- [`playback`](playback.md): The built-in player's routes (`docs/adr/playback.md`): what a signed-in person may play, their play sessions, the audio itself, their progress and their bookmarks.
- [`playback_languages`](playback_languages.md): The languages one stored copy of an edition plays, and which stream of each file plays each (`docs/adr/audio-streams.md`, decision 5).
- [`player`](player.md): The player API at `/player` (`docs/adr/player-api.md`): the routes audiobook player apps written for an Audiobookshelf server call, served by the host from its playback core and library store.
- [`routes`](routes.md): The HTTP routes this crate serves, by who may call them.
- [`samples`](samples.md): Book samples: a few minutes of a book to hear from its details, which never count as listening (`docs/adr/book-samples.md`).
- [`stats`](stats/README.md): Listening and library stats: what the Stats page shows.
- [`stored_files`](stored_files.md): Streaming a stored file to a reader: the answer of a copy download (`node_api::copies`) and of a play session's track (`playback`).
- [`stream_views`](stream_views.md): Single-stream views of stored MP4s: one language of a file that holds several, served to a player as a file of its own (`docs/adr/audio-streams.md`, decision 5).
- [`transcribe`](transcribe.md): The `transcribe` job: write down what is said in the books on one node's destinations (`docs/adr/transcripts.md`).
- [`up_next`](up_next.md): What the player's lists read beside the book itself: the books the caller put up next, and the places they have been in an edition (`docs/server/playback.md`).
- [`uploads`](uploads.md): Uploads: a patron adds books by sending files, folders or archives.
