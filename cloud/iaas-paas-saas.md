# IaaS vs PaaS vs SaaS Explained

> IaaS, PaaS, and SaaS are the three layers of cloud services. Understanding the difference helps you choose the right tool and have better architecture conversations.
> **Topic:** Cloud & DevOps · **Read time:** 6 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/iaas-paas-saas)**

## The Pizza Analogy

The easiest way to understand the three models is the pizza analogy:


```mermaid
graph TD
    subgraph OnPrem[On-Premises - Make at home]
        OP1[You buy ingredients]
        OP2[You make the dough]
        OP3[You cook it]
        OP4[You serve it]
    end
    subgraph IaaS[IaaS - Pizza kit delivered]
        I1[Ingredients delivered]
        I2[You make the dough]
        I3[You cook it]
        I4[You serve it]
    end
    subgraph PaaS[PaaS - Delivered uncooked]
        P1[Pizza delivered raw]
        P2[You just cook it]
        P3[You serve it]
    end
    subgraph SaaS[SaaS - Restaurant]
        S1[Everything done]
        S2[You just eat]
    end
    style OnPrem fill:#fee2e2
    style IaaS fill:#fef9c3
    style PaaS fill:#dbeafe
    style SaaS fill:#d1fae5
```


---

## The Responsibility Stack


```mermaid
graph TD
    subgraph Stack[What you manage vs provider]
        App[Application code]
        Data[Data]
        Runtime[Runtime - Node Python Java]
        MW[Middleware]
        OS[Operating System]
        Virt[Virtualization]
        Servers[Physical Servers]
        Storage[Storage]
        Network[Networking]
    end
    style App fill:#10b981,color:#fff
    style Data fill:#10b981,color:#fff
    style Runtime fill:#3b82f6,color:#fff
    style MW fill:#3b82f6,color:#fff
    style OS fill:#6366f1,color:#fff
    style Virt fill:#9ca3af,color:#fff
    style Servers fill:#9ca3af,color:#fff
    style Storage fill:#9ca3af,color:#fff
    style Network fill:#9ca3af,color:#fff
```


| Layer | On-Premises | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Application | You | You | You | Provider |
| Data | You | You | You | Provider |
| Runtime | You | You | Provider | Provider |
| OS | You | You | Provider | Provider |
| Virtualization | You | Provider | Provider | Provider |
| Servers | You | Provider | Provider | Provider |
| Storage | You | Provider | Provider | Provider |
| Networking | You | Provider | Provider | Provider |

---

## IaaS — Infrastructure as a Service

You get virtual machines, storage, and networking. You install and manage everything on top.

**You control:** OS, runtime, middleware, apps, data
**Provider controls:** Physical hardware, virtualization, networking

```bash
# IaaS example — AWS EC2
# You provision a VM and do everything yourself
ssh ec2-user@your-server.amazonaws.com
sudo apt install nodejs
git clone your-app
npm install && npm start
# You manage: updates, security patches, scaling, monitoring
```

**Best for:**
- Full control over the environment
- Custom OS configurations
- Legacy applications that need specific setups
- When you have DevOps expertise

**Examples:** AWS EC2, Google Compute Engine, Azure VMs, DigitalOcean Droplets

---

## PaaS — Platform as a Service

You deploy your code. The platform handles everything else — runtime, scaling, patching.

**You control:** Application code and data
**Provider controls:** Everything else

```bash
# PaaS example — Vercel
# You just push code, platform handles the rest
git push origin main
# Vercel automatically: builds, deploys, scales, manages SSL, CDN
```

**Best for:**
- Developers who want to focus on code, not infrastructure
- Rapid prototyping and deployment
- Standard web applications
- Small teams without dedicated DevOps

**Examples:** Vercel, Heroku, AWS Elastic Beanstalk, Google App Engine, Railway, Render

---

## SaaS — Software as a Service

You use the software via a browser or API. You manage nothing.

**You control:** Your data and configuration
**Provider controls:** Everything

```
# SaaS example — using GitHub
# You just use it — no servers, no maintenance
git push origin main
# GitHub handles: servers, storage, backups, security, uptime
```

**Best for:**
- Business tools (email, CRM, project management)
- When the software is not your core business
- Non-technical users
- Standardized workflows

**Examples:** Gmail, Slack, GitHub, Salesforce, Notion, Figma, Stripe

---

## Choosing the Right Model


```mermaid
flowchart TD
    Q1{Do you need full OS control?} -->|Yes| IaaS[IaaS - EC2 GCE]
    Q1 -->|No| Q2{Do you have DevOps expertise?}
    Q2 -->|No| PaaS[PaaS - Vercel Heroku Railway]
    Q2 -->|Yes| Q3{Custom infrastructure needs?}
    Q3 -->|Yes| IaaS2[IaaS - EC2 GCE]
    Q3 -->|No| PaaS2[PaaS - Elastic Beanstalk]
    style IaaS fill:#f59e0b,color:#fff
    style IaaS2 fill:#f59e0b,color:#fff
    style PaaS fill:#10b981,color:#fff
    style PaaS2 fill:#10b981,color:#fff
```


---

## Cost Comparison

| Model | Upfront cost | Operational cost | Expertise needed |
|---|---|---|---|
| On-premises | Very high | High (staff, maintenance) | High |
| IaaS | None | Medium (you manage VMs) | Medium-High |
| PaaS | None | Low-Medium | Low-Medium |
| SaaS | None | Low (subscription) | Low |

---

## Real-World Stack Example

A typical startup uses all three:

```
SaaS:  GitHub (code), Slack (comms), Notion (docs), Stripe (payments)
PaaS:  Vercel (frontend), Railway (backend API)
IaaS:  AWS S3 (file storage), AWS RDS (database)
```

You don't have to pick one — use the right model for each component.

---

## Hidden Models: CaaS, Serverless (FaaS) & BaaS

Modern cloud stacks sit between IaaS and PaaS with three specialized layers you'll hear in architecture reviews:

| Model | Full Name | Examples | What It Abstracts |
|---|---|---|---|
| **CaaS** | Containers as a Service | AWS ECS/Fargate, Google Cloud Run | Runs your [Docker](/blog/docker-explained) containers without managing VM patching or [Kubernetes](/blog/kubernetes-explained) control planes |
| **FaaS / Serverless** | Functions as a Service | AWS Lambda, Cloudflare Workers | Event-driven code execution; scales to zero, billed per millisecond |
| **BaaS** | Backend as a Service | Supabase, Firebase, Auth0 | Ready-made Postgres/NoSQL DBs, auth, file storage, and real-time APIs |

---

## Common Trade-Offs & Migration Traps

1. **Vendor lock-in vs velocity:** PaaS and BaaS cut launch time from weeks to hours, but proprietary queues, edge bindings, or auth APIs raise migration costs later. Keep core business logic framework-agnostic and containerize when portability matters.
2. **The PaaS scaling cliff:** PaaS feels cheapest at launch — then egress fees, per-seat pricing, or dedicated instance markups spike at high traffic. Many teams migrate heavy compute or bandwidth workloads from PaaS onto IaaS/CaaS once monthly spend exceeds a few thousand dollars (while keeping static frontends on edge PaaS).
3. **Underestimating IaaS "hidden tax":** Raw EC2 VMs look cheap on the pricing page, until you factor in OS patching, load balancers, log shipping, backups, on-call rotations, and security audits — often costing more in engineering salaries than the PaaS bill it replaced.
4. **Compliance & data residency:** Regulated industries (HIPAA, PCI-DSS, SOC 2) require strict verification of the **Shared Responsibility Model** — even on SaaS, *you* still own user permissions, MFA, and data retention policies. See [What is Cloud Computing?](/blog/what-is-cloud-computing).

---

## Key Takeaway

- **IaaS** — raw VMs, storage, and networking; you manage OS and above for maximum control.
- **PaaS** — deploy code, platform handles runtime, TLS, and scaling; fastest path to ship.
- **SaaS** — consume finished software via browser/API; reserve for non-differentiating tools.
- **CaaS / Serverless / BaaS** fill the sweet spot between raw VMs and fully managed SaaS.
- Most companies blend all models — start with **PaaS/SaaS** to ship fast, and drop to **CaaS or IaaS** only when cost, compliance, or custom networking demands it.

**Continue learning:** Pair this guide with [What is Cloud Computing?](/blog/what-is-cloud-computing), explore real services in [AWS Core Services](/blog/aws-core-services), package portable workloads with [Docker Explained](/blog/docker-explained) and [Kubernetes Explained](/blog/kubernetes-explained), and plan growth in [Vertical vs Horizontal Scaling](/blog/scalability-vertical-vs-horizontal) and [CI/CD Pipelines](/blog/cicd-pipelines).

---

📌 **Full visual guide & structured path:** [TechPaths — IaaS vs PaaS vs SaaS Explained](https://www.techpaths.dev/blog/iaas-paas-saas) · [Browse Learning Paths](https://www.techpaths.dev/learn)
