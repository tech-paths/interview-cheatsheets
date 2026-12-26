# What is Cloud Computing?

> Cloud computing is the foundation of modern software infrastructure. Learn what it is, why it exists, and how it changed the way we build software.
> **Topic:** Cloud & DevOps · **Read time:** 4 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/what-is-cloud-computing)**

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
    Cloud[Cloud Computing] --> OD[On-demand self-service
Provision without human interaction]
    Cloud --> BA[Broad network access
Access from anywhere]
    Cloud --> RP[Resource pooling
Shared infrastructure]
    Cloud --> RE[Rapid elasticity
Scale up and down instantly]
    Cloud --> MS[Measured service
Pay for what you use]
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

AWS launched in 2006 and has a 6-year head start. Most companies use AWS as their primary cloud.

---

## Key Benefits

**Cost efficiency** — No upfront capital expenditure. Pay for what you use. Shut down resources when not needed.

**Speed** — Provision a server in 60 seconds. Deploy globally in minutes.

**Global reach** — AWS has data centers in 33 regions worldwide. Serve users with low latency anywhere.

**Reliability** — Cloud providers offer 99.99%+ uptime SLAs backed by redundant infrastructure.

**Security** — Major providers invest billions in security. Often more secure than self-managed infrastructure.

---

## Real-World Example

**Netflix on AWS:**
- Streams to 260 million subscribers globally
- Uses AWS in multiple regions for redundancy
- Auto-scales during peak hours (Friday evenings)
- Pays only for what it uses — scales down at 3am
- Would cost billions to build equivalent infrastructure themselves

---

## Key Takeaway

- Cloud = renting computing resources on demand over the internet
- Three models: IaaS (raw infra), PaaS (platform), SaaS (software)
- Three deployments: public, private, hybrid
- AWS dominates with ~32% market share
- Key benefits: cost, speed, scale, global reach, reliability

---

📌 **Full visual guide & structured path:** [TechPaths — What is Cloud Computing?](https://www.techpaths.dev/blog/what-is-cloud-computing) · [Browse Learning Paths](https://www.techpaths.dev/learn)
