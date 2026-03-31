# Troubleshooting

Common errors and how to fix them.

---

## "Item must have an 'id' property"

**Symptom:** `UpsertItemAsync` or `UpsertItemStreamAsync` throws:

> Item must have an 'id' property (case-sensitive, lowercase). If your C# model uses PascalCase 'Id', ensure CosmosClientOptions.Serializer is configured with camelCase naming (e.g. CosmosJsonDotNetSerializer with CamelCasePropertyNamesContractResolver).

**Cause:** The Cosmos SDK serializes your C# object to JSON before sending it. If your model has `public string Id { get; set; }` (PascalCase), the default serializer produces `{ "Id": "..." }` — but Cosmos requires lowercase `"id"`.

**Fix:** Configure `CosmosClientOptions.Serializer` with a camelCase contract resolver:

```csharp
using Microsoft.Azure.Cosmos;
using Newtonsoft.Json;
using Newtonsoft.Json.Serialization;

var client = new CosmosClient(connectionString, new CosmosClientOptions
{
    Serializer = new CosmosJsonDotNetSerializer(new JsonSerializerSettings
    {
        ContractResolver = new CamelCasePropertyNamesContractResolver()
    })
});
```

Or use `[JsonProperty("id")]` on the property:

```csharp
[JsonProperty("id")]
public string Id { get; set; }
```

> This applies equally to `InMemoryContainer`, `FakeCosmosHandler`, and the real Azure Cosmos DB service.

---

## NullReferenceException in HandleUpsertAsync / HandleCreateAsync

**Symptom:** `NullReferenceException` when calling CRUD operations through `FakeCosmosHandler`.

**Cause:** Usually the same root cause as above — the serialized JSON doesn't contain `"id"` (lowercase), so partition key extraction or document indexing fails.

**Fix:** Apply the camelCase serializer fix described above.

---

## Query returns empty results

**Symptom:** `GetItemQueryIterator` or LINQ queries return no items, even though items were inserted.

**Possible causes:**

1. **Partition key path mismatch.** The `InMemoryContainer` was created with a different partition key path than your production container. For example, your production container uses `/customerId` but the test uses `/id`.

2. **Cross-partition query.** By default, queries only search within a single partition. Use `QueryRequestOptions { MaxItemCount = -1 }` and ensure partition key is not set if you want a cross-partition query.

3. **Serialization mismatch.** Items were inserted with one casing but queried with another. Ensure serializer configuration is consistent.

**Fix:** Verify the partition key path matches your production configuration:

```csharp
// Must match your Azure Cosmos container's partition key path
var container = new InMemoryContainer("orders", "/customerId");
```

---

## "Container 'xxx' is not registered with CreateRouter()"

**Symptom:** `InvalidOperationException` when using `FakeCosmosHandler.CreateRouter()`:

> Container 'xxx' is not registered with CreateRouter(). Registered containers: a, b, c.

**Cause:** Your production code calls `client.GetContainer("db", "xxx")`, but `"xxx"` is not in the dictionary passed to `CreateRouter()`.

**Fix:** Add the missing container to the router dictionary:

```csharp
var router = FakeCosmosHandler.CreateRouter(new Dictionary<string, FakeCosmosHandler>
{
    ["orders"] = new FakeCosmosHandler(ordersContainer),
    ["customers"] = new FakeCosmosHandler(customersContainer),
    ["xxx"] = new FakeCosmosHandler(xxxContainer)  // ← add this
});
```

---

## Change feed processor doesn't fire

**Symptom:** `InMemoryChangeFeedProcessor` doesn't invoke the delegate after inserting items.

**Cause:** The processor must be started explicitly and runs on a polling interval.

**Fix:** Ensure you call `StartAsync()` and allow time for the poll cycle:

```csharp
await processor.StartAsync();
// ... insert items ...
await Task.Delay(500); // allow poll cycle to complete
await processor.StopAsync();
```

---

## .ToFeedIterator() throws ArgumentOutOfRangeException

**Symptom:** Calling `.ToFeedIterator()` on a LINQ query throws:

> ArgumentOutOfRangeException: ToFeedIterator is only supported on Cosmos LINQ query operations

**Cause:** `InMemoryContainer.GetItemLinqQueryable<T>()` returns a standard LINQ-to-Objects queryable. The SDK's `.ToFeedIterator()` only works on queryables created by its own `CosmosLinqQueryProvider`.

**Fix:** Either:

1. **Use `FakeCosmosHandler`** — production code stays untouched, `.ToFeedIterator()` works as-is because the SDK's own LINQ provider is used.
2. **Use `.ToFeedIteratorOverridable()`** — a one-token change per call site. Add the `CosmosDB.InMemoryEmulator.ProductionExtensions` NuGet and call `InMemoryFeedIteratorSetup.Register()` in test setup.

See the [Feed Iterator Usage Guide](Feed-Iterator-Usage-Guide) for a detailed comparison of both approaches.
