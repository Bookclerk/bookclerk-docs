# bookclerkd_media::samples

Book samples: a few minutes of a book to hear from its details, which
never count as listening (`docs/adr/book-samples.md`).

| Route | What it does |
|---|---|
| `GET /api/library/editions/{id}/sample?format=` | A sample cut from an edition this node holds |
| `POST /api/discover/title-sample` | Which sample a title's details can play (the held edition's path when this node can cut one, else a storefront's, else none) and the formats it is offered in |
| `GET /api/samples/{token}?format=` | That storefront sample's audio |

- **Never listening.** No route here opens a play session, writes
  progress, or publishes an event, so a sample moves no position, marks
  nothing finished and feeds nothing Discover learns taste from. A copy
  in several languages is sampled in the language the listener's
  position is in; nothing else of it is read.
- **The player's format.** Both kinds of sample are cut and encoded by
  the media worker ([`bookclerk_media::MediaPool::stream_sample`](../bookclerk_media/README.md#mediapoolstream_sample)),
  jailed to no path and no network, in the format the request's
  `format` names ([`bookclerk_media::SampleCodec`]: Opus, AAC or MP3,
  MP3 when none is named). The title-sample route lists them in the
  order to prefer, each with the `Content-Type` a player tests with
  `canPlayType`, as an image offers sources. Opus and AAC come in MP4
  with the index in front: a browser reads the end of an Ogg or ADTS
  file before it plays any of it, and the end of a sample being cut
  arrives last. A sample keeps the source's
  channels (up to stereo) and about its bit rate. The bytes served are
  never the stored file's or the store's own bytes.
- **Own samples.** An edition's sample starts at its second chapter when
  its first is shorter than `OPENING_MAX_MS` (opening credits, a
  store's announcement), else at its start, and runs
  `SAMPLE_LENGTH_MS`. Anyone who may see the edition may hear it, as
  with streaming; the worker reads the file from the destination one
  block at a time. A file with a stream per language is cut from the
  stream a player opens it in, through its single-stream view
  ([`crate::stream_views`](stream_views.md)).
- **Store samples.** A storefront declares a sample on its catalog
  record (`CatalogHit.sampleUrl`). The title-sample route asks the
  stores that list a title, signs the URL into a same-origin path with
  this node's own key (as cover paths are signed), and only a path this
  node issued is fetched. The first `mediaDownload` plugin downloads it with
  `media = audio` (public `https` hosts only, at most
  [`bookclerk_plugin_abi::MAX_AUDIO_BYTES`](../bookclerk_plugin_abi/README.md#max_audio_bytes)); the host makes no request
  of its own. The plugin streams the body into the host, and the worker
  reads it as it arrives (`Downloading`), so the cut starts before the
  download ends. A store sample is cut to at most
  [`bookclerk_media::pcm_wire::MAX_SAMPLE_MS`](../bookclerk_media/pcm_wire.md#max_sample_ms).
- **Streaming.** A sample not yet kept is answered as the worker
  encodes it ([`bookclerk_media::MediaPool::stream_sample`](../bookclerk_media/README.md#mediapoolstream_sample)): the
  response starts with the first encoded bytes, so a player starts
  within a second instead of waiting for the whole cut. The cut runs to
  its end and is kept even when the listener leaves early.
- **Size up front.** When the source states its duration, the sample's
  size is known before it is encoded ([`bookclerk_media::SampleLayout`]:
  a constant bit rate whose frames all have one length, and an exact
  frame count). A live answer then carries `Content-Length` and takes
  `Range`; requests for the same sample meanwhile share the cut, and a
  range is answered as soon as its bytes are encoded.
- **Cache.** Encoded samples are kept in `cache/samples/`, named by a
  digest of what they were cut from (for an edition, the files the
  playback plan lists) and their format, so a changed file gets a new
  sample. The least
  recently served are removed once the folder passes
  `CACHE_BUDGET_BYTES`.

## Re-exports

- [`bookclerkd_core::samples::*`](../bookclerkd_core/samples.md)
