This document lists all known areas where the in-memory emulator differs from real Azure Cosmos DB. These are documented so you can make informed decisions about which behaviours matter for your tests.

For a full list of supported features, see [Features](Features). For a side-by-side comparison with the official Microsoft emulator, see [Feature Comparison](Feature-Comparison-With-Alternatives). For SQL function coverage, see [SQL Queries](SQL-Queries).

## Limitations

| Area | Status | Notes |
|------|--------|-------|
| Spatial functions | ⚠️ Approximations | All 6 functions implemented with real geometry (haversine, point-in-polygon, spherical excess); results may differ slightly from Cosmos DB. See [SQL Queries — Geospatial](SQL-Queries#geospatial-functions) |
| Analytical store (Synapse) | ❌ Not simulated | OLAP context not available |
| IndexingPolicy | ⚠️ Stub | Accepted and stored but doesn't affect query performance |
| TTL eviction | ⚠️ Lazy | Expired items removed on next read/query/write, not proactively. TTL-triggered evictions do not produce change feed events. Supports container-level `DefaultTimeToLive`, per-item `_ttl` override, and `_ttl = -1` (never expire). See [Features — TTL](Features#ttl--expiration) |
| Resource IDs | ⚠️ Synthetic | Valid format but doesn't match real Cosmos RIDs |
| Throughput (RU/s) | ⚠️ Synthetic | Persisted via `ReplaceThroughputAsync` and returned by `ReadThroughputAsync`, but has no effect on performance or throttling |
| `AllVersionsAndDeletes` mode | ⚠️ Via checkpoint | Use `GetChangeFeedIterator<T>(checkpoint)` for all versions and delete tombstones; `ChangeFeedMode.AllVersionsAndDeletes` is internal in older SDK versions. See [Features — Change Feed](Features#change-feed) |
| Users / permissions | ✅ Stub store | CRUD operations return synthetic responses with fake tokens; no authorization enforced. See [Features — Users & Permissions](Features#users--permissions) |
| Client encryption keys | ❌ Not implemented | Requires Azure Key Vault; not meaningful for in-memory testing |
| Conflict resolution policy | ⚠️ Stored only | Policy is stored on `ContainerProperties` and returned but not enforced at runtime |
| Full-text search | ⚠️ Approximate | `FULLTEXTCONTAINS`, `FULLTEXTCONTAINSALL`, `FULLTEXTCONTAINSANY`, `FULLTEXTSCORE`, `ORDER BY RANK` implemented with case-insensitive substring matching (no stemming, no BM25 scoring, no indexing policy required). See [Features — Full-Text Search](Features#full-text-search-approximate) |
| Change feed stream processor | ⚠️ Partial | `GetChangeFeedProcessorBuilder` with a `Stream` handler creates an `InMemoryChangeFeedStreamProcessor`, but `WithLeaseContainer()` may fail because the SDK casts the lease `Container` to the internal `ContainerInternal` class. Use the typed `ChangeFeedProcessor<T>` handler instead. See [Features — Change Feed](Features#change-feed) |
| Vector search | ⚠️ Brute-force only | `VECTORDISTANCE` fully supported (cosine, dot product, Euclidean) but no vector index policy, no dimension limits, no ANN indexing. Zero-magnitude vectors return `null`. Infinity/NaN results return `null`. See [Features — Vector Search](Features#vector-search) |
| Change feed processor dedup | ⚠️ Processor deduplicates | `ChangeFeedProcessor<T>` delivers only the latest version per item (matching real Cosmos behavior). Raw `GetChangeFeedIterator<T>` with checkpoint still delivers all intermediate versions. Handlers should be idempotent |
| Change feed `_lsn` | ❌ Not present | Real Cosmos DB includes `_lsn` (logical sequence number) in change feed items; emulator does not |
| TTL eviction + change feed | ⚠️ Silent | TTL-evicted items do not produce a change feed entry (tombstone). Items silently disappear |
| Computed properties: LINQ | ⚠️ Approach 1 only | LINQ queries via `GetItemLinqQueryable` on `InMemoryContainer` bypass the SQL engine — computed properties are not evaluated. Use `FakeCosmosHandler` (Approach 3) where LINQ is translated to SQL and computed properties work correctly |
| Concurrency: multi-dictionary atomicity | ⚠️ Brief inconsistency | Writes to `_items`, `_etags`, `_timestamps` are not atomic relative to each other. Under extreme concurrency, a reader may briefly see inconsistent state. Final state is always consistent |
| Concurrency: ETag check-then-act | ⚠️ Not serialised | ETag validation (`IfMatchEtag`) is not atomic with the subsequent write. Under extreme concurrency, more than one ETag-protected write may succeed. Real Cosmos serialises writes per partition |
| Concurrency: batch isolation | ⚠️ Not globally isolated | Batch execution is not globally isolated from non-batch operations. Concurrent readers may see intermediate batch state during execution or briefly see empty state during rollback |
| Metadata query filtering | ⚠️ Partial | All metadata iterators (`GetDatabaseQueryIterator`, `GetContainerQueryIterator`, `GetStoredProcedureQueryIterator`, etc.) support `WHERE c.id = '...'` filtering. Arbitrary WHERE clauses beyond `c.id` are ignored |
| Nanosecond precision | ℹ️ 100ns resolution | Both emulator and real Cosmos DB have 100-nanosecond (1 tick) resolution. `DateTimeAdd('ns', 50, ...)` truncates to 0 ticks |
| CosmosResponseFactory | ⚠️ NSubstitute stub | `CosmosClient.ResponseFactory` returns an NSubstitute mock whose methods return default/null. Real SDK provides a factory for deserializing response messages |
| Permission tokens | ⚠️ Synthetic | Permission tokens have format `type=resource&ver=1&sig=stub_<id>` with fake signatures. Real Cosmos generates HMAC-signed resource tokens |
| Composite index not required | ⚠️ Not enforced | Multi-field `ORDER BY` works without composite index definitions. Real Cosmos requires composite indexes for multi-field ordering |

---

## Behavioural Differences

These are areas where the emulator produces different results from real Cosmos DB. Each has a corresponding test documenting the difference.

> **Note:** Tests marked "(skipped)" are deliberately skipped — they document a known gap rather than a passing assertion.

### 1. Partition Key Fallback (Missing Field)

**Real Cosmos DB:** When `PartitionKey.None` is used and the partition key field is missing from the document, the document is stored with a system-defined fallback PK.

**InMemoryContainer:** Falls back to the `id` field as the PK value when the PK path field is missing.

**Impact:** Low. Only affects documents missing their partition key field entirely.

**Test:** `PartitionKeyFallbackDivergentBehaviorTests.PartitionKey_None_WithMissingPkField_Succeeds_InMemory`

---

### 2. FeedRange Count

**Real Cosmos DB:** Returns multiple `FeedRange` instances based on physical partition distribution.

**InMemoryContainer:** Defaults to 1 `FeedRange`. Set `FeedRangeCount` to a higher value to simulate multiple physical partitions. FeedRange-scoped queries and change feed iterators use MurmurHash3-based partition key hashing to filter items to the correct range.

**Impact:** Low. Use `container.FeedRangeCount = N` for code that parallelises across feed ranges. See [Features — FeedRange Support](Features#feedrange-support) for examples.

**Test:** `FeedRangeDivergentBehaviorTests.GetFeedRanges_DefaultsSingle_SetFeedRangeCountForMultiple`

---

### 3. Incremental Change Feed (Multiple Updates)

**Real Cosmos DB (Incremental mode):** Returns only the latest version of each item, but the timing and batching of "latest" can vary based on physical partition distribution.

**InMemoryContainer:** Strictly returns only the latest version per item across all updates.

**Impact:** None for most applications. The in-memory behaviour is actually more predictable.

---

### 4. Triggers Use C# Handlers (JavaScript Optional)

**Real Cosmos DB:** Pre-triggers and post-triggers execute server-side JavaScript before/after create, replace, and delete operations. A pre-trigger can modify the document before it's persisted.

**InMemoryContainer:** Triggers execute via `RegisterTrigger()` with C# handlers (`Func<JObject, JObject>` for pre-triggers, `Action<JObject>` for post-triggers). JavaScript trigger bodies registered via `CreateTriggerAsync` are stored but **not interpreted by default**. To enable JavaScript trigger execution, install the optional `CosmosDB.InMemoryEmulator.JsTriggers` package and call `container.UseJsTriggers()`. Pre-triggers can modify documents before persistence; post-trigger failures roll back the write.

**Impact:** Low. Use `RegisterTrigger()` to implement trigger logic in C# instead of JavaScript, or use `UseJsTriggers()` to interpret JS bodies. Trigger invocations are controlled via `ItemRequestOptions.PreTriggers` / `PostTriggers`, matching the real SDK API surface. See [Features — Triggers](Features#triggers) for usage examples.

**Test:** `TriggerExecutionTests.PreTrigger_ShouldModifyDocumentOnCreate`, `TriggerExecutionTests.PreTrigger_CreateTriggerAsyncAlone_DoesNotFireWithoutRegisterTrigger`

---

### 5. Continuation Tokens are Plain Integers

**Real Cosmos DB:** Continuation tokens are opaque, base64-encoded JSON strings containing internal cursor state, partition information, and version metadata.

**InMemoryContainer:** Continuation tokens are simple integer offsets (e.g. `"3"`, `"10"`). They function correctly for pagination but are not format-compatible with real Cosmos DB tokens.

**Impact:** Low. Only matters if your code parses or inspects the continuation token format. Pagination behaviour (requesting pages, resuming from a token) works correctly.

**Test:** `ContinuationTokenFormatTests.ContinuationToken_EmulatorBehavior_IsPlainIntegerOffset`

---

### 6. ConflictResolutionPolicy Not Enforced

**Real Cosmos DB:** `ConflictResolutionPolicy` controls how write conflicts are resolved in multi-region setups — e.g. Last Writer Wins using a path, or a custom stored procedure.

**InMemoryContainer:** The policy is stored on `ContainerProperties` and returned correctly, but has no runtime effect. Since the emulator is single-region and single-instance, no conflicts arise.

**Impact:** None for single-region testing. Only matters if you test multi-region conflict scenarios.

**Test:** `ConflictResolutionPolicyTests.ConflictResolution_EmulatorBehavior_PolicyStoredButNotEnforced`

---

### 7. PartitionKey.None vs PartitionKey.Null Treated Identically

**Real Cosmos DB:** `PartitionKey.None` and `PartitionKey.Null` have different semantics. `None` means "extract PK from document body" while `Null` means "the partition key value is explicitly null".

**InMemoryContainer:** Both `PartitionKey.None` and `PartitionKey.Null` are mapped to the same internal representation. Items created with one can be read with the other.

**Impact:** Low. Only affects code that distinguishes between documents with no partition key vs documents with an explicit null partition key.

**Test:** `PartitionKeyNoneVsNullTests.PartitionKeyNoneVsNull_EmulatorBehavior_TreatedIdentically`

---

### 11. LINQ Queryable Options Ignored

**Real Cosmos DB:** `GetItemLinqQueryable` respects `linqSerializerOptions` and `continuationToken` parameters.

**InMemoryContainer:** Both `linqSerializerOptions` and `continuationToken` parameters are ignored. The emulator uses Newtonsoft.Json internally and doesn't support custom LINQ serializer options.

**Impact:** Low. Only affects code that customises LINQ serialization or uses continuation tokens with LINQ queries. For workarounds when using `.ToFeedIterator()` with LINQ, see [Feed Iterator Usage Guide](Feed-Iterator-Usage-Guide).

**Test:** `LinqQueryableOptionsTests.GetItemLinqQueryable_WithSerializerOptions_ShouldRespectOptions` (skipped)

---

### 13. Full-Text Search Uses Naive Matching (Not BM25)

**Real Cosmos DB:** Full-text search requires a full-text indexing policy on the container. Without it, all `FULLTEXT*` queries return HTTP 400. Functions use NLP tokenization with stemming and stop-word removal. `FULLTEXTSCORE` computes BM25 relevance scores with inverse document frequency and document length normalization.

**InMemoryContainer:** Full-text functions work on any container without indexing configuration — no `FullTextPolicy` or `FullTextIndexes` on `IndexingPolicy` required. Uses case-insensitive substring matching (no stemming). `FULLTEXTSCORE` returns a naive term-frequency count (total occurrences of search terms).

**Impact:** Low. Relative ordering is usually correct. Absolute scores differ. No stemming means "running" won't match "runs". No indexing policy validation means queries won't fail on misconfigured containers (real Cosmos would return 400).

---

### 17. Batch Delete/Read Operations Don't Contribute to Batch Size

**Real Cosmos DB:** Delete and read operation metadata counts toward the 2MB batch payload limit.

**InMemoryContainer:** Only create/upsert/replace/patch item serialization contributes to `_estimatedBatchSize`. Delete and read don't add bytes.

**Impact:** Negligible — delete/read metadata is small (just the item ID).

**Tests:** `BatchDeleteReadSizeAccountingTests.Batch_DeleteOperations_ContributeToBatchSize_RealCosmosWouldCount` (skipped), `Batch_DeleteOperations_DoNotContributeToBatchSize_Divergence`

### 19. ARRAY_CONTAINS_ANY/ALL Array Form vs Variadic Semantics

**Real Cosmos DB:** `ARRAY_CONTAINS_ANY(arr, val1, val2, ...)` uses variadic syntax where each argument after the array is a single scalar value to search for.

**InMemoryContainer:** Additionally supports array form `ARRAY_CONTAINS_ANY(arr, [val1, val2])` as a convenience. When the second argument is a document property that is an array (e.g., `ARRAY_CONTAINS_ANY(c.tags, c.otherTags)`), the emulator iterates the array's elements. Real Cosmos DB would treat the array as a single value to search for.

**Impact:** Low. The variadic form (official Cosmos syntax) works correctly.

**Tests:** `ArrayContainsAny_DocumentArrayArg_RealCosmosTreatsSingleValue` (skipped), `ArrayContainsAny_DocumentArrayArg_EmulatorIteratesElements`

### 21. ETag Format Is Quoted GUID (Not Opaque Timestamp)

**Real Cosmos DB:** ETags are opaque timestamp-based values (e.g., `"0800a2b4-0000-0100-0000-674ebc600000"`).

**InMemoryContainer:** ETags are quoted GUIDs (`"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`). The format difference is cosmetic — ETag format is not part of the API contract and should only be used for equality comparison.

**Impact:** None. Tests should compare ETags for equality, not parse their contents.

**Tests:** `BehavioralDifferenceTests.ETag_Format_IsQuotedGuid`, `ETagResponseTests.ETag_Format_IsQuotedGuid_OnAllWriteOperations`

---

### 22. ChangeFeedProcessor Stream Handler

**Real Cosmos DB:** `GetChangeFeedProcessorBuilder` with a `Stream` change handler works alongside a lease container for distributed processing.

**InMemoryContainer:** The builder method creates an `InMemoryChangeFeedStreamProcessor` internally, but the SDK's `WithLeaseContainer()` casts the lease `Container` to `ContainerInternal` (an internal abstract class) to access lease management APIs. `InMemoryContainer` extends the public `Container` class but not `ContainerInternal`, so this cast may fail with `InvalidCastException`. The typed `ChangeFeedProcessor<T>` handler works correctly.

**Impact:** Low. Use the typed `ChangeFeedProcessor<T>` handler instead of the `Stream` variant. See [Features — Change Feed Processor](Features#change-feed-processor) for examples.

**Test:** `ChangeFeedProcessor_StreamHandler_InvokesHandler` (skipped)

---

### 24. Vector Search — No Index Policy or Dimension Limits

**Real Cosmos DB:** Requires a `vectorEmbeddings` container policy (path, dataType, dimensions, distanceFunction) and optionally a `vectorIndexes` indexing policy (flat, quantizedFlat, diskANN). Flat index limited to 505 dimensions; quantizedFlat/diskANN to 4096. `TOP N` is recommended with `ORDER BY VectorDistance`.

**InMemoryContainer:** No vector policy or index configuration needed. `VECTORDISTANCE` works immediately with brute-force exact computation. No dimensionality limits (tested up to 2000). No `TOP N` requirement.

**Impact:** Low. The emulator gives correct distance/similarity results. The only difference is that real Cosmos DB requires upfront configuration and has performance-related constraints that don't apply to in-memory testing.

**Tests:** `VectorDistance_RequiresVectorPolicy_InRealCosmos` (skipped), `VectorDistance_FlatIndexMax505Dimensions_InRealCosmos` (skipped), `VectorDistance_RequiresTopNWithOrderBy_InRealCosmos` (skipped), `VectorDistance_FiveArgs_RealCosmosRejectsExtraArgs`, `VectorDistance_UnknownDistanceFunction_RealCosmosRejects`, `VectorDistance_ParameterizedQuery_RealCosmosSupports` (skipped), `VectorDistance_WithNaNInVector_RealCosmosBehaviour` (skipped)

### 24a. Vector Search — Infinity/NaN Guard

**Real Cosmos DB:** Vectors are bounded by dimension limits (max 4096) and typically contain normalised embeddings, so Infinity/NaN results are extremely unlikely.

**InMemoryContainer:** If extreme values (e.g. `1e308`) produce Infinity or NaN in dot product or euclidean distance calculations, the emulator returns `null` instead of a non-finite value. This prevents invalid JSON serialization.

**Impact:** Very low. Only affects non-real-world inputs with extreme magnitudes.

---

### 25. PITR — Multiple Restores Replay Full Change Feed

**Real Cosmos DB:** PITR creates a new account from continuous backup — you can't multi-restore on the same container.

**InMemoryContainer:** `RestoreToPointInTime` replays the in-memory append-only change feed. After restoring to T1 and making new writes, a second restore to T2 > T1 replays original entries between T1 and T2, resurrecting items the first restore removed.

**Impact:** Low. For isolated restore scenarios, call `ClearItems()` between restores.

**Tests:** `RestoreToPointInTime_PostRestoreWritesShouldNotAffectEarlierRestore` (skipped), `RestoreToPointInTime_PostRestoreWritesThenSecondRestore_ActualBehavior`

---


### 27. Session Token Format Is Synthetic

**Real Cosmos DB:** Session tokens encode partition key range IDs and logical sequence numbers (e.g. `0:-1#12345`).

**InMemoryContainer:** Session tokens use format `0:<hex-guid>` -- structurally valid but not partition-aware.

**Impact:** Low. Only matters if your code parses session token internals.

**Test:** `SessionToken_IsSyntheticGuidFormat`

---

### 28. Diagnostics Object Is a Mock

**Real Cosmos DB:** `CosmosDiagnostics` contains detailed timing, request latency, endpoint information, and retry details.

**InMemoryContainer:** Returns a shared NSubstitute mock with `GetClientElapsedTime()` returning `TimeSpan.Zero` and an empty `ToString()`.

**Impact:** Low. Only matters if your code inspects diagnostics for observability.

**Test:** `Diagnostics_ReturnsMock_EmptyToString`

---

### 29. Error Sub-Status Codes Always Zero

**Real Cosmos DB:** Sub-status codes provide fine-grained error classification (e.g. 1001 for timeout, 1003 for rate limiting).

**InMemoryContainer:** All `CosmosException` instances have `SubStatusCode = 0`.

**Impact:** Low. Only matters if your error handling logic branches on sub-status codes.

**Test:** `CosmosException_SubStatusCode_AlwaysZero`

---

### 31. Change Feed: Processor vs Raw Iterator Deduplication

**Real Cosmos DB:** Change feed processors in latest-version mode deliver only the final version of each item per poll cycle, deduplicating intermediate updates. The raw change feed iterator returns all intermediate versions.

**InMemoryContainer:** `ChangeFeedProcessor<T>` now correctly deduplicates to latest version per item (matching real Cosmos behavior). However, the raw `GetChangeFeedIterator<T>(checkpoint)` still delivers all intermediate versions — this is the expected behavior for the checkpoint-based all-versions path.

**Impact:** None for processor-based code. Raw iterator consumers should be designed for idempotent processing.

**Test:** `ChangeFeed_Processor_DeliversOnlyLatestVersion`

---
### 32. Change Feed `_lsn` Property Not Present

**Real Cosmos DB:** Includes `_lsn` (logical sequence number / batch ID) in change feed items.

**InMemoryContainer:** Does not include the `_lsn` property. The checkpoint-based iterator uses an integer offset instead.

**Impact:** Low. `_lsn` is rarely used by application code.

**Test:** N/A (documented only)

---

### 33. TTL Eviction Does Not Produce Change Feed Entries

**Real Cosmos DB:** TTL eviction may produce change feed entries (depending on the mode).

**InMemoryContainer:** TTL eviction is lazy (items removed on next read access). TTL-evicted items silently disappear without a tombstone in the change feed.

**Impact:** Low. Most applications do not rely on TTL eviction appearing in the change feed.

**Test:** `ChangeFeed_TTL_ExpiredItem_SilentlyRemoved_NoChangeFeedEntry` (sister), `ChangeFeed_TTL_Eviction_RecordsDeleteInChangeFeed` (skipped)

---

### 34. Stream Change Feed Iterator Eager Evaluation

**Real Cosmos DB:** Change feed iterators (both typed and stream) return changes that occur after the iterator is created when using `ChangeFeedStartFrom.Now()`.

**InMemoryContainer:** `GetChangeFeedStreamIterator(ChangeFeedStartFrom.Now())` evaluates eagerly (captures snapshot at creation time). Items added after creation are NOT visible. `GetChangeFeedIterator<T>(ChangeFeedStartFrom.Now())` uses lazy evaluation and DOES see post-creation items.

**Impact:** Low. Only affects code that uses the stream variant of the change feed iterator with `Now()` start and expects to see items added after iterator creation.

**Test:** `ChangeFeed_Now_StreamIterator_EagerSnapshot_Sister` (sister), `ChangeFeed_Now_ThenAddItems_StreamIterator_MayNotSeeNewItems` (skipped)

---

### 37. Change Feed Processor Context FeedRange Always Returns PartitionKey.None

**Real Cosmos DB:** `ChangeFeedProcessorContext.FeedRange` returns the `FeedRangeEpk` of the specific partition range being processed by the lease.

**InMemoryContainer:** Always returns `FeedRange.FromPartitionKey(PartitionKey.None)` since the emulator uses a single-lease model without partition-level tracking.

**Impact:** Low. Only affects code that inspects `context.FeedRange` inside a change feed processor handler to determine partition affinity.

**Test:** `ChangeFeed_Processor_Context_FeedRange_EmulatorBehavior_AlwaysReturnsNone` (sister), `ChangeFeed_Processor_Context_FeedRange_ReflectsActualProcessingRange` (skipped)

---

### 39. Full-Text Search Uses Naive Substring Matching (No Stop Words, No BM25)

**Real Cosmos DB:** Full-text search functions (`FullTextContains`, `FullTextContainsAll`, `FullTextContainsAny`, `FullTextScore`) use a text analysis pipeline that tokenizes text, removes stop words (e.g., "the", "is", "and"), and scores results using BM25 ranking. Searching for a stop word may return no results.

**InMemoryContainer:** All full-text functions use simple case-insensitive `string.Contains()` substring matching. `FullTextScore` counts non-overlapping occurrences via `IndexOf` (naive term frequency, not BM25). Stop words are not removed — searching for "the" matches any text containing that substring.

**Workaround:** For BM25 ranking or stop-word behaviour, test with the real Cosmos DB. The emulator is suitable for testing query structure and basic filtering logic.

**Test:** `FullTextContains_StopWords_EmulatorMatchesAll` (sister), `FullTextContains_StopWordRemoval_ShouldIgnoreCommonWords` (skipped)

---

### 40. PatchItemStreamAsync Does Not Fire Triggers

**Real Cosmos DB:** Triggers fire on all patch operations, including stream variants.

**InMemoryContainer:** `PatchItemAsync` (typed) correctly fires pre-triggers and post-triggers when specified in `PatchItemRequestOptions`. However, `PatchItemStreamAsync` does not call `ExecutePreTriggers`/`ExecutePostTriggers` — triggers are silently ignored on the stream path.

**Impact:** Low. Use the typed `PatchItemAsync` if your code relies on triggers firing during patch operations.

---

### 41. Trigger TransactionalBatch Support

**Real Cosmos DB:** Triggers can fire on `TransactionalBatch` operations.

**InMemoryContainer:** `TransactionalBatch` does not support `Pre`/`PostTriggers` options. Triggers are not invoked for batch operations.

**Impact:** Low. Batch operations are typically used for multi-item atomic writes without trigger-based side effects.

**Test:** `DivergentBehavior_TransactionalBatch_IgnoresTriggers` (sister), `Trigger_Js_TransactionalBatch_NotSupported` (skipped)

---

### 43. Partition Key Type Discrimination

**Real Cosmos DB:** Numeric, string, and boolean partition keys are stored as distinct types. `PartitionKey(42)` and `PartitionKey("42")` are different partitions.

**InMemoryContainer:** `PartitionKeyToString` converts all PK values to their string representation, losing type information. `PK(42)` and `PK("42")` both become `"42"`, causing collision.

**Impact:** Medium. Workloads using numeric or boolean PKs alongside string PKs with the same textual representation will silently collide.

**Test:** `PartitionKey_NumericVsString_EmulatorBehavior_Collides` (sister), `PartitionKey_NumericVsString_ShouldBeDistinct` (skipped)

---

### 49. Gateway Query Plan — hybridSearchQueryInfo Not Supported

**Real Cosmos DB:** Hybrid search queries (combining vector distance with full-text search via `ORDER BY RANK RRF(...)`) produce a `hybridSearchQueryInfo` field in the query plan.

**InMemoryContainer:** Does not produce `hybridSearchQueryInfo`. Hybrid search queries are not supported through the gateway query plan endpoint.

**Impact:** Low. Vector search and full-text search work independently.

**Tests:** `QueryPlan_HybridSearch_SetsHybridSearchQueryInfo` (skipped), `QueryPlan_HybridSearch_DivergentBehavior_IgnoredGracefully` (sister)

---

### 52. InMemoryFeedIterator — Offset-Based Continuation Tokens

**Real Cosmos DB:** Uses opaque JSON continuation tokens that encode internal state (partition range, logical offset, etc.).

**InMemoryFeedIterator:** Uses simple integer offset strings (e.g., "2", "4"). Code that parses continuation tokens expecting JSON structures will break.

**Impact:** Low. Production code should treat continuation tokens as opaque strings.

**Tests:** `InMemoryFeedIterator_ContinuationToken_IsOffsetBased_Divergent`

---

### 55. Numeric Partition Keys via Real SDK

**Real Cosmos DB:** Supports numeric, boolean, and string partition key values natively.

**InMemoryEmulator:** The FakeCosmosHandler extracts partition keys from `x-ms-documentdb-partitionkey` header as JSON strings. Numeric PK values may not be parsed correctly through the real SDK HTTP path.

**Impact:** Low. Use string partition keys with numeric values as an alternative.

**Tests:** `NumericPartitionKey_CreatesAndQueriesCorrectly` (skipped), `NumericPartitionKey_Divergent_StringPkWorksAsAlternative` (sister)

---

### 56. DatabaseResponse / ContainerResponse Metadata

**Real Cosmos DB:** `DatabaseResponse` and `ContainerResponse` include full metadata: `RequestCharge`, `ActivityId`, `Diagnostics`, and populated `Headers`.

**InMemoryEmulator:** These responses are built via NSubstitute mocks that only set `StatusCode` and `Resource`. `RequestCharge`, `ActivityId`, `Diagnostics`, and `Headers` are not populated.

**Impact:** Low. Use stream APIs (`CreateDatabaseStreamAsync`, `ReadStreamAsync`, etc.) which do return proper headers.

**Tests:** `DatabaseResponse_HasRequestCharge_ActivityId_Diagnostics` (skipped), `DatabaseResponse_EmulatorBehavior_OnlyHasStatusCodeAndResource` (sister), `ContainerResponse_HasRequestCharge_ActivityId_Diagnostics` (skipped), `ContainerResponse_EmulatorBehavior_OnlyHasStatusCodeAndResource` (sister)

---

### 57. ETag Format — Random GUIDs vs Sequential Versions

**Real Cosmos DB:** ETags encode version numbers or timestamps providing monotonic ordering that can be used for conflict resolution.

**InMemoryEmulator:** ETags are random GUIDs per write. Optimistic concurrency (IfMatchEtag) works correctly, but ETags cannot be used for ordering or version comparison.

**Impact:** Low. Optimistic concurrency via IfMatchEtag/IfNoneMatchEtag works correctly.

**Tests:** `ETag_ShouldBeSequentialVersion_NotRandomGuid` (skipped), `ETag_EmulatorBehavior_IsRandomGuidPerWrite` (sister)

---

### 59. CosmosException.Diagnostics

**Real Cosmos DB:** `CosmosException.Diagnostics` contains detailed diagnostic information about the failed operation.

**InMemoryEmulator:** `Diagnostics` is not populated on `CosmosException` instances. Other exception metadata (`StatusCode`, `ActivityId`, `RequestCharge`, `SubStatusCode`) are populated correctly.

**Impact:** Low. Use `StatusCode`, `ActivityId`, and `RequestCharge` for error handling.

**Tests:** `CosmosException_HasDiagnostics_OnError` (skipped), `CosmosException_HasDiagnostics_Divergent_DiagnosticsIsNull` (sister)

---

### 60. Static Session Token

**Real Cosmos DB:** Session tokens are monotonically increasing (e.g., `0:456#789`) and the SDK uses them for session consistency guarantees across reads and writes.

**InMemoryEmulator:** Always returns `"0:0#1"` as session token. The token does not progress across writes.

**Impact:** Low. Session consistency is not enforced; the static token satisfies SDK expectations for header presence.

**Tests:** `SessionToken_ShouldProgress_AcrossWrites` (skipped), `SessionToken_AlwaysReturnsStaticValue_Divergence` (sister)

---

### 61. Partition Key Range Assignment

**Real Cosmos DB:** Uses actual range-based partitioning with server-managed splits and merges.

**InMemoryEmulator:** Assigns partition key ranges via hash modulo. Queries return correct results, but range IDs and fan-out mechanics differ from real Cosmos DB.

**Impact:** Low. Cross-partition queries work correctly; only the internal range assignment mechanism differs.

**Tests:** `MultiPartition_FanOut_QueryExecutesAcrossAllRanges` (skipped), `MultiPartition_FanOut_UsesSimplifiedHashModulo_Divergence` (sister)

---

### 62. Account Metadata queryEngineConfiguration

**Real Cosmos DB:** Returns configuration reflecting actual query engine limits and capabilities for the account.

**InMemoryEmulator:** Returns hardcoded permissive configuration that allows all query features.

**Impact:** Low. All query patterns work; limits are not enforced.

**Tests:** `AccountMetadata_QueryEngineConfiguration_MatchesRealCosmos` (skipped), `AccountMetadata_QueryEngineConfiguration_IsPermissive_Divergence` (sister)

---

### 63. Collection Metadata Indexing Policy

**Real Cosmos DB:** Returns the actual configured indexing policy including spatial indexes, composite indexes, and excluded paths.

**InMemoryEmulator:** Returns a simplified permissive default that does not restrict any query patterns.

**Impact:** Low. All queries execute regardless of indexing configuration.

**Tests:** `CollectionMetadata_IndexingPolicy_MatchesRealCosmos` (skipped), `CollectionMetadata_IndexingPolicy_ReturnsPermissiveDefault_Divergence` (sister)

---

### 64. RegisterFeedIteratorSetup Asymmetry

**Behavior:** `InMemoryCosmosOptions.RegisterFeedIteratorSetup` is only used by `UseInMemoryCosmosDB<TClient>()` and `UseInMemoryCosmosContainers()`. It is ignored by `UseInMemoryCosmosDB()` because `FakeCosmosHandler` handles `.ToFeedIterator()` natively.

**Impact:** None. Setting the property on `UseInMemoryCosmosDB()` has no effect but doesn't cause errors.

**Tests:** `UseInMemoryCosmosDB_RegisterFeedIteratorSetup_HasNoEffect`

---

### 67. TTL Lazy Eviction (No Proactive Background Deletion)

**Behavior:** TTL eviction is lazy — expired items are only filtered out when a read or query accesses them. Real Cosmos DB proactively evicts expired items via a background process.

**Impact:** None for test scenarios — expired items are never returned from reads or queries. The only observable difference is that `ItemCount` may still include expired items until they are accessed.

**Tests:** `TTL_ProactiveEviction_ShouldDeleteWithoutRead` (skipped), `Divergent_TTL_LazyEviction_ItemVisibleUntilAccessed`

---

### 68. ImportState Missing "items" Key Silently Clears Container

**Behavior:** Calling `ImportState()` with valid JSON that lacks an `"items"` key (e.g., `{"foo":"bar"}`) clears all existing data and imports nothing. `ClearItems()` runs unconditionally before the `"items"` check.

**Impact:** Low — data loss risk if JSON structure is wrong. The behavior is documented by tests.

**Tests:** `ImportState_MissingItemsKey_ClearsContainer`, `ImportState_ItemsKeyIsNotArray_Behavior`

---

### 69. ImportState Missing "id" Field Defaults to Empty String

**Behavior:** If an imported item has no `"id"` field, the id defaults to `""`. Multiple items without `"id"` in the same partition key overwrite each other (last one wins). Real Cosmos DB requires an `"id"` field and returns 400 if missing.

**Impact:** Low — no production code omits the `"id"` field intentionally.

**Tests:** `ImportState_ItemsMissingId_UsesEmptyStringAsId`

---

### 70. ImportState Missing Partition Key Falls Back to ID

**Behavior:** When an imported item lacks the partition key field, the emulator's `ExtractPartitionKeyValue` falls back to using the document's `id` value as the partition key. Real Cosmos DB stores such items under `PartitionKey.Null`.

**Impact:** Low — affects only edge cases where documents genuinely lack their partition key field.

**Tests:** `ImportState_ItemMissingPartitionKeyField_Behavior`

---

### 71. Export During Concurrent Writes Not Atomic

**Behavior:** `ExportState()` enumerates a `ConcurrentDictionary` which provides a point-in-time snapshot of keys but may include some concurrent writes. The export is not a perfect atomic snapshot.

**Impact:** None for typical test scenarios — concurrent export+writes is an unusual pattern.

**Tests:** `ExportState_DuringConcurrentWrites_MayNotBeAtomicSnapshot`

---

### 72. Stored Procedure CRUD Metadata and C# Handlers Are Independent Stores

**Behavior:** `CreateStoredProcedureAsync` creates metadata in `_storedProcedureProperties`; `RegisterStoredProcedure` registers a C# handler in `_storedProcedures`. These are independent stores. A handler can exist without metadata (404 on Read but Execute works) and vice versa (Read works but Execute returns default). `DeleteStoredProcedureAsync` removes from both stores, but `DeregisterStoredProcedure` only removes the handler.

**Impact:** Low — this design intentionally separates CRUD metadata from execution logic, giving test authors flexibility.

**Tests:** `StoredProcedureDualStoreTests` (7 tests)

---

### 73. Stored Procedures Default to C# Handlers (JavaScript Optional)

**Behavior:** `CreateStoredProcedureAsync` stores JavaScript body as metadata. Use `RegisterStoredProcedure()` for C# handlers, or install the `CosmosDB.InMemoryEmulator.JsTriggers` package and call `container.UseJsStoredProcedures()` to execute JavaScript bodies including `getContext().getCollection()` CRUD operations (`createDocument`, `readDocument`, `queryDocuments`, `replaceDocument`, `deleteDocument`) — all partition-scoped.

**Impact:** Low — both C# and JavaScript stored procedures are supported.

**Tests:** `ExecuteStoredProcedure_JavaScriptBody_ShouldExecute`, `JsSproc_CreateDocument_InsertsItem`, `JsSproc_BulkDelete_Pattern`

---

### 76. Partition Scoping for Stored Procedure Handlers

**Behavior:** C# handlers registered via `RegisterStoredProcedure()` have unrestricted container access via closure. JavaScript stored procedures (via `UseJsStoredProcedures()`) are automatically partition-scoped — `getContext().getCollection()` operations only access documents within the partition key passed to `ExecuteStoredProcedureAsync`.

**Impact:** Low — JavaScript sprocs are correctly scoped. For C# handlers, scope your queries using `QueryRequestOptions.PartitionKey`.

**Tests:** `JsSproc_PartitionScoped_CannotAccessOtherPartition`, `StoredProcedure_CrossPartition_EmulatorWorkaround_ScopeManually`

---

### 84. Transactional Batch Response Diagnostics Returns Zero Elapsed Time

**Behavior:** `response.Diagnostics.GetClientElapsedTime()` always returns `TimeSpan.Zero` because there is no real network I/O. Real Cosmos DB includes per-operation timing and retry details.

**Impact:** Low — most users don't access diagnostics on batch responses.

**Tests:** `Batch_Diagnostics_ContainsRequestLatency` (skip), `Batch_Diagnostics_InMemory_ReturnsZeroElapsedTime` (sister)

### 86. Transactional Batch RequestCharge Is Always 1.0 RU

**Behavior:** `response.RequestCharge` always returns `1.0` regardless of operation count or type. Real Cosmos DB charges ~5.3 RU per create, ~1 RU per read, summed per batch.

**Impact:** Low — only affects RU estimation/budgeting logic.

**Tests:** `Batch_RequestCharge_ScalesWithOperationCount` (skip), `Batch_RequestCharge_InMemory_AlwaysReturns1RU` (sister)

### 87. Transactional Batch Headers Session Tokens Are Synthetic

**Behavior:** Batch response headers don't include real session tokens. Real Cosmos DB returns per-operation LSN-based session tokens.

**Impact:** Low — session tokens are used for consistency guarantees not applicable in-memory.

**Tests:** `Batch_Headers_ContainSessionToken` (skip)

### 89. Transactional Batch Not Isolated From Concurrent Direct CRUD

**Behavior:** The emulator's batch uses snapshot/restore for atomicity but doesn't hold a global lock during execution. Concurrent direct CRUD can see intermediate batch state.

**Impact:** Low — only relevant in multi-threaded test scenarios mixing batch + direct CRUD.

**Tests:** `Batch_ConcurrentBatchAndDirectCrud_IsolationGuaranteed` (skip)

### 90. Pre-Trigger Exceptions Not Wrapped as CosmosException

**Behavior:** When a C# pre-trigger handler throws an exception, the emulator propagates it as-is (e.g. `InvalidOperationException`). Real Cosmos DB wraps trigger failures in a `CosmosException` with a `BadRequest` status code.

**Impact:** Low — test code should catch the specific exception type thrown by the handler rather than relying on `CosmosException` wrapping.

**Tests:** `PreTrigger_ThrowingHandler_AbortsCreate`, `PreTrigger_ThrowingHandler_AbortsUpsert`, `PreTrigger_ThrowingHandler_AbortsReplace`

### 91. CreateItemAsync Response Does Not Reflect Pre-Trigger Mutations

**Behavior:** When a pre-trigger modifies the document (e.g. adds a field), the stored document correctly includes the modification, but the `ItemResponse<T>.Resource` returned by `CreateItemAsync` reflects the original unmodified input. Real Cosmos DB returns the post-trigger document in the response.

**Impact:** Low — read the item back via `ReadItemAsync` to see trigger modifications.

**Tests:** PreTrigger_ShouldModifyDocumentOnCreate (verifies stored document has mutation; does not check `CreateItemAsync` response directly)

### 97. Queries Don't Evict Expired Items From Memory

**Behavior:** When querying, the emulator filters out expired items but does NOT evict them from memory. Items remain in `_items`, `_etags`, and `_timestamps` until a direct CRUD operation triggers `EvictIfExpired()`. Real Cosmos DB has a background garbage collection process.

**Impact:** Low — memory usage may be slightly higher than expected with TTL-heavy workloads in tests.

**Tests:** `Query_ShouldEvictExpiredItemsFromMemory` (skip), `Query_EmulatorFiltersButDoesNotEvictExpiredItems` (sister)

### 99. Stored Procedure and Trigger Registration Requires Backing Container

**Behavior:** `RegisterStoredProcedure()` and `RegisterTrigger()` are `InMemoryContainer` extension methods, not available on the abstract `Container` class resolved from DI. Use `OnHandlerCreated` to capture `FakeCosmosHandler.BackingContainer`.

**Impact:** Low — the callback pattern provides access to the backing container for registration.

**Tests:** `StoredProcedure_ViaWaf_RequiresBackingContainerAccess` (skip), `Trigger_ViaWaf_RequiresBackingContainerAndHeaders` (skip)

### 100. Container Deletion Conflicts With DI Singleton Lifetime

**Behavior:** Deleting a container via `DeleteContainerAsync()` removes it from the in-memory database, but the DI container retains its reference to the now-deleted singleton. Subsequent DI resolutions return the same deleted container instance.

**Impact:** Low — container deletion is rarely needed in test scenarios.

**Tests:** `DeleteContainer_ViaWaf_DiStillHoldsReference` (skip)

## Intentionally Out of Scope

These features require infrastructure that is fundamentally incompatible with an in-memory emulator. Each has a skipped test documenting why.

| Feature | Reason |
|---------|--------|
| Client encryption keys | Requires Azure Key Vault integration and MDE/Always Encrypted SDK internals |
