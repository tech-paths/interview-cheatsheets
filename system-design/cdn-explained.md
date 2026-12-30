# CDN — How Content Delivery Networks Work

> CDNs are one of the most impactful performance optimizations you can make. Learn how they work, what they cache, and when to use them.
> **Topic:** System Design · **Read time:** 7 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/cdn-explained)**

## The Problem CDNs Solve

Without a CDN, every user — regardless of location — fetches content from your origin server.

```
User in Mumbai → request → Server in Virginia (150ms round trip)
User in London → request → Server in Virginia (80ms round trip)
User in Tokyo  → request → Server in Virginia (170ms round trip)
```

Physics limits how fast data can travel. A request from Mumbai to Virginia takes ~150ms just for the network round trip — before any processing.

A CDN solves this by caching content at **edge nodes** distributed globally.

```
User in Mumbai → CDN edge in Mumbai (2ms round trip)
User in London → CDN edge in London (5ms round trip)
User in Tokyo  → CDN edge in Tokyo  (3ms round trip)
```

---

## How a CDN Works

### Edge Nodes (Points of Presence)

CDN providers operate hundreds of servers (edge nodes / PoPs) distributed globally. When a user requests content:

1. DNS resolves to the nearest edge node (via Anycast or GeoDNS)
2. Edge node checks its cache
3. **Cache hit** → serve directly from edge (fast)
4. **Cache miss** → fetch from origin server, cache it, serve to user

```
First request (cache miss):
User → Edge Node → Origin Server → Edge Node caches → User
                                    (150ms)

Subsequent requests (cache hit):
User → Edge Node → User
        (2ms)
```

### Cache TTL

The CDN respects cache headers from your origin:

```
Cache-Control: public, max-age=86400  // cache for 24 hours
Cache-Control: no-cache               // don't cache
Cache-Control: s-maxage=3600          // CDN caches for 1 hour, browser for default
```

---

## What CDNs Cache

### Static Assets (always cache)
- Images, videos, fonts
- CSS, JavaScript bundles
- HTML files (for static sites)
- PDF, ZIP downloads

### Dynamic Content (sometimes cache)
- API responses (with appropriate TTL)
- Personalized pages (be careful — don't cache user-specific content)
- HTML pages with short TTL

### What NOT to cache
- Authenticated API responses with user-specific data
- Real-time data (stock prices, live scores)
- POST/PUT/DELETE requests (CDNs only cache GET by default)

---

## CDN Benefits Beyond Speed

### Reduced Origin Load
If 90% of requests are served from edge cache, your origin server handles only 10% of traffic. This dramatically reduces infrastructure costs and protects against traffic spikes.

### DDoS Protection
CDN edge nodes absorb attack traffic before it reaches your origin. Cloudflare, for example, has 100+ Tbps of network capacity — far more than any attacker can generate.

### SSL Termination
CDNs handle SSL/TLS at the edge. Your origin can receive plain HTTP internally, reducing CPU overhead.

### Compression
CDNs automatically compress responses with gzip/Brotli, reducing transfer size by 60-80%.

---

## Cache Invalidation

When you deploy new assets, you need to invalidate the CDN cache.

### Option 1: Cache Busting (best)
Include a hash in the filename. When the file changes, the filename changes — no invalidation needed.

```
app.abc123.js  → new deploy → app.def456.js
```

Webpack, Vite, and Next.js do this automatically.

### Option 2: Versioned URLs
```
/static/v2/app.js  → new deploy → /static/v3/app.js
```

### Option 3: Manual Purge
Most CDNs provide an API to purge specific URLs or paths.

```bash
curl -X DELETE "https://api.cloudflare.com/client/v4/zones/{zone_id}/purge_cache" \
  -d '{"files": ["https://example.com/app.js"]}'
```

---

## CDN for APIs

CDNs can cache API responses too, but requires care:

```
Cache-Control: public, s-maxage=60  // CDN caches for 60 seconds
Vary: Accept-Encoding               // separate cache per encoding
```

**Good candidates:** Product listings, public blog posts, search results
**Bad candidates:** User-specific data, real-time data, write operations

---

## Popular CDN Providers

| Provider | Best for | Notes |
|---|---|---|
| **Cloudflare** | General purpose, DDoS protection | Free tier, excellent performance |
| **AWS CloudFront** | AWS-native apps | Deep AWS integration |
| **Fastly** | Programmable CDN | Real-time purging, edge compute |
| **Vercel Edge Network** | Next.js apps | Built-in, zero config |
| **Bunny CDN** | Cost-sensitive | Cheapest per GB |

For most projects: **Cloudflare** (free tier is excellent) or **Vercel** (if already on Vercel).

---

## CDN + Next.js

Next.js on Vercel automatically uses the Vercel Edge Network:
- Static assets served from edge
- SSG pages cached at edge
- ISR (Incremental Static Regeneration) revalidates at edge

For images, Next.js `<Image>` component automatically optimizes and caches via CDN.

---

## Push vs Pull CDNs (And Origin Shielding)

CDNs fetch content in one of two ways:

| Strategy | How It Works | Best For | Trade-Off |
|---|---|---|---|
| **Pull CDN** (default) | First user request triggers origin fetch; edge caches the response | Websites, APIs, assets with unpredictable traffic | First visitor in each region sees a cache miss |
| **Push CDN** | You upload files directly to CDN storage ahead of time | Large static releases, installers, video libraries | You manage uploads, storage, and cleanup manually |

At high scale, hundreds of edge nodes expiring the same popular key simultaneously can trigger a **thundering herd** against your origin. Two defenses keep your origin safe:

- **Origin Shield:** Add one intermediate regional cache layer between edge PoPs and your origin so 50 edge misses collapse into **1 origin fetch**.
- **Stale-While-Revalidate (`stale-while-revalidate=60`):** Serve slightly stale cached content instantly while the edge refreshes in the background — keeping p99 [latency](/blog/latency-vs-throughput) flat during deploys and TTL expirations.

---

## Security & Reliability Risks to Watch

1. **Web cache deception / accidental PII caching:** Never emit `Cache-Control: public` on responses that contain user emails, session tokens, or private dashboards. Always mark authenticated routes `private, no-store` and audit `Set-Cookie` headers carefully.
2. **Cache key pollution (`Vary` mistakes):** Forgetting `Vary: Accept-Encoding` or caching query strings inconsistently can serve compressed bytes to legacy clients or leak wrong localization. Strip unnecessary tracking query params (`utm_*`) from cache keys to maximize **cache hit ratio**.
3. **Cold cache after global purge:** Purging `/*` across an entire domain shifts 100% of traffic back to your origin instantly — potentially causing an outage. Prefer versioned/hashed URLs and **targeted surrogate-key purges**.
4. **Origin IP exposure:** If attackers discover your origin server's direct IP, they can bypass CDN DDoS protection completely. Restrict origin firewall rules to accept traffic only from your CDN's IP ranges (or use Cloudflare Tunnel / mTLS).

---

## How CDNs Fit Into a Full Request Lifecycle

When a user types `https://example.com`, the CDN works alongside several other core layers:

1. **[DNS](/blog/dns-explained)** resolves the domain via Anycast/GeoDNS to the closest CDN edge PoP (see [How the Internet Works](/blog/how-internet-works)).
2. **CDN Edge** terminates TLS, checks firewall/WAF rules, and returns cached static assets in single-digit milliseconds.
3. **Cache misses** forward to a **[Load Balancer](/blog/load-balancing)** in front of your origin servers, which often check an in-memory cache like Redis before hitting the database.

---

## Key Takeaway

- CDNs cache content at edge PoPs near users — turning 150ms cross-ocean round trips into single-digit milliseconds.
- Always cache immutable hashed assets with long TTLs (`public, max-age=31536000, immutable`), and never cache authenticated PII (`private, no-store`).
- Protect origins from thundering herds using **Origin Shield** and **`stale-while-revalidate`**.
- Beyond speed, CDNs cut egress/origin bills, terminate TLS, compress payloads, and absorb DDoS floods.

**Continue learning:** Connect the dots across [DNS Explained](/blog/dns-explained), [Caching Strategies](/blog/caching-strategies), [Load Balancing](/blog/load-balancing), [Latency vs Throughput](/blog/latency-vs-throughput), [Availability & Reliability](/blog/availability-and-reliability), and [Introduction to System Design](/blog/introduction-to-system-design).

---

📌 **Full visual guide & structured path:** [TechPaths — CDN — How Content Delivery Networks Work](https://www.techpaths.dev/blog/cdn-explained) · [Browse Learning Paths](https://www.techpaths.dev/learn)
