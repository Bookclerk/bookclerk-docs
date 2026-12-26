# bookclerkd_media::file_fingerprints

The `file_fingerprint` job: compute the acoustic fingerprint of the
audio files on one node's destinations that have none
(`docs/adr/audio-fingerprints.md`).

A fingerprint needs the whole file decoded, so nothing on the acquire
path waits for it. Every other heartbeat (once a minute) a node with
`media.fingerprints` on checks whether a destination deployed on it
holds a probed audio file with no current print and, when one does,
queues a `file_fingerprint` job pinned to this node, below every other
job's priority. The job walks those files in `(destination,
storage_key)` order. For each it opens the confined media worker's PCM
stream over the destination's ranged reads
([`bookclerk_media::MediaPool::open_pcm`](../bookclerk_media/README.md#mediapoolopen_pcm)), feeds the samples to
[`bookclerk_fingerprint::Recorder`](../bookclerk_fingerprint/README.md#recorder) and stores the print. No audio is
parsed in this process: without a worker the walk stops.

A node runs few jobs at a time, and a library's first walk may have
thousands of books to decode, so one job starts no further file once
it has worked for two minutes, and ends when the file it is reading is
done; the next beat queues the next slice, after whatever else was
waiting. A print is stored only while the file row
still carries the `written_at` the walk read, so a file replaced while
it was decoded keeps no print of the old bytes. Audio the worker cannot
decode is recorded as unreadable and not read again until the file is
rewritten; a file that could not be fetched, or whose read stalls or
takes more than half an hour, is left for a later walk. A cancelled job
stops within seconds, in the middle of a file too.
A slice that ends with files left remembers where it stopped, and the
next continues from there, so files that keep failing at the front of
the order cannot hold the rest back. When a whole pass over the files
gets nothing done (no worker, a destination offline), the node waits a
day before the next.
