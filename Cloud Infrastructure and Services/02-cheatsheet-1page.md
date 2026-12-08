# Cloud Infrastructure and Services — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Fri, Dec 18, 2026 · 10:00–11:30 AM · 45 Marks (3 × 15M Scenarios) · 🔥 = Faculty High-Priority

---

## CO1 · Cloud Foundations, TCO & Shared Responsibility (15M)
* **🔥 Service Models (Pizza Analogy):** **IaaS** (`EC2` — customer patches OS/runtime/SG) · **CaaS** (`EKS/AKS/GKE` — managed K8s control plane) · **PaaS** (`Beanstalk/RDS` — provider patches OS) · **FaaS** (`Lambda` — pay/slice, scale-to-zero) · **SaaS** (`M365/CRM` — single- vs multi-tenant). *5 NIST traits:* self-service, broad access, pooling, rapid elasticity, measured service.
* **🔥 Shared Responsibility:** CSP = Security *OF* cloud (physical, hardware, hypervisor); Customer = Security *IN* cloud (**Data, IAM, Endpoints ALWAYS Customer!**). *Traps:* Unpatched EC2 OS breach = **Customer**; deleted SaaS data past retention = **Customer**.
* **🔥 Deployment Models ("Places to Stay"):** **Public** (hotel) · **Private** (own house) · **Community** (gated society — shared compliance) · **Hybrid** (house + hotel for wedding) · **Multi-Cloud** (several hotel chains) + Sovereign Regions. *Trap:* **Cloud bursting** = elasticity behavior, NOT a 6th model!
* **🔥 TCO & Breakeven:** Direct costs (hardware, licenses, power, egress) + Indirect costs (downtime, staff ops, migration, slow delivery). $\text{Breakeven hrs} = \frac{\text{CapEx}}{\text{Cloud/hr} - \text{OnPrem/hr}}$ (`$250k / $30 = 8,333.3h = 11.42 mo` 24/7; `22.8–23.3 mo` 12h/day). Cloud wins for spiky/variable loads; on-prem wins for flat 100%-utilized owned capacity.
* **Supporting CO1:** Popek–Goldberg (Equivalence, Resource Control, Efficiency) · Low guest CPU + slow app = **CPU Steal (`%st`)** / noisy neighbor · Trace critical path = $\sum\text{serial}+\max(\text{parallel})$ (`1,450 ms`) · **6 AWS Pillars** (OpEx, Sec, Rel, Perf, Cost, Sust) · **7 Rs** · Tri-Cloud (`EC2/VM/GCE`, `EKS/AKS/GKE`, `Fargate/ContainerApps/CloudRun`, `Compute Optimizer/Azure Advisor/Recommender`).

---

## CO2 · Auto-Scaling, Serverless & Purchasing Models (15M)
* **🔥 Auto-Scaling (Stateless Tier Required!):** `Min / Desired / Max`. **4 Policies:** **Target Tracking** (thermostat, e.g. CPU 50% — default) · **Step Scaling** (alarm thresholds) · **Scheduled** (known calendar events: results day/market open) · **Predictive** (ML on ≥1 day history).
  * **Golden Discriminator:** When **warm-up > ramp time**, NO reactive policy wins → use **Scheduled/Predictive scaling, Warm Pool, or pre-baked AMI**! Watch cascading dependency health-check outages + Break-Fix 2 (`max_size`/quotas, warm-up, IP exhaustion, stateful sessions).
* **🔥 Serverless Computing (FaaS):** Scales to zero (`$0` idle), Firecracker microVM, bills per invocation + GB-s. **5 Honest Limits:** **Cold starts** (worst: big pkg, heavy runtime, VPC ENI), **timeout ceiling** (15 min Lambda), concurrency cap, payload cap, stateless. **3 Cold-Start Fixes:** **Provisioned Concurrency**, smaller packages, **init DB/SDK outside handler**.
* **🔥 Purchasing Models:** **On-Demand** (0% off, flexible) · **RIs** (1–3 yr resource units, Regional ISF) · **Savings Plans / GCP CUDs** (1–3 yr `$/hr` spend, 20–72% off; avoid **Reservation Vacancy** on 4 hr/day batch!; **Amortized Cost**; **FinOps Trap:** Compute SP hits purchasing account first — don't waste on ~17% Lambda vs ~75% EC2!) · **Spot** (up to 90% off, ~2-min reclaim → stateless checkpointed batch only!) · **Dedicated Hosts** (BYOL/compliance).
* **Supporting CO2:** Families (`m7i` 1:4, `c7i` 1:2, `r7i` 1:8+, `i4i` NVMe, `p5/g5` GPU) · `p95` capacity planning · **3-AZ `N+1`:** `per_AZ = ceil(active/2)`, `total = 3×per_AZ` (`2400/600=4 → 6`).

---

## CO3 · CIDR, Subnetting, Load Balancing, NACL & DNS (15M)
* **🔥 CIDR & Subnetting Math:** $H = 32 - P$, Total $= 2^H$, Trad. Usable $= 2^H - 2$, **AWS Usable $= 2^H - 5$** (reserves `.0` net, `.1` router, `.2` DNS, `.3` future, broadcast!). Mask last octet $= 256 - \text{Total}$.
  * **Quick Table:** `/24` = 256 (**251** AWS) · `/25` = 128 (**123**) · `/26` = 64 (**59**) · `/27` = 32 (**27**) · `/28` = 16 (**11**) · `/29` = 8 (**3**) · `/30` = 4 (**unusable in AWS!**).
  * **Subnetting Rules:** Sort **largest→smallest**; verify zero overlap (`10.0.2.0/26` `.0–.63` collides with `10.0.2.32/27` → move to `.64/27`); size app subnets `/24` for rolling deploys (`/28` with 12 tasks = **IP Exhaustion**); **never overlap VPC CIDRs**!
* **🔥 NACL vs. Security Group:**
  * **NACL:** **Stateless** (**Return-Rule Trap:** browser ephemeral port `1024–65535` requires `Outbound ALLOW TCP 1024–65535`!) · Subnet-level · **Allow + Explicit Deny** · Ascending rule numbers (**first match wins**, `* DENY` at bottom; default=Allow all, custom=Deny all) · CIDRs only.
  * **SG:** **Stateful** · ENI-level · **Allow-only** · All rules evaluated · Accepts **SG IDs**. **Tri-Cloud Trap:** **Azure NSG & GCP Firewall are STATEFUL!**
* **🔥 Load Balancing (4 Types):** **ALB** (L7 HTTP/HTTPS path/host/header + TLS + WAF) · **NLB** (L4 TCP/UDP, static IP, preserves client IP) · **GWLB** (L3 GENEVE security appliances) · **CLB** (legacy). **Health Checks** (TCP or HTTP `/health`) auto-drain unhealthy targets across Multi-AZ Target Groups.
* **🔥 DNS (Route 53):** Public vs Private Hosted Zones; **`Alias`** works at zone apex (where `CNAME` is forbidden!). **Policies:** Simple · Weighted (canary) · Latency · **Failover** (Primary/Secondary + Health Check) · Geolocation · Multivalue. **Worst-Case Failover Lower Bound:** $\ge (\text{Interval} \times \text{Threshold}) + \text{TTL}$ (proxied L7 LB beats DNS cache lag!).
* **Supporting CO3:** Public (`→ IGW`) vs Private (`→ NAT GW` in public subnet); **S3/DynamoDB Gateway Endpoint** = `$0` NAT fee; **`resolve → route → reach → respond`** (`Connection refused` vs `Timeout`; `AccessDenied` vs `timeout`).
