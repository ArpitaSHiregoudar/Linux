# Public IP vs Private IP

### 1. What is it?
A **Public IP** is a globally unique IPv4/IPv6 address assigned by an **ISP** (Internet Service Provider) or cloud provider that is directly reachable over the public internet. A **Private IP** is an address reserved for internal networks—such as your home Wi-Fi, office LAN, or an **AWS VPC** (Virtual Private Cloud)—and cannot be routed on the open internet. **NAT** (Network Address Translation) bridges the two by translating private IPs to a public IP when internal devices access the internet.

### 2. Why is it needed?
* **Prevents IPv4 exhaustion:** There are only ~4.3 billion IPv4 addresses worldwide; private IPs allow billions of devices to reuse the same address ranges internally.
* **Improves security:** Devices with only a private IP are hidden from direct unsolicited traffic on the public internet.
* **Reduces cost:** Cloud providers and ISPs charge for public IPv4 addresses (for example, AWS charges for all public IPv4 addresses), whereas private IPs are free.
* **Simplifies internal networking:** Teams can design predictable internal subnets without coordinating with global internet registries (**IANA** / **RIRs**).

### 3. How does it work?
1. A router, firewall, or cloud VPC assigns a **Private IP** (from RFC 1918 ranges) to your device or virtual machine.
2. When that device talks to another device on the same internal network, traffic moves directly using private IPs.
3. When the device sends a packet to the internet, it reaches the edge router or **Internet Gateway (IGW)** / **NAT Gateway**.
4. The gateway replaces the private source IP with a **Public IP** (and tracks the connection in a translation table).
5. The external server replies to the Public IP, and the gateway translates the destination back to the original device's Private IP.

### 4. Real-world example
Think of an office building with a single main street address and internal desk extensions:
* **Public IP = Building street address:** Anyone in the world can send mail to `100 Main Street` because it is globally unique.
* **Private IP = Internal desk extension:** Inside the building, coworkers call `Ext. 104` or `Ext. 205`. Another company across town can also have an `Ext. 104` without any conflict.
* **NAT = Front-desk receptionist:** Outgoing packages leave with the building's street address, and incoming mail is forwarded to the right desk extension.

### 5. Technical example
Suppose you SSH from your Windows laptop into an Ubuntu EC2 instance inside an **AWS VPC**. The EC2 instance's Linux OS only sees its **Private VPC IP** (`10.0.1.25`) on its network interface (`ens5`), while AWS maps an **Elastic IP** (`54.210.45.12`) to it at the Internet Gateway.

```text
+------------------+          Internet           +-----------------------+          AWS VPC (10.0.0.0/16)
|  Windows Laptop  | ----------------------------> |  AWS Internet Gateway | --------------------------------+
|  (SSH Client)    |   Dest: 54.210.45.12:22     |  (1:1 NAT Mapping)    |   Translated Dest: 10.0.1.25:22 |
+------------------+   (Elastic Public IP)       +-----------------------+                                 v
                                                                                         +-----------------------+
                                                                                         |   Ubuntu EC2 (ens5)   |
                                                                                         |  Private IP: 10.0.1.25|
                                                                                         +-----------------------+
```

On the Ubuntu EC2 instance, inspect the local interface IP (`sudo` is **not** needed):
```bash
ip -4 addr show dev ens5
```
**Sample Output (illustrative):**
```text
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    inet 10.0.1.25/24 metric 100 brd 10.0.1.255 scope global dynamic ens5
       valid_lft 3120sec preferred_lft 3120sec
```
* `inet 10.0.1.25/24`: The instance's **private VPC IP** inside the `10.0.1.0/24` subnet. The public Elastic IP does **not** appear inside `ip addr` because AWS handles the 1:1 NAT at the VPC edge.

To verify what **public IP** the outside world sees when this EC2 instance makes an outbound request (`sudo` is **not** needed):
```bash
curl -s https://checkip.amazonaws.com
```
**Sample Output (illustrative):**
```text
54.210.45.12
```
* `54.210.45.12`: The **Elastic IP** (or public IP / NAT Gateway IP) seen by external servers on the internet.

### 6. Important points

#### Comparison: Public IP vs Private IP

| Feature | Public IP | Private IP |
| :--- | :--- | :--- |
| **Scope** | Globally unique across the entire internet | Unique only within a local network / VPC |
| **Internet Routable** | Yes, directly routable | No, dropped by internet routers |
| **Managed By** | IANA / RIRs, ISPs, and cloud providers | Network admin / local router / VPC CIDR |
| **Cost (Cloud/ISP)** | Usually paid (e.g., AWS IPv4 hourly fee) | Free |
| **Security Exposure** | Exposed to internet scans & attacks | Isolated behind NAT / firewall |
| **Common Use Case** | Load balancers, web servers, NAT gateways | App servers, databases, containers, LAN devices |

#### RFC 1918 Private IPv4 Ranges
Memorize these three standard private ranges for interviews and VPC design:
* **`10.0.0.0/8`** (`10.0.0.0` – `10.255.255.255`): ~16.7 million IPs. Most common for **AWS VPCs**, Kubernetes pods, and enterprise networks.
* **`172.16.0.0/12`** (`172.16.0.0` – `172.31.255.255`): ~1 million IPs. Default range used by **Docker bridge networks** (e.g., `172.17.0.0/16`).
* **`192.168.0.0/16`** (`192.168.0.0` – `192.168.255.255`): 65,536 IPs. Most common for **home Wi-Fi routers** and small office LANs.

#### AWS Elastic IP vs Private VPC IP
* **Private VPC IP:** Assigned automatically from your VPC subnet's RFC 1918 range. It **persists** across EC2 stop/start cycles and is used for fast, free, internal communication (e.g., Nginx talking to a backend API or RDS database).
* **Auto-assigned Public IP:** Temporary. If you stop and start an EC2 instance, AWS releases it and assigns a **new** public IP.
* **AWS Elastic IP (EIP):** A **static** public IPv4 address allocated to your AWS account. It **stays the same** across instance stop/start cycles and can be remapped instantly to another EC2 instance or ENI during failover.

### 7. DevOps relevance
* **AWS Architecture:** Best practice is to keep EC2 app servers and RDS databases in **private subnets** (private IPs only). Only **Application Load Balancers (ALBs)**, Bastion hosts, or **NAT Gateways** sit in public subnets with public/Elastic IPs.
* **Linux & Nginx:** Reverse proxies (like Nginx) bind to private IPs or `0.0.0.0` internally and forward traffic to backend containers (`127.0.0.1:8080` or `10.0.x.x`), never exposing internal app ports directly to the public IP.
* **Docker & Kubernetes:** Docker containers receive private IPs (`172.17.x.x`), and Kubernetes pods/services use private cluster CIDRs (`10.x.x.x`). Only an Ingress controller or `LoadBalancer` service gets a public IP.
* **CI/CD (GitHub Actions):** Self-hosted runners inside a private VPC subnet can pull code and push Docker images outbound through a **NAT Gateway's Elastic IP** (which you can allowlist in third-party firewalls) without exposing the runner to inbound internet traffic.

### 8. Quick revision
* **Public IPs** are globally unique, internet-routable, and usually billed; **Private IPs** are free, reusable, and confined to internal networks.
* **RFC 1918 private ranges** are `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`.
* **NAT** translates between private internal IPs and public IPs at the network edge (router, IGW, or NAT Gateway).
* An EC2 instance's OS (`ip addr`) only sees its **private VPC IP**, even when reached via a public **Elastic IP**.
* **Elastic IPs** remain static across EC2 stop/start cycles, whereas standard auto-assigned public IPs change when an instance is stopped.
