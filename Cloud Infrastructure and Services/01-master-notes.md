# Cloud Infrastructure and Services (CO1 to CO3)

Exam: Friday, Dec 18, 2026, 10:00 to 11:30 AM IST. Format: 45 marks in 90 minutes, split into three 15-mark scenario questions (Q1 = CO1, Q2 = CO2, Q3 = CO3). Scope: Lecture Sessions 1 to 12, Break-Fix Labs 1 and 2, Module 1 to 3 decks, and Quick Revision Case Studies 1.1 to 3.2.

Faculty-flagged high-priority topics: CO1 (Service models, Deployment models, TCO, Shared responsibility), CO2 (Auto-scaling, Serverless computing, Purchasing models), CO3 (CIDR, Subnetting problems, Load balancing, NACL, DNS).

## Syllabus and priority coverage map

| CO | Faculty high-priority sections | Supporting handout topics |
| :---: | :--- | :--- |
| CO1 (L1 to L4) | 1. Cloud service models · 2. Shared responsibility · 3. Deployment models · 4. Total cost of ownership (TCO) | NIST 5 traits, Popek-Goldberg virtualization, CPU steal (`%st`) and Case Study 1.2 (`t3.medium`), global infra, multi-tier HTTP trace and distributed critical path, AWS 6 Well-Architected pillars, migration 7 Rs, Tri-Cloud parity |
| CO2 (L5 to L8) | 1. Auto-scaling · 2. Serverless computing · 3. Purchasing models | Workload placement vs. compute sizing, machine families, `p95` capacity planning, 3-AZ `N+1` sizing, Kubernetes reconciliation loop and HPA/VPA/CA, Case Studies 2.1 and 2.2 |
| CO3 (L9 to L12) | 1. CIDR and Tri-Cloud reservations · 2. Four worked subnetting problems · 3. Network ACLs (NACL) · 4. Load balancing · 5. DNS and failover math | Public vs. private subnets (IGW and NAT GW), Gateway vs. Interface VPC Endpoints (Case Study 3.2), stateful Azure NSG and GCP Firewall caveat, `resolve -> route -> reach -> respond` diagnostics |

# CO1: Module M1 - Cloud foundations, TCO, and shared responsibility (15 marks)

## 1. Cloud service models (IaaS, CaaS, PaaS, FaaS, and SaaS) [High Priority]

Eating pizza illustrates how each cloud model trades control for lower operational work. **On-premises** is cooking from scratch (buying the oven, gas, ingredients, and washing up). **IaaS** is take-and-bake pizza (the cloud rents servers, storage, and networking while you patch the OS, configure firewalls, and run the app). **CaaS** is food-court container pods (the provider runs the Kubernetes control plane while you bring container images and cluster RBAC). **PaaS** is delivery (the provider patches the OS and runtime while you deploy code and manage data). **FaaS (serverless)** charges strictly per slice eaten, scaling to zero when idle. **SaaS** is dining at a restaurant, where you configure user roles and govern your data inside finished software.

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
| Customer control | High (OS, runtime, SG, app, data) | High-moderate (images, pods, RBAC) | Moderate (app code, config, data) | Low-moderate (functions, triggers, IAM) | Minimal (user access, data governance) |
| Who patches OS | Customer | Shared (CSP: control plane; Cust: image) | Provider | Provider | Provider |
| Billing unit | Instance-hr, GB-mo, egress | Node/vCPU-hr or Fargate vCPU-sec | App instance or DB-hr | Per invocation + GB-second | Per user seat/month |
| Examples | EC2, Azure VM, GCE | EKS, AKS, GKE | Beanstalk, App Service, RDS | Lambda, Azure Func, Cloud Run Func | M365, Workspace, Salesforce |

* **Single-tenant vs. multi-tenant SaaS:** Single-tenant dedicates an isolated app/DB instance per customer (stronger isolation, custom upgrade timing, higher price). Multi-tenant shares infrastructure across customers with logical isolation (lower cost, vendor-scheduled upgrades).
* **NIST SP 800-145 five characteristics:** On-demand self-service, broad network access, resource pooling, rapid elasticity, measured service.

## 2. Shared responsibility model (security of vs. in the cloud) [High Priority]

The responsibility boundary shifts from IaaS to PaaS to SaaS, while **customer data, user access (IAM), and client endpoints always belong to the customer**.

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

* **Security OF the cloud (CSP):** Physical data centers, power/PSUs, cooling, server hardware, physical network fabric, hypervisor, and managed service foundations.
* **Security IN the cloud (Customer):** Data classification and encryption, IAM/MFA, S3 bucket policies, Security Groups and NACLs, guest OS patching on IaaS, application code, and endpoints.
* **IaaS operational RACI (Table 1.46):** Guest OS patching, backup/restore tests, and SG/NACL rules -> Cloud Platform Team (backups accountable to App Team); application deployment -> App Team; physical hardware/PSU and hypervisor -> CSP.
* **Case Study 1.1 and Break-Fix 1:** A publicly readable KYC S3 bucket, an unpatched EC2 OS breach (fix: SSM Patch Manager, golden AMIs, least-privilege SGs, Inspector + GuardDuty), and employee-deleted SaaS files past retention are all **customer responsibility**. A data-center PSU failure rebooting a VM is **CSP responsibility**.

## 3. Cloud deployment models ("places to stay") [High Priority]

| Model and analogy | Ownership and access | Strengths | Trade-offs | Exam scenario |
| :--- | :--- | :--- | :--- | :--- |
| Public Cloud (Hotel) | CSP-owned, multi-tenant | Zero CapEx, instant elasticity, global reach | Less hardware control, ongoing OpEx | Startup e-commerce app with flash sales |
| Private Cloud (Own house) | Single organization exclusively | Maximum isolation and compliance control | High upfront CapEx, hardware refresh | Defense agency or bank core ledger |
| Community Cloud (Gated society) | Shared by peers with matching compliance | Splits costs while keeping common rules | Shared governance friction | Four hospitals and a state health ministry |
| Hybrid Cloud (House + hotel rooms) | Private core linked to Public Cloud via VPN/Direct Connect | Keeps sensitive records/keys on-prem while scaling web tiers | Non-overlapping CIDRs and dual ops | Bank keeping KYC on-prem and bursting festival EMI traffic to AWS |
| Multi-Cloud (Multiple hotel chains) | Two or more public CSPs | Reduces vendor lock-in, best-of-breed services | Egress fees and dual skillsets | Production on AWS plus analytics on GCP |

* **Sovereign regions** keep data inside national legal borders. An organization can be both **Hybrid and Multi-Cloud**. **Cloud bursting** is an elasticity behavior inside a Hybrid Cloud rather than a sixth deployment model.

## 4. Total cost of ownership (TCO) and breakeven math [High Priority]

TCO adds every direct and indirect cost of acquiring, migrating, running, and retiring a system over 3 to 5 years, comparing CapEx-heavy on-premises infrastructure against OpEx-heavy cloud usage.

```mermaid
flowchart TD
    TCO["Total Cost of Ownership (TCO)"] --> Dir["Direct Costs: Hardware or EC2/storage,<br/>software licenses, power/cooling, cloud egress and NAT fees"]
    TCO --> Ind["Indirect Costs: Outage revenue loss,<br/>IT staff racking/patching, migration and slower delivery"]
```

$$\text{Breakeven Hours} = \frac{\text{Upfront CapEx}}{\text{Cloud Hourly Rate} - \text{On-Prem Running Cost/hr}}, \qquad \text{ROI (\%)} = \frac{\text{Net Benefit}}{\text{Total Investment}} \times 100$$

Cloud wins for variable, spiky, or low-utilization workloads (such as a university exam registration portal) and when hardware refresh is due soon. On-premises wins for flat, 100%-utilized, already-owned 24/7 capacity.

* **CapEx breakeven (`$250,000` server + `$0.60/hr` power vs. `$30.60/hr` cloud, `730 h/mo`):** At 24h/day, net hourly premium is `$30.00/hr`, giving `$250,000 / $30 = 8,333.3 hours = 11.42 months`. At 12h/day (cloud stopped off-hours), breakeven stretches to `22.83 months` at `365 active h/mo` (or `23.3 months` if on-prem burns `$14.40/day` 24/7 against cloud `$367.20/day`).
* **4-year TCO crossover:** On-prem `$1.2M/yr` vs. Cloud `$0.9M/yr + $0.6M` migration -> Yr 1 `$1.2M vs $1.5M`, Yr 2 `$2.4M vs $2.4M` (breakeven), **Yr 3 `$3.6M vs $3.3M` (Cloud cheaper from Year 3)**, Yr 4 `$4.8M vs $4.2M`.

## 5. Supporting CO1 topics

* **Popek-Goldberg (1974) and Case Study 1.2 (`t3.medium` slow at 25% CPU):** Three VMM properties: **Equivalence**, **Resource Control**, **Efficiency** (`IBM CP-40 -> Intel VT-x/AMD-V -> Containers -> Firecracker`). A burstable `t3.medium` taking 20 s at 25% guest CPU has two causes: **exhausted CPU credits** and **high CPU steal (`%st`)** from noisy neighbors on an oversubscribed host. Fix: move to fixed-performance `m7i.large` + Auto Scaling. **7 Rs:** Exam portal -> **Rehost**, self-managed MySQL -> **Replatform** (RDS), 10-year-old unused forum -> **Retire**.
* **Multi-tier HTTP trace:** `Route 53 -> CloudFront (X-Cache) -> ALB (X-Amzn-Trace-Id) -> Private EC2 -> Redis -> Multi-AZ RDS`. Parallel critical path = $\sum\text{serial} + \max(\text{parallel})$ (`120 + 180 + max(900, 350) + 250 = 1,450 ms`). **AWS 6 Well-Architected pillars** (Azure has 5): Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability.
* **Tri-Cloud parity:** `EC2/VM/GCE`, `ASG/VMSS/MIG`, `EKS/AKS/GKE`, `Fargate/Container Apps/Cloud Run`, `Lambda/Azure Func/Cloud Run Func`, `Compute Optimizer/Azure Advisor/Cloud Recommender`, `VPC/VNet/Global VPC`, `NLB+ALB / Azure LB+AppGW / NetLB+AppLB`, `Direct Connect/ExpressRoute/Cloud Interconnect`.

# CO2: Module M2 - Auto-scaling, serverless, Kubernetes, and purchasing models (15 marks)

## 1. Auto-scaling, sizing math, and Break-Fix 2 [High Priority]

* **Placement vs. sizing and families:** **Workload placement** decides where the app runs (Region, Multi-AZ, Hybrid); **compute sizing** chooses vCPU and RAM. Families: `T` (burstable), `M` (`1:4` general), `C` (`1:2` compute), `R` (`1:8+` memory), `I` (NVMe), `P/G` (GPU). Size baseline on **`p95`** rather than risky average or wasteful 1-second peak.
* **3-AZ `N+1` sizing:** Peak `2,400 RPS` at `600 RPS` per `c7i.xlarge` requires `4` active instances. To survive losing one full AZ, the remaining 2 AZs must hold all 4 (`per_AZ = ceil(4 / 2) = 2`), giving **`3 x 2 = 6` total instances**.
* **Four auto-scaling policies (require a stateless app tier with Redis/DynamoDB sessions):**
  1. **Target tracking (default):** Holds a metric near target (such as CPU 50%). Availability-first: scales out if any policy triggers (rounding fractional instances up, `+1.5 -> +2`) and scales in only when all agree. Watch `INSUFFICIENT_DATA` stalling.
  2. **Step scaling:** Adds explicit counts at alarm thresholds (`+2` at 70%, `+6` at 90%).
  3. **Scheduled scaling:** Pre-warms capacity on a clock (11:45 AM before 12:00 PM submission).
  4. **Predictive scaling:** ML on at least 1 day of history launches instances ahead of repeating cycles.

```mermaid
flowchart LR
    Spike["2,000 Students Submit at 12:00 PM<br/>(Instant Spike)"] --> Check{"Reactive Policy?<br/>(EC2 Boot = 3 to 4 min)"}
    Check -- "Warm-up > Ramp" --> Fail["Timeouts before new VMs boot"]
    Check -- "Pre-position + Buffer" --> Win["Scheduled / Predictive Scaling<br/>+ Amazon SQS Queue Buffer<br/>+ Warm Pool / Pre-baked AMI"]
```

When **warm-up exceeds workload ramp**, no reactive policy can keep up. Use Scheduled or Predictive scaling, Warm Pools, SQS buffers, or containers. For **Break-Fix 2 ("it will not scale")**, check five blockers: `Max` capacity or vCPU quota, warm-up > ramp, subnet IP exhaustion, cascading deep dependency health checks, and stateful local sessions.

## 2. Serverless computing (FaaS) and Kubernetes self-healing [High Priority]

* **Kubernetes reconciliation loop:** When a worker node dies, `kubelet` stops heartbeats, `kube-controller-manager` detects missing Pods against `etcd` desired state, creates replacements, and `kube-scheduler` binds them to healthy nodes. Three autoscalers: **HPA** (Pod count), **VPA** (container CPU/RAM requests), **Cluster Autoscaler** (worker nodes).
* **Serverless functions (AWS Lambda, Azure Functions, Cloud Run Functions):** Run inside Firecracker microVMs on events, scale to zero (`$0` idle), and bill per invocation plus GB-seconds. Five real limits: **cold starts** (worst with big packages, heavy JVM/.NET runtimes, and VPC ENI init), **15-minute Lambda timeout**, concurrency quotas, `6 MB` sync payload cap, and stateless execution. Three cold-start fixes: **Provisioned Concurrency**, slim deployment bundles, and **initializing DB/SDK clients outside the handler**.
* **Case Study 2.1 (2,000-student 12:00 PM code grader, 25 s/run):** Scheduled Scaling at 11:45 AM + Amazon SQS queue + sandbox containers (`gVisor`/`Kata`) for untrusted code + Lambda with Provisioned Concurrency at 11:55 AM.

## 3. Cloud purchasing models and FinOps traps [High Priority]

| Model | Discount | Commitment | Interruption | Best workload match (Case Study 2.2) |
| :--- | :--- | :--- | :--- | :--- |
| On-Demand | 0% (list) | None | None | 6 dinner-surge K8s nodes (7 to 11 PM) and irregular bursts |
| Reserved Instances (RIs) | Up to ~72% | 1 or 3 yr resource units (Regional ISF: two `m5.large` = one `m5.xlarge`) | None | 10 steady 24/7 baseline nodes or RDS |
| Savings Plans / GCP CUDs | Up to ~66 to 72% | 1 or 3 yr monetary `$/hr` spend (flexes across families/Fargate/Lambda) | None | 10 steady 24/7 baseline nodes evolving across machine families |
| Spot / Preemptible | Up to 90% off | None (spare capacity) | High (~2-min warning) | Overnight checkpointed batch jobs |
| Dedicated Hosts | Premium | Physical host | None | Compliance or BYOL per-socket/core licenses |
| Subscription | Fixed fee | Monthly or annual | None | SaaS (`M365`, `Salesforce`) |

* **FinOps traps:** Buying 24/7 RIs/SPs for a 4-hour nightly batch job wastes 20 empty hours/day (**reservation vacancy**; use Spot instead). **Amortized cost** spreads upfront RI/SP payments evenly per hour. **Compute SP account-affinity trap:** A Compute SP applies inside its purchasing account first, so placing it in a Lambda-heavy account (`~17%` discount) can starve steady EC2 (`up to 75%` discount) in another member account. Buy centralized SPs in an empty payer account.

# CO3: Module M3 - CIDR, subnetting, NACL, load balancing, and DNS (15 marks)

## 1. CIDR notation and verified Tri-Cloud IP reservations [High Priority]

RFC 1918 private ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. Higher prefix (`/28`) means a smaller subnet; lower prefix (`/23`) means a larger subnet.

* **Formulas:** $H = 32 - P$, Total $= 2^H$, Traditional usable $= 2^H - 2$, **AWS and Azure usable $= 2^H - 5$**, **GCP usable $= 2^H - 4$**. For `/24` to `/30`, the last octet of the subnet mask equals `256 - Total`.
* **AWS 5 reserved IPs (in `10.0.1.0/24`):** `.0` network, `.1` VPC router, `.2` AWS DNS resolver, `.3` future use, `.255` broadcast. GCP reserves only 4 IPs (`.0`, `.1`, second-to-last `.254`, and `.255`).

| Prefix | Subnet mask | $H$ | Total | Trad. | AWS (`2^H-5`, min `/28`) | Azure (`2^H-5`, min `/29`) | GCP (`2^H-4`, min `/29`) |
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

Six steps: (1) host bits `32 - P`, (2) block size `2^H`, (3) subnet mask, (4) network, usable range, broadcast, (5) traditional (`-2`) vs. AWS (`-5`) counts, (6) overlap check and fix.

1. **Problem 1 (`10.0.0.0/16`):** `S1 = 10.0.1.0/25` (`.0-.127`, 123 AWS), `S2 = 10.0.1.128/25` (`.128-.255`, 123), `S3 = 10.0.2.0/26` (`.0-.63`, 59), `S4 = 10.0.2.32/27` (`.32-.63`, 27). `S3` and `S4` overlap on `.32-.63`. Move `S4` to **`10.0.2.64/27`** (`.64-.95`, bc `.95`).
2. **Problem 2 (`172.16.0.0/16` with `/23`):** `S1 = 172.16.20.0/24` (`.20.0-.20.255`, 251 AWS), `S2 = 172.16.20.128/25` (`.20.128-.20.255`, overlaps inside `S1`), `S3 = 172.16.21.0/24` (`.21.0-.21.255`), `S4 = 172.16.22.0/23` (mask `255.255.254.0`, `512` total, `510` trad / `507` AWS, range `172.16.22.0 - 172.16.23.255`, bc `.23.255`). Move `S2` to **`172.16.24.0/25`** (`.24.0-.24.127`).
3. **Case Study 3.1 (`10.50.0.0/16`):** `A = 10.50.1.0/25`, `B = 10.50.1.128/26` (`.128-.191`, 59 AWS), `C = 10.50.1.160/27` (overlaps `B`). Move `C` to **`10.50.1.192/27`** (`.192-.223`, 27 AWS).
4. **3-AZ VPC (`10.42.0.0/16`) and `/28` IP exhaustion:** Avoid corporate `10.0.0.0/16` so peering works. Allocate Public `/24`, Private App `/24` (sized for rolling deployments running old and new tasks together), and Private DB `/27` (`27` AWS usable). Putting 12 tasks in a `/28` (`11` AWS usable) fails with IP address scope exhaustion even while CPU sits idle.

## 3. Network ACLs (NACL) vs. Security Groups [High Priority]

```mermaid
flowchart LR
    User["Browser<br/>198.51.100.25 : 51514"] -->|"Req -> Port 443<br/>In Rule 100: ALLOW 443"| Web["Web Server : 443"]
    Web -->|"Reply -> Port 51514<br/>Out must allow TCP 1024-65535"| Trap{"Stateless NACL"}
    Trap -- "Only Out 443" --> Drop["Dropped -> Checkout Timeout"]
    Trap -- "Out 1024-65535" --> OK["Delivered"]
```

* **NACL mechanics (AWS Docs):** Separate Inbound and Outbound tables with rule numbers `1` to `32766`, evaluated ascending where **first match wins** (implicit `* DENY ALL` at bottom; space rules by 100 so urgent `Rule 50: DENY` fits above `Rule 100: ALLOW`). Default NACL allows all; custom NACL denies all. NACLs never filter intra-subnet traffic and **cannot block AWS DNS (`.2`), DHCP, EC2 IMDS, ECS metadata, Time Sync, or the VPC router**.

| Feature | AWS Security Group (SG) | AWS Network ACL (NACL) |
| :--- | :--- | :--- |
| Statefulness | Stateful (auto-allows replies) | Stateless (Return-Rule Trap: allow Outbound TCP `1024-65535`) |
| Scope and rules | ENI / instance level, Allow-only | Subnet level, Allow and Explicit Deny |
| Evaluation | All rules evaluated together | Ascending rule numbers, first match wins |
| Targets and intra-subnet | CIDRs or another SG ID; filters intra-subnet | CIDRs only; skips intra-subnet traffic |
| Tri-Cloud caveat | Azure NSG and GCP VPC Firewall are **stateful**, not stateless clones of AWS NACLs | |

## 4. Load balancing and DNS failover math [High Priority]

| Load balancer | OSI layer | Capabilities | Best use case |
| :--- | :---: | :--- | :--- |
| ALB | Layer 7 | HTTP/HTTPS path, host, header/cookie routing, TLS, AWS WAF | Web apps, REST APIs, microservices, ECS/EKS |
| NLB | Layer 4 | TCP/UDP, static/Elastic IP, millions RPS, preserves client IP | Gaming, IoT, trading, non-HTTP TCP/UDP |
| GWLB | Layer 3 | Transparent GENEVE routing to 3rd-party firewalls/IDS | Inline security inspection |
| CLB | L4/L7 | Legacy HTTP/TCP balancing | Legacy EC2-Classic only |

Target Group health checks (TCP or HTTP `/health`) drain unhealthy Multi-AZ targets automatically. Keep liveness checks shallow to avoid shared-DB cascades. Comparing proxy modes (Cloudflare Docs): **DNS-only** (gray cloud, 30 s default TTL) relies on resolver TTLs and lacks WAF, session affinity, and endpoint drain, whereas **proxied L7** (orange cloud / edge LB) hides origins, supports **Zero-Downtime Failover**, and switches traffic in milliseconds.

```mermaid
flowchart LR
    B["Browser: www.app.com"] --> Rec["ISP Recursive Resolver<br/>(Caches answer for TTL seconds)"]
    Rec -->|"Cache Miss"| R53["Route 53 Authoritative DNS<br/>(Routing Policy + Health Check)"]
    R53 -->|"Healthy IP + TTL"| Rec --> B --> Web["Healthy ALB / CloudFront"]
```

* **Hosted zones, apex records, and policies:** Public Hosted Zone (internet) vs. Private Hosted Zone (internal VPC). **RFC 1912 bans `CNAME` at the zone apex (`@`).** Solve this with **Route 53 `Alias`** (free, auto-tracks ALB/CloudFront/S3) or **Cloudflare CNAME Flattening** (auto-enabled at apex on all plans; proxied records return Cloudflare Anycast IPs at Auto TTL `300 s`, while DNS-only flattened records inherit the lower TTL; do not enable flatten-all-CNAMEs if third-party DKIM/domain verification requires raw CNAMEs). Six Route 53 policies: **Simple**, **Weighted** (canary), **Latency**, **Failover** (Active-Passive + HC), **Geolocation**, **Multivalue** (up to 8 healthy IPs).
* **Worst-case DNS failover lower bound:**
  $$\text{Worst-Case DNS Failover} \ge (\text{Health Check Interval} \times \text{Unhealthy Threshold}) + \text{DNS TTL}$$
  With `30 s x 3 + 300 s TTL`, worst-case failover is at least **`390 seconds`** (`150 s` at `60 s` TTL). Active TCP sessions do not migrate and some resolvers ignore short TTLs, so verify from a client (`dig`) or front with a proxied L7 LB.
* **VPC Endpoints and Case Study 3.2 (`resolve -> route -> reach -> respond`):** Public subnets route `0.0.0.0/0 -> IGW`; private subnets route to a NAT GW in a public subnet. Cut NAT bills with a free **S3/DynamoDB Gateway Endpoint** (route table) plus a **CloudWatch Interface Endpoint (PrivateLink ENI)**. In diagnostics: domain fails while IP works -> DNS bug; port 3306 **`Connection Refused`** -> DNS, route, SG, and NACL all passed, so the DB service is stopped or blocked by the OS firewall; **`Timeout`** -> silent drop by SG, NACL return-rule trap, or route; `aws s3 ls AccessDenied` -> IAM/bucket policy.

# KL University mid-term scenario playbook (3 x 15 marks)

### Q1 (CO1, 15M): Bank loan app, university ERP, TCO, and slow `t3.medium`
* **(a) [5M]** `$250k` server (`$0.60/hr`) vs. `$30.60/hr` cloud (`730 h/mo`) -> 24/7 breakeven `11.42 mo`; 12h/day `22.83 to 23.3 mo`; 4-yr crossover Year 3; cite 3 direct and 3 indirect TCO items.
* **(b) [6M]** Hybrid Cloud (KYC/keys on India hardware + public AWS festival burst) and 7 Rs (Portal -> Rehost, MySQL -> Replatform RDS, old forum -> Retire). Slow `t3.medium` at 25% CPU = exhausted CPU credits + `%st` noisy neighbor -> move to `m7i.large`.
* **(c) [4M]** Public KYC S3 bucket and unpatched EC2 = Customer (SSM Patch Manager, golden AMIs, SGs, GuardDuty); DC PSU crash = CSP.

### Q2 (CO2, 15M): 2,000-student code grader, K8s self-healing, and mixed pricing
* **(a) [5M]** `2,400 / 600 = 4` active -> 3-AZ `N+1` = `per_AZ = 2` -> **6 total instances**.
* **(b) [6M]** 12:00 PM surge (`25 s` each; 4-min EC2 boot) -> Scheduled Scaling (11:45 AM) + SQS + sandbox containers (`gVisor`/`Kata`) + Provisioned Concurrency Lambda (11:55 AM) + K8s self-healing (`kubelet -> kube-controller-manager vs. etcd -> kube-scheduler`) and HPA/VPA/CA.
* **(c) [4M]** Mixed K8s fleet: 10 steady nodes -> SP/RI (watch FinOps Compute SP Lambda `~17%` vs. EC2 `~75%` trap), 6 dinner-surge nodes -> On-Demand, overnight checkpointed batch -> Spot (90% off).

### Q3 (CO3, 15M): Multi-AZ VPC subnetting, NACL trap, endpoints, and Route 53 failover
* **(a) [5M]** 6-step CIDR audit on `172.16.0.0/16` (`S2 = 172.16.20.128/25` overlaps `S1 = 172.16.20.0/24`; `S4 = 172.16.22.0/23` = `507` AWS usable -> move `S2` to `172.16.24.0/25`) + AWS min `/28` vs. Azure/GCP `/29`.
* **(b) [6M]** Fix NACL checkout timeout (`Outbound TCP 1024-65535`), cut NAT bills with free S3 Gateway Endpoint + CloudWatch Interface Endpoint, diagnose port 3306 `Connection Refused` vs. `Timeout`.
* **(c) [4M]** Route 53 failover lower bound `(30s x 3) + 300s = 390 s` -> lower TTL to `60s` (`150s`) or front with a proxied L7 Edge LB (plus Alias or Cloudflare CNAME Flattening at apex); verify with `dig` and `curl -Iv`.
