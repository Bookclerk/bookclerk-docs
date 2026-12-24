# bookclerkd_works::book_pages

What a book's own page reads when the library does not hold the book:
its store card, by work or by a store's product id, and how each store
and book site rates it.

A held book's page reads `GET /api/library/works/{id}` like the Library
does. Patron scopes apply as everywhere: a book outside the caller's
scope is not found, exactly as an unknown one.
