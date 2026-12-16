# bookclerkd_media::uploads

Uploads: a patron adds books by sending files, folders or archives.

A client declares a batch with a manifest (`POST /api/uploads`), sends
each file's bytes in resumable `PATCH` requests, then commits the batch,
which queues an `ingest_batch` job on this node (`job`). The job
expands archives in the confined media worker, groups files into books,
resolves each book through an import listing the uploader holds, and
writes it to the library's storage. See `docs/server/uploads.md` and
`docs/adr/uploads-and-ingest.md`.

Who may upload is the `upload` member control (off unless an Owner
turns it on); how much is the `[uploads]` settings. Bytes wait under
`$BOOKCLERK_FILES_DIR/uploads/` (`staging`) and are pruned when a
batch idles, finishes or loses its row.
