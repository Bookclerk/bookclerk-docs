# bookclerkd_works::library_works

The library's works: `GET /api/library/works` pages the page index
(`library_work_rows`), `GET /api/library/works/{id}` reads one work
with its editions, store listings, holdings and the caller's own state,
`PUT /api/library/works/{id}/state` changes the caller's own finished
flag, ratings and tags, `GET /api/library/works/facets/{facet}` lists
the values a page can be filtered by, and `GET /api/library/editions/{id}/cover` serves the cover
an acquire wrote beside an edition's file.

Pages use a keyset cursor, so a page costs the same at any depth and a
row added or removed between two requests never shifts the next page.
The index is filled by the `host:library-index` consumer and the
`library_index_rebuild` job ([`crate::library_index`](library_index.md)).

With `q`, the node's works search index
([`bookclerk_search::WorkSearchIndex`](../bookclerk_search/README.md#worksearchindex)) matches works best first, and the
page index supplies their rows and applies the filters; the cursor is
then a position in the matches, valid only for the same query and
filters. Relevance is computed again for each page, so unlike the
keyset pages a search page can repeat or skip a work when the index
changes between two requests.
