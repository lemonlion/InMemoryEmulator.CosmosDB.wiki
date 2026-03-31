# CosmosDB.InMemoryEmulator

A high-fidelity, in-memory implementation of the Azure Cosmos DB SDK for .NET — purpose-built for fast, reliable component and integration testing.

## Documentation

| Guide | Description |
|-------|-------------|
| **[Getting Started](Getting-Started)** | Installation, quick start with DI, first test |
| **[Unit Testing](Unit-Testing)** | Direct `InMemoryContainer` usage without DI |
| **[Integration Approaches](Integration-Approaches)** | Detailed comparison of all three approaches with pros/cons |
| **[Dependency Injection](Dependency-Injection)** | Step-by-step DI setup for all patterns (including custom factory interfaces) |
| **[Feed Iterator Usage](Feed-Iterator-Usage-Guide)** | Making `.ToFeedIterator()` work — `FakeCosmosHandler` vs `ToFeedIteratorOverridable()` |
| **[SQL Queries](SQL-Queries)** | Full SQL reference — clauses, operators, 100+ functions |
| **[Features](Features)** | Patch, batches, change feed, ETags, TTL, stored procs, state persistence |
| **[API Reference](API-Reference)** | Complete class and method reference |
| **[Known Limitations](Known-Limitations)** | Behavioural differences from real Cosmos DB |
| **[Troubleshooting](Troubleshooting)** | Common errors and how to fix them |
| **[Comparison](Comparison)** | vs Official Emulator, vs community alternatives |
