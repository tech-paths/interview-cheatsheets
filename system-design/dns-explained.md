# DNS — How Domain Name System Works

> DNS is the phonebook of the internet. Understanding how it works is essential for system design — from latency to failover to global load balancing.
> **Topic:** System Design · **Read time:** 6 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/dns-explained)**

## What is DNS?

The **Domain Name System (DNS)** translates human-readable domain names into machine-routable IP addresses before a browser can open a TCP or TLS connection (see [How the Internet Works](/blog/how-internet-works)).

```
techpaths.dev → DNS lookup → 76.76.21.21
```

DNS is one of the oldest and largest **distributed, eventually consistent databases** on Earth — designed to favor availability and low latency over instant global updates (classic **AP** behavior under the [CAP Theorem](/blog/cap-theorem)).

---

## How DNS Resolution Works

When you type a URL into a browser and hit Enter, the lookup cascades through a hierarchy of caches and servers:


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


**Where caching happens before a root lookup ever fires:**
1. **Browser DNS cache** (usually 60s–minutes)
2. **OS resolver cache** (`/etc/hosts` and local daemon)
3. **Router / ISP or public recursive resolver** (`1.1.1.1`, `8.8.8.8`)
4. **Root → TLD → Authoritative Name Servers** only on a cold miss

A completely cold lookup takes **20–120 ms**; a cached lookup completes in **under 1 ms**. For deeper caching trade-offs, see [Caching Strategies](/blog/caching-strategies).

---

## DNS Record Types

| Record | Purpose | Example | Interview Note |
|---|---|---|---|
| **A** | Domain → IPv4 address | `techpaths.dev → 76.76.21.21` | Most common web record |
| **AAAA** | Domain → IPv6 address | `techpaths.dev → 2606:4700::...` | Modern dual-stack traffic |
| **CNAME** | Alias one hostname to another | `www → techpaths.dev` | Cannot be placed directly on the apex/root domain in classic DNS |
| **ALIAS / ANAME** | Flattened apex alias | `techpaths.dev → lb.example.net` | Provider-level workaround for root CNAME limits |
| **MX** | Mail exchange servers | `→ mx.zoho.com` | Priority numbers control backup mail order |
| **TXT** | Arbitrary verification & email security | `v=spf1 include:...` | Powers SPF, DKIM, DMARC, and domain ownership proofs |
| **NS** | Authoritative name servers | `→ ns1.cloudflare.com` | Delegates zone control to your DNS provider |
| **CAA** | Allowed TLS certificate issuers | `0 issue "letsencrypt.org"` | Prevents unauthorized certificate issuance |

---

## TTL and Propagation

DNS "propagation" isn't servers pushing updates around the globe — it is simply **old cached records expiring** based on their **Time To Live (TTL)**.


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


**Zero-downtime migration playbook:**
1. **24 hours before cutover:** Lower TTL from `3600s` (or `86400s`) down to `60s`.
2. **During cutover:** Switch the A/CNAME record — almost all clients flip within ~1–2 minutes.
3. **After stability:** Raise TTL back to `300s–3600s` to lower DNS query cost and improve cache hit rates ([Latency vs Throughput](/blog/latency-vs-throughput)).

*(Gotcha: some corporate ISPs and older JVMs ignore very short TTLs and cache records longer anyway — keep old servers alive during migrations.)*

---

## GeoDNS — Global Load Balancing

GeoDNS inspects the client/resolver IP geolocation and returns a different IP address depending on region, reducing cross-ocean latency dramatically:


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


**Pair GeoDNS with a [CDN](/blog/cdn-explained)** for static/edge assets and regional [load balancers](/blog/load-balancing) for dynamic APIs. Keep in mind that users on VPNs or distant recursive resolvers may occasionally map to a suboptimal region unless **EDNS Client Subnet (ECS)** is enabled.

---

## Anycast Routing

Instead of returning different IPs per region, **Anycast** announces the **same IP address** from dozens of global Points of Presence (PoPs) via BGP. Internet routers automatically forward packets to the topologically closest healthy PoP.


```mermaid
graph LR
    India[User India] -->|nearest| PoP1[Mumbai PoP]
    UK[User UK] -->|nearest| PoP2[London PoP]
    US[User US] -->|nearest| PoP3[New York PoP]
    PoP1 & PoP2 & PoP3 -->|same IP 1.1.1.1| Anycast[Anycast Network]
    style Anycast fill:#6366f1,color:#fff
```


Anycast powers `1.1.1.1`, `8.8.8.8`, and major CDNs — giving automatic DDoS absorption and instant failover when a PoP goes offline, with **zero TTL wait**.

---

## DNS Failover & Why DNS Alone Isn't Enough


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


In interviews, call out both sides:
- **Good:** DNS failover is cheap and effective for **regional disasters** (whole data center down).
- **Limitation:** Because resolvers cache IPs until TTL expires, DNS failover is **too slow** (seconds to minutes) for single-server crashes. Pair it with an L4/L7 [load balancer](/blog/load-balancing) for fast intra-region failover ([Availability and Reliability](/blog/availability-and-reliability)).

---

## Common DNS Security & Debugging Basics

- **DNSSEC:** Cryptographically signs DNS records to prevent spoofing and cache poisoning.
- **DoH / DoT (DNS over HTTPS / TLS):** Encrypts queries between clients and resolvers so intermediaries cannot snoop or tamper with lookups.
- **Quick debugging commands:**
  ```bash
  dig techpaths.dev A +short          # verify resolved IP
  dig techpaths.dev TXT +short        # verify SPF / domain verification records
  dig +trace techpaths.dev            # inspect the full Root -> TLD -> Auth chain
  ```
- **What happens if DNS goes down?** Even with 100 healthy app servers running, your entire product appears completely unreachable — one of the most famous real-world outage causes (always use managed multi-PoP DNS).

## Key Takeaway

- DNS resolves names hierarchically: **Browser → Resolver → Root → TLD → Authoritative NS**.
- **TTL** controls cache staleness — lower it before migrations, never after.
- Use **GeoDNS** or **Anycast** for global routing, **CDN** for edge caching, and **load balancers** (not DNS alone) for sub-second server failover.
- Know the essential record types (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `CAA`) and how `dig` verifies them.

Next up: [CDN Explained](/blog/cdn-explained), [Load Balancing](/blog/load-balancing), and [Scalability: Vertical vs Horizontal Scaling](/blog/scalability-vertical-vs-horizontal).

---

📌 **Full visual guide & structured path:** [TechPaths — DNS — How Domain Name System Works](https://www.techpaths.dev/blog/dns-explained) · [Browse Learning Paths](https://www.techpaths.dev/learn)
