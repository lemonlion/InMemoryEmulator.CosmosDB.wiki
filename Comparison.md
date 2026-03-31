## vs Official Cosmos DB Emulator

| Feature | CosmosDB.InMemoryEmulator | [Official Emulator](https://learn.microsoft.com/en-us/azure/cosmos-db/emulator) | Real Azure Cosmos DB |
|---------|:---:|:---:|:---:|
| Pricing | ✅ Free | ✅ Free | ❌ Pay-per-RU + storage |
| In-process (no external deps) | ✅ | ❌ | ❌ Requires network |
| SQL query parser | ✅ (100+ functions) | ✅ | ✅ Full |
| `GROUP BY` / `HAVING` | ✅ | ✅ | ✅ |
| Subqueries / `EXISTS` | ✅ | ✅ | ✅ |
| `JOIN` (array expansion) | ✅ Unlimited | ⚠️ Max 5 per query | ✅ |
| Transactional batches | ✅ | ✅ | ✅ |
| Change feed (incl. delete tombstones) | ✅ | ✅ | ✅ |
| Patch operations | ✅ | ✅ | ✅ |
| ETag concurrency | ✅ | ✅ | ✅ |
| TTL / expiration | ✅ | ✅ | ✅ |
| Stored procedures / UDFs | ✅ (C# handlers) | ✅ (JavaScript) | ✅ (JavaScript) |
| Triggers (pre/post) | ✅ (C# handlers) | ✅ (JavaScript) | ✅ (JavaScript) |
| Full-text search | ✅ (approximate) | ✅ | ✅ (BM25) |
| FeedRange scoping | ✅ (configurable) | ✅ | ✅ (automatic) |
| Fault injection | ✅ | ❌ | ❌ |
| Stream API | ✅ | ✅ | ✅ |
| LINQ integration | ✅ | ✅ | ✅ |
| ReadMany | ✅ | ✅ | ✅ |
| Composite partition keys | ✅ | ✅ | ✅ |
| State export/import | ✅ | ❌ | ❌ |
| Multi-container routing | ✅ | ✅ | ✅ |
| Unlimited containers | ✅ | ⚠️ Degrades past 10 fixed / 5 unlimited | ✅ |
| All consistency levels | ✅ (simulated) | ⚠️ Session & Strong only | ✅ |
| Serverless throughput mode | ✅ (no RU enforcement) | ❌ Provisioned only | ✅ |
| Multiple instances / parallel | ✅ One per test | ❌ Single instance only | ⚠️ Shared state; needs cleanup |
| Custom auth keys | ✅ Any / none | ⚠️ Well-known key; restart to change | ✅ |
| Fast startup | ✅ Instant | ❌ 10-30s | ❌ Provisioning minutes |
| CI-friendly | ✅ | ⚠️ Flaky | ⚠️ Needs secrets, network, costs |
| Test isolation | ✅ New instance per test | ⚠️ Shared state | ❌ Shared; risk of data leakage |
| Stable under load | ✅ No sockets/network | ⚠️ Socket exhaustion, 407s, hangs | ✅ (at cost) |
| No CPU/corruption issues | ✅ Pure in-memory | ⚠️ Can spike CPU, enter corrupted state | ✅ |
| Linux / Docker reliable | ✅ Any platform | ⚠️ Docker image fails on some CPUs | ✅ Any platform |
| No special reset needed | ✅ Dispose and recreate | ⚠️ May need "Reset Data" or `/DisableRIO` | ⚠️ Manual cleanup |
| Works offline | ✅ | ✅ | ❌ Requires internet |

## Performance

Measured on a standard GitHub Actions runner (2-core, free tier) at 400 ops/s sustained for 60 seconds across three workload profiles (72,000 total operations):

| Metric | Read-Heavy (80/20) | Even Mix (50/50) | Write-Heavy (20/80) |
|--------|:---:|:---:|:---:|
| **P50 latency** | 0.168 ms | 0.133 ms | 0.114 ms |
| **P95 latency** | 29.2 ms | 18.0 ms | 9.9 ms |
| **P99 latency** | 59.2 ms | 27.1 ms | 18.7 ms |
| **Errors** | 0 / 24,000 | 0 / 24,000 | 0 / 24,000 |

- **Startup time**: zero — no external process, no Docker, no network.
- **Tail latencies** on a 2-core runner are almost entirely GC pauses and thread pool scheduling, not emulator overhead. On a developer machine with more cores, expect tighter P95/P99.
- **Zero errors** across all 72,000 operations. The official emulator is known to produce spurious 503s, connection resets, and port conflicts under sustained load in CI.

### vs Real Azure Cosmos DB SLA

For reference, Microsoft's [SLA-backed latency guarantees](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels#consistency-levels-and-latency) for real Azure Cosmos DB are:

| Metric | Real Azure Cosmos DB (SLA) | In-Memory Emulator |
|--------|:---:|:---:|
| **P50 read** | ≤ 4 ms | 0.1–0.2 ms |
| **P50 write** | ≤ 5 ms | 0.1–0.2 ms |
| **P99 read** | < 10 ms | * |
| **P99 write** | < 10 ms | * |

\* Our P99 numbers (19–59 ms) are measured on a 2-core shared CI runner and reflect thread pool / GC pressure, not emulator overhead. P50 is the fairer comparison since it's less affected by noisy-neighbour CI infrastructure.

> Sources: [Consistency levels and latency](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels#consistency-levels-and-latency) — "Read latency for all consistency levels is guaranteed to be less than 10 milliseconds at the 99th percentile. Average read latency, at the 50th percentile, is typically 4 milliseconds or less." [Global distribution](https://learn.microsoft.com/en-us/azure/cosmos-db/distribute-data-globally#key-benefits-of-global-distribution) — "Guaranteed reads and writes served in less than 10 milliseconds at the 99th percentile."

<details>
<summary>Raw CI output (click to expand)</summary>

```
Read-Heavy (80/20)   — P50: 0.168ms, P95: 29.224ms, P99: 59.176ms, 0 errors / 24,000 ops
Even Mix (50/50)     — P50: 0.133ms, P95: 18.028ms, P99: 27.116ms, 0 errors / 24,000 ops
Write-Heavy (20/80)  — P50: 0.114ms, P95:  9.923ms, P99: 18.716ms, 0 errors / 24,000 ops
```

</details>

## vs Community Alternatives

| Feature | CosmosDB.InMemoryEmulator | [FakeCosmosDb](https://github.com/timabell/FakeCosmosDb) | [FakeCosmosEasy](https://github.com/rentready/fake-cosmos-easy) |
|---------|:---:|:---:|:---:|
| SQL query parser | ✅ (100+ functions) | ⚠️ Basic | ⚠️ Basic |
| `GROUP BY` / `HAVING` | ✅ | ❌ | ❌ |
| Subqueries / `EXISTS` | ✅ | ❌ | ❌ |
| `JOIN` (array expansion) | ✅ Unlimited | ❌ | ❌ |
| Transactional batches | ✅ | ❌ | ❌ |
| Change feed | ✅ | ❌ | ❌ |
| Patch operations | ✅ | ❌ | ❌ |
| ETag concurrency | ✅ | ❌ | ❌ |
| TTL / expiration | ✅ | ❌ | ❌ |
| Stored procedures / UDFs | ✅ (C# handlers) | ❌ | ❌ |
| Triggers (pre/post) | ✅ (C# handlers) | ❌ | ❌ |
| Full-text search | ✅ (approximate) | ❌ | ❌ |
| Fault injection | ✅ | ❌ | ❌ |
| Stream API | ✅ | ❌ | ❌ |
| LINQ integration | ✅ | ❌ | ❌ |
| ReadMany | ✅ | ❌ | ❌ |
| Composite partition keys | ✅ | ❌ | ❌ |
| State export/import | ✅ | ❌ | ❌ |
| Actively maintained | ✅ | ✅ | ❌ (3 years stale) |
