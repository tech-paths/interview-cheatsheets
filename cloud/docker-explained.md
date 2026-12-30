# Docker Explained — Containers from Scratch

> Docker solved the 'works on my machine' problem. Learn how containers work, why they matter, and how to use them effectively.
> **Topic:** Cloud & DevOps · **Read time:** 6 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/docker-explained)**

## The Problem Docker Solved

Before Docker, deploying software was painful:

```
Developer: "It works on my machine!"
Ops: "Well, we're not shipping your machine."
```

The issue: different environments have different OS versions, library versions, configurations. Code that works locally breaks in production.

Docker's solution: **package your application and all its dependencies into a container** that runs identically everywhere.

---

## What is a Container?

A container is a **lightweight, isolated process** that includes everything needed to run an application:
- Application code
- Runtime (Node.js, Python, Java)
- Libraries and dependencies
- Configuration


```mermaid
graph TD
    subgraph Host[Host Machine - Linux Kernel]
        subgraph C1[Container 1]
            App1[Node.js App]
            Lib1[Node 18 + npm packages]
        end
        subgraph C2[Container 2]
            App2[Python App]
            Lib2[Python 3.11 + pip packages]
        end
        subgraph C3[Container 3]
            App3[PostgreSQL]
            Lib3[Postgres 15]
        end
    end
    style Host fill:#1f2937,color:#fff
    style C1 fill:#3b82f6,color:#fff
    style C2 fill:#10b981,color:#fff
    style C3 fill:#f59e0b,color:#fff
```


Containers share the host OS kernel but are isolated from each other. This makes them much lighter than virtual machines.

---

## Containers vs Virtual Machines


```mermaid
graph TD
    subgraph VM[Virtual Machines]
        HW1[Physical Hardware]
        HV[Hypervisor]
        subgraph VM1[VM 1]
            OS1[Full OS - 1GB+]
            App1[App]
        end
        subgraph VM2[VM 2]
            OS2[Full OS - 1GB+]
            App2[App]
        end
    end
    subgraph CT[Containers]
        HW2[Physical Hardware]
        OS3[Host OS]
        DE[Docker Engine]
        subgraph Con1[Container 1]
            App3[App + libs - MBs]
        end
        subgraph Con2[Container 2]
            App4[App + libs - MBs]
        end
    end
    style VM fill:#fee2e2
    style CT fill:#d1fae5
```


| | Virtual Machine | Container |
|---|---|---|
| Size | GBs | MBs |
| Startup time | Minutes | Seconds |
| OS | Full OS per VM | Shared host kernel |
| Isolation | Strong | Good |
| Overhead | High | Low |

---

## Core Docker Concepts

### Image
A read-only template for creating containers. Like a class in OOP.

### Container
A running instance of an image. Like an object in OOP.

### Dockerfile
Instructions for building an image.

### Registry
Where images are stored. Docker Hub is the public registry.


```mermaid
graph LR
    Dockerfile -->|docker build| Image
    Image -->|docker push| Registry[Docker Hub Registry]
    Registry -->|docker pull| Image2[Image on server]
    Image2 -->|docker run| Container[Running Container]
    style Container fill:#10b981,color:#fff
    style Registry fill:#6366f1,color:#fff
```


---

## Writing a Dockerfile

```dockerfile
# Start from an official base image
FROM node:18-alpine

# Set working directory inside container
WORKDIR /app

# Copy dependency files first (layer caching)
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Expose the port
EXPOSE 3000

# Command to run when container starts
CMD ["node", "server.js"]
```

### Layer Caching
Docker builds images in layers. Each instruction is a layer. If a layer hasn't changed, Docker reuses the cached version.

```dockerfile
# ✅ Good — dependencies cached separately from code
COPY package*.json ./
RUN npm ci
COPY . .

# ❌ Bad — any code change invalidates npm ci cache
COPY . .
RUN npm ci
```

---

## Essential Docker Commands

```bash
# Build an image
docker build -t my-app:1.0 .

# Run a container
docker run -p 3000:3000 my-app:1.0

# Run in background (detached)
docker run -d -p 3000:3000 --name my-app my-app:1.0

# List running containers
docker ps

# View logs
docker logs my-app

# Execute command inside container
docker exec -it my-app sh

# Stop and remove
docker stop my-app && docker rm my-app

# List images
docker images

# Remove image
docker rmi my-app:1.0
```

---

## Docker Compose — Multi-Container Apps

Real applications need multiple services — app server, database, cache. Docker Compose orchestrates them.

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/mydb
      - REDIS_URL=redis://cache:6379
    depends_on:
      - db
      - cache

  db:
    image: postgres:15
    environment:
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data

  cache:
    image: redis:7-alpine

volumes:
  postgres_data:
```

```bash
# Start all services
docker compose up -d

# View logs for all services
docker compose logs -f

# Stop all services
docker compose down
```

---

## Multi-Stage Builds — Smaller Production Images

```dockerfile
# Stage 1 — Build
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2 — Production (only what's needed)
FROM node:18-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

Result: production image is 200MB instead of 1GB — only the built output, no dev tools.

---

## Volumes & Networking Basics

Containers are **ephemeral** — when a container stops and is removed, anything written inside its writable layer disappears. Two concepts make Docker usable for real services:

- **Volumes (persistent data):** Named volumes (`postgres_data:/var/lib/postgresql/data`) live outside the container lifecycle on the host, so database rows survive restarts and image upgrades. Bind mounts (`./src:/app/src`) map a local folder for hot-reload development.
- **Bridge networks (service discovery):** Docker Compose automatically places all services on an isolated network where containers reach each other **by service name** (`db:5432`, `cache:6379`) — never `localhost` (inside a container, `localhost` points to *that container itself*, not the host or sibling containers!).

---

## Production Docker Best Practices (and Common Mistakes)

1. **Always add a `.dockerignore` file:** Exclude `node_modules`, `.git`, `.env*`, and build artifacts. Without it, `COPY . .` bloats the build context, leaks local secrets into image layers, and breaks layer caching.
2. **Never run as `root` in production:** Create a dedicated non-root user (`USER node` or `adduser -S appuser`) so a container escape or RCE doesn't hand attackers root privileges.
3. **Never bake secrets into `Dockerfile` `ENV` or `ARG`:** Anyone with `docker history` or registry pull access can read layer metadata. Inject secrets at runtime via orchestrator secrets or environment injection.
4. **Pin base image tags:** Prefer `node:22-alpine` (or a specific SHA digest) over `node:latest` so builds stay reproducible across CI and production.
5. **Handle `SIGTERM` cleanly:** Use the **exec form** `CMD ["node", "server.js"]` (not shell form `CMD node server.js`) so your app runs as PID 1 and receives shutdown signals during deploys — preventing dropped in-flight requests.
6. **Add health checks and resource limits:** Define `HEALTHCHECK` plus CPU/memory limits so a single runaway container can't starve its neighbors on the host.

---

## From One Container to Production Scale

Docker excels at packaging and running single-host services. Once you need zero-downtime rolling deploys, autoscaling, self-healing restarts across multiple servers, and automated pipelines:

- Compare kernel-level isolation trade-offs in [Docker vs Virtual Machines](/blog/docker-vs-vms).
- Automate image builds, security scans, and pushes in [CI/CD Pipelines](/blog/cicd-pipelines).
- Orchestrate containers across a cluster in [Kubernetes Explained](/blog/kubernetes-explained).
- Decide whether containers should run a single modular service or distributed services in [Microservices vs Monolith](/blog/microservices-vs-monolith), and map where managed container platforms fit in [IaaS vs PaaS vs SaaS](/blog/iaas-paas-saas) and [AWS Core Services](/blog/aws-core-services).

---

## Key Takeaway

- Containers package app + runtime + dependencies → eliminate "works on my machine" drift.
- Containers share the host Linux kernel — MBs instead of GBs, seconds instead of minutes to boot.
- **Layer caching**, **`.dockerignore`**, **multi-stage builds**, and **non-root users** are essential for lean, safe images.
- Use **volumes** for persistent state and **Compose service names** (not `localhost`) for container-to-container networking.
- Docker is the building block for [CI/CD Pipelines](/blog/cicd-pipelines), [Kubernetes](/blog/kubernetes-explained), and modern [Cloud Computing](/blog/what-is-cloud-computing).

---

📌 **Full visual guide & structured path:** [TechPaths — Docker Explained — Containers from Scratch](https://www.techpaths.dev/blog/docker-explained) · [Browse Learning Paths](https://www.techpaths.dev/learn)
