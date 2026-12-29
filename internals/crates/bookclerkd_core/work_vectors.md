# bookclerkd_core::work_vectors

This node's in-memory index of the library's work vectors.

The durable copy of every vector is the `embeddings` table. A node
that answers "which works are nearest to this vector" keeps the work
vectors of the space that serves the library
([`bookclerk_discover::serving_space`](../bookclerk_discover/README.md#serving_space)) in one flat matrix and scans
all of it: an exact scan of 10,000 vectors takes a few milliseconds, so
there is no approximate index and no engine-specific vector type.

A search by meaning also reads the vectors of what is said in the
works' recordings; nothing else here does.

The matrix is rebuilt from the table when the space's row count or its
newest write changed, or a transcript came or went
(`WorkVectors::current` looks at most every
`REVALIDATE_EVERY`, and less often where a rebuild is slow; the `discover_embed` job of this node asks for a
look at once when it ends). The Library's search and "more like this" in
`crate::library_works` read it. See `docs/internals/discovery.md`,
*Searching by meaning*, and `docs/internals/library-search.md`.
