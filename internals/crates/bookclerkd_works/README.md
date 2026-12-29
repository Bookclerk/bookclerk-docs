# bookclerkd_works

`bookclerkd-works`: the library's works, Discover and taste.

What belongs here: library pages and works, entity pages, follows,
collections and tags, the library's search index and meaning search,
edition lookup, wish intake and catalog fill, Discover's jobs and
events, the taste radar, My Taste, embeddings and search reranking.
It registers its own routes (`routes::route_groups`); the daemon
composes them into its router.

It may depend on `bookclerkd-core` and `bookclerkd-auth` (the daemon
crates before it in the order `docs/internals/architecture.md` gives
under *Daemon crates*), never on a crate after it.

## Modules

- [`book_pages`](book_pages.md): What a book's own page reads when the library does not hold the book: its store card, by work or by a store's product id, and how each store and book site rates it.
- [`catalog_fill`](catalog_fill.md): Catalog fill: list the series and people of the books the library holds or wishes for, through each storefront that lists them, so their pages show every book the stores sell and the stores' own text.
- [`collections`](collections.md): The library's collections: `GET`/`PUT /api/library/collections`.
- [`discover_events`](discover_events.md): Discover's host consumer of taste events.
- [`discover_jobs`](discover_jobs.md): Discover's two queued jobs and how they are admitted.
- [`edition_lookup`](edition_lookup.md): The `edition_lookup` job: places the ISBNs of store feed entries under their works through the metadata providers, a batch at a time (see `docs/adr/storefront-feeds.md`).
- [`embedding`](embedding.md): Text vectors on this node: the embedder Discover uses, and the job that embeds the library after a model lands or changes.
- [`entity_pages`](entity_pages.md): Series, author and narrator pages, and the Library's browse lists of them.
- [`follows`](follows.md): Follows: the routes that follow a series, author or narrator, a series' "keep wishing", and the `follow_check` job that notifies about new titles and keeps those wishes current.
- [`free_titles`](free_titles.md): Adding a free title to the library: `POST /api/store-books/take` adds a book from an open store, one whose titles cost nothing and need no sign-in (`catalog.openTitles`), and starts its download.
- [`library_index`](library_index.md): The library's page index (`library_work_rows`), kept current by library events.
- [`library_meaning`](library_meaning.md): The library by meaning: the half of `GET /api/library/works?q=…` that finds works whose description is about the query (`about`), `GET /api/library/works/{id}/similar` lists the works most like one, and `GET /api/library/works/meaning` says whether each is ready.
- [`library_overrides`](library_overrides.md): An Administrator's resolution decisions: pin a store listing to the edition it sells, remove a pin, page the conflicts the resolver left, and split a wrongly merged work (`docs/adr/library-data-model.md`).
- [`library_works`](library_works.md): The library's works: `GET /api/library/works` pages the page index (`library_work_rows`), `GET /api/library/works/{id}` reads one work with its editions, store listings, holdings and the caller's own state, `PUT /api/library/works/{id}/state` changes the caller's own finished flag, ratings and tags, `GET /api/library/works/facets/{facet}` lists the values a page can be filtered by, and `GET /api/library/editions/{id}/cover` serves the cover an acquire wrote beside an edition's file.
- [`my_taste`](my_taste.md): My Taste: a patron's own view of their taste profile, and what they say about it.
- [`new_books`](new_books.md): Notices that new books arrived: `library_new_books` for shared channels and `new_books` for patrons' own addresses (`docs/server/notifications.md`).
- [`passage_lookup`](passage_lookup.md): The `passage_lookup` job: reads works' plot summaries from the metadata providers' `MetadataProvider.passages` and embeds them into the works' narrative vectors, a batch at a time (see `docs/adr/storefront-feeds.md`, *Plot summaries*).
- [`person_lookup`](person_lookup.md): The `person_lookup` job: reads the biographies and pictures of authors and narrators from the metadata providers' `MetadataProvider.person`, a batch at a time (see `docs/internals/discovery.md`, *Biographies and pictures*).
- [`routes`](routes.md): The HTTP routes this crate serves, by who may call them.
- [`search_index`](search_index.md): This node's full-text works search index, kept current by library events.
- [`search_rerank`](search_rerank.md): Store search results ordered with their meaning.
- [`similar_entities`](similar_entities.md): What a series, author or narrator is known for, and the ones most like it: `GET /api/series/{id}/similar` and `GET /api/contributors/{id}/similar`.
- [`taste_match`](taste_match.md): The taste match: how well each book of a list goes with the caller's taste, as one percent.
- [`taste_radar`](taste_radar.md): The taste radar of one book: `POST /api/discover/taste/radar` says how close a book lands to each part of the caller's taste.
- [`wish_intake`](wish_intake.md): Batched wish intake: `POST /api/wishlist` saves the wish at once with the text and identifiers its card already carries, and the `intake_drain` job asks the stores about it later, together with every other wish made meanwhile.
- [`wished_works`](wished_works.md): The wished books the library now holds, as the Wishlist shows them.
- [`work_copies`](work_copies.md): The stored copies of a work: `GET /api/library/works/{id}/copies`.
- [`work_tags`](work_tags.md): Library tags on a work: `GET`/`PUT /api/library/works/{id}/tags`.
- [`test_support`](test_support.md): Test support shared with the daemon's router tests (the `test-support` feature): pause points the tests use to interleave a request with a write. Never enabled by product builds.
