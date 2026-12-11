# Cloud Infrastructure and Services — Complete Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Built for Total Clarity & 45/45 Exam Mastery:** Every single topic from the official KL University Course Handout (**Lecture Sessions 1–12 & Break-Fix Labs 1–2**), **`CO1-CDIS_Complete Module-1.pdf`**, **`CO 2 CDIS Module2-updated.pdf`**, **`CO 3 PPT -updated.pptx`**, and **`CDIS -Quick Revision purpose.pdf`** (including all official Case Studies 1.1, 1.2, 2.1, 2.2) is explained from scratch with analogies, native GitHub **Mermaid & ASCII visuals**, verified Tri-Cloud tables, and full **15-mark scenario playbooks** for **Fri, Dec 18, 2026**.
>
> **🔥 Faculty High-Priority Topics (Expanded in Full Depth Below):**
> * **CO1:** Service Models · Deployment Models · Total Cost of Ownership (TCO) · Shared Responsibility
> * **CO2:** Auto-Scaling · Serverless Computing · Purchasing Models *(+ Kubernetes Reconciliation Loop & HPA/VPA/CA)*
> * **CO3:** CIDR · Subnetting Problems · Load Balancing · Network ACL (NACL) · DNS

---

# CO1 · Module M1: Cloud Foundations, TCO & Shared Responsibility (15 Marks)

## 1. 🔥 Cloud Service Models (IaaS, CaaS, PaaS, FaaS & SaaS)

**The Pizza Analogy:** **On-Premises** = Cook pizza from scratch · **IaaS** = Take-and-bake pizza (you provide oven & baking) · **CaaS** = Food-court container pods · **PaaS** = Pizza delivery (shop bakes; you set the table) · **FaaS (Serverless)** = Pay strictly per slice eaten (`$0` idle!) · **SaaS** = Dine at restaurant!

```mermaid
flowchart LR
    OnPrem["On-Premises<br/>(Max Control · Max Ops)"] --> IaaS["IaaS<br/>EC2 / Azure VM / GCE"]
    IaaS --> CaaS["CaaS<br/>EKS / AKS / GKE"]
    CaaS --> PaaS["PaaS<br/>Beanstalk / App Service / RDS"]
    PaaS --> FaaS["FaaS (Serverless)<br/>Lambda / Cloud Run Func"]
    FaaS --> SaaS["SaaS<br/>M365 / Workspace / CRM<br/>(Min Control · Min Ops)"]
```

| Dimension | **IaaS** | **CaaS** | **PaaS** | **FaaS** | **SaaS** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **What You Get** | Virtual servers, storage, VPC | Managed K8s control plane | Managed runtime, OS, DBs | Event-driven scale-to-zero code | Complete ready software |
| **Who Patches OS?** | **Customer** | Shared (CSP: control plane; Cust: image) | **Provider** | **Provider** | **Provider** |
| **Billing Unit** | Instance-hr, GB-mo, egress | Node/vCPU-hr or Fargate vCPU-sec | App instance / DB-hr | Per invocation + GB-second | Per seat/user/mo |
| **Examples** | EC2, Azure VM, GCE | EKS, AKS, GKE | Beanstalk, App Service, RDS | Lambda, Azure Func, Cloud Run Func | M365, Workspace, Salesforce |

* **Single-Tenant vs. Multi-Tenant SaaS:** Single-tenant = isolated dedicated instance (higher cost, custom upgrades); Multi-tenant = shared infra with logical isolation (lower cost, vendor-controlled upgrades).
* **NIST SP 800-145 Five Characteristics:** On-demand self-service · Broad network access · Resource pooling · Rapid elasticity · Measured service.

---

## 2. 🔥 Shared Responsibility Model (Security *of* vs. *in* the Cloud)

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

* **IaaS Operational Responsibility Matrix:** Guest OS patching, backups/restore tests & SG/NACL rules = **Customer/Platform Team** · App deploy = **App Team** · Physical hardware/PSU & hypervisor = **CSP**.
* **Official Case Study 1.1 (Indian Bank Loan App):** (1) **Publicly readable KYC S3 bucket** = **Customer's fault** (data access/bucket policy = Security *IN* the cloud!). (2) **Data-center Power Supply Unit (PSU) failure rebooting a VM** = **CSP's responsibility** (physical infrastructure = Security *OF* the cloud!). Unpatched EC2 OS & deleted SaaS data past retention are also **Customer** responsibility!

---

## 3. 🔥 Cloud Deployment Models ("Places to Stay" Analogy)

* **Public Cloud** (*Hotel* — AWS/Azure/GCP, zero CapEx, elastic) · **Private Cloud** (*Own House* — dedicated single-org hardware, max control/CapEx) · **Community Cloud** (*Gated Society* — shared by regulated peers, e.g., 4 hospitals + health authority) · **Hybrid Cloud** (*Own House + Hotel Rooms for Wedding* — keep sensitive financial/KYC records & keys on-prem inside India while bursting public festival EMI traffic to AWS!) · **Multi-Cloud** (*Multiple Hotel Chains* — 2+ public CSPs to avoid lock-in / pick best-of-breed) + **Sovereign Regions** (in-country legal residency).
* **Exam Traps:** An org can be **both Hybrid and Multi-Cloud**; **Cloud Bursting** is an *elasticity behavior inside Hybrid Cloud*, **NOT** a 6th deployment model!

---

## 4. 🔥 Total Cost of Ownership (TCO) & Breakeven Math

```mermaid
flowchart TD
    TCO["Total Cost of Ownership (TCO)"] --> Dir["Direct Costs: Hardware / EC2 & storage,<br/>licenses, power/cooling, cloud egress & NAT fees"]
    TCO --> Ind["Indirect Costs: Downtime revenue loss,<br/>IT staff patching/racking, migration & slow time-to-market"]
```

$$\text{Breakeven Hours} = \frac{\text{Upfront CapEx}}{\text{Cloud Hourly Rate} - \text{On-Prem Running Cost/hr}}, \qquad \text{ROI (\%)} = \frac{\text{Net Benefit}}{\text{Total Investment}} \times 100$$

* **Worked Breakeven (`$250k` server + `$0.60/hr` power vs. `$30.60/hr` cloud, `730 h/mo`):**
  * **24h/day:** Net premium `$30/hr` → `250,000 / 30 = 8,333.3 hrs` = **`11.42 months`**.
  * **12h/day (cloud stopped 12h):** `365 active h/mo` → **`22.83 months`** *(or `23.3 months` if on-prem burns `$14.40/day` 24/7 vs. cloud `$367.20/day`)*.
* **4-Year TCO Crossover:** On-prem `$1.2M/yr` vs. Cloud `$0.9M/yr + $0.6M` migration: Yr1 `$1.2M vs $1.5M`, Yr2 `$2.4M vs $2.4M` (breakeven), **Yr3 `$3.6M vs $3.3M` (Cloud wins from Year 3!)**.

---

## 5. Supporting CO1 Essentials (Burstable T3 / CPU Steal, Tracing, 7 Rs & Tri-Cloud)

* **Case Study 1.2 (Quiet Slow VM on Result Day & 7 Rs):** A university's exam portal on a burstable **`t3.medium`** takes 20 s to load while guest OS shows only **25% CPU**! **Two Causes:** (1) **Exhausted CPU Credits** throttling the burstable `t3` instance, AND (2) **High CPU Steal (`%st`)** from **noisy neighbors** on an oversubscribed physical host! *Fix:* Move to fixed-performance **`m7i.large`** + Auto Scaling (don't just blindly add vCPUs!). **7 Rs Mapping:** Exam Portal → **Rehost** · Self-managed MySQL → **Replatform** (to RDS) · 10-yr-old unused alumni forum → **Retire**!
* **Popek–Goldberg 3 VMM Properties:** Equivalence, Resource Control, Efficiency (`IBM CP-40 → x86 VT-x/AMD-V → Containers → Firecracker`).
* **Multi-Tier Request & Distributed Tracing:** `Browser → Route 53 → CloudFront (X-Cache) → ALB (X-Amzn-Trace-Id) → Private EC2 → Redis → Multi-AZ RDS`. Parallel critical path = $\sum\text{serial}+\max(\text{parallel})$ (`120+180+max(900,350)+250 = 1,450 ms`).
* **AWS 6 Well-Architected Pillars** *(Azure has 5)*: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability.
* **Tri-Cloud Parity:** `EC2/VM/GCE` · `ASG/VMSS/MIG` · `EKS/AKS/GKE` · `Fargate/ContainerApps/CloudRun` · `Lambda/AzureFunc/CloudRunFunc` · `Compute Optimizer/Azure Advisor/Cloud Recommender` · `VPC/VNet/Global VPC` · `NLB+ALB / AzureLB+AppGW / NetLB+AppLB` · `DirectConnect/ExpressRoute/Interconnect`.

---

# CO2 · Module M2: Auto-Scaling, Serverless, Kubernetes & Purchasing Models (15 Marks)

## 1. 🔥 Compute Sizing vs. Workload Placement & Auto-Scaling

* **Workload Placement vs. Compute Sizing (`CO 2 Module2-updated.pdf`):** Deciding to host a university exam app on AWS = **Workload Placement**; picking `4 vCPUs, 16 GB RAM` = **Compute Sizing**.
* **Machine Families:** `T-Series` (Burstable credits, light/occasional) · `M-Series` (`1:4` general) · `C-Series` (`1:2` compute) · `R-Series` (`1:8+` memory/Redis/DB) · `I-Series` (NVMe) · `P/G-Series` (GPU). Size baseline on **`p95` utilization** (not risky average or wasteful 100% peak!).
* **3-AZ `N+1` Sizing:** `2,400 peak RPS / 600 RPS per c7i.xlarge = 4` active → remaining 2 AZs hold all 4 → `per_AZ = 2` → **6 total instances** (`3 × 2`).
* **4 Auto-Scaling Policies (Stateless Tier Required!):**
  1. **Target Tracking** *(Default — availability-first: scales out if ANY policy triggers & rounds fractional VMs UP; scales in only if ALL agree; watch `INSUFFICIENT_DATA` stalling!)*
  2. **Step Scaling** (custom step jumps at alarm thresholds)
  3. **Scheduled Scaling** (pre-warms on known calendar clocks, e.g., 11:45 AM before 12:00 PM exam submission!)
  4. **Predictive Scaling** (ML on ≥ 1 day history for repeating daily/weekly waves)

```mermaid
flowchart LR
    Spike["2,000 Students Submit at 12:00 PM<br/>(Instant Spike!)"] --> React{"Reactive ASG?<br/>(Boot = 4 min)"}
    React -- "Warm-up > Ramp!" --> Fail["Timeouts!"]
    React -- "Fix: Pre-warm + Buffer" --> Win["Scheduled Scaling (11:45 AM)<br/>+ Amazon SQS Queue Buffer<br/>+ Provisioned Concurrency Lambda"]
```

* **Break-Fix 2 (*"It Will Not Scale"* — 5 Checks):** `Max` capacity / vCPU quota hit · warm-up > ramp · **subnet IP exhaustion** · cascading dependency health checks · stateful local sessions.

---

## 2. 🔥 Containers, Kubernetes Reconciliation Loop & Serverless Computing (FaaS)

* **Kubernetes Is a Reconciliation Loop, Not a Deployment Tool (`CO 2 Module2-updated.pdf`):**
  * You declare desired state (e.g., a `Deployment` with `replicas: 3`). If a Worker Node crashes, **`kubelet`** stops sending heartbeats → **`kube-controller-manager`** spots missing Pods vs. **`etcd`** desired state → creates replacement Pods → **`kube-scheduler`** places them on healthy nodes (**Self-Healing!**).
  * **3 Kubernetes Autoscalers:** **HPA** (scales number of Pods) · **VPA** (adjusts container CPU/RAM requests) · **Cluster Autoscaler** (adds/removes worker nodes).
* **Serverless Computing (`AWS Lambda` / `Azure Functions` / `Cloud Run Functions`):** Runs inside fast **Firecracker microVMs**, scales to zero (`$0` idle), bills per invocation + GB-second.
  * **5 Honest Limits:** **Cold starts** (big packages, heavy JVM runtimes, VPC ENI), **15-min timeout ceiling** (AWS Lambda), concurrency quotas, payload cap (6 MB sync), stateless.
  * **3 Cold-Start Mitigations:** **Provisioned Concurrency**, smaller packages, **initialize DB/SDK clients outside the handler**.
  * **Official Case Study 2.1 (2,000-Student Code Grader at 12:00 PM, 25 s/submission):** Pre-warm at 11:45 AM (**Scheduled Scaling**) + buffer submissions with **Amazon SQS** + run untrusted student code in **Sandbox Containers (`gVisor` / `Kata`)** + use **Lambda** (25 s ≪ 15-min limit) with **Provisioned Concurrency** at 11:55 AM!

---

## 3. 🔥 Cloud Purchasing Models & FinOps Discount Traps

| Model | Discount | Commitment | Interruption | Best Workload Match (Case Study 2.2: Food-Delivery K8s!) |
| :--- | :--- | :--- | :--- | :--- |
| **On-Demand** | `0%` (List) | None | None | **6 extra dinner-surge nodes (7 PM–11 PM)** & unpredictable spikes |
| **Reserved Instances (RIs)** | Up to `~72%` | 1–3 yr **resource units** (Regional ISF) | None | **10 steady 24/7 baseline nodes** / steady RDS |
| **Savings Plans / GCP CUDs** | Up to `~66–72%` | 1–3 yr **monetary `$/hr`** | None | **10 steady 24/7 baseline nodes** evolving across instance families |
| **Spot / Preemptible** | Up to **`90%` off** | None | **High** (~2-min reclaim) | **Overnight checkpointed batch jobs** (never buy RIs for 4 hr/day batch → 20 hrs **Reservation Vacancy**!) |
| **Dedicated Hosts** | Premium | Physical host | None | Strict compliance or **BYOL** per-core/socket licenses |

* **🔥 FinOps Compute SP Account-Affinity Trap:** Compute SP covers its **purchasing account first**—don't let ~17%-discount Lambda consume commitment meant for ~75%-discount EC2 in another org account! **Amortized Cost** spreads upfront payments evenly per hour.

---

# CO3 · Module M3: CIDR, Subnetting, Load Balancing, NACL & DNS (15 Marks)

## 1. 🔥 CIDR Notation & Verified Tri-Cloud IP Reservations

* **RFC 1918 Private Ranges:** `10.0.0.0/8` · `172.16.0.0/12` · `192.168.0.0/16`.
* **Formulas:** $H = 32 - P$, Total $= 2^H$, Trad. $= 2^H - 2$, **AWS / Azure $= 2^H - 5$** (`.0` net, `.1` router, `.2` DNS, `.3` future, broadcast), **GCP $= 2^H - 4$** (first 2 + last 2). Mask last octet $= 256 - \text{Total}$.

| Prefix | Mask | $H$ | Total | Trad. | **AWS ($2^H-5$ · Min `/28`)** | **Azure ($2^H-5$ · Min `/29`)** | **GCP ($2^H-4$ · Min `/29`)** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`/24`** | `.0` | 8 | 256 | 254 | **251** | **251** | **252** |
| **`/25`** | `.128` | 7 | 128 | 126 | **123** | **123** | **124** |
| **`/26`** | `.192` | 6 | 64 | 62 | **59** | **59** | **60** |
| **`/27`** | `.224` | 5 | 32 | 30 | **27** | **27** | **28** |
| **`/28`** | `.240` | 4 | 16 | 14 | **11** *(AWS min!)* | **11** | **12** |
| **`/29`** | `.248` | 3 | 8 | 6 | **Rejected by AWS!** | **3** *(Azure min)* | **4** *(GCP min)* |
| **`/30`** | `.252` | 2 | 4 | 2 | **Rejected** | **Rejected** | **Rejected** |

---

## 2. 🔥 Worked Subnetting Problems (No Calculator Needed!)

1. **Overlap Detection (`10.0.0.0/16`):** `S1 = 10.0.1.0/25` (`.0–.127`, 123 AWS), `S2 = 10.0.1.128/25` (`.128–.255`, 123), `S3 = 10.0.2.0/26` (`.0–.63`, 59), `S4 = 10.0.2.32/27` (`.32–.63`, 27) → **S3 & S4 OVERLAP on `.32–.63`!** Fix: move **`S4` to `10.0.2.64/27`** (`.64–.95`, bc `.95`).
2. **3-AZ VPC (`10.42.0.0/16`) & `/28` Trap:** Use non-overlapping `10.42.0.0/16` (avoid corporate `10.0.0.0/16`). Public `/24` + Private App `/24` (sized for **rolling deploys** running old + new tasks simultaneously!) + Private DB `/27` (`27` usable). Putting `12` tasks in `/28` (`11` AWS usable) fails with **IP Address Scope Exhaustion** while CPU sits idle!
3. **AWS VLSM (`192.168.10.0/24` for 50 / 25 / 10 AWS hosts):** Sort largest→smallest: `50 → .0/26` (`59` usable), `25 → .64/27` (`27` usable), `10 → .96/28` (`11` usable); `.112–.255` free.

---

## 3. 🔥 Network ACLs (NACL) vs. Security Groups & The Return-Rule Trap

```mermaid
flowchart LR
    User["Browser<br/>198.51.100.25 : 51514"] -->|"Req → Port 443<br/>In Rule 100: ALLOW 443"| Web["Web Server : 443"]
    Web -->|"Reply → Port 51514!<br/>Out MUST allow TCP 1024–65535!"| Trap{"Stateless NACL"}
    Trap -- "Only Out 443" --> Drop["DROPPED! Checkout Timeout!"]
    Trap -- "Out 1024–65535" --> OK["Delivered!"]
```

* **NACL Mechanics (AWS Docs):** **Stateless** subnet filter · **Allow + Explicit Deny** · rules **`1–32766`** evaluated **ascending, first-match-wins** (`* DENY` at bottom; default=Allow all, custom=Deny all) · CIDRs only · does **NOT** filter intra-subnet traffic · **cannot block AWS DNS (`.2`), DHCP, IMDS, or VPC router!**
* **Security Group:** **Stateful** · ENI-level · **Allow-only** · evaluates **all rules** · accepts CIDRs or **other SG IDs**.
* **🔥 Tri-Cloud Trap:** **Azure NSG** and **GCP VPC Firewall** are **STATEFUL**—NOT stateless clones of AWS NACLs!

---

## 4. 🔥 Load Balancing (ALB, NLB, GWLB, CLB) & DNS (Route 53)

* **4 AWS Load Balancers:** **ALB** (**L7**: HTTP/HTTPS host/path/header routing, TLS, WAF) · **NLB** (**L4**: TCP/UDP, static IP, millions RPS, preserves client IP) · **GWLB** (**L3 GENEVE**: inline 3rd-party firewalls/IDS) · **CLB** (legacy). Target Group health checks (TCP or HTTP `/health`) auto-drain unhealthy Multi-AZ targets.
* **DNS (Route 53):** Public vs. Private Hosted Zones · **`Alias`** works at zone apex (`app.com`, where `CNAME` is forbidden!), auto-tracks ALB/CloudFront/S3 IPs, and is free!
* **6 Routing Policies:** **Simple** (static, no HC) · **Weighted** (% canary/A-B) · **Latency** (lowest RTT Region) · **Failover** (Active-Passive Primary/Secondary + HC) · **Geolocation** (country compliance) · **Multivalue** (up to 8 healthy IPs).
* **Worst-Case DNS Failover Lower Bound:** $\ge (\text{Health Check Interval} \times \text{Unhealthy Threshold}) + \text{DNS TTL}$ (`30s × 3 + 300s = 390 s` min!). Active sessions don't migrate & rogue resolvers ignore short TTLs → measure from a **client**, or put a **proxied L7 Edge LB (Cloudflare / Global Accelerator)** in front!
* **VPC Endpoints & 4-Command Diagnostics (`resolve → route → reach → respond`):** Free **S3/DynamoDB Gateway Endpoints** eliminate NAT per-GB fees. **`Connection refused`** = reached host, port closed; **`Timeout`** = silently dropped by SG/NACL/route. `aws s3 ls`: **`AccessDenied`** = IAM/policy; **`timeout`** = network/endpoint.

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 (15M): Bank Loan App & University ERP — Models, TCO, Shared Responsibility & Quiet Slow VM
* **(a) [5M · BTL3]:** `$250k` server (`$0.60/hr`) vs. `$30.60/hr` cloud (`730 h/mo`) → 24/7 breakeven **`11.42 mo`**; 12h/day **`22.83–23.3 mo`**; 4-yr TCO crossover **Year 3**; direct vs. indirect costs.
* **(b) [6M · BTL4]:** Choose **Hybrid Cloud** (keys/KYC on dedicated India hardware + public AWS EMI burst) & **7 Rs** (Portal → Rehost, MySQL → Replatform to RDS, old forum → Retire). Diagnose slow `t3.medium` at 25% CPU = **exhausted CPU credits + `%st` noisy neighbor** → move to `m7i.large`.
* **(c) [4M · BTL5]:** Public KYC S3 bucket / unpatched EC2 = **Customer fault** (SSM Patch Manager, golden AMIs, least-privilege SGs, GuardDuty); DC PSU crash = **CSP fault**.

### Q2 · CO2 (15M): 2,000-Student 12:00 PM Code Grader, K8s Self-Healing & FinOps Pricing Mix
* **(a) [5M · BTL3]:** `2,400 RPS / 600 = 4` active → 3-AZ `N+1` = `per_AZ = 2` → **6 total instances**.
* **(b) [6M · BTL4]:** 12:00 PM code-submission surge (`25 s` each; 4-min EC2 boot) → **Scheduled Scaling (11:45 AM) + Amazon SQS queue + Sandbox Containers (`gVisor`/`Kata`) + Lambda with Provisioned Concurrency (11:55 AM)** + K8s reconciliation self-healing (`kubelet → kube-controller-manager vs etcd → kube-scheduler`) & HPA/VPA/Cluster Autoscaler.
* **(c) [4M · BTL5]:** Mixed pricing: 10 steady 24/7 K8s nodes → **SP/RI** (watch FinOps Compute SP Lambda ~17% vs. EC2 ~75% account trap!), 6 dinner-surge nodes (7–11 PM) → **On-Demand**, overnight checkpointed batch → **Spot (90% off)**!

### Q3 · CO3 (15M): Multi-AZ VPC Subnetting, NACL Checkout Trap, ALB & Route 53 Failover
* **(a) [5M · BTL3]:** Fix `S3=10.40.2.0/26` vs. `S4=10.40.2.32/27` overlap → `S4=10.40.2.64/27`; explain AWS 5 reserved IPs + `/28` minimum (AWS rejects `/29` & `/30`, vs. Azure `/29`=3 & GCP 4 reserved `/29`=4).
* **(b) [6M · BTL4]:** Fix stateless NACL checkout timeout with `Outbound Rule 100: ALLOW TCP 1024–65535` (note Azure NSG/GCP Firewall are stateful & AWS NACL cannot block `.2` DNS/IMDS); deploy **L7 ALB** (`/health` + WAF) + free **S3 Gateway Endpoint** ($0 NAT fee).
* **(c) [4M · BTL5]:** Route 53 failover lower bound `(30s × 3) + 300s = 390 s` → cut TTL to `60s` (`150s`) or front with **proxied L7 Edge LB**; verify from client (`dig`).
