# bookclerkd_works::catalog_fill

Catalog fill: list the series and people of the books the library holds
or wishes for, through each storefront that lists them, so their pages
show every book the stores sell and the stores' own text.

A held or wished book makes a `store_entities` row for each store id of
its series and people (`want_works`): when a holding is added or a
wish opens (through Discover's event consumer, `on_event`), and in a
weekly pass over the whole library (`spawn_fill_loop`), which also
lists every followed series and person again. Each storefront
instance has one `catalog_fill` job at a time, its slow lane
(`enqueue_catalog_fill`): the job lists the store's due ids one after
another, pools every book, records what the store said, and keeps the
store within `discovery.catalog_fill_daily_calls` listing calls a day.
The held and wished listings themselves are due too, at stores that
answer related lists: one call reads a listing's related titles.
See `docs/internals/discovery.md`, *Catalog fill*.
