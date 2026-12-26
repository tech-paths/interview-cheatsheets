# Kubernetes — Container Orchestration

> Kubernetes is the standard for running containers at scale. Learn what it is, how it works, and the core concepts every developer should know.
> **Topic:** Cloud & DevOps · **Read time:** 5 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/kubernetes-explained)**

## What is Kubernetes?

Kubernetes (K8s) is a system for **automating deployment, scaling, and management of containerized applications**.

Docker runs containers. Kubernetes runs and manages thousands of containers across hundreds of servers.

```
Docker: "Here's how to run one container"
Kubernetes: "Here's how to run 10,000 containers reliably"
```

---

## Why Kubernetes?

Imagine you have a web app running in Docker. What happens when:
- Traffic spikes — you need more containers?
- A container crashes — who restarts it?
- You deploy a new version — how do you do it without downtime?
- A server dies — where do the containers go?

Kubernetes handles all of this automatically.


```mermaid
graph TD
    Problems[Container Management Problems] --> Scale[Scaling up and down]
    Problems --> Heal[Self-healing on crash]
    Problems --> Deploy[Zero-downtime deployments]
    Problems --> Balance[Load balancing]
    Problems --> Config[Configuration management]
    K8s[Kubernetes solves all of these] --> Scale
    K8s --> Heal
    K8s --> Deploy
    K8s --> Balance
    K8s --> Config
    style K8s fill:#6366f1,color:#fff
```


---

## Kubernetes Architecture


```mermaid
graph TD
    subgraph Cluster[Kubernetes Cluster]
        subgraph CP[Control Plane - The Brain]
            API[API Server]
            Sched[Scheduler]
            CM[Controller Manager]
            ETCD[etcd - State Store]
        end
        subgraph N1[Worker Node 1]
            Kubelet1[Kubelet]
            P1[Pod - Container]
            P2[Pod - Container]
        end
        subgraph N2[Worker Node 2]
            Kubelet2[Kubelet]
            P3[Pod - Container]
            P4[Pod - Container]
        end
    end
    API --> Kubelet1
    API --> Kubelet2
    style CP fill:#dbeafe
    style N1 fill:#d1fae5
    style N2 fill:#d1fae5
```


### Control Plane
- **API Server** — the front door to Kubernetes, all commands go through it
- **Scheduler** — decides which node to run a pod on
- **Controller Manager** — ensures desired state matches actual state
- **etcd** — distributed key-value store, the source of truth for cluster state

### Worker Nodes
- **Kubelet** — agent on each node, talks to the API server
- **Container Runtime** — Docker or containerd, actually runs containers
- **kube-proxy** — handles networking between pods

---

## Core Concepts

### Pod
The smallest deployable unit in Kubernetes. A pod wraps one or more containers.

```yaml
# pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
spec:
  containers:
  - name: app
    image: my-app:1.0
    ports:
    - containerPort: 3000
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

### Deployment
Manages a set of identical pods. Handles rolling updates and rollbacks.

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3          # run 3 pods
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: app
        image: my-app:1.0
        ports:
        - containerPort: 3000
```

### Service
Exposes pods to network traffic. Provides a stable IP/DNS even as pods come and go.

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  selector:
    app: my-app          # routes to pods with this label
  ports:
  - port: 80
    targetPort: 3000
  type: LoadBalancer     # creates a cloud load balancer
```

---

## How Kubernetes Self-Heals


```mermaid
sequenceDiagram
    participant CM as Controller Manager
    participant API as API Server
    participant Node as Worker Node
    participant Pod as Pod
    CM->>API: Desired state - 3 replicas
    API->>Node: Run 3 pods
    Node->>Pod: Start pods
    Pod-->>Node: Pod crashes
    Node-->>API: Pod is down - 2 running
    API-->>CM: Actual state - 2 replicas
    CM->>API: Need 3 replicas - start new pod
    API->>Node: Start replacement pod
    Note over Pod: Back to 3 replicas automatically
```


---

## Rolling Deployments — Zero Downtime

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # add 1 extra pod during update
      maxUnavailable: 0  # never take pods down before new ones are ready
```

```
Before update: [v1] [v1] [v1]
During update: [v1] [v1] [v2]  ← new pod added, traffic shifts
               [v1] [v2] [v2]
After update:  [v2] [v2] [v2]
```

---

## Essential kubectl Commands

```bash
# Apply a configuration
kubectl apply -f deployment.yaml

# Get resources
kubectl get pods
kubectl get deployments
kubectl get services

# Describe a resource (detailed info)
kubectl describe pod my-app-abc123

# View logs
kubectl logs my-app-abc123
kubectl logs -f my-app-abc123  # follow

# Execute command in pod
kubectl exec -it my-app-abc123 -- sh

# Scale a deployment
kubectl scale deployment my-app --replicas=5

# Rolling update
kubectl set image deployment/my-app app=my-app:2.0

# Rollback
kubectl rollout undo deployment/my-app
```

---

## Managed Kubernetes Services

Running your own Kubernetes control plane is complex. Cloud providers offer managed versions:

| Service | Provider | Notes |
|---|---|---|
| EKS | AWS | Most widely used |
| GKE | Google | Best managed K8s, Google invented K8s |
| AKS | Azure | Good Microsoft integration |

With managed K8s, the provider runs the control plane. You just manage worker nodes and workloads.

---

## When to Use Kubernetes

**Use Kubernetes when:**
- Running many microservices
- Need auto-scaling
- Multiple teams deploying independently
- High availability is critical

**Don't use Kubernetes when:**
- Small application, single service
- Small team without DevOps expertise
- Early stage startup (use Vercel, Railway, Render instead)

Kubernetes has significant operational complexity. Don't adopt it until you need it.

---

## Key Takeaway

- Kubernetes automates deployment, scaling, and healing of containers
- **Pod** = one or more containers, smallest unit
- **Deployment** = manages replicas, rolling updates, rollbacks
- **Service** = stable network endpoint for pods
- Control plane manages desired state, worker nodes run workloads
- Use managed K8s (EKS, GKE, AKS) — don't run your own control plane

---

📌 **Full visual guide & structured path:** [TechPaths — Kubernetes — Container Orchestration](https://www.techpaths.dev/blog/kubernetes-explained) · [Browse Learning Paths](https://www.techpaths.dev/learn)
