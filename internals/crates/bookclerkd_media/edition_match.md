# bookclerkd_media::edition_match

The `edition_match` job: matches held editions with the metadata
providers ([`bookclerk_discover::match_editions`](../bookclerk_discover/README.md#match_editions)), so an uploaded book
gets its Audible ASIN and missing details without a store scan, and a
library without a store account uses its providers at all.

A finished ingest batch queues a match of the editions it stored. A
store scan queues one of the whole library, and so does a sweep: once
after the daemon starts, when the node's providers change, and once a
day for the retries that came due.

A job runs a turn at a time and gives its place to other jobs between
turns, which also keeps the providers' request rate low.
