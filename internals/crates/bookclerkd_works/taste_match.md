# bookclerkd_works::taste_match

The taste match: how well each book of a list goes with the caller's
taste, as one percent.

The number is the fit shelves are ranked by
([`bookclerk_discover::BookFit::aggregate`](../bookclerk_discover/README.md#bookfit)) on the scale of
[`bookclerk_discover::match_percent`](../bookclerk_discover/README.md#match_percent). A book has one fit wherever it is
listed: a work with a vector in this node's index is measured by that
vector, without its own share when it is part of the taste
(`KeptProfile::work_fit`); any other book by the vector of the text a
shelf candidate is embedded from (`listing_text`). Lists never ask a
model: a book whose text was not embedded yet has no known match, and
the list carries none for it. `POST /api/discover/taste/matches` is what
a client asks for those; it, and a store search ordered or filtered by
the match, embed what is missing within a short time
(`embed_unknown`).

No match is known without a stored taste of the space the library is
read in. The caller's scope is checked as the radar checks it, on every
read: a taste holding a work they may no longer see measures nothing,
and a listed book whose work they may not see is measured by its text
(`books_in_scope`).
See `docs/internals/discovery.md`, *The taste match*.
