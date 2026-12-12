# AWS VPC (Virtual Private Cloud)

### 1. What is it?
An **AWS VPC (Virtual Private Cloud)** is an isolated, private virtual network dedicated to your AWS account within a single AWS Region. You define its IP address range using a **CIDR block** (Classless Inter-Domain Routing, e.g., `10.0.0.0/16`), divide it into subnets across multiple **Availability Zones (AZs)** (physically separate data centers in a region), and control exactly how traffic enters, leaves, and moves inside it.

### 2. Why is it needed?
- **Network Isolation:** Separates your servers, databases, and internal apps from every other AWS customer and from the public internet by default.
- **Custom IP Planning:** Prevents IP address conflicts when connecting multiple environments (dev, staging, prod) or linking AWS to an on-premises office network via VPN.
- **Fault Tolerance (Multi-AZ):** Lets you spread subnets across multiple Availability Zones so one data center outage does not take down your entire application.
- **Granular Security Control:** Allows separating internet-facing servers (like an Nginx reverse proxy) from private backend workloads (like databases) using subnets, route tables, and firewalls.

### 3. How does it work?
1. **Pick a Region and Primary CIDR Block:** You create a VPC in one AWS Region (e.g., `us-east-1`) and assign a private IPv4 CIDR block between `/16` (65,536 IPs) and `/28` (16 IPs), such as `10.0.0.0/16` (using RFC 1918 private ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`).
2. **Enforce VPC Isolation:** By default, resources inside one VPC cannot talk to another VPC or the internet unless you explicitly attach a gateway or peering connection.
3. **Create Subnets Across Multiple AZs:** You carve the VPC CIDR into smaller subnets (e.g., `10.0.1.0/24` in `AZ-a` and `10.0.2.0/24` in `AZ-b`). Each subnet lives in **one** AZ only, while the VPC spans **all** AZs in that region.
4. **Route Traffic Internally and Externally:** Every VPC includes an implicit **local route** (e.g., `10.0.0.0/16 -> local`) so subnets in different AZs inside the same VPC can communicate privately. You attach an Internet Gateway (IGW) or NAT Gateway when internet access is needed.
5. **Apply Firewalls:** You wrap instances in **Security Groups** (stateful instance-level firewalls) and subnets in **Network ACLs** (stateless subnet-level rules).

### 4. Real-world example
Think of an AWS Region as a large city, and your **VPC** as a private gated apartment complex you build inside that city:
- The **CIDR block** is the range of unit numbers reserved only for your complex (e.g., Units 100–999).
- **VPC isolation** means residents of neighboring gated complexes cannot walk into your buildings unless you build a dedicated bridge between them.
- **Multi-AZ design** is like having two separate buildings (Building A and Building B) on different power grids inside the same complex—if Building A loses power, Building B keeps running.

### 5. Technical example
Here is a production-style **multi-AZ custom VPC** (`10.0.0.0/16`) hosting Ubuntu EC2 instances:

```text
AWS Region (us-east-1)
+-------------------------------------------------------------------+
| Custom VPC: 10.0.0.0/16  (VPC Router: local route 10.0.0.0/16)    |
|                                                                   |
|  Availability Zone A                 Availability Zone B          |
|  +-------------------------------+   +--------------------------+ |
|  | Public Subnet: 10.0.1.0/24    |   | Public Subnet:           | |
|  | [Ubuntu + Nginx EC2]          |   | 10.0.2.0/24              | |
|  | Private IP: 10.0.1.15         |   | [Ubuntu + Nginx EC2]     | |
|  +-------------------------------+   +--------------------------+ |
|                 |                                  |              |
|                 v (internal VPC local routing)     v              |
|  +-------------------------------+   +--------------------------+ |
|  | Private Subnet: 10.0.11.0/24  |   | Private Subnet:          | |
|  | [Backend App / DB]            |   | 10.0.12.0/24             | |
|  | Private IP: 10.0.11.40        |   | [Standby App / DB]       | |
|  +-------------------------------+   +--------------------------+ |
+-------------------------------------------------------------------+
```

From your Windows laptop via SSH into the Ubuntu EC2 instance (`10.0.1.15`), inspect the VPC-assigned network settings (no `sudo` required for read-only inspection):

```bash
ip -br addr show ens5
ip route show
```

**Sample Output** (illustrative):
```text
ens5             UP             10.0.1.15/24 metric 100

default via 10.0.1.1 dev ens5 proto dhcp src 10.0.1.15 metric 100
10.0.1.0/24 dev ens5 proto kernel scope link src 10.0.1.15 metric 100
10.0.1.1 dev ens5 proto dhcp scope link src 10.0.1.15 metric 100
```

**What this output tells you:**
- `10.0.1.15/24`: The instance's private IP comes from its subnet (`10.0.1.0/24`), which is a slice of the VPC CIDR (`10.0.0.0/16`).
- `10.0.1.1`: The AWS-managed subnet router (`.1` of every AWS subnet CIDR). Traffic destined for another AZ subnet (e.g., `10.0.11.40`) goes through `10.0.1.1`, where the VPC route table routes it privately over the `10.0.0.0/16 -> local` rule.

### 6. Important points
- **Default vs. Custom VPC:**

| Feature | Default VPC | Custom VPC |
|---|---|---|
| Creation | Auto-created per region in new accounts | Created manually or via Terraform/IaC |
| CIDR Block | Fixed `172.31.0.0/16` | Your choice (e.g., `10.0.0.0/16`, `10.20.0.0/16`) |
| Subnets | Public subnets only (1 per AZ) | You design public + private subnets per AZ |
| Public IPs | Auto-assigns public IPv4 to instances | Disabled by default (safer for backends) |
| Best For | Quick testing and learning | Production workloads, multi-tier apps, peering |

- **AWS Reserved IPs per Subnet:** AWS reserves **5 IP addresses** in every subnet (first 4 and last 1). For example, in a `/24` subnet (256 IPs), only **251** IPs are usable (`.0` network, `.1` VPC router, `.2` AWS DNS, `.3` future use, `.255` broadcast).
- **Non-Overlapping CIDRs:** Never reuse the same CIDR block across VPCs that might later connect via VPC Peering, Transit Gateway, or Site-to-Site VPN (e.g., use `10.10.0.0/16` for dev and `10.20.0.0/16` for prod).
- **CIDR Sizing Limits:** A VPC IPv4 CIDR block must be between `/16` and `/28`. You cannot shrink or change the primary CIDR later, though you can add secondary CIDR blocks.
- **Multi-AZ Rule of Thumb:** Deploy at least **2 AZs** with matching public and private subnets in each AZ so load balancers and databases can fail over cleanly.

### 7. DevOps relevance
- **Infrastructure as Code (Terraform / CloudFormation):** DevOps engineers almost never use the Default VPC in production; they template a Custom VPC with non-overlapping CIDRs and multi-AZ subnets so environments are reproducible.
- **Kubernetes (AWS EKS):** EKS worker nodes run inside VPC subnets and pull pod IPs directly from your subnet CIDR—poor CIDR planning causes **IP exhaustion** when scaling pods.
- **Docker & Linux Hosts:** Avoid overlapping Docker's default bridge subnet (`172.17.0.0/16`) or corporate VPN CIDRs with your AWS VPC CIDR (`172.31.0.0/16` or `10.x.x.x`), which can break container or SSH routing.
- **CI/CD Runners:** Self-hosted GitHub Actions runners are placed in isolated VPC subnets so they can deploy to private EC2/EKS targets without exposing internal endpoints to the internet.

### 8. Quick revision
- A **VPC** is a region-scoped, isolated virtual network whose IP space is defined by a **CIDR block** (`/16` to `/28`).
- **VPCs are isolated by default**—traffic cannot cross into another VPC or the internet without explicit routing and gateways.
- **Always use a Custom VPC in production** with non-overlapping CIDRs instead of the `172.31.0.0/16` Default VPC.
- **A VPC spans all AZs in a region, while a subnet belongs to one AZ**—place subnets across at least two AZs for high availability.
- AWS reserves **5 IPs per subnet** (`.0`, `.1`, `.2`, `.3`, and `.255` in a `/24`), leaving `2^(32 - prefix) - 5` usable host IPs.
