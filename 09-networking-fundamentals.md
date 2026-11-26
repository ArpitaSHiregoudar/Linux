# Linux Networking Fundamentals: How Servers Talk Across the Internet and Cloud

Linux networking is the foundation that lets servers find each other, exchange data reliably, and expose applications securely across local networks and the cloud.

---

## What is it?

Imagine sending a physical letter to a friend who works in a large office building:

1. **IP Address** is the **street address** of the building (e.g., `192.168.1.10` or `54.210.15.8`). It tells the postal service which machine to deliver data to.
2. **Subnet** is the **neighborhood or zip code** (e.g., `192.168.1.0/24`). It defines which machines live in the same local area and can talk directly without going through an external router.
3. **DNS (Domain Name System)** is the **phonebook / contacts list**. Humans remember names like `api.example.com`, while computers route packets using IP addresses. DNS translates names into IPs.
4. **Port** is the **apartment or suite number** inside the building (e.g., `22`, `80`, `443`). One server can run many services at the same time; ports make sure web traffic reaches Nginx instead of PostgreSQL.
5. **Protocol (TCP / UDP)** is the **delivery rulebook**. **TCP** is like certified mail with a delivery signature (reliable, ordered), whereas **UDP** is like dropping a postcard in the mailbox (fast, no confirmation).

In short, **Linux networking** is how the Linux kernel, network interfaces, routing tables, and configuration files work together to send and receive packets between processes on the same server, across a data center, or across cloud environments like AWS.

---

## Why is it needed?

Without networking, a Linux server is an isolated box that nobody can SSH into, monitor, update, or reach over an API.

Linux administrators and DevOps engineers rely on networking fundamentals every day to:

- **Connect services securely:** Allow a frontend web server to talk to a backend API and database while blocking unauthorized public traffic.
- **Design cloud infrastructure:** Size VPCs and subnets in AWS using CIDR blocks, configure route tables, and attach Security Groups to the right ports.
- **Deploy and expose applications:** Bind services to the right network interfaces (`0.0.0.0` vs `127.0.0.1`), configure load balancers, and map domain names to server IPs.
- **Diagnose outages quickly:** When a user says "the site is down," 80% of triage comes down to checking DNS resolution, open ports, routing, and firewall rules.

---

## How does it work?

When you run `curl https://api.example.com/health` on a Linux server, a predictable chain of events happens before a single byte of your API response returns:

1. **Local Host Check (`/etc/hosts`):** Linux first checks `/etc/hosts` to see if `api.example.com` is manually mapped to an IP address.
2. **DNS Resolution (`/etc/resolv.conf`):** If not found locally, Linux asks the DNS resolver configured in `/etc/resolv.conf` (or `systemd-resolved`) to translate `api.example.com` into an IP (for example, `203.0.113.25`).
3. **Routing & Subnet Check:** Linux checks its routing table (`ip route`).
   - If the destination IP is in the **same subnet**, it resolves the MAC address using ARP and sends packets directly over the local network.
   - If it is in a **different subnet or on the internet**, Linux sends the packet to the **Default Gateway** (router).
4. **Transport Handshake (TCP / UDP) & Port Selection:** Your client picks a random high source port (ephemeral port) and targets destination port `443` (HTTPS) using **TCP**. TCP performs a **3-way handshake** (`SYN` -> `SYN-ACK` -> `ACK`) to establish a reliable connection.
5. **Socket Delivery:** The destination server's Linux kernel sees traffic arriving on port `443` and hands it to the listening process (such as Nginx or Envoy) bound to that port.

```mermaid
flowchart LR
    A["App: curl api.example.com"] --> B{"In /etc/hosts?"}
    B -- Yes --> D["Destination IP"]
    B -- No --> C["Query DNS via /etc/resolv.conf"]
    C --> D
    D --> E{"Same Subnet?"}
    E -- Yes --> F["Send Direct via Local Interface (eth0)"]
    E -- No --> G["Send to Default Gateway / Router"]
    F --> H["TCP 3-Way Handshake to Port 443"]
    G --> H
    H --> I["Listening Server Process (Nginx / App)"]
```

---

## Important Concepts

### 1. IP Addressing (IPv4) & Private vs Public IPs
An IPv4 address consists of 4 numbers (`0–255`) separated by dots (32 bits total).

- **Public IP:** Routable on the internet (assigned by your ISP or cloud provider like AWS Elastic IP).
- **Private IP (RFC 1918):** Used inside private networks, offices, and AWS VPCs; not directly routable on the public internet:
  - `10.0.0.0/8` (`10.0.0.0` – `10.255.255.255`) — heavily used in AWS VPCs
  - `172.16.0.0/12` (`172.16.0.0` – `172.31.255.255`) — common in Docker default bridge networks
  - `192.168.0.0/16` (`192.168.0.0` – `192.168.255.255`) — common in home/office LANs
- **Loopback (`127.0.0.1` / `localhost`):** Always points to the local machine itself. Traffic never leaves the server.
- **Wildcard Bind (`0.0.0.0`):** When a server listens on `0.0.0.0:8080`, it accepts connections on **all** network interfaces on that machine (loopback, private IP, public IP).

### 2. Subnets & CIDR Notation
CIDR (Classless Inter-Domain Routing) writes an IP network as `<network-ip>/<prefix-length>`, such as `10.0.1.0/24`. The `/24` means the first 24 bits are fixed as the **network** portion, leaving `32 - 24 = 8` bits for **hosts**.

| CIDR | Subnet Mask | Total IPs | Usable Host IPs (Standard Linux) | Usable IPs in AWS VPC | Common Use |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/32` | `255.255.255.255` | 1 | 1 | N/A (host route) | Single IP in firewall / Security Group rules |
| `/28` | `255.255.255.240` | 16 | 14 | 11 (AWS reserves 5) | Tiny isolated subnet |
| `/24` | `255.255.255.0` | 256 | 254 | 251 (AWS reserves 5) | Standard application or DB subnet |
| `/16` | `255.255.0.0` | 65,536 | 65,534 | 65,531 | Typical AWS VPC CIDR block |

> **Why AWS reserves 5 IPs:** In any AWS subnet (e.g., `10.0.1.0/24`), AWS reserves `.0` (network), `.1` (VPC router), `.2` (AWS DNS), `.3` (future use), and `.255` (broadcast).

### 3. TCP vs UDP Protocols
| Feature | TCP (Transmission Control Protocol) | UDP (User Datagram Protocol) |
| :--- | :--- | :--- |
| **Connection** | Connection-oriented (3-way handshake) | Connectionless (send and forget) |
| **Reliability** | Guaranteed delivery, retransmits lost packets | Best-effort, no retransmission |
| **Ordering** | Packets reassembled in exact order | Packets may arrive out of order |
| **Overhead** | Higher (headers, ACKs, flow control) | Very low (fast, lightweight) |
| **Use Cases** | HTTP/HTTPS, SSH, PostgreSQL, MySQL, SMTP | DNS queries, NTP, VPNs (WireGuard), streaming, metrics (StatsD) |

### 4. Common Ports You Must Know
Ports range from `0` to `65535`:
- `0–1023`: Well-known ports (require `root` / `CAP_NET_BIND_SERVICE` on Linux to bind)
- `1024–49151`: Registered application ports
- `49152–65535`: Ephemeral (temporary client-side) ports

| Port | Protocol | Service | DevOps Note |
| :--- | :--- | :--- | :--- |
| `22` | TCP | SSH | Remote server administration (restrict by IP!) |
| `53` | UDP / TCP | DNS | UDP for standard lookups; TCP for large responses / zone transfers |
| `80` | TCP | HTTP | Unencrypted web traffic (usually redirects to 443) |
| `443` | TCP | HTTPS | Encrypted TLS web traffic & REST/gRPC APIs |
| `3306` | TCP | MySQL / MariaDB | Keep inside private subnets only |
| `5432` | TCP | PostgreSQL | Keep inside private subnets only |
| `6379` | TCP | Redis | In-memory cache (never expose publicly) |
| `8080` | TCP | Alt HTTP / App server | Common backend port behind Nginx or ALB |

### 5. DNS & Key Linux Networking Files
- **`/etc/hosts`**: Plain-text static hostname-to-IP mapping checked *before* DNS. Useful for local testing or emergency overrides, but does not scale across fleets.
  ```text
  127.0.0.1   localhost
  10.0.2.15   db-primary.internal db-primary
  ```
- **`/etc/resolv.conf`**: Lists the DNS nameservers and search domains the system queries.
  ```text
  nameserver 10.0.0.2
  search ec2.internal
  ```
  *(Note: On modern Ubuntu/RHEL using `systemd-resolved` or `NetworkManager`, `/etc/resolv.conf` is often auto-managed or a symlink—never hard-edit it permanently without checking who manages it.)*
- **Network Configuration Files (Distro Differences):**
  - **Ubuntu / Debian:** Modern Ubuntu servers use **Netplan** YAML files in `/etc/netplan/*.yaml` (applied with `sudo netplan apply`), while older Debian systems may use `/etc/network/interfaces`.
  - **RHEL / Rocky Linux:** Modern RHEL 8/9 and Rocky Linux use **NetworkManager** via `nmcli` or keyfiles in `/etc/NetworkManager/system-connections/` (replacing legacy `/etc/sysconfig/network-scripts/ifcfg-*`).

---

## Practical Linux Commands

### 1. Inspecting IPs, Interfaces, and Routes: `ip`
Replaces the deprecated `ifconfig` and `route` commands.

- **Permissions:** Normal user can read (`ip addr`, `ip route`); `sudo` is required to modify interfaces or routes.
- **Availability:** Pre-installed via `iproute2` on both Ubuntu/Debian and RHEL/Rocky.

**Show IP addresses and interfaces:**
```bash
ip -br addr
```
*Options:* `-br` (brief one-line summary), `addr` (or `a`) shows IP addresses.

**Expected Output:**
```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens5             UP             10.0.1.24/24 fe80::401:aff:fe12:3456/64
```
*What it means:* `lo` is loopback. `ens5` is the primary cloud interface, `UP`, with private IP `10.0.1.24` in a `/24` subnet.

**Show the routing table:**
```bash
ip route
```
**Expected Output:**
```text
default via 10.0.1.1 dev ens5 proto dhcp src 10.0.1.24 metric 100
10.0.1.0/24 dev ens5 proto kernel scope link src 10.0.1.24 metric 100
```
*What it means:* Traffic for `10.0.1.0/24` stays local on `ens5`. All other traffic (`default`) goes to gateway `10.0.1.1`.

---

### 2. Checking Listening Ports & Active Connections: `ss` (and legacy `netstat`)
`ss` (Socket Statistics) is the modern, fast replacement for `netstat`.

- **Permissions:** Normal user can view sockets; `sudo` is required to see process names/PIDs (`-p`) owned by other users or root.
- **Distro note:** `ss` is pre-installed (`iproute2`). `netstat` is legacy and requires installing `net-tools` (`sudo apt install net-tools` on Ubuntu/Debian, `sudo dnf install net-tools` on RHEL/Rocky).

**List all listening TCP and UDP ports with process names:**
```bash
sudo ss -tulnp
```
*Options:* `-t` (TCP), `-u` (UDP), `-l` (listening sockets only), `-n` (numeric ports/IPs instead of slow name resolution), `-p` (show process name and PID).

**Expected Output:**
```text
Netid  State   Recv-Q  Send-Q   Local Address:Port    Peer Address:Port  Process
udp    UNCONN  0       0        127.0.0.53%lo:53      0.0.0.0:*          users:(("systemd-resolve",pid=612,fd=14))
tcp    LISTEN  0       128      0.0.0.0:22            0.0.0.0:*          users:(("sshd",pid=980,fd=3))
tcp    LISTEN  0       511      0.0.0.0:80            0.0.0.0:*          users:(("nginx",pid=1240,fd=6))
tcp    LISTEN  0       128      127.0.0.1:5432        0.0.0.0:*          users:(("postgres",pid=1410,fd=5))
```
*What it means:*
- `sshd` (`22`) and `nginx` (`80`) listen on `0.0.0.0` (reachable from outside).
- `postgres` (`5432`) listens only on `127.0.0.1` (reachable only locally, **not** from remote servers).

**Legacy equivalent (`netstat`):**
```bash
sudo netstat -tulnp
```

---

### 3. Testing Basic Connectivity: `ping`
Sends ICMP Echo Request packets to test if a host is reachable and measure latency (round-trip time).

- **Permissions:** Normal user.
- **Distro note:** Usually pre-installed (`iputils-ping` on Ubuntu/Debian, `iputils` on RHEL/Rocky).

**Send 4 ping packets to a host:**
```bash
ping -c 4 8.8.8.8
```
*Options:* `-c 4` stops after 4 packets (otherwise Linux `ping` runs forever).

**Expected Output:**
```text
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=115 time=11.4 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=115 time=11.2 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=115 time=11.5 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=115 time=11.3 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 11.201/11.350/11.512/0.115 ms
```
*What it means:* `0% packet loss` and ~11 ms latency confirm network reachability. *(Note: Many cloud firewalls and AWS Security Groups block ICMP by default, so a failed ping does not always mean a web server is down—always test the target TCP port too!)*

---

### 4. Tracing the Network Path: `traceroute`
Shows every router (hop) a packet crosses to reach a destination and where packets drop or slow down.

- **Permissions:** Normal user for default UDP/ICMP (some TCP modes like `-T` require `sudo`).
- **Distro note:** Often not installed by default. Install with `sudo apt install traceroute` (Ubuntu/Debian) or `sudo dnf install traceroute` (RHEL/Rocky).

```bash
traceroute -n api.github.com
```
*Options:* `-n` prints IP addresses directly without reverse DNS lookups (much faster).

**Expected Output:**
```text
traceroute to api.github.com (140.82.113.6), 30 hops max, 60 byte packets
 1  10.0.1.1  0.412 ms  0.389 ms  0.371 ms
 2  198.51.100.1  2.140 ms  2.095 ms  2.011 ms
 3  * * *
 4  140.82.113.6  14.210 ms  14.185 ms  14.190 ms
```
*What it means:* Hop 1 is the local gateway (`10.0.1.1`). `* * *` at hop 3 means that specific router ignores traceroute probes (normal if later hops still succeed). If every hop after a certain point shows `* * *`, traffic is blocked or dropped there.

---

### 5. Querying DNS: `dig` and `nslookup`
Used to verify whether domain names resolve to the expected IP addresses.

- **Permissions:** Normal user.
- **Distro note:**
  - Ubuntu/Debian: `sudo apt install dnsutils`
  - RHEL/Rocky: `sudo dnf install bind-utils`

**Detailed DNS lookup with `dig` (preferred in DevOps):**
```bash
dig +short api.example.com A
```
Or full output without `+short`:
```bash
dig api.example.com
```
**Expected Output (full `dig`):**
```text
;; ANSWER SECTION:
api.example.com.        300     IN      A       203.0.113.25

;; Query time: 8 msec
;; SERVER: 10.0.0.2#53(10.0.0.2)
```
*What it means:* `api.example.com` resolved to `203.0.113.25` (`A` record) with a TTL of `300` seconds, answered by DNS server `10.0.0.2` in 8 ms.

**Query a specific DNS server (e.g., Cloudflare `1.1.1.1`):**
```bash
dig @1.1.1.1 api.example.com
```

**Simple interactive/quick lookup with `nslookup`:**
```bash
nslookup api.example.com
```
**Expected Output:**
```text
Server:         10.0.0.2
Address:        10.0.0.2#53

Non-authoritative answer:
Name:   api.example.com
Address: 203.0.113.25
```

---

### 6. Testing HTTP Endpoints & Downloading Files: `curl` and `wget`
- **Permissions:** Normal user.
- **Distro note:** `curl` is almost always pre-installed; `wget` may need `sudo apt install wget` or `sudo dnf install wget` on minimal images.

**Inspect HTTP headers, status code, and TLS handshake with `curl`:**
```bash
curl -Iv https://api.example.com/health
```
*Options:* `-I` (HEAD request / headers only), `-v` (verbose: shows DNS IP, TCP connection, TLS certificate, request/response headers). Use `-L` to follow redirects and `-s` for silent mode in scripts.

**Expected Output (abbreviated):**
```text
*   Trying 203.0.113.25:443...
* Connected to api.example.com (203.0.113.25) port 443 (#0)
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384
> HEAD /health HTTP/2
< HTTP/2 200
< content-type: application/json
```
*What it means:* Confirms DNS (`203.0.113.25`), TCP port `443` reachability, valid TLS handshake, and HTTP `200` status in one command.

**Download a release binary or archive with `wget`:**
```bash
wget -O app.tar.gz https://releases.example.com/app-v1.2.tar.gz
```
*Options:* `-O` saves output to a specific filename; `-q` runs quietly; `-c` resumes an interrupted download.

---

### 7. Viewing Network Configuration (Ubuntu vs RHEL/Rocky)
- **Permissions:** Normal user to view; `sudo` to edit/apply.

**Ubuntu / Debian (Netplan):**
```bash
cat /etc/netplan/50-cloud-init.yaml
```
Apply changes safely with rollback protection:
```bash
sudo netplan try
```

**RHEL / Rocky Linux (NetworkManager `nmcli`):**
```bash
nmcli device status
nmcli connection show
```
**Expected Output (`nmcli device status`):**
```text
DEVICE  TYPE      STATE      CONNECTION
ens5    ethernet  connected  System ens5
lo      loopback  unmanaged  --
```

---

## Real-World DevOps Use Cases

### Scenario 1: AWS EC2 Web App Behind an Application Load Balancer (ALB)
In production on AWS, you place an Application Load Balancer in a **public subnet** (`10.0.1.0/24`) and your EC2 app servers in a **private subnet** (`10.0.2.0/24`).
- The EC2 server runs a Node.js or Python app listening on `0.0.0.0:8080`.
- Its **Security Group** allows inbound TCP `8080` *only* from the ALB's Security Group—not from `0.0.0.0/0`.
- **Route 53** maps `app.company.com` (DNS `CNAME`/`ALIAS`) to the ALB.
- When an ALB health check fails, you SSH via AWS Systems Manager Session Manager or a bastion host into the EC2 instance and run:
  1. `sudo ss -tulnp | grep 8080` to verify the app is listening on `0.0.0.0:8080` (not stuck on `127.0.0.1:8080`).
  2. `curl -i http://localhost:8080/health` to confirm the app returns `200 OK` locally.

### Scenario 2: Private RDS Database Connectivity from Kubernetes / EC2
A backend container running on EC2 (`10.0.2.15`) fails to connect to an AWS RDS PostgreSQL instance (`prod-db.xxxx.us-east-1.rds.amazonaws.com` on port `5432`).
1. Run `dig +short prod-db.xxxx.us-east-1.rds.amazonaws.com` to confirm it resolves to a **private IP** (e.g., `10.0.3.42`) inside the database subnet (`10.0.3.0/24`), not a public IP.
2. Check routing on the EC2 host with `ip route get 10.0.3.42` to confirm it routes through the VPC interface (`ens5`).
3. Test TCP port `5432` reachability (since RDS blocks `ping` ICMP) using `nc -zv 10.0.3.42 5432` or `timeout 3 bash -c '</dev/tcp/10.0.3.42/5432'`. If it times out, the RDS Security Group or Subnet Network ACL is missing the inbound rule for port `5432`.

---

## Troubleshooting

| Symptom / Error | Likely Cause | How to Investigate | How to Fix Safely |
| :--- | :--- | :--- | :--- |
| **`Connection refused`** | No process is listening on that IP:port, or it is bound only to `127.0.0.1`. | Run `sudo ss -tulnp \| grep <port>` on the target server. | Start/restart the service (`systemctl status <svc>`) or bind it to `0.0.0.0` (or the private IP) if remote access is intended. |
| **`Connection timed out`** | Firewall (`ufw`/`firewalld`), AWS Security Group, NACL, or missing route drops packets silently. | Check `ip route`, local firewall (`sudo ufw status` or `sudo firewall-cmd --list-all`), and AWS Security Group / NACL rules. | Open the specific port **only** for the required source IP/CIDR or Security Group. |
| **`Could not resolve host`** | DNS server unreachable, bad `/etc/resolv.conf`, or typo in domain name. | Run `cat /etc/resolv.conf`, `dig <domain>`, and `dig @1.1.1.1 <domain>`. | Fix DNS server settings in Netplan/`nmcli`, or verify VPC DNS resolution (`enableDnsSupport`) is enabled in AWS. |
| **`Address already in use`** | Another process is already bound to that port. | Run `sudo ss -tulnp \| grep :<port>` to find the PID. | Stop the conflicting service or reconfigure your new service to use a different port. |
| **DNS works in `dig` but app hits old IP** | Override in `/etc/hosts` or application-level DNS caching (e.g., JVM/Node/nscd). | Check `cat /etc/hosts` and `getent hosts <domain>`. | Remove stale entries from `/etc/hosts` and restart/flush the service cache. |

---

## Best Practices

1. **Follow Least Privilege for Ports and CIDRs:** Never open SSH (`22`), databases (`5432`, `3306`, `6379`), or admin panels to `0.0.0.0/0` in firewalls or AWS Security Groups. Restrict SSH to corporate VPN IPs or use **AWS Systems Manager Session Manager** with zero open SSH ports.
2. **Bind Internal Services to `127.0.0.1` or Private IPs:** Databases, Redis, and internal metrics exporters should not listen on public interfaces.
3. **Never Disable TLS Verification in Production:** Avoid `curl -k` (`--insecure`) in production scripts and pipelines—fix the root CA or certificate chain instead.
4. **Use `netplan try` Before Permanent Changes:** When modifying network config on remote Ubuntu servers, `sudo netplan try` automatically reverts after 120 seconds if you lose SSH access.
5. **Avoid Hardcoding IPs in Applications:** Always use DNS names (internal Route 53 private hosted zones or Kubernetes service DNS) because cloud IPs change when instances or containers replace.
6. **Common Beginner Mistakes to Avoid:**
   - Assuming `ping` failure means the server is down (cloud environments often drop ICMP while TCP `443` works fine).
   - Forgetting that `ufw` (Ubuntu) or `firewalld` (RHEL/Rocky) blocks ports *inside* the OS even when the AWS Security Group allows them.
   - Editing `/etc/resolv.conf` directly and wondering why a reboot overwrote it.

---

## Interview Preparation

**Q1. What is the difference between `127.0.0.1` and `0.0.0.0` when starting a web server?**
- **Answer:** `127.0.0.1` (loopback) binds the service only to the local machine—external clients and load balancers cannot reach it. `0.0.0.0` tells the OS to listen on **all** available network interfaces on that server, allowing external traffic (if permitted by firewalls/Security Groups).

**Q2. Why does TCP use a 3-way handshake, and when would you prefer UDP?**
- **Answer:** TCP uses `SYN`, `SYN-ACK`, `ACK` to synchronize sequence numbers and confirm both sides can send and receive before transferring data, ensuring reliability and order. You prefer **UDP** when low latency matters more than guaranteed delivery of every packet—such as DNS lookups (`53`), NTP time sync (`123`), voice/video streaming, or high-frequency metrics.

**Q3. How many usable IP addresses exist in a `10.0.1.0/26` subnet in standard Linux vs. an AWS VPC?**
- **Answer:** A `/26` leaves `32 - 26 = 6` host bits, so $2^6 = 64$ total IPs. Standard networking reserves 2 IPs (network and broadcast), leaving **62** usable IPs. AWS VPCs reserve 5 IPs (`.0`, `.1`, `.2`, `.3`, and `.255` equivalent), leaving **59** usable IPs.

**Q4. (Scenario) A developer says the app on EC2 works when they run `curl localhost:8080`, but external users get `Connection timed out` via the public IP. Walk through your debugging steps.**
- **Answer:**
  1. Run `sudo ss -tulnp | grep 8080` on the EC2 instance. If it shows `127.0.0.1:8080`, the app is bound only to localhost and must be changed to `0.0.0.0:8080` (or placed behind Nginx).
  2. If it is already listening on `0.0.0.0:8080`, check the OS firewall (`sudo ufw status` on Ubuntu or `sudo firewall-cmd --list-all` on RHEL/Rocky).
  3. Check the AWS layer: verify the EC2 **Security Group** allows inbound TCP `8080`, the subnet **Route Table** has a route to an Internet Gateway (`0.0.0.0/0 -> igw-...`), and the **Network ACL** allows both inbound `8080` and outbound ephemeral ports (`1024–65535`).

**Q5. (Scenario) You updated a DNS A record in Route 53 to point to a new load balancer IP, but one Linux server still sends traffic to the old IP. How do you find out why?**
- **Answer:**
  1. Check `/etc/hosts` (`cat /etc/hosts`) for a forgotten manual override.
  2. Run `dig +short <domain>` and check the DNS server in `/etc/resolv.conf`—the old record's TTL may still be cached by `systemd-resolved` or the local resolver.
  3. Check `getent hosts <domain>` to see what the OS actually resolves, and restart or clear the local DNS/application cache if needed.

---

## Quick Revision

### Key Takeaways
- **IP** = server address; **Subnet (`/24`)** = local neighborhood; **Port** = service door; **DNS** = name-to-IP phonebook.
- **TCP** is reliable/ordered (HTTP, SSH, DBs); **UDP** is fast/connectionless (DNS, NTP).
- `/etc/hosts` is checked before DNS (`/etc/resolv.conf`).
- Always test both **DNS** (`dig`), **local socket** (`ss`), and **HTTP/TCP path** (`curl`, `nc`) separately when debugging.

### Commands Cheat Sheet

| Task | Command | Sudo Needed? | Notes |
| :--- | :--- | :--- | :--- |
| Show IPs & interfaces | `ip -br addr` | No | Replaces `ifconfig` |
| Show routing table | `ip route` | No | Shows default gateway & subnets |
| List listening ports & PIDs | `sudo ss -tulnp` | Yes (for `-p`) | Replaces `netstat -tulnp` |
| Check reachability (ICMP) | `ping -c 4 <host>` | No | Cloud firewalls often block ICMP |
| Trace network hops | `traceroute -n <host>` | No (default) | Install `traceroute` if missing |
| Query DNS record | `dig +short <domain>` | No | Install `dnsutils` (Ubuntu) / `bind-utils` (RHEL) |
| Quick DNS lookup | `nslookup <domain>` | No | Simple alternative to `dig` |
| Test HTTP/HTTPS & headers | `curl -Iv <url>` | No | Great for testing TLS & status codes |
| Download file | `wget <url>` | No | Use `-O` to set output filename |
| Check network config (RHEL) | `nmcli device status` | No | Modify with `sudo nmcli` |
| Apply network config (Ubuntu) | `sudo netplan try` | Yes | Edits in `/etc/netplan/*.yaml` |

### What to Remember for Actual DevOps Work
- **Isolate the layer:** DNS (`dig`) -> Routing (`ip route`) -> Firewall/SG -> Listening Socket (`ss -tulnp`) -> Application (`curl -Iv`).
- Never leave `0.0.0.0/0` open on management or database ports.
- Know the difference between **OS firewall** (`ufw`/`firewalld`) and **Cloud firewall** (AWS Security Groups / NACLs)—a packet must pass *both*.
