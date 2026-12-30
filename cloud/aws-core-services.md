# AWS Core Services Overview

> AWS has 200+ services but you only need to know about 15 to build most applications. Here's the essential map of AWS.
> **Topic:** Cloud & DevOps · **Read time:** 7 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/aws-core-services)**

## Why AWS?

AWS launched in 2006 and has ~32% of the cloud market. Most job descriptions mention AWS. Most startups run on AWS. Understanding the core services is essential for any backend or DevOps engineer.

The good news: you don't need to know all 200+ services. 90% of applications use fewer than 15.

---

## The AWS Service Map


```mermaid
graph LR
    AWS[AWS Core Services] --> Compute[Compute]
    AWS --> Storage[Storage]
    AWS --> Database[Database]
    AWS --> Network[Networking]
    AWS --> Security[Security and Identity]
    AWS --> Monitor[Monitoring]
    Compute --> EC2[EC2 - Virtual Machines]
    Compute --> Lambda[Lambda - Serverless]
    Compute --> ECS[ECS - Containers]
    Storage --> S3[S3 - Object Storage]
    Storage --> EBS[EBS - Block Storage]
    Database --> RDS[RDS - Relational DB]
    Database --> DynamoDB[DynamoDB - NoSQL]
    Database --> ElastiCache[ElastiCache - Redis]
    Network --> VPC[VPC - Virtual Network]
    Network --> Route53[Route53 - DNS]
    Network --> CloudFront[CloudFront - CDN]
    Security --> IAM[IAM - Access Control]
    Monitor --> CloudWatch[CloudWatch - Logs and Metrics]
    style AWS fill:#f59e0b,color:#fff
```


---

## Compute

### EC2 — Elastic Compute Cloud
Virtual machines in the cloud. The most fundamental AWS service.

```bash
# Launch a server in 60 seconds
aws ec2 run-instances \
  --image-id ami-0abcdef1234567890 \
  --instance-type t3.micro \
  --key-name my-key-pair
```

- Choose from 400+ instance types (CPU, memory, GPU optimized)
- Pay by the second
- **t3.micro** is free tier eligible — good for learning

### Lambda — Serverless Functions
Run code without managing servers. Pay only when code runs.

```javascript
// Lambda function — runs on demand, scales automatically
export const handler = async (event) => {
  const name = event.queryStringParameters?.name ?? "World";
  return {
    statusCode: 200,
    body: JSON.stringify({ message: `Hello, ${name}!` }),
  };
};
```

- Scales from 0 to thousands of concurrent executions automatically
- Free tier: 1 million requests/month
- Max execution time: 15 minutes

### ECS — Elastic Container Service
Run Docker containers at scale. Managed container orchestration.

---

## Storage

### S3 — Simple Storage Service
Object storage for any file type. Infinitely scalable.

```javascript
// Upload a file to S3
const s3 = new S3Client({ region: "ap-south-1" });
await s3.send(new PutObjectCommand({
  Bucket: "my-bucket",
  Key: "images/photo.jpg",
  Body: fileBuffer,
  ContentType: "image/jpeg",
}));
```

- Store images, videos, backups, static websites
- 99.999999999% (11 nines) durability
- Free tier: 5GB storage, 20,000 GET requests/month
- Used by Netflix, Airbnb, Reddit — essentially unlimited scale

### EBS — Elastic Block Store
Persistent disk storage attached to EC2 instances. Like a hard drive for your VM.

---

## Database

### RDS — Relational Database Service
Managed relational databases. Supports PostgreSQL, MySQL, MariaDB, Oracle, SQL Server.

```
What RDS handles for you:
✅ Automated backups
✅ Multi-AZ failover
✅ Read replicas
✅ Patching and updates
✅ Monitoring

What you still manage:
- Schema design
- Query optimization
- Instance sizing
```

### DynamoDB — NoSQL Database
Fully managed key-value and document database. Single-digit millisecond performance at any scale.

- No servers to manage
- Auto-scales to handle any traffic
- Free tier: 25GB storage, 25 read/write capacity units

### ElastiCache — Managed Redis/Memcached
Managed in-memory caching. Drop-in Redis or Memcached.

---

## Networking

### VPC — Virtual Private Cloud
Your own isolated network within AWS. All resources live inside a VPC.


```mermaid
graph TD
    subgraph VPC[VPC - Your Private Network]
        subgraph Public[Public Subnet]
            LB[Load Balancer]
            NAT[NAT Gateway]
        end
        subgraph Private[Private Subnet]
            EC2[EC2 App Servers]
            RDS[RDS Database]
        end
    end
    Internet[Internet] --> LB
    LB --> EC2
    EC2 --> RDS
    style VPC fill:#dbeafe
    style Public fill:#d1fae5
    style Private fill:#fef9c3
```


### Route 53 — DNS Service
AWS's DNS service. Register domains, route traffic, health checks.

### CloudFront — CDN
AWS's global CDN. Cache content at 450+ edge locations worldwide.

---

## Security

### IAM — Identity and Access Management
Control who can access what in AWS. The most important security service.

```json
// IAM Policy — allow reading from a specific S3 bucket only
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject"],
    "Resource": "arn:aws:s3:::my-bucket/*"
  }]
}
```

**Principle of least privilege** — give only the permissions needed, nothing more.

---

## Monitoring

### CloudWatch — Logs, Metrics, Alerts
Collect logs and metrics from all AWS services. Set alarms.

```bash
# View Lambda logs
aws logs tail /aws/lambda/my-function --follow

# Create an alarm when CPU > 80%
aws cloudwatch put-metric-alarm \
  --alarm-name "HighCPU" \
  --metric-name CPUUtilization \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold
```

---

## AWS Global Infrastructure


```mermaid
graph LR
    subgraph Region[AWS Region - e.g. ap-south-1 Mumbai]
        subgraph AZ1[Availability Zone 1]
            DC1[Data Center A]
            DC2[Data Center B]
        end
        subgraph AZ2[Availability Zone 2]
            DC3[Data Center C]
        end
        subgraph AZ3[Availability Zone 3]
            DC4[Data Center D]
        end
    end
    style Region fill:#dbeafe
    style AZ1 fill:#d1fae5
    style AZ2 fill:#d1fae5
    style AZ3 fill:#d1fae5
```


- **Region** — geographic area (Mumbai, Virginia, Singapore)
- **Availability Zone** — isolated data center within a region
- **Deploy across multiple AZs** for high availability

---

## Typical Web App Architecture on AWS

```
Users → Route53 (DNS)
      → CloudFront (CDN)
      → ALB (Load Balancer)
      → EC2 / ECS / Lambda (App)
      → RDS (Database)
      → ElastiCache (Cache)
      → S3 (File Storage)
      → CloudWatch (Monitoring)
      → IAM (Security)
```

---

## VPC Security Essentials: Security Groups vs NACLs

A classic cloud interview question is how AWS firewalls protect resources inside a VPC:

| Feature | Security Group (SG) | Network ACL (NACL) |
|---|---|---|
| Scope | Instance / ENI level (EC2, RDS, ALB) | Entire Subnet level |
| Statefulness | **Stateful** (return traffic auto-allowed) | **Stateless** (must allow inbound + outbound) |
| Rules | Allow rules only | Both Allow and Deny rules |
| Best use | Restrict DB port `5432` to *app SG only* | Block known bad IP ranges at subnet edge |

**Golden rule:** Put databases (`RDS`, `ElastiCache`) strictly in **private subnets** with zero public IP — reachable only from your application Security Group, never the open internet.

---

## Common AWS Billing & Security Mistakes

1. **Surprise NAT Gateway & egress bills:** Processing high-volume S3 traffic *through* a NAT Gateway incurs per-GB charges on top of egress. Add a free **S3 VPC Gateway Endpoint** so internal traffic never touches the NAT Gateway.
2. **Leaving unattached EBS volumes or idle EC2/RDS running:** Stopped EC2 instances stop billing compute, *not* attached EBS disks or Elastic IPs. Tag environments (`dev`, `prod`) and automate night/weekend shutdowns.
3. **Public S3 buckets & missing lifecycle rules:** Keep **Block Public Access** enabled by default (serve public assets via CloudFront + OAC) and add lifecycle rules to expire old logs/backups to **S3 Glacier** automatically.
4. **Using root account access keys for apps:** Always lock the root account with MFA and grant apps short-lived **IAM Roles** (least privilege) instead of hardcoded access keys.
5. **Skipping billing alarms:** On day one of any AWS account, configure a **CloudWatch / Budgets alert** (e.g., at \$10 and \$50/month) so runaway loops or misconfigured NATs never create a shock invoice.

---

## Where to Go Next on AWS

Once you're comfortable with the core 10 services, the next high-leverage building blocks are **SQS / SNS** (decoupled queues & pub/sub — see [Message Queues & Event-Driven Architecture](/blog/message-queues-event-driven)), **API Gateway** (managed throttling & auth), and **Infrastructure as Code** (**Terraform** or **AWS CDK**) so every VPC, IAM policy, and RDS database is version-controlled instead of clicked together in the console.

---

## Key Takeaway

| Service | What it does |
|---|---|
| EC2 | Virtual machines (IaaS) |
| Lambda | Serverless functions (FaaS) |
| ECS / EKS | Managed [Docker](/blog/docker-explained) & [Kubernetes](/blog/kubernetes-explained) |
| S3 | Durable object storage |
| RDS / DynamoDB | Managed relational & NoSQL DBs |
| VPC | Isolated private network |
| CloudFront | Global [CDN](/blog/cdn-explained) |
| Route 53 | Managed [DNS](/blog/dns-explained) |
| IAM | Least-privilege access control |
| CloudWatch | Monitoring, logs, and billing alerts |

Start with these core services, enforce private subnets + IAM Roles + billing alarms early, and pair this guide with [What is Cloud Computing?](/blog/what-is-cloud-computing), [IaaS vs PaaS vs SaaS](/blog/iaas-paas-saas), and [Load Balancing](/blog/load-balancing).

---

📌 **Full visual guide & structured path:** [TechPaths — AWS Core Services Overview](https://www.techpaths.dev/blog/aws-core-services) · [Browse Learning Paths](https://www.techpaths.dev/learn)
