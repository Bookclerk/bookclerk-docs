# bookclerkd_works::free_titles

Adding a free title to the library: `POST /api/store-books/take` adds a
book from an open store, one whose titles cost nothing and need no
sign-in (`catalog.openTitles`), and starts its download.

An open store has no library of its own to scan, so the book enters
this one from the store's catalog record: the host reads the record
again (nothing the caller sends but the product id is trusted), records
the title as held for free through the patron's account at the store
(`control_plane::open_store_account`) and queues the same acquire any
other held title gets.
