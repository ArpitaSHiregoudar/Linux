# Networking Fundamentals
> Understand how Linux servers communicate over IP networks, resolve domain names, inspect open ports, and secure traffic inside an AWS VPC.

---

## 1. Introduction
- **Linux networking** controls how a server sends and receives data across local networks and the internet using IP addresses, ports, and DNS.
- Every network service (SSH on port `22`, Nginx on port `80`) listens on an IP address + port socket.
- Inside AWS, your EC2 instance sits inside a **VPC (Virtual Private Cloud)** with a private IP, optional public IP, and virtual firewall rules.
- **Analogy:** Think of an **IP address** as an office building's street address, **ports** as specific room numbers inside it, **DNS** as the phonebook, and **Security Groups / iptables** as the security desk checking who can enter which room.

---

## 2. Why Is It Needed?
- **Service reachability:** Diagnose why an app, API, or SSH session cannot connect between EC2 instances or from the internet.
- **Port & process verification:** Confirm which process is actually listening on a port (`80`, `443`, `5432`, `8080`) before blaming the cloud firewall.
- **DNS & routing checks:** Verify domain name resolution (`/etc/hosts`, `/etc/resolv.conf`, `dig`) when microservices or package managers fail to reach endpoints.
- **Defense in depth:** Combine AWS **Security Groups** (VPC-level stateful firewall) with OS-level **iptables/nftables** when securing production workloads.

---

## 3. How It Works
1. **DNS Resolution:** When you run `curl https://example.com`, Linux first checks `/etc/hosts` for local overrides, then queries the DNS server listed in `/etc/resolv.conf` (in AWS VPC, usually the VPC DNS resolver at `<VPC-CIDR-base>+2` or `169.254.169.253`).
2. **Routing & Interface Selection:** The kernel checks the routing table (`ip route`) and picks the primary network interface (commonly `ens5` or `eth0` on EC2) with its assigned private IP.
3. **VPC & Security Group Check:** Outbound/inbound packets pass through the EC2 **Security Group** (stateful—return traffic is automatically allowed) and **Network ACL** (stateless subnet firewall).
4. **OS Firewall & Socket Delivery:** Inside the EC2 instance, packets pass through Linux **Netfilter (`iptables` / `nftables`)** and reach the listening socket shown by `ss`.

```text
Internet / Client
       │
       ▼
[ AWS Security Group ]   <-- Stateful VPC firewall (instance level)
       │
       ▼
[ EC2 NIC: ens5/eth0 ]   <-- Private IP (e.g., 172.31.x.x)
       │
       ▼
[ Linux iptables/nft ]   <-- OS-level packet filter
       │
       ▼
[ Listening Socket   ]   <-- e.g., 0.0.0.0:80 (nginx / sshd)
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `ip addr` | Show network interfaces and IP addresses | No |
| `ip route` | Show the kernel routing table and default gateway | No |
| `ss -tulnp` | List listening TCP/UDP ports and owning processes | Yes (for `-p` process names of other users) |
| `ping -c 4 <host>` | Test basic ICMP reachability and latency | No |
| `curl -I <url>` | Send HTTP/HTTPS requests and inspect response headers | No |
| `dig <domain>` | Query DNS records and show resolution path | No |
| `cat /etc/hosts` | View static local hostname-to-IP mappings | No (Yes to edit) |
| `cat /etc/resolv.conf` | View configured DNS nameservers and search domains | No (Yes to edit) |
| `sudo iptables -L -n -v` | View OS-level firewall rules and packet counters | Yes |

### 1) Inspect Interfaces and Routes (`ip`)
```bash
# Show IPv4 addresses on all interfaces (brief format)
ip -br -4 addr

# Show routing table (default gateway and interface)
ip route
```
Expected output:
```text
lo               UNKNOWN        127.0.0.1/8
ens5             UP             172.31.24.15/20

default via 172.31.16.1 dev ens5 proto dhcp src 172.31.24.15 metric 100
172.31.16.0/20 dev ens5 proto kernel scope link src 172.31.24.15 metric 100
```
- `-br`: Brief, one-line-per-interface output.
- `-4`: Show IPv4 only.
- **OS note:** Modern Nitro-based EC2 instances typically name the primary interface `ens5` (or `enX0`) on both **Amazon Linux 2023** and **Ubuntu**, while older instances use `eth0`.

### 2) Check Listening Ports (`ss`)
```bash
# Show all listening TCP and UDP sockets with numeric ports and process info
sudo ss -tulnp
```
Expected output:
```text
Netid  State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
udp    UNCONN  0       0       127.0.0.53%lo:53     0.0.0.0:*          users:(("systemd-resolve",pid=412,fd=14))
tcp    LISTEN  0       128     0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=985,fd=3))
tcp    LISTEN  0       511     0.0.0.0:80           0.0.0.0:*          users:(("nginx",pid=1420,fd=6))
```
- `-t` / `-u`: TCP / UDP sockets.
- `-l`: Listening sockets only.
- `-n`: Numeric ports (don't resolve `22` to `ssh`).
- `-p`: Show process name and PID (`sudo` required to see root-owned processes).
- `0.0.0.0:80` means reachable on all interfaces; `127.0.0.1:8080` means **localhost only** (not reachable from outside EC2).

### 3) Test Connectivity & HTTP Endpoints (`ping`, `curl`)
```bash
# Send 4 ICMP echo packets to test reachability
ping -c 4 1.1.1.1

# Fetch only HTTP response headers from a URL
curl -I https://aws.amazon.com
```
Expected output:
```text
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=56 time=1.42 ms
...
--- 1.1.1.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms

HTTP/2 200
content-type: text/html;charset=UTF-8
server: Server
```
- Always pass `-c <count>` to `ping` on Linux, otherwise it runs forever (`Ctrl+C` to stop).
- Useful `curl` flags: `-v` (verbose TLS/header debug), `-s` (silent), `-L` (follow redirects), `--connect-timeout 5`.

### 4) Inspect DNS & Local Name Files (`dig`, `/etc/hosts`, `/etc/resolv.conf`)
```bash
# Query A record with short output
dig +short aws.amazon.com

# Check local static host overrides and active DNS servers
cat /etc/hosts
cat /etc/resolv.conf
```
Expected output:
```text
108.156.x.x
108.156.x.x

127.0.0.1   localhost localhost.localdomain
::1         localhost6 localhost6.localdomain6

nameserver 127.0.0.53
options edns0 trust-ad
search ec2.internal
```
- **Amazon Linux 2023 vs Ubuntu differences:**
  - `dig` is often not pre-installed:
    - Amazon Linux 2023: `sudo dnf install -y bind-utils`
    - Ubuntu: `sudo apt update && sudo apt install -y dnsutils`
  - `/etc/resolv.conf` on **Ubuntu** (and systemd-resolved setups) points to `127.0.0.53` (local stub resolver); check upstream VPC DNS with `resolvectl status`. On **Amazon Linux 2023**, it typically shows the VPC resolver (`172.31.0.2` or `169.254.169.253`) directly unless `systemd-resolved` is enabled.

### 5) Security Groups vs `iptables`

| Feature | AWS Security Group | Linux `iptables` / `nftables` |
|---------|-------------------|-------------------------------|
| **Where it runs** | Outside the OS, at the EC2 ENI (VPC layer) | Inside the Linux kernel (Netfilter) |
| **Statefulness** | Stateful (return traffic auto-allowed) | Stateless by default (needs `ESTABLISHED,RELATED` rule) |
| **Default behavior** | Denies all inbound, allows all outbound | Accepts all unless configured otherwise |
| **Best used for** | Primary cloud firewall (ports `22`, `80`, `443`, VPC rules) | Extra host hardening, rate-limiting, Docker/Kubernetes NAT |

```bash
# View current iptables filter rules (read-only)
sudo iptables -L -n -v
```
Expected output:
```text
Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination

Chain FORWARD (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination

Chain OUTPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination
```
> ⚠️ **Warning:** Never add a blocking `DROP` rule on port `22` or change `INPUT` policy to `DROP` without allowing `SSH` and `ESTABLISHED,RELATED` first—you will lock yourself out of EC2.

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Discover Your EC2 VPC Private IP, Gateway, and Public IP
1. Inspect your EC2 instance's network interface and default VPC router:
   ```bash
   ip -br -4 addr
   ip route
   ```
   Expected output:
   ```text
   lo               UNKNOWN        127.0.0.1/8
   ens5             UP             172.31.24.15/20
   default via 172.31.16.1 dev ens5 proto dhcp src 172.31.24.15 metric 100
   ```
2. Query the EC2 Instance Metadata Service (IMDSv2) to see how AWS maps your private IP inside the VPC:
   ```bash
   TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
   curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/local-ipv4; echo
   curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/public-ipv4; echo
   ```
   Expected output:
   ```text
   172.31.24.15
   <your-ec2-public-ip>
   ```
- **What this teaches:** EC2 instances do **not** hold their public IP directly on `ens5`/`eth0`. The VPC Internet Gateway performs 1:1 NAT between your private IP and public IP.

### Exercise 2: Install `dig` and Trace DNS Resolution
1. Install the DNS tools package for your OS:
   ```bash
   # Amazon Linux 2023
   sudo dnf install -y bind-utils

   # Ubuntu
   sudo apt update && sudo apt install -y dnsutils
   ```
2. Query a domain and inspect your resolver configuration:
   ```bash
   cat /etc/resolv.conf
   dig amazon.com +noall +answer
   ```
   Expected output:
   ```text
   nameserver 172.31.0.2
   search ec2.internal

   amazon.com.             60      IN      A       54.239.28.85
   ```
- **What this teaches:** Shows which DNS server your EC2 uses (VPC DNS or `127.0.0.53` stub on Ubuntu) and confirms outbound UDP/TCP port `53` works.

### Exercise 3: Test Local Host Override with `/etc/hosts`
1. Add a temporary local mapping for `myapp.local` pointing to `127.0.0.1`:
   ```bash
   echo "127.0.0.1 myapp.local" | sudo tee -a /etc/hosts
   ```
2. Verify that `ping` resolves `myapp.local` locally without hitting DNS:
   ```bash
   ping -c 2 myapp.local
   ```
   Expected output:
   ```text
   PING myapp.local (127.0.0.1) 56(84) bytes of data.
   64 bytes from localhost (127.0.0.1): icmp_seq=1 ttl=64 time=0.032 ms
   ```
3. Clean up the temporary entry from `/etc/hosts`:
   ```bash
   sudo sed -i '/myapp.local/d' /etc/hosts
   ```
- **What this teaches:** `/etc/hosts` takes priority over DNS—useful for testing local virtual hosts or staging domains before changing real DNS records.

### Exercise 4: Start a Temporary Web Service & Inspect Sockets (`ss` + `curl`)
1. Start Python's built-in HTTP server in the background on port `8080`:
   ```bash
   python3 -m http.server 8080 >/dev/null 2>&1 &
   ```
2. Confirm the listening socket using `ss` and test it locally with `curl`:
   ```bash
   sudo ss -tulnp | grep 8080
   curl -I http://127.0.0.1:8080
   ```
   Expected output:
   ```text
   tcp   LISTEN 0      5            0.0.0.0:8080      0.0.0.0:*    users:(("python3",pid=2310,fd=3))

   HTTP/1.0 200 OK
   Server: SimpleHTTP/0.6 Python/3.x
   ```
3. Notice that `http://<your-ec2-public-ip>:8080` from your Windows browser will **time out** unless port `8080` is opened in the EC2 **Security Group** inbound rules.
4. **Cleanup:** Stop the temporary server so the port is closed:
   ```bash
   pkill -f "http.server 8080"
   ```
- **What this teaches:** An app listening on `0.0.0.0:8080` inside Linux still requires an inbound AWS **Security Group** rule to be reachable from outside the VPC.

> 💰 **AWS Cost Cleanup:** Stop or terminate your EC2 instance from the AWS Console when finished practicing if you are outside the Free Tier.

---

## 6. Real-World DevOps Usage
- **Debugging 502/504 errors in Nginx:** Use `sudo ss -tulnp` to confirm the backend app (Node.js/Gunicorn) is listening on the expected port (`127.0.0.1:3000`) and `curl -I http://127.0.0.1:3000` to bypass Nginx and test the app directly.
- **Docker & Kubernetes networking:** Docker automatically creates virtual bridge interfaces (`docker0`) and `iptables` NAT rules; `ip addr` and `sudo iptables -t nat -L -n` help trace why a container port isn't forwarding.
- **CI/CD & Ansible connectivity:** Before running an Ansible playbook or Jenkins deployment, verify SSH port `22` and target host DNS with `dig` and `nc -zv <host> 22` (or `curl`).
- **Private VPC architecture:** Application and database EC2 instances only get private IPs (`10.x.x.x` / `172.31.x.x`) and communicate through Security Group-to-Security Group references rather than public IPs.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `curl: (7) Failed to connect to ... Connection refused` | No service is listening on that IP/port, or it only listens on `127.0.0.1` | Check `sudo ss -tulnp`; start the service or bind it to `0.0.0.0` |
| Connection hangs / times out from outside EC2 | AWS Security Group or NACL blocks inbound traffic on that port | Add an inbound rule in the EC2 Security Group for the required port/CIDR |
| `ping: unknown host` / `Could not resolve host` | Broken DNS in `/etc/resolv.conf`, VPC DNS disabled, or outbound port `53` blocked | Check `cat /etc/resolv.conf`, test `dig @1.1.1.1 example.com`, and verify VPC DNS settings |
| `ping` fails even though website works in `curl` | Target server or AWS Security Group blocks ICMP echo requests | Test the actual TCP service port with `curl -I` instead of relying on `ping` |
| `dig: command not found` | DNS utilities package is not installed by default | Run `sudo dnf install -y bind-utils` (AL2023) or `sudo apt install -y dnsutils` (Ubuntu) |

---

## 8. Interview Questions

**Beginner:**
1. Q: What is the difference between `127.0.0.1` and `0.0.0.0` when a service is listening?
   A: `127.0.0.1` (loopback) only accepts connections from inside the same server; `0.0.0.0` binds to all network interfaces so external clients can connect (if firewall rules allow).

2. Q: How do you check which process is using port `80` on a Linux server?
   A: Run `sudo ss -tulnp | grep :80` (replaces the older `netstat -tulnp`).

3. Q: What is the difference between `/etc/hosts` and `/etc/resolv.conf`?
   A: `/etc/hosts` stores static local hostname-to-IP mappings, whereas `/etc/resolv.conf` specifies the DNS nameservers Linux queries for unknown domains.

**Intermediate:**
4. Q: You deployed a web app on EC2 port `8080`. `curl localhost:8080` works on the server, but your browser gets a connection timeout. How do you troubleshoot?
   A: First check `sudo ss -tulnp | grep 8080` to ensure it listens on `0.0.0.0:8080` (not `127.0.0.1:8080`). Next, check the EC2 **Security Group** inbound rules for TCP `8080`, then check Subnet **NACLs** and OS-level `sudo iptables -L -n` / `ufw status`.

5. Q: How do AWS Security Groups differ from Linux `iptables`?
   A: Security Groups operate at the AWS VPC/ENI layer outside the OS and are **stateful** (return traffic is allowed automatically). `iptables` runs inside the Linux kernel (`Netfilter`), is stateless unless configured with connection tracking rules, and is often managed by tools like Docker or `ufw`.

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| `ip addr` / `ip route` | Inspect NICs, private IPs, and default VPC gateway |
| `ss -tulnp` | Find listening TCP/UDP ports and owning PIDs |
| `ping` vs `curl` | `ping` tests ICMP reachability; `curl` tests HTTP/TCP endpoints |
| `dig` | Queries DNS records (`A`, `CNAME`, `MX`, `TXT`) |
| `/etc/hosts` | Local static IP-to-hostname overrides (checked before DNS) |
| `/etc/resolv.conf` | Defines DNS nameservers (`127.0.0.53` on Ubuntu, VPC DNS on AL2023) |
| Security Group vs `iptables` | Cloud-level stateful firewall vs OS-level kernel packet filter |

**Must-remember commands:**
```bash
ip -br -4 addr          # Show interfaces and IPv4 addresses
ip route                # Show default gateway and subnet routes
sudo ss -tulnp          # Show all listening ports and processes
curl -I https://url     # Check HTTP response headers
dig +short example.com  # Quick DNS A-record lookup
sudo iptables -L -n -v  # Inspect OS-level firewall rules
```

---
*Topic 09 of 20 | Linux Fundamentals for DevOps*
