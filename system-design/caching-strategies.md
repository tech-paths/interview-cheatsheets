# Caching Strategies — Where and How to Cache

> Caching is the single most effective way to improve system performance. Learn the strategies, patterns, and trade-offs you need to know.
> **Topic:** System Design · **Read time:** 6 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/caching-strategies)**

## Why Cache?

Every layer of a computing stack sits on a steep latency cliff — crossing from RAM to disk or across a data center adds orders of magnitude more delay:


```mermaid
graph LR
    L1[L1 Cache 1ns] --> L2[L2 Cache 4ns]
    L2 --> RAM[RAM 100ns]
    RAM --> SSD[SSD 100us]
    SSD --> DB[Database 1ms]
    DB --> NET[Network 10-100ms]
    style L1 fill:#10b981,color:#fff
    style L2 fill:#3b82f6,color:#fff
    style RAM fill:#6366f1,color:#fff
    style SSD fill:#f59e0b,color:#fff
    style DB fill:#ef4444,color:#fff
    style NET fill:#dc2626,color:#fff
```


Caching keeps expensive results in a faster layer. Serving a `20 ms` SQL join out of Redis in `0.2 ms` is **100× faster** — freeing your primary database to handle writes and cache misses ([Scalability](/blog/scalability-vertical-vs-horizontal)).

**Cache Hit Ratio matters more than cache size:**
If your cache hit rate jumps from `90%` to `99%`, database load doesn't improve by 9% — it drops by **10×** (misses fall from `10%` of requests to `1%`).

---

## Where to Cache Across the Stack


```mermaid
graph TD
    User[User Request] --> Browser[Browser Cache]
    Browser --> CDN[CDN Edge]
    CDN --> AppCache[App-level Cache]
    AppCache --> Redis[Redis Distributed Cache]
    Redis --> DB[(Database)]
    style Browser fill:#dbeafe
    style CDN fill:#d1fae5
    style AppCache fill:#fef9c3
    style Redis fill:#ede9fe
    style DB fill:#fee2e2
```


| Cache Layer | Latency | What Belongs Here | Invalidation Difficulty |
|---|---|---|---|
| **Browser (`Cache-Control`)** | 0 ms (local) | JS/CSS bundles, fonts, static images | Hard (use content-hashed filenames) |
| **CDN Edge** | 5–30 ms | Public pages, images, video, read-only APIs | Medium (purge APIs, short `s-maxage`) — see [CDN Explained](/blog/cdn-explained) |
| **In-Process (App RAM)** | `<0.1 ms` | Small hot config, feature flags | Medium (per-instance drift unless short TTL) |
| **Distributed (Redis/Memcached)** | 0.5–2 ms | User sessions, DB query results, rate limits | Easy (centralized keys & delete-on-write) |
| **Database Buffer Pool** | 0.1–1 ms | Hot B-tree index pages & rows | Automatic ([Database Indexing](/blog/database-indexing)) |

---

## Core Read & Write Caching Patterns

### 1. Cache-Aside (Lazy Loading)
The default choice for most web apps. The application code explicitly reads and populates the cache:


```mermaid
sequenceDiagram
    participant App
    participant Cache as Redis Cache
    participant DB as Database
    App->>Cache: GET user:123
    alt Cache Hit
        Cache-->>App: return user data fast
    else Cache Miss
        Cache-->>App: null
        App->>DB: SELECT FROM users WHERE id=123
        DB-->>App: user data
        App->>Cache: SET user:123 TTL=3600
        App-->>App: return user data
    end
```


- **Pros:** Only data that is actually requested gets cached; if Redis dies, the app still works (just slower).
- **Cons:** First request always pays a cache miss penalty; stale data can linger until TTL expires or write invalidation runs.

### 2. Write-Through
Every write goes to **both** the cache and the database synchronously before acknowledging success:


```mermaid
sequenceDiagram
    participant App
    participant Cache as Redis Cache
    participant DB as Database
    App->>Cache: SET user:123 new data
    App->>DB: UPDATE users SET ...
    DB-->>App: committed
    Cache-->>App: cached
    Note over Cache,DB: Cache always fresh
```


- **Pros:** Cache is never stale for freshly written items; great for read-after-write consistency.
- **Cons:** Higher write latency (two synchronous hops) and caches data that may never be read unless paired with a TTL.

### 3. Write-Behind (Write-Back)
Writes hit the cache immediately and flush to the database asynchronously via a [message queue](/blog/message-queues-event-driven) or batcher:


```mermaid
sequenceDiagram
    participant App
    participant Cache as Redis Cache
    participant Queue as Async Queue
    participant DB as Database
    App->>Cache: SET user:123 new data
    Cache-->>App: return immediately fast
    Cache->>Queue: enqueue DB write
    Queue->>DB: UPDATE users SET async
```


- **Pros:** Blazing write throughput; absorbs bursty writes (like view counters, likes, or telemetry) and batches updates cleanly.
- **Cons:** **Risk of data loss** if the cache node crashes before the async flush commits — never use for financial balances or orders.

### 4. Read-Through & Refresh-Ahead
- **Read-through:** The cache library itself fetches from the DB on miss, keeping app code minimal.
- **Refresh-ahead:** A background worker refreshes very hot keys shortly *before* their TTL expires so users never hit a cold miss.

| Pattern | Read Latency | Write Latency | Consistency | Risk of Data Loss |
|---|---|---|---|---|
| **Cache-Aside** | Miss pays DB cost | Fast (DB only) | Eventual (TTL / delete) | None |
| **Write-Through** | Always fast | Slower (Cache + DB) | High | None |
| **Write-Behind** | Always fast | Fastest (Cache only) | Eventual | Medium-High |

---

## Cache Eviction Policies

Memory is finite and expensive, so every cache must decide what to drop when full:


```mermaid
graph TD
    Eviction[Cache Full - Must Evict] --> LRU[LRU - Least Recently Used]
    Eviction --> LFU[LFU - Least Frequently Used]
    Eviction --> TTL[TTL - Time To Live]
    Eviction --> FIFO[FIFO - Oldest First]
    style Eviction fill:#6366f1,color:#fff
    style LRU fill:#10b981,color:#fff
    style LFU fill:#3b82f6,color:#fff
    style TTL fill:#f59e0b,color:#fff
    style FIFO fill:#9ca3af,color:#fff
```


- **LRU (Least Recently Used):** Safe general-purpose default — evicts whatever hasn't been touched longest (typically built with a hash map + doubly [linked list](/blog/linked-lists) for `O(1)` operations).
- **LFU (Least Frequently Used):** Keeps evergreen viral items even during one-off bulk scans.
- **TTL (Time To Live):** Mandatory safety net so stale keys eventually expire. Add **random jitter** (e.g. `3600s ± 300s`) so thousands of keys don't expire at the exact same second.

---

## 3 Production Failure Modes (Interview Favorites!)

### 1. Cache Stampede (Thundering Herd)

```mermaid
sequenceDiagram
    participant C1 as Client 1
    participant C2 as Client 2
    participant C3 as Client 3
    participant Cache
    participant DB
    Note over Cache: Popular key expires
    C1->>Cache: GET key - MISS
    C2->>Cache: GET key - MISS
    C3->>Cache: GET key - MISS
    C1->>DB: query
    C2->>DB: query
    C3->>DB: query
    Note over DB: DB overwhelmed - Thundering herd
```


**Fixes:** Distributed mutex/singleflight lock (only 1 request rebuilds the key while others wait), probabilistic early expiration, or refresh-ahead.

### 2. Cache Penetration (Missing Keys)
Attackers or bugs request thousands of IDs that **never exist** (`user:-1`). Every call misses Redis and hammers the database.
**Fixes:** Cache negative results (`null` with a short 60s TTL), validate input format early, or put a **Bloom filter** in front of the cache.

### 3. Cache Avalanche & Hot Keys
- **Avalanche:** Entire cache cluster restarts or expires simultaneously → jitter TTLs, replicate Redis, and apply [rate limiting](/blog/rate-limiting).
- **Hot key:** One celebrity tweet or flash-sale item overwhelms a single shard even when you use [Consistent Hashing](/blog/consistent-hashing) → replicate that hot key across shards or keep a tiny 1–5s in-process local cache.

---

## Cache Invalidation Tip: Delete, Don't Update

On a write, **update the DB first, then `DEL` the cache key** rather than calling `SET`. Two concurrent updates racing to call `SET` can overwrite Redis with older data permanently; deleting simply forces the next read to reload the latest committed row cleanly.

## Key Takeaway

- Start with **Cache-Aside + Redis + TTL with jitter**; it covers 80% of production workloads.
- Pick **Write-Through** when freshness is strict and **Write-Behind** only for loss-tolerant high-write counters.
- Watch the three classic failure modes — **stampede, penetration, and hot keys** — and you'll ace caching questions in any interview.
- Know the golden rule of distributed caching: always plan how your cache behaves when it's **completely empty**.

Next up: [Consistent Hashing](/blog/consistent-hashing), [CDN Explained](/blog/cdn-explained), and [Latency vs Throughput](/blog/latency-vs-throughput).

---

📌 **Full visual guide & structured path:** [TechPaths — Caching Strategies — Where and How to Cache](https://www.techpaths.dev/blog/caching-strategies) · [Browse Learning Paths](https://www.techpaths.dev/learn)
