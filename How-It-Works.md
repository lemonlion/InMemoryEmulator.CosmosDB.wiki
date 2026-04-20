# How It Works

All recommended approaches use `FakeCosmosHandler` under the hood. Here's how it compares to other in-memory implementations:

| **Dimension** | **Our Approach: `FakeCosmosHandler`** | **Other In-Memory Implementations** |
|---|---|---|
| **Wiring** | `CosmosClient` (SDK)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↓ GetContainer()<br>`Container` (SDK)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↓ HTTP<br>`FakeCosmosHandler`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↓<br>`InMemoryContainer` | Fake `CosmosClient` / fake `Container` subclasses — operations execute directly against in-memory storage without involving the SDK |
| **How it works** | A real `CosmosClient` with an intercepted HTTP layer — `client.GetContainer()` returns a real SDK `Container`, which serializes requests and builds HTTP messages exactly as in production; `FakeCosmosHandler` (a custom `HttpMessageHandler`) intercepts them before they reach the network and routes them to an `InMemoryContainer` | Fake subclasses override SDK methods directly — your code calls their methods; all operations execute against in-memory storage without involving the SDK HTTP pipeline |
| **Production code changes** | **None** | May require production changes (e.g. for LINQ support) |
| **Serialization** | Your configured `CosmosSerializer` / `CosmosClientOptions` **is exercised** — serialization mismatches are caught | Built-in Newtonsoft camelCase — any `CosmosSerializer` on `CosmosClientOptions` is **not exercised** |
| **SQL queries** | SDK builds an HTTP query request → `FakeCosmosHandler` extracts the SQL → `CosmosSqlParser` executes it | Usually N/A |
| **LINQ queries** | SDK translates LINQ → Cosmos SQL → `CosmosSqlParser` executes it¹ | LINQ-to-Objects — `.Where()` and `.OrderBy()` run as C# delegates¹ |
| **SDK fidelity** | **Highest** — real SDK serialization, HTTP request construction, query plan generation, partition key range discovery, and response deserialization all execute; only the network call is intercepted | Lower — bypasses SDK entirely; no HTTP request/response cycle, no SDK serialization, no retry logic |
| **Multi-container** | `InMemoryCosmos.Builder()` or DI `AddContainer()` — dispatches by container name | Varies by implementation |
| **Fault injection** | Yes (429s, 503s, timeouts) | No — there's no HTTP layer to inject faults into |
| **Query / request logging** | Yes | No |
| **Pagination** | SDK-compatible continuation tokens (opaque, same format as production) | Offset-based (integer continuation tokens) |
| **Setup complexity** | **Minimal** | Minimal |

All approaches support CRUD operations (create, read, upsert, replace, delete, patch) and SQL queries via `CosmosSqlParser`. All run entirely in-process — nothing goes over the network.

¹ **Why LINQ execution differs:** With fake subclasses, `GetItemLinqQueryable<T>()` returns a LINQ-to-Objects queryable — `.Where()` and `.OrderBy()` execute as C# delegates directly against in-memory data. With `FakeCosmosHandler`, the real SDK's `CosmosLinqQueryProvider` translates your LINQ expression tree into Cosmos DB SQL, and the handler executes that SQL through `CosmosSqlParser`. This means `FakeCosmosHandler` is the only approach that tests the SDK's LINQ-to-SQL translation — if the SDK can't translate a LINQ expression, you'll find out during testing rather than in production.

---

For deeper details on `FakeCosmosHandler` internals — fault injection, query logging, SDK compatibility verification, hierarchical partition key prefix queries, and more — see [`FakeCosmosHandler` — How It Works](Integration-Approaches#fakecosmoshandler--how-it-works) on the Integration Approaches page.
