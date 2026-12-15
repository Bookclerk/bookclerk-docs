# bookclerkd_works::passage_lookup

The `passage_lookup` job: reads works' plot summaries from the metadata
providers' `MetadataProvider.passages` and embeds them into the works'
narrative vectors, a batch at a time (see `docs/adr/storefront-feeds.md`,
*Plot summaries*).

The summaries are embedded with the model this node serves for text
embeddings, so the job is pinned to the node that admitted it, and only
a node with such a model admits one. A scheduler sweep admits it while
any work is due; after a job that changed a narrative vector, the
node's `discover_embed` folds the summaries into the works' vectors.
