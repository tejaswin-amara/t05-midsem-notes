# Cloud Infrastructure and Services — Complete Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Built for Total Clarity & 45/45 Exam Mastery:** Every single topic from the official KL University Course Handout (**Lecture Sessions 1–12 & Break-Fix Labs 1–2**), **`CO1-CDIS_Complete Module-1.pdf`**, **`CO 2 CDIS Module2-updated.pdf`**, **`CO 3 PPT -updated.pdf`**, **`CDIS -Quick Revision purpose.pdf`** (all official Case Studies 1.1–3.2 & Exam Answer Templates), AWS official docs (VPC, NACL, Route 53, EC2 Auto Scaling, Lambda), and Cloudflare Docs (CNAME Flattening & Proxied L7 LB) is explained from scratch with analogies, native GitHub **Mermaid & ASCII visuals**, verified Tri-Cloud tables, and **3 × 15-mark scenario playbooks** for **Fri, Dec 18, 2026**.
>
> **🔥 Faculty High-Priority Topics (Expanded in Full Depth Below):**
> * **CO1:** Service Models · Deployment Models · Total Cost of Ownership (TCO) · Shared Responsibility
> * **CO2:** Auto-Scaling · Serverless Computing · Purchasing Models *(+ K8s Reconciliation Loop & HPA/VPA/CA)*
> * **CO3:** CIDR · Subnetting Problems *(Problems 1 & 2 + Case Study 3.1)* · Load Balancing · Network ACL (NACL) · DNS

---

# CO1 · Module M1: Cloud Foundations, TCO & Shared Responsibility (15 Marks)

## 1. 🔥 Cloud Service Models (IaaS, CaaS, PaaS, FaaS & SaaS)

**The Pizza Analogy:** **On-Premises** = Cook from scratch · **IaaS** = Take-and-bake (you own oven & baking) · **CaaS** = Food-court container pods · **PaaS** = Pizza delivery (shop bakes; you set the table) · **FaaS (Serverless)** = Pay strictly per slice (`$0` idle!) · **SaaS** = Dine at restaurant!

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

* **Public Cloud** (*Hotel* — AWS/Azure/GCP, zero CapEx, elastic) · **Private Cloud** (*Own House* — dedicated single-org hardware, max control/CapEx) · **Community Cloud** (*Gated Society* — shared by regulated peers, e.g., 4 hospitals + health authority) · **Hybrid Cloud** (*Own House + Hotel Rooms for Wedding* — keep sensitive financial/KYC records & keys on-prem inside India while bursting public festival EMI traffic to AWS!) · **Multi-Cloud** (*Multiple Hotel Chains* — 2+ public CSPs to avoid lock-in / pick best-of-breed) + **Sovereign Regions**.
* **Exam Traps:** An org can be **both Hybrid and Multi-Cloud**; **Cloud Bursting** is an *elasticity behavior inside Hybrid Cloud*, **NOT** a 6th deployment model!

---

## 4. 🔥 Total Cost of Ownership (TCO) & Breakeven Math

```mermaid
flowchart TD
    TCO["Total Cost of Ownership (TCO)"] --> Dir["Direct Costs: Hardware / EC2 & storage,<br/>licenses, power/cooling, cloud egress & NAT fees"]
    TCO --> Ind["Indirect Costs: Downtime revenue loss,<br/>IT staff patching/racking, migration & slow time-to-market"]
```

$$\text{Breakeven Hours} = \frac{\text{Upfront CapEx}}{\text{Cloud Hourly Rate} - \text{On-Prem Running Cost/hr}}, \qquad \text{ROI (\%)} = \frac{\text{Net Benefit}}{\text{Total Investment}} \times 100$$

* **Worked Breakeven (`$250k` server + `$0.60/hr` power vs. `$30.60/hr` cloud, `730 h/mo`):** 24h/day net premium `$30/hr` → `8,333.3 hrs = 11.42 months`; 12h/day (cloud stopped 12h) → **`22.83–23.3 months`**.
* **4-Year TCO Crossover:** On-prem `$1.2M/yr` vs. Cloud `$0.9M/yr + $0.6M` migration → Yr2 breakeven (`$2.4M`), **Yr3 Cloud wins (`$3.3M < $3.6M`)**!

## 5. Supporting CO1 Essentials

* **Case Study 1.2 (Quiet Slow `t3.medium` at 25% CPU & 7 Rs):** Caused by **(1) Exhausted CPU Credits** on burstable `t3` AND **(2) High CPU Steal (`%st`)** from noisy neighbors → move to **`m7i.large` + Auto Scaling**! **7 Rs:** Portal → **Rehost**, MySQL → **Replatform** (RDS), 10-yr-old forum → **Retire**!
* **Popek–Goldberg (3 VMM Properties):** Equivalence, Resource Control, Efficiency (`CP-40 → VT-x/AMD-V → Containers → Firecracker`).
* **Tracing Critical Path:** `120 + 180 + max(900, 350) + 250 = 1,450 ms`. **AWS 6 Well-Architected Pillars** *(Azure has 5)*.
* **Tri-Cloud Parity:** `EC2/VM/GCE` · `ASG/VMSS/MIG` · `EKS/AKS/GKE` · `Fargate/ContainerApps/CloudRun` · `Lambda/AzureFunc/CloudRunFunc` · `Compute Optimizer/Azure Advisor/Cloud Recommender` · `VPC/VNet/Global VPC` · `NLB+ALB / AzureLB+AppGW / NetLB+AppLB` · `DirectConnect/ExpressRoute/Interconnect`.

---

# CO2 · Module M2: Auto-Scaling, Serverless, Kubernetes & Purchasing Models (15 Marks)

## 1. 🔥 Compute Sizing vs. Workload Placement & Auto-Scaling

* **Workload Placement** (*where* it runs: Region/Multi-AZ/Hybrid) vs. **Compute Sizing** (*how much*: vCPU/RAM). Families: `T` (Burstable), `M` (`1:4`), `C` (`1:2`), `R` (`1:8+`), `I` (NVMe), `P/G` (GPU). Size baseline on **`p95` utilization**. **3-AZ `N+1`:** `2,400 / 600 = 4` active → `per_AZ = 2` → **6 total instances**.
* **4 Auto-Scaling Policies (Stateless Tier Required!):**
  1. **Target Tracking** *(Default — availability-first: scales out if ANY policy triggers & rounds fractional VMs UP; scales in only if ALL agree; `INSUFFICIENT_DATA` stalls!)*
  2. **Step Scaling** (alarm thresholds) · 3. **Scheduled Scaling** (known clock spikes: 11:45 AM before 12:00 PM submission!) · 4. **Predictive Scaling** (ML on ≥ 1 day history).
* **Golden Discriminator:** When **warm-up > workload ramp**, **NO reactive policy wins** → use **Scheduled/Predictive scaling + SQS buffer + Warm Pool / pre-baked AMI**! Break-Fix 2 checks: `Max`/vCPU quota, warm-up, **subnet IP exhaustion**, deep dependency health-check cascade, stateful local sessions.

## 2. 🔥 Kubernetes Reconciliation Loop & Serverless Computing (FaaS)

* **K8s Self-Healing (`Case Study 2.2`):** Node crashes → `kubelet` heartbeat stops → `kube-controller-manager` detects mismatch vs. `etcd` → creates replacement Pods → `kube-scheduler` places them on healthy nodes! Autoscalers: **HPA** (Pods) · **VPA** (requests) · **Cluster Autoscaler** (Nodes).
* **Serverless (`Lambda` / `Azure Functions` / `Cloud Run Functions`):** Firecracker microVM, scales to zero (`$0` idle), bills per invocation + GB-s. **5 Honest Limits:** **Cold starts** (big packages, JVM, VPC ENI), **15-min timeout**, concurrency caps, payload cap (6 MB sync), stateless. **3 Cold-Start Fixes:** **Provisioned Concurrency**, smaller packages, **init DB/SDK outside handler**.
* **Case Study 2.1 (2,000-Student 12:00 PM Code Grader, 25 s):** Scheduled Scaling (11:45 AM) + **SQS queue** + **Sandbox Containers (`gVisor`/`Kata`)** + **Provisioned Concurrency Lambda** (11:55 AM).

## 3. 🔥 Cloud Purchasing Models & FinOps Traps (`Case Study 2.2` Mixed Fleet)

| Model | Discount | Commitment | Interruption | Best Workload Match |
| :--- | :--- | :--- | :--- | :--- |
| **On-Demand** | `0%` | None | None | **6 dinner-surge K8s nodes (7–11 PM)** & unpredictable spikes |
| **Reserved Instances (RIs)** | Up to `~72%` | 1–3 yr **resource units** (Regional ISF) | None | **10 steady 24/7 K8s nodes** / steady RDS |
| **Savings Plans / GCP CUDs** | Up to `~66–72%` | 1–3 yr **monetary `$/hr`** | None | **10 steady 24/7 baseline nodes** flexing across families |
| **Spot / Preemptible** | Up to **`90%` off** | None | **High** (~2-min reclaim) | **Overnight checkpointed batch** (avoids **Reservation Vacancy**!) |
| **Dedicated Hosts** | Premium | Physical server | None | Compliance or **BYOL** per-core/socket licenses |
| **Subscription** | Fixed fee | Monthly/annual | None | SaaS applications (`M365`, `Salesforce`) |

* **🔥 FinOps Compute SP Account-Affinity Trap:** Compute SP applies to its **purchasing account first**—don't waste commitment on ~17% Lambda instead of ~75% EC2 in another member account! **Amortized Cost** spreads upfront payments evenly per hour.

---

# CO3 · Module M3: CIDR, Subnetting, Load Balancing, NACL & DNS (15 Marks)

## 1. 🔥 CIDR Notation & Verified Tri-Cloud IP Reservations

* **Formulas:** $H = 32 - P$, Total $= 2^H$, Trad. $= 2^H - 2$, **AWS / Azure $= 2^H - 5$** (`.0` net, `.1` router, `.2` DNS, `.3` future, broadcast), **GCP $= 2^H - 4$** (first 2 + last 2). Mask last octet $= 256 - \text{Total}$.

| Prefix | Mask | $H$ | Total | Trad. | **AWS ($2^H-5$ · Min `/28`)** | **Azure ($2^H-5$ · Min `/29`)** | **GCP ($2^H-4$ · Min `/29`)** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`/23`** | `255.255.254.0` | 9 | 512 | 510 | **507** | **507** | **508** |
| **`/24`** | `255.255.255.0` | 8 | 256 | 254 | **251** | **251** | **252** |
| **`/25`** | `255.255.255.128` | 7 | 128 | 126 | **123** | **123** | **124** |
| **`/26`** | `255.255.255.192` | 6 | 64 | 62 | **59** | **59** | **60** |
| **`/27`** | `255.255.255.224` | 5 | 32 | 30 | **27** | **27** | **28** |
| **`/28`** | `255.255.255.240` | 4 | 16 | 14 | **11** *(AWS min!)* | **11** | **12** |
| **`/29`** | `255.255.255.248` | 3 | 8 | 6 | **Rejected by AWS!** | **3** *(Azure min)* | **4** *(GCP min)* |
| **`/30`** | `255.255.255.252` | 2 | 4 | 2 | **Rejected** | **Rejected** | **Rejected** |

---

## 2. 🔥 Four Official Worked Subnetting Problems (6-Step Template!)

> **Official 6-Step CIDR Template:** (1) Host Bits `32 - P` → (2) Block Size `2^H` → (3) Subnet Mask → (4) Network, Usable Range & Broadcast → (5) Traditional (`-2`) vs. AWS (`-5`) Counts → (6) Overlap Check!

1. **Official Problem-1 (`10.0.0.0/16`):** `S1=10.0.1.0/25` (`.0–.127`, 123 AWS), `S2=10.0.1.128/25` (`.128–.255`, 123), `S3=10.0.2.0/26` (`.0–.63`, 59), `S4=10.0.2.32/27` (`.32–.63`, 27) → **S3 & S4 OVERLAP!** Fix: **`S4 = 10.0.2.64/27`** (`.64–.95`, bc `.95`).
2. **Official Problem-2 (`172.16.0.0/16` — `CO 3 PPT -updated.pdf`!):**
   * `S1 = 172.16.20.0/24`: `256` total (`254` trad / `251` AWS), range `172.16.20.0 – 172.16.20.255`.
   * `S2 = 172.16.20.128/25`: `128` total (`126` trad / `123` AWS), range `172.16.20.128 – 172.16.20.255` → **OVERLAPS inside `S1`!**
   * `S3 = 172.16.21.0/24`: `256` total (`254` trad / `251` AWS), range `172.16.21.0 – 172.16.21.255`.
   * `S4 = 172.16.22.0/23`: `512` total (`510` trad / **`507` AWS**), mask `255.255.254.0`, range `172.16.22.0 – 172.16.23.255` (first trad `.22.1`, last `.23.254`, bc `.23.255`).
   * **Fix:** Relocate **`S2` to `172.16.24.0/25`** (`.24.0 – .24.127`, bc `.24.127`)!
3. **Official Case Study 3.1 (`10.50.0.0/16`):** `A=10.50.1.0/25` (`.0–.127`), `B=10.50.1.128/26` (`.128–.191`, 59 AWS), `C=10.50.1.160/27` (`.160–.191` **OVERLAPS B!**) → Fix: **`C = 10.50.1.192/27`** (`.192–.223`, 27 AWS)!
4. **3-AZ VPC (`10.42.0.0/16`) & `/28` IP Exhaustion:** Avoid overlapping `10.0.0.0/16`; size App subnets `/24` for **rolling deployments**; `/28` (`11` AWS usable) with `12` tasks triggers **IP Address Scope Exhaustion** while CPU is idle!

---

## 3. 🔥 Network ACLs (NACL), Load Balancing, DNS & Case Study 3.2

```mermaid
flowchart LR
    User["Browser<br/>198.51.100.25 : 51514"] -->|"Req → Port 443<br/>In Rule 100: ALLOW 443"| Web["Web Server : 443"]
    Web -->|"Reply → Port 51514!<br/>Out MUST allow TCP 1024–65535!"| Trap{"Stateless NACL"}
    Trap -- "Only Out 443" --> Drop["DROPPED! Checkout Timeout!"]
    Trap -- "Out 1024–65535" --> OK["Delivered!"]
```

* **NACL vs. Security Group:** **NACL** = **Stateless** (**Return-Rule Trap:** Outbound TCP `1024–65535`!), Subnet-level, **Allow + Explicit Deny**, rules **`1–32766`** ascending first-match (`* DENY`), CIDRs only, **cannot block AWS DNS (`.2`), DHCP, IMDS, or VPC router**! **SG** = **Stateful**, ENI-level, **Allow-only**, evaluates all rules, accepts **SG IDs**. **🔥 Tri-Cloud Trap:** **Azure NSG & GCP VPC Firewall are STATEFUL!**
* **Load Balancing:** **ALB** (L7: HTTP/HTTPS path/host/header + TLS + WAF) · **NLB** (L4: TCP/UDP, static IP, preserves client IP) · **GWLB** (L3 GENEVE inline firewalls/IDS) · **CLB** (legacy). Target Group health checks auto-drain unhealthy Multi-AZ targets.
* **DNS (Route 53 & Cloudflare):** Public vs. Private Hosted Zones · **Route 53 `Alias`** (and **Cloudflare RFC 1912 CNAME Flattening**) work at the **zone apex (`@` / `app.com`)** where standard `CNAME` is forbidden! **6 Policies:** Simple · Weighted (canary) · Latency · Failover (Active-Passive + HC) · Geolocation · Multivalue.
  * **Worst-Case Failover Lower Bound:** $\ge (\text{Health Check Interval} \times \text{Unhealthy Threshold}) + \text{DNS TTL}$ (`30s×3 + 300s = 390 s` min!). Proxied L7 Edge LB (Cloudflare / Global Accelerator) beats DNS cache lag!
* **Official Case Study 3.2 (Break-Fix Networking & High NAT Bills):**
  1. Checkout HTTPS times out with Inbound+Outbound 443 NACL → add **Outbound NACL Allow TCP `1024–65535`**.
  2. High NAT bills from private EC2 reading 50 GB from S3 + sending CloudWatch logs → attach free **S3 Gateway VPC Endpoint** (route table) + **CloudWatch Interface VPC Endpoint (PrivateLink)**!
  3. App-to-DB port 3306 returns **`Connection Refused`** → DNS, routing, SG & NACL **worked**; the DB service is stopped or blocked by the OS local firewall! *(Contrast with `Timeout` = silent firewall/route drop, and `aws s3 ls AccessDenied` = IAM/policy!)*

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 (15M): Bank Loan App & University ERP — Models, TCO, Shared Responsibility & Quiet Slow VM
* **(a) [5M · BTL3]:** `$250k` server (`$0.60/hr`) vs. `$30.60/hr` cloud (`730 h/mo`) → 24/7 **`11.42 mo`**; 12h/day **`22.83–23.3 mo`**; 4-yr crossover **Year 3**; direct vs. indirect costs.
* **(b) [6M · BTL4]:** **Hybrid Cloud** (KYC/keys on India hardware + public AWS festival burst) & **7 Rs** (Portal→Rehost, MySQL→Replatform RDS, old forum→Retire). Slow `t3.medium` @ 25% CPU = **exhausted CPU credits + `%st` noisy neighbor** → `m7i.large`.
* **(c) [4M · BTL5]:** Public KYC S3 bucket / unpatched EC2 = **Customer** (SSM Patch Manager, golden AMIs, SGs, GuardDuty); DC PSU crash = **CSP**.

### Q2 · CO2 (15M): 2,000-Student 12:00 PM Code Grader, K8s Self-Healing & FinOps Pricing Mix
* **(a) [5M · BTL3]:** `2,400 / 600 = 4` active → 3-AZ `N+1` = `per_AZ = 2` → **6 total instances**.
* **(b) [6M · BTL4]:** 12:00 PM surge (`25 s` each; 4-min EC2 boot) → **Scheduled Scaling (11:45 AM) + SQS + Sandbox Containers (`gVisor`/`Kata`) + Provisioned Concurrency Lambda (11:55 AM)** + K8s self-healing (`kubelet → kube-controller-manager vs. etcd → kube-scheduler`) & HPA/VPA/CA.
* **(c) [4M · BTL5]:** Mixed pricing: 10 steady nodes → **SP/RI** (watch FinOps Compute SP Lambda ~17% vs. EC2 ~75% trap!), 6 dinner-surge nodes → **On-Demand**, overnight batch → **Spot (90% off)**!

### Q3 · CO3 (15M): Multi-AZ VPC Subnetting, NACL Checkout Trap, Endpoints & Route 53 Failover
* **(a) [5M · BTL3]:** 6-step CIDR solution on `172.16.0.0/16` (`S2=172.16.20.128/25` overlaps `S1=172.16.20.0/24`; `S4=172.16.22.0/23` = `507` AWS usable → move `S2` to `172.16.24.0/25`) + AWS min `/28` vs. Azure/GCP `/29`.
* **(b) [6M · BTL4]:** Fix NACL checkout timeout (`Outbound TCP 1024–65535`), cut NAT bills with free **S3 Gateway Endpoint** + **CloudWatch Interface Endpoint**, diagnose port 3306 **`Connection Refused`** (stopped DB / local OS firewall) vs. `Timeout`.
* **(c) [4M · BTL5]:** Route 53 failover lower bound `(30s×3) + 300s = 390 s` → lower TTL to `60s` (`150s`) or front with **proxied L7 Edge LB** (plus Alias / Cloudflare CNAME Flattening at apex); verify with `dig` / `curl -Iv`.
