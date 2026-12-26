# DNS — How Domain Name System Works

> DNS is the phonebook of the internet. Understanding how it works is essential for system design — from latency to failover to global load balancing.
> **Topic:** System Design · **Read time:** 3 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/dns-explained)**

## What is DNS?

DNS translates human-readable domain names into IP addresses.

```
techpaths.dev → DNS lookup → 76.76.21.21
```

---

## How DNS Resolution Works


```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Recursive Resolver
    participant Root as Root Name Server
    participant TLD as TLD Server .dev
    participant Auth as Authoritative NS Cloudflare
    B->>R: resolve techpaths.dev?
    R->>Root: where is .dev?
    Root-->>R: ask TLD server
    R->>TLD: where is techpaths.dev?
    TLD-->>R: ask Cloudflare NS
    R->>Auth: where is techpaths.dev?
    Auth-->>R: 76.76.21.21 TTL 300s
    R-->>B: 76.76.21.21
    B->>B: cache for 300s
```


This entire chain takes **20-120ms** on first lookup. Subsequent lookups are served from cache.

---

## DNS Record Types

| Record | Purpose | Example |
|---|---|---|
| **A** | Domain → IPv4 | `techpaths.dev → 76.76.21.21` |
| **AAAA** | Domain → IPv6 | `techpaths.dev → 2606::...` |
| **CNAME** | Alias to another domain | `www → techpaths.dev` |
| **MX** | Mail server | `→ mail.google.com` |
| **TXT** | Verification, SPF, DKIM | `v=spf1 include:...` |
| **NS** | Authoritative name servers | `→ ns1.cloudflare.com` |

---

## TTL and Propagation


```mermaid
sequenceDiagram
    participant DNS as DNS Record
    participant R1 as Resolver 1
    participant R2 as Resolver 2
    Note over DNS: TTL = 300s
    DNS->>R1: record cached for 300s
    DNS->>R2: record cached for 300s
    Note over DNS: You update the record
    R1->>R1: still serving OLD record
    R2->>R2: still serving OLD record
    Note over R1,R2: After 300s both fetch new record
```


**Before a migration:** Lower TTL to 60s a day before, make the change, then raise it back.

---

## GeoDNS — Global Load Balancing


```mermaid
graph TD
    User1[User in India] --> DNS
    User2[User in US] --> DNS
    User3[User in EU] --> DNS
    DNS{GeoDNS} -->|India IP| Mumbai[Mumbai Server]
    DNS -->|US IP| Virginia[Virginia Server]
    DNS -->|EU IP| Frankfurt[Frankfurt Server]
    style DNS fill:#6366f1,color:#fff
    style Mumbai fill:#10b981,color:#fff
    style Virginia fill:#3b82f6,color:#fff
    style Frankfurt fill:#f59e0b,color:#fff
```


---

## Anycast Routing


```mermaid
graph LR
    India[User India] -->|nearest| PoP1[Mumbai PoP]
    UK[User UK] -->|nearest| PoP2[London PoP]
    US[User US] -->|nearest| PoP3[New York PoP]
    PoP1 & PoP2 & PoP3 -->|same IP 1.1.1.1| Anycast[Anycast Network]
    style Anycast fill:#6366f1,color:#fff
```


Multiple servers share the same IP. Network routes each user to the nearest one.

---

## DNS Failover


```mermaid
sequenceDiagram
    participant Monitor as Health Monitor
    participant DNS as DNS Provider
    participant Primary as Primary Server
    participant Failover as Failover Server
    Monitor->>Primary: health check
    Primary-->>Monitor: timeout
    Monitor->>Primary: retry 3x
    Primary-->>Monitor: timeout
    Monitor->>DNS: update A record to failover IP
    Note over Failover: Traffic now routes here
```


---

## Key Takeaway

- DNS resolution is a chain: Browser → Resolver → Root → TLD → Authoritative
- **TTL** controls cache duration — lower TTL = faster propagation
- **GeoDNS** routes users to nearest data center
- **Anycast** routes to nearest server sharing the same IP
- Use **Cloudflare** for DNS — fastest globally, free, DDoS protection included

---

📌 **Full visual guide & structured path:** [TechPaths — DNS — How Domain Name System Works](https://www.techpaths.dev/blog/dns-explained) · [Browse Learning Paths](https://www.techpaths.dev/learn)
