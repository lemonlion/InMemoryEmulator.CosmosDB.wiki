# Unified `InMemoryCosmos` API — Final Design

## Problem

The current FakeCosmosHandler has two patterns for creating a CosmosClient:

**Option A — `handler.CreateClient()` (simple but sealed):**
```csharp
var container = new InMemoryContainer("orders", "/customerId");
var handler = new FakeCosmosHandler(container);
var client = handler.CreateClient();
var cosmosContainer = client.GetContainer("db", "orders");
```
Three objects. Zero extension points. The entry point is `FakeCosmosHandler` — an HTTP
message handler — which is a confusing, non-intuitive starting point for someone who just
wants an in-memory Cosmos container to test against.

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
~15 lines. Adding TestTrackingDiagrams forces a complete rewrite from A to B.

---

## Design: Hybrid Builder + Static Sugar

### Entry point: `InMemoryCosmos`

```csharp
public static class InMemoryCosmos
{
    // Sugar for single-container (delegates to builder internally)
    public static InMemoryCosmosResult Create(
        string containerName,
        string partitionKeyPath = "/id",
        Func<HttpMessageHandler, HttpMessageHandler>? wrapHandler = null,
        Action<CosmosClientOptions>? configureOptions = null);

    public static InMemoryCosmosResult Create(
        string containerName,
        string[] partitionKeyPaths,
        Func<HttpMessageHandler, HttpMessageHandler>? wrapHandler = null,
        Action<CosmosClientOptions>? configureOptions = null);

    // Builder for multi-container or when you want fluent config
    public static InMemoryCosmosBuilder Builder();
}
```

### Builder: `InMemoryCosmosBuilder`

```csharp
public sealed class InMemoryCosmosBuilder
{
    public InMemoryCosmosBuilder AddContainer(string name, string partitionKeyPath);
    public InMemoryCosmosBuilder AddContainer(string name, string[] partitionKeyPaths);

    public InMemoryCosmosBuilder WrapHandler(
        Func<HttpMessageHandler, HttpMessageHandler> wrapper);
    public InMemoryCosmosBuilder ConfigureOptions(
        Action<CosmosClientOptions> configure);

    public InMemoryCosmosResult Build();
}
```

### Result type: `InMemoryCosmosResult`

Three tiers of access:

```csharp
public sealed class InMemoryCosmosResult : IDisposable
{
    // Tier 1 — Production-like (what code-under-test uses)
    public CosmosClient Client { get; }
    public Container Container { get; }                     // single-container convenience
    public Container GetContainer(string name);             // multi-container

    // Tier 2 — Test setup (sprocs, UDFs, triggers, state, reset)
    public IContainerTestSetup SetupContainer(string? containerName = null);

    // Tier 3 — Fault injection & diagnostics
    public FakeCosmosHandler Handler { get; }               // single-container convenience
    public FakeCosmosHandler GetHandler(string name);       // multi-container
}
```

### Interface: `IContainerTestSetup`

```csharp
public interface IContainerTestSetup
{
    // C# delegate registrations (always available)
    void RegisterStoredProcedure(string id, StoredProcedureHandler handler);
    void RegisterUdf(string name, Func<object?[], object?> handler);
    void RegisterTrigger(string id, TriggerType type, TriggerOperation operation,
        Func<JObject, JObject> handler);

    // JS body registrations (requires CosmosDB.InMemoryEmulator.JsTriggers package)
    // Throws NotImplementedException with helpful message if JsTriggers not installed
    void RegisterStoredProcedure(string id, string jsBody);
    void RegisterUdf(string name, string jsBody);
    void RegisterTrigger(string id, TriggerType type, TriggerOperation operation,
        string jsBody);

    // State management
    string ExportState();
    void ExportStateToFile(string path);
    void ImportState(string json);
    void ImportStateFromFile(string path);
    void RestoreToPointInTime(DateTimeOffset timestamp);

    // Reset
    void ClearItems();
}
```

`InMemoryContainer` implements `IContainerTestSetup`. JS overloads check for registered
`IJsTriggerEngine`/`ISprocEngine`/`IJsUdfEngine`; if absent, throw:

```
NotImplementedException: "JavaScript stored procedure execution requires the
CosmosDB.InMemoryEmulator.JsTriggers package. Install it and call
container.UseJsTriggers(), or use the C# delegate overload instead."
```

---

## Usage Examples

### Simplest case

```csharp
var cosmos = InMemoryCosmos.Create("orders");
await cosmos.Container.CreateItemAsync(
    new Order { Id = "1", Name = "Widget" }, new PartitionKey("1"));
var response = await cosmos.Container.ReadItemAsync<Order>("1", new PartitionKey("1"));
```

### Simple case

```csharp
var cosmos = InMemoryCosmos.Create("orders", "/customerId");
await cosmos.Container.CreateItemAsync(
    new Order { Id = "1", CustomerId = "c1" }, new PartitionKey("c1"));
var response = await cosmos.Container.ReadItemAsync<Order>("1", new PartitionKey("c1"));
```

### With TestTrackingDiagrams

```csharp
var cosmos = InMemoryCosmos.Create("orders", "/customerId",
    wrapHandler: h => new CosmosTrackingMessageHandler(trackingOptions, h));
await cosmos.Container.CreateItemAsync(...);
```

### With custom CosmosClientOptions

```csharp
var cosmos = InMemoryCosmos.Create("orders", "/customerId",
    wrapHandler: h => new CosmosTrackingMessageHandler(trackingOptions, h),
    configureOptions: o => o.Serializer = new MyCamelCaseSerializer());
await cosmos.Container.CreateItemAsync(...);
```

### Hierarchical partition key

```csharp
var cosmos = InMemoryCosmos.Create("events", new[] { "/tenantId", "/category", "/date" });
var prefixPk = new PartitionKeyBuilder().Add("tenant-1").Build();
var iterator = cosmos.Container.GetItemQueryIterator<Event>(
    "SELECT * FROM c",
    requestOptions: new QueryRequestOptions { PartitionKey = prefixPk });
```

### Multi-container (builder)

```csharp
var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .AddContainer("customers", "/id")
    .Build();
var ordersContainer = cosmos.GetContainer("orders");
var customersContainer = cosmos.GetContainer("customers");

await ordersContainer.CreateItemAsync(
    new Order { Id = "1", CustomerId = "c1" }, new PartitionKey("c1"));
await customersContainer.CreateItemAsync(
    new Customer { Id = "c1", Name = "Alice" }, new PartitionKey("c1"));
```

### Multi-container with TestTrackingDiagrams + hierarchical PKs

```csharp
var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .AddContainer("customers", "/id")
    .AddContainer("events", new[] { "/tenantId", "/category", "/date" })
    .WrapHandler(h => new CosmosTrackingMessageHandler(trackingOptions, h))
    .ConfigureOptions(o => o.Serializer = new MyCamelCaseSerializer())
    .Build();
var ordersContainer = cosmos.GetContainer("orders");
var eventsContainer = cosmos.GetContainer("events");
```

### Fault injection

```csharp
var cosmos = InMemoryCosmos.Create("orders", "/customerId");
cosmos.Handler.FaultInjector = req =>
{
    if (req.Method == HttpMethod.Post)
        return new HttpResponseMessage((HttpStatusCode)429);
    return null;
};
cosmos.Handler.FaultInjectorIncludesMetadata = false;
```

### Query logging

```csharp
foreach (var query in cosmos.Handler.QueryLog)
    Console.WriteLine(query);
```

### Stored procedures / UDFs / triggers (C# delegates)

```csharp
cosmos.SetupContainer().RegisterStoredProcedure("mysproc", (args, context) =>
{
    context.Response = new { result = "ok" };
    return Task.CompletedTask;
});

cosmos.SetupContainer().RegisterUdf("toUpper", args => ((string)args[0]!).ToUpper());

cosmos.SetupContainer().RegisterTrigger("audit", TriggerType.Post, TriggerOperation.All,
    doc => { doc["audited"] = true; return doc; });
```

### Stored procedures / UDFs / triggers (JS bodies — requires JsTriggers)

```csharp
cosmos.SetupContainer().RegisterStoredProcedure("mysproc",
    "function(prefix) { var context = getContext(); ... }");

cosmos.SetupContainer().RegisterUdf("toUpper",
    "function(s) { return s.toUpperCase(); }");

cosmos.SetupContainer().RegisterTrigger("validate", TriggerType.Pre, TriggerOperation.Create,
    "function() { var context = getContext(); ... }");
```

### State persistence

```csharp
// Export
var json = cosmos.SetupContainer().ExportState();
cosmos.SetupContainer().ExportStateToFile("seed.json");

// Import
cosmos.SetupContainer().ImportState(json);
cosmos.SetupContainer().ImportStateFromFile("seed.json");

// Point-in-time restore
cosmos.SetupContainer().RestoreToPointInTime(DateTimeOffset.UtcNow.AddHours(-1));
```

### Reset between tests

```csharp
cosmos.SetupContainer().ClearItems();
// Multi-container:
cosmos.SetupContainer("orders").ClearItems();
cosmos.SetupContainer("customers").ClearItems();
```

### Test fixture pattern

```csharp
public class OrderTests : IAsyncLifetime, IDisposable
{
    private readonly InMemoryCosmosResult _cosmos =
        InMemoryCosmos.Create("orders", "/customerId");

    public Task InitializeAsync() => Task.CompletedTask;
    public Task DisposeAsync() => Task.CompletedTask;
    public void Dispose() => _cosmos.Dispose();

    [Fact]
    public async Task Can_create_and_read_order()
    {
        await _cosmos.Container.CreateItemAsync(
            new Order { Id = "1", CustomerId = "c1" },
            new PartitionKey("c1"));

        var response = await _cosmos.Container.ReadItemAsync<Order>(
            "1", new PartitionKey("c1"));
        response.Resource.Id.Should().Be("1");
    }
}
```

### Passing Client to production code

```csharp
var cosmos = InMemoryCosmos.Create("orders", "/customerId");

// Production code takes CosmosClient
var repo = new OrderRepository(cosmos.Client, "db", "orders");

// Or production code takes Container
var repo = new OrderRepository(cosmos.Container);
```

---

## API Surface Summary

### New public types
- `InMemoryCosmos` — static entry point
- `InMemoryCosmosBuilder` — fluent builder
- `InMemoryCosmosResult` — result with Container/Setup/Handler access
- `IContainerTestSetup` — interface for test-only operations (implemented by InMemoryContainer)

### Mental model (three tiers)
| Property | What it's for | When you need it |
|---|---|---|
| `cosmos.Container` | CRUD, queries, LINQ | Every test |
| `cosmos.SetupContainer()` | Sprocs, UDFs, triggers, state, reset | Test setup/teardown |
| `cosmos.Handler` | Fault injection, query log | Chaos testing, diagnostics |

### Design decisions
- **Builder + Create sugar**: `Create()` for single-container (80% case); `Builder()` for multi-container or advanced config
- **`IContainerTestSetup` interface**: Filters InMemoryContainer surface to test-only methods; avoids exposing 100+ Container methods via IntelliSense
- **JS overloads with helpful errors**: JS body string overloads on IContainerTestSetup throw NotImplementedException with package install guidance when JsTriggers not installed
- **No `BackingContainer` exposure**: Users access test setup through `IContainerTestSetup`; handler through `FakeCosmosHandler`
- **Direct Container property**: `cosmos.Container` eliminates need for `cosmos.Client.GetContainer("db", "orders")` with meaningless "db" string
- **wrapHandler param**: Same `Func<HttpMessageHandler, HttpMessageHandler>` shape as existing DI `WithHttpMessageHandlerWrapper()` — consistent across DI and non-DI paths
- **CosmosClientOptions guardrails**: The user's `configureOptions` callback runs first, then:
  - `ConnectionMode` is forcibly set to `ConnectionMode.Gateway` (required by FakeCosmosHandler)
  - `LimitToEndpoint` is forcibly set to `true`
  - If the user set `HttpClientFactory`, throw `InvalidOperationException`:
    *"Do not set HttpClientFactory directly — use the wrapHandler parameter to customize
    the HTTP pipeline. HttpClientFactory is managed internally by InMemoryCosmos."*
  - This lets users safely configure serializers, timeouts, etc. without accidentally
    breaking the fake handler pipeline

### Relevant files for implementation
- `src/CosmosDB.InMemoryEmulator/InMemoryCosmos.cs` — new file: static class + builder + result
- `src/CosmosDB.InMemoryEmulator/IContainerTestSetup.cs` — new file: interface
- `src/CosmosDB.InMemoryEmulator/InMemoryContainer.cs` — implement IContainerTestSetup, add JS overloads with NotImplementedException
- `src/CosmosDB.InMemoryEmulator/FakeCosmosHandler.cs` — existing CreateClient/WrapClient/CreateRouter used internally by builder
- Both wikis need updating after implementation
