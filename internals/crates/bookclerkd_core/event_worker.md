# bookclerkd_core::event_worker

What the event worker shares with the event consumers and the control
plane: the catalog lease kept on [`crate::api::AppState`](api.md#appstate), the
membership-change wake, and the spans batched deliveries trace in. The
dispatcher and the catalog upkeep stay in the daemon.
