# Computer Networks and Network Programming — Complete Deep-Dive Study Guide (CO1–CO3)

> **Exam Target:** Wednesday, Dec 16, 2026 · 10:00–11:30 AM IST · **45 Marks · 90 Minutes** (`Q1 = CO1 · 15M`, `Q2 = CO2 · 15M`, `Q3 = CO3 · 15M`)
>
> **How to Use This Guide:** Every single concept from the official KL University Course Handout (**Modules M1–M3 / Weeks 01–08**), Network Studio SLM, slide decks (`3.1..pptx`–`3.4..pptx`), Week 9 & 10 C TCP Lab Guides (`tcp9.c`, `tcp10.c`, `rto.c`), all uploaded Scenario Banks & Practice Questions, IETF RFCs (`9293`, `8446`, `7323`, `6298`, `2328`), and Cloudflare Load Balancing Docs is explained in plain English from absolute zero—with everyday analogies, native GitHub **Mermaid & ASCII visuals**, step-by-step whiteboard math, and full 15-mark scenario playbooks.

---

## Syllabus, Lab & Practice-Bank Coverage Map

| Module & Weeks | CO | Detailed Topics Covered |
| :--- | :---: | :--- |
| **Module 1** (W01–W02) | **CO1** | Internet Architecture (Edge, Access, Tier-1/2/3 ISPs, IXPs, DNS) · Circuit vs. Packet Switching (Statistical Multiplexing) · OSI (7-Layer) vs. TCP/IP (4-Layer) · Encapsulation, Overhead & IPv4 vs. IPv6 Header Costs · MTU & Silent MTU Black Holes (*"1.2 MB transfer"*) · Four-Term Delay Equation & Min-Cut Throughput · Three-Point Packet Captures & What Changes at Each Hop · Little's Law, M/M/1 Queueing Knee (80%, 19× at 95%), Buffer Fill Time & Multi-Link Delivery · BDP & Window-Limited Throughput · VoIP Percentiles (`p50`/`p95`/`p99`), Jitter & Fixed vs. Adaptive Jitter Buffers · Bufferbloat (*"Dashboard green all night"*) & AQM (`RED`, `CoDel`, `FQ-CoDel`) · CNNP vs. CDIS vs. SDSR |
| **Module 2** (W04–W07 + W09–W10 Labs) | **CO2** | POSIX Sockets (`SOCK_STREAM` vs. `SOCK_DGRAM`) & `listen()` SYN/Accept Queues · Why TCP Requires Framing & 6 Classic Network Code Bugs · Server vs. Network Timeout PBQ (*"Service fine until it wasn't"*) · HTTP/1.1 RTT Accounting & DNS Failover (*"Failover that took a day"*, Cloudflare DNS-Only vs. Proxied L7 Load Balancing & Zero-Downtime Failover) · C10K Concurrency (`Threads` vs. `select` vs. `poll` vs. `epoll`/`kqueue`, LT vs. ET) & Backpressure Numericals · Lab 9/10 User-Space C TCP Stack (`tun0`, States, Hex Flags, Wrap-Safe Arithmetic, `tc netem`) · TCP State Machine (`TIME_WAIT`), Seq/ACK Reassembly & RFC 6298 `rto.c` Exact Trace + Karn's Rule · Window Scale (RFC 7323 — *"13 Mbit/s"*) & *"Upgrade that made it slower"* · Oct 1986 Collapse, TCP Reno `cwnd`/`ssthresh` RTT 1–15 Trace, Tahoe vs. Reno vs. CUBIC vs. BBR vs. ECN & Mathis RTT Unfairness · TLS 1.3 (Chain, SAN, SNI, ALPN, 0-RTT) & 1 MB Interop Gate |
| **Module 3** (W03 & W08) | **CO3** | IPv4 CIDR & VLSM (+60% Growth; FLSM Waste vs. VLSM) · Route Summarization (*"Summary never advertised"* + `Null0` Discard Route) · IPv6 (`/48→/64` = `65,536`, Compression, Multicast NDP, NAT64) · DHCPv4 DORA, Relay (`giaddr`, `hops`, Option 82), No-IP Diagnostic Order & 5 DNS Zone Types · Control Plane vs. Data Plane, LPM & ARP · Distance-Vector Count-to-Infinity (+ 3 Mitigations) vs. **OSPF Deep Dive** (5 Packets, 7 Neighbor States, DR/BDR Election & Adjacency Math, Multi-Area OSPF, LSA Types 1/2/3, Cost Formula, Sub-5s Convergence + BFD) · Route Selection (`LPM → AD → Metric`) · NAT/PAT & Twice NAT (Overlapping `192.168.0.0/16`) · FHRP (HSRP/VRRP + Uplink Tracking) · BGP Dual-Uplink Policy (Local Pref, AS-Path, MED) · Overlays (VXLAN/IPsec MTU & TCP MSS Clamping) & Merger Collision |

---

# CO1 · Module 1: The Network as a Measured System (15 Marks)

## 1. Internet Architecture, Switching, Layering & Encapsulation

### How a Webpage Travels Across the Internet
When you type `www.example.com` into a browser in Hyderabad, your request moves across a tiered hierarchy:
`End Host (Laptop/Phone) → Access Network (Wi-Fi/Campus LAN) → Tier-3 Access ISP → Tier-2 Regional ISP / IXP (Internet Exchange Point where ISPs peer directly) → Tier-1 Backbone ISP → Authoritative DNS / Origin Web Server`.

### Circuit Switching vs. Packet Switching (Why the Internet Uses Packets)
* **Circuit Switching (Classic Telephone Network):** Reserves one dedicated end-to-end physical/time-slot channel for the entire duration of a call. Even when both speakers are silent, nobody else can use that reserved capacity—wasting bandwidth and taking setup time before talking.
* **Packet Switching (The Internet):** Chops data into small, independent **packets** that carry destination addresses and share links dynamically (**statistical multiplexing**). If 10 students burst traffic at different moments, all 10 share one link cleanly; if a fiber link gets cut, routers dynamically steer packets around the break!

### OSI (7 Layers) vs. TCP/IP (4 Layers) & Encapsulation (The Nesting Envelope Analogy)
Imagine mailing a printed report from Hyderabad to Bengaluru:
* **L7 Application** (HTTP, DNS, SMTP) writes the actual message (**Data**). *(OSI splits this into L7 Application, L6 Presentation/TLS/Encoding, and L5 Session.)*
* **L4 Transport** (TCP / UDP) places the message in a numbered folder so pages arrive in order (**Segment** / **Datagram**, adding a **20 B TCP** or **8 B UDP** header).
* **L3 Network** (IPv4 / IPv6 / ICMP) seals the folder inside a postal envelope with From/To home addresses (**Packet**, adding a **20 B IPv4** or **40 B IPv6** header).
* **L2 Data Link** (Ethernet / Wi-Fi) puts the envelope into a local delivery-truck crate stamped with *next-hop* MAC addresses + an error-check seal (**Frame**, adding **14 B Ethernet header + 4 B FCS trailer = 18 B**).
* **L1 Physical** moves raw **Bits** over copper, fiber, or radio waves.

```text
┌──────────────┬──────────────┬──────────────┬─────────────────────────┬─────────┐
│ Eth Hdr 14 B │ IPv4 Hdr 20B │ TCP Hdr 20 B │  App Data (<= 1460 B)   │ FCS 4 B │
└──────────────┴──────────────┴──────────────┴─────────────────────────┴─────────┘
               ◄────────────── Standard 1500 B Ethernet MTU ───────────►
               Total TCP/IPv4/Ethernet header+trailer overhead = 58 B per packet
```

* **IPv4 vs. IPv6 Overhead Check (Practice Q4 — Smart-City Camera):** `1,200 B` video + `12 B` RTP + `8 B` UDP + `20 B` IPv4 + `18 B` Eth/FCS = `58 B` headers → `1,258 B` frame (**`4.61%` overhead**). Switching to **IPv6 (`40 B` header)** adds `+20 B` → `78 B` headers / `1,278 B` frame (**`6.10%` overhead**), cutting effective video throughput on a `100 Mbps` link from `95.39 Mbps` to `93.90 Mbps`. Making payloads larger (`1,400 B`) trims overhead %, but raises packetization delay and makes every single lost packet erase more video!
* **Silent MTU Black Hole (*SLM: "The transfer that stopped at 1.2 MB"*):** Every link has a maximum bridge height (**MTU**, typically `1500 B` on Ethernet). If a `1500 B` packet marked `DF = 1` (*Don't Fragment*) hits a `1400 B` VPN tunnel, the tunnel router drops it and sends back an **ICMP Type 3 Code 4 (*"Fragmentation Needed"*)** message. If a misconfigured firewall blocks ICMP, the sender **never hears the bridge is too low**—tiny login packets cross smoothly, while bulk file transfers stall silently forever!
* **Course Boundaries (SLM 1.10):** **CNNP** owns the real protocol stack, sockets, campus routing, and timing budgets; **CDIS** owns cloud networking abstractions (VPC, ALB, Route 53); **SDSR** owns distributed systems at scale.

---

## 2. Four-Term Delay Equation, Min-Cut Throughput & Three-Point Packet Captures

### Where Does Packet Time Actually Go? (The Highway Toll-Plaza Analogy)

```mermaid
flowchart LR
    P["1. Processing Delay (d_proc)<br/>Toll clerk checks plate & route table<br/>(microseconds)"] --> Q["2. Queueing Delay (d_queue)<br/>Waiting in line behind other cars!<br/>(ONLY random / bursty term!)"]
    Q --> T["3. Transmission Delay (L / R)<br/>Time to push all L bits onto wire<br/>(Packet size L ÷ Link rate R)"]
    T --> Pr["4. Propagation Delay (dist / s)<br/>Driving down the fiber highway<br/>(Distance ÷ Speed ≈ 2×10⁸ m/s)"]
```

$$d_{\text{total}} = \sum_{\text{hops}} \left(d_{\text{proc}} + d_{\text{queue}} + \frac{L}{R} + \frac{\text{dist}}{s}\right)$$

* **Min-Cut Bottleneck Throughput ($\min_i R_i$):** Imagine a 3-hop highway going `100 Mbps → 50 Mbps → 80 Mbps`. Maximum sustained end-to-end throughput is strictly **`50 Mbps`** (the narrowest pipe)—never the average!
* **Three-Point Packet Captures & What Changes at Each Hop (`3.2..pptx`):**
  Capturing packets simultaneously at **(1) Source Host**, **(2) Switch Trunk**, and **(3) After a Router** isolates exactly which device introduced delay or drops:
  * **Across an L2 Switch Trunk:** Adds/strips an **802.1Q VLAN tag**; Source/Destination **MAC and IP stay unchanged**.
  * **Across an L3 Router (without NAT):** Source & Destination **IP addresses stay identical** end-to-end; Source & Destination **MAC addresses are completely rewritten** for the next physical hop; **IPv4 TTL decrements by 1** and the **IPv4 header checksum is recomputed**. *(In **IPv6**, Hop Limit decrements by 1, and IPv6 has **NO base-header checksum**—making router forwarding faster!)*

---

## 3. Queueing, Little's Law, M/M/1 Knee, BDP, VoIP Percentiles & Bufferbloat

### Little's Law ($L = \lambda W$) — The Coffee Shop Rule
If $\lambda = 2$ customers walk into a café every minute and each spends an average of $W = 5$ minutes inside, on average there are $L = 2 \times 5 = \mathbf{10}$ people inside the café! This exact identity holds universally for router buffers, web server concurrency (`concurrency = RPS × latency`), and TCP pipes (`in-flight data = Throughput × RTT`).

### The M/M/1 Queueing Knee ($\rho = \lambda / \mu$)
$$W_q = \frac{\rho}{1 - \rho} \cdot \frac{1}{\mu}$$
* Utilization $\rho = \lambda / \mu$ measures how busy a link is (`0` = empty, `1` = 100% saturated).
* Below **$\rho \approx 0.80$ (80%)**, queues stay modest. Past the **80% knee**, queueing delay explodes vertically:
  * At $\rho = 0.50$: $\frac{0.5}{0.5} = 1\times$ base service time.
  * At $\rho = 0.95$: $\frac{0.95}{0.05} = \mathbf{19\times}$ base service time!
* *Where M/M/1 Lies:* Real internet traffic arrives in sharp bursts (heavy-tailed), not smooth Poisson drops—use M/M/1 for **shape and intuition**, and always measure real percentiles (**`p50`, `p95`, `p99`**) and **jitter (`p99 - p50`)**!

### Buffer Fill Time & Multi-Link Reliability (`CNNP Problems.docx`)
* **Buffer Fill Time:** Packets arrive at `800 pkt/s` and drain at `600 pkt/s` into a `500`-packet buffer → net buildup is `800 - 600 = 200 pkt/s` → buffer overflows in **`500 / 200 = 2.5 seconds`**!
* **Multi-Link Delivery Rate:** Three independent hops with `1%`, `2%`, and `3%` drop rates → survival probability = $0.99 \times 0.98 \times 0.97 = \mathbf{94.11\%}$ (`5.89%` total loss).

### Bandwidth-Delay Product (BDP) & Window-Limited Throughput (Practice Q9)
$$\text{BDP} = \text{Bandwidth (bps)} \times \text{RTT (seconds)}$$
*Intuition:* BDP is the exact number of bytes that must be "in the air" at once to keep the entire highway full.
* **Mumbai–Frankfurt Worked Check (`1 Gbps`, `RTT = 120 ms`):**
  * $\text{BDP} = 10^9\text{ bps} \times 0.120\text{ s} = 120\text{ Mbit} = \mathbf{15\text{ MB}}$ (`10,000` Ethernet packets of `1500 B`).
  * With a fixed unscaled `64 KB` (`65,536 B`) TCP window, the sender stalls waiting for ACKs after sending just 64 KB every 120 ms:
    $$\text{Max Throughput} = \frac{65,536 \times 8\text{ bits}}{0.120\text{ s}} = \mathbf{4.37\text{ Mbps}} \quad (\text{just } \mathbf{0.44\%} \text{ of the 1 Gbps pipe!})$$
  * Transferring a `10 GB` backup takes **`~5.1 hours`** at 64 KB vs. **`80 seconds`** with a scaled `15 MB` window!

### Why Mean Latency Lies for VoIP & Adaptive Jitter Buffers (Practice Q10)
Given 20 VoIP RTT samples: `[20, 22, 21, 23, 25, 22, 150, 24, 21, 180, 23, 22, 26, 21, 200, 22, 24, 23, 25, 22]` ms:
* **Mean = `45.8 ms`** and **Median (`p50`) = `23 ms`** — both look awesome against VoIP's `< 150 ms` target!
* **Reality:** **`p95 = 180 ms`** and **`p99 = 200 ms`**! Three out of 20 packets (15%!) spike massively late. A **fixed `40 ms` jitter buffer** drops all 3 spike packets (15% audio loss!), whereas an **adaptive jitter buffer** dynamically widens playout delay during bursts (trading slight extra delay for smooth voice). Root fix: **QoS / DSCP priority marking** for VoIP + **AQM**.

### Bufferbloat (*"The Dashboard That Was Green All Night"*) & Active Queue Management (AQM)
Imagine building a giant 200-car parking lot in front of a narrow 1-lane tollbooth (`10 Mbps`): cars never get turned away (`0.00%` packet loss!) and the tollbooth stays 96% busy—so naive monitoring dashboards stay **100% green**, while every driver sits stuck in standing traffic!
* **Math:** $200\text{ packets} \times 1,500\text{ B} \times 8\text{ bits} = 2.4\text{ Mbit} \implies \frac{2.4\text{ Mbit}}{10\text{ Mbps}} = \mathbf{240\text{ ms}}$ of standing queueing delay (or `5 MB` on `100 Mbps` = `400 ms`!).
* **The Real Fix:** **NEVER add more buffer RAM!** Deploy **Active Queue Management (AQM)** algorithms (**`RED`**, **`CoDel`**, **`FQ-CoDel`**) that drop or ECN-mark packets early to keep queues short and interactive traffic snappy!

---

# CO2 · Module 2: Being the Stack — Sockets, C10K, Lab 9/10 TCP & TLS (15 Marks)

## 1. POSIX Sockets, Framing, Six Classic Bugs & Server vs. Network Timeout PBQ

A **socket** is an OS kernel file descriptor representing one endpoint of a network pipe, uniquely identified by a **5-tuple**: `(protocol, src_ip, src_port, dst_ip, dst_port)`.

```mermaid
flowchart LR
    S["socket()"] --> B["bind()"] --> L["listen(fd, backlog)<br/>Feeds SYN Queue + Accept Queue"] --> A["accept()"] --> RW["recv() / send() loop"] --> C["close()"]
```

* **`SOCK_STREAM` (TCP)** = reliable, ordered byte stream (`listen/accept/connect/send/recv`); **`SOCK_DGRAM` (UDP)** = unreliable connectionless datagrams (`sendto/recvfrom`, preserves message boundaries—to make UDP reliable in app code, you must build sequence numbers, ACKs, timers, and retransmissions yourself).
* **The Two Queues Behind `listen(fd, backlog)`:** (1) **SYN Queue** holds half-open connections mid-3-way-handshake; (2) **Accept Queue** holds completed handshakes waiting for your app to call `accept()`.
* **Why Framing Is Mandatory on TCP:** TCP is a **water hose (byte stream)**, NOT a mail slot! One `send(1000 B)` can arrive across two `recv()` calls of `300 B` + `700 B`, or two sends can glue together (`HELLO\nWORLD\nNETWORK\n` → delimiter framing extracts **3 messages**!). Always pick one of 3 framing rules: **Fixed-length**, **Delimiter-based** (`\r\n`), or **Length-prefixed** (4-byte big-endian length header + payload).
* **Six Classic Stream-Socket Bugs:** (1) Ignoring **partial `read()` / `write()`** (always loop until all bytes transfer!), (2) Forgetting **message framing**, (3) Treating **`EAGAIN` / `EWOULDBLOCK`** on non-blocking sockets as an error, (4) Crashing on **`SIGPIPE`** when writing to a peer-closed socket (ignore `SIGPIPE`, handle `EPIPE`; clean peer close returns `0` from `recv()`), (5) Confusing `close()` with **half-close (`shutdown(fd, SHUT_WR)`)** (closes writing while still reading remaining peer bytes), (6) Missing **connect/read/write timeouts & deadlines**.
* **Server vs. Network Timeout PBQ (`N+98` & *"The Service That Was Fine Until It Wasn't"*):** When clients see intermittent timeouts while server CPU, RAM, and app error logs look totally normal, isolate the fault with **3 checks**:
  1. **Simultaneous client + server packet capture:** SYN reaches server & SYN-ACK leaves, but never arrives at client = return-path drop; handshake completes & server sends nothing = server bug.
  2. **Check `ss -lnt` accept-queue & `listen-overflow` counters:** When an app stops draining `accept()` fast enough, the kernel drops completed handshakes—which looks **identical to network packet loss** from the client!
  3. **Check firewall / NAT `conntrack` table utilization:** A full connection-tracking table silently drops *brand-new* connections while existing long-lived sessions keep working fine!

---

## 2. HTTP/1.1 RTT Accounting, DNS Failover & C10K Backpressure Numericals

* **Cold vs. Warm HTTP/1.1 Page Load (`CNNP Problems.docx`):**
  * **Cold first load:** `DNS lookup (60 ms) + TCP 1-RTT (40 ms) + TLS 2-RTT (80 ms) + HTTP GET 1-RTT (40 ms) =` **`220 ms`**.
  * **Warm subsequent request** (reusing cached DNS + persistent `Keep-Alive` TCP/TLS pipe): just **`40 ms`** (1 RTT)!
* **DNS-Only vs. Proxied L7 Failover (*"The Failover That Took a Day"*, Verified via Cloudflare Docs):**
  * **DNS-Only Load Balancing (Gray Cloud):** Health monitors remove dead IPs from DNS responses, **but** downstream ISP resolvers and clients cache old IPs for the full TTL (often ignoring tiny 30 s TTLs!), exposes origin IPs to DDoS, and **cannot support session affinity, endpoint drain, or Least-Outstanding-Requests steering**.
  * **Proxied Layer-7 Load Balancing (Orange Cloud / ALB):** Public edge Anycast IPs stay **100% unchanged**; edge nodes fail over to healthy origins in milliseconds (with **Zero-Downtime Failover: Temporary / Sticky**), hide origin IPs behind WAF/DDoS, and support **RFC 1912 CNAME Flattening** at the zone apex!

### Surviving 10,000 Concurrent Connections (C10K) & Backpressure (`Module-2 Scenario 5`)

| Concurrency Model | Kitchen Analogy | Kernel Cost & Memory (`10,000` Conns) | C10K Verdict |
| :--- | :--- | :--- | :--- |
| **Thread-per-Connection** | 10,000 chefs standing idle waiting for pots to boil | `1 MB stack × 10,000` = **`10 GB` RAM** + massive OS context-switching | Fails RAM & CPU limits |
| **`select()`** | 1 chef checking every single pot 1-by-1 | $O(N)$ scan, copies fd sets, **hard `FD_SETSIZE = 1,024` ceiling** | Hard crashes past 1,024 sockets |
| **`poll()`** | Same chef, no 1,024 cap | $O(N)$ scan, copies full `pollfd` array every call | Slow on 10,000 mostly-idle sockets |
| **`epoll()` (Linux) / `kqueue()` (BSD)** | **Kitchen bell** — kernel hands you ONLY ready sockets! | **`O(1)` ready list**; `16 KB × 10,000` = **`160 MB` RAM** (**62.5× less!**) | **C10K standard.** **LT** re-fires while unread data exists; **ET (`EPOLLET`)** fires once on state transition → **MUST drain non-blocking socket until `EAGAIN`**! |

* **Backpressure Math (Slow Mobile Client Streaming Proxy):**
  * Upstream producer sends at `5 Mbps`, slow mobile client drains at `2 Mbps` → excess buildup = `3 Mbps` = **`375 KB/s`** (`1 KB = 1,000 B`).
  * A `4 MB` (`4,000 KB`) per-connection high watermark fills in **`4,000 / 375 = 10.67 seconds`** → server must apply **backpressure**: remove `EPOLLIN` on the upstream producer socket and watch `EPOLLOUT` on the slow client until the buffer drains below its low watermark!
  * **Without Backpressure:** `500` slow clients over `1 hour (3,600 s)` accumulate $500 \times 375\text{ KB/s} \times 3,600\text{ s} = \mathbf{675\text{ GB}}$ → guaranteed OOM kill!

---

## 3. TCP Reliability, Week 9/10 C Labs (`tcp10.c` / `rto.c`), Congestion Control & TLS 1.3

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> SYN_SENT: Active open (send SYN)
    SYN_SENT --> ESTABLISHED: recv SYN+ACK / send ACK
    ESTABLISHED --> FIN_WAIT_1: Active close (send FIN)
    FIN_WAIT_1 --> FIN_WAIT_2: recv ACK
    FIN_WAIT_2 --> TIME_WAIT: recv FIN / send ACK
    TIME_WAIT --> CLOSED: wait 2 × MSL
```

### Key TCP Mechanics & Week 9/10 User-Space C TCP Labs (`tcp9.c`, `tcp10.c`, `rto.c`)
* **Why `TIME_WAIT` ($2 \times \text{MSL}$) Exists:** (1) Re-ACKs the peer's `FIN` if our final `ACK` gets lost, and (2) ensures stray delayed segments from this connection die before a new connection reuses the exact same IP/port 4-tuple.
* **Week 9/10 Lab Stack (`tun0` Virtual Interface):** Connects Linux kernel peer **`10.0.0.1`** to your user-space C TCP stack **`10.0.0.2`**, stress-tested under **`tc netem` 10% packet loss + 50 ms delay** (50/50 lines delivered!).
  * Server states: `LISTEN_S → SYN_RCVD → ESTABLISHED → LAST_ACK` (`RST 0x04` resets to `LISTEN_S`).
  * TCP Flag Hex Masks: `FIN = 0x01` · `SYN = 0x02` · `RST = 0x04` · `PSH = 0x08` · `ACK = 0x10` (`SYN|ACK = 0x12`, `PSH|ACK = 0x18`, `FIN|ACK = 0x11`).
  * **Wrap-Safe 32-Bit Sequence Comparison:** Because sequence numbers wrap modulo $2^{32}$, compare them via signed 32-bit difference **`(int32_t)(ack - c.snd_una) > 0`**!
* **Seq/ACK Out-of-Order Reassembly (`Module-2 Q6`):** Client ISN `5000`, Server ISN `9000`. After 3-way handshake, client sends 4 × `1,000 B`: Seg 1 (`5001–6000` → ACK `6001`), Seg 2 (`6001–7000` **LOST**), Seg 3 (`7001–8000` buffered → dup ACK `6001`), Seg 4 (`8001–9000` buffered → dup ACK `6001`). Retransmitting Seg 2 completes `6001–9000` in order → server returns cumulative **ACK `9001`**!
* **Exact RFC 6298 / Lab 10 `rto.c` Trace (`RTO_INIT = 1000 ms`, `RTO_MIN = 200 ms`, `RTO_MAX = 60,000 ms`):**
  $$\text{1st sample } R:\quad \text{SRTT}=R,\quad \text{RTTVAR}=\frac{R}{2},\quad \text{RTO}=\text{clamp}(\text{SRTT}+4\cdot\text{RTTVAR})$$
  $$\text{Next samples:}\quad \text{SRTT}=\frac{7}{8}\text{SRTT}+\frac{1}{8}R,\quad \text{RTTVAR}=\frac{3}{4}\text{RTTVAR}+\frac{1}{4}|\text{SRTT}-R|,\quad \text{RTO}=\text{SRTT}+\max(G, 4\cdot\text{RTTVAR})$$
  * **Sample 1 (`100 ms`):** `SRTT = 100.0`, `RTTVAR = 50.0`, **`RTO = 300.0 ms`**.
  * **Sample 2 (`140 ms`):** `SRTT = 87.5 + 17.5 = 105.0`, `RTTVAR = 37.5 + 0.25(40) = 47.5`, **`RTO = 105 + 190 = 295.0 ms`**.
  * **Sample 3 (`60 ms`):** `SRTT = 99.375`, `RTTVAR = 46.875`, **`RTO = 286.875 ms`**.
  * **Timeouts 1 & 2 (Exponential Backoff):** `RTO × 2` → **`573.750 ms`** → **`1147.500 ms`** (`1 ms` sample clamps to `200 ms`; 20 timeouts clamp to `60,000 ms`).
  * **Karn's Algorithm:** **NEVER** call `rto_sample()` on a retransmitted segment (`s->retx == 1`) because you cannot tell whether the ACK belongs to the 1st or 2nd copy!
* **Window Scale (RFC 7323 — *"The Transfer That Ran at 13 Mbit/s"*):** Classic TCP's 16-bit receive window maxes at `65,535 B`. On a `1 Gbps` link (`40 ms` RTT, `BDP = 5 MB`), omitting Window Scaling caps throughput at $\frac{65,535 \times 8}{0.040} = \mathbf{13.11\text{ Mbit/s}}$! Because Window Scale is negotiated **ONLY in the initial SYN**, stripping it traps the connection at 13 Mbps forever!
* ***"The Upgrade That Made It Slower"*:** Oversized buffers on a new router (bufferbloat), **Nagle + Delayed ACK** deadlocking tiny writes (fix: `TCP_NODELAY` or coalesce writes), or an overlay tunnel cutting MTU without MSS clamping!

### Congestion Control (Oct 1986 Collapse, Reno RTT 1–15 Trace & Modern Signals)
In **October 1986**, the internet suffered **congestion collapse** (throughput crashed 1,000× under uncontrolled retransmissions). Van Jacobson capped in-flight bytes at $\min(\text{cwnd}, \text{rwnd})$:
* **Whiteboard TCP Reno Trace (`cwnd=1 MSS, ssthresh=16 MSS`; 3 Dup ACKs at RTT 8; Timeout at RTT 13):**
  1. **Slow Start (doubles/RTT):** RTT 1=`1`, RTT 2=`2`, RTT 3=`4`, RTT 4=`8`, RTT 5=`16` *(reaches `ssthresh` → switches to Congestion Avoidance!)*.
  2. **Congestion Avoidance (`+1 MSS/RTT`):** RTT 6=`17`, RTT 7=`18`, RTT 8=`19` → **3 Duplicate ACKs!** (Mild loss: **Fast Retransmit + Fast Recovery** sets `ssthresh = floor(19/2) = 9`, **`cwnd = 9`**, stays in CA!).
  3. **Post-Recovery CA:** RTT 9=`10`, RTT 10=`11`, RTT 11=`12`, RTT 12=`13`, RTT 13=`14` → **RTO Timeout!** (Severe congestion: `ssthresh = floor(14/2) = 7`, **`cwnd` resets to `1 MSS`** → Slow Start!).
  4. **Slow Start Again:** RTT 14=`2`, RTT 15=`4`.
* **Five Congestion Control Families:** **Tahoe** (resets `cwnd→1` on *any* loss) · **Reno** (halves `cwnd` on 3 dup ACKs, resets `1` on timeout) · **CUBIC** (cubic growth for fast high-BDP pipes) · **BBR** (models bottleneck bandwidth & min RTT—**beats loss-based TCP on lossy wireless links!**) · **ECN** (routers mark IP header *before* dropping packets!).
* **Mathis Throughput & RTT Unfairness:** $\text{Throughput} \propto \frac{\text{MSS}}{\text{RTT}\cdot\sqrt{p}}$ — a `10 ms` flow captures **~10× more bandwidth** than a `100 ms` flow on the same bottleneck!

### TLS 1.3 (RFC 8446) & CO2 Interop Gate
* **TLS 1.3:** **1-RTT handshake** (optional 0-RTT carries replay risk—safe only for idempotent reads), mandatory forward secrecy, **SNI** (picks virtual hostname cert on shared IP), and **ALPN** (negotiates `h2` vs. `http/1.1` with zero extra RTT).
* **Bank Portal TLS Troubleshooting (`Module-2 Q8`):** (1) `"Not trusted"` → missing intermediate CA or untrusted/expired root CA; (2) `"Name mismatch"` on bare domain `bank.example.com` → cert **SAN** only lists `www.bank.example.com` (also verify SNI); (3) Old payment terminal fails → server enforces TLS 1.3-only while terminal only supports TLS 1.2!
* **CO2 Interop Gate:** Prove your custom C TCP stack via a **1 MB bidirectional transfer against an unmodified Linux kernel TCP peer** over an impaired link (`tc netem`), verified by checksums and captures.

---

# CO3 · Module 3: Addressing, OSPF Deep Dive, NAT, FHRP, BGP & Overlays (15 Marks)

## 1. CIDR, VLSM vs. FLSM, Summarization, IPv6/NAT64, DHCP Relay & DNS Zones

* **VLSM Recipe:** Apply growth first if requested (**`+60%` growth** = $\lceil\text{hosts}\times 1.6\rceil$; e.g., `100 × 1.6 = 160` needs `/24` = 254 usable, NOT `/25`!). Sort subnets **largest → smallest** so blocks pack cleanly on power-of-2 boundaries ($2^{32-n}-2 \ge \text{hosts}$).
  * *Practice Q1 (`192.168.10.0/24`):* CS `100` (`/25`: `.0–.127`), ECE `50` (`/26`: `.128–.191`), Library `25` (`/27`: `.192–.223`), Admin `12` (`/28`: `.224–.239`), 3 × P2P (`2` each → `/30`s: `.240/30, .244/30, .248/30`), free `.252/30`. **Why FLSM fails:** 7 equal `/25` subnets need `896` IPs (doesn't even fit!) and waste 124 IPs on every 2-host P2P link!
* **Route Summarization & *"The Summary That Was Never Advertised"*:** Combine contiguous subnets under their longest shared binary prefix. **SLM Trap:** OSPF ABRs and BGP speakers **only advertise a summary if ≥ 1 more-specific constituent route is active** in the RIB/area! Always install a local **`Null0` discard route** so packets to unallocated holes don't bounce back to a default route in a routing loop.
* **IPv6 & NAT64 (`3.1..pptx`):** 128 bits (8 hex groups). An ISP `/48` split into `/64` LANs has $64 - 48 = 16$ subnet bits (**`65,536`** `/64`s) and 64-bit IID. Compress leading zeros per group and collapse **one** longest zero run with `::` (`2001:0db8:abcd:0002:0000:0000:0000:0010` → **`2001:db8:abcd:2::10`**). Replaces broadcast ARP with multicast **Neighbor Solicitation (NDP)**. **NAT64** translates between IPv6-only clients and IPv4-only servers.
* **DHCPv4 Relay (`3.2..pptx`) & DNS Zones:** **DORA** (`Discover → Offer → Request → Ack`). Because `Discover` is broadcast (blocked by routers), a **DHCP Relay Agent** converts it to unicast toward the central DHCP server and stamps **`giaddr`** (tells the server *which subnet pool* to allocate from!), **`hops`**, and optional **Option 82** (Circuit/Remote ID). No-IP debug order: **L1/L2 link → DHCP/relay → IP/mask/gateway → DNS**.
  * **5 DNS Zone Types:** **Forward** (name → `A`/`AAAA`), **Reverse** (IP → `PTR`), **Primary** (read-write master), **Secondary** (read-only replica), **Stub** (only `SOA`/`NS`/glue pointers).

---

## 2. Control vs. Data Plane, OSPF Deep Dive (`3.3..pptx`), NAT, FHRP, BGP & Overlays

```mermaid
flowchart LR
    CP["Control Plane (The Brain)<br/>OSPF (RFC 2328) / BGP / Static<br/>Builds Routing Table (RIB)"] -->|Installs best routes| DP["Data Plane (The Muscle)<br/>Forwards at wire speed:<br/>1. Longest-Prefix Match (LPM)<br/>2. TTL−1 & IPv4 Checksum<br/>3. ARP for Next-Hop MAC"]
```

* **Route Selection Order:** **1. Longest-Prefix Match (LPM)** (`/24` always beats `/16` and `/0`!) → **2. Lower Administrative Distance (AD)** (**Internal EIGRP `90` < OSPF `110` < RIP `120`**) → **3. Lower Protocol Metric**.
* **Distance-Vector (RIP) vs. Link-State (OSPF):** DV routers gossip hop counts only, suffering **count-to-infinity** loops when links die (mitigated by **split horizon**, **poison reverse**, and **hold-down / triggered updates**). **OSPF (RFC 2328)** gives every router the exact same map (**LSDB**) and runs **Dijkstra SPF**!
* **OSPF Complete Deep Dive (`3.3..pptx`):**
  * **5 OSPF Packet Types:** **`1. Hello`** (discover/keepalive) → **`2. DBD`** (Database Description — LSDB summary) → **`3. LSR`** (Link-State Request) → **`4. LSU`** (Link-State Update — floods LSAs) → **`5. LSAck`** (acknowledgement).
  * **7 OSPF Neighbor States:** **`Down → Init → 2-Way → ExStart → Exchange → Loading → Full`** *(non-DR/BDR routers on broadcast LANs intentionally stay in `2-Way` with each other!)*.
  * **DR / BDR Election & Adjacency Math (6-Router LAN):** Elected by highest OSPF priority (tie-break: highest Router ID). Without DR/BDR, 6 routers build a full mesh of $\frac{n(n-1)}{2} = \frac{6\times 5}{2} = \mathbf{15}$ adjacencies; with DR + BDR, only $2n - 3 = 2(6) - 3 = \mathbf{9}$ adjacencies!
  * **Multi-Area OSPF & LSA Types:** Dividing a campus into **Backbone Area 0 + Edge Areas** linked by **ABRs (Area Border Routers)** contains SPF recalculations when one edge link flaps! **LSA Type 1** = Router LSA (intra-area) · **LSA Type 2** = Network LSA (DR, intra-area) · **LSA Type 3** = Summary LSA (ABR, inter-area).
  * **OSPF Cost Formula:** $\text{Cost} = \frac{\text{Reference Bandwidth}}{\text{Link Bandwidth}}$ (`10/100/10 Mbps` @ `100 Mbps` ref BW = `10 + 1 + 10 = 21`). Tune Hello/Dead timers + **BFD** for **< 5 s convergence**!
* **NAT/PAT, Twice NAT, FHRP, BGP & Overlays (`3.4..pptx`):**
  * **PAT (NAT Overload)** shares public IPs across hundreds of private hosts via source ports; **Twice NAT** translates *both* source and destination IPs at a VPN gateway when an on-prem network (`192.168.0.0/16`) connects to an overlapping cloud VPC (`192.168.0.0/16`)!
  * **FHRP (HSRP/VRRP) + PAT + BGP Dual-Uplink Trap (*TechNova*):** Existing sessions drop when PAT shifts from ISP-A's public IP to ISP-B's IP. Worse, if HSRP stays active on R1 while BGP steers inbound traffic via R2, R2's stateful NAT/firewall drops **asymmetric return traffic**! *Fix:* Couple **HSRP/VRRP interface/object tracking** directly to ISP/BGP health!
  * **BGP Policy Controls:** Outbound primary ISP-A = **higher Local Preference** (`200` vs. `100`); Inbound primary ISP-A = **AS-Path Prepending** on ISP-B (or lower **MED** if same ISP). True resilience needs diverse carriers, conduits, power & routers.
  * **Overlays (VXLAN +50 B / IPsec-GRE):** Encapsulation shrinks effective inner MTU (`1500 - 50 = 1450 B`, or `1400 B` for IPsec) → small pings pass while big HTTPS hangs! Fix: jumbo underlay MTU (`≥ 1550/1600 B`) OR **TCP MSS Clamping (`MTU - 40`)** + never block ICMP Packet-Too-Big!

---

# KL University Official Solved Scenario Bank (CO1–CO3 · 3 × 15M Blueprint)

### CO1 Solved Numericals (`CO1 Scenario Based Questions.docx`)
1. **Hyd–Blr File Transfer (`12,000 B`, MTU `1500 B`, L4 `20` + L3 `20` + L2 `18` = `58 B`):** Max payload `1460 B` → **9 pkts** (`8×1460 + 1×320`; last frame `378 B >= 64 B` min Ethernet); total wire = **`12,522 B`** (`522 B` headers = **`4.17%`** of wire / **`4.35%`** over payload).
2. **E-Commerce Series (`100/50/80 Mbps`, `40 Mbps`, `L=200, λ=100`, `20 ms`):** Min-cut `50 Mbps` → $\rho=\mathbf{80\%}$ (M/M/1 knee), $W = \mathbf{2.0\text{ s}}$, BDP = **`125 KB`** at `20 ms` RTT *(`250 KB` if `20 ms` is one-way!)*.
3. **Data Centre (`200 Mbps`, `120 Mbps`, `1000 B`, queue `50`):** $\rho=60\%$, $\lambda=\mathbf{15,000\text{ pkt/s}}$, $W_q=\mathbf{3.33\text{ ms}}$.

### CO2 Solved Scenario (15M): C10K Streaming Proxy, Lab 10 TCP & Bank TLS 1.3
* **(a) [5M · BTL3]:** `10k` threads (`10 GB`) vs. `epoll` (`160 MB`); slow client excess `375 KB/s` fills `4 MB` in `10.67 s` (`500` clients = `675 GB/hr` OOM!) → watermark backpressure (`EPOLLIN`/`EPOLLOUT`).
* **(b) [6M · BTL4]:** TCP Reno RTT 1–15 trace (`1..19 [3 dup ACK→9]..14 [TO→1, ss=7]→2→4`); RFC 6298 `rto.c` (`1000→300→295→286.875→573.750`), Karn's rule (`retx==1`), wrap-safe `(int32_t)(ack - snd_una) > 0`, Window Scale in SYN (`13.11 Mbps`).
* **(c) [4M · BTL5]:** Bank TLS 1.3 fixes: install intermediate CA chain, add root domain to **SAN** (+ **SNI**), allow TLS 1.2 for legacy terminal; verify via proxied L7 LB failover vs. DNS-only TTL lag.

### CO3 Solved Scenarios (15M): Campus VLSM, Multi-Area OSPF & Dual-ISP Failover
* **(a) [5M · BTL3]:** `10.20.0.0/22` Campus VLSM (`100→/25, 60→/26, 50→/26, 28→/27, 20→/27, 12→/28, P2P→/30`; core summary `10.20.0.0/23` + `Null0`) OR `192.168.10.0/24` (`100/50/25/12/3×2` + FLSM waste); Merger collision (`10.0.60–119/24` = **60 segments**, `180` vs. `390` person-days; moving all of B to `10.1.0.0/16` preserves single-route summarization).
* **(b) [6M · BTL4]:** Multi-Area OSPF (Area 0 + ABRs + LSA Types 1/2/3), DR/BDR cuts 6-router LAN `15 → 9`, OSPF cost `21`, LPM → AD (`EIGRP 90 < OSPF 110 < RIP 120`) → Metric, `<5s` + BFD.
* **(c) [4M · BTL5]:** HSRP/VRRP uplink tracking prevents asymmetric PAT drops; BGP Local Preference + AS-Path Prepending; VXLAN/IPsec overlay **TCP MSS clamping** + PMTUD.
