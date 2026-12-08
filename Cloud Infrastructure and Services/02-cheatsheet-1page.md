# Cloud Infrastructure and Services — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Fri, Dec 18, 2026 · 10:00–11:30 AM · Descriptive · Tri-Cloud Parity

---

## CO1 · Cloud Foundations & Well-Architected (Weeks 01–02)
* **5 NIST Traits:** On-demand self-service · Broad network access · Resource pooling · Rapid elasticity · Measured service.
* **Service Models & Shared Responsibility:** **IaaS** (customer patches OS/runtime/app) · **PaaS** (provider patches OS/runtime; customer owns app/data) · **SaaS** (customer owns users/data) · **Serverless** (per-invocation).
* **5 Deployment Models:** Public · Private · Hybrid · Community · Multicloud. *(Cloud bursting = elasticity behavior, NOT a deployment model.)*
* **Canonical Multi-Tier Trace:** `Client → DNS → CDN/WAF → L4/L7 LB → Compute → Cache → DB + Async Queue → Telemetry`.
* **Well-Architected 6 Pillars:** Operational Excellence · Security · Reliability · Performance Efficiency · Cost Optimization · Sustainability *(pillars trade off by design—read the final discriminator word in exam stems!)*.
* **Migration 7 Rs:** Rehost · Replatform · Repurchase · Refactor · Relocate · Retain · Retire. *Cloud economics:* cheaper for spiky/variable load, dearer for flat 100%-utilized owned capacity.
* **Tri-Cloud Parity (AWS / Azure / GCP):** VM (`EC2 / VM / Compute Engine`) · Autoscale (`ASG / VMSS / MIG`) · K8s (`EKS / AKS / GKE`) · Serverless Containers (`Fargate / Container Apps / Cloud Run`) · Functions (`Lambda / Azure Functions / Cloud Run Functions`) · Network (`VPC / VNet / Global VPC`) · DNS/CDN (`Route 53 + CloudFront / Azure DNS + Front Door / Cloud DNS + Cloud CDN`).

---

## CO2 · Compute Sizing, Containers, Serverless & Pricing (Weeks 03–04)
* **Machine Families (vCPU:RAM Ratio):** General (`m7i`, 1:4) · Compute (`c7i`, 1:2) · Memory (`r7i`, 1:8+) · Storage (`i4i`, NVMe) · Accelerated (`p5`/`g5`, GPU).
* **Virtualization:** Type-1 hypervisor (bare-metal) vs Type-2; overcommitment + memory ballooning; **Affinity** (co-locate for low latency) vs **Anti-Affinity** (spread across hosts/AZs for fault tolerance).
* **N+1 AZ Sizing Formula:** For 3 AZs surviving 1 AZ loss, remaining 2 AZs must carry 100% peak load → `instances_per_AZ = ceil(active_needed / 2)`, `total = 3 * instances_per_AZ`.
* **Compute Trade-off:** **VMs** (full OS, min boot) · **Containers** (shared kernel, sec boot, dense packing) · **Serverless** (ms scale, cold starts, spiky/event-driven). Horizontal scaling requires **stateless** tiers.
* **Pricing & FinOps:** **On-Demand** (flexible) · **Savings Plans / RIs / CUDs** (1–3 yr steady-state, 20–70% off; **ISF** covers sizes in family; watch SP allocation across high-discount EC2 vs low-discount Lambda!) · **Spot / Preemptible** (up to 90% off, ~2-min reclaim → stateless/checkpointed batch only).

---

## CO3 · Cloud Networking: VPC, Filters, LB & Edge (Weeks 05–06)
* **VPC Rules:** **1 Subnet = 1 AZ** (1 AZ can hold multiple subnets). AWS reserves **5 IPs/subnet** (`usable = 2^(32-n) - 5`; `/24` = 251). **Non-overlapping CIDRs** required for Peering/VPN/TGW.
* **Public vs Private Subnet:** Public = route `0.0.0.0/0 → IGW`. Private = `0.0.0.0/0 → NAT Gateway` (NAT GW lives in public subnet!).
* **VPC Endpoints:** **Gateway Endpoint** (S3/DynamoDB — free, route-table based, eliminates NAT per-GB fees!) vs **Interface Endpoint** (PrivateLink ENI).
* **Security Group vs NACL (Memorize Cold!):**
  * **SG:** **Stateful** · **Allow-only** · **ENI/Instance-level** · Evaluates **all rules** · Can reference **other SG IDs**.
  * **NACL:** **Stateless** (must allow return ephemeral ports `1024–65535`!) · **Allow + Explicit Deny** · **Subnet-level** · **Numbered ascending first-match-wins** · **CIDRs only**.
* **LB, DNS & CDN:** **NLB (L4)** TCP/UDP ultra-low latency vs **ALB / Cloudflare (L7)** HTTP path/host routing + TLS + WAF/DDoS. **Route 53** Public vs Private Hosted Zones. **CDN** caches at edge PoPs, cuts latency & egress.
