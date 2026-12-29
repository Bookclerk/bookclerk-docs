# bookclerk_config::foreground

Lets background work give way to the people using Bookclerk.

A page load is a handful of requests that each take a few milliseconds of
CPU. On a small server (a NAS, a one-core VPS) a background job that
embeds the library or refreshes Discover competes with them for that one
core, and the page waits. Nothing about the job is urgent, so it steps
aside:

- The web server holds a [`Foreground::enter`](#foregroundenter) guard while it answers a
  request.
- A job nobody waits for runs inside [`background`](#background). Tasks it starts with
  [`crate::task::spawn`](task.md#spawn) stay in the background with it.
- Before each unit of work (one database statement, one batch of texts to
  embed) such a job calls [`give_way`](#give_way), which waits until no request is
  being answered.

The wait is bounded and paid back: work that waited then
runs for as long as it waited without waiting again, whether the host
became quiet or not. A server that is never quiet, or only for moments,
therefore slows its background work to about half speed and no
further, so a job can never starve.

Computers with more than [`SMALL_HOST_CORES`](#small_host_cores) cores have room for both and
never wait.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Foreground`](#foreground) | struct | Counts the requests being answered, and paces background work by it. |
| [`ForegroundGuard`](#foregroundguard) | struct | Marks one request as being answered until it is dropped. |
| [`is_small_host`](#is_small_host) | function | True when this process may use at most `SMALL_HOST_CORES` cores. |
| [`enter`](#enter) | function | Counts a request on this process as being answered until the guard is dropped. |
| [`background`](#background) | function | Runs `work` as background work, which gives way to requests. |
| [`shared`](#shared) | function | Runs `work` as work that requests may be waiting for, although a background job started it: it holds a lock they need, or fills a cache they read. It never gives way, or the job would wait for the very requests that wait for it. |
| [`is_background`](#is_background) | function | True inside `background` and not inside `shared`, and in tasks started from there with `crate::task::spawn`. |
| [`give_way`](#give_way) | function | Before one unit of background work, waits until this process answers no request, for `longest` at most (see `Foreground::wait_for_quiet`). Work outside `background` never waits. |
| [`SMALL_HOST_CORES`](#small_host_cores) | constant | Most CPU cores a host may have for its background work to give way. |

## Structs

### Foreground

```rust
pub struct Foreground {
    /* private fields */
}
```

Counts the requests being answered, and paces background work by it.

#### Foreground::new

```rust
pub fn new(enabled: bool) -> Self
```

A counter with no request running.

##### Arguments

* `enabled` - Whether background work gives way at all.

#### Foreground::enter

```rust
pub fn enter(&self) -> ForegroundGuard<'_>
```

Counts a request as being answered until the guard is dropped.

#### Foreground::wait_for_quiet

```rust
pub async fn wait_for_quiet(&self, longest: Duration)
```

Waits until no request is being answered, for `longest` at most.

Returns at once when the host has room for both, is quiet already, or
the last wait ended more recently than it was long.

##### Arguments

* `longest` - The longest wait. The work may then run for as long as
  it waited without waiting again.

Implements: `Debug`

### ForegroundGuard

```rust
pub struct ForegroundGuard<'a> {
    /* private fields */
}
```

Marks one request as being answered until it is dropped.

Implements: `Debug`, `Drop`

## Functions

### is_small_host

```rust
pub fn is_small_host() -> bool
```

True when this process may use at most [`SMALL_HOST_CORES`](#small_host_cores) cores.

Read once: a host's CPU quota does not change while it runs.

### enter

```rust
pub fn enter() -> ForegroundGuard<'static>
```

Counts a request on this process as being answered until the guard is
dropped.

### background

```rust
pub async fn background<F: Future>(work: F) -> <F as >::Output
```

Runs `work` as background work, which gives way to requests.

#### Arguments

* `work` - Work nobody is waiting for.

#### Returns

What `work` returns.

### shared

```rust
pub async fn shared<F: Future>(work: F) -> <F as >::Output
```

Runs `work` as work that requests may be waiting for, although a
background job started it: it holds a lock they need, or fills a cache
they read. It never gives way, or the job would wait for the very requests
that wait for it.

#### Arguments

* `work` - Work whose result is shared with requests.

#### Returns

What `work` returns.

### is_background

```rust
pub fn is_background() -> bool
```

True inside [`background`](#background) and not inside [`shared`](#shared), and in tasks started from there with
[`crate::task::spawn`](task.md#spawn).

### give_way

```rust
pub async fn give_way(longest: Duration)
```

Before one unit of background work, waits until this process answers no
request, for `longest` at most (see [`Foreground::wait_for_quiet`](#foregroundwait_for_quiet)). Work
outside [`background`](#background) never waits.

#### Arguments

* `longest` - The longest wait. About what the unit itself takes: the
  work runs that long before it waits again.

## Constants

### SMALL_HOST_CORES

```rust
pub const SMALL_HOST_CORES: usize = 2;
```

Most CPU cores a host may have for its background work to give way.

The count is what the process may use, so a container's CPU quota counts
(rounded up to one core).
