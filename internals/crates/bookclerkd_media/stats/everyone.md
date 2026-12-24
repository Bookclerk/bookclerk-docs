# bookclerkd_media::stats::everyone

`GET /api/stats/patrons`: the patrons' listening, as they show it to
each other.

Who is in it is decided here, on the server: nobody while the library's
`stats` switch is off or the caller hides their own listening, and never
a patron who hides theirs, in a total or by name. Where somebody is in a
book is a choice of its own (`places`), which the parts that need it
check too. Works outside the caller's scope are not named.
