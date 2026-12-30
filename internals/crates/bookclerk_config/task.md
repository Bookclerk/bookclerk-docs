# bookclerk_config::task

Task and thread spawning that keeps log lines inside their trace.

A `tracing` span is current only on the thread and task that entered it,
so a task started with `tokio::spawn` (or a thread with
`std::thread::spawn`) begins outside every span: its log lines carry no
trace or span id, even when the work belongs to a web request. Host
crates spawn through this module instead, and their `clippy.toml`
disallows the bare calls.

Two kinds of spawn:

- [`spawn`](#spawn), [`spawn_blocking`](#spawn_blocking), [`spawn_thread`](#spawn_thread), [`spawn_on`](#spawn_on) and
  [`JoinSetExt`](#joinsetext) run work that belongs to the caller inside the caller's
  current span, so its lines join the caller's trace.
- [`spawn_detached`](#spawn_detached) and [`spawn_thread_detached`](#spawn_thread_detached) start long-lived work
  (a background loop, a connection, a child process's output reader)
  outside the caller's span, so hours of its lines are not filed under
  whichever request or startup step happened to start it. That work opens
  a root span ([`root_span!`](README.md#root_span)) for each unit it handles.

[`boxed`](#boxed) starts nothing: it keeps a large awaited future out of its
caller's stack frame.

| Item | Kind | Summary |
| --- | --- | --- |
| [`JoinSetExt`](#joinsetext) | trait | `JoinSet` spawns that keep the caller's current span, as `spawn` and `spawn_blocking` do. |
| [`boxed`](#boxed) | function | Boxes the future `make` builds, building it in a stack frame of its own. |
| [`spawn`](#spawn) | function | Spawns `future` on the current Tokio runtime inside the caller's current span. |
| [`spawn_on`](#spawn_on) | function | Spawns `future` on `handle`'s runtime inside the caller's current span. |
| [`spawn_detached`](#spawn_detached) | function | Spawns long-lived `future` on the current Tokio runtime outside every span, whatever span the caller is in. |
| [`spawn_local`](#spawn_local) | function | Spawns `!Send` `future` on the current `LocalSet` inside the caller's current span. |
| [`spawn_service`](#spawn_service) | function | Starts a background service: long-lived work, detached from the caller's span (see `spawn_detached`), that runs inside a `service` root span of its own so every line it writes carries ids even between units of work. Each unit (a pass, a job, a delivery) should still open a root span of its own, such as `pass_span`, so units are told apart. |
| [`pass_span`](#pass_span) | function | The root span of one pass of a background service: a new trace whose lines name the service. A pass that fails calls `fail_pass` inside it; one that records nothing ended ok. |
| [`fail_pass`](#fail_pass) | function | Marks the current `pass_span` as failed: its unit of work ends with `outcome = "exception"` (see `crate::invocation::Outcome`) in reports and metrics. Outside a pass span it records nothing. |
| [`spawn_blocking`](#spawn_blocking) | function | Runs blocking `work` on Tokio's blocking pool inside the caller's current span. |
| [`spawn_thread`](#spawn_thread) | function | Starts an OS thread from `builder` that runs `work` inside the caller's current span. |
| [`thread`](#thread) | function | Starts an unnamed OS thread that runs `work` inside the caller's current span, as `std::thread::spawn` does. |
| [`spawn_thread_detached`](#spawn_thread_detached) | function | Starts a long-lived OS thread from `builder` outside every span, logging to the caller's subscriber; see `spawn_detached`. |

## Traits

### JoinSetExt

```rust
pub trait JoinSetExt<T> {
    fn spawn_traced<F>(&mut self, future: F) -> AbortHandle
    where
        F: Future<Output = T> + Send + 'static,;
    fn spawn_blocking_traced<F>(&mut self, work: F) -> AbortHandle
    where
        F: FnOnce() -> T + Send + 'static,;
}
```

[`JoinSet`](https://docs.rs/tokio/latest/tokio/task/join_set/struct.JoinSet.html) spawns that keep the caller's current span, as [`spawn`](#spawn)
and [`spawn_blocking`](#spawn_blocking) do.

#### JoinSetExt::spawn_traced

```rust
fn spawn_traced<F>(&mut self, future: F) -> AbortHandle
where
    F: Future<Output = T> + Send + 'static,
```

Spawns `future` into the set inside the caller's current span.

##### Arguments

* `future` - Work that belongs to the caller.

##### Returns

The task's abort handle.

#### JoinSetExt::spawn_blocking_traced

```rust
fn spawn_blocking_traced<F>(&mut self, work: F) -> AbortHandle
where
    F: FnOnce() -> T + Send + 'static,
```

Runs blocking `work` in the set inside the caller's current span.

##### Arguments

* `work` - Blocking work that belongs to the caller.

##### Returns

The task's abort handle.

Implemented by: `JoinSet<T>`

## Functions

### boxed

```rust
pub fn boxed<F: Future>(make: impl FnOnce() -> F) -> Pin<Box<F>>
```

Boxes the future `make` builds, building it in a stack frame of its own.

`Box::pin(call(..))` written inside an async function leaves room for the
whole unboxed future in that function's frame in a debug build, for as long
as the function runs, and so does a plain `call(..).await`. A function that
awaits many large futures (one per message kind, say), or several such
functions nested, can need most of a 2 MiB thread stack that way. Here that
room goes when this returns.

#### Arguments

* `make` - Builds the future; called once, at once.

#### Returns

The future on the heap, not yet polled.

### spawn

```rust
pub fn spawn<F>(future: F) -> JoinHandle<<F as >::Output>
where
    F: Future + Send + 'static,
    <F as >::Output: Send + 'static,
```

Spawns `future` on the current Tokio runtime inside the caller's current
span.

#### Arguments

* `future` - Work that belongs to the caller.

#### Returns

The task's join handle.

#### Panics

Panics when called outside a Tokio runtime, as `tokio::spawn` does.

### spawn_on

```rust
pub fn spawn_on<F>(handle: &Handle, future: F) -> JoinHandle<<F as >::Output>
where
    F: Future + Send + 'static,
    <F as >::Output: Send + 'static,
```

Spawns `future` on `handle`'s runtime inside the caller's current span.

#### Arguments

* `handle` - The runtime to run on.
* `future` - Work that belongs to the caller.

#### Returns

The task's join handle.

### spawn_detached

```rust
pub fn spawn_detached<F>(future: F) -> JoinHandle<<F as >::Output>
where
    F: Future + Send + 'static,
    <F as >::Output: Send + 'static,
```

Spawns long-lived `future` on the current Tokio runtime outside every
span, whatever span the caller is in.

Use it for a loop, connection or reader that outlives the step that
starts it, and open a [`root_span!`](README.md#root_span) for each unit of
work inside it.

#### Arguments

* `future` - Long-lived work.

#### Returns

The task's join handle.

#### Panics

Panics when called outside a Tokio runtime, as `tokio::spawn` does.

### spawn_local

```rust
pub fn spawn_local<F>(future: F) -> JoinHandle<<F as >::Output>
where
    F: Future + 'static,
    <F as >::Output: 'static,
```

Spawns `!Send` `future` on the current `LocalSet` inside the caller's
current span.

#### Arguments

* `future` - Work that belongs to the caller.

#### Returns

The task's join handle.

#### Panics

Panics when called outside a `LocalSet`, as
`tokio::task::spawn_local` does.

### spawn_service

```rust
pub fn spawn_service<F>(service: &'static str, future: F) -> JoinHandle<<F as >::Output>
where
    F: Future + Send + 'static,
    <F as >::Output: Send + 'static,
```

Starts a background service: long-lived work, detached from the
caller's span (see [`spawn_detached`](#spawn_detached)), that runs inside a `service`
root span of its own so every line it writes carries ids even between
units of work. Each unit (a pass, a job, a delivery) should still open a
root span of its own, such as [`pass_span`](#pass_span), so units are told apart.

#### Arguments

* `service` - The service's name, recorded on its span
  (`scheduler.scan`, `event_worker.dispatcher`).
* `future` - The service's loop.

#### Returns

The task's join handle.

#### Panics

Panics when called outside a Tokio runtime, as `tokio::spawn` does.

### pass_span

```rust
pub fn pass_span(service: &'static str) -> Span
```

The root span of one pass of a background service: a new trace whose
lines name the service. A pass that fails calls [`fail_pass`](#fail_pass) inside
it; one that records nothing ended ok.

#### Arguments

* `service` - The service's name, as given to [`spawn_service`](#spawn_service).

#### Returns

The span, not yet entered.

### fail_pass

```rust
pub fn fail_pass()
```

Marks the current [`pass_span`](#pass_span) as failed: its unit of work ends with
`outcome = "exception"` (see [`crate::invocation::Outcome`](invocation.md#outcome)) in reports
and metrics. Outside a pass span it records nothing.

### spawn_blocking

```rust
pub fn spawn_blocking<F, R>(work: F) -> JoinHandle<R>
where
    F: FnOnce() -> R + Send + 'static,
    R: Send + 'static,
```

Runs blocking `work` on Tokio's blocking pool inside the caller's
current span.

#### Arguments

* `work` - Blocking work that belongs to the caller.

#### Returns

The task's join handle.

#### Panics

Panics when called outside a Tokio runtime, as
`tokio::task::spawn_blocking` does.

### spawn_thread

```rust
pub fn spawn_thread<F, T>(builder: Builder, work: F) -> Result<JoinHandle<T>>
where
    F: FnOnce() -> T + Send + 'static,
    T: Send + 'static,
```

Starts an OS thread from `builder` that runs `work` inside the caller's
current span.

#### Arguments

* `builder` - The thread's name and stack size.
* `work` - Work that belongs to the caller.

#### Returns

The thread's join handle.

#### Errors

Returns the OS error when the thread cannot be created.

### thread

```rust
pub fn thread<F, T>(work: F) -> JoinHandle<T>
where
    F: FnOnce() -> T + Send + 'static,
    T: Send + 'static,
```

Starts an unnamed OS thread that runs `work` inside the caller's current
span, as `std::thread::spawn` does.

#### Arguments

* `work` - Work that belongs to the caller.

#### Returns

The thread's join handle.

#### Panics

Panics when the OS cannot create the thread, as `std::thread::spawn`
does.

### spawn_thread_detached

```rust
pub fn spawn_thread_detached<F, T>(builder: Builder, work: F) -> Result<JoinHandle<T>>
where
    F: FnOnce() -> T + Send + 'static,
    T: Send + 'static,
```

Starts a long-lived OS thread from `builder` outside every span, logging
to the caller's subscriber; see
[`spawn_detached`](#spawn_detached).

#### Arguments

* `builder` - The thread's name and stack size.
* `work` - Long-lived work, which opens its own root spans.

#### Returns

The thread's join handle.

#### Errors

Returns the OS error when the thread cannot be created.
