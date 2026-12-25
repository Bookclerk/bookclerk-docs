# bookclerkd_works::taste_radar

The taste radar of one book: `POST /api/discover/taste/radar` says how
close a book lands to each part of the caller's taste.

The axes are those of the caller's stored taste profile
([`bookclerk_discover::SemanticProfile`](../bookclerk_discover/README.md#semanticprofile)): their books and open wishes
grouped by meaning when their taste was last stored, the same profile
their shelves are ranked against and a search breaks ties with. A
book's score on an axis is its fit to that axis as the profile
measures it ([`bookclerk_discover::SemanticProfile::fit`](../bookclerk_discover/README.md#semanticprofilefit)), so a book
scores the same here, on a shelf and in a search for one revision of
the profile. Nothing is measured again per request.

A library work is read from this node's index of work vectors
([`crate::work_vectors`](../bookclerkd_core/work_vectors.md)) and needs no model here; a work that is one
of the taste's own is measured against its axis without itself. A
store title is embedded from the fields the client sends, as a
candidate is; the vector a ranking stored for the same text is used
when there is one, and otherwise this node's model makes it and it is
kept in memory only.

An axis names only works the caller may see: their own, or ones their
scope shows. See `docs/internals/discovery.md`, *The taste profile* and
*The taste radar*.
