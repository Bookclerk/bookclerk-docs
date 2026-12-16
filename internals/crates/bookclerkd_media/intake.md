# bookclerkd_media::intake

The drop folder runner (`docs/server/drop-folders.md`).

Every deployed storage instance with the intake role is a drop folder.
This node lists each one it runs, groups the listing into items
(`bookclerk_intake::ItemGrouper`), and stores how far each item has come
(`control_plane::intake_items`). An item whose files have not changed for
the folder's quiet period is handed to the ingest job as one batch whose
members are storage references into the folder; the job copies them
from there. When the batch ends, the item is moved to `_imported/`,
deleted, or left, as the folder's settings say.

The batch id is chosen and stored on the item before the batch is
created, so a restart at any point finds the batch or knows it was never
written; an item is never handed to two batches.

Watching is the storage plugin's own change feed; it only starts a pass
sooner. A full listing every `scan_interval_seconds` is the baseline, so
a folder whose plugin sleeps, or a share that delivers no events, still
works. Claiming work is the ingest job's; nothing here acts on an event.
