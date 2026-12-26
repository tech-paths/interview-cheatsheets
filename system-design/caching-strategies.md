# Caching Strategies — Where and How to Cache

> Caching is the single most effective way to improve system performance. Learn the strategies, patterns, and trade-offs you need to know.
> **Topic:** System Design · **Read time:** 3 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/caching-strategies)**

## Why Cache?

Every layer of a system has a speed hierarchy:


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


Caching stores expensive results in a faster layer. A DB query taking 10ms served from Redis takes ~0.1ms — **100x faster**.

---

## Cache-Aside (Lazy Loading)

The most common pattern. Application manages the cache explicitly.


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


---

## Write-Through

Every write goes to both cache and database simultaneously.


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


**Use when:** Read-heavy, can't tolerate stale data

---

## Write-Behind (Write-Back)

Writes go to cache first, database updated asynchronously.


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


**Use when:** Write-heavy, write latency matters

---

## Cache Eviction Policies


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


---

## Cache Stampede Problem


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


**Fix:** Use a mutex — only one request fetches from DB, others wait.

---

## Where to Cache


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


---

## Key Takeaway

- **Cache-aside** is the default — simple, resilient, widely used
- Always set a **TTL** — unbounded caches grow forever
- **Invalidate on write** for data that must be fresh
- Watch for **cache stampede** on high-traffic systems
- **Redis** is the industry standard for distributed caching

---

📌 **Full visual guide & structured path:** [TechPaths — Caching Strategies — Where and How to Cache](https://www.techpaths.dev/blog/caching-strategies) · [Browse Learning Paths](https://www.techpaths.dev/learn)
