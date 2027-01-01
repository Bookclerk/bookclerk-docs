# bookclerk_discover

Discovery: works graph, embeddings, recommendations, purchase hints, and requests.

## Audience

Host binaries (`bookclerkd`, CLI) that build Discover shelves, catalog search,
and wishlist ranking. Storefront plugins are not expected to depend on this
crate directly.

See `docs/` Discover / library product docs for operator-facing behavior.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Embedder`](#embedder) | trait | Produce dense vectors for recommendation / similarity search. |
| [`BranchAvailability`](#branchavailability) | struct | One branch a title is available through. |
| [`CandidateFetchOptions`](#candidatefetchoptions) | struct | Options for storefront candidate expansion. |
| [`SeedTitle`](#seedtitle) | struct | One taste seed for storefront expansion: a book the subject has, or a title on their wishlist. |
| [`StorefrontCandidate`](#storefrontcandidate) | struct | A purchase candidate discovered from a storefront catalog (not owned locally). |
| [`FillReport`](#fillreport) | struct | What filling one target did. |
| [`CatalogSearchFilters`](#catalogsearchfilters) | struct | Include / exclude filters applied after identity merge. |
| [`CatalogSearchHit`](#catalogsearchhit) | struct | One autocomplete / results-page hit (possibly spanning multiple storefronts). |
| [`CatalogSearchPage`](#catalogsearchpage) | struct | Paged catalog-search response. |
| [`CatalogSearchPageOpts`](#catalogsearchpageopts) | struct | Options for `catalog_search_page`. |
| [`LookupBatch`](#lookupbatch) | struct | What one lookup batch did. |
| [`EditionMatchOptions`](#editionmatchoptions) | struct | What one turn does and how fast. |
| [`EditionMatchTurn`](#editionmatchturn) | struct | What one turn did. |
| [`MatchedEdition`](#matchededition) | struct | An edition a turn found an ASIN for. |
| [`EmbedFields`](#embedfields) | struct | What is known of a book when its text is embedded. Works and storefront candidates are embedded from the same fields in the same order, so a candidate is compared with works on equal terms. |
| [`EmbedPass`](#embedpass) | struct | What one `embed_dirty_works` call did. |
| [`HashEmbedder`](#hashembedder) | struct | Deterministic offline embedder for discovery similarity. |
| [`KindPlan`](#kindplan) | struct | What a model is asked for to embed a batch of book texts, and how its answers become the books' vectors. |
| [`VectorSource`](#vectorsource) | struct | Where a ranking gets its vectors. |
| [`WishText`](#wishtext) | struct | What a wish knows of the book it is for, from the store it was made at: what a work that only a wish names is embedded from, since the work itself then carries a title and an author and nothing else. |
| [`MissingPrice`](#missingprice) | struct | What the books a patron is missing from a series cost together. |
| [`StoreProduct`](#storeproduct) | struct | A store's own answer about one product. |
| [`GenreConcept`](#genreconcept) | struct | One genre vocabulary concept of a title. |
| [`StoreEdition`](#storeedition) | struct | One storefront edition of a work (for multi-store purchase links). |
| [`WorkIdentity`](#workidentity) | struct | Bibliographic identity slice used for merge decisions. |
| [`KnownFor`](#knownfor) | struct | What the books of a series or person are known for, best first. |
| [`KnownLabel`](#knownlabel) | struct | A genre or theme the books of a series or person are known for. |
| [`LabelledBook`](#labelledbook) | struct | One book with the genres and themes it carries. |
| [`LinkedFeed`](#linkedfeed) | struct | A person's feed as shared over one link. |
| [`MetadataEnrichOptions`](#metadataenrichoptions) | struct | Pacing for one enrichment run. |
| [`PassageBatch`](#passagebatch) | struct | What one passage batch did. |
| [`PersonBatch`](#personbatch) | struct | What one batch of person lookups did. |
| [`FetchReport`](#fetchreport) | struct | What one candidate fetch did. |
| [`OwnedIdentities`](#ownedidentities) | struct | Identifiers of every title the library holds, used to keep titles the library already has out of a subject's candidates and feed. |
| [`RankReport`](#rankreport) | struct | What one ranking did. |
| [`StoredSubjectFeed`](#storedsubjectfeed) | struct | One subject's stored feed, ready for the page. |
| [`SubjectTaste`](#subjecttaste) | struct | One subject's taste: whose seeds Discover uses and what they read. |
| [`PriceHistory`](#pricehistory) | struct | What a title cost at the stores since the library first saw a price. |
| [`PricePeriod`](#priceperiod) | struct | A stretch of time in which a store's price stayed the same. |
| [`StorePriceHistory`](#storepricehistory) | struct | What one store asked for a title over time. |
| [`PurchaseHint`](#purchasehint) | struct | A purchase / catalog availability hint (optionally priced at view time). |
| [`PurchaseHintsQuery`](#purchasehintsquery) | struct | Inputs for view-time catalog + pricing lookup. |
| [`PurchaseHintsResponse`](#purchasehintsresponse) | struct | Priced catalog matches for one title, sorted best-first. |
| [`RankedQueueEntry`](#rankedqueueentry) | struct | Global wishlist queue entry ranked by overall/operator recommend taste + heavy wish-count weight (shared order; not per-viewer personalized). |
| [`RecommendOptions`](#recommendoptions) | struct | Tunables for `recommend`. |
| [`Recommendation`](#recommendation) | struct | One ranked recommendation (typically an unowned storefront title). |
| [`StoredRequestQueue`](#storedrequestqueue) | struct | The shared request queue as a read builds it. |
| [`ShelfId`](#shelfid) | struct | A Discover shelf id as the feed gives it: 1 to `SHELF_ID_MAX_BYTES` bytes of ASCII lowercase letters, digits, `:`, `_`, `-` and `.` (a feed id may hold a `.`, as in `feed:chirp:top.deals`). |
| [`ShelfPageRequest`](#shelfpagerequest) | struct | One See all page, read from a request. |
| [`DiscoverFeed`](#discoverfeed) | struct | Full Discover page payload: ordered shelves of personalized candidates. |
| [`DiscoverShelf`](#discovershelf) | struct | One horizontal Discover row (series to finish, more by author, …). |
| [`ShelfKindInfo`](#shelfkindinfo) | struct | A shelf kind the operator can ignore (all offered by default). |
| [`ShelfLayout`](#shelflayout) | struct | How deep shelves go and how much of each row must be fresh. |
| [`ShelfTaste`](#shelftaste) | struct | Taste context used to title and fill personalized shelves. |
| [`ScoringContext`](#scoringcontext) | struct | What a stored feed was scored by: the three things besides the candidates that decide a card's score, each versioned on its own. |
| [`AxisBook`](#axisbook) | struct | What is known of a work when axes are named. |
| [`AxisScale`](#axisscale) | struct | One axis as a book is measured against it. |
| [`AxisSeed`](#axisseed) | struct | One seed work as it is grouped. |
| [`GenreRung`](#genrerung) | struct | One genre label a work carries, as a radar or a name reads it. |
| [`AxisCalibration`](#axiscalibration) | struct | What an axis's scale was measured from. |
| [`AxisDraft`](#axisdraft) | struct | One group of seed works before it is an axis. |
| [`AxisFit`](#axisfit) | struct | A book placed on one axis. |
| [`BookFit`](#bookfit) | struct | A book's semantic fit to a profile. |
| [`ProfileAxis`](#profileaxis) | struct | One axis of a profile. |
| [`ProfileGroup`](#profilegroup) | struct | A broad group of a profile's axes: what the taste radar draws as one spoke. |
| [`ProfileMember`](#profilemember) | struct | One work on a profile. |
| [`ProfileSeed`](#profileseed) | struct | One seed work of a taste as a profile is built from it. |
| [`ProfileSpace`](#profilespace) | struct | Everything that decides what a vector means: two vectors are compared only when all of it is the same. |
| [`Reference`](#reference) | struct | A background of books to measure a taste's axes against, in one space: an axis then ends where nine tenths of them are left behind. |
| [`RowInterest`](#rowinterest) | struct | The interest a ranked book stands for in a row (`varied_order`). |
| [`SeedCoverage`](#seedcoverage) | struct | How many of a taste's seed works a profile could use. |
| [`SemanticProfile`](#semanticprofile) | struct | A subject's taste profile in one embedding space. |
| [`Spread`](#spread) | struct | How a set of cosines to one axis is spread. |
| [`StoredProfile`](#storedprofile) | struct | One subject's stored taste profile. |
| [`FillStoreLookups`](#fillstorelookups) | struct | What a store declared about catalog-detail lookups, as a title-meta fill plan reads it. |
| [`FoundCoverPlan`](#foundcoverplan) | struct | A cover a title-meta answer found, and the stored store products it may be kept on (`plan_found_cover`). |
| [`TitleMeta`](#titlemeta) | struct | Bibliographic fields suitable for an Audible-style detail panel. |
| [`TitleMetaAnswer`](#titlemetaanswer) | struct | A title-meta answer and whether it is final. |
| [`TitleMetaQuery`](#titlemetaquery) | struct | Query for public title metadata (Audnexus / Audible catalog). |
| [`TitleReview`](#titlereview) | struct | One Audible customer review for the title detail panel. |
| [`TitleReviewsPage`](#titlereviewspage) | struct | One page of title reviews for infinite scroll. |
| [`TitleReviewsQuery`](#titlereviewsquery) | struct | Query for a page of Audible customer reviews. |
| [`SourceRating`](#sourcerating) | struct | How one store or book site rates a title. |
| [`TitleRatings`](#titleratings) | struct | The ratings of one title, one per source, the most rated first. |
| [`PooledEdition`](#poolededition) | struct | One store edition a wish names, as placed in the shared pool. |
| [`FillEnd`](#fillend) | enum | How one target's listing ended. |
| [`EditionMatchScope`](#editionmatchscope) | enum | The editions a match covers. |
| [`DiscoverError`](#discovererror) | enum | Errors from embeddings, catalog fan-out, and recommendation pipelines. |
| [`GenreFacet`](#genrefacet) | enum | A facet of the genre vocabulary. |
| [`LibraryCopy`](#librarycopy) | enum | How the library holds a catalog search hit. |
| [`FeedStanding`](#feedstanding) | enum | How a stored feed stands against what it would be ranked by now. |
| [`FeedWindow`](#feedwindow) | enum | Which part of a stored feed a read returns. |
| [`StoreWait`](#storewait) | enum | How long a price lookup waits for the slower stores. |
| [`ShelfLanguages`](#shelflanguages) | enum | The languages a person's shelves suggest titles in, and the ones an author's or narrator's page lists first (`crate::subject_languages`). |
| [`ShelfRequestError`](#shelfrequesterror) | enum | Why a See all request was refused (a 400 answer). |
| [`FeedState`](#feedstate) | enum | How current a stored Discover feed is. |
| [`ShelfSort`](#shelfsort) | enum | How a shelf's See all page orders its titles. |
| [`Evidence`](#evidence) | enum | What a work on a taste is evidence of. Kept on every member so a reader can tell a book someone finished from one that only sits in the household's library. |
| [`FitUnavailable`](#fitunavailable) | enum | Why a book has no fit to a profile. |
| [`FillLookup`](#filllookup) | enum | One storefront catalog-detail lookup a title-meta fill can make. |
| [`Settlement`](#settlement) | enum | Whether a title-meta answer is final or may change when asked again. |
| [`TitleMetaQueryProblem`](#titlemetaqueryproblem) | enum | Why a title-meta query was refused before any lookup ran. |
| [`join_branch_availability`](#join_branch_availability) | function | Sets `available_through` on every card of `feed`. |
| [`join_search_branch_availability`](#join_search_branch_availability) | function | Sets `available_through` on every hit of a catalog search page. |
| [`gather_storefront_candidates`](#gather_storefront_candidates) | function | Expand storefront catalogs from local taste seeds; drop already-owned ids. |
| [`select_taste_seeds`](#select_taste_seeds) | function | Pick local seed books for storefront expansion (finished / high-rated first). |
| [`fill_target`](#fill_target) | function | Lists `target` through `source`, at most `max_calls` pages, and pools each page's books under the store's plugin key. |
| [`catalog_search`](#catalog_search) | function | Search every configured storefront catalog and merge by work identity. |
| [`catalog_search_page`](#catalog_search_page) | function | Paged multi-store catalog browse (filters + sort + cursor). |
| [`catalog_search_page_from`](#catalog_search_page_from) | function | `catalog_search_page` from a known position. |
| [`catalog_search_start`](#catalog_search_start) | function | Looks up where a search goes on, for `catalog_search_page_from`. |
| [`catalog_search_with_field`](#catalog_search_with_field) | function | Like `catalog_search`, optionally scoping storefront queries to a facet (author / narrator / series / genre). When `language` is set it is applied as a hard include filter (unknown/missing language still passes). |
| [`isbn13`](#isbn13) | function | An ISBN as the lookup queue keys it: ISBN-13 without separators. |
| [`look_up_due_editions`](#look_up_due_editions) | function | Looks up one batch of due ISBNs (at most 20). |
| [`match_editions`](#match_editions) | function | Matches the editions of `scope` that come after `after`, until the scope is done, the turn's limit is reached, a provider asks to be left alone for a while, nobody asked answers any more or `stop` says so. |
| [`bytes_to_vector`](#bytes_to_vector) | function | Decode little-endian f32 blob. |
| [`cosine`](#cosine) | function | Cosine similarity for equal-length L2-normalized (or raw) vectors. |
| [`embed_dirty_works`](#embed_dirty_works) | function | Embed works whose text hash changed (or are missing) in the embedder's space, and drop the vectors of works that no longer exist. |
| [`embed_dirty_works_from`](#embed_dirty_works_from) | function | `embed_dirty_works`, going on after the work a pass that met its deadline stopped at. |
| [`embed_text`](#embed_text) | function | The text embedded for a book: each known field on its own line. |
| [`fill_from_listings`](#fill_from_listings) | function | Adds, for each of `works` with no synopsis of its own or from its wish, what its pooled store listings say: the first synopsis among them in listing id order, with their categories and series where neither the work nor its wish names any. |
| [`is_stand_in`](#is_stand_in) | function | Whether `space` is the stand-in's: hash vectors that carry no meaning. |
| [`open_embedder`](#open_embedder) | function | Opens the embedder the host uses while no plugin serves text embeddings. |
| [`prune_vectors`](#prune_vectors) | function | Removes vectors nobody reads any more: text vectors unused for `TEXT_VECTOR_MAX_AGE` and, once a model's space serves, the vectors of every other space not written for `OLD_SPACE_MAX_AGE`. |
| [`serving_of`](#serving_of) | function | `serving_space`, given how many works the library has and the spaces that hold work vectors: for a caller that asks more of the same reads. |
| [`serving_space`](#serving_space) | function | The space a ranking reads on a node whose embedder makes `current`. |
| [`stand_in_space`](#stand_in_space) | function | The stand-in's vector space. |
| [`text_for_wished_work`](#text_for_wished_work) | function | The text embedded for a work: the work's own fields and, for each the work lacks, what an open wish for it knows. |
| [`text_for_work`](#text_for_work) | function | Build the text blob embedded for a work, from the work's own fields. |
| [`text_hash`](#text_hash) | function | SHA-256 hex of embedding input text. |
| [`text_vectors`](#text_vectors) | function | The vectors of `texts` in `space`, keyed by the SHA-256 of each text. |
| [`vector_to_bytes`](#vector_to_bytes) | function | Encode f32 slice as little-endian bytes. |
| [`catalog_hit_card`](#catalog_hit_card) | function | The card of a product as its store described it. |
| [`listing_cards`](#listing_cards) | function | The store cards of works from chosen pool listings, one per work. |
| [`missing_price`](#missing_price) | function | The sum of the cheapest current price of each of `books`. |
| [`recording_card`](#recording_card) | function | The store card of the recording one pooled listing sells: that listing and the other stores' listings of the same recording, with their prices. |
| [`store_product_card`](#store_product_card) | function | One store product the shared pool does not hold, asked of the store itself. |
| [`work_cards`](#work_cards) | function | The store cards of `work_ids`, one per work that has pool listings. |
| [`genre_concepts_json`](#genre_concepts_json) | function | The wire form of `genres`, dropping any whose id the bundled vocabulary no longer knows. |
| [`genre_concepts_of_text`](#genre_concepts_of_text) | function | The concepts a store record's genre text resolves to, as the library resolves a work's (most specific only); empty when it has none. |
| [`candidate_map_key`](#candidate_map_key) | function | Stable HashMap key for a storefront candidate (hard id, soft title+author, or source:product). |
| [`hard_work_key`](#hard_work_key) | function | Hard bibliographic key: canonical ISBN first, then ASIN. |
| [`identities_match`](#identities_match) | function | Whether two bibliographic identities refer to the same work. |
| [`merge_candidate_metadata`](#merge_candidate_metadata) | function | Merge storefront metadata into `into`, preferring filled fields / richer text. |
| [`merge_recommendation`](#merge_recommendation) | function | Merge a scored recommendation into an existing card. |
| [`parse_series_index`](#parse_series_index) | function | Parse Audible/Chirp-style series indexes (`"1"`, `"1.5"`, `"Book 2"`, `"02"`). |
| [`push_edition`](#push_edition) | function | Appends a store edition when not already present (dedupes on source+product_id). |
| [`push_shelf_category`](#push_shelf_category) | function | Append a stable shelf-kind tag (`finish_series`, `author`, …) if missing. |
| [`recommendation_map_key`](#recommendation_map_key) | function | Stable HashMap key for a recommendation card (same rules as `work_map_key`). |
| [`soft_work_key`](#soft_work_key) | function | Soft key from cleaned title + primary author (exact string match only). |
| [`work_map_key`](#work_map_key) | function | Best stable map key for a recommendation / candidate. |
| [`works_match`](#works_match) | function | Whether two titles should be treated as the same work. |
| [`known_for`](#known_for) | function | What `own` is known for. |
| [`join_search_library_copies`](#join_search_library_copies) | function | Sets `in_library`, `library_work_id` and `library_languages` on every hit of a catalog search page. |
| [`linked_feed_for`](#linked_feed_for) | function | The person's stored feed on this install, as the cards it shares with the install `receiver` over a link. |
| [`match_percent`](#match_percent) | function | The percent a fit is shown as. |
| [`enrich_books_from_metadata`](#enrich_books_from_metadata) | function | Fills missing description, subjects, cover and language from the deployed metadata providers. |
| [`look_up_due_passages`](#look_up_due_passages) | function | Looks up one batch of due works (at most `PASSAGE_BATCH_WORKS`). |
| [`passage_languages`](#passage_languages) | function | The languages a work's summary is asked in, most preferred first: the work's own languages, then the languages the embedder's model was loaded for, then English, each once by its primary subtag. |
| [`look_up_due_people`](#look_up_due_people) | function | Looks up one batch of due people (at most `PERSON_BATCH`). |
| [`catalog_listing`](#catalog_listing) | function | The listing the pool records for one catalog hit. |
| [`drop_hidden_seed_shelves`](#drop_hidden_seed_shelves) | function | Drops each shelf of `feed` whose heading is named only from works `scope` now hides. |
| [`feed_standing`](#feed_standing) | function | How `feed` stands now (`FeedStanding`): two small reads, made on each read of a feed, so a feed ranked before a change is seen as such whether or not the event that should have ranked it again arrived. |
| [`fetch_allocated_subject_candidates`](#fetch_allocated_subject_candidates) | function | Fetches a subject with the caller's durable allowance for each store. Synchronous callers can omit the plan to divide their in-process limit. |
| [`fetch_subject_candidates`](#fetch_subject_candidates) | function | Fetches one subject's storefront candidates and stores them store by store. |
| [`household_blend_weight`](#household_blend_weight) | function | How much a household book counts in the taste of a member with `own` books, listens and wishes of their own, relative to one of those. |
| [`load_subject_taste`](#load_subject_taste) | function | Loads one subject's taste. |
| [`rank_subject_feed`](#rank_subject_feed) | function | Ranks one subject's stored candidates into shelves and stores the feed. |
| [`refresh_subject_taste`](#refresh_subject_taste) | function | Loads `subject`'s taste from the library and stores it, so the next ranking reads it: what a candidate fetch does first, for a fetch that calls no storefront (`storefront_candidates = false`), whose taste events must still refresh the ranking. |
| [`store_key`](#store_key) | function | The key a storefront's candidates and cached answers are kept under: its plugin instance id, or its plugin id when it runs no instance. |
| [`stored_subject_feed`](#stored_subject_feed) | function | Reads one subject's stored feed, drops their hidden shelves, keeps the part `window` names and joins each card's catalog metadata from the candidate pool. |
| [`stored_subject_feed_state`](#stored_subject_feed_state) | function | Reads one subject's stored feed without joining its catalog metadata, for callers that need only whether it exists and when it was ranked. |
| [`subject_languages`](#subject_languages) | function | The languages `subject` reads in: the one they chose in Preferences, else the ones their shelves were last built for, else what their books say. |
| [`price_history`](#price_history) | function | What a title cost at each store, read from the prices the library kept. No store is asked. |
| [`best_purchase_hint`](#best_purchase_hint) | function | Pick the lowest-priced hint (ties keep earlier order). Unpriced sort after priced. |
| [`best_purchase_hint_preferring`](#best_purchase_hint_preferring) | function | Pick the offer the caller would actually pay least for. |
| [`format_money_label`](#format_money_label) | function | Formats minor units of `currency` into a storefront-style money label. |
| [`parse_money_label_to_cents`](#parse_money_label_to_cents) | function | Parse `$12.34` / `12.34` / `FREE` into cents. |
| [`purchase_hints_for`](#purchase_hints_for) | function | Look up purchase links via registered `bookclerk_source::ContentSource::purchase_hint` (no prices). |
| [`resolve_purchase_hints`](#resolve_purchase_hints) | function | Resolve every catalog match and attach live prices (view-time). |
| [`resolve_purchase_hints_batch`](#resolve_purchase_hints_batch) | function | Resolve many purchase-hint queries at once (order preserved). |
| [`retain_card_recording`](#retain_card_recording) | function | Drops live purchase hints that sell another recording than the card's. |
| [`retain_card_recordings`](#retain_card_recordings) | function | `retain_card_recording` for a batch of cards, with one pool read. |
| [`seed_purchase_hint`](#seed_purchase_hint) | function | Seed a deterministic storefront URL from a known candidate (no remote I/O). |
| [`combine_wishlist_score`](#combine_wishlist_score) | function | Combine local recommend taste with a heavy multi-user wishlist boost. |
| [`listening_engagement`](#listening_engagement) | function | Continuous engagement from a listening progress row (≈0.0–6.0). |
| [`rank_request_queue_taste`](#rank_request_queue_taste) | function | Ranks every entry of the shared request queue against **household** taste, for the `discover_request_queue` job to store. |
| [`recommend`](#recommend) | function | Build ranked recommendations for the operator (or a specific external user). |
| [`recommend_feed`](#recommend_feed) | function | Personalized Discover feed (Netflix-style shelves) from the same candidate pool. |
| [`read_queue_entry`](#read_queue_entry) | function | Finds the entry a client names among those the request queue shows. |
| [`read_request_queue`](#read_request_queue) | function | Builds the ranked queue from the open requests and the stored ranking. |
| [`parse_shelf_page_request`](#parse_shelf_page_request) | function | Reads a See all request from its shelf id path part and its query string. |
| [`build_discover_feed`](#build_discover_feed) | function | Partitions scored recommendations into Discover shelves, every title on one shelf (`ShelfLayout::partitioned`); see `build_discover_feed_with`. |
| [`build_discover_feed_with`](#build_discover_feed_with) | function | Groups scored recommendations into Discover shelves. |
| [`flatten_feed`](#flatten_feed) | function | Flatten shelves into a unique score-sorted list (CLI / legacy). |
| [`hidden_shelves`](#hidden_shelves) | function | The ignore entries that hide what a person does not want on Discover. |
| [`order_shelf`](#order_shelf) | function | Orders `items` (a shelf, best first) by `sort`. Titles that tie, or that lack what `sort` compares, keep the shelf's order. |
| [`reopen_first_screens`](#reopen_first_screens) | function | Gives the first `FIRST_SCREEN` places of each shelf of `feed` back to titles no earlier shelf opens with, after cards were dropped from the stored shelves (a patron's scope). |
| [`shelf_is_disabled`](#shelf_is_disabled) | function | Whether `shelf_id` matches an ignore entry (exact, kind prefix, or `from_store`). |
| [`shelf_kind_catalog`](#shelf_kind_catalog) | function | Shelf kinds Discover can emit (for config / UI ignore lists). |
| [`taste_alike`](#taste_alike) | function | How alike two tastes are, in percent: 100 for two tastes with the same interests, 0 for two with none in common. |
| [`axis_centroid`](#axis_centroid) | function | Where a group of works points: the weighted mean of their vectors, each first scaled to length 1 so a long vector counts no more than a short one. Not unit length itself. |
| [`cluster`](#cluster) | function | Splits the seed works of a taste into groups that sit together in the embedding space. |
| [`genre_paths`](#genre_paths) | function | Every rung of every ladder of a work's genre line as a path (the rung above it, " > ", its key; its key alone at the top), each once, without the rungs that say only that it is a book or fiction. What a radar matches a book's `narrowest_genres` against. |
| [`genre_rungs`](#genre_rungs) | function | The genre labels of a work's genre line that say what it is about, each once, with the rungs above each (`GenreRung`). Labels that say only that it is a book or fiction ("Fiction", "Literary Fiction") are left out. |
| [`name_axes`](#name_axes) | function | Names each group of a taste by what its works share and the person's other works lack. |
| [`narrowest_genres`](#narrowest_genres) | function | The narrowest of a work's genre labels: the last kept rung of each of its ladders, each once, in the order the line names them, with `above` the rungs over it in that ladder. |
| [`taste_fit`](#taste_fit) | function | How well a book fits a whole taste, from its fit on each axis: its best one. |
| [`broad_split`](#broad_split) | function | Joins fine interests into broad groups: the merge step on where they point, then, of its splits into up to `MAX_TASTE_AXES` groups with each group lighter than one in twenty of the weight folded into the group it is most like, the one of at least `BROAD_LEAST` (3) groups that holds together best (the silhouette, an interest alone counting 0). When no split keeps three groups of that weight, the splits are taken unfolded. Three interests or fewer are each a group. |
| [`interests`](#interests) | function | Splits the seed works of a taste into fine interests. |
| [`stored_profile`](#stored_profile) | function | The profile stored with `subject`'s taste. |
| [`vector_stamp`](#vector_stamp) | function | A short stamp of one vector: 12 hex characters of the SHA-256 of its components' bytes. Two vectors with the same stamp are the same vector; a work embedded again from changed text has another. |
| [`check_title_meta_query`](#check_title_meta_query) | function | Checks a title-meta query from a client before it is resolved. |
| [`plan_found_cover`](#plan_found_cover) | function | Decides where a cover a title-meta lookup found may be kept. |
| [`plan_title_meta_fill`](#plan_title_meta_fill) | function | Plans the catalog-detail lookups that can fill `query`, in the order to try them. |
| [`resolve_title_meta`](#resolve_title_meta) | function | Resolve public metadata for a title detail dialog. |
| [`resolve_title_meta_answer`](#resolve_title_meta_answer) | function | Resolve public metadata for a title, saying whether the answer is final. |
| [`resolve_title_meta_batch`](#resolve_title_meta_batch) | function | Resolve many title-meta queries with bounded concurrency (order preserved). |
| [`resolve_title_reviews`](#resolve_title_reviews) | function | Resolve one page of Audible customer reviews for infinite scroll. |
| [`resolve_title_sample`](#resolve_title_sample) | function | The public audio sample a storefront offers for a title, for the "Play sample" control of a title's details. |
| [`title_meta_products`](#title_meta_products) | function | The `(plugin key, product id)` pairs a title-meta query's store editions name, in edition order. |
| [`plan_title_ratings`](#plan_title_ratings) | function | Turns what the sources answered into the ratings to show. |
| [`resolve_title_ratings`](#resolve_title_ratings) | function | What each store and book site rates a title. |
| [`pool_wish_editions`](#pool_wish_editions) | function | Asks each store about the editions a wish names and records the answers in the shared pool. |
| [`record_wish_member_offers`](#record_wish_member_offers) | function | Stores the member prices `hints` quote for editions already pooled. |
| [`SharedEmbedder`](#sharedembedder) | type alias | An embedder several rankings share, one call at a time. |
| [`FILL_PAGE_SIZE`](#fill_page_size) | constant | Books asked for per listing page. |
| [`MAX_FILL_PAGES`](#max_fill_pages) | constant | Most pages one target is listed through in one fill: 500 books, more than any series and most authors. |
| [`RELATED_LIMIT`](#related_limit) | constant | Most related titles kept for one listing. |
| [`RELATED_MAX_AGE`](#related_max_age) | constant | How long a related list read by the catalog fill stands in for asking the store: Discover's fetch answers a seed from the pool while its list is younger than this (the fill reads each list again once it is 30 days old). |
| [`AUDIBLE_RETRY_AFTER`](#audible_retry_after) | constant | How long an edition no Audible title matched waits before the catalog is searched for it again (7 days), since Audible may list it later. |
| [`EMBED_PAGE_WORKS`](#embed_page_works) | constant | Works read per page by `embed_dirty_works`; also the most texts one embedder call receives. |
| [`EMBED_TEXT_FORMAT`](#embed_text_format) | constant | Version of how a book's vector is made: which fields its text holds, in what order, how much of the description, and how the model's answers for the text and for the kind are put together. A vector is comparable only with vectors made the same way, so a taste profile records this beside its model and revision (`ProfileSpace`). Raise it with any change to `embed_text`, `KindPlan` or the kind's weight. |
| [`LOCAL_HASH_DIMENSIONS`](#local_hash_dimensions) | constant | Numbers in one hash vector. |
| [`MODEL_LOCAL_HASH_V1`](#model_local_hash_v1) | constant | Model id stored beside hash vectors. They are never compared with a model's vectors. |
| [`NARRATIVE_WEIGHT`](#narrative_weight) | constant | How much a work's plot summary counts in its vector against its own text, both at length 1 (`with_narrative`). Half: the summary says what happens in the book, which a store's blurb mostly does too, so it sharpens the vector without drowning the genres and the blurb. Not yet measured on the taste evaluation (`docs/internals/taste-evaluation.md`). |
| [`OLD_SPACE_MAX_AGE`](#old_space_max_age) | constant | How long the vectors of a space the library left are kept after their last write, so a node still on that space does not lose its work. |
| [`TEXT_VECTOR_MAX_AGE`](#text_vector_max_age) | constant | How long a text vector may go unused before it is pruned. |
| [`DEFAULT_MAX_REQUESTS_PER_RUN`](#default_max_requests_per_run) | constant | Default cap on provider asks in one run. |
| [`METADATA_ENRICH_SOURCE_PREFIX`](#metadata_enrich_source_prefix) | constant | `enrich_source` prefix marking a title filled by a metadata provider; the provider's plugin key follows it. |
| [`PASSAGE_BATCH_WORKS`](#passage_batch_works) | constant | Works one batch asks about. Providers answer one work per call, and the `wikipedia` plugin paces its own requests, so a batch is a few minutes at most. |
| [`PERSON_BATCH`](#person_batch) | constant | People one batch asks about. Providers answer one person per call and pace their own requests, so a batch is a few minutes at most. |
| [`FEED_CALL_MAX_AGE`](#feed_call_max_age) | constant | How long a store feed's cached answer is kept: the longest refresh interval honoured (30 days) plus the shelf grace (48 hours), so pruning never drops an answer Discover may still reuse or show. The sum is checked in a test. |
| [`HOUSEHOLD_BLEND_WEIGHT`](#household_blend_weight-1) | constant | The most a household book counts in a member's taste while it blends in, relative to one of their own (`household_blend_weight`). |
| [`OWN_TASTE_THRESHOLD`](#own_taste_threshold) | constant | Books and listens of their own a subject needs before the household's books stop blending into their taste. |
| [`RANKING_POLICY_VERSION`](#ranking_policy_version) | constant | Version of the rules a ranking scores by beside the profile: how evidence becomes seed weights, the library's share, what a low rating does, what a candidate's genres add, which languages the reader listens in, how a dramatisation counts and how a shelf's row is shared between interests. Part of a taste's input digest, so a release that weighs evidence another way builds every taste again. |
| [`STARTER_GENRES`](#starter_genres) | constant | Genres browsed for a thin taste, in the order the stores are asked (the call budget may stop before the end). |
| [`STARTER_GENRE_MIN_SEEDS`](#starter_genre_min_seeds) | constant | Seeds below which a fetch also browses each store's `STARTER_GENRES`, so a new library still gets shelves. |
| [`STORE_CALL_MAX_AGE`](#store_call_max_age) | constant | How long a cached storefront answer is reused (the daily refresh). |
| [`STORE_CALL_TIMEOUT`](#store_call_timeout) | constant | Longest one storefront call may take before its store moves on. |
| [`STORE_FETCH_DEADLINE`](#store_fetch_deadline) | constant | How long one store may keep starting new calls in a fetch. |
| [`BATCH_DEADLINE`](#batch_deadline) | constant | Longest a batch waits for its lookups before answering with what has resolved. Under the daemon's 25 s route budget, so a slow store never turns a page of cards into one failed request. |
| [`BREAKER_OPEN_FOR`](#breaker_open_for) | constant | How long a tripped store is skipped. After that, lookups ask it again, and `BREAKER_TRIP_TIMEOUTS` more timeouts in a row pause it again. |
| [`BREAKER_TRIP_TIMEOUTS`](#breaker_trip_timeouts) | constant | Timeouts in a row after which a store's price lookups are skipped. |
| [`FIRST_PRICES_WAIT`](#first_prices_wait) | constant | How long a batch waits for every store once it has a price to show. Long enough for a store that is merely not the first, short enough that a page does not wait for the slowest one. |
| [`RATE_LIMIT_FIRST_PAUSE`](#rate_limit_first_pause) | constant | How long a store that asked to slow down without saying for how long is left alone the first time; each repeat doubles it. |
| [`RATE_LIMIT_MAX_PAUSE`](#rate_limit_max_pause) | constant | Longest pause a rate limit can grow to by doubling, and the most a store's own `Retry-After` is honored for. |
| [`WISH_COUNT_WEIGHT`](#wish_count_weight) | constant | Per open wish on the global queue. Large enough that multi-user demand dominates typical local taste scores (~1–25) while recommend signals still order titles that share the same wish count. |
| [`REQUEST_QUEUE_MAX_AGE`](#request_queue_max_age) | constant | How old the stored ranking may get before a read asks for a new pass, so taste changes no event announces (a book removed, a rating edited) still reach the queue within a day. |
| [`SHELF_ID_MAX_BYTES`](#shelf_id_max_bytes) | constant | Longest shelf id, in bytes. Ids are short slugs (`author:ada-author`, `starter_genre:fantasy`); a heading's slug is cut well below this. |
| [`SHELF_OFFSET_MAX`](#shelf_offset_max) | constant | Largest `offset` accepted. A stored shelf holds at most `crate::SHELF_DEPTH` titles, so anything past this is a mistake. |
| [`SHELF_PAGE_DEFAULT`](#shelf_page_default) | constant | Titles a See all page holds when `limit` is absent. |
| [`SHELF_PAGE_MAX`](#shelf_page_max) | constant | Most titles one See all page holds; a larger `limit` is cut to it. |
| [`FIRST_SCREEN`](#first_screen) | constant | Leading cards of a row that no row above it opens with, so the first screen of the page never shows one title twice. Past them a row may repeat titles other rows hold. |
| [`MIN_ROW_ITEMS`](#min_row_items) | constant | Fewest cards a shelf needs to be shown at all (the wishlist and the two series shelves are shown with fewer). |
| [`ROW_LEN`](#row_len) | constant | Cards a Discover row shows before its See all tile. |
| [`SERIES_CAP`](#series_cap) | constant | Most titles of one series on a shelf that is not about series, so one long series cannot crowd the others out. |
| [`SHELF_DEPTH`](#shelf_depth) | constant | Most items a shelf keeps for its See all page, best first. |
| [`STORED_FEED_FORMAT`](#stored_feed_format) | constant | Format of the stored feed this release writes and reads. |
| [`AXIS_MIN_WORKS`](#axis_min_works) | constant | Fewest works on an axis. One book is a book, not a leaning. |
| [`MAX_AXIS_SEEDS`](#max_axis_seeds) | constant | Most seed works grouped, heaviest first. Bounds the grouping and the stored cell for a library of many thousands of works. |
| [`MAX_TASTE_AXES`](#max_taste_axes) | constant | Most axes a taste has. More wedges than this are too thin to read on a radar or to touch on a phone. |
| [`MIN_TASTE_AXES`](#min_taste_axes) | constant | Fewest axes a taste has. A handful of books that all sit together are one axis: a ranking still measures against it, with the axis's own scale deciding what is close, though it takes `RADAR_MIN_AXES` to draw a shape. |
| [`RADAR_MIN_AXES`](#radar_min_axes) | constant | Fewest axes that make a shape on a radar; a taste with fewer is shown as a row for each axis. |
| [`WISH_SEED_WEIGHT`](#wish_seed_weight) | constant | What an open wish weighs as a seed. More than a book that is only in the library (0.5, less still when it is the household's), less than a book the person finished (3) or rated four stars or more (2): a wish says "I want this", a finish says "I read all of it". |
| [`MAX_FINE_INTERESTS`](#max_fine_interests) | constant | Most fine interests a taste has. A ranking scores a book against each; past this, interests are split finer than a person's books tell apart. |
| [`CALIBRATION_VERSION`](#calibration_version) | constant | Version of how an axis is calibrated: which statistics of the taste's works make its scale. Part of a profile's identity, so a release that calibrates another way builds profiles again instead of reading old scales as its own. 2: from the seed works alone, where 1 measured against a corpus of invented books. 3: the lower end at least `SEED_AXIS_BAND` below halfway between the axis's own works and where a further book of their kind is expected, where 2 measured it from the works alone. 4: the works of sibling interests (whose centre reads as a further book of the axis's kind) no longer set the lower end (`ScaleFloor::NotSiblings`). |
| [`IMPORTANCE_LEAST`](#importance_least) | constant | The least a person's choice can make an axis count (`ProfileAxis::importance`). |
| [`IMPORTANCE_MOST`](#importance_most) | constant | The most a person's choice can make an axis count: a ranking's score for similarity then reaches at most twice what the profile alone gives. |
| [`MAX_PROFILE_SEEDS`](#max_profile_seeds) | constant | The most seed works a profile is built from: the heaviest. Every work of a taste counts up to it; past it, the lightest are left out. Measured (`taste_eval_grouping`): a profile of 5,000 works builds in 0.7 to 1.2 seconds and ranks as well as one of 400. |
| [`SEMANTIC_PROFILE_FORMAT`](#semantic_profile_format) | constant | Format of the stored profile this release writes and reads. A profile of another format does not decode and the taste is built again. |
| [`TITLE_META_BATCH_DEADLINE`](#title_meta_batch_deadline) | constant | Longest a title-meta batch waits before answering with what resolved. |
| [`TITLE_META_MAX_STORE_EDITIONS`](#title_meta_max_store_editions) | constant | Most store editions one title-meta query may name; the API rejects more (keep `TitleMetaQuery::store_editions`'s doc in step). |
| [`TITLE_META_RETRY_TTL`](#title_meta_retry_ttl) | constant | How long an unsettled title-meta answer is remembered before the providers and stores are asked again. |
| [`MAX_WISH_EDITIONS`](#max_wish_editions) | constant | Most store editions looked up for one wish. A wish names a few; the cap bounds what a crafted request can make the server fetch. |

## Re-exports

- [`bookclerk_source::default_preferred_language`](../bookclerk_storefront/README.md#default_preferred_language)
- [`bookclerk_source::language_rank`](../bookclerk_storefront/README.md#language_rank)
- [`bookclerk_source::normalize_language`](../bookclerk_language/README.md#normalize_language)
- [`bookclerk_source::CatalogSearchField`](../bookclerk_storefront/README.md#catalogsearchfield)
- [`bookclerk_source::CatalogSearchSort`](../bookclerk_storefront/README.md#catalogsearchsort)
- [`bookclerk_source::CatalogSortDir`](../bookclerk_storefront/README.md#catalogsortdir)

## Traits

### Embedder

```rust
pub trait Embedder: Send {
    fn space(&self) -> &VectorSpace;
    fn dimensions(&self) -> usize;
    fn max_batch(&self) -> usize;
    fn embed<'life0, 'life1, 'async_trait>(
        &'life0 mut self,
        texts: &'life1 [String],
    ) -> Pin<Box<dyn Future<Output = Result<Vec<Vec<f32>>, DiscoverError>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
}
```

Produce dense vectors for recommendation / similarity search.

#### Embedder::space

```rust
fn space(&self) -> &VectorSpace
```

The space of the vectors this embedder makes.

#### Embedder::dimensions

```rust
fn dimensions(&self) -> usize
```

Length of each embedding vector produced by this backend.

#### Embedder::max_batch

```rust
fn max_batch(&self) -> usize
```

Most texts one [`Self::embed`](#embedderembed) call takes.

#### Embedder::embed

```rust
fn embed<'life0, 'life1, 'async_trait>(
    &'life0 mut self,
    texts: &'life1 [String],
) -> Pin<Box<dyn Future<Output = Result<Vec<Vec<f32>>, DiscoverError>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Embeds each input text into a dense float vector of [`Self::dimensions`](#embedderdimensions) length.

##### Errors

Returns an error when the model cannot be reached or fails, or when
it now makes vectors of another space than [`Self::space`](#embedderspace).

Implemented by: `HashEmbedder`

## Structs

### BranchAvailability

```rust
pub struct BranchAvailability {
    pub work_id: String,
    pub node_id: String,
    pub owner_name: Option<String>,
    pub store: String,
    pub product_id: String,
}
```

One branch a title is available through.

**Fields**

- `work_id`: This library's work the branch supplies: the `work_id` to send
  `POST /api/branch-requests` to ask the branch for it.
- `node_id`: The branch node id.
- `owner_name`: The branch owner's display name, for "available through Riley's
  branch"; absent when the owner has none.
- `store`: The store the branch has the book from.
- `product_id`: The store's product id of the branch's copy.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### CandidateFetchOptions

```rust
pub struct CandidateFetchOptions {
    pub region: String,
    pub seed_limit: usize,
    pub max_remote_calls: usize,
    pub include_audible: bool,
    pub include_libro: bool,
    pub include_chirp: bool,
    pub include_graphicaudio: bool,
    pub include_deals: bool,
    pub exclude_graphicaudio_series_sets: bool,
}
```

Options for storefront candidate expansion.

**Fields**

- `region`: Marketplace / region code (`us`, `uk`, …) for catalog lookups.
- `seed_limit`: Max local seed titles to expand from (finished / rated first).
- `max_remote_calls`: Cap remote HTTP calls across all storefronts.
- `include_audible`: Call [`bookclerk_source::ContentSource::expand_candidates`](../bookclerk_source/README.md#contentsourceexpand_candidates) on registered Audible.
- `include_libro`: Call [`bookclerk_source::ContentSource::expand_candidates`](../bookclerk_source/README.md#contentsourceexpand_candidates) on registered Libro.fm.
- `include_chirp`: Call [`bookclerk_source::ContentSource::expand_candidates`](../bookclerk_source/README.md#contentsourceexpand_candidates) on registered Chirp.
- `include_graphicaudio`: Call [`bookclerk_source::ContentSource::expand_candidates`](../bookclerk_source/README.md#contentsourceexpand_candidates) on registered GraphicAudio.
- `include_deals`: Fetch deals via `bookclerk_source::ContentSource::list_deals` on all registered sources.
- `exclude_graphicaudio_series_sets`: When true, drop GraphicAudio Magento series-set SKUs from candidates.
  Default is false (sets are kept).

Implements: `Clone`, `Debug`, `Default`

### SeedTitle

```rust
pub struct SeedTitle {
    pub seed: ExpandSeed,
    pub categories: Option<String>,
    pub wished: Option<WishedWork>,
}
```

One taste seed for storefront expansion: a book the subject has, or a
title on their wishlist.

**Fields**

- `seed`: What the storefront is asked about.
- `categories`: The seed's genres or subjects, copied onto candidates that lack their own.
- `wished`: The work a wishlist seed wishes for; `None` for a book, which its
  own store names by product id, and for a wish no work is known of.

#### SeedTitle::from_book

```rust
pub fn from_book(book: &TasteTitle, region: &str) -> Self
```

A seed from a library book.

#### SeedTitle::wishing_for

```rust
pub fn wishing_for(
    self,
    work_id: &str,
    recording: Option<RecordingTrack>,
    edition_id: Option<String>,
) -> Self
```

This seed, of a wish for `work_id`; a blank id leaves it a title to
search for.

##### Arguments

* `work_id` - The wish's work.
* `recording` - The kind of recording wished for, when named.
* `edition_id` - The edition wished for, when named.

#### SeedTitle::from_wish

```rust
pub fn from_wish(
    title: &str,
    authors: Option<String>,
    asin: Option<String>,
    isbn: Option<String>,
) -> Self
```

A seed from an open wishlist title (no store of its own; stores
expand it by title, author and identifiers).

Implements: `Clone`, `Debug`

### StorefrontCandidate

```rust
pub struct StorefrontCandidate {
    pub source: String,
    pub product_id: String,
    pub title: String,
    pub authors: Option<String>,
    pub narrators: Option<String>,
    pub series: Option<String>,
    pub series_index: Option<String>,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub cover_url: Option<String>,
    pub seed_categories: Option<String>,
    pub origin: String,
    pub seed_title: Option<String>,
    pub starter_genre: Option<String>,
    pub store_editions: Vec<StoreEdition>,
    pub subtitle: Option<String>,
    pub description: Option<String>,
    pub publisher: Option<String>,
    pub length_minutes: Option<i64>,
    pub published_at: Option<String>,
    pub categories: Option<String>,
    pub language: Option<String>,
    pub price_cents: Option<i64>,
    pub currency: Option<String>,
    pub price_label: Option<String>,
    pub rating_overall: Option<f64>,
    pub rating_count: Option<i64>,
    pub is_abridged: Option<bool>,
    pub is_dramatised: bool,
    pub is_explicit: Option<bool>,
    pub store_rank: Option<u32>,
    pub work_id: Option<String>,
    pub expression_id: Option<String>,
    pub store_url: Option<String>,
    pub publisher_votes: Vec<String>,
    pub genre_texts: Vec<String>,
}
```

A purchase candidate discovered from a storefront catalog (not owned locally).

**Fields**

- `source`: Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).
- `product_id`: Storefront-native product id (ASIN, ISBN, UUID, …).
- `title`: Display title as shown on the storefront or library card.
- `authors`: Comma-separated author names when the storefront provides them.
- `narrators`: Comma-separated narrator names when known.
- `series`: Series name when the title belongs to a named series.
- `series_index`: Position within the series (e.g. `1`, `1.5`) when known.
- `asin`: Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn`: Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `cover_url`: Public cover image URL when a storefront provided one.
- `seed_categories`: Categories/subjects copied from the taste seed that produced this hit.
- `origin`: How this candidate was found (related-to seed, author search, …).
- `seed_title`: Owned-library title that seeded this related / similar candidate.
- `starter_genre`: Starter genre this candidate was browsed from (display name), set
  only on hits of a starter-genre search for a thin taste.
- `store_editions`: Known storefront editions of this work (including the primary source).
- `subtitle`: Bibliographic extras from the storefront catalog payload (optional).
- `description`: Publisher or storefront synopsis; may be truncated for embeddings.
- `publisher`: Publisher imprint as reported by the catalog.
- `length_minutes`: Audiobook runtime in whole minutes when known.
- `published_at`: Publication date string from the catalog (ISO or storefront format).
- `categories`: Genre / subject tags as a single delimited string when known.
- `language`: BCP-47 / storefront language code (`en`, `de`, …) when known.
- `price_cents`: List or deal price in integer cents of [`Self::currency`](#storefrontcandidate).
- `currency`: ISO 4217 currency code for price fields (`USD`, `EUR`, …).
- `price_label`: Human-readable price string from the storefront (e.g. `$14.95`).
- `rating_overall`: Community overall rating when a storefront provided one.
- `rating_count`: Number of ratings backing [`Self::rating_overall`](#storefrontcandidate) when known.
- `is_abridged`: Abridged flag when the storefront provided one.
- `is_dramatised`: Whether the edition is a dramatisation: its store or the shared
  listing pool types it as one, or its title, subtitle or
  narrators say so.
- `is_explicit`: Whether the storefront marks the edition explicit (adult) content;
  `None` when it did not say.
- `store_rank`: The storefront's own 1-based search rank for this hit (its declared
  `CatalogHit.rankHint`); catalog search merges stores by it for
  relevance and popularity sorts. `None` when no store ranked it.
- `work_id`: The work the pool resolved this listing into, when the candidate was
  read from the shared listing pool. Lets the ranking drop titles the
  library holds by work identity without resolving the title again.
- `expression_id`: The expression (`expressions.id`) the pool resolved this listing
  into: two candidates with the same expression are the same recording
  sold by different stores, so one card carries both prices.
- `store_url`: The store's own page for the edition, when the pool has one. A
  card recommended by a linked library (`library:<id>` source) links
  to it, since this install may run no plugin for that store.
- `publisher_votes`: The publisher each store listing merged into this row named, one
  entry per listing that named one, in arrival order. Empty until a
  second listing merges in; [`Self::publisher`](#storefrontcandidate) is then the name most
  of them agree on (see `merge_candidate_metadata`). Never sent.
- `genre_texts`: The genre text of each store listing merged into this row, each
  distinct one once. Empty until a second listing merges in, since
  [`Self::categories`](#storefrontcandidate) then keeps the longest alone and one store may
  say what another leaves out ("Children's Audiobooks"). Never sent.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Serialize`

### FillReport

```rust
pub struct FillReport {
    pub calls: u64,
    pub books: usize,
    pub end: FillEnd,
}
```

What filling one target did.

**Fields**

- `calls`: Listing calls made.
- `books`: Books pooled.
- `end`: How it ended.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### CatalogSearchFilters

```rust
pub struct CatalogSearchFilters {
    pub authors: Vec<String>,
    pub narrators: Vec<String>,
    pub series: Vec<String>,
    pub genres: Vec<String>,
    pub sources: Vec<String>,
    pub exclude_sources: Vec<String>,
    pub languages: Vec<String>,
    pub exclude_narrators: Vec<String>,
    pub min_rating: Option<f64>,
    pub min_length_minutes: Option<i64>,
    pub max_length_minutes: Option<i64>,
}
```

Include / exclude filters applied after identity merge.

**Fields**

- `authors`: Comma-separated author names when the storefront provides them.
- `narrators`: Comma-separated narrator names when known.
- `series`: Series name when the title belongs to a named series.
- `genres`: Genre labels from the catalog (comma-separated when multiple).
- `sources`: Deduped storefront ids that contributed editions to this hit.
- `exclude_sources`: Store ids to drop (any edition matching). Empty = no exclude.
- `languages`: Normalized language codes (`en`, `zh`, …). When non-empty, only matching
  (or unknown/missing) languages pass.
- `exclude_narrators`: Substring match on narrator strings (case-insensitive), e.g. `Virtual Voice`.
- `min_rating`: Keep hits with `rating_overall >= min` or missing rating.
- `min_length_minutes`: Inclusive lower bound on `length_minutes`; missing length passes.
- `max_length_minutes`: Inclusive upper bound on `length_minutes`; missing length passes.

#### CatalogSearchFilters::is_empty

```rust
pub fn is_empty(&self) -> bool
```

Returns true when no include/exclude filters are set.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Serialize`

### CatalogSearchHit

```rust
pub struct CatalogSearchHit {
    pub work_key: String,
    pub title: String,
    pub authors: Option<String>,
    pub narrators: Option<String>,
    pub series: Option<String>,
    pub series_index: Option<String>,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub cover_url: Option<String>,
    pub cover_path: Option<String>,
    pub taste_match: Option<MatchPercent>,
    pub store_editions: Vec<StoreEdition>,
    pub sources: Vec<String>,
    pub subtitle: Option<String>,
    pub description: Option<String>,
    pub publisher: Option<String>,
    pub length_minutes: Option<i64>,
    pub published_at: Option<String>,
    pub genres: Option<String>,
    pub language: Option<String>,
    pub is_abridged: Option<bool>,
    pub is_explicit: Option<bool>,
    pub rating_overall: Option<f64>,
    pub rating_count: Option<i64>,
    pub price_cents: Option<i64>,
    pub purchase_hints: Vec<PurchaseHint>,
    pub available_through: Vec<BranchAvailability>,
    pub in_library: Option<LibraryCopy>,
    pub library_work_id: Option<String>,
    pub library_languages: Vec<String>,
}
```

One autocomplete / results-page hit (possibly spanning multiple storefronts).

**Fields**

- `work_key`: Stable map key for this work (`isbn:…`, `asin:…`, or soft title+author).
- `title`: Display title as shown on the storefront or library card.
- `authors`: Comma-separated author names when the storefront provides them.
- `narrators`: Comma-separated narrator names when known.
- `series`: Series name when the title belongs to a named series.
- `series_index`: Position within the series (e.g. `1`, `1.5`) when known.
- `asin`: Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn`: Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `cover_url`: HTTPS URL for cover art when the catalog exposes one.
- `cover_path`: Same-origin path of this cover's processed images, set by the daemon
  when `cover_url` is an `https` URL. Append `/128`
  (thumbnail), `/360` (card) or `/full`, so a client can show covers
  without loading `cover_url` from another site.
- `taste_match`: How well the book goes with the caller's taste, 0 to 100, as its
  shelves rank it; absent when that is not known. Set when the result is
  served, never stored.
- `store_editions`: Per-storefront edition ids that collapsed into this work card.
- `sources`: Storefronts that matched (deduped source ids).
- `subtitle`: Optional subtitle when the catalog distinguishes it from the title.
- `description`: Publisher or storefront synopsis; may be truncated for embeddings.
- `publisher`: Publisher imprint as reported by the catalog.
- `length_minutes`: Audiobook runtime in whole minutes when known.
- `published_at`: Publication date string from the catalog (ISO or storefront format).
- `genres`: Genre labels from the catalog (comma-separated when multiple).
- `language`: BCP-47 / storefront language code (`en`, `de`, …) when known.
- `is_abridged`: When `Some(true)`, the edition is marked abridged by the storefront.
- `is_explicit`: When `Some(true)`, a storefront marks the edition explicit (adult)
  content; `None` when none said.
- `rating_overall`: Aggregate listener rating on the storefront's scale when known.
- `rating_count`: Number of ratings backing [`Self::rating_overall`](#catalogsearchhit) when known.
- `price_cents`: Catalog list/deal price in cents when the storefront provided it.
- `purchase_hints`: Buy / open-in-store links with optional member vs list pricing.
- `available_through`: Branches of this library that currently list this title, matched
  through a store listing the library already holds. Filled by the
  daemon after the search.
- `in_library`: Whether the library already holds this edition or another edition
  of the book; absent when it holds neither. Filled by the daemon
  after the search.
- `library_work_id`: The library work this hit is a copy of, when the library holds that
  work (whichever edition), so the hit's dialog can open the library's
  own record. Filled by the daemon after the search.
- `library_languages`: The languages the library holds that work in (normalized codes):
  each held edition's own language and every language its stored
  audio reads in, so a book held only as a second-language stream of
  another file shows here. Empty when the work is not held or no
  language is known. Filled by the daemon after the search.

#### CatalogSearchHit::hide_prices_and_links

```rust
pub fn hide_prices_and_links(&mut self)
```

Removes the hit's price and its store links and prices.

#### CatalogSearchHit::unheld_item

```rust
pub fn unheld_item(&self) -> UnheldItem<'_>
```

The hit's metadata as a scope reads it.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Serialize`, `ToSchema`

### CatalogSearchPage

```rust
pub struct CatalogSearchPage {
    pub items: Vec<CatalogSearchHit>,
    pub page_size: usize,
    pub has_more: bool,
    pub next_cursor: Option<String>,
    pub sort: String,
    pub sort_dir: String,
    pub unanswered: Vec<String>,
}
```

Paged catalog-search response.

**Fields**

- `items`: Ordered collection of child entries for this response.
- `page_size`: Maximum number of items returned in this page.
- `has_more`: When true, another page is available via [`Self::next_cursor`](#catalogsearchpage).
- `next_cursor`: Opaque cursor for the next page; omit or `None` when exhausted.
- `sort`: Sort field applied to the merged result set.
- `sort_dir`: Ascending or descending order for [`Self::sort`](#catalogsearchpage).
- `unanswered`: The ids of the stores that were asked for this page and did not
  answer (out of time, or failing), so their titles may be missing. The
  pages after it do not ask them again; a new search does. Omitted when
  every store answered.

#### CatalogSearchPage::hide_prices_and_links

```rust
pub fn hide_prices_and_links(&mut self)
```

Removes the prices and store links of every hit.

#### CatalogSearchPage::retain_in_scope

```rust
pub fn retain_in_scope(&mut self, scope: &WorkScope)
```

Drops every hit outside `scope`. The page keeps its cursor, so it
can come back shorter than its size while more pages follow.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Serialize`, `ToSchema`

### CatalogSearchPageOpts

```rust
pub struct CatalogSearchPageOpts<'a> {
    pub query: &'a str,
    pub region: &'a str,
    pub page_size: usize,
    pub cursor: Option<&'a str>,
    pub sort: CatalogSearchSort,
    pub sort_dir: CatalogSortDir,
    pub field: Option<CatalogSearchField>,
    pub language: Option<&'a str>,
    pub all_languages: bool,
    pub filters: CatalogSearchFilters,
}
```

Options for [`catalog_search_page`](#catalog_search_page).

**Fields**

- `query`: Free-text search string entered by the operator or SPA.
- `region`: Marketplace / region code (`us`, `uk`, …) for catalog lookups.
- `page_size`: Maximum number of items returned in this page.
- `cursor`: Opaque pagination token from a previous page response.
- `sort`: Sort field applied to the merged result set.
- `sort_dir`: Ascending or descending order for [`Self::sort`](#catalogsearchpageopts).
- `field`: Optional catalog field scope (`title`, `author`, …) when searching one facet.
- `language`: BCP-47 / storefront language code (`en`, `de`, …) when known.
- `all_languages`: When true, do not default hard language filter from [`Self::language`](#catalogsearchpageopts).
- `filters`: Server-side include/exclude filters applied after identity merge.

Implements: `Clone`, `Debug`

### LookupBatch

```rust
pub struct LookupBatch {
    pub asked: usize,
    pub placed: usize,
    pub missed: usize,
    pub failed: usize,
}
```

What one lookup batch did.

**Fields**

- `asked`: ISBNs asked about.
- `placed`: ISBNs placed under a work.
- `missed`: ISBNs no provider knew.
- `failed`: ISBNs no provider could answer for; asked again after a backoff.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

### EditionMatchOptions

```rust
pub struct EditionMatchOptions {
    pub audible_min_confidence: Option<u8>,
    pub fill_gaps: bool,
    pub max_editions: Option<usize>,
    pub min_interval: Duration,
}
```

What one turn does and how fast.

**Fields**

- `audible_min_confidence`: Lowest confidence, 0–100, an Audible match is accepted at; `None`
  leaves the Audible match out.
- `fill_gaps`: Whether missing details are filled from the providers.
- `max_editions`: Most editions asked about in the turn; `None` for no limit.
- `min_interval`: Pause before each edition asked about.

#### EditionMatchOptions::paced

```rust
pub fn paced(audible_min_confidence: Option<u8>, max_editions: usize) -> Self
```

Both steps, at the providers' usual pace, for `max_editions`
editions.

Implements: `Clone`, `Debug`

### EditionMatchTurn

```rust
pub struct EditionMatchTurn {
    pub asked: usize,
    pub unanswered: usize,
    pub matched: Vec<MatchedEdition>,
    pub filled: usize,
    pub next: Option<String>,
    pub pause: Option<Duration>,
    pub silent: bool,
    pub failure: Option<DiscoverError>,
}
```

What one turn did.

**Fields**

- `asked`: Editions the providers were asked about.
- `unanswered`: Asked editions no provider answered about.
- `matched`: Editions that got their Audible ASIN.
- `filled`: Editions that got a detail they lacked.
- `next`: The last edition dealt with, when more are left: the next turn's
  `after`. `None` once the scope is done.
- `pause`: Set when the turn ended because a provider asked to be called less
  often: how long to wait before the next one, which goes on with the
  edition it was asked about.
- `silent`: Whether the turn ended because nobody it asks answers now.
- `failure`: The library or client error that ended the turn. What the turn did
  before it stands, so [`Self::matched`](#editionmatchturn) still counts.

Implements: `Debug`, `Default`

### MatchedEdition

```rust
pub struct MatchedEdition {
    pub edition_id: String,
    pub imported: bool,
}
```

An edition a turn found an ASIN for.

**Fields**

- `edition_id`: The edition (`editions.id`).
- `imported`: Whether an upload or a drop folder brought it in.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### EmbedFields

```rust
pub struct EmbedFields<'a> {
    pub title: &'a str,
    pub authors: Option<&'a str>,
    pub series: Option<&'a str>,
    pub genres: Option<&'a str>,
    pub description: Option<&'a str>,
}
```

What is known of a book when its text is embedded. Works and storefront
candidates are embedded from the same fields in the same order, so a
candidate is compared with works on equal terms.

**Fields**

- `title`: Display title.
- `authors`: Authors, as one comma-separated line.
- `series`: Series names, as one comma-separated line.
- `genres`: Genres, categories or subjects, as one line.
- `description`: Synopsis, embedded whole in pieces of at most 1,600 characters
  (up to 16 of them).

Implements: `Clone`, `Copy`, `Debug`, `Default`

### EmbedPass

```rust
pub struct EmbedPass {
    pub written: usize,
    pub finished: bool,
    pub resume: Option<String>,
}
```

What one [`embed_dirty_works`](#embed_dirty_works) call did.

**Fields**

- `written`: Vectors written.
- `finished`: Whether every work was looked at. False when the deadline passed
  first; the next call goes on from [`Self::resume`](#embedpass).
- `resume`: Id of the last work looked at when the deadline passed, for
  [`embed_dirty_works_from`](#embed_dirty_works_from); `None` once the walk finished.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### HashEmbedder

```rust
pub struct HashEmbedder {
    /* private fields */
}
```

Deterministic offline embedder for discovery similarity.

It carries no meaning: two texts score alike only when they share
words. It keeps the whole pipeline (hash → store → cosine) working while
no plugin serves text embeddings.

#### HashEmbedder::new

```rust
pub fn new(dims: usize) -> Self
```

Creates a hash embedder with the given vector length (clamped to 8..=384).

##### Arguments

* `dims` - Desired embedding length before clamping.

##### Returns

Embedder that maps text to deterministic unit vectors of length `dims`.

Implements: `Debug`, `Default`, `Embedder`

### KindPlan

```rust
pub struct KindPlan {
    /* private fields */
}
```

What a model is asked for to embed a batch of book texts, and how its
answers become the books' vectors.

A model reads a synopsis for what happens in it and tells a thriller
from a family saga poorly: on a library of thirty books with real
store records, 21 sat nearest their own genre. So a book's genre line
is also embedded alone, and the book's vector is the two together,
each at length 1. The same thirty books then sit
29 nearest their own genre, and a search still finds a book by what
its synopsis says.

A text in pieces (`CHUNK_MARK`) has each piece embedded, and its
text vector is the pieces' vectors at length 1 each, added and made
length 1, before the kind is added.

#### KindPlan::of

```rust
pub fn of(books: &[String]) -> Self
```

Plans the embedding of `books`, each an [`embed_text`](#embed_text) (any other
text is embedded as it is).

#### KindPlan::texts

```rust
pub fn texts(&self) -> &[String]
```

The texts to embed, as documents, in this order.

#### KindPlan::vectors

```rust
pub fn vectors(&self, vectors: Vec<Vec<f32>>) -> Option<Vec<Vec<f32>>>
```

The books' vectors from the model's answers to [`Self::texts`](#kindplantexts).

##### Returns

One vector per book, in the books' order; `None` when `vectors`
is not one per text.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### VectorSource

```rust
pub struct VectorSource {
    pub space: VectorSpace,
    pub embedder: Option<SharedEmbedder>,
}
```

Where a ranking gets its vectors.

**Fields**

- `space`: The space the ranking reads ([`serving_space`](#serving_space)).
- `embedder`: Makes the vectors of texts that have none stored; used only when
  its space is `space`. `None` when this node cannot make vectors of
  `space`: the ranking then compares only what is stored.

#### VectorSource::stand_in

```rust
pub fn stand_in() -> Self
```

The stand-in: hash vectors, made in the ranking itself.

#### VectorSource::new

```rust
pub fn new(space: VectorSpace, embedder: Option<Box<dyn Embedder>>) -> Self
```

A source that reads `space` and embeds missing texts with `embedder`.

Implements: `Clone`, `Debug`

### WishText

```rust
pub struct WishText {
    pub series: Option<String>,
    pub genres: Option<String>,
    pub description: Option<String>,
}
```

What a wish knows of the book it is for, from the store it was made
at: what a work that only a wish names is embedded from, since the
work itself then carries a title and an author and nothing else.

**Fields**

- `series`: Series name, when the store names one.
- `genres`: Genres or categories, as one line.
- `description`: Synopsis; may contain HTML.

#### WishText::of

```rust
pub fn of(entry: &GlobalQueueEntry) -> Self
```

What `entry` of the wishlist knows of its book.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### MissingPrice

```rust
pub struct MissingPrice {
    pub total_cents: i64,
    pub currency: String,
    pub source: Option<String>,
    pub priced: usize,
    pub unpriced: usize,
}
```

What the books a patron is missing from a series cost together.

**Fields**

- `total_cents`: The sum of each priced book's cheapest price, in minor units of
  `currency`.
- `currency`: ISO 4217 currency of `total_cents`.
- `source`: The store every priced book's cheapest price is from; absent when
  they come from more than one.
- `priced`: Books the sum covers.
- `unpriced`: Missing books with no current price (or one in another currency),
  left out of the sum.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### StoreProduct

```rust
pub struct StoreProduct {
    pub card: Recommendation,
    pub listing: CatalogListing,
}
```

A store's own answer about one product.

**Fields**

- `card`: The product as a card, from this answer alone.
- `listing`: The same answer as the shared listing pool records it.

Implements: `Clone`, `Debug`

### GenreConcept

```rust
pub struct GenreConcept {
    pub id: String,
    pub label: String,
    pub facet: GenreFacet,
}
```

One genre vocabulary concept of a title.

**Fields**

- `id`: The concept's id, which `value` of `GET /api/library/works` takes
  for the `genre` facet.
- `label`: The concept's name.
- `facet`: The vocabulary facet the concept belongs to.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### StoreEdition

```rust
pub struct StoreEdition {
    pub source: String,
    pub product_id: String,
}
```

One storefront edition of a work (for multi-store purchase links).

**Fields**

- `source`: Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).
- `product_id`: Storefront-native product id (ASIN, ISBN, UUID, …).

#### StoreEdition::new

```rust
pub fn new(source: impl Into<String>, product_id: impl Into<String>) -> Self
```

Creates a store edition from a storefront id and native product id.

##### Arguments

* `source` - Storefront id or filesystem source path, depending on call site.
* `product_id` - Storefront-native product id.

##### Returns

Newly constructed `new` value.

#### StoreEdition::of_candidate

```rust
pub fn of_candidate(source: &str, product_id: &str) -> Self
```

The store edition a candidate's `(source, product id)` sells: the
pair itself, or for a linked library's listing (`library:<id>`,
`<store>:<product id>`) the store's own pair, so a card never names
a linked library as a store.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Eq`, `Hash`, `PartialEq`, `Serialize`, `ToSchema`

### WorkIdentity

```rust
pub struct WorkIdentity<'a> {
    pub asin: Option<&'a str>,
    pub isbn: Option<&'a str>,
    pub title: &'a str,
    pub authors: Option<&'a str>,
    pub series: Option<&'a str>,
    pub series_index: Option<&'a str>,
}
```

Bibliographic identity slice used for merge decisions.

**Fields**

- `asin`: Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn`: Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `title`: Display title as shown on the storefront or library card.
- `authors`: Comma-separated author names when the storefront provides them.
- `series`: Series name when the title belongs to a named series.
- `series_index`: Position within the series (e.g. `1`, `1.5`) when known.

#### WorkIdentity::new

```rust
pub fn new(
    asin: Option<&'a str>,
    isbn: Option<&'a str>,
    title: &'a str,
    authors: Option<&'a str>,
) -> Self
```

Creates a work identity from hard ids plus title and authors (no series yet).

##### Arguments

* `asin` - Optional Audible / Amazon ASIN.
* `isbn` - Optional ISBN (any punctuation; normalized internally).
* `title` - Display title.
* `authors` - Optional author string (comma-separated).

##### Returns

Newly constructed `new` value.

#### WorkIdentity::with_series

```rust
pub fn with_series(self, series: Option<&'a str>) -> Self
```

Sets the optional series name used in soft identity matching.

##### Arguments

* `series` - Optional series name.

##### Returns

Updated `Self` for chaining.

#### WorkIdentity::with_series_index

```rust
pub fn with_series_index(self, series_index: Option<&'a str>) -> Self
```

Sets the optional series position used to avoid merging distinct volumes.

##### Arguments

* `series_index` - Optional series position string.

##### Returns

Updated `Self` for chaining.

Implements: `Clone`, `Copy`, `Debug`

### KnownFor

```rust
pub struct KnownFor {
    pub genres: Vec<KnownLabel>,
    pub themes: Vec<KnownLabel>,
}
```

What the books of a series or person are known for, best first.

**Fields**

- `genres`: Genres, at most 4.
- `themes`: Themes, at most 6.

#### KnownFor::shared_with

```rust
pub fn shared_with<B: Borrow<LabelledBook>>(
    &self,
    books: &[B],
    most: usize,
) -> Vec<String>
```

The genres and themes `books` carry as well, by name: why the two
are alike.

##### Arguments

* `books` - The books of another series or person.
* `most` - Most names given.

##### Returns

The names, genres first, each in this order.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Default`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### KnownLabel

```rust
pub struct KnownLabel {
    pub id: Option<String>,
    pub label: String,
    pub work_ids: Vec<String>,
    /* private fields */
}
```

A genre or theme the books of a series or person are known for.

**Fields**

- `id`: The genre concept's id, which `genre` of `GET /api/library/works`
  takes; absent for a theme read from the books' descriptions.
- `label`: The name shown.
- `work_ids`: The works of the series or person that carry it.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### LabelledBook

```rust
pub struct LabelledBook {
    /* private fields */
}
```

One book with the genres and themes it carries.

#### LabelledBook::work_id

```rust
pub fn work_id(&self) -> &str
```

The library's id of the work.

#### LabelledBook::of

```rust
pub fn of(work_id: &str, genres: Option<&str>, description: Option<&str>) -> Self
```

Reads what a book carries.

##### Arguments

* `work_id` - The library's id of the work.
* `genres` - Its genre text, as stores give it.
* `description` - Its synopsis; may contain HTML.

Implements: `Clone`, `Debug`

### LinkedFeed

```rust
pub struct LinkedFeed {
    pub cards: Vec<LinkedCard>,
    pub refreshing: bool,
}
```

A person's feed as shared over one link.

**Fields**

- `cards`: The cards, best first.
- `refreshing`: True when the stored feed is missing or older than its inputs: the
  caller queues its ranking, and the other side asks again later.

Implements: `Clone`, `Debug`, `Default`

### MetadataEnrichOptions

```rust
pub struct MetadataEnrichOptions {
    pub min_interval: Duration,
    pub max_requests: usize,
    pub retry_after: Duration,
}
```

Pacing for one enrichment run.

**Fields**

- `min_interval`: Pause before each provider ask.
- `max_requests`: Most provider asks in one run; titles past the cap wait for the next run.
- `retry_after`: How long an edition whose last ask left gaps open waits before it
  is asked again.

Implements: `Clone`, `Debug`, `Default`

### PassageBatch

```rust
pub struct PassageBatch {
    pub asked: usize,
    pub found: usize,
    pub none: usize,
    pub failed: usize,
    pub paused: Option<Duration>,
}
```

What one passage batch did.

**Fields**

- `asked`: Works asked about.
- `found`: Works whose summary was embedded.
- `none`: Works no provider had a summary of, or with nothing to ask by.
- `failed`: Works no provider could answer for; asked again after a backoff.
- `paused`: Set when a provider asked to be called less often: how long it
  asked for. The batch stopped at that work, the works not answered
  stay due, and the caller asks no further batch until then.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

### PersonBatch

```rust
pub struct PersonBatch {
    pub asked: usize,
    pub found: usize,
    pub none: usize,
    pub failed: usize,
    pub paused: Option<Duration>,
}
```

What one batch of person lookups did.

**Fields**

- `asked`: People asked about.
- `found`: People a provider knows a biography or picture of.
- `none`: People every provider answered about and none knows.
- `failed`: People a provider failed on; asked about again after a backoff, with
  what the other providers said kept.
- `paused`: Set when a provider asked to be called less often: how long it asked
  for. The batch stopped at that person and the rest stay due.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

### FetchReport

```rust
pub struct FetchReport {
    pub seeds: usize,
    pub stores_saved: usize,
    pub candidates: usize,
    pub stores_failed: Vec<String>,
    pub priced: usize,
}
```

What one candidate fetch did.

**Fields**

- `seeds`: Seeds the subject's taste offered (books, then wishlist titles).
- `stores_saved`: Stores whose answers were stored.
- `candidates`: Candidates stored across those stores.
- `stores_failed`: Stores whose fetch failed outright, by plugin id.
- `priced`: Candidates that carry a price from the fetch, across stores.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### OwnedIdentities

```rust
pub struct OwnedIdentities {
    pub asins: HashSet<String>,
    pub isbns: HashSet<String>,
    pub products: HashSet<String>,
}
```

Identifiers of every title the library holds, used to keep titles the
library already has out of a subject's candidates and feed.

**Fields**

- `asins`: Upper-cased ASINs.
- `isbns`: Canonical ISBN-13s.
- `products`: `source:product_id` keys and bare product ids.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### RankReport

```rust
pub struct RankReport {
    pub scope: SeedScope,
    pub shelves: usize,
    pub candidates: usize,
    pub cards: usize,
    pub stored_bytes: usize,
    pub stored: bool,
    pub skipped: bool,
    pub changed: bool,
}
```

What one ranking did.

**Fields**

- `scope`: Seeds the feed was ranked against.
- `shelves`: Shelves stored.
- `candidates`: Stored candidates read.
- `cards`: Cards on the stored shelves, after any trimming to fit the budget.
- `stored_bytes`: Bytes of the stored feed as the database counts it (an escaped JSON
  string), at most the 192 KiB stored-feed budget.
- `stored`: Whether the feed was stored. `false` when every ranking tried was
  overtaken by a choice, a rating, a wish, a visibility change or a
  newer taste before it could be stored: the stored feed is as it
  was, and the next read or event ranks again.
- `skipped`: Whether nothing was ranked because the stored feed was ranked from
  exactly what a ranking would read now (the same taste input
  revisions, taste, options, policy and candidate fetch): the stored
  feed stands as it is, so `stored` is set and nothing was written.
- `changed`: Whether the stored shelves differ from the ones stored before
  (a digest of its shelves, cards and seeds). An unchanged feed is
  still stored under its newer revisions, but open pages are not told
  to read it again.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### StoredSubjectFeed

```rust
pub struct StoredSubjectFeed {
    pub feed: DiscoverFeed,
    pub scope: SeedScope,
    pub computed_at: DateTime<Utc>,
    pub candidates_fetched_at: Option<DateTime<Utc>>,
    pub scored: Option<ScoringContext>,
    pub shelf_order: Option<String>,
}
```

One subject's stored feed, ready for the page.

**Fields**

- `feed`: The shelves, without the subject's hidden ones.
- `scope`: Seeds the feed was ranked from.
- `computed_at`: When it was ranked.
- `candidates_fetched_at`: Newest storefront fetch it used, when any.
- `scored`: What it was scored by; `None` for a feed stored before feeds
  recorded it.
- `shelf_order`: For a [`FeedWindow::Shelf`](#feedwindow) read, a digest of the ranking time and
  the whole shelf's order under the window's sort and the reader's
  scope: two pages join up only when it is the same. A catalog
  refresh that changes a date or runtime can reorder a sorted shelf
  without a new ranking, and changes it. `None` for a rows read.

Implements: `Clone`, `Debug`

### SubjectTaste

```rust
pub struct SubjectTaste {
    pub scope: SeedScope,
    pub books: Vec<TasteTitle>,
    pub weights: HashMap<String, f64>,
    pub listening: Vec<ListeningSignal>,
    pub wishlist: Vec<SeedTitle>,
    pub wish_titles: Vec<String>,
    pub wish_title_works: Vec<String>,
    pub wish_work_ids: Vec<String>,
    pub wished_at: HashMap<String, DateTime<Utc>>,
    pub linked_sources: HashSet<String>,
    pub owned: OwnedIdentities,
    /* private fields */
}
```

One subject's taste: whose seeds Discover uses and what they read.

**Fields**

- `scope`: Whether the taste is the subject's own or the household's.
- `books`: Books whose finishes, ratings, series and authors shape the taste:
  the subject's own, then the household's blended in while the
  subject's own are fewer than [`OWN_TASTE_THRESHOLD`](#own_taste_threshold).
- `weights`: How much each book in `books` counts; a blended household book is
  listed at [`HOUSEHOLD_BLEND_WEIGHT`](#household_blend_weight-1), the subject's own count in full.
- `listening`: The subject's listening rows (all rows for the household). While
  household books blend in, the household's rows for those books are
  added too, and count at their book's weight.
- `wishlist`: The subject's open wishlist titles, newest first, used as extra seeds.
- `wish_titles`: Display titles of `wishlist`, newest first.
- `wish_title_works`: The work of each of `wish_titles`, in the same order; empty for a
  wish that names no work.
- `wish_work_ids`: The works of every open wish that shapes the taste, each once: the
  subject's own, or everyone's for the household's taste. They are
  seed works beside `books` and count at
  [`crate::taste_axes::WISH_SEED_WEIGHT`](#wish_seed_weight) when the taste's axes are
  found.
- `wished_at`: When each work of `wish_work_ids` was last wished for: the newest
  open wish naming it. How new a seed's signal is weighs it
  (`profile_seeds`).
- `linked_sources`: Lowercase storefront ids the subject has an account with.
- `owned`: Identifiers of every title the library holds, read with the taste so
  a subject job reads the library once.

Implements: `Clone`, `Debug`

### PriceHistory

```rust
pub struct PriceHistory {
    pub stores: Vec<StorePriceHistory>,
}
```

What a title cost at the stores since the library first saw a price.

**Fields**

- `stores`: One history per store, in the order the library lists its stores. A
  store no price is known from is left out.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Default`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### PricePeriod

```rust
pub struct PricePeriod {
    pub from: DateTime<Utc>,
    pub until: DateTime<Utc>,
    pub price_cents: i64,
    pub price_label: String,
    pub regular_price_cents: Option<i64>,
    pub regular_price_label: Option<String>,
}
```

A stretch of time in which a store's price stayed the same.

**Fields**

- `from`: When the store was first seen asking this.
- `until`: When it was last seen asking this. Between this and the next period's
  `from` nobody looked.
- `price_cents`: Price in minor units of the currency; `0` is free.
- `price_label`: The price as text.
- `regular_price_cents`: The usual price while this was a sale, in minor units.
- `regular_price_label`: The usual price as text.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### StorePriceHistory

```rust
pub struct StorePriceHistory {
    pub source: String,
    pub product_id: String,
    pub member: bool,
    pub currency: String,
    pub periods: Vec<PricePeriod>,
}
```

What one store asked for a title over time.

**Fields**

- `source`: Storefront id.
- `product_id`: The store's product the prices are for.
- `member`: Whether these are the prices the caller pays with their account at the
  store: a member's, and everyone's while the store had no member price.
- `currency`: ISO 4217 code of every price here.
- `periods`: The prices, oldest first, each for the time nothing changed.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### PurchaseHint

```rust
pub struct PurchaseHint {
    pub source: String,
    pub product_id: String,
    pub matched_recording: bool,
    pub title: Option<String>,
    pub url: Option<String>,
    pub price_cents: Option<i64>,
    pub currency: Option<String>,
    pub price_label: Option<String>,
    pub list_price_cents: Option<i64>,
    pub list_price_label: Option<String>,
    pub member_price_cents: Option<i64>,
    pub member_price_label: Option<String>,
    pub regular_price_cents: Option<i64>,
    pub regular_price_label: Option<String>,
    pub sale_ends_at: Option<DateTime<Utc>>,
    pub credit_price: Option<i64>,
    pub credits_accepted: Option<bool>,
    pub priced_at: Option<DateTime<Utc>>,
}
```

A purchase / catalog availability hint (optionally priced at view time).

**Fields**

- `source`: Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).
- `product_id`: Storefront-native product id (ASIN, ISBN, UUID, …).
- `matched_recording`: The host matched this product to the queried recording by a listing
  identifier or the listing pool. Kept only with the in-memory answer
  for this card. A title match alone never sets it.
- `title`: Display title as shown on the storefront or library card.
- `url`: Absolute HTTPS URL.
- `price_cents`: Primary / best known sell price in minor units (prefer member when dual).
  `0` = free.
- `currency`: ISO 4217 currency code for price fields (`USD`, `EUR`, …).
- `price_label`: Display string from the store (`$2.99`, `FREE`, …).
- `list_price_cents`: Non-member / list price in integer cents when known.
- `list_price_label`: Human-readable list price from the storefront.
- `member_price_cents`: Member / credit price in integer cents when known.
- `member_price_label`: Human-readable member price from the storefront.
- `regular_price_cents`: While a sale open to everyone runs, the usual price it lowers, in
  minor units.
- `regular_price_label`: The store's text for the usual price.
- `sale_ends_at`: When the sale ends, when the store says.
- `credit_price`: What the title costs in the store's credits, when it states that.
- `credits_accepted`: Whether the store sells the title for credits. Omitted when it does
  not say, or has no credits.
- `priced_at`: When the store quoted these prices.

#### PurchaseHint::hide_price_and_link

```rust
pub fn hide_price_and_link(&mut self)
```

Removes the hint's store link and every price it carries.

#### PurchaseHint::link

```rust
pub fn link(
    source: impl Into<String>,
    product_id: impl Into<String>,
    title: Option<String>,
    url: Option<String>,
) -> Self
```

URL-only catalog link (no price yet).

##### Arguments

* `source` - Storefront id or filesystem source path, depending on call site.
* `product_id` - Storefront-native product id.
* `title` - Display title.
* `url` - Absolute URL being checked or opened.

##### Returns

Updated `Self` for chaining.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### PurchaseHintsQuery

```rust
pub struct PurchaseHintsQuery {
    pub title: String,
    pub authors: Option<String>,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub candidate_source: Option<String>,
    pub candidate_product_id: Option<String>,
    pub store_editions: Vec<StoreEdition>,
    pub region: Option<String>,
    pub preferred_sources: Vec<String>,
}
```

Inputs for view-time catalog + pricing lookup.

**Fields**

- `title`: Display title as shown on the storefront or library card.
- `authors`: Comma-separated author names when the storefront provides them.
- `asin`: Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn`: Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `candidate_source`: Storefront id of the edition that produced this card.
- `candidate_product_id`: Storefront product id of the edition that produced this card.
- `store_editions`: Known storefront editions already on the recommendation card.
- `region`: Marketplace / region code (`us`, `uk`, …) for catalog lookups.
- `preferred_sources`: Storefronts the caller has linked accounts for. Treated as **member**
  pricing when picking `best`; other stores are compared at list /
  non-member price. Every catalog match is still returned in `hints`.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Default`, `Deserialize<'de>`, `Serialize`, `ToSchema`

### PurchaseHintsResponse

```rust
pub struct PurchaseHintsResponse {
    pub hints: Vec<PurchaseHint>,
    pub best: Option<PurchaseHint>,
    pub member_stores: Vec<String>,
    pub incomplete: bool,
    pub unanswered: Vec<String>,
}
```

Priced catalog matches for one title, sorted best-first.

**Fields**

- `hints`: Resolved purchase hints for this query.
- `best`: Lowest-priced hint (or first catalog hit when no prices resolved).
- `member_stores`: Stores among `hints` the caller has an account at, in lower case: a
  member price is theirs only there, and elsewhere the list price is.
  Omitted when there are none.
- `incomplete`: True when a store in `unanswered` has not answered yet, or when the
  hints could not be checked against the card's recording in time: the
  hints here are good to show, but a cheaper one may be missing, so a
  client asks again shortly, which asks only the stores still missing.
  Until then any hint here may name another recording of the book, since
  the check may be what did not finish, also with stores in `unanswered`.
  Omitted (false) for a finished lookup.
- `unanswered`: The ids of the stores that have not answered for this title: out of
  time, failing, or paused after asking to slow down. A store that
  answered without a hint does not sell the title and is not named.
  Omitted when every store answered.

#### PurchaseHintsResponse::hide_prices_and_links

```rust
pub fn hide_prices_and_links(&mut self)
```

Removes the store links and prices of every hint, `best` included.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Default`, `Deserialize<'de>`, `Serialize`, `ToSchema`

### RankedQueueEntry

```rust
pub struct RankedQueueEntry {
    pub work_key: String,
    pub work_id: String,
    pub recording: Option<RecordingTrack>,
    pub own_track_only: bool,
    pub entry_key: String,
    pub title: String,
    pub authors: Option<String>,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub cover_url: Option<String>,
    pub cover_path: Option<String>,
    pub taste_match: Option<MatchPercent>,
    pub wish_count: i64,
    pub wishers: Vec<QueueWisher>,
    pub sample_uuids: Vec<String>,
    pub first_requested_at: DateTime<Utc>,
    pub last_requested_at: DateTime<Utc>,
    pub score: f64,
    pub taste_score: f64,
    pub reasons: Vec<String>,
}
```

Global wishlist queue entry ranked by overall/operator recommend taste +
heavy wish-count weight (shared order; not per-viewer personalized).

**Fields**

- `work_key`: Stable map key for this work (`isbn:…`, `asin:…`, or soft title+author).
- `work_id`: The work every wish of this entry is for. Wishes for one work in one
  kind of recording are one entry even when their `work_key`s differ,
  so a client matches its own wishes on this id and `recording` first
  and on `work_key` otherwise.
- `recording`: The kind of recording the entry's wishes name; absent when they name
  no edition (any recording satisfies them). One work wished in two
  recordings is two entries.
- `own_track_only`: True when only wishes naming `recording` belong to the entry, because
  the work is wished in several recordings and wishes for any recording
  of it are an entry of their own. A client matches its own wish for
  any recording to a tracked entry only while this is false.
- `entry_key`: Identifies the entry: its work and, when its wishes name one, their
  kind of recording (`work#narration:full:en`). Compare it; never
  parse it.
- `title`: Display title as shown on the storefront or library card.
- `authors`: Comma-separated author names when the storefront provides them.
- `asin`: Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn`: Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `cover_url`: HTTPS URL for cover art when the catalog exposes one.
- `cover_path`: Same-origin path of this cover's processed images, set by the daemon
  when `cover_url` is an `https` URL. Append `/128`
  (thumbnail), `/360` (card) or `/full`, so a client can show covers
  without loading `cover_url` from another site.
- `taste_match`: How well the book goes with the caller's taste, 0 to 100, as their
  shelves rank it; absent when that is not known. Set when the queue
  is served, never stored.
- `wish_count`: Number of distinct users who wishlisted this title.
- `wishers`: Distinct people who have this title on an open wishlist.
- `sample_uuids`: Sample Bookclerk user UUIDs who requested this title (privacy-capped).
- `first_requested_at`: UTC timestamp of the earliest wishlist request for this work.
- `last_requested_at`: UTC timestamp of the latest wishlist request for this work.
- `score`: Final rank score (`taste_score + wish_count * `[`WISH_COUNT_WEIGHT`](#wish_count_weight)).
- `taste_score`: Local taste / embedding component before the wish-count boost.
- `reasons`: Short human-readable explanations for why this item was ranked here.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Serialize`, `ToSchema`

### RecommendOptions

```rust
pub struct RecommendOptions {
    pub limit: usize,
    pub vectors: VectorSource,
    pub region: String,
    pub include_purchase_hints: bool,
    pub external_user_id: Option<String>,
    pub include_listening: bool,
    pub listening_providers: Vec<String>,
    pub fetch_storefront_candidates: bool,
    pub storefront_seed_limit: usize,
    pub storefront_max_remote_calls: usize,
    pub exclude_graphicaudio_series_sets: bool,
    pub disabled_shelves: Vec<String>,
    pub discover_language: Option<String>,
    pub embeddings_enabled: bool,
}
```

Tunables for [`recommend`](#recommend).

**Fields**

- `limit`: Maximum number of recommendations to return.
- `vectors`: The vectors compared for similarity: the space the library's
  rankings read, and what embeds a text that has no vector there.
- `region`: Marketplace / region code (`us`, `uk`, …) for catalog lookups.
- `include_purchase_hints`: When true, attach buy links to each recommendation.
- `external_user_id`: When set, only listening rows for this external user influence ranking.
  Provider-agnostic — any integration that synced that user id.
- `include_listening`: When false, ignore `listening_progress` entirely (owned-library taste only).
  Listening is always optional: empty/missing progress simply adds no signal.
- `listening_providers`: When non-empty, only use listening rows from these integration ids
  (`audiobookshelf`, plugin ids, …). Empty = all providers.
- `fetch_storefront_candidates`: Pull unowned titles from storefront catalogs (the primary path).
- `storefront_seed_limit`: Max owned titles used as storefront related-search seeds.
- `storefront_max_remote_calls`: Hard cap on outbound catalog calls during recommend.
- `exclude_graphicaudio_series_sets`: Drop GraphicAudio Magento series-set SKUs from discovery candidates.
- `disabled_shelves`: Shelf kinds / ids to hide (`finish_series`, `author`, `genre`, `from_store`, …).
  Empty = offer every shelf Discover can build.
- `discover_language`: The preferred language as saved (a code, or `__all__` for every
  language); `None` detects the languages from the taste. Read by the
  ranking that uses no stored taste ([`recommend_feed`](#recommend_feed)); a stored
  taste takes it from its subject's preferences.
- `embeddings_enabled`: When false, skip embedding similarity and use heuristic ranking only.

Implements: `Clone`, `Debug`, `Default`

### Recommendation

```rust
pub struct Recommendation {
    pub work_id: Option<String>,
    pub expression_id: Option<String>,
    pub taste_points: f64,
    pub taste_interest: Option<RowInterest>,
    pub off_taste: bool,
    pub passed_over: bool,
    pub yields: bool,
    pub wish_fits: Vec<(String, f32)>,
    pub title: String,
    pub authors: Option<String>,
    pub narrators: Option<String>,
    pub series: Option<String>,
    pub series_index: Option<String>,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub score: f64,
    pub reasons: Vec<String>,
    pub purchase_hints: Vec<PurchaseHint>,
    pub from_request: bool,
    pub request_uuid: Option<String>,
    pub recording: Option<RecordingTrack>,
    pub own_track_only: bool,
    pub folded_request_uuids: Vec<String>,
    pub candidate_source: Option<String>,
    pub candidate_product_id: Option<String>,
    pub store_editions: Vec<StoreEdition>,
    pub seed_categories: Option<String>,
    pub categories: Vec<String>,
    pub work_key: String,
    pub cover_url: Option<String>,
    pub cover_path: Option<String>,
    pub taste_match: Option<MatchPercent>,
    pub subtitle: Option<String>,
    pub description: Option<String>,
    pub publisher: Option<String>,
    pub length_minutes: Option<i64>,
    pub published_at: Option<String>,
    pub genres: Option<String>,
    pub language: Option<String>,
    pub is_explicit: Option<bool>,
    pub wishers: Vec<QueueWisher>,
    pub wish_count: i64,
    pub seed_title: Option<String>,
    pub starter_genre: Option<String>,
    pub available_through: Vec<BranchAvailability>,
}
```

One ranked recommendation (typically an unowned storefront title).

**Fields**

- `work_id`: Library `works.id` of the work the card's edition belongs to, when
  the library's data model places it (a wish, or a store listing from
  the shared listing pool). Cards for one work are one card.
- `expression_id`: `expressions.id` of the card's edition, when known: the recording
  (or text) it is. Only listings of this expression add prices to the
  card. Used while ranking; never stored or sent.
- `taste_points`: Points of [`Self::score`](#recommendation) that come from the card's fit to the
  subject's taste by meaning (its taste axes, or the seed centroid
  without them); 0 when the card does not count as similar. The
  "Similar to your books and wishes" shelf is ordered by it, so that
  shelf shows what the taste is about and not who wrote or read it.
  Kept only while a feed is built, not stored or served.
- `taste_interest`: The interest of the subject's taste profile the card ranks by, when
  it fits one. The "Similar to your books and wishes" shelf and the
  store shelves share their rows out by it, so each interest has about
  as much of a row as it has of the taste.
  Kept only while a feed is built, not stored or served.
- `off_taste`: Whether only a genre the stores were browsed by brought the card
  here, and the subject's taste, measured by meaning, holds nothing
  like it; or it is for children, the taste holds next to no
  children's books, and nobody follows its series or author. Such a card stays off the "Popular in" and
  "Picked for you on" shelves; a store's own list still shows it.
  Kept only while a feed is built, not stored or served.
- `passed_over`: Whether the card is a dramatisation and the subject passes those
  over. It then stays off every shelf an [`Self::off_taste`](#recommendation) card
  stays off, and off the "Because you like" genre shelves and
  "Similar to your books and wishes".
  Kept only while a feed is built, not stored or served.
- `yields`: Whether the card is a dramatisation that gives the work's card to a
  narration whatever their scores: the subject passes dramatisations
  over, or holds the card's series as narrated.
  Kept only while a feed is built, not stored or served.
- `wish_fits`: How close the card is by meaning to each of the subject's wished
  works the ranking was given: `(work id, cosine)`, in the order of
  those wishes, for the wishes whose work and the card's text both
  have a model vector. A "Because you wishlisted" shelf takes the
  cards nearest its wish from here as well as the stores' related
  titles, so the shelf holds books like the wish and not only books
  by its author. Kept only while a feed is built, not stored or
  served.
- `title`: Display title as shown on the storefront or library card.
- `authors`: Comma-separated author names when the storefront provides them.
- `narrators`: Comma-separated narrator names when known.
- `series`: Series name when the title belongs to a named series.
- `series_index`: Position within the series (e.g. `1`, `1.5`) when known.
- `asin`: Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn`: Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `score`: Ranking score (higher is better); units are algorithm-specific.
- `reasons`: Short human-readable explanations for why this item was ranked here.
- `purchase_hints`: Buy / open-in-store links with optional member vs list pricing.
- `from_request`: True when sourced from an open title request rather than storefront discovery.
- `request_uuid`: Wishlist / title-request UUID when this card came from a request.
- `recording`: For a card that came from a request-queue entry, the kind of
  recording the entry's wishes name; absent for a store card and for
  an entry of wishes for any recording.
- `own_track_only`: For a card that came from a request-queue entry, true when only
  wishes naming [`Self::recording`](#recommendation) belong to it (see
  [`RankedQueueEntry::own_track_only`](#rankedqueueentry)).
- `folded_request_uuids`: Wishes for other recordings of the card's work whose cards were
  folded into this one (their `request_uuid`s): their wishers and
  reasons count toward the card, so the stored feed is stale once one
  of them is satisfied.
- `candidate_source`: Storefront that proposed this title (`audible`, `libro`, …).
- `candidate_product_id`: Storefront product id of the edition that produced this card.
- `store_editions`: All known storefront editions (for multi-store purchase links).
- `seed_categories`: Categories/subjects copied from the taste seed that produced this hit.
- `categories`: Stable shelf-kind tags for prefs (`finish_series`, `author`, …).
  Dynamic shelf titles stay in `build_discover_feed`; membership uses these.
  Store feed shelves are the exception: a card sits on one by the
  feed's ranks of its store editions, and carries no `feed` tag.
- `work_key`: Stable bibliographic key for wishlist / merge (`isbn:` / `asin:` / `soft:`…).
- `cover_url`: Cover art URL when known from a storefront catalog hit or wishlist row.
- `cover_path`: Same-origin path of this cover's processed images, set by the daemon
  when `cover_url` is an `https` URL. Append `/128`
  (thumbnail), `/360` (card) or `/full`, so a client can show covers
  without loading `cover_url` from another site.
- `taste_match`: How well the book goes with the caller's taste, 0 to 100, as its
  shelves rank it; absent when that is not known. Set when the card is
  served, never stored.
- `subtitle`: Optional bibliographic extras from storefront catalog / Audnexus.
- `description`: Publisher or storefront synopsis; may be truncated for embeddings.
- `publisher`: Publisher imprint as reported by the catalog.
- `length_minutes`: Audiobook runtime in whole minutes when known.
- `published_at`: Publication date string from the catalog (ISO or storefront format).
- `genres`: Candidate genres (not taste-seed `seed_categories`).
- `language`: BCP-47 / storefront language code (`en`, `de`, …) when known.
- `is_explicit`: When `Some(true)`, a storefront marks the edition explicit (adult)
  content; `None` when none said (a wishlist entry says nothing).
- `wishers`: Distinct people who have this title on an open wishlist.
- `wish_count`: Number of distinct users who wishlisted this title (may exceed `wishers.len()`).
- `seed_title`: Title of the book or wish the storefront was asked about to find this
  card, when it came from such an expansion.
- `starter_genre`: Starter genre this card was browsed from while the taste was thin.
- `available_through`: Branches of this library that currently list this title (they
  answered a catalog lookup for its work). Filled when the feed is
  read, never stored with it.

#### Recommendation::hide_prices_and_links

```rust
pub fn hide_prices_and_links(&mut self)
```

Removes the card's store links and prices.

#### Recommendation::unheld_item

```rust
pub fn unheld_item(&self) -> UnheldItem<'_>
```

The card's metadata as a scope reads it.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Default`, `Deserialize<'de>`, `Serialize`, `ToSchema`

### StoredRequestQueue

```rust
pub struct StoredRequestQueue {
    pub entries: Vec<RankedQueueEntry>,
    pub stale: bool,
}
```

The shared request queue as a read builds it.

**Fields**

- `entries`: Open entries the library does not hold, best first.
- `stale`: True when the stored ranking is missing an entry or older than
  [`REQUEST_QUEUE_MAX_AGE`](#request_queue_max_age), so the caller should queue a ranking pass.

Implements: `Clone`, `Debug`, `Default`

### ShelfId

```rust
pub struct ShelfId(/* private */);
```

A Discover shelf id as the feed gives it: 1 to [`SHELF_ID_MAX_BYTES`](#shelf_id_max_bytes)
bytes of ASCII lowercase letters, digits, `:`, `_`, `-` and `.` (a feed
id may hold a `.`, as in `feed:chirp:top.deals`).

#### ShelfId::parse

```rust
pub fn parse(raw: &str) -> Result<Self, ShelfRequestError>
```

Reads a shelf id from its path part.

##### Errors

[`ShelfRequestError::ShelfId`](#shelfrequesterror) when it is empty, too long or holds
any other byte.

#### ShelfId::as_str

```rust
pub fn as_str(&self) -> &str
```

The id as the feed spells it.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ShelfPageRequest

```rust
pub struct ShelfPageRequest {
    pub id: ShelfId,
    pub sort: ShelfSort,
    pub offset: usize,
    pub limit: usize,
}
```

One See all page, read from a request.

**Fields**

- `id`: The shelf.
- `sort`: How its titles are ordered.
- `offset`: Titles to skip, at most [`SHELF_OFFSET_MAX`](#shelf_offset_max).
- `limit`: Titles to return, 1 to [`SHELF_PAGE_MAX`](#shelf_page_max).

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### DiscoverFeed

```rust
pub struct DiscoverFeed {
    pub shelves: Vec<DiscoverShelf>,
    pub shelf_kinds: Vec<ShelfKindInfo>,
    pub state: Option<FeedState>,
    pub computed_at: Option<String>,
    pub visibility: Option<String>,
}
```

Full Discover page payload: ordered shelves of personalized candidates.

**Fields**

- `shelves`: Ordered horizontal shelves that make up the Discover page.
- `shelf_kinds`: Catalog of shelf kinds for ignore prefs (empty `disabled_shelves` = all on).
- `state`: Whether these are the caller's current shelves, set by the daemon's
  read of the stored feed. Absent in a stored feed and from the CLI.
- `computed_at`: RFC 3339 time the shelves were ranked; absent while `state` is `preparing`.
- `visibility`: Names what the caller may see, set by the daemon's read: it changes
  when the caller's scope or patron controls may have changed, or
  whether they see prices. Compare it for equality only. A page that
  keeps cards on screen replaces them when it differs from the one
  they were read under. Absent when there was nothing to recommend
  from, in a stored feed and from the CLI.

#### DiscoverFeed::hide_prices_and_links

```rust
pub fn hide_prices_and_links(&mut self)
```

Removes the store links and prices of every card on every shelf.

#### DiscoverFeed::retain_in_scope

```rust
pub fn retain_in_scope(&mut self, scope: &WorkScope)
```

Drops every card outside `scope`, then every shelf left empty.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Default`, `Deserialize<'de>`, `Serialize`, `ToSchema`

### DiscoverShelf

```rust
pub struct DiscoverShelf {
    pub id: String,
    pub title: String,
    pub subtitle: Option<String>,
    pub items: Vec<Recommendation>,
    pub total: usize,
    pub seeds: Vec<String>,
}
```

One horizontal Discover row (series to finish, more by author, …).

**Fields**

- `id`: Stable identifier for this item.
- `title`: Display title as shown on the storefront or library card.
- `subtitle`: Optional subtitle when the catalog distinguishes it from the title.
- `items`: Ordered collection of child entries for this response: the whole
  shelf when stored, the row (or one page of it) when read.
- `total`: How many titles the whole shelf holds, as its See all page shows
  them; at least `items.len()`.
- `seeds`: The library works the heading is named from (a wished work, the
  works that made an author, narrator or genre liked), so a scoped
  read can drop the shelf once every one of them is hidden. Empty
  for a heading that names no work, or one also named by something
  that is not a library work (a listen with no work). Stored beside
  the feed and never sent to the page.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Serialize`, `ToSchema`

### ShelfKindInfo

```rust
pub struct ShelfKindInfo {
    pub id: String,
    pub label: String,
}
```

A shelf kind the operator can ignore (all offered by default).

**Fields**

- `id`: Stable kind id (`finish_series`, `author`, `genre`, `from_store`, …).
- `label`: Operator-visible label for this account or item.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Serialize`, `ToSchema`

### ShelfLayout

```rust
pub struct ShelfLayout {
    pub depth: usize,
    pub min_items: usize,
    pub first_screen: usize,
}
```

How deep shelves go and how much of each row must be fresh.

**Fields**

- `depth`: Most items a shelf keeps, best first.
- `min_items`: Fewest items a shelf needs to be shown; the wishlist and the two
  series shelves are shown with fewer.
- `first_screen`: Leading places of each row that no earlier row opens with. A row
  with fewer fresh titles than this keeps only those, and holds no
  repeats; at `depth` or more no title is ever on two shelves.

#### ShelfLayout::DISCOVER

```rust
pub const DISCOVER: Self = _
```

The Discover page's layout: [`SHELF_DEPTH`](#shelf_depth) deep, at least
[`MIN_ROW_ITEMS`](#min_row_items) to show, the first [`FIRST_SCREEN`](#first_screen) fresh.

#### ShelfLayout::partitioned

```rust
pub fn partitioned(per_shelf: usize) -> Self
```

A layout where every title lands on one shelf of at most `per_shelf`
items (clamped to 4..=48) and any non-empty shelf is shown.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### ShelfTaste

```rust
pub struct ShelfTaste {
    pub authors: HashMap<String, (String, f64)>,
    pub narrators: HashMap<String, (String, f64)>,
    pub categories: HashMap<String, (String, f64)>,
    pub seed_authors_by_title: HashMap<String, Vec<String>>,
    pub owned_sources: HashSet<String>,
    pub wish_titles: Vec<String>,
    pub linked_sources: HashSet<String>,
    pub heading_works: HashMap<String, Vec<String>>,
}
```

Taste context used to title and fill personalized shelves.

**Fields**

- `authors`: Lowercase author → (display name, weight).
- `narrators`: Lowercase narrator → (display name, weight).
- `categories`: Lowercase category/subject → (display name, weight).
- `seed_authors_by_title`: Seed title (lowercase) → authors on that seed (display).
- `owned_sources`: Storefronts represented in the owned library (`audible`, `libro`, …).
- `wish_titles`: Titles on the subject's own open wishlist, newest first, that name
  the "Because you wishlisted" shelves.
- `linked_sources`: Lowercase storefront ids the subject has an account with, compared
  at member price when a card is placed on a store shelf.
- `heading_works`: The library works behind each heading the taste can name, keyed by
  `heading_key`: at most `HEADING_WORKS_CAP` per heading, the
  heaviest first. A heading also named by something that is not a
  library work has no entry, and is never dropped for its works.

#### ShelfTaste::keep_shown_heading_works

```rust
pub fn keep_shown_heading_works(&mut self)
```

Keeps [`Self::heading_works`](#shelftaste) only for the headings a feed can
show: the authors, narrator, genres and wishes that would head a
shelf.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### ScoringContext

```rust
pub struct ScoringContext {
    pub profile_revision: Option<i64>,
    pub choices_revision: String,
    pub ranking_policy: u32,
    pub inputs: Option<TasteInputFence>,
    pub ranked_with: Option<String>,
    pub shown: Option<String>,
    pub candidates: Option<String>,
    pub queue: Option<String>,
    pub feeds: Option<String>,
    pub missing_vectors: Vec<String>,
}
```

What a stored feed was scored by: the three things besides the
candidates that decide a card's score, each versioned on its own.

A feed whose context differs from the subject's current one was scored
by an earlier taste, earlier choices or an earlier release's rules.

**Fields**

- `profile_revision`: Revision of the stored taste (and its profile) the feed was ranked
  by: `discover_tastes.revision`, which grows by one with each
  published taste. `None` when no stored taste was read.
- `choices_revision`: Digest of the person's axis choices the profile was weighed by:
  16 hex characters over each chosen axis and how much it counts, in
  axis id order. The same for everyone who chose nothing.
- `ranking_policy`: The ranking policy version the scores follow
  ([`crate::RANKING_POLICY_VERSION`](#ranking_policy_version)).
- `inputs`: The taste input revisions read before the ranking read anything
  else: the choices, the visibility rules and the evidence it ranked
  under are at least this new. `None` for a feed stored before feeds
  recorded it, which cannot be told current.
- `ranked_with`: Digest of the ranking options the feed was ranked with
  (`ranking_options_digest`). `None` for a feed stored before feeds
  recorded it, which is always ranked again.
- `shown`: A digest of what the candidate pool showed on the feed's cards
  when it was ranked: their catalog metadata and the prices still
  current then (`shown_digest`). `None` for a feed stored before
  feeds recorded it, which is then ranked again.
- `candidates`: A digest of every candidate the ranking read, as it read them
  (`candidates_digest`): authors, series, prices still current and
  all, for cards shown or not. `None` for a feed stored before feeds
  recorded it, which is then ranked again.
- `queue`: A digest of the wishlist queue the ranking read (`queue_digest`):
  its wished works with their store editions and prices. `None` for a
  feed stored before feeds recorded it, which is then ranked again.
- `feeds`: A digest of the store feed shelves the ranking read
  (`feed_shelves_digest`): each feed's heading and the ranks of the
  store editions it lists. A feed another patron's fetch refreshed
  with new ranks moves it. `None` for a feed stored before feeds
  recorded it, which is then ranked again.
- `missing_vectors`: Some of the texts that were ranked without a vector, so without
  similarity to the taste, by their hash (the key their vector is
  stored under), at most `MISSING_VECTOR_SAMPLE`. Empty when every
  text the ranking measured had one. A feed that names any is ranked
  again once their vectors can be had.

#### ScoringContext::of

```rust
pub fn of(profile_revision: Option<TasteRevision>, choices: &TasteChoices) -> Self
```

The context of a ranking by the taste at `profile_revision`, weighed
by `choices`, under this release's ranking policy.

An axis's name is not part of the digest, since it moves no score,
and neither is an axis left at its usual importance.

#### ScoringContext::lacking_vectors

```rust
pub fn lacking_vectors(self, missing: Vec<String>) -> Self
```

This context, of a ranking that measured the texts with hashes
`missing` without a vector; the first `MISSING_VECTOR_SAMPLE` in
hash order are kept.

#### ScoringContext::listing

```rust
pub fn listing(self, feeds: String) -> Self
```

This context, of a ranking that read the store feed shelves
`feeds` digests (`feed_shelves_digest`).

#### ScoringContext::queued

```rust
pub fn queued(self, queue: String) -> Self
```

This context, of a ranking that read the wishlist queue `queue`
digests (`queue_digest`).

#### ScoringContext::reading

```rust
pub fn reading(self, candidates: String) -> Self
```

This context, of a ranking that read the candidates `candidates`
digests (`candidates_digest`).

#### ScoringContext::showing

```rust
pub fn showing(self, shown: String) -> Self
```

This context, of a ranking whose cards the pool showed as `shown`
(`shown_digest`).

#### ScoringContext::ranked_with

```rust
pub fn ranked_with(self, opts: &RecommendOptions) -> Self
```

This context, of a ranking with `opts` (`ranking_options_digest`).

#### ScoringContext::read_at

```rust
pub fn read_at(self, inputs: TasteInputFence) -> Self
```

This context, of a ranking that read the taste input revisions as
`inputs` before it read anything else.

#### ScoringContext::guard

```rust
pub fn guard(&self) -> Option<FeedGuard>
```

The guard a feed with this context is stored under; `None` when
the context names no taste or no input revisions.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AxisBook

```rust
pub struct AxisBook {
    pub title: String,
    pub genres: Option<String>,
    pub series: Vec<String>,
    pub description: Option<String>,
    pub weight: f64,
}
```

What is known of a work when axes are named.

**Fields**

- `title`: Display title.
- `genres`: Genres, categories or subjects, as one line of labels.
- `series`: Names of the series the work belongs to.
- `description`: Synopsis; may contain HTML.
- `weight`: How much the work counts in the taste: a name is judged by the
  weight of the works that carry it, so a few light library books
  do not name an axis of wishes.

#### AxisBook::says_something

```rust
pub fn says_something(&self) -> bool
```

Whether anything is known of what the work is about: a genre, a
series or a description. A work with none is embedded from its
title and author alone.

#### AxisBook::of

```rust
pub fn of(work: &WorkRecord) -> Self
```

What naming reads of a library work that counts 1.

#### AxisBook::of_wished

```rust
pub fn of_wished(work: &WorkRecord, wish: Option<&WishText>, weight: f64) -> Self
```

What naming reads of a library work that counts `weight`, with
what an open wish for it knows wherever the work has none of its
own: a work only a wish names carries no genres or description.

Implements: `Clone`, `Debug`, `Default`

### AxisScale

```rust
pub struct AxisScale {
    pub centroid: Vec<f32>,
    pub near: f32,
    pub far: f32,
    pub strength: f32,
}
```

One axis as a book is measured against it.

A model's vectors all point roughly the same way, so a cosine of 0.8
says nothing by itself. An axis therefore carries its own scale: how
close its own works sit to where it points, and how close books that
do not fit it do. A book's fit is where it lands between the two.
The scale is measured once, when the taste's profile is built
(`taste_profile`), and stored with it.

**Fields**

- `centroid`: Where the axis points ([`axis_centroid`](#axis_centroid)).
- `near`: The cosine at which a book fits the axis in full: how close the
  axis's own works sit to it.
- `far`: The cosine at which a book does not fit the axis at all.
- `strength`: How much the axis counts in a ranking beside the taste's other
  axes, above 0 and at most 1: the square root of its works' mean
  weight over the heaviest axis's. An axis of books somebody wished
  for or finished pulls harder than one of books that are only in
  the library.

#### AxisScale::closeness

```rust
pub fn closeness(&self, vector: &[f32]) -> Option<f32>
```

The cosine of `vector` to where the axis points; `None` when it is
of another length.

#### AxisScale::fit

```rust
pub fn fit(&self, closeness: f32) -> f32
```

How well a book at cosine `closeness` to the axis fits it: 0 when it
is no closer than a book that does not fit, 1 when it is as close
as the axis's own.

#### AxisScale::position

```rust
pub fn position(&self, closeness: f32) -> f32
```

Where a book at cosine `closeness` sits on the axis's scale before
[`Self::fit`](#axisscalefit) clamps it: 0 where a fit starts, 1 as close as the
axis's own works, below 0 the further the book sits from the
axis than books that do not fit it, and above 1 closer than its
own. Drawn by the taste radar, so a book that fits one axis still
shows which of the others it leans towards; nothing is ranked by
it.

##### Returns

The position, or 0 when it is not a finite number.

Implements: `Clone`, `Debug`, `PartialEq`

### AxisSeed

```rust
pub struct AxisSeed {
    pub work_id: String,
    pub weight: f64,
    pub vector: Vec<f32>,
    pub age: usize,
    pub first_age: usize,
}
```

One seed work as it is grouped.

**Fields**

- `work_id`: The work.
- `weight`: How much the work counts in the taste.
- `vector`: The work's vector, any length above zero.
- `age`: How many seed works have a newer signal: 0 for the newest. New
  interests are looked for among the newest works
  ([`crate::taste_interests::interests`](#interests)); the merge step reads no
  age.
- `first_age`: How many seed works first showed up after this one (were first
  bought, wished for or listened to later): 0 for the work that
  arrived last. New interests are looked for among the works that
  arrived last, so listening to an old book again makes it count
  more ([`age`](#axisseed)) without making it new.

Implements: `Clone`, `Debug`

### GenreRung

```rust
pub struct GenreRung {
    pub label: String,
    pub key: String,
    pub above: Vec<String>,
}
```

One genre label a work carries, as a radar or a name reads it.

**Fields**

- `label`: The label as shown, in title case.
- `key`: The label in lower case: what two works' labels are compared by.
- `above`: The keys of the rungs above it in any of the work's ladders,
  broadest first, without those that say only that it is a book.

#### GenreRung::path

```rust
pub fn path(&self) -> String
```

Where the rung sits, as genres are matched: the rung above it, " >
", and its key ([`genre_paths`](#genre_paths)).

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### AxisCalibration

```rust
pub struct AxisCalibration {
    pub own_inside: f32,
    pub own_held_out: f32,
    pub own_expected: f32,
    pub own_lowest: f32,
    pub reference: Option<Spread>,
}
```

What an axis's scale was measured from.

**Fields**

- `own_inside`: Weighted mean cosine of the axis's works to where it points, each
  work included in that point. This is the scale's upper end: a
  book fits in full when it sits as close as the axis's own works.
  A small axis sets the bar high (with two works each is half of
  what it is measured against), so a few works do not make much of
  the catalog read as a full fit.
- `own_held_out`: Weighted mean cosine of the axis's works to where the axis points
  without that work.
- `own_expected`: How close a further book of the same kind can be expected to sit
  to the axis, from `own_held_out` and the number of works. An axis
  is kept only when this passes the cosine at which a book does not
  fit at all.
- `own_lowest`: The lowest held-out cosine among the axis's works.
- `reference`: How a background's books sit to the axis; `None` when the scale
  was measured from the taste's works alone, as every install's is.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### AxisDraft

```rust
pub struct AxisDraft<'a> {
    pub name: String,
    pub named_after: Option<String>,
    pub members: Vec<(ProfileMember, &'a [f32])>,
}
```

One group of seed works before it is an axis.

**Fields**

- `name`: What names the group.
- `named_after`: The work whose title `name` carries, when the group is named after
  one work ("Like *title*") and not after what its works share.
- `members`: Its works with their vectors, in any order.

Implements: `Clone`, `Debug`

### AxisFit

```rust
pub struct AxisFit {
    pub closeness: f32,
    pub fit: f32,
}
```

A book placed on one axis.

**Fields**

- `closeness`: The cosine of the book to where the axis points.
- `fit`: Where that lands on the axis's scale: 0 is no closer than books
  that do not fit, 1 as close as the axis's own. Little demonstrated
  similarity, not dislike, when low.

Implements: `Clone`, `Copy`, `Debug`, `PartialEq`

### BookFit

```rust
pub struct BookFit {
    pub axes: Vec<AxisFit>,
    pub aggregate: f32,
    pub ranked_by: Option<usize>,
}
```

A book's semantic fit to a profile.

**Fields**

- `axes`: The book on each axis, in the profile's order.
- `aggregate`: The fit to the taste as a whole: the largest of each axis's fit
  times its pull (as [`crate::taste_axes::taste_fit`](#taste_fit) takes the best). What a ranking
  adds for similarity. From 0 to 1 for a profile as stored; up to
  [`IMPORTANCE_MOST`](#importance_most) where a person asked an axis to count for more.
- `ranked_by`: The position of the axis `aggregate` comes from: the one whose fit
  times pull is largest, the first of equals; `None` when the book
  fits no axis.

#### BookFit::best_axis

```rust
pub fn best_axis(&self) -> Option<usize>
```

The position of the axis the book ranks by: the one its score
comes from ([`Self::ranked_by`](#bookfit)), which a shelf shares its row by
and an explanation names. With axes of different pull this is not
always the axis of the largest raw fit ([`Self::closest_axis`](#bookfitclosest_axis)).

#### BookFit::closest_axis

```rust
pub fn closest_axis(&self) -> Option<usize>
```

The position of the axis the book fits best before any pull, when
it fits one at all; the first of equals.

#### BookFit::nearest

```rust
pub fn nearest(&self) -> Option<f32>
```

The cosine to the axis the book fits best (by fit, then by
cosine); `None` for a profile without axes.

Implements: `Clone`, `Debug`, `PartialEq`

### ProfileAxis

```rust
pub struct ProfileAxis {
    pub id: String,
    pub name: String,
    pub named_after: Option<String>,
    pub members: Vec<ProfileMember>,
    pub centroid: Vec<f32>,
    pub mass: f64,
    pub near: f32,
    pub far: f32,
    pub strength: f32,
    pub calibration: AxisCalibration,
    pub importance: f32,
    pub new: bool,
}
```

One axis of a profile.

**Fields**

- `id`: What identifies the axis within its profile and, while the work at
  its middle stays, across revisions: `ax_` and ten hex digits.
- `name`: What the axis's works have in common, for display.
- `named_after`: The work whose title `name` carries, when the axis is named after
  one work and not after what its works share. A reader who may not
  see that work is not shown the name.
- `members`: The works on the axis, heaviest first. Never cut: the profile is
  stored whole.
- `centroid`: Where the axis points: the weighted mean of its works' unit
  vectors when the profile was built. Not unit length.
- `mass`: The summed weight of the works behind `centroid`.
- `near`: The cosine at which a book fits the axis in full
  ([`AxisCalibration::own_inside`](#axiscalibration)).
- `far`: The cosine at which a book does not fit the axis at all: the upper
  end of where the works of the taste's other interests sit, at most
  a fixed band below `near`.
- `strength`: How strong the evidence for the axis is beside the profile's other
  axes, above 0 and at most 1: the square root of its works' mean
  weight over that of the heaviest axis. A ranking reads it through
  [`ProfileAxis::pull`](#profileaxispull).
- `calibration`: What `near` and `far` were measured from.
- `importance`: How much the person asked this axis to count, from
  [`IMPORTANCE_LEAST`](#importance_least) to [`IMPORTANCE_MOST`](#importance_most); 1 unless a reader set
  it ([`SemanticProfile::weighing`](#semanticprofileweighing)). It is this axis's alone: what
  is set for another axis does not change it. Never stored: it is
  the person's choice, not part of the derived profile or of its
  revision.
- `new`: Whether the axis is a new interest: every one of its works is
  among the taste's newest `NEW_SIGNALS` (20) signals, in a taste with
  at least as many works again older than those, and fewer than half
  of its works were already in the profile built before, outside its
  new interests ([`SemanticProfile::continuing`](#semanticprofilecontinuing)). A work is among the
  newest signals when fewer than `NEW_SIGNALS` other works are at
  least as new, so a day many books were bought at once (an account
  linked) counts as old, not new. A taste with fewer dated works than
  that has none, and so does a profile built with none before it.
  My Taste marks it "new" until enough newer signals arrive. Left out
  of the stored text when false, so a profile without new interests
  reads and digests as before.

#### ProfileAxis::scale

```rust
pub fn scale(&self) -> AxisScale
```

The axis as a book is measured against it.

#### ProfileAxis::pull

```rust
pub fn pull(&self) -> f32
```

What a ranking multiplies a book's fit on this axis by: half, and
half of the axis's strength, so from above 0.5 to 1, times what the
person asked of the axis.

The strength alone let an axis of a few heavy works (wishes) take
a whole shelf from an axis of many light ones (books only held in
the library); without it a wish counted no more than a held book.
What the person asked of the axis ([`Self::importance`](#profileaxis)) multiplies
that.
Half of each ranked best of the rules measured
(`docs/internals/taste-evaluation.md`).

#### ProfileAxis::learned_pull

```rust
pub fn learned_pull(&self) -> f32
```

The pull the evidence alone gives the axis, from above 0.5 to 1:
[`Self::pull`](#profileaxispull) before the person's importance.

#### ProfileAxis::row_interest

```rust
pub fn row_interest(&self, at: usize) -> RowInterest
```

The axis, the `at`th of its profile, as a row of books is shared by
(`varied_order`).

#### ProfileAxis::support

```rust
pub fn support(&self) -> usize
```

How many works stand behind the axis.

#### ProfileAxis::confidence

```rust
pub fn confidence(&self) -> f32
```

How far the axis can be trusted as a lasting interest, from 0 to
below 1: `n / (n + 2)` for `n` works counted by their weights (a
work much lighter than the rest counts as less than one). Two
equal works give 0.5 and eight give 0.8.

It is told to the reader and not used to rank: lowering the fit of
axes with few works was measured and ranked no better.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### ProfileGroup

```rust
pub struct ProfileGroup {
    pub id: String,
    pub name: String,
    pub named_after: Option<String>,
    pub axes: Vec<usize>,
}
```

A broad group of a profile's axes: what the taste radar draws as one
spoke.

**Fields**

- `id`: What identifies the group while its heaviest axis keeps its id:
  `gr_` and ten hex digits, made from that axis's id. A group of one
  axis has the axis's id ([`SemanticProfile::broad_groups`](#semanticprofilebroad_groups)).
- `name`: What the group's works have in common, for display.
- `named_after`: The work whose title `name` carries, when the group is named after
  one work ([`ProfileAxis::named_after`](#profileaxis)).
- `axes`: The group's axes, as positions in [`SemanticProfile::axes`](#semanticprofile),
  heaviest first; never empty.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ProfileMember

```rust
pub struct ProfileMember {
    pub work_id: String,
    pub weight: f64,
    pub evidence: Vec<Evidence>,
    pub also: Vec<usize>,
    pub built_with: Option<String>,
}
```

One work on a profile.

**Fields**

- `work_id`: The work.
- `weight`: How much it counts toward where its axis points.
- `evidence`: What it is evidence of.
- `also`: The positions, in the profile's axes, of other axes the work also
  fits (a fit of 0.4 or more): a work between two interests is on
  the axis it is nearest and is told as near the other. It counts
  toward where its own axis points only.
- `built_with`: The stamp ([`vector_stamp`](#vector_stamp)) of the vector the work had when the
  profile was built: the one that is part of where its axis points.
  `None` in a profile stored before members recorded it.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### ProfileSeed

```rust
pub struct ProfileSeed {
    pub weight: f64,
    pub evidence: Vec<Evidence>,
    pub age: usize,
    pub first_age: usize,
}
```

One seed work of a taste as a profile is built from it.

**Fields**

- `weight`: How much the work counts in the taste.
- `evidence`: What it is evidence of, each kind once, in [`Evidence`](#evidence)'s order.
- `age`: How many seed works have a newer signal: 0 for the work bought,
  listened to or wished for last. Works with no date share the
  oldest place. The profile weighs a work by
  `taste_interests::recency` of this beside `weight`.
- `first_age`: How many seed works first showed up after this one: their oldest
  purchase, listen or wish is newer than this work's. Works with no
  date share the oldest place. New interests and the new mark read
  this, so a book listened to again counts more without being new.

Implements: `Clone`, `Debug`, `Default`, `PartialEq`

### ProfileSpace

```rust
pub struct ProfileSpace {
    pub model: String,
    pub revision: String,
    pub packs: String,
    pub text_format: u32,
}
```

Everything that decides what a vector means: two vectors are compared
only when all of it is the same.

**Fields**

- `model`: What made the vectors (`VectorSpace::model`).
- `revision`: The model's digest of its weights, tokenizer and language packs.
- `packs`: The languages the model was loaded for; recorded, and covered by
  `revision`.
- `text_format`: How a book's text is written and its vector made from the model's
  answers ([`EMBED_TEXT_FORMAT`](#embed_text_format)).

#### ProfileSpace::of

```rust
pub fn of(space: &VectorSpace) -> Self
```

The identity of `space` as this release embeds into it.

#### ProfileSpace::is

```rust
pub fn is(&self, space: &VectorSpace) -> bool
```

Whether vectors this release reads from `space` are comparable
with the profile's.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### Reference

```rust
pub struct Reference {
    pub id: String,
    pub vectors: Vec<Vec<f32>>,
}
```

A background of books to measure a taste's axes against, in one
space: an axis then ends where nine tenths of them are left behind.

No install builds one. The evaluation harness does, to compare scales
measured from the seed works alone with scales measured against a
corpus of invented books or against real ones
(`docs/internals/taste-evaluation.md`).

**Fields**

- `id`: What names the background.
- `vectors`: One vector for each of its books.

Implements: `Clone`, `Debug`, `PartialEq`

### RowInterest

```rust
pub struct RowInterest {
    pub axis: usize,
    pub weight: f64,
    pub pull: f32,
}
```

The interest a ranked book stands for in a row (`varied_order`).

**Fields**

- `axis`: The position of the interest in its profile's axes.
- `weight`: How much of the taste the interest is: the summed weight of its
  works, which the radar draws its size by, times what the person
  asked of it. Only its size beside the other interests' matters.
- `pull`: What the book's score was multiplied by for the interest
  ([`ProfileAxis::pull`](#profileaxispull)).

Implements: `Clone`, `Copy`, `Debug`, `PartialEq`

### SeedCoverage

```rust
pub struct SeedCoverage {
    pub wanted: usize,
    pub with_vector: usize,
}
```

How many of a taste's seed works a profile could use.

**Fields**

- `wanted`: Seed works the taste offered, at most [`MAX_PROFILE_SEEDS`](#max_profile_seeds).
- `with_vector`: Those with a vector in the profile's space.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SemanticProfile

```rust
pub struct SemanticProfile {
    pub revision: String,
    pub space: ProfileSpace,
    pub calibration_version: u32,
    pub grouping: u32,
    pub reference: Option<String>,
    pub axes: Vec<ProfileAxis>,
    pub groups: Vec<ProfileGroup>,
    pub unplaced: Vec<ProfileMember>,
    pub seeds: SeedCoverage,
    /* private fields */
}
```

A subject's taste profile in one embedding space.

**Fields**

- `revision`: What names this profile: a digest of everything below. The same
  seeds, vectors and release give the same revision on any
  database.
- `space`: The space its vectors and scales belong to.
- `calibration_version`: [`CALIBRATION_VERSION`](#calibration_version) when written.
- `grouping`: The grouping version (`PROFILE_GROUPING`) when written; 0 for a
  profile written before profiles carried it.
- `reference`: The background the axes were measured against
  ([`Reference::id`](#reference)); `None` when the scales come from the taste's
  own works alone, as every install's do.
- `axes`: The axes, the one with the most weight first; empty when fewer
  than two seed works sit together. They are the taste's fine
  interests: what a ranking, search and My Taste read.
- `groups`: The broad groups the axes are joined into, the one with the most
  weight first: what the taste radar draws. Empty when the profile
  has no more axes than a radar draws; each axis is then a group of
  its own ([`SemanticProfile::broad_groups`](#semanticprofilebroad_groups)).
- `unplaced`: Seed works with a vector that are on no axis: nothing is known of
  what they are about, they sat alone, or the works they were
  grouped with do not sit closer to each other than unrelated books
  do. They are evidence of no leaning yet and score nothing.
- `seeds`: How many seed works had a vector.

#### SemanticProfile::assemble

```rust
pub fn assemble(
    space: &VectorSpace,
    drafts: Vec<AxisDraft<'_>>,
    unplaced: Vec<ProfileMember>,
    reference: Option<&Reference>,
    seeds: SeedCoverage,
) -> Self
```

A profile of `drafts` in `space`.

Each draft becomes an axis with its scale. Without a `reference`,
as on every install, every draft is kept and its scale ends at the
higher of two points: the upper end of where the works of the
taste's other interests sit, and `SEED_AXIS_BAND` (0.20) below
halfway between its own works and where a further book of its kind
is expected. A sibling interest, one whose centre sits as close to
the axis as a further book of its kind is expected to, does not
count among the other interests (`ScaleFloor::NotSiblings`): two
interests split out of one kind of book must not make each other's
books read as unrelated. With one, an axis
whose own works, held out, sit no closer to it than the books of
the background that do not fit is no axis, and its works go to the
unplaced works.

##### Arguments

* `space` - The space the vectors belong to.
* `drafts` - The groups, the one with the most weight first.
* `unplaced` - Seed works with a vector that are in no group.
* `reference` - A background to measure against; `None` on an install.
* `seeds` - How many seed works had a vector.

#### SemanticProfile::broad_groups

```rust
pub fn broad_groups(&self) -> Vec<ProfileGroup>
```

The broad groups a radar draws: [`Self::groups`](#semanticprofile), or each axis a
group of its own (with the axis's id and name) when the profile
has no more axes than a radar draws.

#### SemanticProfile::axis_shares

```rust
pub fn axis_shares(&self) -> Vec<f32>
```

How much of the taste each axis carries, in the order of
[`Self::axes`](#semanticprofile), 0 to 1: the square root of its weight (the sum of
its works' weights, [`ProfileAxis::mass`](#profileaxis)) over the heaviest
axis's, so 1 for the heaviest. Unlike [`ProfileAxis::strength`](#profileaxis),
which is how much each of its works weighs on average, it grows
with the axis's works: nine wished books do not outweigh two
hundred on the shelves.

#### SemanticProfile::group_shares

```rust
pub fn group_shares(&self, groups: &[ProfileGroup]) -> Vec<f32>
```

[`Self::axis_shares`](#semanticprofileaxis_shares) for broad groups: each group's weight is the
sum of its axes', over the heaviest group's.

##### Arguments

* `groups` - The groups, as [`Self::broad_groups`](#semanticprofilebroad_groups) gives them.

##### Returns

One share per group, in the order of `groups`.

#### SemanticProfile::empty

```rust
pub fn empty(space: &VectorSpace, seeds: SeedCoverage) -> Self
```

A profile without axes in `space`: what a taste with too few works
stores, so a reader can tell "no axes here" from "not built yet".

#### SemanticProfile::weighing

```rust
pub fn weighing(self, factor: impl Fn(&str) -> f32) -> Self
```

The profile with each axis counting as the person asked.

`factor` gives what the person chose for an axis id (1 when they
chose nothing). Each axis takes its own factor, kept within
[`IMPORTANCE_LEAST`](#importance_least) and [`IMPORTANCE_MOST`]: a choice for one axis
changes that axis alone, and a person with one axis can still make
it count for more or less beside the other things a ranking
weighs. A ranking's score for similarity can then pass 1. The
revision stays: the stored profile is the same one, and the
person's choices have their own revision.

##### Arguments

* `factor` - An axis id's factor; a value that is not above 0
  counts as 1.

#### SemanticProfile::weighing_choices

```rust
pub fn weighing_choices(self, choices: &TasteChoices) -> Self
```

The profile with each axis counting as `choices` say
([`Self::weighing`](#semanticprofileweighing) with each choice's
`bookclerk_library::TasteImportance::factor`): what every
personalized ranking reads, on shelves and in search alike.

#### SemanticProfile::continuing

```rust
pub fn continuing(self, previous: &Self) -> Self
```

Gives each axis the id of the axis of `previous` it continues, and
unmarks as new an axis at least half of whose works `previous`
already had outside its new axes, so
what a person set for an axis (a name, how much it counts) and
what a reader remembers of it stay with it when the profile is
built again.

An axis continues an earlier axis made of mostly the same works,
counted once each whatever they weigh, or one it grew out of or
shrank from while pointing the same way (`same_interest`). Of all
the ways to pair the axes, the one whose pairs are most alike in
all is taken, and an earlier id is given once. An axis that
continues none is new: it takes the id of its middle work, changed
when a carried id took it. An id is only born from a work; from
then on it is carried, so it stays when the middle work changes or
leaves. An axis that goes away and comes back with the same middle
work has its old id again; the choices for it were kept. The
revision follows.

#### SemanticProfile::has_background

```rust
pub fn has_background(&self) -> bool
```

Whether the axes were measured against a background of books, as
only the evaluation harness does.

#### SemanticProfile::is_settled

```rust
pub fn is_settled(&self) -> bool
```

Whether at least half of the taste's seed works had a vector when
the profile was built. One built while the library was still
being embedded is built again.

#### SemanticProfile::is_current_grouping

```rust
pub fn is_current_grouping(&self) -> bool
```

Whether this release groups works as the profile was grouped. One
grouped another way still serves a ranking, but is built again.

#### SemanticProfile::serves

```rust
pub fn serves(&self, space: &VectorSpace) -> bool
```

Whether this release can measure vectors of `space` against the
profile.

#### SemanticProfile::encode

```rust
pub fn encode(&self) -> Result<String>
```

The profile as JSON. Never cut: it is stored whole or not at all.

##### Errors

Returns the encoder's error.

#### SemanticProfile::decode

```rust
pub fn decode(json: &str) -> Option<Self>
```

Reads a stored profile; `None` when it is not this release's
format, or its revision is not the digest of its content (a
profile cut or changed after it was written).

The digest is checked on the stored text, not on the profile read
from it: a number read from JSON and written again is not always
the same digits (`227.42857142857162` comes back as
`227.4285714285716`), so a digest of the re-encoded profile would
refuse a profile nobody changed.

#### SemanticProfile::fit

```rust
pub fn fit(&self, space: &VectorSpace, vector: &[f32]) -> Result<BookFit, FitUnavailable>
```

The fit of a book that is not one of the taste's own works.

##### Arguments

* `space` - The space `vector` belongs to.
* `vector` - The book's vector.

##### Errors

Returns [`FitUnavailable`](#fitunavailable) when the vector cannot be compared with
the profile's. That is never a fit of 0.

#### SemanticProfile::fit_known

```rust
pub fn fit_known(
    &self,
    space: &VectorSpace,
    vector: &[f32],
    work_id: &str,
) -> Result<BookFit, FitUnavailable>
```

The fit of a library work, which may be one of the taste's own.

A work on an axis is part of where that axis points, so it would
sit closer to it than any other book could. It is measured
against the axis without itself instead: the fit says how well
the work goes with the person's other works on that axis.

The work is found by its work id, the library's identity for it
whatever edition or store listing it is reached through: a caller
that knows the work passes its id and the work's own vector, never
one made from a listing's text, so one work has one fit. Its share
is taken out only when `vector` is the one the profile was built
with ([`ProfileMember::built_with`](#profilemember)): what is in the axis is that
vector, and taking another one out would move the axis somewhere
no work put it.

A work on an axis that was embedded again since the build has no
fit until the profile is built again
([`FitUnavailable::KnownWorkChanged`](#fitunavailable)). Measured as any other
book, it would be compared with an axis its own earlier vector is
still part of, which reads as a closer fit than it has. Its
changed vector moves the catalog's input revision, so the next
build takes it in; the caller shows the taste as being rebuilt
and asks for that build. A work the profile left unplaced is on no
axis and is measured as any book.

##### Errors

Returns [`FitUnavailable`](#fitunavailable) when the vector cannot be compared with
the profile's, or the work's vector is not the one its axis was
built with.

#### SemanticProfile::fit_known_stamped

```rust
pub fn fit_known_stamped(
    &self,
    space: &VectorSpace,
    vector: &[f32],
    work_id: &str,
    stamp: &str,
) -> Result<BookFit, FitUnavailable>
```

[`Self::fit_known`](#semanticprofilefit_known) for a caller that holds the work's vector in
another form than it is stored in (scaled to unit length, say):
`stamp` is the [`vector_stamp`](#vector_stamp) of the vector as stored, which is
what a member's [`ProfileMember::built_with`](#profilemember) is compared with.
Scaling a vector does not change its fit.

##### Errors

As [`Self::fit_known`](#semanticprofilefit_known).

#### SemanticProfile::fit_known_by_listing

```rust
pub fn fit_known_by_listing(
    &self,
    space: &VectorSpace,
    listing: &[f32],
    work_id: &str,
    built: &[f32],
    stamp: &str,
) -> Result<BookFit, FitUnavailable>
```

The fit of a library work the library knows by little more than
its title, read from a store listing's text instead: `listing` is
what is measured, while the work is found in the profile by its id
and its own vector (`built`, stored with `stamp`), as
[`Self::fit_known_stamped`](#semanticprofilefit_known_stamped) finds it.

The share a member has of its axis is that of `built`, so `built`
is what is taken out of the axis before `listing` is measured
against the rest: taking `listing` out would move the axis where
no work put it.

##### Errors

As [`Self::fit_known`]: a work on an axis whose vector was
embedded again since the build has no fit until the profile is
built again.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### Spread

```rust
pub struct Spread {
    pub count: usize,
    pub p50: f32,
    pub p75: f32,
    pub p90: f32,
    pub max: f32,
}
```

How a set of cosines to one axis is spread.

**Fields**

- `count`: How many cosines were measured.
- `p50`: Their median.
- `p75`: The cosine three quarters of them stay under.
- `p90`: The cosine nine tenths of them stay under.
- `max`: The highest of them.

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### StoredProfile

```rust
pub struct StoredProfile {
    pub computed_at: DateTime<Utc>,
    pub profile: Option<SemanticProfile>,
    pub seeded: bool,
}
```

One subject's stored taste profile.

**Fields**

- `computed_at`: When the taste was stored.
- `profile`: The profile; `None` when the taste was stored without one (no
  model served) or it does not read whole in this release's format:
  it is then being built, not empty.
- `seeded`: Whether the stored taste names any seed work. A taste without one
  (an empty library, a person with no books and no wishes) has
  nothing a profile could be built from: it is empty, not being
  built, whatever [`Self::profile`](#storedprofile) says.

Implements: `Clone`, `Debug`, `PartialEq`

### FillStoreLookups

```rust
pub struct FillStoreLookups {
    pub plugin_key: String,
    pub by_product_id: bool,
    pub by_isbn: bool,
}
```

What a store declared about catalog-detail lookups, as a title-meta fill
plan reads it.

**Fields**

- `plugin_key`: The store's plugin key; two lookups for the same key and id are one.
- `by_product_id`: The store declared `detailByProductId`.
- `by_isbn`: The store declared `detailByIsbn`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### FoundCoverPlan

```rust
pub struct FoundCoverPlan {
    pub cover_url: String,
    pub products: Vec<(String, String)>,
}
```

A cover a title-meta answer found, and the stored store products it may
be kept on ([`plan_found_cover`](#plan_found_cover)).

**Fields**

- `cover_url`: The found cover's URL, trimmed; always `https://`.
- `products`: The `(plugin key, product id)` pairs the cover describes: those
  whose product id is an id of the record the cover came from.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### TitleMeta

```rust
pub struct TitleMeta {
    pub asin: Option<String>,
    pub title: Option<String>,
    pub subtitle: Option<String>,
    pub authors: Option<String>,
    pub narrators: Option<String>,
    pub series: Option<String>,
    pub series_index: Option<String>,
    pub isbn: Option<String>,
    pub cover_url: Option<String>,
    pub cover_path: Option<String>,
    pub description: Option<String>,
    pub publisher: Option<String>,
    pub length_minutes: Option<i64>,
    pub published_at: Option<String>,
    pub categories: Option<String>,
    pub language: Option<String>,
    pub is_abridged: Option<bool>,
    pub genre_concepts: Vec<GenreConcept>,
    pub cover_source_ids: Option<Vec<String>>,
    pub rating_overall: Option<f64>,
    pub rating_performance: Option<f64>,
    pub rating_story: Option<f64>,
    pub rating_count: Option<i64>,
    pub review_count: Option<i64>,
    pub reviews: Vec<TitleReview>,
}
```

Bibliographic fields suitable for an Audible-style detail panel.

**Fields**

- `asin`: Audible / Amazon ASIN when this edition is sold on Audible.
- `title`: Display title as shown on the storefront or library card.
- `subtitle`: Optional subtitle when the catalog distinguishes it from the title.
- `authors`: Comma-separated author names when the storefront provides them.
- `narrators`: Comma-separated narrator names when known.
- `series`: Series name when the title belongs to a named series.
- `series_index`: Position within the series (e.g. `1`, `1.5`) when known.
- `isbn`: Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `cover_url`: HTTPS URL for cover art when the catalog exposes one.
- `cover_path`: Same-origin path of this cover's processed images, set by the daemon
  when `cover_url` is an `https` URL. Append `/128`
  (thumbnail), `/360` (card) or `/full`, so a client can show covers
  without loading `cover_url` from another site.
- `description`: Publisher or storefront synopsis; may be truncated for embeddings.
- `publisher`: Publisher imprint as reported by the catalog.
- `length_minutes`: Audiobook runtime in whole minutes when known.
- `published_at`: Publication date string from the catalog (ISO or storefront format).
- `categories`: Genre / subject tags as a single delimited string when known.
- `language`: BCP-47 / storefront language code (`en`, `de`, …) when known.
- `is_abridged`: `Some(true)` abridged / `Some(false)` unabridged when the storefront said so.
- `genre_concepts`: The genre vocabulary concepts [`Self::categories`](#titlemeta) resolve to, most
  specific only, as a library work's details list them, so a dialog
  shows the same normalized genres for a store record as for a work.
- `cover_source_ids`: The ASIN and ISBN of the record that supplied [`Self::cover_url`](#titlemeta),
  once records were merged: another record may have filled the
  answer's own ids, and the cover still belongs to the record it came
  from. `None` when the answer is one record ([`Self::cover_ids`](#titlemetacover_ids)).
  Never sent.
- `rating_overall`: Audible community overall rating (0–5).
- `rating_performance`: Narration / performance sub-score when the storefront splits ratings.
- `rating_story`: Story / content sub-score when the storefront splits ratings.
- `rating_count`: Count of star ratings (Audible `num_ratings`).
- `review_count`: Count of written reviews (Audible `num_reviews`).
- `reviews`: Deprecated: reviews load via `/api/discover/title-reviews`. Kept empty
  for older clients; prefer the paginated reviews endpoint.

#### TitleMeta::cover_ids

```rust
pub fn cover_ids(&self) -> Vec<&str>
```

The ids that name the book [`Self::cover_url`](#titlemeta) shows: the record it
came from once records were merged, else the answer's own ASIN and
ISBN.

##### Returns

The ids, trimmed, never empty strings.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Serialize`, `ToSchema`

### TitleMetaAnswer

```rust
pub struct TitleMetaAnswer {
    pub meta: Option<TitleMeta>,
    pub settlement: Settlement,
}
```

A title-meta answer and whether it is final.

**Fields**

- `meta`: The metadata, or `None` when nothing matched.
- `settlement`: Whether asking again could find more (see [`Settlement`](#settlement)).

Implements: `Clone`, `Debug`

### TitleMetaQuery

```rust
pub struct TitleMetaQuery {
    pub title: String,
    pub authors: Option<String>,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub narrators: Option<String>,
    pub length_minutes: Option<i64>,
    pub region: String,
    pub store_editions: Vec<StoreEdition>,
}
```

Query for public title metadata (Audnexus / Audible catalog).

**Fields**

- `title`: Display title as shown on the storefront or library card.
- `authors`: Comma-separated author names when the storefront provides them.
- `asin`: Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn`: Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `narrators`: Comma-separated narrator names when known.
- `length_minutes`: Audiobook runtime in whole minutes when known.
- `region`: Marketplace / region code (`us`, `uk`, …) for catalog lookups.
- `store_editions`: Store editions that listed this title (the search hit's or card's
  `store_editions`), at most 16. A sparse record is filled from each of
  these stores that declared `detailByProductId`, by the product id it
  gave the title, before the stores that declared `detailByIsbn` are
  asked by ISBN.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Serialize`, `ToSchema`

### TitleReview

```rust
pub struct TitleReview {
    pub id: Option<String>,
    pub title: Option<String>,
    pub body: String,
    pub author_name: Option<String>,
    pub overall_rating: Option<i64>,
    pub performance_rating: Option<i64>,
    pub story_rating: Option<i64>,
    pub submitted_at: Option<String>,
}
```

One Audible customer review for the title detail panel.

**Fields**

- `id`: Stable identifier for this item.
- `title`: Display title as shown on the storefront or library card.
- `body`: Full review text from the storefront.
- `author_name`: Display name of the review author on the storefront.
- `overall_rating`: Overall star rating for this review when present.
- `performance_rating`: Narration sub-rating for this review when present.
- `story_rating`: Story sub-rating for this review when present.
- `submitted_at`: When the review was submitted (storefront timestamp string).

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `From<CatalogReview>`, `Serialize`, `ToSchema`

### TitleReviewsPage

```rust
pub struct TitleReviewsPage {
    pub asin: String,
    pub page: u32,
    pub page_size: u32,
    pub has_more: bool,
    pub sort_by: String,
    pub reviews: Vec<TitleReview>,
}
```

One page of title reviews for infinite scroll.

**Fields**

- `asin`: Audible / Amazon ASIN when this edition is sold on Audible.
- `page`: 1-based page index for this reviews / list request.
- `page_size`: Maximum number of items returned in this page.
- `has_more`: When true, another page is available by incrementing [`Self::page`](#titlereviewspage).
- `sort_by`: Remote sort key for reviews (`MostHelpful` or `MostRecent`, as applied).
- `reviews`: Review rows on this page.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Serialize`, `ToSchema`

### TitleReviewsQuery

```rust
pub struct TitleReviewsQuery {
    pub asin: String,
    pub region: String,
    pub page: u32,
    pub page_size: u32,
    pub sort_by: String,
}
```

Query for a page of Audible customer reviews.

**Fields**

- `asin`: Audible / Amazon ASIN when this edition is sold on Audible.
- `region`: Marketplace / region code (`us`, `uk`, …) for catalog lookups.
- `page`: 1-based page index.
- `page_size`: Page size (clamped server-side to 1..=20).
- `sort_by`: `MostHelpful` (default) or `MostRecent`.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Serialize`, `ToSchema`

### SourceRating

```rust
pub struct SourceRating {
    pub source: String,
    pub name: Option<String>,
    pub overall: f64,
    pub performance: Option<f64>,
    pub story: Option<f64>,
    pub rating_count: i64,
    pub review_count: Option<i64>,
}
```

How one store or book site rates a title.

**Fields**

- `source`: The storefront or metadata provider: its plugin id, which also names
  its icon (`/api/stores/{id}/icon`).
- `name`: The plugin's display name, when it is deployed here.
- `overall`: Mean overall rating, above 0 and at most 5.
- `performance`: Mean narration rating, when the source splits its ratings.
- `story`: Mean story rating, when the source splits its ratings.
- `rating_count`: How many people rated it; at least 1.
- `review_count`: How many wrote a review, when the source says.

Implements: `Clone`, `ComposeSchema`, `Debug`, `PartialEq`, `Serialize`, `ToSchema`

### TitleRatings

```rust
pub struct TitleRatings {
    pub sources: Vec<SourceRating>,
}
```

The ratings of one title, one per source, the most rated first.

**Fields**

- `sources`: Each source that rates the title and says how many people did.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Default`, `PartialEq`, `Serialize`, `ToSchema`

### PooledEdition

```rust
pub struct PooledEdition {
    pub source: String,
    pub product_id: String,
    pub listing_id: String,
    pub work: Option<WishWork>,
}
```

One store edition a wish names, as placed in the shared pool.

**Fields**

- `source`: Storefront plugin id the wish named (`libro`), lower-cased.
- `product_id`: The store's product id the wish named.
- `listing_id`: The `store_listings` row the store's answer resolved to.
- `work`: The work and edition that listing resolved to, when it has a work.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### FillEnd

```rust
pub enum FillEnd {
    Listed(StoreEntityProfile),
    RateLimited,
    OutOfCalls,
    Interrupted(StoreEntityProfile),
    Unsupported,
    Retired,
    Failed(String),
}
```

How one target's listing ended.

**Variants**

- `Listed`: The store listed it (its last page, or [`MAX_FILL_PAGES`](#max_fill_pages)); the
  profile is what its first page said.
- `RateLimited`: The store asked to slow down; the target stays due.
- `OutOfCalls`: The call budget ran out before the first page; the target stays due.
- `Interrupted`: The call budget ran out before the last page: the pages listed are
  pooled, the profile is what the first page said, and the target
  stays due to be listed whole.
- `Unsupported`: The store does not list this kind; nothing was asked.
- `Retired`: A related target whose listing the pool no longer holds, or that no
  one holds or wishes for any more: nothing was asked, and the target
  leaves the queue so a later holding or wish queues it again, due at
  once.
- `Failed`: The store (other than a rate limit) or the pool write failed; the
  message says which, pages pooled before it stay pooled, and the
  target stays due.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### EditionMatchScope

```rust
pub enum EditionMatchScope<'a> {
    Library,
    Editions(&'a [String]),
}
```

The editions a match covers.

**Variants**

- `Library`: Every held edition of the library.
- `Editions`: The held ones among these (`editions.id`), in id order.

Implements: `Clone`, `Copy`, `Debug`

### DiscoverError

```rust
pub enum DiscoverError {
    Library(LibraryError),
    Enrich(EnrichError),
    Http(Error),
    Embed(String),
    Message(String),
}
```

Errors from embeddings, catalog fan-out, and recommendation pipelines.

**Variants**

- `Library`: Error propagated from [`bookclerk_library`](../bookclerk_library/README.md).
- `Enrich`: Error propagated from [`bookclerk_enrich`](../bookclerk_enrich/README.md).
- `Http`: Outbound HTTP failure talking to a storefront or Open Library.
- `Embed`: Embedding model load / inference failure.
- `Message`: Operator-facing error text with no structured code.

#### DiscoverError::message

```rust
pub fn message(msg: impl Into<String>) -> Self
```

Builds a [`DiscoverError::Message`](#discovererror) from operator-facing text.

##### Arguments

* `msg` - Human-readable error detail (no secrets).

##### Returns

A [`DiscoverError::Message`](#discovererror) variant.

Implements: `Debug`, `Display`, `Error`, `From<EnrichError>`, `From<Error>`, `From<LibraryError>`

### GenreFacet

```rust
pub enum GenreFacet {
    Genre,
    Audience,
    Form,
    Theme,
}
```

A facet of the genre vocabulary.

**Variants**

- `Genre`: What kind of story or subject the book is (the browsable tree).
- `Audience`: Who the book is written for.
- `Form`: How the book is made (short stories, dramatized, graphic novel).
- `Theme`: Tropes, settings and representation.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `From<Facet>`, `PartialEq`, `Serialize`, `ToSchema`

### LibraryCopy

```rust
pub enum LibraryCopy {
    ThisEdition,
    OtherEdition,
}
```

How the library holds a catalog search hit.

**Variants**

- `ThisEdition`: The library holds this edition: one of the hit's ASIN, ISBN or
  store products belongs to a held edition.
- `OtherEdition`: The library holds another edition of the hit's book (another
  recording, or this recording from another store), but none with the
  hit's identifiers.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### FeedStanding

```rust
pub enum FeedStanding {
    Current,
    Outdated,
    Withheld,
}
```

How a stored feed stands against what it would be ranked by now.

**Variants**

- `Current`: Ranked by the subject's taste, choices, evidence and visibility
  rules as they are, under this release's policy.
- `Outdated`: Ranked by an earlier taste, earlier choices, earlier evidence or an
  earlier release's policy: still theirs to see, and to be ranked
  again.
- `Withheld`: Ranked before a visibility rule or a membership changed, or by
  nothing that says when: it may hold what the subject may no longer
  see, in a card or in a reason, so it is not shown, and is ranked
  again.

#### FeedStanding::of

```rust
pub fn of(
    scored: Option<&ScoringContext>,
    now: &TasteInputFence,
    profile: Option<TasteRevision>,
) -> Self
```

How a feed scored by `scored` stands, with the subject's taste
input revisions at `now` and their active taste at `profile`.

The catalog's revisions are not compared: a scan moves them many
times a second, the next ranking builds the taste again when they
moved, and what a card shows of the catalog is read when the feed
is.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### FeedWindow

```rust
pub enum FeedWindow {
    Rows(usize),
    Shelf { id: String, sort: ShelfSort, offset: usize, limit: usize },
}
```

Which part of a stored feed a read returns.

**Variants**

- `Rows`: Every shelf, each cut to its first `n` titles (the page's rows).
- `Shelf`: One shelf's See all page: the shelf `id`, ordered by `sort`, titles
  `offset..offset + limit`.
  - `id`: The shelf's id.
  - `sort`: How its titles are ordered.
  - `offset`: Titles to skip.
  - `limit`: Most titles to return.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### StoreWait

```rust
pub enum StoreWait {
    FirstPrices,
    AllStores,
}
```

How long a price lookup waits for the slower stores.

**Variants**

- `FirstPrices`: Answer [`FIRST_PRICES_WAIT`](#first_prices_wait) in when some store has answered, else
  as soon as one does. The others go on in the background, and what
  they say is kept for the next ask. For a page someone looks at,
  which asks again.
- `AllStores`: Wait for every store, up to [`BATCH_DEADLINE`](#batch_deadline). For a caller that
  asks once.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### ShelfLanguages

```rust
pub enum ShelfLanguages {
    Every,
    Only(BTreeSet<String>),
}
```

The languages a person's shelves suggest titles in, and the ones an
author's or narrator's page lists first ([`crate::subject_languages`](#subject_languages)).

**Variants**

- `Every`: Every language: the person chose "All languages".
- `Only`: These normalized codes (`en`, `es`, …) alone.

#### ShelfLanguages::named

```rust
pub fn named(&self) -> Option<&BTreeSet<String>>
```

The languages named; `None` when every language will do.

#### ShelfLanguages::other_language

```rust
pub fn other_language(&self, language: Option<&str>) -> Option<String>
```

The language that puts a title outside these.

##### Arguments

* `language` - The title's language as a store or the library names
  it (`English`, `en-US`, `spa`).

##### Returns

The normalized code of a language that is not one of these. `None`
for a title in one of them, or whose language is missing or one
[`crate::normalize_language`](../bookclerk_language/README.md#normalize_language) does not know: such a title is never
treated as foreign.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ShelfRequestError

```rust
pub enum ShelfRequestError {
    ShelfId,
    Repeated(&'static str),
    Number(&'static str),
    OffsetTooLarge,
    Sort,
}
```

Why a See all request was refused (a 400 answer).

**Variants**

- `ShelfId`: The shelf id is empty, too long or holds a byte a shelf id never has.
- `Repeated`: A query parameter was given twice.
- `Number`: `offset` or `limit` is not a plain decimal number of up to six digits.
- `OffsetTooLarge`: `offset` is past [`SHELF_OFFSET_MAX`](#shelf_offset_max).
- `Sort`: `sort` names no order.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

### FeedState

```rust
pub enum FeedState {
    Ready,
    Refreshing,
    Preparing,
}
```

How current a stored Discover feed is.

**Variants**

- `Ready`: The stored shelves are current.
- `Refreshing`: Stored shelves are shown while a newer fetch or ranking is queued.
- `Preparing`: No shelves are stored yet; a fetch is queued and the page shows placeholders.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### ShelfSort

```rust
pub enum ShelfSort {
    Best,
    Newest,
    Price,
    Shortest,
    Longest,
}
```

How a shelf's See all page orders its titles.

**Variants**

- `Best`: The shelf's own order: best for the subject first.
- `Newest`: Newest publication date first; titles without a date last.
- `Price`: Lowest known price first (the cheapest store on the card); titles
  without a price last.
- `Shortest`: Shortest runtime first; titles without a runtime last.
- `Longest`: Longest runtime first; titles without a runtime last.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### Evidence

```rust
pub enum Evidence {
    Finished,
    Rated,
    Listened,
    Held,
    Wished,
    Household,
}
```

What a work on a taste is evidence of. Kept on every member so a
reader can tell a book someone finished from one that only sits in the
household's library.

**Variants**

- `Finished`: The subject finished it.
- `Rated`: The subject rated it three stars or more.
- `Listened`: The subject listened to some of it.
- `Held`: It is in the library on an account of the subject's (for the
  household's taste, on any account).
- `Wished`: The subject has an open wish for it (for the household's taste,
  anyone has).
- `Household`: It is the household's and not the subject's own: blended in while
  the subject has few books of their own.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`, `ToSchema`

### FitUnavailable

```rust
pub enum FitUnavailable {
    OtherSpace,
    OtherLength,
    KnownWorkChanged,
}
```

Why a book has no fit to a profile.

**Variants**

- `OtherSpace`: The book's vector is of another space than the profile, or was
  made from text written another way.
- `OtherLength`: The book's vector has another length than the profile's.
- `KnownWorkChanged`: The book is one of the taste's own works on an axis, and was
  embedded again since the profile was built: the axis still points
  where the earlier vector put it, so the work can be measured
  neither against the axis without itself nor as a book the axis
  does not know. The profile is to be built again.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### FillLookup

```rust
pub enum FillLookup {
    Product(String),
    Isbn(String),
}
```

One storefront catalog-detail lookup a title-meta fill can make.

**Variants**

- `Product`: The store's own product id for an edition it listed
  (`detailByProductId`).
- `Isbn`: The title's ISBN (`detailByIsbn`).

#### FillLookup::kind

```rust
pub fn kind(&self) -> &'static str
```

What kind of lookup this is (`product` or `isbn`), for logs that
must not name the title.

#### FillLookup::key

```rust
pub fn key(&self) -> &str
```

The id this lookup asks the store for (a product id or an ISBN).

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Settlement

```rust
pub enum Settlement {
    Settled,
    Unsettled,
}
```

Whether a title-meta answer is final or may change when asked again.

**Variants**

- `Settled`: Every metadata provider and every planned store answered (or the
  first store in order had a record), so a miss or a sparse record is
  the real answer; cached for six hours.
- `Unsettled`: A provider or store call failed, the store fill ran out of time, or
  the rating fetch failed; the answer may be missing a record, so it
  is remembered only for [`TITLE_META_RETRY_TTL`](#title_meta_retry_ttl).

#### Settlement::and

```rust
pub fn and(self, other: Self) -> Self
```

Both steps together: settled only when both are.

##### Arguments

* `other` - The other step's settlement.

##### Returns

[`Settlement::Settled`](#settlement) when both are settled.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `From<ProviderCoverage>`, `PartialEq`

### TitleMetaQueryProblem

```rust
pub enum TitleMetaQueryProblem {
    TooManyStoreEditions,
    NothingToLookUp,
}
```

Why a title-meta query was refused before any lookup ran.

**Variants**

- `TooManyStoreEditions`: The query named more than [`TITLE_META_MAX_STORE_EDITIONS`](#title_meta_max_store_editions) store
  editions.
- `NothingToLookUp`: The query's title, ASIN and ISBN are all blank.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `PartialEq`

## Functions

### join_branch_availability

```rust
pub async fn join_branch_availability(
    library: &LibraryStore,
    feed: &mut DiscoverFeed,
    pool: Option<&CandidatePool>,
) -> Result<(), DiscoverError>
```

Sets `available_through` on every card of `feed`.

A card's work is its `work_id`, or else the work of the first of its
store editions the candidate pool holds. Cards with no work, or whose
work no branch currently lists, get an empty list.

#### Arguments

* `library` - The library whose branch answers are read.
* `feed` - The feed as read for one subject.
* `pool` - The subject's candidate pool, when it was read.

#### Errors

Returns the library read error.

### join_search_branch_availability

```rust
pub async fn join_search_branch_availability(
    library: &LibraryStore,
    scope: Option<&WorkScope>,
    hits: &mut [CatalogSearchHit],
    plugin_key_of: impl Fn(&str) -> Option<String>,
) -> Result<(), DiscoverError>
```

Sets `available_through` on every hit of a catalog search page.

A hit's works are the works of its store editions the shared listing pool
holds (an owned, wished or recommended book's listing). The hit gets the
offers of the first of them that has any and that the caller may see. A
hit the pool knows nothing about gets an empty list, and so does one
whose every work the library holds but the caller may not see.

#### Arguments

* `library` - The library whose pool and branch answers are read.
* `scope` - What the caller may see, or `None` for everything.
* `hits` - The page's hits.
* `plugin_key_of` - The PluginKey a storefront id's listings are pooled
  under, or `None` for a source that is not deployed.

#### Errors

Returns the library read error.

### gather_storefront_candidates

```rust
pub async fn gather_storefront_candidates(
    registry: &SourceRegistry,
    seeds: &[TasteTitle],
    owned_asins: &HashSet<String>,
    owned_isbns: &HashSet<String>,
    owned_product_keys: &HashSet<String>,
    opts: &CandidateFetchOptions,
    feeds: &mut Vec<FeedShelf>,
) -> Result<Vec<StorefrontCandidate>, DiscoverError>
```

Expand storefront catalogs from local taste seeds; drop already-owned ids.

#### Arguments

* `registry` - Configured content-source or integration registry.
* `seeds` - `seeds` input for this call.
* `owned_asins` - String `owned_asins` for this call.
* `owned_isbns` - String `owned_isbns` for this call.
* `owned_product_keys` - String `owned_product_keys` for this call.
* `opts` - Options struct for this operation.
* `feeds` - Receives one shelf per feed a store publishes; such a store
  gives its feeds' audio entries as candidates instead of `list_deals`.

#### Returns

On success, the inner `Vec<StorefrontCandidate>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### select_taste_seeds

```rust
pub fn select_taste_seeds(
    books: &[TasteTitle],
    listening_engagement_by_uuid: &HashMap<String, f64>,
) -> Vec<TasteTitle>
```

Pick local seed books for storefront expansion (finished / high-rated first).

#### Arguments

* `books` - `books` input for this call.
* `listening_engagement_by_uuid` - String `listening_engagement_by_uuid` for this call.

#### Returns

Collected results (may be empty).

### fill_target

```rust
pub async fn fill_target(
    source: &dyn ContentSource,
    library: &LibraryStore,
    target: &FillTarget,
    max_calls: u64,
) -> FillReport
```

Lists `target` through `source`, at most `max_calls` pages, and pools
each page's books under the store's plugin key.

#### Arguments

* `source` - The storefront the target's store id belongs to.
* `library` - Where the books are pooled.
* `target` - The store id and the library's name for its entity.
* `max_calls` - Listing calls this fill may make.

#### Returns

The calls made, the books pooled and how the listing ended.

A store or pool failure ends the listing as [`FillEnd::Failed`](#fillend) with
the calls made so far counted, so a caller keeps its call budget
exact.

### catalog_search

```rust
pub async fn catalog_search(
    registry: &SourceRegistry,
    query: &str,
    region: &str,
    limit: usize,
) -> Result<Vec<CatalogSearchHit>, DiscoverError>
```

Search every configured storefront catalog and merge by work identity.

#### Arguments

* `registry` - Configured content-source or integration registry.
* `query` - Query vector or free-text search string.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `limit` - Maximum number of results to return.

#### Returns

On success, the inner `Vec<CatalogSearchHit>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### catalog_search_page

```rust
pub async fn catalog_search_page(
    registry: &SourceRegistry,
    pool: Option<&LibraryStore>,
    opts: CatalogSearchPageOpts<'_>,
) -> Result<CatalogSearchPage, DiscoverError>
```

Paged multi-store catalog browse (filters + sort + cursor).

#### Arguments

* `registry` - Configured content-source or integration registry.
* `pool` - The library whose shared listing pool names the recording
  each hit is, so one recording sold by several stores is one row; `None`
  merges hits only by shared ISBN, ASIN or store product.
* `opts` - Options struct for this operation.

#### Returns

On success, the inner `CatalogSearchPage` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### catalog_search_page_from

```rust
pub async fn catalog_search_page_from(
    registry: &SourceRegistry,
    pool: Option<&LibraryStore>,
    opts: CatalogSearchPageOpts<'_>,
    start: CatalogSearchStart,
) -> Result<CatalogSearchPage, DiscoverError>
```

[`catalog_search_page`](#catalog_search_page) from a known position.

#### Arguments

* `registry` - As [`catalog_search_page`](#catalog_search_page).
* `pool` - As [`catalog_search_page`](#catalog_search_page).
* `opts` - The search; its cursor is not read again.
* `start` - From [`catalog_search_start`](#catalog_search_start), for the same search.

#### Errors

As [`catalog_search_page`](#catalog_search_page).

### catalog_search_start

```rust
pub fn catalog_search_start(
    opts: &CatalogSearchPageOpts<'_>,
) -> Option<CatalogSearchStart>
```

Looks up where a search goes on, for [`catalog_search_page_from`](#catalog_search_page_from).

[`catalog_search_page`](#catalog_search_page) starts over for a cursor it does not know, which
suits a page a person scrolls; a caller that walks pages asks first. The
answer holds the position itself, so a cursor that expires meanwhile
changes nothing.

#### Arguments

* `opts` - The search, as [`catalog_search_page_from`](#catalog_search_page_from) will be given it.

#### Returns

The beginning without a cursor, and `None` for a cursor that was not
handed out for this same search or has expired.

### catalog_search_with_field

```rust
pub async fn catalog_search_with_field(
    registry: &SourceRegistry,
    query: &str,
    region: &str,
    limit: usize,
    field: Option<CatalogSearchField>,
    language: Option<&str>,
) -> Result<Vec<CatalogSearchHit>, DiscoverError>
```

Like [`catalog_search`](#catalog_search), optionally scoping storefront queries to a facet
(author / narrator / series / genre). When `language` is set it is applied
as a hard include filter (unknown/missing language still passes).

#### Arguments

* `registry` - Configured content-source or integration registry.
* `query` - Query vector or free-text search string.
* `region` - Marketplace / region code (`us`, `uk`, …).
* `limit` - Maximum number of results to return.
* `field` - Optional catalog search field scope.
* `language` - Optional preferred language code.

#### Returns

On success, the inner `Vec<CatalogSearchHit>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### isbn13

```rust
pub fn isbn13(raw: &str) -> Option<String>
```

An ISBN as the lookup queue keys it: ISBN-13 without separators.

#### Returns

`None` when `raw` is blank or is not 13 digits once normalized.

### look_up_due_editions

```rust
pub async fn look_up_due_editions(
    library: &LibraryStore,
    providers: &dyn MetadataProviders,
    now: DateTime<Utc>,
) -> Result<Option<LookupBatch>, DiscoverError>
```

Looks up one batch of due ISBNs (at most 20).

#### Arguments

* `library` - The library whose lookup queue is read and written.
* `providers` - The deployed metadata providers.
* `now` - The time due rows are judged against and answers recorded at.

#### Returns

`None` when no ISBN is due or no provider is deployed (the rows stay
due, so deploying a provider places them); otherwise what the batch did.

#### Errors

Returns the library error of reading or recording the queue; a provider
that fails only marks its ISBNs failed.

### match_editions

```rust
pub async fn match_editions(
    library: &LibraryStore,
    providers: &dyn MetadataProviders,
    opts: &EditionMatchOptions,
    scope: EditionMatchScope<'_>,
    after: Option<&str>,
    stop: &dyn Fn() -> bool + Sync,
) -> EditionMatchTurn
```

Matches the editions of `scope` that come after `after`, until the scope
is done, the turn's limit is reached, a provider asks to be left alone
for a while, nobody asked answers any more or `stop` says so.

With no provider deployed nothing is read or asked. A provider or catalog
failure is counted; a library failure ends the turn and is its
[`EditionMatchTurn::failure`](#editionmatchturn).

#### Arguments

* `library` - Library store read and written.
* `providers` - Deployed metadata providers.
* `opts` - What to do and how fast.
* `scope` - Which editions.
* `after` - The previous turn's [`EditionMatchTurn::next`](#editionmatchturn); `None` to
  start.
* `stop` - Asked before each edition; true ends the turn there.

### bytes_to_vector

```rust
pub fn bytes_to_vector(bytes: &[u8]) -> Vec<f32>
```

Decode little-endian f32 blob.

#### Arguments

* `bytes` - Little-endian f32 blob previously produced by [`vector_to_bytes`](#vector_to_bytes).

#### Returns

Collected results (may be empty).

### cosine

```rust
pub fn cosine(a: &[f32], b: &[f32]) -> f32
```

Cosine similarity for equal-length L2-normalized (or raw) vectors.

#### Arguments

* `a` - Left-hand vector.
* `b` - Right-hand vector.

#### Returns

`f32` result.

### embed_dirty_works

```rust
pub async fn embed_dirty_works(
    library: &LibraryStore,
    embedder: &mut dyn Embedder,
    deadline: Option<Instant>,
) -> Result<EmbedPass, DiscoverError>
```

Embed works whose text hash changed (or are missing) in the embedder's
space, and drop the vectors of works that no longer exist.

Walks `works` in keyset pages of [`EMBED_PAGE_WORKS`]: each page costs
one read of the works, one chunked read of their stored hashes, and the
embedder calls for the dirty ones, so memory stays bounded by the page
and the store sees no per-work lookup.

#### Arguments

* `library` - Open library store used for reads/writes.
* `embedder` - Embedding backend that produces dense vectors.
* `deadline` - When to stop between pages, for a caller that checks for
  cancellation between calls; `None` to run to the end.

#### Returns

How many vectors were written, and whether the walk reached the end.

#### Errors

Returns an error when a store read or write fails, or when the
embedder fails or returns a different number of vectors than texts.
Pages before the failure stay stored.

### embed_dirty_works_from

```rust
pub async fn embed_dirty_works_from(
    library: &LibraryStore,
    embedder: &mut dyn Embedder,
    deadline: Option<Instant>,
    resume: Option<&str>,
) -> Result<EmbedPass, DiscoverError>
```

[`embed_dirty_works`](#embed_dirty_works), going on after the work a pass that met its
deadline stopped at.

A walk cut into passes must not start over each time: looking at the
works already embedded costs a read and a hash of each, and once that
alone outlasts a pass's time no pass would reach a work that still
needs a vector. So each pass looks at one page at least, whatever its
deadline, and hands back where it stopped.

#### Arguments

* `library` - Open library store used for reads/writes.
* `embedder` - Embedding backend that produces dense vectors.
* `deadline` - When to stop between pages; `None` to run to the end.
* `resume` - [`EmbedPass::resume`](#embedpass) of the pass before; `None` to start
  at the first work.

#### Returns

How many vectors were written, whether the walk reached the end, and
where to go on when it did not.

#### Errors

As [`embed_dirty_works`](#embed_dirty_works).

### embed_text

```rust
pub fn embed_text(fields: &EmbedFields<'_>) -> String
```

The text embedded for a book: each known field on its own line.

A description longer than a model reads is cut at sentence ends into
pieces (`description_chunks`), and each piece is embedded after the
title and genre line, parted by `CHUNK_MARK`; the book's text vector
is the pieces' mean ([`KindPlan`](#kindplan)). So the end of a long synopsis
counts as much as its start, where a model would otherwise stop at its
token limit.

A book's vector says what kind of book it is, not who made it: names
are scored on their own (liked authors and narrators, series
completion), so they are left out of the text and do not count twice.
Authors and series are left out whenever the book has genres or a
description. A book with neither keeps them, so it is not embedded
from its title alone. Measured on two models, taking names
out changed ranking quality by under 0.005 of NDCG and put fewer books
by the seeds' authors among the ten best
(`docs/internals/taste-evaluation.md`).

Narrators are always left out: who reads a book says little about what
it is.

### fill_from_listings

```rust
pub async fn fill_from_listings(
    library: &LibraryStore,
    works: &[WorkRecord],
    wished: &mut HashMap<String, WishText>,
) -> Result<()>
```

Adds, for each of `works` with no synopsis of its own or from its wish,
what its pooled store listings say: the first synopsis among them in
listing id order, with their categories and series where neither the
work nor its wish names any.

A work the catalog adds from a store's series or author shelf is kept
with a title and credits only, while the listing it came from has the
store's whole synopsis; without it such a work is embedded from its
title and lands far from books of its kind. What names the taste's
interests and reads their genres (`AxisBook::of_wished`) reads the
same filled text, so such a work is placed and named as it is embedded.

#### Arguments

* `library` - The library the listings are read from.
* `works` - The works being embedded.
* `wished` - What wishes know of them, by work id; filled in place.

#### Errors

Returns the database error.

### is_stand_in

```rust
pub fn is_stand_in(space: &VectorSpace) -> bool
```

Whether `space` is the stand-in's: hash vectors that carry no meaning.

### open_embedder

```rust
pub fn open_embedder() -> Box<dyn Embedder>
```

Opens the embedder the host uses while no plugin serves text embeddings.

#### Returns

The local-hash embedder, [`LOCAL_HASH_DIMENSIONS`](#local_hash_dimensions) numbers a vector.

### prune_vectors

```rust
pub async fn prune_vectors(
    library: &LibraryStore,
    serving: &VectorSpace,
) -> Result<u64, DiscoverError>
```

Removes vectors nobody reads any more: text vectors unused for
[`TEXT_VECTOR_MAX_AGE`](#text_vector_max_age) and, once a model's space serves, the vectors
of every other space not written for [`OLD_SPACE_MAX_AGE`](#old_space_max_age).

#### Arguments

* `library` - The library store.
* `serving` - The space rankings read now ([`serving_space`](#serving_space)).

#### Returns

How many vectors were removed.

#### Errors

Returns the library error.

### serving_of

```rust
pub fn serving_of(
    works: u64,
    spaces: &[SpaceCoverage],
    current: &VectorSpace,
) -> VectorSpace
```

[`serving_space`](#serving_space), given how many works the library has and the spaces
that hold work vectors: for a caller that asks more of the same reads.

### serving_space

```rust
pub async fn serving_space(
    library: &LibraryStore,
    current: &VectorSpace,
) -> Result<VectorSpace, DiscoverError>
```

The space a ranking reads on a node whose embedder makes `current`.

A space **covers** the library when it holds a vector for every work.
The rule, in order:

1. `current`, when it is a model's space and covers the library.
2. Another model's space that covers the library (the one with the
   newest vector): the model the library used before, or the one
   another node embeds with while this node has none.
3. The stand-in's space otherwise: its vectors are made in the ranking
   job itself, so it always can serve.

A work added since a space last covered the library costs it the
cover until the work is embedded, which the next embedding does.

#### Errors

Returns the library read error.

### stand_in_space

```rust
pub fn stand_in_space() -> VectorSpace
```

The stand-in's vector space.

### text_for_wished_work

```rust
pub fn text_for_wished_work(work: &WorkRecord, wish: Option<&WishText>) -> String
```

The text embedded for a work: the work's own fields and, for each the
work lacks, what an open wish for it knows.

A wished book and the same book on a store shelf are then embedded
from the same kind of text, so they land close, and wishes group by
what the books are about, not by their titles' words.

#### Arguments

* `work` - The library work.
* `wish` - What an open wish for the work knows, when there is one.

#### Returns

The work's [`embed_text`](#embed_text).

### text_for_work

```rust
pub fn text_for_work(work: &WorkRecord) -> String
```

Build the text blob embedded for a work, from the work's own fields.

#### Arguments

* `work` - Library work row whose metadata is turned into embedding text.

#### Returns

The work's [`embed_text`](#embed_text); [`text_for_wished_work`](#text_for_wished_work) with no wish.

### text_hash

```rust
pub fn text_hash(text: &str) -> String
```

SHA-256 hex of embedding input text.

#### Arguments

* `text` - Input text to hash or embed.

#### Returns

String result for this operation.

### text_vectors

```rust
pub async fn text_vectors(
    library: &LibraryStore,
    space: &VectorSpace,
    embedder: Option<&mut dyn Embedder>,
    texts: &[String],
    deadline: Option<Instant>,
) -> Result<HashMap<String, Vec<f32>>, DiscoverError>
```

The vectors of `texts` in `space`, keyed by the SHA-256 of each text.

Stored vectors are read first. The texts without one are embedded and
stored when `embedder` makes vectors of `space`, until `deadline`; a
text that is not embedded has no entry, and the caller ranks it without
similarity. A vector is stored under the hash of its text, so the next
ranking of the same text, for anyone, reads it.

#### Arguments

* `library` - The library store.
* `space` - The space to read and write.
* `embedder` - An embedder, used only when its space is `space`.
* `texts` - The texts; repeats are embedded once.
* `deadline` - When to stop embedding missing texts.

#### Errors

Returns a library error. An embedder failure is not an error: the
texts it left stay without a vector, and it is logged.

### vector_to_bytes

```rust
pub fn vector_to_bytes(v: &[f32]) -> Vec<u8>
```

Encode f32 slice as little-endian bytes.

#### Arguments

* `v` - Float vector to encode.

#### Returns

Collected results (may be empty).

### catalog_hit_card

```rust
pub fn catalog_hit_card(store_id: &str, hit: CatalogHit, region: &str) -> Recommendation
```

The card of a product as its store described it.

#### Arguments

* `store_id` - The storefront's id.
* `hit` - The store's catalog record.
* `region` - Marketplace the card's store link is for (`us`, `uk`, …).

#### Returns

The card, with no score and no work id.

### listing_cards

```rust
pub async fn listing_cards(
    library: &LibraryStore,
    by_work: BTreeMap<String, Vec<String>>,
    storefront_of: &HashMap<String, String>,
    now: DateTime<Utc>,
) -> Result<BTreeMap<String, Recommendation>, DiscoverError>
```

The store cards of works from chosen pool listings, one per work.

As [`work_cards`](#work_cards), but the caller picks each work's listings: a series
page showing one kind of recording passes only that recording's
listings (`bookclerk_library::TrackWork::listing_ids`), so the card's
prices and editions are that recording's.

#### Arguments

* `library` - The library holding the pool.
* `by_work` - Each work's listing ids (`store_listings.id`); a work
  whose listings are all gone gets no card.
* `storefront_of` - As for [`work_cards`](#work_cards).
* `now` - As for [`work_cards`](#work_cards).

#### Errors

Returns the library read error.

### missing_price

```rust
pub fn missing_price<'a>(
    books: impl IntoIterator<Item = Vec<&'a Recommendation>>,
) -> Option<MissingPrice>
```

The sum of the cheapest current price of each of `books`.

The sum is in the currency the most books have a price in; each book
adds its lowest `price_cents` in that currency. A book priced only in
another currency, or not at all, counts as unpriced.

#### Arguments

* `books` - The cards of each book: more than one when stores' copies of
  it are separate works, any of which would do.

#### Returns

`None` when no book has a price.

### recording_card

```rust
pub async fn recording_card(
    library: &LibraryStore,
    listing: &CatalogListingRecord,
    storefront_of: &HashMap<String, String>,
    now: DateTime<Utc>,
) -> Result<Option<Recommendation>, DiscoverError>
```

The store card of the recording one pooled listing sells: that listing
and the other stores' listings of the same recording, with their prices.

Unlike [`work_cards`](#work_cards), the work's other recordings stay out, so the page
of a dramatisation never shows the narration's cover or price.

#### Arguments

* `library` - The library holding the pool.
* `listing` - The listing the page names.
* `storefront_of` - As for [`work_cards`](#work_cards).
* `now` - As for [`work_cards`](#work_cards).

#### Returns

The card; `None` when the listing belongs to no work or is gone.

#### Errors

Returns the library read error.

### store_product_card

```rust
pub async fn store_product_card(
    store: &dyn ContentSource,
    product_id: &str,
    region: &str,
) -> Option<StoreProduct>
```

One store product the shared pool does not hold, asked of the store
itself.

Used by the book page of a title found in a live store search, whose
address names only the store and its product id.

#### Arguments

* `store` - The deployed storefront the address names.
* `product_id` - The store's own id for the product.
* `region` - Marketplace the card's store link and the listing are for
  (`us`, `uk`, …).

#### Returns

The product, or `None` when the store has no lookup by product id, does
not know the product, or did not answer in time (logged).

### work_cards

```rust
pub async fn work_cards(
    library: &LibraryStore,
    work_ids: &[String],
    storefront_of: &HashMap<String, String>,
    now: DateTime<Utc>,
    languages: Option<&ShelfLanguages>,
) -> Result<BTreeMap<String, Recommendation>, DiscoverError>
```

The store cards of `work_ids`, one per work that has pool listings.

Every listing of every recording of a work is read; listings of one
recording add their prices and editions to one card, as Discover's
shelves merge them, and a work's other recordings fold into that card.

#### Arguments

* `library` - The library holding the pool.
* `work_ids` - The works to show; a work with no pool listing gets no
  card.
* `storefront_of` - The storefront id (`audible`) each listing's
  PluginKey is registered under; links and trusted store URLs are built
  from that id, as Discover's shelves do. A listing whose plugin is not
  registered here keeps its PluginKey as its source and gets a plain
  link.
* `now` - The time prices are judged against: an offer older than a day
  is left off, as on Discover.
* `languages` - The reader's languages, when the card should be of a
  recording they can follow: a work sold in one of them (or with a
  listing that names no language) is shown by those listings alone, so
  a translation gives the card neither its title, cover nor price. A
  work sold only in other languages is shown by all its listings.

#### Returns

Each work's card, by work id.

#### Errors

Returns the library read error.

### genre_concepts_json

```rust
pub fn genre_concepts_json(genres: Vec<WorkGenre>) -> Vec<GenreConcept>
```

The wire form of `genres`, dropping any whose id the bundled vocabulary
no longer knows.

#### Arguments

* `genres` - Concepts as the library resolved them.

#### Returns

The concepts the bundled vocabulary knows, in the given order.

### genre_concepts_of_text

```rust
pub fn genre_concepts_of_text(categories: Option<&str>) -> Vec<GenreConcept>
```

The concepts a store record's genre text resolves to, as the library
resolves a work's (most specific only); empty when it has none.

#### Arguments

* `categories` - The record's genre text, as the store gave it.

### candidate_map_key

```rust
pub fn candidate_map_key(c: &StorefrontCandidate) -> String
```

Stable HashMap key for a storefront candidate (hard id, soft title+author, or source:product).

#### Arguments

* `c` - `c` input for this call.

#### Returns

String result for this operation.

### hard_work_key

```rust
pub fn hard_work_key(asin: Option<&str>, isbn: Option<&str>) -> Option<String>
```

Hard bibliographic key: canonical ISBN first, then ASIN.

Note: ISBN is not published by every storefront (Chirp / GraphicAudio /
Audible public search often omit it). Soft title+author matching then applies.

#### Arguments

* `asin` - Optional Audible / Amazon ASIN.
* `isbn` - Optional ISBN (any punctuation; normalized internally).

#### Returns

`Some(...)` when found / applicable; otherwise `None`.

### identities_match

```rust
pub fn identities_match(a: WorkIdentity<'_>, b: WorkIdentity<'_>) -> bool
```

Whether two bibliographic identities refer to the same work.

#### Arguments

* `a` - Left-hand vector.
* `b` - Right-hand vector.

#### Returns

`true` when the predicate holds.

### merge_candidate_metadata

```rust
pub fn merge_candidate_metadata(
    into: &mut StorefrontCandidate,
    from: &StorefrontCandidate,
)
```

Merge storefront metadata into `into`, preferring filled fields / richer text.

#### Arguments

* `into` - `into` input for this call.
* `from` - `from` input for this call.

### merge_recommendation

```rust
pub fn merge_recommendation(into: &mut Recommendation, from: Recommendation)
```

Merge a scored recommendation into an existing card.

#### Arguments

* `into` - `into` input for this call.
* `from` - `from` input for this call.

### parse_series_index

```rust
pub fn parse_series_index(raw: Option<&str>) -> Option<f64>
```

Parse Audible/Chirp-style series indexes (`"1"`, `"1.5"`, `"Book 2"`, `"02"`).

#### Arguments

* `raw` - String `raw` for this call.

#### Returns

`Some(...)` when found / applicable; otherwise `None`.

### push_edition

```rust
pub fn push_edition(editions: &mut Vec<StoreEdition>, edition: StoreEdition)
```

Appends a store edition when not already present (dedupes on source+product_id).

#### Arguments

* `editions` - `editions` input for this call.
* `edition` - `edition` input for this call.

### push_shelf_category

```rust
pub fn push_shelf_category(categories: &mut Vec<String>, kind: &str)
```

Append a stable shelf-kind tag (`finish_series`, `author`, …) if missing.

#### Arguments

* `categories` - String `categories` for this call.
* `kind` - Plugin kind string.

### recommendation_map_key

```rust
pub fn recommendation_map_key(r: &Recommendation) -> String
```

Stable HashMap key for a recommendation card (same rules as [`work_map_key`](#work_map_key)).

#### Arguments

* `r` - `r` input for this call.

#### Returns

String result for this operation.

### soft_work_key

```rust
pub fn soft_work_key(title: &str, authors: Option<&str>) -> String
```

Soft key from cleaned title + primary author (exact string match only).

Keeps subtitles so series volumes (`Infinity Blade: Awakening` vs
`…: Redemption`) do not share a HashMap bucket when hard ids are absent.
Soft [`identities_match`](#identities_match) still joins edition variants (e.g. `A Novel`).

#### Arguments

* `title` - Display title.
* `authors` - Optional author string (comma-separated).

#### Returns

String result for this operation.

### work_map_key

```rust
pub fn work_map_key(
    asin: Option<&str>,
    isbn: Option<&str>,
    title: &str,
    authors: Option<&str>,
    source: Option<&str>,
    product_id: Option<&str>,
) -> String
```

Best stable map key for a recommendation / candidate.

#### Arguments

* `asin` - Optional Audible / Amazon ASIN.
* `isbn` - Optional ISBN (any punctuation; normalized internally).
* `title` - Display title.
* `authors` - Optional author string (comma-separated).
* `source` - Storefront id or filesystem source path, depending on call site.
* `product_id` - Storefront-native product id.

#### Returns

String result for this operation.

### works_match

```rust
pub fn works_match(
    title_a: &str,
    authors_a: Option<&str>,
    title_b: &str,
    authors_b: Option<&str>,
) -> bool
```

Whether two titles should be treated as the same work.

#### Arguments

* `title_a` - String `title_a` for this call.
* `authors_a` - String `authors_a` for this call.
* `title_b` - String `title_b` for this call.
* `authors_b` - String `authors_b` for this call.

#### Returns

`true` when the predicate holds.

### known_for

```rust
pub fn known_for(
    own: &[LabelledBook],
    others: &[LabelledBook],
    names: &[&str],
) -> KnownFor
```

What `own` is known for.

A genre or theme is listed when enough of the books that could carry it
do; those the other books lack come first. A phrase must also set the
books apart, or it is only how descriptions are written.

#### Arguments

* `own` - The books of the series or person.
* `others` - Other books of the library, to tell what is theirs from
  what most books carry; may be empty.
* `names` - The series or person and those named with them: a phrase
  that holds a word of these ("Expanse Novel") is no theme.

### join_search_library_copies

```rust
pub async fn join_search_library_copies(
    library: &LibraryStore,
    scope: Option<&WorkScope>,
    hits: &mut [CatalogSearchHit],
    plugin_key_of: impl Fn(&str) -> Option<String>,
) -> Result<(), DiscoverError>
```

Sets `in_library`, `library_work_id` and `library_languages` on every
hit of a catalog search page.

A hit is this edition when one of its ASIN, ISBN or store products
belongs to a held edition, and another edition when only its work (from
the listing pool, or else the library's resolver) is held. A hit the library
does not hold gets `None`. A hit whose work is held also names that work,
so its dialog shows the library's own record of the book, and the
languages the library holds it in
(`LibraryStore::held_work_languages`).

#### Arguments

* `library` - The library whose holdings, pool and resolver are read.
* `scope` - What the caller may see, or `None` for everything. A held book
  it hides is marked as one the library does not have.
* `hits` - The page's hits.
* `plugin_key_of` - The PluginKey a storefront id's listings are pooled
  under, or `None` for a source that is not deployed.

#### Errors

Returns the library read error.

### linked_feed_for

```rust
pub async fn linked_feed_for(
    library: &LibraryStore,
    user_id: i64,
    own_origin: &str,
    receiver: Option<&str>,
    labels: &HashMap<String, String>,
) -> Result<LinkedFeed, DiscoverError>
```

The person's stored feed on this install, as the cards it shares with
the install `receiver` over a link.

The feed is read as the person's page would read it, their scope
applied; cards are shared best first, at most [`MAX_LINKED_CARDS`](../bookclerk_node_proto/README.md#max_linked_cards) and
within the list size limit. A card of this install's own stores goes as
hop 1; a card that came straight from the install that ranked it goes
on as hop 2, named `labels[link]`, unless that install is `receiver`;
any other card stays here.

#### Arguments

* `library` - This install's library.
* `user_id` - The person, as a local user.
* `own_origin` - This install's library id.
* `receiver` - The other side's library id, when known.
* `labels` - What this install calls each of its person links' other
  side, by link id.

#### Errors

Returns the library read error.

### match_percent

```rust
pub fn match_percent(fit: f32) -> MatchPercent
```

The percent a fit is shown as.

A fit past 1 (an interest the person asked for more of) is still 100%.

#### Arguments

* `fit` - A book's fit to the taste as a whole
  ([`crate::BookFit::aggregate`](#bookfit)).

#### Returns

The nearest whole percent; 0 for a fit that is not a number.

### enrich_books_from_metadata

```rust
pub async fn enrich_books_from_metadata(
    library: &LibraryStore,
    providers: &dyn MetadataProviders,
    opts: &MetadataEnrichOptions,
) -> Result<usize, DiscoverError>
```

Fills missing description, subjects, cover and language from the
deployed metadata providers.

Walks the held editions with gaps, skipping those whose last ask left
gaps open less than [`MetadataEnrichOptions::retry_after`](#metadataenrichoptions) ago. With no
provider deployed nothing is asked.

#### Arguments

* `library` - Library store read and written.
* `providers` - Deployed metadata providers.
* `opts` - Pacing for this run.

#### Returns

The number of editions filled.

#### Errors

Returns an error when a library read or write fails.

### look_up_due_passages

```rust
pub async fn look_up_due_passages(
    library: &LibraryStore,
    providers: &dyn MetadataProviders,
    embedder: &mut dyn Embedder,
    now: DateTime<Utc>,
) -> Result<Option<PassageBatch>, DiscoverError>
```

Looks up one batch of due works (at most [`PASSAGE_BATCH_WORKS`](#passage_batch_works)).

#### Arguments

* `library` - The library whose works are read and whose passage
  records and narrative vectors are written.
* `providers` - The deployed metadata providers.
* `embedder` - This node's embedder; the stand-in embeds no summaries,
  since its vectors are not a model's.
* `now` - The time due works are judged against and answers recorded at.

#### Returns

`None` when no provider is deployed, none answers `passages`, the
embedder is the stand-in or no work is due (the works stay due, so
deploying a provider or a model reads them); otherwise what the batch
did.

#### Errors

Returns the library error of reading or recording, or the embedder's
error (nothing of the batch is recorded then, so it is asked again).
A provider that fails only marks its works failed; one that asks to be
called less often (or is still paused) ends the batch, see
[`PassageBatch::paused`](#passagebatch).

### passage_languages

```rust
pub fn passage_languages(work: &[String], packs: &str) -> Vec<String>
```

The languages a work's summary is asked in, most preferred first: the
work's own languages, then the languages the embedder's model was
loaded for, then English, each once by its primary subtag.

#### Arguments

* `work` - Lower-cased languages of the work's expressions.
* `packs` - The model's languages, as `bookclerk_library::VectorSpace::packs`
  stores them (comma-separated BCP 47 tags).

#### Returns

At most [`MAX_PASSAGE_LANGUAGES`](../bookclerk_plugin_abi/metadata_passages.md#max_passage_languages) tags the ABI accepts.

### look_up_due_people

```rust
pub async fn look_up_due_people(
    library: &LibraryStore,
    providers: &dyn MetadataProviders,
    now: DateTime<Utc>,
) -> Result<Option<PersonBatch>, DiscoverError>
```

Looks up one batch of due people (at most [`PERSON_BATCH`](#person_batch)).

#### Arguments

* `library` - The library whose people are read and whose profiles are
  written.
* `providers` - The deployed metadata providers.
* `now` - The time due people are judged against and answers recorded
  at.

#### Returns

`None` when no provider is deployed or nobody is due; otherwise what the
batch did.

#### Errors

Returns the library error of reading or recording. A provider that
fails only marks the person failed; one that asks to be called less
often ends the batch, see [`PersonBatch::paused`](#personbatch).

### catalog_listing

```rust
pub fn catalog_listing(
    plugin_key: &str,
    marketplace: &str,
    hit: &CatalogHit,
    now: DateTime<Utc>,
) -> CatalogListing
```

The listing the pool records for one catalog hit.

A price on the hit (search answers sometimes carry one) is what someone
without an account pays, so it becomes the listing's `non_member`
offer, quoted `now`; a member price becomes its `member` offer.

#### Arguments

* `plugin_key` - PluginKey of the store that answered.
* `marketplace` - Marketplace the store was asked about.
* `hit` - The hit as the store returned it.
* `now` - When the store answered.

### drop_hidden_seed_shelves

```rust
pub async fn drop_hidden_seed_shelves(
    library: &LibraryStore,
    feed: &mut DiscoverFeed,
    scope: &WorkScope,
) -> Result<(), DiscoverError>
```

Drops each shelf of `feed` whose heading is named only from works
`scope` now hides.

A stored feed is withheld when the scope itself changed
([`FeedStanding::Withheld`](#feedstanding)), and its cards are checked against the
scope on every read. A catalog change (a tag, genre or explicit flag on
a work) can still put the works a heading is named from outside a
scope that did not change: "Because you wishlisted {Title}" or "More
from {Author}" would then name what the patron may not see until the
next ranking. Each shelf records those works
([`crate::shelves::DiscoverShelf::seeds`](#discovershelf)), and a shelf goes when the
library holds every one of them and the scope hides them all. A work
the library does not hold (a wish for a book nobody has) has no row
for the scope to judge and keeps its shelf, as it keeps its place in
the taste.

#### Arguments

* `library` - Library store.
* `feed` - The feed read for a scoped patron.
* `scope` - What the patron may see.

#### Errors

Returns the library read error; the caller then shows no feed.

### feed_standing

```rust
pub async fn feed_standing(
    library: &LibraryStore,
    subject: &DiscoverSubject,
    feed: &StoredSubjectFeed,
) -> Result<FeedStanding, DiscoverError>
```

How `feed` stands now ([`FeedStanding`](#feedstanding)): two small reads, made on
each read of a feed, so a feed ranked before a change is seen as such
whether or not the event that should have ranked it again arrived.

#### Errors

Returns the library read error; the caller then shows no feed.

### fetch_allocated_subject_candidates

```rust
pub async fn fetch_allocated_subject_candidates(
    library: &LibraryStore,
    registry: &SourceRegistry,
    subject: &DiscoverSubject,
    opts: &RecommendOptions,
    plan: Option<(Option<&str>, &BTreeMap<String, usize>)>,
) -> Result<FetchReport, DiscoverError>
```

Fetches a subject with the caller's durable allowance for each store.
Synchronous callers can omit the plan to divide their in-process limit.

#### Errors

Returns a library error when reading taste or saving candidates fails.

### fetch_subject_candidates

```rust
pub async fn fetch_subject_candidates(
    library: &LibraryStore,
    registry: &SourceRegistry,
    subject: &DiscoverSubject,
    opts: &RecommendOptions,
) -> Result<FetchReport, DiscoverError>
```

Fetches one subject's storefront candidates and stores them store by store.

Every deployed storefront is asked, whether or not the subject has an
account there. Stores run concurrently; within a store each seed's call
has [`STORE_CALL_TIMEOUT`](#store_call_timeout), each store stops starting calls after
[`STORE_FETCH_DEADLINE`](#store_fetch_deadline), and the store's share of
`opts.storefront_max_remote_calls` bounds how many calls it makes. A
store's rows replace its previous rows only when it finishes, so a store
that fails keeps what it returned last time.

#### Arguments

* `library` - Library store (taste, cache, candidate rows).
* `registry` - The deployed storefronts.
* `subject` - Whose candidates to fetch.
* `opts` - Seed limit, call budget, region and series-set filter.

#### Errors

Returns a library error from loading the taste. Store failures are
reported in [`FetchReport::stores_failed`](#fetchreport), not as errors.

### household_blend_weight

```rust
pub fn household_blend_weight(own: usize) -> f64
```

How much a household book counts in the taste of a member with `own`
books, listens and wishes of their own, relative to one of those.

[`HOUSEHOLD_BLEND_WEIGHT`](#household_blend_weight-1) with none or one of their own, then evenly
less with each further one, and nothing from [`OWN_TASTE_THRESHOLD`]:
the library stands in less the more is known of the person.

### load_subject_taste

```rust
pub async fn load_subject_taste(
    library: &LibraryStore,
    subject: &DiscoverSubject,
    opts: &RecommendOptions,
) -> Result<SubjectTaste, DiscoverError>
```

Loads one subject's taste.

A user or portal identity uses the books held by store accounts linked to
them, the household books they have listened to, and the works they
finished, rated or tagged (a local user with no portal identity has only
these), the listening rows
recorded for them (by identity id, or by provider and external user id on
rows recorded before the identity was known), and their open wishlist.
While they have fewer than [`OWN_TASTE_THRESHOLD`](#own_taste_threshold) books and listens of
their own, the rest of the household's books blend in at
[`household_blend_weight`](#household_blend_weight), so a first wish or book adds to the shelves
they already had instead of replacing them. A work they left out of
their taste is no part of it, and with the library's books turned off
(`LibraryStore::taste_choices`) nothing of the household's stands in. With no signal of their own
at all (a new member, or a visitor who has connected no store yet), and
always for the operator, the household library is used as it stands.
The language they chose in Preferences, if any, comes with it.

#### Arguments

* `library` - Library store.
* `subject` - Whose taste to load.
* `opts` - `include_listening` and `listening_providers` apply as on the page.

#### Errors

Returns the library read error.

### rank_subject_feed

```rust
pub async fn rank_subject_feed(
    library: &LibraryStore,
    registry: &SourceRegistry,
    subject: &DiscoverSubject,
    opts: &RecommendOptions,
) -> Result<RankReport, DiscoverError>
```

Ranks one subject's stored candidates into shelves and stores the feed.

No storefront is called (`include_purchase_hints` is ignored: cards fetch
live prices when they scroll into view). Owned titles are filtered again,
so a title bought since the fetch drops out.

A ranking overtaken while it ran (a choice, a rating, a wish, a
visibility change or a newer taste) does not store its feed: it would
be older than what a ranking started since has stored or will store.
It is run again, three times at most; [`RankReport::stored`](#rankreport) says
whether one was stored.

#### Arguments

* `library` - Library store.
* `registry` - Unused for network; passed through to ranking.
* `subject` - Whose feed to rank.
* `opts` - Ranking options; `disabled_shelves` is ignored (applied on read).

#### Errors

Returns the library read or write error.

### refresh_subject_taste

```rust
pub async fn refresh_subject_taste(
    library: &LibraryStore,
    subject: &DiscoverSubject,
    opts: &RecommendOptions,
) -> Result<(), DiscoverError>
```

Loads `subject`'s taste from the library and stores it, so the next
ranking reads it: what a candidate fetch does first, for a fetch that
calls no storefront (`storefront_candidates = false`), whose taste
events must still refresh the ranking.

#### Errors

Returns the library read or write error.

### store_key

```rust
pub fn store_key(source: &dyn ContentSource) -> &str
```

The key a storefront's candidates and cached answers are kept under:
its plugin instance id, or its plugin id when it runs no instance.

Two instances of one storefront plugin can use other accounts or
marketplaces, so they never share rows or answers.

### stored_subject_feed

```rust
pub async fn stored_subject_feed(
    library: &LibraryStore,
    subject: &DiscoverSubject,
    disabled_shelves: &[String],
    window: &FeedWindow,
    scope: Option<&WorkScope>,
) -> Result<Option<StoredSubjectFeed>, DiscoverError>
```

Reads one subject's stored feed, drops their hidden shelves, keeps the
part `window` names and joins each card's catalog metadata from the
candidate pool.

With a `scope`, cards outside it go, and so does each shelf whose
heading is named only from works it hides
([`drop_hidden_seed_shelves`](#drop_hidden_seed_shelves)), before the first screens are handed out
again across the remaining shelves.

The stored feed keeps card references and what is personal to the
subject; the description, cover and other metadata of the subject's
listings are read from the pool here, in chunks that stay under the
database plugin's result limit. Each shelf's `total` is how many
titles it holds once `scope` has had its say, before the window cuts it.

#### Arguments

* `library` - Library store.
* `subject` - Whose feed to read.
* `disabled_shelves` - Shelf kinds the subject hides.
* `window` - The rows, or one shelf's page.
* `scope` - What the reader may see, for a scoped patron: cards outside
  it are dropped before the window is cut, so a row still fills.

#### Returns

`None` when the subject has no stored feed yet, or it does not decode
(written by another release); the caller then shows placeholders and
queues a ranking.

#### Errors

Returns the library read error.

### stored_subject_feed_state

```rust
pub async fn stored_subject_feed_state(
    library: &LibraryStore,
    subject: &DiscoverSubject,
) -> Result<Option<StoredSubjectFeed>, DiscoverError>
```

Reads one subject's stored feed without joining its catalog metadata,
for callers that need only whether it exists and when it was ranked.

The cards come back as stored: references and the subject's own fields,
without the description, cover and other metadata
[`stored_subject_feed`](#stored_subject_feed) joins from the candidate pool. Hidden shelves
are kept. No candidate row is read.

#### Returns

`None` when the subject has no stored feed yet, or it does not decode.

#### Errors

Returns the library read error.

### subject_languages

```rust
pub async fn subject_languages(
    library: &LibraryStore,
    subject: &DiscoverSubject,
    opts: &RecommendOptions,
) -> Result<ShelfLanguages, DiscoverError>
```

The languages `subject` reads in: the one they chose in Preferences,
else the ones their shelves were last built for, else what their books
say.

The same rule as the shelves' (`reader_languages`).
The stored taste answers whatever its age, so a page does not read the
whole library; only a subject with no stored taste has theirs loaded.

#### Arguments

* `library` - Library store.
* `subject` - Whose languages to tell.
* `opts` - As for [`load_subject_taste`](#load_subject_taste).

#### Errors

Returns the library read error.

### price_history

```rust
pub async fn price_history(
    registry: &SourceRegistry,
    library: &LibraryStore,
    query: &PurchaseHintsQuery,
) -> Result<PriceHistory, DiscoverError>
```

What a title cost at each store, read from the prices the library kept.
No store is asked.

Per store it is the listing the card names there, else the one of the
same recording that is cheapest for the caller. The prices are the ones the caller
pays: with an account at the store a member's while it had one, else
everyone's. Prices a lookup is still writing are waited for.

#### Arguments

* `registry` - The stores.
* `library` - The library that kept the prices.
* `query` - The title, as for a price lookup.

#### Errors

Returns the library read error.

### best_purchase_hint

```rust
pub fn best_purchase_hint(hints: &[PurchaseHint]) -> Option<&PurchaseHint>
```

Pick the lowest-priced hint (ties keep earlier order). Unpriced sort after priced.

#### Arguments

* `hints` - Purchase hints to pick from.

#### Returns

`Some(...)` when found / applicable; otherwise `None`.

### best_purchase_hint_preferring

```rust
pub fn best_purchase_hint_preferring<'a>(
    hints: &'a [PurchaseHint],
    preferred: &HashSet<String>,
) -> Option<&'a PurchaseHint>
```

Pick the offer the caller would actually pay least for.

Linked storefronts (`preferred`) are compared at **member** price; every
other store is compared at **list / non-member** price. That way a Libro-only
member still sees Audible on the shelf when Audible’s non-member price beats
Libro’s member price. When nothing is linked, all stores are compared as
non-members. Hints with no usable price for that role sort last.

#### Arguments

* `hints` - Purchase hints to pick from.
* `preferred` - String `preferred` for this call.

#### Returns

`Some(...)` when found / applicable; otherwise `None`.

### format_money_label

```rust
pub fn format_money_label(cents: i64, currency: &str) -> String
```

Formats minor units of `currency` into a storefront-style money label.

#### Arguments

* `cents` - Minor units: cents for most currencies, whole yen for `JPY`.
* `currency` - ISO 4217 currency code.

#### Returns

String result for this operation.

### parse_money_label_to_cents

```rust
pub fn parse_money_label_to_cents(raw: &str) -> Option<i64>
```

Parse `$12.34` / `12.34` / `FREE` into cents.

#### Arguments

* `raw` - String `raw` for this call.

#### Returns

`Some(...)` when found / applicable; otherwise `None`.

### purchase_hints_for

```rust
pub async fn purchase_hints_for(
    registry: &SourceRegistry,
    title: &str,
    author: Option<&str>,
    asin: Option<&str>,
    isbn: Option<&str>,
    region: &str,
) -> Result<Vec<PurchaseHint>, DiscoverError>
```

Look up purchase links via registered
[`bookclerk_source::ContentSource::purchase_hint`](../bookclerk_source/README.md#contentsourcepurchase_hint) (no prices).

Call [`resolve_purchase_hints`](#resolve_purchase_hints) for multi-store + live pricing.

#### Arguments

* `registry` - Configured content-source or integration registry.
* `title` - Display title.
* `author` - String `author` for this call.
* `asin` - Optional Audible / Amazon ASIN.
* `isbn` - Optional ISBN (any punctuation; normalized internally).
* `region` - Marketplace / region code (`us`, `uk`, …).

#### Returns

On success, the inner `Vec<PurchaseHint>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### resolve_purchase_hints

```rust
pub async fn resolve_purchase_hints(
    registry: &SourceRegistry,
    library: Option<&LibraryStore>,
    query: &PurchaseHintsQuery,
    wait: StoreWait,
) -> Result<PurchaseHintsResponse, DiscoverError>
```

Resolve every catalog match and attach live prices (view-time).

One query through [`resolve_purchase_hints_batch`](#resolve_purchase_hints_batch), so a single card
is priced the same way as a page of them: the same lookups, the same
evaluation of title-search records, and the same cache.

#### Arguments

* `registry` - Configured content-source or integration registry.
* `library` - The library whose listing pool places title-search
  records; `None` keeps only records that carry the card's ISBN or ASIN.
* `query` - The card to price.
* `wait` - How long to wait for the slower stores.

#### Returns

On success, the inner `PurchaseHintsResponse` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### resolve_purchase_hints_batch

```rust
pub async fn resolve_purchase_hints_batch(
    registry: &SourceRegistry,
    library: Option<&LibraryStore>,
    queries: &[PurchaseHintsQuery],
    wait: StoreWait,
) -> Vec<Result<PurchaseHintsResponse, DiscoverError>>
```

Resolve many purchase-hint queries at once (order preserved).

What a store answered about a card is kept for a while, so each store is
asked only about the cards it has not answered yet, **once**, through
[`bookclerk_source::ContentSource::purchase_hint_answers`](../bookclerk_source/README.md#contentsourcepurchase_hint_answers), for all of
them together: a store whose catalog prices many products per request
makes one request for a page of cards. A store gets [`BATCH_DEADLINE`]:
one still working then counts as timed out. `wait` says whether the
batch waits that long for it, or answers with the first prices and lets
it go on. A card a store is still working on is not asked about twice.
When the caller stops waiting for the batch, its lookups are cancelled.

A card some store has not answered (timed out, failed, paused, or not
looked up within the guest's own budget) carries what the other stores
said, names that store in `unanswered` and is `incomplete`: the page
shows the prices it has and asks again, which asks only those stores. A
store that asks to slow down
([`bookclerk_source::SourceError::RateLimited`](../bookclerk_storefront/README.md#sourceerror)) is left alone for the
time it said (see [`RATE_LIMIT_FIRST_PAUSE`](#rate_limit_first_pause)).

Each store is asked the strongest way it supports: by the product it
already sells, by the card's exact ISBN or ASIN when it declared that
lookup, else by title. A title search's records are
stored in the listing pool and kept only for the card's recording.

#### Arguments

* `registry` - Configured content-source or integration registry.
* `library` - The library whose listing pool places title-search
  records, keeping those of the card's recording; `None` keeps only
  records that carry the card's ISBN or ASIN.
* `queries` - Batch of purchase-hint queries.
* `wait` - How long to wait for the slower stores.

#### Returns

One result per query, in request order.

### retain_card_recording

```rust
pub async fn retain_card_recording(
    library: &LibraryStore,
    registry: &SourceRegistry,
    query: &PurchaseHintsQuery,
    response: &mut PurchaseHintsResponse,
) -> Result<(), DiscoverError>
```

Drops live purchase hints that sell another recording than the card's.

A store answers a price lookup by searching its catalog, and the host can
only check the answer's title, so a store whose first hit is another
recording of the book (a full-cast dramatisation for a narration) would
price the card with it. The shared listing pool knows which expression
(recording) each listed product is: when it knows the card's own
editions, a hint whose product the pool placed only in other expressions
is dropped, and `best` is picked again. A hint for a product the pool
never listed stays, as does every hint when the pool knows none of the
card's editions.

#### Arguments

* `library` - The library whose listing pool is read.
* `registry` - Storefronts, to name each hint's store by its PluginKey.
* `query` - The card's lookup: its candidate edition and store editions.
* `response` - The resolved hints, filtered in place.

#### Errors

Returns the library read error.

### retain_card_recordings

```rust
pub async fn retain_card_recordings(
    library: &LibraryStore,
    registry: &SourceRegistry,
    queries: &[PurchaseHintsQuery],
    responses: &mut [PurchaseHintsResponse],
) -> Result<(), DiscoverError>
```

[`retain_card_recording`](#retain_card_recording) for a batch of cards, with one pool read.

A batch route checks every card's hints at once: the pool is read once
for all the cards' editions and hints together, instead of once per card
one after another.

#### Arguments

* `library` - The library whose listing pool is read.
* `registry` - Storefronts, to name each hint's store by its PluginKey.
* `queries` - The cards' lookups, in batch order.
* `responses` - Their resolved hints, in the same order, filtered in
  place; a response without a query (or a query without a response) is
  left alone.

#### Errors

Returns the library read error; no response is changed then.

### seed_purchase_hint

```rust
pub fn seed_purchase_hint(
    source: &str,
    product_id: &str,
    title: Option<String>,
    region: &str,
) -> Option<PurchaseHint>
```

Seed a deterministic storefront URL from a known candidate (no remote I/O).

#### Arguments

* `source` - Storefront id or filesystem source path, depending on call site.
* `product_id` - Storefront-native product id.
* `title` - Display title.
* `region` - Marketplace / region code (`us`, `uk`, …).

#### Returns

`Some(...)` when found / applicable; otherwise `None`.

### combine_wishlist_score

```rust
pub fn combine_wishlist_score(taste_score: f64, wish_count: i64) -> f64
```

Combine local recommend taste with a heavy multi-user wishlist boost.

#### Arguments

* `taste_score` - `taste_score` input for this call.
* `wish_count` - Numeric `wish_count` value for this call.

#### Returns

`f64` result.

### listening_engagement

```rust
pub fn listening_engagement(row: &ListeningSignal) -> f64
```

Continuous engagement from a listening progress row (≈0.0–6.0).

**Absolute hours heard** are the primary signal — 50% of a 30‑hour title
(15 h) outweighs 50% of a 3‑hour title (1.5 h). Percent complete is only a
secondary completion bonus, not the main weight.

#### Arguments

* `row` - SeaORM query row to project into an RPC DTO.

#### Returns

`f64` result.

### rank_request_queue_taste

```rust
pub async fn rank_request_queue_taste(
    library: &LibraryStore,
    opts: &RecommendOptions,
) -> Result<Vec<QueueRank>, DiscoverError>
```

Ranks every entry of the shared request queue against **household**
taste, for the `discover_request_queue` job to store.

This ranking is **not** personalized: portal `external_user_id` filters are
ignored so every viewer sees the same shared queue order (the household
library and all listening progress). Every wish names its work, so one
ranking per work matches the entry the read builds.

Only taste is ranked here: the wish-count boost and the wish reasons are
added when the queue is read, from the live counts, so a new wish moves an
entry before the next pass. Entries the library already holds are kept
with `owned` set, so the read can hide them.

#### Arguments

* `library` - Open library store.
* `opts` - Ranking options (embedder, listening filters).

#### Returns

One ranking per merged queue entry (empty when the queue is).

#### Errors

Returns the library read error, or the embedder's open error.

### recommend

```rust
pub async fn recommend(
    library: &LibraryStore,
    registry: &SourceRegistry,
    opts: &RecommendOptions,
) -> Result<Vec<Recommendation>, DiscoverError>
```

Build ranked recommendations for the operator (or a specific external user).

#### Arguments

* `library` - Open library store used for reads/writes.
* `registry` - Configured content-source or integration registry.
* `opts` - Options struct for this operation.

#### Returns

On success, the inner `Vec<Recommendation>` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### recommend_feed

```rust
pub async fn recommend_feed(
    library: &LibraryStore,
    registry: &SourceRegistry,
    opts: &RecommendOptions,
) -> Result<DiscoverFeed, DiscoverError>
```

Personalized Discover feed (Netflix-style shelves) from the same candidate pool.

#### Arguments

* `library` - Open library store used for reads/writes.
* `registry` - Configured content-source or integration registry.
* `opts` - Options struct for this operation.

#### Returns

On success, the inner `crate::shelves::DiscoverFeed` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### read_queue_entry

```rust
pub async fn read_queue_entry(
    library: &LibraryStore,
    named: &QueueEntryRef,
) -> Result<Option<GlobalQueueEntry>, DiscoverError>
```

Finds the entry a client names among those the request queue shows.

The queue is shared by everyone who may read it, so a caller may join
what [`read_request_queue`](#read_request_queue) would show them: an entry with an open wish
that the stored ranking does not hide as already in the library.

#### Arguments

* `library` - Open library store.
* `named` - The entry the client names.

#### Returns

The entry as its open wishes stand, or `None` when the queue does not
show it.

#### Errors

Returns the library read error.

### read_request_queue

```rust
pub async fn read_request_queue(
    library: &LibraryStore,
) -> Result<StoredRequestQueue, DiscoverError>
```

Builds the ranked queue from the open requests and the stored ranking.

An entry with no stored ranking yet (wished since the last pass) is shown
with no taste score, so wish count alone places it until the next pass;
an entry the last pass found in the library is hidden.

#### Arguments

* `library` - Open library store.

#### Errors

Returns the library read error.

### parse_shelf_page_request

```rust
pub fn parse_shelf_page_request(
    shelf_id: &str,
    query: &str,
) -> Result<ShelfPageRequest, ShelfRequestError>
```

Reads a See all request from its shelf id path part and its query string.

The query is `application/x-www-form-urlencoded`. `offset` (default 0,
at most [`SHELF_OFFSET_MAX`](#shelf_offset_max)), `limit` (default [`SHELF_PAGE_DEFAULT`](#shelf_page_default);
0 reads as 1 and anything over [`SHELF_PAGE_MAX`](#shelf_page_max) as that) and `sort`
(default `best`) are each read at most once; other parameters are
ignored.

#### Arguments

* `shelf_id` - The `{shelf_id}` path part, already percent-decoded.
* `query` - The raw query string, without the `?`; empty when absent.

#### Errors

A [`ShelfRequestError`](#shelfrequesterror) naming what is wrong.

### build_discover_feed

```rust
pub fn build_discover_feed(
    recs: &[Recommendation],
    taste: &ShelfTaste,
    per_shelf: usize,
    disabled_shelves: &[String],
) -> DiscoverFeed
```

Partitions scored recommendations into Discover shelves, every title on
one shelf ([`ShelfLayout::partitioned`](#shelflayoutpartitioned)); see [`build_discover_feed_with`](#build_discover_feed_with).

#### Arguments

* `recs` - Scored recommendations to partition into shelves.
* `taste` - Local taste context used to title personalized shelves.
* `per_shelf` - Max items per shelf (clamped).
* `disabled_shelves` - Shelf kind ids the operator has ignored.

#### Returns

`DiscoverFeed` result.

### build_discover_feed_with

```rust
pub fn build_discover_feed_with(
    recs: &[Recommendation],
    taste: &ShelfTaste,
    layout: ShelfLayout,
    previous: &[String],
    disabled_shelves: &[String],
    feeds: &[FeedShelf],
) -> DiscoverFeed
```

Groups scored recommendations into Discover shelves.

Shelves come in a fixed order: the wishlist, the two series shelves,
the subject's wishes, similar taste, authors, narrators, genres, the
genres the stores were browsed by, the store feeds (`feeds`), one shelf
per store, and deals. Each shelf takes, by its own test, the best
titles up to `layout.depth`; the first `layout.first_screen` places of
a row skip titles an earlier row opens with, so the top of the page
never repeats a title, while further places may. A shelf with fewer
than `layout.min_items` titles is left out, except the wishlist and the
series shelves. A wished title shows on the wishlist shelf alone.
Shelves other than the series shelves and the wishlist keep at most
[`SERIES_CAP`](#series_cap) titles of one series; those rotate between series
instead. A feed shelf follows its list instead: in rank order, its
first places may repeat an earlier row's, it keeps titles earlier
shelves took, and no series is capped. Every title not wished appears on the
shelf of the store where it costs the subject least (member price on
stores they have an account with, list price elsewhere, its own store
when no price is known), but for one [`Recommendation::off_taste`](#recommendation),
which only a feed shelf and the rows about a series or person the
subject has show, or [`Recommendation::passed_over`](#recommendation), which the genre
shelves and the similar titles leave out too.

Headings hold still: the authors, narrator, genres and wishes the last
feed showed (`previous`, its shelf ids) keep their shelves while they
stay among the taste's first ten names (a wish while it is
open), unless a new name is 1.25 times heavier.

#### Arguments

* `recs` - Scored recommendations to group into shelves.
* `taste` - Local taste context used to title personalized shelves.
* `layout` - How deep shelves go and how much of each row is fresh.
* `previous` - Shelf ids of the feed this one replaces, in page order.
* `disabled_shelves` - Shelf kind ids the operator has ignored.

#### Returns

`DiscoverFeed` result.

### flatten_feed

```rust
pub fn flatten_feed(feed: &DiscoverFeed, limit: usize) -> Vec<Recommendation>
```

Flatten shelves into a unique score-sorted list (CLI / legacy).

#### Arguments

* `feed` - Discover feed to flatten.
* `limit` - Maximum number of results to return.

#### Returns

Collected results (may be empty).

### hidden_shelves

```rust
pub fn hidden_shelves(disabled: Vec<String>, excluded_sources: &[String]) -> Vec<String>
```

The ignore entries that hide what a person does not want on Discover.

#### Arguments

* `disabled` - The shelves they turned off.
* `excluded_sources` - The stores they leave out of Discover, by
  storefront id.

#### Returns

`disabled`, and for each left-out store `feed:<store>`, which
[`shelf_is_disabled`](#shelf_is_disabled) matches to every shelf of that store's feeds.

### order_shelf

```rust
pub fn order_shelf(items: &mut [Recommendation], sort: ShelfSort)
```

Orders `items` (a shelf, best first) by `sort`. Titles that tie, or
that lack what `sort` compares, keep the shelf's order.

### reopen_first_screens

```rust
pub fn reopen_first_screens(feed: &mut DiscoverFeed)
```

Gives the first [`FIRST_SCREEN`](#first_screen) places of each shelf of `feed` back to
titles no earlier shelf opens with, after cards were dropped from the
stored shelves (a patron's scope).

Follows the rule the ranking applied: the wishlist and the store feed
shelves (`feed:…`, in their list's rank order) keep their order,
another shelf opens with its fresh titles and keeps the rest after
them, or keeps only its fresh titles when it has fewer than a first
screen of them. Shelves left empty are dropped.

#### Arguments

* `feed` - A filtered stored feed, shelves in page order.

### shelf_is_disabled

```rust
pub fn shelf_is_disabled(shelf_id: &str, disabled: &[String]) -> bool
```

Whether `shelf_id` matches an ignore entry (exact, kind prefix, or `from_store`).

#### Arguments

* `shelf_id` - Shelf id to test against the ignore list.
* `disabled` - Ignore-list entries from user preferences.

#### Returns

`true` when the predicate holds.

### shelf_kind_catalog

```rust
pub fn shelf_kind_catalog() -> Vec<ShelfKindInfo>
```

Shelf kinds Discover can emit (for config / UI ignore lists).

### taste_alike

```rust
pub fn taste_alike(one: &SemanticProfile, other: &SemanticProfile) -> Option<MatchPercent>
```

How alike two tastes are, in percent: 100 for two tastes with the same
interests, 0 for two with none in common.

Each taste is measured against the other, interest by interest, on the
scales books are matched by ([`SemanticProfile::fit`](#semanticprofilefit)). What the two fit
each other is then told as a part of what they fit themselves, since even
a taste's own interests do not all count in full for it. The order of
the two does not matter.

#### Arguments

* `one` - A profile as stored, without what its person asked of its
  interests: that is a wish for the future, not what they like.
* `other` - The other person's, likewise.

#### Returns

`None` when the tastes are of different embedding spaces, or one of them
has too few works of its person's own to say who they are.

### axis_centroid

```rust
pub fn axis_centroid(members: &[(f64, &[f32])]) -> Option<Vec<f32>>
```

Where a group of works points: the weighted mean of their vectors,
each first scaled to length 1 so a long vector counts no more than a
short one. Not unit length itself.

#### Arguments

* `members` - Each work's weight and vector. Vectors of another
  length than the first, or of no length, are left out.

#### Returns

`None` when no member has a direction and a weight.

### cluster

```rust
pub fn cluster(seeds: &[AxisSeed]) -> Vec<Vec<usize>>
```

Splits the seed works of a taste into groups that sit together in the
embedding space.

The works are grouped by meaning alone: how much a work counts decides
which works are grouped when there are too many and where an axis
points afterwards ([`axis_centroid`](#axis_centroid)), never which group a work joins,
so a few heavy works do not pull unlike ones in with them. What the
works all share is taken out first (their plain mean), so themes sit
apart.

Nothing is left to chance, so the same taste gives the same groups,
and a taste whose vectors move a little keeps them:

1. The two most alike groups are joined again and again, from every
   work on its own (`splits`). That gives one way to split the works
   into each number of groups from two to [`MAX_TASTE_AXES`](#max_taste_axes) (fewer
   when there are not [`AXIS_MIN_WORKS`](#axis_min_works) works for each).
2. Each split is settled: works move to the group they are most like,
   and a group left with one work is dissolved (`settle`).
3. The split whose groups hold together best is kept (`cohesion`);
   of two that hold as well, the one with fewer groups. A larger taste
   then keeps a split with more groups instead, up to what a taste of
   that many works reads as (`wanted_axes`: one per
   `WORKS_PER_AXIS` works, two to [`MAX_TASTE_AXES`](#max_taste_axes)), the most
   groups that still hold at least `AXIS_COHESION_SLACK` as well as
   the best. A small taste with one clear leaning is two groups, not
   three made up to fill a chart, and a library of a hundred books
   shows more than three leanings when its works split that way. Works
   that do not split at all (under `GROUPING_MIN_COHESION`), or fewer
   than four of them, are one group.

#### Arguments

* `seeds` - The seed works. Only the [`MAX_AXIS_SEEDS`](#max_axis_seeds) heaviest are
  grouped; a work without a direction, or whose vector differs in
  length from the heaviest work's, is left out.

#### Returns

The groups as positions in `seeds`, the group with the most weight
first and each group's heaviest work first. Empty when fewer than
[`AXIS_MIN_WORKS`](#axis_min_works) works have a vector.

### genre_paths

```rust
pub fn genre_paths(genres: &str) -> Vec<String>
```

Every rung of every ladder of a work's genre line as a path (the
rung above it, " > ", its key; its key alone at the top), each once,
without the rungs that say only that it is a book or fiction. What
a radar matches a book's [`narrowest_genres`](#narrowest_genres) against.

#### Arguments

* `genres` - As [`genre_rungs`](#genre_rungs) takes it.

### genre_rungs

```rust
pub fn genre_rungs(genres: &str) -> Vec<GenreRung>
```

The genre labels of a work's genre line that say what it is about,
each once, with the rungs above each ([`GenreRung`](#genrerung)). Labels that say
only that it is a book or fiction ("Fiction", "Literary Fiction") are
left out.

#### Arguments

* `genres` - The work's genres, categories or subjects as one line:
  ladders split by `;`, rungs by `>`, or labels split by commas.

### name_axes

```rust
pub fn name_axes(groups: &[Vec<usize>], books: &[AxisBook]) -> Vec<String>
```

Names each group of a taste by what its works share and the person's
other works lack.

A name is a genre label, a series, or a phrase of two to four words
from the works' descriptions. Its distinctiveness is the share of the
group's works that carry it less the share of the other groups' works
that do, each work counted by its weight, so the works that make the
axis name it and not the light ones that sit with them, and only works
that carry a name of that kind at all counted, and those at least
half of the group's weight; the most distinctive names the group, a genre or series
winning over a phrase unless the phrase is clearly more distinctive
(`PHRASE_HANDICAP`), and among names about as distinctive as the best
the one with the most words, so a longer phrase wins over the shorter
one inside it. A genre that qualifies, and that the person's other
works carry at least as much as the group's do, gives way to a
narrower genre under it in a store's ladder that qualifies too and
carries at least `NARROWER_NAME_SHARE` of its weight in the group,
so an axis of technothrillers is "Technothrillers" and not the
"Thriller & Suspense" a store files every thriller under, while an
axis of most of the person's mysteries keeps "Mystery, Thriller &
Suspense". A group with nothing distinctive enough is named after its first
work, "Like *title*". No two groups share a name.

#### Arguments

* `groups` - The groups, each a list of positions in `books`, the
  work that best stands for the group first.
* `books` - What is known of each work.

#### Returns

One name for each group, in the order of `groups`.

### narrowest_genres

```rust
pub fn narrowest_genres(genres: &str) -> Vec<GenreRung>
```

The narrowest of a work's genre labels: the last kept rung of each of
its ladders, each once, in the order the line names them, with
`above` the rungs over it in that ladder.

#### Arguments

* `genres` - As [`genre_rungs`](#genre_rungs) takes it.

### taste_fit

```rust
pub fn taste_fit(fits: impl IntoIterator<Item = f32>) -> f32
```

How well a book fits a whole taste, from its fit on each axis: its
best one.

A taste is several leanings, and a book that suits one of them well is
a good suggestion. Adding the fits of further axes was measured
against this on the evaluation's tastes (`taste_eval`): with the best
axis in full, the second at half and the third at a quarter, the ten
best books were as relevant (NDCG 0.970 against 0.971), but a taste's
small interest was among them in 58 of 100 tastes against 83, because
a book that half fits two parts of the large interest then passes a
book that fully fits the small one.

#### Returns

0 to 1.

### broad_split

```rust
pub fn broad_split(centres: &[Vec<f32>], masses: &[f64]) -> Vec<usize>
```

Joins fine interests into broad groups: the merge step on where they
point, then, of its splits into up to [`MAX_TASTE_AXES`](#max_taste_axes) groups with
each group lighter than one in twenty of the weight folded into
the group it is most like, the one of at least `BROAD_LEAST` (3)
groups that holds together best (the silhouette, an interest alone
counting 0). When no split keeps three groups of that weight, the
splits are taken unfolded. Three interests or fewer are each a group.

#### Arguments

* `centres` - Where each fine interest points, any length.
* `masses` - How much each interest weighs, in the order of
  `centres`; an interest without one weighs nothing.

#### Returns

A group number per interest, consecutive from 0 in the order of the
interests: the group of the first interest is 0.

### interests

```rust
pub fn interests(seeds: &[AxisSeed], previous: Option<&[Vec<f32>]>) -> Vec<Vec<usize>>
```

Splits the seed works of a taste into fine interests.

#### Arguments

* `seeds` - The seed works; a work without a direction, or whose vector
  differs in length from the heaviest work's, is left out.
* `previous` - Where the stored interests point (in the seeds' space,
  any length), which the build starts from; `None` for a first build.

#### Returns

The groups as positions in `seeds`, as [`crate::taste_axes::cluster`](#cluster)
gives them: the group with the most weight first, each group's
heaviest work first, every group of at least [`AXIS_MIN_WORKS`](#axis_min_works) works.
Empty when fewer than [`AXIS_MIN_WORKS`](#axis_min_works) works have a vector.

### stored_profile

```rust
pub async fn stored_profile(
    library: &LibraryStore,
    subject: &DiscoverSubject,
) -> Result<Option<StoredProfile>, DiscoverError>
```

The profile stored with `subject`'s taste.

Reads only what a candidate fetch or a ranking stored. A taste past
its age is still read: a profile a day old is better than none, and
the next fetch replaces it.

#### Returns

`None` when the subject has no stored taste.

#### Errors

Returns the library read error.

### vector_stamp

```rust
pub fn vector_stamp(vector: &[f32]) -> String
```

A short stamp of one vector: 12 hex characters of the SHA-256 of its
components' bytes. Two vectors with the same stamp are the same
vector; a work embedded again from changed text has another.

### check_title_meta_query

```rust
pub fn check_title_meta_query(query: &TitleMetaQuery) -> Result<(), TitleMetaQueryProblem>
```

Checks a title-meta query from a client before it is resolved.

#### Errors

Returns [`TitleMetaQueryProblem::TooManyStoreEditions`](#titlemetaqueryproblem) when the query
names more than [`TITLE_META_MAX_STORE_EDITIONS`](#title_meta_max_store_editions) editions, and
[`TitleMetaQueryProblem::NothingToLookUp`](#titlemetaqueryproblem) when its title, ASIN and ISBN
are all blank.

### plan_found_cover

```rust
pub fn plan_found_cover(
    products: &[(String, String)],
    cover_url: Option<&str>,
    cover_ids: &[&str],
) -> Option<FoundCoverPlan>
```

Decides where a cover a title-meta lookup found may be kept.

The query's products come from the client and the answer's ids and
cover from metadata providers, so a found cover is kept only when it is
an `https://` URL, and only on a product whose id (ignoring ASCII case
and surrounding space) is an id of the record the cover came from
([`TitleMeta::cover_ids`](#titlemetacover_ids)). A query cannot pin one title's cover on
another title's listing.

#### Arguments

* `products` - The query's products ([`title_meta_products`](#title_meta_products)).
* `cover_url` - The cover the lookup found.
* `cover_ids` - The ids of the book the cover shows
  ([`TitleMeta::cover_ids`](#titlemetacover_ids)).

#### Returns

The cover and the products it may be kept on, or `None` when it may be
kept nowhere.

### plan_title_meta_fill

```rust
pub fn plan_title_meta_fill<S>(
    query: &TitleMetaQuery,
    resolve: impl Fn(&str) -> Option<S>,
    isbn_stores: impl IntoIterator<Item = S>,
    lookups: impl Fn(&S) -> FillStoreLookups,
) -> Vec<(S, FillLookup)>
```

Plans the catalog-detail lookups that can fill `query`, in the order to
try them.

Each listing store that declared `detailByProductId` comes first, by its
own product id (in the query's edition order, at most two), then each
store in `isbn_stores` that declared `detailByIsbn`, by the title's ISBN
(or an ISBN-shaped ASIN). A store already asked for the same id is
skipped, and the plan holds at most three lookups. Reads only declared
capabilities, so no guest is woken to plan.

#### Arguments

* `query` - The title-meta query, already checked.
* `resolve` - Finds the store an edition names by its source id.
* `isbn_stores` - The stores that may be asked by ISBN, in order.
* `lookups` - What a store declared.

#### Returns

The stores to ask, each with the lookup to make.

### resolve_title_meta

```rust
pub async fn resolve_title_meta(
    query: &TitleMetaQuery,
    providers: Arc<dyn MetadataProviders>,
    sources: Option<&SourceRegistry>,
) -> Result<Option<TitleMeta>, DiscoverError>
```

Resolve public metadata for a title detail dialog.

When `sources` is provided, sparse Audible/Audnexus results are gap-filled
from storefront [`bookclerk_source::ContentSource::catalog_detail`]: the
listing stores that declared `detailByProductId`, then the stores that
declared `detailByIsbn`.

#### Arguments

* `query` - Query vector or free-text search string.
* `providers` - Deployed metadata providers asked for records.
* `sources` - String `sources` for this call.

#### Returns

On success, the inner `Option<TitleMeta>` value (see
[`resolve_title_meta_answer`](#resolve_title_meta_answer) for how long it is cached).

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### resolve_title_meta_answer

```rust
pub async fn resolve_title_meta_answer(
    query: &TitleMetaQuery,
    providers: Arc<dyn MetadataProviders>,
    sources: Option<&SourceRegistry>,
) -> TitleMetaAnswer
```

Resolve public metadata for a title, saying whether the answer is final.

A settled answer (every provider and planned store answered) is cached
for six hours, a miss included. An unsettled one (a provider or store
failed, the store fill timed out, the rating fetch failed, or the
resolve errored) is still returned but cached only for
[`TITLE_META_RETRY_TTL`](#title_meta_retry_ttl), so a transient failure is retried soon
instead of hiding the title's details for hours.

#### Arguments

* `query` - The title to describe.
* `providers` - Deployed metadata providers asked for records.
* `sources` - The deployed storefronts, for gap-filling from their
  catalogs.

#### Returns

The metadata (or `None`) and its [`Settlement`](#settlement); a failed resolve is an
unsettled `None`.

### resolve_title_meta_batch

```rust
pub async fn resolve_title_meta_batch(
    queries: &[TitleMetaQuery],
    max_concurrent: usize,
    providers: Arc<dyn MetadataProviders>,
    sources: Option<&SourceRegistry>,
) -> Vec<Result<TitleMetaAnswer, DiscoverError>>
```

Resolve many title-meta queries with bounded concurrency (order preserved).

At most `max_concurrent` queries run at once, and each finished query
frees its slot for the next one at once (no query waits for the slowest
of a group). The batch answers within [`TITLE_META_BATCH_DEADLINE`](#title_meta_batch_deadline).

#### Arguments

* `queries` - Batch of title-meta queries.
* `max_concurrent` - Most queries resolving at once (clamped to 1..=8).
* `providers` - Deployed metadata providers asked for records.
* `sources` - The deployed storefronts, for gap-filling from their
  catalogs.

#### Returns

One answer per query, in order, each with its [`Settlement`](#settlement). A query
that failed, was cancelled or did not finish by the deadline is an
error.

### resolve_title_reviews

```rust
pub async fn resolve_title_reviews(
    query: &TitleReviewsQuery,
) -> Result<TitleReviewsPage, DiscoverError>
```

Resolve one page of Audible customer reviews for infinite scroll.

#### Arguments

* `query` - Query vector or free-text search string.

#### Returns

On success, the inner `TitleReviewsPage` value.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### resolve_title_sample

```rust
pub async fn resolve_title_sample(
    query: &TitleMetaQuery,
    sources: &SourceRegistry,
    usable: fn(&str) -> bool,
) -> Option<String>
```

The public audio sample a storefront offers for a title, for the
"Play sample" control of a title's details.

Asks the same stores, in the same order, as the title-meta store fill
([`plan_title_meta_fill`](#plan_title_meta_fill)): the listing stores that declared
`detailByProductId` by their own product ids, then the stores that
declared `detailByIsbn` by the title's ISBN. The first catalog record
with a `sample_url` wins; a store that fails is skipped, and the calls
together stop after ten seconds. A URL is cached for six hours only when
it is the first store's answer in that order, and is checked against
`usable` again on every hit; a miss is cached only when every store
answered and none offered a sample at all. A timeout, a failed store or
a URL `usable` refused leaves nothing cached (a later store's URL is
still returned), so callers with different rules never see each
other's choice.

#### Arguments

* `query` - The title, as the details dialog sends title-meta.
* `sources` - Loaded storefronts.
* `usable` - Whether the caller can serve a sample URL (for the
  daemon, one it can sign into a path); a record whose URL is not
  usable is passed over for the next store's.

#### Returns

The sample's URL as the store gave it; the caller signs it into a
same-origin path and never hands it to a client. `None` when no store
offered a usable one.

### title_meta_products

```rust
pub fn title_meta_products(
    query: &TitleMetaQuery,
    plugin_key: impl Fn(&str) -> Option<String>,
) -> Vec<(String, String)>
```

The `(plugin key, product id)` pairs a title-meta query's store editions
name, in edition order.

Source and product id are trimmed and an edition missing either is
skipped. Listings are stored under their storefront's plugin key, which
a plugin installed from a path does not share with its id, so
`plugin_key` maps a source id to its key; a source it does not know
keeps its id.

#### Arguments

* `query` - The title-meta query, already checked.
* `plugin_key` - The plugin key of a deployed storefront, by source id.

#### Returns

The products, one per usable edition.

### plan_title_ratings

```rust
pub fn plan_title_ratings(found: Vec<SourceRating>) -> TitleRatings
```

Turns what the sources answered into the ratings to show.

A rating is kept when its overall score is finite, above 0 and at most
5, and at least one person gave it. A part score or review count that is
not usable is dropped alone. The first rating of a source wins, so
callers list the answer they trust most first.

#### Arguments

* `found` - The answers, best first for each source.

#### Returns

At most sixteen ratings, one per source, the most rated first
and equals by source id.

### resolve_title_ratings

```rust
pub async fn resolve_title_ratings(
    query: &TitleMetaQuery,
    providers: Arc<dyn MetadataProviders>,
    sources: Option<&SourceRegistry>,
) -> TitleRatings
```

What each store and book site rates a title.

The sources are asked at the same time and share six seconds;
one that fails or is late is missing from the answer, which is then
asked again after [`TITLE_META_RETRY_TTL`](#title_meta_retry_ttl) instead of six hours.

#### Arguments

* `query` - The title, already checked
  ([`crate::check_title_meta_query`](#check_title_meta_query)).
* `providers` - Deployed metadata providers.
* `sources` - The deployed storefronts.

#### Returns

The ratings, empty when no source rates the title. A provider is named
by its PluginKey; the daemon puts its id and name in place.

### pool_wish_editions

```rust
pub async fn pool_wish_editions(
    library: &LibraryStore,
    registry: &SourceRegistry,
    editions: &[(String, String)],
    hints: &[PurchaseHint],
    region: &str,
) -> Vec<PooledEdition>
```

Asks each store about the editions a wish names and records the answers
in the shared pool.

Editions are looked up concurrently, each within
`EDITION_LOOKUP_TIMEOUT`. An edition whose store is not deployed, does
not answer in time, fails or does not know the product is left out: the
wish is still saved, with that edition's row naming no listing. Server
side purchase hints for the same editions add the member price they
quote to the pooled listing, since they also come from the store.

#### Arguments

* `library` - The library whose pool records the listings.
* `registry` - The deployed storefronts.
* `editions` - `(source, product_id)` pairs, in the wish's order; blank
  and repeated pairs are skipped, and at most [`MAX_WISH_EDITIONS`](#max_wish_editions) are
  asked about.
* `hints` - Purchase hints the server resolved for the wish.
* `region` - The marketplace the stores are asked about.

#### Returns

One entry per edition the pool now holds, in the order given.

### record_wish_member_offers

```rust
pub async fn record_wish_member_offers(
    library: &LibraryStore,
    pooled: &[PooledEdition],
    hints: &[PurchaseHint],
)
```

Stores the member prices `hints` quote for editions already pooled.

[`pool_wish_editions`](#pool_wish_editions) records these itself when it is given the hints;
a wish that looks its named editions up at the same time as the prices
calls this once both are in.

#### Arguments

* `library` - The library whose pool holds the listings.
* `pooled` - The pooled editions, as [`pool_wish_editions`](#pool_wish_editions) returned them.
* `hints` - The purchase hints the server resolved for the wish.

## Type aliases

### SharedEmbedder

```rust
pub type SharedEmbedder = Arc<Mutex<Box<dyn Embedder>>>;
```

An embedder several rankings share, one call at a time.

## Constants

### FILL_PAGE_SIZE

```rust
pub const FILL_PAGE_SIZE: u32 = 50;
```

Books asked for per listing page.

### MAX_FILL_PAGES

```rust
pub const MAX_FILL_PAGES: u32 = 10;
```

Most pages one target is listed through in one fill: 500 books, more
than any series and most authors.

### RELATED_LIMIT

```rust
pub const RELATED_LIMIT: usize = 24;
```

Most related titles kept for one listing.

### RELATED_MAX_AGE

```rust
pub const RELATED_MAX_AGE: TimeDelta = _;
```

How long a related list read by the catalog fill stands in for asking
the store: Discover's fetch answers a seed from the pool while its list
is younger than this (the fill reads each list again once it is 30 days
old).

### AUDIBLE_RETRY_AFTER

```rust
pub const AUDIBLE_RETRY_AFTER: Duration = _;
```

How long an edition no Audible title matched waits before the catalog is
searched for it again (7 days), since Audible may list it later.

### EMBED_PAGE_WORKS

```rust
pub const EMBED_PAGE_WORKS: u64 = 128;
```

Works read per page by [`embed_dirty_works`](#embed_dirty_works); also the most texts one
embedder call receives.

### EMBED_TEXT_FORMAT

```rust
pub const EMBED_TEXT_FORMAT: u32 = 4;
```

Version of how a book's vector is made: which fields its text holds,
in what order, how much of the description, and how the model's
answers for the text and for the kind are put together. A vector is
comparable only with vectors made the same way, so a taste profile
records this beside its model and revision
(`ProfileSpace`). Raise it with any change to
[`embed_text`](#embed_text), [`KindPlan`](#kindplan) or the kind's weight.

Format 3 left authors and series out of a book that has genres or a
description. Format 4 embeds the whole description, in pieces
(`CHUNK_MARK`), where format 3 kept its first 1,200 characters.

### LOCAL_HASH_DIMENSIONS

```rust
pub const LOCAL_HASH_DIMENSIONS: usize = 384;
```

Numbers in one hash vector.

### MODEL_LOCAL_HASH_V1

```rust
pub const MODEL_LOCAL_HASH_V1: &str = "local-hash-v1";
```

Model id stored beside hash vectors. They are never compared with a
model's vectors.

### NARRATIVE_WEIGHT

```rust
pub const NARRATIVE_WEIGHT: f32 = 0.5;
```

How much a work's plot summary counts in its vector against its own
text, both at length 1 (`with_narrative`). Half: the summary says
what happens in the book, which a store's blurb mostly does too, so it
sharpens the vector without drowning the genres and the blurb. Not yet
measured on the taste evaluation (`docs/internals/taste-evaluation.md`).

### OLD_SPACE_MAX_AGE

```rust
pub const OLD_SPACE_MAX_AGE: Duration = _;
```

How long the vectors of a space the library left are kept after their
last write, so a node still on that space does not lose its work.

### TEXT_VECTOR_MAX_AGE

```rust
pub const TEXT_VECTOR_MAX_AGE: Duration = _;
```

How long a text vector may go unused before it is pruned.

### DEFAULT_MAX_REQUESTS_PER_RUN

```rust
pub const DEFAULT_MAX_REQUESTS_PER_RUN: usize = 25;
```

Default cap on provider asks in one run.

### METADATA_ENRICH_SOURCE_PREFIX

```rust
pub const METADATA_ENRICH_SOURCE_PREFIX: &str = "metadata:";
```

`enrich_source` prefix marking a title filled by a metadata provider; the
provider's plugin key follows it.

### PASSAGE_BATCH_WORKS

```rust
pub const PASSAGE_BATCH_WORKS: u64 = 8;
```

Works one batch asks about. Providers answer one work per call, and the
`wikipedia` plugin paces its own requests, so a batch is a few minutes
at most.

### PERSON_BATCH

```rust
pub const PERSON_BATCH: u64 = 8;
```

People one batch asks about. Providers answer one person per call and
pace their own requests, so a batch is a few minutes at most.

### FEED_CALL_MAX_AGE

```rust
pub const FEED_CALL_MAX_AGE: Duration = _;
```

How long a store feed's cached answer is kept: the longest refresh
interval honoured (30 days) plus the shelf grace (48 hours), so
pruning never drops an answer Discover may still reuse or show. The sum
is checked in a test.

### HOUSEHOLD_BLEND_WEIGHT

```rust
pub const HOUSEHOLD_BLEND_WEIGHT: f64 = 0.5;
```

The most a household book counts in a member's taste while it blends
in, relative to one of their own ([`household_blend_weight`](#household_blend_weight)).

### OWN_TASTE_THRESHOLD

```rust
pub const OWN_TASTE_THRESHOLD: usize = 5;
```

Books and listens of their own a subject needs before the household's
books stop blending into their taste.

### RANKING_POLICY_VERSION

```rust
pub const RANKING_POLICY_VERSION: u32 = 6;
```

Version of the rules a ranking scores by beside the profile: how
evidence becomes seed weights, the library's share, what a low rating
does, what a candidate's genres add, which languages the reader listens
in, how a dramatisation counts and how a shelf's row is shared between
interests. Part of a taste's input digest, so a
release that weighs evidence another way builds every taste again.

### STARTER_GENRES

```rust
pub const STARTER_GENRES: [&str; 6] = _;
```

Genres browsed for a thin taste, in the order the stores are asked (the
call budget may stop before the end).

### STARTER_GENRE_MIN_SEEDS

```rust
pub const STARTER_GENRE_MIN_SEEDS: usize = 5;
```

Seeds below which a fetch also browses each store's [`STARTER_GENRES`](#starter_genres),
so a new library still gets shelves.

### STORE_CALL_MAX_AGE

```rust
pub const STORE_CALL_MAX_AGE: Duration = _;
```

How long a cached storefront answer is reused (the daily refresh).

### STORE_CALL_TIMEOUT

```rust
pub const STORE_CALL_TIMEOUT: Duration = _;
```

Longest one storefront call may take before its store moves on.

### STORE_FETCH_DEADLINE

```rust
pub const STORE_FETCH_DEADLINE: Duration = _;
```

How long one store may keep starting new calls in a fetch.

A store that is slow on every call stops asking once this has passed
and saves what it has, so it delays the subject's ranking by at most
this plus one [`STORE_CALL_TIMEOUT`](#store_call_timeout).

### BATCH_DEADLINE

```rust
pub const BATCH_DEADLINE: Duration = _;
```

Longest a batch waits for its lookups before answering with what has
resolved. Under the daemon's 25 s route budget, so a slow store never
turns a page of cards into one failed request.

### BREAKER_OPEN_FOR

```rust
pub const BREAKER_OPEN_FOR: Duration = _;
```

How long a tripped store is skipped. After that, lookups ask it again,
and [`BREAKER_TRIP_TIMEOUTS`](#breaker_trip_timeouts) more timeouts in a row pause it again.

### BREAKER_TRIP_TIMEOUTS

```rust
pub const BREAKER_TRIP_TIMEOUTS: u32 = 3;
```

Timeouts in a row after which a store's price lookups are skipped.

### FIRST_PRICES_WAIT

```rust
pub const FIRST_PRICES_WAIT: Duration = _;
```

How long a batch waits for every store once it has a price to show. Long
enough for a store that is merely not the first, short enough that a page
does not wait for the slowest one.

### RATE_LIMIT_FIRST_PAUSE

```rust
pub const RATE_LIMIT_FIRST_PAUSE: Duration = _;
```

How long a store that asked to slow down without saying for how long
is left alone the first time; each repeat doubles it.

### RATE_LIMIT_MAX_PAUSE

```rust
pub const RATE_LIMIT_MAX_PAUSE: Duration = _;
```

Longest pause a rate limit can grow to by doubling, and the most a
store's own `Retry-After` is honored for.

### WISH_COUNT_WEIGHT

```rust
pub const WISH_COUNT_WEIGHT: f64 = 40.0;
```

Per open wish on the global queue. Large enough that multi-user demand
dominates typical local taste scores (~1–25) while recommend signals still
order titles that share the same wish count.

### REQUEST_QUEUE_MAX_AGE

```rust
pub const REQUEST_QUEUE_MAX_AGE: Duration = _;
```

How old the stored ranking may get before a read asks for a new pass,
so taste changes no event announces (a book removed, a rating edited)
still reach the queue within a day.

### SHELF_ID_MAX_BYTES

```rust
pub const SHELF_ID_MAX_BYTES: usize = 200;
```

Longest shelf id, in bytes. Ids are short slugs (`author:ada-author`,
`starter_genre:fantasy`); a heading's slug is cut well below this.

### SHELF_OFFSET_MAX

```rust
pub const SHELF_OFFSET_MAX: usize = 10_000;
```

Largest `offset` accepted. A stored shelf holds at most
[`crate::SHELF_DEPTH`](#shelf_depth) titles, so anything past this is a mistake.

### SHELF_PAGE_DEFAULT

```rust
pub const SHELF_PAGE_DEFAULT: usize = 48;
```

Titles a See all page holds when `limit` is absent.

### SHELF_PAGE_MAX

```rust
pub const SHELF_PAGE_MAX: usize = 96;
```

Most titles one See all page holds; a larger `limit` is cut to it.

### FIRST_SCREEN

```rust
pub const FIRST_SCREEN: usize = 6;
```

Leading cards of a row that no row above it opens with, so the first
screen of the page never shows one title twice. Past them a row may
repeat titles other rows hold.

### MIN_ROW_ITEMS

```rust
pub const MIN_ROW_ITEMS: usize = 8;
```

Fewest cards a shelf needs to be shown at all (the wishlist and the two
series shelves are shown with fewer).

### ROW_LEN

```rust
pub const ROW_LEN: usize = 20;
```

Cards a Discover row shows before its See all tile.

### SERIES_CAP

```rust
pub const SERIES_CAP: usize = 2;
```

Most titles of one series on a shelf that is not about series, so one
long series cannot crowd the others out.

### SHELF_DEPTH

```rust
pub const SHELF_DEPTH: usize = 200;
```

Most items a shelf keeps for its See all page, best first.

### STORED_FEED_FORMAT

```rust
pub const STORED_FEED_FORMAT: u32 = 4;
```

Format of the stored feed this release writes and reads.

A stored feed with another format (or none: the full cards an older
release stored) does not decode, counts as missing and is ranked again.

### AXIS_MIN_WORKS

```rust
pub const AXIS_MIN_WORKS: usize = 2;
```

Fewest works on an axis. One book is a book, not a leaning.

### MAX_AXIS_SEEDS

```rust
pub const MAX_AXIS_SEEDS: usize = 400;
```

Most seed works grouped, heaviest first. Bounds the grouping and the
stored cell for a library of many thousands of works.

### MAX_TASTE_AXES

```rust
pub const MAX_TASTE_AXES: usize = 6;
```

Most axes a taste has. More wedges than this are too thin to read on a
radar or to touch on a phone.

### MIN_TASTE_AXES

```rust
pub const MIN_TASTE_AXES: usize = 1;
```

Fewest axes a taste has. A handful of books that all sit together are
one axis: a ranking still measures against it, with the axis's own
scale deciding what is close, though it takes [`RADAR_MIN_AXES`](#radar_min_axes) to
draw a shape.

### RADAR_MIN_AXES

```rust
pub const RADAR_MIN_AXES: usize = 3;
```

Fewest axes that make a shape on a radar; a taste with fewer is shown
as a row for each axis.

### WISH_SEED_WEIGHT

```rust
pub const WISH_SEED_WEIGHT: f64 = 1.5;
```

What an open wish weighs as a seed. More than a book that is only in
the library (0.5, less still when it is the household's), less than a
book the person finished (3) or rated four stars or more (2): a wish
says "I want this", a finish says "I read all of it".

### MAX_FINE_INTERESTS

```rust
pub const MAX_FINE_INTERESTS: usize = 30;
```

Most fine interests a taste has. A ranking scores a book against each;
past this, interests are split finer than a person's books tell apart.

### CALIBRATION_VERSION

```rust
pub const CALIBRATION_VERSION: u32 = 4;
```

Version of how an axis is calibrated: which statistics of the taste's
works make its scale. Part of a profile's identity, so a release that
calibrates another way builds profiles again instead of reading old
scales as its own. 2: from the seed works alone, where 1 measured
against a corpus of invented books. 3: the lower end at least
`SEED_AXIS_BAND` below halfway between the axis's own works and where a
further book of their kind is expected, where 2 measured it from the
works alone. 4: the works of sibling interests (whose centre reads as
a further book of the axis's kind) no longer set the lower end
(`ScaleFloor::NotSiblings`).

### IMPORTANCE_LEAST

```rust
pub const IMPORTANCE_LEAST: f32 = 0.25;
```

The least a person's choice can make an axis count
([`ProfileAxis::importance`](#profileaxis)).

### IMPORTANCE_MOST

```rust
pub const IMPORTANCE_MOST: f32 = 2.0;
```

The most a person's choice can make an axis count: a ranking's score
for similarity then reaches at most twice what the profile alone gives.

### MAX_PROFILE_SEEDS

```rust
pub const MAX_PROFILE_SEEDS: usize = 10_000;
```

The most seed works a profile is built from: the heaviest. Every work
of a taste counts up to it; past it, the lightest are left out.
Measured (`taste_eval_grouping`): a profile of 5,000 works builds in
0.7 to 1.2 seconds and ranks as well as one of 400.

### SEMANTIC_PROFILE_FORMAT

```rust
pub const SEMANTIC_PROFILE_FORMAT: u32 = 1;
```

Format of the stored profile this release writes and reads. A profile
of another format does not decode and the taste is built again.

### TITLE_META_BATCH_DEADLINE

```rust
pub const TITLE_META_BATCH_DEADLINE: Duration = _;
```

Longest a title-meta batch waits before answering with what resolved.

A query still working then answers as failed (the route shows no
metadata for it, and the browser asks again later), and keeps running in
the background so its answer is cached for that next ask (briefly, when
it ends unsettled; see [`Settlement`](#settlement)).

### TITLE_META_MAX_STORE_EDITIONS

```rust
pub const TITLE_META_MAX_STORE_EDITIONS: usize = 16;
```

Most store editions one title-meta query may name; the API rejects more
(keep [`TitleMetaQuery::store_editions`](#titlemetaquery)'s doc in step).

### TITLE_META_RETRY_TTL

```rust
pub const TITLE_META_RETRY_TTL: Duration = _;
```

How long an unsettled title-meta answer is remembered before the
providers and stores are asked again.

Short, so a failed or slow store or provider is retried within a minute,
yet long enough that a title asked about repeatedly (each card of a
shelf, the dialog, a batch's late query) costs a failing store at most
one call a minute.

### MAX_WISH_EDITIONS

```rust
pub const MAX_WISH_EDITIONS: usize = 8;
```

Most store editions looked up for one wish. A wish names a few; the cap
bounds what a crafted request can make the server fetch.
