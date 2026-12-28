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

## Structs

### ModelEmbedder

```rust
pub struct ModelEmbedder {
    /* private fields */
}
```

The model the library chose for text embeddings, run in its plugin.

#### ModelEmbedder::current

```rust
pub async fn current(router: &Arc<AiRouter>) -> Option<Self>
```

The model `@library/text-embeddings` names on this node now.

##### Arguments

* `router` - The node's model router.

##### Returns

The embedder, or `None` when no plugin deployed here serves a text
embedding model (none is installed yet, or the plugin is off).

#### ModelEmbedder::max_tokens

```rust
pub fn max_tokens(&self) -> Option<u32>
```

Most tokens of one text the model reads, when it lists a limit;
what follows them in a text takes no part in its vector.

Implements: `Embedder`
