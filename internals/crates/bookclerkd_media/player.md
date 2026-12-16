# bookclerkd_media::player

The player API at `/player` (`docs/adr/player-api.md`): the routes
audiobook player apps written for an Audiobookshelf server call, served
by the host from its playback core and library store.

The wire half (every parser, response shape and the socket framing)
lives in `bookclerk_player_api`, sans-IO, so the fuzz targets drive the
same code; this module is the I/O half: who is calling, what they may
see and play, and the answers.

**Who.** An app signs in with a player password
(`sign_in::post_login`) or through the library's own sign-in page
(`sign_in::get_openid`) and gets a **player card**: an access token
that lives an hour and a refresh token that lives thirty days, each use
starting the thirty days again (`bookclerk_library::PlayerCard`). The
card shows in the patron's session list and can be revoked there. The
account password is never accepted here.

**Admission.** Routes past sign-in sit behind [`admit_player_card`]:
it drops any cookie and `Authorization` value, reads the card's access
token from `Authorization: Bearer` or `?token=` (apps put it in audio
URLs), resolves it to an active patron, and hands the handler a
`Patron` with the patron's scope. A browser session never reaches a
`/player` route, and a card never reaches any other route.

**What.** A library is the whole library the patron may see; an item
is an audio edition the library acquired, listed through the patron's
scope exactly as the library's own pages are; streams go through the
playback core's one check
([`bookclerk_library::control_plane::plan_playback`](../bookclerk_library/control_plane.md#plan_playback)) on every request,
with the Download control covering streaming.

Errors are short plain-text bodies with the status apps check, as the
apps expect.
