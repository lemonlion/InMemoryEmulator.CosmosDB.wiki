# Dependency Injection

Step-by-step guide for integrating CosmosDB.InMemoryEmulator with dependency injection in your test projects. For installation, see [Getting Started](Getting-Started). For a comparison of integration approaches, see [Integration Approaches](Integration-Approaches).

## Overview

The emulator provides three DI extension methods on `IServiceCollection`, plus documented patterns for custom factory interfaces:

| Pattern | Method / Approach | Purpose |
|---------|-------------------|---------|
| 1 | `UseInMemoryCosmosDB()` | Client + Container — the most common setup |
| 2 | `UseInMemoryCosmosDB<TClient>()` | Typed `CosmosClient` subclass |
| 3 | `UseInMemoryCosmosDB()` | Client only — repos call `GetContainer()` directly |
| 4 | `UseInMemoryCosmosContainers()` | Container only — no `CosmosClient` replacement |
| 5 | Manual — `InMemoryCosmosClient` (Deprecated) | Custom factory interface |
| 6 | Manual — `FakeCosmosHandler` | Custom factory interface, zero production changes |

Patterns 1–4 are one-liner DI calls from `ConfigureTestServices`. Patterns 5–6 are for projects where Cosmos access is behind a custom factory interface — common in enterprise codebases with internal frameworks.

---

## Pattern 1: Singleton Client + Singleton Container

**The most common pattern.** Production code registers one `CosmosClient` and one or more `Container` instances.

### Production Code (unchanged)

```csharp
// In Startup.cs / Program.cs
services.AddSingleton<CosmosClient>(sp =>
    new CosmosClient(configuration["CosmosDb:ConnectionString"]));

services.AddSingleton<Container>(sp =>
{
    var client = sp.GetRequiredService<CosmosClient>();
    return client.GetContainer("MyDatabase", "orders");
});
```

### Test Setup — Zero-Config (Recommended)

```csharp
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

That's it! `UseInMemoryCosmosDB()` creates an `InMemoryContainer` and wires it through `FakeCosmosHandler` into a real `CosmosClient`. Your existing `Container` factory registrations are **preserved** — they resolve against the new `CosmosClient`, which routes all requests through the in-memory handler.

### What Happens (Zero-Config)

1. The existing `CosmosClient` registration is removed
2. An `InMemoryContainer` is created and wrapped in `FakeCosmosHandler`
3. A real `CosmosClient` is created with `ConnectionMode.Gateway` and the handler intercepting all HTTP traffic
4. The `CosmosClient` is registered as a singleton
5. Existing `Container` factory registrations are **kept** — they call `client.GetContainer()` on the real client, which routes through `FakeCosmosHandler`

> **Note:** The default in-memory container uses `/id` as the partition key path. This works for most tests since production code passes explicit `PartitionKey` values. If your tests rely on partition-key-path-based extraction (e.g. `PartitionKey.None`), use the explicit form below.

### Test Setup — Explicit Containers

Use `AddContainer()` when you need to control the partition key path:

```csharp
builder.ConfigureTestServices(services =>
{
    services.UseInMemoryCosmosDB(options => options
        .AddContainer("orders", "/customerId"));
});
```

### What Happens (Explicit)

1. The existing `CosmosClient` registration is removed
2. The existing `Container` registration(s) are removed
3. `InMemoryContainer` instances are created for each `AddContainer()` call and wrapped in `FakeCosmosHandler`
4. A real `CosmosClient` is registered (singleton), backed by the handler
5. `Container` instances are registered (via `client.GetContainer()`), preserving the original lifetime

### Multiple Containers

```csharp
services.UseInMemoryCosmosDB(options => options
    .AddContainer("orders", "/customerId")
    .AddContainer("customers", "/id")
    .AddContainer("products", "/categoryId"));
```

Each container is registered as a separate `Container` service descriptor. If your production code resolves multiple `Container` instances, they'll each get a distinct in-memory container.

> **Important — explicit mode is all-or-nothing.** As soon as you call `AddContainer()`, *all* existing `Container` registrations are removed and only the containers you explicitly add are registered. If your production code registers three containers but you only call `AddContainer()` for one of them, the other two will not be available via DI. Declare all containers your code depends on.

---

## Pattern 2: Typed CosmosClient Subclasses

**Used when production code has multiple typed `CosmosClient` subclasses** — each connecting to a different Cosmos DB account or database. Common in multi-tenant or domain-segmented architectures.

### Production Code (unchanged)

```csharp
// Production typed clients
public class EmployeeCosmosClient : CosmosClient
{
    public EmployeeCosmosClient(string connectionString) : base(connectionString) { }
}

public class CustomerCosmosClient : CosmosClient
{
    public CustomerCosmosClient(string connectionString) : base(connectionString) { }
}

// Registration
services.AddSingleton(new EmployeeCosmosClient(config["Biometric:ConnectionString"]));
services.AddSingleton(new CustomerCosmosClient(config["OOB:ConnectionString"]));

// Repos resolve the typed client
public class BiometricRepository
{
    private readonly EmployeeCosmosClient _client;
    public BiometricRepository(EmployeeCosmosClient client) => _client = client;
}
```

### Test Project Setup

**Step 1:** Create test-only shadow types that inherit from `InMemoryCosmosClient` instead of `CosmosClient`:

```csharp
// In your test project — shadows the production type
namespace MyApp.Cosmos;  // Same namespace as production

public class EmployeeCosmosClient : InMemoryCosmosClient { }
public class CustomerCosmosClient : InMemoryCosmosClient { }
```

> **Important:** These must be in the same namespace as the production types, or use `using` aliases, so that DI resolves the test type for repos that depend on the typed client.

**Step 2:** Replace registrations in test setup:

```csharp
builder.ConfigureTestServices(services =>
{
    services.UseInMemoryCosmosDB<EmployeeCosmosClient>(options => options
        .AddContainer("employee-data", "/employeeId"));

    services.UseInMemoryCosmosDB<CustomerCosmosClient>(options => options
        .AddContainer("customer-stuff", "/customerId"));
});
```

### What Happens

1. The existing `EmployeeCosmosClient` registration is removed
2. A new `EmployeeCosmosClient` (which is `InMemoryCosmosClient`) is registered, preserving lifetime
3. No `Container` or base `CosmosClient` is registered — Pattern 2 repos call `client.GetContainer()` directly
4. Repos that depend on `EmployeeCosmosClient` resolve the in-memory version

### Why Shadow Types Are Needed

The generic method requires `TClient : InMemoryCosmosClient, new()`. This is because:

- `CosmosClient` has `internal virtual` methods that prevent runtime proxying (NSubstitute/Castle.Core)
- .NET DI type-checks at resolution time — you can't register `InMemoryCosmosClient` as `EmployeeCosmosClient`

The one-liner shadow type is the only approach that works. It goes in the **test project only** — production code is never changed.

> **⚠️ Deprecated.** `InMemoryCosmosClient` is marked `[Obsolete]` in 4.0. Pattern 2 bypasses the SDK pipeline — no serialization testing, no LINQ-to-SQL translation, no fault injection, and `.ToFeedIterator()` doesn't work natively (requires `.ToFeedIteratorOverridable()` instead). Consider using [Pattern 1](Dependency-Injection#pattern-1-singleton-cosmosclient--container-default) (`UseInMemoryCosmosDB()`) where possible. If your production code requires typed `CosmosClient` subclasses and you cannot restructure to Pattern 1, be aware of these limitations. See [What's New in 4.0](Whats-New-In-4.0) and the [Migration Guide](Migration-Guide).

---

## Pattern 3: Singleton Client, Repos Call `GetContainer()`

**Production code registers only `CosmosClient`, and each repository calls `client.GetContainer()` directly.**

### Production Code (unchanged)

```csharp
services.AddSingleton<CosmosClient>(sp =>
    new CosmosClient(configuration["CosmosDb:ConnectionString"]));

public class OrderRepository
{
    private readonly Container _container;

    public OrderRepository(CosmosClient client)
    {
        _container = client.GetContainer("MyDb", "orders");
    }
}
```

### Test Setup

```csharp
builder.ConfigureTestServices(services =>
{
    services.UseInMemoryCosmosDB(options => options
        .AddContainer("orders", "/customerId")
        .AddContainer("customers", "/id"));
});
```

When your repositories call `client.GetContainer()`, the real `CosmosClient` returns a standard `Container` proxy. All HTTP requests from that proxy are intercepted by `FakeCosmosHandler`, which routes them to the pre-configured `InMemoryContainer` with the correct partition key path. You must declare every container your repositories use via `AddContainer()`.

> **Note:** Since `UseInMemoryCosmosDB()` uses `FakeCosmosHandler` internally, `.ToFeedIterator()` works without any production code changes. The SDK's LINQ-to-SQL translation is exercised, giving you higher fidelity than using `InMemoryContainer` or `InMemoryCosmosClient` alone. See [Integration Approaches](Integration-Approaches) for a detailed comparison.

---

## Pattern 4: Container-Only Replacement

**Use when you only want to replace `Container` registrations but keep the original `CosmosClient`** (or don't have one registered).

> **New in 4.0:** `UseInMemoryCosmosContainers()` now uses `FakeCosmosHandler` internally — same full SDK fidelity as `UseInMemoryCosmosDB()`. `.ToFeedIterator()` works natively, no `ProductionExtensions` package needed.

### Production Code (unchanged)

```csharp
services.AddSingleton<Container>(sp =>
{
    var client = sp.GetRequiredService<CosmosClient>();
    return client.GetContainer("MyDatabase", "orders");
});

public class OrderRepository(Container container)
{
    public async Task<Order> GetOrder(string id, string partitionKey)
        => (await container.ReadItemAsync<Order>(id, new PartitionKey(partitionKey))).Resource;
}
```

### Test Setup

```csharp
services.UseInMemoryCosmosContainers(options => options
    .AddContainer("orders", "/customerId"));
```

### What Happens

1. `InMemoryContainer` instances are created and wrapped in `FakeCosmosHandler`
2. A hidden internal `CosmosClient` is created with `ConnectionMode.Gateway` and the handler intercepting all HTTP traffic
3. `Container` instances are registered in DI (via `client.GetContainer()`), preserving the original lifetime
4. `CosmosClient` is NOT touched — any existing registration remains as-is
5. `.ToFeedIterator()` works natively — no `ProductionExtensions` package needed

### Advanced Options

```csharp
services.UseInMemoryCosmosContainers(options =>
{
    options.AddContainer("orders", "/customerId");
    options.DatabaseName = "TestDb";

    // Access the backing handler for fault injection or logging
    options.OnHandlerCreated = (name, handler) =>
    {
        handler.FaultInjector = req => /* simulate 429s, 503s, etc. */;
    };

    // Access the backing InMemoryContainer for seeding
    options.OnContainerCreated = container =>
    {
        // Seed data, register UDFs/triggers, etc.
    };

    // Wrap the HTTP handler (e.g. for logging)
    options.WithHttpMessageHandlerWrapper(h => new MyLoggingHandler(h));
});
```

### ⚠️ Limitations

`UseInMemoryCosmosContainers()` does NOT replace the production `CosmosClient`. This means:

- **If production code uses `CosmosClient.GetContainer()`**, those containers still point to the production endpoint — only containers resolved directly from DI are replaced
- **Use `UseInMemoryCosmosDB()` instead** if your production repositories receive `CosmosClient` and call `GetContainer()` on it
- **The hidden internal `CosmosClient` is not accessible via DI** — use `UseInMemoryCosmosDB()` with `OnClientCreated` if you need a `CosmosClient` reference

---

## Pattern 5: Custom Factory Interface — Direct (`InMemoryCosmosClient`) (Deprecated)

> **⚠️ Deprecated.** `InMemoryCosmosClient` is marked `[Obsolete]` in 4.0. It bypasses the SDK pipeline — no serialization testing, no LINQ-to-SQL translation, no fault injection, and `.ToFeedIterator()` doesn't work natively. Use [Pattern 6](Dependency-Injection#pattern-6-custom-factory-interface--fakecosmoshandler) instead, which uses `FakeCosmosHandler` for full SDK pipeline coverage with zero production code changes. See [What's New in 4.0](Whats-New-In-4.0) and the [Migration Guide](Migration-Guide).

---

## Pattern 6: Custom Factory Interface — `InMemoryCosmos.Builder()` (Zero Production Changes)

**Same scenario as Pattern 5, but uses `InMemoryCosmos.Builder()`** so that production code stays completely untouched — including `.ToFeedIterator()`, all LINQ operations, and SDK-level behaviours.

### Test Setup

```csharp
public class CosmosDbFixture : IDatabaseClientFactory, IDisposable
{
    private readonly InMemoryCosmosResult _cosmos;

    public CosmosDbFixture()
    {
        _cosmos = InMemoryCosmos.Builder()
            .AddContainer("transactions", "/merchantId")
            .AddContainer("idempotency-locks", "/endpoint")
            .AddContainer("orders", "/customerId")
            .AddContainer("audit-log", new[] { "/tenantId", "/category", "/date" })
            .Build();
    }

    public Container GetContainer(string containerName)
        => _cosmos.Containers[containerName];

    /// <summary>Direct access to test setup for registering sprocs, UDFs, triggers.</summary>
    public IContainerTestSetup SetupContainer(string containerName)
        => _cosmos.SetupContainer(containerName);

    /// <summary>Import state for seeding test data.</summary>
    public void ImportStateFromFile(string containerName, string filePath)
        => _cosmos.ImportStateFromFile(filePath, containerName);

    public void Dispose() => _cosmos.Dispose();
}
```

> ⚠️ **Serialization: camelCase `id` required.** When using `FakeCosmosHandler`, the Cosmos SDK serializes your C# objects to JSON before sending them over HTTP. If your models use PascalCase `Id`, the JSON will contain `"Id"` instead of `"id"`, and upserts/creates will fail with _"Item must have an 'id' property"_. Fix this by configuring the serializer — construct the `CosmosClient` manually and use `WrapClient()`:
>
> ```csharp
> var router = FakeCosmosHandler.CreateRouter(handlers);
> var innerClient = new CosmosClient(
>     "AccountEndpoint=https://localhost:9999/;AccountKey=dGVzdGtleQ==;",
>     new CosmosClientOptions
>     {
>         ConnectionMode = ConnectionMode.Gateway,
>         HttpClientFactory = () => new HttpClient(router),
>         Serializer = new CosmosJsonDotNetSerializer(
>             new JsonSerializerSettings
>             {
>                 ContractResolver = new CamelCasePropertyNamesContractResolver()
>             })
>     });
> _client = FakeCosmosHandler.WrapClient(innerClient, handlers);
> ```
>
> This applies to Pattern 6 and any manual `FakeCosmosHandler` setup where you create the `CosmosClient` yourself. For Patterns 1–3 (the DI extension methods), the `CosmosClient` is created internally with the SDK's default serializer — ensure your models use lowercase `id` via attributes (e.g. `[JsonProperty("id")]`) or naming conventions. See [Troubleshooting](Troubleshooting) for more common issues.

Register in test DI:

```csharp
builder.ConfigureTestServices(services =>
{
    var fixture = new CosmosDbFixture();
    services.AddSingleton<IDatabaseClientFactory>(fixture);
});
```

### What Happens

1. A real `CosmosClient` is created, but wired to `FakeCosmosHandler` — all HTTP requests are intercepted in-process
2. The SDK's full pipeline executes (LINQ → SQL translation, partition key routing, continuation tokens)
3. `.ToFeedIterator()` works unchanged — the SDK translates LINQ to SQL, sends it over HTTP, and the handler executes it via the [SQL query engine](SQL-Queries)
4. SQL queries, CRUD, patches, batches — everything goes through the real SDK pipeline

### Seeding Test Data

Seed data through the `InMemoryContainer` directly (not through the `CosmosClient`):

```csharp
var container = fixture.GetInMemoryContainer("transactions");
await container.CreateItemAsync(
    new Transaction { Id = "tx-1", MerchantId = "m-1" },
    new PartitionKey("m-1"));
```

### Pros

- ✅ **Zero production code changes** — `.ToFeedIterator()` stays as-is, no `ProductionExtensions` package needed
- ✅ Highest fidelity — exercises the full Cosmos SDK HTTP pipeline
- ✅ [Fault injection](API-Reference) available via `handler.FaultInjector`
- ✅ Query and request logging available
- ✅ Works with any factory interface shape

### Cons

- ❌ More setup code (connection string, handler wiring, container map)
- ❌ Slightly slower than Pattern 5 (HTTP pipeline overhead, though still in-process)
- ❌ Requires `ConnectionMode.Gateway`
- ❌ Containers must be pre-declared (not auto-created on demand)

> **Related:** For test sequence diagram tracking with Pattern 6, see the [TestTrackingDiagrams CosmosDB Extension](https://github.com/lemonlion/TestTrackingDiagrams/wiki/Integration-CosmosDB-Extension) integration guide. It shows how to wrap the router with a tracking handler via `WithHttpMessageHandlerWrapper` to capture Cosmos operations in your test diagrams.

---

## Choosing Between Pattern 5 and Pattern 6

| | Pattern 5 (Direct) | Pattern 6 (FakeCosmosHandler) |
|---|---|---|
| **Production code changes** | One-token per LINQ `.ToFeedIterator()` call | **None** |
| **LINQ fidelity** | LINQ-to-Objects | SDK translates LINQ → SQL (higher fidelity) |
| **SQL query fidelity** | [CosmosSqlParser](SQL-Queries) | [CosmosSqlParser](SQL-Queries) (same engine) |
| **Setup complexity** | Minimal | Moderate |
| **Fault injection** | No | Yes |
| **Best for** | Projects with no LINQ, or willing to use `.ToFeedIteratorOverridable()` | Projects that want zero changes, or need highest fidelity |

For a broader comparison of all three integration layers, see [Integration Approaches](Integration-Approaches).

---

## Configuration Options

### `InMemoryCosmosOptions` (for `UseInMemoryCosmosDB` and `UseInMemoryCosmosDB<TClient>`)

```csharp
services.UseInMemoryCosmosDB(options =>
{
    // Add containers with custom partition key paths
    options.AddContainer("orders", "/customerId");
    options.AddContainer("customers", "/id", databaseName: "customer-db");

    // Override the default database name (defaults to "in-memory-db")
    options.DatabaseName = "my-database";

    // Callback after client creation (e.g. capture reference)
    options.OnClientCreated = client =>
    {
        // client is the original CosmosClient backed by FakeCosmosHandler
    };

    // Callback for each FakeCosmosHandler after creation (e.g. seed data, configure fault injection)
    options.OnHandlerCreated = (containerName, handler) =>
    {
        var backingContainer = handler.BackingContainer;
        backingContainer.CreateItemAsync(new { id = "seed-1", customerId = "c1" },
            new PartitionKey("c1")).Wait();
    };

    // Register InMemoryFeedIteratorSetup (default: true).
    // Only relevant for UseInMemoryCosmosDB<TClient>(); the non-generic overload
    // uses FakeCosmosHandler which handles .ToFeedIterator() natively.
    options.RegisterFeedIteratorSetup = true;

    // Wrap the FakeCosmosHandler with a custom DelegatingHandler (e.g. for logging, tracking).
    // The function receives the handler/router and must return the outermost handler.
    // Only applies to UseInMemoryCosmosDB() (not the generic <TClient> overload).
    // Added in v2.0.5.
    options.WithHttpMessageHandlerWrapper(fakeHandler =>
        new MyLoggingHandler(fakeHandler));
});
```

### `InMemoryContainerOptions` (for `UseInMemoryCosmosContainers`)

```csharp
services.UseInMemoryCosmosContainers(options =>
{
    options.AddContainer("orders", "/customerId");

    // Disable automatic feed iterator setup
    options.RegisterFeedIteratorSetup = false;

    // Callback for each container after creation
    options.OnContainerCreated = container =>
    {
        container.DefaultTimeToLive = 3600; // 1 hour TTL
    };
});
```

### `ContainerConfig` Record

```csharp
public record ContainerConfig(
    string ContainerName,
    string PartitionKeyPath = "/id",
    string? DatabaseName = null);
```

See the [API Reference](API-Reference) for full property details on all classes.

---

## Service Lifetime Behaviour

All three DI methods **preserve the lifetime of existing registrations**:

- If production registered `Container` as **scoped**, the in-memory replacement is also scoped
- If production registered `CosmosClient` as **singleton**, the in-memory replacement is also singleton
- If no existing registration is found, **singleton** is used as the default

This means your test DI graph has the same lifetime characteristics as production.

---

## Complete WebApplicationFactory Example

```csharp
public class OrderApiTests : IClassFixture<OrderApiFactory>
{
    private readonly HttpClient _client;

    public OrderApiTests(OrderApiFactory factory)
    {
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task GetOrder_ReturnsOrder()
    {
        // Arrange — seed via API or direct container access
        var response = await _client.PostAsJsonAsync("/api/orders",
            new { customerId = "cust-1", product = "Widget" });
        response.EnsureSuccessStatusCode();

        // Act
        var order = await _client.GetFromJsonAsync<Order>("/api/orders/cust-1");

        // Assert
        order.Should().NotBeNull();
        order!.Product.Should().Be("Widget");
    }
}

public class OrderApiFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            services.UseInMemoryCosmosDB(options => options
                .AddContainer("orders", "/customerId"));
        });
    }
}
```

For simpler unit tests that don't need DI or `WebApplicationFactory`, see [Unit Testing](Unit-Testing).

---

## Troubleshooting

### "ToFeedIterator is only supported on Cosmos LINQ query operations"

Your production code uses `.ToFeedIterator()` which requires the real Cosmos SDK LINQ provider. Two fixes:

1. **Recommended:** Use `UseInMemoryCosmosDB()` or `UseInMemoryCosmosContainers()` — both use `FakeCosmosHandler` internally since 4.0, so `.ToFeedIterator()` works unchanged
2. If using direct `InMemoryContainer` (deprecated): change `.ToFeedIterator()` to `.ToFeedIteratorOverridable()` in production code and add `CosmosDB.InMemoryEmulator.ProductionExtensions` to your production project

See [How Does ToFeedIterator() Work?](How-Does-ToFeedIterator-Work) for details.

### Container not found / empty results

Ensure the container names and partition key paths in your test setup match what production code expects:

```csharp
// If production does: client.GetContainer("MyDb", "orders")
// Then test setup needs:
options.AddContainer("orders", "/customerId");  // container name must match
```

### Multiple Container instances resolve to the same container

Each `AddContainer()` call creates a separate `InMemoryContainer` instance. If your production code resolves `Container` from DI, it gets the first one registered. If you need multiple containers, consider Pattern 3 (repos call `client.GetContainer()`) instead of resolving multiple `Container` instances from DI.

For more troubleshooting tips, see the [Troubleshooting](Troubleshooting) page.
