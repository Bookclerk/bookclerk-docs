# bookclerkd_works::search_rerank

Store search results ordered with their meaning.

A store orders its results by its own relevance. When this node has the
library's embedding model, `GET /api/discover/search` also asks how
close each result on the page is to the query in meaning, and returns
the page in an order that blends the two (`blended_order`); the
searcher's taste decides between results the blend ranks equal. The page
is ordered before it is returned, so nothing moves after a client shows
it.

What was searched for comes first: the taste never passes a better
match of the query. A result's fit to the taste is the one its shelf
card and its radar show (`crate::taste_match::book_fits`): it is read
from the work's own vector, or the one stored for the text a candidate
is embedded from, measured against the searcher's stored profile. No
model is asked for it. A result with no such vector has no known fit
and keeps the store's order.

A result is embedded from its title, authors and series alone: a search
page carries little else, and short texts keep a page of new results
under a second on the default model. The vectors are never stored. A
store's catalog is not the library's, so they live in a bounded cache
in memory (`crate::work_vectors::WorkVectors::cached_hits`) and a
result seen again costs nothing.

The model gets a short time (`RERANK_BUDGET`) inside the search's own
budget. When it misses it, has no model here or fails, the page keeps
the store's order: a search never fails or waits long for this.

A model plugin runs its calls one after another, and a call a search
stopped waiting for still runs. So the model works for a search in a
task of its own that holds one of a few slots
(`crate::work_vectors::SEARCH_WORK_SLOTS`) until the model has
answered: what it made is kept for the next search of that page, and a
search that finds every slot taken asks the model for nothing. See
`docs/internals/discovery.md`, *Catalog search*.
