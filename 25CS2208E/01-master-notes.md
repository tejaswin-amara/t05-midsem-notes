# Computer Networks and Network Programming (`25CS2208E`) — Mid-Semester Master Study Guide

> **Standalone Study Guarantee:** Self-contained exam preparation guide covering **100% of Modules 1–3 (CO1–CO3)** for the **Wed, Dec 16, 2026 Mid-Term Examination** (90 minutes · CO1–CO3). Built from your KLH Y25 Network Studio syllabus & lab progression (`KLH_CSIT_2026-27_CNNP_S11`), IETF RFC 9293 (TCP), IETF RFC 8446 (TLS 1.3), Linux `epoll(7)`, Beej's Guide to Network Programming, and Cloudflare Developer Docs.

---

# CO1 · Module 1: The Network as a Measured System (Weeks 01–02)

## 1. Concept Foundation & Layering vs. Encapsulation

* **Why Layering Exists:** Breaks complex end-to-end communication into modular layers with clear interfaces so physical media, transport reliability, and application protocols can evolve independently.
* **OSI (7 Layers) vs. TCP/IP (4 Layers):** TCP/IP is the operational internet protocol suite; the OSI model remains essential for diagnostic boundaries (for example distinguishing Layer-2 switching/MAC/VLANs from Layer-3 IP routing/LPM).
* **Encapsulation & Header Overhead:** As data moves down the stack, each layer prepends/appends headers (and trailers such as Ethernet FCS), reducing payload efficiency and constraining packet size by the link **MTU (Maximum Transmission Unit)**.
* **MTU Propagation & Silent Black Holes:** When a packet exceeds a downstream link's MTU, IPv4 may fragment (if allowed) or drop the packet when `DF=1`. If ICMP *"Fragmentation Needed"* messages are filtered/dropped along the return path, the sender never learns the smaller path MTU—causing connections to hang after small handshakes (**MTU black hole**).

```text
Application Payload (L7)
  ──► + Transport Header (TCP/UDP, L4)
        ──► + Network Header (IPv4/IPv6, L3)  [constrained by Link MTU]
              ──► + Link Header & Trailer (Ethernet, L2)
                    ──► Physical Bits on Wire / Fiber / RF (L1)
```

## 2. Four-Term Delay Equation, Bottleneck Min-Cut & Captures

$$\text{d}_{\text{total}} = \sum_{\text{hops}} \left(\text{d}_{\text{proc}} + \text{d}_{\text{queue}} + \text{d}_{\text{trans}} + \text{d}_{\text{prop}}\right)$$

* **Deterministic vs. Stochastic Terms:**
  * **Serialization / Transmission delay ($\text{d}_{\text{trans}} = \frac{L}{R}$):** Time required to push all $L$ bits of a packet onto a link of bit-rate $R$.
  * **Propagation delay ($\text{d}_{\text{prop}} = \frac{\text{dist}}{s}$):** Signal travel time across distance $\text{dist}$ at medium speed $s$ ($\approx 2 \times 10^8\text{ m/s}$ in optical fiber).
  * **Processing delay ($\text{d}_{\text{proc}}$):** Per-packet header inspection, lookup, and forwarding overhead at a node.
  * **Queueing delay ($\text{d}_{\text{queue}}$):** The **only stochastic, burst-sensitive term**—caused by contending traffic waiting in buffers before transmission.
* **Path Throughput = Bottleneck Min-Cut:** End-to-end steady-state throughput on a single path is bounded by the **minimum link capacity** along the route ($\min_i R_i$), never the average of link speeds.
* **Three-Point Packet Captures:** Capturing traffic at multiple points along a path (e.g., client, router/middlebox, server) lets you isolate whether delay, reordering, or packet drops happen in transit, inside a middlebox, or at an endpoint.

## 3. Queueing, Little's Law, M/M/1 Knee, BDP & Tail Percentiles

* **Little's Law:**
  $$L = \lambda W$$
  where $L$ is average items in the system, $\lambda$ is average arrival/throughput rate, and $W$ is average time spent in the system.
  * *Practical mappings:* Router queue ($L =$ queued packets, $\lambda =$ packet arrival rate, $W =$ queueing/sojourn time); web service ($L =$ concurrency, $\lambda =$ RPS, $W =$ latency); TCP pipe ($L =$ bytes in flight = **BDP**, $\lambda =$ bandwidth, $W =$ RTT).
* **M/M/1 Queueing Curve & The Knee:**
  For utilization $\rho = \frac{\lambda}{\mu} < 1$ (service rate $\mu$):
  $$W_q = \frac{\rho}{1 - \rho} \cdot \frac{1}{\mu}, \qquad W = \frac{1}{\mu - \lambda} = \frac{1}{1 - \rho} \cdot \frac{1}{\mu}$$
  * As $\rho$ increases, queueing delay stays moderate at low utilization, hits a practical **knee around $\rho \approx 0.80$** (beyond which small traffic surges cause steep latency jumps), and spikes sharply as $\rho \to 1$ (e.g., a $\frac{1}{1-0.95} = 20\times$ total time / $19\times$ queueing multiplier at $\rho = 0.95$).
  * *Honest modeling rule:* Real traffic is bursty/heavy-tailed, so use M/M/1 for **shape and order-of-magnitude intuition**, and measure real `p50` / `p99` empirically.
* **Bandwidth-Delay Product (BDP) & Bufferbloat:**
  $$\text{BDP} = \text{Bandwidth} \times \text{RTT}$$
  * BDP is the amount of data in flight required to keep the pipe full. If the TCP window $W_{\text{win}} < \text{BDP}$, throughput is window-limited ($\approx \frac{W_{\text{win}}}{\text{RTT}}$) rather than achieving full link rate.
  * **Tail Percentiles vs. Mean:** Always report `p50` and `p99` (and `jitter = p99 - p50`); a low average can mask severe tail latency for `p99` users.
  * **Bufferbloat:** Excessively large buffers keep queues saturated during congestion, driving RTT and jitter way up while adding no extra sustained throughput.

### Worked Numerical 1.1 — Delay, BDP & Window-Limited Throughput
*Problem:* A 1 Gbit/s ($125\text{ MB/s}$) link has an RTT of $50\text{ ms}$ ($0.05\text{ s}$). A single TCP transfer achieves only $10\text{ Mbit/s}$ ($1.25\text{ MB/s}$).
1. **BDP:** $1\text{ Gbit/s} \times 0.05\text{ s} = 50\text{ Mbit} = \mathbf{6.25\text{ MB}}$ ($6,250,000$ decimal bytes or $\approx 5.96\text{ MiB}$).
2. **Implied Window:** Since $\text{Throughput} \approx \frac{\text{Window}}{\text{RTT}}$, a $10\text{ Mbit/s}$ transfer over $50\text{ ms}$ corresponds to an effective in-flight window of only $10\text{ Mbit/s} \times 0.05\text{ s} = \mathbf{500\text{ Kbit}}$ ($\mathbf{62.5\text{ KB}}$)—far below the $6.25\text{ MB}$ BDP, indicating a small receive/congestion window or packet loss constraining growth.

## 4. CO1 Memory Anchors & Quick Traps

* **Trap:** Quoting M/M/1 milliseconds as a guaranteed production SLA. *Fix:* Use M/M/1 for qualitative/order-of-magnitude reasoning and measure actual `p50`/`p99` under load.
* **Trap:** Confusing bandwidth (pipe width) with propagation delay (pipe length / speed). Increasing bandwidth alone does not cut propagation latency.

---

# CO2 · Module 2: Being the Stack — Sockets, HTTP, DNS, Concurrency, TCP & TLS (Weeks 04–07)

## 1. POSIX Sockets, `listen()` Queues & Six Network Code Traps

* **Socket Lifecycle & `listen(fd, backlog)`:** A listening socket uses kernel **SYN queue** (half-open connections in `SYN_RCVD`) and **Accept queue** (completed handshakes waiting for `accept()`). Size queue capacity via Little's Law ($L = \lambda W$) based on connection arrival rate and accept/handler drain time.
* **Six Classic Networking Bugs:**
  1. **Partial `read()` / `write()`:** Byte streams may return or consume fewer bytes than requested—always loop until completion or error.
  2. **Missing Message Framing:** TCP is an unstructured byte stream with no message boundaries; protocols must use framing (e.g., explicit length prefix or delimiters).
  3. **`EAGAIN` / `EWOULDBLOCK`:** Non-blocking sockets return this when no data is ready or send buffers are full—not a fatal error.
  4. **`SIGPIPE`:** Writing to a peer that closed its connection can raise `SIGPIPE` (terminating the process unless handled/ignored) and return `EPIPE`.
  5. **Half-Close (`shutdown(fd, SHUT_WR)`):** Closes the write direction while keeping the read direction open so the peer can still send remaining data.
  6. **Missing Timeouts:** Unbounded reads/writes can hang worker slots or sockets indefinitely.

## 2. HTTP/1.1–3, DNS & C10K Concurrency (`select` vs. `poll` vs. `epoll`)

* **HTTP & DNS:** HTTP/1.1 uses persistent connections and explicit framing (content length / chunked transfer); HTTP/2 multiplexes streams over a single TCP connection; HTTP/3 runs over QUIC/UDP to reduce head-of-line blocking. DNS maps names to records (`A`, `AAAA`, `CNAME`, `MX`, `NS`, `TXT`, `SOA`); **TTL** sets cache lifetime—high TTL reduces lookup overhead, while low TTL speeds failover when records change.

| Concurrency Mechanism | Kernel Scan / Lookup | FD Limit & Copy Cost | Key Trade-off at C10K |
| :--- | :--- | :--- | :--- |
| **Thread-per-Connection** | OS scheduler across threads | Thread stack memory per client | Simple logic, but high memory & context-switch overhead at 10k+ connections |
| **`select()`** | $O(N)$ scan over fd sets | Capped at `FD_SETSIZE` (1024); copies sets each call | Degrades at high fd counts and hits the 1024 FD ceiling |
| **`poll()`** | $O(N)$ scan over `pollfd` array | No 1024 cap, but copies array each call | Avoids 1024 limit but still scans $O(N)$ descriptors every wait cycle |
| **`epoll()`** | $O(1)$ ready-list return from kernel | Kernel-managed interest set; no per-call full copy | Scales cleanly to C10K+; **LT** re-notifies while ready; **ET** requires non-blocking drain to `EAGAIN` + backpressure |

## 3. TCP Reliability, State Machine, RTO, Congestion Control & TLS 1.3

```text
[CLOSED] ──(connect / SYN)──► [SYN_SENT] ──(SYN+ACK / ACK)──► [ESTABLISHED]
                                                                    │
   ┌────────────────────────────────────────────────────────────────┘
   ▼ (FIN)
[FIN_WAIT_1] ──(ACK)──► [FIN_WAIT_2] ──(FIN / ACK)──► [TIME_WAIT (2*MSL)] ──► [CLOSED]
```

* **Core TCP Mechanics (RFC 9293):**
  * **`TIME_WAIT` ($2 \times \text{MSL}$):** Ensures the final ACK reaches the closing peer and prevents stray delayed segments from an old connection from interfering with a reused 4-tuple.
  * **32-Bit Sequence Numbers & Flow Control:** Sequence numbers wrap modulo $2^{32}$; receivers advertise `rwnd` based on available receive buffer/stream capacity so senders do not overrun buffer memory.
  * **Jacobson / Karels RTO & Karn's Algorithm:**
    $$\text{SRTT} = (1 - \alpha)\,\text{SRTT} + \alpha\,R \quad (\alpha = 1/8)$$
    $$\text{RTTVAR} = (1 - \beta)\,\text{RTTVAR} + \beta\,|\text{SRTT} - R| \quad (\beta = 1/4)$$
    $$\text{RTO} = \text{SRTT} + \max(G,\, 4 \cdot \text{RTTVAR})$$
    **Karn's Algorithm** excludes retransmitted segments from fresh RTT updates because an ACK could correspond to either the original or retransmitted copy.
  * **Nagle + Delayed ACK:** Buffering tiny writes while waiting for delayed ACKs (~40–200 ms) can add latency; use `TCP_NODELAY` or coalesce writes when appropriate.
* **Congestion Control & Mathis Relation:**
  * Effective window: $\min(\text{cwnd}, \text{rwnd})$.
  * **Slow Start** grows `cwnd` exponentially per RTT until `ssthresh`; **AIMD** congestion avoidance increases `cwnd` roughly by $+1\text{ MSS}$ per RTT and halves (`0.5x`) on loss (with **Fast Retransmit** on 3 duplicate ACKs and **Fast Recovery**).
  * **Mathis Relation:** Steady-state congestion-limited throughput scales inversely with $\text{RTT}$ and $\sqrt{p}$ (packet loss probability $p$):
    $$\text{Throughput} \propto \frac{\text{MSS}}{\text{RTT}} \cdot \frac{1}{\sqrt{p}}$$
  * **Cubic, BBR & ECN:** **Cubic** uses a cubic window function for high-BDP networks; **BBR** models bottleneck bandwidth and minimum RTT rather than waiting for buffer-filling loss; **ECN** marks packets with congestion bits so senders back off before queue overflow drops occur.
* **TLS 1.3 (RFC 8446):** Streamlines handshake to **1-RTT** (with optional **0-RTT** resumption, which carries replay risk and is only safe for idempotent/safe requests), mandates forward secrecy, removes legacy ciphers and renegotiation, uses **SNI** for virtual host selection, and negotiates application protocols (**ALPN**, e.g., `h2`, `http/1.1`) during the handshake.

### Worked Numerical 2.1 — Jacobson/Karels RTO Update
*Suppose* initial $\text{SRTT} = 100\text{ ms}$, $\text{RTTVAR} = 20\text{ ms}$, clock granularity $G = 10\text{ ms}$, and a new non-retransmitted RTT sample $R = 140\text{ ms}$ arrives ($\alpha = 0.125$, $\beta = 0.25$):
1. $\text{SRTT}_{\text{new}} = 0.875(100) + 0.125(140) = 87.5 + 17.5 = \mathbf{105.0\text{ ms}}$.
2. $|\text{SRTT}_{\text{old}} - R| = |100 - 140| = 40\text{ ms} \implies \text{RTTVAR}_{\text{new}} = 0.75(20) + 0.25(40) = 15 + 10 = \mathbf{25.0\text{ ms}}$.
3. $\text{RTO} = 105.0 + \max(10,\, 4 \times 25.0) = 105.0 + 100.0 = \mathbf{205.0\text{ ms}}$.

## 4. CO2 Memory Anchors & Quick Traps

* **Trap:** Using Edge-Triggered (`ET`) `epoll` without non-blocking sockets and a loop until `EAGAIN`—events won't re-trigger if unread bytes remain in the kernel buffer.
* **Trap:** Updating `SRTT` from an ambiguous ACK after a retransmission without Karn's rule.

---

# CO3 · Module 3: Addressing, Routing & Internetworking (Weeks 03 & 08)

## 1. CIDR, VLSM, Route Summarization, IPv6 & DHCP

* **Prefix Arithmetic & VLSM:** In IPv4 `/n`, there are $2^{32-n}$ total addresses (minus network and broadcast addresses on standard broadcast subnets, plus cloud-reserved IPs in VPCs). **VLSM (Variable-Length Subnet Masking)** allocates subnets of varying sizes to match host counts while reserving growth headroom (e.g., sizing for a **+60% growth forecast**).
* **Route Summarization (Aggregation):** Combines contiguous subnets sharing a common prefix into a shorter prefix mask to shrink routing tables and contain topology churn.
* **IPv6 & DHCPv4 Relay:** IPv6 uses 128-bit addresses and hierarchical prefix allocation; DHCPv4 follows **DORA** (Discover, Offer, Request, Acknowledge), and a **DHCP relay agent** forwards broadcast DHCP messages as unicast across routers when the DHCP server lives on another subnet. When a host has no IP address, diagnose systematically from physical/link connectivity → DHCP reachability/relay → IP/gateway/DNS configuration.

## 2. Control Plane vs. Data Plane, LPM, ARP & Routing Protocols

* **Control Plane vs. Data Plane:** The **control plane** learns topologies and computes routes (via routing protocols or static routes); the **data plane** forwards individual packets at line rate using **Longest-Prefix Match (LPM)** (most specific matching subnet prefix wins), decrements **TTL**, updates the IPv4 header checksum, and uses **ARP** at the L2/L3 boundary to map next-hop IPv4 addresses to MAC addresses.
* **Distance-Vector vs. Link-State (OSPF):**
  * **Distance-Vector** shares distance vectors with neighbors and can suffer **count-to-infinity** loops when routes break—mitigated by **split horizon**, **poison reverse**, and **hold-down / triggered updates**.
  * **OSPF (Link-State)** advertises link states across the area so routers build a consistent topology graph and run shortest-path computation, supporting rapid convergence (e.g., `< 5s` convergence targets with tuned timers).
  * **Route Selection Order:** Longest prefix match → lower **Administrative Distance (AD)** (trustworthiness of routing source) → lower **metric** (cost within that protocol).

## 3. NAT, FHRP, BGP & Overlays

* **NAT & FHRP:** **NAT** translates private IP addresses to public/shared addresses—extending IPv4 address life and enabling cloud VPC outbound/inbound patterns, while breaking strict end-to-end addressability. **FHRP** provides redundant default-gateway failover so hosts don't black-hole if one router goes down.
* **BGP & Overlays:** **BGP** interconnects Autonomous Systems (ASes) using **policy-based** path selection (not merely shortest hop/metric) alongside global routing/Anycast concepts. **Overlays / Tunnels** wrap packets inside outer headers, reducing effective inner **MTU**—requiring careful MTU/MSS planning so traffic isn't dropped or fragmented unexpectedly.

## 4. CO3 Memory Anchors & Quick Traps

* **Trap:** Matching a broad route first instead of **Longest-Prefix Match** (e.g., `/24` beats `/16` and `0.0.0.0/0` for a matching host).
* **Trap:** Ignoring encapsulation overhead on overlay/VPN/tunnel links, causing MTU drops on full-sized packets.
