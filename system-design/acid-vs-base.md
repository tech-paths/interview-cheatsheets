# ACID vs BASE — Database Consistency Models Explained

> ACID and BASE are two opposing models for database transactions. Learn what each guarantees, where they apply, and how to choose between them.
> **Topic:** System Design · **Read time:** 7 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/acid-vs-base)**

## Two Models for Data Consistency

When designing systems that store data, you need to decide how strictly the database enforces consistency. Two models sit at opposite ends of the spectrum:

- **ACID** — strong consistency guarantees, used by relational databases
- **BASE** — relaxed consistency for availability and performance, used by many NoSQL databases

---

## ACID

ACID stands for **Atomicity, Consistency, Isolation, Durability**. These are the four properties that guarantee reliable database transactions.

### Atomicity

A transaction is all-or-nothing. Either all operations in the transaction succeed, or none of them do.

```sql
BEGIN;
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;  -- debit
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;  -- credit
COMMIT;
```

If the second UPDATE fails, the first is rolled back. You never end up with money debited but not credited.

### Consistency

A transaction brings the database from one valid state to another. All defined rules (constraints, cascades, triggers) are enforced.

```sql
-- This will fail if balance goes negative (constraint violation)
UPDATE accounts SET balance = balance - 1000 WHERE id = 1;
-- balance was 500, constraint: balance >= 0
-- Transaction rolls back, balance stays at 500
```

### Isolation

Concurrent transactions execute as if they were sequential. One transaction's intermediate state is not visible to others.

```
Transaction A: reads balance (500), deducts 100
Transaction B: reads balance (500), deducts 200
Without isolation: both see 500, both succeed → balance ends at 300 (should be 200)
With isolation: B waits for A to commit → sees 400, deducts 200 → balance = 200 ✓
```

Isolation levels (weakest to strongest): Read Uncommitted → Read Committed → Repeatable Read → Serializable

### Durability

Once a transaction is committed, it stays committed — even if the system crashes immediately after.

Achieved through write-ahead logs (WAL) — changes are written to disk before the commit is acknowledged.

---

## BASE

BASE stands for **Basically Available, Soft state, Eventually consistent**. It's the model used by most distributed NoSQL databases.

### Basically Available

The system guarantees availability — every request gets a response, even if some nodes are down. The response might be stale or partial, but the system stays up.

### Soft State

The state of the system may change over time even without new input — because of eventual consistency propagating updates across nodes.

### Eventually Consistent

Given enough time with no new updates, all replicas will converge to the same value. There's no guarantee of when — just that it will happen.

```
User updates profile photo on Node A
→ Node A acknowledges immediately
→ Node B still shows old photo (for a few seconds)
→ Replication catches up
→ Node B now shows new photo
```

---

## ACID vs BASE Side by Side

| Property | ACID | BASE |
|---|---|---|
| Consistency | Strong, immediate | Eventual |
| Availability | May sacrifice for consistency | Prioritized |
| Performance | Lower (coordination overhead) | Higher (local writes) |
| Complexity | Simpler to reason about | Harder to reason about |
| Scalability | Harder to scale horizontally | Designed for horizontal scale |
| Use case | Financial, transactional | Social, analytics, high-scale |

---

## When to Use ACID

Use ACID when **correctness is non-negotiable**:

- **Financial transactions** — money must not be created or destroyed
- **Inventory management** — can't oversell items
- **Order processing** — order state must be consistent
- **User authentication** — account creation must be atomic

**Databases:** PostgreSQL, MySQL, Oracle, SQL Server, SQLite

---

## When to Use BASE

Use BASE when **availability and scale matter more than perfect consistency**:

- **Social media feeds** — slightly stale feed is acceptable
- **Product catalogs** — showing a slightly old price for a few seconds is fine
- **User activity tracking** — eventual consistency is fine for analytics
- **Shopping carts** — can reconcile on checkout
- **DNS** — propagation takes time, that's expected

**Databases:** Cassandra, DynamoDB, MongoDB (default), CouchDB, Redis

---

## The Middle Ground

Many modern systems use both:

- **PostgreSQL** for transactional data (orders, payments, users)
- **Redis** for caching (BASE — eventual consistency acceptable)
- **Elasticsearch** for search (BASE — index lag is acceptable)
- **Cassandra** for time-series/activity data (BASE — scale matters)

This is called **polyglot persistence** — using the right database for each use case.

---

## Isolation Levels & Classic Concurrency Anomalies

In system design interviews, simply saying "use ACID" is rarely enough — interviewers often probe **which isolation level** you pick and which bugs it prevents:

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Typical Use |
|---|---|---|---|---|
| Read Uncommitted | Possible | Possible | Possible | Rarely used |
| Read Committed | Prevented | Possible | Possible | PostgreSQL default |
| Repeatable Read | Prevented | Prevented | Prevented in MVCC* | MySQL InnoDB default |
| Serializable | Prevented | Prevented | Prevented | Ledgers, double-spend checks |

- **Dirty read:** Reading uncommitted changes that another transaction later rolls back.
- **Non-repeatable read:** Reading the same row twice in one transaction and getting different values because someone committed an update in between.
- **Phantom read:** Re-running a range query (`WHERE status = 'open'`) and seeing newly inserted rows appear.

*(Note: Even under Snapshot/MVCC Repeatable Read, watch out for **write skew** — two concurrent transactions reading overlapping rows and writing disjoint rows that together violate a business rule. Use `SELECT ... FOR UPDATE`, unique constraints, or `Serializable` when invariants span multiple rows.)*

---

## How ACID Connects to CAP Theorem & Distributed Systems

On a **single database node**, ACID is straightforward. Across **multiple replicas or shards**, network partitions force a trade-off explained by the [CAP Theorem](/blog/cap-theorem):

- **CP systems (strong consistency):** Prefer refusing writes or blocking until a quorum agrees — preserving ACID-like correctness during a partition.
- **AP systems (availability):** Accept writes locally and reconcile later — classic **BASE** behavior (often using Last-Write-Wins, vector clocks, or CRDTs).

When you need **multi-service transactions** (e.g., charge card → reserve inventory → send receipt), avoid brittle distributed locks (Two-Phase Commit) across microservices. Instead, use the **Saga Pattern** (local ACID transactions coordinated via [Message Queues & Event-Driven Architecture](/blog/message-queues-event-driven) with compensating rollbacks if a downstream step fails) plus **idempotency keys** so retries never double-charge a customer.

---

## Real-World Architecture Example: E-Commerce Checkout

Most production systems apply **ACID and BASE together** in the same request flow:

1. **Product catalog & reviews (BASE):** Served from cache (see [Caching Strategies](/blog/caching-strategies)) or read replicas (see [Database Replication](/blog/database-replication)) — a 2-second lag is harmless.
2. **Inventory reservation & payment ledger (ACID):** Written inside a PostgreSQL transaction with row-level locking or optimistic versioning (`WHERE version = ?`) so two shoppers never buy the last unit.
3. **Search index, recommendations & analytics (BASE):** Updated asynchronously through an outbox table + event stream — keeping checkout latency fast and decoupled.

Compare relational and non-relational trade-offs in [SQL vs NoSQL](/blog/sql-vs-nosql), and learn how to keep ACID queries fast at scale in [Database Indexing](/blog/database-indexing).

---

## Common Interview Pitfalls

1. **Confusing "Consistency" in ACID with "Consistency" in CAP:** In ACID, *C* means business/schema invariants stay valid (constraints, foreign keys). In CAP, *C* means every replica returns the most recent committed write (linearizability).
2. **Thinking NoSQL = no transactions ever:** Modern distributed databases like DynamoDB, MongoDB, and CockroachDB offer tunable consistency or scoped ACID transactions — though cross-partition transactions still cost extra latency.
3. **Forgetting the Outbox Pattern:** Writing to Postgres *and* publishing to Kafka without an outbox risks dual-write inconsistency if the app crashes between the two calls.

---

## Key Takeaway

- **ACID** = strong guarantees, correctness first, harder to coordinate across regions.
- **BASE** = availability first, eventual consistency, scales horizontally with lower latency.
- Know the **four isolation levels** and why the **C** in ACID differs from the **C** in CAP.
- Most real systems use **both** — ACID for money/inventory/auth, BASE for feeds, caches, search, and analytics.

**Continue learning:** Pair this guide with [CAP Theorem](/blog/cap-theorem), [SQL vs NoSQL](/blog/sql-vs-nosql), [Database Replication](/blog/database-replication), [Database Indexing](/blog/database-indexing), and the broader map in [Introduction to System Design](/blog/introduction-to-system-design).

---

📌 **Full visual guide & structured path:** [TechPaths — ACID vs BASE — Database Consistency Models Explained](https://www.techpaths.dev/blog/acid-vs-base) · [Browse Learning Paths](https://www.techpaths.dev/learn)
