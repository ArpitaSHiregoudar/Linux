# ss and netstat Commands

### 1. What is it?
`ss` (**Socket Statistics**) and `netstat` (**Network Statistics**) are Linux command-line tools used to inspect active network connections, **open ports** (numbered endpoints where programs wait for traffic), and **sockets** (software endpoints used to send and receive network data). `ss` is the modern, faster replacement from the `iproute2` package, while `netstat` is the legacy tool from the deprecated `net-tools` package.

---

### 2. Why is it needed?
* **Check listening services:** Verify whether applications like Nginx, PostgreSQL, or Docker containers are actually listening on the expected IP address and port.
* **Troubleshoot port conflicts:** Find out which **PID** (Process ID) and program already occupy a port when a new service fails to start with `Address already in use`.
* **Debug connection issues:** See whether incoming connections are `ESTAB` (established), stuck in `SYN-RECV` (half-open), or piling up in `TIME-WAIT`.
* **Monitor connection scale:** Get quick summary counts of thousands of sockets during high traffic or DDoS-like spikes without slowing down the server.
* **Verify bind addresses:** Confirm whether a service is exposed publicly (`0.0.0.0` or `*`) or restricted safely to localhost (`127.0.0.1`).

---

### 3. How does it work?
1. **User runs the command:** You invoke `ss` (or legacy `netstat`) with flags filtering by protocol, socket state, and numeric output.
2. **Tool queries the Linux kernel:**
   * **`ss` (Modern):** Reads socket data directly from kernel space via **Netlink sockets** (`tcp_diag` / `inet_diag` kernel modules), returning results almost instantly.
   * **`netstat` (Legacy):** Parses plain-text virtual files inside `/proc/net/` (such as `/proc/net/tcp` and `/proc/net/udp`), which becomes very slow when a server has tens of thousands of connections.
3. **Optional process mapping (`-p`):** If requested, the tool scans `/proc/<pid>/fd/` to match each socket inode to its owning process name and PID (requires `sudo` for processes owned by other users).
4. **Formatted output:** The tool prints each socket's state, receive/send queue sizes, local address:port, peer address:port, and process details.

---

### 4. Real-world example
Think of a busy **apartment building reception desk**:
* Each **port** is a numbered apartment mailbox or intercom line (e.g., port `80` for HTTP, `22` for SSH).
* A **listening socket** is an intercom switched on and waiting for visitors.
* An **established socket** is an active phone call currently taking place between a resident and an outside caller.
* Running `ss -tulnp` is like checking the building's digital intercom switchboard: it instantly shows which intercom lines are active, which apartment (`PID`/program) answers each line, and who is currently on a call. Legacy `netstat` is like walking floor by floor reading handwritten paper logs—accurate for a small house, painfully slow for a 10,000-unit skyscraper.

---

### 5. Technical example
Suppose you deploy **Nginx** on an **Ubuntu Linux AWS EC2** instance, connect from your **Windows laptop via SSH**, and want to confirm that SSH (`22`) and Nginx (`80`) are listening—and check whether a database is exposed publicly or only locally.

```
[Windows Laptop] ──SSH (Port 22)──▶ [EC2 Instance (Ubuntu)]
                                      ├── sshd   -> 0.0.0.0:22   (Public/VPC)
                                      ├── nginx  -> 0.0.0.0:80   (Public/VPC)
                                      └── postgres -> 127.0.0.1:5432 (Localhost only)
```

#### A. Inspect listening TCP and UDP ports with process names (`ss -tulnp`)
* `sudo` is **recommended** with `-p` so you can see PIDs and process names owned by `root` or service users (without `sudo`, you still see the ports, but `users:(...)` is hidden for other users' processes).

```bash
sudo ss -tulnp
```

**Sample Output (illustrative):**
```text
Netid  State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
udp    UNCONN  0       0       127.0.0.53%lo:53     0.0.0.0:*          users:(("systemd-resolve",pid=612,fd=13))
tcp    LISTEN  0       128     0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=945,fd=3))
tcp    LISTEN  0       511     0.0.0.0:80           0.0.0.0:*          users:(("nginx",pid=1420,fd=6),("nginx",pid=1421,fd=6))
tcp    LISTEN  0       244     127.0.0.1:5432       0.0.0.0:*          users:(("postgres",pid=1588,fd=5))
tcp    LISTEN  0       128     [::]:22              [::]:*             users:(("sshd",pid=945,fd=4))
```

**What the flags and columns mean:**
* `-t` = TCP sockets, `-u` = UDP sockets, `-l` = listening sockets only, `-n` = numeric ports/IPs (don't resolve `80` to `http` or IPs to hostnames), `-p` = show owning process/PID.
* **`Recv-Q` / `Send-Q`:** On a `LISTEN` socket, `Send-Q` is the maximum backlog queue size (e.g., `511` for Nginx), and `Recv-Q` is the number of connections currently waiting to be accepted.
* **`Local Address:Port`:**
  * `0.0.0.0:80` / `[::]:80`: Bound to all IPv4/IPv6 interfaces (reachable from outside if AWS Security Group allows it).
  * `127.0.0.1:5432`: Bound only to loopback (safe from external access).
* **`Process`:** `users:(("nginx",pid=1420,fd=6))` identifies the exact binary and PID using the port.

#### B. View socket summary statistics (`ss -s`)
* No `sudo` is needed for `ss -s`.

```bash
ss -s
```

**Sample Output (illustrative):**
```text
Total: 184
TCP:   28 (estab 12, closed 4, orphaned 0, timewait 3)

Transport Total     IP        IPv6
RAW       1         0         1
UDP       8         6         2
TCP       24        20        4
INET      33        26        7
FRAG      0         0         0
```

**What to look for:**
* `estab 12`: 12 active TCP connections (for example, your SSH session and active web requests).
* `timewait 3`: Sockets waiting briefly after closing; a huge spike (e.g., thousands) often points to missing connection pooling or short-lived outbound requests exhausting ephemeral ports.

#### C. Filter active connections or specific ports
* No `sudo` needed unless adding `-p`.

```bash
# Show all established TCP connections on port 443
ss -tn state established '( dport = :443 or sport = :443 )'
```

**Sample Output (illustrative):**
```text
Recv-Q Send-Q Local Address:Port   Peer Address:Port
0      0      10.0.1.25:443        203.0.113.45:52410
0      0      10.0.1.25:51892      52.94.236.248:443
```

---

### 6. Important points

#### Why `ss` replaced legacy `netstat`
| Feature | `ss` (Modern — `iproute2`) | `netstat` (Legacy — `net-tools`) |
| :--- | :--- | :--- |
| **Data source** | Direct kernel Netlink API (`tcp_diag`) | Parses `/proc/net/*` text files |
| **Performance at scale** | Fast even with 50,000+ sockets | Slow; can spike CPU on busy hosts |
| **Default installation** | Pre-installed on modern Ubuntu/RHEL/Debian | Often not installed by default |
| **Filtering & details** | Built-in TCP state filters, timers (`-o`), socket memory (`-m`), TCP internals (`-i`) | Basic output; usually requires piping to `grep` |
| **Maintenance status** | Actively maintained | Deprecated (`net-tools` unmaintained for years) |

#### Common `ss` flags cheat sheet
* **`-t` / `-u`:** TCP / UDP sockets.
* **`-l`:** Listening sockets only (omit `-l` to see active/established sockets).
* **`-a`:** All sockets (listening + non-listening).
* **`-n`:** Numeric output (faster, avoids slow DNS lookups).
* **`-p`:** Show process name and PID (use `sudo` for full visibility).
* **`-s`:** Summary statistics across protocols and TCP states.
* **`-4` / `-6`:** Filter IPv4 or IPv6 sockets only.
* **`-o` / `-i`:** Show TCP keepalive/retransmission timers (`-o`) or internal TCP metrics like congestion window/RTT (`-i`).

---

### 7. DevOps relevance
* **Linux & Nginx/App debugging:** When a service returns `Connection refused` or fails to bind a port, `sudo ss -tulnp | grep :8080` immediately confirms whether the app crashed, bound only to `127.0.0.1` instead of `0.0.0.0`, or collided with another process.
* **AWS EC2 & Security Groups:** Before blaming AWS Security Groups or NACLs, engineers run `ss -tulnp` on the EC2 instance to verify the OS process is actually listening on the target port and interface (`0.0.0.0` vs `127.0.0.1`).
* **Docker & Containers:** Published container ports (`-p 8080:80`) appear on the host via `docker-proxy` in `ss -tulnp`. To inspect sockets *inside* a minimal container that lacks `ss`, use `nsenter` from the host (`sudo nsenter -t <container_pid> -n ss -tulnp`).
* **Kubernetes & High-Traffic Services:** `ss -s` and `ss -tan` help spot `TIME-WAIT` exhaustion, high `Recv-Q` values (indicating app worker threads cannot keep up with incoming connections), or `SYN-RECV` floods.
* **CI/CD Pipelines (e.g., GitHub Actions):** Self-hosted runners or test workflows spin up temporary services (`docker compose up`) and check `ss -tuln` to verify readiness or diagnose port collisions between parallel jobs.

---

### 8. Quick revision
* **`ss` is the modern replacement for `netstat`** because it reads kernel socket data directly via Netlink instead of parsing `/proc/net/*`, making it dramatically faster on busy servers.
* **`sudo ss -tulnp`** is the go-to command to inspect all listening TCP/UDP ports with numeric addresses and their owning PIDs/processes.
* **`ss -s`** gives an instant overview of total sockets and TCP states (`estab`, `timewait`, `closed`) without needing `sudo`.
* Always check **`Local Address:Port`**: `127.0.0.1:PORT` is reachable only locally, whereas `0.0.0.0:PORT` or `[::]:PORT` listens on all interfaces.
* Use **`-n`** in troubleshooting and scripts to prevent slow reverse-DNS lookups and see exact port numbers.
