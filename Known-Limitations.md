This document lists all known areas where the in-memory emulator differs from real Azure Cosmos DB. These are documented so you can make informed decisions about which behaviours matter for your tests.

## Limitations

| Area | Status | Notes |
|------|--------|-------|
| Spatial functions | ⚠️ Approximations | All 6 functions implemented with real geometry (haversine, point-in-polygon, spherical excess); results may differ slightly from Cosmos DB |
| Analytical store (Synapse) | ❌ Not simulated | OLAP context not available |
| IndexingPolicy | ⚠️ Stub | Accepted and stored but doesn't affect query performance |
| TTL eviction | ⚠️ Lazy | Expired items removed on next read, not proactively |
| Resource IDs | ⚠️ Synthetic | Valid format but doesn't match real Cosmos RIDs |
| Throughput (RU/s) | ⚠️ Synthetic | Returns 400 RU/s; doesn't affect behaviour |
| `AllVersionsAndDeletes` mode | ⚠️ Via checkpoint | Use `GetChangeFeedIterator<T>(checkpoint)` for all versions and delete tombstones; `ChangeFeedMode.AllVersionsAndDeletes` is internal in SDK |
| Users / permissions | ✅ Stub store | CRUD operations return synthetic responses with fake tokens; no authorization enforced |
| Client encryption keys | ❌ Not implemented | Requires Azure Key Vault; not meaningful for in-memory testing |
| Triggers | ✅ C# handlers + optional JS | Pre/post triggers execute via `RegisterTrigger()` with C# handlers; JavaScript bodies can be interpreted with the optional `CosmosDB.InMemoryEmulator.JsTriggers` package |
| Conflict resolution policy | ⚠️ Stored only | Policy is stored on `ContainerProperties` and returned but not enforced at runtime |
| Full-text search | ⚠️ Approximate | `FULLTEXTCONTAINS`, `FULLTEXTCONTAINSALL`, `FULLTEXTCONTAINSANY`, `FULLTEXTSCORE`, `ORDER BY RANK` implemented with case-insensitive substring matching (no stemming, no BM25 scoring, no indexing policy required) |
| Vector search | ✅ Brute-force | `VECTORDISTANCE` with cosine, dot product, and Euclidean distance. Works in `SELECT`, `WHERE`, and `ORDER BY`. No vector index policy required (always exact computation, no ANN indexing) |
| Change feed FeedRange scoping | ❌ Not implemented | `ChangeFeedStartFrom.Beginning(feedRange)` is accepted but the FeedRange is ignored — all changes are returned regardless of range |
| Change feed stream processor | ❌ Not implemented | `GetChangeFeedProcessorBuilder` with a `Stream` handler fails because `InMemoryContainer` cannot be cast to the SDK-internal `ContainerInternal` class required for lease management |
| Change feed manual checkpoint | ❌ Not implemented | `GetChangeFeedProcessorBuilderWithManualCheckpoint` returns a NoOp processor that never invokes the handler delegate |
| `CreateAndInitializeAsync` | ✅ Via `FakeCosmosHandler` | Call the real `CosmosClient.CreateAndInitializeAsync(...)` with a `CosmosClientOptions` whose `HttpClientFactory` returns an `HttpClient` wrapping a `FakeCosmosHandler`. No production code changes needed — see `CreateAndInitializeAsync_WorksWithFakeCosmosHandler` test |

---

## Behavioural Differences

These are areas where the emulator produces different results from real Cosmos DB. Each has a corresponding test documenting the difference.

### 1. Partition Key Fallback (Missing Field)

**Real Cosmos DB:** When `PartitionKey.None` is used and the partition key field is missing from the document, the document is stored with a system-defined fallback PK.

**InMemoryContainer:** Falls back to the `id` field as the PK value when the PK path field is missing.

**Impact:** Low. Only affects documents missing their partition key field entirely.

**Test:** `PartitionKeyFallbackDivergentBehaviorTests.PartitionKey_None_WithMissingPkField_Succeeds_InMemory`

---

### 2. FeedRange Count

**Real Cosmos DB:** Returns multiple `FeedRange` instances based on physical partition distribution.

**InMemoryContainer:** Defaults to 1 `FeedRange`. Set `FeedRangeCount` to a higher value to simulate multiple physical partitions. FeedRange-scoped queries and change feed iterators use MurmurHash3-based partition key hashing to filter items to the correct range.

**Impact:** Low. Use `container.FeedRangeCount = N` for code that parallelises across feed ranges.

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

**Impact:** Low. Use `RegisterTrigger()` to implement trigger logic in C# instead of JavaScript, or use `UseJsTriggers()` to interpret JS bodies. Trigger invocations are controlled via `ItemRequestOptions.PreTriggers` / `PostTriggers`, matching the real SDK API surface.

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

### 8. Cross-Partition Aggregates With Multiple Ranges

**Real Cosmos DB:** Aggregates like `COUNT`, `SUM`, `AVG` are computed per-partition and merged server-side into a single result.

**InMemoryContainer:** When `PartitionKeyRangeCount > 1` in `InMemoryCosmosOptions`, `FakeCosmosHandler` repeats query results for each simulated range, which multiplies aggregate results (e.g. `COUNT` returns `N × rangeCount`).

**Impact:** Low. Only affects non-default `PartitionKeyRangeCount` configurations. Default value of 1 works correctly.

**Test:** `CrossPartitionAggregateTests.CrossPartition_Count_ShouldNotMultiplyResults` (skipped)

---

### 9. Array Functions Don't Accept Literal Arrays

**Real Cosmos DB:** `ARRAY_CONTAINS([1,2,3], 2)` works with inline array literals.

**InMemoryContainer:** Array functions (`ARRAY_CONTAINS`, `ARRAY_LENGTH`, `ARRAY_SLICE`) only accept identifier references (e.g. `c.tags`), not inline array literals.

**Impact:** Low. Literal arrays in SQL queries are uncommon in practice.

**Test:** `ArrayFunctionLiteralTests.ArrayContains_WithLiteralArray_ShouldWork` (skipped)

---

### 10. GetCurrentDateTime() Evaluated Per-Row

**Real Cosmos DB:** `GetCurrentDateTime()` returns a consistent timestamp for all rows in a single query execution.

**InMemoryContainer:** Each row evaluation calls `DateTime.UtcNow` independently, so timestamps may differ by sub-millisecond amounts across rows.

**Impact:** Negligible. The drift is sub-millisecond and irrelevant for all practical purposes.

**Test:** `GetCurrentDateTimeConsistencyTests.GetCurrentDateTime_ShouldReturnSameValueForAllRows` (skipped)

---

### 11. LINQ Queryable Options Ignored

**Real Cosmos DB:** `GetItemLinqQueryable` respects `linqSerializerOptions` and `continuationToken` parameters.

**InMemoryContainer:** Both `linqSerializerOptions` and `continuationToken` parameters are ignored. The emulator uses Newtonsoft.Json internally and doesn't support custom LINQ serializer options.

**Impact:** Low. Only affects code that customises LINQ serialization or uses continuation tokens with LINQ queries.

**Test:** `LinqQueryableOptionsTests.GetItemLinqQueryable_WithSerializerOptions_ShouldRespectOptions` (skipped)

---

### 12. Undefined vs Null Not Distinguished in ORDER BY

**Real Cosmos DB:** Has a deterministic type ordering: undefined < null < boolean < number < string < array < object. Missing fields (undefined) sort before explicit null values.

**InMemoryContainer:** Both undefined and null are treated as null/missing in ORDER BY, so they sort together.

**Impact:** Low. Only affects queries that depend on the specific ordering of undefined vs null values.

**Test:** `UndefinedNullOrderByTests.OrderBy_ShouldDistinguishUndefinedFromNull` (skipped)

---

### 13. Full-Text Search Uses Naive Matching (Not BM25)

**Real Cosmos DB:** Full-text search requires a full-text indexing policy on the container. Without it, all `FULLTEXT*` queries return HTTP 400. Functions use NLP tokenization with stemming and stop-word removal. `FULLTEXTSCORE` computes BM25 relevance scores with inverse document frequency and document length normalization.

**InMemoryContainer:** Full-text functions work on any container without indexing configuration — no `FullTextPolicy` or `FullTextIndexes` on `IndexingPolicy` required. Uses case-insensitive substring matching (no stemming). `FULLTEXTSCORE` returns a naive term-frequency count (total occurrences of search terms).

**Impact:** Low. Relative ordering is usually correct. Absolute scores differ. No stemming means "running" won't match "runs". No indexing policy validation means queries won't fail on misconfigured containers (real Cosmos would return 400).

**Tests:** `FullTextSearchDivergentBehaviorTests.FullTextScore_UsesNaiveTermFrequency_NotBM25`, `FullTextSearchDivergentBehaviorTests.FullTextContains_NoStemming_LiteralMatchOnly`, `FullTextSearchDivergentBehaviorTests.FullTextContains_WorksWithoutFullTextIndexPolicy`, `FullTextContains_WithoutFullTextIndex_ShouldThrow400` (skipped)

---

### 14. Change Feed FeedRange Scoping Ignored

**Real Cosmos DB:** `ChangeFeedStartFrom.Beginning(feedRange)` scopes the change feed iterator to only return changes from items within the specified FeedRange (physical partition).

**InMemoryContainer:** The FeedRange parameter is accepted but ignored. The change feed iterator returns all changes regardless of which FeedRange is specified.

**Impact:** Low. Only affects code that parallelises change feed processing across FeedRanges. FeedRange-scoped *queries* work correctly.

**Test:** `ChangeFeed_FromFeedRange_ScopesToRange` (skipped)

---

### 15. ChangeFeedProcessor Stream Handler Fails

**Real Cosmos DB:** `GetChangeFeedProcessorBuilder` with a `Stream` change handler works alongside a lease container for distributed processing.

**InMemoryContainer:** The SDK internally casts the lease `Container` to `ContainerInternal` (an internal abstract class) to access lease management APIs. `InMemoryContainer` extends the public `Container` class but not `ContainerInternal`, so this cast fails with `InvalidCastException`. The typed `ChangeFeedProcessor<T>` handler works correctly.

**Impact:** Low. Use the typed `ChangeFeedProcessor<T>` handler instead of the `Stream` variant.

**Test:** `ChangeFeedProcessor_StreamHandler_InvokesHandler` (skipped)

---

### 16. Manual Checkpoint Change Feed Processor Returns NoOp

**Real Cosmos DB:** `GetChangeFeedProcessorBuilderWithManualCheckpoint` creates a processor where the handler must explicitly call `checkpointAsync()` to save progress.

**InMemoryContainer:** Returns a NoOp processor that starts/stops without error but never invokes the handler delegate.

**Impact:** Low. Use the standard (automatic checkpoint) `ChangeFeedProcessor` instead.

**Test:** `ChangeFeed_ManualCheckpoint_InvokesHandler` (skipped)

---

## Geospatial Functions

All six geospatial functions are implemented with real geometric calculations:

| Function | Implementation |
|----------|---------------|
| `ST_DISTANCE(a, b)` | Haversine formula (metres) |
| `ST_WITHIN(point, region)` | Point-in-polygon (ray casting) and point-in-circle (haversine radius) |
| `ST_INTERSECTS(geo1, geo2)` | Point-point, point-polygon, and polygon-polygon overlap detection |
| `ST_ISVALID(geojson)` | Full GeoJSON structure validation (Point, Polygon, LineString, MultiPoint) |
| `ST_ISVALIDDETAILED(geojson)` | Returns `{ valid, reason }` with specific validation error messages |
| `ST_AREA(polygon)` | Spherical excess formula |

Results are geometrically correct but may differ slightly from Cosmos DB's exact values due to different calculation methods. For precision-critical geospatial testing, use the real Cosmos DB.

---

## Request Charges (RU)

All operations return a synthetic request charge of `1.0 RU`. There is no attempt to simulate real RU consumption. If your code makes decisions based on RU consumption, test with the real Cosmos DB.

---

## Consistency Levels

All operations execute with immediate consistency (equivalent to `Strong` in real Cosmos DB). There is no simulation of eventual consistency, session consistency, or stale reads. If your code is sensitive to consistency level behaviour, test with the real Cosmos DB.

---

## Intentionally Out of Scope

These features require infrastructure that is fundamentally incompatible with an in-memory emulator. Each has a skipped test documenting why.

| Feature | Reason |
|---------|--------|
| Client encryption keys | Requires Azure Key Vault integration and MDE/Always Encrypted SDK internals |
