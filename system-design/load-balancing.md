# Load Balancing in System Design: Algorithms and Architecture Patterns

> Discover how load balancers scale distributed systems. Learn core load balancing algorithms like Round Robin, Least Connections, and Consistent Hashing.
> **Topic:** System Design · **Read time:** 6 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/load-balancing)**

## What is a Load Balancer?

A load balancer sits in front of a pool of backend servers and distributes incoming client requests across healthy instances. It solves two core system design goals at the same time: **horizontal scalability** (spreading traffic beyond one box) and **high availability** (routing around crashed servers automatically).


```mermaid
graph TD
    U[Users] --> LB[Load Balancer]
    LB -->|Request 1| S1[Server 1 Healthy]
    LB -->|Request 2| S2[Server 2 Healthy]
    LB -->|Request 3| S3[Server 3 Healthy]
    LB -. skipped .-> S4[Server 4 Down]
    style LB fill:#6366f1,color:#fff
    style S1 fill:#10b981,color:#fff
    style S2 fill:#10b981,color:#fff
    style S3 fill:#10b981,color:#fff
    style S4 fill:#ef4444,color:#fff
```


Beyond routing, modern load balancers also handle **SSL/TLS termination** (decrypting HTTPS once at the edge), **compression**, **DDoS/connection throttling**, and **zero-downtime blue-green or canary deployments**.

---

## Load Balancing Algorithms

Choosing the right algorithm depends on whether requests have uniform cost and whether backend machines are identical.


```mermaid
graph LR
    Algorithms[LB Algorithms] --> RR[Round Robin]
    Algorithms --> WRR[Weighted Round Robin]
    Algorithms --> LC[Least Connections]
    Algorithms --> LRT[Least Response Time]
    Algorithms --> IPH[IP Hash]
    style Algorithms fill:#6366f1,color:#fff
    style RR fill:#3b82f6,color:#fff
    style WRR fill:#3b82f6,color:#fff
    style LC fill:#10b981,color:#fff
    style LRT fill:#10b981,color:#fff
    style IPH fill:#f59e0b,color:#fff
```


### 1. Round Robin
Cycles sequentially through servers:
```
Request 1 → Server 1
Request 2 → Server 2
Request 3 → Server 3
Request 4 → Server 1 (repeats)
```
**Best for:** Identical stateless servers handling fast, uniform-cost requests (such as REST health/lookup calls).

### 2. Weighted Round Robin
Assigns each server a capacity weight (for example, `Server A = 3`, `Server B = 1`). Ideal during mixed hardware generations or canary rollouts where you send only 5% of traffic to a newly deployed version.

### 3. Least Connections
Sends the next request to whichever server has the fewest open connections:
```
Server 1: 100 active connections
Server 2: 20 active connections  ← next request goes here
Server 3: 80 active connections
```
**Best for:** Long-lived connections (WebSockets, SSE, streaming) or endpoints where some requests take `5 ms` and others take `2 seconds`.

### 4. Least Response Time
Combines active connections with recent measured latency so traffic naturally avoids a degraded node experiencing GC pauses or noisy neighbors.

### 5. IP Hash & Consistent Hashing
Hashes the client IP (or a user/tenant key) to pick a backend deterministically. Simple modulo hashing (`hash(key) % N`) breaks badly when a server dies because almost every key remaps — which is why distributed caches and stateful shards use [Consistent Hashing](/blog/consistent-hashing) instead.

| Algorithm | Needs State? | Best Workload | Main Watch-Out |
|---|---|---|---|
| **Round Robin** | Minimal counter | Equal servers, fast APIs | Overloads slow nodes on heavy requests |
| **Weighted RR** | Static weights | Mixed hardware, canary releases | Manual weight tuning required |
| **Least Connections** | Active count | Long-lived or uneven requests | Slight extra tracking overhead |
| **Least Response Time** | Latency EWMA | Multi-AZ or noisy cloud nodes | Can oscillate if health checks lag |
| **Consistent Hashing** | Hash ring | Sticky caches, stateful shards | Hot keys still need virtual nodes |

---

## Layer 4 vs Layer 7 Load Balancing

Load balancers operate at two main OSI layers (review the networking stack in [How the Internet Works](/blog/how-internet-works)):


```mermaid
graph TD
    subgraph L4[Layer 4 Transport]
        C1[Client] -->|IP and Port only| LB4[L4 Load Balancer]
        LB4 --> S1[Server 1]
        LB4 --> S2[Server 2]
    end
    subgraph L7[Layer 7 Application]
        C2[Client] -->|HTTP headers URL cookies| LB7[L7 Load Balancer]
        LB7 -->|/api| API[API Servers]
        LB7 -->|/static| CDN[CDN Static]
        LB7 -->|/admin| ADM[Admin Servers]
    end
    style L4 fill:#dbeafe
    style L7 fill:#d1fae5
```


- **Layer 4 (Transport — TCP/UDP):** Forwards packets based purely on IP and port without inspecting HTTP payloads. Ultra-fast, minimal CPU, low latency. Used in front of databases, game servers, or as an outer entry tier feeding L7 balancers.
- **Layer 7 (Application — HTTP/gRPC):** Terminates TLS and reads URL paths, headers, cookies, and methods. Enables microservice routing (`/api/orders` vs `/api/search`), A/B testing, JWT validation, and edge [rate limiting](/blog/rate-limiting).

In large cloud deployments (like AWS NLB → ALB), companies often stack **both**: L4 handles millions of raw TCP connections per second and distributes them cleanly across horizontally scaled L7 proxies.

---

## Health Checks & Graceful Draining

A load balancer is only as reliable as its health checks:


```mermaid
sequenceDiagram
    participant LB as Load Balancer
    participant S1 as Server 1 OK
    participant S2 as Server 2 Down
    loop Every 10 seconds
        LB->>S1: GET /health
        S1-->>LB: 200 OK
        LB->>S2: GET /health
        S2-->>LB: timeout
    end
    LB->>LB: Remove Server 2 from rotation
    Note over LB: All traffic goes to Server 1
```


**Two production rules that prevent outages:**
1. **Shallow vs deep health checks:** Check `/healthz` (process alive) for restarts, and `/readyz` (DB/Redis reachable) for load-balancer rotation. Don't run heavy queries inside health checks or the LB itself can overload your database.
2. **Connection draining during deploys:** When shutting down a node, stop sending *new* requests first and wait for in-flight requests to finish cleanly (typically 15–30 seconds) before killing the process.

---

## Session Persistence: Sticky Sessions vs Shared Store


```mermaid
graph TD
    subgraph Bad[Sticky Sessions - Fragile]
        U1[User] --> LB1[LB]
        LB1 -->|always| S1[Server 1 local session]
        LB1 -. never .-> S2[Server 2]
    end
    subgraph Good[Shared Session Store - Correct]
        U2[User] --> LB2[LB]
        LB2 --> A1[Server 1]
        LB2 --> A2[Server 2]
        A1 & A2 --> R[(Redis Sessions)]
    end
    style Bad fill:#fee2e2
    style Good fill:#d1fae5
```


Sticky sessions bind a user to one server via cookie or IP. If that server crashes or deploys, users lose their session — and corporate offices sharing one NAT IP can send 10,000 users to a single overloaded machine. Storing sessions in Redis ([Caching Strategies](/blog/caching-strategies)) or using signed tokens keeps every app server truly interchangeable.

---

## Making the Load Balancer Itself Highly Available

A frequent interview follow-up is: *"Isn't your load balancer now a single point of failure?"*

Yes — if you only run one. In production, engineers eliminate that SPOF using:
- **Active-passive pairs** with virtual IPs and heartbeat failover (e.g., `keepalived` / VRRP).
- **DNS-level load balancing** returning multiple healthy IP addresses across regions ([DNS Explained](/blog/dns-explained)).
- **Anycast BGP** (used by Cloudflare and major CDNs — see [CDN Explained](/blog/cdn-explained)), routing users automatically to the nearest healthy data center.

---

## Key Takeaway

- Use **Round Robin** for uniform stateless traffic and **Least Connections** for variable or long-lived requests.
- Use **Layer 4** for raw TCP/UDP throughput and **Layer 7** for HTTP path/header routing and TLS termination.
- Always configure **readiness health checks**, **graceful connection draining**, and **redundant load balancers** (never a single box).
- Externalize state into Redis so you never rely on fragile sticky sessions.

Next up: [Availability and Reliability](/blog/availability-and-reliability) and [Scalability: Vertical vs Horizontal Scaling](/blog/scalability-vertical-vs-horizontal).

---

📌 **Full visual guide & structured path:** [TechPaths — Load Balancing in System Design: Algorithms and Architecture Patterns](https://www.techpaths.dev/blog/load-balancing) · [Browse Learning Paths](https://www.techpaths.dev/learn)
