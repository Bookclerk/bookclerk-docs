# bookclerkd_media::stats::taste

`GET /api/stats/taste`: the patrons whose taste is closest to the
caller's, and books others finished that fit it.

Whose taste and books are used follows the sharing of
`GET /api/stats/patrons` (`shown_to`). A taste is told as one percent
and at most one genre both have finished books of, so neither patron's
profile, stars or wishes are.
