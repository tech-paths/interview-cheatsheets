# System Design Interview Basics: A Beginner's Guide to Architecture

> Master the core building blocks of system design. Learn horizontal vs vertical scaling, load balancing, and everything you need to ace your next engineering interview.
> **Topic:** System Design · **Read time:** 1 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/introduction-to-system-design)**

## What is System Design?

System design is the process of defining the architecture, components, and data flow of a system to satisfy specified requirements. It bridges the gap between requirements and implementation.

## Key Concepts

### Scalability
The ability of a system to handle increased load by adding resources.
- **Vertical scaling** — bigger machine
- **Horizontal scaling** — more machines

### Reliability
A reliable system continues to work correctly even when things go wrong (hardware faults, software bugs, human errors).

### Availability
The percentage of time a system is operational. Measured as uptime: `99.9%` = ~8.7 hours downtime/year.

## Core Building Blocks

| Component | Purpose |
|---|---|
| Load Balancer | Distribute traffic across servers |
| Cache | Reduce latency, offload DB |
| Database | Persist data |
| Message Queue | Async communication |
| CDN | Serve static assets fast |

## Next Steps

Once you understand these fundamentals, explore:
- CAP Theorem
- Consistent Hashing
- SQL vs NoSQL
- Rate Limiting

---

📌 **Full visual guide & structured path:** [TechPaths — System Design Interview Basics: A Beginner's Guide to Architecture](https://www.techpaths.dev/blog/introduction-to-system-design) · [Browse Learning Paths](https://www.techpaths.dev/learn)
