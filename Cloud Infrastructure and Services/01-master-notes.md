# Cloud Infrastructure and Services — Complete Deep-Dive Study Guide (CO1–CO3)

> **Exam Target:** Friday, Dec 18, 2026 · 10:00–11:30 AM IST · **45 Marks · 90 Minutes** (`Q1 = CO1 · 15M`, `Q2 = CO2 · 15M`, `Q3 = CO3 · 15M`)
>
> **🔥 Faculty High-Priority Topics (Explained in Full Textbook Depth Below):**
> * **CO1:** Service Models · Deployment Models · Total Cost of Ownership (TCO) · Shared Responsibility
> * **CO2:** Auto-Scaling · Serverless Computing · Purchasing Models *(+ Kubernetes Reconciliation Loop & HPA/VPA/CA)*
> * **CO3:** CIDR · Subnetting Problems *(4 Complete Worked Problems!)* · Load Balancing · Network ACL (NACL) · DNS
>
> **How to Use This Guide:** Integrates 100% of the official KL University Course Handout (**Lecture Sessions 1–12 & Break-Fix Labs 1–2**), `CO1-CDIS_Complete Module-1`, `CO 2 CDIS Module2-updated`, `CO 3 PPT -updated`, `CDIS -Quick Revision purpose` (Case Studies 1.1–3.2), AWS Official Docs, and Cloudflare Load Balancing / DNS Docs.

---

## Syllabus & Faculty-Priority Navigation Map

| CO | 🔥 Faculty High-Priority Deep-Dive Sections | Supporting Handout Topics (Also Explained in Full!) |
| :---: | :--- | :--- |
| **CO1** *(L1–L4)* | **[1. Cloud Service Models](#1--cloud-service-models-iaas-caas-paas-faas--saas)** · **[2. Shared Responsibility](#2--shared-responsibility-model-security-of-vs-in-the-cloud)** · **[3. Deployment Models](#3--cloud-deployment-models-places-to-stay)** · **[4. Total Cost of Ownership (TCO)](#4--total-cost-of-ownership-tco--breakeven-math)** | NIST 5 Traits · Virtualization, Popek–Goldberg & CPU Steal (`%st`) / Case Study 1.2 (`t3.medium`) · Global Infra · Multi-Tier HTTP Trace & Distributed Critical Path · AWS 6 Well-Architected Pillars · Migration 7 Rs · Tri-Cloud Parity Matrix |
| **CO2** *(L5–L8)* | **[1. Auto-Scaling](#1--auto-scaling-policies-warm-up-trap--break-fix-2)** · **[2. Serverless Computing](#2--serverless-computing-faas-cold-starts--honest-limits)** · **[3. Purchasing Models](#3--cloud-purchasing-models--finops-discount-traps)** | Workload Placement vs. Compute Sizing · Machine Families (`T/M/C/R/I/P-G`) · `p95` Capacity Planning · 3-AZ `N+1` Sizing Math · **Kubernetes Reconciliation Loop & HPA/VPA/CA** · Case Study 2.1 (2,000-Student Code Grader) & Case Study 2.2 (Mixed K8s Fleet) |
| **CO3** *(L9–L12)* | **[1. CIDR Notation & Tri-Cloud Reservations](#1--cidr-notation-binary-math--tri-cloud-ip-reservations)** · **[2. Worked Subnetting Problems](#2--four-complete-worked-subnetting-problems-6-step-template)** · **[3. Network ACLs (NACL)](#3--network-acls-nacl-vs-security-groups--the-return-rule-trap)** · **[4. Load Balancing](#4--load-balancing-alb-nlb-gwlb-clb--proxied-vs-dns-only)** · **[5. DNS & Failover Math](#5--dns-route-53-cloudflare-cname-flattening--failover-math)** | Public vs. Private Subnets (IGW & NAT GW) · Gateway vs. Interface VPC Endpoints (Case Study 3.2) · Tri-Cloud Filtering Trap (Azure NSG & GCP Firewall are Stateful!) · `resolve → route → reach → respond` 4-Command Diagnostics |

---

# CO1 · Module M1: Cloud Foundations, TCO & Shared Responsibility (15 Marks)

## 1. 🔥 Cloud Service Models (IaaS, CaaS, PaaS, FaaS & SaaS)

### Plain-English Analogy — Eating Pizza Tonight
Each cloud service model lets you hand off one more layer of operational work to the cloud provider, trading low-level control for developer speed:
* **On-Premises** = **Cook pizza from scratch** (buy the land, oven, gas, dough, toppings, bake it, wash dishes).
* **IaaS (Infrastructure as a Service)** = **Take-and-bake pizza** (the cloud rents you raw virtual servers, storage, and VPC networking; **YOU** install/patch the OS, runtime, firewalls, and app!).
* **CaaS (Containers as a Service)** = **Food-court container pods** (the cloud manages the Kubernetes control plane and orchestration; you bring pre-packed container images and manage cluster RBAC).
* **PaaS (Platform as a Service)** = **Pizza delivery** (the cloud patches the OS, database engine, and runtime; **YOU** deploy your application code and manage data).
* **FaaS / Serverless (Function as a Service)** = **Pay strictly per slice eaten** (upload pure functions triggered by events; scales to zero when idle so you pay `$0` for unused capacity!).
* **SaaS (Software as a Service)** = **Dine at a restaurant** (complete ready-to-use software in a browser; you only configure user permissions and own your business data).

```mermaid
flowchart LR
    OnPrem["On-Premises<br/>(Max Control · Max Ops)"] --> IaaS["IaaS<br/>EC2 / Azure VM / GCE"]
    IaaS --> CaaS["CaaS<br/>EKS / AKS / GKE"]
    CaaS --> PaaS["PaaS<br/>Beanstalk / App Service / RDS"]
    PaaS --> FaaS["FaaS (Serverless)<br/>Lambda / Cloud Run Func"]
    FaaS --> SaaS["SaaS<br/>M365 / Workspace / CRM<br/>(Min Control · Min Ops)"]
```

### Complete 5-Model Comparison Table

| Dimension | **IaaS** *(Infrastructure)* | **CaaS** *(Containers)* | **PaaS** *(Platform)* | **FaaS** *(Serverless)* | **SaaS** *(Software)* |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **What You Get** | Virtualized compute, block/object storage, VPC | Managed Kubernetes / container orchestration | Managed runtime, OS, DBs, CI/CD & scaling | Event-driven code execution (scale-to-zero) | Complete ready-to-use app via browser/API |
| **Customer Control** | **High** (OS, runtime, firewall, app, data) | **High-Moderate** (images, pods, RBAC) | **Moderate** (app code, config, data) | **Low-Moderate** (function code, triggers, IAM) | **Minimal** (user roles, settings, data governance) |
| **Who Patches OS?** | **Customer** | Shared (CSP: control plane; Cust: image) | **Provider** | **Provider** | **Provider** |
| **Billing Unit** | Per instance-hour, GB-mo, GB egress | Per node/vCPU-hr or pod vCPU-sec (Fargate) | Per app instance / DB-hour | Per invocation + GB-second of runtime | Per user/seat/month or transaction |
| **Examples** | AWS EC2, Azure VM, GCP Compute Engine | AWS EKS, Azure AKS, GCP GKE | Elastic Beanstalk, Azure App Service, RDS | AWS Lambda, Azure Functions, Cloud Run Func | Microsoft 365, Google Workspace, Salesforce |

* **Single-Tenant vs. Multi-Tenant SaaS:** *Single-tenant* dedicates an isolated app/DB instance per customer (stronger regulatory isolation, custom upgrade windows, higher cost); *Multi-tenant* shares infrastructure across customers with logical isolation (lower cost, automatic vendor-driven upgrades).
* **NIST SP 800-145 Five Essential Cloud Characteristics:** (1) On-demand self-service, (2) Broad network access, (3) Resource pooling (multitenancy), (4) Rapid elasticity, (5) Measured service.

---

## 2. 🔥 Shared Responsibility Model (Security *of* vs. *in* the Cloud)

**The Golden Rule:** Cloud security is NEVER 100% the provider's job—and NEVER 100% yours. As you move right from IaaS → PaaS → SaaS, the cloud provider takes over more infrastructure layers, **but Customer Data, User Access (IAM), and Client Endpoints ALWAYS belong to the Customer!**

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

* **Security *OF* the Cloud (CSP):** Physical data-center guards/power/cooling, server hardware/PSUs, physical network fabric, hypervisor, and managed service foundations.
* **Security *IN* the Cloud (Customer):** Data classification & encryption, IAM users/roles/MFA, S3 bucket policies, Security Groups/NACLs, guest OS patching (on IaaS), application code, and client endpoints.

### Operational IaaS RACI Matrix (Faculty Table 1.46)

| Operational Task | Application Team | Cloud Platform Team | Cloud Provider (CSP) |
| :--- | :--- | :--- | :--- |
| **Guest OS Patching (monthly baseline)** | Consulted | **Responsible** | Not involved |
| **Data Backup & Scheduled Restore Testing** | **Accountable** | **Responsible** | Not involved |
| **Security Group & NACL Firewall Rules** | Consulted | **Responsible** | Not involved |
| **Hypervisor & Physical Host Hardware / PSU** | Informed | Informed | **Responsible** |
| **Application Code Deployment** | **Responsible** | Consulted | Not involved |

> **Exam Break-Fix Traps (Official Case Study 1.1 & Break-Fix 1):**
> 1. **Publicly readable KYC S3 bucket:** **100% Customer fault** (data access/bucket policy = Security *IN* the cloud!).
> 2. **Data-center Power Supply Unit (PSU) failure rebooting a VM:** **100% CSP responsibility** (physical infrastructure = Security *OF* the cloud!).
> 3. **Unpatched EC2 OS breach:** **100% Customer fault** (fix with AWS SSM Patch Manager, golden AMIs in CI/CD, least-privilege SGs, AWS Inspector + GuardDuty).
> 4. **Employee deletes SaaS files past vendor retention window:** **Customer responsibility** (independent data governance & backup stay with the customer even on SaaS!).

---

## 3. 🔥 Cloud Deployment Models ("Places to Stay" Analogy)

Think of where you stay when traveling—a Deployment Model defines *where* infrastructure lives, *who owns it*, and *who is permitted to use it*:

| Model & Analogy | Ownership & Access | Key Strengths | Key Trade-Offs | Classic Exam Scenario |
| :--- | :--- | :--- | :--- | :--- |
| **Public Cloud** *(Hotel)* | CSP owns & operates; multi-tenant public access | Zero upfront CapEx, instant global scale, rapid elasticity | Less hardware control, recurring OpEx | Startup launching an e-commerce app with unpredictable flash sales |
| **Private Cloud** *(Own House)* | Dedicated exclusively to one organization | Maximum hardware/network isolation, strict compliance | High upfront CapEx, hardware refresh & ops staff | Defense agency or bank core ledger needing dedicated hardware |
| **Community Cloud** *(Gated Society)* | Shared by organizations with identical regulations/mission | Splits infra costs while enforcing shared compliance | Shared governance friction, narrower scale | 4 hospitals + state health ministry sharing a regulated health cloud |
| **Hybrid Cloud** *(Own House + Hotel Rooms for Wedding)* | Private core linked to Public Cloud via VPN / Direct Connect | Keeps sensitive records/keys on-prem while scaling web tiers in cloud | Complex networking (non-overlapping CIDRs!), dual ops | Indian bank keeping KYC/encryption keys on-prem while bursting festival EMI traffic to AWS |
| **Multi-Cloud** *(Multiple Hotel Chains)* | Uses 2+ independent Public CSPs (e.g., AWS + GCP) | Avoids single-vendor lock-in; picks best-of-breed services | Cross-cloud egress fees, dual IAM/skillset overhead | Production app on AWS + BigQuery/AI analytics on GCP |

* **Sovereign Cloud Regions:** Dedicated in-country cloud regions built for strict national data-residency laws.
* **Two Classic Exam Traps:** (1) An organization CAN be **both Hybrid and Multi-Cloud** simultaneously; (2) **Cloud Bursting** (spilling peak load from private to public cloud) is an **elasticity behavior inside Hybrid Cloud—NOT a 6th deployment model!**

---

## 4. 🔥 Total Cost of Ownership (TCO) & Breakeven Math

**What Is TCO?** The **complete** cost of acquiring, migrating, operating, securing, and retiring an IT workload over 3–5 years—comparing On-Premises (**CapEx-heavy**) against Cloud (**OpEx-heavy**) honestly!

```mermaid
flowchart TD
    TCO["Total Cost of Ownership (TCO)"] --> Dir["Direct (Visible / Tangible) Costs<br/>• Server/network hardware OR EC2 & storage bills<br/>• OS & database software licenses<br/>• Data-center power, cooling & rack space<br/>• Cloud data egress & NAT Gateway processing fees"]
    TCO --> Ind["Indirect (Hidden / Intangible) Costs<br/>• Revenue loss during outages / downtime<br/>• IT staff hours spent racking & patching servers<br/>• Migration engineering & team retraining<br/>• Opportunity cost of slow time-to-market"]
```

$$\text{Breakeven Hours} = \frac{\text{Upfront CapEx}}{\text{Cloud Hourly Rate} - \text{On-Prem Running Cost/hr}}, \qquad \text{ROI (\%)} = \frac{\text{Net Benefit}}{\text{Total Investment}} \times 100$$

* **Honest Cloud Economics Rule:** **Cloud wins decisively** for variable, spiky, or low-utilization workloads (e.g., 22% utilization, university exam registration portals) OR when an expensive on-prem hardware refresh is due soon. **On-Premises wins** for flat, 100%-utilized, already-owned 24/7 steady capacity!
* **Worked Numerical 1 — CapEx Breakeven (`$250,000` server + `$0.60/hr` power vs. `$30.60/hr` cloud, `730 hrs/mo`):**
  * **24 hours/day:** Net hourly cloud premium = `$30.60 - $0.60 = $30.00/hr` → $\frac{\$250,000}{\$30} = \mathbf{8,333.3\text{ hours}} = \mathbf{11.42\text{ months}}$.
  * **12 hours/day (cloud stopped off-hours):** At `365 active hrs/mo` → **`22.83 months`** *(or `23.3 months` if on-prem pays `$14.40/day` 24/7 vs. cloud `$367.20/day`)*.
* **Worked Numerical 2 — 4-Year TCO Crossover:** On-prem `$1.2M/yr` vs. Cloud `$0.9M/yr + $0.6M` migration: Yr 1 `$1.2M vs $1.5M` · Yr 2 `$2.4M vs $2.4M` (exact breakeven!) · **Yr 3 `$3.6M vs $3.3M` (Cloud strictly cheaper from Year 3!)** · Yr 4 `$4.8M vs $4.2M` (`$600k` total saved).

---

## 5. Supporting CO1 Essentials (Virtualization, CPU Steal, Tracing, 7 Rs & Tri-Cloud)

* **Popek & Goldberg's 3 VMM Properties (1974):** (1) **Equivalence** (guest OS behaves identically to bare metal), (2) **Resource Control** (hypervisor keeps full hardware control), (3) **Efficiency** (most CPU instructions run natively). Evolution: `IBM CP-40 → x86 Intel VT-x/AMD-V → Containers (namespaces/cgroups) → Firecracker microVMs`.
* **Official Case Study 1.2 (*Quiet Slow `t3.medium` on Result Day* & 7 Rs):** A university portal on a burstable **`t3.medium`** takes 20 seconds to load while guest OS shows only **25% CPU**! **Two Root Causes:** (1) **Exhausted CPU Credits** throttling the burstable `t3` instance, AND (2) **High CPU Steal (`%st`)** from **noisy neighbors** hogging physical cores on an oversubscribed host (or **memory ballooning**). *Fix:* Move to fixed-performance **`m7i.large`** + Auto Scaling! **7 Rs:** Exam Portal → **Rehost** · Self-managed MySQL → **Replatform** (to RDS) · 10-yr-old unused alumni forum → **Retire**! *(All 7 Rs: Rehost, Replatform, Repurchase, Refactor, Relocate, Retain, Retire.)*
* **Multi-Tier HTTP Trace & Distributed Critical Path:** `Browser → Route 53 → CloudFront (X-Cache: Hit/Miss) → ALB (X-Amzn-Trace-Id) → Private EC2 → Redis → Multi-AZ RDS`. For parallel spans, critical path = $\sum\text{serial} + \max(\text{parallel})$: `Gateway 120 + Order 180 + max(Payment 900, Inventory 350) + DB 250 =` **`1,450 ms`** (speeding up Inventory saves `0 ms`!).
* **AWS Well-Architected 6 Pillars** *(Azure has 5)*: Operational Excellence · Security · Reliability · Performance Efficiency · Cost Optimization · Sustainability.

### Complete Tri-Cloud Parity Matrix

| Cloud Primitive | AWS | Microsoft Azure | Google Cloud (GCP) |
| :--- | :--- | :--- | :--- |
| **VMs / Auto-Scaling** | EC2 / ASG | Virtual Machines / VMSS | Compute Engine / MIG |
| **Kubernetes / Serverless Cont.** | EKS / ECS Fargate | AKS / Container Apps | GKE / Cloud Run |
| **Serverless Functions / Batch** | Lambda / AWS Batch | Azure Functions / Azure Batch | Cloud Run Functions / Cloud Batch |
| **Right-Sizing Advisor** | Compute Optimizer | Azure Advisor | Cloud Recommender |
| **Virtual Network** | VPC (Regional) | VNet (Regional) | VPC (**Global**) |
| **L4 / L7 Load Balancer** | NLB / ALB | Azure LB / App Gateway | Network LB / Application LB |
| **DNS / CDN** | Route 53 / CloudFront | Azure DNS / Front Door & CDN | Cloud DNS / Cloud CDN |
| **Dedicated Private Link** | Direct Connect | ExpressRoute | Cloud Interconnect |

---

# CO2 · Module M2: Auto-Scaling, Serverless, Kubernetes & Purchasing Models (15 Marks)

## 1. 🔥 Auto-Scaling (Policies, Warm-Up Trap & Break-Fix 2)

### Workload Placement vs. Compute Sizing & Sizing Arithmetic
* **Workload Placement** = *where* a workload runs (Region, Multi-AZ, Hybrid); **Compute Sizing** = *how much* resource it needs (`vCPU`, `RAM`).
* **Machine Families (`vCPU:RAM`):** `T` (Burstable credits — light/dev) · `M` (`1:4` general) · `C` (`1:2` compute) · `R` (`1:8+` memory/Redis/DB) · `I` (local NVMe IOPS) · `P/G` (GPU). **Affinity** packs chatty VMs close for low latency; **Anti-Affinity** spreads replicas across racks/AZs for HA.
* **`p95` Capacity Planning:** Sizing on **average** CPU crashes during busy evenings; sizing on the **1-second annual peak** wastes 60% idle budget; sizing steady baseline on **`p95`** (19th of 20 sorted hourly samples) balances cost & stability while auto-scaling absorbs rare spikes!
* **3-AZ `N+1` Sizing Formula:** Peak `2,400 RPS`, `c7i.xlarge` handles `600 RPS`: Active needed = $\lceil 2400/600 \rceil = \mathbf{4}$. To survive losing **1 full AZ**, the remaining **2 AZs** must hold all 4 → `per_AZ = ceil(4 / 2) = 2` → **Total = `3 × 2 = 6` instances**!

### The Four Auto-Scaling Policies (Stateless App Tier Required!)
Vertical scaling (bigger VM) hits hardware ceilings and requires restarts. Horizontal scaling via an **Auto Scaling Group (`Min / Desired / Max`)** scales smoothly ONLY when user sessions are externalized to Redis/DynamoDB (**stateless app tier**!).

| Policy Type | How It Works (Verified vs. AWS EC2 Auto Scaling Docs) | Best Real-World Use Case |
| :--- | :--- | :--- |
| **1. Target Tracking** *(Default!)* | Thermostat keeping a metric at target (e.g., CPU `50%`). **Availability-first:** scales out if *any* policy triggers (rounding fractional VMs UP: `+1.5 → +2`); scales in slowly only if *all* policies agree. Watch `INSUFFICIENT_DATA` stalling! | Organic gradual web/API traffic |
| **2. Step Scaling** | Adds explicit instance counts at specific CloudWatch alarm thresholds (`+2` at 70%, `+6` at 90%) | Custom aggressive jump curves |
| **3. Scheduled Scaling** | Launches capacity on a fixed clock (e.g., 11:45 AM before 12:00 PM exam submission!) | **Known calendar spikes** (results day, flash sales, market open) |
| **4. Predictive Scaling** | Uses ML on **≥ 1 day of historical traffic** to pre-warm instances before repeating waves | **Repeating daily/weekly cycles** where VM boot is slow |

```mermaid
flowchart LR
    Spike["Traffic jumps 5× in 60 sec<br/>(or 2,000 Students Submit at 12:00 PM)"] --> Check{"Reactive Policy?<br/>(EC2 Boot = 3–4 min)"}
    Check -- "Warm-up > Ramp!" --> Fail["Fails! New VMs boot AFTER<br/>fleet crashes & times out!"]
    Check -- "Fix: Pre-position + Buffer" --> Win["Scheduled / Predictive Scaling<br/>+ Amazon SQS Queue Buffer<br/>+ Warm Pool / Pre-baked AMI"]
```

* **Golden Auto-Scaling Discriminator:** When **instance warm-up time > workload ramp time**, **no reactive policy can win**! Fix with Scheduled/Predictive scaling, EC2 Warm Pools, pre-baked AMIs, or faster containers/Fargate.
* **Holiday-Return Cascading Outage & Break-Fix 2 (*"It Will Not Scale"* — 5 Checks):** Deep dependency health checks (testing a shared DB) fail during load saturation → ASG kills *healthy* web VMs → provisioning stalls! Always check: (1) `Max` capacity or AWS vCPU quota hit, (2) warm-up > ramp, (3) **subnet IP exhaustion**, (4) deep health-check replacement loops, (5) stateful local sessions.

---

## 2. 🔥 Serverless Computing (FaaS), Cold Starts & Kubernetes Self-Healing

### Kubernetes Is a Reconciliation Loop (Not Just a Deployment Tool!)
When you deploy `replicas: 3` on Kubernetes, the control plane continuously compares **observed state** vs. **desired state in `etcd`**:
* If a Worker Node crashes → **`kubelet`** stops sending heartbeats → **`kube-controller-manager`** spots fewer running Pods than `etcd` desires → creates replacement Pods → **`kube-scheduler`** binds them onto healthy nodes (**Self-Healing!**).
* **Three K8s Autoscalers:** **HPA** (scales Pod replica count) · **VPA** (adjusts container CPU/RAM requests) · **Cluster Autoscaler** (adds/removes underlying Worker Nodes).

### Serverless Functions (`AWS Lambda` / `Azure Functions` / `Cloud Run Functions`)
Upload pure code → runs inside an isolated **Firecracker microVM** on event triggers (HTTP, S3, SQS) → scales massively in milliseconds → **scales to zero (`$0` idle bill!)** → billed per invocation + GB-seconds.
* **Five Honest Limits of Serverless:**
  1. **Cold Starts:** Allocating a fresh microVM, attaching VPC networking (ENI), loading the runtime (worst for heavy **JVM/.NET** & huge packages), and running init code adds `100 ms – several seconds` of tail latency.
     * **Three Official Cold-Start Fixes:** **(a) Provisioned Concurrency** (keeps pre-warmed microVMs waiting), **(b) Smaller deployment packages**, **(c) Move DB pools & AWS SDK initialization OUTSIDE the handler** (global scope reused across warm calls!).
  2. **Execution Ceiling:** Hard timeout (e.g., **15 minutes** on AWS Lambda — unsuitable for multi-hour ML/ETL).
  3. **Concurrency Quotas:** Regional burst/account concurrency limits can throttle spikes unless reserved.
  4. **Payload Caps:** Synchronous HTTP body limits (e.g., 6 MB on AWS Lambda).
  5. **Stateless Execution:** Zero guaranteed local disk/RAM persistence between calls (externalize state to DynamoDB/S3/Redis!).
* **Official Case Study 2.1 (2,000-Student 12:00 PM Untrusted Code Grader, `25 s` each):** Pre-warm via **Scheduled Scaling (11:45 AM)** + buffer burst via **Amazon SQS** + isolate untrusted student code in **Sandbox Containers (`gVisor` / `Kata`)** + execute short `25 s` jobs via **Lambda with Provisioned Concurrency (11:55 AM)**!

---

## 3. 🔥 Cloud Purchasing Models & FinOps Discount Traps

Remember the FinOps rule: ***"In the cloud, you are buying time, not things."***

| Purchasing Model | Discount | Commitment | Interruption | Best Workload Match (Case Study 2.2: Food-Delivery K8s!) |
| :--- | :--- | :--- | :--- | :--- |
| **On-Demand** | `0%` (List) | None; stop anytime | None | **6 extra dinner-surge K8s nodes (7–11 PM)** & unpredictable bursts |
| **Reserved Instances (RIs)** | Up to **`~72%`** | 1- or 3-yr **resource units** (Regional **ISF**: two `m5.large` = one `m5.xlarge`) | None | **10 steady 24/7 baseline nodes** / steady RDS |
| **Savings Plans / GCP CUDs** | Up to **`~66–72%`** | 1- or 3-yr **monetary `$/hr`** (Compute SP flexes across EC2 families, Fargate & Lambda; GCP CUDs cover vCPU+RAM) | None | **10 steady 24/7 baseline nodes** evolving across machine families |
| **Spot / Preemptible** | Up to **`90%` off!** | None (spare capacity) | **High** (~2-min reclaim!) | **Overnight checkpointed batch jobs** (never buy RIs/SPs for a 4 hr/day job!) |
| **Dedicated Hosts** | Premium | Dedicated physical server | None | Strict compliance or **BYOL** per-socket/core software licenses |
| **Subscription** | Fixed fee | Monthly / annual per seat | None | SaaS applications (`Microsoft 365`, `Salesforce`) |

* **Three Critical FinOps Exam Concepts:**
  1. **Reservation Vacancy (Overcommitment):** Buying a 24/7 RI/SP for a nightly **4-hour batch job** leaves 20 wasted empty hours every day → use **Spot Instances** instead!
  2. **Amortized Cost:** Spreads an All-Upfront 1-yr/3-yr payment evenly per hour across the term so financial reports show true hourly cost instead of a fake Month-1 spike.
  3. **🔥 Compute Savings Plan Account-Affinity Trap (*Cloud FinOps*):** A Compute SP applies inside its **purchasing account first** before sharing across an AWS Organization. If placed in an account running low-discount **Lambda (~17% off)** while another member account runs steady **EC2 (up to 75% off)**, you burn your commitment on 17% savings instead of 75%! *Fix:* Buy centralized SPs in an empty payer/management account so AWS automatically allocates them to highest-discount EC2 first!

---

# CO3 · Module M3: CIDR, Subnetting, NACL, Load Balancing & DNS (15 Marks)

## 1. 🔥 CIDR Notation, Binary Math & Tri-Cloud IP Reservations

Think of an IPv4 address (`32 bits`, four 8-bit octets) like a phone number: the **prefix `/P`** is the **area code (Network bits)**, and **$H = 32 - P$** is the **house number (Host bits)**. **Higher prefix (`/28`) = SMALLER subnet; lower prefix (`/23`) = LARGER subnet!**

* **RFC 1918 Private Ranges (Used Inside Cloud VPCs):** `10.0.0.0/8` · `172.16.0.0/12` · `192.168.0.0/16`.
* **Exact Formulas:** $H = 32 - P$, Total $= 2^H$, Traditional Usable $= 2^H - 2$, **AWS / Azure Usable $= 2^H - 5$**, **GCP Usable $= 2^H - 4$**.
* **AWS 5 Reserved IPs per Subnet** (example `10.0.1.0/24`): `.0` Network · `.1` VPC Router · `.2` AWS DNS Resolver · `.3` Future Use · `.255` Broadcast. *(GCP reserves only **4 IPs**: `.0` network, `.1` gateway, second-to-last `.254`, and broadcast `.255`.)*
* **No-Calculator Mask Shortcut:** Last octet of Subnet Mask $= 256 - \text{Total IPs}$ (for `/24`–`/30`; e.g., `/26` = `256 - 64 = 192` → `255.255.255.192`).

### Verified Tri-Cloud Subnet Size & Usable IP Table (AWS vs. Azure vs. GCP)

| CIDR Prefix | Subnet Mask | Host Bits ($H$) | Total IPs ($2^H$) | Trad. ($2^H-2$) | **AWS ($2^H-5$ · Min `/28`)** | **Azure ($2^H-5$ · Min `/29`)** | **GCP ($2^H-4$ · Min `/29`)** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`/23`** | `255.255.254.0` | 9 | **512** | 510 | **507** | **507** | **508** |
| **`/24`** | `255.255.255.0` | 8 | **256** | 254 | **251** | **251** | **252** |
| **`/25`** | `255.255.255.128` | 7 | **128** | 126 | **123** | **123** | **124** |
| **`/26`** | `255.255.255.192` | 6 | **64** | 62 | **59** | **59** | **60** |
| **`/27`** | `255.255.255.224` | 5 | **32** | 30 | **27** | **27** | **28** |
| **`/28`** | `255.255.255.240` | 4 | **16** | 14 | **11** *(AWS minimum!)* | **11** | **12** |
| **`/29`** | `255.255.255.248` | 3 | **8** | 6 | **Rejected by AWS!** *(min `/28`)* | **3** *(Azure min)* | **4** *(GCP min)* |
| **`/30`** | `255.255.255.252` | 2 | **4** | 2 | **Rejected by AWS!** | **Rejected** | **Rejected** |

---

## 2. 🔥 Four Complete Worked Subnetting Problems (Official 6-Step Template)

> **Official 6-Step Exam Template:** (1) Host bits $H=32-P$ → (2) Block size $2^H$ → (3) Subnet mask → (4) Network, usable range & broadcast → (5) Traditional (`-2`) vs. AWS (`-5`) usable counts → (6) Overlap check & fix!

### Problem 1 — `10.0.0.0/16` Overlap Check (`CO 3 PPT`)
* `S1 = 10.0.1.0/25` (`128` total, `123` AWS usable, range `.0–.127`, bc `.127`) — OK
* `S2 = 10.0.1.128/25` (`128` total, `123` AWS usable, range `.128–.255`, bc `.255`) — OK
* `S3 = 10.0.2.0/26` (`64` total, `59` AWS usable, range `.0–.63`, bc `.63`) — **CONFLICT!**
* `S4 = 10.0.2.32/27` (`32` total, `27` AWS usable, range `.32–.63`, bc `.63`) — **OVERLAPS S3 on `.32–.63`!**
* **Fix:** Keep `S3` at `10.0.2.0/26` and move **`S4` to `10.0.2.64/27`** (range `.64–.95`, bc `.95`, `27` AWS usable).

### Problem 2 — `172.16.0.0/16` With a `/23` Subnet (`CO 3 PPT -updated.pdf`)
* `S1 = 172.16.20.0/24`: `256` total (`254` trad / `251` AWS), range `172.16.20.0 – 172.16.20.255`.
* `S2 = 172.16.20.128/25`: `128` total (`126` trad / `123` AWS), range `172.16.20.128 – 172.16.20.255` → **OVERLAPS completely inside `S1`!**
* `S3 = 172.16.21.0/24`: `256` total (`254` trad / `251` AWS), range `172.16.21.0 – 172.16.21.255`.
* `S4 = 172.16.22.0/23`: $H = 9 \implies 512$ total (`510` trad / **`507` AWS**), mask `255.255.254.0`, range **`172.16.22.0 – 172.16.23.255`** (first trad `.22.1`, last `.23.254`, bc `.23.255`).
* **Fix:** Relocate **`S2` to `172.16.24.0/25`** (range `172.16.24.0 – 172.16.24.127`, bc `.24.127`)!

### Problem 3 — Official Case Study 3.1 (`10.50.0.0/16`)
* `A = 10.50.1.0/25` (`.0–.127`) · `B = 10.50.1.128/26` (`.128–.191`, `59` AWS) · `C = 10.50.1.160/27` (`.160–.191` — **OVERLAPS B!**) → **Fix:** Move **`C` to `10.50.1.192/27`** (`.192–.223`, `27` AWS usable).

### Problem 4 — 3-AZ Cloud VPC (`10.42.0.0/16`) & `/28` IP Exhaustion Trap
* Pick non-overlapping `10.42.0.0/16` (overlapping `10.0.0.0/16` VPCs **cannot** be peered!). Allocate 9 subnets across 3 AZs: Public `/24` (`10.42.0–2.0/24`), Private App `/24` (`10.42.10–12.0/24` — sized for **rolling deployments** running old + new containers simultaneously!), Private DB `/27` (`10.42.20–22.0/27`, `27` AWS usable). Shrinking an app subnet to `/28` (`11` AWS usable) with `12` tasks causes **IP Address Scope Exhaustion** while CPU/RAM sit idle!

---

## 3. 🔥 Network ACLs (NACL) vs. Security Groups & The Return-Rule Trap

```mermaid
flowchart LR
    User["Browser<br/>198.51.100.25 : 51514"] -->|"1. Request → Dest Port 443<br/>Inbound NACL Rule 100: ALLOW 443"| Web["Web Server in Subnet<br/>10.40.1.20 : 443"]
    Web -->|"2. Reply → Dest Port 51514!<br/>Outbound NACL MUST allow TCP 1024–65535!"| Trap{"Stateless NACL<br/>Outbound Check"}
    Trap -- "Only Outbound 443 allowed" --> Drop["DROPPED! Checkout Timeout!"]
    Trap -- "Outbound 1024–65535 allowed" --> OK["Reply Reaches Browser!"]
```

* **How NACL Rule Evaluation Works (AWS Official Docs):** Separate Inbound & Outbound tables with rule numbers **`1–32766`**, evaluated strictly in **ascending numerical order — FIRST MATCH WINS** (implicit `* DENY ALL` at bottom; leave gaps of 100 like `100, 200, 300` so an urgent `Rule 50: DENY 203.0.113.0/24` fits above `Rule 100: ALLOW 443`!). Default NACL = Allow all; Custom NACL = Deny all until rules are added.
* **Subtle AWS NACL Limitations:** NACLs only filter traffic *crossing* a subnet boundary (never intra-subnet) and **cannot filter** traffic to/from **AWS DNS Resolver (`.2`), DHCP, EC2 Instance Metadata Service (IMDS), ECS metadata, Amazon Time Sync, or the default VPC router**!

| Feature | **AWS Security Group (SG)** | **AWS Network ACL (NACL)** |
| :--- | :--- | :--- |
| **Statefulness** | **Stateful** (auto-allows return replies!) | **Stateless** (**Return-Rule Trap:** must explicitly allow Outbound TCP `1024–65535`!) |
| **Scope & Rule Types** | **ENI / Instance-level** · **Allow-only** (no explicit Deny!) | **Subnet-level** · **Allow AND Explicit Deny** (only VPC filter blocking a rogue CIDR!) |
| **Evaluation Order** | Evaluates **ALL rules** before deciding | **Ascending rule numbers**; **first match wins** |
| **Targets & Intra-Subnet** | CIDRs **OR another SG ID** (tier chaining!) · filters intra-subnet | **CIDRs only** · does **NOT** filter intra-subnet traffic |
| **🔥 Tri-Cloud Caveat** | **Azure NSG** and **GCP VPC Firewall** are **STATEFUL** (auto-allowing return traffic — NOT stateless clones of AWS NACLs!) | |

---

## 4. 🔥 Load Balancing (ALB, NLB, GWLB, CLB & Proxied vs. DNS-Only)

| Load Balancer | OSI Layer | Protocols & Capabilities | Best Real-World Use Case |
| :--- | :---: | :--- | :--- |
| **ALB (Application LB)** | **Layer 7** | HTTP/HTTPS path (`/api/*`), host, header/cookie routing; TLS termination; **AWS WAF** | Web apps, REST APIs, microservices, ECS/EKS |
| **NLB (Network LB)** | **Layer 4** | TCP/UDP; **static/Elastic IP**; millions of RPS; ultra-low latency; **preserves client IP** | Gaming, IoT, financial trading, non-HTTP TCP/UDP |
| **GWLB (Gateway LB)** | **Layer 3** | Transparent **GENEVE** routing through 3rd-party virtual firewalls / IDS / IPS | Centralized inline security inspection |
| **CLB (Classic LB)** | L4/L7 | Legacy basic HTTP/TCP balancing | Legacy EC2-Classic migrations only |

* **Health Checks & Auto-Healing:** Target Groups probe targets via TCP port or HTTP `GET /health` (`200 OK`), automatically draining unhealthy targets across Multi-AZs and restoring them once healthy. Keep liveness checks shallow so a brief DB blip doesn't cause an unhealthy-target cascade!
* **DNS-Only vs. Proxied Layer-7 Load Balancing (Cloudflare Docs Verified):**
  * **DNS-Only (Gray Cloud):** Default 30 s TTL, exposes origin IPs, relies on resolvers obeying TTLs, **no WAF, no session affinity, no endpoint drain, no Least-Outstanding-Requests steering**.
  * **Proxied L7 (Orange Cloud / Edge LB):** Hides origin IPs behind Anycast edge + WAF, instant failover with **Zero-Downtime Failover (Temporary / Sticky)**, session affinity (`__cflb` cookie/header), and graceful **endpoint drain**!

---

## 5. 🔥 DNS (Route 53, Cloudflare CNAME Flattening & Failover Math) + VPC Endpoints & Diagnostics

```mermaid
flowchart LR
    B["Browser: www.app.com"] --> Rec["ISP Recursive Resolver<br/>(Caches answer for TTL seconds!)"]
    Rec -->|"Cache Miss"| R53["Route 53 Authoritative DNS<br/>(Routing Policy + Health Check)"]
    R53 -->|"Healthy IP + TTL"| Rec --> B --> Web["Healthy ALB / CloudFront"]
```

* **Hosted Zones & Records:** **Public Hosted Zone** (internet) vs. **Private Hosted Zone** (internal VPC names). Records: `A` (IPv4), `AAAA` (IPv6), `MX`, `TXT`, `NS`, `SOA`. **RFC 1912 forbids `CNAME` at the zone apex (`@` / `app.com`)!** Two cloud solutions: **Route 53 `Alias`** (free, tracks ALB/CloudFront/S3 IPs automatically) and **Cloudflare CNAME Flattening** (resolves apex CNAMEs dynamically at the edge).
* **Six Route 53 Routing Policies:** **Simple** (static, no HC) · **Weighted** (% split — canary/A-B) · **Latency** (lowest-RTT Region) · **Failover** (Active-Passive Primary/Secondary + HC) · **Geolocation** (country/continent compliance) · **Multivalue Answer** (up to 8 healthy IPs).
* **Worst-Case DNS Failover Lower Bound (Guaranteed Numerical!):**
  $$\text{Worst-Case DNS Failover Time} \ge (\text{Health Check Interval} \times \text{Unhealthy Threshold}) + \text{DNS Record TTL}$$
  * *Check:* `30 s × 3 + 300 s TTL =` **`390 seconds minimum`** (`TTL = 60 s` → `150 s`). Active TCP sessions do NOT migrate and some resolvers ignore short TTLs → always verify from a **client (`dig`)**, or front with a **proxied L7 Edge LB**!
* **VPC Endpoints & Official Case Study 3.2 (Break-Fix Networking & High NAT Bills):**
  * **Public Subnet (`0.0.0.0/0 → IGW`)** vs. **Private Subnet (`0.0.0.0/0 → NAT GW` sitting in Public Subnet)**.
  * **Cut NAT Bills:** Attach a **free S3 / DynamoDB Gateway VPC Endpoint** (route table entry, `$0` NAT per-GB fees!) AND a **CloudWatch Interface VPC Endpoint (PrivateLink ENI)** for private EC2 logs!
  * **4-Command Fault Localization (`resolve → route → reach → respond`):**
    1. **Resolve (`dig` / `nslookup`):** If IP works but domain fails → strictly a **DNS** bug!
    2. **Route (`ip route` / Route Table):** Check IGW, NAT, Endpoints, zero CIDR overlap.
    3. **Reach (`nc -zv` + VPC Flow Logs + Reachability Analyzer):** **`Connection Refused`** on port 3306 proves DNS, routing, SG & NACL **all worked**—the DB service is stopped or blocked by the OS local firewall! **`Timeout`** proves silent drop by SG, NACL return-rule trap, or missing route!
    4. **Respond (`curl -Iv` / `aws s3 ls`):** **`AccessDenied`** = IAM/bucket policy error; **`timeout`** = network/route/SG/endpoint error!

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 (15M): Bank Loan App & University ERP — Models, TCO, Shared Responsibility & Quiet Slow VM
* **(a) [5M · BTL3]:** `$250k` server (`$0.60/hr`) vs. `$30.60/hr` cloud (`730 h/mo`) → 24/7 breakeven **`11.42 mo`**; 12h/day **`22.83–23.3 mo`**; 4-yr crossover **Year 3**; cite 3 direct + 3 indirect TCO costs.
* **(b) [6M · BTL4]:** Choose **Hybrid Cloud** (KYC/keys on India hardware + public AWS festival burst) & **7 Rs** (Portal→Rehost, MySQL→Replatform RDS, old forum→Retire). Diagnose slow `t3.medium` at 25% CPU = **exhausted CPU credits + `%st` noisy neighbor** → move to `m7i.large`.
* **(c) [4M · BTL5]:** Public KYC S3 bucket / unpatched EC2 = **Customer** (SSM Patch Manager, golden AMIs, SGs, GuardDuty); DC PSU crash = **CSP**.

### Q2 · CO2 (15M): 2,000-Student 12:00 PM Code Grader, K8s Self-Healing & FinOps Pricing Mix
* **(a) [5M · BTL3]:** `2,400 / 600 = 4` active → 3-AZ `N+1` = `per_AZ = 2` → **6 total instances**.
* **(b) [6M · BTL4]:** 12:00 PM surge (`25 s` each; 4-min EC2 boot) → **Scheduled Scaling (11:45 AM) + SQS + Sandbox Containers (`gVisor`/`Kata`) + Provisioned Concurrency Lambda (11:55 AM)** + K8s self-healing (`kubelet → kube-controller-manager vs. etcd → kube-scheduler`) & HPA/VPA/CA.
* **(c) [4M · BTL5]:** Mixed K8s fleet: 10 steady nodes → **SP/RI** (watch FinOps Compute SP Lambda ~17% vs. EC2 ~75% trap!), 6 dinner-surge nodes → **On-Demand**, overnight checkpointed batch → **Spot (90% off)**!

### Q3 · CO3 (15M): Multi-AZ VPC Subnetting, NACL Checkout Trap, Endpoints & Route 53 Failover
* **(a) [5M · BTL3]:** 6-step CIDR audit on `172.16.0.0/16` (`S2=172.16.20.128/25` overlaps `S1=172.16.20.0/24`; `S4=172.16.22.0/23` = `507` AWS usable → move `S2` to `172.16.24.0/25`) + AWS min `/28` vs. Azure/GCP `/29`.
* **(b) [6M · BTL4]:** Fix NACL checkout timeout (`Outbound TCP 1024–65535`), cut NAT bills with free **S3 Gateway Endpoint** + **CloudWatch Interface Endpoint**, diagnose port 3306 **`Connection Refused`** (stopped DB / local OS firewall) vs. `Timeout`.
* **(c) [4M · BTL5]:** Route 53 failover lower bound `(30s×3) + 300s = 390 s` → lower TTL to `60s` (`150s`) or front with **proxied L7 Edge LB** (plus Alias / Cloudflare CNAME Flattening at apex); verify with `dig` / `curl -Iv`.
