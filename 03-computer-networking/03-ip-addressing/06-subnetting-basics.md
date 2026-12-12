# Subnetting Basics

### 1. What is it?
**Subnetting** is the process of dividing a single large IP network block (such as a `/16` or `/24`) into multiple smaller, isolated sub-networks called **subnets**. It works by borrowing **host bits** from the IP address and reassigning them as **network bits** in the **subnet mask** (the boundary separating the network portion from the host portion of an IP). Each resulting subnet gets its own distinct IP range and broadcast boundary.

---

### 2. Why is it needed?
* **Prevents IP waste:** Gives teams or services only the IP block size they need (e.g., `/26` with 64 IPs instead of wasting a full `/24` with 256 IPs).
* **Network isolation and security:** Separates public-facing servers (web/Nginx) from private resources (databases, internal APIs) so firewall rules and **Network ACLs** can restrict traffic between tiers.
* **Reduces broadcast traffic:** Keeps **broadcast** packets (one-to-all local messages) contained inside a small subnet instead of flooding an entire large network.
* **High availability in the cloud:** Cloud platforms like AWS require subnets to live inside a single **Availability Zone (AZ)**, so you must split a VPC block into multiple subnets to deploy across multiple AZs.
* **Cleaner routing and troubleshooting:** Groups workloads logically by environment (`dev`, `prod`) or role (`public`, `private`), making route tables and logs easy to read.

---

### 3. How does it work?
1. **Start with your base network block:** Note the prefix length (CIDR notation like `/16` or `/24`). Total IPs in a block = $2^{(32 - \text{prefix})}$.
2. **Decide how many subnets (or hosts per subnet) you need:** Every borrowed bit doubles the number of subnets ($2^n$, where $n$ = borrowed bits).
   * Splitting a `/24` into 4 subnets requires borrowing **2 bits** ($2^2 = 4$), changing `/24` $\rightarrow$ `/26` ($64$ total IPs each).
   * Splitting a `/16` into 256 subnets requires borrowing **8 bits** ($2^8 = 256$), changing `/16` $\rightarrow$ `/24` ($256$ total IPs each).
3. **Calculate the subnet step (block size):** Subtract the new prefix from 32 to get host bits ($h$), then compute $2^h$.
   * For `/26`: $h = 32 - 26 = 6 \rightarrow 2^6 = 64$ IPs per subnet (`.0`, `.64`, `.128`, `.192`).
   * For `/24` inside a `/16`: the third octet increments by $1$ (`10.0.0.0/24`, `10.0.1.0/24`, `10.0.2.0/24`, ...).
4. **Identify usable vs. reserved IPs:**
   * **Standard IPv4 networks:** Reserve **2 IPs** per subnet — the first IP (**network address**) and the last IP (**broadcast address**). Usable IPs = $2^h - 2$.
   * **AWS VPC subnets:** Reserve **5 IPs** per subnet — the **first 4 IPs** and the **last IP**. Usable IPs = $2^h - 5$.

---

### 4. Real-world example
Think of an office building assigned a range of **100 phone extensions** (`4000`–`4099`)—this is your main IP block. Instead of handing out random extensions to everyone, IT splits the range by department:
* **Sales:** `4000`–`4024`
* **Engineering:** `4025`–`4049`
* **Support:** `4050`–`4074`
* **HR:** `4075`–`4099`

Each department has its own predictable block, internal ring groups stay isolated, and a few numbers in each block (like the front-desk line or paging line) are reserved for infrastructure rather than individual employees.

---

### 5. Technical example
Suppose you create an **AWS VPC** with the `/16` block `10.0.0.0/16` (65,536 total IPs) and split it into `/24` subnets (256 total IPs each) for a web app running **Nginx** on **Ubuntu EC2**:

```text
AWS VPC: 10.0.0.0/16 (65,536 IPs)
│
├── 10.0.0.0/24  (Public Subnet - AZ 1a: Load Balancer / Nginx EC2)
│     ├── 10.0.0.0    [Reserved: Network address]
│     ├── 10.0.0.1    [Reserved: AWS VPC Router]
│     ├── 10.0.0.2    [Reserved: AWS DNS Server]
│     ├── 10.0.0.3    [Reserved: AWS Future Use]
│     ├── 10.0.0.4 .. 10.0.0.254  [251 Usable IPs -> e.g., EC2 gets 10.0.0.15]
│     └── 10.0.0.255  [Reserved: Broadcast address]
│
├── 10.0.1.0/24  (Public Subnet - AZ 1b: Standby Nginx EC2)
├── 10.0.2.0/24  (Private Subnet - AZ 1a: PostgreSQL / App Backend)
└── 10.0.3.0/24  (Private Subnet - AZ 1b: Standby DB)
```

After connecting from your Windows laptop via SSH (`ssh -i my-key.pem ubuntu@<public-ip>`), inspect the Ubuntu EC2 instance's subnet and default gateway (VPC router) using `ip`:

**Command** (no `sudo` needed):
```bash
ip -4 addr show eth0
```

**Sample Output** (illustrative):
```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    inet 10.0.0.15/24 metric 100 brd 10.0.0.255 scope global dynamic eth0
       valid_lft 2845sec preferred_lft 2845sec
```

**Command** (no `sudo` needed):
```bash
ip route show default
```

**Sample Output** (illustrative):
```text
default via 10.0.0.1 dev eth0 proto dhcp src 10.0.0.15 metric 100
```

**What the output shows:**
* `10.0.0.15/24`: The EC2 instance's private IP is `10.0.0.15` inside the `10.0.0.0/24` subnet (assigned from the `.4`–`.254` usable pool).
* `brd 10.0.0.255`: The subnet's broadcast address (reserved).
* `via 10.0.0.1`: Traffic leaving the subnet goes to `10.0.0.1`, which is the **AWS VPC router** reserved IP.

---

### 6. Important points

#### Common `/24` Subnetting Cheat Sheet (Standard vs. AWS)
| CIDR | Subnet Mask | Number of Subnets (from `/24`) | Total IPs per Subnet | Standard Usable ($2^h - 2$) | AWS Usable ($2^h - 5$) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/24` | `255.255.255.0` | 1 | 256 | 254 | 251 |
| `/25` | `255.255.255.128` | 2 | 128 | 126 | 123 |
| `/26` | `255.255.255.192` | 4 | 64 | 62 | 59 |
| `/27` | `255.255.255.224` | 8 | 32 | 30 | 27 |
| `/28` | `255.255.255.240` | 16 | 16 | 14 | 11 |

#### Key Rules to Remember
* **AWS VPC limits:** Supported subnet sizes range from `/16` (largest) down to `/28` (smallest). You cannot create a `/29` or `/30` VPC subnet because AWS reserves 5 IPs per subnet.
* **AWS 5 reserved IPs** (example in `10.0.0.0/24`):
  * `.0` $\rightarrow$ Network address
  * `.1` $\rightarrow$ VPC router (default gateway)
  * `.2` $\rightarrow$ Amazon-provided DNS server (always VPC base IP + 2, e.g., `10.0.0.2`)
  * `.3` $\rightarrow$ Reserved for future use
  * `.255` $\rightarrow$ Network broadcast address (unused by AWS, still reserved)
* **Never overlap subnets:** Subnets inside the same VPC—or across peered VPCs and VPNs—must have non-overlapping CIDR blocks, or routing will break.
* **Leave room to grow:** Do not assign your entire `/16` VPC to one `/16` subnet; carve out `/24` or `/23` subnets and keep unallocated space for future tiers, EKS clusters, or NAT gateways.

---

### 7. DevOps relevance
* **AWS VPC Design (Terraform / CloudFormation):** Every production VPC splits a `/16` block into public and private subnets across multiple AZs (commonly `/24` for general workloads, or `/22`/`/23` for high-density EKS nodes).
* **Kubernetes (Amazon EKS):** Pods receive real VPC IPs from the subnet via the AWS VPC CNI plugin. If your subnet is too small (e.g., `/28` with only 11 usable IPs), pods will fail to schedule with IP exhaustion errors.
* **Docker Networking:** Custom Docker bridge networks (`docker network create --subnet 172.25.0.0/24 my-net`) use subnetting to isolate container groups and avoid IP conflicts with corporate VPNs or AWS VPCs.
* **Linux Administration & Security Groups:** Firewall rules (`ufw`, `iptables`, AWS Security Groups) routinely allow traffic by subnet CIDR (e.g., allowing SSH or PostgreSQL port `5432` only from `10.0.0.0/24`).
* **CI/CD Runners:** Self-hosted GitHub Actions runners placed in a private `/24` subnet need outbound internet via a NAT Gateway in a public `/24` subnet, and must avoid overlapping CIDR ranges with target deployment VPCs.

---

### 8. Quick revision
* **Subnetting** borrows host bits to split a large block (`/16` or `/24`) into smaller, isolated networks.
* Standard IPv4 subnets reserve **2 IPs** (first = network, last = broadcast); usable IPs = $2^h - 2$.
* **AWS VPC subnets reserve 5 IPs** (`.0` network, `.1` router, `.2` DNS, `.3` future use, and the last IP for broadcast); usable IPs = $2^h - 5$.
* Splitting a `/16` VPC into `/24` subnets yields **256 subnets**, each with **251 usable IPs** in AWS; splitting a `/24` into `/26` yields **4 subnets**, each with **59 usable IPs** in AWS (**62** in standard networking).
* Always size subnets for future growth (especially for EKS/containers) and ensure CIDR blocks never overlap across VPCs, VPNs, or Docker bridges.
