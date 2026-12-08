# Cloud Infrastructure and Services — Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Who This Guide Is Written For:** Anyone starting from absolute zero. Every single session from the official KL University Course Handout (**Lecture Sessions 1–12 & Break-Fix Labs 1–2**) is explained in plain English with everyday analogies, native GitHub **Mermaid & ASCII visuals**, tri-cloud equivalence tables (AWS / Azure / GCP), step-by-step worked numericals, and full **15-mark scenario playbooks** for the **Fri, Dec 18, 2026 Mid-Term Examination** (90 min · 45 marks · 3 × 15M).

---

## Handout Session-to-Section Coverage Map (100% of Mid-Sem Syllabus)

| Handout Sessions | CO | Official Handout Topics Covered | Where to Study Below |
| :--- | :--- | :--- | :--- |
| **L1–L4** (Weeks 1–2) | CO1 | NIST 5 traits; Shared Responsibility across on-prem, IaaS, PaaS, SaaS, FaaS & **CaaS**; 5 Deployment Models + **sovereign regions** (cloud bursting ≠ multicloud); Virtualization, Popek–Goldberg, **vCPU scheduling, CPU steal (`%st`), noisy-neighbor effects**; Regions, AZs, **region pairs, local/edge zones**; 7 Rs migration & TCO/ROI; multi-tier HTTP trace (**response headers** + distributed tracing critical path); AWS Well-Architected 6 pillars; Tri-Cloud parity & **Break-Fix 1: Responsibility Misattribution** | [CO1 · Sections 1–4](#co1--module-m1-cloud-foundations-virtualization--architecture-15-marks) |
| **L5–L8** (Weeks 3–4) | CO2 | Machine families & right-sizing; **percentile-based capacity planning (`p95` vs. avg vs. peak)**; 3-AZ `N+1` sizing arithmetic; autoscaling (target-tracking, step, scheduled, predictive) & **warm-up time > workload ramp failure**; VMs vs. Containers vs. K8s vs. Serverless (cold starts, timeouts); purchasing models (On-Demand, SP/RI/CUD, **over- vs. under-commitment**, FinOps SP trap, Spot); Tri-Cloud compute + batch + right-sizing advisors & **Break-Fix 2: It Will Not Scale** | [CO2 · Sections 1–4](#co2--module-m2-compute-sizing-containers-serverless--finops-15-marks) |
| **L9–L12** (Weeks 5–6) | CO3 | CIDR arithmetic, 5 AWS reserved IPs, multi-AZ public/private VPCs & non-overlapping CIDRs; Security Groups vs. Network ACLs (**Return-Rule Trap**) + **Tri-Cloud Caveat (Azure NSG & GCP Firewall are stateful!)**; Gateway vs. Interface VPC Endpoints vs. NAT Gateway; L4/L7 Load Balancers, health checks, DNS routing, **DNS TTL failover lower bound**, CDN & hybrid links; **`resolve → route → reach → respond`** 4-command diagnostics, client-side DNS failover & VPC Flow Logs / Reachability Analyzer | [CO3 · Sections 1–4](#co3--module-m3-cloud-networking-vpc-filters-lb--diagnostics-15-marks) |

---

# CO1 · Module M1: Cloud Foundations, Virtualization & Architecture (15 Marks)

## 1. NIST Traits, Service Models & Shared Responsibility (The Pizza Analogy)

* **5 NIST Cloud Traits:** On-demand self-service · Broad network access · Resource pooling (multitenancy) · Rapid elasticity · Measured service (pay-as-you-go).
* **Shared Responsibility (Who Cooks What?):**
  * **On-Premises (Make pizza from scratch):** You buy the oven, electricity, dough, toppings, and cook it.
  * **IaaS (`EC2` / Azure VM / Compute Engine — Rent a kitchen):** Provider secures physical data center, hardware & hypervisor (*"of the cloud"*); **YOU** patch the OS, install runtimes, configure firewalls/SGs, and guard data! *(Break-Fix 1 Trap: Unpatched EC2 OS hack = **100% Customer fault!**)*
  * **CaaS (`EKS` / `ECS`):** Provider manages control plane/worker infra; you manage container images, app dependencies, and cluster RBAC.
  * **PaaS (`RDS`, `Elastic Beanstalk` — Pizza delivery):** Provider patches OS & database engine; you manage app code, IAM, and data.
  * **FaaS / Serverless (`Lambda` — Eat by the slice):** Servers still exist, but OS/scaling/idle management are fully hidden; you own function code, IAM & event triggers.
  * **SaaS (`Google Workspace` — Dine at restaurant):** Provider runs everything up to the app; **YOU** still own user access and data governance *(recovering employee-deleted SaaS files past vendor retention = **Customer responsibility**; Single-tenant SaaS = stronger isolation/higher cost vs. Multi-tenant = lower cost/shared infra)*.
* **5 Deployment Models:** **Public** (shared cloud) · **Private** (single-org dedicated) · **Hybrid** (Private + Public connected) · **Community** (shared by regulated peers, e.g., 4 hospitals + state health authority) · **Multicloud** (2+ public clouds).
  * **Sovereign Regions:** Dedicated in-country clouds meeting strict legal data-residency rules.
  * *Exam Trap:* **Cloud bursting** (spilling peak load from private to public) is an *elasticity behavior*, NOT a deployment model!

## 2. Virtualization Under the Hood, CPU Steal & Global Infrastructure

* **Popek & Goldberg's 3 VMM Properties (1974):** (1) **Equivalence** (guest OS behaves identically to bare metal), (2) **Resource Control / Safety** (hypervisor stays in full control of hardware), (3) **Efficiency** (most CPU instructions run natively without hypervisor traps).
* **Evolution:** `IBM CP-40` → x86 **Intel VT-x / AMD-V** hardware virtualization → **Containers** (shared host kernel via namespaces/cgroups) → **Firecracker microVMs** (VM isolation at container millisecond startup speed for Lambda/Fargate).
* **Diagnosing VM Slowness (Handout Session 2 — Exam Favorite!):**
  * **Why can low guest CPU (e.g., 15%) coexist with painfully slow app response?** Check **CPU Steal (`%st`)**! On an oversubscribed physical host, a **noisy neighbor** VM hogs physical CPU cores, so the hypervisor makes your VM wait in the vCPU scheduling queue—your guest OS looks "idle" inside while stalled outside! (Also check I/O wait and **memory ballooning** reclaiming idle guest RAM.)
* **Global Infrastructure Units:** **Region** (geographic area for data residency & pricing) → **Availability Zones (AZs)** (physically isolated data centers with independent power/cooling for fault isolation) → **Region Pairs** (Azure cross-region DR pairing) → **Local Zones / Edge Locations** (ultra-low-latency PoPs close to metro users).

## 3. Tracing a Multi-Tier Request, Response Headers, TCO/ROI & Well-Architected

```mermaid
flowchart LR
    U["Client"] --> DNS["1. DNS<br/>(Route 53)"] --> CDN["2. Edge CDN + WAF<br/>(CloudFront / Cloudflare)<br/>Headers: X-Cache, CF-RAY"]
    CDN --> LB["3. Load Balancer<br/>(L4 NLB / L7 ALB)<br/>Header: X-Amzn-Trace-Id"] --> App["4. Compute<br/>(EC2 / EKS / Lambda)"]
    App --> Cache["5. Cache<br/>(Redis)"] --> DB["6. DB (RDS)<br/>+ Async Queue (SQS)"]
```

* **Reading Response Headers to Locate a Fault (Handout Session 4):** `X-Cache: Hit from cloudfront` proves the CDN served it without touching your origin; `X-Cache: Miss` + slow latency points behind the CDN; `Via` / `CF-RAY` / `X-Amzn-Trace-Id` pinpoint the exact hop!
* **Distributed Tracing Critical Path:** A **Trace** (linked by a **Trace ID** across tiers) contains timed **Spans** linked by **Parent Span IDs**. For parallel branches, end-to-end time = $\sum\text{serial} + \max(\text{parallel})$! *(Example: `Gateway 120 + Order 180 + max(Payment 900, Inventory 350) + DB 250 = 1,450 ms` — speeding up Inventory saves `0 ms`!)*
* **TCO vs. ROI & Migration 7 Rs:** **TCO** = Direct (compute, storage, licenses) + Indirect (power, cooling, staff, migration, downtime); **ROI** = $(\text{Net Benefit}/\text{Investment})\times 100\%$. **7 Rs:** Rehost · Replatform · Repurchase · Refactor · Relocate · Retain · Retire. *Honest Cloud Economics:* Cheaper for variable/spiky loads, dearer for flat 100%-utilized owned capacity.
* **AWS Well-Architected 6 Pillars (vs. Azure 5):** Operational Excellence · Security · Reliability · Performance Efficiency · Cost Optimization · Sustainability *(pillars intentionally trade off—always obey the final discriminator word in exam stems!)*.

### Tri-Cloud Parity Matrix (Learn Every Row!)

| Concept | AWS | Microsoft Azure | Google Cloud (GCP) |
| :--- | :--- | :--- | :--- |
| **VMs / Autoscale** | EC2 / ASG | Virtual Machines / VMSS | Compute Engine / MIG |
| **K8s / Serverless Cont.** | EKS / ECS Fargate | AKS / Container Apps | GKE / Cloud Run |
| **Functions / Batch** | Lambda / AWS Batch | Azure Functions / Azure Batch | Cloud Run Functions / Cloud Batch |
| **Right-Sizing Advisor** | Compute Optimizer | Azure Advisor | Cloud Recommender |
| **Virtual Network** | VPC (Regional) | VNet (Regional) | VPC (**Global**) |
| **L4 / L7 Load Balancer** | NLB / ALB | Azure LB / App Gateway | Network LB / Application LB |
| **DNS / CDN** | Route 53 / CloudFront | Azure DNS / Front Door & CDN | Cloud DNS / Cloud CDN |
| **Private Dedicated Link** | Direct Connect | ExpressRoute | Cloud Interconnect |

---

# CO2 · Module M2: Compute Sizing, Containers, Serverless & FinOps (15 Marks)

## 1. Sizing Is Arithmetic: Machine Families, `p95` Planning & 3-AZ `N+1`

* **Machine Families by vCPU:RAM Ratio:** `m7i` General (`1:4`) · `c7i` Compute (`1:2`) · `r7i` Memory (`1:8+`, Redis/DBs) · `i4i` Storage (local NVMe IOPS) · `p5`/`g5` Accelerated (GPUs).
* **Affinity vs. Anti-Affinity:** *Affinity* packs chatty VMs on the same host/AZ for lowest latency; *Anti-Affinity* spreads replicas across racks/AZs so one hardware failure doesn't kill the app.
* **Percentile-Based Capacity Planning (`p95` vs. Avg vs. Peak — Handout Session 5!):**
  * Sizing on **average** CPU (e.g., 35%) crashes during every busy evening!
  * Sizing on the single **1-second annual peak** wastes 60% of your budget sitting idle!
  * Sizing on **`p95` utilization** (sort 20 hourly samples ascending → pick the 19th value = 95th percentile) right-sizes steady capacity cleanly while autoscaling absorbs rare bursts.
* **3-AZ `N+1` Availability Formula:** If an API peaks at `2,400 RPS` and each `c7i.xlarge` safely handles `600 RPS`:
  1. Active needed = $\lceil 2400 / 600 \rceil = \mathbf{4}$ instances.
  2. To survive losing **1 full AZ**, the remaining **2 AZs** must hold all 4 → `per_AZ = ceil(4 / 2) = 2` → **Total = `3 × 2 = 6` instances**!

## 2. Autoscaling Policies, Warm-Up Failure & Compute Trade-Offs

* **4 Autoscaling Policies:** **Target Tracking** (keep CPU ≈ 60% — simplest default), **Step Scaling** (add +2 at 70%, +6 at 90%), **Scheduled** (scale up at 8:55 AM before 9:00 AM exam login!), **Predictive** (ML forecast from historical cycles).
* **Why Reactive Scaling Fails (Handout Session 5 & Break-Fix 2!):** If traffic jumps 5× in **60 seconds**, but your EC2 instance takes **3 minutes to boot and warm up**, target-tracking scaling arrives *after* the site already crashed! Fix: pre-warm via **Scheduled/Predictive scaling**, use faster **containers/Fargate**, or keep warm buffer headroom. Also check: **ASG `max_size`**, **account vCPU quotas**, **subnet IP exhaustion**, and **stateless sessions** (move local sessions to Redis!).
* **VMs vs. Containers vs. Serverless (Handout Session 7):**
  * **VMs:** Full OS isolation, minutes to boot, legacy/stateful apps.
  * **Containers / K8s:** Shared kernel, seconds to boot, dense microservices, portable CI/CD.
  * **Serverless Functions (`Lambda`):** Millisecond burst scaling & scale-to-zero, **but** watch **cold starts** (heavy packages, JVM/Python init, VPC ENI), execution **timeout limits** (15 min max on AWS Lambda), concurrency caps, and no local state. *Cold-start fixes:* **Provisioned Concurrency**, slim deployment bundles, and **initializing DB/SDK clients outside the handler**!

## 3. Purchasing Models & The FinOps Savings Plan Trap

* **On-Demand:** Zero commitment, highest price (spiky/unknown loads).
* **Commitment Discounts (`Savings Plans` / `RIs` / `CUDs`, 1–3 yr, 20–70% off):** Best for steady baseline! Balance **overcommitment** (paying for unused committed hours) vs. **undercommitment** (paying full on-demand rates). **Instance Size Flexibility (ISF)** lets two `m5.large` regional RIs automatically cover one `m5.xlarge`.
  * **FinOps Allocation Trap (*Cloud FinOps*):** A Compute Savings Plan applies inside its **purchasing account first**—if placed in an account running both EC2 (up to **75% off**) and Lambda (only **~17% off**), it can get wasted on low-discount Lambda instead of flowing to high-discount EC2 in another account!
* **Spot / Preemptible (Up to 90% Off):** Unused capacity reclaimable with **~2-minute warning** → strictly for stateless, checkpointed batch/CI/ML jobs!

---

# CO3 · Module M3: Cloud Networking — VPC, Filters, LB & Diagnostics (15 Marks)

## 1. VPC Address Planning, Reserved IPs, Subnets & Endpoints

```mermaid
flowchart TD
    Net["Internet"] --> IGW["Internet Gateway (IGW)"]
    subgraph VPC["VPC (10.40.0.0/16) — Non-overlapping CIDR!"]
        subgraph Pub["Public Subnet (10.40.1.0/24 · AZ-a)<br/>Route: 0.0.0.0/0 → IGW"]
            ALB["L7 Application Load Balancer"]
            NAT["NAT Gateway (Elastic IP)"]
        end
        subgraph Priv["Private App Subnet (10.40.11.0/24 · AZ-a)<br/>Routes: 0.0.0.0/0 → NAT GW | S3 → Gateway Endpoint"]
            App["EC2 / ECS App<br/>(SG: Allow ONLY from ALB-SG)"]
        end
        subgraph DB["Private DB Subnet (10.40.21.0/24 · AZ-a)"]
            RDS["RDS Multi-AZ<br/>(SG: Allow ONLY from App-SG)"]
        end
    end
    IGW --> ALB --> App --> RDS
    App -->|OS patches| NAT --> IGW
    App -->|"S3 Reads ($0 NAT fee!)"| EP["S3 Gateway VPC Endpoint<br/>(Free AWS Backbone!)"]
```

* **VPC Math Rules:** **1 Subnet = strictly 1 AZ** (span ≥ 2 AZs for HA). **AWS reserves 5 IPs per subnet** (`.0` net, `.1` router, `.2` DNS, `.3` future, `.255` broadcast) → usable = $2^{32-n} - 5$: **`/24` = 251**, **`/25` = 123**, **`/26` = 59**, **`/27` = 27**, **`/28` = 11**.
* **Non-Overlapping CIDRs:** Two VPCs both using `10.0.0.0/16` **cannot** connect over VPC Peering, VPN, or Transit Gateway without re-addressing, NAT, or PrivateLink!
* **VPC Endpoints (Security + Bill Saver):** **Gateway Endpoints (S3 & DynamoDB)** are **free** route-table entries keeping traffic off NAT Gateways ($0 NAT per-GB processing fee!). **Interface Endpoints (PrivateLink)** place a private ENI inside your subnet for other AWS/SaaS APIs.

## 2. Security Groups vs. Network ACLs & The Tri-Cloud Trap

| Cloud Control | Statefulness | Scope & Rules | Exam Trap! |
| :--- | :--- | :--- | :--- |
| **AWS Security Group (SG)** | **Stateful** (auto-allows replies) | **ENI/instance-level** · **Allow-only** · evaluates **all rules** · accepts CIDR or **other SG IDs** | Cannot explicitly block one bad IP CIDR! |
| **AWS Network ACL (NACL)** | **Stateless** (**must allow return!**) | **Subnet-level** · **Allow + Explicit Deny** · ascending **first-match-wins** · **CIDRs only** | **Return-Rule Trap:** Allowing only In+Out TCP 443 drops replies to client's ephemeral port (`1024–65535`)! |
| **Azure NSG** | **Stateful** | Subnet / NIC · priority Allow/Deny | **NOT** a stateless NACL clone! |
| **GCP VPC Firewall** | **Stateful** | VM interfaces via network tags / service accounts | **NOT** a stateless NACL clone! |

## 3. Load Balancers, DNS Failover Bound & The 4-Step Diagnostic Toolkit

* **L4 (NLB) vs. L7 (ALB / Cloudflare Edge):** NLB = TCP/UDP, static IP, ultra-low latency, preserves client IP. ALB / Cloudflare L7 = HTTP host/path/header routing, TLS termination, WAF/DDoS, instant proxied edge failover!
* **Worst-Case DNS Failover Lower Bound (Handout Session 10 & Cloudflare Docs):**
  $$\text{Worst-Case DNS Failover Time} \ge (\text{Health Check Interval} \times \text{Unhealthy Threshold}) + \text{DNS Record TTL}$$
  *(Always measure DNS failover from a **client**, never the AWS console—downstream resolvers cache old records for the full TTL!)*
* **Four-Step Fault Localization (`resolve → route → reach → respond` — Handout Session 11):**
  1. **Resolve (`dig` / `nslookup`):** Did DNS return the right IP? (Check Public vs. Private Hosted Zones & TTL.)
  2. **Route (`ip route` / Route Table):** Does the subnet route to IGW / NAT / Endpoint with no CIDR overlap?
  3. **Reach (`nc -zv` / `telnet` + VPC Flow Logs + AWS Reachability Analyzer):**
     * **`Connection refused`** = packets **arrived** at the host and the OS/app rejected the port (SG/NACL/routing worked!).
     * **`Timeout`** = packets vanished silently (**SG, NACL return-rule trap, or missing route!**).
  4. **Respond (`curl -v` / `aws s3 ls`):** **`AccessDenied`** = IAM/bucket policy error; **`timeout`** = network/route/SG/endpoint error!

---

# KL University Official Solved Scenario Bank (CO1–CO3 · 3 × 15M Blueprint)

### Q1 · CO1 Solved Scenarios (from `CO1_Cloud_Foundations-Notes (1).pdf` & Handout)
1. **CapEx vs. Cloud Breakeven:** Server `$250,000` + `$0.60/hr` vs. Cloud `$30.60/hr` (`730 h/mo`):
   * **24h/day:** Net premium `$30.00/hr` $\implies \frac{250,000}{30} = \mathbf{8,333.3\text{ hrs}} = \mathbf{11.42\text{ months}}$.
   * **12h/day (cloud stopped 12h):** `365 active h/mo` → **`22.83 months`** *(or `23.3 months` if on-prem pays `$14.40/day` 24/7 vs. cloud `$367.20/day`)*.
2. **4-Year TCO Crossover:** On-prem `$1.2M/yr` vs. Cloud `$0.9M/yr + $0.6M` migration: Yr1 `$1.2M vs $1.5M`, Yr2 `$2.4M vs $2.4M` (breakeven), **Yr3 `$3.6M vs $3.3M` (Cloud cheaper from Year 3!)**.
3. **Trace Critical Path & Break-Fix 1:** `Gateway 120 + Order 180 + max(Payment 900, Inventory 350) + DB 250 = 1,450 ms` (critical path `Gateway→Order→Payment→DB`). Unpatched EC2 breach = Customer IaaS fault (fix: SSM Patch Manager, golden AMIs, least-privilege SGs, Inspector+GuardDuty).

### Q2 · CO2 Scenario (15M): *"Break-Fix 2 — It Will Not Scale"* + FinOps SP Trap
* **(a) [5M · BTL3]:** `2,400 RPS / 600 RPS = 4` active → 3 AZs surviving 1 AZ loss means 2 AZs hold all 4 → `per_AZ = 2` → **6 total instances** (`3 × 2`).
* **(b) [6M · BTL4]:** ASG stalled at 2 instances during burst → check `max_size`/vCPU quotas, warm-up > ramp time, subnet IP exhaustion, stateful local sessions (move to Redis); fix Lambda cold starts via provisioned concurrency, slim packages, and DB init outside handler.
* **(c) [4M · BTL5]:** Move Compute SP out of the Lambda-heavy account so it covers high-discount EC2 (up to 75%) before ~17% Lambda; move async batch jobs to **Spot** (90% off, checkpointed).

### Q3 · CO3 Solved Scenarios (`CO 3 PPT -updated.pptx` & NetLab)
1. **CIDR Overlap (`10.0.0.0/16`):** `10.0.1.0/25` (123 usable), `10.0.1.128/25`, `10.0.2.0/26` (`.0–.63`, 59 usable), `10.0.2.32/27` (`.32–.63`) → **S3 & S4 OVERLAP!** Move S4 to `10.0.2.64/27`.
2. **500 GB/mo S3 + Checkout NACL Timeout + DB Isolation:** 2-AZ public/private VPC + free **S3 Gateway Endpoint** ($0 NAT fees) + allow **Outbound TCP `1024–65535`** on stateless NACL to fix checkout timeout + chain DB SG strictly from `App-SG` ID + note Azure NSGs/GCP Firewalls are stateful!
