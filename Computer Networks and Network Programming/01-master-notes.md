# Computer Networks and Network Programming — Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Who This Guide Is Written For:** Anyone starting from absolute zero. Every single concept from the official KL University Course Handout (**Modules M1–M3 / Weeks 01–08**), Network Studio SLM, and uploaded scenario banks is explained in plain English with everyday analogies, native GitHub **Mermaid & ASCII visuals**, whiteboard-style worked calculations, and full **15-mark scenario playbooks** for the **Wed, Dec 16, 2026 Mid-Term Examination** (90 min · 45 marks · 3 × 15M).

---

## Handout Module-to-Section Coverage Map (100% of Mid-Sem Syllabus)

| Handout Module & Weeks | CO | Official Handout Topics Covered | Where to Study Below |
| :--- | :--- | :--- | :--- |
| **M1** (Weeks 01–02) | CO1 | OSI vs. TCP/IP, encapsulation & header overhead, MTU & silent black holes (*1.2 MB transfer*), 4-term delay equation, min-cut throughput, 3-point captures, utilization, M/M/1 knee & where M/M/1 lies, Little's Law, BDP, jitter & percentiles (`p50`/`p95`/`p99`), bufferbloat (*green dashboard*) & AQM (`RED`/`CoDel`/`FQ-CoDel`), CNNP vs. CDIS vs. SDSR | [CO1 · Sections 1–3](#co1--module-1-the-network-as-a-measured-system-15-marks) |
| **M2** (Weeks 04–07) | CO2 | Sockets as syscalls, `listen()` SYN/Accept queues, 6 network code bugs, Server vs. Network Timeout PBQ (*"service fine until it wasn't"*), framing, HTTP/1.1 & RTT, DNS diagnosis & LB (*"failover that took a day"*), C10K (`thread`, `select`, `poll`, `epoll`/`kqueue` LT vs. ET, backpressure, timeouts), UDP vs. TCP, 32-bit seq wrap, `rwnd`, Jacobson/Karels RTO (RFC 6298) & Karn's rule, `TIME_WAIT`, Nagle+Delayed ACK, Oct 1986 collapse, Slow Start, AIMD, Fast Retransmit/Recovery, Mathis & RTT unfairness, Window Scale (RFC 7323 — *"13 Mbit/s"*), *"upgrade that made it slower"*, CUBIC, BBR, ECN, TLS 1.3 (cert chain, SNI, ALPN), CO2 1 MB Interop Gate | [CO2 · Sections 1–4](#co2--module-2-being-the-stack-15-marks) |
| **M3** (Weeks 03 & 08) | CO3 | IPv4 CIDR/prefix arithmetic, VLSM (+60% growth), summarization (*"summary that was never advertised"* + `Null0`), RFC1918/special IPs, IPv6 (`/48→/64`, compression, NDP), DHCPv4 DORA + relay + no-IP fault order, DNS zones, Control vs. Data plane, LPM, ARP across L2/L3, DV count-to-infinity + 3 mitigations vs. OSPF (RFC 2328, <5s convergence), Route selection (LPM → AD → Metric), NAT/PAT, FHRP (HSRP/VRRP), BGP policy routing (dual uplink), Overlays & tunnel MTU, Merger collision, Cloud VPC | [CO3 · Sections 1–2](#co3--module-3-addressing-routing--internetworking-15-marks) |

---

# CO1 · Module 1: The Network as a Measured System (15 Marks)

## 1. Layering, Encapsulation & MTU (The Russian Nesting Envelope Analogy)

```text
┌──────────────┬──────────────┬──────────────┬─────────────────────────┬─────────┐
│ Eth Hdr 14 B │ IPv4 Hdr 20B │ TCP Hdr 20 B │  App Data (<= 1460 B)   │ FCS 4 B │
└──────────────┴──────────────┴──────────────┴─────────────────────────┴─────────┘
               ◄────────────── Standard 1500 B Ethernet MTU ───────────►
               Total header/trailer overhead per packet = 14 + 20 + 20 + 4 = 58 B
```

* **OSI (7 Layers) vs. TCP/IP (4 Layers):** TCP/IP is operational reality; OSI clarifies diagnostic boundaries (*L2 switch* vs. *L3 router*).
* **Silent MTU Black Hole (*SLM: "The transfer that stopped at 1.2 MB"*):** Oversized packet with `DF=1` dropped when a firewall blocks ICMP *"Fragmentation Needed"* → tiny handshakes pass, bulk data freezes silently!
* **Course Boundaries:** **CNNP** owns the real protocol stack, sockets, campus routing, and timing budgets; **CDIS** owns cloud abstractions (VPC, ALB, Route 53); **SDSR** owns distributed systems at scale.

## 2. Where Does Time Go? The 4-Term Delay Equation & Min-Cut Throughput

```mermaid
flowchart LR
    P["1. Processing Delay (d_proc)<br/>Header lookup (us)"] --> Q["2. Queueing Delay (d_queue)<br/>Waiting in buffer!<br/>(ONLY stochastic term)"]
    Q --> T["3. Transmission Delay (d_trans = L / R)<br/>Packet bits L ÷ Link rate R"]
    T --> Pr["4. Propagation Delay (d_prop = dist / s)<br/>Distance ÷ Speed (fiber ≈ 2×10⁸ m/s)"]
```

$$d_{\text{total}} = \sum_{\text{hops}} \left(d_{\text{proc}} + d_{\text{queue}} + \frac{L}{R} + \frac{\text{dist}}{s}\right)$$

* **Throughput = Bottleneck Min-Cut ($\min_i R_i$):** Maximum path flow equals the narrowest link, never the average.
* **Three-Point Packet Captures:** Tapping at **(1) Host**, **(2) Switch Trunk** (adds VLAN tag; MACs unchanged), and **(3) After Router** (Src/Dst MAC rewritten, IP TTL−1, checksum recomputed) isolates hop-level faults.

## 3. Queueing, Little's Law, The M/M/1 Knee, BDP & Bufferbloat (+ AQM Fix)

* **Little's Law ($L = \lambda W$):** Average items in system = arrival rate × residence time (applies to router queues, web servers, and TCP pipes).
* **M/M/1 Queueing Knee ($\rho = \lambda/\mu$):** $W_q = \frac{\rho}{1-\rho}\cdot\frac{1}{\mu}$. Hits **knee near $\rho \approx 0.80$**; at $\rho = 0.95$, queueing delay is **$19\times$** that at $\rho = 0.50$. Real bursty traffic deviates from M/M/1 → always measure **`p50` / `p95` / `p99`** and **jitter (`p99 - p50`)**.
* **BDP = Bandwidth × RTT:** Bytes in flight needed to fill the pipe (`100 Mbps × 40 ms = 500 KB`).
* **Bufferbloat (*"The dashboard that was green all night"*) & AQM Fix:** A 200-packet (1500 B) buffer on a 10 Mbit/s link creates $\frac{200\times 1500\times 8}{10\times 10^6} = \mathbf{240\text{ ms}}$ standing delay at **`0.00%` loss** and 96% line rate! **Real Fix (SLM):** **Active Queue Management (`RED`, `CoDel`, `FQ-CoDel`)** — NOT adding buffer memory!

---

# CO2 · Module 2: Being the Stack — Sockets, HTTP, DNS, Concurrency, TCP & TLS (15 Marks)

## 1. POSIX Sockets, `listen()` Queues, Framing & Server vs. Network Timeout PBQ

```mermaid
flowchart LR
    S["socket()"] --> B["bind()"] --> L["listen(fd, backlog)<br/>SYN Queue + Accept Queue"] --> A["accept()"] --> RW["recv() / send() loop"] --> C["close()"]
```

* **Framing & 6 Bugs:** TCP is a byte stream (`1 send ≠ 1 recv`) → needs fixed, delimiter, or length-prefixed framing. Handle: partial `read()`/`write()` loops, framing, `EAGAIN`/`EWOULDBLOCK`, `SIGPIPE`/`EPIPE`, half-close (`SHUT_WR`), and timeouts/deadlines.
* **SLM PBQ (`N+98`) & *"The Service That Was Fine Until It Wasn't"*:** When users hit intermittent timeouts while server CPU, RAM, and app error logs look normal, isolate server vs. network faults with **3 checks**:
  1. **Simultaneous client + server packet capture:** SYN arrives + SYN-ACK sent but missing at client = return-path drop; handshake finishes + no data = server fault.
  2. **Accept-queue & `listen-overflow` counters (`ss -lnt`):** Discarded completed handshakes look identical to packet loss from the client!
  3. **Firewall/NAT connection-tracking (`conntrack`) table utilization:** A full table drops *new* connections while existing ones continue undisturbed!

## 2. HTTP/1.1, DNS Diagnosis & Surviving 10,000 Connections (C10K)

* **HTTP/1.1 & DNS Failover (*"The Failover That Took a Day"*):** DNS caching / ignored short TTLs keep 40% of clients hitting dead IPs for hours → **proxied L7 Load Balancers** (Cloudflare / ALB) eliminate DNS-cache failover lag!
* **C10K:** Thread-per-connection (stack RAM/context-switch collapse) → `select()` ($O(N)$, hard `FD_SETSIZE=1024`) → `poll()` ($O(N)$, no 1024 cap) → **`epoll()` / `kqueue()`** ($O(1)$ ready list; **LT** re-fires vs. **ET** non-blocking drain to `EAGAIN` + **backpressure**).

## 3. TCP Reliability, State Machine, RTO, Congestion Control & Modern Signals

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> SYN_SENT: Active connect (send SYN)
    SYN_SENT --> ESTABLISHED: recv SYN+ACK / send ACK
    ESTABLISHED --> FIN_WAIT_1: Active close (send FIN)
    FIN_WAIT_1 --> FIN_WAIT_2: recv ACK
    FIN_WAIT_2 --> TIME_WAIT: recv FIN / send ACK
    TIME_WAIT --> CLOSED: wait 2 × MSL
```

* **TCP Mechanics:** 32-bit sequence wrap mod $2^{32}$, `rwnd` flow control, **`TIME_WAIT` ($2\times\text{MSL}$)** absorbing stray duplicates & final ACK loss.
* **Jacobson/Karels RTO (RFC 6298) & Karn's Rule:** $\text{SRTT}=\frac{7}{8}\text{SRTT}+\frac{1}{8}R$, $\text{RTTVAR}=\frac{3}{4}\text{RTTVAR}+\frac{1}{4}|\text{SRTT}-R|$, $\text{RTO}=\text{SRTT}+\max(G, 4\cdot\text{RTTVAR})$ (`100/20/10/140 → 105 / 25 / 205 ms`). Karn's rule skips RTT updates on retransmissions. Nagle + Delayed ACK stalls small writes (`TCP_NODELAY`).
* **Window Scale (RFC 7323 — *"The Transfer That Ran at Exactly 13 Mbit/s"*):** Negotiated **ONLY in the initial SYN**! Unscaled 16-bit max `65,535 B` on a 1 Gbit/s (40 ms RTT) path caps throughput at **`13.11 Mbit/s`** (`12.48 Mbit/s` at 42 ms) vs. `5 MB` BDP!
* ***"The Upgrade That Made It Slower"*:** Upgrading hardware/config with oversized router buffers (triggering bufferbloat), enabling Nagle alongside Delayed ACK, or adding an overlay tunnel without adjusting MTU/MSS can drop effective throughput and spike `p99` latency!
* **Congestion Control (Oct 1986 Collapse):** $\min(\text{cwnd}, \text{rwnd})$; Slow Start → **AIMD** (+1 MSS/RTT, ×0.5 on loss) + 3-dup-ACK Fast Retransmit/Fast Recovery. **Mathis** $\propto \frac{\text{MSS}}{\text{RTT}\sqrt{p}}$ (exposes **RTT unfairness**: 10 ms flow takes ~10× BW of 100 ms flow!). **CUBIC** (high-BDP cubic curve), **BBR** (BW & min-RTT pacing), **ECN** (mark before drop).

## 4. TLS 1.3 & The CO2 1 MB Interop Gate

* **TLS 1.3 (RFC 8446):** **1-RTT handshake** (0-RTT has replay risk), mandatory forward secrecy, **SNI**, **ALPN** (`h2`/`http/1.1`), cert validation (chain to Root CA, validity dates, hostname/SAN).
* **CO2 Interop Gate:** 1 MB bidirectional transfer against an unmodified Linux kernel TCP peer over an impaired link (injected delay & loss).

---

# CO3 · Module 3: Addressing, Routing & Internetworking (15 Marks)

## 1. CIDR, VLSM (+60% Growth), Summarization, IPv6, DHCP & DNS Zones

* **VLSM & Summarization:** Apply growth first (`+60%` = $\lceil\text{hosts}\times 1.6\rceil$), sort **largest→smallest**, align on power-of-2 boundaries ($2^{32-n}-2 \ge \text{hosts}$), summarize contiguous blocks at core.
* ***"The Summary That Was Never Advertised"* (SLM Scenario):** OSPF ABRs and BGP speakers **only advertise a summary prefix if at least one more-specific constituent route is active** in the RIB/area! Misconfigured area boundaries, wrong prefix masks, or zero active subnets suppress the summary—and every summary router should install a local **`Null0` discard route** so packets to unallocated holes don't loop back to a default route!
* **IPv6:** `/48 → /64` = `16` subnet bits (**`65,536`** `/64` subnets), 64-bit IID; compress leading zeros + **one** `::` (`2001:0db8:abcd:0002:0000:0000:0000:0010` → **`2001:db8:abcd:2::10`**); multicast **Neighbor Solicitation (NDP)** replaces ARP.
* **DHCPv4 & DNS Zones:** **DORA** + **DHCP Relay** across routed subnets; no-IP fault order: L1/L2 → DHCP/relay → IP/gateway → DNS. Zones: **Forward (`A`/`AAAA`)**, **Reverse (`PTR`)**, **Primary**, **Secondary**, **Stub**.

## 2. Control Plane vs. Data Plane, LPM, ARP, OSPF, NAT, FHRP, BGP & Overlays

```mermaid
flowchart LR
    CP["Control Plane (Brain)<br/>OSPF (RFC 2328) / BGP / Static<br/>Computes RIB"] -->|Installs best routes| DP["Data Plane (Muscle)<br/>1. Longest-Prefix Match (LPM)<br/>2. TTL−1 & checksum<br/>3. ARP for next-hop MAC"]
```

* **Route Selection Order:** **1. LPM** → **2. Administrative Distance (`OSPF 110 < RIP 120`)** → **3. Metric**.
* **DV vs. OSPF:** DV count-to-infinity mitigations (**split horizon, poison reverse, hold-down/triggered updates**) vs. **OSPF** (`Hello → LSAs → LSDB → Dijkstra SPF`, <5s convergence).
* **PAT, FHRP (HSRP/VRRP VIP), BGP Dual-Uplink Policy (Local Preference outbound, AS-Path Prepending inbound) & Overlay MTU (`1500 - 50 = 1450 B` → PMTUD + TCP MSS clamping).**

---

# KL University Official Solved Scenario Bank (CO1–CO3 · 3 × 15M Blueprint)

### CO1 Solved Numerical Scenarios (`CO1 Scenario Based Questions.docx`)
1. **Hyderabad–Bengaluru File Transfer:** `12,000 B` data, L4=`20 B`, L3=`20 B`, L2=`18 B`, MTU=`1500 B`:
   * Overhead/pkt = `58 B`; max payload/pkt = `1460 B`; packets = $\lceil 12000/1460 \rceil = \mathbf{9}$ (`8×1460 + 1×320`; last frame `378 B >= 64 B` min Ethernet).
   * Total headers = `9 × 58 = 522 B`; total wire bytes = **`12,522 B`** (**`4.17%`** of wire bytes / **`4.35%`** overhead over app payload).
2. **E-Commerce Series Links (`100 / 50 / 80 Mbps`):** Load `40 Mbps`, $L=200\text{ pkts}$, $\lambda=100\text{ pkt/s}$, delay `20 ms`:
   * Min-cut = **50 Mbps** → $\rho = \mathbf{80\%}$ (M/M/1 knee); $W = 200/100 = \mathbf{2.0\text{ s}}$; BDP = **`125 KB`** at `20 ms` RTT *(`250 KB` if `20 ms` is one-way!)*.
3. **Data Centre Queueing:** `200 Mbps` link, `120 Mbps` load, `1,000 B` pkts (`8,000 bits`), avg queue `50 pkts` → $\rho=60\%$, $\lambda = \mathbf{15,000\text{ pkt/s}}$, $W_q = \mathbf{3.33\text{ ms}}$.

### CO2 Solved Scenario (15M): High-Concurrency HTTPS Gateway & 1 MB Interop Failure
* **(a) [5M · BTL3]:** `select()` `FD_SETSIZE=1024` ceiling → **`epoll()`** ($O(1)$, ET drain to `EAGAIN` + backpressure). 1 Gbps / 40 ms stuck at `13.11 Mbps` → **missing TCP Window Scale in SYN** (RFC 7323).
* **(b) [6M · BTL4]:** 3-dup-ACK Fast Retransmit + AIMD halving (`cwnd/2`) vs. RTO (`100/20/10/140 → 205 ms`, Karn's rule); isolate server vs. network timeouts via dual capture + `ss -lnt` accept-queue overflows + conntrack check.
* **(c) [4M · BTL5]:** TLS 1.3 handshake checklist (chain to Root CA, expiry, hostname/SAN, SNI, ALPN `h2`/`http/1.1`).

### CO3 Solved Numerical Scenarios (`Module-3 Scenario based Questions.docx` & SLM)
1. **Campus VLSM (`10.20.0.0/22`):** Dept1 `100` (`/25`, `.0–.127`) · Dept2 `60` (`/26`, `.128–.191`) · Lab `50` (`/26`, `.192–.255`) · Dept3 `28` (`1.0/27`) · DC `20` (`1.32/27`) · Dept4 `12` (`1.64/28`) · P2P `2` (`1.80/30`). Core summary: **`10.20.0.0/23`** (+ `Null0`).
2. **Office VLSM (`192.168.10.0/24`):** Sales 50 (`/26`, `.0–.63`), HR 25 (`/27`, `.64–.95`), IT 10 (`/28`, `.96–.111`) → summary **`192.168.10.0/25`**.
3. **LPM & AD:** `10.1.2.50→R4 (/24)`, `10.1.9.5→R3 (/16)`, `10.7.7.7→R2 (/8)`, `8.8.8.8→ISP (/0)`. Same prefix from RIP & OSPF → **OSPF (`AD 110 < 120`)**.
4. **Merger Collision (`10.0.0.0/16`):** Co-A `.0–.119`, Co-B `.60–.189` → **60 colliding `/24`s** (`180` vs. `390` person-days); moving all of B into `10.1.0.0/16` preserves single-route summarization.
