# Cloud Infrastructure and Services (`25CS2206E`) — Mid-Semester Master Study Guide

> **Standalone Study Guarantee:** Self-contained exam preparation guide covering **100% of Modules M1–M3 (CO1–CO3)** for the **Fri, Dec 18, 2026 Mid-Term Examination** (90 minutes · Descriptive). Grounded in the KLEF Y25 CDIS 12-week curriculum (`y25btech.klef.in/slm/25CS2206E.html`), AWS Well-Architected Framework, AWS SAA-C03 / CLF-C02 & CompTIA Cloud+ guides, *Cloud FinOps*, and Cloudflare Reference Architectures.

---

# CO1 · Module M1: Cloud Foundations & Architecture Frameworks (Weeks 01–02)

## 1. NIST Cloud Characteristics, Service Models & Shared Responsibility

* **Five Essential NIST Characteristics:** (1) On-demand self-service, (2) Broad network access, (3) Resource pooling (multitenancy with logical isolation), (4) Rapid elasticity, (5) Measured service (pay-as-you-go).
* **Service Models & Shared Responsibility Shift:**
  * **IaaS** (*EC2, Azure VM, Compute Engine*): Provider secures *of* the cloud (physical data center, hardware, hypervisor); Customer manages OS patching, runtime, firewall/SG rules, app, and data.
  * **PaaS** (*Elastic Beanstalk, App Service, App Engine, RDS*): Provider also manages OS, patching, and runtime; Customer manages app code, config, IAM, and data.
  * **SaaS** (*Google Workspace, Salesforce*): Provider manages everything up to the application; Customer manages users, access permissions, and data governance.
  * **Serverless / FaaS** (*Lambda, Azure Functions, Cloud Run Functions*): Event-driven execution with zero server management and per-invocation billing.
* **Five Deployment Models:**
  1. **Public Cloud:** Shared provider infrastructure over the internet (AWS, Azure, GCP).
  2. **Private Cloud:** Dedicated single-organization infrastructure (on-prem or hosted).
  3. **Hybrid Cloud:** Private + Public connected via VPN/Direct Connect with portable workloads.
  4. **Community Cloud:** Shared across organizations with common regulatory/mission needs.
  5. **Multicloud:** Using 2+ public cloud providers simultaneously (resilience, best-of-breed services, avoiding lock-in).
  > **Exam Trap:** **Cloud bursting** (spilling peak load from private to public cloud) is an *elasticity behavior*, NOT a sixth deployment model.

## 2. Canonical Multi-Tier Cloud Request Trace & Tri-Cloud Parity

```text
User Client
  ──► 1. DNS Resolution (Route 53 / Azure DNS / Cloud DNS)
  ──► 2. Edge CDN + WAF + DDoS (CloudFront / Cloudflare)
  ──► 3. Load Balancer (L4 NLB / L7 ALB)
  ──► 4. Application Compute (EC2 ASG / EKS / Fargate / Lambda)
  ──► 5. Read-Through Cache (ElastiCache Redis)
  ──► 6. Persistent Tier (RDS Multi-AZ + S3) & Async Queue (SQS / EventBridge)
  ──► 7. Observability Telemetry (CloudWatch Logs/Metrics, X-Ray Traces)
```

### Tri-Cloud Equivalence Table (M1–M3 Primitives)

| Primitive | AWS | Microsoft Azure | Google Cloud (GCP) |
| :--- | :--- | :--- | :--- |
| **Virtual Machines** | EC2 | Virtual Machines | Compute Engine |
| **VM Autoscaling** | Auto Scaling Group (ASG) | VM Scale Sets (VMSS) | Managed Instance Group (MIG) |
| **Container Registry** | ECR | Container Registry (ACR) | Artifact Registry |
| **Managed Kubernetes** | EKS | AKS | GKE |
| **Serverless Containers** | ECS Fargate | Container Apps / ACI | Cloud Run |
| **Serverless Functions** | Lambda | Azure Functions | Cloud Run Functions |
| **Virtual Network** | VPC | Virtual Network (VNet) | VPC (Global resource) |
| **L7 / L4 Load Balancer** | ALB / NLB | App Gateway / Azure LB | Cloud Load Balancing |
| **Managed DNS / CDN** | Route 53 / CloudFront | Azure DNS / Front Door | Cloud DNS / Cloud CDN |

## 3. AWS Well-Architected Framework (6 Pillars) & Migration 7 Rs

* **Six Pillars (And They Conflict by Design!):**
  1. **Operational Excellence** (IaC, runbooks, game days, continuous improvement).
  2. **Security** (least privilege, encryption in transit/at rest, traceability, defense in depth).
  3. **Reliability** (Multi-AZ redundancy, automated recovery, quota management).
  4. **Performance Efficiency** (right compute family, serverless/managed, edge caching).
  5. **Cost Optimization** (right-sizing, commitment discounts, eliminating idle waste).
  6. **Sustainability** (minimizing energy/carbon footprint via high utilization & ARM/Graviton).
  * *Exam Strategy:* Pillars trade off against each other (e.g., Multi-Region Active-Active maximizes **Reliability** but hurts **Cost Optimization**). Always read the **discriminator in the last sentence** of a scenario question (*"most cost-effective"* vs *"lowest operational overhead"* vs *"highest availability"*).
* **Migration 7 Rs:** **Rehost** (lift-and-shift), **Replatform** (lift-tinker-shift, e.g., self-managed DB → RDS), **Repurchase** (move to SaaS), **Refactor/Re-architect** (cloud-native microservices/serverless), **Relocate** (hypervisor-level VMware move), **Retain** (keep on-prem), **Retire** (decommission).
* **Honest Cloud Economics:** Cloud is **cheaper for variable, spiky, or uncertain demand** (elasticity turns CapEx into OpEx), but **dearer for flat, 100%-utilized, already-owned steady-state workloads**.

---

# CO2 · Module M2: Compute, Sizing Arithmetic, Containers, Serverless & Pricing (Weeks 03–04)

## 1. Sizing Is Arithmetic — Machine Families & Virtualization

Every VM family expresses a **vCPU-to-Memory ratio** tailored to a workload bottleneck:
* **General Purpose** (`m7i`, `t3` burstable): Balanced ~1:4 vCPU:GiB — web servers, APIs, microservices.
* **Compute-Optimized** (`c7i`): High vCPU, ~1:2 vCPU:GiB — batch processing, video encoding, inference gateways.
* **Memory-Optimized** (`r7i`, `x2i`): High RAM, ~1:8+ vCPU:GiB — in-memory caches (Redis), big databases, SAP HANA.
* **Storage-Optimized** (`i4i`, `d3`): High local NVMe IOPS — NoSQL clusters, data lakes, search indexes.
* **Accelerated Computing** (`p5`, `g5`): GPUs / FPGAs / Trainium — DL training & inference.

* **Virtualization Mechanics (CompTIA Cloud+):**
  * **Type-1 (Bare-Metal) Hypervisor** (KVM/Nitro, ESXi, Hyper-V) runs directly on hardware for production clouds; **Type-2** runs atop a host OS.
  * **CPU Hyperthreading** exposes 2 vCPUs per physical core; **Overcommitment / Oversubscription** allocates more virtual CPU/RAM than physical host capacity (relies on statistical multiplexing; **memory ballooning** reclaims idle guest RAM).
  * **Affinity vs. Anti-Affinity:** *Affinity* pins communicating VMs onto the same host/AZ for ultra-low latency (Cluster placement group); *Anti-Affinity* spreads replicas across separate racks/hosts/AZs to eliminate single points of failure (Spread/Partition placement group).

### Worked Numerical 2.1 — Compute Sizing & Availability Arithmetic
*Problem:* An API handles peak **2,400 RPS**. One `c7i.xlarge` (4 vCPU, 8 GiB RAM) sustains **600 RPS** at the 70% CPU safety target. You must survive the loss of **1 entire Availability Zone** across 3 AZs (`N+1` AZ resilience). How many instances are required?
1. Active capacity needed: $\lceil 2400 / 600 \rceil = \mathbf{4\text{ instances}}$.
2. To survive 1 AZ failure across 3 AZs, the remaining **2 AZs** must carry all 4 active instances $\implies 4 / 2 = \mathbf{2\text{ instances per AZ}}$.
3. Total fleet across 3 AZs = $3 \times 2 = \mathbf{6\text{ instances}}$ (50% headroom during normal operation, 0% overload if 1 AZ fails).

## 2. VMs vs. Containers vs. Serverless & Autoscaling

| Compute Tier | Isolation & Startup | Scaling Unit & Speed | Best Workload Fit |
| :--- | :--- | :--- | :--- |
| **VMs (EC2)** | Full OS kernel isolation; minutes to boot | Instance / ASG (1–3 min) | Legacy apps, custom OS kernels, steady monolithic workloads |
| **Containers (ECS/EKS/Fargate)** | Shared host OS kernel (cgroups/namespaces); seconds to start | Pods / Tasks (5–30 sec) | Microservices, portable CI/CD builds, dense multi-service packing |
| **Serverless (Lambda)** | Firecracker microVM; ms–sec (**cold starts** on idle scale-from-zero) | Per-request concurrency (milliseconds) | Spiky event-driven jobs, webhooks, cron tasks, glue pipelines |

* **Vertical Scaling (Scale Up)** hits hardware ceilings and requires restarts; **Horizontal Scaling (Scale Out)** via **Auto Scaling Groups** (target tracking on CPU/RPS, step scaling, or predictive/scheduled scaling) provides fault tolerance and near-infinite elasticity—requiring **stateless** app tiers (externalize sessions to Redis/DynamoDB).

## 3. Cloud Pricing Models & FinOps Discount Traps

* **On-Demand:** Zero commitment, highest hourly rate — ideal for short-term, unpredictable, or initial baseline workloads.
* **Commitment Discounts (20–70% Savings):**
  * **Reserved Instances (RIs) / Savings Plans (AWS) / CUDs (GCP):** 1- or 3-year steady-state commitments. **Compute Savings Plans** apply flexibly across instance families, regions, Fargate, and Lambda; **EC2 Instance Savings Plans** give deeper discounts locked to one family/region.
  * **Instance Size Flexibility (ISF):** Regional RIs normalize by size (e.g., two `m5.large` commitments automatically cover one `m5.xlarge`).
  * **FinOps Allocation Trap (*Cloud FinOps*):** A Compute Savings Plan covers eligible usage inside the purchasing account first—if an account has both EC2 (up to 75% discount) and Lambda (only ~17% discount), misplacing the SP can waste commitment on low-discount Lambda instead of flowing to high-discount EC2 in another member account!
* **Spot / Preemptible Instances (Up to 90% Off):** Unused provider capacity reclaimable with ~2-minute notice — use **only** for stateless, checkpointed, fault-tolerant batch/ML/CI jobs.

---

# CO3 · Module M3: Cloud Networking — VPC, Subnets, Filters, Load Balancing & Edge (Weeks 05–06)

## 1. VPC CIDR Planning, Subnets, Route Tables & Gateways

```text
Internet
   │
[ Internet Gateway (IGW) ]  (Horizontally scaled, 1 per VPC)
   │
┌──┴──────────────────────── VPC (10.0.0.0/16) ────────────────────────────┐
│  ┌──────────────── Public Subnet (10.0.1.0/24 · AZ-a) ────────────────┐  │
│  │  Route: 10.0.0.0/16 → local | 0.0.0.0/0 → IGW                      │  │
│  │  [ Application Load Balancer (ALB) ]   [ NAT Gateway (EIP) ]       │  │
│  └──────────────────────────┬───────────────────────▲─────────────────┘  │
│                             │                       │ (outbound updates) │
│  ┌──────────────── Private Subnet (10.0.11.0/24 · AZ-a) ──────────────┐  │
│  │  Route: 10.0.0.0/16 → local | 0.0.0.0/0 → NAT GW | S3 → VPC GW EP │  │
│  │  [ App EC2 / EKS Pods ]  ──►  [ RDS Private Subnet (10.0.21.0/24) ]│  │
│  └────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
```

* **Core VPC Rules (SAA-C03 / CLF-C02 Exam Essentials):**
  * **Subnet ↔ AZ Relationship:** **1 Subnet resides strictly in 1 Availability Zone**; 1 AZ can host multiple subnets. Always span public and private subnets across **$\ge 2$ AZs** for high availability.
  * **AWS Reserved IPs:** AWS reserves **5 IPs per subnet** (`.0` network, `.1` VPC router, `.2` DNS, `.3` future use, `.255` broadcast). A `/24` subnet yields $2^8 - 5 = \mathbf{251}$ usable hosts; a `/28` yields $16 - 5 = \mathbf{11}$ usable hosts.
  * **Non-Overlapping CIDRs:** Never reuse `10.0.0.0/16` across VPCs that might later connect via **VPC Peering**, **Site-to-Site VPN**, **Direct Connect**, or **Transit Gateway**—overlapping CIDRs cannot be routed!
  * **Public vs. Private Subnet Definition:** A subnet is **public** *if and only if* its associated Route Table has a default route `0.0.0.0/0 → Internet Gateway (IGW)` (and instances have public/Elastic IPs). A **private** subnet has no route to an IGW; outbound internet access goes through a **NAT Gateway** placed in a *public* subnet.
  * **VPC Endpoints (Eliminating NAT Cost & Internet Exposure):**
    * **Gateway Endpoints (S3 & DynamoDB):** Free route-table entries keeping traffic 100% on the AWS private backbone (eliminates NAT Gateway per-GB data-processing charges!).
    * **Interface Endpoints (AWS PrivateLink):** Private ENI inside your subnet for other AWS/SaaS APIs.

## 2. The Two Cloud Filters: Security Groups vs. Network ACLs (Guaranteed Exam Table!)

| Feature | **Security Group (SG)** | **Network ACL (NACL)** |
| :--- | :--- | :--- |
| **Attachment Level** | **Instance / ENI** level (moves with the interface) | **Subnet** level (applies to all resources entering/leaving subnet) |
| **Statefulness** | **Stateful** — return traffic is automatically allowed regardless of rules | **Stateless** — return traffic must be explicitly allowed (including ephemeral ports `1024–65535`!) |
| **Rule Types** | **Allow-only** (cannot create an explicit Deny rule!) | **Allow AND Explicit Deny** (only construct that can explicitly block a bad IP/CIDR!) |
| **Evaluation Order** | Evaluates **all rules** before deciding (permit if any matches) | Evaluates in **ascending rule-number order**; **first match wins** |
| **Source / Destination** | CIDR blocks **OR another Security Group ID** (tier-to-tier chaining!) | **CIDR blocks only** (cannot reference SGs) |
| **Intra-Subnet Traffic** | Enforced between instances in the same subnet | Cannot filter traffic *within* the same subnet (only crosses subnet boundary) |

## 3. Load Balancing, DNS, CDN & Edge Security

* **L4 vs. L7 Load Balancing:**
  * **L4 (Network Load Balancer — NLB):** Routes on TCP/UDP IP + port, ultra-low latency, static IP, millions of RPS, preserves client source IP.
  * **L7 (Application Load Balancer — ALB / Cloudflare L7 LB):** Inspects HTTP/HTTPS host, path (`/api/*`), headers, and cookies; terminates TLS, supports WebSockets, integrates with **WAF**, **DDoS protection**, and **Zero Trust** origin steering across hybrid/multicloud origins.
* **DNS (Route 53):** **Public Hosted Zones** resolve internet domains; **Private Hosted Zones** resolve internal service names strictly inside associated VPCs. Supports Simple, Weighted, Latency-Based, Failover (with health checks), and Geolocation routing.
* **CDN (CloudFront / Cloudflare):** Caches static/dynamic responses at global Edge PoPs close to users, cutting origin load, egress costs, and RTT while absorbing L3/L4/L7 DDoS attacks at the edge.

## 4. CO1–CO3 Solved Exam Question Bank

* **Q1 (5M — CO1 BTL 2):** Why is *cloud bursting* not a deployment model, and when is on-premises hardware cheaper than public cloud?
  * *Marking points:* The 5 deployment models are Public, Private, Hybrid, Community, Multicloud; cloud bursting is a hybrid *elasticity behavior*. Public cloud wins on variable/spiky/uncertain workloads (elasticity), whereas flat, 100%-utilized, already-amortized steady-state workloads are cheaper on-premises.
* **Q2 (5M — CO3 BTL 3 Diagnostic — Break-Fix):** After an engineer adds a custom NACL to a public web subnet allowing inbound TCP 443 and outbound TCP 443, HTTPS requests suddenly time out. Why?
  * *Marking points:* NACLs are **stateless**. When a client connects to server port 443, the client uses a random **ephemeral source port (`1024–65535`)**. The server's return packets leave toward the client's ephemeral port, which the NACL blocked because only outbound port 443 was allowed. *Fix:* Add an outbound Allow rule for TCP `1024–65535` (or use Security Groups for stateful filtering).
* **Q3 (10M — CO3 BTL 4 Design):** Design a highly available 2-tier AWS VPC (`10.20.0.0/16`) across 2 AZs where private app servers download terabytes from S3 without paying NAT Gateway data-processing fees and block a malicious IP range `203.0.113.0/24`.
  * *Marking points:* 2 Public subnets (`10.20.1.0/24`, `10.20.2.0/24` with `0.0.0.0/0 → IGW`, hosting ALB + 1 NAT GW per AZ) + 2 Private subnets (`10.20.11.0/24`, `10.20.12.0/24` hosting EC2/ECS + RDS Multi-AZ); attach an **S3 Gateway VPC Endpoint** to private route tables so S3 traffic bypasses NAT Gateways at $0 data-processing cost; add an explicit **Deny rule (e.g., Rule #50)** for `203.0.113.0/24` on the **Public Subnet NACL** (since SGs cannot explicitly deny); chain App SG inbound strictly from ALB SG ID.
