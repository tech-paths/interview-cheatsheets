# Availability and Reliability

> What availability and reliability mean in distributed systems, how to measure them, and the patterns used to achieve high availability.
> **Topic:** System Design · **Read time:** 3 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/availability-and-reliability)**

## Reliability vs Availability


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


A system can be **available but unreliable** (up but returning wrong data) or **reliable but unavailable** (down for maintenance). You want both.

---

## The Nines of Availability

| Availability | Downtime/year | Downtime/month |
|---|---|---|
| 99% | 3.65 days | 7.2 hours |
| 99.9% | 8.7 hours | 43.8 minutes |
| 99.99% | 52.6 minutes | 4.4 minutes |
| 99.999% | 5.3 minutes | 26 seconds |

---

## Eliminating Single Points of Failure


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


---

## Circuit Breaker Pattern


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


---

## Health Check Flow


```mermaid
sequenceDiagram
    participant LB as Load Balancer
    participant S1 as Server 1 OK
    participant S2 as Server 2 Down
    participant Alert as Alert System
    loop Every 10s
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


---

## Key Takeaway

High availability requires all of these together:
1. **Redundancy** at every layer — no SPOFs
2. **Automatic failover** when components fail
3. **Health checks** to detect failures fast
4. **Circuit breakers** to prevent cascade failures
5. **Graceful degradation** — serve partial functionality under failure

---

📌 **Full visual guide & structured path:** [TechPaths — Availability and Reliability](https://www.techpaths.dev/blog/availability-and-reliability) · [Browse Learning Paths](https://www.techpaths.dev/learn)
