# Computer Networks and Network Programming — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Wed, Dec 16, 2026 · 10:00–11:30 AM · 45 Marks (3 × 15M Scenarios) · BTL3–5 Heavy

---

## CO1 · The Network as a Measured System (15M)
* **Encapsulation & MTU:** Standard TCP/IPv4 MSS over 1500 B MTU = $1500 - 20\text{ (IP)} - 20\text{ (TCP)} = 1460\text{ B}$; L2(18)+L3(20)+L4(20) = `58 B` overhead/pkt. Hyd–Blr `12,000 B` → `9` pkts (`522 B` headers = `4.17%` of `12,522 B` wire / `4.35%` over payload; last frame `378 B >= 64 B` min Ethernet). Blocked ICMP *"Fragmentation Needed"* with `DF=1` → **MTU black hole** (*"transfer stopped at 1.2 MB"*).
* **Delay & Min-Cut:** $d_{\text{total}} = \sum(d_{\text{proc}} + d_{\text{queue}} + \frac{L}{R} + \frac{\text{dist}}{s})$ ($s_{\text{fiber}}\approx 2\times 10^8\text{ m/s}$). Path throughput = **min-cut** ($\min_i R_i$). **3-point captures:** Switch adds VLAN (same MACs); Router rewrites MACs, TTL−1, new checksum.
* **Little's Law & M/M/1:** $L = \lambda W$ · $W_q = \frac{\rho}{1-\rho}\frac{1}{\mu}$ ($\rho=\lambda/\mu$). **Knee $\approx 0.80$**; at $\rho=0.95$, delay is $19\times$ that at $0.50$. Report **`p50`/`p95`/`p99` & jitter (`p99-p50`)**, never mean alone!
* **BDP & Bufferbloat:** $\text{BDP} = \text{BW} \times \text{RTT}$ *(always check RTT vs one-way!)*. Oversized buffers cause **standing delay at 0% loss** (*"dashboard green all night"*: $200\times 1500\times 8 / 10\text{ Mbps} = 240\text{ ms}$!) → fix with **AQM (`RED`, `CoDel`, `FQ-CoDel`)**, NOT more RAM!

---

## CO2 · Being the Stack: Sockets, HTTP, DNS, Concurrency, TCP & TLS (15M)
* **Sockets & Framing:** Server `socket→bind→listen→accept→recv/send→close`; `listen()` feeds **SYN + Accept queues**. TCP is a byte stream (`1 send ≠ 1 recv`) → needs **fixed/delimiter/length-prefixed framing**. Watch partial I/O, `EAGAIN`, `SIGPIPE`, half-close (`SHUT_WR`), timeouts/deadlines.
* **Server vs. Network Timeout PBQ (`N+98` & *"Service Fine Until It Wasn't"*):** (1) Simultaneous client+server capture, (2) `ss -lnt` / `listen-overflow` counters (looks like packet loss to client!), (3) firewall/NAT conntrack table full (drops *new* flows only!).
* **HTTP & DNS:** RTT adds up across `DNS + TCP + TLS + HTTP`. DNS caching / ignored TTLs cause slow failover (*"failover that took a day"* → fix with **proxied L7 LB**).
* **C10K:** `select()` ($O(N)$, 1024 cap) → `poll()` ($O(N)$) → **`epoll()`/`kqueue()`** ($O(1)$). **LT** re-fires; **ET** drains non-blocking to `EAGAIN` + **backpressure**.
* **TCP Mechanics & CC:** `TIME_WAIT` ($2\times\text{MSL}$); 32-bit seq wrap; **Window Scale negotiated ONLY in SYN** (RFC 7323; omitting caps 1 Gbps / 40 ms at **13.11 Mbps**!). *"Upgrade that made it slower"* = bigger buffers (bufferbloat) / Nagle+Delayed ACK / MTU drop.
  * **RTO (RFC 6298):** $\text{SRTT}=\frac{7}{8}\text{SRTT}+\frac{1}{8}R$, $\text{RTTVAR}=\frac{3}{4}\text{RTTVAR}+\frac{1}{4}|\text{SRTT}-R|$, $\text{RTO}=\text{SRTT}+\max(G,4\cdot\text{RTTVAR})$. **Karn's rule** skips RTT on retransmissions. Nagle + Delayed ACK (`TCP_NODELAY`).
  * **CC (Oct 1986 Collapse):** $\min(\text{cwnd},\text{rwnd})$; Slow Start → **AIMD** (+1 MSS/RTT, ×0.5 loss) + 3-dup-ACK Fast Retransmit; **Mathis** $\propto \frac{\text{MSS}}{\text{RTT}\sqrt{p}}$ (RTT unfairness!); **CUBIC**, **BBR**, **ECN**.
* **TLS 1.3 & Interop:** **1-RTT** (0-RTT replay risk), validate **chain + validity + hostname + Root CA**, **SNI**, **ALPN** (`h2`/`http/1.1`). Interop gate = 1 MB bidirectional vs unmodified Linux TCP under delay/loss.

---

## CO3 · Addressing, Routing & Internetworking (15M)
* **VLSM & IPv6:** Sort **largest→smallest**, add growth (`+60%` = `ceil(hosts×1.6)`), align, summarize (`192.168.10.0/24` → `/26`+`/27`+`/28` → summary `/25`). *"Summary that was never advertised"* = OSPF/BGP only advertises a summary if ≥1 active constituent route exists in the RIB/area (+ `Null0` discard prevents loops!). IPv6 `/48→/64` = 16 subnet bits (`65,536` subnets), 64-bit IID, compress `::` once; multicast Neighbor Solicitation.
* **DHCP & DNS Zones:** **DORA** + **DHCP Relay** across subnets. Zones: **Forward (`A`/`AAAA`)**, **Reverse (`PTR`)**, **Primary**, **Secondary**, **Stub**.
* **Routing & Selection:** Control vs Data plane (**LPM + ARP + TTL**). Order: **LPM → AD (OSPF 110 < RIP 120) → Metric**. DV count-to-infinity (split horizon, poison reverse, hold-down) vs **OSPF** (RFC 2328: Hello → LSAs → LSDB → Dijkstra SPF, <5s convergence).
* **Resilience & Overlays:** **PAT** shares 1 public IP via ports; **FHRP (HSRP/VRRP)** gives VIP gateway failover; **BGP** selects ISP by **policy** (Local Pref / AS-Path); **Overlay tunnel** cuts MTU (`1500 - 50 = 1450 B` → PMTUD + MSS clamping).
