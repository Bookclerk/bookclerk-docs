# bookclerkd_auth::portal_gate

The daemon's sign-in throttle as the portal routes see it.

## Structs

### PortalSignInGate

```rust
pub struct PortalSignInGate {
    pub state: Arc<AppState>,
}
```

Counts portal sign-ins with the daemon's other ones.

**Fields**

- `state`: Daemon state holding the throttle and the trusted proxies.

Implements: `SignInGate`
