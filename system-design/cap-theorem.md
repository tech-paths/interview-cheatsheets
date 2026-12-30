# CAP Theorem Explained Simply: CP vs AP in Distributed Systems

> Struggling with the CAP theorem? Learn why you must choose between Consistency and Availability (CP vs AP), with real-world database examples like Cassandra and MongoDB.
> **Topic:** System Design · **Read time:** 6 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/cap-theorem)**

## What is the CAP Theorem?

The CAP theorem (proposed by Eric Brewer) states that a distributed data store can only simultaneously guarantee **two of three properties**:

- **C — Consistency (Linearizability):** Every read receives the **most recent completed write** or an explicit error. All nodes agree on the same value at the same moment.
- **A — Availability:** Every request received by a non-failing node returns a **non-error response** — without guaranteeing it contains the very latest write.
- **P — Partition Tolerance:** The system continues operating even when network links drop, delay, or split nodes into isolated groups.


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


> **Important nuance for interviews:** In CAP, "C" means **linearizable strong consistency across replicas** — *not* the "C" in [ACID vs BASE](/blog/acid-vs-base) (which refers to database schema/business invariants). And "A" means *every* non-failing node responds, which is stricter than everyday uptime percentages ([Availability and Reliability](/blog/availability-and-reliability)).

---

## Why You Can Only Pick Two

A "CA" distributed system sounds appealing until you remember physics: fiber cables get cut, cloud switches drop packets, and garbage-collection pauses look identical to dead nodes. **Network partitions are unavoidable.**

Because **P is mandatory** whenever you run across multiple machines, your real architectural decision during a partition is **CP vs AP**:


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


Suppose Node A and Node B cannot talk to each other. A client writes `X = 5` to Node A (up from `X = 0`). Now another client asks Node B for `X`:
- **Choose CP (Consistency):** Node B refuses the request (returns timeout/error) because it cannot verify whether its value `0` is stale. Correctness is preserved; availability is sacrificed.
- **Choose AP (Availability):** Node B immediately answers `X = 0`. Every client gets a fast reply, and nodes reconcile once the network heals — but readers temporarily see stale data.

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


**Pick CP when wrong/stale data breaks trust or costs money:**
- **Banking ledgers & payments:** Double-spending `₹10,000` is far worse than returning "Please retry in 5 seconds."
- **Seat booking & limited inventory:** You must not sell seat `12A` to two passengers simultaneously.
- **Distributed locks & leader election:** Two nodes thinking they are primary causes split-brain corruption.

**Pick AP when staying online beats perfect real-time freshness:**
- **Social media feeds & likes:** Showing `1,420` likes instead of `1,422` for 2 seconds hurts nobody.
- **DNS lookups:** Stale cached records keep the internet reachable ([DNS Explained](/blog/dns-explained)).
- **Shopping carts & product catalogs:** Users should always be able to browse and add items; resolve stock conflicts at checkout.

---

## Real Database Choices (and Tunable Consistency)

Modern databases are rarely purely CP or purely AP — most let you **tune consistency per query** using quorums (`W + R > N`). Read more in [SQL vs NoSQL Databases](/blog/sql-vs-nosql) and [Database Replication](/blog/database-replication).

| Database | Default Behavior | Reasoning & Tuning |
|---|---|---|
| **PostgreSQL** | CP | Primary-based strong consistency; synchronous replication guarantees zero data loss on commit |
| **MongoDB** | CP (default) | Reads go to primary by default; configurable `writeConcern: "majority"` |
| **ZooKeeper / etcd** | CP | Consensus-backed (Zab / Raft) for cluster metadata and leader election |
| **HBase** | CP | Single RegionServer owns each key range |
| **Cassandra** | AP | Leaderless ring ([Consistent Hashing](/blog/consistent-hashing)); tunable via `ONE`, `QUORUM`, `ALL` |
| **DynamoDB** | AP (default) | Eventually consistent reads by default; opt into strongly consistent reads (2× RCU) |
| **Redis (Sentinel/Cluster)** | AP under partition | Async replication means an isolated old primary can accept writes before failover completes |
| **CouchDB** | AP | Multi-primary offline-first replication with conflict resolution |

### Quorum Math in 30 Seconds
In a replicated cluster with `N` replicas, write acknowledgment count `W`, and read replica count `R`:
- **Strong overlap (`W + R > N`):** Every read intersects with at least one node holding the newest write (for example, `N = 3, W = 2, R = 2`).
- **Low-latency AP (`W = 1, R = 1`):** Fast reads and writes, survives up to `N - 1` node failures, but reads may be stale.

---

## PACELC — The Full Picture

One of the sharpest ways to stand out in senior interviews is noting that **CAP only applies during a network partition** — which is rare. The rest of the time (99.9%+ of traffic), you still make a trade-off between **Latency** and **Consistency**. That extension is **PACELC**:

> **If there is a Partition (P)**, choose **Availability (A)** or **Consistency (C)**.  
> **Else (E)** during normal operation, choose **Latency (L)** or **Consistency (C)**.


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


- **PA/EL** (Cassandra, DynamoDB default): Favor availability during splits and low latency normally.
- **PC/EC** (PostgreSQL sync, Spanner, etcd): Favor consistency always — even paying extra round-trip latency normally.
- **PA/EC** (rare) or **PC/EL** (MongoDB default, async primary-replica): Mixed trade-offs per system requirement.

---

## Common Interview Mistakes

- **Saying "I'll pick CA for my distributed app":** Single-node relational DBs are CA; multi-node networks cannot eliminate partitions.
- **Treating an entire app as one CAP choice:** A single e-commerce platform uses **CP** for payments/inventory and **AP** for reviews, view counts, and recommendations.
- **Forgetting reconciliation:** When choosing AP, briefly explain how conflicting writes heal afterward (last-write-wins, vector clocks, or CRDTs).

## Key Takeaway

1. Partition tolerance is mandatory in distributed systems — the real choice is **C vs A** during splits.
2. **CP** prefers errors over stale data (ledgers, inventory, locks).
3. **AP** prefers fast, possibly stale responses over downtime (feeds, carts, DNS).
4. Mention **PACELC** and **per-feature tuning** (`W + R > N`) to show real production maturity.

Explore next: [Consistent Hashing](/blog/consistent-hashing), [ACID vs BASE](/blog/acid-vs-base), and [SQL vs NoSQL](/blog/sql-vs-nosql).

---

📌 **Full visual guide & structured path:** [TechPaths — CAP Theorem Explained Simply: CP vs AP in Distributed Systems](https://www.techpaths.dev/blog/cap-theorem) · [Browse Learning Paths](https://www.techpaths.dev/learn)
