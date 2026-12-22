# bookclerkd_works::follows

Follows: the routes that follow a series, author or narrator, a
series' "keep wishing", and the `follow_check` job that notifies about
new titles and keeps those wishes current.

A follow is the caller's own, keyed by their Discover subject. Each
change publishes `follow_changed`, which refreshes the follower's
Discover. A catalog fill that listed something, and every follow
change, queue one `follow_check` for the library: it reads every
follow, finds the titles the library first knew since that follow's
last check, sends the follower one notification for them (when they
asked for it), wishes for the new entries of a series followed on a
track (and for those a follow route left when it failed), and moves the
follow's check time on. See `docs/internals/discovery.md`, *Follows*.

A person whose state follows them to other libraries
(`docs/adr/person-state.md`) hears of a title once: their follows wait
`NOTICE_WAIT` for a new title, so another library that learned of it
too has time to say it sent the notice, and skip a title such a
notified record names.
