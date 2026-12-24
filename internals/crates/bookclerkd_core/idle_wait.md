# bookclerkd_core::idle_wait

How a background worker waits between passes once it found nothing to
do: on a commit signal for its tables, on the time its next waiting
row comes due, or on a long backstop, never on a short poll.

See [`bookclerk_library::commit_signal`](../bookclerk_library_schema/commit_signal.md) for where the signals come
from and what they promise. The backstop covers what no signal reaches
on this node: another node's writes on a database without native
subscriptions (with them, the commit feed signals those too), work that
becomes claimable without a write to the watched tables (an instance
that starts running here), and a signal lost to a failed request.
