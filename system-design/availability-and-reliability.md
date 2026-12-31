# Availability and Reliability

> What availability and reliability mean in distributed systems, how to measure them, and the patterns used to achieve high availability.
> **Topic:** System Design · **Read time:** 7 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/availability-and-reliability)**

## Reliability vs Availability

Engineers often use **availability** and **reliability** interchangeably, but in system design interviews they measure two distinct qualities:


```mermaid
graph LR
    subgraph Reliability[Reliability - Does it work correctly?]
        R1[Returns correct data]
        R2[Handles failures gracefully]
        R3[No silent corruption]
    end
    subgraph Availability[Availability - Is it up?]
        A1[Responds to requests]
        A2[Measured as uptime percent]
        A3[SLA and SLO targets]
    end
    style Reliability fill:#dbeafe
    style Availability fill:#d1fae5
```


- **Availability** asks: *Can users reach the system right now?*
- **Reliability** asks: *When users reach it, does it do the right thing consistently without losing or corrupting data?*

A payment API that returns `200 OK` while silently dropping writes is **available but unreliable**. A database taken offline for 20 minutes to patch a data bug is **reliable but temporarily unavailable**. Great distributed systems engineer for both — and understand where they trade off during partitions ([CAP Theorem](/blog/cap-theorem)).

---

## The Nines of Availability (and Composite Math)

| Availability | Downtime / Year | Downtime / Month | Typical Use Case |
|---|---|---|---|
| **99% (two nines)** | 3.65 days | 7.2 hours | Internal tools, side projects |
| **99.9% (three nines)** | 8.7 hours | 43.8 minutes | Standard SaaS apps |
| **99.99% (four nines)** | 52.6 minutes | 4.4 minutes | E-commerce, fintech APIs |
| **99.999% (five nines)** | 5.3 minutes | 26 seconds | Core payments, telecom, cloud DNS |

**The hidden math of dependencies:**
Every additional `9` multiplies engineering cost significantly — AND dependent services compound **downward**:
- Two services in **series** (both must succeed), each at `99.9%`, yield `0.999 × 0.999 = 99.8%` (~17.5 hours downtime/year).
- Two identical services in **parallel** (either can serve), each at `99.9%`, yield `1 - (0.001 × 0.001) = 99.9999%`.

That is why chaining 10 synchronous [microservices](/blog/microservices-vs-monolith) without fallbacks destroys uptime, while asynchronous [message queues](/blog/message-queues-event-driven) keep critical flows isolated.

### SLI, SLO, and SLA
- **SLI (Indicator):** The exact metric you measure (e.g., percentage of non-5xx requests faster than `300 ms`).
- **SLO (Objective):** Your internal reliability target (e.g., `99.95%` monthly success rate). The remaining `0.05%` is your **error budget** for shipping risky releases.
- **SLA (Agreement):** The external contract with customers — usually looser than the SLO, with refunds or credits if breached.

---

## Eliminating Single Points of Failure (SPOF)

A Single Point of Failure is any component whose crash brings down the entire system.


```mermaid
graph TD
    subgraph Bad[Single Point of Failure]
        U1[Users] --> S1[Single Server]
        S1 --> D1[(Single DB)]
    end
    subgraph Good[Redundant Architecture]
        U2[Users] --> LB[Load Balancer]
        LB --> S2[Server 1]
        LB --> S3[Server 2]
        S2 & S3 --> DBP[(DB Primary)]
        DBP -->|replicate| DBR[(DB Replica)]
    end
    style Bad fill:#fee2e2
    style Good fill:#d1fae5
```


Walk through every layer of your diagram during an interview and ask *"What happens if this box disappears?"*:
- **App servers:** Multiple stateless nodes behind a [load balancer](/blog/load-balancing) across at least 2–3 availability zones.
- **Database:** Primary + standby replica ([Database Replication](/blog/database-replication)) with automated leader promotion and tested daily backups.
- **Network/DNS:** Multi-AZ routing, [CDNs](/blog/cdn-explained), and redundant DNS providers ([DNS Explained](/blog/dns-explained)).
- **Shared cache:** Redis Sentinel or Cluster rather than a single unbacked node ([Caching Strategies](/blog/caching-strategies)).

---

## Active-Passive vs Active-Active Failover


```mermaid
graph LR
    subgraph AP[Active-Passive]
        T1[Traffic] --> P1[Primary Active]
        P1 -.->|heartbeat| S1[Standby Passive]
    end
    subgraph AA[Active-Active]
        T2[Traffic] --> LB2[Load Balancer]
        LB2 --> P2[Node 1 Active]
        LB2 --> P3[Node 2 Active]
        P2 <-->|sync| P3
    end
    style AP fill:#fef9c3
    style AA fill:#d1fae5
```


- **Active-Passive (hot/warm standby):** One node handles 100% of traffic while the standby receives replication and monitors heartbeats. Simpler conflict resolution (great for relational databases), slightly slower failover (seconds to minutes).
- **Active-Active:** All nodes serve traffic simultaneously. Zero wasted standby capacity and near-instant failover, but multi-region writes introduce conflict resolution challenges (timestamps, CRDTs, or last-write-wins).

---

## Circuit Breaker Pattern

When a downstream dependency slows down, threads pile up waiting for timeouts and crash the *caller* too — a **cascading failure**. A circuit breaker isolates the blast radius:


```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : Failure threshold exceeded
    Open --> HalfOpen : After timeout period
    HalfOpen --> Closed : Test request succeeds
    HalfOpen --> Open : Test request fails
    Closed : CLOSED - Requests pass through
    Open : OPEN - Fast-fail return fallback
    HalfOpen : HALF-OPEN - Allow one test request
```


Combine circuit breakers with **timeouts**, **exponential backoff + jitter** on retries (so retrying clients don't create a thundering herd), **bulkheads** (separate thread/connection pools per dependency), and **[rate limiting](/blog/rate-limiting)**.

---

## Health Check Flow


```mermaid
sequenceDiagram
    participant LB as Load Balancer
    participant S1 as Server 1 OK
    participant S2 as Server 2 Down
    participant Alert as Alert System
    loop Every 10 seconds
        LB->>S1: GET /health
        S1-->>LB: 200 OK
        LB->>S2: GET /health
        S2-->>LB: timeout
    end
    LB->>LB: Mark S2 unhealthy
    LB->>Alert: Fire alert
    Note over LB: All traffic goes to S1
```


---

## MTTR and MTBF


```mermaid
graph LR
    MTBF[MTBF - Mean Time Between Failures - Higher is better] --> Formula
    MTTR[MTTR - Mean Time To Recovery - Lower is better] --> Formula
    Formula[Availability = MTBF divided by MTBF plus MTTR]
    style MTBF fill:#10b981,color:#fff
    style MTTR fill:#ef4444,color:#fff
    style Formula fill:#6366f1,color:#fff
```


In modern cloud engineering, **lowering MTTR beats chasing infinite MTBF**. Bugs and cloud zone outages will always happen; teams with automated rollbacks, clear dashboards, feature flags, and rehearsed runbooks recover in 2 minutes instead of 2 hours.

---

## Graceful Degradation Examples

When a system hits partial failure, degrade non-essential features instead of returning a blank error page:
- **E-commerce:** Recommendation engine down → show cached bestsellers; checkout still works.
- **Video streaming:** Adaptive bitrate drops from 4K to 720p instead of buffering endlessly.
- **Social feed:** Real-time ranking fails → serve chronological or cached feed entries.

---

## Common High-Availability Mistakes in Interviews & Production

1. **Ignoring retry storms (missing jitter):** If 10,000 clients fail simultaneously and retry at *exactly* `1s, 2s, 4s`, they hammer the recovering service in synchronized waves — extending the outage! Always add **random jitter** to exponential backoff and cap max retries.
2. **Untested backups & failover runbooks:** A backup you've never restored is only a hope. Schedule periodic restore drills and verify **RPO** (max acceptable data loss) and **RTO** (max acceptable recovery time) explicitly.
3. **Health checks that check *too much*:** Making `/health` query every downstream microservice causes a single minor dependency blip to mark *all* healthy web pods down — triggering a total outage. Use shallow `/live` checks for restarts and careful `/ready` checks (see [Kubernetes Explained](/blog/kubernetes-explained)).
4. **Confusing redundancy with disaster recovery:** Two replicas in the same rack or availability zone protect against a crashed server — *not* a region outage or accidental `DELETE` bug! Pair multi-AZ failover with off-site immutable backups.
5. **Forgetting [latency](/blog/latency-vs-throughput) timeouts:** An unbounded HTTP call turns a slow downstream service into thread exhaustion on the caller — set strict **connect + read timeouts** on every network boundary.

## Key Takeaway

High availability is achieved by combining **five practices together**:
1. **Redundancy** at every layer — eliminate SPOFs across zones
2. **Automatic failover** (active-passive or active-active) with tested backups
3. **Health checks** that detect failures fast and drain gracefully
4. **Resilience patterns** — timeouts, jittered retries, circuit breakers, rate limiters
5. **Graceful degradation** and **low MTTR** so users stay productive when something inevitably breaks

Next up: [CAP Theorem Explained Simply](/blog/cap-theorem) and [Back-of-the-Envelope Estimation](/blog/back-of-envelope-estimation).

---

📌 **Full visual guide & structured path:** [TechPaths — Availability and Reliability](https://www.techpaths.dev/blog/availability-and-reliability) · [Browse Learning Paths](https://www.techpaths.dev/learn)
