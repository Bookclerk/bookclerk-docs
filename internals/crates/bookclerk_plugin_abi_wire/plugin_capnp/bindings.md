# bookclerk_plugin_abi_wire::plugin_capnp::bindings

| Item | Kind | Summary |
| --- | --- | --- |
| [`Owned`](#owned) | struct |  |
| [`Reader`](#reader) | struct |  |
| [`Builder`](#builder) | struct |  |
| [`Pipeline`](#pipeline) | struct |  |

## Structs

### Owned

```rust
pub struct Owned(/* private */);
```

Implements: `Clone`, `Copy`, `Introspect`, `Owned`, `OwnedStruct`, `Pipelined`, `SetterInput<Owned>`

### Reader

```rust
pub struct Reader<'a> {
    /* private fields */
}
```

#### Reader::reborrow

```rust
pub fn reborrow(&self) -> Reader<'_>
```

#### Reader::total_size

```rust
pub fn total_size(&self) -> Result<MessageSize>
```

#### Reader::get_config

```rust
pub fn get_config(self) -> Result<Reader<'a>>
```

#### Reader::has_config

```rust
pub fn has_config(&self) -> bool
```

#### Reader::get_secrets

```rust
pub fn get_secrets(self) -> Result<Reader<'a>>
```

#### Reader::has_secrets

```rust
pub fn has_secrets(&self) -> bool
```

#### Reader::get_adapter

```rust
pub fn get_adapter(self) -> Result<Reader<'a>>
```

#### Reader::has_adapter

```rust
pub fn has_adapter(&self) -> bool
```

#### Reader::get_events

```rust
pub fn get_events(self) -> Result<Client>
```

#### Reader::has_events

```rust
pub fn has_events(&self) -> bool
```

#### Reader::get_databases

```rust
pub fn get_databases(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_databases

```rust
pub fn has_databases(&self) -> bool
```

#### Reader::get_cancel

```rust
pub fn get_cancel(self) -> Result<Client>
```

#### Reader::has_cancel

```rust
pub fn has_cancel(&self) -> bool
```

#### Reader::get_storage

```rust
pub fn get_storage(self) -> Result<Client>
```

#### Reader::has_storage

```rust
pub fn has_storage(&self) -> bool
```

#### Reader::get_queues

```rust
pub fn get_queues(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_queues

```rust
pub fn has_queues(&self) -> bool
```

#### Reader::get_kv

```rust
pub fn get_kv(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_kv

```rust
pub fn has_kv(&self) -> bool
```

#### Reader::get_sockets

```rust
pub fn get_sockets(self) -> Result<Client>
```

#### Reader::has_sockets

```rust
pub fn has_sockets(&self) -> bool
```

#### Reader::get_notify

```rust
pub fn get_notify(self) -> Result<Client>
```

#### Reader::has_notify

```rust
pub fn has_notify(&self) -> bool
```

#### Reader::get_network

```rust
pub fn get_network(self) -> Result<Reader<'a>>
```

#### Reader::has_network

```rust
pub fn has_network(&self) -> bool
```

#### Reader::get_origin

```rust
pub fn get_origin(self) -> Result<Client>
```

#### Reader::has_origin

```rust
pub fn has_origin(&self) -> bool
```

#### Reader::get_ai

```rust
pub fn get_ai(self) -> Result<Client>
```

#### Reader::has_ai

```rust
pub fn has_ai(&self) -> bool
```

#### Reader::get_webhooks

```rust
pub fn get_webhooks(self) -> Result<Client>
```

#### Reader::has_webhooks

```rust
pub fn has_webhooks(&self) -> bool
```

#### Reader::get_host_env

```rust
pub fn get_host_env(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_host_env

```rust
pub fn has_host_env(&self) -> bool
```

#### Reader::get_host_files

```rust
pub fn get_host_files(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_host_files

```rust
pub fn has_host_files(&self) -> bool
```

#### Reader::get_buckets

```rust
pub fn get_buckets(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_buckets

```rust
pub fn has_buckets(&self) -> bool
```

#### Reader::get_metrics_datasets

```rust
pub fn get_metrics_datasets(self) -> Result<Reader<'a, Owned>>
```

#### Reader::has_metrics_datasets

```rust
pub fn has_metrics_datasets(&self) -> bool
```

#### Reader::get_scopes

```rust
pub fn get_scopes(self) -> Result<Reader<'a>>
```

#### Reader::has_scopes

```rust
pub fn has_scopes(&self) -> bool
```

#### Reader::get_activity

```rust
pub fn get_activity(self) -> Result<Client>
```

#### Reader::has_activity

```rust
pub fn has_activity(&self) -> bool
```

#### Reader::get_patrons

```rust
pub fn get_patrons(self) -> Result<Client>
```

#### Reader::has_patrons

```rust
pub fn has_patrons(&self) -> bool
```

#### Reader::get_library

```rust
pub fn get_library(self) -> Result<Client>
```

#### Reader::has_library

```rust
pub fn has_library(&self) -> bool
```

#### Reader::get_discover

```rust
pub fn get_discover(self) -> Result<Client>
```

#### Reader::has_discover

```rust
pub fn has_discover(&self) -> bool
```

Implements: `Clone`, `Copy`, `Debug`, `From<Reader<'a>>`, `From<StructReader<'a>>`, `FromPointerReader<'a>`, `HasTypeId`, `Imbue<'a>`, `IntoInternalStructReader<'a>`, `SetterInput<Owned>`

### Builder

```rust
pub struct Builder<'a> {
    /* private fields */
}
```

#### Builder::into_reader

```rust
pub fn into_reader(self) -> Reader<'a>
```

#### Builder::reborrow

```rust
pub fn reborrow(&mut self) -> Builder<'_>
```

#### Builder::reborrow_as_reader

```rust
pub fn reborrow_as_reader(&self) -> Reader<'_>
```

#### Builder::total_size

```rust
pub fn total_size(&self) -> Result<MessageSize>
```

#### Builder::get_config

```rust
pub fn get_config(self) -> Result<Builder<'a>>
```

#### Builder::set_config

```rust
pub fn set_config(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_config

```rust
pub fn init_config(self) -> Builder<'a>
```

#### Builder::has_config

```rust
pub fn has_config(&self) -> bool
```

#### Builder::get_secrets

```rust
pub fn get_secrets(self) -> Result<Builder<'a>>
```

#### Builder::set_secrets

```rust
pub fn set_secrets(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_secrets

```rust
pub fn init_secrets(self) -> Builder<'a>
```

#### Builder::has_secrets

```rust
pub fn has_secrets(&self) -> bool
```

#### Builder::get_adapter

```rust
pub fn get_adapter(self) -> Result<Builder<'a>>
```

#### Builder::set_adapter

```rust
pub fn set_adapter(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_adapter

```rust
pub fn init_adapter(self) -> Builder<'a>
```

#### Builder::has_adapter

```rust
pub fn has_adapter(&self) -> bool
```

#### Builder::get_events

```rust
pub fn get_events(self) -> Result<Client>
```

#### Builder::set_events

```rust
pub fn set_events(&mut self, value: Client)
```

#### Builder::has_events

```rust
pub fn has_events(&self) -> bool
```

#### Builder::get_databases

```rust
pub fn get_databases(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_databases

```rust
pub fn set_databases(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_databases

```rust
pub fn init_databases(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_databases

```rust
pub fn has_databases(&self) -> bool
```

#### Builder::get_cancel

```rust
pub fn get_cancel(self) -> Result<Client>
```

#### Builder::set_cancel

```rust
pub fn set_cancel(&mut self, value: Client)
```

#### Builder::has_cancel

```rust
pub fn has_cancel(&self) -> bool
```

#### Builder::get_storage

```rust
pub fn get_storage(self) -> Result<Client>
```

#### Builder::set_storage

```rust
pub fn set_storage(&mut self, value: Client)
```

#### Builder::has_storage

```rust
pub fn has_storage(&self) -> bool
```

#### Builder::get_queues

```rust
pub fn get_queues(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_queues

```rust
pub fn set_queues(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_queues

```rust
pub fn init_queues(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_queues

```rust
pub fn has_queues(&self) -> bool
```

#### Builder::get_kv

```rust
pub fn get_kv(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_kv

```rust
pub fn set_kv(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_kv

```rust
pub fn init_kv(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_kv

```rust
pub fn has_kv(&self) -> bool
```

#### Builder::get_sockets

```rust
pub fn get_sockets(self) -> Result<Client>
```

#### Builder::set_sockets

```rust
pub fn set_sockets(&mut self, value: Client)
```

#### Builder::has_sockets

```rust
pub fn has_sockets(&self) -> bool
```

#### Builder::get_notify

```rust
pub fn get_notify(self) -> Result<Client>
```

#### Builder::set_notify

```rust
pub fn set_notify(&mut self, value: Client)
```

#### Builder::has_notify

```rust
pub fn has_notify(&self) -> bool
```

#### Builder::get_network

```rust
pub fn get_network(self) -> Result<Builder<'a>>
```

#### Builder::set_network

```rust
pub fn set_network(&mut self, value: Reader<'_>) -> Result<()>
```

#### Builder::init_network

```rust
pub fn init_network(self) -> Builder<'a>
```

#### Builder::has_network

```rust
pub fn has_network(&self) -> bool
```

#### Builder::get_origin

```rust
pub fn get_origin(self) -> Result<Client>
```

#### Builder::set_origin

```rust
pub fn set_origin(&mut self, value: Client)
```

#### Builder::has_origin

```rust
pub fn has_origin(&self) -> bool
```

#### Builder::get_ai

```rust
pub fn get_ai(self) -> Result<Client>
```

#### Builder::set_ai

```rust
pub fn set_ai(&mut self, value: Client)
```

#### Builder::has_ai

```rust
pub fn has_ai(&self) -> bool
```

#### Builder::get_webhooks

```rust
pub fn get_webhooks(self) -> Result<Client>
```

#### Builder::set_webhooks

```rust
pub fn set_webhooks(&mut self, value: Client)
```

#### Builder::has_webhooks

```rust
pub fn has_webhooks(&self) -> bool
```

#### Builder::get_host_env

```rust
pub fn get_host_env(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_host_env

```rust
pub fn set_host_env(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_host_env

```rust
pub fn init_host_env(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_host_env

```rust
pub fn has_host_env(&self) -> bool
```

#### Builder::get_host_files

```rust
pub fn get_host_files(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_host_files

```rust
pub fn set_host_files(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_host_files

```rust
pub fn init_host_files(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_host_files

```rust
pub fn has_host_files(&self) -> bool
```

#### Builder::get_buckets

```rust
pub fn get_buckets(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_buckets

```rust
pub fn set_buckets(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_buckets

```rust
pub fn init_buckets(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_buckets

```rust
pub fn has_buckets(&self) -> bool
```

#### Builder::get_metrics_datasets

```rust
pub fn get_metrics_datasets(self) -> Result<Builder<'a, Owned>>
```

#### Builder::set_metrics_datasets

```rust
pub fn set_metrics_datasets(&mut self, value: Reader<'_, Owned>) -> Result<()>
```

#### Builder::init_metrics_datasets

```rust
pub fn init_metrics_datasets(self, size: u32) -> Builder<'a, Owned>
```

#### Builder::has_metrics_datasets

```rust
pub fn has_metrics_datasets(&self) -> bool
```

#### Builder::get_scopes

```rust
pub fn get_scopes(self) -> Result<Builder<'a>>
```

#### Builder::set_scopes

```rust
pub fn set_scopes(&mut self, value: impl SetterInput<Owned>) -> Result<()>
```

#### Builder::init_scopes

```rust
pub fn init_scopes(self, size: u32) -> Builder<'a>
```

#### Builder::has_scopes

```rust
pub fn has_scopes(&self) -> bool
```

#### Builder::get_activity

```rust
pub fn get_activity(self) -> Result<Client>
```

#### Builder::set_activity

```rust
pub fn set_activity(&mut self, value: Client)
```

#### Builder::has_activity

```rust
pub fn has_activity(&self) -> bool
```

#### Builder::get_patrons

```rust
pub fn get_patrons(self) -> Result<Client>
```

#### Builder::set_patrons

```rust
pub fn set_patrons(&mut self, value: Client)
```

#### Builder::has_patrons

```rust
pub fn has_patrons(&self) -> bool
```

#### Builder::get_library

```rust
pub fn get_library(self) -> Result<Client>
```

#### Builder::set_library

```rust
pub fn set_library(&mut self, value: Client)
```

#### Builder::has_library

```rust
pub fn has_library(&self) -> bool
```

#### Builder::get_discover

```rust
pub fn get_discover(self) -> Result<Client>
```

#### Builder::set_discover

```rust
pub fn set_discover(&mut self, value: Client)
```

#### Builder::has_discover

```rust
pub fn has_discover(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_config

```rust
pub fn get_config(&self) -> Pipeline
```

#### Pipeline::get_secrets

```rust
pub fn get_secrets(&self) -> Pipeline
```

#### Pipeline::get_adapter

```rust
pub fn get_adapter(&self) -> Pipeline
```

#### Pipeline::get_events

```rust
pub fn get_events(&self) -> Client
```

#### Pipeline::get_cancel

```rust
pub fn get_cancel(&self) -> Client
```

#### Pipeline::get_storage

```rust
pub fn get_storage(&self) -> Client
```

#### Pipeline::get_sockets

```rust
pub fn get_sockets(&self) -> Client
```

#### Pipeline::get_notify

```rust
pub fn get_notify(&self) -> Client
```

#### Pipeline::get_network

```rust
pub fn get_network(&self) -> Pipeline
```

#### Pipeline::get_origin

```rust
pub fn get_origin(&self) -> Client
```

#### Pipeline::get_ai

```rust
pub fn get_ai(&self) -> Client
```

#### Pipeline::get_webhooks

```rust
pub fn get_webhooks(&self) -> Client
```

#### Pipeline::get_activity

```rust
pub fn get_activity(&self) -> Client
```

#### Pipeline::get_patrons

```rust
pub fn get_patrons(&self) -> Client
```

#### Pipeline::get_library

```rust
pub fn get_library(&self) -> Client
```

#### Pipeline::get_discover

```rust
pub fn get_discover(&self) -> Client
```

Implements: `FromTypelessPipeline`
