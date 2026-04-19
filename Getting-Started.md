## Installation

Add the emulator package to your **test project**:

```
dotnet add package CosmosDB.InMemoryEmulator
```

### Requirements

| Requirement | Version |
|-------------|---------|
| .NET | 8.0+ |
| Microsoft.Azure.Cosmos | 3.58.0+ |

## Quick Start — Integration Tests with DI

The recommended approach uses `UseInMemoryCosmosDB()` to replace your real Cosmos registrations with in-memory equivalents. **No production code changes required.**

### Step 1: Your production code (unchanged)

```csharp
// Program.cs / Startup.cs
services.AddSingleton<CosmosClient>(sp =>
    new CosmosClient(configuration["CosmosDb:ConnectionString"]));

services.AddSingleton<Container>(sp =>
{
    var client = sp.GetRequiredService<CosmosClient>();
    return client.GetContainer("MyDatabase", "orders");
});
```

```csharp
// OrderRepository.cs — depends on Container via DI
public class OrderRepository
{
    private readonly Container _container;
    public OrderRepository(Container container) => _container = container;

    public async Task<Order> CreateAsync(Order order)
    {
        var response = await _container.CreateItemAsync(order, new PartitionKey(order.CustomerId));
        return response.Resource;
    }

    public async Task<Order?> GetAsync(string id, string customerId)
    {
        try
        {
            var response = await _container.ReadItemAsync<Order>(id, new PartitionKey(customerId));
            return response.Resource;
        }
        catch (CosmosException ex) when (ex.StatusCode == HttpStatusCode.NotFound)
        {
            return null;
        }
    }
}
```

### Step 2: Replace Cosmos with in-memory in tests

```csharp
using CosmosDB.InMemoryEmulator;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.DependencyInjection;

public class MyAppFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            services.UseInMemoryCosmosDB();
        });
    }
}
```

That single line replaces the real `CosmosClient` with a real `CosmosClient` backed by [`FakeCosmosHandler`](Integration-Approaches#cosmosclient--fakecosmoshandler-high-fidelity) — all HTTP requests are intercepted in-process. Your existing `Container` factory registrations are **preserved** — they resolve against the new client and route through in-memory storage automatically.

> ✅ **LINQ `.ToFeedIterator()` just works.** Because `UseInMemoryCosmosDB()` uses `FakeCosmosHandler` internally, the SDK’s own LINQ provider translates your LINQ expressions into Cosmos DB SQL. No production code changes or extra packages needed.

> ⚠️ **Serialization matters.** The Cosmos SDK serializes your C# objects using Newtonsoft.Json by default. If your model properties use PascalCase (e.g. `Id`), you need `[JsonProperty("id")]` attributes from `Newtonsoft.Json` — otherwise creates/upserts will fail with _"Item must have an 'id' property"_. See [Troubleshooting](Troubleshooting#item-must-have-an-id-property) for details.

### Step 3: Write a test

```csharp
public class OrderTests : IClassFixture<MyAppFactory>
{
    private readonly HttpClient _client;

    public OrderTests(MyAppFactory factory) => _client = factory.CreateClient();

    [Fact]
    public async Task CreateOrder_ReturnsCreatedOrder()
    {
        var order = new { customerId = "cust-1", product = "Widget", price = 9.99 };

        var response = await _client.PostAsJsonAsync("/api/orders", order);

        response.StatusCode.Should().Be(HttpStatusCode.Created);
    }
}
```

### Specifying partition key paths

By default, auto-detected containers use `/id` as the partition key path. If your tests need a specific path:

```csharp
services.UseInMemoryCosmosDB(options => options
    .AddContainer("orders", "/customerId"));
```

See the full [Dependency Injection guide](Dependency-Injection) for multiple containers, typed clients, custom factory interfaces, and more. For a comparison of all integration approaches, see [Integration Approaches](Integration-Approaches).

## Quick Start — Unit Tests (No DI)

For unit tests where you pass a `Container` directly to the class under test:

```csharp
public class OrderRepositoryTests
{
    [Fact]
    public async Task CreateAsync_StoresOrder()
    {
        // Arrange
        var container = new InMemoryContainer("orders", "/customerId");
        var repo = new OrderRepository(container);
        var order = new Order { Id = "1", CustomerId = "cust-1", Product = "Widget" };

        // Act
        await repo.CreateAsync(order);

        // Assert
        var stored = await repo.GetAsync("1", "cust-1");
        stored.Should().NotBeNull();
        stored!.Product.Should().Be("Widget");
    }
}
```

See the full [Unit Testing guide](Unit-Testing) for CRUD, queries, and more examples.

> **Note:** When using `InMemoryContainer` directly, LINQ `.ToFeedIterator()` requires changing to `.ToFeedIteratorOverridable()` in production code. If you want LINQ to work unchanged, use `UseInMemoryCosmosDB()` or `InMemoryCosmos.Create()` instead — see [Feed Iterator Usage](Feed-Iterator-Usage-Guide) for details.

## Quick Start — `InMemoryCosmos` (Recommended for Non-DI)

`InMemoryCosmos` provides full SDK fidelity with the simplest setup — a real `CosmosClient` backed by `FakeCosmosHandler`, plus built-in test setup and fault injection:

```csharp
// Single container — one-liner
using var cosmos = InMemoryCosmos.Create("orders", "/customerId");

// Use the real SDK Container
await cosmos.Container.CreateItemAsync(
    new Order { Id = "1", CustomerId = "cust-1", Product = "Widget" },
    new PartitionKey("cust-1"));

// Test setup (UDFs, stored procs, seeding)
cosmos.SetupContainer().RegisterUdf("discount", args => (double)args[0] * 0.9);

// Fault injection (429 throttling, 503 errors)
cosmos.Handler.FaultInjector = req => new HttpResponseMessage((HttpStatusCode)429);
```

Multi-container:

```csharp
using var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .AddContainer("products", "/categoryId")
    .Build();

var orders = cosmos.Containers["orders"];
var products = cosmos.Containers["products"];
```

Multi-database: see [Multi-Database](Multi-Database).

---

## Migrating from Custom Cosmos DB Fakes

If your codebase has a hand-rolled in-memory Cosmos fake, the emulator can replace it entirely. This section explains what you can delete, what to watch for, and how to approach the migration.

### What you can delete

| Custom fake component | Why it's no longer needed |
|---|---|
| Custom `InMemoryContainer` / `FakeCosmosDb` class | Replaced by `InMemoryContainer` |
| Hardcoded SQL query matching (e.g. `if (query.Contains("SELECT * FROM c WHERE ..."))`) | The emulator has a full SQL parser ([`CosmosSqlParser`](SQL-Queries)) that executes arbitrary Cosmos SQL against in-memory data |
| Manual `PatchItemAsync` with `JObject` manipulation | The emulator supports all patch operation types (Set, Replace, Add, Remove, Increment, Move) including deep nested paths and conditional patches |
| Custom `TransactionalBatch` implementation | The emulator supports full transactional batch semantics including atomicity, rollback on failure, and 100-operation limit |
| `FeedIterator<T>` wrappers / mock iterators | `FakeCosmosHandler` handles `FeedIterator` natively through the SDK pipeline |
| Partition key validation stubs | The emulator validates partition keys including [hierarchical/composite keys](Features#composite-hierarchical-partition-keys) |
| ETag / concurrency simulation | The emulator supports `IfMatchEtag`, `IfNoneMatchEtag`, and wildcard `*` |

### Migration checklist

1. **Add the NuGet package** to your test project: `dotnet add package CosmosDB.InMemoryEmulator`
2. **Choose your integration approach**: see [Integration Approaches](Integration-Approaches) for a decision flowchart. If you have a custom factory interface, see [Pattern 5](Dependency-Injection#pattern-5-custom-factory-interface--direct-inmemoryclient) or [Pattern 6](Dependency-Injection#pattern-6-custom-factory-interface--fakecosmoshandler-zero-production-changes)
3. **Create your fixture**: map each container name to its partition key path(s) — see the Pattern 6 example for a multi-container setup with mixed single and hierarchical partition keys
4. **Replace your DI registration**: in `ConfigureTestServices`, replace your custom fake factory with the new fixture
5. **Delete the custom fake**: remove the old in-memory container, custom query handlers, batch stubs, etc.
6. **Run tests**: most should pass immediately. If not, check:
   - Serialization settings match production (see [Troubleshooting](Troubleshooting#item-must-have-an-id-property))
   - Partition key paths match your container definitions
   - SQL queries use standard Cosmos SQL (not custom query IDs)

### Common gotchas during migration

- **Custom query IDs vs real SQL**: if your old fake used an enum or string ID to select a hardcoded LINQ query, the emulator's SQL parser handles real Cosmos SQL. Verify the actual SQL your production code generates.
- **Serialization differences**: custom fakes often use direct object storage (no serialization round-trip). The emulator with `FakeCosmosHandler` exercises the real SDK serialization pipeline, which may expose previously-hidden bugs in your models (missing `[JsonProperty]` attributes, wrong casing, etc.). This is a feature, not a bug.
- **Partition key path casing**: custom fakes may have been lenient about partition key path casing. The emulator validates paths as configured.
- **`id` property**: the emulator requires a JSON `"id"` property on every document, just like real Cosmos DB. If your models use `Id` (PascalCase), ensure your serializer is configured for camelCase or add `[JsonProperty("id")]`.

---

## Next Steps

- **[Integration Approaches](Integration-Approaches)** — compare DI extensions, direct usage, and `FakeCosmosHandler`; decision flowchart
- **[Dependency Injection](Dependency-Injection)** — full DI patterns (typed clients, custom factories, multi-container)
- **[Unit Testing](Unit-Testing)** — direct `InMemoryContainer` usage without DI
- **[Feed Iterator Usage](Feed-Iterator-Usage-Guide)** — how `.ToFeedIterator()` and `.ToFeedIteratorOverridable()` work
- **[SQL Queries](SQL-Queries)** — full reference for the built-in query engine (125+ functions)
- **[Features](Features)** — patch, batches, change feed, ETags, TTL, stored procs, state persistence, PITR
- **[API Reference](API-Reference)** — complete class and method reference
- **[Known Limitations](Known-Limitations)** — behavioural differences from real Cosmos DB
- **[Troubleshooting](Troubleshooting)** — common errors and how to fix them
