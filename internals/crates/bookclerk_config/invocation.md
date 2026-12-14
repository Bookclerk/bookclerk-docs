# bookclerk_config::invocation

The units of work a host finishes: what kind each is and how it ended.

A unit of work is a web request, a job, an event delivery, a scheduled
pass or a plugin call, each ending with one span. These names are shared
by the observability pipeline (invocation logs and built-in metrics) and
by the diagnostics report's telemetry section, so both read a span the
same way.

| Item | Kind | Summary |
| --- | --- | --- |
| [`InvocationKind`](#invocationkind) | enum | What kind of unit of work an invocation is, as Cloudflare's invocation logs and the built-in metrics name it. |
| [`Outcome`](#outcome) | enum | How a unit of work ended, in Cloudflare's outcome names. |
| [`attribute`](#attribute) | function | A span's attribute as text, when it has one. |
| [`status_code`](#status_code) | function | The HTTP status a web request span recorded, if any. |

## Enums

### InvocationKind

```rust
pub enum InvocationKind {
    Request,
    Job,
    Event,
    Scheduled,
    PluginCall,
}
```

What kind of unit of work an invocation is, as Cloudflare's invocation
logs and the built-in metrics name it.

**Variants**

- `Request`: A web request (`http.request`).
- `Job`: A job run (`job`).
- `Event`: An event delivery (`event.deliver`).
- `Scheduled`: A scheduled pass (`service.pass`, `scheduler.scan`).
- `PluginCall`: A host-to-plugin call (`plugin.call`).

#### InvocationKind::of_span

```rust
pub fn of_span(name: &str) -> Option<Self>
```

The kind of a span that ends a unit of work, by span name.

#### InvocationKind::as_str

```rust
pub fn as_str(self) -> &'static str
```

The `kind` dimension and attribute value.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

### Outcome

```rust
pub enum Outcome {
    Ok,
    Exception,
    Canceled,
    ExceededDeadline,
}
```

How a unit of work ended, in Cloudflare's outcome names.

**Variants**

- `Ok`: It finished.
- `Exception`: It failed.
- `Canceled`: It was cancelled.
- `ExceededDeadline`: It ran past its deadline.

#### Outcome::as_str

```rust
pub fn as_str(self) -> &'static str
```

The `outcome` attribute value.

#### Outcome::of_span

```rust
pub fn of_span(span: &SpanData) -> Self
```

The outcome of a finished span: its `outcome` field when it recorded
one, else its status (an error status is an exception, as is a web
request answered with a 5xx).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

## Functions

### attribute

```rust
pub fn attribute<'a>(span: &'a SpanData, key: &str) -> Option<Cow<'a, str>>
```

A span's attribute as text, when it has one.

### status_code

```rust
pub fn status_code(span: &SpanData) -> Option<u16>
```

The HTTP status a web request span recorded, if any.
