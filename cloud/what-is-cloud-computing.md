# What is Cloud Computing? — Models, Regions & Architecture

> Cloud computing is the foundation of modern software infrastructure. Learn what it is, why it exists, and how it changed the way we build software.
> **Topic:** Cloud & DevOps · **Read time:** 6 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/what-is-cloud-computing)**

## The Simple Definition

Cloud computing means using **someone else's computers** over the internet instead of owning and managing your own hardware.

Before the cloud, if you wanted to run a website you had to:
1. Buy physical servers
2. Rent space in a data center
3. Set up networking, power, cooling
4. Hire people to maintain it
5. Overprovision for peak traffic (waste money most of the time)

With the cloud, you rent computing resources on demand and pay only for what you use.

---

## Why Cloud Computing Exists


```mermaid
graph LR
    subgraph Before[Before Cloud - 2000s]
        B1[Buy servers upfront]
        B2[Months to provision]
        B3[Pay for idle capacity]
        B4[Fixed infrastructure]
    end
    subgraph After[After Cloud - Today]
        A1[Rent on demand]
        A2[Minutes to provision]
        A3[Pay per use]
        A4[Scale instantly]
    end
    style Before fill:#fee2e2
    style After fill:#d1fae5
```


Amazon built massive data center infrastructure for their own e-commerce business. In 2006 they realized they could rent out the spare capacity. AWS was born — and it changed everything.

---

## The Five Characteristics of Cloud Computing


```mermaid
graph TD
    Cloud[Cloud Computing] --> OD[On-demand self-service — Provision without human interaction]
    Cloud --> BA[Broad network access — Access from anywhere]
    Cloud --> RP[Resource pooling — Shared infrastructure]
    Cloud --> RE[Rapid elasticity — Scale up and down instantly]
    Cloud --> MS[Measured service — Pay for what you use]
    style Cloud fill:#6366f1,color:#fff
    style OD fill:#3b82f6,color:#fff
    style BA fill:#3b82f6,color:#fff
    style RP fill:#10b981,color:#fff
    style RE fill:#10b981,color:#fff
    style MS fill:#f59e0b,color:#fff
```


---

## The Three Service Models

### IaaS — Infrastructure as a Service
You get raw compute, storage, and networking. You manage everything above the hardware.

```
You manage: OS, runtime, middleware, apps, data
Provider manages: servers, storage, networking, virtualization
Examples: AWS EC2, Google Compute Engine, Azure VMs
```

### PaaS — Platform as a Service
You get a platform to deploy your application. No server management.

```
You manage: apps, data
Provider manages: everything else including OS and runtime
Examples: Heroku, AWS Elastic Beanstalk, Google App Engine, Vercel
```

### SaaS — Software as a Service
You use the software. You manage nothing.

```
You manage: your data and settings
Provider manages: everything
Examples: Gmail, Slack, Salesforce, GitHub
```

---

## The Three Deployment Models


```mermaid
graph LR
    subgraph Public[Public Cloud]
        P1[AWS Azure GCP]
        P2[Shared infrastructure]
        P3[Pay per use]
    end
    subgraph Private[Private Cloud]
        PR1[Your own data center]
        PR2[Dedicated hardware]
        PR3[Full control]
    end
    subgraph Hybrid[Hybrid Cloud]
        H1[Mix of both]
        H2[Sensitive data on-prem]
        H3[Burst to public cloud]
    end
    style Public fill:#d1fae5
    style Private fill:#dbeafe
    style Hybrid fill:#fef9c3
```


| Model | Cost | Control | Use case |
|---|---|---|---|
| Public | Pay per use | Low | Startups, variable workloads |
| Private | High upfront | Full | Banks, healthcare, compliance |
| Hybrid | Mixed | Mixed | Enterprise with legacy systems |

---

## The Major Cloud Providers

| Provider | Market share | Strengths |
|---|---|---|
| **AWS** | ~32% | Broadest services, most mature |
| **Azure** | ~23% | Enterprise, Microsoft integration |
| **GCP** | ~12% | AI/ML, data analytics, Kubernetes |
| **Others** | ~33% | Cloudflare, DigitalOcean, Vercel |

AWS launched in 2006 and has a 6-year head start. Most companies use AWS as their primary cloud — get a hands-on map in [AWS Core Services Explained](/blog/aws-core-services), or compare all three service layers in [IaaS vs PaaS vs SaaS](/blog/iaas-paas-saas).

---

## Regions, Availability Zones & Edge Locations

Every major cloud splits its physical footprint into three layers so you can balance **latency**, **cost**, and **fault tolerance**:

- **Region** (e.g. `ap-southeast-2` Sydney, `us-east-1` Virginia): An isolated geographic area. Choose a region close to your users (and your database!) to avoid cross-continent round trips.
- **Availability Zone (AZ):** One or more separate data centers inside a region with independent power and cooling. Deploying across **2+ AZs** survives an entire building outage.
- **Edge Location (PoP):** Hundreds of smaller caching nodes worldwide that power [CDNs](/blog/cdn-explained) and DNS, terminating TLS close to end users.

---

## The Shared Responsibility Model

"The cloud is secure" does **not** mean your app is automatically secure. Security splits cleanly into two halves:

| Layer | Public Cloud Provider | You (Customer) |
|---|---|---|
| Physical data centers, power, hardware | ✅ Managed | — |
| Hypervisor, host OS, core network | ✅ Managed | — |
| IAM permissions, least-privilege roles | — | ✅ Your job |
| Public buckets, firewall rules, open ports | — | ✅ Your job |
| Application code, secrets, encryption keys | — | ✅ Your job |

Most cloud breaches happen in the bottom three rows — like leaving an S3 bucket public or committing API keys into GitHub.

---

## Common Cloud Cost Traps (FinOps Basics)

The cloud makes scaling effortless — which also makes **accidental bills** effortless:

1. **Idle overprovisioned servers:** Paying 24/7 for a `c6i.4xlarge` running at 8% CPU. *Fix:* Right-size instances and auto-scale down at night.
2. **Data egress fees:** Moving terabytes *out* to the internet or across AZs costs dramatically more than ingress. *Fix:* Keep compute and databases in the same region/AZ and cache static assets behind a [CDN](/blog/cdn-explained).
3. **Orphaned storage & NAT gateways:** Unattached EBS volumes, old snapshots, and forgotten NAT gateways quietly charge hundreds per month. *Fix:* Set billing alerts at 50%, 80%, and 100% of budget on day one.

---

## Key Benefits

**Cost efficiency** — No upfront capital expenditure. Pay for what you use. Shut down resources when not needed.

**Speed** — Provision a server in 60 seconds. Deploy globally in minutes with [CI/CD Pipelines](/blog/cicd-pipelines) *(TechPaths Pro)*.

**Global reach** — AWS operates over 30 regions worldwide. Serve users with low latency anywhere once you understand [How the Internet Works](/blog/how-internet-works).

**Reliability** — Cloud providers offer 99.99%+ uptime SLAs backed by redundant infrastructure.

**Security** — Major providers invest billions in physical and infrastructure security. Often far stronger than self-managed data centers.

---

## Real-World Example

**Netflix on AWS:**
- Streams to 260 million subscribers globally
- Uses AWS in multiple regions for redundancy
- Auto-scales during peak hours (Friday evenings)
- Pays only for what it uses — scales down at 3am
- Pairs modern containers ([Docker Explained](/blog/docker-explained), [Kubernetes Explained](/blog/kubernetes-explained)) with smart orchestration — see [Docker vs Virtual Machines](/blog/docker-vs-vms) *(TechPaths Pro)* for why teams pick containers over VMs

---

## Key Takeaway

- Cloud = renting computing resources on demand over the internet
- Three models: [IaaS, PaaS, and SaaS](/blog/iaas-paas-saas); three deployments: public, private, hybrid
- Always know **Regions vs AZs vs Edge**, the **Shared Responsibility Model**, and **egress/idle cost traps**
- Use cloud-native containers ([Docker](/blog/docker-explained) & [Kubernetes](/blog/kubernetes-explained)) to scale smoothly without vendor lock-in nightmares

---

📌 **Full visual guide & structured path:** [TechPaths — What is Cloud Computing? — Models, Regions & Architecture](https://www.techpaths.dev/blog/what-is-cloud-computing) · [Browse Learning Paths](https://www.techpaths.dev/learn)
