# bookclerkd_works::my_taste

My Taste: a patron's own view of their taste profile, and what they
say about it.

`GET /api/discover/taste` shows the axes of the caller's stored taste
profile ([`bookclerk_discover::SemanticProfile`](../bookclerk_discover/README.md#semanticprofile)) with the works that
make each one, how much each weighs, and the patron's choices. The
other routes change those choices, which are kept apart from the
derived profile ([`bookclerk_library::TasteChoices`](../bookclerk_library/README.md#tastechoices)):

- `PATCH /api/discover/taste/axes/{axis_id}` renames an axis or sets
  how much it should count;
- `PUT` / `DELETE /api/discover/taste/exclusions/{work_id}` leaves a
  work out of the taste or takes it back;
- `PATCH /api/discover/taste` sets whether the library's shelves may
  stand in while the patron has few books of their own;
- `DELETE /api/discover/taste/choices` forgets every choice.

A name is applied when the profile is read, here and on the radar. A
change to what the taste is built from queues the caller's candidate
fetch, which builds the profile again. Like the radar, the page names
only works the caller may see. See `docs/internals/discovery.md`,
*My Taste*.
