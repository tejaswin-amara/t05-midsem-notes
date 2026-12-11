# Computer Networks and Network Programming — Complete Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Built for Total Clarity & 45/45 Exam Mastery:** Every single topic from the official KL University Course Handout (**Modules M1–M3 / Weeks 01–08**), Network Studio SLM, **`3.1..pptx`–`3.4..pptx`**, **`CNNP_lab_program-9/10.docx`**, **`Week_09/10 Lab Guides`**, **`Module-1/2/3 Scenario Based Questions.docx`**, **`CNNP Practice Questions.pdf`**, **`CNNP Problems.docx`**, IETF RFCs (`9293`, `8446`, `7323`, `6298`, `2328`), and Cloudflare Docs is explained from absolute zero with analogies, native GitHub **Mermaid & ASCII visuals**, whiteboard calculations, and **3 × 15-mark scenario playbooks** for **Wed, Dec 16, 2026**.

---

## Handout, Lab & Practice-Bank Coverage Map

| Module & Weeks | CO | Official Topics, Labs & Scenario Problems Covered |
| :--- | :---: | :--- |
| **M1** *(W01–W02)* | **CO1** | Campus Topologies & LAN/MAN/WAN · Internet Journey (Tier-1/2/3 ISPs, IXPs, DNS) · Circuit vs. Packet Switching · OSI vs. TCP/IP & Encapsulation (`58 B` TCP/IPv4/Eth, RTP/UDP/IPv4 vs. IPv6 `40 B`) · MTU & Silent Black Holes (*1.2 MB transfer*) · 4-Term Delay Equation & Min-Cut Throughput · 3-Point Packet Captures (MAC/TTL/Checksum) · Little's Law, M/M/1 Knee (`80%`, `19×` at `95%`), Buffer Fill (`2.5 s`), Multi-Link Delivery (`94.11%`) · BDP (`1 Gbps / 120 ms = 15 MB` vs. `64 KB` = `4.37 Mbps`) · VoIP 20-Sample Percentiles (`mean 45.8` vs. `p95 180 / p99 200 ms`) & Adaptive Jitter Buffer · Bufferbloat (`240 ms` @ 0% loss) & AQM (`RED/CoDel/FQ-CoDel`) |
| **M2** *(W04–W07 + W09/10 Labs)* | **CO2** | POSIX Sockets (`SOCK_STREAM` vs. `SOCK_DGRAM`) & `listen()` SYN/Accept Queues · 6 Network Code Bugs & Framing · Server vs. Network Timeout PBQ (*"service fine until it wasn't"*) · HTTP/1.1 RTT (`220 ms` cold vs. `40 ms` warm) & DNS Failover (*"failover took a day"*, proxied L7 LB, RFC 1912 CNAME Flattening) · C10K (`10 GB` threads vs. `160 MB` `epoll`, `select` 1024 cap, LT vs. ET) · **Backpressure Numericals** (`375 KB/s`, `10.67 s` to `4 MB`, `675 GB/hr` OOM!) · **Lab 9/10 `tcp9.c`/`tcp10.c`:** `tun0` (`10.0.0.1` vs. `10.0.0.2`), states `LISTEN→SYN_RCVD→ESTABLISHED→LAST_ACK`, TCP flag hex (`0x01/0x02/0x04/0x08/0x10`), wrap-safe `(int32_t)(ack - snd_una) > 0`, `tc netem` 10% loss/50ms · **Lab 10 `rto.c` Exact Trace** (`1000 → 300 → 295 → 286.875 → 573.750 → 1147.500`, `200ms`/`60s` clamp, Karn's rule `retx==1`) · Window Scale (RFC 7323 — *"13 Mbit/s"*) · Oct 1986 Collapse, **TCP Reno `cwnd`/`ssthresh` RTT 1–15 Trace**, Tahoe vs. Reno vs. CUBIC vs. BBR vs. ECN, Mathis RTT Unfairness · TLS 1.3 (Chain, SAN, SNI, ALPN, TLS 1.2 legacy mismatch) & 1 MB Interop Gate |
| **M3** *(W03 & W08)* | **CO3** | IPv4 CIDR & VLSM (`+60%` growth; FLSM waste vs. VLSM; `192.168.10.0/24`, `10.20.0.0/22`) · Route Summarization (*"summary never advertised"* + `Null0`) · IPv6 (`/48→/64` = `65,536`, compression, NDP, **NAT64**) · DHCPv4 DORA, Relay (`giaddr`, `hops`, **Option 82**) & DNS 5 Zones · Control vs. Data Plane, LPM, ARP · DV Count-to-Infinity (+ 3 Mitigations) vs. **OSPF Deep Dive** (**5 Packet Types**, **7 Neighbor States**, **DR/BDR Adjacency Formula** `15 → 9`, **Multi-Area & LSA Types 1/2/3**, **OSPF Cost = RefBW/BW**, `<5s` + BFD) · Route Order (`LPM → AD [EIGRP 90 < OSPF 110 < RIP 120] → Metric`) · NAT/PAT & **Twice NAT** (overlapping `192.168.0.0/16` VPC) · FHRP (HSRP/VRRP + Uplink Tracking) · BGP Dual-Uplink Policy (Local Pref, AS-Path, MED) · Overlays (VXLAN/IPsec MTU & MSS clamping) |

---

# CO1 · Module 1: The Network as a Measured System (15 Marks)

## 1. Internet Architecture, Switching, Layering & Encapsulation

* **Packet Switching vs. Circuit Switching:** Circuit switching dedicates an idle-wasting end-to-end channel; **packet switching** shares links dynamically via **statistical multiplexing** (far higher utilization, burst support, and resilience around link cuts).
* **OSI (7 Layers) vs. TCP/IP (4 Layers):** L7/L6/L5 (HTTP/TLS/DNS — *Data*) → **Application** · L4 (TCP/UDP — *Segment/Datagram*) → **Transport** · L3 (IPv4/IPv6/ICMP — *Packet*) → **Internet** · L2 (Ethernet/MAC — *Frame*) + L1 (*Bits*) → **Link**.

```text
┌──────────────┬──────────────┬──────────────┬─────────────────────────┬─────────┐
│ Eth Hdr 14 B │ IPv4 Hdr 20B │ TCP Hdr 20 B │  App Data (<= 1460 B)   │ FCS 4 B │
└──────────────┴──────────────┴──────────────┴─────────────────────────┴─────────┘
               ◄────────────── Standard 1500 B Ethernet MTU ───────────►
               Total TCP/IPv4/Eth overhead = 14 + 20 + 20 + 4 = 58 B
```

* **IPv4 vs. IPv6 Overhead Check (Practice Q4):** `1,200 B` video + `12 B` RTP + `8 B` UDP + `20 B` IPv4 + `18 B` Eth/FCS = `58 B` (`1,258 B` frame = `4.61%`). **IPv6 (`40 B` header)** adds `+20 B` → `78 B` / `1,278 B` (`6.10%`), cutting net payload rate on `100 Mbps` from `95.39 → 93.90 Mbps`.
* **Silent MTU Black Hole (*"The transfer that stopped at 1.2 MB"*):** `DF=1` packet exceeds downstream tunnel MTU while a firewall blocks ICMP *"Fragmentation Needed"* → handshakes pass, bulk transfers freeze silently!

---

## 2. Four-Term Delay Equation, Min-Cut Throughput & Three-Point Captures

```mermaid
flowchart LR
    P["1. Processing (d_proc)<br/>Header/LPM lookup (us)"] --> Q["2. Queueing (d_queue)<br/>Buffer wait!<br/>(ONLY stochastic term)"]
    Q --> T["3. Transmission (L / R)<br/>Packet bits ÷ Link rate"]
    T --> Pr["4. Propagation (dist / s)<br/>Distance ÷ Speed (fiber ≈ 2×10⁸ m/s)"]
```

$$d_{\text{total}} = \sum_{\text{hops}} \left(d_{\text{proc}} + d_{\text{queue}} + \frac{L}{R} + \frac{\text{dist}}{s}\right)$$

* **Min-Cut Throughput:** Path capacity = narrowest bottleneck ($\min_i R_i$), never the average!
* **What Changes at Each Router Hop (`3.2..pptx` & 3-Point Captures):** **Switch Trunk** adds/strips 802.1Q VLAN tag (MAC & IP unchanged). **Router Hop (no NAT)** keeps Src/Dst **IP unchanged**, rewrites Src/Dst **MAC** for next hop, decrements **IPv4 TTL** & recomputes **IPv4 header checksum** (*IPv6 decrements Hop Limit and has **NO base-header checksum**!*).

---

## 3. Queueing, Little's Law, BDP, VoIP Percentiles & Bufferbloat (+ AQM)

* **Little's Law ($L = \lambda W$)** & **M/M/1 Knee:** $W_q = \frac{\rho}{1-\rho}\frac{1}{\mu}$ hits knee near **$\rho \approx 0.80$** (`19×` higher at `0.95` than `0.50`).
* **Buffer Fill & Multi-Link Reliability:** `800 pkt/s` in − `600 pkt/s` out = `200 pkt/s` → `500`-pkt buffer fills in **`2.5 s`**. Three links with `1%, 2%, 3%` loss → delivery = $0.99\times 0.98\times 0.97 = \mathbf{94.11\%}$.
* **BDP & Window Cap (`1 Gbps, RTT=120 ms`):** $\text{BDP} = \mathbf{15\text{ MB}}$ (`10,000 × 1500 B`). Unscaled `64 KB` window caps speed at **`4.37 Mbps`** (`0.44%` util → `10 GB` takes `~5.1 hrs` vs. `80 s` with `15 MB` scaled window!).
* **VoIP Percentiles (20 Samples):** Mean `45.8 ms` & median `23 ms` hide **`p95 = 180 ms` / `p99 = 200 ms`** (fixed `40 ms` jitter buffer drops 15% of packets → use **adaptive jitter buffer** + QoS/DSCP!).
* **Bufferbloat (*"Dashboard green all night"*):** `200 × 1500 B` buffer on `10 Mbps` = **`240 ms`** standing delay at `0.00%` loss → fix with **AQM (`RED`, `CoDel`, `FQ-CoDel`)**, NOT more RAM!

---

# CO2 · Module 2: Being the Stack — Sockets, C10K, Lab 9/10 TCP & TLS (15 Marks)

## 1. POSIX Sockets, Framing, Timeout PBQ & C10K Backpressure

* **`SOCK_STREAM` (TCP)** = byte stream (`1 send ≠ 1 recv` → fixed, delimiter, or length-prefixed framing) vs. **`SOCK_DGRAM` (UDP)** = datagrams. `listen()` feeds **SYN + Accept queues**. 6 classic bugs: partial I/O, framing, `EAGAIN`, `SIGPIPE`, `SHUT_WR`, timeouts.
* **Server vs. Network Timeout PBQ (*"Service Fine Until It Wasn't"*):** (1) Dual client+server capture, (2) `ss -lnt` accept-queue/`listen-overflow` counters, (3) firewall/NAT `conntrack` table full (drops *new* flows only!).
* **HTTP/1.1 & DNS Failover:** First load = `DNS (60) + TCP (40) + TLS (80) + HTTP (40) = 220 ms` vs. warm `40 ms`. DNS TTL lag (*"failover took a day"*) → **proxied L7 LB** (Cloudflare / ALB; note Cloudflare uses RFC 1912 **CNAME Flattening** at zone apex!).
* **C10K & Backpressure Numerical:** `10,000` threads (`1 MB` stack) = **`10 GB`** vs. **`epoll`** (`16 KB`) = **`160 MB`** (`62.5×` less RAM; `select` caps at `1,024`; **ET** drains non-blocking to `EAGAIN`). Excess `5 - 2 = 3 Mbps = 375 KB/s` fills `4 MB` high watermark in **`10.67 s`** (`500` clients = **`675 GB/hr`** OOM without pausing `EPOLLIN` & watching `EPOLLOUT`!).

---

## 2. Lab 9/10 TCP Implementation, RFC 6298 `rto.c` Trace, Reno CC & TLS 1.3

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

* **Week 9/10 User-Space C TCP Stack (`tcp9.c` / `tcp10.c` over `tun0`):**
  * Virtual card `tun0` pairs Linux kernel `10.0.0.1` against user-space C stack `10.0.0.2`; validated under `tc netem` **10% loss + 50 ms delay** (50/50 lines delivered).
  * Server states: `LISTEN_S → SYN_RCVD → ESTABLISHED → LAST_ACK` (`RST 0x04` resets to `LISTEN_S`). TCP flags hex: `FIN=0x01`, `SYN=0x02`, `RST=0x04`, `PSH=0x08`, `ACK=0x10` (`SYN|ACK=0x12`, `PSH|ACK=0x18`, `FIN|ACK=0x11`).
  * **32-Bit Wrap-Safe Sequence Arithmetic:** Compare sequence numbers via signed subtraction **`(int32_t)(ack - c.snd_una) > 0`** so wrap-around past $2^{32}-1$ never breaks comparisons!
* **Exact Official Lab 10 `rto.c` Trace (RFC 6298 — `RTO_INIT=1000`, `RTO_MIN=200`, `RTO_MAX=60000 ms`):**
  * **1st Sample (`100 ms`):** `SRTT = 100.0`, `RTTVAR = 100/2 = 50.0`, `RTO = 100 + 4(50) = 300.0 ms`.
  * **2nd Sample (`140 ms`):** `SRTT = 0.875(100) + 0.125(140) = 105.0`; `RTTVAR = 0.75(50) + 0.25|100 - 140| = 47.5`; `RTO = 105 + 4(47.5) = 295.0 ms`.
  * **3rd Sample (`60 ms`):** `SRTT = 99.375`, `RTTVAR = 46.875`, `RTO = 286.875 ms`.
  * **Timeout 1 & 2 (Exponential Backoff):** `573.750 ms` → `1147.500 ms`.
  * **Clamps & Karn's Rule:** `1 ms` sample clamps to **`200.000 ms`** (`RTO_MIN`); 20 timeouts clamp to **`60,000.000 ms`** (`RTO_MAX`); **`s->retx == 1`** skips `rto_sample()` (Karn's rule!).
* **Seq/ACK Reassembly (`Module-2 Q6`):** ISN `5000`/`9000`; 4×1000 B segs (`5001–9000`); Seg 2 lost → Seg 3 & 4 trigger dup ACK `6001`; retransmitted Seg 2 yields cumulative **ACK `9001`**.
* **Window Scale (RFC 7323 — *"13 Mbit/s"*):** Negotiated **ONLY in SYN**! Unscaled `65,535 B` @ `40 ms` caps 1 Gbps at **`13.11 Mbps`**. ***"Upgrade made it slower"*** = bufferbloat / Nagle+Delayed ACK (`TCP_NODELAY`) / tunnel MTU drop.
* **TCP Reno `cwnd`/`ssthresh` RTT 1–15 Trace (`cwnd=1, ss=16`, 3 dup ACKs @ RTT 8, TO @ RTT 13):**
  `1 → 2 → 4 → 8 → 16 (CA) → 17 → 18 → 19 [3 dup ACK: ss=9, cwnd=9] → 10 → 11 → 12 → 13 → 14 [TO: ss=7, cwnd=1 (SS)] → 2 → 4`.
  * **Tahoe** (`→1` always) vs. **Reno** (halves on 3 dup ACKs) vs. **CUBIC** (high-BDP) vs. **BBR** (beats loss-based on wireless!) vs. **ECN** (mark before drop); **Mathis** $\propto \frac{\text{MSS}}{\text{RTT}\sqrt{p}}$ (RTT unfairness!).
* **TLS 1.3 (RFC 8446):** 1-RTT (0-RTT replay risk), chain to Root CA (missing intermediate CA → *"not trusted"*), **SAN** (missing root domain → *"name mismatch"*), **SNI**, **ALPN** (`h2`/`http/1.1`), legacy TLS 1.2 mismatch; **1 MB Interop Gate** against unmodified Linux TCP.

---

# CO3 · Module 3: Addressing, OSPF Deep Dive, NAT, FHRP, BGP & Overlays (15 Marks)

## 1. CIDR, VLSM vs. FLSM, Summarization, IPv6/NAT64 & DHCP Relay

* **VLSM (`192.168.10.0/24`):** CS `100` (`/25`, `.0–.127`), ECE `50` (`/26`, `.128–.191`), Library `25` (`/27`, `.192–.223`), Admin `12` (`/28`, `.224–.239`), 3×P2P (`/30`s: `.240, .244, .248`), free `.252/30` (FLSM `/25 × 7 = 896` IPs fails!). Apply **`+60%` growth** (`ceil(hosts×1.6)`) before sizing when requested!
* ***"Summary That Was Never Advertised"*:** OSPF ABRs / BGP only advertise a summary if **≥ 1 active constituent prefix exists** in RIB/area + install local **`Null0` discard route** to prevent loops!
* **IPv6 & NAT64:** `/48→/64` = `16` bits (**`65,536`** `/64`s); compress `::` once (`2001:db8:abcd:2::10`); multicast **NDP** replaces ARP; **NAT64** bridges IPv6-only clients to IPv4-only servers.
* **DHCP Relay & DNS Zones:** Relay sets **`giaddr`** (selects pool!), **`hops`**, **Option 82**. DNS Zones: **Forward (`A`/`AAAA`)**, **Reverse (`PTR`)**, **Primary**, **Secondary**, **Stub**.

---

## 2. OSPF Deep Dive (`3.3..pptx`), Route Selection, NAT, FHRP, BGP & Overlays

```mermaid
flowchart LR
    H["1. Hello"] --> DBD["2. DBD (LSDB summary)"] --> LSR["3. LSR (Request)"] --> LSU["4. LSU (Flood LSAs)"] --> Ack["5. LSAck"]
```

* **7 OSPF Neighbor States:** **`Down → Init → 2-Way → ExStart → Exchange → Loading → Full`** *(non-DR/BDR peers stay in `2-Way`)*.
* **DR/BDR Adjacency Math (6-router LAN):** Full mesh $\frac{n(n-1)}{2} = \mathbf{15}$ vs. DR/BDR $2n - 3 = \mathbf{9}$ adjacencies!
* **Multi-Area OSPF & LSAs:** Backbone Area 0 + Edge Areas via **ABRs** isolate SPF flaps. **LSA Type 1** (Router, intra-area) · **LSA Type 2** (DR Network, intra-area) · **LSA Type 3** (ABR Summary, inter-area).
* **OSPF Cost = $\frac{\text{RefBW}}{\text{LinkBW}}$** (`10/100/10 Mbps` @ `100M` ref = `10+1+10 = 21`). **Route Order:** **LPM → AD (`EIGRP 90 < OSPF 110 < RIP 120`) → Metric**. Sub-5s convergence via timers + **BFD**. (DV count-to-infinity mitigations: split horizon, poison reverse, hold-down/triggered updates.)
* **NAT/PAT & Twice NAT (`3.4..pptx`):** **PAT** shares public IPs via ports; **Twice NAT** translates *both* src & dst IPs across overlapping `192.168.0.0/16` VPCs.
* **FHRP + BGP Dual-Uplink & Overlays:** Couple **HSRP/VRRP uplink tracking** to ISP/BGP health so asymmetric return traffic isn't dropped by stateful PAT/firewalls! BGP policy: **Local Preference** (outbound primary), **AS-Path Prepending / MED** (inbound). **VXLAN (+50 B) / IPsec** shrinks effective MTU (`1450/1400 B`) → **TCP MSS Clamping (`MTU - 40`)** + allow ICMP Packet-Too-Big!

---

# KL University Official Solved Scenario Bank (CO1–CO3 · 3 × 15M Blueprint)

### CO1 Solved Numericals
1. **Hyd–Blr (`12,000 B`, MTU `1500 B`, `58 B` headers):** `1460 B` payload → **9 pkts** = **`12,522 B`** wire (`522 B` = `4.17%` wire / `4.35%` payload).
2. **Series Links (`100/50/80 Mbps`, `40 Mbps`, `L=200, λ=100`, `20 ms`):** Min-cut `50 Mbps` → $\rho=\mathbf{80\%}$, $W=\mathbf{2.0\text{ s}}$, BDP = **`125 KB`** at `20 ms` RTT *(`250 KB` if one-way!)*.
3. **Data Centre (`200 Mbps`, `120 Mbps`, `1000 B`, queue `50`):** $\rho=60\%$, $\lambda=\mathbf{15,000\text{ pkt/s}}$, $W_q=\mathbf{3.33\text{ ms}}$.

### CO2 Solved Scenario (15M): C10K Streaming Proxy, TCP Reno & Bank TLS 1.3
* **(a) [5M · BTL3]:** `10k` threads (`10 GB`) vs. `epoll` (`160 MB`); excess `375 KB/s` fills `4 MB` in `10.67 s` (`500` clients = `675 GB/hr` OOM!) → watermark backpressure (`EPOLLIN`/`EPOLLOUT`).
* **(b) [6M · BTL4]:** TCP Reno RTT 1–15 trace (`1..19→9..14→1..4`); RFC 6298 `rto.c` (`1000→300→295→286.875→573.750`), Karn's rule (`retx==1`), wrap-safe `(int32_t)(ack - snd_una) > 0`, Window Scale in SYN (`13.11 Mbps`).
* **(c) [4M · BTL5]:** Bank TLS 1.3 fixes: install intermediate CA chain, add root domain to **SAN** (+ **SNI**), allow TLS 1.2 for legacy terminal.

### CO3 Solved Scenarios (15M): Campus VLSM, Multi-Area OSPF & Dual-ISP Failover
* **(a) [5M · BTL3]:** `10.20.0.0/22` Campus VLSM (`100→/25, 60→/26, 50→/26, 28→/27, 20→/27, 12→/28, P2P→/30`; core summary `10.20.0.0/23` + `Null0`) OR `192.168.10.0/24` (`100/50/25/12/3×2` + FLSM waste).
* **(b) [6M · BTL4]:** Multi-Area OSPF (Area 0 + ABRs + LSA Types 1/2/3), DR/BDR `15 → 9` adjacencies, OSPF cost `21`, LPM → AD (`EIGRP 90 < OSPF 110 < RIP 120`) → Metric, `<5s` + BFD.
* **(c) [4M · BTL5]:** HSRP/VRRP uplink tracking prevents asymmetric PAT drops; BGP Local Preference + AS-Path Prepending; VXLAN/IPsec overlay MSS clamping + PMTUD.
