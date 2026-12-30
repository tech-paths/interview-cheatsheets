# System Design Interview Basics: A Beginner's Guide to Architecture

> Master the core building blocks of system design. Learn horizontal vs vertical scaling, load balancing, and everything you need to ace your next engineering interview.
> **Topic:** System Design · **Read time:** 6 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/introduction-to-system-design)**

## What is System Design?

System design is the process of defining the architecture, components, interfaces, and data flow of a software system so it satisfies both **functional requirements** (what it does) and **non-functional requirements** (how fast, reliable, and scalable it is).

In a coding interview, you optimize a single algorithm for time and space complexity (see [Big O Notation](/blog/big-o-notation)). In a system design interview, you zoom out to design the entire distributed system — servers, databases, caches, queues, and network boundaries — while explicitly justifying every trade-off.


```mermaid
flowchart LR
    U[Clients] --> DNS[DNS and CDN]
    DNS --> LB[Load Balancer]
    LB --> API[App Servers]
    API --> Cache[(Redis Cache)]
    API --> DB[(Primary Database)]
    API --> Q[Message Queue]
    Q --> W[Async Workers]
    style LB fill:#6366f1,color:#fff
    style Cache fill:#f59e0b,color:#fff
    style DB fill:#10b981,color:#fff
    style Q fill:#3b82f6,color:#fff
```


---

## Functional vs Non-Functional Requirements

Before drawing a single box, always clarify two categories of requirements:

| Category | Question It Answers | Examples |
|---|---|---|
| **Functional** | What features must users be able to do? | Post a tweet, shorten a URL, receive push notifications |
| **Non-Functional** | How well must the system behave at scale? | 99.99% uptime, p99 latency under 100 ms, strong vs eventual consistency |

Separating these early prevents over-engineering. Designing an internal admin dashboard with 50 users is completely different from designing a social feed serving 100 million daily active users.

---

## The 4 Foundational Properties

### 1. Scalability
The ability of a system to handle growing traffic, data volume, or concurrent users by adding resources without collapsing performance.
- **Vertical scaling (scale up):** Upgrade one machine with more CPU, RAM, or NVMe storage. Simple, but hits a hardware ceiling.
- **Horizontal scaling (scale out):** Run multiple commodity servers behind a [load balancer](/blog/load-balancing). Resilient and virtually unbounded, but introduces distributed state challenges.

Deep dive: [Scalability: Vertical vs Horizontal Scaling](/blog/scalability-vertical-vs-horizontal).

### 2. Reliability
A reliable system continues to produce **correct** results even when hardware fails, software throws bugs, or traffic spikes unexpectedly. Reliability requires retries, idempotency, backups, and automated recovery — not just high uptime.

### 3. Availability
The percentage of time a system stays operational and accepts requests. Measured in "nines":
- `99%` = ~3.65 days downtime/year
- `99.9%` = ~8.7 hours downtime/year
- `99.99%` = ~52.6 minutes downtime/year
- `99.999%` = ~5.3 minutes downtime/year

A system can be **available but unreliable** (returning stale or corrupted data quickly) or **reliable but unavailable** (offline for safe maintenance). Learn how teams balance both in [Availability and Reliability](/blog/availability-and-reliability).

### 4. Latency vs Throughput
- **Latency** is the duration of a single request (for example, `40 ms` from click to response).
- **Throughput** is the number of requests handled per second (for example, `12,000 RPS`).

Adding batching or queues can raise throughput while slightly increasing individual request latency. Read the full trade-off in [Latency vs Throughput](/blog/latency-vs-throughput).

---

## Core Building Blocks You Must Know

| Component | Primary Job | Typical Production Examples | When You Reach for It |
|---|---|---|---|
| **DNS** | Translate domain names to IP addresses | Route 53, Cloudflare DNS | Entry point for every web request ([DNS Explained](/blog/dns-explained)) |
| **CDN** | Cache static & edge content close to users | Cloudflare, CloudFront, Fastly | Images, JS bundles, video, global traffic ([CDN Explained](/blog/cdn-explained)) |
| **Load Balancer** | Distribute traffic and skip dead nodes | Nginx, AWS ALB, HAProxy | Running 2+ stateless app servers ([Load Balancing](/blog/load-balancing)) |
| **Cache** | Serve hot reads from RAM in sub-milliseconds | Redis, Memcached | Repeated reads, sessions, rate-limit counters ([Caching Strategies](/blog/caching-strategies)) |
| **SQL / NoSQL DB** | Durable storage for structured or flexible data | PostgreSQL, MySQL, DynamoDB, Cassandra | Source of truth ([SQL vs NoSQL](/blog/sql-vs-nosql), [ACID vs BASE](/blog/acid-vs-base)) |
| **Message Queue** | Decouple slow background work from HTTP calls | Kafka, RabbitMQ, AWS SQS | Emails, video transcoding, fan-out ([Message Queues](/blog/message-queues-event-driven)) |
| **Rate Limiter** | Protect APIs from abuse and traffic bursts | Redis token bucket, API Gateway | Public APIs and auth endpoints ([Rate Limiting](/blog/rate-limiting)) |

---

## A 5-Step Framework for Any System Design Interview

Use this repeatable 45-minute structure so you never freeze on an open-ended prompt:

1. **Clarify Scope & Constraints (5 min):** Ask about users, core features, read/write ratio, and consistency needs.
2. **Back-of-the-Envelope Math (5 min):** Estimate RPS, storage over 5 years, and bandwidth so your architecture matches real scale. Practice with [Back-of-the-Envelope Estimation](/blog/back-of-envelope-estimation).
3. **High-Level Design (10 min):** Sketch clients → DNS/CDN → load balancer → API services → database + cache. Trace one read path and one write path end-to-end.
4. **Deep Dive on Bottlenecks (20 min):** Pick the 2–3 hardest problems (hot keys, database indexing, replication lag, idempotency, failure handling) and solve them thoroughly.
5. **Wrap-Up & Trade-offs (5 min):** Call out monitoring, alerts, single points of failure, and what you would change at 10× scale.

---

## Worked Mini-Example: Starting Simple vs Scaling Up

Imagine building a URL shortener from scratch (full walkthrough: [Design a URL Shortener](/blog/design-url-shortener)):
- **Day 1 (1,000 users):** One Node/Go API server + one PostgreSQL instance with an index on `short_code`. Zero microservices, zero complexity.
- **Growth (1M users):** Read traffic dominates (100:1). Put Redis in front of Postgres using cache-aside so 95%+ of redirects never hit disk.
- **Scale (100M+ users):** Run stateless API servers behind a load balancer, add database read replicas ([Database Replication](/blog/database-replication)), shard or distribute keys using [Consistent Hashing](/blog/consistent-hashing), and protect write endpoints with a [Rate Limiter](/blog/rate-limiting).

> **Interview rule of thumb:** Never jump straight to Kubernetes and Kafka on minute 2. Earn every box you draw by naming the bottleneck it solves.

---

## Common Beginner Mistakes

- **Drawing every buzzword without explaining why:** If you add Redis, explain the eviction policy and invalidation strategy.
- **Ignoring failure modes:** What happens if the primary database dies, a downstream API times out, or a message is delivered twice?
- **Skipping data modeling:** Interviewers quickly check whether your schema and indexes ([Database Indexing](/blog/database-indexing)) support the queries you promised.
- **Forgetting read vs write asymmetry:** Social networks are heavily read-skewed; telemetry pipelines are heavily write-skewed.

---

## Key Takeaway & Next Steps

Great system design is disciplined trade-off management, not memorizing a giant diagram. Master the core loop — **clarify → estimate → design simple → fix bottlenecks → handle failures** — and build depth through these guides:

1. [Scalability: Vertical vs Horizontal Scaling](/blog/scalability-vertical-vs-horizontal)
2. [CAP Theorem Explained Simply (CP vs AP)](/blog/cap-theorem)
3. [SQL vs NoSQL Databases](/blog/sql-vs-nosql)
4. [Consistent Hashing Explained](/blog/consistent-hashing)
5. [Microservices vs Monolith](/blog/microservices-vs-monolith)

---

📌 **Full visual guide & structured path:** [TechPaths — System Design Interview Basics: A Beginner's Guide to Architecture](https://www.techpaths.dev/blog/introduction-to-system-design) · [Browse Learning Paths](https://www.techpaths.dev/learn)
