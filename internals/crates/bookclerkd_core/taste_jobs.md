# bookclerkd_core::taste_jobs

What Discover's event consumer already queued for the whole library, so
a burst of changes (a scan adds a holding per book) costs one read per
change instead of queueing the same jobs again for each.

## Structs

### TasteJobs

```rust
pub struct TasteJobs {
    /* private fields */
}
```

The jobs one node last found waiting for a change the whole library
reads, and the holdings added while they waited.

A job that has not started will read every change made before it does.
So while every kept job is still pending, another such change needs no
job of its own. The database says whether they are: this only remembers
which to ask about.

#### TasteJobs::keep

```rust
pub fn keep(&self, jobs: Vec<String>)
```

Remembers `jobs` as the ones that cover the next change; an empty
list makes the next change queue its jobs again.

#### TasteJobs::kept

```rust
pub fn kept(&self) -> Vec<String>
```

The jobs kept last ([`Self::keep`](#tastejobskeep)).

#### TasteJobs::hold

```rust
pub fn hold(&self, listing_id: String)
```

Notes that `listing_id` is held now, for the next [`Self::take_held`](#tastejobstake_held).

#### TasteJobs::take_held

```rust
pub fn take_held(&self) -> Vec<String>
```

Takes the listings noted since the last call.

Implements: `Debug`, `Default`
