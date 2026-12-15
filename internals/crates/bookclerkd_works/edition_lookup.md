# bookclerkd_works::edition_lookup

The `edition_lookup` job: places the ISBNs of store feed entries under
their works through the metadata providers, a batch at a time (see
`docs/adr/storefront-feeds.md`).

Discover queues an entry's ISBN when it reads a feed; a scheduler sweep
admits this job while any is due. One job serves the library.
