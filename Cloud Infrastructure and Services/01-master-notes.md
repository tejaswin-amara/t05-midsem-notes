# Cloud Infrastructure and Services (CO1 to CO3)

* **Exam schedule:** Friday, Dec 18, 2026, 10:00 to 11:30 AM IST.
* **Format:** 45 marks in 90 minutes, split into three 15-mark scenario questions (`Q1 = CO1`, `Q2 = CO2`, `Q3 = CO3`).
* **Scope:** Lecture Sessions 1 to 12, Break-Fix Labs 1 and 2, Module 1 to 3 decks, and Quick Revision Case Studies 1.1 to 3.2.
* **Faculty-flagged high-priority topics:** CO1 (`Service models`, `Deployment models`, `TCO`, `Shared responsibility`), CO2 (`Auto-scaling`, `Serverless computing`, `Purchasing models`), CO3 (`CIDR`, `Subnetting problems`, `Load balancing`, `NACL`, `DNS`).

## Syllabus and priority coverage map

| CO | Faculty high-priority sections | Supporting handout topics |
| :---: | :--- | :--- |
| CO1 (L1 to L4) | 1. Cloud service models · 2. Shared responsibility · 3. Deployment models · 4. Total cost of ownership (TCO) | NIST 5 traits, Popek-Goldberg virtualization, CPU steal (`%st`) + Case Study 1.2 (`t3.medium`), global infra, multi-tier HTTP trace + distributed critical path, AWS 6 pillars, migration 7 Rs, Tri-Cloud parity |
| CO2 (L5 to L8) | 1. Auto-scaling · 2. Serverless computing · 3. Purchasing models | Workload placement vs. compute sizing, machine families, `p95` capacity planning, 3-AZ `N+1` sizing, Kubernetes reconciliation loop + HPA/VPA/CA, Case Studies 2.1 & 2.2 |
| CO3 (L9 to L12) | 1. CIDR + Tri-Cloud reservations · 2. Four worked subnetting problems · 3. Network ACLs (NACL + 20/40 rule quota) · 4. Load balancing · 5. DNS + failover math | Public vs. private subnets (IGW & NAT GW), Gateway vs. Interface VPC Endpoints (Case Study 3.2), stateful Azure NSG & GCP Firewall caveat, `resolve -> route -> reach -> respond` diagnostics |

# CO1: Module M1 - Cloud foundations, TCO, and shared responsibility (15 marks)

## 1. Cloud service models (IaaS, CaaS, PaaS, FaaS, SaaS) [High Priority]

* **Pizza analogy (control vs. operational work):**
  * **On-premises:** Cook from scratch (buy oven, gas, ingredients, wash up).
  * **IaaS:** Take-and-bake pizza (cloud rents servers/storage/VPC; you patch OS, set firewalls, run app).
  * **CaaS:** Food-court container pods (CSP runs K8s control plane; you manage container images and cluster RBAC).
  * **PaaS:** Delivery (CSP patches OS and DB engine; you deploy code and manage data).
  * **FaaS (serverless):** Pay strictly per slice eaten (event-triggered, scales to zero = `$0` idle).
  * **SaaS:** Dine at a restaurant (finished browser/API software; you manage user roles and data governance).

```mermaid
flowchart LR
    OnPrem["On-Premises<br/>(Max Control, Max Ops)"] --> IaaS["IaaS<br/>EC2 / Azure VM / GCE"]
    IaaS --> CaaS["CaaS<br/>EKS / AKS / GKE"]
    CaaS --> PaaS["PaaS<br/>Beanstalk / App Service / RDS"]
    PaaS --> FaaS["FaaS (Serverless)<br/>Lambda / Cloud Run Func"]
    FaaS --> SaaS["SaaS<br/>M365 / Workspace / CRM<br/>(Min Control, Min Ops)"]
```

| Dimension | IaaS | CaaS | PaaS | FaaS | SaaS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| What you get | Virtual servers, storage, VPC | Managed K8s control plane | Managed runtime, OS, DBs | Event-driven scale-to-zero code | Complete browser/API software |
| Who patches OS | Customer | Shared (CSP: control plane; Cust: image) | Provider | Provider | Provider |
| Billing unit | Instance-hr, GB-mo, egress | Node/vCPU-hr or Fargate vCPU-sec | App instance or DB-hr | Per invocation + GB-second | Per user seat/month |
| Examples | EC2, Azure VM, GCE | EKS, AKS, GKE | Beanstalk, App Service, RDS | Lambda, Azure Func, Cloud Run Func | M365, Workspace, Salesforce |

* **Single-tenant vs. multi-tenant SaaS:** Single-tenant = isolated dedicated instance (higher isolation/cost, custom upgrades); multi-tenant = shared infra with logical isolation (lower cost, vendor-scheduled upgrades).
* **NIST SP 800-145 five traits:** On-demand self-service, broad network access, resource pooling, rapid elasticity, measured service.

## 2. Shared responsibility model (security of vs. in the cloud) [High Priority]

* **Core rule:** Responsibility shifts right from IaaS -> PaaS -> SaaS, while **customer data, IAM, and endpoints always belong to the customer**.

```text
Layer                   | On-Prem  |   IaaS   |   CaaS   |   PaaS   |   SaaS
------------------------+----------+----------+----------+----------+----------
Customer Data & Access  | CUSTOMER | CUSTOMER | CUSTOMER | CUSTOMER | CUSTOMER
Application Code        | CUSTOMER | CUSTOMER | CUSTOMER | CUSTOMER | Provider
Container Image/Runtime | CUSTOMER | CUSTOMER | CUSTOMER | Provider | Provider
Guest OS & Patching     | CUSTOMER | CUSTOMER | Shared   | Provider | Provider
Network Firewall / SGs  | CUSTOMER | CUSTOMER | Shared   | Shared   | Provider
Hypervisor & Virtualiz. | CUSTOMER | Provider | Provider | Provider | Provider
Physical DC & Hardware  | CUSTOMER | Provider | Provider | Provider | Provider
```

* **Security OF the cloud (CSP):** Physical data centers, power/PSUs, cooling, server hardware, network fabric, hypervisor, managed foundations.
* **Security IN the cloud (Customer):** Data classification/encryption, IAM/MFA, S3 bucket policies, SGs/NACLs, guest OS patching on IaaS, app code, endpoints.
* **IaaS RACI (Table 1.46):** Guest OS patching, backup/restore tests, SG/NACL rules -> Cloud Platform Team (backups accountable to App Team); app deployment -> App Team; physical hardware/PSU & hypervisor -> CSP.
* **Case Study 1.1 & Break-Fix 1:** Public KYC S3 bucket, unpatched EC2 OS breach (fix: SSM Patch Manager, golden AMIs, least-privilege SGs, Inspector + GuardDuty), and deleted SaaS files past retention = **Customer**. Data-center PSU failure rebooting a VM = **CSP**.

## 3. Cloud deployment models ("places to stay") [High Priority]

| Model and analogy | Ownership and access | Strengths | Trade-offs | Exam scenario |
| :--- | :--- | :--- | :--- | :--- |
| Public Cloud (Hotel) | CSP-owned, multi-tenant | Zero CapEx, elasticity, global reach | Less hardware control, OpEx | Startup e-commerce with flash sales |
| Private Cloud (Own house) | Single org exclusively | Max isolation and compliance | High CapEx, hardware refresh | Defense agency or bank core ledger |
| Community Cloud (Gated society) | Shared by regulated peers | Splits costs under common rules | Shared governance friction | 4 hospitals + state health ministry |
| Hybrid Cloud (House + hotel rooms) | Private core + Public via VPN/Direct Connect | Keeps sensitive records on-prem while bursting web tiers | Non-overlapping CIDRs, dual ops | Bank KYC on-prem + AWS festival burst |
| Multi-Cloud (Hotel chains) | 2+ public CSPs | Cuts lock-in, best-of-breed | Egress fees, dual skillsets | AWS prod + GCP BigQuery analytics |

* **Traps:** **Sovereign regions** enforce in-country legal residency. An org can be both **Hybrid and Multi-Cloud**. **Cloud bursting** is an elasticity behavior inside Hybrid Cloud, not a sixth model.

## 4. Total cost of ownership (TCO) and breakeven math [High Priority]

```mermaid
flowchart TD
    TCO["Total Cost of Ownership (TCO)"] --> Dir["Direct Costs: Hardware/EC2/storage,<br/>licenses, power/cooling, cloud egress and NAT fees"]
    TCO --> Ind["Indirect Costs: Outage revenue loss,<br/>IT staff racking/patching, migration and slower delivery"]
```

$$\text{Breakeven Hours} = \frac{\text{Upfront CapEx}}{\text{Cloud Hourly Rate} - \text{On-Prem Running Cost/hr}}, \qquad \text{ROI (\%)} = \frac{\text{Net Benefit}}{\text{Total Investment}} \times 100$$

* **Economics rule:** Cloud wins for variable, spiky, or low-utilization workloads (exam portals) and upcoming hardware refreshes; on-premises wins for flat, 100%-utilized, already-owned 24/7 capacity.
* **CapEx breakeven (`$250k` server + `$0.60/hr` vs. `$30.60/hr` cloud, `730 h/mo`):** 24h/day net premium `$30/hr` -> `8,333.3 hrs = 11.42 months`; 12h/day -> `22.83 mo` (`365 active h/mo`) or `23.3 mo` (if on-prem pays `$14.40/day` 24/7 vs. cloud `$367.20/day`).
* **4-year crossover:** On-prem `$1.2M/yr` vs. Cloud `$0.9M/yr + $0.6M` migration -> Yr 2 breakeven (`$2.4M`), **Yr 3 Cloud wins (`$3.3M < $3.6M`)**.

## 5. Supporting CO1 topics

* **Popek-Goldberg & Case Study 1.2:** 3 VMM properties = Equivalence, Resource Control, Efficiency (`CP-40 -> VT-x/AMD-V -> Containers -> Firecracker`). Slow `t3.medium` at 25% guest CPU = **exhausted CPU credits + `%st` noisy neighbor** -> move to `m7i.large` + ASG. **7 Rs:** Portal -> Rehost, MySQL -> Replatform (RDS), 10-yr-old forum -> Retire.
* **Tracing, 6 pillars & Tri-Cloud:** Critical path `120 + 180 + max(900, 350) + 250 = 1,450 ms`. AWS 6 pillars (Azure has 5): OpEx, Security, Reliability, Performance, Cost, Sustainability. Tri-Cloud: `EC2/VM/GCE`, `ASG/VMSS/MIG`, `EKS/AKS/GKE`, `Fargate/Container Apps/Cloud Run`, `Lambda/Azure Func/Cloud Run Func`, `Compute Optimizer/Azure Advisor/Cloud Recommender`, `VPC/VNet/Global VPC`, `NLB+ALB/Azure LB+AppGW/NetLB+AppLB`, `Direct Connect/ExpressRoute/Interconnect`.

# CO2: Module M2 - Auto-scaling, serverless, Kubernetes, and purchasing models (15 marks)

## 1. Auto-scaling, sizing math, and Break-Fix 2 [High Priority]

* **Placement vs. sizing:** Placement = *where* (Region/Multi-AZ/Hybrid); Sizing = *how much* (vCPU/RAM). Families: `T` (burstable), `M` (1:4), `C` (1:2), `R` (1:8+), `I` (NVMe), `P/G` (GPU). Size baseline on **`p95`**.
* **3-AZ `N+1` sizing:** Peak `2,400 RPS / 600` = `4` active; surviving 1 AZ loss -> `per_AZ = ceil(4 / 2) = 2` -> **`3 x 2 = 6` total instances**.
* **Four policies (require stateless app tier with Redis/DynamoDB sessions):**
  * **Target tracking (default):** Availability-first thermostat; scales out if any policy triggers (rounds fractional VMs up: `+1.5 -> +2`); scales in only when all agree; watch `INSUFFICIENT_DATA` stalling.
  * **Step scaling:** Explicit jumps at CloudWatch thresholds (`+2` at 70%, `+6` at 90%).
  * **Scheduled scaling:** Clock-based pre-warming (11:45 AM before 12:00 PM submission).
  * **Predictive scaling:** ML on >=1 day history pre-warms repeating waves.

```mermaid
flowchart LR
    Spike["2,000 Students Submit at 12:00 PM<br/>(Instant Spike)"] --> Check{"Reactive Policy?<br/>(EC2 Boot = 3 to 4 min)"}
    Check -- "Warm-up > Ramp" --> Fail["Timeouts before new VMs boot"]
    Check -- "Pre-position + Buffer" --> Win["Scheduled / Predictive Scaling<br/>+ Amazon SQS Queue Buffer<br/>+ Warm Pool / Pre-baked AMI"]
```

* **Warm-up > ramp discriminator:** No reactive policy wins -> use Scheduled/Predictive scaling, Warm Pools, SQS buffers, or containers.
* **Break-Fix 2 ("it will not scale"):** Check `Max`/vCPU quota, warm-up > ramp, subnet IP exhaustion, cascading deep dependency health checks, and stateful local sessions.

## 2. Serverless computing (FaaS) and Kubernetes self-healing [High Priority]

* **Kubernetes reconciliation loop:** Node dies -> `kubelet` stops heartbeats -> `kube-controller-manager` detects missing Pods vs. `etcd` -> creates replacements -> `kube-scheduler` binds them to healthy nodes. Autoscalers: **HPA** (Pods), **VPA** (requests), **Cluster Autoscaler** (nodes).
* **Serverless (Lambda / Azure Functions / Cloud Run Functions):** Firecracker microVMs, scale-to-zero (`$0` idle), billed per invocation + GB-s.
  * **5 honest limits:** Cold starts (big packages, JVM/.NET, VPC ENI), **15-min Lambda timeout**, concurrency quotas, `6 MB` sync payload cap, stateless.
  * **3 cold-start fixes:** **Provisioned Concurrency**, slim bundles, **init DB/SDK outside handler**.
* **Case Study 2.1 (2,000-student 12:00 PM code grader, 25 s/run):** Scheduled Scaling (11:45 AM) + SQS queue + sandbox containers (`gVisor`/`Kata`) + Provisioned Concurrency Lambda (11:55 AM).

## 3. Cloud purchasing models and FinOps traps [High Priority]

| Model | Discount | Commitment | Interruption | Best workload match (Case Study 2.2) |
| :--- | :--- | :--- | :--- | :--- |
| On-Demand | 0% (list) | None | None | 6 dinner-surge K8s nodes (7 to 11 PM) |
| Reserved Instances (RIs) | Up to ~72% | 1 or 3 yr resource units (Regional ISF) | None | 10 steady 24/7 baseline nodes or RDS |
| Savings Plans / GCP CUDs | Up to ~66 to 72% | 1 or 3 yr monetary `$/hr` spend | None | 10 steady 24/7 nodes flexing across families |
| Spot / Preemptible | Up to 90% off | None (spare capacity) | High (~2-min warning) | Overnight checkpointed batch jobs |
| Dedicated Hosts | Premium | Physical host | None | Compliance or BYOL per-socket/core licenses |
| Subscription | Fixed fee | Monthly/annual | None | SaaS (`M365`, `Salesforce`) |

* **FinOps traps:**
  * **Reservation vacancy:** Buying 24/7 RIs/SPs for a 4-hour nightly batch wastes 20 empty hours/day -> use Spot.
  * **Amortized cost:** Spreads upfront RI/SP payments evenly per hour.
  * **Compute SP account-affinity trap:** Applies inside its purchasing account first; don't let ~17% Lambda consume commitment meant for ~75% EC2 in another member account -> buy in an empty payer account.

# CO3: Module M3 - CIDR, subnetting, NACL, load balancing, and DNS (15 marks)

## 1. CIDR notation and verified Tri-Cloud IP reservations [High Priority]

* **Private RFC 1918 ranges:** `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. Higher prefix (`/28`) = smaller subnet; mask last octet = `256 - Total` (for `/24` to `/30`).
* **Formulas:** $H = 32 - P$, Total $= 2^H$, Traditional $= 2^H - 2$, **AWS / Azure $= 2^H - 5$**, **GCP $= 2^H - 4$**.
* **AWS subnet sizing rules (verified live via AWS VPC Docs):**
  * Allowed IPv4 subnet netmask: strictly **`/16` to `/28`** (rejects `/29` and `/30`; BYOIP IPv4 ranges can use all IPs).
  * 5 reserved IPs (in `10.0.1.0/24`): `.0` network, `.1` VPC router, `.2` AWS DNS server (base of primary VPC CIDR + 2, and base + 2 reserved per subnet), `.3` future use, `.255` broadcast (VPCs do not support broadcast).
  * IPv6 subnets: `/44` to `/64` in `/4` increments, also reserving 5 addresses (`::`, `::1` router, `::2`, `::3`, `ffff:ffff:ffff:ffff`).
  * GCP reserves only 4 IPs (`.0`, `.1`, second-to-last `.254`, `.255`).

| Prefix | Mask | $H$ | Total | Trad. | AWS (`2^H-5`, min `/28`) | Azure (`2^H-5`, min `/29`) | GCP (`2^H-4`, min `/29`) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `/23` | `255.255.254.0` | 9 | 512 | 510 | 507 | 507 | 508 |
| `/24` | `255.255.255.0` | 8 | 256 | 254 | 251 | 251 | 252 |
| `/25` | `255.255.255.128` | 7 | 128 | 126 | 123 | 123 | 124 |
| `/26` | `255.255.255.192` | 6 | 64 | 62 | 59 | 59 | 60 |
| `/27` | `255.255.255.224` | 5 | 32 | 30 | 27 | 27 | 28 |
| `/28` | `255.255.255.240` | 4 | 16 | 14 | 11 (AWS min) | 11 | 12 |
| `/29` | `255.255.255.248` | 3 | 8 | 6 | Rejected by AWS | 3 (Azure min) | 4 (GCP min) |
| `/30` | `255.255.255.252` | 2 | 4 | 2 | Rejected | Rejected | Rejected |

## 2. Four worked subnetting problems (6-step exam template) [High Priority]

* **6-step template:** (1) Host bits `32 - P`, (2) block size `2^H`, (3) subnet mask, (4) network/range/broadcast, (5) trad (`-2`) vs. AWS (`-5`) usable counts, (6) overlap check and fix.
* **Problem 1 (`10.0.0.0/16`):** `S1=10.0.1.0/25` (123 AWS), `S2=10.0.1.128/25` (123), `S3=10.0.2.0/26` (`.0-.63`, 59), `S4=10.0.2.32/27` (`.32-.63`, overlaps `S3`) -> move `S4` to **`10.0.2.64/27`** (`.64-.95`, bc `.95`, 27 AWS).
* **Problem 2 (`172.16.0.0/16` with `/23`):** `S1=172.16.20.0/24` (251 AWS), `S2=172.16.20.128/25` (overlaps inside `S1`), `S3=172.16.21.0/24`, `S4=172.16.22.0/23` (mask `255.255.254.0`, `512` total, `507` AWS, range `.22.0 - .23.255`, bc `.23.255`) -> move `S2` to **`172.16.24.0/25`** (`.24.0-.24.127`).
* **Case Study 3.1 (`10.50.0.0/16`):** `A=10.50.1.0/25`, `B=10.50.1.128/26` (59 AWS), `C=10.50.1.160/27` (overlaps `B`) -> move `C` to **`10.50.1.192/27`** (`.192-.223`, 27 AWS).
* **3-AZ VPC (`10.42.0.0/16`) & `/28` IP exhaustion:** Avoid corporate `10.0.0.0/16` so peering works. Size App subnets `/24` for rolling deployments running old + new containers together; putting 12 tasks in `/28` (`11` AWS usable) fails with IP address scope exhaustion.

## 3. Network ACLs (NACL) vs. Security Groups [High Priority]

```mermaid
flowchart LR
    User["Browser<br/>198.51.100.25 : 51514"] -->|"Req -> Port 443<br/>In Rule 100: ALLOW 443"| Web["Web Server : 443"]
    Web -->|"Reply -> Port 51514<br/>Out must allow TCP 1024-65535"| Trap{"Stateless NACL"}
    Trap -- "Only Out 443" --> Drop["Dropped -> Checkout Timeout"]
    Trap -- "Out 1024-65535" --> OK["Delivered"]
```

* **NACL mechanics & quotas (AWS VPC Docs):**
  * Separate Inbound/Outbound rules numbered `1` to `32766`, evaluated ascending where **first match wins** (implicit `* DENY ALL`; space rules by 100 so `Rule 50: DENY` fits above `Rule 100: ALLOW`).
  * **Rule quota:** Default **20 inbound / 20 outbound rules per NACL**, adjustable up to a hard maximum of **40 inbound / 40 outbound** (performance impact past 20). To block **50+ rogue IPs**, use **AWS WAF** or **AWS Network Firewall** instead of a NACL.
  * Default NACL allows all; custom NACL denies all. Skips intra-subnet traffic and **cannot block AWS DNS (`.2`), DHCP, EC2 IMDS, ECS metadata, Time Sync, or VPC router**.
* **SG vs. NACL + Tri-Cloud caveat:**
  * **SG:** Stateful, ENI-level, Allow-only, evaluates all rules, accepts CIDRs or other SG IDs, filters intra-subnet.
  * **NACL:** Stateless (**Return-Rule Trap:** allow Outbound TCP `1024-65535`), subnet-level, Allow + Explicit Deny, ascending first-match, CIDRs only.
  * **Tri-Cloud caveat:** **Azure NSG and GCP VPC Firewall are stateful**, not stateless clones of AWS NACLs.

## 4. Load balancing and DNS failover math [High Priority]

* **Four AWS ELB types:** **ALB** (L7 HTTP/HTTPS path/host/header + TLS + WAF), **NLB** (L4 TCP/UDP, static IP, millions RPS, preserves client IP), **GWLB** (L3 GENEVE inline firewalls/IDS), **CLB** (legacy). Target Group health checks auto-drain unhealthy Multi-AZ targets (keep liveness checks shallow).
* **Proxy modes (Cloudflare Docs):** DNS-only (gray cloud, 30 s default TTL) suffers resolver caching and lacks WAF/session affinity/endpoint drain. Proxied L7 (orange cloud / edge LB) hides origins, supports **Zero-Downtime Failover**, and fails over in milliseconds.

```mermaid
flowchart LR
    B["Browser: www.app.com"] --> Rec["ISP Recursive Resolver<br/>(Caches answer for TTL seconds)"]
    Rec -->|"Cache Miss"| R53["Route 53 Authoritative DNS<br/>(Routing Policy + Health Check)"]
    R53 -->|"Healthy IP + TTL"| Rec --> B --> Web["Healthy ALB / CloudFront"]
```

* **Route 53 & Cloudflare apex rules:** Public vs. Private Hosted Zones. **RFC 1912 bans `CNAME` at zone apex (`@`)** -> use **Route 53 `Alias`** (free, auto-tracks ALB/CloudFront/S3) or **Cloudflare apex CNAME Flattening** (proxied records default to Auto TTL `300 s`; avoid flatten-all-CNAMEs if DKIM/domain verification requires raw CNAMEs). Six Route 53 policies: **Simple**, **Weighted** (canary), **Latency**, **Failover** (Active-Passive + HC), **Geolocation**, **Multivalue** (<=8 healthy IPs).
* **Worst-case DNS failover lower bound:** $\ge (\text{Health Check Interval} \times \text{Unhealthy Threshold}) + \text{DNS TTL}$ (`30 s x 3 + 300 s = 390 s`; `150 s` at `60 s` TTL). Verify from a client (`dig`) or front with a proxied L7 LB.
* **VPC Endpoints & Case Study 3.2 (`resolve -> route -> reach -> respond`):**
  * Public subnet (`0.0.0.0/0 -> IGW`) vs. Private subnet (`-> NAT GW` in public subnet). Cut NAT bills with free **S3/DynamoDB Gateway Endpoints** + **CloudWatch Interface Endpoint (PrivateLink ENI)**.
  * Diagnostics: IP works but domain fails -> DNS bug; port 3306 **`Connection Refused`** -> DNS, route, SG, and NACL passed, so DB service is stopped or blocked by OS firewall; **`Timeout`** -> silent drop by SG, NACL return-rule trap, or route; `aws s3 ls AccessDenied` -> IAM/bucket policy.

# KL University mid-term scenario playbook (3 x 15 marks)

* **Q1 (CO1, 15M) - Bank loan app, university ERP, TCO, and slow `t3.medium`:**
  * **(a) [5M]** `$250k` server (`$0.60/hr`) vs. `$30.60/hr` cloud (`730 h/mo`) -> 24/7 `11.42 mo`, 12h/day `22.83 to 23.3 mo`, 4-yr crossover Year 3; 3 direct + 3 indirect TCO items.
  * **(b) [6M]** Hybrid Cloud (KYC on India hardware + AWS burst) & 7 Rs (Portal->Rehost, MySQL->Replatform RDS, old forum->Retire); slow `t3.medium` @ 25% CPU = exhausted credits + `%st` noisy neighbor -> `m7i.large`.
  * **(c) [4M]** Public KYC S3 bucket & unpatched EC2 = Customer (SSM Patch Manager, golden AMIs, SGs, GuardDuty); DC PSU crash = CSP.
* **Q2 (CO2, 15M) - 2,000-student code grader, K8s self-healing, and mixed pricing:**
  * **(a) [5M]** `2,400 / 600 = 4` active -> 3-AZ `N+1` = `per_AZ = 2` -> **6 total instances**.
  * **(b) [6M]** 12:00 PM surge (`25 s` each; 4-min EC2 boot) -> Scheduled Scaling (11:45 AM) + SQS + sandbox containers (`gVisor`/`Kata`) + Provisioned Concurrency Lambda (11:55 AM) + K8s self-healing (`kubelet -> kube-controller-manager vs. etcd -> kube-scheduler`) & HPA/VPA/CA.
  * **(c) [4M]** Mixed K8s fleet: 10 steady nodes -> SP/RI (watch FinOps Compute SP Lambda `~17%` vs. EC2 `~75%` trap), 6 dinner-surge nodes -> On-Demand, overnight batch -> Spot (90% off).
* **Q3 (CO3, 15M) - Multi-AZ VPC subnetting, NACL trap, endpoints, and Route 53 failover:**
  * **(a) [5M]** 6-step CIDR audit on `172.16.0.0/16` (`S2=172.16.20.128/25` overlaps `S1=172.16.20.0/24`; `S4=172.16.22.0/23` = `507` AWS -> move `S2` to `172.16.24.0/25`) + AWS `/16-/28` vs. Azure/GCP `/29`.
  * **(b) [6M]** Fix NACL checkout timeout (`Outbound TCP 1024-65535`; note 20/40 NACL rule quota -> use WAF/Network Firewall for 50+ rogue IPs), cut NAT bills with free S3 Gateway Endpoint + CloudWatch Interface Endpoint, diagnose port 3306 `Connection Refused` vs. `Timeout`.
  * **(c) [4M]** Route 53 failover lower bound `(30s x 3) + 300s = 390 s` -> lower TTL to `60s` (`150s`) or front with proxied L7 Edge LB (plus Alias or Cloudflare apex CNAME Flattening); verify with `dig` and `curl -Iv`.
