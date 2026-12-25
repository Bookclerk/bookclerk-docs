# bookclerkd_media::playback

The built-in player's routes (`docs/adr/playback.md`): what a signed-in
person may play, their play sessions, the audio itself, their progress
and their bookmarks.

| Route | What it does |
|---|---|
| `GET /api/library/editions/{id}/playback` | Whether this node can play the edition for the caller, its tracks, and the caller's progress and bookmarks |
| `POST /api/playback/sessions` | Opens a play session: the tracks with their stream paths, and where to start |
| `POST /api/playback/sessions/{id}/sync` | Reports the position while playing |
| `POST /api/playback/sessions/{id}/close` | The last report; the session ends |
| `GET /api/playback/sessions/{id}/tracks/{n}` | One track's bytes, whole or by `Range` |
| `GET /api/playback/progress` | The caller's progress, most recent first (Continue listening) |
| `PUT`, `DELETE /api/playback/progress/{edition_id}` | Sets or forgets the caller's progress outright |
| `GET`, `POST /api/library/editions/{id}/bookmarks` | The caller's bookmarks in an edition |
| `PUT`, `DELETE /api/playback/bookmarks/{id}` | Changes or removes one |

What is up next and where the listener has been are
[`crate::up_next`](up_next.md)'s routes.

Everything here belongs to the signed-in library user: the operator
token has no user and is answered 403. An edition outside the caller's
patron scope reads as unknown (404), exactly as on the library's pages.

**One check.** Whether a person may play an edition, and which files
that means, is decided in one place
([`bookclerk_control_plane::plan_playback`](../bookclerk_control_plane/README.md#plan_playback), the rule a copy
grant uses). The manifest, a new session and every stream request run
it, so a right that ends stops the next request rather than waiting for
a session to close.

**Streams.** A track request must come from the session's own person,
on the node that opened the session, while the session is open and was
last reported within `STREAM_IDLE_SECS`; the edition's files must
still be the ones the session listed. Any of these failing is 409
`session_ended`: the player opens a new session, which then gives the
real answer. Bytes are streamed from the destination, never staged
here, by the same code a copy download uses
([`crate::node_api::copies::serve_file`](stored_files.md#serve_file)).

**Languages.** A copy whose files hold a stream per language (an MP4
kept with every audio track) plays one language at a time
([`crate::playback_languages`](playback_languages.md)): the manifest names the languages, a
session records the one it plays, and each of its tracks is served as
the single-stream view of that language's stream
([`crate::stream_views`](stream_views.md)). The listener's position records the
language it was measured in; a session in another language starts at
the same point of the same chapter, or at the start when the two
languages' chapters cannot be matched.

The session cookie is the credential on every route, the stream route
included, so an `<audio>` element on the app's own origin plays with no
token in a URL.
