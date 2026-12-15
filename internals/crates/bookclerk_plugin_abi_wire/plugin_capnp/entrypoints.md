# bookclerk_plugin_abi_wire::plugin_capnp::entrypoints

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

#### Reader::get_event_consumer

```rust
pub fn get_event_consumer(self) -> Result<Client>
```

#### Reader::has_event_consumer

```rust
pub fn has_event_consumer(&self) -> bool
```

#### Reader::get_job_runner

```rust
pub fn get_job_runner(self) -> Result<Client>
```

#### Reader::has_job_runner

```rust
pub fn has_job_runner(&self) -> bool
```

#### Reader::get_storefront

```rust
pub fn get_storefront(self) -> Result<Client>
```

#### Reader::has_storefront

```rust
pub fn has_storefront(&self) -> bool
```

#### Reader::get_storage

```rust
pub fn get_storage(self) -> Result<Client>
```

#### Reader::has_storage

```rust
pub fn has_storage(&self) -> bool
```

#### Reader::get_database_adapter

```rust
pub fn get_database_adapter(self) -> Result<Client>
```

#### Reader::has_database_adapter

```rust
pub fn has_database_adapter(&self) -> bool
```

#### Reader::get_remote_library

```rust
pub fn get_remote_library(self) -> Result<Client>
```

#### Reader::has_remote_library

```rust
pub fn has_remote_library(&self) -> bool
```

#### Reader::get_cli

```rust
pub fn get_cli(self) -> Result<Client>
```

#### Reader::has_cli

```rust
pub fn has_cli(&self) -> bool
```

#### Reader::get_oidc

```rust
pub fn get_oidc(self) -> Result<Client>
```

#### Reader::has_oidc

```rust
pub fn has_oidc(&self) -> bool
```

#### Reader::get_queue_consumer

```rust
pub fn get_queue_consumer(self) -> Result<Client>
```

#### Reader::has_queue_consumer

```rust
pub fn has_queue_consumer(&self) -> bool
```

#### Reader::get_scheduled_handler

```rust
pub fn get_scheduled_handler(self) -> Result<Client>
```

#### Reader::has_scheduled_handler

```rust
pub fn has_scheduled_handler(&self) -> bool
```

#### Reader::get_metadata

```rust
pub fn get_metadata(self) -> Result<Client>
```

#### Reader::has_metadata

```rust
pub fn has_metadata(&self) -> bool
```

#### Reader::get_media_download

```rust
pub fn get_media_download(self) -> Result<Client>
```

#### Reader::has_media_download

```rust
pub fn has_media_download(&self) -> bool
```

#### Reader::get_socket_handler

```rust
pub fn get_socket_handler(self) -> Result<Client>
```

#### Reader::has_socket_handler

```rust
pub fn has_socket_handler(&self) -> bool
```

#### Reader::get_metadata_files

```rust
pub fn get_metadata_files(self) -> Result<Client>
```

#### Reader::has_metadata_files

```rust
pub fn has_metadata_files(&self) -> bool
```

#### Reader::get_notifier

```rust
pub fn get_notifier(self) -> Result<Client>
```

#### Reader::has_notifier

```rust
pub fn has_notifier(&self) -> bool
```

#### Reader::get_ingress

```rust
pub fn get_ingress(self) -> Result<Client>
```

#### Reader::has_ingress

```rust
pub fn has_ingress(&self) -> bool
```

#### Reader::get_ai

```rust
pub fn get_ai(self) -> Result<Client>
```

#### Reader::has_ai

```rust
pub fn has_ai(&self) -> bool
```

#### Reader::get_webhook_handler

```rust
pub fn get_webhook_handler(self) -> Result<Client>
```

#### Reader::has_webhook_handler

```rust
pub fn has_webhook_handler(&self) -> bool
```

#### Reader::get_provisioning

```rust
pub fn get_provisioning(self) -> Result<Client>
```

#### Reader::has_provisioning

```rust
pub fn has_provisioning(&self) -> bool
```

#### Reader::get_observability_destination

```rust
pub fn get_observability_destination(self) -> Result<Client>
```

#### Reader::has_observability_destination

```rust
pub fn has_observability_destination(&self) -> bool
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

#### Builder::get_event_consumer

```rust
pub fn get_event_consumer(self) -> Result<Client>
```

#### Builder::set_event_consumer

```rust
pub fn set_event_consumer(&mut self, value: Client)
```

#### Builder::has_event_consumer

```rust
pub fn has_event_consumer(&self) -> bool
```

#### Builder::get_job_runner

```rust
pub fn get_job_runner(self) -> Result<Client>
```

#### Builder::set_job_runner

```rust
pub fn set_job_runner(&mut self, value: Client)
```

#### Builder::has_job_runner

```rust
pub fn has_job_runner(&self) -> bool
```

#### Builder::get_storefront

```rust
pub fn get_storefront(self) -> Result<Client>
```

#### Builder::set_storefront

```rust
pub fn set_storefront(&mut self, value: Client)
```

#### Builder::has_storefront

```rust
pub fn has_storefront(&self) -> bool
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

#### Builder::get_database_adapter

```rust
pub fn get_database_adapter(self) -> Result<Client>
```

#### Builder::set_database_adapter

```rust
pub fn set_database_adapter(&mut self, value: Client)
```

#### Builder::has_database_adapter

```rust
pub fn has_database_adapter(&self) -> bool
```

#### Builder::get_remote_library

```rust
pub fn get_remote_library(self) -> Result<Client>
```

#### Builder::set_remote_library

```rust
pub fn set_remote_library(&mut self, value: Client)
```

#### Builder::has_remote_library

```rust
pub fn has_remote_library(&self) -> bool
```

#### Builder::get_cli

```rust
pub fn get_cli(self) -> Result<Client>
```

#### Builder::set_cli

```rust
pub fn set_cli(&mut self, value: Client)
```

#### Builder::has_cli

```rust
pub fn has_cli(&self) -> bool
```

#### Builder::get_oidc

```rust
pub fn get_oidc(self) -> Result<Client>
```

#### Builder::set_oidc

```rust
pub fn set_oidc(&mut self, value: Client)
```

#### Builder::has_oidc

```rust
pub fn has_oidc(&self) -> bool
```

#### Builder::get_queue_consumer

```rust
pub fn get_queue_consumer(self) -> Result<Client>
```

#### Builder::set_queue_consumer

```rust
pub fn set_queue_consumer(&mut self, value: Client)
```

#### Builder::has_queue_consumer

```rust
pub fn has_queue_consumer(&self) -> bool
```

#### Builder::get_scheduled_handler

```rust
pub fn get_scheduled_handler(self) -> Result<Client>
```

#### Builder::set_scheduled_handler

```rust
pub fn set_scheduled_handler(&mut self, value: Client)
```

#### Builder::has_scheduled_handler

```rust
pub fn has_scheduled_handler(&self) -> bool
```

#### Builder::get_metadata

```rust
pub fn get_metadata(self) -> Result<Client>
```

#### Builder::set_metadata

```rust
pub fn set_metadata(&mut self, value: Client)
```

#### Builder::has_metadata

```rust
pub fn has_metadata(&self) -> bool
```

#### Builder::get_media_download

```rust
pub fn get_media_download(self) -> Result<Client>
```

#### Builder::set_media_download

```rust
pub fn set_media_download(&mut self, value: Client)
```

#### Builder::has_media_download

```rust
pub fn has_media_download(&self) -> bool
```

#### Builder::get_socket_handler

```rust
pub fn get_socket_handler(self) -> Result<Client>
```

#### Builder::set_socket_handler

```rust
pub fn set_socket_handler(&mut self, value: Client)
```

#### Builder::has_socket_handler

```rust
pub fn has_socket_handler(&self) -> bool
```

#### Builder::get_metadata_files

```rust
pub fn get_metadata_files(self) -> Result<Client>
```

#### Builder::set_metadata_files

```rust
pub fn set_metadata_files(&mut self, value: Client)
```

#### Builder::has_metadata_files

```rust
pub fn has_metadata_files(&self) -> bool
```

#### Builder::get_notifier

```rust
pub fn get_notifier(self) -> Result<Client>
```

#### Builder::set_notifier

```rust
pub fn set_notifier(&mut self, value: Client)
```

#### Builder::has_notifier

```rust
pub fn has_notifier(&self) -> bool
```

#### Builder::get_ingress

```rust
pub fn get_ingress(self) -> Result<Client>
```

#### Builder::set_ingress

```rust
pub fn set_ingress(&mut self, value: Client)
```

#### Builder::has_ingress

```rust
pub fn has_ingress(&self) -> bool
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

#### Builder::get_webhook_handler

```rust
pub fn get_webhook_handler(self) -> Result<Client>
```

#### Builder::set_webhook_handler

```rust
pub fn set_webhook_handler(&mut self, value: Client)
```

#### Builder::has_webhook_handler

```rust
pub fn has_webhook_handler(&self) -> bool
```

#### Builder::get_provisioning

```rust
pub fn get_provisioning(self) -> Result<Client>
```

#### Builder::set_provisioning

```rust
pub fn set_provisioning(&mut self, value: Client)
```

#### Builder::has_provisioning

```rust
pub fn has_provisioning(&self) -> bool
```

#### Builder::get_observability_destination

```rust
pub fn get_observability_destination(self) -> Result<Client>
```

#### Builder::set_observability_destination

```rust
pub fn set_observability_destination(&mut self, value: Client)
```

#### Builder::has_observability_destination

```rust
pub fn has_observability_destination(&self) -> bool
```

Implements: `From<Builder<'a>>`, `From<StructBuilder<'a>>`, `FromPointerBuilder<'a>`, `HasStructSize`, `HasTypeId`, `ImbueMut<'a>`

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

#### Pipeline::get_event_consumer

```rust
pub fn get_event_consumer(&self) -> Client
```

#### Pipeline::get_job_runner

```rust
pub fn get_job_runner(&self) -> Client
```

#### Pipeline::get_storefront

```rust
pub fn get_storefront(&self) -> Client
```

#### Pipeline::get_storage

```rust
pub fn get_storage(&self) -> Client
```

#### Pipeline::get_database_adapter

```rust
pub fn get_database_adapter(&self) -> Client
```

#### Pipeline::get_remote_library

```rust
pub fn get_remote_library(&self) -> Client
```

#### Pipeline::get_cli

```rust
pub fn get_cli(&self) -> Client
```

#### Pipeline::get_oidc

```rust
pub fn get_oidc(&self) -> Client
```

#### Pipeline::get_queue_consumer

```rust
pub fn get_queue_consumer(&self) -> Client
```

#### Pipeline::get_scheduled_handler

```rust
pub fn get_scheduled_handler(&self) -> Client
```

#### Pipeline::get_metadata

```rust
pub fn get_metadata(&self) -> Client
```

#### Pipeline::get_media_download

```rust
pub fn get_media_download(&self) -> Client
```

#### Pipeline::get_socket_handler

```rust
pub fn get_socket_handler(&self) -> Client
```

#### Pipeline::get_metadata_files

```rust
pub fn get_metadata_files(&self) -> Client
```

#### Pipeline::get_notifier

```rust
pub fn get_notifier(&self) -> Client
```

#### Pipeline::get_ingress

```rust
pub fn get_ingress(&self) -> Client
```

#### Pipeline::get_ai

```rust
pub fn get_ai(&self) -> Client
```

#### Pipeline::get_webhook_handler

```rust
pub fn get_webhook_handler(&self) -> Client
```

#### Pipeline::get_provisioning

```rust
pub fn get_provisioning(&self) -> Client
```

#### Pipeline::get_observability_destination

```rust
pub fn get_observability_destination(&self) -> Client
```

Implements: `FromTypelessPipeline`
