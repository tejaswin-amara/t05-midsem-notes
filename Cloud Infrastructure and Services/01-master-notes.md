# Cloud Infrastructure and Services — Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Who This Guide Is Written For:** Anyone starting from absolute zero. Every single session from the official KL University Course Handout (**Lecture Sessions 1–12 & Break-Fix Labs 1–2**) is explained in plain English with everyday analogies, native GitHub **Mermaid & ASCII visuals**, tri-cloud equivalence tables (AWS / Azure / GCP), step-by-step worked numericals, and full **15-mark scenario playbooks** for the **Fri, Dec 18, 2026 Mid-Term Examination** (90 min · 45 marks · 3 × 15M).
>
> **🔥 Faculty High-Priority Topics (Explained in Full Depth Below):**
> * **CO1:** Service Models · Deployment Models · Total Cost of Ownership (TCO) · Shared Responsibility
> * **CO2:** Auto-Scaling · Serverless Computing · Purchasing Models
> * **CO3:** CIDR · Subnetting Problems · Load Balancing · Network ACL (NACL) · DNS
> *(All remaining handout topics — Virtualization/CPU Steal, Distributed Tracing, Well-Architected, 7 Rs, Machine Families, `N+1` Sizing, VPC Endpoints & 4-Command Diagnostics — are also preserved in full so you are covered even if surprise questions appear!)*

---

## Handout & Faculty-Priority Coverage Map

| CO | 🔥 High-Priority Faculty Topics (Deep-Dive Sections) | Supporting Handout Topics (Also Included) |
| :--- | :--- | :--- |
| **CO1** *(L1–L4)* | **[1. Service Models](#1--cloud-service-models-iaas-paas-saas-faas--caas)** · **[2. Shared Responsibility](#2--shared-responsibility-model-security-of-vs-in-the-cloud)** · **[3. Deployment Models](#3--cloud-deployment-models-public-private-hybrid-community-multi-cloud)** · **[4. Total Cost of Ownership (TCO)](#4--total-cost-of-ownership-tco--breakeven-math)** | NIST 5 traits · Virtualization, Popek–Goldberg & CPU Steal (`%st`) · Global Infra · Distributed Tracing & Headers · Well-Architected 6 Pillars · Migration 7 Rs · Tri-Cloud Parity |
| **CO2** *(L5–L8)* | **[1. Auto-Scaling](#1--auto-scaling-policies-warm-up-trap--cascading-failures)** · **[2. Serverless Computing](#2--serverless-computing-faas--cold-starts--honest-limits)** · **[3. Purchasing Models](#3--cloud-purchasing-models--finops-discount-traps)** | Machine Families (`vCPU:RAM`) · Affinity vs. Anti-Affinity · `p95` Capacity Planning · 3-AZ `N+1` Sizing Arithmetic · Break-Fix 2 (*It Will Not Scale*) |
| **CO3** *(L9–L12)* | **[1. CIDR](#1--cidr-notation-binary-math--the-aws-5-ip-rule)** · **[2. Subnetting Problems](#2--worked-subnetting-problems-step-by-step-without-a-calculator)** · **[3. Network ACL (NACL)](#3--network-acls-nacl-vs-security-groups--the-return-rule-trap)** · **[4. Load Balancing](#4--load-balancing-alb-nlb-gwlb-clb--health-checks)** · **[5. DNS](#5--dns-route-53-routing-policies-ttl--failover-math)** | VPC Architecture (IGW, NAT GW, S3/DynamoDB Gateway vs. Interface Endpoints) · Tri-Cloud Filtering Trap (Azure NSG & GCP Firewall) · `resolve → route → reach → respond` Diagnostics |

---

# CO1 · Module M1: Cloud Foundations, TCO & Shared Responsibility (15 Marks)

## 1. 🔥 Cloud Service Models (IaaS, PaaS, SaaS, FaaS & CaaS)

**The Pizza Analogy (Straight from Faculty Notes):** Think of ways to eat pizza for dinner—each step gives up a little control over the recipe in exchange for way less work:
* **On-Premises** = Make pizza from scratch (buy dough, oven, gas, table, cook, wash dishes).
* **IaaS** = Buy a take-and-bake pizza (shop makes the base; you provide the oven, temperature, baking, and table).
* **PaaS** = Order pizza delivery (shop bakes it; you just set the table and serve drinks).
* **SaaS** = Dine at a restaurant (restaurant handles kitchen, table, dishes; you just show up and eat).
* **CaaS** = Food-court kitchen pods (provider manages the building & orchestration; you bring pre-packed container kitchens).
* **FaaS (Serverless)** = Pay strictly per slice eaten—zero kitchen, zero table, zero idle oven!

```mermaid
flowchart LR
    OnPrem["On-Premises<br/>(Max Control · Max Ops)"] --> IaaS["IaaS<br/>EC2 / Azure VM / GCE"]
    IaaS --> CaaS["CaaS<br/>EKS / AKS / GKE"]
    CaaS --> PaaS["PaaS<br/>Beanstalk / App Service / RDS"]
    PaaS --> FaaS["FaaS (Serverless)<br/>Lambda / Cloud Run Func"]
    FaaS --> SaaS["SaaS<br/>M365 / Workspace / CRM<br/>(Min Control · Min Ops)"]
```

### Complete 5-Model Exam Comparison Table

| Dimension | **IaaS** *(Infrastructure)* | **CaaS** *(Containers)* | **PaaS** *(Platform)* | **FaaS** *(Serverless)* | **SaaS** *(Software)* |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **What You Get** | Virtualized servers, storage, VPC networking | Provider-managed Kubernetes / container orchestration | Managed runtime, OS, DBs, CI/CD & scaling | Event-driven function execution (scale-to-zero) | Complete ready-to-use software via browser/API |
| **Customer Control** | **High** (OS, runtime, firewall, app, data) | **High-Moderate** (container images, pods, cluster RBAC) | **Moderate** (app code, config, data) | **Low-Moderate** (function code, triggers, IAM) | **Minimal** (user roles, settings, data governance) |
| **Who Patches OS?** | **Customer** | Shared (provider: control plane; customer: container image) | **Provider** | **Provider** | **Provider** |
| **Typical Users** | Sysadmins, Cloud/Network engineers | DevOps, SREs, Microservices teams | Application developers | Event-driven / backend developers | Business end users |
| **Billing Unit** | Per instance-hour, GB-month, GB egress | Per node/vCPU-hour or pod vCPU-sec (Fargate) | Per app instance, request, or DB-hour | Per invocation + GB-second of execution | Per user/seat/month or transaction |
| **Examples** | AWS EC2, Azure VM, GCP Compute Engine | AWS EKS, Azure AKS, GCP GKE | Elastic Beanstalk, Azure App Service, RDS | AWS Lambda, Azure Functions, Cloud Run Func | Microsoft 365, Google Workspace, Salesforce |
| **Ideal Use Cases** | Legacy ERP, custom kernels, DR sites, big-data clusters | Portable microservices, CI/CD, hybrid clusters | Web APIs, mobile backends, managed DBs | Webhooks, image resize, cron jobs, glue code | Email, CRM, HR/payroll, collaboration |

* **Single-Tenant vs. Multi-Tenant SaaS:** *Single-tenant* dedicates an isolated instance per customer (stronger isolation, custom upgrade timing, higher cost); *Multi-tenant* shares application/DB infrastructure across customers with logical isolation (lower cost, automatic vendor-controlled upgrades).
* **NIST 5 Essential Characteristics (NIST SP 800-145):** (1) On-demand self-service, (2) Broad network access, (3) Resource pooling (multitenancy), (4) Rapid elasticity, (5) Measured service.

---

## 2. 🔥 Shared Responsibility Model (Security *of* vs. *in* the Cloud)

**The Golden Rule:** Cloud security is NEVER 100% the provider's job—and NEVER 100% yours. The **demarcation line shifts** as you move from IaaS → PaaS → SaaS, **but Customer Data, User Access (IAM), and Endpoints ALWAYS belong to the Customer!**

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

* **Security *OF* the Cloud (Provider):** Physical data-center security, power/cooling, server hardware, network cables, hypervisor, and managed service foundations.
* **Security *IN* the Cloud (Customer):** Data classification & encryption, IAM users/roles/MFA, security groups/NACLs, guest OS patching (on IaaS), application code, and client endpoints.

### Operational Responsibility Matrix for One IaaS Workload (Straight from Faculty Notes — Table 1.46)

| Operational Task | Application Team | Cloud Platform Team | Cloud Provider (CSP) |
| :--- | :--- | :--- | :--- |
| **Guest OS Patching (monthly baseline)** | Consulted | **Responsible** | Not involved |
| **Data Backup & Scheduled Restore Testing** | **Accountable** | **Responsible** | Not involved |
| **Security Group & NACL Firewall Rules** | Consulted | **Responsible** | Not involved |
| **Hypervisor & Physical Host Hardware** | Informed | Informed | **Responsible** |
| **Application Code Deployment** | **Responsible** | Consulted | Not involved |

> **Exam Break-Fix Traps (Guaranteed Questions!):**
> 1. **Unpatched EC2 OS Breach:** 100% **Customer's fault** (IaaS guest OS patching belongs to the customer!). Fix with **SSM Patch Manager**, immutable golden AMIs in CI/CD, least-privilege SGs (no public SSH), and AWS Inspector + GuardDuty.
> 2. **Employee Deletes SaaS Files Past Retention Window:** **Customer's responsibility** (data ownership and independent backup policy stay with the customer even on SaaS!).

---

## 3. 🔥 Cloud Deployment Models (Public, Private, Hybrid, Community, Multi-Cloud)

**What a Deployment Model Defines:** *Where* the infrastructure lives, *who owns/operates* it, and *who is allowed* to use it.

**The "Places to Stay" Analogy (Straight from Faculty Notes!):**
* **Public Cloud** = **A Hotel** (anyone can book a room, pay per night, and check out anytime).
* **Private Cloud** = **A House You Own** (nobody else enters, full privacy/control, but you pay for construction and every roof repair).
* **Community Cloud** = **A Gated Housing Society** (a few families with shared rules split the cost of security guards, water tank, and park).
* **Hybrid Cloud** = **Owning a House + Booking Hotel Rooms for Wedding Guests** (keep sensitive core at home, spill extra/public work into the hotel!).
* **Multi-Cloud** = **Booking Rooms Across Multiple Hotel Chains** (so if one chain fails or raises prices, you still have beds—and you pick each chain's best service!).

| Deployment Model | Ownership & Access | Pros | Cons | Classic Exam Scenario |
| :--- | :--- | :--- | :--- | :--- |
| **Public Cloud** *(AWS, Azure, GCP)* | CSP owns & operates; multi-tenant public access | Zero CapEx, massive elasticity, global scale | Less hardware control, recurring OpEx | Startup launching an e-commerce app with unpredictable holiday spikes |
| **Private Cloud** *(On-prem OpenStack / Hosted)* | Single organization exclusively | Maximum control, strict compliance/isolation | High upfront CapEx, hardware refresh & staff cost | Defense agency or bank core ledger needing dedicated isolated hardware |
| **Hybrid Cloud** *(Private + Public via VPN / Direct Connect)* | Mixed: private core + public cloud connected | Keep sensitive data on-prem while scaling web tiers in cloud | Complex networking (non-overlapping CIDRs!), dual ops | Hospital keeping patient records on-prem while running patient portal in AWS |
| **Community Cloud** | Shared by organizations with identical compliance/mission | Splits cost among peers while keeping shared governance | Shared governance friction, narrower scale | 4 hospitals + state health ministry sharing a HIPAA/DISHA-compliant health cloud |
| **Multi-Cloud** *(2+ Public CSPs)* | Multiple independent public CSPs | Avoids vendor lock-in, best-of-breed services (e.g., AWS infra + GCP BigQuery) | Higher skill overhead, cross-cloud egress fees, unified IAM challenge | Enterprise running production on AWS + AI analytics on GCP |

* **Sovereign Cloud Regions:** Dedicated in-country regions built to satisfy strict national data-residency & legal access laws.
* **Classic Exam Traps:**
  * **Can an organization be BOTH Hybrid and Multi-Cloud?** **YES** (e.g., on-prem data center connected to both AWS and Azure).
  * **Is *Cloud Bursting* a 6th deployment model?** **NO!** Cloud bursting (spilling sudden peak load from private to public cloud) is an **elasticity behavior inside a Hybrid Cloud**, NOT a standalone deployment model!

---

## 4. 🔥 Total Cost of Ownership (TCO) & Breakeven Math

**What Is TCO?** The **complete** sum of money spent to acquire, migrate, operate, secure, and eventually exit an IT system over a fixed timeframe (typically 3–5 years). TCO compares **Traditional On-Premises (CapEx-heavy)** vs. **Cloud (OpEx-heavy)** honestly—far beyond comparing one server's price tag to one EC2 instance!

```mermaid
flowchart TD
    TCO["Total Cost of Ownership (TCO)"] --> Dir["Direct (Tangible / Visible) Costs<br/>• Server & network hardware / EC2 & storage bills<br/>• Software & OS licenses<br/>• Data-center power, cooling & rack space<br/>• Cloud data egress & NAT processing fees"]
    TCO --> Ind["Indirect (Intangible / Hidden) Costs<br/>• Financial loss during downtime/outages<br/>• IT staff hours spent patching & racking servers<br/>• Migration engineering & team retraining<br/>• Slower time-to-market (opportunity cost of NOT moving)"]
```

### Core Formulas for Exam Numericals
$$\text{Total On-Prem TCO} = \text{Hardware CapEx} + \text{Licenses} + (\text{Power + Cooling + Space + Admin Staff}) \times \text{Years}$$
$$\text{Total Cloud TCO} = \text{One-Time Migration Cost} + (\text{Compute + Storage + Network/Egress + Support}) \times \text{Years}$$
$$\text{Breakeven Hours} = \frac{\text{Upfront CapEx}}{\text{Cloud Hourly Rate} - \text{On-Prem Running Cost/hr}}, \qquad \text{ROI (\%)} = \frac{\text{Net Benefit}}{\text{Total Investment}} \times 100$$

* **Honest Cloud Economics Rule (SLM Key Insight):**
  * **Cloud wins decisively** for **variable, spiky, or low-utilization workloads** (e.g., 22% average utilization, college exam portals, seasonal retail) OR when a costly on-prem hardware refresh is due next year!
  * **On-premises wins** for **flat, 100%-utilized, already-owned steady-state workloads** running 24/7 with zero elasticity benefit!
* **College Example (Faculty Slides):** Hosting a College Student Management System for 3 years: On-prem requires upfront server purchase + UPS/AC power + dedicated sysadmin + idle capacity sized for exam-registration week; AWS lets you pay only for actual baseline + auto-scaled peak hours during registration week.

### Worked TCO Numericals (Memorize the Method!)
1. **CapEx vs. Cloud Breakeven (`CO1_Cloud_Foundations-Notes`):** Physical server CapEx = `$250,000` + `$0.60/hr` power/maintenance vs. Cloud On-Demand = `$30.60/hr` (`730 hrs/month`):
   * **(a) Running 24 hours/day:** Net hourly cloud premium = `$30.60 - $0.60 = $30.00/hr`.
     $$\text{Breakeven} = \frac{\$250,000}{\$30.00/\text{hr}} = \mathbf{8,333.3\text{ hours}} = \frac{8,333.3}{730} = \mathbf{11.42\text{ months}}$$
     *(Takeaway: For a flat 24/7 workload, on-prem pays for itself in under 1 year!)*
   * **(b) Running 12 hours/day (cloud stopped 12 hrs/day):** At `365 active hrs/month` (if `$0.60/hr` applies while active), breakeven doubles to $\frac{8333.3}{365} = \mathbf{22.83\text{ months}}$. *(If on-prem pays `$0.60 × 24 = $14.40/day` 24/7 while cloud pays `$30.60 × 12 = $367.20/day`, net daily premium = `$352.80/day` → `$250,000 / $352.80 = 708.6 days ≈ 23.3 months`.)*
2. **4-Year TCO Crossover:** On-prem = `$1.2M/yr` vs. Cloud = `$0.9M/yr` + `$0.6M` one-time migration:
   * Year 1: `$1.2M` vs. `$1.5M` (On-prem cheaper)
   * Year 2: `$2.4M` vs. `$2.4M` (**Exact Breakeven!**)
   * **Year 3: `$3.6M` vs. `$3.3M` (Cloud becomes strictly cheaper in Year 3!)**
   * Year 4: `$4.8M` vs. `$4.2M` (Cloud saves `$600k` total).

---

## 5. Supporting CO1 Handout Essentials (Virtualization, Tracing, Well-Architected & Tri-Cloud)

* **Virtualization & CPU Steal (`%st`):** Popek & Goldberg's 3 VMM properties: **Equivalence**, **Resource Control**, **Efficiency**. Timeline: `IBM CP-40 → x86 Intel VT-x/AMD-V → Containers (namespaces/cgroups) → Firecracker microVMs`. **Why can a VM show 15% guest CPU yet run terribly slow?** High **CPU Steal (`%st`)** from a **noisy neighbor** on an oversubscribed physical host (hypervisor delays your vCPU scheduling) or **memory ballooning** reclaiming idle guest RAM.
* **Global Infrastructure & Tracing:** Region (residency/pricing) → AZs (fault isolation) → Region Pairs (Azure) → Local/Edge Zones (low latency). Read HTTP headers (`X-Cache: Hit/Miss`, `CF-RAY`, `X-Amzn-Trace-Id`) and distributed traces (`Trace ID`, `Parent Span ID`): parallel critical path = $\sum\text{serial} + \max(\text{parallel})$ (e.g., `120 + 180 + max(900, 350) + 250 = 1,450 ms`).
* **AWS Well-Architected 6 Pillars** *(Azure has 5)*: Operational Excellence · Security · Reliability · Performance Efficiency · Cost Optimization · Sustainability *(pillars intentionally trade off—read the final discriminator word in exam stems!)*. **Migration 7 Rs:** Rehost · Replatform · Repurchase · Refactor · Relocate · Retain · Retire.

| Primitive | AWS | Microsoft Azure | Google Cloud (GCP) |
| :--- | :--- | :--- | :--- |
| **VMs / Autoscale** | EC2 / ASG | Virtual Machines / VMSS | Compute Engine / MIG |
| **K8s / Serverless Cont.** | EKS / ECS Fargate | AKS / Container Apps | GKE / Cloud Run |
| **Functions / Batch** | Lambda / AWS Batch | Azure Functions / Azure Batch | Cloud Run Functions / Cloud Batch |
| **Right-Sizing Advisor** | Compute Optimizer | Azure Advisor | Cloud Recommender |
| **Virtual Network** | VPC (Regional) | VNet (Regional) | VPC (**Global**) |
| **L4 / L7 Load Balancer** | NLB / ALB | Azure LB / App Gateway | Network LB / Application LB |
| **DNS / CDN** | Route 53 / CloudFront | Azure DNS / Front Door & CDN | Cloud DNS / Cloud CDN |
| **Dedicated Private Link** | Direct Connect | ExpressRoute | Cloud Interconnect |

---

# CO2 · Module M2: Auto-Scaling, Serverless & Purchasing Models (15 Marks)

## 1. 🔥 Auto-Scaling (Policies, Warm-Up Trap & Cascading Failures)

**Plain-English Intuition:** Think of supermarket checkout lanes. Keeping 20 cashiers open at 3:00 AM wastes payroll; keeping only 2 open during a Diwali flash sale causes 45-minute lines and lost customers. **Auto-Scaling** automatically opens new server lanes when demand rises (**scale out**) and closes idle ones when demand drops (**scale in**)—enforcing the cloud rule: ***"Don't guess your capacity needs."***

* **Vertical Scaling (Scale Up — bigger server)** hits hardware ceilings and requires restarts. **Horizontal Scaling (Scale Out — more servers)** via an **Auto Scaling Group (ASG)** gives fault tolerance and near-infinite elasticity, **provided your app tier is STATELESS** (store user sessions externally in Redis / DynamoDB, NEVER on local instance disk!).
* **ASG 3 Capacity Bounds:** `Min` (floor, never scale below) · `Desired` (current target) · `Max` (hard ceiling protecting against runaway bills).

### The Four Auto-Scaling Policy Types (Memorize When Each Wins!)

| Policy Type | How It Works | Best Real-World Use Case |
| :--- | :--- | :--- |
| **1. Target Tracking** *(Default!)* | Holds a metric at a target setpoint (like a thermostat: *"keep average CPU at 50%"* or *"1,000 ALB requests/target"*) | General web/API tiers with gradual organic traffic changes |
| **2. Step Scaling** | Adds exact capacity steps at specific alarm thresholds (e.g., `+2` instances at 70% CPU, `+6` instances at 90% CPU) | Workloads needing custom aggressive jump sizes at specific thresholds |
| **3. Scheduled Scaling** | Pre-provisions capacity on a fixed calendar clock (e.g., scale to 12 instances at 8:55 AM before 9:00 AM exam results!) | **Known calendar spikes:** stock market open, university results day, payroll run, flash sales |
| **4. Predictive Scaling** | Uses **ML on ≥ 1 day of historical traffic** to launch instances *before* repeating spikes arrive | **Repeating daily/weekly cycles** where instance boot/warm-up is slower than the traffic ramp |

### The Two Guaranteed Auto-Scaling Exam Traps (From CDIS SLM!)

```mermaid
flowchart LR
    Spike["Traffic jumps 5× in 60 sec<br/>(Ramp time = 1 min)"] --> React{"Reactive Policy?<br/>(Instance Warm-up = 3 min)"}
    React -- "Warm-up > Ramp!" --> Crash["Fails! New VMs boot AFTER<br/>existing fleet crashes!"]
    React -- "Fix: Pre-position capacity" --> Win["Scheduled / Predictive Scaling,<br/>EC2 Warm Pool, or Pre-baked AMI"]
```

1. **The Warm-Up vs. Ramp Discriminator:** *"When instance warm-up time exceeds workload ramp time, **no reactive policy (Target Tracking or Step Scaling) can win**."* Fix: **Scheduled scaling** (if timestamp known), **Predictive scaling** (if repeating pattern), **Warm Pool** (pre-initialized stopped instances), or a **pre-baked AMI / containers** to slash warm-up below ramp time!
2. **The Holiday-Return Cascading Outage (SAA-C03 SLM Scenario):** After scaling down over a quiet holiday, Monday morning load jumps in 3 minutes → internal network saturates → **deep health checks** (which test downstream DB/service dependencies!) fail → ASG terminates and replaces *healthy* instances → provisioning service bottlenecks → hours-long outage! *Lesson:* Separate shallow liveness checks from deep dependency checks, keep a safe `Min` floor, and use Scheduled/Predictive scaling!
3. **Break-Fix 2 (*"It Will Not Scale"* — 5 Diagnostic Checks):** (1) `Max` capacity or AWS account vCPU quota hit, (2) warm-up/cooldown too long, (3) **subnet IP address exhaustion** (e.g., `/28` only has 11 usable IPs!), (4) unhealthy instance replacement loop, (5) stateful local sessions breaking scale-out.

---

## 2. 🔥 Serverless Computing (FaaS, Cold Starts & Honest Limits)

**Plain-English Intuition:** Instead of renting an apartment for a full month (`EC2`) just to sleep there 20 minutes a day, **Serverless / FaaS (`AWS Lambda`, `Azure Functions`, `Cloud Run Functions`)** lets you upload pure code, runs it inside an ultra-fast **Firecracker microVM** when an event arrives (HTTP call, S3 upload, SQS message), scales to thousands of parallel executions in milliseconds, **scales to zero when idle (`$0` idle bill!)**, and charges only per invocation + duration (GB-seconds).

### "Serverless, Honestly" — 5 Real-World Limits (Straight from CDIS SLM!)
1. **Cold Starts:** When no warm microVM is waiting, the cloud must allocate a microVM, attach VPC networking (ENI), load your runtime, and run initialization code—adding 100 ms to several seconds of tail latency!
   * *Worst culprits:* Huge deployment packages, heavy runtimes (Java/.NET cold JVM), and VPC-attached initialization.
   * *Three Official Mitigations:*
     1. **Provisioned Concurrency** (keeps pre-warmed execution environments ready for latency-sensitive endpoints).
     2. **Smaller deployment packages** (strip unused dependencies/layers).
     3. **Move initialization outside the handler** (create DB connection pools and AWS SDK clients at global scope so warm invocations reuse them!).
2. **Execution Ceiling (Timeout Limit):** Hard maximum runtime per call (e.g., **15 minutes** on AWS Lambda) — unsuitable for multi-hour training or giant ETL jobs.
3. **Concurrency Limits:** Regional account concurrency quotas can throttle sudden mega-bursts unless reserved/raised.
4. **Payload Limits:** Capped request/response body size (e.g., 6 MB synchronous on Lambda).
5. **Stateless Only:** Zero guaranteed local disk/memory persistence between invocations—externalize state to DynamoDB, S3, or Redis!

### Compute Decision Matrix (VMs vs. Containers vs. Serverless)

| Dimension | **VMs (EC2)** | **Containers (EKS / ECS / Fargate)** | **Serverless Functions (Lambda)** |
| :--- | :--- | :--- | :--- |
| **Isolation & Startup** | Full OS kernel; **1–3 minutes** | Shared kernel (or microVM on Fargate); **5–30 seconds** | Firecracker microVM; **ms (warm) / 0.1–3s (cold)** |
| **Best Workload Fit** | Legacy apps, custom OS kernels, flat 24/7 monoliths | Microservices, long-running APIs, portable CI/CD | Spiky event-driven jobs, webhooks, cron, S3 triggers |
| **Idle Cost** | Pay 24/7 while running | Pay per cluster/task uptime (or scale-to-zero on Cloud Run) | **$0 when idle** (pure pay-per-use) |

---

## 3. 🔥 Cloud Purchasing Models & FinOps Discount Traps

Remember the FinOps rule: ***"In the cloud, you are buying time, not things."*** Match the purchasing model strictly to your workload's **predictability** and **fault tolerance**:

| Purchasing Model | Discount vs. List | Commitment & Payment | Interruption Risk | Ideal Workload Match |
| :--- | :--- | :--- | :--- | :--- |
| **1. On-Demand (Pay-As-You-Go)** | **0%** (List price) | None; stop anytime with zero penalty | None | Unpredictable spikes, short-term dev/test, initial baseline discovery |
| **2. Reserved Instances (RIs)** *(AWS / Azure)* | **Up to ~72%** | **1-yr or 3-yr** commitment to specific **resource units** (instance family/region); All / Partial / No Upfront | None | Steady 24/7 known baseline (e.g., RDS database or fixed EC2 tier) |
| **3. Savings Plans (SPs) / GCP CUDs** | **Up to ~66–72%** *(Compute SP / Flex CUD)* | **1-yr or 3-yr** commitment to a **monetary `$/hr` spend** (not locked to one machine size!) | None | Steady baseline that evolves across instance families, Fargate, or Lambda |
| **4. Spot / Preemptible Instances** | **Up to 90% off!** | None (uses provider's spare capacity) | **High** (~2-min reclaim warning!) | **Stateless, checkpointed, restartable** batch/ML/CI/rendering jobs (e.g., 4 hr/day nightly batch!) |
| **5. Dedicated Hosts / Instances** | Premium price | Physical server dedicated solely to your account | None | Strict compliance or **BYOL** (Bring Your Own Per-Socket/Core License) |

### Critical Exam Mechanics & FinOps Traps (From *Cloud FinOps* & SLM)
1. **RIs vs. Savings Plans vs. GCP CUDs:**
   * **AWS RIs** commit to *resource units*; **Regional RIs** include **Instance Size Flexibility (ISF)** (e.g., two `m5.large` commitments automatically cover one `m5.xlarge`).
   * **AWS Savings Plans** commit to *monetary `$/hr`*: **Compute SP** flexes across EC2 families, regions, Fargate, and Lambda; **EC2 Instance SP** gives a deeper discount locked to 1 family + 1 region.
   * **GCP CUDs** apply to total vCPU + RAM (a 4-vCPU CUD partially discounts 4 of 16 vCPUs on a larger VM!) with configurable attribution (*Unattributed / Proportional / Prioritized*).
2. **Reservation Vacancy (Overcommitment) vs. Undercommitment:** Committing 30% above actual usage leaves **unused/unutilized commitments ("reservation vacancy")** where you pay for idle hours! Never buy RIs/SPs for a batch job that only runs **4 hours/day** (you'd pay for 20 empty hours → use **Spot** instead!).
3. **Amortized Cost:** Spreads an All-Upfront 1-yr/3-yr payment evenly across every hour so monthly financial reports show true hourly cost instead of a fake January spike.
4. **🔥 The FinOps Compute SP Allocation Trap:** A Compute Savings Plan applies to eligible usage **inside its purchasing account first** before sharing across an AWS Organization. If bought in an account with low-discount **Lambda (~17% off)** while another account runs steady **EC2 (up to 75% off)**, you burn your commitment on 17% savings instead of 75%! *Fix:* Purchase centralized SPs in an account with zero low-discount usage so AWS automatically routes discounts to the highest-savings EC2 first!
5. **Supporting CO2 Math (Quick Reference):** Machine families (`m7i` 1:4, `c7i` 1:2, `r7i` 1:8+, `i4i` NVMe, `p5/g5` GPU); **Affinity** (low latency) vs. **Anti-Affinity** (HA); **`p95` capacity planning** (19th of 20 sorted hourly samples—beats risky average and wasteful 1-sec peak); **3-AZ `N+1` sizing** (`per_AZ = ceil(active_needed / 2)`, `total = 3 × per_AZ`, e.g., `2400/600 = 4 → 2/AZ → 6 total`).

---

# CO3 · Module M3: CIDR, Subnetting, Load Balancing, NACL & DNS (15 Marks)

## 1. 🔥 CIDR Notation, Binary Math & The AWS 5-IP Rule

**Plain-English Intuition:** Think of an IPv4 address (`32 bits`, 4 octets of 8 bits each) like a phone number: the **prefix `/P`** is the **area code (Network bits)**, and the remaining **$H = 32 - P$** bits are the **house numbers (Host bits)**.
* **Key Inverse Rule:** **Higher prefix (`/28`) = SMALLER subnet.** **Lower prefix (`/24`) = LARGER subnet.**
* **RFC 1918 Private Ranges (Used Inside Cloud VPCs):**
  * `10.0.0.0/8` (`10.0.0.0 – 10.255.255.255`) — Large enterprises & cloud VPCs (e.g., `10.42.0.0/16` = 65,536 IPs).
  * `172.16.0.0/12` (`172.16.0.0 – 172.31.255.255`) — Medium networks.
  * `192.168.0.0/16` (`192.168.0.0 – 192.168.255.255`) — Small/home/lab networks.

### Exact Exam Formulas (Memorize Both Traditional AND Cloud!)
$$H = 32 - P, \qquad \text{Total IPs } (N) = 2^H$$
$$\text{Traditional Usable Hosts} = 2^H - 2 \quad \text{(subtract Network ID + Broadcast)}$$
$$\text{AWS / Cloud Assignable Hosts} = 2^H - 5 \quad \text{(cloud reserves 5 IPs per subnet!)}$$

* **What Are the 5 AWS Reserved IPs in Every Subnet?** (Example in `10.0.1.0/24`):
  1. `.0` — **Network address**
  2. `.1` — **VPC Router**
  3. `.2` — **AWS DNS Server**
  4. `.3` — **Reserved for future use**
  5. `.255` — **Network Broadcast address**

### Complete No-Calculator CIDR Cheat Table (Binary Weights: `128 · 64 · 32 · 16 · 8 · 4 · 2 · 1`)

| CIDR Prefix | Subnet Mask | Host Bits ($H$) | Total IPs ($2^H$) | Traditional Usable ($2^H - 2$) | **AWS Cloud Usable ($2^H - 5$)** |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **`/24`** | `255.255.255.0` | 8 | **256** | 254 | **251** |
| **`/25`** | `255.255.255.128` | 7 | **128** | 126 | **123** |
| **`/26`** | `255.255.255.192` | 6 | **64** | 62 | **59** |
| **`/27`** | `255.255.255.224` | 5 | **32** | 30 | **27** |
| **`/28`** | `255.255.255.240` | 4 | **16** | 14 | **11** *(AWS minimum!)* |
| **`/29`** | `255.255.255.248` | 3 | **8** | 6 | **3** |
| **`/30`** | `255.255.255.252` | 2 | **4** | 2 | **Unusable in AWS** (`4 - 5 = -1`!) |

> **Mental-Math Shortcut:** Just memorize `/24 = 256` and halve each step (`/25=128`, `/26=64`, `/27=32`, `/28=16`, `/29=8`, `/30=4`). To get the **last octet of the Subnet Mask**, subtract Total IPs from `256`! (e.g., `/26`: `256 - 64 = 192` → `255.255.255.192`!)

---

## 2. 🔥 Worked Subnetting Problems (Step-by-Step Without a Calculator)

### Subnetting Problem 1 — Full Subnet Breakdown & Overlap Detection (Straight from `CO 3 PPT -updated.pptx`!)
*Problem:* An engineer allocates four subnets inside VPC `10.0.0.0/16`:
* `S1 = 10.0.1.0/25` · `S2 = 10.0.1.128/25` · `S3 = 10.0.2.0/26` · `S4 = 10.0.2.32/27`
*(a) Find Network ID, Mask, Total IPs, Traditional & AWS Usable IPs, First/Last Usable, and Broadcast for each. (b) Identify the conflict. (c) Propose a corrected non-overlapping allocation.*

| Subnet | CIDR | Subnet Mask | Total | Trad. / AWS Usable | Full Address Range | First → Last Usable *(Trad.)* | Broadcast | Status |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| **S1** | `10.0.1.0/25` | `255.255.255.128` | 128 | 126 / **123** | `10.0.1.0 – 10.0.1.127` | `.1 → .126` *(AWS: `.4→.126`)* | `10.0.1.127` | OK |
| **S2** | `10.0.1.128/25` | `255.255.255.128` | 128 | 126 / **123** | `10.0.1.128 – 10.0.1.255` | `.129 → .254` *(AWS: `.132→.254`)* | `10.0.1.255` | OK |
| **S3** | `10.0.2.0/26` | `255.255.255.192` | 64 | 62 / **59** | `10.0.2.0 – 10.0.2.63` | `.1 → .62` *(AWS: `.4→.62`)* | `10.0.2.63` | **CONFLICT!** |
| **S4** | `10.0.2.32/27` | `255.255.255.224` | 32 | 30 / **27** | `10.0.2.32 – 10.0.2.63` | `.33 → .62` *(AWS: `.36→.62`)* | `10.0.2.63` | **OVERLAPS S3!** |

* **Conflict Diagnosis:** `S3` occupies `.0` through `.63`, while `S4` occupies `.32` through `.63` — **32 addresses collide completely!**
* **Corrected Allocation:** Keep `S3` at `10.0.2.0/26` (`.0–.63`) and move **`S4` to `10.0.2.64/27`** (`.64–.95`, broadcast `.95`, 30 trad. / **27 AWS usable**). Zero overlap!

### Subnetting Problem 2 — 3-AZ Cloud VPC Design & IP Exhaustion Trap (Straight from CDIS SLM!)
*Problem:* Plan a **3-AZ AWS VPC** for **40 containerized app tasks** and **6 database instances**, ensuring zero peering collisions with corporate `10.0.0.0/16`. Explain what breaks if an engineer shrinks an app subnet to `/28` with 12 tasks.
1. **Pick Non-Overlapping VPC CIDR:** Choose **`10.42.0.0/16`** (`65,536` IPs — never reuse `10.0.0.0/16` because overlapping VPCs **cannot** be peered!).
2. **Allocate 1 Subnet per Tier per AZ (9 Subnets Total):**
   * **Public (NAT + ALB):** `10.42.0.0/24`, `10.42.1.0/24`, `10.42.2.0/24` (**251 AWS usable each**).
   * **Private App:** `10.42.10.0/24`, `10.42.11.0/24`, `10.42.12.0/24` (**251 AWS usable each**). *Why `/24` for only 40 tasks?* During a **rolling deployment**, old and new tasks run simultaneously (doubling IP demand!)—always size for deployment + burst, not steady state!
   * **Private Data (DB):** `10.42.20.0/27`, `10.42.21.0/27`, `10.42.22.0/27` (**27 AWS usable each** — plenty for 6 DBs + failover).
3. **`/28` IP Exhaustion Trap:** A `/28` gives only **$16 - 5 = 11$ AWS usable IPs**. Launching a **12th task** fails with an address-allocation error even while CPU and RAM are 80% idle (**IP Address Scope Exhaustion**)!

### Subnetting Problem 3 — VLSM Allocation Inside `192.168.10.0/24` (Traditional vs. AWS Check)
*Problem:* Carve `192.168.10.0/24` for 3 tiers needing **50**, **25**, and **10** AWS hosts (sort **largest → smallest**!).
* **Tier 1 (50 hosts):** Need $2^H - 5 \ge 50 \implies 2^6 - 5 = \mathbf{59}$ → **`192.168.10.0/26`** (`.0–.63`).
* **Tier 2 (25 hosts):** Need $2^H - 5 \ge 25 \implies 2^5 - 5 = \mathbf{27}$ → **`192.168.10.64/27`** (`.64–.95`).
* **Tier 3 (10 hosts):** Need $2^H - 5 \ge 10 \implies 2^4 - 5 = \mathbf{11}$ → **`192.168.10.96/28`** (`.96–.111`).
* **Remaining Free Space:** `192.168.10.112 – 192.168.10.255` (`144` IPs preserved for future growth!).

---

## 3. 🔥 Network ACLs (NACL) vs. Security Groups & The Return-Rule Trap

```mermaid
flowchart LR
    User["Browser<br/>198.51.100.25 : 51514"] -->|"1. Request → Dest Port 443<br/>Inbound NACL Rule 100: ALLOW 443"| Web["Web Server in Subnet<br/>10.40.1.20 : 443"]
    Web -->|"2. Reply → Dest Port 51514!<br/>Outbound NACL MUST allow TCP 1024–65535!"| Trap{"Stateless NACL<br/>Outbound Check"}
    Trap -- "Only Outbound 443 allowed" --> Drop["DROPPED! Checkout Timeout!"]
    Trap -- "Outbound 1024–65535 allowed" --> OK["Reply Reaches Browser!"]
```

### How NACL Rule Evaluation Works (Numbered First-Match-Wins!)
Every AWS subnet has a **Network ACL (NACL)** with separate **Inbound** and **Outbound** numbered tables evaluated strictly in **ascending numerical order** (e.g., `100 → 200 → 300 → *`). **The VERY FIRST matching rule wins and evaluation STOPS!** (Leave gaps of 100 like `100, 200, 300` so you can insert an urgent block rule at `50` later!)
* **Default NACL:** Allows all inbound & outbound traffic (`Rule 100: ALLOW ALL`).
* **Custom NACL:** Starts with ONLY `* DENY ALL` — blocks everything until you add rules!

**Worked NACL Rule Trace (From `CO 3 PPT.pptx`):**
Suppose Inbound NACL has: `Rule 50: DENY 203.0.113.0/24` · `Rule 100: ALLOW TCP 443 from 0.0.0.0/0` · `Rule *: DENY ALL`.
* Packet from `203.0.113.9` to port 443 hits **Rule 50 first → DENIED immediately** (Rule 100 is never even checked!).
* Packet from `198.51.100.25:51514` to port 443 skips Rule 50, hits **Rule 100 → ALLOWED in**.
* **The Return-Rule Trap:** When the server replies (`src 443 → dst 51514`), the **stateless** NACL checks **Outbound rules independently**! If Outbound only allows TCP `443`, the reply to ephemeral port `51514` hits `* DENY ALL` and **silently times out!** **Fix:** Add `Outbound Rule 100: ALLOW TCP 1024–65535 to 0.0.0.0/0`.

### Security Group vs. Network ACL (+ The Tri-Cloud Caveat!)

| Feature | **AWS Security Group (SG)** | **AWS Network ACL (NACL)** |
| :--- | :--- | :--- |
| **Statefulness** | **Stateful** — automatically allows return traffic! | **Stateless** — must explicitly allow return ephemeral ports (`1024–65535`)! |
| **Scope** | **ENI / Instance level** (attaches to EC2/ALB/RDS) | **Subnet level** (guards all traffic crossing the subnet boundary) |
| **Rule Types** | **Allow-only** (cannot create an explicit Deny!) | **Allow AND Explicit Deny** (only VPC filter that blocks a rogue IP/CIDR!) |
| **Evaluation Order** | Evaluates **ALL rules** together before deciding | **Ascending rule numbers**; **first match wins** |
| **Targets Allowed** | CIDRs **OR another Security Group ID** (tier-to-tier chaining!) | **CIDR blocks only** |
| **Intra-Subnet Traffic** | Enforced between instances in the same subnet | Does **NOT** filter traffic inside the same subnet |
| **Default Behavior** | New SG: Deny all Inbound, Allow all Outbound | Default NACL: Allow all; Custom NACL: Deny all |

> **🔥 Tri-Cloud Exam Trap:** **Azure NSGs** and **GCP VPC Firewall Rules** are both **STATEFUL** (return traffic is allowed automatically)—they are **NOT** stateless equivalents of AWS NACLs!

---

## 4. 🔥 Load Balancing (ALB, NLB, GWLB, CLB & Health Checks)

**Plain-English Intuition:** A **Load Balancer** is a restaurant host standing at the front door. Instead of letting 10,000 diners stampede one kitchen table, the host checks which tables are open (**Health Checks**), routes pasta orders to the Italian chef and sushi orders to the sushi bar (**Layer-7 ALB**), or waves VIP traffic straight through at lightning speed (**Layer-4 NLB**).

### All 4 AWS Elastic Load Balancer Types (Straight from `CO 3 PPT.pptx`)

| Load Balancer | OSI Layer | Protocols & Routing Intelligence | Best Real-World Use Case |
| :--- | :---: | :--- | :--- |
| **Application Load Balancer (ALB)** | **Layer 7** *(Application)* | Inspects **HTTP/HTTPS URL path (`/api/*` vs. `/images/*`), Hostname, HTTP Headers, Cookies**; terminates TLS; integrates with **AWS WAF** | Modern web apps, microservices, REST APIs, containers (ECS/EKS) |
| **Network Load Balancer (NLB)** | **Layer 4** *(Transport)* | Routes purely by **TCP/UDP IP + Port**; **static IP / Elastic IP**; millions of RPS; ultra-low latency; **preserves client source IP** | Extreme-throughput APIs, gaming, IoT, financial trading, non-HTTP TCP/UDP |
| **Gateway Load Balancer (GWLB)** | **Layer 3** *(Network / GENEVE)* | Transparently routes packets through third-party **virtual security appliances** (firewalls, IDS/IPS, deep packet inspection) | Centralized inline network security inspection |
| **Classic Load Balancer (CLB)** | L4 & L7 *(Legacy)* | Basic legacy HTTP/TCP balancing (no modern path/container routing) | Legacy EC2-Classic migrations only *(always prefer ALB/NLB for new designs!)* |

### Health Checks & Multi-AZ Resilience
* **How Health Checks Work:** The LB periodically pings each target in its **Target Group** — either a basic **TCP port check** (NLB) or an application **HTTP `GET /health` expecting `200 OK`** (ALB).
* **Automatic Self-Healing:** If `Server 2` fails consecutive health checks, the LB **immediately stops routing new traffic to `Server 2`** and sends all load to healthy `Server 1` and `Server 3` across multiple AZs—automatically returning `Server 2` to rotation once it passes checks again!
* **Health-Check Design Rule:** Check what users actually depend on (e.g., `/health` verifying the app process is responsive), **but** avoid cascading outages where a brief shared-DB hiccup makes every healthy web instance fail its health check simultaneously!

---

## 5. 🔥 DNS (Route 53, Routing Policies, TTL & Failover Math)

**Plain-English Intuition:** **DNS (Domain Name System)** is the internet's phonebook—translating human names (`www.college.edu`) into IP addresses (`203.0.113.10`). **Amazon Route 53** (Azure DNS / Cloud DNS) is AWS's globally distributed authoritative DNS service.

```mermaid
flowchart LR
    B["User Browser<br/>types www.app.com"] --> Rec["ISP Recursive Resolver<br/>(Caches answer for TTL seconds!)"]
    Rec -->|"Cache Miss"| R53["Route 53 Authoritative DNS<br/>Evaluates Routing Policy + Health Check"]
    R53 -->|"Returns healthy IP + TTL (e.g. 60s)"| Rec --> B --> Web["Healthy ALB / CloudFront / Origin"]
```

### Core DNS Building Blocks
* **Public vs. Private Hosted Zones:** **Public Hosted Zone** resolves internet domains globally; **Private Hosted Zone** resolves internal service names (e.g., `db.internal.corp`) strictly inside associated VPCs.
* **Key DNS Record Types:**
  * **`A`** (IPv4 address) · **`AAAA`** (IPv6 address) · **`MX`** (mail servers) · **`TXT`** (domain verification/SPF) · **`NS`** (name servers) · **`SOA`** (zone metadata).
  * **`CNAME` vs. Route 53 `Alias` Record (Exam Favorite!):** `CNAME` maps one hostname to another (`www.app.com → app.elb.amazonaws.com`), **but DNS rules FORBID `CNAME` at the zone apex (`app.com`)!** AWS **Alias** records work **at the zone apex**, resolve directly to ALB/CloudFront/S3, auto-track target IP changes, and are **free** for AWS targets!

### Route 53 Routing Policies (Know When to Pick Each!)

| Routing Policy | How It Chooses Which IP to Return | Classic Exam Use Case |
| :--- | :--- | :--- |
| **Simple** | Returns a single static IP (or random list); **no health checks** | Single web server or single ALB |
| **Weighted** | Splits traffic by percentage weights (e.g., `90%` v1, `10%` v2) | **Canary deployments**, A/B testing, gradual blue-green migration |
| **Latency-Based** | Routes each user to the AWS Region giving the **lowest network RTT** | Global SaaS app with deployments in Mumbai, Frankfurt & Virginia |
| **Failover (Active-Passive)** | Sends all traffic to **Primary** while healthy; switches to **Secondary** automatically if Primary's health check fails *(uses matching Set ID)* | **Disaster Recovery (DR)** across two Regions (e.g., `ap-south-1` → `ap-southeast-1`) |
| **Geolocation** | Routes strictly by user's **country/continent** | Legal data residency, regional content licensing, localized storefronts |
| **Multivalue Answer** | Returns up to 8 healthy IPs randomly (like Simple + Health Checks) | Basic client-side multi-origin resilience |

### DNS Caching, TTL & The Worst-Case Failover Lower Bound (Guaranteed Numerical!)
$$\text{Worst-Case DNS Failover Time} \ge (\text{Health Check Interval} \times \text{Unhealthy Threshold}) + \text{DNS Record TTL}$$
* **Worked Example:** Health check runs every `30 s`, fails after `3` consecutive failures, and DNS `TTL = 60 s` (or `300 s`):
  * At `TTL = 60 s`: $(30 \times 3) + 60 = \mathbf{150\text{ seconds minimum}}$.
  * At `TTL = 300 s`: $(30 \times 3) + 300 = \mathbf{390\text{ seconds minimum}}$.
* **Three Honest DNS Failover Realities:**
  1. **Active connections don't migrate:** Existing TCP/user sessions stay pointed at the old IP until they reconnect and re-query DNS.
  2. **Rogue resolvers ignore short TTLs:** Setting `TTL = 60 s` shrinks lag, but some ISP/corporate resolvers still cache longer—always verify failover from a **client (`dig`/`nslookup`)**, never just the Route 53 console!
  3. **How to Beat DNS Lag Completely (Cloudflare / Edge L7 LB):** Use a **proxied L7 Load Balancer** (e.g., Cloudflare Orange-Cloud / Global Accelerator) so the public edge IP never changes and failover happens in seconds at the edge!
* **Troubleshooting Domain vs. IP Access:** If `https://203.0.113.10` works **but** `https://www.app.com` fails → the server, SG, NACL, and routing are fine; the bug is strictly in **DNS** (wrong `A`/`Alias` record, missing Hosted Zone delegation, or stale cached TTL)!

---

## 6. Supporting CO3 Essentials (VPC Endpoints & 4-Command Diagnostics)

* **Public vs. Private Subnet:** Public routes `0.0.0.0/0 → IGW`; Private routes `0.0.0.0/0 → NAT Gateway` (NAT GW sits in a public subnet!).
* **VPC Endpoints (Eliminate NAT Fees!):** Attach a free **S3 / DynamoDB Gateway Endpoint** to private route tables so terabytes of S3 traffic travel over AWS's private backbone at **`$0` NAT processing cost**! Use **Interface Endpoints (PrivateLink)** for other AWS/SaaS APIs.
* **4-Command Fault Localization (`resolve → route → reach → respond`):**
  1. **Resolve (`dig` / `nslookup`)** → check DNS answer & TTL from client.
  2. **Route (`ip route` / Route Table)** → check IGW, NAT, Endpoint, zero CIDR overlap.
  3. **Reach (`nc -zv` + VPC Flow Logs + Reachability Analyzer)** → **`Connection refused`** = reached host, port/app closed; **`Timeout`** = silently dropped by SG, NACL return-rule trap, or missing route!
  4. **Respond (`curl -v` / `aws s3 ls`)** → **`AccessDenied`** = IAM/bucket policy error; **`timeout`** = network/route/SG/endpoint error!

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 Scenario (15M): College ERP Cloud Migration — Service/Deployment Models, TCO & Shared Responsibility
*Scenario:* A university plans to migrate its Student Management & ERP system for 3 years. Buying physical servers costs `$250,000` CapEx + `$0.60/hr` power/maintenance, vs. Cloud On-Demand at `$30.60/hr` (`730 hrs/mo`). Student records require strict in-country compliance, while registration portals spike 10× for 2 weeks per semester. After launch, an unpatched EC2 instance is compromised.
* **(a) [5M · BTL3] TCO Breakeven Arithmetic:** At 24/7 operation, net cloud premium = `$30.00/hr` → `$250,000 / $30 = 8,333.3 hrs = 11.42 months`. At 12h/day (stopping cloud off-hours), breakeven stretches to `22.83–23.3 months`. List 3 direct costs (hardware, licenses, cloud compute/egress) and 3 indirect costs (downtime, sysadmin maintenance, slow delivery) proving why cloud wins for spiky 2-week registration loads.
* **(b) [6M · BTL4] Service & Deployment Model Selection:** Recommend **Hybrid Cloud** (or Public Cloud in an in-country/sovereign Region) pairing **PaaS (RDS Multi-AZ)** for the ERP database (offloads OS/DB patching) with **IaaS/CaaS (EC2 ASG or Fargate)** for spiky registration tiers and **SaaS** for student email/collaboration. Justify why *cloud bursting* is an elasticity behavior, not a deployment model.
* **(c) [4M · BTL5] Shared Responsibility Postmortem:** Assign fault for the unpatched EC2 breach strictly to the **Customer** (IaaS guest OS patching belongs to the Cloud Platform Team per the RACI matrix). Specify 4 preventive controls: SSM Patch Manager, golden AMIs in CI/CD, least-privilege SGs (zero public SSH), and Inspector + GuardDuty.

### Q2 · CO2 Scenario (15M): Flash-Sale Scaling Failure, Serverless Cold Starts & FinOps Savings Plan Trap
*Scenario:* An e-commerce API peaks at `2,400 RPS` (`c7i.xlarge` sustains `600 RPS` at safe load) across 3 AZs and must survive losing 1 full AZ. During a published 9:00 AM flash sale, load jumps 5× in 60 seconds while EC2 warm-up takes 3 minutes—causing target-tracking ASG to fail. Meanwhile, a Lambda webhook suffers 2.5-second cold starts, a nightly 4-hour batch job runs on On-Demand instances, and a centralized Compute Savings Plan only saves 17% instead of 70%.
* **(a) [5M · BTL3] 3-AZ `N+1` Sizing Arithmetic:** Active needed = `ceil(2400 / 600) = 4`. Surviving 1 AZ loss means remaining 2 AZs must carry all 4 → `per_AZ = ceil(4 / 2) = 2` → **6 total instances** (`3 × 2`).
* **(b) [6M · BTL4] Auto-Scaling & Serverless Fixes:** Explain why **warm-up (3 min) > ramp (1 min)** guarantees reactive Target Tracking loses → add **Scheduled Scaling** at 8:50 AM (or EC2 Warm Pool / pre-baked AMI) and verify ASG `max_size`, vCPU quotas, subnet IP space, and Redis externalized sessions. Fix Lambda cold starts with **Provisioned Concurrency**, smaller packages, and moving DB/SDK initialization outside the handler.
* **(c) [4M · BTL5] Purchasing Models & FinOps Optimization:** Move the 4-hour interruptible batch job to **Spot Instances** (up to 90% off—never buy RIs/SPs for 4 hr/day jobs because of 20 hrs of reservation vacancy!). Relocate the **Compute Savings Plan** out of the Lambda-heavy account so it covers high-discount steady EC2 (up to 75% off) before ~17% Lambda.

### Q3 · CO3 Scenario (15M): Multi-AZ VPC Subnetting, NACL Checkout Failure, Load Balancing & DNS Failover
*Scenario:* A retail platform deploys in VPC `10.40.0.0/16` across 2 AZs. An engineer assigns `S3 = 10.40.2.0/26` and `S4 = 10.40.2.32/27`, adds a custom NACL on the public subnet allowing only Inbound TCP 443 and Outbound TCP 443 (breaking checkout!), reads 500 GB/mo from S3 through a NAT Gateway, and configures Route 53 Active-Passive failover (`30 s` interval, `3` retries, `TTL = 300 s`).
* **(a) [5M · BTL3] CIDR Overlap Fix & Usable IPs:** Show `S3` covers `.0–.63` (`59` AWS usable) and `S4` covers `.32–.63` (`27` AWS usable) → **overlap on `.32–.63`!** Relocate `S4` to `10.40.2.64/27` (`.64–.95`). State why AWS reserves 5 IPs (`.0, .1, .2, .3, broadcast`) and why `/30` is unusable in AWS.
* **(b) [6M · BTL4] NACL Return-Rule Trap, ALB & S3 Cost Fix:** Trace browser `198.51.100.25:51514 → server:443` and reply `server:443 → client:51514` dropped by the **stateless NACL** → fix by adding `Outbound Rule 100: ALLOW TCP 1024–65535` (while keeping `Rule 50: DENY` for rogue CIDRs). Place an **L7 ALB** (with `/health` checks and TLS/WAF) in public subnets, chain App/DB SGs by SG ID, and attach a free **S3 Gateway VPC Endpoint** to eliminate NAT per-GB fees.
* **(c) [4M · BTL5] DNS Failover Math & Improvement:** Compute worst-case DNS failover lower bound = $(30 \times 3) + 300 = \mathbf{390\text{ seconds}}$ (plus active sessions don't migrate and some resolvers ignore TTLs). Recommend lowering TTL to `60 s` (drops bound to `150 s`) or putting a **proxied L7 Edge Load Balancer (Cloudflare / Global Accelerator)** in front for near-instant failover.
