# bookclerk_plugin_observability_store::memory

Hands memory the store has freed back to the system.

A query or a merge decodes many megabytes of rows and frees them when it
ends. glibc's allocator keeps freed heap memory for reuse, so without
this the guest's resident size stays at its largest query for the rest
of its life: measured on a 1 GiB demo container, one 15-minute query
took the store from 35 to 80 MiB and it stayed there. Other platforms'
allocators return such memory on their own, so this does nothing there.

## Functions

### release_freed

```rust
pub fn release_freed()
```

Returns the heap's free memory to the system (glibc on Linux only).
