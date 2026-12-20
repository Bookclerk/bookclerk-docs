# bookclerkd_media::library_evidence

What a book's own files said against what the library expected, and the
review flag a mismatch raises (`docs/adr/audio-streams.md`,
decision 5).

An acquire checks the files a store delivered, and an upload checks the
files a patron sent: their running time, chapters, stream languages and
embedded cover. A mismatch never fails either; it flags the edition
until an Administrator marks it reviewed. These routes are for the
operator, an Owner or an Administrator, like the chapter claims.
