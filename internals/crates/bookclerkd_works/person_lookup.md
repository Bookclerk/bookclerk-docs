# bookclerkd_works::person_lookup

The `person_lookup` job: reads the biographies and pictures of authors
and narrators from the metadata providers' `MetadataProvider.person`, a
batch at a time (see `docs/internals/discovery.md`, *Biographies and
pictures*).

Opening a person's page admits it at once when they are due; a scheduler
sweep admits it while anyone credited on a held work is due. A job asks
the providers of the node it was admitted on, so it is pinned to that
node; who is due is kept per provider, so nodes with different providers
each ask their own.
