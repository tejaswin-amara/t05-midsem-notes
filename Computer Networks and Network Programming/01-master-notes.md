# Computer Networks and Network Programming — Final Mid-Semester Master Study Guide

> **Standalone Study Guarantee:** Self-contained exam preparation guide covering **100% of Modules 1–3 (CO1–CO3)** for the **Wed, Dec 16, 2026 Mid-Term Examination** (90 minutes · 45 marks · 3 × 15-mark scenario questions). Synthesized from ALL CNNP notebook sources including uploaded **`CO1 Scenario Based Questions.docx`**, **`All-CO- Scenario.pdf`**, **`CO2_Being_the_Stack_Lecture_Slides.pptx`**, **`Module-3 Scenario based Questions.docx`**, KLEF Network Studio SLM, IETF RFC 9293 (TCP), RFC 8446 (TLS 1.3), Linux `epoll(7)`, and Cloudflare Load Balancing / DNS Docs.

---

# CO1 · Module 1: The Network as a Measured System (Weeks 01–02)

## 1. Layering, OSI vs. TCP/IP, Encapsulation & MTU Black Holes

* **Core Insight (SLM Closing Line):** *"Layering is the reason the internet scaled and the reason debugging it is hard. Both come from the same property, so you don't get to keep one and discard the other."*
* **OSI (7 Layers) vs. TCP/IP (4 Layers):** Application / Presentation / Session → **Application** (HTTP/HTTPS, DNS); Transport → **Transport** (TCP for HTTPS, UDP); Network → **Internet** (IPv4/IPv6, ICMP); Data Link + Physical → **Link/Network Access** (Ethernet, Wi-Fi).
* **Encapsulation Overhead & MTU:** Each layer prepends headers (and L2 trailer FCS), shrinking usable payload inside the link **MTU** (typically 1500 B Ethernet).
  * **Max TCP Application Payload (MSS) over standard 1500 B MTU:** $1500 - 20\text{ (IPv4)} - 20\text{ (TCP)} = \mathbf{1460\text{ B}}$.
  * **Silent MTU Black Hole:** If a packet exceeds a downstream MTU with `DF=1` and ICMP *"Fragmentation Needed"* is dropped by a firewall, small handshakes succeed but bulk transfers stall silently (**SLM Scenario: *"The transfer that stopped at 1.2 MB"***).

## 2. Four-Term Delay Equation, Bottleneck Min-Cut & Three-Point Captures

$$d_{\text{total}} = \sum_{\text{hops}} \left(d_{\text{proc}} + d_{\text{queue}} + d_{\text{trans}} + d_{\text{prop}}\right), \qquad d_{\text{trans}} = \frac{L}{R}, \qquad d_{\text{prop}} = \frac{\text{dist}}{s}\;(s_{\text{fiber}} \approx 2\times 10^8\text{ m/s})$$

* **Deterministic vs. Stochastic:** $d_{\text{trans}}$ (serialization), $d_{\text{prop}}$ (physical travel), and $d_{\text{proc}}$ (header lookup) are bounded; **$d_{\text{queue}}$** is the stochastic, congestion-driven term.
* **Min-Cut Throughput:** Maximum path flow equals the **bottleneck link capacity** ($\min_i R_i$), never the average of link speeds.
* **Three-Point Packet Captures:** Capturing simultaneously at client, router/middlebox, and server isolates whether latency, reordering, or drops occur on the access link, inside the router queue, or at the server.

## 3. Utilization, Little's Law, M/M/1 Knee, BDP, Tail Percentiles & Bufferbloat

* **Little's Law (Universal):** $L = \lambda W$ (items in system = arrival rate × average residence time).
* **M/M/1 Queueing Knee:** For $\rho = \lambda / \mu < 1$: $W_q = \frac{\rho}{1-\rho}\cdot\frac{1}{\mu}$. Hits the **knee near $\rho \approx 0.80$**; at $\rho = 0.95$, queueing delay is **$19\times$** that at $\rho = 0.50$ ($\frac{0.95/0.05}{0.50/0.50} = 19$). Real bursty traffic deviates from M/M/1 → treat M/M/1 for shape/intuition and measure real **`p50` / `p95` / `p99`** and **jitter (`p99 - p50`)**.
* **Bandwidth-Delay Product (BDP):** $\text{BDP} = \text{Bandwidth} \times \text{RTT}$ (bytes in flight needed to fill the pipe; e.g., `100 Mbps × 40 ms = 4 Mbit = 500 KB`). If window $< \text{BDP}$, throughput caps at $\text{Window}/\text{RTT}$.
* **Bufferbloat (SLM Scenario: *"The dashboard that was green all night"*):** A 10 Mbit/s link with a 200-packet buffer (1500 B each) holds $200 \times 1500 \times 8 = 2.4\text{ Mbit} \implies \frac{2.4\text{ Mbit}}{10\text{ Mbit/s}} = \mathbf{240\text{ ms}}$ standing queueing delay! Throughput looks "healthy" (96% line rate) and loss is `0.00%` **precisely because the oversized buffer swallowed and delayed every packet**—invisible to average/loss dashboards, caught immediately by `p99` RTT.

---

# CO2 · Module 2: Being the Stack — Sockets, HTTP, DNS, Concurrency, TCP & TLS (Weeks 04–07)

## 1. POSIX Sockets, `listen()` Queues, Framing & Six Classic Bugs

* **Socket Lifecycle & 5-Tuple:** Server: `socket() → bind() → listen() → accept() → recv()/send() → close()`. Client: `socket() → connect() → send()/recv() → close()`. Identified by `(proto, src_ip, src_port, dst_ip, dst_port)`.
* **`listen(fd, backlog)` Queues:** Kernel maintains a **SYN queue** (half-open) and **Accept queue** (completed 3-way handshakes awaiting `accept()`), sized via Little's Law.
* **Framing & Six Traps:** TCP is an unstructured byte stream (**one `send()` $\neq$ one `recv()`**) → requires **fixed-length**, **delimiter-based**, or **length-prefixed** framing (with defined header size & network byte order). Handle: (1) partial `read()`/`write()` loops, (2) framing, (3) `EAGAIN`/`EWOULDBLOCK` on non-blocking sockets, (4) `SIGPIPE`/`EPIPE`, (5) half-close (`shutdown(SHUT_WR)`), (6) connect/read/write **timeouts & deadlines** (too short rejects healthy slow ops; too long amplifies overload).

## 2. HTTP/1.1, DNS Diagnosis & C10K Concurrency (`epoll` / `kqueue` + Backpressure)

* **HTTP/1.1 & RTT:** Persistent connections avoid repeated handshakes, but sequential request-response exchanges multiply RTT (`DNS + TCP + TLS + HTTP`).
* **DNS Diagnosis & Load Balancing:** Check queried name, response code, answer, **TTL**, resolver, and timing (`dig`, `nslookup`, `host`). **SLM Scenario (*"The failover that took a day"*):** DNS health check switched records in 90 s, yet 40% of merchants failed for 19 hours because downstream recursive resolvers and clients cached old records (or ignored short TTLs)—verified by Cloudflare Docs: **proxied L7 Load Balancers** hide origin IPs and execute instant edge failover without waiting on downstream DNS caches!
* **C10K Concurrency:**
  * **Thread-per-connection:** Simple blocking code, but stack RAM & context switching explode at 10k clients.
  * **`select()`:** $O(N)$ scan, copies fd sets each call, hard `FD_SETSIZE = 1024` cap.
  * **`poll()`:** $O(N)$ scan, removes 1024 cap, still copies `pollfd` array each call.
  * **`epoll()` (Linux) / `kqueue()` (BSD/macOS):** $O(1)$ kernel ready list. **Level-Triggered (LT)** re-notifies while ready; **Edge-Triggered (ET)** notifies on state change → requires non-blocking drain to `EAGAIN`.
  * **Backpressure:** End-to-end discipline (pause reads, bound queues, throttle/reject producers) so fast producers don't OOM slow consumers.

## 3. TCP Reliability, State Machine, RTO, Congestion Control & TLS 1.3

```text
[CLOSED] ──(SYN)──► [SYN_SENT] ──(SYN+ACK / ACK)──► [ESTABLISHED]
                                                          │ (Active Close: FIN)
[CLOSED] ◄──(2*MSL)── [TIME_WAIT] ◄──(FIN / ACK)── [FIN_WAIT_2] ◄──(ACK)── [FIN_WAIT_1]
```

* **TCP vs. UDP:** TCP = reliable, ordered byte stream, flow (`rwnd`) & congestion (`cwnd`) control; UDP = connectionless datagrams preserving message boundaries with zero built-in recovery.
* **Sequence Wrap, Reassembly & `TIME_WAIT`:** 32-bit byte sequence numbers wrap mod $2^{32}$; cumulative ACKs specify next expected byte; receiver buffers out-of-order segments and advertises `rwnd`. Active closer enters **`TIME_WAIT` ($2\times\text{MSL}$)** to absorb delayed duplicate segments and re-ACK a lost final ACK.
* **Jacobson/Karels RTO & Karn's Rule:**
  $$\text{SRTT} = \frac{7}{8}\text{SRTT} + \frac{1}{8}R, \quad \text{RTTVAR} = \frac{3}{4}\text{RTTVAR} + \frac{1}{4}|\text{SRTT} - R|, \quad \text{RTO} = \text{SRTT} + \max(G,\, 4\cdot\text{RTTVAR})$$
  * *Worked RTO Check:* Initial `SRTT=100 ms, RTTVAR=20 ms, G=10 ms`, new non-retransmitted sample `R=140 ms`: $\text{SRTT} = 87.5 + 17.5 = \mathbf{105\text{ ms}}$; $\text{RTTVAR} = 15 + 0.25(40) = \mathbf{25\text{ ms}}$; $\text{RTO} = 105 + \max(10, 100) = \mathbf{205\text{ ms}}$.
  * **Karn's Algorithm:** Never update `SRTT` from retransmitted segments (retransmission ambiguity). **Nagle + Delayed ACK** stalls small interactive writes (`TCP_NODELAY` / write coalescing).
* **SLM Scenario (*"The transfer that ran at exactly 13 Mbit/s"*):** On a 1 Gbit/s link with ~40–42 ms RTT, an unscaled 16-bit TCP window maxes at `65,535 B` $\implies \frac{65,535 \times 8}{0.040} = \mathbf{13.11\text{ Mbit/s}}$ (`12.48 Mbit/s` at 42 ms — ~1.3% of link!). **TCP Window Scaling** is negotiated **only in the SYN**; omitting it permanently caps speed!
* **Congestion Control:** Effective in-flight = $\min(\text{cwnd}, \text{rwnd})$. **Slow Start** (exponential/RTT to `ssthresh`) → **AIMD** (+1 MSS/RTT, ×0.5 on loss) + **Fast Retransmit** (3 dup ACKs) + **Fast Recovery**.
  * **Mathis Relation:** $\text{Throughput} \propto \frac{\text{MSS}}{\text{RTT}\cdot\sqrt{p}}$ (high RTT or loss kills classic loss-based TCP even on fast links).
  * **CUBIC** (cubic time growth, high-BDP Linux default), **BBR** (model-based pacing using estimated bottleneck BW & min RTT), **ECN** (router marks packets instead of dropping before queue overflow).
* **TLS 1.3 & Interop Gate:** **1-RTT handshake** (0-RTT has replay risk), mandatory **certificate validation** (chain to trusted root CA, validity dates, hostname match, trust anchor), **SNI** (virtual host), **ALPN** (negotiates `h2`/`http/1.1` in handshake without extra RTT). **CO2 Interop Gate:** 1 MB bidirectional transfer against an unmodified Linux TCP peer under injected delay & loss—verified via logs, checksums, and captures.

---

# CO3 · Module 3: Addressing, Routing & Internetworking (Weeks 03 & 08)

## 1. CIDR, VLSM, Route Summarization, IPv6, DHCP Relay & DNS Zones

* **VLSM & Summarization:** Always sort subnets **largest-to-smallest**, apply growth factor first when specified (e.g., **+60% growth** = $\lceil \text{current} \times 1.6 \rceil$, so `100 × 1.6 = 160 → /24` instead of `/25`), round up to power-of-2 block ($2^{32-n} - 2 \ge \text{hosts}$), align on block boundaries to eliminate overlap, then summarize contiguous prefixes at the core router.
* **IPv6 Addressing:** 128 bits total; ISP `/48` → `/64` leaves **$64 - 48 = 16$ subnet bits** ($2^{16} = \mathbf{65,536}$ `/64` subnets) and **64 interface-ID bits**. Compression drops leading zeros in each hextet and replaces one longest run of all-zero hextets with `::` (e.g., `2001:0db8:abcd:0002:0000:0000:0000:0010` → **`2001:db8:abcd:2::10`**). IPv6 **Neighbor Solicitation** uses solicited-node multicast (no ARP broadcast storms!).
* **DHCPv4 Relay & DNS Zones:** DHCP **DORA** (`Discover` is L2/L3 broadcast because client has no IP yet). Routers block broadcasts → **DHCP Relay Agent** converts broadcast Discover to unicast toward central DHCP server.
  * **DNS Zones (Module-3 Scenario 2):** **Forward lookup zone** (hostname → IP via `A`/`AAAA`), **Reverse lookup zone** (IP → hostname via `PTR`), **Primary zone** (read-write authoritative master), **Secondary zone** (read-only replicated copy), **Stub zone** (stores only `SOA`/`NS`/glue records pointing to authoritative servers).

## 2. Forwarding (LPM + ARP), Routing Protocols (DV vs. OSPF), NAT, FHRP, BGP & Overlays

* **Control vs. Data Plane:** Control plane builds routing tables; data plane forwards via **Longest-Prefix Match (LPM)**, decrements TTL, updates IPv4 checksum, and resolves next-hop MAC via **ARP**.
* **Route Selection Order:** **1. Longest Prefix Match** → **2. Administrative Distance (AD)** (e.g., OSPF `110` beats RIP `120` for identical prefix!) → **3. Protocol Metric**.
* **Distance-Vector (RIP) vs. Link-State (OSPF):**
  * **DV:** Exchanges neighbor distance vectors (Bellman-Ford); slow convergence, **count-to-infinity** loops (mitigated by **split horizon**, **poison reverse**, **hold-down / triggered updates**).
  * **OSPF:** Discovers neighbors (`Hello`), floods LSAs to build identical **LSDB**, runs **Dijkstra SPF**. Sub-5s convergence via tuned Hello/Dead timers, fast LSA throttling, or BFD.
* **NAT/PAT, FHRP (HSRP/VRRP), BGP & Overlays:**
  * **PAT (NAT Overload):** Maps multiple private `IP:port` pairs to one public IP using distinct translated source ports.
  * **FHRP (HSRP/VRRP):** Routers R1/R2 share a **Virtual IP (VIP)** default gateway; if active router fails, standby assumes VIP seamlessly without reconfiguring hosts.
  * **BGP Dual-Uplink Policy:** Path-vector **policy** protocol between ASes (prefers primary ISP-A over backup ISP-B via **Local Preference** outbound and **AS-Path Prepending / MED** inbound). Two ISPs alone still black-hole without FHRP + BGP health/failover + matching NAT!
  * **Overlays / Tunnels:** Encapsulating an inner packet inside outer tunnel headers shrinks effective MTU (e.g., `1500 B - 50 B tunnel header = 1450 B` max unfragmented packet). Fix via **PMTUD** (don't block ICMP Type 3 Code 4!) and **TCP MSS clamping**.

---

# KL University Official Solved Scenario Bank (Uploaded CO1–CO3 Scenarios)

### CO1 Solved Numerical Scenarios (`CO1 Scenario Based Questions.docx` & `All-CO- Scenario.pdf`)
1. **Scenario 2 — Hyderabad–Bengaluru File Transfer (15M):** App data = `12,000 B`, L4 = `20 B`, L3 = `20 B`, L2 = `18 B`, MTU = `1500 B`.
   * Total header/trailer overhead/packet = $20 + 20 + 18 = \mathbf{58\text{ B}}$; Max app payload/packet = $1500 - 20 - 20 = \mathbf{1460\text{ B}}$.
   * Packets required = $\lceil 12000 / 1460 \rceil = \mathbf{9\text{ packets}}$ (8 × 1460 B + 1 × 320 B).
   * Total wire bytes = $12000 + 9 \times 58 = \mathbf{12,522\text{ bytes}}$ (`4.17%` overhead).
2. **Scenario 3 — E-Commerce Series Links (15M):** Links `100 / 50 / 80 Mbps` in series; traffic = `40 Mbps`; $L=200\text{ pkts}$, $\lambda=100\text{ pkt/s}$, delay = `20 ms`.
   * Bottleneck min-cut = **50 Mbps** → Utilization $\rho = 40/50 = \mathbf{80\%}$ (right at M/M/1 knee!).
   * Little's Law average time $W = L / \lambda = 200 / 100 = \mathbf{2.0\text{ s}}$.
   * Bottleneck BDP: if `20 ms` is **RTT** → $50\text{ Mbps} \times 0.020\text{ s} = 1\text{ Mbit} = \mathbf{125\text{ KB}}$; *(if `20 ms` is one-way delay, $\text{RTT}=40\text{ ms} \implies \mathbf{250\text{ KB}}$ — state assumption explicitly!)*.
3. **Scenario 5 — Data Centre Performance (15M):** BW = `200 Mbps`, throughput = `120 Mbps`, avg packet = `1000 B` (`8000 bits`), avg queue = `50 pkts`, loss = `2%`.
   * Utilization = $120/200 = \mathbf{60\%}$; $\lambda = \frac{120\times 10^6}{8000} = \mathbf{15,000\text{ pkt/s}}$; Little's Law queueing delay $W_q = \frac{50}{15000} = \mathbf{3.33\text{ ms}}$.

### CO2 Solved Scenario (15M): High-Concurrency HTTPS Gateway & 1 MB Interop Failure
*Scenario:* A server handling 12,000 concurrent HTTPS clients crashes past 1,024 connections under `select()`, caps a 1 Gbit/s (40 ms RTT) transfer at `13.1 Mbps`, and rejects some TLS 1.3 clients during handshake.
* **(a) [5M · BTL3] Concurrency & Window Scale Math:** Explain `select()`'s `FD_SETSIZE = 1024` ceiling and $O(N)$ scan vs **`epoll()`** $O(1)$ ready notifications (non-blocking ET drain to `EAGAIN` + backpressure). Show `65,535 B × 8 / 0.040 s = 13.11 Mbps` → missing **TCP Window Scale option in SYN** caps window below `BDP = 1 Gbps × 0.040 s = 5 MB`.
* **(b) [6M · BTL4] Loss Recovery & RTO Diagnosis:** Under injected delay/loss (CO2 1 MB interop gate), trace 3-dup-ACK Fast Retransmit + AIMD halving (`cwnd/2`) vs RTO timeout reset, Jacobson/Karels RTO (`100/20/10/140 → 205 ms`), and Karn's rule skipping retransmitted RTT samples.
* **(c) [4M · BTL5] TLS 1.3 Failure Checklist:** Diagnose handshake failures across **certificate chain to trusted root CA**, **expiry/validity dates**, **hostname/SAN mismatch**, **SNI**, and **ALPN** (`h2` vs `http/1.1`) mismatch.

### CO3 Solved Numerical Scenarios (`Module-3 Scenario based Questions.docx` & SLM)
1. **Scenario 1 — Campus VLSM on `10.20.0.0/22` (15M):** Sorted demands: Dept1 (100→`/25`), Dept2 (60→`/26`), Lab (50→`/26`), Dept3 (28→`/27`), DC (20→`/27`), Dept4 (12→`/28`), P2P (2→`/30`):
   * `10.20.0.0/25` (`.1–.126`, bc `.127`) · `10.20.0.128/26` (`.129–.190`, bc `.191`) · `10.20.0.192/26` (`.193–.254`, bc `.255`) · `10.20.1.0/27` (`.1–.30`, bc `.31`) · `10.20.1.32/27` (`.33–.62`, bc `.63`) · `10.20.1.64/28` (`.65–.78`, bc `.79`) · `10.20.1.80/30` (`.81–.82`, bc `.83`).
   * Core summary route covering all active subnets (`10.20.0.0 – 10.20.1.255`): **`10.20.0.0/23`** (or full allocated block `10.20.0.0/22`).
2. **Scenario 6 — Office VLSM on `192.168.10.0/24` (15M):** Sales 50 (`/26`, `.0–.63`), HR 25 (`/27`, `.64–.95`), IT 10 (`/28`, `.96–.111`). Single summary route: **`192.168.10.0/25`** (covers `.0–.127`).
3. **Scenario 9 — LPM & AD (15M):** `10.0.0.0/8 → R2`, `10.1.0.0/16 → R3`, `10.1.2.0/24 → R4`, `0.0.0.0/0 → ISP`: `10.1.2.50` → **R4** (`/24`), `10.1.9.5` → **R3** (`/16`), `10.7.7.7` → **R2** (`/8`), `8.8.8.8` → **ISP** (`/0`). Same prefix from RIP & OSPF → **OSPF wins** (`AD 110 < 120`).
4. **SLM P3.6 — Merger Collision (`10.0.0.0/16`):** Company A `.0`–`.119` (`/24`), Company B `.60`–`.189` (`/24`), `3 person-days/segment` → **60 colliding `/24`s** (`180` vs `390` person-days for all 130 of B). Re-addressing all of B into `10.1.0.0/16` preserves clean single-route summarization; in cloud VPCs, use non-overlapping CIDRs or PrivateLink rather than overlapping peering!
