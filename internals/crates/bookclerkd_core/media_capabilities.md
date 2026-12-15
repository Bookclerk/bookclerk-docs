# bookclerkd_core::media_capabilities

`GET /api/status/media`: what this build's media worker reads and writes.

The answer is [`bookclerk_media::capabilities::capabilities`](../bookclerk_media/capabilities.md#capabilities-1), the same
report the acquire pipeline consults before handing the worker a
library's copy, so a settings page can offer only the outputs this
build writes.
