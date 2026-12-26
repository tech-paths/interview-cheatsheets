# CAP Theorem Explained Simply: CP vs AP in Distributed Systems

> Struggling with the CAP theorem? Learn why you must choose between Consistency and Availability (CP vs AP), with real-world database examples like Cassandra and MongoDB.
> **Topic:** System Design · **Read time:** 3 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/cap-theorem)**

## What is the CAP Theorem?

The CAP theorem states that a distributed system can only guarantee **two of the following three properties** at the same time:

- **C**onsistency — every read gets the latest write or an error
- **A**vailability — every request gets a response (may be stale)
- **P**artition Tolerance — system works even when nodes can't communicate


```mermaid
graph TD
    CAP((CAP Theorem))
    C[Consistency]
    A[Availability]
    P[Partition Tolerance]
    CAP --> C
    CAP --> A
    CAP --> P
    style CAP fill:#6366f1,color:#fff
    style C fill:#3b82f6,color:#fff
    style A fill:#10b981,color:#fff
    style P fill:#f59e0b,color:#fff
```


---

## Why You Can Only Pick Two

Network partitions are inevitable in distributed systems. The real choice is between **Consistency and Availability** when a partition occurs.


```mermaid
flowchart LR
    subgraph Normal
        C1[Client] -->|write X=5| N1[Node A]
        N1 -->|sync| N2[Node B]
        C2[Client] -->|read X| N2
        N2 -->|returns 5| C2
    end
    subgraph Partition
        C3[Client] -->|write X=5| N3[Node A]
        N3 -. blocked .-> N4[Node B]
        C4[Client] -->|read X| N4
    end
    style Normal fill:#d1fae5
    style Partition fill:#fee2e2
```


During a partition, you must choose:
- **CP** → Node B refuses to respond — sacrifices Availability
- **AP** → Node B returns stale data — sacrifices Consistency

---

## CP vs AP Systems


```mermaid
graph LR
    subgraph CP
        cp1[PostgreSQL]
        cp2[Zookeeper]
        cp3[HBase]
        cp4[MongoDB]
    end
    subgraph AP
        ap1[Cassandra]
        ap2[DynamoDB]
        ap3[CouchDB]
        ap4[DNS]
    end
    style CP fill:#dbeafe
    style AP fill:#dcfce7
```


**CP** — use when correctness is critical: bank transfers, inventory, leader election.

**AP** — use when availability matters more: social feeds, shopping carts, product catalogs.

---

## Real Database Choices

| Database | Type | Reasoning |
|---|---|---|
| PostgreSQL | CP | Synchronous replication — consistency first |
| MongoDB | CP (default) | Primary-only reads by default |
| Cassandra | AP | Tunable consistency, defaults to availability |
| DynamoDB | AP (default) | Eventually consistent reads by default |
| Redis | CP | Single primary, replicas are async |
| Zookeeper | CP | Designed for coordination |
| CouchDB | AP | Designed for offline-first |

---

## PACELC — The Full Picture

CAP only covers partition behavior. PACELC extends it to normal operation:


```mermaid
flowchart TD
    Start([Request arrives]) --> P{Network Partition?}
    P -->|Yes| PA{Choose}
    P -->|No| EL{Choose}
    PA -->|Availability| AP[Return response - possibly stale]
    PA -->|Consistency| CP[Return error or wait]
    EL -->|Low Latency| L[Write locally - sync later]
    EL -->|Consistency| EC[Coordinate across nodes]
    style AP fill:#dcfce7
    style CP fill:#dbeafe
    style L fill:#fef9c3
    style EC fill:#ede9fe
```


---

## Key Takeaway

1. Partition tolerance is mandatory — the real choice is **C vs A**
2. **CP** → errors over stale data (banks, inventory)
3. **AP** → stale data over errors (social feeds, carts)
4. Most modern databases let you tune per operation

---

📌 **Full visual guide & structured path:** [TechPaths — CAP Theorem Explained Simply: CP vs AP in Distributed Systems](https://www.techpaths.dev/blog/cap-theorem) · [Browse Learning Paths](https://www.techpaths.dev/learn)
