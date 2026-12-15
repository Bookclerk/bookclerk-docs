# bookclerkd_core::job_worker

Small helpers the job and event workers share with feature modules.

## Functions

### jittered_delay

```rust
pub fn jittered_delay(interval: Duration) -> Duration
```

Sleep `interval` with ±10% jitter (never negative).
