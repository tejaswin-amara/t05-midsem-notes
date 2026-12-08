# Cloud Infrastructure and Services — Final Mid-Semester Master Study Guide

> **Standalone Study Guarantee:** Self-contained exam preparation guide covering **100% of Modules M1–M3 (CO1–CO3)** for the **Fri, Dec 18, 2026 Mid-Term Examination** (90 minutes · 45 marks · 3 × 15-mark scenario questions). Grounded in ALL CIS notebook sources including uploaded **`CO1_Cloud_Foundations-Notes (1).pdf`**, **`CO1_Cloud_Foundations Updated (2).pptx`**, **`CO 3 PPT -updated.pptx`**, **`Handout-CDIS (7).pdf`**, KLEF CDIS SLM, AWS Well-Architected Framework, SAA-C03 / CLF-C02, CompTIA Cloud+, *Cloud FinOps*, and Cloudflare Load Balancing Docs.

---

# CO1 · Module M1: Cloud Foundations, Virtualization & Architecture Frameworks (Weeks 01–02)

## 1. NIST Traits, Service Models, Deployment Models & Virtualization

* **NIST SP 800-145 Five Characteristics:** On-demand self-service · Broad network access · Resource pooling (multitenancy) · Rapid elasticity · Measured service.
* **Service Models & Shared Responsibility:**
  * **IaaS** (*EC2*): Provider secures *of* the cloud (physical, hardware, hypervisor); Customer owns OS patching, runtime, SG/firewall, app, data. *(Exam Trap: Unpatched EC2 OS breach = 100% Customer fault!)*
  * **PaaS** (*RDS, Elastic Beanstalk*): Provider also patches OS & runtime; Customer owns app, config, IAM, data.
  * **SaaS**: Single-tenant (higher cost, strong isolation, custom upgrades) vs **Multi-tenant** (lower cost, shared infra, vendor-controlled upgrades). Recovering employee-deleted SaaS data past vendor retention = **Customer responsibility**.
  * **FaaS / Serverless:** Servers still exist, but provisioning, patching, and idle scaling-to-zero are fully abstracted.
* **Five Deployment Models:** Public · Private · Hybrid · Community · Multicloud. *(Can an org be both hybrid and multicloud? Yes! **Cloud bursting** is an elasticity behavior, NOT a deployment model.)*
* **Virtualization & Popek–Goldberg Properties:**
  * **Popek & Goldberg's 3 VMM Properties (1974):** (1) **Equivalence** (identical behavior to bare hardware), (2) **Resource Control / Safety** (VMM retains full control of physical resources), (3) **Efficiency** (dominant subset of instructions execute natively without VMM trap).
  * **Evolution:** `IBM CP-40` → x86 **hardware-assisted virtualization** (Intel VT-x / AMD-V solved non-virtualizable x86 instructions) → **Containers** (shared kernel, namespaces/cgroups) → **Firecracker microVMs** (VM isolation at container startup speed for Lambda/Fargate).

## 2. Multi-Tier Trace, Observability, TCO/ROI & Well-Architected

```text
Client ──► DNS (Route 53) ──► Edge CDN + WAF (CloudFront / Cloudflare) ──► L4/L7 LB
       ──► Compute (EC2 ASG / EKS / Fargate / Lambda) ──► Cache (Redis) ──► DB (RDS Multi-AZ) + Queue (SQS)
```

* **Distributed Tracing Primitives (CO1 Notes):** **Trace** (entire end-to-end request journey across services), **Span** (one timed unit of work inside a service), **Trace ID** (propagated across all tiers via W3C `traceparent` header), **Parent Span ID** (links child calls into a call tree to pinpoint the **critical path**).
* **TCO vs. ROI:** **TCO (Total Cost of Ownership)** = all **direct** (hardware, cloud compute/storage, licenses) + **indirect** (power/cooling, rack space, admin labor, downtime) costs over lifecycle. **ROI** = $(\text{Net Benefit} / \text{Investment}) \times 100\%$.
* **AWS Well-Architected 6 Pillars (vs. Azure 5 Pillars):** Operational Excellence · Security · Reliability · Performance Efficiency · Cost Optimization · Sustainability. Pillars intentionally trade off—always obey the final discriminator in an exam stem.
* **Migration 7 Rs:** Rehost · Replatform · Repurchase · Refactor · Relocate · Retain · Retire. *Cloud Economics:* cheaper for variable/spiky loads, dearer for flat 100%-utilized owned capacity.

### Tri-Cloud Equivalence Table (M1–M3 Primitives)

| Primitive | AWS | Microsoft Azure | Google Cloud (GCP) |
| :--- | :--- | :--- | :--- |
| **VMs / Autoscale** | EC2 / ASG | Virtual Machines / VMSS | Compute Engine / MIG |
| **K8s / Serverless Cont.** | EKS / ECS Fargate | AKS / Container Apps | GKE / Cloud Run |
| **Functions** | Lambda | Azure Functions | Cloud Run Functions |
| **Virtual Network** | VPC (Regional) | VNet (Regional) | VPC (**Global**) |
| **L4 / L7 Load Balancer** | NLB / ALB | Azure Load Balancer / App Gateway | Network LB / Application LB |
| **DNS / CDN** | Route 53 / CloudFront | Azure DNS / Front Door & CDN | Cloud DNS / Cloud CDN |
| **Dedicated Private Link** | Direct Connect | ExpressRoute | Cloud Interconnect |

---

# CO2 · Module M2: Compute Sizing, Containers, Serverless & FinOps (Weeks 03–04)

* **Machine Families (vCPU:RAM):** General (`m7i`, 1:4) · Compute (`c7i`, 1:2) · Memory (`r7i`, 1:8+) · Storage (`i4i`, NVMe) · Accelerated (`p5`/`g5`, GPU).
* **Virtualization & Placement:** Type-1 bare-metal hypervisor; overcommitment + **memory ballooning**; **Affinity** (co-locate for low latency) vs. **Anti-Affinity** (spread across hosts/AZs for HA).
* **N+1 AZ Sizing Arithmetic:** For 3 AZs surviving 1 full AZ failure, remaining 2 AZs must carry 100% peak load → `per_AZ = ceil(active_needed / 2)`, `total = 3 × per_AZ`. *(Example: 2,400 RPS / 600 RPS per `c7i.xlarge` = 4 active → 2/AZ → **6 total**).*
* **Serverless Honestly (SLM):** Scales to zero & bills per invocation, **but** faces **cold starts** (worst for large packages, heavy runtimes, VPC ENI init), execution ceilings, concurrency limits, payload limits, and no local state. *Mitigations:* **Provisioned concurrency**, smaller packages, moving SDK/DB client initialization **outside the handler**.
* **Pricing & FinOps:** On-Demand vs. **Savings Plans / RIs / CUDs** (1–3 yr, 20–70% off, Instance Size Flexibility; **FinOps Trap:** Compute SP applies to its purchasing account first—can get consumed by low-discount Lambda ~17% instead of high-discount EC2 up to 75% in another account!) vs. **Spot / Preemptible** (up to 90% off, ~2-min reclaim → stateless checkpointed batch only).

---

# CO3 · Module M3: Cloud Networking — VPC, Filtering, LB & Diagnostics (Weeks 05–06)

## 1. VPC CIDR Rules, Gateways & VPC Endpoints

* **1 Subnet = 1 AZ** (span ≥2 AZs for HA). **AWS reserves 5 IPs per subnet** (`.0` net, `.1` router, `.2` DNS, `.3` future, `.255` broadcast) → usable = $2^{32-n} - 5$ (`/24` = **251**, `/25` = **123**, `/26` = **59**, `/27` = **27**, `/28` = **11**).
* **Non-Overlapping CIDRs:** Two orgs both using `10.0.0.0/16` **cannot** route over VPN/Peering/TGW without re-addressing, NAT translation, or PrivateLink.
* **Public vs. Private Subnet:** Public routes `0.0.0.0/0 → IGW`. Private routes `0.0.0.0/0 → NAT Gateway` (NAT GW sits in a public subnet!).
* **VPC Endpoints (Security + Cost Control!):** **S3/DynamoDB Gateway Endpoint** = free route-table entry keeping same-Region traffic off NAT Gateways ($0 NAT per-GB processing fee!). **Interface Endpoint (PrivateLink)** = private ENI for other AWS/SaaS APIs.

## 2. Cloud Filtering & The Tri-Cloud Trap (`CO 3 PPT -updated.pptx`)

| Cloud & Control | State Behaviour | Scope / Rule Mechanics |
| :--- | :--- | :--- |
| **AWS Security Group (SG)** | **Stateful** (auto-allows return) | **ENI/instance-level**; **Allow-only**; evaluates **all rules**; accepts CIDR or **other SG IDs** |
| **AWS Network ACL (NACL)** | **Stateless** (**Return-Rule Trap!**) | **Subnet-level**; **Allow + Explicit Deny**; ascending **first-match-wins**; **CIDRs only** |
| **Azure NSG** | **Stateful** | Subnet and/or NIC; priority-based Allow/Deny *(NOT a stateless NACL equivalent!)* |
| **GCP VPC Firewall Rules** | **Stateful** | VM interfaces via network tags / service accounts *(NOT a stateless NACL equivalent!)* |
| **Centralized / Org Firewalls** | Stateful / Policy | AWS Network Firewall · Azure Firewall · GCP Hierarchical Firewall Policies |

* **The Return-Rule Trap (`CO 3 PPT`):** Browser `198.51.100.25:51514` connects to Web Server `10.40.1.20:443`. A stateless NACL allowing only Inbound TCP 443 + Outbound TCP 443 **drops the reply to port `51514`** → checkout timeout! *Fix:* Allow **Outbound TCP `1024–65535` (ephemeral ports)** on the NACL.

## 3. Load Balancing, DNS Failover Lower Bound & Diagnostics (`resolve → route → reach → respond`)

* **DNS Failover Lower Bound (Session 10 & Cloudflare Docs):**
  $$\text{Worst-Case DNS Failover Time} \ge (\text{Health Check Interval} \times \text{Unhealthy Threshold}) + \text{DNS Record TTL}$$
  *(Example: 30 s interval × 3 retries + 300 s TTL = **390 s minimum**, or longer if downstream resolvers ignore short TTLs! Proxied L7 Load Balancers keep the edge IP constant and eliminate DNS-cache failover lag.)*
* **Four-Step Diagnostic Order:**
  1. **Resolve:** `nslookup` / `dig` from a **client** (check Public vs Private Hosted Zones & cached TTL).
  2. **Route:** Verify route tables (IGW / NAT / Endpoint / Peering; zero overlapping CIDRs).
  3. **Reach:** **Key Cloud+ Rule:** *"Connection refused means you arrived and were told no [app/port closed]; timeout means nothing answered [SG/NACL/route black hole]!"* Inspect **VPC Flow Logs** (`ACCEPT`/`REJECT`) and **AWS Reachability Analyzer**.
  4. **Respond:** Check HTTP/API response *(e.g., `aws s3 ls` **`AccessDenied`** = IAM/bucket policy fault; **`timeout`** = network/route/SG/NACL/endpoint fault!).*

---

# KL University Official Solved Scenario Bank (CO1–CO3 · 3 × 15M Blueprint)

### Q1 · CO1 Solved Scenarios (`CO1_Cloud_Foundations-Notes (1).pdf`)
1. **Breakeven CapEx vs. Cloud:** Server CapEx `$250,000` + `$0.60/hr` power/maint vs Cloud `$30.60/hr` (`730 hrs/mo`):
   * **(a) 24h/day:** Net premium = `$30.60 - $0.60 = $30.00/hr` $\implies \frac{250,000}{30} = \mathbf{8,333.3\text{ hrs}} = \mathbf{11.42\text{ months}}$.
   * **(b) 12h/day (cloud stopped 12h/day):** `365 active hrs/mo` → $\mathbf{22.83\text{ months}}$ (or if on-prem burns `$14.40/day` 24/7 vs cloud `$367.20/day` for 12h, net `$352.80/day` → `708.6 days ≈ 23.3 months`).
2. **4-Year TCO Crossover:** On-prem `$1.2M/yr` vs Cloud `$0.9M/yr + $0.6M` migration: Yr1 `$1.2M vs $1.5M` · Yr2 `$2.4M vs $2.4M` (breakeven) · **Yr3 `$3.6M vs $3.3M` (Cloud cheaper in Year 3!)** · Yr4 `$4.8M vs $4.2M`.
3. **Distributed Trace Critical Path:** Gateway `120 ms` → Order `180 ms` → Parallel `{Payment 900 ms, Inventory 350 ms}` → DB `250 ms`:
   * End-to-end = $120 + 180 + \max(900, 350) + 250 = \mathbf{1,450\text{ ms}}$; critical path = **`Gateway → Order → Payment → DB`**.
4. **EC2 Unpatched OS Compromise:** Customer responsibility on IaaS; 4 controls: SSM Patch Manager, immutable golden AMIs, least-privilege SGs (no public SSH), Inspector + GuardDuty.

### Q2 · CO2 Solved Scenario (15M): *"Break-Fix 2 — It Will Not Scale"* + FinOps SP Trap (`Handout-CDIS` Session 8)
*Scenario:* A flash-sale API peaking at `2,400 RPS` (`c7i.xlarge` handles `600 RPS` at 70% CPU) must survive losing 1 full AZ across 3 AZs. During the sale, the ASG stalls at 2 instances despite 95% CPU, a Lambda payment webhook spikes latency on cold bursts, and a newly purchased Compute Savings Plan only saves 17% instead of 70%.
* **(a) [5M · BTL3] 3-AZ N+1 Sizing Arithmetic:** Active needed = `ceil(2400 / 600) = 4`; surviving 1 AZ failure means 2 remaining AZs carry all 4 → `per_AZ = ceil(4 / 2) = 2` → **6 total instances** (`3 × 2`).
* **(b) [6M · BTL4] Break-Fix 2 Diagnosis ("It Will Not Scale"):** Audit 5 evidence dimensions: (1) **ASG `max_size` / AWS vCPU quota ceiling** capping fleet at 2, (2) **Instance warm-up / cooldown** too long for sudden bursts, (3) **Subnet IP exhaustion** preventing launches in an AZ, (4) **Stateful local sessions** preventing horizontal scale-out (externalize to Redis), (5) **Lambda cold starts** → enable provisioned concurrency, shrink bundle, move DB/SDK init outside handler.
* **(c) [4M · BTL5] FinOps Savings Plan & Spot Fix:** Move the Compute SP to a dedicated payer/EC2 account so it covers high-discount steady-state EC2 (up to 75% off) before low-discount Lambda (~17% off); offload asynchronous post-sale invoice/analytics batch jobs to **Spot instances** (up to 90% off, checkpointed for 2-min reclaim).

### Q3 · CO3 Solved Scenarios (`CO 3 PPT -updated.pptx`)
1. **CIDR Overlap Check (`10.0.0.0/16`):** S1 `10.0.1.0/25` (`.0–.127`, 123 usable), S2 `10.0.1.128/25` (`.128–.255`), S3 `10.0.2.0/26` (`.0–.63`, 59 usable), S4 `10.0.2.32/27` (`.32–.63`) → **S3 & S4 OVERLAP!** Fix: move S4 to `10.0.2.64/27`.
2. **500 GB/mo S3 Reads + Checkout NACL Timeout + DB Isolation:**
   * 2-AZ VPC (`10.40.1.0/24`, `10.40.2.0/24` Public ALB+NAT; `10.40.11.0/24`, `10.40.12.0/24` Private App; `10.40.21.0/24`, `10.40.22.0/24` Private DB).
   * Attach free **S3 Gateway VPC Endpoint** to private route tables ($0 NAT data-processing fee).
   * Fix NACL checkout timeout by allowing **Outbound TCP `1024–65535`** (stateless return-rule trap); chain DB SG inbound strictly from `App-SG` ID; note that Azure NSGs and GCP VPC Firewalls are stateful (not stateless NACL clones).
