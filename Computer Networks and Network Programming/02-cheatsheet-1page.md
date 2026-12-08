# Computer Networks and Network Programming — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Wed, Dec 16, 2026 · 10:00–11:30 AM · CO1–CO3 · Descriptive

---

## CO1 · Network as a Measured System (Weeks 01–02)
* **Encapsulation & MTU:** Headers add per-layer overhead; link **MTU** caps L3 packet size. Blocked ICMP "Fragmentation Needed" with `DF=1` creates a silent **MTU black hole**.
* **Delay Equation:**
  $$d_{\text{total}} = \sum_{\text{hops}} (d_{\text{proc}} + d_{\text{queue}} + d_{\text{trans}} + d_{\text{prop}}), \quad d_{\text{trans}} = \frac{L}{R}, \quad d_{\text{prop}} = \frac{\text{dist}}{s}\; (s_{\text{fiber}} \approx 2\times 10^8\text{ m/s})$$
  *Throughput = bottleneck min-cut ($\min_i R_i$), not average.* Three-point captures isolate delay/loss by segment.
* **Little's Law & M/M/1:** $L = \lambda W$. For M/M/1 ($\rho = \lambda/\mu$): $W_q = \frac{\rho}{1-\rho}\frac{1}{\mu}$, $W = \frac{1}{\mu - \lambda}$. **Knee $\approx \rho = 0.80$**; sharp blow-up near $\rho \to 1$. Always use M/M/1 for intuition + measure `p50`/`p99` & jitter (`p99 - p50`).
* **BDP & Bufferbloat:** $\text{BDP} = \text{Bandwidth} \times \text{RTT}$ (bytes in flight to fill pipe). Small window caps throughput at $\text{Window}/\text{RTT}$. Oversized buffers cause **bufferbloat** (high latency/jitter).

---

## CO2 · Being the Stack: Sockets, TCP, Congestion & TLS (Weeks 04–07)
* **Sockets & Traps:** `listen()` feeds SYN queue + Accept queue (size via Little's Law). Handle partial `read()`/`write()`, framing, `EAGAIN`, `SIGPIPE`, half-close (`SHUT_WR`), and timeouts.
* **HTTP & DNS:** HTTP/1.1 vs HTTP/2 multiplexing vs HTTP/3 (QUIC). DNS records (`A`, `AAAA`, `CNAME`, `MX`, `NS`, `TXT`, `SOA`) & **TTL** caching vs failover speed.
* **C10K Concurrency:**
  * `select()` ($O(N)$, 1024 FD cap, copies sets) → `poll()` ($O(N)$, no 1024 cap, copies array) → `epoll()` ($O(1)$ ready notification).
  * **LT** re-fires while data remains; **ET** fires on transition → non-blocking drain until `EAGAIN` + backpressure.
* **TCP FSM, RTO & Congestion:**
  * `TIME_WAIT` ($2 \times \text{MSL}$) protects against delayed duplicates & final ACK loss; 32-bit sequence numbers wrap mod $2^{32}$; `rwnd` = receiver free capacity.
  * **RTO:** $\text{SRTT}=(1-\alpha)\text{SRTT}+\alpha R$ ($\alpha=1/8$), $\text{RTTVAR}=(1-\beta)\text{RTTVAR}+\beta|\text{SRTT}-R|$ ($\beta=1/4$), $\text{RTO}=\text{SRTT}+\max(G, 4\cdot\text{RTTVAR})$. **Karn's algorithm** skips RTT sample on retransmissions. Nagle + delayed ACK can stall small writes (`TCP_NODELAY`).
  * **CC:** $\min(\text{cwnd}, \text{rwnd})$; Slow Start → **AIMD** (+1 MSS/RTT, /2 on loss) + Fast Retransmit (3 dup ACKs); **Mathis:** $\text{Throughput} \propto \frac{\text{MSS}}{\text{RTT}\sqrt{p}}$; Cubic, BBR, ECN.
* **TLS 1.3:** 1-RTT handshake (0-RTT replay risk), forward secrecy, no renegotiation, **SNI** (hostname), **ALPN** (`h2`/`http/1.1`).

---

## CO3 · Addressing, Routing & Internetworking (Weeks 03 & 08)
* **CIDR, VLSM & DHCP:** Largest subnets first + growth margin (e.g., +60%); route summarization aggregates contiguous prefixes; IPv6 (128-bit); DHCP **DORA** + relay across subnets.
* **Planes & Forwarding:** Control plane builds routes; data plane executes **Longest-Prefix Match (LPM)**, decrements **TTL**, updates checksum, and resolves MAC via **ARP**.
* **Routing Protocols:** Distance-Vector **count-to-infinity** (mitigations: split horizon, poison reverse, hold-down/triggered updates) vs **OSPF** link-state (<5s convergence). Route order: **LPM → AD → metric**.
* **NAT, FHRP, BGP & Overlays:** NAT conserves IPv4 / breaks end-to-end IP; FHRP gives gateway redundancy; **BGP** uses policy/AS path between ASes; overlays add header overhead and shrink effective **MTU**.
