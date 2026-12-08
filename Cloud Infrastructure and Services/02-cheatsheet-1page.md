# Cloud Infrastructure and Services — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Fri, Dec 18, 2026 · 10:00–11:30 AM · 45 Marks (3 × 15M Scenarios) · 🔥 = Faculty High-Priority

---

## CO1 · Cloud Foundations, TCO & Shared Responsibility (15M)
* **🔥 Service Models (Pizza):** **IaaS** (`EC2` — customer patches OS) · **CaaS** (`EKS/AKS/GKE`) · **PaaS** (`Beanstalk/RDS` — provider patches OS) · **FaaS** (`Lambda` — scale-to-zero) · **SaaS** (`M365` — single vs multi-tenant). *5 NIST traits:* self-service, broad access, pooling, rapid elasticity, measured service.
* **🔥 Shared Responsibility:** CSP = Security *OF* cloud; Customer = Security *IN* cloud (**Data, IAM, Endpoints ALWAYS Customer!**). Unpatched EC2 OS breach & deleted SaaS past retention = **Customer**.
* **🔥 Deployment Models ("Places to Stay"):** **Public** (hotel) · **Private** (house) · **Community** (gated society) · **Hybrid** (house + hotel for wedding) · **Multi-Cloud** (hotel chains) + Sovereign Regions. *Cloud bursting = elasticity behavior, NOT 6th model!*
* **🔥 TCO & Breakeven:** Direct (hardware, licenses, power, egress) + Indirect (downtime, staff ops, migration, slow delivery). $\text{Breakeven hrs}=\frac{\text{CapEx}}{\text{Cloud/hr}-\text{OnPrem/hr}}$ (`$250k/$30 = 8,333.3h = 11.42 mo` 24/7; `22.8–23.3 mo` 12h/day). 4-yr crossover = Year 3.
* **Supporting CO1:** Popek–Goldberg (Equivalence, Resource Control, Efficiency) · Low guest CPU + slow app = **CPU Steal (`%st`)** · Trace critical path `1,450 ms` · **6 AWS Pillars** · **7 Rs** · Tri-Cloud (`Compute Optimizer / Azure Advisor / Cloud Recommender`).

---

## CO2 · Auto-Scaling, Serverless & Purchasing Models (15M)
* **🔥 Auto-Scaling (Stateless Tier!):** `Min/Desired/Max`. **4 Policies:** **Target Tracking** (thermostat; scales out if *any* policy triggers & rounds fractional VMs UP, scales in only if *all* agree; `INSUFFICIENT_DATA` stalls!) · **Step** · **Scheduled** (calendar spikes) · **Predictive** (ML ≥1 day). **Warm-up > ramp → NO reactive policy wins** (use Scheduled/Predictive/Warm Pool/pre-baked AMI!). Watch dependency health-check cascades & Break-Fix 2.
* **🔥 Serverless (FaaS):** Scale-to-zero (`$0` idle), Firecracker microVM. **5 Limits:** cold starts, **15-min Lambda timeout**, concurrency, payload, stateless. **3 Cold-Start Fixes:** Provisioned Concurrency, slim bundles, **init outside handler**.
* **🔥 Purchasing Models:** On-Demand (0%) · RIs (1–3 yr resource units, Regional ISF) · SPs/CUDs (1–3 yr `$/hr`, 20–72%, Amortized Cost, avoid **Reservation Vacancy** on 4h/day batch, **FinOps SP Trap:** purchasing account first—don't waste on ~17% Lambda vs ~75% EC2!) · Spot (90%, 2-min reclaim, batch only) · Dedicated Hosts (BYOL).
* **Supporting CO2:** Families (`m7i` 1:4, `c7i` 1:2, `r7i` 1:8+) · `p95` planning · **3-AZ `N+1`:** `per_AZ=ceil(active/2)`, `total=3×per_AZ` (`2400/600=4 → 6`).

---

## CO3 · CIDR, Subnetting, Load Balancing, NACL & DNS (15M)
* **🔥 CIDR & Tri-Cloud Subnet Rules:** $H=32-P$, Total $=2^H$, Trad $=2^H-2$, **AWS/Azure $=2^H-5$**, **GCP $=2^H-4$** (`.0`, `.1`, second-to-last, broadcast). Mask octet $=256-\text{Total}$.
  * **Usable Counts:** `/24`=251 AWS/Az (252 GCP) · `/25`=123 · `/26`=59 · `/27`=27 · `/28`=**11 (AWS MIN!)** · `/29`=**Rejected by AWS!** (Azure=3, GCP=4) · `/30`=**Rejected by all 3 clouds!**
  * **Subnetting Rules:** Largest→smallest; check overlaps (`10.0.2.0/26` collides with `.32/27` → move to `.64/27`); size app `/24` for rolling deploys (`/28` + 12 tasks = IP Exhaustion); never overlap VPC CIDRs!
* **🔥 NACL vs. SG:** **NACL** = Stateless (**Return-Rule Trap:** allow Outbound TCP `1024–65535`!), Subnet-level, Allow+Explicit Deny, rules `1–32766` ascending first-match-wins (`* DENY`), CIDRs only, **cannot block AWS DNS (`.2`), DHCP, or IMDS**! **SG** = Stateful, ENI-level, Allow-only, all rules, SG IDs. **Tri-Cloud Trap:** **Azure NSG & GCP Firewall are STATEFUL!**
* **🔥 Load Balancing:** **ALB** (L7 HTTP/HTTPS+TLS+WAF) · **NLB** (L4 TCP/UDP, static IP, client IP) · **GWLB** (L3 GENEVE security) · **CLB** (legacy). Health checks auto-drain unhealthy targets across Multi-AZs.
* **🔥 DNS (Route 53):** Public vs Private Hosted Zones; **`Alias`** at zone apex (`CNAME` forbidden!). Policies: Simple, Weighted, Latency, Failover, Geolocation, Multivalue. **Failover $\ge (\text{Interval}\times\text{Threshold})+\text{TTL}$** (proxied L7 LB beats DNS lag!).
* **Supporting CO3:** Public (`→IGW`) vs Private (`→NAT GW`); free **S3/DynamoDB Gateway Endpoints**; **`resolve → route → reach → respond`** (`Connection refused` vs `Timeout`; `AccessDenied` vs `timeout`).
