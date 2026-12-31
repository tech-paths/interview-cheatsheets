# Latency vs Throughput — System Design Performance Guide

> Two of the most important performance metrics in system design — what they mean, how they differ, and how to optimize for each.
> **Topic:** System Design · **Read time:** 6 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/latency-vs-throughput)**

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

## Why Tail Latency Amplifies in Microservices

A single user request rarely hits just one server. Suppose your homepage fans out in parallel to **20 internal services**, and each service has a `99%` chance of finishing within `50 ms` (`1%` slow):

```text
Probability ALL 20 finish fast = 0.99^20 ≈ 0.818  (81.8%)
Probability AT LEAST ONE is slow = 1 - 0.818 ≈ 18.2%
```

Nearly **1 in 5 users** sees the slow tail latency — even though every individual service hits its `p99` target! That is why **hedged requests** (firing a backup request if the first exceeds `p95`), **strict timeouts**, and **circuit breakers** matter in distributed architectures.

---

## Worked Example: 200 ms API Latency Budget

When designing an API with a **`200 ms` p95 target**, allocate your budget explicitly before writing code (and sanity-check scale with [Back-of-the-Envelope Estimation](/blog/back-of-envelope-estimation)):

| Stage | Budget | What Blows It Up |
|---|---|---|
| TLS + edge routing | `25 ms` | Missing keep-alive, distant region (fix with a [CDN](/blog/cdn-explained)) |
| Auth + session lookup | `10 ms` | Uncached DB hit on every request (fix with [Caching Strategies](/blog/caching-strategies)) |
| Primary DB query | `40 ms` | Full table scan (fix with [Database Indexing](/blog/database-indexing) *(Pro)*) |
| Downstream RPCs | `60 ms` | Sequential calls instead of parallel `Promise.all` |
| Serialization + JSON | `15 ms` | Returning giant unbounded lists without pagination |
| Safety buffer | `50 ms` | GC pauses, retries, minor load spikes |

---

## The Queueing Cliff (Why 90% CPU Kills Latency)

Adding more throughput works smoothly — **until resource utilization crosses ~75–80%**. Because real traffic arrives in bursts, queues grow nonlinearly as utilization approaches `100%`:

- At **50% utilization**, wait time is roughly equal to service time.
- At **80% utilization**, wait time jumps to **4×** service time.
- At **95% utilization**, wait time explodes to **19×** service time — even though throughput barely budged!

That is why production fleets target **50–70% peak utilization** behind a [Load Balancer](/blog/load-balancing) rather than running every instance hot at `95%`.

---

## How to Optimize Each

### Reducing Latency
- **Caching** — serve hot reads from RAM via [Caching Strategies](/blog/caching-strategies) instead of disk or network
- **CDN** — serve static and edge-cacheable content close to users with a [CDN](/blog/cdn-explained)
- **Database indexes** — avoid full table scans ([Database Indexing](/blog/database-indexing) *(TechPaths Pro)*)
- **Connection pooling** — reuse DB connections instead of paying TCP + TLS handshakes repeatedly
- **Async processing** — push email, video, and analytics work onto [Message Queues](/blog/message-queues-event-driven) *(TechPaths Pro)*

### Increasing Throughput
- **Horizontal scaling** — add commodity servers for parallel capacity ([Scalability: Vertical vs Horizontal](/blog/scalability-vertical-vs-horizontal))
- **Async I/O** — avoid blocking worker threads while waiting on network or disk
- **Batching** — amortize overhead across 50–500 items per round trip
- **Compression** — reduce payload bytes with gzip or Brotli
- **Load balancing** — spread work evenly with [Load Balancing](/blog/load-balancing)

---

## Common Interview Questions

1. **Why track `p95`/`p99` instead of average latency?** Averages hide slow outliers — if 99 requests take `20 ms` and 1 takes `10 s`, the average looks fine (`120 ms`) while real users rage-quit.
2. **Can a system have high throughput AND high latency?** Yes! A nightly Spark job or satellite link moves gigabytes per second (huge throughput) while any single packet takes seconds (high latency).
3. **When should you sacrifice latency for throughput?** Log ingestion, billing batches, search indexing, and event streaming — anywhere users are not synchronously waiting on the result.

---

## Key Takeaway

| | Latency | Throughput |
|---|---|---|
| Measures | Speed of one request | Volume of requests per second |
| Goal | As low as possible | As high as possible |
| Optimized by | Caching, indexes, async | Scaling, batching, parallelism |
| Hurt by | Network hops, blocking I/O, tail queues | Resource contention, single-threading |

Always state both your latency target (`p99`) and throughput target (`RPS`) at the start of any design interview — pair this with [Availability and Reliability](/blog/availability-and-reliability) and [Introduction to System Design](/blog/introduction-to-system-design) for the complete picture.

---

📌 **Full visual guide & structured path:** [TechPaths — Latency vs Throughput — System Design Performance Guide](https://www.techpaths.dev/blog/latency-vs-throughput) · [Browse Learning Paths](https://www.techpaths.dev/learn)
