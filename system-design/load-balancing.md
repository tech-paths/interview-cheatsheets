# Load Balancing in System Design: Algorithms and Architecture Patterns

> Discover how load balancers scale distributed systems. Learn core load balancing algorithms like Round Robin, Least Connections, and Consistent Hashing.
> **Topic:** System Design · **Read time:** 3 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/load-balancing)**

## What is a Load Balancer?

A load balancer distributes incoming traffic across multiple servers — solving scalability and availability simultaneously.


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


---

## Load Balancing Algorithms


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


### Round Robin
```
Request 1 → Server 1
Request 2 → Server 2
Request 3 → Server 3
Request 4 → Server 1 (repeats)
```
Best for: identical servers, equal-cost requests

### Least Connections
```
Server 1: 100 active connections
Server 2: 20 active connections  ← next request goes here
Server 3: 80 active connections
```
Best for: long-lived connections, variable request cost

---

## Layer 4 vs Layer 7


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


---

## Health Checks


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


---

## Session Persistence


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


---

## Key Takeaway

- **Round robin** for simple cases, **least connections** for variable workloads
- **Layer 7** for most web apps — content-based routing, SSL termination
- Always implement **health checks** — automatic failure detection is critical
- Use **shared session store** (Redis), never sticky sessions

---

📌 **Full visual guide & structured path:** [TechPaths — Load Balancing in System Design: Algorithms and Architecture Patterns](https://www.techpaths.dev/blog/load-balancing) · [Browse Learning Paths](https://www.techpaths.dev/learn)
