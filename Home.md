A fully featured, in-process fake for the Azure Cosmos DB SDK for .NET — purpose-built for fast, reliable component and integration testing.

No external processes, no Docker, no network — just add the NuGet package and go:

```csharp
// Dependency Injection (WebApplicationFactory / integration tests)
serviceCollection.UseInMemoryCosmosDB();

// Direct instantiation (full SDK fidelity, recommended for non-Dependency Injection tests)
using var cosmos = InMemoryCosmos.Create("my-container", "/partitionKey");
```

Full support for CRUD, [SQL querying](SQL-Queries) (120+ functions), [LINQ](Features#linq-support), [change feed](Features#change-feed), [transactional batches](Features#transactional-batches), [patch operations](Features#patch-operations), [ETags](Features#etag--optimistic-concurrency), [TTL](Features#ttl--expiration), [stored procedures & triggers](Features#stored-procedures), [full-text search](Features#full-text-search-approximate), [vector search](Features#vector-search), and [more](Features).

## Documentation

| Guide | Description |
|-------|-------------|
| **[Getting Started](Getting-Started)** | Installation, quick start with Dependency Injection, first test |
| **[Unit Testing](Unit-Testing)** | `InMemoryCosmos.Create()` usage without Dependency Injection |
| **[Choosing Your Approach](Choosing-Your-Approach)** | Comparison of all three approaches with decision flowchart |
| **[Setup Guide](Setup-Guide)** | Step-by-step setup for all patterns (Dependency Injection, typed clients, custom factories, direct) |
| **[How Does ToFeedIterator() Work?](How-Does-ToFeedIterator-Work)** | How `.ToFeedIterator()` works with `FakeCosmosHandler` |
| **[Multi-Database](Multi-Database)** | Using `AddDatabase()` for multi-database setups with overlapping container names |
| **[SQL Queries](SQL-Queries)** | Full SQL reference — clauses, operators, 120+ built-in functions |
| **[Features](Features)** | Patch, batches, change feed, ETags, TTL, stored procs, full-text & vector search, and more |
| **[API Reference](API-Reference)** | Complete class and method reference |
| **[Feature Comparison](Feature-Comparison-With-Alternatives)** | vs Official Emulator, vs Real Azure, vs community alternatives |
| **[Known Limitations](Known-Limitations)** | Limitations, behavioural differences, and intentionally out-of-scope areas |
| **[Troubleshooting](Troubleshooting)** | Common errors and how to fix them |
| **[Seeding Data](Seeding-Data)** | Dependency Injection callbacks, SDK methods, snapshots, bulk seeding |
| **[State Persistence](State-Persistence)** | Export/import, automatic persistence between runs, point-in-time restore |
| **[What's New in 3.0](Whats-New-In-3.0)** | New unified API, multi-database support, dynamic containers, and migration guide |
| **[Migration Guide (2.x → 3.0)](Migration-Guide)** | Breaking changes and upgrade instructions for v3.0.0 |
