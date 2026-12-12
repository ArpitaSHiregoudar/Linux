# Systematic Network Troubleshooting in Linux

### 1. What is it?
Systematic network troubleshooting is a step-by-step method for finding where a network connection is failing by testing one layer at a time from the bottom up: **interface → IP → gateway/route → DNS → port/firewall → application**.  
Instead of guessing, you verify each building block in order—from the **network interface** (the virtual or physical network adapter) and **gateway** (the router forwarding traffic outside the local subnet) up to **DNS** (name-to-IP resolution) and the running service.

### 2. Why is it needed?
* **Eliminates guesswork:** Prevents randomly restarting services or editing config files without knowing the root cause.
* **Isolates the exact failure layer:** Quickly separates local OS issues (down interface, firewall block) from external issues (cloud routing, DNS outage, crashed app).
* **Saves time during outages:** Following a fixed checklist reduces Mean Time to Resolution (MTTR) in production incidents.
* **Works everywhere:** The same bottom-up logic applies to physical servers, AWS EC2 instances, Docker containers, and Kubernetes pods.

### 3. How does it work?
Follow this 6-step bottom-up checklist from the network hardware/driver up to the application:

1. **Interface (Link Layer):** Verify the network interface exists, is administratively `UP`, and has a physical/virtual carrier (`LOWER_UP`).
2. **IP Address (Network Identity):** Confirm the interface has a valid IP address and subnet mask (not missing or stuck on a link-local fallback like `169.254.x.x`).
3. **Gateway & Route (Reachability):** Check the routing table for a default route (`default via ...`) and test reachability to the default gateway and an external IP (bypassing DNS).
4. **DNS (Name Resolution):** Test whether hostnames (e.g., `api.github.com`) resolve to valid IP addresses using the configured DNS resolver.
5. **Port & Firewall (Transport & Filtering):** Verify the destination TCP/UDP port is listening, reachable, and not blocked by local OS firewalls (`ufw`, `nftables`/`iptables`) or cloud controls (AWS Security Groups / NACLs).
6. **Application (Service Layer):** Confirm the application process is running, bound to the right IP (`0.0.0.0` vs `127.0.0.1`), healthy in logs, and returning expected protocol responses (e.g., HTTP/TLS).

### 4. Real-world example
Think of troubleshooting why your smart TV cannot stream a movie:
1. **Interface:** Is the TV's Wi-Fi/Ethernet adapter turned on?
2. **IP:** Did the TV receive a local address from your home router?
3. **Gateway/Route:** Can the TV reach the router and the internet beyond it?
4. **DNS:** Can it look up the address for `netflix.com`?
5. **Port/Firewall:** Is parental control or the router blocking video streaming traffic?
6. **Application:** Is the streaming app itself logged in and not crashing?

Checking the streaming app first is pointless if the Wi-Fi adapter is turned off.

### 5. Technical example
**Scenario:** On an **Ubuntu Linux EC2 instance** inside an AWS VPC, `curl https://api.github.com` fails, and you also want to verify that local **Nginx** is reachable on port `80` from a **Windows laptop**.

```
Bottom-Up Troubleshooting Path (Ubuntu EC2)

[6. Application]     Nginx / curl HTTP + TLS response
       ▲
[5. Port/Firewall]   TCP :80 / :443, ss, ufw, AWS Security Group & NACL
       ▲
[4. DNS]             api.github.com -> IP (resolvectl / dig)
       ▲
[3. Gateway/Route]   ip route -> 10.0.1.1 (AWS VPC Router / IGW / NAT)
       ▲
[2. IP Address]      10.0.1.15/24 assigned to ens5
       ▲
[1. Interface]       ens5 state UP, LOWER_UP
```

#### Step 1 & 2: Check Interface and IP Address
Command (no `sudo` required):
```bash
ip -br addr show
```
**Sample Output (Illustrative):**
```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens5             UP             10.0.1.15/24 fe80::401:2ff:fe12:3456/64
```
* **What to look for:** `ens5` is `UP` (link is active) and holds a valid VPC private IP `10.0.1.15/24` (not `DOWN` or missing an IP).

#### Step 3: Check Default Gateway and Routing
Commands (no `sudo` required):
```bash
ip route show
ping -c 3 10.0.1.1
ping -c 3 1.1.1.1
```
**Sample Output (Illustrative):**
```text
default via 10.0.1.1 dev ens5 proto dhcp src 10.0.1.15 metric 100
10.0.1.0/24 dev ens5 proto kernel scope link src 10.0.1.15 metric 100
```
* **What to look for:** A `default via 10.0.1.1 dev ens5` route exists. If `ping 10.0.1.1` works but `ping 1.1.1.1` fails, the issue is likely outside the OS (e.g., missing AWS Internet Gateway, NAT Gateway, or VPC Route Table rule). *(Note: some environments block ICMP `ping`, so also verify with TCP in Step 5.)*

#### Step 4: Check DNS Resolution
Command (no `sudo` required):
```bash
resolvectl query api.github.com
```
*(Alternative if `dnsutils` is installed: `dig +short api.github.com`)*

**Sample Output (Illustrative):**
```text
api.github.com: 140.82.114.6                 -- link: ens5

-- Information acquired via protocol DNS in 12.4ms.
-- Data is authenticated: no; Data was secured: no
```
* **What to look for:** Hostname resolves cleanly to an IP (`140.82.114.6`). If this times out while `ping 1.1.1.1` works, check `/etc/resolv.conf` or `systemd-resolved` (`resolvectl status`).

#### Step 5: Check Listening Ports and Firewall
Commands (`sudo` needed to view process names owned by other users in `ss` and to read `ufw` rules):
```bash
sudo ss -tulpn
sudo ufw status verbose
```
**Sample Output (Illustrative):**
```text
Netid  State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
tcp    LISTEN  0       511     0.0.0.0:80           0.0.0.0:*          users:(("nginx",pid=1142,fd=6))
tcp    LISTEN  0       128     0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=912,fd=3))
```
```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
```
* **What to look for:**
  * `0.0.0.0:80` means Nginx accepts connections on all interfaces. If it showed `127.0.0.1:80`, external traffic from your Windows laptop would be refused.
  * Both OS firewall (`ufw`) and AWS Security Group must allow inbound TCP `80` (and outbound TCP `443` for external APIs).

Test outbound TCP port `443` from EC2 (no `sudo` required):
```bash
nc -vz -w 3 api.github.com 443
```
**Sample Output (Illustrative):**
```text
Connection to api.github.com (140.82.114.6) 443 port [tcp/https] succeeded!
```

#### Step 6: Check the Application Layer
Commands (no `sudo` needed for `curl`; `sudo` may be needed for reading protected service logs):
```bash
curl -I https://api.github.com
sudo systemctl status nginx --no-pager
```
**Sample Output (Illustrative):**
```text
HTTP/2 200
server: github.com
content-type: application/json; charset=utf-8
```
* **What to look for:** `HTTP/2 200` confirms TLS handshake, headers, and application response are healthy. If TCP connects (Step 5) but `curl` fails, inspect TLS certificates, proxy env vars (`$HTTP_PROXY`), or application logs (`sudo journalctl -u nginx -n 50`).

### 6. Important points

| Layer | What to Verify | Primary Linux Tools | Common Failure Symptoms |
| :--- | :--- | :--- | :--- |
| **1. Interface** | Link `UP`, carrier present | `ip link`, `ethtool` | Cable unplugged, virtual NIC down |
| **2. IP** | Valid IP & subnet mask | `ip -br addr`, `nmcli` | DHCP failed, wrong CIDR, IP conflict |
| **3. Gateway/Route** | Default route & reachability | `ip route`, `ping`, `traceroute` | Missing default route, broken NAT/IGW |
| **4. DNS** | Hostname resolves to right IP | `resolvectl`, `dig`, `nslookup` | Bad `/etc/resolv.conf`, blocked UDP/TCP 53 |
| **5. Port/Firewall** | Port listening & allowed | `ss -tulpn`, `nc -vz`, `ufw status` | Bound to `127.0.0.1`, `ufw`/SG drop |
| **6. Application** | Service healthy & responding | `curl -v`, `systemctl status`, `journalctl` | App crash, 502/500 error, expired TLS cert |

* **Never rely on `ping` alone:** `ping` uses ICMP, which cloud firewalls often block even when TCP `80`/`443`/`22` works. Always test the actual port with `nc -vz` or `curl`.
* **`Connection refused` vs. `Connection timed out`:**
  * `Connection refused` means packets reached the host, but no process is listening on that port (or an active `REJECT` rule responded).
  * `Connection timed out` usually means packets are silently dropped by a firewall (like an AWS Security Group or `ufw` `DENY`) or lost in routing.
* **Localhost binding trap:** If `ss` shows `127.0.0.1:8080`, only processes on the same machine can connect; remote clients need `0.0.0.0:8080` (or the host's private IP).

### 7. DevOps relevance
* **Linux Administration:** Quickly diagnosing SSH lockouts, broken Netplan/NetworkManager configs, or crashed systemd services on Ubuntu servers.
* **AWS:** Tracing where VPC traffic drops—OS `ufw` vs. EC2 Security Group (stateful) vs. Subnet NACL (stateless) vs. Route Table (`0.0.0.0/0` -> IGW or NAT Gateway).
* **Docker:** Debugging containers that cannot reach the internet or host services by checking `docker0` bridge IPs, embedded DNS (`127.0.0.11`), and `-p host:container` port bindings.
* **Kubernetes:** Isolating Pod networking failures across Pod IP (`ip addr`), CNI routing, `CoreDNS` resolution, `Service` targetPorts, and `NetworkPolicy` drops.
* **CI/CD (GitHub Actions):** Diagnosing pipeline failures where runners fail to pull packages due to transient DNS errors, outbound firewall rules, or misconfigured proxy variables.

### 8. Quick revision
* Always troubleshoot **bottom-up**: **Interface → IP → Gateway/Route → DNS → Port/Firewall → Application**.
* Use `ip -br addr` and `ip route` to confirm link, IP, and default gateway before testing anything higher.
* Test DNS separately from IP connectivity (`ping 1.1.1.1` vs `resolvectl query example.com`).
* Use `sudo ss -tulpn` to verify the app is listening on `0.0.0.0` (not just `127.0.0.1`) and check both OS firewalls (`ufw`) and cloud Security Groups.
* Remember: **Timeout** usually points to a routing or silent firewall drop; **Refused** means the host is reachable, but nothing is listening on that port.
