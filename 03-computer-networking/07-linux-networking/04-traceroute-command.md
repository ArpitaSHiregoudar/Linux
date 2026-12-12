# The traceroute Command

### 1. What is it?
`traceroute` is a Linux network diagnostic command that maps the exact **hop-by-hop path** packets take from your machine to a destination host. A **hop** is each intermediate router (gateway) that forwards your packet along the network. It also measures the **RTT (Round-Trip Time)**—how many milliseconds each hop takes to respond—and reveals where traffic slows down or gets dropped.

### 2. Why is it needed?
- **Pinpoints where connectivity breaks:** Tools like `ping` only tell you *if* a destination is reachable; `traceroute` shows *which specific router or network boundary* is dropping packets.
- **Identifies routing loops and misconfigurations:** Reveals if traffic is bouncing back and forth between routers or taking an unexpected detour (for example, going over the public internet instead of a private VPC link).
- **Locates high-latency hops:** Shows where delays spike along the path so you know whether the bottleneck is inside your local network, your cloud provider, or the remote server.
- **Diagnoses firewall blocks:** Helps distinguish between a packet lost mid-path and traffic blocked right at a security boundary (such as an AWS Security Group or firewall).

### 3. How does it work?
`traceroute` relies on **TTL (Time to Live)**—a counter in the IP packet header that limits how many hops a packet can travel before being discarded. Every router decreases the TTL by `1` before forwarding the packet.

1. **Send probes with `TTL=1`:** Your machine sends 3 probe packets (by default, UDP packets on Linux) to the destination with `TTL=1`.
2. **First router expires the packet:** The first router reduces TTL to `0`, drops the packet, and sends back an **ICMP Time Exceeded** message to your machine.
3. **Record Hop 1:** `traceroute` captures the first router's IP address and calculates the RTT for each of the 3 probes.
4. **Increment TTL (`TTL=2, 3, ...`):** `traceroute` repeats the process with `TTL=2` (reaches the second router), then `TTL=3`, and so on, discovering one hop per TTL step.
5. **Reach the destination:** When probes finally arrive at the target host, the host replies with an **ICMP Port Unreachable** (for UDP probes) or **ICMP Echo Reply** (for ICMP probes), signaling that the trace is complete.

### 4. Real-world example
Imagine mailing a series of letters from your city to an office across the country, each with a special instruction: *"Destroy this letter after `N` post offices and mail back a receipt from whichever office destroyed it."*
- Letter 1 (`N=1`) stops at your local sorting hub, which mails back a receipt—now you know Hub 1.
- Letter 2 (`N=2`) passes Hub 1 and stops at the regional hub—now you know Hub 2.
- If Hub 3 has a policy against sending receipts, you hear nothing (`* * *`), even though Letter 4 (`N=4`) still passes through Hub 3 and reaches Hub 4!

### 5. Technical example
Suppose you are on an **Ubuntu Linux EC2 instance** inside an AWS VPC and want to trace the path to `api.github.com` to verify outbound routing and check for packet drops.

```text
Ubuntu EC2 ──(TTL=1)──> [Hop 1: VPC Router]       ──> ICMP Time Exceeded
Ubuntu EC2 ──(TTL=2)──> [Hop 2: ISP/AWS Edge]     ──> ICMP Time Exceeded
Ubuntu EC2 ──(TTL=3)──> [Hop 3: Firewall (quiet)] ──> (No reply: * * *)
Ubuntu EC2 ──(TTL=4)──> [Hop 4: Target Server]    ──> Destination Reached
```

#### Option A: Using `traceroute` (may need installation on Ubuntu)
Default UDP mode does **not** require `sudo`. However, using ICMP (`-I`) or TCP (`-T`) probes requires `sudo` because creating raw ICMP/TCP sockets needs root privileges.

```bash
# Default UDP trace (no sudo needed)
traceroute api.github.com

# TCP trace on port 443 (sudo required; useful when firewalls block UDP)
sudo traceroute -T -p 443 api.github.com
```

**Sample Output (illustrative):**

```text
traceroute to api.github.com (140.82.113.6), 30 hops max, 60 byte packets
 1  10.0.1.1 (10.0.1.1)  0.412 ms  0.389 ms  0.371 ms
 2  172.16.0.1 (172.16.0.1)  1.245 ms  1.198 ms  1.210 ms
 3  * * *
 4  ae-2.r24.iad02.example.net (198.51.100.14)  4.810 ms  4.790 ms  4.802 ms
 5  140.82.113.6 (140.82.113.6)  6.115 ms  6.088 ms  6.102 ms
```

**How to read the output:**
- **`30 hops max, 60 byte packets`**: Stops after 30 hops by default; each probe packet is 60 bytes.
- **`1  10.0.1.1 ... 0.412 ms  0.389 ms  0.371 ms`**: Hop number, router hostname/IP, and the 3 RTT measurements for that hop.
- **`3  * * *`**: All 3 probes timed out at hop 3 (no ICMP reply received within the timeout window). Because hop 4 still responded, hop 3 simply ignores traceroute probes rather than dropping traffic.
- **`5  140.82.113.6`**: The final destination IP replied, ending the trace.

#### Option B: Using `tracepath` (built into Ubuntu, no `sudo` needed)
`tracepath` is pre-installed on most Ubuntu systems (via `iputils-tracepath`), never needs `sudo`, and also discovers the **PMTU (Path Maximum Transmission Unit)**—the largest packet size allowed without fragmentation.

```bash
tracepath -n api.github.com
```
*(Tip: `-n` skips DNS reverse lookups so the output prints faster.)*

**Sample Output (illustrative):**

```text
 1?: [LOCALHOST]                      pmtu 9001
 1:  10.0.1.1                                              0.452ms
 2:  172.16.0.1                                            1.310ms pmtu 1500
 3:  no reply
 4:  198.51.100.14                                         4.901ms
 5:  140.82.113.6                                          6.204ms reached
     Resume: pmtu 1500 hops 5 back 5
```

**How to read `tracepath` output:**
- **`pmtu 9001` -> `pmtu 1500`**: Shows jumbo frames (`9001` bytes) inside AWS VPC stepping down to standard internet MTU (`1500` bytes) at hop 2.
- **`no reply`**: Equivalent to `* * *` in `traceroute`.
- **`reached`**: Confirms the packet arrived at the destination.

### 6. Important points

#### Reading `* * *` Timeouts Correctly
A `* * *` line does **not** automatically mean the network is broken:
- **Mid-path `* * *` (hops continue afterward):** The router at that hop forwarded your packet, but its firewall or configuration blocks sending ICMP Time Exceeded replies (very common for cloud/ISP core routers and AWS gateways). **Traffic is healthy.**
- **Trailing `* * *` (repeats until hop 30):** Packets are actually being dropped, or the final destination firewall is silently dropping your probe protocol (e.g., blocking UDP ports `33434+` or ICMP). Switch to TCP traceroute (`sudo traceroute -T -p 443 <host>`) to test if the application port itself is reachable.
- **Single `*` (e.g., `1.2 ms  *  1.4 ms`):** 1 of the 3 probes was dropped or rate-limited (ICMP rate limiting), which can indicate mild congestion or router CPU throttling on ICMP replies.

#### `tracepath` vs `traceroute`

| Feature | `traceroute` | `tracepath` |
| :--- | :--- | :--- |
| **Pre-installed on Ubuntu?** | Usually **no** (`sudo apt install traceroute`) | **Yes** (part of `iputils-tracepath`) |
| **Requires `sudo`?** | Only for ICMP (`-I`) or TCP (`-T`) probes | **Never** (uses unprivileged UDP sockets) |
| **Probe protocols** | UDP (default), ICMP (`-I`), TCP (`-T`) | UDP only |
| **Path MTU discovery** | No (unless `-F` is manually tested) | **Yes**, automatic (`pmtu`) |
| **Port customization** | Yes (`-p 443`, `-p 80`, etc.) | Limited (`-p` sets initial destination port) |
| **Best used when...** | You need TCP/ICMP probes to bypass firewalls | You want a quick check without root or need PMTU |

- **Useful flags for `traceroute`:** `-n` (numeric IPs only, much faster), `-I` (use ICMP), `-T -p 443` (use TCP port 443), `-w 2` (wait 2 seconds per probe), `-m 15` (set max hops to 15).
- **Asymmetric routing:** Return packets from a hop may take a different path back than your outbound packets took, so RTT reflects the combined outbound + inbound path.

### 7. DevOps relevance
- **AWS VPC & Cloud Networking:** On AWS EC2, AWS infrastructure hops (VPC router, NAT Gateway, Transit Gateway) often show `* * *`. Using `sudo traceroute -T -p 443 <endpoint>` or `tracepath` confirms whether packets leave your subnet, pass through a NAT Gateway or Transit Gateway, or get dropped by a Network ACL or Security Group.
- **Kubernetes & Docker:** Running `traceroute` or `tracepath` from inside a Pod or container helps verify whether traffic stays on the internal CNI overlay network or gets hairpinned/routed incorrectly, and `tracepath` catches **MTU mismatches** (e.g., `1500` vs `1450` in VXLAN overlays) that cause silent TLS hangs.
- **Linux Administration:** Useful before escalating network tickets—always run with `-n` to rule out slow DNS resolution first.
- **CI/CD Pipelines:** In GitHub Actions or self-hosted runners, a TCP `traceroute -T -p 443` step during failure debugging quickly proves whether a timeout is a runner egress firewall block or an upstream outage.

### 8. Quick revision
- `traceroute` maps the hop-by-hop network path by incrementing the IP **TTL** from `1` upward and listening for **ICMP Time Exceeded** replies.
- Use `-n` (`traceroute -n` / `tracepath -n`) to skip reverse DNS lookups for faster troubleshooting.
- `* * *` in the middle of a trace usually means a router suppresses ICMP replies (harmless); `* * *` at the end means packets or probe replies are blocked/dropped.
- Use `tracepath` when you have no `sudo` access or want to detect **Path MTU** drops; use `sudo traceroute -T -p <port>` when firewalls block default UDP probes.
- Never confuse ICMP rate-limiting on an intermediate hop with real packet loss—always check latency and loss at the final destination hop.
