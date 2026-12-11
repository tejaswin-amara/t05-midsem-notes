# Computer Networks and Network Programming — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Wed, Dec 16, 2026 · 10:00–11:30 AM · 45 Marks (3 × 15M Scenarios) · Labs + Practice Banks Verified

---

## CO1 · The Network as a Measured System (15M)
* **Encapsulation & MTU:** Packet switching beats circuit switching (statistical multiplexing). TCP/IPv4/Eth: `1500 B` MTU → `1460 B` MSS, `58 B` headers (`12,000 B → 9 pkts = 12,522 B`, `4.17%` wire / `4.35%` payload). IPv6 adds `+20 B` (`40 B` header). Blocked ICMP Frag Needed + `DF=1` → **MTU black hole** (`1.2 MB`).
* **Delay, Min-Cut & Captures:** $d=\sum(d_{\text{proc}}+d_{\text{queue}}+\frac{L}{R}+\frac{\text{dist}}{s})$ ($s_{\text{fiber}}\approx 2\times 10^8$). Throughput = **min-cut** ($\min R_i$). Router hop rewrites **MACs**, decrements **TTL/Hop Limit**, updates IPv4 checksum (*IPv6 has NO base checksum!*); IP stays unchanged.
* **Queueing, BDP & VoIP Percentiles:** $L=\lambda W$ · M/M/1 knee `80%`, `19×` at `95%` · Buffer fill `500/(800-600)=2.5s` · Multi-link delivery `0.99×0.98×0.97=94.11%`. $\text{BDP}=\text{BW}\times\text{RTT}$ (`1 Gbps × 120 ms = 15 MB`; `64 KB` window caps at `4.37 Mbps` = `0.44%` util!). VoIP mean `45.8 ms` hides `p95=180 / p99=200 ms` → adaptive jitter buffer + QoS/DSCP! Bufferbloat (`240 ms` @ 0% loss) → **AQM (`RED, CoDel, FQ-CoDel`)**, NOT more RAM!

---

## CO2 · Being the Stack: Sockets, C10K, Lab 9/10 TCP & TLS (15M)
* **Sockets & Timeout PBQ:** `SOCK_STREAM` (TCP framing!) vs `SOCK_DGRAM` (UDP). `listen()` = SYN + Accept queues. 6 bugs: partial I/O, framing, `EAGAIN`, `SIGPIPE`, `SHUT_WR`, timeouts. **Server vs Network Timeout PBQ:** dual capture + `ss -lnt` accept overflows + `conntrack` full.
* **HTTP/DNS & C10K Backpressure:** Cold load `220 ms` vs warm `40 ms`. DNS TTL lag → **proxied L7 LB** (Cloudflare CNAME Flattening at apex). `10k` threads (`10 GB`) vs `epoll` (`160 MB`, $O(1)$); `select` caps at `1024`; **ET** drains to `EAGAIN`. **Backpressure:** `375 KB/s` fills `4 MB` in `10.67 s` (`500` clients = `675 GB/hr` OOM!) → toggle `EPOLLIN`/`EPOLLOUT`!
* **Lab 9/10 TCP Stack & RFC 6298 `rto.c`:** `tun0` (`10.0.0.1` kernel vs `10.0.0.2` stack); states `LISTEN→SYN_RCVD→ESTABLISHED→LAST_ACK`; flags `FIN=0x01, SYN=0x02, RST=0x04, PSH=0x08, ACK=0x10`; wrap-safe **`(int32_t)(ack - snd_una) > 0`**. **`rto.c`:** `INIT=1000, MIN=200, MAX=60000 ms`; `100ms → 100/50/300` → `140ms → 105/47.5/295` → `60ms → 99.375/46.875/286.875` → TO1 `573.750` → TO2 `1147.500`; **Karn's rule (`retx==1`)**. **Window Scale (RFC 7323) ONLY in SYN** (`13.11 Mbps` trap!).
* **TCP Reno & TLS 1.3:** RTT 1–15 trace (`1..19 [3 dup ACK→9] ..14 [TO→1, ss=7] →2→4`). **Tahoe** (`→1`) vs **Reno** vs **CUBIC** vs **BBR** vs **ECN**; **Mathis** RTT unfairness! TLS 1.3: 1-RTT, chain/Root CA, expiry, **SAN**, **SNI**, **ALPN**, legacy TLS 1.2 mismatch; 1 MB Interop Gate (`tc netem` 10% loss/50ms).

---

## CO3 · Addressing, OSPF, NAT, FHRP, BGP & Overlays (15M)
* **VLSM, IPv6 & DHCP Relay:** Largest→smallest (`+60%` growth); FLSM wastes IPs on `/30` P2P links. Summary needs ≥1 active constituent route + `Null0`. IPv6 `/48→/64` = `65,536` subnets, compress `::` once, NDP multicast, **NAT64**. DHCP Relay sets **`giaddr`**, `hops`, **Option 82**. DNS Zones: Forward, Reverse, Primary, Secondary, Stub.
* **OSPF Deep Dive (`3.3..pptx`):** **5 Packets:** `Hello → DBD → LSR → LSU → LSAck`. **7 States:** `Down → Init → 2-Way → ExStart → Exchange → Loading → Full`. **DR/BDR** cuts 6-router LAN adjacencies `n(n-1)/2 = 15` → `2n-3 = 9`! **Multi-Area:** Area 0 + ABRs + **LSA Types 1 (Router), 2 (DR Network), 3 (ABR Summary)**. **Cost** = `RefBW / LinkBW`. **Order:** **LPM → AD (`EIGRP 90 < OSPF 110 < RIP 120`) → Metric**. `<5s` convergence via timers + **BFD**.
* **NAT/FHRP/BGP/Overlays:** PAT shares public IPs; **Twice NAT** bridges overlapping `192.168.0.0/16` VPCs; **HSRP/VRRP** VIP + uplink tracking prevents asymmetric PAT drops; **BGP** outbound **Local Pref**, inbound **AS-Path Prepending / MED**; **VXLAN/IPsec** overlay shrinks MTU (`1450/1400 B` → **MSS clamping** + PMTUD).
