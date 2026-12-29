# bookclerkd_media::transcribe

The `transcribe` job: write down what is said in the books on one
node's destinations (`docs/adr/transcripts.md`).

Transcribing costs far more than anything else done to a stored file,
so nothing on the acquire path waits for it and it is the first thing
to give way. Every other heartbeat (once a minute) a node whose
`media.transcripts` is not `off`, on which a plugin serves the
library's speech-to-text model, checks whether a destination deployed
on it holds a book with no transcript and, when one does and the node
has little else to do, queues a `transcribe` job pinned to this node,
below every other job's priority.

The job takes one copy of an edition at a time. It plans what to
listen to over the copy's whole running time
([`bookclerk_transcript::plan::copy_spans`](../bookclerk_transcript/plan.md#copy_spans)): sixteen two-minute
windows by default, all of it for an edition someone asked a full
transcript of. It opens the confined media worker's PCM stream at each
span ([`bookclerk_media::MediaPool::open_pcm`](../bookclerk_media/README.md#mediapoolopen_pcm)), brings the audio to
16 kHz mono, cuts it at pauses and runs each stretch through the model
with the edition's names as hints. A stretch whose text looks wrong is
run again in shorter pieces without hints. No audio is parsed in this
process, and the model plugin is handed samples, never a file.

Each audio file's text is stored beside it as a transcript file
([`bookclerk_transcript::file`](../bookclerk_transcript/file.md)) and the copy's rows are recorded
together, so a transcript a reader finds is whole. A queued walk
starts no further book once it has worked for two minutes, and, with
`media.transcripts = "idle"`, stops as soon as the node's processors
are busy with something else; what it heard so far is kept in a file
under the cache folder, and the next slice continues from there. A
job an operator started for one edition runs to its end whatever else
the node is doing.

On a node that serves the library's text-embedding model the job also
makes the vectors of what a transcript says
(`crate::transcript_vectors`): of each transcript as it is stored,
and, as the last part of a walk, of every transcript that has none in
that model's space. A node with that model and no speech model does
only this.

It also counts the words of each transcript into the library's
database for the search index (`crate::transcript_words`), as it is
stored and, in a walk, of every transcript that has none there. That
needs no model, so a node with neither does it for the transcripts it
holds.

## Constants

### TRANSCRIPT_SUFFIX

```rust
pub const TRANSCRIPT_SUFFIX: &str = ".transcript.jsonl";
```

What a transcript file's key adds to its audio file's.
