This document lists all known areas where the in-memory emulator differs from real Azure Cosmos DB. These are documented so you can make informed decisions about which behaviours matter for your tests.

## Limitations

| Area | Status | Notes |
|------|--------|-------|
| Spatial functions | ⚠️ Approximations | All 6 functions implemented with real geometry (haversine, point-in-polygon, spherical excess); results may differ slightly from Cosmos DB |
| Cross-partition transactions | ❌ Not supported | Batches are single-partition only (matches real Cosmos DB) |
| Analytical store (Synapse) | ❌ Not simulated | OLAP context not available |
| Continuous backup / PITR | ✅ Supported | `RestoreToPointInTime(DateTimeOffset)` replays the change feed to reconstruct state |
| IndexingPolicy | ⚠️ Stub | Accepted and stored but doesn't affect query performance |
| TTL eviction | ⚠️ Lazy | Expired items removed on next read, not proactively |
| Resource IDs | ⚠️ Synthetic | Valid format but doesn't match real Cosmos RIDs |
| Throughput (RU/s) | ⚠️ Synthetic | Returns 400 RU/s; doesn't affect behaviour |
| `FeedRange` filtering | ✅ Supported | Set `FeedRangeCount` > 1 to scope queries and change feed by FeedRange |
| `AllVersionsAndDeletes` mode | ⚠️ Via checkpoint | Use `GetChangeFeedIterator<T>(checkpoint)` for all versions and delete tombstones; `ChangeFeedMode.AllVersionsAndDeletes` is internal in SDK |
| Users / permissions | ❌ Not implemented | Throws `NotImplementedException` |
| Client encryption keys | ❌ Not implemented | Requires Azure Key Vault; not meaningful for in-memory testing |
| Triggers | ⚠️ C# handlers | Pre/post triggers execute via `RegisterTrigger()` with C# handlers; JavaScript bodies are not interpreted |
| Conflict resolution policy | ⚠️ Stored only | Policy is stored on `ContainerProperties` and returned but not enforced at runtime |
| Full-text search | ⚠️ Approximate | `FULLTEXTCONTAINS`, `FULLTEXTCONTAINSALL`, `FULLTEXTCONTAINSANY`, `FULLTEXTSCORE`, `ORDER BY RANK` implemented with case-insensitive substring matching (no stemming, no BM25 scoring, no indexing policy required) |
| Vector search | ❌ Not implemented | `VECTORDISTANCE` requires vector indexing infrastructure |
| `CreateAndInitializeAsync` | ❌ Not available | Static factory method on `CosmosClient` cannot be overridden; use `new InMemoryCosmosClient()` directly |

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

### 4. Triggers Use C# Handlers (Not JavaScript)

**Real Cosmos DB:** Pre-triggers and post-triggers execute server-side JavaScript before/after create, replace, and delete operations. A pre-trigger can modify the document before it's persisted.

**InMemoryContainer:** Triggers execute via `RegisterTrigger()` with C# handlers (`Func<JObject, JObject>` for pre-triggers, `Action<JObject>` for post-triggers). JavaScript trigger bodies registered via `CreateTriggerAsync` are stored but not interpreted. Pre-triggers can modify documents before persistence; post-trigger failures roll back the write.

**Impact:** Low. Use `RegisterTrigger()` to implement trigger logic in C# instead of JavaScript. Trigger invocations are controlled via `ItemRequestOptions.PreTriggers` / `PostTriggers`, matching the real SDK API surface.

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

### 9. Subquery ORDER BY and OFFSET/LIMIT Not Evaluated

**Real Cosmos DB:** Subqueries support `ORDER BY`, `OFFSET`, and `LIMIT` clauses, evaluated within the subquery scope.

**InMemoryContainer:** Subquery evaluation only applies `WHERE` filtering. `ORDER BY` and `OFFSET`/`LIMIT` clauses in subqueries are ignored.

**Impact:** Low. Only affects complex queries that rely on ordered or paginated subqueries.

**Test:** `SubqueryOrderByTests.Subquery_WithOrderByAndLimit_ShouldReturnOrderedSubset` (skipped)

---

### 10. Array Functions Don't Accept Literal Arrays

**Real Cosmos DB:** `ARRAY_CONTAINS([1,2,3], 2)` works with inline array literals.

**InMemoryContainer:** Array functions (`ARRAY_CONTAINS`, `ARRAY_LENGTH`, `ARRAY_SLICE`) only accept identifier references (e.g. `c.tags`), not inline array literals.

**Impact:** Low. Literal arrays in SQL queries are uncommon in practice.

**Test:** `ArrayFunctionLiteralTests.ArrayContains_WithLiteralArray_ShouldWork` (skipped)

---

### 11. GetCurrentDateTime() Evaluated Per-Row

**Real Cosmos DB:** `GetCurrentDateTime()` returns a consistent timestamp for all rows in a single query execution.

**InMemoryContainer:** Each row evaluation calls `DateTime.UtcNow` independently, so timestamps may differ by sub-millisecond amounts across rows.

**Impact:** Negligible. The drift is sub-millisecond and irrelevant for all practical purposes.

**Test:** `GetCurrentDateTimeConsistencyTests.GetCurrentDateTime_ShouldReturnSameValueForAllRows` (skipped)

---

### 12. LINQ Queryable Options Ignored

**Real Cosmos DB:** `GetItemLinqQueryable` respects `linqSerializerOptions` and `continuationToken` parameters.

**InMemoryContainer:** Both `linqSerializerOptions` and `continuationToken` parameters are ignored. The emulator uses Newtonsoft.Json internally and doesn't support custom LINQ serializer options.

**Impact:** Low. Only affects code that customises LINQ serialization or uses continuation tokens with LINQ queries.

**Test:** `LinqQueryableOptionsTests.GetItemLinqQueryable_WithSerializerOptions_ShouldRespectOptions` (skipped)

---

### 13. Undefined vs Null Not Distinguished in ORDER BY

**Real Cosmos DB:** Has a deterministic type ordering: undefined < null < boolean < number < string < array < object. Missing fields (undefined) sort before explicit null values.

**InMemoryContainer:** Both undefined and null are treated as null/missing in ORDER BY, so they sort together.

**Impact:** Low. Only affects queries that depend on the specific ordering of undefined vs null values.

**Test:** `UndefinedNullOrderByTests.OrderBy_ShouldDistinguishUndefinedFromNull` (skipped)

---

### 14. Full-Text Search Uses Naive Matching (Not BM25)

**Real Cosmos DB:** Full-text search requires a full-text indexing policy on the container. Functions use NLP tokenization with stemming and stop-word removal. `FULLTEXTSCORE` computes BM25 relevance scores with inverse document frequency and document length normalization.

**InMemoryContainer:** Full-text functions work on any container without indexing configuration. Uses case-insensitive substring matching (no stemming). `FULLTEXTSCORE` returns a naive term-frequency count (total occurrences of search terms).

**Impact:** Low. Relative ordering is usually correct. Absolute scores differ. No stemming means "running" won't match "runs". No indexing policy validation means queries don't fail on misconfigured containers.

**Tests:** `FullTextSearchDivergentBehaviorTests.FullTextScore_UsesNaiveTermFrequency_NotBM25`, `FullTextSearchDivergentBehaviorTests.FullTextContains_NoStemming_LiteralMatchOnly`, `FullTextSearchDivergentBehaviorTests.FullTextContains_WorksWithoutFullTextIndexPolicy`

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
| Vector search (`VECTORDISTANCE`) | Requires vector indexing infrastructure (DiskANN, flat, quantized flat) |
| Client encryption keys | Requires Azure Key Vault integration and MDE/Always Encrypted SDK internals |
| User management | Administrative feature for database-level access control; no authentication layer in emulator |
