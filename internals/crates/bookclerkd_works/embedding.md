# bookclerkd_works::embedding

Text vectors on this node: the embedder Discover uses, and the job that
embeds the library after a model lands or changes.

The daemon loads no model. `ModelEmbedder` runs the model the library
chose for text embeddings in its plugin, through the node's model
router, and the hash stand-in takes its place while no plugin serves
one here (`node_embedder`).

Vectors of two models, or of two revisions of one, are never compared.
A ranking reads the space [`bookclerk_discover::serving_space`](../bookclerk_discover/README.md#serving_space) picks,
so the vectors a library had keep serving while a `discover_embed` job
(`run_discover_embed`) embeds every work with the new model; when it
is done, every subject's feed is ranked again. See
`docs/internals/discovery.md`, *Embeddings*.
