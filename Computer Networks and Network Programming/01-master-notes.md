# Computer Networks and Network Programming — Complete Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Built for Total Clarity & 45/45 Exam Mastery:** Every single topic from the official KL University Course Handout (**Modules M1–M3 / Weeks 01–08**), Network Studio SLM, **`3.1..pptx`–`3.4..pptx`**, **`Week_09/10 Lab Guides`**, **`Module-1/2/3 Scenario Based Questions.docx`**, **`CNNP Practice Questions.pdf`**, and **`CNNP Problems.docx`** is explained from absolute zero with analogies, native GitHub **Mermaid & ASCII visuals**, step-by-step worked numericals, and full **15-mark scenario playbooks** for **Wed, Dec 16, 2026**.

---

## Handout & Practice-Bank Coverage Map

| Module & Weeks | CO | Official Topics, Labs & New Scenario Problems Covered |
| :--- | :---: | :--- |
| **M1** *(W01–W02)* | **CO1** | Campus Topologies & LAN/MAN/WAN · Internet Journey (Tier-1/2/3 ISPs, IXPs, DNS) · Circuit vs. Packet Switching · OSI vs. TCP/IP & Encapsulation (TCP/IPv4 58 B, RTP/UDP/IPv4 vs. IPv6 40 B) · MTU & Silent Black Holes (*1.2 MB transfer*) · 4-Term Delay Equation & Min-Cut Throughput · 3-Point Packet Captures · Little's Law, M/M/1 Knee (80%, 19× at 95%), Buffer Fill Time (`500/(800-600)=2.5s`), Multi-Link Delivery Rate (`94.11%`) · BDP & Window-Limited Transfer (`1 Gbps / 120 ms` with `64 KB` window!) · VoIP 20-Sample Percentiles (`mean 45.8 vs p95 180 / p99 200 ms`) & Fixed vs. Adaptive Jitter Buffer · Bufferbloat (*green dashboard*, `240 ms`) & AQM (`RED/CoDel/FQ-CoDel`) |
| **M2** *(W04–W07)* | **CO2** | POSIX Sockets (`SOCK_STREAM` vs. `SOCK_DGRAM`) & `listen()` SYN/Accept Queues · 6 Network Code Bugs & Framing · Server vs. Network Timeout PBQ (*"service fine until it wasn't"*) · HTTP/1.1 RTT Setup (`DNS+TCP+TLS+HTTP`) & DNS Caching/Failover (*"failover that took a day"*) · C10K (`Thread 10 GB` vs. `epoll 160 MB`, `select` 1024 cap, `poll`, `epoll`/`kqueue` LT vs. ET) · **Backpressure Numericals** (`375 KB/s`, `10.67 s` to `4 MB`, `675 GB/hr` OOM!) · TCP State Machine (`TIME_WAIT`), Seq/ACK Reassembly (ISN `5000`/`9000`, 4×1000 B) · RFC 6298 RTO & Karn's Rule (`rto.c`: `RTO_MIN=200ms`, `RTO_INIT=1000ms`, double on timeout) · Window Scale (RFC 7323 — *"13 Mbit/s"*) · Oct 1986 Collapse, **TCP Reno `cwnd`/`ssthresh` RTT 1–15 Trace**, Tahoe vs. Reno vs. CUBIC vs. BBR vs. ECN, Mathis RTT Unfairness · TLS 1.3 (Cert Chain, SAN/Hostname, SNI, ALPN, 0-RTT) & 1 MB Interop Gate |
| **M3** *(W03 & W08)* | **CO3** | IPv4 CIDR & VLSM (`+60%` growth; FLSM waste vs. VLSM; `192.168.10.0/24`, `10.20.0.0/22`, `172.16.0.0/16`) · Route Summarization (*"summary never advertised"* + `Null0`) · IPv6 (`/48→/64` = `65,536`, compression, NDP, **NAT64**) · DHCPv4 DORA, Relay (`giaddr`, `hops`, **Option 82**) & DNS Zones · Control vs. Data Plane, What Changes at Each Hop, LPM, ARP · DV Count-to-Infinity (+ 3 Mitigations) vs. **OSPF Deep Dive** (**5 Packet Types**, **7 Neighbor States**, **DR/BDR Election & Adjacency Formula** $n(n-1)/2$ vs. $2n-3$, **Multi-Area OSPF & LSA Types 1/2/3**, **OSPF Cost = RefBW/BW**, `<5s` convergence + BFD) · Route Selection (`LPM → AD [EIGRP 90 < OSPF 110 < RIP 120] → Metric`) · NAT/PAT & **Twice NAT** (overlapping `192.168.0.0/16` VPC) · FHRP (HSRP/VRRP + Active Tracking) · BGP Dual-Uplink Policy (Local Pref, AS-Path, MED, Asymmetric NAT trap) · Overlays (VXLAN/IPsec MTU & MSS clamping) |

---

# CO1 · Module 1: The Network as a Measured System (15 Marks)

## 1. Internet Architecture, Switching, Layering & Encapsulation

* **How a Browser Request Travels (`www.example.com`):** `End Host → Access Network (Wi-Fi/LAN) → Tier-3 Access ISP → Tier-2 Regional ISP / IXP (Internet Exchange Point) → Tier-1 Backbone ISP → Authoritative DNS / Web Server`.
* **Circuit Switching vs. Packet Switching:** Circuit switching reserves a dedicated end-to-end channel for the whole call (wastes idle silence; no sharing). **Packet switching** chops data into independent packets sharing links dynamically (**statistical multiplexing**)—giving far higher efficiency, resilience around link cuts, and burst support for the Internet!
* **OSI (7 Layers) vs. TCP/IP (4 Layers):**
  * **L7 Application** (HTTP/HTTPS, DNS — *Message/Data*) · **L6 Presentation** (TLS/Encoding) · **L5 Session** → TCP/IP **Application**
  * **L4 Transport** (TCP for reliable door-lock/HTTPS; UDP for live camera/VoIP — *Segment / Datagram*) → TCP/IP **Transport**
  * **L3 Network** (IPv4/IPv6, ICMP, Routers — *Packet*) → TCP/IP **Internet**
  * **L2 Data Link** (Ethernet/Wi-Fi, Switches, MAC — *Frame*) + **L1 Physical** (*Bits*) → TCP/IP **Network Access / Link**

```text
┌──────────────┬──────────────┬──────────────┬─────────────────────────┬─────────┐
│ Eth Hdr 14 B │ IPv4 Hdr 20B │ TCP Hdr 20 B │  App Data (<= 1460 B)   │ FCS 4 B │
└──────────────┴──────────────┴──────────────┴─────────────────────────┴─────────┘
               ◄────────────── Standard 1500 B Ethernet MTU ───────────►
               Total TCP/IPv4/Eth overhead = 14 + 20 + 20 + 4 = 58 B
```

* **IPv4 vs. IPv6 Overhead Check (Practice Q4 — Smart-City Camera):** `1,200 B` video + `12 B` RTP + `8 B` UDP + `20 B` IPv4 + `18 B` Eth/FCS = `58 B` headers → total frame `1,258 B` (**`4.61%` overhead**). Switching to **IPv6 (`40 B` header)** adds `20 B` → `78 B` headers / `1,278 B` frame (**`6.10%` overhead**), slightly cutting effective video payload throughput on a `100 Mbps` link from `95.39 Mbps` to `93.90 Mbps`. Increasing payload to `1,400 B` lowers overhead % but increases packetization/serialization delay and makes each lost packet wipe out more video!
* **Silent MTU Black Hole (*SLM: "The transfer that stopped at 1.2 MB"*):** When `DF=1` and a downstream tunnel has smaller MTU while a firewall blocks ICMP *"Fragmentation Needed"*, small handshakes pass but full-sized segments silently drop!

---

## 2. Four-Term Delay Equation, Min-Cut Throughput & Three-Point Captures

```mermaid
flowchart LR
    P["1. Processing (d_proc)<br/>Header/LPM lookup (us)"] --> Q["2. Queueing (d_queue)<br/>Buffer wait!<br/>(ONLY stochastic term)"]
    Q --> T["3. Transmission (L / R)<br/>Packet bits ÷ Link rate"]
    T --> Pr["4. Propagation (dist / s)<br/>Distance ÷ Speed<br/>(fiber ≈ 2×10⁸ m/s)"]
```

$$d_{\text{total}} = \sum_{\text{hops}} \left(d_{\text{proc}} + d_{\text{queue}} + \frac{L}{R} + \frac{\text{dist}}{s}\right)$$

* **Min-Cut Throughput:** Path capacity = narrowest bottleneck ($\min_i R_i$), never the average!
* **What Changes at Each Router Hop (`3.2..pptx` & 3-Point Captures):**
  * **Switch Trunk:** Adds/strips 802.1Q VLAN tag; Src/Dst MAC & IP unchanged.
  * **Router Hop (no NAT):** Src & Dst **IP stay identical** end-to-end; Src & Dst **MAC are rewritten** for the next link; **IPv4 TTL decrements by 1** and **IPv4 header checksum is recomputed** (*IPv6 Hop Limit decrements by 1, and IPv6 has NO base-header checksum!*).

---

## 3. Queueing, Little's Law, M/M/1 Knee, BDP, VoIP Percentiles & Bufferbloat

* **Little's Law ($L = \lambda W$):** Works for router queues, web concurrency, and TCP pipes ($N = \text{Throughput} \times \text{RTT}$).
* **M/M/1 Knee ($\rho = \lambda/\mu$):** $W_q = \frac{\rho}{1-\rho}\frac{1}{\mu}$. Hits **knee near $\rho \approx 0.80$**; at $\rho = 0.95$, queueing delay is **$19\times$** that at $\rho = 0.50$.
* **Buffer Fill Time & Multi-Link Reliability (`CNNP Problems.docx`):**
  * `800 pkt/s` in, `600 pkt/s` out, `500`-pkt buffer → net inflow `200 pkt/s` → fills in **`500 / 200 = 2.5 seconds`**!
  * Three independent links with `1%, 2%, 3%` loss → end-to-end delivery = $0.99 \times 0.98 \times 0.97 = \mathbf{94.11\%}$!
* **BDP & Window-Limited Throughput (Practice Q9 — Mumbai–Frankfurt `1 Gbps, RTT=120 ms`):**
  * $\text{BDP} = 10^9\text{ bps} \times 0.120\text{ s} = 120\text{ Mbit} = \mathbf{15\text{ MB}}$ (`10,000` packets of `1500 B`).
  * With a fixed `64 KB` (`65,536 B`) TCP window: max throughput = $\frac{65,536 \times 8}{0.120} = \mathbf{4.37\text{ Mbps}}$ (**0.44% link utilization!**). Transferring `10 GB` takes **`~5.1 hours`** at `64 KB` vs. **`80 seconds`** with a `15 MB` scaled window!
* **Why Mean Lies for VoIP (Practice Q10 — 20 Samples):** Samples `[20, 22, 21, 23, 25, 22, 150, 24, 21, 180, 23, 22, 26, 21, 200, 22, 24, 23, 25, 22]` ms:
  * **Mean = `45.8 ms`**, **Median (`p50`) = `23 ms`** (both look great for VoIP `< 150 ms`!), **BUT `p95 = 180 ms` and `p99 = 200 ms`** → 15% of packets arrive late and freeze audio! A **fixed `40 ms` jitter buffer** drops all 3 spike packets (15% loss!), whereas an **adaptive jitter buffer** stretches playout delay dynamically during bursts (trading slightly higher delay for lower late-loss). Fix with **QoS/DSCP marking** + **AQM**.
* **Bufferbloat (*"The dashboard that was green all night"*) & AQM:** A `200`-packet (`1500 B`) buffer on `10 Mbps` adds **`240 ms`** standing delay at `0.00%` loss (or `5 MB` on `100 Mbps` adds `400 ms`!). Fix with **Active Queue Management (`RED`, `CoDel`, `FQ-CoDel`)**, NOT bigger buffers!

---

# CO2 · Module 2: Being the Stack — Sockets, Concurrency, TCP & TLS (15 Marks)

## 1. POSIX Sockets, Framing & Server vs. Network Timeout PBQ

```mermaid
flowchart LR
    S["socket()"] --> B["bind()"] --> L["listen(fd, backlog)<br/>SYN Queue + Accept Queue"] --> A["accept()"] --> RW["recv() / send() loop"] --> C["close()"]
```

* **`SOCK_STREAM` (TCP)** uses `listen/accept/connect/send/recv`; **`SOCK_DGRAM` (UDP)** uses connectionless `sendto/recvfrom` (to make UDP reliable at app layer, add sequence numbers, ACKs, timers & retransmissions).
* **Framing & 6 Bugs:** TCP is a byte stream (`1 send ≠ 1 recv`, so `HELLO\nWORLD\nNETWORK\n` extracts **3 messages** via delimiter framing, or use length-prefix/fixed framing). Handle: partial I/O loops, framing, `EAGAIN`/`EWOULDBLOCK`, `SIGPIPE` (peer abruptly closed → `recv()` returns `0` on clean close / `-1` on error), half-close (`shutdown(SHUT_WR)`), and timeouts.
* **Server vs. Network Timeout PBQ (*"The Service That Was Fine Until It Wasn't"*):** When users time out while server CPU/RAM look idle: (1) Run **simultaneous client + server capture**, (2) Check **`ss -lnt` accept-queue / `listen-overflow` counters** (dropped handshakes mimic packet loss!), (3) Check **firewall/NAT `conntrack` table** (full table drops *new* flows only!).

---

## 2. HTTP/1.1 RTT Setup, DNS Failover, C10K & Backpressure Numericals

* **First-Time Page Load RTT Math (`CNNP Problems.docx`):** `DNS (60 ms) + TCP 1-RTT (40 ms) + TLS 2-RTT (80 ms) + HTTP 1-RTT (40 ms) = 220 ms`! Subsequent requests reuse the warm DNS cache + persistent TCP/TLS connection (just 1 RTT = `40 ms`!).
* ***"The Failover That Took a Day"*:** DNS TTL caching keeps clients hitting dead IPs for hours → **proxied L7 Load Balancers** (Cloudflare / ALB) switch origins instantly at the edge.
* **C10K Concurrency & RAM Math (`Module-2 Scenario 5`):**
  * **Thread-per-connection (`1 MB` stack × `10,000`):** **`10 GB`** just for stacks + heavy context switching!
  * **`select()`:** $O(N)$ scan, copies fd sets, **hard `FD_SETSIZE = 1,024` ceiling**. **`poll()`:** $O(N)$, no 1024 cap.
  * **`epoll()` (`epoll_create1`, `epoll_ctl`, `epoll_wait`) / `kqueue()`:** $O(1)$ ready list; `16 KB × 10,000` = **`160 MB`** (**62.5× less RAM!**). **LT** re-fires while unread data remains; **ET (`EPOLLET`)** fires once on state transition → **MUST drain non-blocking socket until `EAGAIN`** or remaining bytes stall forever!
* **Backpressure Math (`Module-2 Scenario 5`):**
  * Producer `5 Mbps` − Slow client `2 Mbps` = `3 Mbps` excess = **`375 KB/s`** (`1 KB = 1,000 B`).
  * Per-connection `4 MB` (`4,000 KB`) high watermark fills in **`4000 / 375 = 10.67 seconds`** → server pauses `EPOLLIN` on source and watches `EPOLLOUT` on slow client until buffer drains below low watermark!
  * Without backpressure, `500` slow clients over `1 hour (3,600 s)` consume $500 \times 375\text{ KB/s} \times 3600\text{ s} = \mathbf{675\text{ GB}}$ → guaranteed OOM crash!

---

## 3. TCP Reliability, Seq/ACK Reassembly, RTO (`rto.c`), Congestion Control & TLS 1.3

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> SYN_SENT: Active connect (SYN)
    SYN_SENT --> ESTABLISHED: SYN+ACK / ACK
    ESTABLISHED --> FIN_WAIT_1: Active close (FIN)
    FIN_WAIT_1 --> FIN_WAIT_2: ACK
    FIN_WAIT_2 --> TIME_WAIT: FIN / ACK
    TIME_WAIT --> CLOSED: wait 2 × MSL
```

* **Seq/ACK Reassembly Trace (`Module-2 Scenario 6`):** Client ISN = `5000`, Server ISN = `9000`. After 3-way handshake (`SYN 5000`, `SYN-ACK 9000/5001`, `ACK 5001/9001`), client sends 4 × `1,000 B` segments: Seg 1 (`5001–6000` → ACK `6001`), Seg 2 (`6001–7000` **LOST**), Seg 3 (`7001–8000` buffered out-of-order → dup ACK `6001`), Seg 4 (`8001–9000` buffered → dup ACK `6001`). Once Seg 2 arrives via retransmission, server delivers `6001–9000` in order and sends cumulative **ACK `9001`**!
* **RFC 6298 RTO & Karn's Rule (`Week_10 Lab Guide rto.c`):**
  * Before 1st sample: `RTO_INIT = 1000 ms`, `RTO_MIN = 200 ms`, `RTO_MAX = 60,000 ms`.
  * 1st sample $R$: `SRTT = R`, `RTTVAR = R / 2`, `RTO = clamp(SRTT + 4·RTTVAR)` (e.g., `R=100 ms → SRTT=100, RTTVAR=50, RTO=300 ms`).
  * Subsequent samples: $\text{SRTT}=\frac{7}{8}\text{SRTT}+\frac{1}{8}R$, $\text{RTTVAR}=\frac{3}{4}\text{RTTVAR}+\frac{1}{4}|\text{SRTT}-R|$, $\text{RTO}=\text{SRTT}+\max(G,4\cdot\text{RTTVAR})$ (`100/20/10/140 → 105 / 25 / 205 ms`).
  * **On Timeout:** `RTO = clamp(RTO * 2)` (exponential backoff!). **Karn's Rule:** NEVER take an RTT sample from a retransmitted segment (`s->retx == 1`)!
* **Window Scale (RFC 7323 — *"13 Mbit/s"*):** Negotiated **ONLY in SYN**! Unscaled `65,535 B` @ `40 ms` caps a 1 Gbps link at **`13.11 Mbps`**. ***"Upgrade that made it slower"*** = oversized buffers (bufferbloat), Nagle + Delayed ACK (`TCP_NODELAY`), or tunnel MTU drops.

### Whiteboard Drill — TCP Reno `cwnd` & `ssthresh` Trace (RTT 1–15 · `Module-2 Scenario 7`)
Start: `cwnd = 1 MSS`, `ssthresh = 16 MSS`. **3 dup ACKs at RTT 8**; **Timeout at RTT 13**:
* **Slow Start (doubling):** RTT 1=`1`, RTT 2=`2`, RTT 3=`4`, RTT 4=`8`, RTT 5=`16` *(hits `ssthresh` → enters Congestion Avoidance!)*.
* **Congestion Avoidance (+1/RTT):** RTT 6=`17`, RTT 7=`18`, RTT 8=`19` → **3 Dup ACKs!** (Fast Retransmit + Fast Recovery: `ssthresh = floor(19/2) = 9`, `cwnd = 9`, stays in CA!).
* **Post-Fast-Recovery CA:** RTT 9=`10`, RTT 10=`11`, RTT 11=`12`, RTT 12=`13`, RTT 13=`14` → **Timeout!** (Severe congestion: `ssthresh = floor(14/2) = 7`, **`cwnd` resets to `1 MSS`** → Slow Start!).
* **Recovery Slow Start:** RTT 14=`2`, RTT 15=`4`.
* **Tahoe vs. Reno vs. CUBIC vs. BBR vs. ECN:** **Tahoe** drops `cwnd→1` on *any* loss; **Reno** halves `cwnd` on 3 dup ACKs (Fast Recovery) and resets to `1` only on timeout; **CUBIC** uses cubic growth for high-BDP pipes; **BBR** models bottleneck BW & min RTT (outperforms loss-based TCP on 2% loss wireless links!); **ECN** marks packets before drop. **Mathis** $\propto \frac{\text{MSS}}{\text{RTT}\sqrt{p}}$ exposes **RTT unfairness**.

### TLS 1.3 Validation & Troubleshooting (`Module-2 Scenario 8` — Bank Portal)
* **3 Real Failures Explained:**
  1. `"Certificate not trusted"` → missing intermediate CA in chain, self-signed cert, or expired root CA.
  2. `"Name mismatch"` on `bank.example.com` without `www` → certificate **SAN (Subject Alternative Name)** only lists `www.bank.example.com` (and verify **SNI** selects the right cert on a shared IP!).
  3. Older payment terminal fails → server enforces **TLS 1.3-only** while legacy terminal only speaks TLS 1.2 (also check **ALPN** `h2` vs. `http/1.1`).

---

# CO3 · Module 3: Addressing, OSPF Deep Dive, NAT, FHRP, BGP & Overlays (15 Marks)

## 1. CIDR, VLSM vs. FLSM, Summarization, IPv6/NAT64 & DHCP Relay

* **VLSM vs. FLSM (`Practice Q1` on `192.168.10.0/24`):** Departments: CS `100` (`/25`, 126 usable: `.0–.127`), ECE `50` (`/26`, 62: `.128–.191`), Library `25` (`/27`, 30: `.192–.223`), Admin `12` (`/28`, 14: `.224–.239`), 3 × P2P links (`2` each → three `/30`s: `.240/30, .244/30, .248/30`). Free space left: `.252/30` (4 IPs). **Why FLSM fails:** 7 equal subnets of `/25` would need `7 × 128 = 896` IPs (doesn't even fit in `/24`!) and wastes 124 IPs on every 2-host P2P link!
* ***"The Summary That Was Never Advertised"*:** OSPF ABRs / BGP speakers advertise a summary **only if ≥ 1 active constituent prefix exists** in the RIB/area; always install a local **`Null0` discard route** to stop unallocated-hole routing loops!
* **IPv6 & NAT64 (`3.1..pptx`):** `/48 → /64` = `16` subnet bits (`65,536` `/64`s); compress `::` once (`2001:0db8:abcd:0002:0000:0000:0000:0010` → **`2001:db8:abcd:2::10`**); multicast **Neighbor Solicitation (NDP)** replaces ARP; **NAT64** translates between IPv6-only clients and IPv4-only servers.
* **DHCPv4 Relay (`3.2..pptx`) & DNS Zones:** Relay forwards broadcast `Discover` as unicast, setting **`giaddr`** (tells DHCP server *which subnet pool* to pick!), **`hops`**, and optional **Option 82** (Circuit ID / Remote ID). DNS Zones: **Forward (`A`/`AAAA`)**, **Reverse (`PTR`)**, **Primary**, **Secondary**, **Stub**.

---

## 2. OSPF Deep Dive (`3.3..pptx` — Multi-Area, 5 Packets, 7 States, DR/BDR & Cost)

```mermaid
flowchart LR
    H["1. Hello<br/>(Discover neighbors)"] --> DBD["2. DBD<br/>(Summarize LSDB)"]
    DBD --> LSR["3. LSR<br/>(Request missing LSAs)"]
    LSR --> LSU["4. LSU<br/>(Flood LSAs)"]
    LSU --> Ack["5. LSAck<br/>(Acknowledge LSAs)"]
```

* **7 OSPF Neighbor Adjacency States (Memorize in Order!):** **`Down → Init → 2-Way → ExStart → Exchange → Loading → Full`** *(non-DR/BDR routers on broadcast LANs stay in `2-Way` with each other—normal!)*.
* **DR/BDR Election & Adjacency Math (`Practice Q` — 6 Routers on Broadcast LAN):** Elected by highest OSPF priority (then highest Router ID). Without DR/BDR, 6 routers form a full mesh of $\frac{n(n-1)}{2} = \frac{6\times 5}{2} = \mathbf{15}$ adjacencies; with DR + BDR, only $2n - 3 = 2(6) - 3 = \mathbf{9}$ adjacencies!
* **Multi-Area OSPF & LSA Types:** Splitting 12 routers from one giant Area 0 into **Backbone Area 0 + Edge Areas** connected by **ABRs (Area Border Routers)** stops every local link flap from triggering campus-wide SPF recalculation!
  * **LSA Type 1 (Router LSA):** Flooded within one area.
  * **LSA Type 2 (Network LSA):** Originated by the **DR** on broadcast segments within an area.
  * **LSA Type 3 (Summary LSA):** Originated by **ABRs** to advertise summarized inter-area prefixes into other areas!
* **OSPF Cost Formula & Route Selection (`3.3..pptx`):**
  $$\text{OSPF Cost} = \frac{\text{Reference Bandwidth}}{\text{Link Bandwidth}}$$
  *(With `100 Mbps` ref BW, links `10 / 100 / 10 Mbps` have cost `10 + 1 + 10 = 21`!)*
  * **Route Selection Tie-Breaker:** **1. LPM** → **2. Administrative Distance (`Internal EIGRP 90 < OSPF 110 < RIP 120`)** → **3. Metric**.
  * **Sub-5s Convergence Tuning:** Tune Hello/Dead timers, SPF throttling, and **BFD (Bidirectional Forwarding Detection)**.

---

## 3. NAT / Twice NAT, FHRP, BGP Dual-Uplink & VXLAN / IPsec Overlays (`3.4..pptx`)

* **NAT / PAT vs. Twice NAT:** **PAT** maps 200 private hosts onto 10 public IPs using distinct source ports. When an on-prem network (`192.168.0.0/16`) connects to an **overlapping** cloud VPC (`192.168.0.0/16`), **Static / Twice NAT** translates *both* source and destination IPs at the VPN gateway (e.g., on-prem `192.168.1.10 → 10.100.1.10`, cloud `192.168.5.20 → 10.200.5.20`)!
* **FHRP (HSRP/VRRP) + PAT + BGP Interaction (*TechNova* Dual-Uplink Failover):**
  * **Why existing calls drop on ISP-A failure:** R1's PAT state table is tied to ISP-A's public IP; failover to R2/ISP-B switches public source IPs, breaking active TCP/UDP sessions!
  * **Asymmetric Routing Trap:** If HSRP stays on R1 while BGP steers inbound traffic via R2, R2's stateful NAT/firewall drops return packets it never saw leave! *Fix:* Couple **HSRP/VRRP interface/object tracking** directly to ISP/BGP uplink health!
  * **BGP Policy Controls:** Outbound primary ISP-A = **higher Local Preference** (e.g., `200` vs. `100`); Inbound primary ISP-A = **AS-Path Prepending** on ISP-B (or lower **MED** if same ISP). True resilience needs **diverse carriers, fiber conduits, power & routers**!
* **Overlays (VXLAN / IPsec-GRE) & MTU:** VXLAN adds **~50 B** outer headers (`1500 B` underlay drops encapsulated `1500 B` host frames → ping/DNS work, large HTTPS stalls!). Fix: raise underlay MTU to jumbo (`≥ 1550/1600 B`) or lower tunnel MTU (`1450 B` / `1400 B` for IPsec) + **TCP MSS Clamping** (`MTU - 40`, e.g., `1360 B`) + never block ICMP Packet-Too-Big!

---

# KL University Official Solved Scenario Bank (CO1–CO3 · 3 × 15M Blueprint)

### CO1 Solved Numericals
1. **Hyd–Blr File Transfer (`12,000 B`, MTU `1500 B`, L4 `20` + L3 `20` + L2 `18` = `58 B`):** Max payload `1460 B` → **9 pkts** (`8×1460 + 1×320`); total wire = **`12,522 B`** (`522 B` headers = `4.17%` of wire / `4.35%` over payload).
2. **E-Commerce Series (`100/50/80 Mbps`, `40 Mbps`, `L=200, λ=100`, `20 ms`):** Min-cut `50 Mbps` → $\rho=\mathbf{80\%}$ (M/M/1 knee), $W = \mathbf{2.0\text{ s}}$, BDP = **`125 KB`** at `20 ms` RTT *(`250 KB` if one-way!)*.
3. **Data Centre (`200 Mbps`, `120 Mbps`, `1000 B`, queue `50`):** $\rho=60\%$, $\lambda=\mathbf{15,000\text{ pkt/s}}$, $W_q=\mathbf{3.33\text{ ms}}$.

### CO2 Solved Scenario (15M): C10K Streaming Proxy, TCP Reno & Bank TLS 1.3
* **(a) [5M · BTL3]:** `10,000` threads (`10 GB`) vs. `epoll` (`160 MB`); slow mobile client (`5 - 2 = 3 Mbps = 375 KB/s`) fills `4 MB` buffer in `10.67 s` (`500` clients = `675 GB/hr` OOM!) → enforce `EPOLLIN`/`EPOLLOUT` watermark backpressure.
* **(b) [6M · BTL4]:** Trace TCP Reno `cwnd`/`ssthresh` RTT 1–15 (`1→2→4→8→16→17→18→19 [3 dup ACK → 9] →10→11→12→13→14 [TO → 1, ss=7] →2→4`); RFC 6298 RTO (`100/20/10/140 → 205 ms`) + Karn's rule; Window Scale in SYN (`13.11 Mbps` trap).
* **(c) [4M · BTL5]:** Fix bank portal TLS 1.3 errors: install missing intermediate CA chain, add root domain `bank.example.com` to **SAN** (with **SNI**), and enable TLS 1.2 compatibility (or upgrade legacy terminal).

### CO3 Solved Scenarios (15M): Campus VLSM, Multi-Area OSPF & Dual-ISP Failover
* **(a) [5M · BTL3]:** `10.20.0.0/22` Campus VLSM (`100→/25, 60→/26, 50→/26, 28→/27, 20→/27, 12→/28, P2P→/30`; core summary `10.20.0.0/23` + `Null0`) OR `192.168.10.0/24` (`100/50/25/12/3×2` + FLSM waste proof).
* **(b) [6M · BTL4]:** Multi-Area OSPF (Area 0 + ABRs + LSA Types 1/2/3), DR/BDR reduces 6-router LAN adjacencies `15 → 9`, OSPF cost `21`, LPM → AD (`EIGRP 90 < OSPF 110 < RIP 120`) → Metric, plus sub-5s convergence via Hello/Dead + BFD.
* **(c) [4M · BTL5]:** Dual-ISP failover: HSRP/VRRP uplink tracking prevents asymmetric PAT drops; BGP **Local Preference** (outbound) + **AS-Path Prepending** (inbound); VXLAN/IPsec overlay **MTU/MSS clamping** prevents large-packet stalls.
