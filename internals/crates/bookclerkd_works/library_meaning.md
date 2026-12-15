# bookclerkd_works::library_meaning

The library by meaning: `GET /api/library/works?q=…&search=meaning`
finds works whose description is about the query,
`GET /api/library/works/{id}/similar` lists the works most like one,
and `GET /api/library/works/meaning` says whether each is ready.

Both read this node's index of work vectors
([`crate::work_vectors`](../bookclerkd_core/work_vectors.md)) in the space that serves the library. A
search also needs the library's embedding model on this node, to turn
the query into a vector of that space; "more like this" compares two
stored vectors and needs no model here. Neither is offered on the hash
stand-in, whose vectors carry no meaning. The daemon loads no model:
with no model plugin the routes say so, and the search by words is
unchanged. See `docs/internals/discovery.md`, *Searching by meaning*.
