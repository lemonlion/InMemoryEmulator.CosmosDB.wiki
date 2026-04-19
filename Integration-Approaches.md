There are three ways to integrate CosmosDB.InMemoryEmulator into your tests. Each has different trade-offs around production code changes, fidelity, and setup complexity.

> **New in 3.0.0:** `InMemoryCosmos.Create()` and `InMemoryCosmos.Builder()` provide the simplest high-fidelity setup for non-DI tests. See [Getting Started — InMemoryCosmos](Getting-Started#quick-start--inmemorycosmos-recommended-for-non-di).

> **Custom factory interface?** If your production code accesses Cosmos through a custom factory interface (e.g. `IDatabaseClientFactory`) rather than registering `CosmosClient`/`Container` directly in DI, see [Pattern 5 (Direct)](Dependency-Injection#pattern-5-custom-factory-interface--direct-inmemoryclient) and [Pattern 6 (FakeCosmosHandler)](Dependency-Injection#pattern-6-custom-factory-interface--fakecosmoshandler-zero-production-changes) in the DI guide. Pattern 6 requires **zero production code changes**.

## At a Glance

There are two independent decisions when integrating the emulator. You can mix and match freely — each column in one table can be combined with any column in the other.

### Decision 1: How You Initialise It

| **Approach →** | DI Extensions (Recommended for DI) | Direct Instantiation |
|---|---|---|
| **Requires DI** | Yes | No |
| **Setup** | `services.UseInMemoryCosmosDB()` — one line | `InMemoryCosmos.Create(...)` or `InMemoryCosmos.Builder()...` |
| **Auto-detects registrations** | Yes — replaces existing bindings | N/A |
| **Test setup & fault injection** | Via DI callbacks | Via `cosmos.SetupContainer()` / `cosmos.Handler` |
| **Best for** | Integration/Component/Acceptance tests with `WebApplicationFactory` | Unit/component tests without DI or `WebApplicationFactory` |

### Decision 2: How We Handle It vs Other In-Memory Implementations

| **Dimension** | **Our Approach: `FakeCosmosHandler`** | **Other In-Memory Implementations** |
|---|---|---|
| **Wiring** | `CosmosClient` (SDK)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↓ GetContainer()<br>`Container` (SDK)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↓ HTTP<br>`FakeCosmosHandler`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↓<br>`InMemoryContainer` | Fake `CosmosClient` / fake `Container` subclasses — operations execute directly against in-memory storage without involving the SDK |
| **How it works** | A real `CosmosClient` with an intercepted HTTP layer — `client.GetContainer()` returns a real SDK `Container`, which serializes requests and builds HTTP messages exactly as in production; `FakeCosmosHandler` (a custom `HttpMessageHandler`) intercepts them before they reach the network and routes them to an `InMemoryContainer` | Fake subclasses override SDK methods directly — your code calls their methods; all operations execute against in-memory storage without involving the SDK HTTP pipeline |
| **Production code changes** | **None** | `.ToFeedIterator()` → `.ToFeedIteratorOverridable()` (if using LINQ) |
| **Serialization** | Your configured `CosmosSerializer` / `CosmosClientOptions` **is exercised** — serialization mismatches are caught | Built-in Newtonsoft camelCase — any `CosmosSerializer` on `CosmosClientOptions` is **not exercised** |
| **SQL queries** | SDK builds an HTTP query request → `FakeCosmosHandler` extracts the SQL → `CosmosSqlParser` executes it | `CosmosSqlParser` executes SQL directly against in-memory data |
| **LINQ queries** | SDK translates LINQ → Cosmos SQL → `CosmosSqlParser` executes it¹ | LINQ-to-Objects — `.Where()` and `.OrderBy()` run as C# delegates¹ |
| **SDK fidelity** | **Highest** — real SDK serialization, HTTP request construction, query plan generation, partition key range discovery, and response deserialization all execute; only the network call is intercepted | Lower — bypasses SDK entirely; no HTTP request/response cycle, no SDK serialization, no retry logic |
| **Multi-container** | `InMemoryCosmos.Builder()` or DI `AddContainer()` — dispatches by container name | Varies by implementation |
| **Fault injection** | Yes (429s, 503s, timeouts) | No — there's no HTTP layer to inject faults into |
| **Query / request logging** | Yes | No |
| **Pagination** | SDK-compatible continuation tokens (opaque, same format as production) | Offset-based (integer continuation tokens) |
| **Setup complexity** | **Minimal** | Minimal |
| **Best for** | **Recommended for all scenarios** — maximum confidence; zero production code changes; full SDK fidelity | Quick tests where simplest setup matters more than SDK fidelity |

All approaches support CRUD operations (create, read, upsert, replace, delete, patch) and SQL queries via `CosmosSqlParser`. All run entirely in-process — nothing goes over the network.

¹ **Why LINQ execution differs:** With fake subclasses, `GetItemLinqQueryable<T>()` returns a LINQ-to-Objects queryable — `.Where()` and `.OrderBy()` execute as C# delegates directly against in-memory data. With `FakeCosmosHandler`, the real SDK's `CosmosLinqQueryProvider` translates your LINQ expression tree into Cosmos DB SQL, and the handler executes that SQL through `CosmosSqlParser`. This means `FakeCosmosHandler` is the only approach that tests the SDK's LINQ-to-SQL translation — if the SDK can't translate a LINQ expression, you'll find out during testing rather than in production.

### Combining the Two Decisions

| **Wiring ↓ \ Init →** | **DI Extensions** | **Direct Instantiation** |
|---|---|---|
| **Replaces CosmosClient + Container** | `UseInMemoryCosmosDB()` | `InMemoryCosmos.Create(...)` or `InMemoryCosmos.Builder()...` |
| **Replaces Container only** | `UseInMemoryCosmosContainers()` | N/A |

> **Note:** `UseInMemoryCosmosContainers()` also uses `FakeCosmosHandler` internally (new in 4.0). The only difference is that it does **not** replace the production `CosmosClient` registration — only `Container` registrations are replaced. See [Limitations](#limitations-of-useinmemorycosmoscontainers) below.

---

## DI Extensions (Recommended)

**Start here.** Covers the vast majority of test scenarios with one line of setup. Full guide: [Dependency Injection](Dependency-Injection).

### Quick Example

```csharp
// Replaces both CosmosClient and Container registrations with in-memory equivalents
builder.ConfigureTestServices(services =>
{
    services.UseInMemoryCosmosDB();
});
```

Or, to replace only `Container` registrations, leaving any `CosmosClient` registration untouched:

```csharp
builder.ConfigureTestServices(services =>
{
    services.UseInMemoryCosmosContainers();
});
```

> **New in 4.0:** `UseInMemoryCosmosContainers()` now uses `FakeCosmosHandler` internally — same full SDK fidelity as `UseInMemoryCosmosDB()`. `.ToFeedIterator()` works natively, no `ProductionExtensions` package needed. See [What's New in 4.0](Whats-New-In-4.0).
>
> **⚠️ Limitation:** Only `Container` instances resolved directly from DI are replaced. If your production code uses `CosmosClient.GetContainer()`, those containers will NOT go through the in-memory handler. Use `UseInMemoryCosmosDB()` instead if your code depends on `CosmosClient`.

Existing registrations are automatically replaced with in-memory equivalents. See the [DI guide](Dependency-Injection) for zero-config auto-detect, explicit container configuration, typed clients, and more.

### Pros

- ✅ One-liner setup
- ✅ Zero-config auto-detect of existing registrations
- ✅ Automatically matches existing service lifetimes

### Cons

- ❌ Requires DI in the system under test

### When to Use

- Integration/Component/Acceptance tests with `WebApplicationFactory`
- Any system that uses DI for Cosmos registrations
- **Default choice for most projects**

---

## `InMemoryCosmos` (Uses `FakeCosmosHandler` - Recommended for all Non-DI situations)

**New in 3.0.0.** The simplest way to get full SDK fidelity without DI. Handles all `FakeCosmosHandler` wiring internally.

### Single Container

```csharp
using var cosmos = InMemoryCosmos.Create("orders", "/customerId");

// Real SDK Container — all calls go through FakeCosmosHandler
var container = cosmos.Container;
await container.CreateItemAsync(order, new PartitionKey(order.CustomerId));

// Test setup
cosmos.SetupContainer().RegisterUdf("discount", args => (double)args[0] * 0.9);

// Fault injection
cosmos.Handler.FaultInjector = req => new HttpResponseMessage((HttpStatusCode)429);
```

### Multi-Container

```csharp
using var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .AddContainer("products", "/categoryId")
    .WrapHandler(h => new MyTrackingHandler(h))
    .ConfigureOptions(opts => opts.Serializer = mySerializer)
    .Build();

var client = cosmos.Client;
cosmos.SetupContainer("orders").RegisterStoredProcedure("myProc", (pk, args) => "result");
cosmos.GetHandler("orders").FaultInjector = req => ...;
cosmos.SetFaultInjector(req => ...); // all containers
```

### Multi-Database

See [Multi-Database](Multi-Database) for `AddDatabase()` with overlapping container names.

### Hierarchical Partition Keys

```csharp
using var cosmos = InMemoryCosmos.Create("orders",
    new[] { "/tenantId", "/customerId" });
```

---

## `FakeCosmosHandler` — How It Works

`FakeCosmosHandler` is the core of this library. It's a custom `HttpMessageHandler` injected into a real `CosmosClient`. The SDK builds and serializes HTTP requests exactly as in production; `FakeCosmosHandler` intercepts them before they leave the process and serves responses from the in-memory store. **Your production code stays completely untouched** — including `.ToFeedIterator()` and all LINQ operations.

You never need to wire `FakeCosmosHandler` directly — `InMemoryCosmos.Create()`, `InMemoryCosmos.Builder()`, `UseInMemoryCosmosDB()`, and `UseInMemoryCosmosContainers()` all handle this automatically. The details below explain what's happening under the hood.

### Fault Injection

Simulate transient failures, throttling, and timeouts:

```csharp
using var cosmos = InMemoryCosmos.Create("orders", "/customerId");

cosmos.Handler.FaultInjector = request =>
{
    // Simulate 429 throttling on write operations
    if (request.Method == HttpMethod.Post)
    {
        return new HttpResponseMessage((HttpStatusCode)429)
        {
            Headers = { RetryAfter = new RetryConditionHeaderValue(TimeSpan.FromMilliseconds(1)) }
        };
    }
    return null; // No fault — proceed normally
};

// Don't inject faults on SDK metadata requests
cosmos.Handler.FaultInjectorIncludesMetadata = false;
```

For multi-container setups, inject faults per container or globally:

```csharp
using var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .AddContainer("products", "/categoryId")
    .Build();

// Per-container fault injection
cosmos.GetHandler("orders").FaultInjector = req => ...;

// All containers at once
cosmos.SetFaultInjector(req => ...);
```

### SDK Compatibility Verification

Detect breaking changes in the Cosmos SDK before they cause silent data corruption:

```csharp
// Call once during test suite setup (e.g. in a collection fixture)
await FakeCosmosHandler.VerifySdkCompatibilityAsync();
```

### Query and Request Logging

```csharp
using var cosmos = InMemoryCosmos.Create("orders", "/customerId");

// ... run tests ...

// After running tests
foreach (var request in cosmos.Handler.RequestLog)
    Console.WriteLine(request);  // "POST /dbs/db/colls/orders/docs"

foreach (var query in cosmos.Handler.QueryLog)
    Console.WriteLine(query);    // "SELECT * FROM c WHERE c.status = 'active'"
```

### Hierarchical Partition Key Prefix Queries

When querying with a **prefix** of a hierarchical (composite) partition key — e.g. querying by `tenantId` only on a container with PK paths `["/tenantId", "/category", "/date"]` — the Cosmos SDK strips the prefix key at the transport layer and routes by partition key range ID instead. This means `FakeCosmosHandler` never sees the partition key in the HTTP request.

`InMemoryCosmos` handles this transparently by wrapping the `Container` with a decorator that captures the partition key from your query methods and forwards it to the handler via `AsyncLocal`. This works for both SQL queries (`GetItemQueryIterator`) and LINQ queries (`.GetItemLinqQueryable().ToFeedIterator()`).

```csharp
using var cosmos = InMemoryCosmos.Create("events",
    new[] { "/tenantId", "/category", "/date" });

var container = cosmos.Container;

// Query with PK prefix — just works
var prefixPk = new PartitionKeyBuilder().Add("tenant-1").Build();
var iterator = container.GetItemQueryIterator<Event>(
    "SELECT * FROM c",
    requestOptions: new QueryRequestOptions { PartitionKey = prefixPk });
```

### Strengths

- ✅ **Zero production code changes** — no `.ToFeedIteratorOverridable()`, no extra NuGet packages
- ✅ Highest fidelity — real SDK serialization, HTTP request construction, query plan generation, partition key range discovery, and response deserialization all execute; only the network call is intercepted
- ✅ Your configured `CosmosSerializer` / `CosmosClientOptions` is exercised — serialization mismatches are caught
- ✅ LINQ-to-SQL translation tested — the SDK translates your LINQ into Cosmos SQL, which `CosmosSqlParser` then executes
- ✅ Fault injection for testing retry/throttle handling
- ✅ Query and request logging
- ✅ SDK-compatible continuation tokens (opaque, same format as production)
- ✅ Multi-container routing
- ✅ Custom `DelegatingHandler` wrapping via `WrapHandler()` on the builder
- ✅ Queries with a hierarchical partition key prefix work transparently

### Limitations

- Slightly slower than direct in-memory calls (HTTP pipeline overhead, though still in-process)
- Requires `ConnectionMode.Gateway` (Cosmos's direct mode bypasses `HttpMessageHandler`)
- All approaches (`InMemoryCosmos`, DI extensions) use this handler — the limitations above apply universally

---

## `InMemoryContainer` (Deprecated)

> **⚠️ Deprecated.** Direct usage of `InMemoryContainer` bypasses the SDK pipeline — no serialization testing, no LINQ-to-SQL translation, no fault injection, and `.ToFeedIterator()` doesn't work natively. Use `InMemoryCosmos.Create()` for non-DI tests, or `UseInMemoryCosmosDB()` / `UseInMemoryCosmosContainers()` for DI tests. See [What's New in 4.0](Whats-New-In-4.0) and the [Migration Guide](Migration-Guide).

---

## `InMemoryCosmosClient` (Deprecated)

> **⚠️ Deprecated.** `InMemoryCosmosClient` is marked `[Obsolete]` in 4.0. It bypasses the SDK pipeline entirely. Use `InMemoryCosmos.Create()` / `InMemoryCosmos.Builder()` for non-DI tests, or `UseInMemoryCosmosDB()` for DI tests. See [What's New in 4.0](Whats-New-In-4.0) and the [Migration Guide](Migration-Guide).

---

## Combining Approaches

The two decisions are **orthogonal** — pick one from each axis. A common pattern:

1. **DI-based tests (replaces CosmosClient + Container)** → `UseInMemoryCosmosDB()` — one-line setup
2. **DI-based tests (Container-only)** → `UseInMemoryCosmosContainers()` — keeps production CosmosClient
3. **Non-DI tests** → `InMemoryCosmos.Create()` or `InMemoryCosmos.Builder()` — full fidelity, no manual wiring

## Limitations of `UseInMemoryCosmosContainers()`

`UseInMemoryCosmosContainers()` replaces only `Container` registrations in DI. It does **not** touch the production `CosmosClient`. This means:

- **If production code uses `CosmosClient.GetContainer()`**, those containers will still point to the production endpoint. Only containers resolved directly via `IServiceProvider.GetRequiredService<Container>()` are replaced.
- **Use `UseInMemoryCosmosDB()` instead** if your production repositories receive `CosmosClient` and call `GetContainer()` on it.
- **The hidden internal `CosmosClient` is not accessible via DI.** If you need access to the `CosmosClient` for test assertions, use `UseInMemoryCosmosDB()` with its `OnClientCreated` callback.

`UseInMemoryCosmosContainers()` is designed for the pattern where repositories depend on `Container` directly (injected via DI), and the `CosmosClient` is either not registered or is used only as a factory for `Container` instances during startup.

## Decision Flowchart

```
1. How do you wire it up?
   ├── System uses DI?
   │   ├── Code depends on CosmosClient? → UseInMemoryCosmosDB()
   │   └── Code depends on Container only? → UseInMemoryCosmosContainers()
   └── No DI / unit test? → InMemoryCosmos.Create() or InMemoryCosmos.Builder()
```
