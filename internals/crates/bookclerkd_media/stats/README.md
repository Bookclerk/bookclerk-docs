# bookclerkd_media::stats

Listening and library stats: what the Stats page shows.

- `GET /api/stats/me`: the caller's own listening ([`me`](me.md));
- `GET /api/stats/patrons`: the patrons' listening, as they show it to
  each other ([`everyone`](everyone.md));
- `GET /api/stats/taste`: the patrons whose taste is closest to the
  caller's, and books others finished that fit it ([`taste`](taste.md));
- `GET /api/stats/library`: what the library holds ([`shelves`](shelves.md));
- `PATCH /api/stats/settings` and `PUT /api/stats/goal`: the caller's
  goal and zone, and the library's shared goal ([`settings`](settings.md)).

Every total is added up from the quarter hours the library keeps of all
listening (`listening_slots`), so none is cut off, and days start at
midnight in the reader's own zone. An answer carries the works it names
once, in `works`, and only those inside the reader's patron scope: time
heard in a book they may no longer see still counts, but the book, its
people and its genres are not named. See `docs/server/stats.md`.

## Modules

- [`everyone`](everyone.md): `GET /api/stats/patrons`: the patrons' listening, as they show it to each other.
- [`me`](me.md): `GET /api/stats/me`: a patron's own listening.
- [`readers`](readers.md): What patrons played and liked of the shelves, for the Library's stats.
- [`settings`](settings.md): What a patron sets for their stats, and the library's shared goal.
- [`shelves`](shelves.md): `GET /api/stats/library`: what the library holds.
- [`taste`](taste.md): `GET /api/stats/taste`: the patrons whose taste is closest to the caller's, and books others finished that fit it.
