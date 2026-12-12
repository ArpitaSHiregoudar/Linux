# Lab 2: Understand IP Addressing and Routing Tables

### 1. Objective
In this lab, you will inspect the private and public IPv4 addresses of an Ubuntu AWS EC2 instance, read its Linux routing table to identify the default gateway, and verify how the kernel routes traffic differently for local VPC addresses versus external internet destinations.

---

### 2. Prerequisites
- **AWS EC2 Instance:** An Ubuntu Server (22.04 LTS or 24.04 LTS, e.g., `t2.micro` or `t3.micro` Free Tier) running in a default or custom VPC with a Public IPv4 address assigned.
- **Security Group (Inbound):** TCP port `22` (SSH) allowed from your Windows laptop's public IP (`My IP`).
- **Windows Laptop Connection:** PowerShell connected to the instance via SSH:
  ```powershell
  ssh -i "your-key.pem" ubuntu@<EC2_PUBLIC_IP>
  ```
- **Packages / Tools:** All primary commands used in this lab (`ip`, `curl`, `ping`, `tracepath`) are pre-installed on standard Ubuntu EC2 AMIs (`iproute2`, `curl`, `iputils-ping`, `iputils-tracepath`). No extra AWS resources or paid services are required.

---

### 3. Commands / Configuration

> [!WARNING]
> **Avoid SSH Lockouts on Port 22:** All commands in this lab are **read-only** or harmless diagnostic checks. **Do not** run commands that delete routes (`sudo ip route del default`), flush the routing table (`sudo ip route flush`), or disable your primary network interface (`sudo ip link set ens5 down`) while connected over SSH—doing so will immediately break your port 22 SSH session.

#### Step 1: Check Private IP Address and Network Interfaces (Normal user — no `sudo` required)
Connect from Windows PowerShell to your Ubuntu EC2 instance, then list the network interfaces and assigned IP addresses:

```bash
ip -br addr show
```
- **What it does:** Displays a compact (`-br` / brief) summary of each network interface, its link state (`UP`/`DOWN`), and its assigned IPv4/IPv6 addresses.

For fuller details on the primary interface (commonly `ens5` on modern Nitro EC2 instances, or `eth0` on older instances):

```bash
ip addr show ens5
```
- **What it does:** Shows the MAC address, MTU, interface flags, and subnet mask in CIDR notation (for example, `/20`) for `ens5`. *(Replace `ens5` with `eth0` if that is what `ip -br addr show` displays.)*

#### Step 2: Check Your Public IPv4 Address (Normal user — no `sudo` required)
On AWS EC2, the operating system inside the instance only sees its **private VPC IP**. AWS performs 1:1 Network Address Translation (NAT) at the Internet Gateway to map your public IP to your private IP. Check your public IP safely using AWS's check-IP endpoint or the EC2 Instance Metadata Service (IMDSv2):

```bash
curl -s https://checkip.amazonaws.com
```
- **What it does:** Makes an outbound HTTPS request and prints the public IPv4 address that external servers see when your EC2 instance connects to the internet.

Alternatively, query the local EC2 metadata service (IMDSv2) directly from inside the VPC (no internet round-trip needed):

```bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/public-ipv4; echo
```
- **What it does:** Requests a short-lived (60-second) IMDSv2 session token from the link-local metadata address `169.254.169.254` and fetches the instance's assigned `public-ipv4`.

#### Step 3: Inspect the Routing Table and Default Gateway (Normal user — no `sudo` required)
View the kernel's IPv4 routing table:

```bash
ip route show
```
- **What it does:** Prints every route the Linux kernel uses to decide where outgoing packets go, including the **default gateway** (`default via ...`) and the **directly connected local subnet route**.

#### Step 4: Test Local vs. External Route Selection (Normal user — no `sudo` required)
Ask the Linux kernel which exact path it would choose for two different destinations—**without** changing any configuration:

1. **Test a local VPC destination** (use your default gateway IP or another private IP inside the same subnet, e.g., `172.31.16.1` from `ip route show`):
   ```bash
   ip route get 172.31.16.1
   ```
   - **What it does:** Queries the kernel routing decision for a local subnet IP. Notice there is **no `via <gateway>`** hop—traffic goes directly on-link over `ens5`.

2. **Test an external internet destination** (such as Cloudflare DNS `1.1.1.1` or Google DNS `8.8.8.8`):
   ```bash
   ip route get 8.8.8.8
   ```
   - **What it does:** Queries the kernel routing decision for an external IP. Notice it includes `via <GATEWAY_IP>`—packets are handed to the VPC router (default gateway) first.

3. **Verify live reachability and path behavior** with `ping` and `tracepath`:
   ```bash
   ping -c 3 8.8.8.8
   tracepath -n 8.8.8.8
   ```
   - **What it does:** `ping -c 3` sends 3 ICMP Echo Requests to confirm external connectivity and round-trip latency. `tracepath -n` traces the network hops (with numeric IPs) toward `8.8.8.8` without requiring `sudo`. *(Note: AWS VPC internal routers do not respond to ICMP Echo or TTL-expired probes in standard configurations, so intermediate AWS hops often show `no reply` before reaching public internet hops.)*

#### Step 5: Optional — Verify DNS/Netplan Configuration Read-Only (Normal user — no `sudo` required)
Inspect how Ubuntu configures DHCP and routing at boot (read-only):

```bash
ls -l /etc/netplan/
cat /etc/netplan/50-cloud-init.yaml
```
- **What it does:** Displays the cloud-init Netplan file that obtains your EC2 private IP and default gateway automatically via DHCP. *(Do not edit this file unless you have a verified recovery plan, as syntax errors can prevent the instance from getting an IP on reboot.)*

#### Step 6: Cleanup (Normal user / AWS Console)
- **On the EC2 instance:** No temporary files, firewall rules, services, or routes were modified in this lab, so no OS-level cleanup is needed.
- **In the AWS Console (to avoid unexpected charges):** If you are finished practicing for the day, **Stop** (or **Terminate** if no longer needed) your EC2 instance in the AWS EC2 Console. Remember that stopped instances still incur minor EBS storage charges if kept for weeks, whereas terminated instances are deleted completely.

---

### 4. Expected Output

> **Note:** The outputs below are **illustrative sample outputs** from an Ubuntu 24.04 EC2 instance in a default AWS VPC (`172.31.0.0/16`, subnet `172.31.16.0/20`). Your exact interface name (`ens5` or `eth0`), IP addresses, and MAC address will differ.

**Sample Output — `ip -br addr show`:**
```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens5             UP             172.31.24.105/20 metric 100 fe80::4d1:23ff:fe45:6789/64
```

**Sample Output — `curl -s https://checkip.amazonaws.com`:**
```text
54.210.118.42
```

**Sample Output — `ip route show`:**
```text
default via 172.31.16.1 dev ens5 proto dhcp src 172.31.24.105 metric 100
172.31.16.0/20 dev ens5 proto kernel scope link src 172.31.24.105 metric 100
172.31.16.1 dev ens5 proto dhcp scope link src 172.31.24.105 metric 100
```

**Sample Output — `ip route get 172.31.16.1` (Local VPC Route):**
```text
172.31.16.1 dev ens5 src 172.31.24.105 uid 1000
    cache
```

**Sample Output — `ip route get 8.8.8.8` (External Internet Route):**
```text
8.8.8.8 via 172.31.16.1 dev ens5 src 172.31.24.105 uid 1000
    cache
```

**Sample Output — `ping -c 3 8.8.8.8`:**
```text
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=115 time=1.42 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=115 time=1.38 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=115 time=1.41 ms

--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 1.380/1.403/1.420/0.017 ms
```

---

### 5. Explanation

- **`lo` vs. `ens5` (`ip -br addr show`):**
  - `lo` (`127.0.0.1/8`) is the **loopback** interface used for internal communication inside the same Linux host.
  - `ens5` (`UP`) is the primary virtual network interface attached to your EC2 instance. Its address `172.31.24.105/20` is your **private VPC IPv4 address** with a `/20` subnet mask (`255.255.240.0`, covering `172.31.16.0` – `172.31.31.255`).
- **Why the public IP (`54.210.118.42`) is missing from `ip addr`:**
  - AWS EC2 does **not** bind the public IP directly to the Linux network interface. Instead, the AWS Internet Gateway performs 1:1 NAT between `54.210.118.42` and `172.31.24.105`. That is why `ip addr` shows `172.31.24.105`, while `checkip.amazonaws.com` and EC2 metadata report `54.210.118.42`.
- **Reading `ip route show`:**
  - `default via 172.31.16.1 dev ens5 proto dhcp src 172.31.24.105 metric 100`: This is the **default route** (`0.0.0.0/0`). Any destination IP that does not match a more specific route is forwarded **via** the VPC gateway `172.31.16.1` out of `ens5`.
  - `172.31.16.0/20 dev ens5 proto kernel scope link ...`: This is the **local subnet route**. `scope link` means any host inside `172.31.16.0/20` is reachable directly on the local network segment without needing a gateway hop.
  - `proto dhcp` / `proto kernel`: Indicates the route was learned from DHCP (AWS VPC) or automatically added by the Linux kernel when the IP was configured.
- **Comparing `ip route get 172.31.16.1` vs. `ip route get 8.8.8.8`:**
  - For `172.31.16.1`, the output has **no `via`** field (`172.31.16.1 dev ens5 src 172.31.24.105`), proving the kernel sends local subnet packets directly.
  - For `8.8.8.8`, the output shows **`via 172.31.16.1`**, proving the kernel sends external internet traffic to the default gateway first.

---

### 6. Troubleshooting Tips

1. **Error: `Device "ens5" does not exist.` when running `ip addr show ens5`**
   - **Cause:** Older EC2 instance families (such as `t2.micro`) use `eth0` instead of `ens5`.
   - **Fix:** Run `ip -br addr show` first to see your actual interface name (e.g., `eth0` or `enX0`), then substitute that name into `ip addr show <interface>`.

2. **Error: `curl` to `169.254.169.254` returns empty output or `401 Unauthorized`**
   - **Cause:** EC2 instances enforce **IMDSv2** by default, which requires a session token header, or metadata access may be disabled/hop-limited in instance settings.
   - **Fix:** Make sure you ran both the `PUT` token command and the `curl -H "X-aws-ec2-metadata-token: $TOKEN"` command in the same shell session, or use `curl -s https://checkip.amazonaws.com` to confirm your public IP.

3. **Error: `ping -c 3 8.8.8.8` hangs with `100% packet loss`**
   - **Cause:** Either your EC2 Security Group **Outbound** rules were modified to block traffic, or your subnet's AWS **Route Table** lacks a `0.0.0.0/0 -> igw-...` (Internet Gateway) route (meaning the instance is in a private subnet or missing outbound rules).
   - **Fix:** In the AWS VPC/EC2 Console, verify that the instance's Security Group allows outbound traffic (default is `All traffic` to `0.0.0.0/0`) and the subnet's Route Table has a route for `0.0.0.0/0` pointing to an Internet Gateway (`igw-...`).

4. **Error: `ping -c 3 <ANOTHER_EC2_PRIVATE_IP>` fails even though `ip route get` shows a local route**
   - **Cause:** Linux routing allows the packet to leave `ens5`, but the target EC2 instance's **Security Group** blocks incoming ICMP (`Ping`) traffic by default.
   - **Fix:** Remember that `ip route get` verifies *local kernel routing*, not firewall permission. If you want to test ICMP between two EC2 instances in the same VPC, add an inbound **Custom ICMP - IPv4 (Echo Request)** rule on the target instance's Security Group scoped to your VPC CIDR (e.g., `172.31.0.0/16`).

---

### 7. What I Learned
- How to inspect Linux network interfaces and private IPv4/CIDR addresses using `ip -br addr show` and `ip addr show` without elevated privileges.
- Why an AWS EC2 instance's OS only displays its private VPC IP while its public IP is handled via 1:1 NAT at the AWS Internet Gateway (verified via `checkip.amazonaws.com` or IMDSv2).
- How to read the Linux routing table (`ip route show`) to distinguish between the `default via` gateway route and `scope link` local subnet routes.
- How to safely predict and verify local versus external packet routing using `ip route get`, `ping`, and `tracepath` without risking an SSH lockout.
