# Internet Gateway (IGW)

### 1. What is it?
An **Internet Gateway (IGW)** is a horizontally scaled, redundant, and highly available **VPC (Virtual Private Cloud)** component that connects your private AWS network to the public internet. It acts as a bidirectional border router and performs **1:1 NAT (Network Address Translation)**—mapping an instance's private IP address to its public IPv4 address (or forwarding public IPv6 directly)—so resources in a **public subnet** can send and receive internet traffic.

### 2. Why is it needed?
* **Isolated by default:** A newly created AWS VPC is completely isolated; even if an EC2 instance has a public IP address, it cannot reach or be reached from the internet without an IGW.
* **Bidirectional connectivity:** Unlike a NAT Gateway (which only allows outbound internet initiation), an IGW lets external users initiate connections *into* your servers (e.g., SSH or HTTPS) and lets your servers initiate connections *out* to the internet (e.g., `apt update`).
* **Eliminates single points of failure:** Managing your own gateway router on a single virtual machine creates bottlenecks and downtime risks; an IGW automatically scales bandwidth and redundancy behind the scenes.
* **Public IP translation:** Inside a VPC, EC2 instances only see their private IP on their network interface (`eth0`); the IGW transparently translates between that private IP and the public IP on the internet edge.

### 3. How does it work?
1. **Attach to VPC:** You create an IGW and attach it to your VPC (one IGW per VPC).
2. **Route table entry:** In the subnet's **Route Table**, you add a default route (`0.0.0.0/0` for IPv4, `::/0` for IPv6) pointing to the IGW ID (`igw-...`), which turns that subnet into a **public subnet**.
3. **Assign public IP:** The EC2 instance inside that public subnet is given a public IPv4 address (auto-assigned public IP or an **Elastic IP**) and allowed by its **Security Group** and **NACL (Network Access Control List)**.
4. **Outbound packet flow:** When the EC2 instance sends traffic to `0.0.0.0/0` (e.g., `curl https://example.com`), the packet goes to the IGW. The IGW replaces the source private IP (`10.0.1.15`) with the instance's public IP (`54.210.10.25`) and forwards it to the internet.
5. **Inbound packet flow:** When your Windows laptop sends an SSH packet to `54.210.10.25`, the packet hits the IGW, which translates the destination public IP back to `10.0.1.15` and delivers it to the EC2 instance.

### 4. Real-world example
Think of a large corporate office campus (your **VPC**) with internal phone extensions (private IPs like `10.0.1.15`). Employees inside can call each other using extensions, but nobody outside can call them, and they cannot call external numbers. Adding an **Internet Gateway** is like installing the building's main reception switchboard connected to external phone lines, with a direct directory mapping external public phone numbers to specific internal extensions—both inbound customer calls and outbound calls pass smoothly through that switchboard.

### 5. Technical example

#### Architecture Diagram (Windows Laptop SSH -> IGW -> Ubuntu EC2)
```text
+-------------------+          Public Internet          +-------------------------------+
|  Windows Laptop   |                                   |         AWS VPC (10.0.0.0/16) |
|  (SSH Client)     |                                   |                               |
|                   |   SSH to 54.210.10.25:22          |  +-------------------------+  |
|  ssh -i key.pem   +---------------------------------->|  | Internet Gateway (IGW)  |  |
|  ubuntu@54.210... |                                   |  | 1:1 NAT:                |  |
|                   |<----------------------------------+  | 54.210.10.25 <->        |  |
+-------------------+   Return traffic from 54.210...   |  | 10.0.1.15               |  |
                                                        |  +------------+------------+  |
                                                        |               |               |
                                                        |  Route Table: 0.0.0.0/0 -> igw|
                                                        |               |               |
                                                        |  +------------v------------+  |
                                                        |  | Public Subnet           |  |
                                                        |  | 10.0.1.0/24             |  |
                                                        |  |  +-------------------+  |  |
                                                        |  |  | Ubuntu EC2 (eth0) |  |  |
                                                        |  |  | Private:10.0.1.15 |  |  |
                                                        |  |  +-------------------+  |  |
                                                        |  +-------------------------+  |
                                                        +-------------------------------+
```

#### Inspecting the Ubuntu EC2 network and verifying IGW connectivity
Run these commands inside the Ubuntu EC2 instance (neither requires `sudo` for read-only inspection):

```bash
ip addr show eth0
```

**Sample Output (illustrative):**
```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    link/ether 0a:1b:2c:3d:4e:5f brd ff:ff:ff:ff:ff:ff
    inet 10.0.1.15/24 brd 10.0.1.255 scope global dynamic eth0
       valid_lft 3100sec preferred_lft 3100sec
```
* **Important parts:** `inet 10.0.1.15/24` confirms the OS itself only sees the **private IP**. The IGW holds the public IP mapping externally, so Linux never sees `54.210.10.25` directly on `eth0`.

Next, check the Linux default route and test outbound internet reachability (`sudo` is not needed):

```bash
ip route show default
curl -s https://checkip.amazonaws.com
```

**Sample Output (illustrative):**
```text
default via 10.0.1.1 dev eth0 proto dhcp src 10.0.1.15 metric 100
54.210.10.25
```
* **Important parts:**
  * `default via 10.0.1.1`: Linux sends all internet-bound traffic to the VPC subnet router (`.1`), which forwards `0.0.0.0/0` traffic to the IGW based on the VPC Route Table.
  * `54.210.10.25`: What the public internet sees as your source IP after the IGW performs 1:1 NAT.

*(Note: If you test `sudo apt update` on Ubuntu—which requires `sudo` because it modifies system packages—and it hangs indefinitely, the most common causes are a missing IGW route in the subnet Route Table or no public IP attached to the EC2 instance.)*

### 6. Important points
* **1:1 VPC-to-IGW ratio:** You can attach only **one** Internet Gateway to a single VPC, and an IGW can only be attached to one VPC at a time.
* **No bandwidth limit or single AZ:** An IGW is horizontally scaled and spans the entire AWS Region—not a single Availability Zone—at no extra hourly charge (standard AWS data transfer fees still apply).
* **Public IP is mandatory for IPv4:** Having a route `0.0.0.0/0 -> igw-...` is not enough; an IPv4 EC2 instance *must* also have a public IPv4 or Elastic IP for the IGW to translate and forward packets.
* **IPv6 uses egress without NAT:** Because IPv6 addresses are globally unique, the IGW routes IPv6 traffic (`::/0`) directly without performing NAT.
* **IGW vs. NAT Gateway:**

| Feature | Internet Gateway (IGW) | NAT Gateway |
| :--- | :--- | :--- |
| **Placement** | Attached at the VPC level | Created inside a specific **public subnet** |
| **Direction** | Bidirectional (inbound & outbound) | Outbound-only initiation (blocks unsolicited inbound) |
| **Target Subnet Type** | Public subnets | Private subnets |
| **Availability & Scaling** | Regionally redundant, auto-scaled, no hourly fee | AZ-specific (needs one per AZ for HA), hourly + data fee |
| **IPv4 Translation** | Stateless 1:1 NAT (public IP <-> private IP) | Stateful many-to-one PAT (all private IPs share 1 Elastic IP) |

### 7. DevOps relevance
* **AWS & Infrastructure as Code (Terraform / CloudFormation):** Defining a public subnet requires creating an `aws_internet_gateway`, an `aws_route_table` with `0.0.0.0/0 -> gateway_id`, and an `aws_route_table_association`—missing any one of these three breaks CI/CD provisioning or bastion SSH access.
* **Linux Administration:** When debugging an EC2 instance that cannot pull `apt` packages or reach package registries, verifying `ip route`, public IP attachment, Security Groups, NACLs, and the subnet's IGW route cleanly isolates OS vs. VPC issues.
* **Docker & Kubernetes (EKS):** Public-facing AWS Load Balancers (**ALB/NLB**) and Ingress controllers must live in **public subnets** routed to an IGW so external user traffic can enter the cluster, while worker nodes stay in private subnets behind a NAT Gateway.
* **CI/CD Pipelines:** Self-hosted GitHub Actions runners or deploy agents need outbound connectivity (via IGW in public subnets or NAT Gateway in private subnets) to fetch container images from Docker Hub/ECR and report job status back to GitHub.

### 8. Quick revision
* **IGW** is a horizontally scaled, highly available VPC component enabling **bidirectional** internet traffic for public subnets.
* It performs **1:1 NAT** for IPv4 (translating between an instance's private IP on `eth0` and its assigned public/Elastic IP) and direct routing for IPv6.
* A subnet becomes **public** only when its Route Table has a default route (`0.0.0.0/0` or `::/0`) pointing to the VPC's IGW.
* Without both an **IGW route** and a **public IPv4/Elastic IP**, an IPv4 EC2 instance cannot communicate with the internet through an IGW.
* Use an **IGW** for public-facing resources (ALBs, bastion hosts) and a **NAT Gateway** when private-subnet servers only need outbound internet access.
