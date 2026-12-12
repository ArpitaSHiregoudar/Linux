# CIDR Notation

### 1. What is it?
**CIDR (Classless Inter-Domain Routing)** notation is a compact way to write an IP address range by adding a slash and a number (the **prefix length**) at the end, like `10.0.0.0/16`. An IPv4 address has 32 bits, and the number after `/` tells you how many leading bits identify the **network** (the rest identify individual **hosts** or devices).

---

### 2. Why is it needed?
* **Prevents IP address waste:** Old fixed classes (Class A, B, C) forced organizations to take blocks that were either way too big or too small. CIDR lets you carve out the exact network size you need.
* **Replaces long subnet masks:** Writing `/24` is faster and less error-prone than writing `255.255.255.0`.
* **Enables flexible subnetting:** Cloud providers (like AWS) and Linux routers use CIDR blocks to split one large network into smaller subnets cleanly.
* **Shrinks routing tables:** Routers can combine many contiguous small networks into a single summarized CIDR route (**route aggregation**), keeping internet routing fast.

---

### 3. How does it work?
1. **Read the prefix length (`/N`):** Every IPv4 address has 32 bits split into 4 octets (8 bits each). `/N` means the first `N` bits are locked for the **network ID**.
2. **Find the host bits:** Subtract `N` from 32 (`Host bits = 32 - N`). These remaining bits change to assign addresses to devices.
3. **Understand common CIDR prefixes simply:**
   * **`/8` (first 8 bits locked):** 1st octet is fixed (e.g., `10.x.x.x`). Leaves 24 bits for hosts (~16.7 million IPs).
   * **`/16` (first 16 bits locked):** First 2 octets are fixed (e.g., `10.0.x.x`). Leaves 16 bits for hosts (65,536 IPs).
   * **`/24` (first 24 bits locked):** First 3 octets are fixed (e.g., `10.0.1.x`). Leaves 8 bits for hosts (256 IPs).
   * **`/32` (all 32 bits locked):** All 4 octets are fixed (e.g., `203.0.113.25/32`). Represents **1 exact IP address** (single host).
4. **Calculate total and usable IPs:**
   * **Total IPs** = `2^(32 - N)`
   * **Standard usable IPs** = `2^(32 - N) - 2` (the first IP is the **network address** and the last IP is the **broadcast address**, which sends traffic to every host in the subnet).
   * *Exception:* `/32` has 1 IP and represents a single host, not a multi-host subnet.
   * *Cloud note (AWS):* AWS reserves **5 IPs** per subnet (network, VPC router, DNS, future use, and broadcast), so usable IPs in an AWS subnet = `Total IPs - 5`.

---

### 4. Real-world example
Think of CIDR like a **postal ZIP code vs. street house numbers**:
* A **`/16`** block is like an entire **city** (`10.0.x.x`) with thousands of houses.
* Splitting it into **`/24`** blocks is like dividing the city into **neighborhoods** (`10.0.1.x`, `10.0.2.x`), each with up to 256 house numbers.
* A **`/32`** address is **one specific house** (`10.0.1.45/32`) — no range, just that single front door.

---

### 5. Technical example
Suppose you create an **AWS VPC** with the CIDR block `10.0.0.0/16` (65,536 total IPs) and divide it into smaller `/24` subnets (256 total IPs, 251 usable in AWS each) for your Ubuntu EC2 web server and private database.

```text
AWS VPC: 10.0.0.0/16  (65,536 total IPs: 10.0.0.0 -> 10.0.255.255)
│
├── Public Subnet  (10.0.1.0/24)  -> 256 total, 251 usable in AWS
│   └── Ubuntu EC2 (Nginx): 10.0.1.15/24
│
└── Private Subnet (10.0.2.0/24)  -> 256 total, 251 usable in AWS
    └── RDS Database:       10.0.2.40/24
```

On the Ubuntu EC2 instance inside the public subnet, you can inspect the interface CIDR and routing table without `sudo`:

```bash
ip -4 addr show dev ens5
```

**Sample Output (illustrative):**
```text
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    inet 10.0.1.15/24 metric 100 brd 10.0.1.255 scope global dynamic ens5
       valid_lft 3542sec preferred_lft 3542sec
```

**What this output tells you:**
* `10.0.1.15/24`: The EC2 instance's private IP is `10.0.1.15`, and its subnet is `/24` (`255.255.255.0`), covering `10.0.1.0`–`10.0.1.255`.
* `brd 10.0.1.255`: The broadcast address (last IP in the `/24` subnet).
* In AWS `10.0.1.0/24`, `.0` (network), `.1` (VPC router), `.2` (VPC DNS), `.3` (reserved), and `.255` (broadcast) cannot be assigned to EC2 instances, leaving `.4` through `.254` (251 IPs).

If you allow SSH in an AWS Security Group only from your laptop's public IP (say `198.51.100.42`), you write it as **`198.51.100.42/32`** so only that single IP can connect.

---

### 6. Important points

| CIDR | Subnet Mask | Host Bits (`32 - N`) | Total IPs | Standard Usable (`- 2`) | AWS Subnet Usable (`- 5`) | Typical Use |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `/8` | `255.0.0.0` | 24 | 16,777,216 | 16,777,214 | N/A (too large for VPC) | Entire private block (`10.0.0.0/8`) |
| `/16` | `255.255.0.0` | 16 | 65,536 | 65,534 | N/A (max VPC size) | AWS VPC CIDR (`10.0.0.0/16`) |
| `/24` | `255.255.255.0` | 8 | 256 | 254 | 251 | Standard VPC subnet / office LAN |
| `/28` | `255.255.255.240` | 4 | 16 | 14 | 11 | Small dedicated subnet (minimum AWS VPC subnet is `/28`) |
| `/32` | `255.255.255.255` | 0 | 1 | 1 (host route) | 1 (single IP rule) | Firewall / Security Group allowlist |

* **Always verify non-overlapping CIDRs:** Two peered AWS VPCs or connected subnets must never share overlapping CIDR ranges, or routing breaks.
* **AWS VPC sizing limits:** AWS allows VPC CIDRs between **`/16`** (largest, 65,536 IPs) and **`/28`** (smallest, 16 IPs).
* **CIDR `0.0.0.0/0`:** Means **all IPv4 addresses** (used for default routes `0.0.0.0/0` to an Internet Gateway, or open firewall rules—avoid `0.0.0.0/0` for SSH port 22!).
* **Quick `/24` trick:** Whenever the prefix is `/24`, the first 3 numbers stay identical across the entire subnet (`10.0.1.0` to `10.0.1.255`).

---

### 7. DevOps relevance
* **AWS & Terraform:** You define VPCs (`10.0.0.0/16`), split them into public/private subnets (`/24` or `/20`) across Availability Zones, and lock down Security Group ingress rules with `/32` for admin IPs or `0.0.0.0/0` for public HTTPS (443).
* **Linux administration:** Configuring static IPs in Netplan (`/etc/netplan/*.yaml`), reading `ip addr` / `ip route`, and writing `ufw` or `iptables` firewall rules all require CIDR notation.
* **Docker:** Custom bridge networks (`docker network create --subnet 172.28.0.0/16`) use CIDR to avoid IP collisions with corporate VPNs or host networks.
* **Kubernetes:** Clusters require separate, non-overlapping CIDRs for **Pod IPs** (e.g., `10.244.0.0/16`), **Service IPs** (e.g., `10.96.0.0/12`), and **Node VPC subnets**.
* **CI/CD:** Restricting self-hosted runners, private package registries, or staging servers often relies on whitelisting runner egress CIDRs or `/32` IPs.

---

### 8. Quick revision
* **CIDR (`/N`)** tells you how many of the 32 IPv4 bits belong to the network; the remaining `32 - N` bits are for hosts.
* **Formula:** Total IPs = `2^(32 - N)`; Standard usable IPs = `Total - 2`; AWS subnet usable IPs = `Total - 5`.
* **Key sizes to memorize:** `/8` = 16.7M IPs, `/16` = 65,536 IPs, `/24` = 256 IPs (254 standard / 251 AWS usable), `/32` = 1 exact IP.
* **AWS VPC rule of thumb:** Common VPC size is `10.0.0.0/16`, carved into non-overlapping `/24` (or `/20`) subnets across Availability Zones.
* **Security best practice:** Use `/32` for single-host firewall rules (like SSH access) and avoid `0.0.0.0/0` on management ports.
