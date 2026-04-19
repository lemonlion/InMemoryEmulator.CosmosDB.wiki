# Migration Guide

## 3.x → 4.0.0

### `UseInMemoryCosmosContainers()` now uses `FakeCosmosHandler`

**Impact:** Containers resolved from DI are now real SDK `Container` objects (not `InMemoryContainer`). Code that cast `Container` to `InMemoryContainer` will fail.

**Before (3.x):**
```csharp
services.UseInMemoryCosmosContainers(o => o.AddContainer("orders", "/pk"));
var container = provider.GetRequiredService<Container>();
var inMemory = (InMemoryContainer)container; // ← worked in 3.x
```

**After (4.0):**
```csharp
InMemoryContainer? backing = null;
services.UseInMemoryCosmosContainers(o =>
{
    o.AddContainer("orders", "/pk");
    o.OnContainerCreated = c => backing = c;
    // Or use OnHandlerCreated to access handler.BackingContainer
});
```

### `InMemoryCosmosClient` is `[Obsolete]`

**Impact:** Compilation warnings (errors with `TreatWarningsAsErrors`). The class still works.

**Fix:** Add `<NoWarn>$(NoWarn);CS0618</NoWarn>` to your test project while migrating. Then replace `new InMemoryCosmosClient()` calls with `InMemoryCosmos.Create()` or `InMemoryCosmos.Builder()`.

### `RegisterFeedIteratorSetup` on `InMemoryContainerOptions` is `[Obsolete]`

**Impact:** Same as above. The property is ignored — `UseInMemoryCosmosContainers()` no longer calls `InMemoryFeedIteratorSetup.Register()` since `FakeCosmosHandler` handles `.ToFeedIterator()` natively.

**Fix:** Remove `o.RegisterFeedIteratorSetup = false/true` from your `UseInMemoryCosmosContainers()` calls.

### `ProductionExtensions` package no longer needed

**Impact:** If you were using `.ToFeedIteratorOverridable()` specifically for `UseInMemoryCosmosContainers()` scenarios, you can now switch to `.ToFeedIterator()` since `FakeCosmosHandler` handles it natively.

**Fix:** Replace `.ToFeedIteratorOverridable()` with `.ToFeedIterator()` and remove the `CosmosDB.InMemoryEmulator.ProductionExtensions` NuGet reference from your production project.

### New `InMemoryContainerOptions` properties

`InMemoryContainerOptions` now supports:
- `DatabaseName` — database name for the hidden internal `CosmosClient`
- `OnHandlerCreated` — callback for each `FakeCosmosHandler` (fault injection, logging)
- `WithHttpMessageHandlerWrapper()` — wrap the HTTP handler

---

## 2.x → 3.0.0

## Breaking Changes

### `CreateClient()`, `WrapClient()`, `CreateRouter()` are now `internal`

These `FakeCosmosHandler` methods are no longer part of the public API. Use `InMemoryCosmos` instead.

**Before (2.x):**
```csharp
var container = new InMemoryContainer("orders", "/customerId");
var handler = new FakeCosmosHandler(container);

// ❌ No longer available
var client = handler.CreateClient();
```

**After (3.0.0):**
```csharp
// ✅ Single container
using var cosmos = InMemoryCosmos.Create("orders", "/customerId");
var client = cosmos.Client;
var container = cosmos.Container;
```

### Multi-container migration

**Before (2.x):**
```csharp
var ordersContainer = new InMemoryContainer("orders", "/customerId");
var ordersHandler = new FakeCosmosHandler(ordersContainer);

var productsContainer = new InMemoryContainer("products", "/categoryId");
var productsHandler = new FakeCosmosHandler(productsContainer);

// ❌ No longer available
var router = FakeCosmosHandler.CreateRouter(new Dictionary<string, FakeCosmosHandler>
{
    ["orders"] = ordersHandler,
    ["products"] = productsHandler
});

var options = new CosmosClientOptions
{
    ConnectionMode = ConnectionMode.Gateway,
    HttpClientFactory = () => new HttpClient(router)
};
var innerClient = new CosmosClient(connectionString, options);

// ❌ No longer available
var client = FakeCosmosHandler.WrapClient(innerClient, handlers);
```

**After (3.0.0):**
```csharp
// ✅ Builder handles all wiring
using var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .AddContainer("products", "/categoryId")
    .Build();

var client = cosmos.Client;
var orders = cosmos.Containers["orders"];
var products = cosmos.Containers["products"];
```

### Custom `CosmosClientOptions`

**Before (2.x):**
```csharp
var router = FakeCosmosHandler.CreateRouter(handlers);
var client = new CosmosClient(connectionString, new CosmosClientOptions
{
    ConnectionMode = ConnectionMode.Gateway,
    Serializer = myCustomSerializer,
    HttpClientFactory = () => new HttpClient(router)
});
var wrappedClient = FakeCosmosHandler.WrapClient(client, handlers);
```

**After (3.0.0):**
```csharp
using var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .ConfigureOptions(opts => opts.Serializer = myCustomSerializer)
    .Build();
```

### Fault injection

**Before (2.x):**
```csharp
handler.FaultInjector = req => new HttpResponseMessage((HttpStatusCode)429);
```

**After (3.0.0):**
```csharp
// Single container
cosmos.Handler.FaultInjector = req => new HttpResponseMessage((HttpStatusCode)429);

// Named container
cosmos.GetHandler("orders").FaultInjector = ...;

// All containers
cosmos.SetFaultInjector(req => new HttpResponseMessage((HttpStatusCode)429));
```

### Test setup (UDFs, stored procedures, triggers)

**Before (2.x):**
```csharp
container.RegisterUdf("myUdf", args => (double)args[0] * 2);
```

**After (3.0.0):**
```csharp
// Via InMemoryCosmos
cosmos.SetupContainer().RegisterUdf("myUdf", args => (double)args[0] * 2);

// Or seed during creation
using var cosmos = InMemoryCosmos.Create("orders", "/pk",
    configureContainer: c => c.RegisterUdf("myUdf", args => (double)args[0] * 2));
```

## New Features in 3.0.0

### `InMemoryCosmos.Create()` — single-container one-liner
```csharp
using var cosmos = InMemoryCosmos.Create("orders", "/customerId");
```

### `InMemoryCosmos.Builder()` — multi-container
```csharp
using var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .AddContainer("products", "/categoryId")
    .WrapHandler(h => new MyLoggingHandler(h))
    .ConfigureOptions(opts => opts.Serializer = mySerializer)
    .Build();
```

### Multi-database support
```csharp
using var cosmos = InMemoryCosmos.Builder()
    .AddDatabase("users-db", db => db.AddContainer("events", "/userId"))
    .AddDatabase("orders-db", db => db.AddContainer("events", "/orderId"))
    .Build();

var userEvents = cosmos.Database("users-db").Containers["events"];
```

### `IContainerTestSetup` interface
A focused interface exposing only test-relevant operations:
- `RegisterStoredProcedure()`, `RegisterUdf()`, `RegisterTrigger()`
- `ExportState()`, `ImportState()`, `ClearItems()`

### Dynamic container management
Production startup code that calls `CreateContainerAsync`, `DeleteContainerAsync`, etc. now works without pre-registration.

## What's Unchanged (2.x → 3.0)

- **DI integration**: `UseInMemoryCosmosDB()` works exactly as before
- **`InMemoryContainer`**: Still available for direct usage in unit tests (deprecated in 4.0 — use `InMemoryCosmos.Create()`)
- **`InMemoryCosmosClient`**: Still available (deprecated in 4.0 — use `InMemoryCosmos.Create()`)
- **`FakeCosmosHandler`**: Still the underlying HTTP handler — just accessed via `cosmos.Handler` instead of constructed directly
- **All query, CRUD, and feature behavior**: No changes to emulation fidelity
