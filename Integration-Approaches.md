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

### Decision 2: Which Layer You Replace

| **Approach →** | **`FakeCosmosHandler` (Recommended)** | <sub>**`InMemoryCosmosClient` (Not Recommended)**</sub> | <sub>**`InMemoryContainer` (Not Recommended)**</sub> |
|---|---|---|---|
| **Wiring** | `CosmosClient` (SDK)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↓ GetContainer()<br>`Container` (SDK)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↓ HTTP<br>`FakeCosmosHandler`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↓<br>`InMemoryContainer` | <sub>`InMemoryCosmosClient`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↓ GetContainer()<br>`InMemoryContainer`</sub> | <sub>`InMemoryContainer`</sub> |
| **How it works** | A real `CosmosClient` with an intercepted HTTP layer — `client.GetContainer()` returns a real SDK `Container`, which serializes requests and builds HTTP messages exactly as in production; `FakeCosmosHandler` (a custom HttpMessageHandler) intercepts them before they reach the network and routes them to an `InMemoryContainer` | <sub>`InMemoryCosmosClient` is a fake `CosmosClient` subclass — `GetContainer()` returns `InMemoryContainer` instances (instead of SDK `Container`s); operations execute directly against in-memory storage without involving the SDK</sub> | <sub>`InMemoryContainer` is a fake `Container` subclass — your code calls its methods directly; all operations execute against in-memory storage without involving the SDK</sub> |
| **Production code changes** | **None** | <sub>`.ToFeedIterator()` → `.ToFeedIteratorOverridable()`¹</sub> | <sub>`.ToFeedIterator()` → `.ToFeedIteratorOverridable()`¹</sub> |
| **Serialization** | Your configured `CosmosSerializer` / `CosmosClientOptions` **is exercised** — serialization mismatches are caught | <sub>Built-in Newtonsoft camelCase — any `CosmosSerializer` on `CosmosClientOptions` is **not exercised**</sub> | <sub>Built-in Newtonsoft camelCase — any `CosmosSerializer` on `CosmosClientOptions` is **not exercised**</sub> |
| **SQL queries** | SDK builds an HTTP query request → `FakeCosmosHandler` extracts the SQL → `CosmosSqlParser` executes it | <sub>`CosmosSqlParser` executes SQL directly against in-memory data</sub> | <sub>`CosmosSqlParser` executes SQL directly against in-memory data</sub> |
| **LINQ queries** | SDK translates LINQ → Cosmos SQL → `CosmosSqlParser` executes it² | <sub>LINQ-to-Objects — `.Where()` and `.OrderBy()` run as C# delegates²</sub> | <sub>LINQ-to-Objects — `.Where()` and `.OrderBy()` run as C# delegates²</sub> |
| **SDK fidelity** | **Highest** — real SDK serialization, HTTP request construction, query plan generation, partition key range discovery, and response deserialization all execute; only the network call is intercepted | <sub>Lower — same as `InMemoryContainer` but adds `GetContainer()`/`GetDatabase()` routing and database management APIs</sub> | <sub>Lower — bypasses SDK entirely; no HTTP request/response cycle, no SDK serialization, no retry logic</sub> |
| **Multi-container** | `InMemoryCosmos.Builder()` or DI `AddContainer()` — dispatches by container name | <sub>`client.GetContainer()` returns different containers, created lazily on first access</sub> | <sub>One container per instance</sub> |
| **Fault injection** | Yes (429s, 503s, timeouts) | <sub>No</sub> | <sub>No</sub> |
| **Query / request logging** | Yes | <sub>No</sub> | <sub>No</sub> |
| **Pagination** | SDK-compatible continuation tokens (opaque, same format as production) | <sub>Offset-based (integer continuation tokens)</sub> | <sub>Offset-based (integer continuation tokens)</sub> |
| **Setup complexity** | **Minimal** | <sub>Minimal</sub> | <sub>Minimal</sub> |
| **Best for** | **Recommended for all scenarios** — maximum confidence; zero production code changes; full SDK fidelity (with DI: `UseInMemoryCosmosDB()` for one-line setup) | <sub>Quick non-DI tests needing multi-container or `CosmosClient.GetContainer()` routing, without SDK fidelity</sub> | <sub>Quick non-DI tests where simplest setup matters more than SDK fidelity</sub> |

> **`InMemoryCosmosClient` vs `InMemoryContainer`:** Both bypass the SDK pipeline and share the same fidelity characteristics (same serialization, same LINQ-to-Objects, same pagination). The only difference is scope — `InMemoryContainer` gives you a single container, while `InMemoryCosmosClient` gives you a `CosmosClient` with `GetContainer()`/`GetDatabase()` routing, lazy container creation, and database management APIs. Choose `InMemoryCosmosClient` when your production code depends on `CosmosClient` rather than `Container`.

All three approaches support CRUD operations (create, read, upsert, replace, delete, patch) and SQL queries via `CosmosSqlParser`. All run entirely in-process — nothing goes over the network.

### Combining the Two Decisions

| **Wiring ↓ \ Replacement →** | **`FakeCosmosHandler` (Recommended)** | <sub>**`InMemoryCosmosClient` (Not Recommended)**</sub> | <sub>**`InMemoryContainer` (Not Recommended)**</sub> |
|---|---|---|---|
| **DI Extensions** | `UseInMemoryCosmosDB()` | <sub>`UseInMemoryCosmosDB<TClient>()` — typed client subclasses only</sub> | <sub>`UseInMemoryCosmosContainers()`</sub> |
| **Direct Instantiation** | `InMemoryCosmos.Create(...)` or `InMemoryCosmos.Builder()...` | <sub>`new InMemoryCosmosClient()` — multi-container via `GetContainer()`</sub> | <sub>`new InMemoryContainer(...)` passed to code under test</sub> |

¹ Not needed if you don't use LINQ `.ToFeedIterator()`.

² **Why LINQ execution differs:** With `InMemoryContainer` and `InMemoryCosmosClient`, `GetItemLinqQueryable<T>()` returns a LINQ-to-Objects queryable — `.Where()` and `.OrderBy()` execute as C# delegates directly against in-memory data. With `FakeCosmosHandler`, the real SDK's `CosmosLinqQueryProvider` translates your LINQ expression tree into Cosmos DB SQL, and the handler executes that SQL through `CosmosSqlParser`. This means `FakeCosmosHandler` is the only approach that tests the SDK's LINQ-to-SQL translation — if the SDK can't translate a LINQ expression, you'll find out during testing rather than in production.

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

Or, to replace only `Container` registrations, leaving any `CosmosClient` registration untouched.

> **⚠️ Not recommended.** This approach lacks full SDK fidelity, can have behavioural differences to a real Cosmos DB, and does not support `.ToFeedIterator()`. Use `UseInMemoryCosmosDB()` above instead where possible.

```csharp
builder.ConfigureTestServices(services =>
{
    services.UseInMemoryCosmosContainers();
});
```

Existing registrations are automatically replaced with in-memory equivalents. See the [DI guide](Dependency-Injection) for zero-config auto-detect, explicit container configuration, typed clients, and more.

### Pros

- ✅ One-liner setup
- ✅ Zero-config auto-detect of existing registrations
- ✅ Automatically matches existing service lifetimes

### Cons

- ❌ Requires DI in the system under test

### Cons (Only applies to usage of `UseInMemoryCosmosContainers()`)

- ❌ Needs `.ToFeedIteratorOverridable()` for LINQ `.ToFeedIterator()` support (not an issue with `UseInMemoryCosmosDB()`, which uses `FakeCosmosHandler` internally)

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

## `FakeCosmosHandler` (Manual Wiring)

> **⚠️ v3.0.0 change:** `CreateClient()`, `WrapClient()`, and `CreateRouter()` are now `internal`. Use `InMemoryCosmos.Create()` or `InMemoryCosmos.Builder()` instead — they handle all wiring automatically. See the [Migration Guide](Migration-Guide) for upgrade instructions.
>
> The manual wiring examples below are preserved for reference but are no longer the recommended approach for new code.

**Best for:** Maximum confidence; zero production code changes; testing retry/throttle handling; LINQ-to-SQL translation fidelity; verifying serializer configuration. This is what `UseInMemoryCosmosDB()` uses internally.

### How It Works

`FakeCosmosHandler` is a custom `HttpMessageHandler` injected into a real `CosmosClient`. The SDK builds and serializes HTTP requests exactly as in production; `FakeCosmosHandler` intercepts them before they leave the process and serves responses from an `InMemoryContainer`. **Your production code stays completely untouched** — including `.ToFeedIterator()` and all LINQ operations.

> 💡 **`UseInMemoryCosmosDB()` does this for you.** The DI extension method creates `InMemoryContainer`s, wraps them in `FakeCosmosHandler`s, and wires everything into a real `CosmosClient` automatically. The manual setup below is only needed for direct instantiation (no DI) or when you need fine-grained control over the handler.

### Step-by-Step

**1. Create the in-memory container and handler:**

```csharp
var inMemoryContainer = new InMemoryContainer("orders", "/customerId");
var handler = new FakeCosmosHandler(inMemoryContainer);
```

**2. Create a `CosmosClient` — use `CreateClient()` (simplest) or manual wiring:**

**Option A — `CreateClient()` (recommended):**

```csharp
var client = handler.CreateClient();
```

`CreateClient()` builds a `CosmosClient` with `ConnectionMode.Gateway` and wraps it with automatic [partition key prefix capturing](#hierarchical-partition-key-prefix-queries). This is all you need for most test setups.

**Option B — Manual `HttpClientFactory` (when you need custom `CosmosClientOptions`):**

```csharp
var client = new CosmosClient(
    "AccountEndpoint=https://localhost:9999/;AccountKey=dGVzdGtleQ==;",
    new CosmosClientOptions
    {
        ConnectionMode = ConnectionMode.Gateway,
        LimitToEndpoint = true,
        HttpClientFactory = () => new HttpClient(handler)
    });
```

> If you use manual wiring **and** query with a hierarchical partition key prefix, wrap the client with `handler.WrapClient(client)` — see [Hierarchical Partition Key Prefix Queries](#hierarchical-partition-key-prefix-queries) below.

> The connection string doesn't matter — all requests go to the handler, never to the network. But it must be syntactically valid.

> ⚠️ **Serialization matters.** If your C# models use PascalCase properties (e.g. `Id`), you must configure the `CosmosClient` with a camelCase serializer — otherwise operations will fail with `"Item must have an 'id' property"`. Either add `[JsonProperty("id")]` to your model (simplest), or configure a custom `CosmosSerializer`:
>
> ```csharp
> new CosmosClientOptions
> {
>     ConnectionMode = ConnectionMode.Gateway,
>     LimitToEndpoint = true,
>     HttpClientFactory = () => new HttpClient(handler),
>     Serializer = new MyCamelCaseCosmosSerializer() // Your CosmosSerializer with CamelCasePropertyNamesContractResolver
> }
> ```
>
> See [Troubleshooting](Troubleshooting#item-must-have-an-id-property) for a complete example. Note that `CosmosJsonDotNetSerializer` is internal to the SDK — you'll need to supply your own `CosmosSerializer` subclass or copy one from the [Azure Cosmos DB samples](https://github.com/Azure/azure-cosmos-dotnet-v3/blob/master/Microsoft.Azure.Cosmos.Samples/Usage/SystemTextJson/CosmosSystemTextJsonSerializer.cs).

**3. Use the client exactly as production code does:**

```csharp
var container = client.GetContainer("my-database", "orders");

// CRUD operations — work as-is
await container.CreateItemAsync(
    new Order { Id = "1", CustomerId = "cust-1", Status = "active" },
    new PartitionKey("cust-1"));

var response = await container.ReadItemAsync<Order>("1", new PartitionKey("cust-1"));

// SQL queries — work as-is
var iterator = container.GetItemQueryIterator<Order>(
    "SELECT * FROM c WHERE c.status = 'active'");

// LINQ — works as-is, including .ToFeedIterator()
var linqIterator = container
    .GetItemLinqQueryable<Order>()
    .Where(o => o.Status == "active")
    .ToFeedIterator();  // ← works unchanged!
```

All CRUD operations (create, read, upsert, replace, delete, patch), SQL queries, and LINQ queries work through the same `Container` reference — no need for a separate seeding step.

**4. (Optional) Seed test data through the backing container:**

If you prefer, you can still seed data directly through the `InMemoryContainer`:

```csharp
await inMemoryContainer.CreateItemAsync(
    new Order { Id = "1", CustomerId = "cust-1", Status = "active" },
    new PartitionKey("cust-1"));
```

### Multi-Container Routing

When your production code accesses multiple containers, use `CreateClient(handlers)` (simplest) or `CreateRouter()`:

**Option A — `CreateClient(handlers)` (recommended):**

```csharp
var orders = new InMemoryContainer("orders", "/customerId");
var customers = new InMemoryContainer("customers", "/id");
var auditLog = new InMemoryContainer("audit-log", new[] { "/tenantId", "/category", "/date" });

var client = FakeCosmosHandler.CreateClient(new Dictionary<string, FakeCosmosHandler>
{
    ["orders"] = new FakeCosmosHandler(orders),
    ["customers"] = new FakeCosmosHandler(customers),
    ["audit-log"] = new FakeCosmosHandler(auditLog)
});

// All containers accessible through the same client
var ordersContainer = client.GetContainer("db", "orders");
var customersContainer = client.GetContainer("db", "customers");
var auditContainer = client.GetContainer("db", "audit-log");
```

`CreateClient(handlers)` builds a `CosmosClient` with a routing handler and wraps it with automatic [partition key prefix capturing](#hierarchical-partition-key-prefix-queries).

**Option B — `CreateRouter()` + manual `CosmosClient` (when you need custom `CosmosClientOptions`):**

```csharp
var orders = new InMemoryContainer("orders", "/customerId");
var customers = new InMemoryContainer("customers", "/id");
var auditLog = new InMemoryContainer("audit-log", new[] { "/tenantId", "/category", "/date" });

var handlers = new Dictionary<string, FakeCosmosHandler>
{
    ["orders"] = new FakeCosmosHandler(orders),
    ["customers"] = new FakeCosmosHandler(customers),
    ["audit-log"] = new FakeCosmosHandler(auditLog)
};

var router = FakeCosmosHandler.CreateRouter(handlers);

var innerClient = new CosmosClient(
    "AccountEndpoint=https://localhost:9999/;AccountKey=dGVzdGtleQ==;",
    new CosmosClientOptions
    {
        ConnectionMode = ConnectionMode.Gateway,
        LimitToEndpoint = true,
        HttpClientFactory = () => new HttpClient(router)
    });

// Wrap for PK prefix support (see Hierarchical Partition Key Prefix Queries below)
var client = FakeCosmosHandler.WrapClient(innerClient, handlers);
```

> 💡 For a DI-integrated version of multi-container routing, see [Dependency Injection — Pattern 6: Custom Factory Interface](Dependency-Injection#pattern-6-custom-factory-interface--fakecosmoshandler-zero-production-changes).

### `CreateAndInitializeAsync`

If your production code uses the static factory `CosmosClient.CreateAndInitializeAsync(...)`, the `HttpClientFactory` approach works — no production code changes needed. Use `WrapClient()` to add PK prefix support:

```csharp
var inMemoryContainer = new InMemoryContainer("orders", "/customerId");
var handler = new FakeCosmosHandler(inMemoryContainer);

var containers = new List<(string, string)> { ("myDb", "orders") };

var innerClient = await CosmosClient.CreateAndInitializeAsync(
    "AccountEndpoint=https://localhost:9999/;AccountKey=dGVzdGtleQ==;",
    containers,
    new CosmosClientOptions
    {
        ConnectionMode = ConnectionMode.Gateway,
        LimitToEndpoint = true,
        HttpClientFactory = () => new HttpClient(handler)
    });

// Wrap for PK prefix support
var client = handler.WrapClient(innerClient);
var container = client.GetContainer("myDb", "orders");
```

For multiple containers, combine with `CreateRouter()`:

```csharp
var handlers = new Dictionary<string, FakeCosmosHandler>
{
    ["orders"] = new FakeCosmosHandler(ordersContainer),
    ["customers"] = new FakeCosmosHandler(customersContainer)
};

var router = FakeCosmosHandler.CreateRouter(handlers);

var innerClient = await CosmosClient.CreateAndInitializeAsync(
    "AccountEndpoint=https://localhost:9999/;AccountKey=dGVzdGtleQ==;",
    new List<(string, string)> { ("db", "orders"), ("db", "customers") },
    new CosmosClientOptions
    {
        ConnectionMode = ConnectionMode.Gateway,
        LimitToEndpoint = true,
        HttpClientFactory = () => new HttpClient(router)
    });

// Wrap for PK prefix support
var client = FakeCosmosHandler.WrapClient(innerClient, handlers);
```

### Fault Injection

Simulate transient failures, throttling, and timeouts:

```csharp
handler.FaultInjector = request =>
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
handler.FaultInjectorIncludesMetadata = false;
```

### Handler Options

```csharp
var options = new FakeCosmosHandlerOptions
{
    CacheTtl = TimeSpan.FromMinutes(5),    // Query result cache TTL
    CacheMaxEntries = 100,                  // Max cached result sets
    PartitionKeyRangeCount = 4              // Simulated partition ranges
};

var handler = new FakeCosmosHandler(container, options);
```

### SDK Compatibility Verification

Detect breaking changes in the Cosmos SDK before they cause silent data corruption:

```csharp
// Call once during test suite setup (e.g. in a collection fixture)
await FakeCosmosHandler.VerifySdkCompatibilityAsync();
```

### Query and Request Logging

```csharp
// After running tests
foreach (var request in handler.RequestLog)
    Console.WriteLine(request);  // "POST /dbs/db/colls/orders/docs"

foreach (var query in handler.QueryLog)
    Console.WriteLine(query);    // "SELECT * FROM c WHERE c.status = 'active'"
```

### Hierarchical Partition Key Prefix Queries

When querying with a **prefix** of a hierarchical (composite) partition key — e.g. querying by `tenantId` only on a container with PK paths `["/tenantId", "/category", "/date"]` — the Cosmos SDK strips the prefix key at the transport layer and routes by partition key range ID instead. This means `FakeCosmosHandler` never sees the partition key in the HTTP request.

`CreateClient()` and `WrapClient()` solve this transparently by wrapping the `Container` with a decorator that captures the partition key from your query methods and forwards it to the handler via `AsyncLocal`. This works for both SQL queries (`GetItemQueryIterator`) and LINQ queries (`.GetItemLinqQueryable().ToFeedIterator()`).

**If you use `CreateClient()` or `WrapClient()`, queries with a PK prefix work automatically — no extra code needed:**

```csharp
var container = new InMemoryContainer("events", new[] { "/tenantId", "/category", "/date" });
var handler = new FakeCosmosHandler(container);
var client = handler.CreateClient();

var cosmosContainer = client.GetContainer("db", "events");

// Query with PK prefix — just works
var prefixPk = new PartitionKeyBuilder().Add("tenant-1").Build();
var iterator = cosmosContainer.GetItemQueryIterator<Event>(
    "SELECT * FROM c",
    requestOptions: new QueryRequestOptions { PartitionKey = prefixPk });
```

**If you construct the `CosmosClient` manually** (e.g. for custom `CosmosClientOptions` or `CreateAndInitializeAsync`), call `WrapClient()` on the result:

```csharp
var innerClient = new CosmosClient(connectionString, myCustomOptions);
var client = handler.WrapClient(innerClient);
// or for multi-container: FakeCosmosHandler.WrapClient(innerClient, handlers);
```

### `CreateClient()` vs `WrapClient()` vs Manual

| Approach | When to Use |
|----------|------------|
| `handler.CreateClient()` / `FakeCosmosHandler.CreateClient(handlers)` | Most tests — builds and wraps in one call |
| `handler.WrapClient(innerClient)` / `FakeCosmosHandler.WrapClient(innerClient, handlers)` | Custom HTTP pipeline (e.g. tracking handlers, custom `CosmosClientOptions`), `CreateAndInitializeAsync` |
| Manual `HttpClientFactory` (no wrapping) | When you don't query with a hierarchical PK prefix |

### Pros

- ✅ **Zero production code changes** — no `.ToFeedIteratorOverridable()`, no extra NuGet packages
- ✅ Highest fidelity — real SDK serialization, HTTP request construction, query plan generation, partition key range discovery, and response deserialization all execute; only the network call is intercepted
- ✅ Your configured `CosmosSerializer` / `CosmosClientOptions` is exercised — serialization mismatches are caught
- ✅ LINQ-to-SQL translation tested — the SDK translates your LINQ into Cosmos SQL, which `CosmosSqlParser` then executes
- ✅ Fault injection for testing retry/throttle handling
- ✅ Query and request logging
- ✅ SDK-compatible continuation tokens (opaque, same format as production)
- ✅ Multi-container routing via `CreateRouter()` / `CreateClient(handlers)`
- ✅ Custom `DelegatingHandler` wrapping via `WrapClient()` or `HttpMessageHandlerWrapper`
- ✅ Queries with a hierarchical partition key prefix work transparently via `CreateClient()` / `WrapClient()`

### Cons

- ❌ More setup code (connection string, `CosmosClientOptions`, handler wiring)
- ❌ Slightly slower (HTTP pipeline overhead, though still in-process)
- ❌ Requires `ConnectionMode.Gateway` (Cosmos's direct mode bypasses `HttpMessageHandler`)

### When to Use

- Maximum confidence — full SDK pipeline exercised
- Testing retry/fallback/throttle policies via fault injection
- When you can't modify production code at all
- When you need LINQ-to-SQL translation fidelity
- When you want to verify your `CosmosSerializer` configuration

---

## `InMemoryContainer` (Not Recommended)

**Best for:** Simplest setup; code that depends on `Container` directly; unit tests.

> **⚠️ Not recommended.** This approach lacks full SDK fidelity, can have behavioural differences to a real Cosmos DB, and does not support `.ToFeedIterator()`. Consider using [`InMemoryCosmos.Create()`](Integration-Approaches#fakecosmoshandler-high-fidelity) instead, which is equally simple to set up but uses `FakeCosmosHandler` for full SDK pipeline coverage with zero production code changes.

### How It Works

`InMemoryContainer` is a fake `Container` subclass backed by in-memory storage. Pass it anywhere your production code expects a `Container` — either directly or via DI with `UseInMemoryCosmosContainers()`.

### Step-by-Step

**1. Create the container:**

```csharp
var container = new InMemoryContainer("orders", "/customerId");
```

**2. Pass it to your production code:**

```csharp
// Your production repository (unchanged)
public class OrderRepository
{
    private readonly Container _container;
    public OrderRepository(Container container) => _container = container;

    public async Task<Order> GetOrderAsync(string id, string customerId)
    {
        var response = await _container.ReadItemAsync<Order>(
            id, new PartitionKey(customerId));
        return response.Resource;
    }
}

// In your test
var repo = new OrderRepository(container);
```

**3. If production code uses LINQ `.ToFeedIterator()`:**

Change `.ToFeedIterator()` to `.ToFeedIteratorOverridable()` in production code (one-token change per call site), and call `InMemoryFeedIteratorSetup.Register()` once in your test setup:

```csharp
// Production code change (the only one):
var iterator = container
    .GetItemLinqQueryable<Order>()
    .Where(o => o.Status == "active")
    .ToFeedIteratorOverridable();  // was: .ToFeedIterator()

// Test setup (once per test fixture):
InMemoryFeedIteratorSetup.Register();
```

This requires adding the `CosmosDB.InMemoryEmulator.ProductionExtensions` NuGet package to your production project.

### Pros

- ✅ Simplest setup — one line to create the container
- ✅ Fastest execution — no SDK pipeline overhead
- ✅ Works with any test framework, with or without DI
- ✅ No `CosmosClient` required

### Cons

- ❌ Requires a one-token change per LINQ `.ToFeedIterator()` call site (if using LINQ)
- ❌ Requires the `ProductionExtensions` NuGet package in the production project (if using LINQ)
- ❌ Bypasses the SDK pipeline entirely — no HTTP request/response cycle, no SDK serialization, no retry logic
- ❌ `CosmosSerializer` / `CosmosClientOptions` not exercised — uses built-in Newtonsoft camelCase serializer
- ❌ No fault injection or query logging
- ❌ One container per instance — no multi-container support

### When to Use

- Code that depends on `Container` directly
- Unit tests for individual repositories or services
- When you want the absolute simplest setup

---

## `InMemoryCosmosClient` (Not Recommended)

**Best for:** Multi-container scenarios; code that calls `CosmosClient.GetContainer()`; typed client subclasses; custom factory interfaces.

> **⚠️ Not recommended.** This approach lacks full SDK fidelity, can have behavioural differences to a real Cosmos DB, and does not support `.ToFeedIterator()`. Consider using [`InMemoryCosmos.Create()`](Integration-Approaches#fakecosmoshandler-high-fidelity) or [`InMemoryCosmos.Builder()`](Integration-Approaches#fakecosmoshandler-high-fidelity) instead, which use `FakeCosmosHandler` for full SDK pipeline coverage with zero production code changes. For DI scenarios, use [`UseInMemoryCosmosDB()`](Dependency-Injection#pattern-1-singleton-cosmosclient--container-default).

### How It Works

`InMemoryCosmosClient` is a fake `CosmosClient` subclass. When you call `client.GetContainer()`, it returns `InMemoryContainer` instances backed by in-memory storage. Containers are created lazily on first access. Like plain `InMemoryContainer`, this bypasses the SDK's HTTP pipeline entirely — operations execute directly against in-memory storage with no SDK serialization or retry logic. Use it via DI with `UseInMemoryCosmosDB<TClient>()` (typed client pattern) or by direct instantiation.

### Step-by-Step

**1. Create the client:**

```csharp
var client = new InMemoryCosmosClient();
```

**2. Use it exactly like a real `CosmosClient`:**

```csharp
var container = client.GetContainer("my-database", "orders");

await container.CreateItemAsync(
    new Order { Id = "1", CustomerId = "cust-1", Status = "active" },
    new PartitionKey("cust-1"));

var response = await container.ReadItemAsync<Order>("1", new PartitionKey("cust-1"));
```

Multiple `GetContainer()` calls with the same database and container name return the same container instance — data is shared.

**3. If production code uses LINQ `.ToFeedIterator()`:**

Same as `InMemoryContainer` — change `.ToFeedIterator()` to `.ToFeedIteratorOverridable()` and call `InMemoryFeedIteratorSetup.Register()` once in your test setup.

### Pros

- ✅ Multi-container — `GetContainer()` returns different containers from a single client
- ✅ Drop-in replacement for code that depends on `CosmosClient`
- ✅ Containers created lazily on first access
- ✅ Simple setup — one line to create the client

### Cons

- ❌ Requires a one-token change per LINQ `.ToFeedIterator()` call site (if using LINQ)
- ❌ Requires the `ProductionExtensions` NuGet package in the production project (if using LINQ)
- ❌ Fake `CosmosClient` subclass — same SDK fidelity as plain `InMemoryContainer` (no HTTP request/response cycle, no SDK serialization, no retry logic)
- ❌ No fault injection or query logging

### When to Use

- Code that depends on `CosmosClient` (directly or through a factory interface)
- Multi-container scenarios where different parts of the app access different containers
- When you need `client.GetDatabase()` or `client.GetContainer()` to work

---

## Combining Approaches

The two decisions are **orthogonal** — pick one from each axis. A common pattern:

1. **DI-based tests** → `UseInMemoryCosmosDB()` — one-line setup, uses `FakeCosmosHandler` internally
2. **Quick non-DI tests** → Direct `InMemoryContainer` — simplest setup, no `CosmosClient` needed
3. **Non-DI tests needing full fidelity** → Direct `FakeCosmosHandler` — fault injection, zero production changes, manual wiring

## Decision Flowchart

```
1. How do you wire it up?
   ├── System uses DI? → DI Extensions (UseInMemoryCosmosDB / UseInMemoryCosmosContainers)
   └── No DI / unit test? → Direct Instantiation

2. Which layer do you replace?
   ├── Want maximum fidelity or any of these? (recommended)
   │   • Zero production code changes (.ToFeedIterator() works as-is)
   │   • LINQ-to-SQL translation testing
   │   • CosmosSerializer / CosmosClientOptions verification
   │   • Fault injection (429s, 503s, timeouts)
   │   • Query / request logging
   │   • SDK-compatible continuation tokens
   │   └── FakeCosmosHandler — real CosmosClient with intercepted HTTP pipeline
   │       Works whether your code depends on CosmosClient or Container directly
   │       (DI: UseInMemoryCosmosDB() — one-line setup, fault injection via OnHandlerCreated)
   │
   └── Want the simplest possible setup and don't need SDK fidelity?
       ├── Code depends on Container directly?
       │   └── InMemoryContainer — one line, no CosmosClient needed
       └── Code depends on CosmosClient with GetContainer()/GetDatabase()?
           └── InMemoryCosmosClient — multi-container, lazy creation
```
