# How the Internet Works — HTTP, TCP/IP

> Every web request travels through multiple layers of protocols. Understanding this makes you a better developer and helps you debug network issues.
> **Topic:** Cloud & DevOps · **Read time:** 7 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/how-internet-works)**

## What Happens When You Type a URL

When you type `https://techpaths.dev` and press Enter, a lot happens in under 200ms:


```mermaid
sequenceDiagram
    participant B as Browser
    participant DNS as DNS Resolver
    participant S as Server
    B->>DNS: What is the IP for techpaths.dev?
    DNS-->>B: 76.76.21.21
    B->>S: TCP handshake - SYN
    S-->>B: TCP handshake - SYN-ACK
    B->>S: TCP handshake - ACK
    B->>S: TLS handshake - negotiate encryption
    S-->>B: TLS handshake - certificate
    B->>S: HTTP GET /
    S-->>B: HTTP 200 OK - HTML
    B->>B: Parse HTML - request CSS JS images
    B->>B: Render page
```


---

## The Network Layers

The internet is built on layers. Each layer has a specific job and talks to the layers above and below it.


```mermaid
graph TD
    App[Application Layer - HTTP HTTPS DNS FTP] --> Trans[Transport Layer - TCP UDP]
    Trans --> Net[Network Layer - IP]
    Net --> Link[Data Link Layer - Ethernet WiFi]
    Link --> Phys[Physical Layer - Cables Fiber Radio]
    style App fill:#6366f1,color:#fff
    style Trans fill:#3b82f6,color:#fff
    style Net fill:#10b981,color:#fff
    style Link fill:#f59e0b,color:#fff
    style Phys fill:#9ca3af,color:#fff
```


As a developer, you mostly work with the top two layers — Application and Transport.

---

## IP — Internet Protocol

Every device on the internet has an **IP address** — a unique identifier.

```
IPv4: 192.168.1.1    (32-bit, ~4 billion addresses)
IPv6: 2001:db8::1    (128-bit, virtually unlimited)
```

IP handles **routing** — getting packets from source to destination across multiple networks. Each router along the path forwards the packet closer to the destination.

---

## TCP — Transmission Control Protocol

TCP provides **reliable, ordered delivery** of data.

### The Three-Way Handshake

```
Client → Server: SYN (I want to connect)
Server → Client: SYN-ACK (OK, I'm ready)
Client → Server: ACK (Great, let's go)
```

### Why TCP is Reliable

- **Acknowledgments** — receiver confirms every packet received
- **Retransmission** — sender resends lost packets
- **Ordering** — packets arrive in the right order
- **Flow control** — don't overwhelm the receiver

### TCP vs UDP

| | TCP | UDP |
|---|---|---|
| Reliability | Guaranteed delivery | Best effort |
| Order | Ordered | Unordered |
| Speed | Slower (overhead) | Faster |
| Use case | HTTP, email, file transfer | Video streaming, gaming, DNS |

UDP is used when speed matters more than reliability — a dropped video frame is better than waiting for retransmission.

---

## HTTP — HyperText Transfer Protocol

HTTP is the language browsers and servers use to communicate. It runs on top of TCP.

### Request Structure

```http
GET /blog/cap-theorem HTTP/1.1
Host: techpaths.dev
Accept: text/html
Cookie: session=abc123
User-Agent: Mozilla/5.0
```

### Response Structure

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 12345
Cache-Control: max-age=3600

<!DOCTYPE html>
<html>...
```

### HTTP Methods

| Method | Purpose | Body |
|---|---|---|
| GET | Retrieve data | No |
| POST | Create data | Yes |
| PUT | Replace data | Yes |
| PATCH | Update data | Yes |
| DELETE | Delete data | No |

### HTTP Status Codes

| Range | Meaning | Examples |
|---|---|---|
| 2xx | Success | 200 OK, 201 Created |
| 3xx | Redirect | 301 Moved, 304 Not Modified |
| 4xx | Client error | 400 Bad Request, 401 Unauthorized, 404 Not Found |
| 5xx | Server error | 500 Internal Error, 503 Service Unavailable |

---

## HTTPS — HTTP + TLS

HTTPS adds **encryption** via TLS (Transport Layer Security).


```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello - supported TLS versions and ciphers
    S-->>C: ServerHello - chosen cipher
    S-->>C: Certificate - public key
    C->>C: Verify certificate with CA
    C->>S: Pre-master secret encrypted with server public key
    C->>S: Finished - encrypted with session key
    S-->>C: Finished - encrypted with session key
    Note over C,S: All further communication encrypted
```


Why HTTPS matters:
- **Confidentiality** — nobody can read your data in transit
- **Integrity** — data can't be tampered with
- **Authentication** — you're talking to the real server, not an imposter

---

## HTTP/1.1 vs HTTP/2 vs HTTP/3


```mermaid
graph LR
    subgraph H1[HTTP 1.1 - 1997]
        One[One request per connection]
        Block[Head-of-line blocking]
    end
    subgraph H2[HTTP 2 - 2015]
        Multi[Multiplexing - many requests one connection]
        Push[Server push]
        Compress[Header compression]
    end
    subgraph H3[HTTP 3 - 2022]
        QUIC[Built on QUIC not TCP]
        Faster[Faster connection setup]
        NoBLock[No head-of-line blocking]
    end
    style H1 fill:#fee2e2
    style H2 fill:#fef9c3
    style H3 fill:#d1fae5
```


HTTP/2 is now standard. HTTP/3 is being adopted — Cloudflare and Google support it.

---

## DNS — Domain Name System

DNS translates domain names to IP addresses. We covered this in depth in the [DNS article](/blog/dns-explained) — the key points:

- Browser checks cache → OS cache → Recursive resolver → Root → TLD → Authoritative
- TTL controls how long results are cached
- GeoDNS routes users to nearest server

---

## Latency by Network Hop

| Hop | Typical latency |
|---|---|
| Same machine | ~0.1ms |
| Same data center | ~0.5ms |
| Same city | ~1-5ms |
| Same country | ~10-30ms |
| Cross-continent | ~100-200ms |

This is why CDNs exist — serve content from the nearest edge node to minimize hops.

---

## Connection Reuse: Keep-Alive & TLS Resumption

Opening a brand-new TCP + TLS connection for every single image or API request wastes 2–3 extra round trips before sending a single byte of data. Modern web stacks cut this dramatically with:

- **HTTP Keep-Alive / HTTP/2 multiplexing:** Reuses one persistent TCP connection across dozens of requests — avoiding repeated slow-start ramp-up.
- **TLS 1.3 (1-RTT & 0-RTT resumption):** Cuts the encryption handshake from 2 round trips down to 1 (or 0 for returning clients).
- **Edge termination via [CDN](/blog/cdn-explained):** Ends TCP/TLS close to the user (e.g., 5 ms away instead of 150 ms away), keeping the slow cross-ocean hop on warm, pooled connections.

---

## Debugging Slow or Failing Web Requests (Checklist)

When a production endpoint feels slow or returns errors, trace the stack top-down in Chrome DevTools (`Network` → `Timing`) or `curl -w`:

| Symptom / Status | Likely Layer | First Thing to Check |
|---|---|---|
| High **DNS Lookup** time | [DNS](/blog/dns-explained) | Low TTL, slow recursive resolver, or misconfigured CNAME chain |
| High **Initial Connection / SSL** | TCP / TLS | Missing keep-alive, server far from user (add a [CDN](/blog/cdn-explained)), expired/incomplete cert chain |
| High **TTFB (Waiting)** | Server / DB | Slow database query, missing cache, or CPU saturation at origin |
| **`502 Bad Gateway`** | Reverse proxy / LB | Upstream app crashed or refused connection on port |
| **`504 Gateway Timeout`** | Origin / Downstream | Upstream hung past the [load balancer](/blog/load-balancing) timeout |
| **`429 Too Many Requests`** | Edge / App | Client hit [rate limiting](/blog/rate-limiting) quotas |
| **CORS error in browser** | HTTP headers | Server omitted `Access-Control-Allow-Origin` (not a TCP/DNS outage!) |

---

## Key Takeaway

- Every fresh HTTPS request: [DNS](/blog/dns-explained) lookup → TCP 3-way handshake → TLS handshake → HTTP request → response.
- **IP** routes packets; **TCP** guarantees ordered reliability (while **UDP** favors speed for video/gaming/DNS).
- **HTTP/2 & HTTP/3** eliminate head-of-line blocking and reuse connections to slash [latency](/blog/latency-vs-throughput).
- Always run **HTTPS (TLS 1.3)** and check the **Timing** waterfall (`DNS` vs `SSL` vs `TTFB`) before blaming your code for a slow page.

**Continue learning:** Deepen each layer with [DNS Explained](/blog/dns-explained), [CDN Explained](/blog/cdn-explained), [Load Balancing](/blog/load-balancing), [Latency vs Throughput](/blog/latency-vs-throughput), [Rate Limiting](/blog/rate-limiting), and [Availability & Reliability](/blog/availability-and-reliability).

---

📌 **Full visual guide & structured path:** [TechPaths — How the Internet Works — HTTP, TCP/IP](https://www.techpaths.dev/blog/how-internet-works) · [Browse Learning Paths](https://www.techpaths.dev/learn)
