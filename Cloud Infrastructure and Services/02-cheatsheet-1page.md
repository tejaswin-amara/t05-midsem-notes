# Cloud Infrastructure and Services — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Fri, Dec 18, 2026 · 10:00–11:30 AM · 45 Marks (3 × 15M Scenarios) · 🔥 = Faculty High-Priority

---

## CO1 · Cloud Foundations, TCO & Shared Responsibility (15M)
* **🔥 Service Models (Pizza):** **IaaS** (`EC2` — customer patches OS) · **CaaS** (`EKS/AKS/GKE`) · **PaaS** (`Beanstalk/RDS` — provider patches OS) · **FaaS** (`Lambda` — scale-to-zero) · **SaaS** (`M365` — single vs multi-tenant). *5 NIST traits:* self-service, broad access, pooling, rapid elasticity, measured service.
* **🔥 Shared Responsibility:** CSP = Security *OF* cloud (DC PSU failure, hypervisor); Customer = Security *IN* cloud (**Data, IAM, Endpoints ALWAYS Customer!** Public KYC S3 bucket, unpatched EC2 OS & deleted SaaS past retention = **Customer!**).
* **🔥 Deployment ("Places to Stay"):** **Public** (hotel) · **Private** (house) · **Community** (gated society) · **Hybrid** (house + hotel for wedding) · **Multi-Cloud** (hotel chains) + Sovereign Regions. *Cloud bursting = elasticity behavior, NOT 6th model!*
* **🔥 TCO & Breakeven:** Direct (hardware, licenses, power, egress) + Indirect (downtime, staff ops, migration, slow delivery). $\text{Breakeven hrs}=\frac{\text{CapEx}}{\text{Cloud/hr}-\text{OnPrem/hr}}$ (`$250k/$30 = 8,333.3h = 11.42 mo` 24/7; `22.8–23.3 mo` 12h/day). 4-yr crossover = Year 3.
* **Supporting CO1:** Popek–Goldberg (Equivalence, Resource Control, Efficiency) · Slow `t3.medium` at 25% CPU = **exhausted CPU credits + `%st` noisy neighbor** (move to `m7i.large`!) · Trace critical path `1,450 ms` · **6 AWS Pillars** · **7 Rs** (Portal→Rehost, MySQL→Replatform RDS, old forum→Retire) · Tri-Cloud (`Compute Optimizer / Azure Advisor / Cloud Recommender`).

---

## CO2 · Auto-Scaling, Serverless, K8s & Purchasing Models (15M)
* **🔥 Auto-Scaling & Sizing:** Placement (which cloud) vs Sizing (vCPU/RAM). `T` (burstable), `M` (1:4), `C` (1:2), `R` (1:8+). `p95` baseline; **3-AZ `N+1`:** `per_AZ=ceil(active/2)`, `total=3×per_AZ` (`2400/600=4 → 6`). **4 Policies:** **Target Tracking** (availability-first: rounds fractional VMs UP on scale-out; `INSUFFICIENT_DATA` stalls) · **Step** · **Scheduled** · **Predictive**. **Warm-up > ramp → NO reactive policy wins** (Scheduled + **SQS buffer** + Warm Pool!).
* **🔥 K8s Reconciliation & Serverless (FaaS):** K8s self-healing (`kubelet` heartbeat stops → `kube-controller-manager` compares vs `etcd` → `kube-scheduler` replaces Pods); **HPA** (Pods) / **VPA** (requests) / **Cluster Autoscaler** (nodes). Untrusted code → **gVisor/Kata**. **FaaS (Lambda):** scale-to-zero, 5 limits (cold starts, **15-min timeout**, concurrency, payload, stateless); **3 Cold-Start Fixes:** Provisioned Concurrency, slim bundles, **init outside handler**.
* **🔥 Purchasing Models (Mixed Fleet!):** 10 steady nodes → **SP/RI/CUD** (20–72%, Regional ISF, Amortized Cost; **FinOps SP Trap:** purchasing account first—don't waste on ~17% Lambda vs ~75% EC2!) · 4h dinner surge → **On-Demand** · Overnight checkpointed batch → **Spot** (90%, 2-min reclaim; avoids Reservation Vacancy!) · BYOL → **Dedicated Hosts**.

---

## CO3 · CIDR, Subnetting, Load Balancing, NACL & DNS (15M)
* **🔥 CIDR & Tri-Cloud Subnet Rules:** $H=32-P$, Total $=2^H$, Trad $=2^H-2$, **AWS/Azure $=2^H-5$**, **GCP $=2^H-4$**. Mask octet $=256-\text{Total}$.
  * `/24`=251 AWS/Az (252 GCP) · `/25`=123 · `/26`=59 · `/27`=27 · `/28`=**11 (AWS MIN!)** · `/29`=**Rejected by AWS!** (Azure=3, GCP=4) · `/30`=**Rejected by all 3!**
  * Overlap fix (`10.0.2.0/26` vs `.32/27` → move S4 to `.64/27`); `/24` for rolling deploys (`/28` + 12 tasks = IP Exhaustion); never overlap VPC CIDRs!
* **🔥 NACL vs. SG:** **NACL** = Stateless (**Return-Rule Trap:** Outbound TCP `1024–65535`!), Subnet, Allow+Deny, rules `1–32766` ascending first-match (`* DENY`), CIDRs only, **cannot block `.2` DNS/DHCP/IMDS**! **SG** = Stateful, ENI, Allow-only, SG IDs. **Tri-Cloud Trap:** **Azure NSG & GCP Firewall are STATEFUL!**
* **🔥 Load Balancing & DNS (Route 53):** **ALB** (L7+WAF) · **NLB** (L4, static IP) · **GWLB** (L3 GENEVE) · **CLB**. Route 53: Public/Private HZ; **`Alias`** at apex (`CNAME` forbidden!); Simple/Weighted/Latency/Failover/Geolocation/Multivalue. **Failover $\ge (\text{Interval}\times\text{Threshold})+\text{TTL}$** (proxied L7 LB beats DNS lag!). Free **S3/DDB Gateway Endpoints**; **`resolve → route → reach → respond`** (`Refused` vs `Timeout`; `AccessDenied` vs `timeout`).
