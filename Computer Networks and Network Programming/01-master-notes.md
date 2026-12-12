# Computer Networks and Network Programming (CO1 to CO3)

* **Exam schedule:** Wednesday, Dec 16, 2026, 10:00 to 11:30 AM IST.
* **Format:** 45 marks in 90 minutes, split into three 15-mark scenario questions (`Q1 = CO1`, `Q2 = CO2`, `Q3 = CO3`).
* **Scope:** Modules M1 to M3 (Weeks 01 to 08), Network Studio SLM, slide decks 3.1 to 3.4, Week 9 and 10 C TCP lab guides (`tcp9.c`, `tcp10.c`, `rto.c`), and uploaded scenario banks.

## Syllabus, lab, and practice-bank coverage map

| Module and weeks | CO | Topics covered |
| :--- | :---: | :--- |
| Module 1 (W01 to W02) | CO1 | Internet tier hierarchy, circuit vs. packet switching (statistical multiplexing), OSI vs. TCP/IP, encapsulation overhead (`58 B` TCP/IPv4/Eth, IPv6 `40 B`), MTU and silent black holes (1.2 MB transfer), 4-term delay equation, min-cut throughput, 3-point packet captures, Little's Law, M/M/1 80% knee, buffer fill time, multi-link delivery, BDP and window cap, VoIP percentiles (`p50`/`p95`/`p99`) + adaptive jitter buffers, bufferbloat (`240 ms` @ 0% loss) + AQM (`RED`, `CoDel`, `FQ-CoDel`), CNNP vs. CDIS vs. SDSR |
| Module 2 (W04 to W07, W09/10 Labs) | CO2 | POSIX sockets (`SOCK_STREAM` vs. `SOCK_DGRAM`), `listen()` SYN/Accept queues, TCP framing, 6 classic socket bugs, server vs. network timeout PBQ, HTTP/1.1 RTT math, DNS-only vs. proxied L7 failover (Cloudflare CNAME Flattening + Zero-Downtime Failover), C10K concurrency (`Threads` vs. `select` vs. `poll` vs. `epoll`/`kqueue`, LT vs. ET) + backpressure math, Lab 9/10 C TCP stack (`tun0`, states, hex flags, wrap-safe arithmetic, `tc netem`), TCP `TIME_WAIT`, Seq/ACK reassembly, RFC 6298 (`1 s` floor) vs. Linux/Lab 10 `rto.c` (`200 ms` floor) trace + Karn's rule, Window Scale (RFC 7323, 13 Mbit/s), Oct 1986 collapse, TCP Reno RTT 1 to 15 trace, Tahoe vs. Reno vs. CUBIC vs. BBR vs. ECN, Mathis RTT unfairness, TLS 1.3 troubleshooting, 1 MB interop gate |
| Module 3 (W03 and W08) | CO3 | IPv4 CIDR + VLSM (+60% growth, FLSM waste), route summarization ("summary never advertised" + `Null0`), IPv6 (`/48 -> /64` = `65,536`, compression, multicast NDP, NAT64), DHCPv4 DORA + relay (`giaddr`, `hops`, Option 82), no-IP debug order, 5 DNS zone types, control vs. data plane, LPM, ARP, DV count-to-infinity (+3 mitigations), OSPF (5 packets, 7 states, DR/BDR `15 -> 9`, multi-area LSA Types 1/2/3, cost formula, sub-5s + BFD), route selection (`LPM -> AD -> Metric`), NAT/PAT + Twice NAT, FHRP (HSRP/VRRP + uplink tracking), BGP dual-uplink policy, VXLAN/IPsec overlays + MSS clamping, merger collision |

# CO1: Module 1 - The network as a measured system (15 marks)

## 1. Internet architecture, switching, layering, and encapsulation

* **Internet path:** `End Host -> Access Network (Wi-Fi/LAN) -> Tier-3 Access ISP -> Tier-2 Regional ISP / IXP (direct ISP peering) -> Tier-1 Backbone ISP -> Authoritative DNS / Origin Server`.
* **Circuit switching vs. packet switching:**
  * **Circuit switching:** Reserves a dedicated end-to-end channel for the whole call; silence wastes bandwidth and setup adds delay.
  * **Packet switching (Internet):** Splits data into addressed packets sharing links via **statistical multiplexing**; bursts pack efficiently and routers reroute around cuts.
* **OSI (7 layers) vs. TCP/IP (4 layers) and encapsulation:**
  * **L7 Application** (HTTP, DNS, SMTP -> *Data*; OSI splits into L7 App, L6 Presentation/TLS, L5 Session).
  * **L4 Transport** (TCP `20 B` or UDP `8 B` -> *Segment/Datagram*).
  * **L3 Network** (IPv4 `20 B` or IPv6 `40 B`, ICMP -> *Packet*).
  * **L2 Data Link** (Ethernet `14 B` header + `4 B` FCS trailer = `18 B`, MAC -> *Frame*) + **L1 Physical** (*Bits*).

```text
+--------------+--------------+--------------+-------------------------+---------+
| Eth Hdr 14 B | IPv4 Hdr 20B | TCP Hdr 20 B |  App Data (<= 1460 B)   | FCS 4 B |
+--------------+--------------+--------------+-------------------------+---------+
               <-------------- Standard 1500 B Ethernet MTU ----------->
               Total TCP/IPv4/Ethernet header and trailer overhead = 58 B per packet
```

* **IPv4 vs. IPv6 overhead (Practice Q4, smart-city camera):**
  * IPv4: `1,200 B` video + `12 B` RTP + `8 B` UDP + `20 B` IPv4 + `18 B` Eth/FCS = `58 B` overhead / `1,258 B` frame (`4.61%`).
  * IPv6 (`40 B` header): adds `+20 B` -> `78 B` / `1,278 B` (`6.10%`), cutting net payload rate on `100 Mbps` from `95.39 -> 93.90 Mbps`.
  * Larger `1,400 B` payloads trim overhead %, but increase packetization delay and make each lost packet erase more video.
* **Silent MTU black hole (1.2 MB transfer):** `1500 B` packet with `DF = 1` hits a `1400 B` tunnel -> router drops it and sends **ICMP Type 3 Code 4 (Fragmentation Needed)** -> firewall blocks ICMP -> tiny handshakes pass while bulk transfers freeze silently.
* **Course boundaries:** **CNNP** = real stack, sockets, campus routing, timing budgets; **CDIS** = cloud networking abstractions (VPC, ALB, Route 53); **SDSR** = distributed systems at scale.

## 2. Four-term delay equation, min-cut throughput, and three-point captures

```mermaid
flowchart LR
    P["1. Processing Delay (d_proc)<br/>Header and LPM lookup (us)"] --> Q["2. Queueing Delay (d_queue)<br/>Buffer wait (only random/bursty term)"]
    Q --> T["3. Transmission Delay (L / R)<br/>Packet bits L / link rate R"]
    T --> Pr["4. Propagation Delay (dist / s)<br/>Distance / speed (fiber ~ 2x10^8 m/s)"]
```

$$d_{\text{total}} = \sum_{\text{hops}} \left(d_{\text{proc}} + d_{\text{queue}} + \frac{L}{R} + \frac{\text{dist}}{s}\right)$$

* **Min-cut bottleneck throughput ($\min_i R_i$):** Path `100 -> 50 -> 80 Mbps` sustains at most `50 Mbps`, never the average.
* **Three-point captures (Source Host, Switch Trunk, Router Egress):**
  * **Switch trunk:** Adds/strips 802.1Q VLAN tag; MAC and IP stay unchanged.
  * **L3 router (no NAT):** Src/Dst **IP unchanged**; Src/Dst **MAC rewritten** for next hop; **IPv4 TTL - 1** and **IPv4 header checksum recomputed** (*IPv6 decrements Hop Limit and has NO base-header checksum*).

## 3. Queueing, Little's Law, BDP, VoIP percentiles, and bufferbloat

* **Little's Law ($L = \lambda W$):** Applies to router queues, web concurrency (`RPS x latency`), and TCP in-flight bytes (`Throughput x RTT`).
* **M/M/1 queueing knee ($\rho = \lambda/\mu$):** $W_q = \frac{\rho}{1-\rho}\cdot\frac{1}{\mu}$. Hits knee near **`80%`**; at **`95%`**, delay is **`19x`** higher than at `50%`. Measure real **`p50`/`p95`/`p99`** and jitter (`p99 - p50`) because real traffic is bursty.
* **Buffer fill & multi-link delivery (`CNNP Problems`):**
  * `800 pkt/s` in, `600 pkt/s` out, `500`-pkt buffer -> net `200 pkt/s` -> fills in **`2.5 s`**.
  * Three hops with `1%, 2%, 3%` loss -> delivery = $0.99 \times 0.98 \times 0.97 = \mathbf{94.11\%}$.
* **BDP & window cap (Practice Q9, `1 Gbps, 120 ms` RTT):**
  * $\text{BDP} = 10^9 \times 0.120 = 120\text{ Mbit} = \mathbf{15\text{ MB}}$ (`10,000 x 1500 B`).
  * Unscaled `64 KB` (`65,536 B`) window caps throughput at $\frac{65,536 \times 8}{0.120} = \mathbf{4.37\text{ Mbps}}$ (`0.44%` util; `10 GB` takes `~5.1 hrs` vs. `80 s` with a scaled `15 MB` window).
* **VoIP percentiles (Practice Q10, 20 samples):** Mean `45.8 ms` and median `23 ms` hide `p95 = 180 ms` and `p99 = 200 ms` (15% late packets). A fixed `40 ms` jitter buffer drops all 3 spikes -> use an **adaptive jitter buffer** + QoS/DSCP + AQM.
* **Bufferbloat ("dashboard green all night") & AQM:** `200 x 1500 B` buffer on `10 Mbps` adds **`240 ms`** standing delay at `0.00%` loss and 96% utilization. Adding RAM worsens delay -> fix with **AQM (`RED`, `CoDel`, `FQ-CoDel`)**.

# CO2: Module 2 - Sockets, C10K, Lab 9/10 TCP, and TLS 1.3 (15 marks)

## 1. POSIX sockets, framing, six bugs, and timeout PBQ

```mermaid
flowchart LR
    S["socket()"] --> B["bind()"] --> L["listen(fd, backlog)<br/>SYN Queue + Accept Queue"] --> A["accept()"] --> RW["recv() / send() loop"] --> C["close()"]
```

* **Socket fundamentals:** Identified by 5-tuple `(proto, src_ip, src_port, dst_ip, dst_port)`. `SOCK_STREAM` (TCP byte stream) vs. `SOCK_DGRAM` (UDP datagrams; reliable UDP requires app-level seq/ACK/timers). `listen()` maintains a **SYN queue** (half-open) and **Accept queue** (completed handshakes awaiting `accept()`).
* **Why framing is required:** TCP does not preserve write boundaries (`1 send != 1 recv`) -> use fixed-length, delimiter (`\r\n`), or length-prefixed framing.
* **Six classic socket bugs:** Partial `read()`/`write()` loops, missing framing, treating `EAGAIN`/`EWOULDBLOCK` as fatal, crashing on `SIGPIPE` (ignore `SIGPIPE`, handle `EPIPE`; clean peer close returns `0`), confusing `close()` with half-close (`shutdown(SHUT_WR)`), and omitting timeouts.
* **Server vs. network timeout PBQ ("service fine until it wasn't"):** When clients time out while server CPU/RAM look idle, run 3 checks: (1) dual client+server capture, (2) `ss -lnt` accept-queue/`listen-overflow` counters (dropped handshakes mimic packet loss), (3) firewall/NAT `conntrack` table usage (full table drops new flows only).

## 2. HTTP/1.1 RTT math, DNS failover, C10K, and backpressure

* **HTTP/1.1 RTT math:** Cold first load = `DNS (60) + TCP (40) + TLS (80) + HTTP (40) = 220 ms`; warm persistent `Keep-Alive` request = `40 ms`.
* **DNS-only vs. proxied L7 failover (Cloudflare Docs):**
  * **DNS-only (gray cloud, 30 s default TTL):** Resolver caching breaks clients for hours ("failover took a day"); exposes origin IPs; no WAF, session affinity, endpoint drain, or Least-Outstanding-Requests steering.
  * **Proxied L7 (orange cloud / ALB):** Fixed Anycast edge IPs, instant failover (**Zero-Downtime Failover**: None/Temporary/Sticky), WAF/DDoS, apex **CNAME Flattening** (proxied Auto TTL = `300 s`; do not flatten all CNAMEs if third-party DKIM verification needs raw CNAMEs).
* **C10K concurrency (`Module-2 Scenario 5`):**
  * **Thread-per-connection:** `1 MB x 10,000 = 10 GB` RAM + heavy context switches.
  * **`select()`:** $O(N)$ scan, copies fd sets, hard `FD_SETSIZE = 1,024` ceiling. **`poll()`:** $O(N)$, no 1,024 cap.
  * **`epoll()` / `kqueue()`:** $O(1)$ ready list; `16 KB x 10,000 = 160 MB` RAM (62.5x less). **LT** re-fires while unread bytes remain; **ET (`EPOLLET`)** fires once and must drain non-blocking socket to `EAGAIN`.
* **Backpressure calculation:** Producer `5 Mbps` minus slow mobile client `2 Mbps` = `3 Mbps` (`375 KB/s`). A `4 MB` (`4,000 KB`) high watermark fills in **`10.67 s`** -> disable `EPOLLIN` on producer and watch `EPOLLOUT` on client. Without backpressure, `500` slow clients burn **`675 GB/hr`** -> OOM kill.

## 3. TCP reliability, Week 9/10 C labs, congestion control, and TLS 1.3

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> SYN_SENT: Active open (send SYN)
    SYN_SENT --> ESTABLISHED: recv SYN+ACK / send ACK
    ESTABLISHED --> FIN_WAIT_1: Active close (send FIN)
    FIN_WAIT_1 --> FIN_WAIT_2: recv ACK
    FIN_WAIT_2 --> TIME_WAIT: recv FIN / send ACK
    TIME_WAIT --> CLOSED: wait 2 x MSL
```

* **`TIME_WAIT` ($2 \times \text{MSL}$):** Absorbs stray delayed segments before 4-tuple reuse and re-ACKs peer `FIN` if final `ACK` dropped.
* **Week 9/10 user-space C TCP stack (`tcp9.c`, `tcp10.c`, `rto.c`):**
  * Virtual `tun0` pairs Linux kernel `10.0.0.1` against user-space stack `10.0.0.2`, validated under `tc netem` **10% loss + 50 ms delay**.
  * States: `LISTEN_S -> SYN_RCVD -> ESTABLISHED -> LAST_ACK` (`RST 0x04` resets to `LISTEN_S`).
  * Flag masks: `FIN=0x01`, `SYN=0x02`, `RST=0x04`, `PSH=0x08`, `ACK=0x10` (`SYN|ACK=0x12`, `PSH|ACK=0x18`, `FIN|ACK=0x11`).
  * Wrap-safe 32-bit sequence check: **`(int32_t)(ack - c.snd_una) > 0`**.
* **Seq/ACK reassembly (`Module-2 Q6`):** ISN `5000`/`9000`; 4 x `1,000 B` (`5001-9000`); Seg 2 drops -> Seg 3 & 4 emit dup ACK `6001`; retransmitted Seg 2 yields cumulative **ACK `9001`**.
* **RTO bounds (RFC 6298 standard vs. Linux & Lab 10 `rto.c`):**
  * **RFC 6298 standard:** `RTO_INIT = 1 s`, **`RTO_MIN = 1 s` (`1,000 ms` floor)**, `RTO_MAX >= 60 s`.
  * **Linux & KL Lab 10 `rto.c`:** Relax the floor to **`RTO_MIN = 200 ms`** for modern low-RTT networks (`TCP_RTO_MAX = 120 s` in Linux; `RTO_MAX = 60,000 ms` in Lab 10 `rto.c`).
  * **Estimator equations:** 1st sample $R$: `SRTT = R`, `RTTVAR = R/2`, `RTO = clamp(SRTT + 4*RTTVAR)`. Later samples: $\text{SRTT}=\frac{7}{8}\text{SRTT}+\frac{1}{8}R$, $\text{RTTVAR}=\frac{3}{4}\text{RTTVAR}+\frac{1}{4}|\text{SRTT}-R|$, $\text{RTO}=\text{SRTT}+\max(G, 4\cdot\text{RTTVAR})$.
  * **Exact Lab 10 `rto.c` trace (`INIT=1000`, `MIN=200`, `MAX=60000 ms`):** `100 ms -> 100/50/300 ms` · `140 ms -> 105/47.5/295 ms` · `60 ms -> 99.375/46.875/286.875 ms` · Timeout 1 -> **`573.750 ms`** · Timeout 2 -> **`1147.500 ms`** (1 ms sample clamps to `200 ms` in Lab 10 / `1,000 ms` under strict RFC 6298).
  * **Karn's rule:** Skip `rto_sample()` whenever `s->retx == 1`.
* **Window Scale (RFC 7323, "13 Mbit/s") & "upgrade made it slower":**
  * Window Scale is negotiated ONLY in SYN; unscaled `65,535 B` @ `40 ms` caps a `1 Gbps` pipe at **`13.11 Mbps`**.
  * "Upgrade made it slower": oversized router buffers (bufferbloat), Nagle + Delayed ACK (`TCP_NODELAY`), or tunnel MTU drop.
* **Congestion control (Oct 1986 collapse -> $\min(\text{cwnd}, \text{rwnd})$):**
  * **TCP Reno trace (`cwnd=1, ss=16`, 3 dup ACKs @ RTT 8, timeout @ RTT 13):** SS `1, 2, 4, 8, 16` -> CA `17, 18, 19` -> 3 dup ACKs (`ss=9, cwnd=9`, Fast Recovery) -> CA `10, 11, 12, 13, 14` -> Timeout (`ss=7, cwnd=1`, SS) -> `2, 4`.
  * **Families:** **Tahoe** (`->1` always), **Reno** (halves on 3 dup ACKs), **CUBIC** (high-BDP), **BBR** (BW + min-RTT; beats loss-based on wireless), **ECN** (mark before drop). **Mathis** ($\propto \frac{\text{MSS}}{\text{RTT}\sqrt{p}}$) exposes RTT unfairness (`10 ms` flow takes `~10x` BW of `100 ms` flow).
* **TLS 1.3 (RFC 8446) & CO2 interop gate:**
  * 1-RTT handshake (0-RTT has replay risk), forward secrecy, **SNI**, **ALPN** (`h2`/`http/1.1`).
  * Bank portal fixes (`Module-2 Q8`): `"Not trusted"` -> missing intermediate CA; `"Name mismatch"` on bare domain -> missing from **SAN**; old terminal fails -> TLS 1.3-only vs. TLS 1.2 client.
  * Interop gate: 1 MB bidirectional transfer against unmodified Linux TCP under `tc netem` delay and loss.

# CO3: Module 3 - Addressing, OSPF, NAT, FHRP, BGP, and overlays (15 marks)

## 1. CIDR, VLSM, summarization, IPv6/NAT64, DHCP relay, and DNS zones

* **VLSM recipe:** Apply growth first (`+60%` = $\lceil\text{hosts}\times 1.6\rceil$), then sort largest to smallest ($2^{32-n}-2 \ge \text{hosts}$). On `192.168.10.0/24`: CS `100` (`/25`), ECE `50` (`/26`), Library `25` (`/27`), Admin `12` (`/28`), three P2P (`/30`s: `.240, .244, .248`), `.252/30` free (FLSM `7 x /25 = 896` IPs fails).
* **Summarization ("summary never advertised"):** OSPF ABRs/BGP advertise a summary only if >=1 active constituent prefix exists in the RIB/area; pair with local **`Null0` discard route** to prevent loops.
* **IPv6 & NAT64:** `/48 -> /64` = `16` subnet bits (`65,536` subnets) + 64-bit IID; compress `::` once (`2001:db8:abcd:2::10`); multicast **NDP** replaces ARP; **NAT64** bridges IPv6-only clients to IPv4-only servers.
* **DHCP relay & DNS zones:** Relay converts broadcast `Discover` to unicast and sets **`giaddr`** (pool selector), **`hops`**, and **Option 82**. No-IP debug order: L1/L2 -> DHCP/relay -> IP/gateway -> DNS. Five DNS zones: **Forward** (`A`/`AAAA`), **Reverse** (`PTR`), **Primary**, **Secondary**, **Stub** (`SOA`/`NS`/glue).

## 2. Control vs. data plane, OSPF, NAT/Twice NAT, FHRP, BGP, and overlays

```mermaid
flowchart LR
    CP["Control Plane<br/>OSPF (RFC 2328) / BGP / Static<br/>Computes Routing Table (RIB)"] -->|Installs best routes| DP["Data Plane<br/>1. Longest-Prefix Match (LPM)<br/>2. TTL-1 and IPv4 checksum<br/>3. ARP for next-hop MAC"]
```

* **Route selection order:** (1) **LPM** (`/24` beats `/16` and `/0`), (2) **Lower AD** (`Internal EIGRP 90 < OSPF 110 < RIP 120`), (3) **Lower metric**.
* **DV vs. OSPF:** DV count-to-infinity mitigations = **split horizon**, **poison reverse**, **hold-down / triggered updates**. OSPF (RFC 2328) floods LSAs into a common LSDB and runs Dijkstra SPF.
* **OSPF architecture (`3.3..pptx`):**
  * **5 packets:** `Hello -> DBD -> LSR -> LSU -> LSAck`.
  * **7 states:** `Down -> Init -> 2-Way -> ExStart -> Exchange -> Loading -> Full` (non-DR/BDR peers remain in `2-Way`).
  * **DR/BDR adjacency math (6-router LAN):** Full mesh $n(n-1)/2 = \mathbf{15}$ drops to $2n - 3 = \mathbf{9}$.
  * **Multi-area & LSAs:** Area 0 + ABRs contain SPF flaps. **Type 1** (Router, intra-area), **Type 2** (DR Network, intra-area), **Type 3** (ABR Summary, inter-area).
  * **Cost & convergence:** $\text{Cost} = \text{RefBW}/\text{LinkBW}$ (`10/100/10 Mbps` @ `100M` = `21`). Sub-5s convergence via timers + **BFD**.
* **NAT, FHRP, BGP, and overlays (`3.4..pptx`):**
  * **PAT** shares public IPs via ports; **Twice NAT** translates both src and dst IPs across overlapping `192.168.0.0/16` VPCs.
  * **HSRP/VRRP + BGP dual-uplink:** Couple FHRP uplink tracking to ISP/BGP health so asymmetric return traffic is not dropped by stateful PAT/firewalls. BGP steers outbound with **Local Preference** and inbound with **AS-Path Prepending / MED**.
  * **VXLAN (+50 B) / IPsec:** Shrinks inner MTU (`1450/1400 B`) -> jumbo underlay or **TCP MSS clamping (`MTU - 40`)** + unblocked ICMP Packet-Too-Big.

# KL University mid-term scenario playbook (3 x 15 marks)

* **Q1 (CO1, 15M) - Encapsulation, queueing, and BDP:**
  * Hyd-Blr (`12,000 B`, `1500 B` MTU, `58 B` headers): `1460 B` payload -> **9 pkts** = `12,522 B` wire (`522 B` = `4.17%` wire / `4.35%` payload).
  * Series (`100/50/80 Mbps`, `40 Mbps`, `L=200, lambda=100, 20 ms`): min-cut `50 Mbps`, `80%` util, $W = 2.0\text{ s}$, BDP = `125 KB` (`250 KB` if one-way).
  * Data centre (`200 Mbps`, `120 Mbps`, `1,000 B`, queue `50`): `60%` util, $\lambda = 15,000\text{ pkt/s}$, $W_q = 3.33\text{ ms}$.
* **Q2 (CO2, 15M) - C10K streaming proxy, Lab 10 TCP, and bank TLS 1.3:**
  * **(a) [5M]** `10k` threads (`10 GB`) vs. `epoll` (`160 MB`); excess `375 KB/s` fills `4 MB` in `10.67 s` (`500` clients = `675 GB/hr` OOM) -> `EPOLLIN`/`EPOLLOUT` watermark backpressure.
  * **(b) [6M]** TCP Reno RTT 1 to 15 trace (`1..19 -> 9..14 -> 1..4`), RFC 6298 (`1 s` floor) vs. Lab 10 `rto.c` (`200 ms` floor: `1000 -> 300 -> 295 -> 286.875 -> 573.750`), Karn's rule (`retx == 1`), wrap-safe `(int32_t)(ack - snd_una) > 0`, SYN-only Window Scale (`13.11 Mbps`).
  * **(c) [4M]** Fix bank TLS 1.3 errors: intermediate CA chain, root domain in SAN (+ SNI), TLS 1.2 for legacy terminal, proxied L7 LB over DNS-only failover.
* **Q3 (CO3, 15M) - Campus VLSM, multi-area OSPF, and dual-ISP failover:**
  * **(a) [5M]** `10.20.0.0/22` VLSM (`100->/25, 60->/26, 50->/26, 28->/27, 20->/27, 12->/28, P2P->/30`, summary `10.20.0.0/23` + `Null0`); merger collision (`10.0.60-119/24` = 60 segments, `180` vs. `390` person-days; moving all of B to `10.1.0.0/16` keeps single-route summarization).
  * **(b) [6M]** Multi-area OSPF (Area 0, ABRs, LSA Types 1/2/3), DR/BDR `15 -> 9`, cost `21`, `LPM -> AD (90 < 110 < 120) -> Metric`, `< 5s` + BFD.
  * **(c) [4M]** HSRP/VRRP uplink tracking prevents asymmetric PAT drops; BGP Local Preference + AS-Path Prepending; VXLAN/IPsec TCP MSS clamping + PMTUD.
