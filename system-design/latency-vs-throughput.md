# Latency vs Throughput

> Two of the most important performance metrics in system design — what they mean, how they differ, and how to optimize for each.
> **Topic:** System Design · **Read time:** 4 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/latency-vs-throughput)**

## The Two Core Performance Metrics

When measuring system performance, two numbers matter most: **latency** and **throughput**. They sound similar but measure completely different things — and optimizing for one can hurt the other.


```mermaid
graph LR
    subgraph Latency[Latency - Speed of one request]
        A[Request sent] -->|time elapsed| B[Response received]
    end
    subgraph Throughput[Throughput - Volume per second]
        C[1000 requests] -->|per second| D[1000 RPS]
    end
    style Latency fill:#dbeafe
    style Throughput fill:#d1fae5
```


---

## Latency

Latency is the time it takes to complete a single operation — from request to response.

### Common latency benchmarks

| Operation | Typical Latency |
|---|---|
| L1 cache read | ~1 ns |
| L2 cache read | ~4 ns |
| RAM read | ~100 ns |
| SSD read | ~100 µs |
| Network round trip (same DC) | ~500 µs |
| Network round trip (cross-region) | ~150 ms |
| HDD read | ~10 ms |

These numbers are worth memorizing. A database call is ~1ms, a cross-continent network call is ~150ms.

### Types of latency


```mermaid
graph LR
    Requests[100 Requests] --> p50[p50 median - 50% faster than this]
    Requests --> p95[p95 - 95% faster than this]
    Requests --> p99[p99 - 99% faster than this]
    Requests --> p999[p99.9 tail latency - worst 0.1%]
    style p50 fill:#10b981,color:#fff
    style p95 fill:#f59e0b,color:#fff
    style p99 fill:#ef4444,color:#fff
    style p999 fill:#dc2626,color:#fff
```


Always look at **p99**, not just the average. If your average is 50ms but p99 is 5 seconds, 1 in 100 users has a terrible experience.

---

## Throughput

Throughput is the number of operations a system can handle per unit of time.

Measured as:
- **RPS** — requests per second (APIs)
- **TPS** — transactions per second (databases)
- **Mbps/Gbps** — megabits per second (networks)

### What limits throughput?


```mermaid
graph TD
    Bottleneck[Throughput Bottleneck] --> CPU[CPU - Computation bound]
    Bottleneck --> MEM[Memory - Working set too large]
    Bottleneck --> IO[I/O - Disk or network bound]
    Bottleneck --> CON[Concurrency - Thread pool exhausted]
    style Bottleneck fill:#6366f1,color:#fff
    style CPU fill:#ef4444,color:#fff
    style MEM fill:#f59e0b,color:#fff
    style IO fill:#ef4444,color:#fff
    style CON fill:#f59e0b,color:#fff
```


---

## The Relationship: Little's Law

```
Throughput = Concurrency / Latency
```

If your system handles 100 concurrent requests and each takes 100ms:

```
Throughput = 100 / 0.1s = 1000 RPS
```

To double throughput, you can either:
- Double concurrency (add more servers)
- Halve latency (make each request faster)

---

## The Latency vs Throughput Trade-off


```mermaid
graph LR
    subgraph NoBatch[No Batching]
        A1[Item 1] --> P1[Process immediately]
        A2[Item 2] --> P2[Process immediately]
        A3[Item 3] --> P3[Process immediately]
    end
    subgraph Batch[Batching]
        B1[Item 1] --> W[Wait and collect 100 items]
        B2[Item 2] --> W
        B3[Item 3] --> W
        W --> BP[Process all at once]
    end
    NoBatch -->|Low latency, lower throughput| Result1[Good for real-time]
    Batch -->|Higher latency, much higher throughput| Result2[Good for bulk]
    style NoBatch fill:#dbeafe
    style Batch fill:#d1fae5
```


Kafka, database bulk inserts, and HTTP/2 multiplexing all use batching to maximize throughput at the cost of some latency.

---

## How to Optimize Each

### Reducing Latency
- **Caching** — serve from memory instead of disk/network
- **CDN** — serve static assets from edge nodes close to users
- **Database indexes** — avoid full table scans
- **Connection pooling** — reuse DB connections instead of creating new ones
- **Async processing** — don't make users wait for non-critical work

### Increasing Throughput
- **Horizontal scaling** — more servers = more parallel processing
- **Async I/O** — don't block threads waiting for I/O
- **Batching** — process multiple items in one operation
- **Compression** — send less data over the network
- **Load balancing** — distribute work evenly

---

## Key Takeaway

| | Latency | Throughput |
|---|---|---|
| Measures | Speed of one request | Volume of requests per second |
| Goal | As low as possible | As high as possible |
| Optimized by | Caching, indexes, async | Scaling, batching, parallelism |
| Hurt by | Network hops, blocking I/O | Resource contention, single-threading |

Always define your latency and throughput requirements before designing a system. They drive every architectural decision.

---

📌 **Full visual guide & structured path:** [TechPaths — Latency vs Throughput](https://www.techpaths.dev/blog/latency-vs-throughput) · [Browse Learning Paths](https://www.techpaths.dev/learn)
