# bookclerk_plugin_abi_wire::plugin_capnp

Generated Cap'n Proto RPC interfaces (`schema/plugin.capnp`).

Included at crate root because `capnpc` emits `crate::plugin_capnp` paths.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ObjectChangeKind`](#objectchangekind) | enum |  |
| [`SettingNetworkKind`](#settingnetworkkind) | enum |  |
| [`SettingGrantState`](#settinggrantstate) | enum |  |
| [`PluginErrorCode`](#pluginerrorcode) | enum |  |
| [`Entrypoint`](#entrypoint) | enum |  |
| [`PersonalMatch`](#personalmatch) | enum |  |
| [`RatingScaleKind`](#ratingscalekind) | enum |  |
| [`ReadingStatus`](#readingstatus) | enum |  |
| [`PortalAuthMode`](#portalauthmode) | enum |  |
| [`CliArgKind`](#cliargkind) | enum |  |
| [`SignInFieldKind`](#signinfieldkind) | enum |  |
| [`WorkKind`](#workkind) | enum |  |
| [`ExpressionKind`](#expressionkind) | enum |  |
| [`MediaKind`](#mediakind) | enum |  |
| [`IdentifierScheme`](#identifierscheme) | enum |  |
| [`CreditRole`](#creditrole) | enum |  |
| [`CreditLevel`](#creditlevel) | enum |  |
| [`ScanEntitlement`](#scanentitlement) | enum |  |
| [`HoldingAccess`](#holdingaccess) | enum |  |
| [`FetchedFileRole`](#fetchedfilerole) | enum |  |
| [`ChapterKind`](#chapterkind) | enum |  |
| [`CatalogSort`](#catalogsort) | enum |  |
| [`CatalogField`](#catalogfield) | enum |  |
| [`PriceLookup`](#pricelookup) | enum |  |
| [`Abridgement`](#abridgement) | enum |  |
| [`CreditSale`](#creditsale) | enum |  |
| [`Explicitness`](#explicitness) | enum |  |
| [`FeedKind`](#feedkind) | enum |  |
| [`OfferedCodec`](#offeredcodec) | enum |  |
| [`OfferedAacProfile`](#offeredaacprofile) | enum |  |
| [`InvocationPurpose`](#invocationpurpose) | enum |  |
| [`PassageKind`](#passagekind) | enum |  |
| [`RemoteMedia`](#remotemedia) | enum |  |
| [`MetadataField`](#metadatafield) | enum |  |
| [`NotificationSeverity`](#notificationseverity) | enum |  |
| [`NotificationAudience`](#notificationaudience) | enum |  |
| [`NotificationAlertAction`](#notificationalertaction) | enum |  |
| [`NotifyDestinationKind`](#notifydestinationkind) | enum |  |
| [`NotifySendState`](#notifysendstate) | enum |  |
| [`NotifyReportKind`](#notifyreportkind) | enum |  |
| [`NotifyCheckOutcome`](#notifycheckoutcome) | enum |  |
| [`AiTask`](#aitask) | enum |  |
| [`AiTextRole`](#aitextrole) | enum |  |
| [`ActivityKind`](#activitykind) | enum |  |
| [`ActivityFollowKind`](#activityfollowkind) | enum |  |
| [`ActivityOutcome`](#activityoutcome) | enum |  |
| [`LinkCodeKind`](#linkcodekind) | enum |  |
| [`ProvisionGrantKind`](#provisiongrantkind) | enum |  |
| [`ObservabilitySignal`](#observabilitysignal) | enum |  |
| [`ObservabilityEncoding`](#observabilityencoding) | enum |  |
| [`MetricsTemporality`](#metricstemporality) | enum |  |
| [`FinishedState`](#finishedstate) | enum |  |
| [`PersonalWriteStatus`](#personalwritestatus) | enum |  |
| [`LibraryNameKind`](#librarynamekind) | enum |  |
| [`DownloadState`](#downloadstate) | enum |  |
| [`DownloadFilter`](#downloadfilter) | enum |  |
| [`DownloadAskOutcome`](#downloadaskoutcome) | enum |  |
| [`DbType`](#dbtype) | enum |  |
| [`DbStatementKind`](#dbstatementkind) | enum |  |
| [`DbResultSelection`](#dbresultselection) | enum |  |
| [`IsolationReq`](#isolationreq) | enum |  |
| [`ResolvedSqlType`](#resolvedsqltype) | enum |  |
| [`IntegerArithKind`](#integerarithkind) | enum |  |
| [`API_VERSION`](#api_version) | constant |  |
| [`MAX_SCALAR_BYTES`](#max_scalar_bytes) | constant |  |
| [`MAX_STREAM_WINDOW_BYTES`](#max_stream_window_bytes) | constant |  |
| [`MAX_LIST_PAGE`](#max_list_page) | constant |  |
| [`MAX_BATCH_KEYS`](#max_batch_keys) | constant |  |
| [`MAX_CHANGES_PAGE`](#max_changes_page) | constant |  |
| [`MAX_CHANGES_CURSOR_BYTES`](#max_changes_cursor_bytes) | constant |  |
| [`MAX_CHECKPOINT_BYTES`](#max_checkpoint_bytes) | constant |  |
| [`MAX_SCAN_PAGE_BOOKS`](#max_scan_page_books) | constant |  |
| [`MAX_SCAN_CURSOR_BYTES`](#max_scan_cursor_bytes) | constant |  |
| [`MAX_PERSONAL_STATE_BATCH`](#max_personal_state_batch) | constant |  |
| [`MAX_REVIEW_TITLE_BYTES`](#max_review_title_bytes) | constant |  |
| [`MAX_REVIEW_TEXT_BYTES`](#max_review_text_bytes) | constant |  |
| [`MAX_PERSONAL_TITLE_IDENTIFIERS`](#max_personal_title_identifiers) | constant |  |
| [`MAX_PERSONAL_STORE_REF_BYTES`](#max_personal_store_ref_bytes) | constant |  |
| [`MAX_WANTED_TITLES`](#max_wanted_titles) | constant |  |
| [`MAX_WANTED_TITLE_BYTES`](#max_wanted_title_bytes) | constant |  |
| [`MAX_WANTED_TITLE_AUTHORS`](#max_wanted_title_authors) | constant |  |
| [`MAX_WANTED_TITLE_AUTHOR_BYTES`](#max_wanted_title_author_bytes) | constant |  |
| [`MAX_REFRESHED_CREDENTIAL_BYTES`](#max_refreshed_credential_bytes) | constant |  |
| [`MAX_EVENT_CURSOR_BYTES`](#max_event_cursor_bytes) | constant |  |
| [`MAX_IDENTIFIER_BYTES`](#max_identifier_bytes) | constant |  |
| [`MAX_EXTERNAL_ID_BYTES`](#max_external_id_bytes) | constant |  |
| [`MAX_CRON_BYTES`](#max_cron_bytes) | constant |  |
| [`MAX_CONFIG_PAYLOAD_BYTES`](#max_config_payload_bytes) | constant |  |
| [`MAX_EVENT_PAYLOAD_BYTES`](#max_event_payload_bytes) | constant |  |
| [`MAX_KV_VALUE_BYTES`](#max_kv_value_bytes) | constant |  |
| [`MAX_FETCHED_FILES`](#max_fetched_files) | constant |  |
| [`MAX_FETCH_KEY_BYTES`](#max_fetch_key_bytes) | constant |  |
| [`MAX_FETCH_VALIDATOR_BYTES`](#max_fetch_validator_bytes) | constant |  |
| [`MAX_DOWNLOAD_URLS`](#max_download_urls) | constant |  |
| [`MAX_IMAGE_BYTES`](#max_image_bytes) | constant |  |
| [`MAX_AUDIO_BYTES`](#max_audio_bytes) | constant |  |
| [`MAX_DOWNLOAD_HEADER_BYTES`](#max_download_header_bytes) | constant |  |
| [`MAX_METADATA_FILE_BYTES`](#max_metadata_file_bytes) | constant |  |
| [`MAX_METADATA_FILE_DESCRIPTION_BYTES`](#max_metadata_file_description_bytes) | constant |  |
| [`MAX_METADATA_FILE_TEXT_BYTES`](#max_metadata_file_text_bytes) | constant |  |
| [`MAX_METADATA_FILE_LIST_ENTRIES`](#max_metadata_file_list_entries) | constant |  |
| [`MAX_METADATA_FILE_CHAPTERS`](#max_metadata_file_chapters) | constant |  |
| [`MAX_NOTIFICATION_TITLE_BYTES`](#max_notification_title_bytes) | constant |  |
| [`MAX_NOTIFICATION_TEXT_BYTES`](#max_notification_text_bytes) | constant |  |
| [`MAX_NOTIFICATION_HTML_BYTES`](#max_notification_html_bytes) | constant |  |
| [`MAX_NOTIFICATION_FIELDS`](#max_notification_fields) | constant |  |
| [`MAX_NOTIFICATION_FIELD_BYTES`](#max_notification_field_bytes) | constant |  |
| [`MAX_NOTIFIER_ADDRESS_BYTES`](#max_notifier_address_bytes) | constant |  |
| [`MAX_MESSAGE_THEME_LOGO_BYTES`](#max_message_theme_logo_bytes) | constant |  |
| [`MAX_NOTIFY_RECIPIENTS`](#max_notify_recipients) | constant |  |
| [`MAX_NOTIFY_RECIPIENT_KEY_BYTES`](#max_notify_recipient_key_bytes) | constant |  |
| [`MAX_NOTIFY_CODE_BYTES`](#max_notify_code_bytes) | constant |  |
| [`MAX_NOTIFY_REPORTS`](#max_notify_reports) | constant |  |
| [`MAX_DELIVERABILITY_CHECKS`](#max_deliverability_checks) | constant |  |
| [`MAX_DELIVERABILITY_ADVICE`](#max_deliverability_advice) | constant |  |
| [`DELIVERABILITY_CHECK_DEADLINE_MS`](#deliverability_check_deadline_ms) | constant |  |
| [`MAX_OBSERVABILITY_BATCH_BYTES`](#max_observability_batch_bytes) | constant |  |
| [`OBSERVABILITY_CALL_DEADLINE_MS`](#observability_call_deadline_ms) | constant |  |
| [`MAX_OBSERVABILITY_MESSAGE_BYTES`](#max_observability_message_bytes) | constant |  |
| [`MAX_OBSERVABILITY_RETRY_AFTER_MS`](#max_observability_retry_after_ms) | constant |  |
| [`MAX_OBSERVABILITY_QUERY_SQL_BYTES`](#max_observability_query_sql_bytes) | constant |  |
| [`MAX_OBSERVABILITY_QUERY_ROWS`](#max_observability_query_rows) | constant |  |
| [`MAX_OBSERVABILITY_QUERY_REPLY_BYTES`](#max_observability_query_reply_bytes) | constant |  |
| [`MAX_OBSERVABILITY_QUERY_COLUMNS`](#max_observability_query_columns) | constant |  |
| [`MAX_OBSERVABILITY_HOT_ROWS_BYTES`](#max_observability_hot_rows_bytes) | constant |  |
| [`MAX_OBSERVABILITY_HOT_SKIP_KEYS`](#max_observability_hot_skip_keys) | constant |  |
| [`MAX_OBSERVABILITY_QUERY_EXTRA_TABLES`](#max_observability_query_extra_tables) | constant |  |
| [`MAX_OBSERVABILITY_QUERY_SKIP_KEYS`](#max_observability_query_skip_keys) | constant |  |
| [`MAX_OBSERVABILITY_QUERY_PAGED_OUT_KEYS`](#max_observability_query_paged_out_keys) | constant |  |
| [`MAX_DATA_POINT_BLOBS`](#max_data_point_blobs) | constant |  |
| [`MAX_DATA_POINT_DOUBLES`](#max_data_point_doubles) | constant |  |
| [`MAX_DATA_POINT_INDEXES`](#max_data_point_indexes) | constant |  |
| [`MAX_DATA_POINT_BLOB_BYTES`](#max_data_point_blob_bytes) | constant |  |
| [`MAX_DATA_POINT_INDEX_BYTES`](#max_data_point_index_bytes) | constant |  |
| [`ACTIVITY_CALLS_PER_MINUTE`](#activity_calls_per_minute) | constant |  |
| [`PATRON_CALLS_PER_MINUTE`](#patron_calls_per_minute) | constant |  |
| [`MAX_ACTIVITY_PAGE`](#max_activity_page) | constant |  |
| [`MAX_ACTIVITY_CURSOR_BYTES`](#max_activity_cursor_bytes) | constant |  |
| [`MAX_ACTIVITY_ID_BYTES`](#max_activity_id_bytes) | constant |  |
| [`MAX_WISH_TEXT_BYTES`](#max_wish_text_bytes) | constant |  |
| [`MAX_PATRON_EXTERNAL_ID_BYTES`](#max_patron_external_id_bytes) | constant |  |
| [`MAX_PATRON_LINK_LABEL_BYTES`](#max_patron_link_label_bytes) | constant |  |
| [`LINK_CODE_CHARS`](#link_code_chars) | constant |  |
| [`LINK_CODE_LIFETIME_MS`](#link_code_lifetime_ms) | constant |  |
| [`LIBRARY_CALLS_PER_MINUTE`](#library_calls_per_minute) | constant |  |
| [`DISCOVER_CALLS_PER_MINUTE`](#discover_calls_per_minute) | constant |  |
| [`MAX_STORE_BOOK_PAGE`](#max_store_book_page) | constant |  |
| [`MAX_MATCH_BOOKS`](#max_match_books) | constant |  |
| [`MAX_OFFER_BOOKS`](#max_offer_books) | constant |  |
| [`MAX_MATCH_TEXT_BYTES`](#max_match_text_bytes) | constant |  |
| [`MAX_SEARCH_TEXT_BYTES`](#max_search_text_bytes) | constant |  |
| [`MAX_FINGERPRINT_FILES`](#max_fingerprint_files) | constant |  |
| [`MAX_FINGERPRINT_READ_BYTES`](#max_fingerprint_read_bytes) | constant |  |
| [`MAX_DATA_POINTS_PER_INVOCATION`](#max_data_points_per_invocation) | constant |  |
| [`DATA_POINTS_PER_MINUTE`](#data_points_per_minute) | constant |  |
| [`MAX_DATASET_SERIES`](#max_dataset_series) | constant |  |
| [`OBSERVABILITY_EXTRA_ROWS_REFUSED`](#observability_extra_rows_refused) | constant |  |
| [`OBSERVABILITY_HOT_ROWS_AFTER`](#observability_hot_rows_after) | constant |  |
| [`OBSERVABILITY_DATA_POINT_EVENT`](#observability_data_point_event) | constant |  |
| [`MAX_GENRE_LABELS`](#max_genre_labels) | constant |  |
| [`MAX_GENRE_LABEL_PIECES`](#max_genre_label_pieces) | constant |  |
| [`MAX_GENRE_LABEL_PIECE_BYTES`](#max_genre_label_piece_bytes) | constant |  |
| [`MAX_AI_MODEL_NAME_BYTES`](#max_ai_model_name_bytes) | constant |  |
| [`MAX_AI_MODELS`](#max_ai_models) | constant |  |
| [`MAX_AI_EMBED_TEXTS`](#max_ai_embed_texts) | constant |  |
| [`MAX_AI_EMBED_TEXT_BYTES`](#max_ai_embed_text_bytes) | constant |  |
| [`MAX_AI_EMBED_DIMENSIONS`](#max_ai_embed_dimensions) | constant |  |
| [`MAX_AI_LANGUAGES`](#max_ai_languages) | constant |  |
| [`AI_SPEECH_SAMPLE_RATE_HZ`](#ai_speech_sample_rate_hz) | constant |  |
| [`MAX_AI_SPEECH_AUDIO_BYTES`](#max_ai_speech_audio_bytes) | constant |  |
| [`MAX_AI_SPEECH_HINTS`](#max_ai_speech_hints) | constant |  |
| [`MAX_AI_SPEECH_HINT_BYTES`](#max_ai_speech_hint_bytes) | constant |  |
| [`MAX_AI_SPEECH_TEXT_BYTES`](#max_ai_speech_text_bytes) | constant |  |
| [`MAX_AI_SPEECH_WORDS`](#max_ai_speech_words) | constant |  |
| [`MAX_AI_SPEECH_WORD_BYTES`](#max_ai_speech_word_bytes) | constant |  |
| [`MAX_METADATA_AUDIO_FILES`](#max_metadata_audio_files) | constant |  |
| [`MAX_KV_KEY_BYTES`](#max_kv_key_bytes) | constant |  |
| [`MAX_SOCKET_FRAME_BYTES`](#max_socket_frame_bytes) | constant |  |
| [`MAX_SOCKET_ATTACHMENT_BYTES`](#max_socket_attachment_bytes) | constant |  |
| [`MAX_SOCKETS_PER_INSTANCE`](#max_sockets_per_instance) | constant |  |
| [`MAX_ORIGIN_SOCKETS_PER_INSTANCE`](#max_origin_sockets_per_instance) | constant |  |
| [`MAX_SOCKET_AUTO_RESPONSES`](#max_socket_auto_responses) | constant |  |
| [`MAX_SOCKET_AUTO_RESPONSE_BYTES`](#max_socket_auto_response_bytes) | constant |  |
| [`MIN_SOCKET_HEARTBEAT_MS`](#min_socket_heartbeat_ms) | constant |  |
| [`MAX_SOCKET_HEARTBEAT_MS`](#max_socket_heartbeat_ms) | constant |  |
| [`MAX_SOCKET_HEARTBEAT_MATCHES`](#max_socket_heartbeat_matches) | constant |  |
| [`MAX_SOCKET_TRUST_ANCHORS`](#max_socket_trust_anchors) | constant |  |
| [`MAX_SOCKET_TRUST_ANCHOR_BYTES`](#max_socket_trust_anchor_bytes) | constant |  |
| [`MAX_SOCKET_SERVER_NAME_BYTES`](#max_socket_server_name_bytes) | constant |  |
| [`MAX_SOCKET_URL_BYTES`](#max_socket_url_bytes) | constant |  |
| [`MAX_SOCKET_HEADERS`](#max_socket_headers) | constant |  |
| [`MAX_ORIGIN_HEADERS`](#max_origin_headers) | constant |  |
| [`MAX_ORIGIN_HEADER_BYTES`](#max_origin_header_bytes) | constant |  |
| [`MAX_ORIGIN_TARGET_BYTES`](#max_origin_target_bytes) | constant |  |
| [`MAX_INGRESS_ORIGIN_BYTES`](#max_ingress_origin_bytes) | constant |  |
| [`MAX_ORIGIN_REFUSAL_BODY_BYTES`](#max_origin_refusal_body_bytes) | constant |  |
| [`MAX_WEBHOOK_PULL_BATCH`](#max_webhook_pull_batch) | constant |  |
| [`MAX_WEBHOOK_LEASE_ID_BYTES`](#max_webhook_lease_id_bytes) | constant |  |
| [`MAX_WEBHOOK_VISIBILITY_MS`](#max_webhook_visibility_ms) | constant |  |
| [`MAX_WEBHOOK_BODY_BYTES`](#max_webhook_body_bytes) | constant |  |
| [`MAX_SIGN_IN_PATH_BYTES`](#max_sign_in_path_bytes) | constant |  |
| [`MAX_SIGN_IN_TARGET_BYTES`](#max_sign_in_target_bytes) | constant |  |
| [`MAX_SIGN_IN_HEADERS`](#max_sign_in_headers) | constant |  |
| [`MAX_SIGN_IN_HEADER_BYTES`](#max_sign_in_header_bytes) | constant |  |
| [`MAX_SIGN_IN_REQUEST_BODY_BYTES`](#max_sign_in_request_body_bytes) | constant |  |
| [`MAX_SIGN_IN_RESPONSE_BODY_BYTES`](#max_sign_in_response_body_bytes) | constant |  |
| [`MAX_SIGN_IN_FORM_FIELDS`](#max_sign_in_form_fields) | constant |  |
| [`MAX_SIGN_IN_FIELD_OPTIONS`](#max_sign_in_field_options) | constant |  |
| [`MAX_SIGN_IN_FORM_TEXT_BYTES`](#max_sign_in_form_text_bytes) | constant |  |
| [`MAX_WEBHOOK_HEADERS`](#max_webhook_headers) | constant |  |
| [`MAX_WEBHOOK_NAME_BYTES`](#max_webhook_name_bytes) | constant |  |
| [`MAX_WEBHOOK_HEADER_VALUE_BYTES`](#max_webhook_header_value_bytes) | constant |  |
| [`MAX_WEBHOOK_RESPONSE_BYTES`](#max_webhook_response_bytes) | constant |  |
| [`MAX_WEBHOOK_RESPONSE_MS`](#max_webhook_response_ms) | constant |  |
| [`MAX_PROVISION_TOKEN_BYTES`](#max_provision_token_bytes) | constant |  |
| [`MAX_PROVISION_SECRET_BYTES`](#max_provision_secret_bytes) | constant |  |
| [`MAX_PROVISION_SECRETS`](#max_provision_secrets) | constant |  |
| [`MAX_PROVISION_SETTINGS_BYTES`](#max_provision_settings_bytes) | constant |  |
| [`MAX_PROVISION_SUMMARY_LINES`](#max_provision_summary_lines) | constant |  |
| [`MAX_PROVISION_SUMMARY_LINE_BYTES`](#max_provision_summary_line_bytes) | constant |  |
| [`MAX_KV_METADATA_BYTES`](#max_kv_metadata_bytes) | constant |  |
| [`MAX_NETWORK_GRANT_ENTRIES`](#max_network_grant_entries) | constant |  |
| [`MAX_HOST_ENV_VALUE_BYTES`](#max_host_env_value_bytes) | constant |  |
| [`MAX_HOST_FILE_BYTES`](#max_host_file_bytes) | constant |  |
| [`MAX_HOST_FILES_TOTAL_BYTES`](#max_host_files_total_bytes) | constant |  |
| [`MAX_HOST_FILE_ENTRIES`](#max_host_file_entries) | constant |  |
| [`MAX_SUBSCRIPTION_CHANNEL_BYTES`](#max_subscription_channel_bytes) | constant |  |
| [`MAX_SUBSCRIPTION_CHANNELS`](#max_subscription_channels) | constant |  |
| [`MAX_COMMIT_NOTICES_PER_REQUEST`](#max_commit_notices_per_request) | constant |  |
| [`MAX_TXN_LOCKS_PER_REQUEST`](#max_txn_locks_per_request) | constant |  |
| [`MAX_TXN_LOCK_NAME_BYTES`](#max_txn_lock_name_bytes) | constant |  |
| [`MAX_NOTIFICATION_WAIT_MS`](#max_notification_wait_ms) | constant |  |
| [`MAX_METADATA_EDITION_IDS`](#max_metadata_edition_ids) | constant |  |
| [`MAX_METADATA_GROUP_EDITIONS`](#max_metadata_group_editions) | constant |  |
| [`MAX_METADATA_GROUP_IDENTIFIERS`](#max_metadata_group_identifiers) | constant |  |
| [`MAX_PASSAGE_IDS`](#max_passage_ids) | constant |  |
| [`MAX_PASSAGE_LANGUAGES`](#max_passage_languages) | constant |  |
| [`MAX_PASSAGES`](#max_passages) | constant |  |
| [`MAX_PASSAGE_BYTES`](#max_passage_bytes) | constant |  |
| [`MAX_PASSAGE_FIELD_BYTES`](#max_passage_field_bytes) | constant |  |
| [`MAX_PERSON_IDS`](#max_person_ids) | constant |  |
| [`MAX_PERSON_WORK_IDS`](#max_person_work_ids) | constant |  |
| [`MAX_PERSON_LANGUAGES`](#max_person_languages) | constant |  |
| [`MAX_PERSON_ENTRIES`](#max_person_entries) | constant |  |
| [`MAX_BIOGRAPHY_BYTES`](#max_biography_bytes) | constant |  |
| [`MAX_PERSON_FIELD_BYTES`](#max_person_field_bytes) | constant |  |
| [`MAX_PERSON_LABEL_BYTES`](#max_person_label_bytes) | constant |  |
| [`MAX_PLUGIN_MIGRATION_OPS`](#max_plugin_migration_ops) | constant |  |
| [`MAX_PLUGIN_MIGRATION_TOTAL_OPS`](#max_plugin_migration_total_ops) | constant |  |
| [`MAX_PLUGIN_MIGRATION_REGISTRATION_BYTES`](#max_plugin_migration_registration_bytes) | constant |  |
| [`FEATURE_SCALAR_LIMITS`](#feature_scalar_limits) | constant |  |
| [`FEATURE_STREAMS`](#feature_streams) | constant |  |
| [`FEATURE_STORAGE_COPY`](#feature_storage_copy) | constant |  |
| [`FEATURE_STORAGE_MOVE`](#feature_storage_move) | constant |  |
| [`FEATURE_STORAGE_MOVE_MANY`](#feature_storage_move_many) | constant |  |
| [`FEATURE_STORAGE_DELETE_IF_MATCH`](#feature_storage_delete_if_match) | constant |  |
| [`FEATURE_STORAGE_DELETE_MANY`](#feature_storage_delete_many) | constant |  |
| [`FEATURE_STORAGE_HEAD_MANY`](#feature_storage_head_many) | constant |  |
| [`FEATURE_STORAGE_CONDITIONAL_WRITE`](#feature_storage_conditional_write) | constant |  |
| [`FEATURE_STORAGE_CHECKED_WRITE`](#feature_storage_checked_write) | constant |  |
| [`FEATURE_STORAGE_CHANGES`](#feature_storage_changes) | constant |  |
| [`FEATURE_STORAGE_TRANSLATE_KEYS`](#feature_storage_translate_keys) | constant |  |
| [`FEATURE_STORAGE_CONDITIONED_MOVE`](#feature_storage_conditioned_move) | constant |  |

## Modules

- [`scalar_limits`](scalar_limits.md)
- [`plugin_error`](plugin_error.md)
- [`object_metadata`](object_metadata.md)
- [`object_info`](object_info.md)
- [`list_options`](list_options.md)
- [`list_page`](list_page.md)
- [`byte_range`](byte_range.md)
- [`read_options`](read_options.md)
- [`write_options`](write_options.md)
- [`put_result`](put_result.md)
- [`copy_result`](copy_result.md)
- [`move_options`](move_options.md)
- [`move_result`](move_result.md)
- [`key_pair`](key_pair.md)
- [`move_many_target`](move_many_target.md)
- [`move_many_request`](move_many_request.md)
- [`key_outcome`](key_outcome.md)
- [`move_many_page`](move_many_page.md)
- [`delete_many_result`](delete_many_result.md)
- [`head_many_result`](head_many_result.md)
- [`translate_keys_result`](translate_keys_result.md)
- [`changes_request`](changes_request.md)
- [`object_change`](object_change.md)
- [`changes_page`](changes_page.md)
- [`plugin_describe`](plugin_describe.md)
- [`optional`](optional.md)
- [`exact`](exact.md)
- [`oidc_client_template`](oidc_client_template.md)
- [`oidc_clients_ok`](oidc_clients_ok.md)
- [`oidc_clients_reply`](oidc_clients_reply.md)
- [`extensible_config`](extensible_config.md)
- [`bindings`](bindings.md)
- [`host_value`](host_value.md)
- [`network_grant`](network_grant.md)
- [`setting_network_grant`](setting_network_grant.md)
- [`entrypoints`](entrypoints.md)
- [`entrypoints_reply`](entrypoints_reply.md)
- [`job_invocation`](job_invocation.md)
- [`completed_outcome`](completed_outcome.md)
- [`retryable_outcome`](retryable_outcome.md)
- [`rejected_outcome`](rejected_outcome.md)
- [`cancelled_outcome`](cancelled_outcome.md)
- [`suspended_outcome`](suspended_outcome.md)
- [`job_outcome`](job_outcome.md)
- [`domain_event`](domain_event.md)
- [`event_ack`](event_ack.md)
- [`event_retry`](event_retry.md)
- [`event_reject`](event_reject.md)
- [`event_dead_letter`](event_dead_letter.md)
- [`event_suspended`](event_suspended.md)
- [`event_result`](event_result.md)
- [`event_batch`](event_batch.md)
- [`event_batch_reply`](event_batch_reply.md)
- [`event_read_request`](event_read_request.md)
- [`event_read_page`](event_read_page.md)
- [`event_read_reply`](event_read_reply.md)
- [`job_controller`](job_controller.md)
- [`head_ok`](head_ok.md)
- [`head_reply`](head_reply.md)
- [`list_reply`](list_reply.md)
- [`get_ok`](get_ok.md)
- [`get_reply`](get_reply.md)
- [`put_reply`](put_reply.md)
- [`copy_reply`](copy_reply.md)
- [`move_reply`](move_reply.md)
- [`move_many_reply`](move_many_reply.md)
- [`delete_many_reply`](delete_many_reply.md)
- [`head_many_reply`](head_many_reply.md)
- [`translate_keys_reply`](translate_keys_reply.md)
- [`changes_reply`](changes_reply.md)
- [`empty_reply`](empty_reply.md)
- [`pull_ok`](pull_ok.md)
- [`pull_reply`](pull_reply.md)
- [`open_ok`](open_ok.md)
- [`open_reply`](open_reply.md)
- [`describe_reply`](describe_reply.md)
- [`handle_reply`](handle_reply.md)
- [`health_ok`](health_ok.md)
- [`health_reply`](health_reply.md)
- [`adapter_session_reply`](adapter_session_reply.md)
- [`guest_database_reply`](guest_database_reply.md)
- [`byte_source`](byte_source/README.md)
- [`origin_response`](origin_response.md)
- [`origin_fetch_reply`](origin_fetch_reply.md)
- [`destination`](destination/README.md)
- [`source`](source/README.md)
- [`progress_sink`](progress_sink/README.md)
- [`cancellation`](cancellation/README.md)
- [`job_runner`](job_runner/README.md)
- [`event_consumer`](event_consumer/README.md)
- [`event_publisher`](event_publisher/README.md)
- [`named_database`](named_database.md)
- [`scheduled_handler`](scheduled_handler/README.md)
- [`queue_consumer`](queue_consumer/README.md)
- [`queue_producer`](queue_producer/README.md)
- [`named_queue`](named_queue.md)
- [`kv_namespace`](kv_namespace/README.md)
- [`named_bucket`](named_bucket.md)
- [`metrics_dataset`](metrics_dataset/README.md)
- [`named_metrics_dataset`](named_metrics_dataset.md)
- [`named_kv`](named_kv.md)
- [`sockets`](sockets/README.md)
- [`socket_handler`](socket_handler/README.md)
- [`origin`](origin/README.md)
- [`ingress`](ingress/README.md)
- [`provisioning`](provisioning/README.md)
- [`observability_destination`](observability_destination/README.md)
- [`webhooks`](webhooks/README.md)
- [`webhook_handler`](webhook_handler/README.md)
- [`content_source`](content_source/README.md)
- [`remote_library`](remote_library/README.md)
- [`plugin_cli`](plugin_cli/README.md)
- [`oidc`](oidc/README.md)
- [`metadata_provider`](metadata_provider/README.md)
- [`media_downloader`](media_downloader/README.md)
- [`metadata_files`](metadata_files/README.md)
- [`notifier`](notifier/README.md)
- [`notification_raiser`](notification_raiser/README.md)
- [`ai_models`](ai_models/README.md)
- [`ai_runner`](ai_runner/README.md)
- [`activity`](activity/README.md)
- [`patrons`](patrons/README.md)
- [`library`](library/README.md)
- [`discover`](discover/README.md)
- [`json_enum`](json_enum.md)
- [`event_consumer_spec`](event_consumer_spec.md)
- [`plugin_capabilities`](plugin_capabilities.md)
- [`catalog_capabilities`](catalog_capabilities.md)
- [`rating_scale`](rating_scale.md)
- [`personal_title_ref`](personal_title_ref.md)
- [`brand`](brand.md)
- [`config_option`](config_option.md)
- [`config_option_value`](config_option_value.md)
- [`cli_schema`](cli_schema.md)
- [`cli_command_spec`](cli_command_spec.md)
- [`cli_arg_spec`](cli_arg_spec.md)
- [`cli_arg`](cli_arg.md)
- [`cli_invoke_params`](cli_invoke_params.md)
- [`cli_invoke_result`](cli_invoke_result.md)
- [`cli_schema_reply`](cli_schema_reply.md)
- [`cli_invoke_reply`](cli_invoke_reply.md)
- [`database_adapter_config`](database_adapter_config.md)
- [`diagnose_result`](diagnose_result.md)
- [`diagnose_reply`](diagnose_reply.md)
- [`source_account`](source_account.md)
- [`login_params`](login_params.md)
- [`sign_in_offer`](sign_in_offer.md)
- [`sign_in_request`](sign_in_request.md)
- [`sign_in_response`](sign_in_response.md)
- [`sign_in_form`](sign_in_form.md)
- [`sign_in_field`](sign_in_field.md)
- [`sign_in_field_option`](sign_in_field_option.md)
- [`sign_in_response_reply`](sign_in_response_reply.md)
- [`login_result`](login_result.md)
- [`login_start_result`](login_start_result.md)
- [`login_complete_params`](login_complete_params.md)
- [`login_reply`](login_reply.md)
- [`login_start_reply`](login_start_reply.md)
- [`account_credential`](account_credential.md)
- [`scan_params`](scan_params.md)
- [`media_support`](media_support.md)
- [`identifier`](identifier.md)
- [`credit`](credit.md)
- [`genre_label_piece`](genre_label_piece.md)
- [`genre_label`](genre_label.md)
- [`series_entry`](series_entry.md)
- [`scan_book`](scan_book.md)
- [`scan_page`](scan_page.md)
- [`scan_reply`](scan_reply.md)
- [`fetch_options`](fetch_options.md)
- [`fetch_title_params`](fetch_title_params.md)
- [`account_permission_grant`](account_permission_grant.md)
- [`fetch_resume`](fetch_resume.md)
- [`chapter_marker`](chapter_marker.md)
- [`source_accounts`](source_accounts.md)
- [`source_accounts_reply`](source_accounts_reply.md)
- [`search_catalog_params`](search_catalog_params.md)
- [`expand_candidates_params`](expand_candidates_params.md)
- [`purchase_hint_params`](purchase_hint_params.md)
- [`list_deals_params`](list_deals_params.md)
- [`catalog_detail_params`](catalog_detail_params.md)
- [`revoke_account_params`](revoke_account_params.md)
- [`catalog_hit`](catalog_hit.md)
- [`catalog_hits`](catalog_hits.md)
- [`catalog_hits_reply`](catalog_hits_reply.md)
- [`catalog_detail`](catalog_detail.md)
- [`catalog_detail_reply`](catalog_detail_reply.md)
- [`list_series_params`](list_series_params.md)
- [`list_contributor_params`](list_contributor_params.md)
- [`entity_profile`](entity_profile.md)
- [`entity_listing`](entity_listing.md)
- [`entity_listing_reply`](entity_listing_reply.md)
- [`feed_attribution`](feed_attribution.md)
- [`feed_descriptor`](feed_descriptor.md)
- [`feed_list`](feed_list.md)
- [`feed_list_reply`](feed_list_reply.md)
- [`read_feed_params`](read_feed_params.md)
- [`feed_entry`](feed_entry.md)
- [`feed_page`](feed_page.md)
- [`feed_page_reply`](feed_page_reply.md)
- [`purchase_hint`](purchase_hint.md)
- [`purchase_hint_result`](purchase_hint_result.md)
- [`priced_record`](priced_record.md)
- [`purchase_hint_reply`](purchase_hint_reply.md)
- [`purchase_hints_params`](purchase_hints_params.md)
- [`purchase_hints_result`](purchase_hints_result.md)
- [`purchase_hints_reply`](purchase_hints_reply.md)
- [`quality_offer`](quality_offer.md)
- [`quality_offers_params`](quality_offers_params.md)
- [`title_quality_offer`](title_quality_offer.md)
- [`quality_offers_result`](quality_offers_result.md)
- [`quality_offers_reply`](quality_offers_reply.md)
- [`scan_library_params`](scan_library_params.md)
- [`authenticate_user_params`](authenticate_user_params.md)
- [`external_user`](external_user.md)
- [`external_user_reply`](external_user_reply.md)
- [`event_poll_result`](event_poll_result.md)
- [`event_poll_reply`](event_poll_reply.md)
- [`listening_progress`](listening_progress.md)
- [`sync_listening_result`](sync_listening_result.md)
- [`sync_listening_reply`](sync_listening_reply.md)
- [`plugin_event`](plugin_event.md)
- [`publish_ok`](publish_ok.md)
- [`publish_reply`](publish_reply.md)
- [`invocation`](invocation.md)
- [`queue_message`](queue_message.md)
- [`queue_batch`](queue_batch.md)
- [`queue_retry`](queue_retry.md)
- [`queue_result`](queue_result.md)
- [`queue_batch_ok`](queue_batch_ok.md)
- [`queue_batch_reply`](queue_batch_reply.md)
- [`queue_send_message`](queue_send_message.md)
- [`queue_send_ok`](queue_send_ok.md)
- [`queue_send_reply`](queue_send_reply.md)
- [`kv_put_options`](kv_put_options.md)
- [`kv_get_ok`](kv_get_ok.md)
- [`kv_get_reply`](kv_get_reply.md)
- [`kv_put_ok`](kv_put_ok.md)
- [`kv_delete_ok`](kv_delete_ok.md)
- [`kv_put_reply`](kv_put_reply.md)
- [`kv_delete_reply`](kv_delete_reply.md)
- [`kv_list_options`](kv_list_options.md)
- [`kv_list_key`](kv_list_key.md)
- [`kv_list_ok`](kv_list_ok.md)
- [`kv_list_reply`](kv_list_reply.md)
- [`scheduled_controller`](scheduled_controller.md)
- [`metadata_lookup_params`](metadata_lookup_params.md)
- [`metadata_search_params`](metadata_search_params.md)
- [`metadata_chapters_params`](metadata_chapters_params.md)
- [`metadata_record`](metadata_record.md)
- [`metadata_records`](metadata_records.md)
- [`metadata_records_reply`](metadata_records_reply.md)
- [`metadata_chapter`](metadata_chapter.md)
- [`metadata_chapters`](metadata_chapters.md)
- [`metadata_chapters_reply`](metadata_chapters_reply.md)
- [`metadata_editions_params`](metadata_editions_params.md)
- [`metadata_edition_group`](metadata_edition_group.md)
- [`metadata_editions`](metadata_editions.md)
- [`metadata_editions_reply`](metadata_editions_reply.md)
- [`metadata_passages_params`](metadata_passages_params.md)
- [`metadata_passage`](metadata_passage.md)
- [`metadata_passages`](metadata_passages.md)
- [`metadata_passages_reply`](metadata_passages_reply.md)
- [`person_id`](person_id.md)
- [`metadata_person_params`](metadata_person_params.md)
- [`person_biography`](person_biography.md)
- [`person_picture`](person_picture.md)
- [`metadata_person`](metadata_person.md)
- [`metadata_person_reply`](metadata_person_reply.md)
- [`media_download_params`](media_download_params.md)
- [`download_condition`](download_condition.md)
- [`download_result`](download_result.md)
- [`download_results`](download_results.md)
- [`download_results_reply`](download_results_reply.md)
- [`metadata_file_record`](metadata_file_record.md)
- [`metadata_file_parse_params`](metadata_file_parse_params.md)
- [`metadata_file_parsed`](metadata_file_parsed.md)
- [`metadata_file_parse_reply`](metadata_file_parse_reply.md)
- [`metadata_audio_file`](metadata_audio_file.md)
- [`metadata_file_render_params`](metadata_file_render_params.md)
- [`metadata_file_rendered`](metadata_file_rendered.md)
- [`metadata_file_render_reply`](metadata_file_render_reply.md)
- [`notification_field`](notification_field.md)
- [`notification_message`](notification_message.md)
- [`notify_destination`](notify_destination.md)
- [`message_theme_logo`](message_theme_logo.md)
- [`message_theme`](message_theme.md)
- [`notify_send_params`](notify_send_params.md)
- [`notify_recipient_result`](notify_recipient_result.md)
- [`notify_sent`](notify_sent.md)
- [`notify_delivery_report`](notify_delivery_report.md)
- [`notify_report_params`](notify_report_params.md)
- [`notify_reported`](notify_reported.md)
- [`notify_report_reply`](notify_report_reply.md)
- [`notify_send_reply`](notify_send_reply.md)
- [`notify_validate_params`](notify_validate_params.md)
- [`notify_validated`](notify_validated.md)
- [`notify_validate_reply`](notify_validate_reply.md)
- [`notify_deliverability_params`](notify_deliverability_params.md)
- [`notify_deliverability_check`](notify_deliverability_check.md)
- [`notify_deliverability_advice`](notify_deliverability_advice.md)
- [`notify_deliverability_report`](notify_deliverability_report.md)
- [`notify_deliverability_reply`](notify_deliverability_reply.md)
- [`notify_raise_params`](notify_raise_params.md)
- [`notify_raised`](notify_raised.md)
- [`notify_raise_reply`](notify_raise_reply.md)
- [`data_point`](data_point.md)
- [`data_point_value`](data_point_value.md)
- [`data_points_written`](data_points_written.md)
- [`write_data_points_reply`](write_data_points_reply.md)
- [`ai_model`](ai_model.md)
- [`ai_model_list`](ai_model_list.md)
- [`ai_models_reply`](ai_models_reply.md)
- [`ai_embed_text`](ai_embed_text.md)
- [`ai_text_embeddings_input`](ai_text_embeddings_input.md)
- [`ai_text_embeddings_output`](ai_text_embeddings_output.md)
- [`ai_speech_to_text_input`](ai_speech_to_text_input.md)
- [`ai_speech_word`](ai_speech_word.md)
- [`ai_speech_to_text_output`](ai_speech_to_text_output.md)
- [`ai_input`](ai_input.md)
- [`ai_output`](ai_output.md)
- [`ai_run_params`](ai_run_params.md)
- [`ai_run_ok`](ai_run_ok.md)
- [`ai_run_reply`](ai_run_reply.md)
- [`book_ref`](book_ref.md)
- [`wish_add`](wish_add.md)
- [`activity_follow_ref`](activity_follow_ref.md)
- [`position_set`](position_set.md)
- [`finished_set`](finished_set.md)
- [`reading_status_set`](reading_status_set.md)
- [`rating_set`](rating_set.md)
- [`review_set`](review_set.md)
- [`activity_remove`](activity_remove.md)
- [`activity_change`](activity_change.md)
- [`activity_edit`](activity_edit.md)
- [`activity_changed`](activity_changed.md)
- [`activity_change_reply`](activity_change_reply.md)
- [`activity_query`](activity_query.md)
- [`wish_entry`](wish_entry.md)
- [`follow_entry`](follow_entry.md)
- [`progress_entry`](progress_entry.md)
- [`reading_status_entry`](reading_status_entry.md)
- [`rating_entry`](rating_entry.md)
- [`review_entry`](review_entry.md)
- [`activity_entry`](activity_entry.md)
- [`activity_page`](activity_page.md)
- [`activity_list_reply`](activity_list_reply.md)
- [`patron_list_params`](patron_list_params.md)
- [`patron_entry`](patron_entry.md)
- [`patron_page`](patron_page.md)
- [`patron_list_reply`](patron_list_reply.md)
- [`patron_link_params`](patron_link_params.md)
- [`patron_link_url`](patron_link_url.md)
- [`patron_link_url_reply`](patron_link_url_reply.md)
- [`patron_linked`](patron_linked.md)
- [`patron_linked_reply`](patron_linked_reply.md)
- [`link_code_made`](link_code_made.md)
- [`redeem_code_params`](redeem_code_params.md)
- [`code_redeemed`](code_redeemed.md)
- [`redeem_code_reply`](redeem_code_reply.md)
- [`socket_frame`](socket_frame.md)
- [`socket_header`](socket_header.md)
- [`socket_auto_response`](socket_auto_response.md)
- [`socket_frame_match`](socket_frame_match.md)
- [`socket_heartbeat`](socket_heartbeat.md)
- [`socket_connect_request`](socket_connect_request.md)
- [`socket_info`](socket_info.md)
- [`socket_connect_reply`](socket_connect_reply.md)
- [`socket_list`](socket_list.md)
- [`socket_list_reply`](socket_list_reply.md)
- [`socket_message_reply`](socket_message_reply.md)
- [`socket_message_ok`](socket_message_ok.md)
- [`socket_message`](socket_message.md)
- [`socket_closed`](socket_closed.md)
- [`origin_header`](origin_header.md)
- [`origin_request`](origin_request.md)
- [`origin_refusal`](origin_refusal.md)
- [`origin_connected`](origin_connected.md)
- [`origin_connect_reply`](origin_connect_reply.md)
- [`ingress_started`](ingress_started.md)
- [`ingress_start_reply`](ingress_start_reply.md)
- [`webhook_url`](webhook_url.md)
- [`webhook_url_reply`](webhook_url_reply.md)
- [`webhook_pull_request`](webhook_pull_request.md)
- [`webhook_header`](webhook_header.md)
- [`webhook_delivery`](webhook_delivery.md)
- [`webhook_pull_page`](webhook_pull_page.md)
- [`webhook_pull_reply`](webhook_pull_reply.md)
- [`ingress_health`](ingress_health.md)
- [`ingress_health_reply`](ingress_health_reply.md)
- [`webhook_ack_request`](webhook_ack_request.md)
- [`webhook_delivered`](webhook_delivered.md)
- [`webhook_request`](webhook_request.md)
- [`webhook_response`](webhook_response.md)
- [`webhook_respond_reply`](webhook_respond_reply.md)
- [`provision_grant`](provision_grant.md)
- [`provision_request`](provision_request.md)
- [`provisioned_secret`](provisioned_secret.md)
- [`provisioned`](provisioned.md)
- [`provision_reply`](provision_reply.md)
- [`refresh_credentials_params`](refresh_credentials_params.md)
- [`refresh_credentials_result`](refresh_credentials_result.md)
- [`refresh_credentials_reply`](refresh_credentials_reply.md)
- [`deprovision_request`](deprovision_request.md)
- [`event_poll_params`](event_poll_params.md)
- [`event_ack_params`](event_ack_params.md)
- [`listening_sessions_params`](listening_sessions_params.md)
- [`listening_session`](listening_session.md)
- [`listening_sessions_result`](listening_sessions_result.md)
- [`listening_sessions_reply`](listening_sessions_reply.md)
- [`observability_batch`](observability_batch.md)
- [`observability_partial`](observability_partial.md)
- [`observability_retry`](observability_retry.md)
- [`observability_outcome`](observability_outcome.md)
- [`observability_reply`](observability_reply.md)
- [`observability_query`](observability_query.md)
- [`observability_hot_request`](observability_hot_request.md)
- [`observability_hot_table`](observability_hot_table.md)
- [`observability_hot_rows`](observability_hot_rows.md)
- [`observability_hot_reply`](observability_hot_reply.md)
- [`observability_paged_out_files`](observability_paged_out_files.md)
- [`observability_rows`](observability_rows.md)
- [`observability_query_reply`](observability_query_reply.md)
- [`personal_fields`](personal_fields.md)
- [`read_personal_state_params`](read_personal_state_params.md)
- [`personal_state_entry`](personal_state_entry.md)
- [`read_personal_state_result`](read_personal_state_result.md)
- [`read_personal_state_reply`](read_personal_state_reply.md)
- [`list_wanted_titles_params`](list_wanted_titles_params.md)
- [`wanted_title`](wanted_title.md)
- [`wanted_titles`](wanted_titles.md)
- [`wanted_titles_reply`](wanted_titles_reply.md)
- [`personal_state_change`](personal_state_change.md)
- [`write_personal_state_params`](write_personal_state_params.md)
- [`personal_write_outcome`](personal_write_outcome.md)
- [`write_personal_state_result`](write_personal_state_result.md)
- [`write_personal_state_reply`](write_personal_state_reply.md)
- [`book_search`](book_search.md)
- [`book_summary`](book_summary.md)
- [`book_page`](book_page.md)
- [`book_page_reply`](book_page_reply.md)
- [`book_lookup`](book_lookup.md)
- [`library_edition`](library_edition.md)
- [`library_name`](library_name.md)
- [`library_book`](library_book.md)
- [`library_book_reply`](library_book_reply.md)
- [`name_query`](name_query.md)
- [`name_page`](name_page.md)
- [`name_page_reply`](name_page_reply.md)
- [`download_query`](download_query.md)
- [`download_entry`](download_entry.md)
- [`download_page`](download_page.md)
- [`download_page_reply`](download_page_reply.md)
- [`download_ask`](download_ask.md)
- [`download_asked`](download_asked.md)
- [`download_ask_reply`](download_ask_reply.md)
- [`holding_query`](holding_query.md)
- [`holding_entry`](holding_entry.md)
- [`holding_page`](holding_page.md)
- [`holding_page_reply`](holding_page_reply.md)
- [`fingerprint_query`](fingerprint_query.md)
- [`audio_fingerprint`](audio_fingerprint.md)
- [`fingerprinted_copy`](fingerprinted_copy.md)
- [`fingerprint_page`](fingerprint_page.md)
- [`fingerprint_page_reply`](fingerprint_page_reply.md)
- [`fingerprint_read`](fingerprint_read.md)
- [`fingerprint_bytes`](fingerprint_bytes.md)
- [`fingerprint_bytes_reply`](fingerprint_bytes_reply.md)
- [`listing_query`](listing_query.md)
- [`edition_listing`](edition_listing.md)
- [`listing_page`](listing_page.md)
- [`listing_page_reply`](listing_page_reply.md)
- [`store_search`](store_search.md)
- [`store_listing`](store_listing.md)
- [`store_book`](store_book.md)
- [`store_book_page`](store_book_page.md)
- [`store_book_page_reply`](store_book_page_reply.md)
- [`shelf_info`](shelf_info.md)
- [`shelf_list`](shelf_list.md)
- [`shelf_list_reply`](shelf_list_reply.md)
- [`shelf_query`](shelf_query.md)
- [`match_book`](match_book.md)
- [`match_query`](match_query.md)
- [`book_offer`](book_offer.md)
- [`book_match`](book_match.md)
- [`book_matches`](book_matches.md)
- [`book_matches_reply`](book_matches_reply.md)
- [`book_radar_axis`](book_radar_axis.md)
- [`fetched_stream`](fetched_stream.md)
- [`plain_fetch`](plain_fetch.md)
- [`fetch_title_reply`](fetch_title_reply.md)
- [`db_value`](db_value.md)
- [`db_column`](db_column.md)
- [`db_row`](db_row.md)
- [`db_statement`](db_statement.md)
- [`db_parameter_set`](db_parameter_set.md)
- [`execute_request`](execute_request.md)
- [`sql_span`](sql_span.md)
- [`text_collate_site`](text_collate_site.md)
- [`integer_arith_site`](integer_arith_site.md)
- [`physical_access`](physical_access.md)
- [`resolved_assignment`](resolved_assignment.md)
- [`named_sql_type`](named_sql_type.md)
- [`column_reference`](column_reference.md)
- [`optional_column_reference`](optional_column_reference.md)
- [`foreign_key_constraint`](foreign_key_constraint.md)
- [`table_constraint`](table_constraint.md)
- [`create_table_schema`](create_table_schema.md)
- [`schema_create`](schema_create.md)
- [`schema_action`](schema_action.md)
- [`resolved_statement`](resolved_statement.md)
- [`adapter_receipt`](adapter_receipt.md)
- [`adapter_statement`](adapter_statement.md)
- [`adapter_execute_request`](adapter_execute_request.md)
- [`db_commit_notice`](db_commit_notice.md)
- [`db_subscription`](db_subscription.md)
- [`db_subscription_reply`](db_subscription_reply.md)
- [`db_notifications`](db_notifications.md)
- [`db_notifications_reply`](db_notifications_reply.md)
- [`statement_result`](statement_result.md)
- [`db_timing`](db_timing.md)
- [`execute_reply`](execute_reply.md)
- [`execute_result_reply`](execute_result_reply.md)
- [`execute_stream_head`](execute_stream_head.md)
- [`execute_stream_statement`](execute_stream_statement.md)
- [`execute_stream_frame`](execute_stream_frame.md)
- [`execute_stream_reply`](execute_stream_reply.md)
- [`db_capabilities`](db_capabilities.md)
- [`db_bootstrap_reply`](db_bootstrap_reply.md)
- [`db_bootstrap`](db_bootstrap.md)
- [`db_capabilities_reply`](db_capabilities_reply.md)
- [`database`](database/README.md)
- [`identity_high_water`](identity_high_water.md)
- [`identity_export_reply`](identity_export_reply.md)
- [`db_unit_handle`](db_unit_handle.md)
- [`db_unit_handle_reply`](db_unit_handle_reply.md)
- [`staged_unit_commit`](staged_unit_commit.md)
- [`staged_unit_commit_reply`](staged_unit_commit_reply.md)
- [`user_relations_reply`](user_relations_reply.md)
- [`adapter_database_session`](adapter_database_session/README.md)
- [`guest_database`](guest_database/README.md)
- [`plugin_migration_op`](plugin_migration_op.md)
- [`plugin_migration`](plugin_migration.md)
- [`plugin_migrations_ok`](plugin_migrations_ok.md)
- [`plugin_migrations_reply`](plugin_migrations_reply.md)
- [`plugin_worker`](plugin_worker/README.md)

## Enums

### ObjectChangeKind

```rust
pub enum ObjectChangeKind {
    Changed = 0,
    Upserted = 1,
    Removed = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<ObjectChangeKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### SettingNetworkKind

```rust
pub enum SettingNetworkKind {
    Fetch = 0,
    Tcp = 1,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<SettingNetworkKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### SettingGrantState

```rust
pub enum SettingGrantState {
    Approved = 0,
    Pending = 1,
    Unset = 2,
    Invalid = 3,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<SettingGrantState>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### PluginErrorCode

```rust
pub enum PluginErrorCode {
    InvalidParams = 0,
    Unauthorized = 1,
    Forbidden = 2,
    NotFound = 3,
    Unavailable = 4,
    Unsupported = 5,
    Internal = 6,
    PayloadTooLarge = 7,
    DeadlineExceeded = 8,
    InvalidCursor = 9,
    Cancelled = 10,
    Conflict = 11,
    LimitExceeded = 12,
    RateLimited = 13,
    NetworkNotGranted = 14,
    TransactionAborted = 15,
    OutcomeUnknown = 16,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<PluginErrorCode>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### Entrypoint

```rust
pub enum Entrypoint {
    Storefront = 0,
    Storage = 1,
    DatabaseAdapter = 2,
    RemoteLibrary = 3,
    Cli = 4,
    Oidc = 5,
    Metadata = 6,
    MediaDownload = 7,
    MetadataFiles = 8,
    Notifier = 9,
    Ingress = 10,
    Ai = 11,
    Provisioning = 12,
    ObservabilityDestination = 13,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<Entrypoint>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### PersonalMatch

```rust
pub enum PersonalMatch {
    Products = 0,
    Identifiers = 1,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<PersonalMatch>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### RatingScaleKind

```rust
pub enum RatingScaleKind {
    WholeStars = 0,
    HalfStars = 1,
    Points = 2,
    Thumbs = 3,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<RatingScaleKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### ReadingStatus

```rust
pub enum ReadingStatus {
    Unknown = 0,
    None = 1,
    WantToRead = 2,
    Reading = 3,
    Read = 4,
    DidNotFinish = 5,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<ReadingStatus>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### PortalAuthMode

```rust
pub enum PortalAuthMode {
    Unspecified = 0,
    Password = 1,
    Oauth = 2,
    None = 3,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<PortalAuthMode>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### CliArgKind

```rust
pub enum CliArgKind {
    String = 0,
    Bool = 1,
    Int = 2,
    Path = 3,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<CliArgKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### SignInFieldKind

```rust
pub enum SignInFieldKind {
    Username = 0,
    Password = 1,
    Choice = 2,
    Hidden = 3,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<SignInFieldKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### WorkKind

```rust
pub enum WorkKind {
    Unspecified = 0,
    Book = 1,
    Podcast = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<WorkKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### ExpressionKind

```rust
pub enum ExpressionKind {
    Unspecified = 0,
    Text = 1,
    Narration = 2,
    Dramatisation = 3,
    Graphic = 4,
    OriginalAudio = 5,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<ExpressionKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### MediaKind

```rust
pub enum MediaKind {
    Unspecified = 0,
    Audio = 1,
    Ebook = 2,
    Print = 3,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<MediaKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### IdentifierScheme

```rust
pub enum IdentifierScheme {
    Isbn = 0,
    Asin = 1,
    OpenLibraryEdition = 2,
    OpenLibraryWork = 3,
    HardcoverBook = 4,
    HardcoverEdition = 5,
    CatalogEdition = 6,
    CatalogWork = 7,
    SourceEdition = 8,
    SourceWork = 9,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<IdentifierScheme>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### CreditRole

```rust
pub enum CreditRole {
    Author = 0,
    Narrator = 1,
    Translator = 2,
    Editor = 3,
    Illustrator = 4,
    Publisher = 5,
    Host = 6,
    Cast = 7,
    Adaptor = 8,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<CreditRole>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### CreditLevel

```rust
pub enum CreditLevel {
    RoleDefault = 0,
    Work = 1,
    Expression = 2,
    Edition = 3,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<CreditLevel>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### ScanEntitlement

```rust
pub enum ScanEntitlement {
    Unspecified = 0,
    Purchase = 1,
    Membership = 2,
    Loan = 3,
    Free = 4,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<ScanEntitlement>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### HoldingAccess

```rust
pub enum HoldingAccess {
    Unspecified = 0,
    Available = 1,
    Ended = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<HoldingAccess>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### FetchedFileRole

```rust
pub enum FetchedFileRole {
    Unspecified = 0,
    Part = 1,
    Whole = 2,
    Cover = 3,
    CatalogRecord = 4,
    Annotations = 5,
    Archive = 6,
    CompanionPdf = 7,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<FetchedFileRole>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### ChapterKind

```rust
pub enum ChapterKind {
    Unknown = 0,
    Chapters = 1,
    Tracks = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<ChapterKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### CatalogSort

```rust
pub enum CatalogSort {
    Relevance = 0,
    Popularity = 1,
    Rating = 2,
    Title = 3,
    Author = 4,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<CatalogSort>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### CatalogField

```rust
pub enum CatalogField {
    Any = 0,
    Author = 1,
    Narrator = 2,
    Series = 3,
    Genre = 4,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<CatalogField>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### PriceLookup

```rust
pub enum PriceLookup {
    Unspecified = 0,
    Product = 1,
    Isbn = 2,
    Asin = 3,
    Title = 4,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<PriceLookup>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### Abridgement

```rust
pub enum Abridgement {
    Unknown = 0,
    Unabridged = 1,
    Abridged = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<Abridgement>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### CreditSale

```rust
pub enum CreditSale {
    Unknown = 0,
    Accepted = 1,
    Refused = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<CreditSale>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### Explicitness

```rust
pub enum Explicitness {
    Unknown = 0,
    Clean = 1,
    Explicit = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<Explicitness>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### FeedKind

```rust
pub enum FeedKind {
    Unspecified = 0,
    Bestseller = 1,
    Deals = 2,
    Editorial = 3,
    Award = 4,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<FeedKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### OfferedCodec

```rust
pub enum OfferedCodec {
    Unknown = 0,
    Aac = 1,
    Alac = 2,
    Flac = 3,
    Mp3 = 4,
    Opus = 5,
    Vorbis = 6,
    Eac3 = 7,
    Ac4 = 8,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<OfferedCodec>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### OfferedAacProfile

```rust
pub enum OfferedAacProfile {
    Unknown = 0,
    Lc = 1,
    He = 2,
    HeV2 = 3,
    Xhe = 4,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<OfferedAacProfile>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### InvocationPurpose

```rust
pub enum InvocationPurpose {
    Serve = 0,
    Provision = 1,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<InvocationPurpose>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### PassageKind

```rust
pub enum PassageKind {
    Unspecified = 0,
    Plot = 1,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<PassageKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### RemoteMedia

```rust
pub enum RemoteMedia {
    Image = 0,
    Audio = 1,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<RemoteMedia>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### MetadataField

```rust
pub enum MetadataField {
    Title = 0,
    Subtitle = 1,
    Description = 2,
    Publisher = 3,
    PublishedAt = 4,
    Language = 5,
    Genres = 6,
    Tags = 7,
    Abridgement = 8,
    ExpressionKind = 9,
    Identifiers = 10,
    Credits = 11,
    Series = 12,
    Chapters = 13,
    Duration = 14,
    Explicitness = 15,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<MetadataField>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### NotificationSeverity

```rust
pub enum NotificationSeverity {
    Info = 0,
    Warning = 1,
    Critical = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<NotificationSeverity>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### NotificationAudience

```rust
pub enum NotificationAudience {
    Operational = 0,
    Patron = 1,
    Account = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<NotificationAudience>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### NotificationAlertAction

```rust
pub enum NotificationAlertAction {
    None = 0,
    Trigger = 1,
    Resolve = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<NotificationAlertAction>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### NotifyDestinationKind

```rust
pub enum NotifyDestinationKind {
    Channel = 0,
    Personal = 1,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<NotifyDestinationKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### NotifySendState

```rust
pub enum NotifySendState {
    Accepted = 0,
    Delivered = 1,
    Ambiguous = 2,
    Deferred = 3,
    Rejected = 4,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<NotifySendState>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### NotifyReportKind

```rust
pub enum NotifyReportKind {
    Delivered = 0,
    Delayed = 1,
    Bounced = 2,
    Complaint = 3,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<NotifyReportKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### NotifyCheckOutcome

```rust
pub enum NotifyCheckOutcome {
    Passed = 0,
    Warning = 1,
    Failed = 2,
    Skipped = 3,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<NotifyCheckOutcome>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### AiTask

```rust
pub enum AiTask {
    TextEmbeddings = 0,
    SpeechToText = 1,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<AiTask>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### AiTextRole

```rust
pub enum AiTextRole {
    Document = 0,
    Query = 1,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<AiTextRole>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### ActivityKind

```rust
pub enum ActivityKind {
    Wish = 0,
    Follow = 1,
    Progress = 2,
    ReadingStatus = 3,
    Rating = 4,
    Review = 5,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<ActivityKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### ActivityFollowKind

```rust
pub enum ActivityFollowKind {
    Series = 0,
    Person = 1,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<ActivityFollowKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### ActivityOutcome

```rust
pub enum ActivityOutcome {
    Saved = 0,
    Unchanged = 1,
    Outdated = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<ActivityOutcome>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### LinkCodeKind

```rust
pub enum LinkCodeKind {
    Patron = 0,
    Library = 1,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<LinkCodeKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### ProvisionGrantKind

```rust
pub enum ProvisionGrantKind {
    None = 0,
    ApiToken = 1,
    OauthAccessToken = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<ProvisionGrantKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### ObservabilitySignal

```rust
pub enum ObservabilitySignal {
    Logs = 0,
    Traces = 1,
    Metrics = 2,
    DataPoints = 3,
    Tail = 4,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<ObservabilitySignal>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### ObservabilityEncoding

```rust
pub enum ObservabilityEncoding {
    OtlpJson = 0,
    OtlpProtobuf = 1,
    Records = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<ObservabilityEncoding>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### MetricsTemporality

```rust
pub enum MetricsTemporality {
    Cumulative = 0,
    Delta = 1,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<MetricsTemporality>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### FinishedState

```rust
pub enum FinishedState {
    Unknown = 0,
    Unfinished = 1,
    Finished = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<FinishedState>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### PersonalWriteStatus

```rust
pub enum PersonalWriteStatus {
    Unknown = 0,
    Applied = 1,
    Refused = 2,
    Failed = 3,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<PersonalWriteStatus>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### LibraryNameKind

```rust
pub enum LibraryNameKind {
    Series = 0,
    Author = 1,
    Narrator = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<LibraryNameKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### DownloadState

```rust
pub enum DownloadState {
    Queued = 0,
    Downloading = 1,
    Acquired = 2,
    Failed = 3,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<DownloadState>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### DownloadFilter

```rust
pub enum DownloadFilter {
    All = 0,
    Queued = 1,
    Downloading = 2,
    Acquired = 3,
    Failed = 4,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<DownloadFilter>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### DownloadAskOutcome

```rust
pub enum DownloadAskOutcome {
    Queued = 0,
    Unchanged = 1,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<DownloadAskOutcome>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### DbType

```rust
pub enum DbType {
    Unspecified = 0,
    Bool = 1,
    Int64 = 2,
    Float64 = 3,
    Text = 4,
    Bytes = 5,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<DbType>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### DbStatementKind

```rust
pub enum DbStatementKind {
    Execute = 0,
    Select = 1,
    Returning = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<DbStatementKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### DbResultSelection

```rust
pub enum DbResultSelection {
    Discard = 0,
    AffectedRows = 1,
    Rows = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<DbResultSelection>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### IsolationReq

```rust
pub enum IsolationReq {
    AtomicBatch = 0,
    NestedSavepoint = 1,
    ConsistentSnapshot = 2,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<IsolationReq>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### ResolvedSqlType

```rust
pub enum ResolvedSqlType {
    Integer = 0,
    Real = 1,
    Text = 2,
    Blob = 3,
    Boolean = 4,
    Null = 5,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<ResolvedSqlType>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

### IntegerArithKind

```rust
pub enum IntegerArithKind {
    Add = 0,
    Sub = 1,
    Mul = 2,
    Abs = 3,
}
```

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<IntegerArithKind>`, `HasTypeId`, `Introspect`, `PartialEq`, `TryFrom<u16>`

## Constants

### API_VERSION

```rust
pub const API_VERSION: u32 = 3;
```

### MAX_SCALAR_BYTES

```rust
pub const MAX_SCALAR_BYTES: u32 = 262144;
```

### MAX_STREAM_WINDOW_BYTES

```rust
pub const MAX_STREAM_WINDOW_BYTES: u32 = 1048576;
```

### MAX_LIST_PAGE

```rust
pub const MAX_LIST_PAGE: u32 = 256;
```

### MAX_BATCH_KEYS

```rust
pub const MAX_BATCH_KEYS: u32 = 256;
```

### MAX_CHANGES_PAGE

```rust
pub const MAX_CHANGES_PAGE: u32 = 256;
```

### MAX_CHANGES_CURSOR_BYTES

```rust
pub const MAX_CHANGES_CURSOR_BYTES: u32 = 4096;
```

### MAX_CHECKPOINT_BYTES

```rust
pub const MAX_CHECKPOINT_BYTES: u32 = 65536;
```

### MAX_SCAN_PAGE_BOOKS

```rust
pub const MAX_SCAN_PAGE_BOOKS: u32 = 500;
```

### MAX_SCAN_CURSOR_BYTES

```rust
pub const MAX_SCAN_CURSOR_BYTES: u32 = 4096;
```

### MAX_PERSONAL_STATE_BATCH

```rust
pub const MAX_PERSONAL_STATE_BATCH: u32 = 50;
```

### MAX_REVIEW_TITLE_BYTES

```rust
pub const MAX_REVIEW_TITLE_BYTES: u32 = 256;
```

### MAX_REVIEW_TEXT_BYTES

```rust
pub const MAX_REVIEW_TEXT_BYTES: u32 = 8192;
```

### MAX_PERSONAL_TITLE_IDENTIFIERS

```rust
pub const MAX_PERSONAL_TITLE_IDENTIFIERS: u32 = 16;
```

### MAX_PERSONAL_STORE_REF_BYTES

```rust
pub const MAX_PERSONAL_STORE_REF_BYTES: u32 = 256;
```

### MAX_WANTED_TITLES

```rust
pub const MAX_WANTED_TITLES: u32 = 50;
```

### MAX_WANTED_TITLE_BYTES

```rust
pub const MAX_WANTED_TITLE_BYTES: u32 = 2048;
```

### MAX_WANTED_TITLE_AUTHORS

```rust
pub const MAX_WANTED_TITLE_AUTHORS: u32 = 16;
```

### MAX_WANTED_TITLE_AUTHOR_BYTES

```rust
pub const MAX_WANTED_TITLE_AUTHOR_BYTES: u32 = 256;
```

### MAX_REFRESHED_CREDENTIAL_BYTES

```rust
pub const MAX_REFRESHED_CREDENTIAL_BYTES: u32 = 65536;
```

### MAX_EVENT_CURSOR_BYTES

```rust
pub const MAX_EVENT_CURSOR_BYTES: u32 = 512;
```

### MAX_IDENTIFIER_BYTES

```rust
pub const MAX_IDENTIFIER_BYTES: u32 = 64;
```

### MAX_EXTERNAL_ID_BYTES

```rust
pub const MAX_EXTERNAL_ID_BYTES: u32 = 193;
```

### MAX_CRON_BYTES

```rust
pub const MAX_CRON_BYTES: u32 = 128;
```

### MAX_CONFIG_PAYLOAD_BYTES

```rust
pub const MAX_CONFIG_PAYLOAD_BYTES: u32 = 65536;
```

### MAX_EVENT_PAYLOAD_BYTES

```rust
pub const MAX_EVENT_PAYLOAD_BYTES: u32 = 65536;
```

### MAX_KV_VALUE_BYTES

```rust
pub const MAX_KV_VALUE_BYTES: u32 = 1048576;
```

### MAX_FETCHED_FILES

```rust
pub const MAX_FETCHED_FILES: u32 = 512;
```

### MAX_FETCH_KEY_BYTES

```rust
pub const MAX_FETCH_KEY_BYTES: u32 = 64;
```

### MAX_FETCH_VALIDATOR_BYTES

```rust
pub const MAX_FETCH_VALIDATOR_BYTES: u32 = 256;
```

### MAX_DOWNLOAD_URLS

```rust
pub const MAX_DOWNLOAD_URLS: u32 = 32;
```

### MAX_IMAGE_BYTES

```rust
pub const MAX_IMAGE_BYTES: u32 = 10485760;
```

### MAX_AUDIO_BYTES

```rust
pub const MAX_AUDIO_BYTES: u32 = 33554432;
```

### MAX_DOWNLOAD_HEADER_BYTES

```rust
pub const MAX_DOWNLOAD_HEADER_BYTES: u32 = 1024;
```

### MAX_METADATA_FILE_BYTES

```rust
pub const MAX_METADATA_FILE_BYTES: u32 = 262144;
```

### MAX_METADATA_FILE_DESCRIPTION_BYTES

```rust
pub const MAX_METADATA_FILE_DESCRIPTION_BYTES: u32 = 65536;
```

### MAX_METADATA_FILE_TEXT_BYTES

```rust
pub const MAX_METADATA_FILE_TEXT_BYTES: u32 = 1024;
```

### MAX_METADATA_FILE_LIST_ENTRIES

```rust
pub const MAX_METADATA_FILE_LIST_ENTRIES: u32 = 256;
```

### MAX_METADATA_FILE_CHAPTERS

```rust
pub const MAX_METADATA_FILE_CHAPTERS: u32 = 2000;
```

### MAX_NOTIFICATION_TITLE_BYTES

```rust
pub const MAX_NOTIFICATION_TITLE_BYTES: u32 = 256;
```

### MAX_NOTIFICATION_TEXT_BYTES

```rust
pub const MAX_NOTIFICATION_TEXT_BYTES: u32 = 16384;
```

### MAX_NOTIFICATION_HTML_BYTES

```rust
pub const MAX_NOTIFICATION_HTML_BYTES: u32 = 65536;
```

### MAX_NOTIFICATION_FIELDS

```rust
pub const MAX_NOTIFICATION_FIELDS: u32 = 25;
```

### MAX_NOTIFICATION_FIELD_BYTES

```rust
pub const MAX_NOTIFICATION_FIELD_BYTES: u32 = 1024;
```

### MAX_NOTIFIER_ADDRESS_BYTES

```rust
pub const MAX_NOTIFIER_ADDRESS_BYTES: u32 = 4096;
```

### MAX_MESSAGE_THEME_LOGO_BYTES

```rust
pub const MAX_MESSAGE_THEME_LOGO_BYTES: u32 = 32768;
```

### MAX_NOTIFY_RECIPIENTS

```rust
pub const MAX_NOTIFY_RECIPIENTS: u32 = 50;
```

### MAX_NOTIFY_RECIPIENT_KEY_BYTES

```rust
pub const MAX_NOTIFY_RECIPIENT_KEY_BYTES: u32 = 64;
```

### MAX_NOTIFY_CODE_BYTES

```rust
pub const MAX_NOTIFY_CODE_BYTES: u32 = 32;
```

### MAX_NOTIFY_REPORTS

```rust
pub const MAX_NOTIFY_REPORTS: u32 = 100;
```

### MAX_DELIVERABILITY_CHECKS

```rust
pub const MAX_DELIVERABILITY_CHECKS: u32 = 8;
```

### MAX_DELIVERABILITY_ADVICE

```rust
pub const MAX_DELIVERABILITY_ADVICE: u32 = 32;
```

### DELIVERABILITY_CHECK_DEADLINE_MS

```rust
pub const DELIVERABILITY_CHECK_DEADLINE_MS: u32 = 120000;
```

### MAX_OBSERVABILITY_BATCH_BYTES

```rust
pub const MAX_OBSERVABILITY_BATCH_BYTES: u32 = 491520;
```

### OBSERVABILITY_CALL_DEADLINE_MS

```rust
pub const OBSERVABILITY_CALL_DEADLINE_MS: u32 = 30000;
```

### MAX_OBSERVABILITY_MESSAGE_BYTES

```rust
pub const MAX_OBSERVABILITY_MESSAGE_BYTES: u32 = 1024;
```

### MAX_OBSERVABILITY_RETRY_AFTER_MS

```rust
pub const MAX_OBSERVABILITY_RETRY_AFTER_MS: u32 = 300000;
```

### MAX_OBSERVABILITY_QUERY_SQL_BYTES

```rust
pub const MAX_OBSERVABILITY_QUERY_SQL_BYTES: u32 = 16384;
```

### MAX_OBSERVABILITY_QUERY_ROWS

```rust
pub const MAX_OBSERVABILITY_QUERY_ROWS: u32 = 10000;
```

### MAX_OBSERVABILITY_QUERY_REPLY_BYTES

```rust
pub const MAX_OBSERVABILITY_QUERY_REPLY_BYTES: u32 = 491520;
```

### MAX_OBSERVABILITY_QUERY_COLUMNS

```rust
pub const MAX_OBSERVABILITY_QUERY_COLUMNS: u32 = 256;
```

### MAX_OBSERVABILITY_HOT_ROWS_BYTES

```rust
pub const MAX_OBSERVABILITY_HOT_ROWS_BYTES: u32 = 40960;
```

### MAX_OBSERVABILITY_HOT_SKIP_KEYS

```rust
pub const MAX_OBSERVABILITY_HOT_SKIP_KEYS: u32 = 16;
```

### MAX_OBSERVABILITY_QUERY_EXTRA_TABLES

```rust
pub const MAX_OBSERVABILITY_QUERY_EXTRA_TABLES: u32 = 96;
```

### MAX_OBSERVABILITY_QUERY_SKIP_KEYS

```rust
pub const MAX_OBSERVABILITY_QUERY_SKIP_KEYS: u32 = 512;
```

### MAX_OBSERVABILITY_QUERY_PAGED_OUT_KEYS

```rust
pub const MAX_OBSERVABILITY_QUERY_PAGED_OUT_KEYS: u32 = 512;
```

### MAX_DATA_POINT_BLOBS

```rust
pub const MAX_DATA_POINT_BLOBS: u32 = 20;
```

### MAX_DATA_POINT_DOUBLES

```rust
pub const MAX_DATA_POINT_DOUBLES: u32 = 20;
```

### MAX_DATA_POINT_INDEXES

```rust
pub const MAX_DATA_POINT_INDEXES: u32 = 1;
```

### MAX_DATA_POINT_BLOB_BYTES

```rust
pub const MAX_DATA_POINT_BLOB_BYTES: u32 = 16384;
```

### MAX_DATA_POINT_INDEX_BYTES

```rust
pub const MAX_DATA_POINT_INDEX_BYTES: u32 = 96;
```

### ACTIVITY_CALLS_PER_MINUTE

```rust
pub const ACTIVITY_CALLS_PER_MINUTE: u32 = 120;
```

### PATRON_CALLS_PER_MINUTE

```rust
pub const PATRON_CALLS_PER_MINUTE: u32 = 60;
```

### MAX_ACTIVITY_PAGE

```rust
pub const MAX_ACTIVITY_PAGE: u32 = 200;
```

### MAX_ACTIVITY_CURSOR_BYTES

```rust
pub const MAX_ACTIVITY_CURSOR_BYTES: u32 = 512;
```

### MAX_ACTIVITY_ID_BYTES

```rust
pub const MAX_ACTIVITY_ID_BYTES: u32 = 256;
```

### MAX_WISH_TEXT_BYTES

```rust
pub const MAX_WISH_TEXT_BYTES: u32 = 1024;
```

### MAX_PATRON_EXTERNAL_ID_BYTES

```rust
pub const MAX_PATRON_EXTERNAL_ID_BYTES: u32 = 256;
```

### MAX_PATRON_LINK_LABEL_BYTES

```rust
pub const MAX_PATRON_LINK_LABEL_BYTES: u32 = 128;
```

### LINK_CODE_CHARS

```rust
pub const LINK_CODE_CHARS: u32 = 8;
```

### LINK_CODE_LIFETIME_MS

```rust
pub const LINK_CODE_LIFETIME_MS: u32 = 600000;
```

### LIBRARY_CALLS_PER_MINUTE

```rust
pub const LIBRARY_CALLS_PER_MINUTE: u32 = 120;
```

### DISCOVER_CALLS_PER_MINUTE

```rust
pub const DISCOVER_CALLS_PER_MINUTE: u32 = 20;
```

### MAX_STORE_BOOK_PAGE

```rust
pub const MAX_STORE_BOOK_PAGE: u32 = 48;
```

### MAX_MATCH_BOOKS

```rust
pub const MAX_MATCH_BOOKS: u32 = 48;
```

### MAX_OFFER_BOOKS

```rust
pub const MAX_OFFER_BOOKS: u32 = 5;
```

### MAX_MATCH_TEXT_BYTES

```rust
pub const MAX_MATCH_TEXT_BYTES: u32 = 32768;
```

### MAX_SEARCH_TEXT_BYTES

```rust
pub const MAX_SEARCH_TEXT_BYTES: u32 = 256;
```

### MAX_FINGERPRINT_FILES

```rust
pub const MAX_FINGERPRINT_FILES: u32 = 2000;
```

### MAX_FINGERPRINT_READ_BYTES

```rust
pub const MAX_FINGERPRINT_READ_BYTES: u32 = 131072;
```

### MAX_DATA_POINTS_PER_INVOCATION

```rust
pub const MAX_DATA_POINTS_PER_INVOCATION: u32 = 250;
```

### DATA_POINTS_PER_MINUTE

```rust
pub const DATA_POINTS_PER_MINUTE: u32 = 1000;
```

### MAX_DATASET_SERIES

```rust
pub const MAX_DATASET_SERIES: u32 = 1000;
```

### OBSERVABILITY_EXTRA_ROWS_REFUSED

```rust
pub const OBSERVABILITY_EXTRA_ROWS_REFUSED: &str = "extraRows";
```

### OBSERVABILITY_HOT_ROWS_AFTER

```rust
pub const OBSERVABILITY_HOT_ROWS_AFTER: &str = "after:";
```

### OBSERVABILITY_DATA_POINT_EVENT

```rust
pub const OBSERVABILITY_DATA_POINT_EVENT: &str = "bookclerk.data_point";
```

### MAX_GENRE_LABELS

```rust
pub const MAX_GENRE_LABELS: u32 = 64;
```

### MAX_GENRE_LABEL_PIECES

```rust
pub const MAX_GENRE_LABEL_PIECES: u32 = 8;
```

### MAX_GENRE_LABEL_PIECE_BYTES

```rust
pub const MAX_GENRE_LABEL_PIECE_BYTES: u32 = 256;
```

### MAX_AI_MODEL_NAME_BYTES

```rust
pub const MAX_AI_MODEL_NAME_BYTES: u32 = 192;
```

### MAX_AI_MODELS

```rust
pub const MAX_AI_MODELS: u32 = 64;
```

### MAX_AI_EMBED_TEXTS

```rust
pub const MAX_AI_EMBED_TEXTS: u32 = 64;
```

### MAX_AI_EMBED_TEXT_BYTES

```rust
pub const MAX_AI_EMBED_TEXT_BYTES: u32 = 16384;
```

### MAX_AI_EMBED_DIMENSIONS

```rust
pub const MAX_AI_EMBED_DIMENSIONS: u32 = 4096;
```

### MAX_AI_LANGUAGES

```rust
pub const MAX_AI_LANGUAGES: u32 = 64;
```

### AI_SPEECH_SAMPLE_RATE_HZ

```rust
pub const AI_SPEECH_SAMPLE_RATE_HZ: u32 = 16000;
```

### MAX_AI_SPEECH_AUDIO_BYTES

```rust
pub const MAX_AI_SPEECH_AUDIO_BYTES: u32 = 1920000;
```

### MAX_AI_SPEECH_HINTS

```rust
pub const MAX_AI_SPEECH_HINTS: u32 = 64;
```

### MAX_AI_SPEECH_HINT_BYTES

```rust
pub const MAX_AI_SPEECH_HINT_BYTES: u32 = 128;
```

### MAX_AI_SPEECH_TEXT_BYTES

```rust
pub const MAX_AI_SPEECH_TEXT_BYTES: u32 = 16384;
```

### MAX_AI_SPEECH_WORDS

```rust
pub const MAX_AI_SPEECH_WORDS: u32 = 1024;
```

### MAX_AI_SPEECH_WORD_BYTES

```rust
pub const MAX_AI_SPEECH_WORD_BYTES: u32 = 128;
```

### MAX_METADATA_AUDIO_FILES

```rust
pub const MAX_METADATA_AUDIO_FILES: u32 = 4096;
```

### MAX_KV_KEY_BYTES

```rust
pub const MAX_KV_KEY_BYTES: u32 = 512;
```

### MAX_SOCKET_FRAME_BYTES

```rust
pub const MAX_SOCKET_FRAME_BYTES: u32 = 262144;
```

### MAX_SOCKET_ATTACHMENT_BYTES

```rust
pub const MAX_SOCKET_ATTACHMENT_BYTES: u32 = 2048;
```

### MAX_SOCKETS_PER_INSTANCE

```rust
pub const MAX_SOCKETS_PER_INSTANCE: u32 = 8;
```

### MAX_ORIGIN_SOCKETS_PER_INSTANCE

```rust
pub const MAX_ORIGIN_SOCKETS_PER_INSTANCE: u32 = 256;
```

### MAX_SOCKET_AUTO_RESPONSES

```rust
pub const MAX_SOCKET_AUTO_RESPONSES: u32 = 4;
```

### MAX_SOCKET_AUTO_RESPONSE_BYTES

```rust
pub const MAX_SOCKET_AUTO_RESPONSE_BYTES: u32 = 256;
```

### MIN_SOCKET_HEARTBEAT_MS

```rust
pub const MIN_SOCKET_HEARTBEAT_MS: u32 = 1000;
```

### MAX_SOCKET_HEARTBEAT_MS

```rust
pub const MAX_SOCKET_HEARTBEAT_MS: u32 = 3600000;
```

### MAX_SOCKET_HEARTBEAT_MATCHES

```rust
pub const MAX_SOCKET_HEARTBEAT_MATCHES: u32 = 4;
```

### MAX_SOCKET_TRUST_ANCHORS

```rust
pub const MAX_SOCKET_TRUST_ANCHORS: u32 = 4;
```

### MAX_SOCKET_TRUST_ANCHOR_BYTES

```rust
pub const MAX_SOCKET_TRUST_ANCHOR_BYTES: u32 = 8192;
```

### MAX_SOCKET_SERVER_NAME_BYTES

```rust
pub const MAX_SOCKET_SERVER_NAME_BYTES: u32 = 253;
```

### MAX_SOCKET_URL_BYTES

```rust
pub const MAX_SOCKET_URL_BYTES: u32 = 2048;
```

### MAX_SOCKET_HEADERS

```rust
pub const MAX_SOCKET_HEADERS: u32 = 16;
```

### MAX_ORIGIN_HEADERS

```rust
pub const MAX_ORIGIN_HEADERS: u32 = 128;
```

### MAX_ORIGIN_HEADER_BYTES

```rust
pub const MAX_ORIGIN_HEADER_BYTES: u32 = 65536;
```

### MAX_ORIGIN_TARGET_BYTES

```rust
pub const MAX_ORIGIN_TARGET_BYTES: u32 = 8192;
```

### MAX_INGRESS_ORIGIN_BYTES

```rust
pub const MAX_INGRESS_ORIGIN_BYTES: u32 = 253;
```

### MAX_ORIGIN_REFUSAL_BODY_BYTES

```rust
pub const MAX_ORIGIN_REFUSAL_BODY_BYTES: u32 = 65536;
```

### MAX_WEBHOOK_PULL_BATCH

```rust
pub const MAX_WEBHOOK_PULL_BATCH: u32 = 100;
```

### MAX_WEBHOOK_LEASE_ID_BYTES

```rust
pub const MAX_WEBHOOK_LEASE_ID_BYTES: u32 = 128;
```

### MAX_WEBHOOK_VISIBILITY_MS

```rust
pub const MAX_WEBHOOK_VISIBILITY_MS: u32 = 43200000;
```

### MAX_WEBHOOK_BODY_BYTES

```rust
pub const MAX_WEBHOOK_BODY_BYTES: u32 = 1048576;
```

### MAX_SIGN_IN_PATH_BYTES

```rust
pub const MAX_SIGN_IN_PATH_BYTES: u32 = 256;
```

### MAX_SIGN_IN_TARGET_BYTES

```rust
pub const MAX_SIGN_IN_TARGET_BYTES: u32 = 8192;
```

### MAX_SIGN_IN_HEADERS

```rust
pub const MAX_SIGN_IN_HEADERS: u32 = 64;
```

### MAX_SIGN_IN_HEADER_BYTES

```rust
pub const MAX_SIGN_IN_HEADER_BYTES: u32 = 32768;
```

### MAX_SIGN_IN_REQUEST_BODY_BYTES

```rust
pub const MAX_SIGN_IN_REQUEST_BODY_BYTES: u32 = 1048576;
```

### MAX_SIGN_IN_RESPONSE_BODY_BYTES

```rust
pub const MAX_SIGN_IN_RESPONSE_BODY_BYTES: u32 = 8388608;
```

### MAX_SIGN_IN_FORM_FIELDS

```rust
pub const MAX_SIGN_IN_FORM_FIELDS: u32 = 16;
```

### MAX_SIGN_IN_FIELD_OPTIONS

```rust
pub const MAX_SIGN_IN_FIELD_OPTIONS: u32 = 64;
```

### MAX_SIGN_IN_FORM_TEXT_BYTES

```rust
pub const MAX_SIGN_IN_FORM_TEXT_BYTES: u32 = 1024;
```

### MAX_WEBHOOK_HEADERS

```rust
pub const MAX_WEBHOOK_HEADERS: u32 = 16;
```

### MAX_WEBHOOK_NAME_BYTES

```rust
pub const MAX_WEBHOOK_NAME_BYTES: u32 = 32;
```

### MAX_WEBHOOK_HEADER_VALUE_BYTES

```rust
pub const MAX_WEBHOOK_HEADER_VALUE_BYTES: u32 = 8192;
```

### MAX_WEBHOOK_RESPONSE_BYTES

```rust
pub const MAX_WEBHOOK_RESPONSE_BYTES: u32 = 262144;
```

### MAX_WEBHOOK_RESPONSE_MS

```rust
pub const MAX_WEBHOOK_RESPONSE_MS: u32 = 10000;
```

### MAX_PROVISION_TOKEN_BYTES

```rust
pub const MAX_PROVISION_TOKEN_BYTES: u32 = 4096;
```

### MAX_PROVISION_SECRET_BYTES

```rust
pub const MAX_PROVISION_SECRET_BYTES: u32 = 1024;
```

### MAX_PROVISION_SECRETS

```rust
pub const MAX_PROVISION_SECRETS: u32 = 16;
```

### MAX_PROVISION_SETTINGS_BYTES

```rust
pub const MAX_PROVISION_SETTINGS_BYTES: u32 = 16384;
```

### MAX_PROVISION_SUMMARY_LINES

```rust
pub const MAX_PROVISION_SUMMARY_LINES: u32 = 8;
```

### MAX_PROVISION_SUMMARY_LINE_BYTES

```rust
pub const MAX_PROVISION_SUMMARY_LINE_BYTES: u32 = 200;
```

### MAX_KV_METADATA_BYTES

```rust
pub const MAX_KV_METADATA_BYTES: u32 = 1024;
```

### MAX_NETWORK_GRANT_ENTRIES

```rust
pub const MAX_NETWORK_GRANT_ENTRIES: u32 = 256;
```

### MAX_HOST_ENV_VALUE_BYTES

```rust
pub const MAX_HOST_ENV_VALUE_BYTES: u32 = 8192;
```

### MAX_HOST_FILE_BYTES

```rust
pub const MAX_HOST_FILE_BYTES: u32 = 16384;
```

### MAX_HOST_FILES_TOTAL_BYTES

```rust
pub const MAX_HOST_FILES_TOTAL_BYTES: u32 = 32768;
```

### MAX_HOST_FILE_ENTRIES

```rust
pub const MAX_HOST_FILE_ENTRIES: u32 = 64;
```

### MAX_SUBSCRIPTION_CHANNEL_BYTES

```rust
pub const MAX_SUBSCRIPTION_CHANNEL_BYTES: u32 = 32;
```

### MAX_SUBSCRIPTION_CHANNELS

```rust
pub const MAX_SUBSCRIPTION_CHANNELS: u32 = 16;
```

### MAX_COMMIT_NOTICES_PER_REQUEST

```rust
pub const MAX_COMMIT_NOTICES_PER_REQUEST: u32 = 16;
```

### MAX_TXN_LOCKS_PER_REQUEST

```rust
pub const MAX_TXN_LOCKS_PER_REQUEST: u32 = 16;
```

### MAX_TXN_LOCK_NAME_BYTES

```rust
pub const MAX_TXN_LOCK_NAME_BYTES: u32 = 64;
```

### MAX_NOTIFICATION_WAIT_MS

```rust
pub const MAX_NOTIFICATION_WAIT_MS: u32 = 30000;
```

### MAX_METADATA_EDITION_IDS

```rust
pub const MAX_METADATA_EDITION_IDS: u32 = 50;
```

### MAX_METADATA_GROUP_EDITIONS

```rust
pub const MAX_METADATA_GROUP_EDITIONS: u32 = 64;
```

### MAX_METADATA_GROUP_IDENTIFIERS

```rust
pub const MAX_METADATA_GROUP_IDENTIFIERS: u32 = 512;
```

### MAX_PASSAGE_IDS

```rust
pub const MAX_PASSAGE_IDS: u32 = 64;
```

### MAX_PASSAGE_LANGUAGES

```rust
pub const MAX_PASSAGE_LANGUAGES: u32 = 8;
```

### MAX_PASSAGES

```rust
pub const MAX_PASSAGES: u32 = 8;
```

### MAX_PASSAGE_BYTES

```rust
pub const MAX_PASSAGE_BYTES: u32 = 65536;
```

### MAX_PASSAGE_FIELD_BYTES

```rust
pub const MAX_PASSAGE_FIELD_BYTES: u32 = 2048;
```

### MAX_PERSON_IDS

```rust
pub const MAX_PERSON_IDS: u32 = 16;
```

### MAX_PERSON_WORK_IDS

```rust
pub const MAX_PERSON_WORK_IDS: u32 = 32;
```

### MAX_PERSON_LANGUAGES

```rust
pub const MAX_PERSON_LANGUAGES: u32 = 8;
```

### MAX_PERSON_ENTRIES

```rust
pub const MAX_PERSON_ENTRIES: u32 = 8;
```

### MAX_BIOGRAPHY_BYTES

```rust
pub const MAX_BIOGRAPHY_BYTES: u32 = 32768;
```

### MAX_PERSON_FIELD_BYTES

```rust
pub const MAX_PERSON_FIELD_BYTES: u32 = 2048;
```

### MAX_PERSON_LABEL_BYTES

```rust
pub const MAX_PERSON_LABEL_BYTES: u32 = 128;
```

### MAX_PLUGIN_MIGRATION_OPS

```rust
pub const MAX_PLUGIN_MIGRATION_OPS: u32 = 256;
```

### MAX_PLUGIN_MIGRATION_TOTAL_OPS

```rust
pub const MAX_PLUGIN_MIGRATION_TOTAL_OPS: u32 = 2048;
```

### MAX_PLUGIN_MIGRATION_REGISTRATION_BYTES

```rust
pub const MAX_PLUGIN_MIGRATION_REGISTRATION_BYTES: u32 = 262144;
```

### FEATURE_SCALAR_LIMITS

```rust
pub const FEATURE_SCALAR_LIMITS: &str = "rpc.scalarLimits";
```

### FEATURE_STREAMS

```rust
pub const FEATURE_STREAMS: &str = "rpc.streams";
```

### FEATURE_STORAGE_COPY

```rust
pub const FEATURE_STORAGE_COPY: &str = "storage.copy";
```

### FEATURE_STORAGE_MOVE

```rust
pub const FEATURE_STORAGE_MOVE: &str = "storage.move";
```

### FEATURE_STORAGE_MOVE_MANY

```rust
pub const FEATURE_STORAGE_MOVE_MANY: &str = "storage.moveMany";
```

### FEATURE_STORAGE_DELETE_IF_MATCH

```rust
pub const FEATURE_STORAGE_DELETE_IF_MATCH: &str = "storage.deleteIfMatch";
```

### FEATURE_STORAGE_DELETE_MANY

```rust
pub const FEATURE_STORAGE_DELETE_MANY: &str = "storage.deleteMany";
```

### FEATURE_STORAGE_HEAD_MANY

```rust
pub const FEATURE_STORAGE_HEAD_MANY: &str = "storage.headMany";
```

### FEATURE_STORAGE_CONDITIONAL_WRITE

```rust
pub const FEATURE_STORAGE_CONDITIONAL_WRITE: &str = "storage.conditionalWrite";
```

### FEATURE_STORAGE_CHECKED_WRITE

```rust
pub const FEATURE_STORAGE_CHECKED_WRITE: &str = "storage.checkedWrite";
```

### FEATURE_STORAGE_CHANGES

```rust
pub const FEATURE_STORAGE_CHANGES: &str = "storage.changes";
```

### FEATURE_STORAGE_TRANSLATE_KEYS

```rust
pub const FEATURE_STORAGE_TRANSLATE_KEYS: &str = "storage.translateKeys";
```

### FEATURE_STORAGE_CONDITIONED_MOVE

```rust
pub const FEATURE_STORAGE_CONDITIONED_MOVE: &str = "storage.conditionedMove";
```
