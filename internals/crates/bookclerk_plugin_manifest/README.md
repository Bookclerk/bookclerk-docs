# bookclerk_plugin_manifest

`plugin.toml` schema — parse, validate, and canonical format.

This crate is the Rust projection of the install-time plugin descriptor.
It is shared by the host (`bookclerk-plugin-host`), the workerd launcher
(`bookclerk-workerd`), and the Rust guest SDK author tools (`check` /
`fmt`). Language SDKs (TypeScript / Python) validate against the committed
JSON Schema in [`PLUGIN_TOML_SCHEMA_JSON`](#plugin_toml_schema_json) (`schema/plugin-toml.json`),
which must stay in sync with the types here.

## Audience

- **Host / launcher authors** — parse manifests at discovery, build
  [`EgressPolicy`](egress.md#egresspolicy) for isolate injection, map network + OAuth bindings to
  jail policy via [`PluginManifest::jail_network_need`](types.md#pluginmanifestjail_network_need).
- **Plugin authors / SDK tools** — validate and pretty-print `plugin.toml`
  without pulling host dependencies.

## Modules

| Module | Responsibility |
| --- | --- |
| [`cron`](cron.md) | Five-field UTC cron schedules for `[triggers] crons` |
| [`egress`](egress.md) | Hostname allowlist policy, IDNA normalization, Pyodide hosts |
| [`error`](error.md) | Parse / validate error type |
| [`fmt`](fmt.md) | Canonical TOML serialization for `fmt --check` |
| [`id`](id.md) | Strict plugin id grammar |
| [`description`](description.md) | One-line `description` text validation |
| [`logo`](logo.md) | Remote URL vs embedded path logo validation |
| [`scope`](scope.md) | Consent scopes and the ones a manifest asks for |
| [`types`](types.md) | `PluginManifest` and nested capability / workerd tables |
| [`workerd_contract`](workerd_contract.md) | Compatibility date, Python flag allowlist, module extensions |

Product narrative: `docs/plugins/README.md` (network consent, egress matching,
packaging). ABI contract: `bookclerk-plugin-abi`.

## Examples

```rust
use bookclerk_plugin_manifest::parse;

let manifest = parse(r#"
api_version = 3
id = "echo"
runtime = "native"
command = "./echo"
entrypoints = ["cli"]

[capabilities.network]
mode = "deny"
"#).expect("valid plugin.toml");
assert_eq!(manifest.id, "echo");
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`parse`](#parse) | function | Parses and validates a `plugin.toml` document. |
| [`PLUGIN_TOML_SCHEMA_JSON`](#plugin_toml_schema_json) | constant | Embedded JSON Schema text for authoring tools (`check` in TS/Python SDKs). |

## Re-exports

- [`address::address_allowed`](address.md#address_allowed)
- [`address::canonical_ip`](address.md#canonical_ip)
- [`address::is_local_network`](address.md#is_local_network)
- [`address::is_public_internet`](address.md#is_public_internet)
- [`address::is_restricted_hostname`](address.md#is_restricted_hostname)
- [`address::workerd_network_allow`](address.md#workerd_network_allow)
- [`address::CidrGrant`](address.md#cidrgrant)
- [`account_permissions::AccountPermissionManifest`](account_permissions.md#accountpermissionmanifest)
- [`account_permissions::MAX_ACCOUNT_PERMISSIONS`](account_permissions.md#max_account_permissions)
- [`account_permissions::MAX_ACCOUNT_PERMISSION_DESCRIPTION_CHARS`](account_permissions.md#max_account_permission_description_chars)
- [`account_permissions::MAX_ACCOUNT_PERMISSION_TITLE_CHARS`](account_permissions.md#max_account_permission_title_chars)
- [`bindings::ActivityBindings`](bindings.md#activitybindings)
- [`bindings::BindingAsk`](bindings.md#bindingask)
- [`bindings::BindingRow`](bindings.md#bindingrow)
- [`bindings::BindingsManifest`](bindings.md#bindingsmanifest)
- [`bindings::DiscoverBindings`](bindings.md#discoverbindings)
- [`bindings::IdentityBindingRow`](bindings.md#identitybindingrow)
- [`bindings::LibraryBindings`](bindings.md#librarybindings)
- [`cron::CronError`](cron.md#cronerror)
- [`cron::CronSchedule`](cron.md#cronschedule)
- [`cron::UnixMinute`](cron.md#unixminute)
- [`cron::MAX_CRON_SOURCE_BYTES`](cron.md#max_cron_source_bytes)
- [`description::validate_description`](description.md#validate_description)
- [`description::MAX_DESCRIPTION_CHARS`](description.md#max_description_chars)
- [`egress::consent_domains_for`](egress.md#consent_domains_for)
- [`egress::host_matches`](egress.md#host_matches)
- [`egress::host_user_agent`](egress.md#host_user_agent)
- [`egress::manifest_needs_python`](egress.md#manifest_needs_python)
- [`egress::normalize_domain_pattern`](egress.md#normalize_domain_pattern)
- [`egress::normalize_hostname`](egress.md#normalize_hostname)
- [`egress::normalize_local_name`](egress.md#normalize_local_name)
- [`egress::normalize_media_host`](egress.md#normalize_media_host)
- [`egress::normalize_own_user_agent_host`](egress.md#normalize_own_user_agent_host)
- [`egress::normalize_tcp_host`](egress.md#normalize_tcp_host)
- [`egress::split_domain_entry`](egress.md#split_domain_entry)
- [`egress::with_python_runtime_hosts`](egress.md#with_python_runtime_hosts)
- [`egress::EgressPolicy`](egress.md#egresspolicy)
- [`egress::PendingSettingDestination`](egress.md#pendingsettingdestination)
- [`egress::TcpGrant`](egress.md#tcpgrant)
- [`egress::ANY_PUBLIC_HOST`](egress.md#any_public_host)
- [`egress::DEFAULT_MAX_REDIRECTS`](egress.md#default_max_redirects)
- [`egress::FETCH_DEFAULT_PORTS`](egress.md#fetch_default_ports)
- [`egress::HOST_USER_AGENT_URL`](egress.md#host_user_agent_url)
- [`egress::PYODIDE_EGRESS_HOSTS`](egress.md#pyodide_egress_hosts)
- [`error::Error`](error.md#error)
- [`error::Result`](error.md#result)
- [`fmt::format_manifest`](fmt.md#format_manifest)
- [`host_paths::protected_in`](host_paths.md#protected_in)
- [`host_paths::HostPath`](host_paths.md#hostpath)
- [`host_paths::HostPathRoot`](host_paths.md#hostpathroot)
- [`host_paths::MAX_HOST_FILE_TARGET_LEN`](host_paths.md#max_host_file_target_len)
- [`host_paths::MAX_HOST_PATH_LEN`](host_paths.md#max_host_path_len)
- [`host_paths::PROTECTED_HOME_PATHS`](host_paths.md#protected_home_paths)
- [`host_paths::PROTECTED_UNIX_PATHS`](host_paths.md#protected_unix_paths)
- [`host_paths::PROTECTED_WINDOWS_PATHS`](host_paths.md#protected_windows_paths)
- [`host_paths::UNPROTECTED_UNIX_HOLES`](host_paths.md#unprotected_unix_holes)
- [`id::validate_plugin_id`](id.md#validate_plugin_id)
- [`link_codes::LinkCodeKindManifest`](link_codes.md#linkcodekindmanifest)
- [`link_codes::LinkCodesManifest`](link_codes.md#linkcodesmanifest)
- [`link_codes::MAX_LINK_CODE_HINT_CHARS`](link_codes.md#max_link_code_hint_chars)
- [`link_codes::MAX_LINK_CODE_NAME_CHARS`](link_codes.md#max_link_code_name_chars)
- [`logo::embedded_logo_api_path`](logo.md#embedded_logo_api_path)
- [`logo::logo_content_type`](logo.md#logo_content_type)
- [`logo::validate_logo`](logo.md#validate_logo)
- [`logo::LogoKind`](logo.md#logokind)
- [`logo::LOGO_EXTENSIONS`](logo.md#logo_extensions)
- [`logo::MAX_EMBEDDED_LOGO_BYTES`](logo.md#max_embedded_logo_bytes)
- [`media_address::MediaAddresses`](media_address.md#mediaaddresses)
- [`scope::event_access`](scope.md#event_access)
- [`scope::event_identity_fields`](scope.md#event_identity_fields)
- [`scope::scope_granted`](scope.md#scope_granted)
- [`scope::validate_publisher_key`](scope.md#validate_publisher_key)
- [`scope::EventAccess`](scope.md#eventaccess)
- [`scope::IdentityRequest`](scope.md#identityrequest)
- [`scope::Scope`](scope.md#scope)
- [`scope::ScopeAccess`](scope.md#scopeaccess-1)
- [`scope::ScopeArea`](scope.md#scopearea-1)
- [`scope::ScopeRequest`](scope.md#scoperequest)
- [`scope::MAX_PUBLISHER_KEY_BYTES`](scope.md#max_publisher_key_bytes)
- [`setting_network::derive_setting_destination`](setting_network.md#derive_setting_destination)
- [`setting_network::DestinationScope`](setting_network.md#destinationscope)
- [`setting_network::SettingDestination`](setting_network.md#settingdestination)
- [`setting_network::SettingDestinationError`](setting_network.md#settingdestinationerror)
- [`webhooks::is_valid_webhook_name`](../bookclerk_plugin_abi/webhooks.md#is_valid_webhook_name)
- [`webhooks::validate_webhooks`](webhooks.md#validate_webhooks)
- [`webhooks::Ed25519Signature`](webhooks.md#ed25519signature)
- [`webhooks::HmacSignature`](webhooks.md#hmacsignature)
- [`webhooks::SignatureEncoding`](webhooks.md#signatureencoding)
- [`webhooks::WebhookManifest`](webhooks.md#webhookmanifest)
- [`webhooks::WebhookSignature`](webhooks.md#webhooksignature)
- [`webhooks::DEFAULT_WEBHOOK_MAX_BODY_BYTES`](webhooks.md#default_webhook_max_body_bytes)
- [`webhooks::DEFAULT_WEBHOOK_RATE_PER_MINUTE`](webhooks.md#default_webhook_rate_per_minute)
- [`webhooks::DEFAULT_WEBHOOK_RESPONSE_MS`](webhooks.md#default_webhook_response_ms)
- [`webhooks::DEFAULT_WEBHOOK_RETENTION_SECS`](webhooks.md#default_webhook_retention_secs)
- [`webhooks::DEFAULT_WEBHOOK_TIMESTAMP_TOLERANCE_SECS`](webhooks.md#default_webhook_timestamp_tolerance_secs)
- [`webhooks::MAX_WEBHOOKS`](webhooks.md#max_webhooks)
- [`webhooks::MAX_WEBHOOK_BODY_BYTES`](webhooks.md#max_webhook_body_bytes)
- [`webhooks::MAX_WEBHOOK_HEADERS`](webhooks.md#max_webhook_headers)
- [`webhooks::MAX_WEBHOOK_RATE_PER_MINUTE`](webhooks.md#max_webhook_rate_per_minute)
- [`webhooks::MAX_WEBHOOK_RESPONSE_MS`](webhooks.md#max_webhook_response_ms)
- [`webhooks::MAX_WEBHOOK_RETENTION_SECS`](webhooks.md#max_webhook_retention_secs)
- [`webhooks::MAX_WEBHOOK_TIMESTAMP_TOLERANCE_SECS`](webhooks.md#max_webhook_timestamp_tolerance_secs)
- [`webhooks::MIN_WEBHOOK_RESPONSE_MS`](webhooks.md#min_webhook_response_ms)
- [`webhooks::WEBHOOKS_BINDING`](webhooks.md#webhooks_binding)
- [`workerd_contract::apply_author_compatibility_date`](workerd_contract.md#apply_author_compatibility_date)
- [`workerd_contract::module_load_key`](workerd_contract.md#module_load_key)
- [`workerd_contract::validate_author_compatibility_date`](workerd_contract.md#validate_author_compatibility_date)
- [`workerd_contract::validate_author_compatibility_flags`](workerd_contract.md#validate_author_compatibility_flags)
- [`workerd_contract::validate_module_declarations`](workerd_contract.md#validate_module_declarations)
- [`workerd_contract::workerd_module_is_embedded`](workerd_contract.md#workerd_module_is_embedded)
- [`workerd_contract::AppliedCompatibilityDate`](workerd_contract.md#appliedcompatibilitydate)
- [`workerd_contract::PYTHON_COMPATIBILITY_FLAGS`](workerd_contract.md#python_compatibility_flags)
- [`workerd_contract::WORKERD_PIN_COMPAT_DATE`](workerd_contract.md#workerd_pin_compat_date)
- [`bookclerk_plugin_abi::Entrypoint`](../bookclerk_plugin_abi_wire/generated.md#entrypoint)
- [`bookclerk_plugin_abi::EventConsumerSpec`](../bookclerk_plugin_abi_wire/generated.md#eventconsumerspec)
- [`bookclerk_plugin_abi::PluginCapabilities`](../bookclerk_plugin_abi_wire/generated.md#plugincapabilities)
- [`types::ALL_ENTRYPOINTS`](types.md#all_entrypoints)
- [`types::REGISTRY_ENTRYPOINTS`](types.md#registry_entrypoints)
- [`types::entrypoint_family`](types.md#entrypoint_family)
- [`types::PluginFamily`](types.md#pluginfamily)
- [`types::PluginRuntimeKind`](types.md#pluginruntimekind)
- [`types::CredentialSharing`](types.md#credentialsharing)
- [`types::MediaManifest`](types.md#mediamanifest)
- [`types::MAX_SOURCE_ID_LABELS`](types.md#max_source_id_labels)
- [`types::SourceIdsManifest`](types.md#sourceidsmanifest)
- [`types::MAX_DOWNLOADS_PER_DAY`](types.md#max_downloads_per_day)
- [`types::MAX_MIN_GAP_SECONDS`](types.md#max_min_gap_seconds)
- [`types::MAX_COOLDOWN_SECONDS`](types.md#max_cooldown_seconds)
- [`types::AcquireManifest`](types.md#acquiremanifest)
- [`types::MAX_METADATA_UNITS_PER_DAY`](types.md#max_metadata_units_per_day)
- [`types::MAX_METADATA_CALL_UNITS`](types.md#max_metadata_call_units)
- [`types::DEFAULT_METADATA_DAILY_SHARE_PERCENT`](types.md#default_metadata_daily_share_percent)
- [`types::MetadataAccountUse`](types.md#metadataaccountuse)
- [`types::MetadataCallUnits`](types.md#metadatacallunits)
- [`types::MetadataManifest`](types.md#metadatamanifest)
- [`types::MetadataMethod`](types.md#metadatamethod)
- [`types::MetadataBudget`](types.md#metadatabudget)
- [`types::IngressManifest`](types.md#ingressmanifest)
- [`types::IngressKind`](types.md#ingresskind)
- [`types::MAX_PROVISIONING_TOKEN_URL_BYTES`](types.md#max_provisioning_token_url_bytes)
- [`types::MAX_PROVISIONING_PERMISSIONS`](types.md#max_provisioning_permissions)
- [`types::MAX_PROVISIONING_PERMISSION_CHARS`](types.md#max_provisioning_permission_chars)
- [`types::ProvisioningManifest`](types.md#provisioningmanifest)
- [`types::ProvisionGrantType`](types.md#provisiongranttype)
- [`types::MIN_OBSERVABILITY_BATCH_BYTES`](types.md#min_observability_batch_bytes)
- [`types::MAX_OBSERVABILITY_BATCH_RECORDS`](types.md#max_observability_batch_records)
- [`types::MIN_OBSERVABILITY_RECORD_BYTES`](types.md#min_observability_record_bytes)
- [`types::MAX_OBSERVABILITY_FLUSH_SECONDS`](types.md#max_observability_flush_seconds)
- [`types::ObservabilitySignalKind`](types.md#observabilitysignalkind)
- [`types::ObservabilityEncodingKind`](types.md#observabilityencodingkind)
- [`types::TemporalityKind`](types.md#temporalitykind)
- [`types::HistogramKind`](types.md#histogramkind)
- [`types::ObservabilityManifest`](types.md#observabilitymanifest)
- [`types::MetadataFilesManifest`](types.md#metadatafilesmanifest)
- [`types::MetadataFileDialectManifest`](types.md#metadatafiledialectmanifest)
- [`types::NotifierDestination`](types.md#notifierdestination)
- [`types::NotifierFormat`](types.md#notifierformat)
- [`types::MAX_NOTIFIER_ADDRESS_FIELDS`](types.md#max_notifier_address_fields)
- [`types::MAX_NOTIFICATION_TYPES`](types.md#max_notification_types)
- [`types::NotifierManifest`](types.md#notifiermanifest)
- [`types::NotifierAddressField`](types.md#notifieraddressfield)
- [`types::NotificationsManifest`](types.md#notificationsmanifest)
- [`types::NotificationTypeManifest`](types.md#notificationtypemanifest)
- [`types::AiManifest`](types.md#aimanifest)
- [`types::KNOWN_NOTIFICATION_HOSTS`](types.md#known_notification_hosts)
- [`types::SMTP_PORTS`](types.md#smtp_ports)
- [`types::reaches_notification_host`](types.md#reaches_notification_host)
- [`types::NetworkMode`](types.md#networkmode)
- [`types::TcpCapability`](types.md#tcpcapability)
- [`types::NetworkCapabilities`](types.md#networkcapabilities)
- [`types::MAX_OWN_USER_AGENT_REASON_CHARS`](types.md#max_own_user_agent_reason_chars)
- [`types::MAX_OWN_USER_AGENT_HOSTS`](types.md#max_own_user_agent_hosts)
- [`types::OwnUserAgent`](types.md#ownuseragent)
- [`types::MAX_DATABASE_BINDINGS`](types.md#max_database_bindings)
- [`types::MAX_DATABASE_BINDING_NAME_LEN`](types.md#max_database_binding_name_len)
- [`types::is_valid_database_binding_name`](types.md#is_valid_database_binding_name)
- [`types::MAX_BUCKET_BINDINGS`](types.md#max_bucket_bindings)
- [`types::BindingCapabilities`](types.md#bindingcapabilities)
- [`types::DatabaseBindingManifest`](types.md#databasebindingmanifest)
- [`types::BucketManifest`](types.md#bucketmanifest)
- [`types::MAX_METRICS_DATASETS`](types.md#max_metrics_datasets)
- [`types::MAX_DATASET_FIELDS`](types.md#max_dataset_fields)
- [`types::MAX_DATASET_NAME_LEN`](types.md#max_dataset_name_len)
- [`types::MAX_DATASET_UNIT_LEN`](types.md#max_dataset_unit_len)
- [`types::DATASET_POINTS_METRIC`](types.md#dataset_points_metric)
- [`types::MetricsManifest`](types.md#metricsmanifest)
- [`types::MetricsDatasetManifest`](types.md#metricsdatasetmanifest)
- [`types::DatasetDoubleManifest`](types.md#datasetdoublemanifest)
- [`types::DatasetAggregation`](types.md#datasetaggregation)
- [`types::is_valid_dataset_name`](types.md#is_valid_dataset_name)
- [`types::NamedBinding`](types.md#namedbinding)
- [`types::KvNamespaceManifest`](types.md#kvnamespacemanifest)
- [`types::DEFAULT_KV_MAX_VALUE_BYTES`](types.md#default_kv_max_value_bytes)
- [`types::MAX_KV_VALUE_BYTES`](types.md#max_kv_value_bytes)
- [`types::DEFAULT_KV_MAX_KEYS`](types.md#default_kv_max_keys)
- [`types::MAX_KV_KEYS`](types.md#max_kv_keys)
- [`types::DEFAULT_SECRETS_BINDING`](types.md#default_secrets_binding)
- [`types::DEFAULT_WORK_FS_BINDING`](types.md#default_work_fs_binding)
- [`types::DEFAULT_OAUTH_BINDING`](types.md#default_oauth_binding)
- [`types::DEFAULT_SOCKETS_BINDING`](types.md#default_sockets_binding)
- [`types::NOTIFY_BINDING`](types.md#notify_binding)
- [`types::AI_BINDING`](types.md#ai_binding)
- [`types::LIBRARY_BINDING`](types.md#library_binding)
- [`types::DISCOVER_BINDING`](types.md#discover_binding)
- [`types::ACTIVITY_BINDING`](types.md#activity_binding)
- [`types::PATRONS_BINDING`](types.md#patrons_binding)
- [`types::DEFAULT_KV_BINDING`](types.md#default_kv_binding)
- [`types::DEFAULT_EVENTS_BINDING`](types.md#default_events_binding)
- [`types::CONFIG_BINDING`](types.md#config_binding)
- [`types::NETWORK_BINDING`](types.md#network_binding)
- [`types::MAX_CRON_TRIGGERS`](types.md#max_cron_triggers)
- [`types::TriggersManifest`](types.md#triggersmanifest)
- [`types::CapabilitiesManifest`](types.md#capabilitiesmanifest)
- [`types::MAX_MEDIA_HOSTS`](types.md#max_media_hosts)
- [`types::HOST_ENV_BINDING`](types.md#host_env_binding)
- [`types::HOST_FILES_BINDING`](types.md#host_files_binding)
- [`types::MAX_HOST_ENV_NAMES`](types.md#max_host_env_names)
- [`types::MAX_HOST_ENV_NAME_LEN`](types.md#max_host_env_name_len)
- [`types::MAX_HOST_FILE_PATHS`](types.md#max_host_file_paths)
- [`types::MAX_HOST_FILE_PATH_LEN`](types.md#max_host_file_path_len)
- [`types::RESERVED_HOST_ENV_PREFIX`](types.md#reserved_host_env_prefix)
- [`types::HOST_ENV_PLUGIN_PREFIX`](types.md#host_env_plugin_prefix)
- [`types::host_env_variable`](types.md#host_env_variable)
- [`types::HostEnvCapability`](types.md#hostenvcapability)
- [`types::HostFilesCapability`](types.md#hostfilescapability)
- [`types::MediaHostsCapability`](types.md#mediahostscapability)
- [`types::is_valid_host_env_name`](types.md#is_valid_host_env_name)
- [`types::is_valid_host_file_path`](types.md#is_valid_host_file_path)
- [`types::EventConsumer`](types.md#eventconsumer)
- [`types::EventProducer`](types.md#eventproducer)
- [`types::EventsManifest`](types.md#eventsmanifest)
- [`types::HOST_EVENT_TYPES`](types.md#host_event_types)
- [`types::is_host_event_type`](types.md#is_host_event_type)
- [`types::MAX_QUEUE_NAME_LEN`](types.md#max_queue_name_len)
- [`types::RESERVED_QUEUE_PREFIXES`](types.md#reserved_queue_prefixes)
- [`types::DEFAULT_QUEUE_MAX_BATCH_SIZE`](types.md#default_queue_max_batch_size)
- [`types::MAX_QUEUE_BATCH_SIZE`](types.md#max_queue_batch_size)
- [`types::DEFAULT_QUEUE_MAX_BATCH_TIMEOUT_SECS`](types.md#default_queue_max_batch_timeout_secs)
- [`types::MAX_QUEUE_BATCH_TIMEOUT_SECS`](types.md#max_queue_batch_timeout_secs)
- [`types::DEFAULT_QUEUE_MAX_RETRIES`](types.md#default_queue_max_retries)
- [`types::MAX_QUEUE_RETRIES`](types.md#max_queue_retries)
- [`types::MAX_QUEUE_RETRY_DELAY_SECS`](types.md#max_queue_retry_delay_secs)
- [`types::MIN_MESSAGE_RETENTION_SECS`](types.md#min_message_retention_secs)
- [`types::MAX_MESSAGE_RETENTION_SECS`](types.md#max_message_retention_secs)
- [`types::is_valid_queue_name`](types.md#is_valid_queue_name)
- [`types::is_reserved_queue_name`](types.md#is_reserved_queue_name)
- [`types::QueuesManifest`](types.md#queuesmanifest)
- [`types::QueueProducer`](types.md#queueproducer)
- [`types::QueueConsumer`](types.md#queueconsumer)
- [`types::WorkerdRuntimeManifest`](types.md#workerdruntimemanifest)
- [`types::WorkerdLimits`](types.md#workerdlimits)
- [`types::EffectiveWorkerdLimits`](types.md#effectiveworkerdlimits)
- [`types::ModuleSpec`](types.md#modulespec)
- [`types::PluginManifest`](types.md#pluginmanifest)
- [`types::ThemeManifest`](types.md#thememanifest)
- [`types::OidcManifest`](types.md#oidcmanifest)
- [`types::OidcClientToml`](types.md#oidcclienttoml)
- [`types::MAX_EVENT_PUBLISHERS`](types.md#max_event_publishers)
- [`types::JailNetworkNeed`](types.md#jailnetworkneed)

## Modules

- [`account_permissions`](account_permissions.md): `[[account_permissions]]`: the outside services a storefront may ask a store account's owner to allow (`docs/plugins/manifest.md`).
- [`address`](address.md): Address-space policy independent of hostname matching.
- [`bindings`](bindings.md): `[bindings]`: what a plugin looks up and changes through its `LIBRARY`, `ACTIVITY`, `DISCOVER` and `PATRONS` bindings, and why (`docs/adr/plugin-activity-bindings.md`, `docs/adr/plugin-library-bindings.md`).
- [`cron`](cron.md): Five-field cron schedules for `[triggers] crons` (Workers `scheduled`).
- [`description`](description.md): Plugin description validation: one short line of plain text.
- [`egress`](egress.md): Shared host/egress allowlist policy (workerd JS bridge + native mediator).
- [`error`](error.md): Manifest parse and semantic-validation errors.
- [`fmt`](fmt.md): Canonical `plugin.toml` formatting for SDK `fmt` / `fmt --check`.
- [`host_paths`](host_paths.md): Where a `[capabilities.host_files]` path points, and the places no plugin may read on any operating system.
- [`id`](id.md): Display-alias grammar shared by manifest parse, host registry, and SDKs.
- [`link_codes`](link_codes.md): `[link_codes]`: the link codes a plugin takes (`docs/adr/plugin-link-codes.md`).
- [`logo`](logo.md): Plugin logo validation: remote `http(s)` URL or relative image path.
- [`media_address`](media_address.md): Which cover, picture and sample addresses a plugin may name.
- [`scope`](scope.md): Consent scopes: the names an Administrator approves for what a plugin may read and change.
- [`setting_network`](setting_network.md): Network destinations named by plugin settings.
- [`types`](types.md): `plugin.toml` types: manifest root and nested capability / workerd tables.
- [`webhooks`](webhooks.md): `[[webhooks]]`: inbound HTTP endpoints the host serves for a plugin.
- [`workerd_contract`](workerd_contract.md): Author compatibility date, flag allowlist, and module-extension rules.

## Functions

### parse

```rust
pub fn parse(text: &str) -> Result<PluginManifest>
```

Parses and validates a `plugin.toml` document.

Equivalent to [`PluginManifest::parse`]: deserializes TOML then runs
[`PluginManifest::validate`](types.md#pluginmanifestvalidate).

#### Arguments

* `text` - Full contents of a `plugin.toml` file (UTF-8).

#### Returns

A validated [`PluginManifest`](types.md#pluginmanifest).

#### Errors

Returns [`Error::TomlDe`](error.md#error) on malformed TOML, or [`Error::Message`](error.md#error) when
semantic validation fails (id grammar, runtime requirements, network
domains, logo, and so on).

#### Examples

```rust
use bookclerk_plugin_manifest::parse;

let m = parse(r#"
api_version = 3
id = "sqlite"
runtime = "native"
command = "./bookclerk-plugin-database-sqlite"
entrypoints = ["databaseAdapter"]

[capabilities.network]
mode = "deny"
"#).unwrap();
assert_eq!(m.primary_family().as_str(), "database");
```

## Constants

### PLUGIN_TOML_SCHEMA_JSON

```rust
pub const PLUGIN_TOML_SCHEMA_JSON: &str = "{\n  \"$schema\": \"https://json-schema.org/draft/2020-12/schema\",\n  \"$id\": \"https://bookclerk.dev/schemas/plugin-toml.json\",\n  \"title\": \"BookclerkPluginToml\",\n  \"description\": \"Install descriptor for a Bookclerk plugin (plugin.toml), api_version = 3. Keys use TOML/snake_case. There is no plugin `kind`; handler family is derived from entrypoints and triggers. The `id` is a display/CLI alias, not a globally unique security identity. Durable identity is the host-computed provenance-qualified PluginKey. capabilities.network.domains is workerd-only (hostname allowlist for isolate fetch()). Native guests omit domains and declare capabilities.network.tcp for mediated connect(); ambient AF_INET is denied.\",\n  \"type\": \"object\",\n  \"additionalProperties\": false,\n  \"required\": [\"api_version\", \"id\", \"capabilities\"],\n  \"properties\": {\n    \"api_version\": { \"type\": \"integer\", \"enum\": [3] },\n    \"id\": {\n      \"type\": \"string\",\n      \"minLength\": 2,\n      \"maxLength\": 32,\n      \"pattern\": \"^[a-z0-9]+(?:_[a-z0-9]+)*$\",\n      \"description\": \"Display / CLI alias. Not globally unique and not a privilege. Lowercase letters, digits, and single underscores only (2\u{2013}32 chars); no leading/trailing or doubled `_`. When two installs share an alias, address them with a provenance-qualified PluginKey.\"\n    },\n    \"name\": { \"type\": \"string\" },\n    \"description\": {\n      \"type\": \"string\",\n      \"minLength\": 1,\n      \"maxLength\": 300,\n      \"pattern\": \"^[^\\\\u0000-\\\\u001f\\\\u007f-\\\\u009f\\\\u2028\\\\u2029]*$\",\n      \"description\": \"Optional sentence saying what the plugin is for, shown under its name in Settings: one line of plain text, at most 300 characters.\"\n    },\n    \"version\": { \"type\": \"string\" },\n    \"logo\": {\n      \"type\": \"string\",\n      \"description\": \"Optional Settings/UI logo: https:// or http:// URL (browser loads directly), or a relative image path under the plugin install root (host serves via GET /api/plugins/{id}/logo when the alias is unambiguous). Embedded paths must not contain \'..\' and must end with .png/.jpg/.jpeg/.gif/.webp/.svg/.ico.\"\n    },\n    \"runtime\": {\n      \"type\": \"string\",\n      \"enum\": [\"native\", \"workerd\", \"data\"],\n      \"default\": \"native\"\n    },\n    \"command\": { \"type\": \"string\", \"minLength\": 1 },\n    \"args\": {\n      \"type\": \"array\",\n      \"items\": { \"type\": \"string\" }\n    },\n    \"entrypoints\": {\n      \"type\": \"array\",\n      \"description\": \"Named capabilities this plugin exports from PluginWorker.open.\",\n      \"items\": {\n        \"type\": \"string\",\n        \"enum\": [\"storefront\", \"storage\", \"databaseAdapter\", \"remoteLibrary\", \"cli\", \"oidc\", \"metadata\", \"mediaDownload\", \"metadataFiles\", \"notifier\", \"ingress\", \"ai\", \"provisioning\"]\n      }\n    },\n    \"media\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"description\": \"Work kinds and edition carriers the plugin works with. Required, with non-empty works and lists, for a plugin exporting the storefront or metadata entrypoint; forbidden for every other plugin. describe() must declare the same kinds.\",\n      \"properties\": {\n        \"works\": {\n          \"type\": \"array\",\n          \"description\": \"Work kinds the plugin reports.\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"book\", \"podcast\"] }\n        },\n        \"lists\": {\n          \"type\": \"array\",\n          \"description\": \"Edition carriers the plugin reports in scans, catalog search and metadata records.\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"audio\", \"ebook\", \"print\"] }\n        },\n        \"fetches\": {\n          \"type\": \"array\",\n          \"description\": \"Edition carriers fetchTitle can deliver; a subset of lists. Storefronts only.\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"audio\", \"ebook\", \"print\"] }\n        }\n      }\n    },\n    \"source_ids\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"minProperties\": 1,\n      \"description\": \"Sources whose own public ids the plugin reports for a book, by label. The host drops a source id whose label is not declared. Only for plugins exporting the storefront, metadata or metadataFiles entrypoint. isbn, asin, oclc, lccn, olid, openlibrary, hardcover and catalog are reserved.\",\n      \"properties\": {\n        \"editions\": {\n          \"type\": \"array\",\n          \"maxItems\": 32,\n          \"uniqueItems\": true,\n          \"description\": \"Labels whose ids name an edition.\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1, \"maxLength\": 64, \"pattern\": \"^[a-z0-9_-]+$\" }\n        },\n        \"works\": {\n          \"type\": \"array\",\n          \"maxItems\": 32,\n          \"uniqueItems\": true,\n          \"description\": \"Labels whose ids name a work.\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1, \"maxLength\": 64, \"pattern\": \"^[a-z0-9_-]+$\" }\n        }\n      }\n    },\n    \"metadata_files\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"dialects\"],\n      \"description\": \"Metadata file dialects (sidecars such as metadata.json, OPF, NFO, CUE) the plugin reads and writes. Required, with at least one dialect, for a plugin exporting the metadataFiles entrypoint; forbidden for every other plugin.\",\n      \"properties\": {\n        \"dialects\": {\n          \"type\": \"array\",\n          \"minItems\": 1,\n          \"items\": { \"$ref\": \"#/$defs/MetadataFileDialect\" }\n        }\n      }\n    },\n    \"notifier\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"destinations\"],\n      \"description\": \"What a notifier sends to and in which formats. Required for a plugin exporting the notifier entrypoint; forbidden for every other plugin.\",\n      \"properties\": {\n        \"destinations\": {\n          \"type\": \"array\",\n          \"minItems\": 1,\n          \"uniqueItems\": true,\n          \"description\": \"Destination kinds: channel (one shared target the operator sets up) and personal (a patron\'s own address).\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"channel\", \"personal\"] }\n        },\n        \"account_mail\": {\n          \"type\": \"boolean\",\n          \"description\": \"Whether the plugin can carry account mail (invites, password resets, recovery). Needs a required, non-secret email address field. Defaults to false.\"\n        },\n        \"deliverability_check\": {\n          \"type\": \"boolean\",\n          \"description\": \"Whether the plugin implements checkDeliverability, so the instance\'s settings offer the operator a deliverability check. Defaults to false.\"\n        },\n        \"delivery_reports\": {\n          \"type\": \"array\",\n          \"uniqueItems\": true,\n          \"description\": \"What the plugin can report about a message after its service accepted it, through env.NOTIFY.report. Declaring any grants the NOTIFY binding. Defaults to none: the message stays accepted, never delivered.\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"delivered\", \"delayed\", \"bounced\", \"complaint\"] }\n        },\n        \"formats\": {\n          \"type\": \"array\",\n          \"minItems\": 1,\n          \"uniqueItems\": true,\n          \"contains\": { \"const\": \"text\" },\n          \"description\": \"Body formats the service shows; must include text. Defaults to [\\\"text\\\"].\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"text\", \"markdown\", \"html\"] }\n        },\n        \"address_fields\": {\n          \"type\": \"array\",\n          \"maxItems\": 16,\n          \"description\": \"Fields of a personal address; required exactly when destinations names personal, with at least one required field.\",\n          \"items\": { \"$ref\": \"#/$defs/NotifierAddressField\" }\n        }\n      }\n    },\n    \"notifications\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"description\": \"Notification types the plugin raises through env.NOTIFY. Declaring any grants the NOTIFY binding.\",\n      \"properties\": {\n        \"types\": {\n          \"type\": \"array\",\n          \"maxItems\": 64,\n          \"items\": { \"$ref\": \"#/$defs/NotificationType\" }\n        }\n      }\n    },\n    \"ingress\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"kind\"],\n      \"description\": \"How an ingress plugin serves the library publicly. Required for a plugin exporting the ingress entrypoint; forbidden for every other plugin.\",\n      \"properties\": {\n        \"kind\": {\n          \"type\": \"string\",\n          \"enum\": [\"relay\", \"direct\"],\n          \"description\": \"relay: the provider relays each request to the plugin, which hands it to the library through ORIGIN. direct: the public address points at the daemon; the plugin only keeps it current.\"\n        }\n      }\n    },\n    \"theme\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"file\"],\n      \"description\": \"Where a theme package keeps its theme. Required with runtime = \\\"data\\\"; forbidden otherwise.\",\n      \"properties\": {\n        \"file\": {\n          \"type\": \"string\",\n          \"maxLength\": 200,\n          \"pattern\": \"^(?:[A-Za-z0-9_-][A-Za-z0-9._-]*/)*[A-Za-z0-9_-][A-Za-z0-9._-]*\\\\.json$\",\n          \"description\": \"Relative path of the theme document inside the package.\"\n        }\n      }\n    },\n    \"provisioning\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"provider\", \"grants\", \"outputs\"],\n      \"description\": \"The guided setup a provisioning plugin offers. Required for a plugin exporting the provisioning entrypoint; forbidden for every other plugin.\",\n      \"properties\": {\n        \"provider\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[a-z][a-z0-9-]{0,31}$\",\n          \"description\": \"The provider the grant is for (cloudflare); the account-linking screen groups plugins by it.\"\n        },\n        \"grants\": {\n          \"type\": \"array\",\n          \"minItems\": 1,\n          \"uniqueItems\": true,\n          \"description\": \"The grants the plugin accepts.\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"api_token\"] }\n        },\n        \"token_url\": {\n          \"type\": \"string\",\n          \"pattern\": \"^https://\",\n          \"maxLength\": 2048,\n          \"description\": \"Where the operator creates a token at the provider.\"\n        },\n        \"token_permissions\": {\n          \"type\": \"array\",\n          \"maxItems\": 16,\n          \"description\": \"The permissions a pasted token needs, one line each, shown on the setup screen.\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1, \"maxLength\": 120 }\n        },\n        \"inputs\": {\n          \"type\": \"array\",\n          \"uniqueItems\": true,\n          \"description\": \"Non-secret setting keys the screen asks for before running.\",\n          \"items\": { \"type\": \"string\" }\n        },\n        \"outputs\": {\n          \"type\": \"array\",\n          \"minItems\": 1,\n          \"uniqueItems\": true,\n          \"description\": \"Setting keys, secret or not, the plugin may write; the host refuses any other key in its answer.\",\n          \"items\": { \"type\": \"string\" }\n        },\n        \"deprovision\": {\n          \"type\": \"boolean\",\n          \"description\": \"Whether the plugin can remove what it created; the host offers it before the instance is deleted.\"\n        }\n      }\n    },\n    \"ai\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"description\": \"Model tasks the plugin serves on its ai entrypoint and the tasks it calls through env.AI.\",\n      \"properties\": {\n        \"serves\": {\n          \"type\": \"array\",\n          \"uniqueItems\": true,\n          \"description\": \"Tasks the plugin\'s models perform. Required, with at least one task, for a plugin exporting the ai entrypoint; forbidden for every other plugin.\",\n          \"items\": { \"$ref\": \"#/$defs/AiTask\" }\n        },\n        \"calls\": {\n          \"type\": \"array\",\n          \"uniqueItems\": true,\n          \"description\": \"Tasks the plugin runs through env.AI. Declaring any asks the operator for the AI binding.\",\n          \"items\": { \"$ref\": \"#/$defs/AiTask\" }\n        }\n      }\n    },\n    \"workerd\": { \"$ref\": \"#/$defs/WorkerdRuntime\" },\n    \"modules\": {\n      \"type\": \"array\",\n      \"items\": { \"$ref\": \"#/$defs/ModuleSpec\" }\n    },\n    \"triggers\": { \"$ref\": \"#/$defs/Triggers\" },\n    \"events\": { \"$ref\": \"#/$defs/Events\" },\n    \"bindings\": { \"$ref\": \"#/$defs/Bindings\" },\n    \"databases\": {\n      \"type\": \"array\",\n      \"description\": \"Named plugin-owned database bindings (Workers-style).\",\n      \"maxItems\": 8,\n      \"items\": { \"$ref\": \"#/$defs/DatabaseBinding\" }\n    },\n    \"vars\": {\n      \"type\": \"object\",\n      \"description\": \"Operator config binding (`CONFIG`). Declares that the guest receives CONFIG; values come from [[settings]] defaults and the plugin instance document. An empty table is the usual form.\"\n    },\n    \"settings\": {\n      \"type\": \"array\",\n      \"description\": \"Operator settings schema ([[settings]]): keys an instance document may set, their types, enum values, and defaults. The host validates documents against it and renders it in Settings. Non-secret entries require [vars]; type = \\\"secret\\\" entries require [secrets].\",\n      \"maxItems\": 32,\n      \"items\": { \"$ref\": \"#/$defs/SettingSpec\" }\n    },\n    \"secrets\": { \"$ref\": \"#/$defs/NamedBinding\" },\n    \"kv_namespaces\": {\n      \"type\": \"array\",\n      \"description\": \"Durable KV bindings (default name KV) served from the library database: Workers KVNamespace-shaped get/put/delete/list with expiration and metadata, scoped to the plugin and the row\'s namespace. Distinct from [[databases]].\",\n      \"items\": { \"$ref\": \"#/$defs/KvNamespace\" }\n    },\n    \"buckets\": {\n      \"type\": \"array\",\n      \"description\": \"Bucket bindings, shaped after Workers\' R2 binding: env.<BINDING> put/get/head/list/delete over the objects under one prefix of a storage destination the operator chooses when approving bucket:<BINDING>.\",\n      \"maxItems\": 8,\n      \"items\": { \"$ref\": \"#/$defs/BucketBinding\" }\n    },\n    \"metrics\": { \"$ref\": \"#/$defs/Metrics\" },\n    \"queues\": { \"$ref\": \"#/$defs/Queues\" },\n    \"link_codes\": { \"$ref\": \"#/$defs/LinkCodes\" },\n    \"work_fs\": { \"$ref\": \"#/$defs/NamedBinding\" },\n    \"oauth\": { \"$ref\": \"#/$defs/NamedBinding\" },\n    \"capabilities\": { \"$ref\": \"#/$defs/Capabilities\" },\n    \"cli\": { \"$ref\": \"#/$defs/CliSchema\" },\n    \"oidc\": { \"$ref\": \"#/$defs/OidcManifest\" }\n  },\n  \"allOf\": [\n    {\n      \"if\": {\n        \"properties\": { \"runtime\": { \"const\": \"workerd\" } },\n        \"required\": [\"runtime\"]\n      },\n      \"then\": { \"required\": [\"workerd\"], \"properties\": { \"work_fs\": false } }\n    },\n    {\n      \"if\": {\n        \"properties\": { \"runtime\": { \"const\": \"data\" } },\n        \"required\": [\"runtime\"]\n      },\n      \"then\": { \"required\": [\"theme\"] },\n      \"else\": { \"not\": { \"required\": [\"theme\"] } }\n    },\n    {\n      \"if\": {\n        \"anyOf\": [\n          { \"properties\": { \"runtime\": { \"const\": \"native\" } } },\n          { \"not\": { \"required\": [\"runtime\"] } }\n        ]\n      },\n      \"then\": {\n        \"required\": [\"command\"],\n        \"properties\": {\n          \"capabilities\": {\n            \"properties\": {\n              \"network\": {\n                \"properties\": {\n                  \"domains\": false\n                }\n              }\n            }\n          }\n        }\n      }\n    },\n    {\n      \"if\": {\n        \"properties\": {\n          \"runtime\": { \"const\": \"workerd\" },\n          \"capabilities\": {\n            \"properties\": {\n              \"network\": {\n                \"properties\": { \"mode\": { \"const\": \"outbound\" } },\n                \"required\": [\"mode\"]\n              }\n            },\n            \"required\": [\"network\"]\n          }\n        },\n        \"required\": [\"runtime\", \"capabilities\"]\n      },\n      \"then\": {\n        \"properties\": {\n          \"capabilities\": {\n            \"properties\": {\n              \"network\": {\n                \"required\": [\"domains\"],\n                \"properties\": {\n                  \"domains\": {\n                    \"type\": \"array\",\n                    \"minItems\": 1,\n                    \"items\": { \"type\": \"string\", \"minLength\": 1 }\n                  }\n                }\n              }\n            }\n          }\n        }\n      }\n    },\n    {\n      \"if\": {\n        \"properties\": {\n          \"entrypoints\": {\n            \"anyOf\": [{ \"contains\": { \"const\": \"storefront\" } }, { \"contains\": { \"const\": \"metadata\" } }]\n          }\n        },\n        \"required\": [\"entrypoints\"]\n      },\n      \"then\": {\n        \"required\": [\"media\"],\n        \"properties\": {\n          \"media\": {\n            \"required\": [\"works\", \"lists\"],\n            \"properties\": { \"works\": { \"minItems\": 1 }, \"lists\": { \"minItems\": 1 } }\n          }\n        }\n      },\n      \"else\": { \"properties\": { \"media\": false } }\n    },\n    {\n      \"if\": {\n        \"properties\": { \"entrypoints\": { \"contains\": { \"const\": \"metadataFiles\" } } },\n        \"required\": [\"entrypoints\"]\n      },\n      \"then\": { \"required\": [\"metadata_files\"] },\n      \"else\": { \"properties\": { \"metadata_files\": false } }\n    },\n    {\n      \"if\": {\n        \"properties\": { \"entrypoints\": { \"contains\": { \"const\": \"notifier\" } } },\n        \"required\": [\"entrypoints\"]\n      },\n      \"then\": { \"required\": [\"notifier\"] },\n      \"else\": { \"properties\": { \"notifier\": false } }\n    },\n    {\n      \"if\": {\n        \"properties\": { \"entrypoints\": { \"contains\": { \"const\": \"ingress\" } } },\n        \"required\": [\"entrypoints\"]\n      },\n      \"then\": { \"required\": [\"ingress\"] },\n      \"else\": { \"properties\": { \"ingress\": false } }\n    },\n    {\n      \"if\": {\n        \"properties\": { \"entrypoints\": { \"contains\": { \"const\": \"ai\" } } },\n        \"required\": [\"entrypoints\"]\n      },\n      \"then\": {\n        \"required\": [\"ai\"],\n        \"properties\": { \"ai\": { \"required\": [\"serves\"], \"properties\": { \"serves\": { \"minItems\": 1 } } } }\n      },\n      \"else\": { \"properties\": { \"ai\": { \"properties\": { \"serves\": { \"maxItems\": 0 } } } } }\n    }\n  ],\n  \"$defs\": {\n    \"AiTask\": {\n      \"type\": \"string\",\n      \"enum\": [\"textEmbeddings\", \"speechToText\"],\n      \"description\": \"What a model does: textEmbeddings turns each text into one vector; speechToText writes down what is said in a stretch of audio.\"\n    },\n    \"NotifierAddressField\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"key\", \"label\"],\n      \"description\": \"One field of a patron\'s personal address, such as an email address or a chat id.\",\n      \"properties\": {\n        \"key\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[a-z][a-z0-9_]{0,63}$\",\n          \"description\": \"Key in the address document; unique within the plugin.\"\n        },\n        \"label\": { \"type\": \"string\", \"minLength\": 1, \"description\": \"Label shown to the patron.\" },\n        \"required\": { \"type\": \"boolean\", \"description\": \"Whether the patron must fill it in. Defaults to false.\" },\n        \"secret\": {\n          \"type\": \"boolean\",\n          \"description\": \"Whether the value is a secret (a personal token): sealed at rest and never shown again. Defaults to false.\"\n        }\n      }\n    },\n    \"NotificationType\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"id\", \"audience\", \"severity\", \"title\"],\n      \"description\": \"One notification type the plugin raises; the host names it <plugin>:<id>.\",\n      \"properties\": {\n        \"id\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[a-z][a-z0-9_]{0,63}$\",\n          \"description\": \"Type id, unique within the plugin.\"\n        },\n        \"audience\": {\n          \"type\": \"string\",\n          \"enum\": [\"operational\", \"patron\"],\n          \"description\": \"operational goes to administrators\' channels; patron goes to the one patron a raise names. account is reserved to Bookclerk.\"\n        },\n        \"severity\": { \"type\": \"string\", \"enum\": [\"info\", \"warning\", \"critical\"] },\n        \"title\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 256,\n          \"description\": \"One-line name shown in notification settings.\"\n        }\n      }\n    },\n    \"MetadataFileDialect\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"id\", \"name\", \"fields\"],\n      \"anyOf\": [\n        { \"required\": [\"file_names\"], \"properties\": { \"file_names\": { \"minItems\": 1 } } },\n        { \"required\": [\"suffixes\"], \"properties\": { \"suffixes\": { \"minItems\": 1 } } }\n      ],\n      \"if\": { \"required\": [\"fields\"], \"properties\": { \"fields\": { \"contains\": { \"const\": \"credits\" } } } },\n      \"then\": { \"required\": [\"credit_roles\"], \"properties\": { \"credit_roles\": { \"minItems\": 1 } } },\n      \"else\": { \"properties\": { \"credit_roles\": { \"maxItems\": 0 } } },\n      \"description\": \"One metadata file format. The host routes a file by exact name first, then by the longest matching suffix, both compared without ASCII case.\",\n      \"properties\": {\n        \"id\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[a-z][a-z0-9_]{0,63}$\",\n          \"description\": \"Dialect id, unique within the plugin; passed back in parse and render.\"\n        },\n        \"name\": { \"type\": \"string\", \"minLength\": 1, \"description\": \"Name shown in settings and on a book\'s files list.\" },\n        \"file_names\": {\n          \"type\": \"array\",\n          \"description\": \"Exact file names the dialect reads (metadata.json).\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1 }\n        },\n        \"suffixes\": {\n          \"type\": \"array\",\n          \"description\": \"File name endings the dialect reads (.opf, .metadata.json); each starts with a dot.\",\n          \"items\": { \"type\": \"string\", \"pattern\": \"^\\\\..+\" }\n        },\n        \"fields\": {\n          \"type\": \"array\",\n          \"minItems\": 1,\n          \"description\": \"Fields the format carries.\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"title\", \"subtitle\", \"description\", \"publisher\", \"publishedAt\", \"language\", \"genres\", \"tags\", \"abridgement\", \"expressionKind\", \"identifiers\", \"credits\", \"series\", \"chapters\", \"duration\"] }\n        },\n        \"credit_roles\": {\n          \"type\": \"array\",\n          \"description\": \"Credit roles the format carries; required exactly when fields names credits.\",\n          \"items\": { \"type\": \"string\", \"enum\": [\"author\", \"narrator\", \"translator\", \"editor\", \"illustrator\", \"publisher\", \"host\", \"cast\", \"adaptor\"] }\n        },\n        \"writes\": { \"type\": \"boolean\", \"description\": \"Whether the dialect also writes files (render). Defaults to false.\" }\n      }\n    },\n    \"Capabilities\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"network\"],\n      \"properties\": {\n        \"network\": { \"$ref\": \"#/$defs/NetworkCapabilities\" },\n        \"media_hosts\": { \"$ref\": \"#/$defs/MediaHosts\" }\n      }\n    },\n    \"MediaHosts\": {\n      \"type\": \"object\",\n      \"description\": \"Hosts beyond the plugin\'s network grant that its cover, picture and sample addresses may name. The plugin itself never reaches them. Shown on the consent form; the operator may refuse.\",\n      \"additionalProperties\": false,\n      \"required\": [\"hosts\", \"reason\"],\n      \"properties\": {\n        \"hosts\": {\n          \"type\": \"array\",\n          \"description\": \"Exact hosts or *. wildcards (never *).\",\n          \"minItems\": 1,\n          \"maxItems\": 32,\n          \"uniqueItems\": true,\n          \"items\": {\n            \"type\": \"string\",\n            \"minLength\": 1,\n            \"pattern\": \"^(\\\\*\\\\.)?[^*\\\\s,/:%@?#\\\\\\\\]+$\"\n          }\n        },\n        \"reason\": {\n          \"type\": \"string\",\n          \"description\": \"One line for the operator on what these hosts serve.\",\n          \"minLength\": 1,\n          \"maxLength\": 300,\n          \"pattern\": \"^[^\\\\r\\\\n]+$\"\n        }\n      }\n    },\n    \"NetworkCapabilities\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"mode\"],\n      \"properties\": {\n        \"mode\": { \"type\": \"string\", \"enum\": [\"deny\", \"outbound\"] },\n        \"domains\": {\n          \"type\": \"array\",\n          \"description\": \"Workerd-only: initial-request host allowlist for isolate egress. Forbidden on runtime=native. The operator may add destinations beyond this list; the guest cannot.\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1 }\n        },\n        \"tcp\": {\n          \"type\": \"array\",\n          \"description\": \"Raw TCP connect grants (host + ports). Fetch domain grants do not imply TCP.\",\n          \"items\": { \"$ref\": \"#/$defs/TcpCapability\" }\n        },\n        \"allow_undeclared_public_redirects\": {\n          \"type\": \"boolean\",\n          \"description\": \"When true, fetch redirects may target undeclared public hosts. Address-space policy still applies.\"\n        },\n        \"address_cidrs\": {\n          \"type\": \"array\",\n          \"description\": \"Explicit CIDR grants beyond the public Internet. No blanket private=true.\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1 }\n        },\n        \"own_user_agent\": { \"$ref\": \"#/$defs/OwnUserAgent\" }\n      },\n      \"if\": { \"properties\": { \"mode\": { \"const\": \"deny\" } } },\n      \"then\": { \"not\": { \"required\": [\"own_user_agent\"] } }\n    },\n    \"OwnUserAgent\": {\n      \"type\": \"object\",\n      \"description\": \"Hosts that receive the plugin\'s own User-Agent instead of the host\'s bookclerk/<version> agent. Shown on the consent form; the operator may refuse.\",\n      \"additionalProperties\": false,\n      \"required\": [\"hosts\", \"reason\"],\n      \"properties\": {\n        \"hosts\": {\n          \"type\": \"array\",\n          \"description\": \"Exact hosts or *. wildcards (never *).\",\n          \"minItems\": 1,\n          \"maxItems\": 32,\n          \"items\": {\n            \"type\": \"string\",\n            \"minLength\": 1,\n            \"pattern\": \"^(\\\\*\\\\.)?[^*\\\\s,/:%@?#\\\\\\\\]+$\"\n          }\n        },\n        \"reason\": {\n          \"type\": \"string\",\n          \"description\": \"One line for the operator on why these hosts need the plugin\'s own agent, such as the app API contract it follows.\",\n          \"minLength\": 1,\n          \"maxLength\": 300,\n          \"pattern\": \"^[^\\\\r\\\\n]+$\"\n        }\n      }\n    },\n    \"TcpCapability\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"host\", \"ports\"],\n      \"properties\": {\n        \"host\": { \"type\": \"string\", \"minLength\": 1 },\n        \"ports\": {\n          \"type\": \"array\",\n          \"items\": { \"type\": \"integer\", \"minimum\": 1, \"maximum\": 65535 },\n          \"minItems\": 1\n        }\n      }\n    },\n    \"Triggers\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"properties\": {\n        \"crons\": {\n          \"type\": \"array\",\n          \"description\": \"Five-field UTC cron schedules (minute hour day-of-month month day-of-week) for the default entrypoint\'s scheduled(controller) handler, as in Workers. Values, ranges, lists, */step and JAN-DEC / SUN-SAT names; no L, W, # or @macros. At most 8, no duplicates.\",\n          \"maxItems\": 8,\n          \"uniqueItems\": true,\n          \"items\": {\n            \"type\": \"string\",\n            \"minLength\": 9,\n            \"maxLength\": 128,\n            \"pattern\": \"^\\\\s*\\\\S+(\\\\s+\\\\S+){4}\\\\s*$\"\n          }\n        },\n        \"jobs\": {\n          \"type\": \"array\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1 }\n        }\n      }\n    },\n    \"Events\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"properties\": {\n        \"consumers\": {\n          \"type\": \"array\",\n          \"items\": { \"$ref\": \"#/$defs/EventConsumer\" }\n        },\n        \"producers\": {\n          \"type\": \"array\",\n          \"items\": { \"$ref\": \"#/$defs/EventProducer\" }\n        }\n      }\n    },\n    \"EventConsumer\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"type\"],\n      \"properties\": {\n        \"type\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"pattern\": \"^[a-z][a-z0-9_]*$\"\n        },\n        \"schema_versions\": {\n          \"type\": \"array\",\n          \"items\": { \"type\": \"integer\", \"minimum\": 1 },\n          \"minItems\": 1\n        },\n        \"supports_suspend\": { \"type\": \"boolean\", \"default\": false },\n        \"resource_class\": { \"type\": \"string\", \"enum\": [\"network\"], \"default\": \"network\" },\n        \"filter\": { \"type\": \"object\" },\n        \"max_retries\": { \"type\": \"integer\", \"minimum\": 0 },\n        \"message_retention_period\": { \"type\": \"integer\", \"minimum\": 60, \"maximum\": 1209600 },\n        \"required\": {\n          \"type\": \"boolean\",\n          \"default\": false,\n          \"description\": \"True when the plugin cannot run without this event; needs a reason.\"\n        },\n        \"identity\": {\n          \"type\": \"object\",\n          \"additionalProperties\": false,\n          \"description\": \"Ask to learn who the event is about; without it the host leaves those fields out.\",\n          \"properties\": {\n            \"required\": { \"type\": \"boolean\", \"default\": false },\n            \"reason\": { \"type\": \"string\", \"minLength\": 1, \"maxLength\": 300 }\n          }\n        },\n        \"reason\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 300,\n          \"description\": \"Why the plugin wants the event, shown on the consent screen (one line).\"\n        },\n        \"from\": {\n          \"type\": \"array\",\n          \"items\": { \"type\": \"string\", \"minLength\": 1, \"maxLength\": 512 },\n          \"maxItems\": 16,\n          \"uniqueItems\": true,\n          \"description\": \"Plugin keys to accept the event from (`platform:bookclerk/source-chirp`); only for events plugins publish.\"\n        }\n      }\n    },\n    \"EventProducer\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"type\"],\n      \"properties\": {\n        \"type\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"pattern\": \"^[a-z][a-z0-9_]*$\"\n        },\n        \"binding\": { \"type\": \"string\", \"minLength\": 1 },\n        \"required\": {\n          \"type\": \"boolean\",\n          \"default\": false,\n          \"description\": \"True when the plugin cannot run without publishing this event; needs a reason.\"\n        },\n        \"reason\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 300,\n          \"description\": \"Why the plugin publishes the event, shown on the consent screen (one line).\"\n        }\n      }\n    },\n    \"Bindings\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"description\": \"What the plugin looks up and changes through `env.LIBRARY`, `env.ACTIVITY`, `env.DISCOVER` and `env.PATRONS`. Each row asks an Administrator for the consent scope of the same name.\",\n      \"properties\": {\n        \"library\": {\n          \"type\": \"object\",\n          \"additionalProperties\": false,\n          \"properties\": {\n            \"books\": { \"$ref\": \"#/$defs/LookupBindingRow\" },\n            \"downloads\": { \"$ref\": \"#/$defs/BindingRow\" },\n            \"holdings\": {\n              \"allOf\": [{ \"$ref\": \"#/$defs/IdentityBindingRow\" }],\n              \"properties\": { \"access\": { \"items\": { \"const\": \"read\" } } }\n            },\n            \"fingerprints\": { \"$ref\": \"#/$defs/LookupBindingRow\" },\n            \"listings\": { \"$ref\": \"#/$defs/LookupBindingRow\" }\n          }\n        },\n        \"activity\": {\n          \"type\": \"object\",\n          \"additionalProperties\": false,\n          \"properties\": {\n            \"wishlist\": { \"$ref\": \"#/$defs/IdentityBindingRow\" },\n            \"follows\": { \"$ref\": \"#/$defs/IdentityBindingRow\" },\n            \"progress\": { \"$ref\": \"#/$defs/IdentityBindingRow\" },\n            \"ratings\": { \"$ref\": \"#/$defs/IdentityBindingRow\" },\n            \"reviews\": { \"$ref\": \"#/$defs/IdentityBindingRow\" }\n          }\n        },\n        \"discover\": {\n          \"type\": \"object\",\n          \"additionalProperties\": false,\n          \"properties\": {\n            \"search\": { \"$ref\": \"#/$defs/LookupBindingRow\" },\n            \"shelves\": { \"$ref\": \"#/$defs/LookupBindingRow\" }\n          }\n        },\n        \"patrons\": { \"$ref\": \"#/$defs/BindingRow\" }\n      }\n    },\n    \"BindingAccess\": {\n      \"type\": \"array\",\n      \"items\": { \"enum\": [\"read\", \"write\"] },\n      \"minItems\": 1,\n      \"uniqueItems\": true,\n      \"description\": \"`read` looks things up, `write` changes them.\"\n    },\n    \"BindingRow\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"access\"],\n      \"properties\": {\n        \"access\": { \"$ref\": \"#/$defs/BindingAccess\" },\n        \"required\": {\n          \"type\": \"boolean\",\n          \"default\": false,\n          \"description\": \"True when the plugin cannot run without all of `access`; needs a reason.\"\n        },\n        \"reason\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 300,\n          \"description\": \"Why the plugin asks, shown on the consent screen (one line).\"\n        }\n      }\n    },\n    \"LookupBindingRow\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"access\"],\n      \"properties\": {\n        \"access\": { \"type\": \"array\", \"items\": { \"const\": \"read\" }, \"minItems\": 1, \"maxItems\": 1 },\n        \"required\": {\n          \"type\": \"boolean\",\n          \"default\": false,\n          \"description\": \"True when the plugin cannot run without all of `access`; needs a reason.\"\n        },\n        \"reason\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 300,\n          \"description\": \"Why the plugin asks, shown on the consent screen (one line).\"\n        }\n      }\n    },\n    \"IdentityBindingRow\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"access\"],\n      \"properties\": {\n        \"access\": { \"$ref\": \"#/$defs/BindingAccess\" },\n        \"required\": {\n          \"type\": \"boolean\",\n          \"default\": false,\n          \"description\": \"True when the plugin cannot run without all of `access`; needs a reason.\"\n        },\n        \"reason\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 300,\n          \"description\": \"Why the plugin asks, shown on the consent screen (one line).\"\n        },\n        \"identity\": {\n          \"type\": \"object\",\n          \"additionalProperties\": false,\n          \"description\": \"Ask to learn who each looked-up entry is about; only with `read`.\",\n          \"properties\": {\n            \"required\": { \"type\": \"boolean\", \"default\": false },\n            \"reason\": { \"type\": \"string\", \"minLength\": 1, \"maxLength\": 300 }\n          }\n        }\n      }\n    },\n    \"Queues\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"description\": \"Workers Queues: producers are `env` send bindings, consumers are `queue(batch)` triggers. Queue names are `[a-z0-9][a-z0-9._-]*` (at most 63 chars); the `core.` and `host.` prefixes are reserved for the host.\",\n      \"properties\": {\n        \"producers\": { \"type\": \"array\", \"items\": { \"$ref\": \"#/$defs/QueueProducer\" } },\n        \"consumers\": { \"type\": \"array\", \"items\": { \"$ref\": \"#/$defs/QueueConsumer\" } }\n      }\n    },\n    \"QueueProducer\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"queue\", \"binding\"],\n      \"properties\": {\n        \"queue\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 63,\n          \"pattern\": \"^[a-z0-9][a-z0-9._-]*$\"\n        },\n        \"binding\": { \"type\": \"string\", \"minLength\": 1, \"pattern\": \"^[A-Z][A-Z0-9_]*$\" }\n      }\n    },\n    \"QueueConsumer\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"queue\"],\n      \"properties\": {\n        \"queue\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 63,\n          \"pattern\": \"^[a-z0-9][a-z0-9._-]*$\"\n        },\n        \"max_batch_size\": { \"type\": \"integer\", \"minimum\": 1, \"maximum\": 100, \"default\": 10 },\n        \"max_batch_timeout\": { \"type\": \"integer\", \"minimum\": 0, \"maximum\": 60, \"default\": 5 },\n        \"max_retries\": { \"type\": \"integer\", \"minimum\": 0, \"maximum\": 100, \"default\": 3 },\n        \"dead_letter_queue\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 63,\n          \"pattern\": \"^[a-z0-9][a-z0-9._-]*$\"\n        },\n        \"retry_delay\": { \"type\": \"integer\", \"minimum\": 0, \"maximum\": 43200, \"default\": 0 },\n        \"max_concurrency\": { \"type\": \"integer\", \"minimum\": 1 },\n        \"message_retention_period\": { \"type\": \"integer\", \"minimum\": 60, \"maximum\": 1209600 }\n      }\n    },\n    \"LinkCodes\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"description\": \"Codes a person makes in the web app and types where the plugin serves them. Needs `write` in `[bindings.patrons]`.\",\n      \"required\": [\"queue\"],\n      \"anyOf\": [{ \"required\": [\"patron\"] }, { \"required\": [\"library\"] }],\n      \"properties\": {\n        \"queue\": {\n          \"type\": \"string\",\n          \"description\": \"The plugin\'s queue the host announces each code on: one of its `[[queues.consumers]]`.\"\n        },\n        \"patron\": { \"$ref\": \"#/$defs/LinkCodeKind\", \"description\": \"Codes that link a patron\'s account elsewhere to them.\" },\n        \"library\": { \"$ref\": \"#/$defs/LinkCodeKind\", \"description\": \"Codes an Administrator makes, that connect something for everyone.\" }\n      }\n    },\n    \"LinkCodeKind\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"name\", \"hint\"],\n      \"properties\": {\n        \"name\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 40,\n          \"description\": \"What is linked, such as `Discord` (one line).\"\n        },\n        \"hint\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 200,\n          \"description\": \"Where to type the code (one line).\"\n        }\n      }\n    },\n    \"SettingSpec\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"key\", \"type\"],\n      \"properties\": {\n        \"key\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[a-z][a-z0-9_]{0,63}$\",\n          \"description\": \"Setting key, unique within the plugin; the CONFIG / SECRETS property name.\"\n        },\n        \"label\": { \"type\": \"string\", \"description\": \"Operator-facing label; defaults to the key.\" },\n        \"type\": {\n          \"type\": \"string\",\n          \"enum\": [\"string\", \"bool\", \"integer\", \"enum\", \"secret\"],\n          \"description\": \"Value type. `secret` values are sealed by the host and delivered in SECRETS, never stored in the instance document.\"\n        },\n        \"values\": {\n          \"type\": \"array\",\n          \"maxItems\": 64,\n          \"description\": \"Allowed values for type = \\\"enum\\\"; forbidden otherwise.\",\n          \"items\": {\n            \"type\": \"object\",\n            \"additionalProperties\": false,\n            \"required\": [\"id\"],\n            \"properties\": {\n              \"id\": { \"type\": \"string\", \"minLength\": 1, \"maxLength\": 1024 },\n              \"label\": { \"type\": \"string\" }\n            }\n          }\n        },\n        \"default\": {\n          \"type\": [\"string\", \"boolean\", \"integer\"],\n          \"description\": \"Default applied when the instance document omits the key. Not allowed for secrets.\"\n        },\n        \"required\": { \"type\": \"boolean\", \"default\": false },\n        \"description\": { \"type\": \"string\" }\n      }\n    },\n    \"DatabaseBinding\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"binding\"],\n      \"properties\": {\n        \"binding\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[A-Z][A-Z0-9_]*$\",\n          \"maxLength\": 32\n        }\n      }\n    },\n    \"BucketBinding\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"binding\"],\n      \"properties\": {\n        \"binding\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[A-Z][A-Z0-9_]*$\",\n          \"maxLength\": 32\n        }\n      }\n    },\n    \"Metrics\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"description\": \"Custom metrics: dataset bindings with Workers Analytics Engine\'s writeDataPoint({ blobs, doubles, indexes }), aggregated into OTLP metrics named <dataset>.<double name> with the blobs as attributes. The operator approves metrics:<BINDING>.\",\n      \"properties\": {\n        \"datasets\": {\n          \"type\": \"array\",\n          \"maxItems\": 8,\n          \"items\": { \"$ref\": \"#/$defs/MetricsDataset\" }\n        }\n      }\n    },\n    \"MetricsDataset\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"binding\", \"dataset\"],\n      \"properties\": {\n        \"binding\": {\n          \"type\": \"string\",\n          \"pattern\": \"^[A-Z][A-Z0-9_]*$\",\n          \"maxLength\": 32\n        },\n        \"dataset\": { \"$ref\": \"#/$defs/DatasetName\" },\n        \"blobs\": {\n          \"type\": \"array\",\n          \"description\": \"Attribute names of blob1 onwards.\",\n          \"maxItems\": 20,\n          \"uniqueItems\": true,\n          \"items\": { \"$ref\": \"#/$defs/DatasetName\" }\n        },\n        \"doubles\": {\n          \"type\": \"array\",\n          \"description\": \"What double1 onwards mean; an undeclared double is summed as double<N>.\",\n          \"maxItems\": 20,\n          \"items\": { \"$ref\": \"#/$defs/DatasetDouble\" }\n        }\n      }\n    },\n    \"DatasetDouble\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"name\"],\n      \"properties\": {\n        \"name\": {\n          \"allOf\": [\n            { \"$ref\": \"#/$defs/DatasetName\" },\n            { \"not\": { \"const\": \"data_points\" } }\n          ]\n        },\n        \"aggregation\": {\n          \"enum\": [\"sum\", \"histogram\", \"last_value\", \"max\"],\n          \"default\": \"sum\"\n        },\n        \"unit\": {\n          \"type\": \"string\",\n          \"description\": \"UCUM unit such as By, s or {download}.\",\n          \"pattern\": \"^[!-~]*$\",\n          \"maxLength\": 31\n        }\n      }\n    },\n    \"DatasetName\": {\n      \"type\": \"string\",\n      \"pattern\": \"^[a-z][a-z0-9_]*$\",\n      \"maxLength\": 63\n    },\n    \"NamedBinding\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"properties\": {\n        \"binding\": { \"type\": \"string\", \"minLength\": 1 }\n      }\n    },\n    \"KvNamespace\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"properties\": {\n        \"binding\": { \"type\": \"string\", \"minLength\": 1 },\n        \"namespace\": {\n          \"type\": \"string\",\n          \"minLength\": 1,\n          \"maxLength\": 63,\n          \"pattern\": \"^[a-z0-9][a-z0-9._-]*$\"\n        },\n        \"max_value_bytes\": { \"type\": \"integer\", \"minimum\": 1, \"maximum\": 1048576, \"default\": 65536 },\n        \"max_keys\": { \"type\": \"integer\", \"minimum\": 1, \"maximum\": 1000000, \"default\": 10000 }\n      }\n    },\n    \"WorkerdRuntime\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"compatibility_date\", \"main_module\"],\n      \"properties\": {\n        \"compatibility_date\": {\n          \"type\": \"string\",\n          \"minLength\": 10,\n          \"maxLength\": 10,\n          \"pattern\": \"^[0-9]{4}-[0-9]{2}-[0-9]{2}$\",\n          \"description\": \"Calendar YYYY-MM-DD. A date newer than the pinned workerd compatibility date 2026-12-23 warns and falls back to that pin when the isolate loads. The pattern checks shape only; checkers reject impossible days such as 2026-02-31.\"\n        },\n        \"compatibility_flags\": {\n          \"type\": \"array\",\n          \"description\": \"Exact allowlist: python_workers and disable_python_external_sdk. Both are required together when the guest is Python and forbidden otherwise. The host does not append missing flags.\",\n          \"items\": {\n            \"type\": \"string\",\n            \"enum\": [\"python_workers\", \"disable_python_external_sdk\"]\n          }\n        },\n        \"main_module\": { \"type\": \"string\", \"minLength\": 1 },\n        \"modules_dir\": { \"type\": \"string\", \"default\": \"modules\" },\n        \"entrypoint\": { \"type\": \"string\", \"default\": \"default\" },\n        \"limits\": { \"$ref\": \"#/$defs/WorkerdLimits\" }\n      }\n    },\n    \"WorkerdLimits\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"properties\": {\n        \"cpu_ms\": { \"type\": \"integer\", \"minimum\": 0 },\n        \"subrequests\": { \"type\": \"integer\", \"minimum\": 0 }\n      }\n    },\n    \"ModuleSpec\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"name\"],\n      \"properties\": {\n        \"name\": { \"type\": \"string\" },\n        \"path\": {\n          \"type\": \"string\",\n          \"description\": \"Source file relative to the plugin root. When path is omitted or empty, name is the modules-directory source.\"\n        },\n        \"type\": { \"type\": \"string\", \"default\": \"js\" }\n      }\n    },\n    \"CliSchema\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"properties\": {\n        \"commands\": {\n          \"type\": \"array\",\n          \"items\": { \"$ref\": \"#/$defs/CliCommandSpec\" }\n        }\n      }\n    },\n    \"CliCommandSpec\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"name\"],\n      \"properties\": {\n        \"name\": { \"type\": \"string\" },\n        \"about\": { \"type\": \"string\" },\n        \"args\": {\n          \"type\": \"array\",\n          \"items\": { \"$ref\": \"#/$defs/CliArgSpec\" }\n        }\n      }\n    },\n    \"CliArgSpec\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"name\"],\n      \"properties\": {\n        \"name\": { \"type\": \"string\" },\n        \"long\": { \"type\": \"string\" },\n        \"short\": { \"type\": \"string\", \"maxLength\": 1 },\n        \"kind\": {\n          \"type\": \"string\",\n          \"enum\": [\"string\", \"bool\", \"int\", \"path\"],\n          \"default\": \"string\"\n        },\n        \"required\": { \"type\": \"boolean\" },\n        \"default\": { \"type\": \"string\" },\n        \"about\": { \"type\": \"string\" },\n        \"positional\": { \"type\": \"boolean\" }\n      }\n    },\n    \"OidcManifest\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"properties\": {\n        \"clients\": {\n          \"type\": \"array\",\n          \"items\": { \"$ref\": \"#/$defs/OidcClient\" }\n        }\n      }\n    },\n    \"OidcClient\": {\n      \"type\": \"object\",\n      \"additionalProperties\": false,\n      \"required\": [\"client_id\", \"callback_path\", \"origin_config_key\"],\n      \"properties\": {\n        \"client_id\": { \"type\": \"string\", \"minLength\": 1 },\n        \"display_name\": { \"type\": \"string\" },\n        \"callback_path\": { \"type\": \"string\", \"pattern\": \"^/\" },\n        \"public_client\": { \"type\": \"boolean\", \"default\": true },\n        \"default_scopes\": {\n          \"type\": \"array\",\n          \"items\": { \"type\": \"string\" }\n        },\n        \"issue_refresh_token\": { \"type\": \"boolean\", \"default\": true },\n        \"origin_config_key\": { \"type\": \"string\", \"minLength\": 1 }\n      }\n    }\n  }\n}\n";
```

Embedded JSON Schema text for authoring tools (`check` in TS/Python SDKs).

Identical on disk to `schema/plugin-toml.json`. Prefer this constant over
reading the file when packaging tools as a single crate artifact.
