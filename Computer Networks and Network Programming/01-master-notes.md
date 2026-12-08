# Computer Networks and Network Programming — Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Who This Guide Is Written For:** Anyone starting from absolute zero. Every single concept from the official KL University Course Handout (**Modules M1–M3 / Weeks 01–08**), Network Studio SLM, and uploaded scenario banks is explained in plain English with everyday analogies, native GitHub **Mermaid & ASCII visuals**, whiteboard-style worked calculations, and full **15-mark scenario playbooks** for the **Wed, Dec 16, 2026 Mid-Term Examination** (90 min · 45 marks · 3 × 15M).

---

## Handout Module-to-Section Coverage Map (100% of Mid-Sem Syllabus)

| Handout Module & Weeks | CO | Official Handout Topics Covered | Where to Study Below |
| :--- | :--- | :--- | :--- |
| **M1** (Weeks 01–02) | CO1 | OSI vs. TCP/IP, encapsulation & header overhead, MTU & silent black holes (*1.2 MB transfer*), 4-term delay equation, min-cut throughput, 3-point captures, utilization, M/M/1 knee & where M/M/1 lies, Little's Law, BDP, jitter & percentiles (`p50`/`p95`/`p99`), bufferbloat (*green dashboard*), CNNP vs. CDIS vs. SDSR | [CO1 · Sections 1–4](#co1--module-1-the-network-as-a-measured-system-15-marks) |
| **M2** (Weeks 04–07) | CO2 | Sockets as syscalls, `listen()` SYN/Accept queues, 6 network code bugs, framing, HTTP/1.1 & RTT, DNS diagnosis & LB (*failover that took a day*), C10K (`thread`, `select`, `poll`, `epoll`/`kqueue` LT vs. ET, backpressure, timeouts), UDP vs. TCP, 32-bit seq wrap, `rwnd`, Jacobson/Karels RTO & Karn's rule, `TIME_WAIT`, Nagle+Delayed ACK, Oct 1986 collapse, Slow Start, AIMD, Fast Retransmit/Recovery, Mathis, RTT unfairness, Window Scale (*13 Mbit/s*), CUBIC, BBR, ECN, TLS 1.3 (cert chain, SNI, ALPN), CO2 1 MB Interop Gate | [CO2 · Sections 1–4](#co2--module-2-being-the-stack-15-marks) |
| **M3** (Weeks 03 & 08) | CO3 | IPv4 CIDR/prefix arithmetic, VLSM (+60% growth), summarization, RFC1918/special IPs, IPv6 (`/48→/64`, compression, NDP), DHCPv4 DORA + relay + no-IP fault order, DNS zones, Control vs. Data plane, LPM, ARP across L2/L3, DV count-to-infinity + 3 mitigations vs. OSPF (<5s convergence), Route selection (LPM → AD → Metric), NAT/PAT, FHRP (HSRP/VRRP), BGP policy routing (dual uplink), Overlays & tunnel MTU, Merger collision, Cloud VPC | [CO3 · Sections 1–3](#co3--module-3-addressing-routing--internetworking-15-marks) |

---

# CO1 · Module 1: The Network as a Measured System (15 Marks)

## 1. Layering, Encapsulation & MTU (The Russian Nesting Envelope Analogy)

Imagine mailing a handwritten letter to another city:
* **L7 Application** writes the actual letter (HTTP webpage / JSON).
* **L4 Transport (TCP/UDP)** puts it in a numbered folder so pages arrive in order and don't get lost (**+20 B TCP header**).
* **L3 Network (IP)** puts it in an envelope with From/To home addresses (**+20 B IPv4 header**).
* **L2 Data Link (Ethernet/Wi-Fi)** puts it in a delivery truck crate for the *very next hop* with MAC addresses + error-check seal (**+14 B header + 4 B FCS trailer = 18 B**).
* **L1 Physical** drives the truck over copper/fiber/radio waves.

```text
┌──────────────┬──────────────┬──────────────┬─────────────────────────┬─────────┐
│ Eth Hdr 14 B │ IPv4 Hdr 20B │ TCP Hdr 20 B │  App Data (<= 1460 B)   │ FCS 4 B │
└──────────────┴──────────────┴──────────────┴─────────────────────────┴─────────┘
               ◄────────────── Standard 1500 B Ethernet MTU ───────────►
               Total header/trailer overhead per packet = 14 + 20 + 20 + 4 = 58 B
```

* **OSI (7 Layers) vs. TCP/IP (4 Layers):** TCP/IP is how real code runs (Link, Internet, Transport, Application); OSI (Physical, Data Link, Network, Transport, Session, Presentation, Application) survives because engineers say *"L2 switch"* vs. *"L3 router"*!
* **Silent MTU Black Hole (*SLM: "The transfer that stopped at 1.2 MB"*):** Every road has a bridge height limit (**MTU**). If a 1500 B packet hits a 1400 B tunnel with `DF=1` (*Don't Fragment*), the router drops it and mails back an ICMP *"Fragmentation Needed"* postcard. If an over-strict firewall blocks ICMP, the sender **never learns** the bridge is too low—tiny login packets get through, but big file transfers freeze silently!
* **Course Boundaries (SLM 1.10):** **CNNP** owns the real protocol stack, sockets, campus routing, and timing budgets; **CDIS** owns cloud abstractions (VPC, ALB, Route 53); **SDSR** owns distributed systems at scale.

## 2. Where Does Time Go? The 4-Term Delay Equation & Min-Cut Throughput

Think of cars driving from Hyderabad to Bengaluru through toll plazas:

```mermaid
flowchart LR
    P["1. Processing Delay (d_proc)<br/>Toll clerk checks plate/route<br/>(microseconds)"] --> Q["2. Queueing Delay (d_queue)<br/>Waiting in traffic line!<br/>(ONLY random/bursty term)"]
    Q --> T["3. Transmission Delay (d_trans = L / R)<br/>Time for whole truck to cross gate<br/>(Packet bits L ÷ Link rate R)"]
    T --> Pr["4. Propagation Delay (d_prop = dist / s)<br/>Driving down the highway<br/>(Fiber speed s ≈ 2×10⁸ m/s)"]
```

$$d_{\text{total}} = \sum_{\text{hops}} \left(d_{\text{proc}} + d_{\text{queue}} + \frac{L}{R} + \frac{\text{dist}}{s}\right)$$

* **Throughput = Bottleneck Min-Cut ($\min_i R_i$):** If a 3-hop path has pipes of `100 Mbps → 50 Mbps → 80 Mbps`, maximum flow is **50 Mbps**—never the average!
* **Three-Point Packet Captures:** Tapping traffic at **(1) Host**, **(2) Switch Trunk** (adds VLAN tag; MACs unchanged), and **(3) After Router** (Src/Dst MAC rewritten for next hop, IP TTL decremented by 1, IP checksum recomputed!) proves *which hop* caused a delay or drop.

## 3. Queueing, Little's Law, The M/M/1 Knee, BDP & Bufferbloat

* **Little's Law ($L = \lambda W$) — The Coffee Shop Rule:** If $\lambda = 2$ customers walk in per minute and each spends $W = 5$ minutes inside, on average there are $L = 2 \times 5 = 10$ people in the shop! It works everywhere: router queues, web servers (concurrency = RPS × latency), and TCP pipes!
* **The M/M/1 Queueing Knee ($\rho = \lambda / \mu$):**
  $$W_q = \frac{\rho}{1 - \rho} \cdot \frac{1}{\mu}$$
  * Below **$\rho \approx 0.80$ (80% utilization)**, lines stay manageable. Past the **80% knee**, delay shoots straight upward—at **$\rho = 0.95$**, queueing delay is **$19\times$** higher than at $\rho = 0.50$!
  * *Where M/M/1 lies:* Real internet traffic arrives in sharp bursts (heavy-tailed), not smooth Poisson drops—use M/M/1 for **shape/intuition**, and always measure real **`p50`**, **`p95`**, **`p99`**, and **jitter (`p99 - p50`)**!
* **Bandwidth-Delay Product (BDP = Bandwidth × RTT):** How many bytes must be "in the air" simultaneously to keep the whole highway full (e.g., `100 Mbps × 40 ms = 4 Mbit = 500 KB`). If your TCP window is smaller than BDP, your highway stays half-empty!
* **Bufferbloat (*SLM: "The dashboard that was green all night"*):** Putting a giant 200-packet (1500 B) parking lot in front of a 10 Mbit/s link holds $200 \times 1500 \times 8 = 2.4\text{ Mbit} \implies \frac{2.4}{10} = \mathbf{240\text{ ms}}$ of standing wait! Loss stays `0.00%` and throughput stays 96%—so naive dashboards stay green while live calls stutter!

---

# CO2 · Module 2: Being the Stack — Sockets, HTTP, DNS, Concurrency, TCP & TLS (15 Marks)

## 1. POSIX Sockets, `listen()` Queues, Framing & Six Classic Bugs

A **socket** is just an OS file descriptor representing one end of a network pipe, uniquely identified by a **5-tuple**: `(protocol, src_ip, src_port, dst_ip, dst_port)`.

```mermaid
flowchart LR
    S["socket()"] --> B["bind()"] --> L["listen(fd, backlog)<br/>Feeds SYN Queue + Accept Queue"] --> A["accept()"] --> RW["recv() / send() loop"] --> C["close()"]
```

* **`listen(fd, backlog)` Hidden Queues:** The OS kernel keeps TWO queues: (1) **SYN queue** (half-open connections mid-handshake), and (2) **Accept queue** (finished handshakes waiting for your app to call `accept()`). Size them with Little's Law!
* **Why Framing Is Mandatory Over TCP:** TCP is a **water hose (byte stream)**, NOT a mail slot—calling `send(1000 bytes)` once might arrive as `300 bytes` + `700 bytes` across two `recv()` calls! Protocols solve this via **fixed-length**, **delimiter-based** (`\r\n`), or **length-prefixed** framing (4-byte length header in network byte order + payload).
* **The Six Classic Bugs That Break Networked Code:**
  1. Ignoring **partial `read()` / `write()`** (always loop until all bytes transfer!).
  2. Forgetting **message framing** on TCP byte streams.
  3. Treating **`EAGAIN` / `EWOULDBLOCK`** on non-blocking sockets as a crash (it just means *"no data right now, wait for epoll"*).
  4. Crashing on **`SIGPIPE`** when writing to a socket the peer closed (ignore `SIGPIPE`, handle `EPIPE`).
  5. Confusing `close()` with **half-close (`shutdown(fd, SHUT_WR)`)** (closes sending while still receiving the peer's final bytes).
  6. Missing **connect/read/write timeouts & deadlines** (too short rejects healthy slow calls; too long piles up hung workers).

## 2. HTTP/1.1, DNS Diagnosis & Surviving 10,000 Connections (C10K)

* **HTTP/1.1 & Round Trips as Currency:** Every connection pays sequential RTTs (`DNS + TCP SYN + TLS + HTTP GET`). Persistent connections (`Keep-Alive`) reuse one TCP pipe; HTTP/2 multiplexes streams; HTTP/3 runs on QUIC/UDP.
* **DNS Diagnosis & *"The Failover That Took a Day"*:** Always verify DNS with `dig` / `nslookup` checking name, status, answer, **TTL**, and resolver. Even if your DNS health check flips a dead IP in 90 seconds, downstream ISP resolvers and clients cache old records for the TTL (or ignore tiny TTLs), breaking 40% of traffic for hours! *Cloudflare Docs fix:* Put a **proxied L7 Load Balancer** in front so the public IP never changes and failover happens instantly at the edge.

| Concurrency Model | Kitchen Analogy | Kernel Cost | C10K Verdict |
| :--- | :--- | :--- | :--- |
| **Thread-per-Connection** | 10,000 chefs standing around waiting for water to boil | Huge stack RAM + OS context switches | Fails memory/CPU limits at C10K |
| **`select()`** | 1 chef checking all 10,000 pots one-by-one every second | $O(N)$ scan, copies fd sets, **hard 1,024 FD cap (`FD_SETSIZE`)** | Breaks completely past 1,024 sockets |
| **`poll()`** | Same chef, no 1,024 cap | $O(N)$ scan, copies full `pollfd` array every call | Slow at 10,000 mostly-idle sockets |
| **`epoll()` (Linux) / `kqueue()` (BSD)** | **Kitchen bell** — kernel hands you ONLY the pots currently boiling! | **$O(1)$ ready list**, zero per-call full copy | **C10K standard.** **LT** (Level-Triggered) keeps ringing while unread bytes exist; **ET** (Edge-Triggered) rings once → must use non-blocking sockets & drain until `EAGAIN` + **backpressure** (pause reads / bound queues so fast senders don't OOM slow receivers) |

## 3. TCP Reliability, State Machine, RTO & Congestion Control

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

* **UDP vs. TCP:** UDP = raw postcard (preserves message boundary, zero reliability/ordering); TCP = certified courier (32-bit byte sequence numbers wrapping mod $2^{32}$, cumulative ACKs, out-of-order reassembly buffer, receiver flow-control window **`rwnd`**).
* **Why `TIME_WAIT` ($2 \times \text{MSL}$) Exists:** (1) Re-ACKs the peer's `FIN` if our final `ACK` got lost, and (2) ensures stray delayed packets from this connection die before a new connection reuses the same IP/port 4-tuple.
* **Jacobson/Karels Retransmission Timer (RTO) & Karn's Algorithm:**
  $$\text{SRTT} = \frac{7}{8}\text{SRTT} + \frac{1}{8}R, \quad \text{RTTVAR} = \frac{3}{4}\text{RTTVAR} + \frac{1}{4}|\text{SRTT} - R|, \quad \text{RTO} = \text{SRTT} + \max(G,\, 4\cdot\text{RTTVAR})$$
  * *Worked Check:* `SRTT=100 ms, RTTVAR=20 ms, G=10 ms, new R=140 ms` → `SRTT = 87.5 + 17.5 = 105 ms`; `RTTVAR = 15 + 0.25(40) = 25 ms`; `RTO = 105 + max(10, 100) = 205 ms`.
  * **Karn's Rule:** Never feed a retransmitted packet's ACK into `SRTT` (you can't tell whether the ACK was for the 1st or 2nd copy!).
  * **Nagle + Delayed ACK:** Nagle holds tiny writes until an ACK returns, while the receiver delays ACKs 40–200 ms waiting for return data—deadlocking interactive apps until you disable Nagle (`TCP_NODELAY`) or coalesce writes.
* **SLM Scenario — *"The Transfer That Ran at Exactly 13 Mbit/s"*:** Classic TCP's header has a 16-bit window field (max `65,535 B`). On a 1 Gbit/s link with 40 ms RTT (`BDP = 5 MB`), an unscaled window caps speed at $\frac{65,535 \times 8}{0.040} = \mathbf{13.11\text{ Mbit/s}}$ (`12.48 Mbit/s` at 42 ms)! **TCP Window Scaling** is negotiated **ONLY in the initial SYN**—if missing or stripped, the connection stays stuck at 13 Mbps forever!

### Congestion Control (Why October 1986 Happened!)
In **October 1986**, the early internet suffered **congestion collapse** (throughput fell 1,000× as routers dropped packets and senders endlessly retransmitted). Van Jacobson added **Congestion Control**:
* Sender caps in-flight bytes at $\min(\text{cwnd}, \text{rwnd})$.
* **Slow Start:** Doubles `cwnd` every RTT until hitting `ssthresh`.
* **AIMD (Congestion Avoidance):** Adds **+1 MSS per RTT** (Additive Increase) and cuts **`cwnd` in half** on loss (Multiplicative Decrease)—proven to converge to efficiency & fairness! **Fast Retransmit** resends immediately on **3 duplicate ACKs** (without waiting for RTO timeout) and enters **Fast Recovery**.
* **Mathis Relation & RTT Unfairness:** $\text{Throughput} \propto \frac{\text{MSS}}{\text{RTT}\cdot\sqrt{p}}$. Because throughput is inversely proportional to RTT, a `10 ms` flow grabs **10× more bandwidth** than a `100 ms` flow sharing the same bottleneck—showing why AIMD "fairness" is false across unequal RTTs!
* **Three Modern Answers to *"What Signal?"*:** **CUBIC** (loss signal + cubic growth for fast high-BDP pipes), **BBR** (estimates real bottleneck bandwidth & min RTT—avoids filling buffers!), **ECN** (router stamps congestion bit in IP header *before* dropping packets).

## 4. TLS 1.3 & The CO2 1 MB Interop Gate

* **TLS 1.3 (RFC 8446):** Compresses handshake to **1-RTT** (optional **0-RTT** resumption carries replay risk—safe only for idempotent reads), mandates forward secrecy, uses **SNI** (tells server which website hostname you want on a shared IP), and **ALPN** (agrees on `h2` vs. `http/1.1` inside the handshake with zero extra RTT).
* **Certificate Validation Checklist:** (1) Cryptographic chain up to a trusted Root CA, (2) Not expired / valid dates, (3) Hostname / SAN matches requested domain.
* **CO2 Interop Gate:** Prove your custom C TCP stack by completing a **1 MB bidirectional transfer against an unmodified Linux kernel TCP peer** over an impaired link (injected delay + loss), verified by checksums and packet captures.

---

# CO3 · Module 3: Addressing, Routing & Internetworking (15 Marks)

## 1. CIDR, VLSM (+60% Growth), Summarization, IPv6, DHCP & DNS Zones

* **IPv4 Subnet Math:** A `/n` prefix leaves $32 - n$ host bits → $2^{32-n}$ total IPs, and $2^{32-n} - 2$ usable host IPs (excluding network ID and broadcast address).
* **VLSM Recipe (Never Miss a Mark!):**
  1. Apply growth forecast first if asked (e.g., **+60% growth** = $\lceil \text{hosts} \times 1.6 \rceil$; `100 × 1.6 = 160` needs a `/24` = 254 usable, NOT `/25`!).
  2. Sort all subnets **largest → smallest** so blocks pack cleanly on power-of-2 boundaries with zero overlap.
  3. **Route Summarization:** Find the longest shared binary prefix covering contiguous subnets so the core router advertises **1 route** instead of 7!
* **IPv6 Essentials:** 128 bits written as 8 hex groups. An ISP `/48` split into `/64` LANs has **$64 - 48 = 16$ subnet bits** ($2^{16} = \mathbf{65,536}$ subnets) and 64 interface-ID bits. Compress by dropping leading zeros per group and replacing **one** longest zero run with `::` (`2001:0db8:abcd:0002:0000:0000:0000:0010` → **`2001:db8:abcd:2::10`**). Replaces broadcast ARP with multicast **Neighbor Solicitation (NDP)**.
* **DHCPv4 Relay & "No IP" Diagnostic Order:** **DORA** (`Discover → Offer → Request → Acknowledge`). Because `Discover` is a broadcast (blocked by routers), a **DHCP Relay Agent** converts it to unicast toward a central DHCP server. If a host has no IP, debug strictly bottom-up: **L1/L2 link → DHCP server/relay reachability → IP/mask/gateway → DNS**.
* **DNS Zone Types:** **Forward** (name → `A`/`AAAA`), **Reverse** (IP → `PTR`), **Primary** (read-write master), **Secondary** (read-only copy), **Stub** (only `SOA`/`NS`/glue pointers).

## 2. Control Plane vs. Data Plane, LPM, ARP, OSPF, NAT, FHRP, BGP & Overlays

```mermaid
flowchart LR
    CP["Control Plane (The Brain)<br/>OSPF / BGP / Static routes<br/>Computes Routing Table (RIB)"] -->|Installs best routes| DP["Data Plane (The Muscle)<br/>Forwards each packet at wire speed:<br/>1. Longest-Prefix Match (LPM)<br/>2. Decrement TTL & fix checksum<br/>3. ARP for next-hop MAC"]
```

* **Route Selection Tie-Breaker Order:** **1. Longest Prefix Match** (`/24` always beats `/16` and `/0`!) → **2. Lower Administrative Distance (AD)** (trustworthiness: **OSPF `110` beats RIP `120`**) → **3. Lower Protocol Metric** (cost within the same protocol).
* **Distance-Vector (RIP) vs. Link-State (OSPF):**
  * **DV (Gossip Protocol):** Routers only tell neighbors their hop count. When a link dies, stale gossip loops forever (**count-to-infinity**) — mitigated by **split horizon**, **poison reverse**, and **hold-down / triggered updates**.
  * **OSPF (Shared Map):** Routers greet neighbors (`Hello`), flood Link-State Advertisements (**LSAs**) so every router holds the exact same map (**LSDB**), and run **Dijkstra SPF** — achieving **< 5 s convergence** with tuned timers / BFD.
* **Keeping the Internet Running & Resilient:**
  * **NAT / PAT (Overload):** Maps many private `IP:port` sessions onto 1 public IP via distinct ports—saved IPv4, broke pure end-to-end addressability.
  * **FHRP (HSRP / VRRP):** Pairs two routers behind one **Virtual IP (VIP)** default gateway so hosts survive a router crash with zero reconfiguration.
  * **BGP (Inter-AS Policy Protocol):** Connects Autonomous Systems using **business policy** (e.g., **Local Preference** for outbound primary ISP-A, **AS-Path Prepending / MED** for inbound)—NOT shortest hops! Dual uplinks still black-hole unless FHRP + BGP withdrawal + NAT all fail over together.
  * **Overlays / Tunnels:** Wrapping a packet inside an outer tunnel header (e.g., 50 B) cuts effective inner MTU (`1500 - 50 = 1450 B`) → fix with **PMTUD** (allow ICMP Type 3 Code 4) and **TCP MSS clamping**.

---

# KL University Official Solved Scenario Bank (CO1–CO3 · 3 × 15M Blueprint)

### CO1 Solved Numerical Scenarios (from Uploaded `CO1 Scenario Based Questions.docx`)
1. **Hyderabad–Bengaluru File Transfer:** `12,000 B` data, L4=`20 B`, L3=`20 B`, L2=`18 B`, MTU=`1500 B`.
   * Overhead/pkt = `58 B`; max payload/pkt = `1500 - 40 = 1460 B`; packets = $\lceil 12000/1460 \rceil = \mathbf{9}$ (`8×1460 + 1×320`); total wire bytes = $12000 + 9\times 58 = \mathbf{12,522\text{ B}}$ (`4.17%` overhead).
2. **E-Commerce Series Links (`100 / 50 / 80 Mbps`):** Traffic=`40 Mbps`, $L=200\text{ pkts}$, $\lambda=100\text{ pkt/s}$, delay=`20 ms`.
   * Min-cut = **50 Mbps** → $\rho = 40/50 = \mathbf{80\%}$ (M/M/1 knee); Little's Law $W = 200/100 = \mathbf{2.0\text{ s}}$; bottleneck BDP = $50\text{ Mbps}\times 0.020\text{ s} = \mathbf{125\text{ KB}}$ *(if `20 ms` is RTT; `250 KB` if one-way—always state assumption!)*.
3. **Data Centre Queueing:** `200 Mbps` link, `120 Mbps` load, `1,000 B` pkts (`8,000 bits`), avg queue `50 pkts`.
   * $\rho = 60\%$; $\lambda = \frac{120\times 10^6}{8000} = \mathbf{15,000\text{ pkt/s}}$; $W_q = \frac{50}{15000} = \mathbf{3.33\text{ ms}}$.

### CO2 Solved Scenario (15M): High-Concurrency HTTPS Gateway & 1 MB Interop Failure
* **(a) [5M · BTL3]:** Server crashes past 1,024 clients on `select()` (`FD_SETSIZE=1024`, $O(N)$) → migrate to **`epoll()`** ($O(1)$, non-blocking ET drain to `EAGAIN` + backpressure). 1 Gbps / 40 ms transfer stuck at `13.11 Mbps` = `65,535 B × 8 / 0.040 s` → **missing TCP Window Scale in SYN** (vs `5 MB` BDP).
* **(b) [6M · BTL4]:** Under injected delay/loss (1 MB interop gate), trace 3-dup-ACK Fast Retransmit + AIMD halving (`cwnd/2`) vs RTO timeout reset, Jacobson/Karels RTO (`100/20/10/140 → 205 ms`), and Karn's rule skipping retransmitted RTT samples.
* **(c) [4M · BTL5]:** Diagnose TLS 1.3 handshake rejects via cert chain to Root CA, validity dates, hostname/SAN, SNI, and ALPN (`h2` vs `http/1.1`).

### CO3 Solved Numerical Scenarios (from Uploaded `Module-3 Scenario based Questions.docx` & SLM)
1. **Campus VLSM on `10.20.0.0/22`:** Dept1 `100` (`10.20.0.0/25`, `.1–.126`) · Dept2 `60` (`10.20.0.128/26`, `.129–.190`) · Lab `50` (`10.20.0.192/26`, `.193–.254`) · Dept3 `28` (`10.20.1.0/27`, `.1–.30`) · DC `20` (`10.20.1.32/27`, `.33–.62`) · Dept4 `12` (`10.20.1.64/28`, `.65–.78`) · P2P `2` (`10.20.1.80/30`, `.81–.82`). Core summary: **`10.20.0.0/23`**.
2. **Office VLSM (`192.168.10.0/24`):** Sales 50 (`/26`, `.0–.63`), HR 25 (`/27`, `.64–.95`), IT 10 (`/28`, `.96–.111`) → summary **`192.168.10.0/25`**.
3. **LPM & AD:** `10.0.0.0/8→R2`, `10.1.0.0/16→R3`, `10.1.2.0/24→R4`, `0.0.0.0/0→ISP`: `10.1.2.50→R4`, `10.1.9.5→R3`, `10.7.7.7→R2`, `8.8.8.8→ISP`. Same prefix from RIP & OSPF → **OSPF wins (`AD 110 < 120`)**.
4. **Merger Collision (`10.0.0.0/16`):** Co-A `.0–.119`, Co-B `.60–.189` → **60 colliding `/24`s** (`180` vs `390` person-days for all 130 of B); re-addressing all of B into `10.1.0.0/16` enables single-route summarization.
