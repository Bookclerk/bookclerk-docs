# bookclerkd_core::single_flight

Coalesces identical reads that are in flight at the same moment.

A page that shows fifty covers sends fifty requests with the same
session cookie at once, and each one used to read the session, its
identity and its user before it could answer: 150 database reads for one
answer, queued behind each other on a small node. A `SingleFlight` lets
the requests that ask the same question while a read is under way wait
for that read instead of starting their own.

Nothing is kept once a read finishes: the entry is removed as soon as its
answer is handed out, so a caller that arrives afterwards reads afresh
and a change committed before it arrived is always seen. A caller whose
request is dropped while it runs the read leaves the entry unanswered,
and the next waiter runs the read itself; when no caller is left, the
entry goes with the last one.
