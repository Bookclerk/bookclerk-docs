# Rust crates

Generated from rustdoc JSON for the Bookclerk workspace's libraries.
To write a native plugin, use the [Rust plugin SDK](../../plugins/sdk/rust/README.md).

## Plugin interface

The plugin ABI, the `plugin.toml` manifest and the plugin author CLI.

| Crate | Description |
| --- | --- |
| [`bookclerk_plugin_abi`](bookclerk_plugin_abi/README.md) | Authoritative Bookclerk plugin Workers RPC ABI (schema + shared types) |
| [`bookclerk_plugin_manifest`](bookclerk_plugin_manifest/README.md) | plugin.toml parse, validate, and canonical format (no host deps) |
| [`bookclerk_plugin_tools`](bookclerk_plugin_tools/README.md) | Bookclerk plugin author CLI (`bookclerk-plugin`: check / fmt / sync-embed / package / smoke / test) |

## Plugins

First-party plugins: databases, destinations, sources and integrations.

| Crate | Description |
| --- | --- |
| [`bookclerk_plugin_ai_embedder`](bookclerk_plugin_ai_embedder/README.md) | Text-embedding model plugin: runs cut ONNX embedding models from language row packs inside the plugin jail |
| [`bookclerk_plugin_ai_transcriber`](bookclerk_plugin_ai_transcriber/README.md) | Speech-to-text model plugin: runs speech models on audiobook audio inside the plugin jail |
| [`bookclerk_plugin_database_postgres`](bookclerk_plugin_database_postgres/README.md) | Optional PostgreSQL library database plugin (Workers RPC guest) |
| [`bookclerk_plugin_database_sqlite`](bookclerk_plugin_database_sqlite/README.md) | Platform SQLite library database plugin (Workers RPC guest) |
| [`bookclerk_plugin_destination_local`](bookclerk_plugin_destination_local/README.md) | Local filesystem output plugin: Workers RPC guest for Bookclerk |
| [`bookclerk_plugin_observability_store`](bookclerk_plugin_observability_store/README.md) | Local observability store: keeps logs, traces and metrics as Parquet and answers SQL over them |
| [`bookclerk_plugin_source_audible`](bookclerk_plugin_source_audible/README.md) | Audible storefront plugin guest (jailed native binary) |

## Host internals

The crates the hosts are built from. Not a stable API.

| Crate | Description |
| --- | --- |
| [`bookclerk_acquire`](bookclerk_acquire/README.md) | End-to-end acquire pipeline: license, download, decrypt, store |
| [`bookclerk_archive`](bookclerk_archive/README.md) | Bounded, sans-IO extraction of uploaded ZIP and tar archives: entry path policy, size and ratio limits, and the report the media worker returns |
| [`bookclerk_audible_catalog`](bookclerk_audible_catalog/README.md) | Unauthenticated Audible catalog HTTP (search, genres, ratings, reviews) shared by the Audible guest and host enrichment, plus sans-IO parsing of the account holder's own state |
| [`bookclerk_codecs`](bookclerk_codecs/README.md) | Codecs, muxers and tag writers that run inside the media worker (no DRM) |
| [`bookclerk_config`](bookclerk_config/README.md) | Bookclerk settings, paths, and naming template config |
| [`bookclerk_control_plane`](bookclerk_control_plane/README.md) | Database-backed control plane: node identity, enrollment, deployments, branches and typed configuration |
| [`bookclerk_cover`](bookclerk_cover/README.md) | Cover image pipeline: sniff, decode under limits, resize and re-encode untrusted cover art as JPEG |
| [`bookclerk_db_exec`](bookclerk_db_exec/README.md) | Neutral SQL executor and transaction injects for database guests |
| [`bookclerk_db_guest`](bookclerk_db_guest/README.md) | First-party database guest session workers (SeaORM proxy, host IR envelopes) |
| [`bookclerk_db_testkit`](bookclerk_db_testkit/README.md) | Contract conformance test kit: capability profiles, begin refusal, fault injection and the database adapter conformance suite |
| [`bookclerk_db_testkit_store`](bookclerk_db_testkit_store/README.md) | Test kit for host code over the library store: an in-memory library under a database capability profile, and the in-process sqlite store openers tests use |
| [`bookclerk_demo_seed`](bookclerk_demo_seed/README.md) | Fills a fresh hosted-demo library with a second member, their books, wishlist and offline branch |
| [`bookclerk_discover`](bookclerk_discover/README.md) | Recommendations, embeddings, listening sync, and title request helpers |
| [`bookclerk_enrich`](bookclerk_enrich/README.md) | Source-agnostic Audible metadata enrichment (catalog search, metadata providers, confidence scoring) |
| [`bookclerk_fingerprint`](bookclerk_fingerprint/README.md) | Acoustic fingerprints of audiobook audio: Chromaprint over decoded PCM, and the stored segment format |
| [`bookclerk_genres`](bookclerk_genres/README.md) | Bookclerk's genre vocabulary and the sans-IO matcher that maps store and metadata genre labels onto it |
| [`bookclerk_intake`](bookclerk_intake/README.md) | Groups a drop folder's listing into items and decides when each has settled, without IO |
| [`bookclerk_integrations`](bookclerk_integrations/README.md) | Outbound integration framework (traits, registry, portal, claim tickets) |
| [`bookclerk_keystore`](bookclerk_keystore/README.md) | OS keychain access for the Bookclerk library key: Keychain Services, Credential Manager and Secret Service |
| [`bookclerk_language`](bookclerk_language/README.md) | Language codes in one spelling |
| [`bookclerk_libav`](bookclerk_libav/README.md) | Decoders-only FFmpeg (AC-3/E-AC-3, WMA, AMR), the reference Bookclerk's decoders are tested against |
| [`bookclerk_library`](bookclerk_library/README.md) | Library database schema, migrations, and book records |
| [`bookclerk_library_schema`](bookclerk_library_schema/README.md) | Library database schema, migrations, entities and canonical SQL plans, below the store |
| [`bookclerk_media`](bookclerk_media/README.md) | Media jobs hosts ask for, and the pool of confined workers that runs them |
| [`bookclerk_migrate`](bookclerk_migrate/README.md) | Import/export classic Libation Files and native Bookclerk backups |
| [`bookclerk_model_pack`](bookclerk_model_pack/README.md) | Layout of an embedding model on disk: the model description, the cut graph, the tokenizer and the token-row packs per language |
| [`bookclerk_mp4`](bookclerk_mp4/README.md) | ISO-BMFF container plumbing shared by media packaging and store plugins (no cryptography) |
| [`bookclerk_naming`](bookclerk_naming/README.md) | Port of Libation's NamingTemplate tag-template engine (Chardonnay parity) |
| [`bookclerk_node_client`](bookclerk_node_client/README.md) | Branch-node client: enrollment, the pinned owner socket, heartbeats, claimed work, token write-back, wakes and resume |
| [`bookclerk_node_proto`](bookclerk_node_proto/README.md) | Branch-node protocol: node API frames, handshake signatures, key checks, and sealed boxes |
| [`bookclerk_observability`](bookclerk_observability/README.md) | Observability destinations: the observability settings document, head sampling, per-destination buffers, OTLP batches and built-in metrics |
| [`bookclerk_oidc`](bookclerk_oidc/README.md) | What a sign-in provider's answers mean: ID tokens, key sets, discovery documents and profiles |
| [`bookclerk_paths`](bookclerk_paths/README.md) | Path resolution that also works inside a Windows AppContainer |
| [`bookclerk_player_api`](bookclerk_player_api/README.md) | Sans-IO request parsers, response shapes and Socket.io framing of the host's /player API for audiobook player apps |
| [`bookclerk_player_engine`](bookclerk_player_engine/README.md) | Native playback for the desktop window: speed change, rate conversion and one-track playback over PCM from the media worker |
| [`bookclerk_plugin_abi_sql`](bookclerk_plugin_abi_sql/README.md) | BookclerkSQL types, grammar and guest admission of the Bookclerk plugin ABI |
| [`bookclerk_plugin_abi_wire`](bookclerk_plugin_abi_wire/README.md) | Generated Cap'n Proto code and wire DTO codecs of the Bookclerk plugin ABI |
| [`bookclerk_plugin_catalog`](bookclerk_plugin_catalog/README.md) | Registry-neutral plugin discovery, manifests, and secure install |
| [`bookclerk_plugin_host`](bookclerk_plugin_host/README.md) | External plugin host: discovery, spawn, consent, and workerd-fronted guests |
| [`bookclerk_resolve`](bookclerk_resolve/README.md) | Sans-IO resolver that maps store listings to FRBR works, expressions and editions |
| [`bookclerk_sandbox`](bookclerk_sandbox/README.md) | Portable, unprivileged process confinement (Landlock/seccomp, Seatbelt, AppContainer) |
| [`bookclerk_scan_delta`](bookclerk_scan_delta/README.md) | Hash-based scan deltas for first-party storefronts with no change feed, kept in the plugin's own database |
| [`bookclerk_search`](bookclerk_search/README.md) | Full-text search over library works (Tantivy) |
| [`bookclerk_search_words`](bookclerk_search_words/README.md) | Turns search words into a model's vector inside the search-words Worker (tools/search-words), built to Wasm |
| [`bookclerk_secrets`](bookclerk_secrets/README.md) | Bookclerk's keys and sealing: master.key, sealed secrets, password and token hashing, the database credential |
| [`bookclerk_sentencepiece`](bookclerk_sentencepiece/README.md) | SentencePiece BPE tokenizer for models in the SentencePiece Lite format, in safe Rust |
| [`bookclerk_source`](bookclerk_source/README.md) | Host-side ContentSource trait and source registry; re-exports the storefront types guests share |
| [`bookclerk_storage`](bookclerk_storage/README.md) | Pluggable storage backends for acquired audiobooks |
| [`bookclerk_storefront`](bookclerk_storefront/README.md) | Types storefront guests share with the host: DTOs, ABI conversions and listing helpers, with no database, ORM or OpenAPI dependencies |
| [`bookclerk_tags`](bookclerk_tags/README.md) | Sans-IO readers for metadata embedded in audiobook files (MP4, ID3, FLAC, Ogg) and the tag worker's frames |
| [`bookclerk_text_model`](bookclerk_text_model/README.md) | Runs a text-embedding model pack: text to token ids, token rows through the cut graph, one unit vector out |
| [`bookclerk_text_vectors`](bookclerk_text_vectors/README.md) | Turns batches of texts into a model's vectors over HTTP, in a Container of the global catalog (tools/catalog) |
| [`bookclerk_theme`](bookclerk_theme/README.md) | Data-only theme format: checks a theme.json, compiles it to web CSS and to the values email uses |
| [`bookclerk_tls`](bookclerk_tls/README.md) | The one rustls crypto provider and HTTP client TLS settings for the Bookclerk hosts |
| [`bookclerk_transcript`](bookclerk_transcript/README.md) | Transcripts of audiobook audio: preparing decoded audio for a speech model, cutting it at pauses, checking what the model wrote, and the stored transcript file |
| [`bookclerk_tray`](bookclerk_tray/README.md) | In-process system tray for bookclerkd (opens the web UI in a browser) |
| [`bookclerk_window_policy`](bookclerk_window_policy/README.md) | What the desktop window's custom scheme lets a page reach: origin and path refusals, header rewrite, navigation |
| [`bookclerk_workerd`](bookclerk_workerd/README.md) | Jailed workerd isolate launcher for Bookclerk script plugins |
| [`bookclerkd`](bookclerkd/README.md) | Bookclerk daemon: scheduled scan, auto-acquire, HTTP control plane |
| [`bookclerkd_auth`](bookclerkd_auth/README.md) | Bookclerk daemon: sign-in, sessions and accounts |
| [`bookclerkd_core`](bookclerkd_core/README.md) | Bookclerk daemon core: shared state, caller resolution, job admission and HTTP helpers the daemon's feature crates build on |
| [`bookclerkd_link`](bookclerkd_link/README.md) | Bookclerk daemon: links between libraries |
| [`bookclerkd_media`](bookclerkd_media/README.md) | Bookclerk daemon: playback, samples and uploads |
| [`bookclerkd_node`](bookclerkd_node/README.md) | Bookclerk daemon: the node API |
| [`bookclerkd_works`](bookclerkd_works/README.md) | Bookclerk daemon: the library's works, Discover and taste |

## Development and testing

Build tooling, test suites and examples.

| Crate | Description |
| --- | --- |
| [`bookclerk_dev`](bookclerk_dev/README.md) | Cargo alias dispatcher: build, stage, and run Bookclerk with external plugins |
| [`bookclerk_plugin_e2e`](bookclerk_plugin_e2e/README.md) | End-to-end suite against a staged first-party plugin installation |
| [`bookclerk_plugin_echo_native_rust`](bookclerk_plugin_echo_native_rust/README.md) | Reference Echo integration (native Rust / BookclerkPlugin) |
| [`bookclerk_plugin_echo_workerd_rust`](bookclerk_plugin_echo_workerd_rust/README.md) | Echo integration — workerd Rust/Wasm guest (JSON dispatch + JS WorkerEntrypoint) |
