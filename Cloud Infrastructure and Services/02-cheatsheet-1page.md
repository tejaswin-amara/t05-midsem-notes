# Cloud Infrastructure and Services — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Fri, Dec 18, 2026 · 10:00–11:30 AM · 45 Marks (3 × 15M Scenarios) · Tri-Cloud Parity

---

## CO1 · Cloud Foundations, Virtualization & Architecture (15M)
* **NIST 5 Traits:** On-demand self-service · Broad network access · Resource pooling · Rapid elasticity · Measured service.
* **Responsibility & Models:** **IaaS** (unpatched EC2 OS = Customer fault!) · **PaaS** (provider patches OS/runtime) · **SaaS** (deleted data past retention = Customer; single- vs multi-tenant) · **FaaS** (servers abstracted). **5 Deployment Models:** Public, Private, Hybrid, Community, Multicloud *(cloud bursting = elasticity behavior)*.
* **Popek–Goldberg 3 VMM Properties:** **Equivalence · Resource Control · Efficiency**. Timeline: `IBM CP-40 → x86 VT-x/AMD-V → Containers → Firecracker microVMs`.
* **Trace & TCO:** `trace` / `span` / `trace ID` / `parent span ID` → parallel critical path $= \sum\text{serial} + \max(\text{parallel})$. **TCO** = direct + indirect costs; **ROI** = Net Benefit / Investment. **6 AWS Pillars** (Azure has 5): OpEx, Sec, Rel, Perf, Cost, Sust (trade off!). **7 Rs:** Rehost, Replatform, Repurchase, Refactor, Relocate, Retain, Retire.
* **Tri-Cloud Parity (AWS / Azure / GCP):** `EC2 / VM / Compute Engine` · `EKS / AKS / GKE` · `Fargate / Container Apps / Cloud Run` · `Lambda / Azure Func / Cloud Run Func` · `VPC / VNet / Global VPC` · `NLB+ALB / Azure LB+AppGW / NetLB+AppLB` · `Route53+CF / AzureDNS+FrontDoor / CloudDNS+CDN` · `DirectConnect / ExpressRoute / Interconnect`.

---

## CO2 · Compute Sizing, Containers, Serverless & FinOps (15M)
* **Families (vCPU:RAM):** `m7i` (1:4) · `c7i` (1:2) · `r7i` (1:8+) · `i4i` (NVMe) · `p5/g5` (GPU). **Affinity** (latency) vs **Anti-Affinity** (HA); **memory ballooning** reclaims idle guest RAM.
* **3-AZ N+1 Sizing:** `per_AZ = ceil(active_needed / 2)`, `total = 3 × per_AZ`. Horizontal scaling needs **stateless** tiers.
* **Break-Fix 2 ("It Will Not Scale"):** Check ASG `max_size`/vCPU quotas · warm-up/cooldown · subnet IP exhaustion · stateful sessions. **Serverless Cold Starts:** fix with provisioned concurrency, slim packages, init outside handler.
* **Pricing & FinOps:** On-Demand vs **SP/RI/CUD** (20–70%, ISF; **Trap:** SP hits purchasing account first—don't waste on ~17% Lambda instead of ~75% EC2!) vs **Spot** (90%, 2-min reclaim, batch only).

---

## CO3 · Cloud Networking, Filtering & Diagnostics (15M)
* **VPC Math:** **1 Subnet = 1 AZ** · **AWS reserves 5 IPs/subnet** (`usable = 2^(32-n)-5`: `/24`=251, `/25`=123, `/26`=59, `/27`=27, `/28`=11). **Non-overlapping CIDRs** mandatory for VPN/Peering/TGW!
* **Subnets & Endpoints:** Public = `0.0.0.0/0 → IGW`; Private = `0.0.0.0/0 → NAT GW` (in public subnet). **S3/DynamoDB Gateway Endpoint** = free private route, eliminates NAT per-GB fees!
* **SG vs NACL + Tri-Cloud Caveat:**
  * **AWS SG:** **Stateful** · Allow-only · ENI-level · All rules · Accepts SG IDs.
  * **AWS NACL:** **Stateless** (**Return-Rule Trap:** allow Outbound TCP **`1024–65535`**!) · Allow + **Explicit Deny** · Subnet-level · Ascending first-match · CIDRs only.
  * **Trap:** **Azure NSG** and **GCP VPC Firewall** are **STATEFUL** (NOT direct equivalents of AWS stateless NACLs!).
* **DNS Failover & Diagnostics (`resolve → route → reach → respond`):** $\text{Failover} \ge (\text{HC Interval}\times\text{Threshold})+\text{TTL}$ (proxied L7 LB avoids DNS-cache lag). **`Connection refused`** = arrived & rejected; **`Timeout`** = dropped silently (SG/NACL/route). `aws s3 ls`: **`AccessDenied`** = IAM/policy; **`timeout`** = network/endpoint. Use **VPC Flow Logs**, **Reachability Analyzer**, client `nslookup`/`dig`.
