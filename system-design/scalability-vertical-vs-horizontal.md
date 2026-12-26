# Scalability: Vertical vs Horizontal Scaling

> Understand the two core approaches to scaling systems — vertical and horizontal — and when to use each in real-world architectures.
> **Topic:** System Design · **Read time:** 2 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/scalability-vertical-vs-horizontal)**

## What is Scalability?

Scalability is a system's ability to handle increased load by adding resources without degrading performance.

## Vertical Scaling (Scale Up)

Add more power to your existing machine — more CPU, RAM, faster storage.


```mermaid
graph LR
    subgraph Before
        S1[Server 4 CPU 16GB RAM]
    end
    subgraph After
        S2[Server 32 CPU 128GB RAM]
    end
    Before -->|Upgrade| After
    style S1 fill:#fef9c3
    style S2 fill:#d1fae5
```


**Pros:** Simple, no code changes, works well for databases

**Cons:** Hard ceiling, single point of failure, expensive at high end

---

## Horizontal Scaling (Scale Out)

Add more machines and distribute load across them.


```mermaid
graph TD
    U[Users] --> LB[Load Balancer]
    LB --> S1[Server 1]
    LB --> S2[Server 2]
    LB --> S3[Server 3]
    S1 & S2 & S3 --> DB[(Database)]
    style LB fill:#6366f1,color:#fff
    style S1 fill:#3b82f6,color:#fff
    style S2 fill:#3b82f6,color:#fff
    style S3 fill:#3b82f6,color:#fff
    style DB fill:#10b981,color:#fff
```


**Pros:** No hard ceiling, high availability, commodity hardware

**Cons:** Complexity, shared state management, network latency

---

## Stateless vs Stateful Scaling


```mermaid
graph TD
    subgraph Stateless
        U1[User] --> LB1[Load Balancer]
        LB1 --> A1[Server 1]
        LB1 --> A2[Server 2]
        LB1 --> A3[Server 3]
    end
    subgraph Stateful
        U2[User] --> LB2[Load Balancer]
        LB2 --> B1[Server 1]
        LB2 --> B2[Server 2]
        B1 & B2 --> R[(Redis Sessions)]
    end
    style Stateless fill:#d1fae5
    style Stateful fill:#fef9c3
```


---

## Database Scaling Options


```mermaid
graph TD
    DB[Database Scaling] --> V[Vertical - Bigger machine]
    DB --> R[Read Replicas]
    DB --> C[Caching - Redis layer]
    DB --> S[Sharding - Split by key]
    style DB fill:#6366f1,color:#fff
    style V fill:#3b82f6,color:#fff
    style R fill:#10b981,color:#fff
    style C fill:#f59e0b,color:#fff
    style S fill:#ef4444,color:#fff
```


---

## Real-World Scaling Journey


```mermaid
graph LR
    P1[Phase 1 - Single server] --> P2[Phase 2 - Read replicas + Cache]
    P2 --> P3[Phase 3 - Horizontal app servers]
    P3 --> P4[Phase 4 - DB sharding + Microservices]
    style P1 fill:#dbeafe
    style P2 fill:#d1fae5
    style P3 fill:#fef9c3
    style P4 fill:#ede9fe
```


---

## Key Takeaway

| | Vertical | Horizontal |
|---|---|---|
| Complexity | Low | High |
| Cost at scale | High | Lower |
| Availability | Low (SPOF) | High |
| Limit | Hard ceiling | Virtually unlimited |

**Start vertical. Scale horizontal when you need availability or hit vertical limits.**

---

📌 **Full visual guide & structured path:** [TechPaths — Scalability: Vertical vs Horizontal Scaling](https://www.techpaths.dev/blog/scalability-vertical-vs-horizontal) · [Browse Learning Paths](https://www.techpaths.dev/learn)
