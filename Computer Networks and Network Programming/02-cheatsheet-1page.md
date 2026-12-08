# Computer Networks and Network Programming — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Wed, Dec 16, 2026 · 10:00–11:30 AM · 45 Marks (3 × 15M Scenarios) · BTL3–5 Heavy

---

## CO1 · The Network as a Measured System (15M)
* **Encapsulation & MTU:** Standard TCP/IPv4 MSS over 1500 B MTU = $1500 - 20\text{ (IP)} - 20\text{ (TCP)} = 1460\text{ B}$; L2+L3+L4 headers = $18+20+20 = 58\text{ B}$. Blocked ICMP *"Fragmentation Needed"* with `DF=1` → **MTU black hole** (*"transfer stopped at 1.2 MB"*).
* **Delay & Min-Cut:** $d_{\text{total}} = \sum(d_{\text{proc}} + d_{\text{queue}} + \frac{L}{R} + \frac{\text{dist}}{s})$ ($s_{\text{fiber}}\approx 2\times 10^8\text{ m/s}$). Path throughput = **min-cut** ($\min_i R_i$). Use **3-point captures** to isolate hop fault.
* **Little's Law & M/M/1:** $L = \lambda W$ · $W_q = \frac{\rho}{1-\rho}\frac{1}{\mu}$ ($\rho=\lambda/\mu$). **Knee $\approx 0.80$**; at $\rho=0.95$, delay is $19\times$ that at $0.50$. Report **`p50`/`p95`/`p99` & jitter (`p99-p50`)**, never mean alone!
* **BDP & Bufferbloat:** $\text{BDP} = \text{BW} \times \text{RTT}$. Oversized buffers cause **standing delay at 0% loss** (*"dashboard green all night"*: $200\times 1500\times 8 / 10\text{ Mbps} = 240\text{ ms}$!).

---

## CO2 · Being the Stack: Sockets, HTTP, DNS, Concurrency, TCP & TLS (15M)
* **Sockets & Framing:** Server `socket→bind→listen→accept→recv/send→close`; `listen()` feeds **SYN + Accept queues**. TCP is a byte stream (`1 send ≠ 1 recv`) → needs **fixed/delimiter/length-prefixed framing**. Watch partial I/O, `EAGAIN`, `SIGPIPE`, half-close (`SHUT_WR`), timeouts/deadlines.
* **HTTP & DNS:** RTT adds up across `DNS + TCP + TLS + HTTP`. DNS caching / ignored TTLs cause slow failover (*"failover that took a day"* → fix with **proxied L7 LB**). Diagnose with `dig`/`nslookup`.
* **C10K:** `select()` ($O(N)$, 1024 cap) → `poll()` ($O(N)$) → **`epoll()`/`kqueue()`** ($O(1)$ ready list). **LT** re-fires; **ET** requires non-blocking drain to `EAGAIN` + end-to-end **backpressure**.
* **TCP Mechanics & CC:** `TIME_WAIT` ($2\times\text{MSL}$); 32-bit seq wrap; **Window Scale negotiated ONLY in SYN** (omitting caps 1 Gbps / 42 ms link at **~12.5–13 Mbps**!).
  * **RTO:** $\text{SRTT}=\frac{7}{8}\text{SRTT}+\frac{1}{8}R$, $\text{RTTVAR}=\frac{3}{4}\text{RTTVAR}+\frac{1}{4}|\text{SRTT}-R|$, $\text{RTO}=\text{SRTT}+\max(G,4\cdot\text{RTTVAR})$. **Karn's rule** skips RTT on retransmissions. Nagle + Delayed ACK (`TCP_NODELAY`).
  * **CC:** $\min(\text{cwnd},\text{rwnd})$; Slow Start → **AIMD** (+1 MSS/RTT, ×0.5 loss) + 3-dup-ACK Fast Retransmit; **Mathis** $\propto \frac{\text{MSS}}{\text{RTT}\sqrt{p}}$; **CUBIC**, **BBR** (BW/RTT model), **ECN** (mark before drop).
* **TLS 1.3 & Interop:** **1-RTT** (0-RTT replay risk), validate **chain + validity + hostname + root CA**, **SNI**, **ALPN** (`h2`/`http/1.1`). Interop gate = 1 MB bidirectional transfer vs unmodified Linux TCP under delay/loss.

---

## CO3 · Addressing, Routing & Internetworking (15M)
* **VLSM & IPv6:** Sort **largest→smallest**, add growth (+60%), align boundaries, summarize contiguous blocks (`192.168.10.0/24` → Sales `/26` + HR `/27` + IT `/28` → summary `/25`). IPv6 `/48` → `/64` = 16 subnet bits (65,536 subnets), 64-bit IID, compress `::` once; Neighbor Solicitation uses multicast (no ARP broadcast).
* **DHCP & DNS Zones:** **DORA** + **DHCP Relay** across routed subnets. Zones: **Forward (`A`/`AAAA`)**, **Reverse (`PTR`)**, **Primary**, **Secondary**, **Stub**.
* **Routing & Selection:** Control vs Data plane (**LPM + ARP + TTL**). Order: **LPM → AD (OSPF 110 < RIP 120) → Metric**. DV count-to-infinity (split horizon, poison reverse, hold-down) vs **OSPF** (Hello → LSAs → LSDB → Dijkstra SPF, <5s convergence).
* **Resilience & Overlays:** **PAT** shares 1 public IP via ports; **FHRP (HSRP/VRRP)** gives VIP gateway failover; **BGP** selects ISP by **policy** (Local Pref / AS-Path); **Overlay tunnel** cuts MTU (`1500 - 50 = 1450 B` → PMTUD + MSS clamping).
