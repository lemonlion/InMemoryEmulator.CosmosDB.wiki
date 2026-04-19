# Unified `InMemoryCosmos` API Design

## Problem

The current FakeCosmosHandler approach has two patterns:

**Option A — `handler.CreateClient()` (simple but sealed):**
```csharp
var container = new InMemoryContainer("orders", "/customerId");
var handler = new FakeCosmosHandler(container);
var client = handler.CreateClient();
var cosmosContainer = client.GetContainer("db", "orders");
```
Three objects to create. Zero extension points — can't insert middleware, can't customise `CosmosClientOptions`.

**Option B — Manual wiring (extensible but verbose):**
```csharp
var container = new InMemoryContainer("orders", "/customerId");
var handler = new FakeCosmosHandler(container);
var innerClient = new CosmosClient(
    "AccountEndpoint=https://localhost:9999/;AccountKey=dGVzdGtleQ==;",
    new CosmosClientOptions
    {
        ConnectionMode = ConnectionMode.Gateway,
        LimitToEndpoint = true,
        HttpClientFactory = () => new HttpClient(
            new CosmosTrackingMessageHandler(trackingOptions, handler))
    });
var client = handler.WrapClient(innerClient);
var cosmosContainer = client.GetContainer("db", "orders");
```
~15 lines. Requires knowing: fake connection string, Gateway mode, `LimitToEndpoint`, `HttpClientFactory` pattern, and `WrapClient`.

**Key pain:** Adding TestTrackingDiagrams (or any `DelegatingHandler`) forces a complete rewrite from Option A to Option B. The two patterns look completely different.

---

## What people actually customise (from test survey)

1. **Handler wrapping** — most common: `CosmosTrackingMessageHandler`, `HeaderCapturingHandler`
2. **Retry settings** — `MaxRetryAttemptsOnRateLimitedRequests = 0` (fast failure in tests)
3. **Timeouts** — `RequestTimeout`, `HttpClient.Timeout`
4. **CosmosClientOptions** — rare in tests, but important for real consumers (e.g. custom `CosmosSerializer`)

---

## Result Type

Both options below return the same result type:

```csharp
public sealed class InMemoryCosmosResult : IDisposable
{
    public CosmosClient Client { get; }

    // Single-container convenience (throws if multi-container)
    public FakeCosmosHandler Handler { get; }
    public InMemoryContainer BackingContainer { get; }

    // Multi-container access
    public FakeCosmosHandler GetHandler(string containerName);
    public InMemoryContainer GetBackingContainer(string containerName);
}
```

---

## Option 1: Static Factory (`InMemoryCosmos.Create`)

### Single container — simplest case

```csharp
var cosmos = InMemoryCosmos.Create("orders", "/customerId");
var container = cosmos.Client.GetContainer("db", "orders");

// Use it exactly like production code
await container.CreateItemAsync(
    new Order { Id = "1", CustomerId = "c1", Total = 99.99m },
    new PartitionKey("c1"));

var response = await container.ReadItemAsync<Order>("1", new PartitionKey("c1"));

// SQL queries
var iterator = container.GetItemQueryIterator<Order>(
    "SELECT * FROM c WHERE c.total > 50");

// LINQ — works unchanged, including .ToFeedIterator()
var linqIterator = container
    .GetItemLinqQueryable<Order>()
    .Where(o => o.Total > 50)
    .ToFeedIterator();
```

### Single container — accessing internals

```csharp
var cosmos = InMemoryCosmos.Create("orders", "/customerId");
var container = cosmos.Client.GetContainer("db", "orders");

// Fault injection
cosmos.Handler.FaultInjector = req =>
{
    if (req.Method == HttpMethod.Post)
        return new HttpResponseMessage((HttpStatusCode)429);
    return null;
};

// Query logging
foreach (var query in cosmos.Handler.QueryLog)
    Console.WriteLine(query);

// Direct seeding via backing container
await cosmos.BackingContainer.CreateItemAsync(
    JObject.FromObject(new { id = "seed-1", customerId = "c1", total = 10 }),
    new PartitionKey("c1"));

// Reset between tests
cosmos.BackingContainer.ClearItems();
```

### Single container — with TestTrackingDiagrams

```csharp
var cosmos = InMemoryCosmos.Create("orders", "/customerId",
    wrapHandler: h => new CosmosTrackingMessageHandler(trackingOptions, h));
var container = cosmos.Client.GetContainer("db", "orders");

await container.CreateItemAsync(
    new Order { Id = "1", CustomerId = "c1" },
    new PartitionKey("c1"));
```

### Single container — with custom CosmosClientOptions

```csharp
var cosmos = InMemoryCosmos.Create("orders", "/customerId",
    wrapHandler: h => new CosmosTrackingMessageHandler(trackingOptions, h),
    configureOptions: o => o.Serializer = new MyCamelCaseSerializer());
var container = cosmos.Client.GetContainer("db", "orders");
```

### Single container — hierarchical partition key

```csharp
var cosmos = InMemoryCosmos.Create("events", new[] { "/tenantId", "/category", "/date" });
var container = cosmos.Client.GetContainer("db", "events");

// Full PK
var fullPk = new PartitionKeyBuilder()
    .Add("tenant-1").Add("electronics").Add("2026-04-19")
    .Build();
await container.CreateItemAsync(
    new Event { Id = "e1", TenantId = "tenant-1", Category = "electronics", Date = "2026-04-19" },
    fullPk);

// Prefix PK query — works transparently
var prefixPk = new PartitionKeyBuilder().Add("tenant-1").Build();
var iterator = container.GetItemQueryIterator<Event>(
    "SELECT * FROM c",
    requestOptions: new QueryRequestOptions { PartitionKey = prefixPk });
```

### Multi-container — simple (single PK path each)

```csharp
var cosmos = InMemoryCosmos.Create(new Dictionary<string, string>
{
    ["orders"] = "/customerId",
    ["customers"] = "/id"
});
var ordersContainer = cosmos.Client.GetContainer("db", "orders");
var customersContainer = cosmos.Client.GetContainer("db", "customers");

// Use each container independently
await ordersContainer.CreateItemAsync(
    new Order { Id = "1", CustomerId = "c1" },
    new PartitionKey("c1"));

await customersContainer.CreateItemAsync(
    new Customer { Id = "c1", Name = "Alice" },
    new PartitionKey("c1"));

// Access specific handler/backing container
cosmos.GetHandler("orders").FaultInjector = req => ...;
cosmos.GetBackingContainer("orders").ClearItems();
cosmos.GetBackingContainer("customers").ClearItems();
```

### Multi-container — with TestTrackingDiagrams

```csharp
var cosmos = InMemoryCosmos.Create(
    new Dictionary<string, string>
    {
        ["orders"] = "/customerId",
        ["customers"] = "/id"
    },
    wrapHandler: h => new CosmosTrackingMessageHandler(trackingOptions, h));
var ordersContainer = cosmos.Client.GetContainer("db", "orders");
var customersContainer = cosmos.Client.GetContainer("db", "customers");
```

### Multi-container — with hierarchical PKs

```csharp
var cosmos = InMemoryCosmos.Create(new ContainerSpec[]
{
    new("orders", "/customerId"),
    new("customers", "/id"),
    new("events", new[] { "/tenantId", "/category", "/date" })
});
var ordersContainer = cosmos.Client.GetContainer("db", "orders");
var eventsContainer = cosmos.Client.GetContainer("db", "events");

// Hierarchical PK query on events
var prefixPk = new PartitionKeyBuilder().Add("tenant-1").Build();
var iterator = eventsContainer.GetItemQueryIterator<Event>(
    "SELECT * FROM c WHERE c.category = 'electronics'",
    requestOptions: new QueryRequestOptions { PartitionKey = prefixPk });
```

### Multi-container — with everything

```csharp
var cosmos = InMemoryCosmos.Create(
    new ContainerSpec[]
    {
        new("orders", "/customerId"),
        new("customers", "/id"),
        new("events", new[] { "/tenantId", "/category", "/date" })
    },
    wrapHandler: h => new CosmosTrackingMessageHandler(trackingOptions, h),
    configureOptions: o =>
    {
        o.Serializer = new MyCamelCaseSerializer();
        o.MaxRetryAttemptsOnRateLimitedRequests = 3;
    });
var ordersContainer = cosmos.Client.GetContainer("db", "orders");
var customersContainer = cosmos.Client.GetContainer("db", "customers");
var eventsContainer = cosmos.Client.GetContainer("db", "events");
```

### IDisposable / cleanup

```csharp
// In a test fixture
public class OrderTests : IAsyncLifetime, IDisposable
{
    private readonly InMemoryCosmosResult _cosmos = InMemoryCosmos.Create("orders", "/customerId");
    private Container _container;

    public Task InitializeAsync()
    {
        _container = _cosmos.Client.GetContainer("db", "orders");
        return Task.CompletedTask;
    }

    public Task DisposeAsync() => Task.CompletedTask;

    public void Dispose() => _cosmos.Dispose();

    [Fact]
    public async Task Can_create_and_read_order()
    {
        await _container.CreateItemAsync(
            new Order { Id = "1", CustomerId = "c1" },
            new PartitionKey("c1"));

        var response = await _container.ReadItemAsync<Order>("1", new PartitionKey("c1"));
        response.Resource.Id.Should().Be("1");
    }
}
```

### API summary

```csharp
public static class InMemoryCosmos
{
    // Single container — string PK path
    public static InMemoryCosmosResult Create(
        string containerName,
        string partitionKeyPath,
        Func<HttpMessageHandler, HttpMessageHandler>? wrapHandler = null,
        Action<CosmosClientOptions>? configureOptions = null);

    // Single container — hierarchical PK paths
    public static InMemoryCosmosResult Create(
        string containerName,
        string[] partitionKeyPaths,
        Func<HttpMessageHandler, HttpMessageHandler>? wrapHandler = null,
        Action<CosmosClientOptions>? configureOptions = null);

    // Multi-container — simple (string PK paths)
    public static InMemoryCosmosResult Create(
        Dictionary<string, string> containers,
        Func<HttpMessageHandler, HttpMessageHandler>? wrapHandler = null,
        Action<CosmosClientOptions>? configureOptions = null);

    // Multi-container — mixed PK types (ContainerSpec)
    public static InMemoryCosmosResult Create(
        ContainerSpec[] containers,
        Func<HttpMessageHandler, HttpMessageHandler>? wrapHandler = null,
        Action<CosmosClientOptions>? configureOptions = null);
}

public record ContainerSpec(string Name, string PartitionKeyPath)
{
    public ContainerSpec(string name, string[] partitionKeyPaths)
        : this(name, partitionKeyPaths[0]) { /* stores all paths */ }
}
```

---

## Option 2: Builder Pattern

### Single container — simplest case

```csharp
var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .Build();
var container = cosmos.Client.GetContainer("db", "orders");

// Use it exactly like production code
await container.CreateItemAsync(
    new Order { Id = "1", CustomerId = "c1", Total = 99.99m },
    new PartitionKey("c1"));

var response = await container.ReadItemAsync<Order>("1", new PartitionKey("c1"));

// SQL queries
var iterator = container.GetItemQueryIterator<Order>(
    "SELECT * FROM c WHERE c.total > 50");

// LINQ — works unchanged, including .ToFeedIterator()
var linqIterator = container
    .GetItemLinqQueryable<Order>()
    .Where(o => o.Total > 50)
    .ToFeedIterator();
```

### Single container — accessing internals

```csharp
var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .Build();
var container = cosmos.Client.GetContainer("db", "orders");

// Fault injection
cosmos.GetHandler("orders").FaultInjector = req =>
{
    if (req.Method == HttpMethod.Post)
        return new HttpResponseMessage((HttpStatusCode)429);
    return null;
};

// Query logging
foreach (var query in cosmos.GetHandler("orders").QueryLog)
    Console.WriteLine(query);

// Direct seeding via backing container
await cosmos.GetBackingContainer("orders").CreateItemAsync(
    JObject.FromObject(new { id = "seed-1", customerId = "c1", total = 10 }),
    new PartitionKey("c1"));

// Reset between tests
cosmos.GetBackingContainer("orders").ClearItems();
```

### Single container — with TestTrackingDiagrams

```csharp
var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .WrapHandler(h => new CosmosTrackingMessageHandler(trackingOptions, h))
    .Build();
var container = cosmos.Client.GetContainer("db", "orders");

await container.CreateItemAsync(
    new Order { Id = "1", CustomerId = "c1" },
    new PartitionKey("c1"));
```

### Single container — with custom CosmosClientOptions

```csharp
var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .WrapHandler(h => new CosmosTrackingMessageHandler(trackingOptions, h))
    .ConfigureOptions(o => o.Serializer = new MyCamelCaseSerializer())
    .Build();
var container = cosmos.Client.GetContainer("db", "orders");
```

### Single container — hierarchical partition key

```csharp
var cosmos = InMemoryCosmos.Builder()
    .AddContainer("events", new[] { "/tenantId", "/category", "/date" })
    .Build();
var container = cosmos.Client.GetContainer("db", "events");

// Full PK
var fullPk = new PartitionKeyBuilder()
    .Add("tenant-1").Add("electronics").Add("2026-04-19")
    .Build();
await container.CreateItemAsync(
    new Event { Id = "e1", TenantId = "tenant-1", Category = "electronics", Date = "2026-04-19" },
    fullPk);

// Prefix PK query — works transparently
var prefixPk = new PartitionKeyBuilder().Add("tenant-1").Build();
var iterator = container.GetItemQueryIterator<Event>(
    "SELECT * FROM c",
    requestOptions: new QueryRequestOptions { PartitionKey = prefixPk });
```

### Multi-container — simple

```csharp
var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .AddContainer("customers", "/id")
    .Build();
var ordersContainer = cosmos.Client.GetContainer("db", "orders");
var customersContainer = cosmos.Client.GetContainer("db", "customers");

// Use each container independently
await ordersContainer.CreateItemAsync(
    new Order { Id = "1", CustomerId = "c1" },
    new PartitionKey("c1"));

await customersContainer.CreateItemAsync(
    new Customer { Id = "c1", Name = "Alice" },
    new PartitionKey("c1"));

// Access specific handler/backing container
cosmos.GetHandler("orders").FaultInjector = req => ...;
cosmos.GetBackingContainer("orders").ClearItems();
cosmos.GetBackingContainer("customers").ClearItems();
```

### Multi-container — with TestTrackingDiagrams

```csharp
var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .AddContainer("customers", "/id")
    .WrapHandler(h => new CosmosTrackingMessageHandler(trackingOptions, h))
    .Build();
var ordersContainer = cosmos.Client.GetContainer("db", "orders");
var customersContainer = cosmos.Client.GetContainer("db", "customers");
```

### Multi-container — with hierarchical PKs

```csharp
var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .AddContainer("customers", "/id")
    .AddContainer("events", new[] { "/tenantId", "/category", "/date" })
    .Build();
var ordersContainer = cosmos.Client.GetContainer("db", "orders");
var customersContainer = cosmos.Client.GetContainer("db", "customers");
var eventsContainer = cosmos.Client.GetContainer("db", "events");
```

### Multi-container — with everything

```csharp
var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .AddContainer("customers", "/id")
    .AddContainer("events", new[] { "/tenantId", "/category", "/date" })
    .WrapHandler(h => new CosmosTrackingMessageHandler(trackingOptions, h))
    .ConfigureOptions(o =>
    {
        o.Serializer = new MyCamelCaseSerializer();
        o.MaxRetryAttemptsOnRateLimitedRequests = 3;
    })
    .Build();
var ordersContainer = cosmos.Client.GetContainer("db", "orders");
var customersContainer = cosmos.Client.GetContainer("db", "customers");
var eventsContainer = cosmos.Client.GetContainer("db", "events");
```

### IDisposable / cleanup

```csharp
// In a test fixture
public class OrderTests : IAsyncLifetime, IDisposable
{
    private readonly InMemoryCosmosResult _cosmos = InMemoryCosmos.Builder()
        .AddContainer("orders", "/customerId")
        .Build();
    private Container _container;

    public Task InitializeAsync()
    {
        _container = _cosmos.Client.GetContainer("db", "orders");
        return Task.CompletedTask;
    }

    public Task DisposeAsync() => Task.CompletedTask;

    public void Dispose() => _cosmos.Dispose();

    [Fact]
    public async Task Can_create_and_read_order()
    {
        await _container.CreateItemAsync(
            new Order { Id = "1", CustomerId = "c1" },
            new PartitionKey("c1"));

        var response = await _container.ReadItemAsync<Order>("1", new PartitionKey("c1"));
        response.Resource.Id.Should().Be("1");
    }
}
```

### API summary

```csharp
public static class InMemoryCosmos
{
    public static InMemoryCosmosBuilder Builder();
}

public sealed class InMemoryCosmosBuilder
{
    // Add containers
    public InMemoryCosmosBuilder AddContainer(string name, string partitionKeyPath);
    public InMemoryCosmosBuilder AddContainer(string name, string[] partitionKeyPaths);

    // Configuration
    public InMemoryCosmosBuilder WrapHandler(
        Func<HttpMessageHandler, HttpMessageHandler> wrapper);
    public InMemoryCosmosBuilder ConfigureOptions(
        Action<CosmosClientOptions> configure);

    // Build
    public InMemoryCosmosResult Build();
}
```

---

## Comparison

### Simple case (lines of code)

| | Option 1 (Static) | Option 2 (Builder) |
|---|---|---|
| Create + get container | `InMemoryCosmos.Create("orders", "/pk")` + `GetContainer` | `.Builder().AddContainer("orders", "/pk").Build()` + `GetContainer` |
| **Total** | **2 lines** | **2 lines (more tokens)** |

### Adding TestTrackingDiagrams (the pain point)

| | Option 1 (Static) | Option 2 (Builder) |
|---|---|---|
| Change from simple | Add `wrapHandler:` param | Chain `.WrapHandler(...)` before `.Build()` |
| **Structural change** | **None** | **None** |

### Multi-container with hierarchical PKs

| | Option 1 (Static) | Option 2 (Builder) |
|---|---|---|
| API | `Create(new ContainerSpec[] { ... })` | `.AddContainer(...)` chained |
| **New types needed** | **`ContainerSpec` record** | **None — `AddContainer` overloads handle it** |

### Summary

| Dimension | Option 1 (Static) | Option 2 (Builder) |
|---|---|---|
| Simplest case | Slightly more concise | Slightly more verbose |
| Multi-container | Needs `ContainerSpec` or `Dictionary` | Natural — just chain `AddContainer` |
| Extensibility | Add params (has limits) | Add methods (unlimited) |
| Discoverability | One method name, params for variants | Fluent chain, IDE guides you |
| New types | `InMemoryCosmosResult` + `ContainerSpec` | `InMemoryCosmosResult` + `InMemoryCosmosBuilder` |
| Familiarity | Simple factory, like `File.Create()` | ASP.NET-like builder, like `Host.CreateDefaultBuilder()` |

### Recommendation

Option 2 (Builder) scales better and handles all scenarios without needing a `ContainerSpec` type or multiple overloads. The small extra verbosity in the simple case (`.Builder().AddContainer(...).Build()` vs `Create(...)`) is offset by consistency — every scenario uses the same pattern.

However, `Create(...)` could also exist as sugar over the builder for the most common single-container case:

```csharp
// Sugar (Option 1 style)
var cosmos = InMemoryCosmos.Create("orders", "/customerId");

// Equivalent to (Option 2 style)
var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .Build();
```
