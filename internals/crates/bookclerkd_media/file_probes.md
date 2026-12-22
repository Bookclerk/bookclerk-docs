# bookclerkd_media::file_probes

The `file_probe` job: probe the audio files on one node's destinations
that were never probed.

An acquire or an upload probes each audio file it stores and keeps the
result on the file's `edition_files` row (media type, bitrate,
losslessness, source store, running time). Rows written before probes
were recorded, and rows whose probe failed (no confined media worker
while `media.isolation = "required"`, or a file the tag reader could not
parse), have no `probed_at`; comparing two copies of an edition treats
such a row as unknown quality. A row whose write never cleared its
unfinished mark (the update after the write failed, or the node stopped)
joins them a day after the write began.

Every other heartbeat (once a minute), at most once per `PROBE_INTERVAL`, checks whether a
destination deployed on this node has such a row and, when one does,
queues a `file_probe` job pinned to this node. The job walks those rows
in `(destination, storage_key)` pages, reads each file's tags through
its destination's ranged reads with the confined tag reader
([`bookclerk_media::MediaPool::read_tags`](../bookclerk_media/README.md#mediapoolread_tags)), and stores the probe and
the stream. Each file is read and written under the daemon's work lock,
which every acquire holds from recording a key until its file is
written, and the probe is stored only while the row still carries the
`written_at` the walk read, so a file replaced around the walk keeps no
probe of the old bytes. A probed row drops out of the walk, so a job that stops
part way (cancelled, or its node restarted) resumes where it left off
when the next one runs. A file that still cannot be probed is skipped
and tried again by the next job.

The same walk links the reading streams of files probed before each
stream named the expression it reads
(`LibraryStore::link_unlinked_streams`); a node queues it when such a
stream is left even if every file is probed.
