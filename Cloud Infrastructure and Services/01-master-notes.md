# Cloud Infrastructure and Services — Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Who This Guide Is Written For:** Anyone starting from absolute zero. Every single session from the official KL University Course Handout (**Lecture Sessions 1–12 & Break-Fix Labs 1–2**) is explained in plain English with everyday analogies, native GitHub **Mermaid & ASCII visuals**, tri-cloud equivalence tables (AWS / Azure / GCP), step-by-step worked numericals, and full **15-mark scenario playbooks** for the **Fri, Dec 18, 2026 Mid-Term Examination** (90 min · 45 marks · 3 × 15M).
>
> **🔥 Faculty High-Priority Topics (Explained in Full Depth Below):**
> * **CO1:** Service Models · Deployment Models · Total Cost of Ownership (TCO) · Shared Responsibility
> * **CO2:** Auto-Scaling · Serverless Computing · Purchasing Models
> * **CO3:** CIDR · Subnetting Problems · Load Balancing · Network ACL (NACL) · DNS

---

## Handout & Faculty-Priority Coverage Map

| CO | 🔥 High-Priority Faculty Topics (Deep-Dive Sections) | Supporting Handout Topics (Also Included) |
| :--- | :--- | :--- |
| **CO1** *(L1–L4)* | **[1. Service Models](#1--cloud-service-models-iaas-paas-saas-faas--caas)** · **[2. Shared Responsibility](#2--shared-responsibility-model-security-of-vs-in-the-cloud)** · **[3. Deployment Models](#3--cloud-deployment-models-public-private-hybrid-community-multi-cloud)** · **[4. Total Cost of Ownership (TCO)](#4--total-cost-of-ownership-tco--breakeven-math)** | NIST 5 traits · Virtualization, Popek–Goldberg & CPU Steal (`%st`) · Global Infra · Distributed Tracing & Headers · Well-Architected 6 Pillars · Migration 7 Rs · Tri-Cloud Parity |
| **CO2** *(L5–L8)* | **[1. Auto-Scaling](#1--auto-scaling-policies-warm-up-trap--cascading-failures)** · **[2. Serverless Computing](#2--serverless-computing-faas--cold-starts--honest-limits)** · **[3. Purchasing Models](#3--cloud-purchasing-models--finops-discount-traps)** | Machine Families (`vCPU:RAM`) · Affinity vs. Anti-Affinity · `p95` Capacity Planning · 3-AZ `N+1` Sizing Arithmetic · Break-Fix 2 (*It Will Not Scale*) |
| **CO3** *(L9–L12)* | **[1. CIDR](#1--cidr-notation-binary-math--tri-cloud-ip-reservations)** · **[2. Subnetting Problems](#2--worked-subnetting-problems-step-by-step-without-a-calculator)** · **[3. Network ACL (NACL)](#3--network-acls-nacl-vs-security-groups--the-return-rule-trap)** · **[4. Load Balancing](#4--load-balancing-alb-nlb-gwlb-clb--health-checks)** · **[5. DNS](#5--dns-route-53-routing-policies-ttl--failover-math)** | VPC Architecture (IGW, NAT GW, S3/DynamoDB Gateway vs. Interface Endpoints) · Tri-Cloud Filtering Trap (Azure NSG & GCP Firewall) · `resolve → route → reach → respond` Diagnostics |

---

# CO1 · Module M1: Cloud Foundations, TCO & Shared Responsibility (15 Marks)

## 1. 🔥 Cloud Service Models (IaaS, PaaS, SaaS, FaaS & CaaS)

**The Pizza Analogy (Straight from Faculty Notes):** Think of ways to eat pizza for dinner—each step trades control for convenience:
* **On-Premises** = Make pizza from scratch (buy dough, oven, gas, table, cook, wash dishes).
* **IaaS** = Buy a take-and-bake pizza (shop makes the base; you provide the oven, baking, and table).
* **PaaS** = Order pizza delivery (shop bakes it; you set the table and serve drinks).
* **SaaS** = Dine at a restaurant (restaurant handles kitchen, table, dishes; you just show up and eat).
* **CaaS** = Food-court kitchen pods (provider runs building & orchestration; you bring pre-packed container kitchens).
* **FaaS (Serverless)** = Pay strictly per slice eaten—zero kitchen, zero idle oven!

```mermaid
flowchart LR
    OnPrem["On-Premises<br/>(Max Control · Max Ops)"] --> IaaS["IaaS<br/>EC2 / Azure VM / GCE"]
    IaaS --> CaaS["CaaS<br/>EKS / AKS / GKE"]
    CaaS --> PaaS["PaaS<br/>Beanstalk / App Service / RDS"]
    PaaS --> FaaS["FaaS (Serverless)<br/>Lambda / Cloud Run Func"]
    FaaS --> SaaS["SaaS<br/>M365 / Workspace / CRM<br/>(Min Control · Min Ops)"]
```

| Dimension | **IaaS** *(Infrastructure)* | **CaaS** *(Containers)* | **PaaS** *(Platform)* | **FaaS** *(Serverless)* | **SaaS** *(Software)* |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **What You Get** | Virtualized servers, storage, VPC networking | Provider-managed Kubernetes / container orchestration | Managed runtime, OS, DBs, CI/CD & scaling | Event-driven function execution (scale-to-zero) | Complete ready-to-use software via browser/API |
| **Customer Control** | **High** (OS, runtime, firewall, app, data) | **High-Moderate** (container images, pods, cluster RBAC) | **Moderate** (app code, config, data) | **Low-Moderate** (function code, triggers, IAM) | **Minimal** (user roles, settings, data governance) |
| **Who Patches OS?** | **Customer** | Shared (provider: control plane; customer: container image) | **Provider** | **Provider** | **Provider** |
| **Billing Unit** | Per instance-hour, GB-month, GB egress | Per node/vCPU-hour or pod vCPU-sec (Fargate) | Per app instance, request, or DB-hour | Per invocation + GB-second of execution | Per user/seat/month or transaction |
| **Examples** | AWS EC2, Azure VM, GCP Compute Engine | AWS EKS, Azure AKS, GCP GKE | Elastic Beanstalk, Azure App Service, RDS | AWS Lambda, Azure Functions, Cloud Run Func | Microsoft 365, Google Workspace, Salesforce |

* **Single-Tenant vs. Multi-Tenant SaaS:** *Single-tenant* dedicates an isolated instance per customer (stronger isolation, custom upgrades, higher cost); *Multi-tenant* shares infra with logical isolation (lower cost, vendor-controlled upgrades).
* **NIST 5 Essential Characteristics (SP 800-145):** On-demand self-service · Broad network access · Resource pooling · Rapid elasticity · Measured service.

---

## 2. 🔥 Shared Responsibility Model (Security *of* vs. *in* the Cloud)

**The Golden Rule:** The **demarcation line shifts** from IaaS → PaaS → SaaS, **but Customer Data, User Access (IAM), and Endpoints ALWAYS belong to the Customer!**

```text
Layer                   │ On-Prem  │   IaaS   │   CaaS   │   PaaS   │   SaaS
────────────────────────┼──────────┼──────────┼──────────┼──────────┼──────────
Customer Data & Access  │ CUSTOMER │ CUSTOMER │ CUSTOMER │ CUSTOMER │ CUSTOMER
Application Code        │ CUSTOMER │ CUSTOMER │ CUSTOMER │ CUSTOMER │ Provider
Container Image/Runtime │ CUSTOMER │ CUSTOMER │ CUSTOMER │ Provider │ Provider
Guest OS & Patching     │ CUSTOMER │ CUSTOMER │ Shared   │ Provider │ Provider
Network Firewall / SGs  │ CUSTOMER │ CUSTOMER │ Shared   │ Shared   │ Provider
Hypervisor & Virtualiz. │ CUSTOMER │ Provider │ Provider │ Provider │ Provider
Physical DC & Hardware  │ CUSTOMER │ Provider │ Provider │ Provider │ Provider
```

* **Security *OF* the Cloud (Provider):** Physical data-center security, power/cooling, server hardware, network fabric, hypervisor, and managed foundations.
* **Security *IN* the Cloud (Customer):** Data classification & encryption, IAM users/roles/MFA, SGs/NACLs, guest OS patching (on IaaS), app code, and endpoints.

### Operational Responsibility Matrix for One IaaS Workload (Faculty Table 1.46)

| Operational Task | Application Team | Cloud Platform Team | Cloud Provider (CSP) |
| :--- | :--- | :--- | :--- |
| **Guest OS Patching (monthly baseline)** | Consulted | **Responsible** | Not involved |
| **Data Backup & Scheduled Restore Testing** | **Accountable** | **Responsible** | Not involved |
| **Security Group & NACL Firewall Rules** | Consulted | **Responsible** | Not involved |
| **Hypervisor & Physical Host Hardware** | Informed | Informed | **Responsible** |
| **Application Code Deployment** | **Responsible** | Consulted | Not involved |

> **Exam Break-Fix Traps:** (1) **Unpatched EC2 OS Breach** = 100% **Customer's fault** (fix with SSM Patch Manager, golden AMIs, least-privilege SGs, Inspector + GuardDuty). (2) **Deleted SaaS Files Past Retention** = **Customer's responsibility** (data ownership stays with customer even on SaaS!).

---

## 3. 🔥 Cloud Deployment Models (Public, Private, Hybrid, Community, Multi-Cloud)

**The "Places to Stay" Analogy:** **Public** = Hotel · **Private** = Own House · **Community** = Gated Housing Society (shared security/rules) · **Hybrid** = Own House + Hotel Rooms for Wedding Guests · **Multi-Cloud** = Multiple Hotel Chains.

| Deployment Model | Ownership & Access | Pros | Cons | Classic Exam Scenario |
| :--- | :--- | :--- | :--- | :--- |
| **Public Cloud** *(AWS, Azure, GCP)* | CSP owns & operates; multi-tenant | Zero CapEx, massive elasticity, global scale | Less hardware control, recurring OpEx | Startup launching e-commerce with unpredictable spikes |
| **Private Cloud** *(On-prem / Hosted)* | Single organization exclusively | Max control, strict isolation/compliance | High upfront CapEx & hardware refresh | Defense agency or bank core ledger |
| **Hybrid Cloud** *(Private + Public)* | Private core + public cloud connected | Keep sensitive data on-prem; scale web tiers in cloud | Complex networking (non-overlapping CIDRs!), dual ops | Hospital keeping EHR on-prem + portal in AWS |
| **Community Cloud** | Shared by peers with identical regulation | Splits cost while keeping shared compliance | Shared governance friction | 4 hospitals + state health ministry sharing health cloud |
| **Multi-Cloud** *(2+ Public CSPs)* | Multiple independent public CSPs | Avoids lock-in, best-of-breed services | Cross-cloud egress fees, dual skillsets | Production on AWS + AI analytics on GCP |

* **Sovereign Regions:** Dedicated in-country regions meeting strict legal data-residency rules.
* **Classic Traps:** An org can be **both Hybrid and Multi-Cloud**; **Cloud Bursting** is an *elasticity behavior inside Hybrid Cloud*, **NOT** a 6th deployment model!

---

## 4. 🔥 Total Cost of Ownership (TCO) & Breakeven Math

```mermaid
flowchart TD
    TCO["Total Cost of Ownership (TCO)"] --> Dir["Direct (Tangible) Costs<br/>• Server hardware / EC2 & storage bills<br/>• Software & OS licenses<br/>• Power, cooling, rack space & cloud egress/NAT fees"]
    TCO --> Ind["Indirect (Hidden) Costs<br/>• Downtime/outage revenue loss<br/>• Staff hours spent patching & racking<br/>• Migration engineering & slow time-to-market"]
```

$$\text{Breakeven Hours} = \frac{\text{Upfront CapEx}}{\text{Cloud Hourly Rate} - \text{On-Prem Running Cost/hr}}, \qquad \text{ROI (\%)} = \frac{\text{Net Benefit}}{\text{Total Investment}} \times 100$$

* **Honest Cloud Economics:** **Cloud wins** for variable, spiky, or low-utilization workloads (e.g., 22% utilization, exam portals) OR when a hardware refresh is due next year; **On-Prem wins** for flat 100%-utilized, already-owned 24/7 capacity.
* **Worked TCO Numericals:**
  1. **CapEx Breakeven (`$250k` server + `$0.60/hr` power vs. `$30.60/hr` cloud, `730 h/mo`):**
     * **24h/day:** Net premium `$30.00/hr` → `250,000 / 30 = 8,333.3 hrs` = **`11.42 months`**.
     * **12h/day (cloud stopped 12h):** `365 active h/mo` → **`22.83 months`** *(or `23.3 months` if on-prem burns `$14.40/day` 24/7 vs. cloud `$367.20/day`)*.
  2. **4-Year TCO Crossover:** On-prem `$1.2M/yr` vs. Cloud `$0.9M/yr + $0.6M` migration: Yr1 `$1.2M vs $1.5M` · Yr2 `$2.4M vs $2.4M` (breakeven) · **Yr3 `$3.6M vs $3.3M` (Cloud wins from Year 3!)** · Yr4 `$4.8M vs $4.2M`.

---

## 5. Supporting CO1 Handout Essentials

* **Virtualization & CPU Steal (`%st`):** Popek–Goldberg 3 VMM properties: **Equivalence, Resource Control, Efficiency**. Timeline: `IBM CP-40 → x86 VT-x/AMD-V → Containers → Firecracker`. Low guest CPU (15%) + slow app = **CPU Steal (`%st`)** from a **noisy neighbor** on an oversubscribed physical host (or memory ballooning).
* **Global Infra & Tracing:** Region → AZs → Region Pairs (Azure) → Local/Edge Zones. HTTP headers (`X-Cache: Hit/Miss`, `CF-RAY`, `X-Amzn-Trace-Id`) + distributed tracing (`Trace ID`, `Parent Span ID`): parallel critical path = $\sum\text{serial} + \max(\text{parallel})$ (`120 + 180 + max(900, 350) + 250 = 1,450 ms`).
* **AWS Well-Architected 6 Pillars** *(Azure has 5)*: Operational Excellence · Security · Reliability · Performance Efficiency · Cost Optimization · Sustainability *(trade off by design—read the final discriminator word!)*. **7 Rs:** Rehost · Replatform · Repurchase · Refactor · Relocate · Retain · Retire.

| Primitive | AWS | Microsoft Azure | Google Cloud (GCP) |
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

# CO2 · Module M2: Auto-Scaling, Serverless & Purchasing Models (15 Marks)

## 1. 🔥 Auto-Scaling (Policies, Warm-Up Trap & Cascading Failures)

Horizontal scaling (**Auto Scaling Groups**) requires **stateless** app tiers (externalize sessions to Redis/DynamoDB) and defines `Min / Desired / Max` capacity bounds.

| Policy Type | How It Works (Verified vs. AWS EC2 Auto Scaling Docs) | Best Real-World Use Case |
| :--- | :--- | :--- |
| **1. Target Tracking** *(Default!)* | Holds a metric at a target (e.g., CPU `50%`). **Availability-first:** scales out if *any* policy triggers (rounds fractional instances UP: `+1.5 → +2`); scales in gradually only if *all* policies agree. Watch `INSUFFICIENT_DATA` stalling! | General web/API tiers with gradual traffic changes |
| **2. Step Scaling** | Adds custom capacity steps at explicit alarm thresholds (`+2` at 70%, `+6` at 90%) | Fine-grained control over aggressive scale jumps |
| **3. Scheduled Scaling** | Launches capacity on a fixed clock (e.g., 8:55 AM before 9:00 AM results!) | **Known calendar spikes** (exam results, market open, flash sales) |
| **4. Predictive Scaling** | ML on **≥ 1 day of historical traffic** pre-warms instances before repeating waves | **Repeating daily/weekly cycles** where boot time is slow |

```mermaid
flowchart LR
    Spike["Traffic jumps 5× in 60 sec<br/>(Ramp = 1 min)"] --> React{"Reactive Policy?<br/>(Warm-up = 3 min)"}
    React -- "Warm-up > Ramp!" --> Crash["Fails! New VMs boot AFTER<br/>existing fleet crashes!"]
    React -- "Fix: Pre-position capacity" --> Win["Scheduled / Predictive Scaling,<br/>EC2 Warm Pool, or Pre-baked AMI"]
```

* **Golden Discriminator:** When **warm-up > workload ramp**, **no reactive policy can win** → use Scheduled/Predictive scaling, Warm Pool, or pre-baked AMI/containers!
* **Holiday-Return Cascading Outage:** Deep dependency health checks fail during morning saturation → ASG kills healthy instances → provisioning bottlenecks! Fix: shallow liveness checks + safe `Min` floor.
* **Break-Fix 2 (*"It Will Not Scale"* — 5 Checks):** `Max` capacity / vCPU quota hit · warm-up > ramp · **subnet IP exhaustion** · health-check replacement loop · stateful local sessions.

---

## 2. 🔥 Serverless Computing (FaaS, Cold Starts & Honest Limits)

Runs pure code inside fast **Firecracker microVMs** on events (`AWS Lambda`, `Azure Functions`, `Cloud Run Functions`), **scales to zero (`$0` idle)**, bills per invocation + GB-second.
* **5 Honest Limits:** (1) **Cold starts** (worst: big deployment packages, heavy runtimes like JVM, VPC ENI init), (2) **Timeout ceiling** (**15 min** max on AWS Lambda), (3) **Concurrency quotas**, (4) **Payload caps** (6 MB sync on Lambda), (5) **Stateless** (externalize state to DynamoDB/S3/Redis).
* **3 Cold-Start Mitigations:** (1) **Provisioned Concurrency**, (2) **Slim deployment packages**, (3) **Move DB/SDK initialization outside the handler** (global scope reused across warm invocations!).

---

## 3. 🔥 Cloud Purchasing Models & FinOps Discount Traps

| Purchasing Model | Discount | Commitment | Interruption Risk | Ideal Workload Match |
| :--- | :--- | :--- | :--- | :--- |
| **On-Demand** | **0%** (List) | None | None | Unpredictable spikes, short-term dev/test |
| **Reserved Instances (RIs)** | **Up to ~72%** | 1- or 3-yr **resource units** (Regional ISF: two `m5.large` = one `m5.xlarge`) | None | Steady 24/7 known baseline (e.g., RDS or fixed EC2) |
| **Savings Plans / GCP CUDs** | **Up to ~66–72%** | 1- or 3-yr **monetary `$/hr`** (Compute SP flexes across families/Fargate/Lambda; GCP CUDs cover vCPU+RAM) | None | Evolving steady baseline across instance types |
| **Spot / Preemptible** | **Up to 90% off!** | None (spare capacity) | **High** (~2-min reclaim!) | Stateless, checkpointed batch/ML/CI (e.g., 4 hr/day batch!) |
| **Dedicated Hosts** | Premium | Dedicated physical server | None | Compliance or **BYOL** per-socket/core licenses |

* **FinOps Traps:**
  * **Reservation Vacancy:** Never buy RIs/SPs for a **4 hr/day** batch job (pays for 20 empty hours/day → use **Spot**!).
  * **Amortized Cost:** Spreads upfront RI/SP payments evenly per hour across the term.
  * **🔥 Compute SP Account-Affinity Trap:** A Compute SP applies inside its **purchasing account first**—don't let low-discount **Lambda (~17%)** eat commitment meant for steady **EC2 (up to 75%)** in another member account!
* **Supporting CO2 Math:** Machine families (`m7i` 1:4, `c7i` 1:2, `r7i` 1:8+, `i4i` NVMe, `p5/g5` GPU); **Affinity** vs. **Anti-Affinity**; **`p95` capacity planning** (19th of 20 sorted hourly samples); **3-AZ `N+1`:** `per_AZ = ceil(active/2)`, `total = 3 × per_AZ` (`2400/600=4 → 2/AZ → 6 total`).

---

# CO3 · Module M3: CIDR, Subnetting, Load Balancing, NACL & DNS (15 Marks)

## 1. 🔥 CIDR Notation, Binary Math & Tri-Cloud IP Reservations

* **Private RFC 1918 Ranges:** `10.0.0.0/8` · `172.16.0.0/12` · `192.168.0.0/16`.
* **Formulas:** $H = 32 - P$, Total $= 2^H$, Traditional Usable $= 2^H - 2$, **AWS / Azure Usable $= 2^H - 5$**, **GCP Usable $= 2^H - 4$**.
* **AWS 5 Reserved IPs per Subnet** (e.g., `10.0.1.0/24`): `.0` Network · `.1` VPC Router · `.2` AWS DNS Resolver · `.3` Future Use · `.255` Broadcast.

### Verified Tri-Cloud CIDR & Minimum Subnet Size Table (AWS vs. Azure vs. GCP)

| CIDR Prefix | Subnet Mask | Host Bits ($H$) | Total IPs ($2^H$) | Trad. ($2^H-2$) | **AWS ($2^H-5$ · Min `/28`)** | **Azure ($2^H-5$ · Min `/29`)** | **GCP ($2^H-4$ · Min `/29`)** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`/24`** | `255.255.255.0` | 8 | **256** | 254 | **251** | **251** | **252** |
| **`/25`** | `255.255.255.128` | 7 | **128** | 126 | **123** | **123** | **124** |
| **`/26`** | `255.255.255.192` | 6 | **64** | 62 | **59** | **59** | **60** |
| **`/27`** | `255.255.255.224` | 5 | **32** | 30 | **27** | **27** | **28** |
| **`/28`** | `255.255.255.240` | 4 | **16** | 14 | **11** *(AWS minimum!)* | **11** | **12** |
| **`/29`** | `255.255.255.248` | 3 | **8** | 6 | **Rejected by AWS!** *(min `/28`)* | **3** *(Azure min)* | **4** *(GCP min)* |
| **`/30`** | `255.255.255.252` | 2 | **4** | 2 | **Rejected by AWS!** | **Rejected** | **Rejected** |

> **Verified Exam Detail (AWS VPC Docs):** AWS VPC CIDR blocks and subnets MUST be between **`/16` and `/28`**—AWS **rejects `/29` and `/30` outright!** (GCP reserves only **4 IPs**: `.0` network, `.1` default gateway, second-to-last `.254`, and broadcast `.255`.)
> **Mental-Math Mask Shortcut:** Last octet of Subnet Mask $= 256 - \text{Total IPs}$ (e.g., `/26`: `256 - 64 = 192` → `255.255.255.192`).

---

## 2. 🔥 Worked Subnetting Problems (Step-by-Step Without a Calculator)

### Problem 1 — Full Subnet Breakdown & Overlap Fix (`CO 3 PPT -updated.pptx`)
Given VPC `10.0.0.0/16`: `S1 = 10.0.1.0/25`, `S2 = 10.0.1.128/25`, `S3 = 10.0.2.0/26`, `S4 = 10.0.2.32/27`.

| Subnet | CIDR | Mask | Total | Trad. / AWS Usable | Full Range | First → Last Usable *(AWS)* | Broadcast | Status |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| **S1** | `10.0.1.0/25` | `.128` | 128 | 126 / **123** | `.0 – .127` | `.4 → .126` *(Trad `.1–.126`)* | `10.0.1.127` | OK |
| **S2** | `10.0.1.128/25` | `.128` | 128 | 126 / **123** | `.128 – .255` | `.132 → .254` *(Trad `.129–.254`)* | `10.0.1.255` | OK |
| **S3** | `10.0.2.0/26` | `.192` | 64 | 62 / **59** | `.0 – .63` | `.4 → .62` | `10.0.2.63` | **CONFLICT!** |
| **S4** | `10.0.2.32/27` | `.224` | 32 | 30 / **27** | `.32 – .63` | `.36 → .62` | `10.0.2.63` | **OVERLAPS S3!** |

* **Fix:** Keep `S3` at `10.0.2.0/26` (`.0–.63`) and relocate **`S4` to `10.0.2.64/27`** (`.64–.95`, broadcast `.95`, 27 AWS usable).

### Problem 2 — 3-AZ VPC Design & `/28` IP Exhaustion Trap (CDIS SLM)
* **Design:** Pick non-overlapping **`10.42.0.0/16`** (avoid corporate `10.0.0.0/16`!). Allocate 9 subnets across 3 AZs: Public `/24` (`10.42.0–2.0/24`, 251 usable each), Private App `/24` (`10.42.10–12.0/24` — sized for **rolling deployments** where old + new tasks run simultaneously!), Private DB `/27` (`10.42.20–22.0/27`, 27 usable each).
* **`/28` Trap:** `/28` gives only **11 AWS usable IPs** → launching a 12th container task fails with **IP Address Scope Exhaustion** while CPU/RAM sit idle!

### Problem 3 — VLSM Inside `192.168.10.0/24` for 50, 25, and 10 AWS Hosts (Largest → Smallest)
* **50 hosts:** $2^6 - 5 = 59 \ge 50 \implies$ **`192.168.10.0/26`** (`.0–.63`).
* **25 hosts:** $2^5 - 5 = 27 \ge 25 \implies$ **`192.168.10.64/27`** (`.64–.95`).
* **10 hosts:** $2^4 - 5 = 11 \ge 10 \implies$ **`192.168.10.96/28`** (`.96–.111`). (`144` IPs free: `.112–.255`.)

---

## 3. 🔥 Network ACLs (NACL) vs. Security Groups & The Return-Rule Trap

```mermaid
flowchart LR
    User["Browser<br/>198.51.100.25 : 51514"] -->|"1. Request → Dest Port 443<br/>Inbound NACL Rule 100: ALLOW 443"| Web["Web Server<br/>10.40.1.20 : 443"]
    Web -->|"2. Reply → Dest Port 51514!<br/>Outbound NACL MUST allow TCP 1024–65535!"| Trap{"Stateless NACL<br/>Outbound Check"}
    Trap -- "Only Outbound 443 allowed" --> Drop["DROPPED! Checkout Timeout!"]
    Trap -- "Outbound 1024–65535 allowed" --> OK["Reply Reaches Browser!"]
```

* **How NACL Evaluation Works (AWS VPC Docs):** Separate Inbound & Outbound rules numbered **`1–32766`**, evaluated strictly in **ascending numerical order — first match wins** (`* DENY ALL` at bottom). Use increments of 100 (`100, 200, 300`) so urgent `DENY` blocks fit at `50`. Default NACL = Allow all; Custom NACL = Deny all until rules added.
* **Official AWS NACL Limitations (Subtle Exam Check!):** NACLs only evaluate traffic *crossing* a subnet boundary (never intra-subnet) and **cannot filter** traffic to/from **AWS DNS Resolver (`.2`), DHCP, EC2 Instance Metadata Service (IMDS), ECS metadata, Time Sync, or the default VPC router**!

| Feature | **AWS Security Group (SG)** | **AWS Network ACL (NACL)** |
| :--- | :--- | :--- |
| **Statefulness** | **Stateful** (auto-allows replies) | **Stateless** (**Return-Rule Trap:** allow Outbound TCP `1024–65535`!) |
| **Scope & Rules** | **ENI/instance-level** · **Allow-only** · evaluates **all rules** | **Subnet-level** · **Allow + Explicit Deny** · ascending **first-match-wins** |
| **Targets & Intra-Subnet** | CIDRs **OR another SG ID** · filters intra-subnet traffic | **CIDRs only** · does NOT filter intra-subnet traffic |
| **Tri-Cloud Caveat** | **Azure NSG** & **GCP VPC Firewall** are **STATEFUL** (like AWS SGs — NOT stateless clones of AWS NACLs!) | |

---

## 4. 🔥 Load Balancing (ALB, NLB, GWLB, CLB & Health Checks)

| Load Balancer | OSI Layer | Protocols & Capabilities | Best Use Case |
| :--- | :---: | :--- | :--- |
| **ALB (Application LB)** | **L7** | HTTP/HTTPS path (`/api/*`), host, header/cookie routing; TLS termination; **AWS WAF** | Web apps, microservices, REST APIs, ECS/EKS |
| **NLB (Network LB)** | **L4** | TCP/UDP; **static/Elastic IP**; millions of RPS; ultra-low latency; **preserves client IP** | Gaming, IoT, trading, non-HTTP TCP/UDP |
| **GWLB (Gateway LB)** | **L3** | Transparent **GENEVE** routing through 3rd-party virtual firewalls / IDS / IPS | Centralized inline security inspection |
| **CLB (Classic LB)** | L4/L7 | Legacy basic HTTP/TCP balancing | Legacy EC2-Classic only (prefer ALB/NLB) |

* **Health Checks & Auto-Healing:** Target Groups probe targets via TCP port or HTTP `GET /health` (`200 OK`), automatically draining unhealthy targets across Multi-AZs and restoring them when healthy. Keep liveness checks shallow so a brief shared-DB blip doesn't trigger an unhealthy-target cascade!

---

## 5. 🔥 DNS (Route 53, Routing Policies, TTL & Failover Math)

```mermaid
flowchart LR
    B["Browser: www.app.com"] --> Rec["ISP Recursive Resolver<br/>(Caches answer for TTL seconds!)"]
    Rec -->|"Cache Miss"| R53["Route 53 Authoritative DNS<br/>(Routing Policy + Health Check)"]
    R53 -->|"Healthy IP + TTL"| Rec --> B --> Web["Healthy ALB / CloudFront"]
```

* **Hosted Zones & Records:** **Public Hosted Zone** (internet) vs. **Private Hosted Zone** (internal VPC names). Records: `A` (IPv4), `AAAA` (IPv6), `MX`, `TXT`, `NS`, `SOA`, `CNAME` (**forbidden at zone apex `app.com`!**) vs. **Route 53 `Alias`** (**allowed at zone apex**, tracks AWS ALB/CloudFront/S3 IPs automatically, free!).
* **6 Route 53 Routing Policies:** **Simple** (static, no health check) · **Weighted** (% split — canary/A-B) · **Latency** (lowest-RTT Region) · **Failover** (Active-Passive Primary/Secondary + health check) · **Geolocation** (country/continent compliance) · **Multivalue Answer** (up to 8 healthy IPs).
* **Worst-Case DNS Failover Lower Bound:**
  $$\text{Worst-Case DNS Failover Time} \ge (\text{Health Check Interval} \times \text{Unhealthy Threshold}) + \text{DNS Record TTL}$$
  *(e.g., `30 s × 3 + 300 s = 390 s` min; `TTL = 60 s → 150 s` min! Active TCP sessions don't migrate; rogue resolvers may ignore short TTLs → verify failover from a **client**, or put a **proxied L7 Load Balancer** in front for instant edge failover!)*
* **IP Works, Domain Fails:** Server/SG/NACL/routing are healthy → bug is strictly **DNS** (`A`/`Alias` record, delegation, or stale cached TTL).

---

## 6. Supporting CO3 Essentials (VPC Endpoints & 4-Command Diagnostics)

* **Public (`0.0.0.0/0 → IGW`) vs. Private (`0.0.0.0/0 → NAT GW` in public subnet).**
* **VPC Endpoints:** Free **S3 / DynamoDB Gateway Endpoint** eliminates NAT Gateway per-GB processing fees (private AWS backbone); **Interface Endpoint (PrivateLink)** adds a private ENI for other APIs.
* **4-Command Fault Localization (`resolve → route → reach → respond`):**
  1. `dig` / `nslookup` (client-side DNS & TTL) → 2. Route tables & non-overlapping CIDRs → 3. `nc -zv` + VPC Flow Logs + Reachability Analyzer (**`Connection refused`** = reached host, port closed; **`Timeout`** = silently dropped by SG/NACL/route) → 4. `curl -v` / `aws s3 ls` (**`AccessDenied`** = IAM/policy; **`timeout`** = network/endpoint).

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 Scenario (15M): College ERP Cloud Migration — Models, TCO & Shared Responsibility
* **(a) [5M · BTL3]:** `$250k` server (`$0.60/hr`) vs. `$30.60/hr` cloud (`730 h/mo`): 24/7 breakeven = `$250k / $30 = 8,333.3 hrs = 11.42 mo`; 12h/day = `22.83–23.3 mo`. Cite 3 direct + 3 indirect TCO costs proving why cloud wins for spiky 2-week exam registration.
* **(b) [6M · BTL4]:** Choose **Hybrid Cloud** (or Sovereign Public Region) combining **PaaS (RDS Multi-AZ)** + **IaaS/CaaS (EC2 ASG/Fargate)** + **SaaS (email)**; clarify *cloud bursting* is an elasticity behavior, not a 6th deployment model.
* **(c) [4M · BTL5]:** Unpatched EC2 breach = **Customer** fault (IaaS RACI: Platform team owns OS patching). Controls: SSM Patch Manager, golden AMIs, least-privilege SGs, Inspector + GuardDuty.

### Q2 · CO2 Scenario (15M): Flash-Sale Scaling Failure, Serverless Cold Starts & FinOps SP Trap
* **(a) [5M · BTL3]:** `2,400 RPS / 600 RPS = 4` active → 3 AZs surviving 1 AZ loss = `per_AZ = ceil(4/2) = 2` → **6 total instances** (`3 × 2`).
* **(b) [6M · BTL4]:** Warm-up (3 min) > ramp (1 min) defeats reactive Target Tracking → use **Scheduled Scaling** / Warm Pool / pre-baked AMI + verify `max_size`, quotas, subnet IPs, and Redis sessions. Fix Lambda cold starts with **Provisioned Concurrency**, slim bundles, and init outside handler.
* **(c) [4M · BTL5]:** Move 4 hr/day batch to **Spot** (avoid 20 hrs/day reservation vacancy!); relocate **Compute Savings Plan** out of Lambda-heavy account so high-discount EC2 (up to 75%) gets covered before ~17% Lambda.

### Q3 · CO3 Scenario (15M): Multi-AZ VPC Subnetting, NACL Checkout Failure, ALB & DNS Failover
* **(a) [5M · BTL3]:** `S3 = 10.40.2.0/26` (`.0–.63`, 59 AWS usable) collides with `S4 = 10.40.2.32/27` (`.32–.63`, 27 AWS usable) → move `S4` to `10.40.2.64/27`. Note AWS reserves 5 IPs and rejects `/29` & `/30` (min `/28`; compare Azure `/29`=3 usable & GCP 4 reserved `/29`=4 usable).
* **(b) [6M · BTL4]:** Fix stateless NACL checkout timeout by adding `Outbound Rule 100: ALLOW TCP 1024–65535` (while keeping `Rule 50: DENY` for rogue CIDR); place **L7 ALB** (`/health` + WAF) in public subnets; chain DB SG from `App-SG`; attach free **S3 Gateway VPC Endpoint** ($0 NAT fee).
* **(c) [4M · BTL5]:** Worst-case Route 53 failover (`30 s × 3 + 300 s TTL`) = **`390 s` minimum**; lower TTL to `60 s` (`150 s`) or add a **proxied L7 Edge LB (Cloudflare / Global Accelerator)** for near-instant failover.
