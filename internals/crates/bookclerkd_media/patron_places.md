# bookclerkd_media::patron_places

How far the other patrons are in the book that plays, so the player can
show at a glance what is safe to talk about (`docs/server/playback.md`).

Everything a patron may not see is left out here, on the server: with
the library-wide switch off nobody is answered to anybody, a patron who
hides their place is in nobody's answer and gets nobody in theirs, and
an edition outside the caller's scope reads as unknown. An answer holds
chapter numbers only, since a chapter's name can give the story away.

Every place is put on the timeline of the edition the caller plays. A
place in another edition is matched by chapter, which needs two
recordings that tell the same book (`Telling::tells_the_same_chapters`)
and cut it into as many chapters; without that the patron is listed with
no place.
