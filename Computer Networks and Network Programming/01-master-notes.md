# Computer Networks and Network Programming (CO1 to CO3)

Exam: Wednesday, Dec 16, 2026, 10:00 to 11:30 AM IST. Format: 45 marks in 90 minutes, split into three 15-mark scenario questions (Q1 = CO1, Q2 = CO2, Q3 = CO3). Scope: Modules M1 to M3 (Weeks 01 to 08), Network Studio SLM, slide decks 3.1 to 3.4, Week 9 and 10 C TCP lab guides (`tcp9.c`, `tcp10.c`, `rto.c`), and uploaded scenario banks.

## Syllabus, lab, and practice-bank coverage map

| Module and weeks | CO | Topics covered |
| :--- | :---: | :--- |
| Module 1 (W01 to W02) | CO1 | Internet tier hierarchy (edge, Tier-1/2/3 ISPs, IXPs, DNS), circuit vs. packet switching (statistical multiplexing), OSI vs. TCP/IP, encapsulation overhead (`58 B` TCP/IPv4/Eth, IPv6 `40 B` header), MTU and silent black holes (1.2 MB transfer), four-term delay equation, min-cut throughput, three-point packet captures, Little's Law, M/M/1 80% knee, buffer fill time, multi-link delivery, BDP and window-limited transfer, VoIP percentiles (`p50`/`p95`/`p99`) and adaptive jitter buffers, bufferbloat (`240 ms` at 0% loss) and AQM (`RED`, `CoDel`, `FQ-CoDel`), CNNP vs. CDIS vs. SDSR |
| Module 2 (W04 to W07, W09/10 Labs) | CO2 | POSIX sockets (`SOCK_STREAM` vs. `SOCK_DGRAM`), `listen()` SYN and Accept queues, TCP framing, six classic socket bugs, server vs. network timeout PBQ, HTTP/1.1 RTT math, DNS-only vs. proxied L7 failover (Cloudflare CNAME Flattening and Zero-Downtime Failover), C10K concurrency (`Threads` vs. `select` vs. `poll` vs. `epoll`/`kqueue`, LT vs. ET) and backpressure math, Lab 9/10 user-space C TCP stack (`tun0`, states, hex flags, wrap-safe arithmetic, `tc netem`), TCP `TIME_WAIT`, Seq/ACK reassembly, RFC 6298 `rto.c` exact trace and Karn's rule, Window Scale (RFC 7323, 13 Mbit/s), Oct 1986 collapse, TCP Reno `cwnd`/`ssthresh` RTT 1 to 15 trace, Tahoe vs. Reno vs. CUBIC vs. BBR vs. ECN, Mathis RTT unfairness, TLS 1.3 troubleshooting, 1 MB interop gate |
| Module 3 (W03 and W08) | CO3 | IPv4 CIDR and VLSM (+60% growth, FLSM waste vs. VLSM), route summarization ("summary never advertised" and `Null0` discard route), IPv6 (`/48 -> /64` = `65,536`, compression, multicast NDP, NAT64), DHCPv4 DORA, relay (`giaddr`, `hops`, Option 82), no-IP diagnostic order, five DNS zone types, control vs. data plane, LPM, ARP, distance-vector count-to-infinity (+3 mitigations), OSPF (5 packets, 7 states, DR/BDR adjacency math, multi-area LSA Types 1/2/3, cost formula, sub-5s convergence + BFD), route selection (`LPM -> AD -> Metric`), NAT/PAT and Twice NAT, FHRP (HSRP/VRRP + uplink tracking), BGP dual-uplink policy, VXLAN/IPsec overlays and MSS clamping, merger collision |

# CO1: Module 1 - The network as a measured system (15 marks)

## 1. Internet architecture, switching, layering, and encapsulation

A browser request for `www.example.com` crosses a tiered path: `End Host -> Access Network (Wi-Fi or campus LAN) -> Tier-3 Access ISP -> Tier-2 Regional ISP or IXP (Internet Exchange Point where ISPs peer directly) -> Tier-1 Backbone ISP -> Authoritative DNS or Origin Server`.

### Circuit switching vs. packet switching

* **Circuit switching (old telephone networks):** Reserves a dedicated end-to-end channel for the entire call. Silence wastes reserved capacity, and setup takes time before any data flows.
* **Packet switching (the Internet):** Splits traffic into independent packets carrying destination addresses so many flows share links dynamically (**statistical multiplexing**). Bursty flows pack efficiently, and routers steer around broken cables automatically.

### OSI (7 layers) vs. TCP/IP (4 layers) and encapsulation

Mailing a report across cities mirrors encapsulation. **L7 Application** (HTTP, DNS, SMTP) writes the payload (*Data*; OSI splits this into Application, Presentation/TLS, and Session). **L4 Transport** (TCP or UDP) places it inside a numbered folder (*Segment* or *Datagram*, adding 20 B TCP or 8 B UDP). **L3 Network** (IPv4, IPv6, ICMP) seals it inside an envelope with home addresses (*Packet*, adding 20 B IPv4 or 40 B IPv6). **L2 Data Link** (Ethernet, Wi-Fi) puts it in a local truck crate with next-hop MAC addresses and a checksum seal (*Frame*, adding 14 B Ethernet header plus 4 B FCS trailer = 18 B). **L1 Physical** moves raw bits over copper, fiber, or radio.

```text
+--------------+--------------+--------------+-------------------------+---------+
| Eth Hdr 14 B | IPv4 Hdr 20B | TCP Hdr 20 B |  App Data (<= 1460 B)   | FCS 4 B |
+--------------+--------------+--------------+-------------------------+---------+
               <-------------- Standard 1500 B Ethernet MTU ----------->
               Total TCP/IPv4/Ethernet header and trailer overhead = 58 B per packet
```

* **IPv4 vs. IPv6 overhead (Practice Q4, smart-city camera):** A `1,200 B` video payload plus `12 B` RTP, `8 B` UDP, `20 B` IPv4, and `18 B` Eth/FCS totals `58 B` overhead in a `1,258 B` frame (`4.61%`). Switching to **IPv6 (`40 B` header)** adds `20 B`, giving `78 B` overhead in a `1,278 B` frame (`6.10%`) and trimming net payload rate on a `100 Mbps` link from `95.39 Mbps` to `93.90 Mbps`. Larger `1,400 B` payloads reduce overhead percentage, yet increase packetization delay and make each dropped packet erase more video.
* **Silent MTU black hole (1.2 MB transfer):** Every link enforces a maximum frame size (MTU, usually `1500 B` on Ethernet). When a `1500 B` packet with `DF = 1` (Don't Fragment) hits a `1400 B` tunnel, the router drops it and sends an **ICMP Type 3 Code 4 (Fragmentation Needed)** reply. If a firewall drops ICMP, the sender never learns the path MTU. Small handshake packets pass while bulk file transfers stall silently.
* **Course boundaries:** CNNP owns the real protocol stack, sockets, campus routing, and timing budgets. CDIS owns cloud networking abstractions (VPC, ALB, Route 53). SDSR owns distributed systems at scale.

## 2. Four-term delay equation, min-cut throughput, and three-point captures

```mermaid
flowchart LR
    P["1. Processing Delay (d_proc)<br/>Header and LPM route lookup (microseconds)"] --> Q["2. Queueing Delay (d_queue)<br/>Waiting in router buffer<br/>(only random / bursty term)"]
    Q --> T["3. Transmission Delay (L / R)<br/>Packet bits L / link rate R"]
    T --> Pr["4. Propagation Delay (dist / s)<br/>Distance / speed (fiber ~ 2x10^8 m/s)"]
```

$$d_{\text{total}} = \sum_{\text{hops}} \left(d_{\text{proc}} + d_{\text{queue}} + \frac{L}{R} + \frac{\text{dist}}{s}\right)$$

* **Min-cut bottleneck throughput ($\min_i R_i$):** On a 3-hop path of `100 Mbps -> 50 Mbps -> 80 Mbps`, maximum sustained throughput is `50 Mbps`, never the average.
* **Three-point captures and hop-by-hop mutations:** Tapping traffic at the source host, switch trunk, and router egress isolates where delay or drops occur. Across a **switch trunk**, an 802.1Q VLAN tag is added or removed while MAC and IP stay unchanged. Across an **L3 router** (without NAT), Source and Destination **IP stay identical**, Source and Destination **MAC rewrite** for the next hop, **IPv4 TTL decrements by 1**, and the **IPv4 header checksum recomputes**. IPv6 decrements Hop Limit and carries no base-header checksum.

## 3. Queueing, Little's Law, BDP, VoIP percentiles, and bufferbloat

* **Little's Law ($L = \lambda W$):** If 2 customers enter a shop per minute and each stays 5 minutes, 10 people are inside on average. The same relation holds for router queues, web concurrency (`RPS x latency`), and TCP in-flight bytes (`Throughput x RTT`).
* **M/M/1 queueing knee ($\rho = \lambda / \mu$):** $W_q = \frac{\rho}{1 - \rho} \cdot \frac{1}{\mu}$. Delay stays tame below 80% utilization (`0.80`), then climbs steeply. At `0.95` utilization, queueing delay is `19x` higher than at `0.50`. Real internet traffic is bursty rather than smooth Poisson, so measure real percentiles (`p50`, `p95`, `p99`) and jitter (`p99 - p50`).
* **Buffer fill time and multi-link delivery (`CNNP Problems`):** With `800 pkt/s` arriving, `600 pkt/s` draining, and a `500`-packet buffer, net buildup is `200 pkt/s`, filling the buffer in `500 / 200 = 2.5 seconds`. Across three links with `1%`, `2%`, and `3%` loss, end-to-end delivery is $0.99 \times 0.98 \times 0.97 = \mathbf{94.11\%}$.
* **BDP and window cap (Practice Q9, Mumbai-Frankfurt `1 Gbps`, `120 ms` RTT):** $\text{BDP} = 10^9 \times 0.120 = 120\text{ Mbit} = \mathbf{15\text{ MB}}$ (`10,000` packets of `1500 B`). With an unscaled `64 KB` (`65,536 B`) TCP window, max throughput stalls at $\frac{65,536 \times 8}{0.120} = \mathbf{4.37\text{ Mbps}}$ (`0.44%` utilization). Moving `10 GB` takes roughly `5.1 hours` at 64 KB vs. `80 seconds` with a `15 MB` scaled window.
* **VoIP percentiles and jitter buffers (Practice Q10):** Across 20 samples (`20` to `26 ms`, plus three spikes at `150`, `180`, and `200 ms`), the mean is `45.8 ms` and median is `23 ms`, both well below VoIP's `150 ms` ceiling. Yet `p95 = 180 ms` and `p99 = 200 ms`, so 15% of packets arrive late. A fixed `40 ms` jitter buffer drops all three spikes, whereas an **adaptive jitter buffer** widens playout delay during bursts. Pair it with QoS/DSCP marking and AQM.
* **Bufferbloat ("dashboard green all night") and AQM:** A 200-packet (`1500 B`) buffer on a `10 Mbps` link adds $\frac{200 \times 1500 \times 8}{10^7} = \mathbf{240\text{ ms}}$ of standing delay while showing `0.00%` loss and 96% utilization. Adding RAM worsens delay. Fix it with **Active Queue Management (AQM)** (`RED`, `CoDel`, `FQ-CoDel`), which drops or ECN-marks packets early to keep queues short.

# CO2: Module 2 - Sockets, C10K, Lab 9/10 TCP, and TLS 1.3 (15 marks)

## 1. POSIX sockets, framing, six bugs, and server vs. network timeout PBQ

A socket is an OS file descriptor representing one side of a network connection, uniquely addressed by a 5-tuple: `(protocol, src_ip, src_port, dst_ip, dst_port)`.

```mermaid
flowchart LR
    S["socket()"] --> B["bind()"] --> L["listen(fd, backlog)<br/>SYN Queue + Accept Queue"] --> A["accept()"] --> RW["recv() / send() loop"] --> C["close()"]
```

* **`SOCK_STREAM` (TCP) vs. `SOCK_DGRAM` (UDP):** TCP provides a reliable byte stream (`listen/accept/connect/send/recv`). UDP sends independent datagrams (`sendto/recvfrom`) and preserves message boundaries, leaving reliability (sequence numbers, ACKs, timers, retransmissions) to application code.
* **Queues behind `listen()`:** The kernel maintains a **SYN queue** for half-open handshakes and an **Accept queue** for completed handshakes waiting on `accept()`.
* **Why framing is required:** TCP delivers a byte stream rather than discrete messages. One `send(1000 B)` can split across two `recv()` calls, or three writes (`HELLO\nWORLD\nNETWORK\n`) can merge into one buffer. Use fixed-length, delimiter-based (`\r\n`), or length-prefixed framing.
* **Six classic socket bugs:** Ignoring partial `read()`/`write()` loops, omitting framing, treating `EAGAIN`/`EWOULDBLOCK` on non-blocking fds as fatal, crashing on `SIGPIPE` when writing to a closed peer (ignore `SIGPIPE`, handle `EPIPE`; clean peer close returns `0` from `recv()`), confusing `close()` with half-close (`shutdown(fd, SHUT_WR)`), and omitting connect/read/write timeouts.
* **Server vs. network timeout PBQ ("service fine until it wasn't"):** When clients time out while server CPU, RAM, and app logs look normal, run three checks: (1) capture simultaneously at client and server to see whether SYNs arrive and SYN-ACKs return, (2) read `ss -lnt` accept-queue and `listen-overflow` counters because kernel-dropped handshakes look like packet loss to clients, and (3) check firewall/NAT `conntrack` table usage because a full table drops new connections while existing sessions survive.

## 2. HTTP/1.1 RTT math, DNS failover, C10K, and backpressure

* **Cold vs. warm HTTP/1.1 load:** Cold first load pays `DNS (60 ms) + TCP (40 ms) + TLS (80 ms) + HTTP (40 ms) = 220 ms`. Warm subsequent requests reuse cached DNS and persistent `Keep-Alive` connections, taking just `40 ms`.
* **DNS-only vs. proxied L7 failover (Cloudflare Docs):** DNS-only load balancing (gray cloud, 30 s default TTL) removes failed IPs from authoritative answers, yet ISP resolvers often cache stale answers for hours and clients cannot use WAF, session affinity, endpoint drain, or Least-Outstanding-Requests steering. Proxied L7 load balancing (orange cloud / ALB) keeps public Anycast edge IPs fixed, hides origins, fails over immediately (**Zero-Downtime Failover**: None, Temporary, or Sticky), and supports **CNAME Flattening** at the zone apex (note: flattening all CNAMEs breaks third-party domain/DKIM verification, and proxied records default to Auto TTL = `300 s`).

### C10K concurrency and backpressure (`Module-2 Scenario 5`)

| Concurrency model | Cost at 10,000 connections | Verdict |
| :--- | :--- | :--- |
| Thread-per-connection | `1 MB` stack x `10,000` = `10 GB` RAM plus heavy context switching | Fails memory and CPU limits |
| `select()` | $O(N)$ scan, copies fd sets, hard `FD_SETSIZE = 1,024` ceiling | Breaks above 1,024 sockets |
| `poll()` | $O(N)$ scan, copies full `pollfd` array per call | Slow with mostly idle sockets |
| `epoll()` / `kqueue()` | $O(1)$ ready list; `16 KB` x `10,000` = `160 MB` RAM (62.5x less) | Standard C10K choice. LT re-fires while unread bytes remain; ET (`EPOLLET`) fires once and requires non-blocking drain to `EAGAIN` |

* **Backpressure calculation:** An upstream producer at `5 Mbps` feeding a `2 Mbps` mobile client builds `3 Mbps` (`375 KB/s`) of excess data. A `4 MB` (`4,000 KB`) high watermark fills in `4,000 / 375 = 10.67 seconds`. The proxy must disable `EPOLLIN` on the producer and watch `EPOLLOUT` on the slow client until the queue drops below its low watermark. Without backpressure, `500` slow clients burn $500 \times 375\text{ KB/s} \times 3,600\text{ s} = \mathbf{675\text{ GB/hr}}$ and trigger an OOM kill.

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

* **`TIME_WAIT` ($2 \times \text{MSL}$):** Absorbs stray delayed packets before port reuse and lets the active closer re-ACK the peer's `FIN` if the final `ACK` was dropped.
* **Week 9 and 10 C TCP lab stack (`tcp9.c`, `tcp10.c`, `rto.c`):** Runs over virtual device `tun0` pairing Linux kernel `10.0.0.1` against user-space stack `10.0.0.2`, tested under `tc netem` **10% loss and 50 ms delay**. Server states: `LISTEN_S -> SYN_RCVD -> ESTABLISHED -> LAST_ACK` (`RST 0x04` resets to `LISTEN_S`). Flag masks: `FIN=0x01`, `SYN=0x02`, `RST=0x04`, `PSH=0x08`, `ACK=0x10` (`SYN|ACK=0x12`, `PSH|ACK=0x18`, `FIN|ACK=0x11`). Sequence wrap-around past $2^{32}-1$ uses signed 32-bit subtraction: **`(int32_t)(ack - c.snd_una) > 0`**.
* **Seq/ACK reassembly (`Module-2 Q6`):** Client ISN `5000`, server ISN `9000`. Four `1,000 B` segments (`5001-9000`) are sent. Seg 2 (`6001-7000`) drops, so Seg 3 and Seg 4 buffer out-of-order and emit duplicate ACK `6001`. Retransmitting Seg 2 yields cumulative **ACK `9001`**.
* **Exact Lab 10 `rto.c` trace (RFC 6298: `RTO_INIT=1000`, `RTO_MIN=200`, `RTO_MAX=60000 ms`):**
  $$\text{1st sample } R:\quad \text{SRTT}=R,\quad \text{RTTVAR}=\frac{R}{2},\quad \text{RTO}=\text{clamp}(\text{SRTT}+4\cdot\text{RTTVAR})$$
  $$\text{Later samples:}\quad \text{SRTT}=\frac{7}{8}\text{SRTT}+\frac{1}{8}R,\quad \text{RTTVAR}=\frac{3}{4}\text{RTTVAR}+\frac{1}{4}|\text{SRTT}-R|,\quad \text{RTO}=\text{SRTT}+\max(G, 4\cdot\text{RTTVAR})$$
  * Sample 1 (`100 ms`): `SRTT = 100.0`, `RTTVAR = 50.0`, **`RTO = 300.0 ms`**.
  * Sample 2 (`140 ms`): `SRTT = 105.0`, `RTTVAR = 47.5`, **`RTO = 295.0 ms`**.
  * Sample 3 (`60 ms`): `SRTT = 99.375`, `RTTVAR = 46.875`, **`RTO = 286.875 ms`**.
  * Timeouts 1 and 2 double RTO: **`573.750 ms`** then **`1147.500 ms`** (clamped to `[200 ms, 60 s]`).
  * **Karn's rule:** Skip `rto_sample()` whenever `s->retx == 1`, because an ACK for a retransmitted segment has an ambiguous send timestamp.
* **Window Scale (RFC 7323, "13 Mbit/s transfer"):** Negotiated only in the initial SYN. An unscaled 16-bit receive window (`65,535 B`) at `40 ms` RTT caps a `1 Gbps` link at `(65,535 x 8) / 0.040 = 13.11 Mbit/s` (`5 MB` BDP). Also know three causes of **"the upgrade that made it slower"**: oversized router buffers (bufferbloat), **Nagle + Delayed ACK** stalling tiny writes (fix with `TCP_NODELAY`), or an overlay tunnel cutting MTU without MSS clamping.

### Congestion control (Oct 1986 collapse and TCP Reno trace)

After the October 1986 congestion collapse (1,000x throughput drop), Van Jacobson bounded in-flight bytes by $\min(\text{cwnd}, \text{rwnd})$.

* **TCP Reno trace (`cwnd = 1 MSS`, `ssthresh = 16 MSS`, 3 dup ACKs at RTT 8, timeout at RTT 13):**
  * Slow Start (doubles/RTT): RTT 1=`1`, 2=`2`, 3=`4`, 4=`8`, 5=`16` (enters Congestion Avoidance).
  * Congestion Avoidance (+1/RTT): RTT 6=`17`, 7=`18`, 8=`19` -> **3 dup ACKs** (Fast Retransmit + Fast Recovery: `ssthresh = 9`, `cwnd = 9`, stays in CA).
  * Post-recovery CA: RTT 9=`10`, 10=`11`, 11=`12`, 12=`13`, 13=`14` -> **Timeout** (`ssthresh = 7`, `cwnd = 1`, back to Slow Start).
  * Recovery Slow Start: RTT 14=`2`, 15=`4`.
* **Families and Mathis:** **Tahoe** resets `cwnd -> 1` on any loss. **Reno** halves on 3 dup ACKs. **CUBIC** uses cubic growth for high-BDP pipes. **BBR** estimates bottleneck bandwidth and min RTT (outperforming loss-based TCP on wireless links). **ECN** marks packets before drops. **Mathis** ($\text{Throughput} \propto \frac{\text{MSS}}{\text{RTT}\sqrt{p}}$) exposes RTT unfairness: a `10 ms` flow grabs roughly `10x` the bandwidth of a `100 ms` flow sharing the same bottleneck.
* **TLS 1.3 (RFC 8446) and CO2 interop gate:** 1-RTT handshake (0-RTT carries replay risk), mandatory forward secrecy, **SNI** (virtual host selection), and **ALPN** (`h2` vs. `http/1.1`). Bank portal fixes (`Module-2 Q8`): `"Not trusted"` -> missing intermediate CA; `"Name mismatch"` on bare domain -> root domain absent from certificate **SAN**; old terminal failure -> TLS 1.3-only server vs. TLS 1.2 client. The CO2 interop gate requires a verified 1 MB bidirectional transfer against an unmodified Linux kernel TCP peer under `tc netem` delay and loss.

# CO3: Module 3 - Addressing, OSPF, NAT, FHRP, BGP, and overlays (15 marks)

## 1. CIDR, VLSM vs. FLSM, summarization, IPv6/NAT64, DHCP relay, and DNS zones

* **VLSM recipe:** Apply growth first (`+60%` = $\lceil\text{hosts}\times 1.6\rceil$, so `100` hosts become `160`, needing `/24` instead of `/25`), then sort largest to smallest on power-of-2 boundaries ($2^{32-n}-2 \ge \text{hosts}$). On `192.168.10.0/24`: CS `100` (`/25`: `.0-.127`), ECE `50` (`/26`: `.128-.191`), Library `25` (`/27`: `.192-.223`), Admin `12` (`/28`: `.224-.239`), three P2P links (`/30`s: `.240, .244, .248`), `.252/30` free. Fixed-length `/25` across 7 subnets needs `896` IPs and fails.
* **Route summarization ("summary never advertised"):** OSPF ABRs and BGP speakers advertise a summary prefix only when at least one more-specific constituent route is active in the RIB or area. Pair summaries with a local **`Null0` discard route** so packets to unallocated holes drop instead of looping back to a default route.
* **IPv6 and NAT64:** A `/48` split into `/64` LANs gives $64 - 48 = 16$ subnet bits (`65,536` subnets) and a 64-bit IID. Compress leading zeros per group and collapse one longest zero run with `::` (`2001:0db8:abcd:0002:0000:0000:0000:0010` -> `2001:db8:abcd:2::10`). Multicast **Neighbor Solicitation (NDP)** replaces broadcast ARP. **NAT64** translates between IPv6-only clients and IPv4-only servers.
* **DHCP relay and DNS zones:** Because DHCP `Discover` is a broadcast blocked by routers, a **DHCP Relay Agent** converts it to unicast and sets **`giaddr`** (tells the server which pool to pick), **`hops`**, and optional **Option 82**. No-IP debug order: L1/L2 link -> DHCP/relay -> IP/mask/gateway -> DNS. Five DNS zones: **Forward** (`A`/`AAAA`), **Reverse** (`PTR`), **Primary** (read-write), **Secondary** (read-only), **Stub** (`SOA`/`NS`/glue).

## 2. Control vs. data plane, OSPF, NAT/Twice NAT, FHRP, BGP, and overlays

```mermaid
flowchart LR
    CP["Control Plane<br/>OSPF (RFC 2328) / BGP / Static<br/>Computes Routing Table (RIB)"] -->|Installs best routes| DP["Data Plane<br/>1. Longest-Prefix Match (LPM)<br/>2. TTL-1 and IPv4 checksum<br/>3. ARP for next-hop MAC"]
```

* **Route selection tie-breaker:** (1) Longest-Prefix Match (`/24` beats `/16` and `/0`), (2) Lower Administrative Distance (**Internal EIGRP `90` < OSPF `110` < RIP `120`**), (3) Lower metric.
* **Distance-vector vs. OSPF:** Distance-vector protocols gossip hop counts and suffer count-to-infinity loops (mitigated by **split horizon**, **poison reverse**, and **hold-down / triggered updates**). **OSPF (RFC 2328)** synchronizes a shared Link-State Database (LSDB) and runs Dijkstra SPF.
* **OSPF architecture (`3.3..pptx`):**
  * **Five packet types:** `1. Hello` -> `2. DBD` (LSDB summary) -> `3. LSR` (request) -> `4. LSU` (flood LSAs) -> `5. LSAck`.
  * **Seven neighbor states:** `Down -> Init -> 2-Way -> ExStart -> Exchange -> Loading -> Full` (non-DR/BDR peers stay in `2-Way`).
  * **DR/BDR adjacency savings (6-router LAN):** Full mesh needs $n(n-1)/2 = \mathbf{15}$ adjacencies. DR + BDR cuts this to $2n - 3 = \mathbf{9}$.
  * **Multi-area OSPF and LSAs:** Backbone Area 0 plus edge areas connected by **ABRs** isolate local link flaps. **LSA Type 1** = Router (intra-area), **LSA Type 2** = Network (DR, intra-area), **LSA Type 3** = Summary (ABR, inter-area).
  * **Cost and convergence:** $\text{Cost} = \frac{\text{RefBW}}{\text{LinkBW}}$ (`10/100/10 Mbps` at `100M` ref = `10 + 1 + 10 = 21`). Tune Hello/Dead timers plus **BFD** for sub-5s convergence.
* **NAT, Twice NAT, FHRP, BGP, and overlays (`3.4..pptx`):** **PAT** shares public IPs via source ports. **Twice NAT** translates both source and destination IPs at a VPN gateway when overlapping `192.168.0.0/16` networks cannot re-address immediately. On dual-ISP links, couple **HSRP/VRRP uplink tracking** to ISP/BGP health so stateful NAT/firewalls do not drop asymmetric return traffic. **BGP** steers outbound primary traffic via higher **Local Preference** and inbound traffic via **AS-Path Prepending** or **MED**. **VXLAN (+50 B)** and **IPsec** shrink effective inner MTU (`1450 B` or `1400 B`), requiring jumbo underlays or **TCP MSS clamping (`MTU - 40`)** plus unblocked ICMP Packet-Too-Big.

# KL University mid-term scenario playbook (3 x 15 marks)

### Q1 (CO1, 15M): Encapsulation, queueing, and BDP
* **Hyd-Blr transfer (`12,000 B`, `1500 B` MTU, `58 B` headers):** `1460 B` max payload -> **9 packets** (`8x1460 + 1x320`, last frame `378 B >= 64 B` min Ethernet) -> `12,522 B` total wire (`522 B` headers = `4.17%` of wire / `4.35%` over payload).
* **Series links (`100/50/80 Mbps`, `40 Mbps`, `L=200`, `lambda=100`, `20 ms`):** Min-cut `50 Mbps` -> `80%` utilization (M/M/1 knee), $W = 2.0\text{ s}$, BDP = `125 KB` at `20 ms` RTT (`250 KB` if one-way).
* **Data centre (`200 Mbps`, `120 Mbps`, `1,000 B`, queue `50`):** `60%` util, $\lambda = 15,000\text{ pkt/s}$, $W_q = 3.33\text{ ms}$.

### Q2 (CO2, 15M): C10K streaming proxy, Lab 10 TCP, and bank TLS 1.3
* **(a) [5M]** Compare `10k` threads (`10 GB`) vs. `epoll` (`160 MB`). Excess `375 KB/s` fills a `4 MB` watermark in `10.67 s` (`500` clients = `675 GB/hr` OOM), fixed via `EPOLLIN`/`EPOLLOUT` watermark backpressure.
* **(b) [6M]** Trace TCP Reno RTT 1 to 15 (`1..19 -> 9..14 -> 1..4`), RFC 6298 `rto.c` (`1000 -> 300 -> 295 -> 286.875 -> 573.750`), Karn's rule (`retx == 1`), wrap-safe `(int32_t)(ack - snd_una) > 0`, and SYN-only Window Scale (`13.11 Mbps` cap).
* **(c) [4M]** Fix bank TLS 1.3 errors: install intermediate CA chain, add root domain to SAN (with SNI), support TLS 1.2 for legacy terminals, and use a proxied L7 LB over DNS-only failover.

### Q3 (CO3, 15M): Campus VLSM, multi-area OSPF, and dual-ISP failover
* **(a) [5M]** `10.20.0.0/22` Campus VLSM (`100 -> /25`, `60 -> /26`, `50 -> /26`, `28 -> /27`, `20 -> /27`, `12 -> /28`, `P2P -> /30`, core summary `10.20.0.0/23` + `Null0`). Merger collision (`10.0.60-119/24` = 60 segments, `180` vs. `390` person-days; moving all of B to `10.1.0.0/16` keeps single-route summarization).
* **(b) [6M]** Multi-area OSPF (Area 0, ABRs, LSA Types 1/2/3), DR/BDR `15 -> 9`, cost `21`, `LPM -> AD (90 < 110 < 120) -> Metric`, `< 5s` convergence with BFD.
* **(c) [4M]** Couple HSRP/VRRP tracking to ISP uplinks to prevent asymmetric PAT drops, steer BGP with Local Preference and AS-Path Prepending, and clamp TCP MSS on VXLAN/IPsec overlays.
