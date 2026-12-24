# bookclerkd_works::entity_pages

Series, author and narrator pages, and the Library's browse lists of
them.

A page reads stored data only: the works the library holds come from
the Library's own rows, the series' or person's other books from the
shared listing pool, and the store's description from `store_entities`.
When that text is missing or older than a week, opening the page
queues a catalog fill and says so; the page reads again when the job
ends (see `docs/internals/discovery.md`). A person's biography and
picture may also come from the metadata providers, looked up the same
way by a person lookup, and an Administrator may write the biography.

Patron scopes apply as everywhere: a scope that hides the series' or
person's name makes the page not found, held works outside the scope
are left out entirely, and store cards are kept only when the scope
admits them by their own metadata.
