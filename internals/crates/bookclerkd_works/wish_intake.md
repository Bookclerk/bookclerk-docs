# bookclerkd_works::wish_intake

Batched wish intake: `POST /api/wishlist` saves the wish at once with
the text and identifiers its card already carries, and the
`intake_drain` job asks the stores about it later, together with every
other wish made meanwhile.

The route reads only the shared listing pool, so it answers as fast as
a database write. Each accepted wish appends one `catalog_intake` item
and admits the library's one `intake_drain` job, claimable two seconds
later, so a burst of wishes folds into one job. The job looks up each
wish's store editions and prices, pools what the stores answered,
points the wish at the work the pool placed it on, writes its store
rows and announces it. A wish that joins an entry of the request queue
names it, and takes that entry's work and edition instead. See
`docs/internals/discovery.md`, *Batched intake*.
