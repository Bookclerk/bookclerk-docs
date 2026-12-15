# bookclerkd_core::samples

The sample service behind the book sample routes: it signs store
sample URLs into same-origin paths and keeps encoded samples in
`cache/samples/` (`SampleService`). The routes, and what they promise,
are documented on the daemon module that serves them.
