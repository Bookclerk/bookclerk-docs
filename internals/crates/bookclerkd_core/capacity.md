# bookclerkd_core::capacity

Capacity shares: how a branch of several libraries splits its machine
between its own work and each library it joined.

The machine's job slots come from this node's own heartbeat
([`machine_slots`](#machine_slots)): its CPU and memory budget (`node.runtime`) over
what one guest is assumed to need, and none while the operator drained
the node. The branch's own work comes first: every job its own workers
run takes a slot ([`CapacityShares::own_job`](#capacitysharesown_job)). The slots left are
dealt out one at a time, in library id order, to each active link that
is still under its operator-set cap ([`split_slots`](#split_slots)), so links get
equal shares and a capped link's unused slots go to the others.

Each link's client gets its share as a [`watch::Receiver`]: its claim
loop holds no more jobs than that (a smaller share cancels nothing, it
only stops claims until enough jobs finish), and its heartbeat reports
the library only that part of the machine's CPU and memory
([`ShareSampler`](#sharesampler)), so the library's scheduler never counts on the
whole machine.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CapacityShares`](#capacityshares) | struct | How this daemon splits the machine between its own work and each library it is a branch of. One per daemon (`crate::api::AppState::capacity`). |
| [`OwnJob`](#ownjob) | struct | Holds one slot for a job the branch's own workers run; dropping it gives the slot back to the links. |
| [`ShareEntry`](#shareentry) | struct | A running link's entry in the share table, removed when this drops (the client's task returned or was aborted), so the link's slots go to the others. |
| [`ShareSampler`](#sharesampler) | struct | A link's heartbeat source: this node's measurements, with CPU and memory cut to the link's share of the machine (`scale_heartbeat`), so the library sees only the part it may use. Free disk is the machine's (the libraries share the files directory's filesystem, not slices of it). |
| [`machine_slots`](#machine_slots) | function | The job slots this node's heartbeat says the machine has: its CPU budget over `DEFAULT_GUEST_CPU_MILLICORES` and its memory budget over `DEFAULT_GUEST_MEMORY_BYTES`, whichever is smaller, from one to `MAX_MACHINE_SLOTS`. A drained node (`schedulable = false`) has none, so its libraries stop handing it work too. |
| [`split_slots`](#split_slots) | function | Splits `machine` slots: `own_busy` go to the branch's own work first, and the rest are dealt out one at a time, in the order of `caps`, to each link still under its cap (`None` is uncapped). |
| [`scale_heartbeat`](#scale_heartbeat) | function | `sample` as the library with `share` of `machine` slots sees it: that fraction of the machine's CPU and memory, and of it only what the machine has free now (a library is never told about headroom the rest of the machine's work already took). |
| [`budget_share`](#budget_share) | function | The part of this node's `budget` a link with `share` of `machine` slots gives its library: that fraction of it, rounded down. |
| [`PublicOriginSource`](#publicoriginsource) | type alias | Reads an install's current public origin; `None` when it has none. |
| [`MAX_MACHINE_SLOTS`](#max_machine_slots) | constant | The most job slots a machine is counted as having, however large it is; also the most jobs one link's client holds. |
| [`SLOTS_BEFORE_FIRST_HEARTBEAT`](#slots_before_first_heartbeat) | constant | Slots the machine is counted as having before this node's first heartbeat is recorded: none, so no library is handed work (or told of capacity) before the operator's budget and drain setting are known. |

## Structs

### CapacityShares

```rust
pub struct CapacityShares {
    /* private fields */
}
```

How this daemon splits the machine between its own work and each
library it is a branch of. One per daemon ([`crate::api::AppState::capacity`](api.md#appstate)).

#### CapacityShares::new

```rust
pub fn new() -> Self
```

An empty table with [`SLOTS_BEFORE_FIRST_HEARTBEAT`](#slots_before_first_heartbeat) slots.

#### CapacityShares::register

```rust
pub fn register(
    &self,
    library_id: &str,
    serial: u64,
    cap: Option<LinkJobCap>,
) -> Receiver<usize>
```

Adds run `serial` of the link to `library_id` with its cap,
replacing an earlier run's entry.

##### Returns

The link's share, for its client's claim loop.

#### CapacityShares::unregister

```rust
pub fn unregister(&self, library_id: &str, serial: u64)
```

Removes run `serial` of the link to `library_id`; a later run's
entry stays. Its slots go to the other links.

#### CapacityShares::lock_cap_writes

```rust
pub async fn lock_cap_writes(&self) -> MutexGuard<'_, ()>
```

Serializes cap changes: hold the guard across storing a cap and
[`CapacityShares::set_cap`](#capacitysharesset_cap), so two changes racing for one link
leave the running link with the cap stored last.

#### CapacityShares::set_cap

```rust
pub fn set_cap(&self, library_id: &str, cap: Option<LinkJobCap>)
```

Sets the cap of the link to `library_id`: at once when it runs, else
when its client next registers.

#### CapacityShares::set_machine

```rust
pub fn set_machine(&self, slots: usize)
```

Sets the job slots the machine has (from [`machine_slots`](#machine_slots)).

#### CapacityShares::record_status

```rust
pub fn record_status(&self, status: &NodeStatus)
```

Records this node's heartbeat as stored: its job slots
([`machine_slots`](#machine_slots)) and its budget, which each link's heartbeat
gives its library a share of ([`ShareSampler`](#sharesampler)).

#### CapacityShares::own_job

```rust
pub fn own_job(&self) -> OwnJob<'_>
```

Takes a slot for a job the branch's own workers run, until the
returned guard drops.

#### CapacityShares::share_of

```rust
pub fn share_of(&self, library_id: &str) -> Option<usize>
```

The share of the running link to `library_id`, in jobs; `None`
while no client runs for it.

#### CapacityShares::machine

```rust
pub fn machine(&self) -> usize
```

The job slots the machine has now.

Implements: `Default`

### OwnJob

```rust
pub struct OwnJob<'a> {
    /* private fields */
}
```

Holds one slot for a job the branch's own workers run; dropping it
gives the slot back to the links.

Implements: `Drop`

### ShareEntry

```rust
pub struct ShareEntry {
    /* private fields */
}
```

A running link's entry in the share table, removed when this drops
(the client's task returned or was aborted), so the link's slots go to
the others.

#### ShareEntry::new

```rust
pub fn new(shares: Arc<CapacityShares>, library_id: &str, serial: u64) -> Self
```

The entry registered in `shares` for run `serial` of the link to
`library_id`.

Implements: `Drop`

### ShareSampler

```rust
pub struct ShareSampler {
    /* private fields */
}
```

A link's heartbeat source: this node's measurements, with CPU and memory
cut to the link's share of the machine ([`scale_heartbeat`](#scale_heartbeat)), so the
library sees only the part it may use. Free disk is the machine's (the libraries share the
files directory's filesystem, not slices of it).

#### ShareSampler::new

```rust
pub fn new(
    inner: NodeSampler,
    share: Receiver<usize>,
    shares: Arc<CapacityShares>,
    public_origin: PublicOriginSource,
) -> Self
```

A sampler for the link whose share `share` reports, stamping each
sample with what `public_origin` reads.

Implements: `HeartbeatSource`

## Functions

### machine_slots

```rust
pub fn machine_slots(status: &NodeStatus) -> usize
```

The job slots this node's heartbeat says the machine has: its CPU
budget over [`DEFAULT_GUEST_CPU_MILLICORES`](../bookclerk_library/control_plane.md#default_guest_cpu_millicores) and its memory budget over
[`DEFAULT_GUEST_MEMORY_BYTES`](../bookclerk_library/control_plane.md#default_guest_memory_bytes), whichever is smaller, from one to
[`MAX_MACHINE_SLOTS`](#max_machine_slots). A drained node (`schedulable = false`) has none,
so its libraries stop handing it work too.

### split_slots

```rust
pub fn split_slots(machine: usize, own_busy: usize, caps: &[Option<usize>]) -> Vec<usize>
```

Splits `machine` slots: `own_busy` go to the branch's own work first,
and the rest are dealt out one at a time, in the order of `caps`, to
each link still under its cap (`None` is uncapped).

#### Returns

Each link's share, in the order of `caps`. The shares never add up to
more than `machine - own_busy`.

### scale_heartbeat

```rust
pub fn scale_heartbeat(
    sample: NodeHeartbeat,
    share: usize,
    machine: usize,
) -> NodeHeartbeat
```

`sample` as the library with `share` of `machine` slots sees it: that
fraction of the machine's CPU and memory, and of it only what the
machine has free now (a library is never told about headroom the rest
of the machine's work already took).

The totals stay physical: the library applies its own runtime budget
for this node on top (`record_node_heartbeat`), so cutting them to this
node's budget here would count the budget twice. This node's budget
still bounds the work: it sets the slots ([`machine_slots`](#machine_slots)), the
claims stop at the share, and the heartbeat carries the share of this
node's budget ([`budget_share`](#budget_share)), which caps the library's.

### budget_share

```rust
pub fn budget_share(budget: BudgetShare, share: usize, machine: usize) -> BudgetShare
```

The part of this node's `budget` a link with `share` of `machine` slots
gives its library: that fraction of it, rounded down.

The library records the smaller of this and its own budget for the node
(`record_node_heartbeat`), so a library whose budget percentage is
higher than this node's own never plans more than this node budgeted.

## Type aliases

### PublicOriginSource

```rust
pub type PublicOriginSource = Box<dyn Fn() -> Option<String> + Send>;
```

Reads an install's current public origin; `None` when it has none.

## Constants

### MAX_MACHINE_SLOTS

```rust
pub const MAX_MACHINE_SLOTS: usize = 16;
```

The most job slots a machine is counted as having, however large it
is; also the most jobs one link's client holds.

### SLOTS_BEFORE_FIRST_HEARTBEAT

```rust
pub const SLOTS_BEFORE_FIRST_HEARTBEAT: usize = 0;
```

Slots the machine is counted as having before this node's first
heartbeat is recorded: none, so no library is handed work (or told of
capacity) before the operator's budget and drain setting are known.
