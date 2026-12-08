# bookclerk_observability::sampling

Head sampling: one keep-or-drop decision per trace.

The decision is a pure function of the trace id, so every record of a
unit of work (its logs, its spans, the plugin calls and branch work that
continue its trace) gets the same answer on every node, with no state.
It reads the trace id's rightmost 56 bits, which W3C Trace Context
(level 2) makes random, the way the OpenTelemetry probability samplers
do.

## Functions

### keep

```rust
pub fn keep(trace_id: Option<&[u8; 16]>, rate: f64) -> bool
```

Whether a record of the trace `trace_id` is kept at `rate`.

A rate of 1 or more keeps everything and 0 or less (or not a number)
keeps nothing. A record outside any trace is kept with probability
`rate`, decided on its own.

#### Arguments

* `trace_id` - The record's trace id, if it has one.
* `rate` - Share of traces kept, 0.0 to 1.0.
