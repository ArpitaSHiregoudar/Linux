# NAT Gateway

### 1. What is it?
A **NAT Gateway (Network Address Translation Gateway)** is a managed AWS networking service that sits inside a **public subnet** (a subnet with a route to an Internet Gateway) and lets resources in a **private subnet** (a subnet with no direct internet route) reach the internet. It translates private IP addresses to a single **Elastic IP** (a static public IPv4 address in AWS) for outbound requests, while blocking unsolicited inbound connections from the internet.

### 2. Why is it needed?
* **Secure OS & package updates:** Private EC2 instances (such as backend app servers or databases) need outbound internet access to run `apt update`, download security patches, or pull Docker images from Docker Hub or Amazon ECR.
* **Zero inbound exposure:** Giving those instances public IPs and using an Internet Gateway (IGW) would expose them directly to internet scanners and attacks. A NAT Gateway keeps them unreachable from the outside.
* **No manual maintenance:** Unlike self-managed NAT instances (regular EC2 machines running iptables), an AWS NAT Gateway is fully managed, scales automatically (up to 100 Gbps), and requires no OS patching.
* **Third-party API & webhook calls:** Private backend services often need to call external APIs (e.g., Stripe, Slack, GitHub) without accepting incoming internet traffic.

### 3. How does it work?
1. **Placement & EIP:** You deploy the NAT Gateway in a **public subnet** and attach an **Elastic IP (EIP)** to it. The public subnet's route table sends `0.0.0.0/0` (all internet-bound traffic) to the **Internet Gateway (IGW)**.
2. **Private Route Table:** You update the **private subnet's route table** so that `0.0.0.0/0` points to the **NAT Gateway ID** (`nat-xxxxxxxx`).
3. **Outbound Request (SNAT):** When a private EC2 instance (e.g., `10.0.1.25`) runs `apt update`, the packet goes to the NAT Gateway. The NAT Gateway replaces the source private IP with its own public Elastic IP (`54.x.x.10`) using **Source NAT (SNAT)** and records the connection in a state table.
4. **Internet Delivery:** The NAT Gateway forwards the packet through the IGW to the Ubuntu repository or Docker Hub.
5. **Return Traffic:** The external server replies to the Elastic IP (`54.x.x.10`). The NAT Gateway checks its state table, swaps the destination back to `10.0.1.25`, and delivers the response to the private instance.
6. **Inbound Blocking:** If an unknown external host tries to initiate a brand-new connection to `54.x.x.10`, there is no matching entry in the NAT Gateway's state table, so the packet is silently dropped.

### 4. Real-world example
Think of a **company office receptionist / mailroom**:
* Employees sit in secure internal rooms (private subnet) with no public street-facing doors.
* When an employee orders a software package or sends a letter outside, the mailroom (NAT Gateway) puts the **company's main street address** (Elastic IP) on the return label and tracks who sent what.
* When the delivery arrives at the street address, the mailroom checks its logbook and routes the package to the right employee.
* If a random stranger walks up to the front desk asking to wander into internal offices without an employee having initiated contact, the receptionist turns them away.

### 5. Technical example

#### Architecture Diagram (AWS VPC)

```text
+-------------------------------------------------------------------+
| AWS VPC (10.0.0.0/16)                                             |
|                                                                   |
|  +---------------------------+     +---------------------------+  |
|  | Private Subnet            |     | Public Subnet             |  |
|  | 10.0.1.0/24               |     | 10.0.0.0/24               |  |
|  |                           |     |                           |  |
|  | +-----------------------+ |     | +-----------------------+ |  |
|  | | Ubuntu EC2 (App/DB)   | |     | | NAT Gateway           | |  |
|  | | Private IP: 10.0.1.25 |-+---->| | Elastic IP: 54.x.x.10 | |  |
|  | | (No Public IP)        | |     | +-----------+-----------+ |  |
|  | +-----------------------+ |     |             |             |  |
|  |                           |     +-------------|-------------+  |
|  | Route Table (Private):    |                   |                |
|  | 10.0.0.0/16 -> local      |                   v                |
|  | 0.0.0.0/0   -> nat-0a1b2c |     +---------------------------+  |
|  +---------------------------+     | Internet Gateway (IGW)    |  |
|                                    +-------------+-------------+  |
+--------------------------------------------------|----------------+
                                                   |
                                                   v
                                        Internet (apt / Docker Hub)
```

#### Testing from a Private Ubuntu EC2 Instance

*(Connected via SSH through a Bastion Host in the public subnet or AWS SSM Session Manager from your Windows laptop.)*

**1. Check the instance's private IP (no `sudo` needed):**

```bash
ip -4 addr show eth0
```

**Sample Output (illustrative):**
```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
    inet 10.0.1.25/24 metric 100 brd 10.0.1.255 scope global dynamic eth0
       valid_lft 2841sec preferred_lft 2841sec
```
* **Important parts:** `10.0.1.25/24` confirms the EC2 instance only has a private VPC IP address and no public IP attached to `eth0`.

**2. Check what public IP external services see (no `sudo` needed):**

```bash
curl -s https://checkip.amazonaws.com
```

**Sample Output (illustrative):**
```text
54.x.x.10
```
* **Important parts:** Even though the EC2 instance only has `10.0.1.25`, the internet sees `54.x.x.10` — the **Elastic IP** attached to the NAT Gateway.

**3. Run `sudo apt update` (`sudo` required for system package cache) and pull a Docker image (`sudo` needed unless user is in the `docker` group):**

```bash
sudo apt update
docker pull nginx:alpine
```

**Sample Output (illustrative):**
```text
Hit:1 http://ap-south-1.ec2.archive.ubuntu.com/ubuntu noble InRelease
Get:2 http://security.ubuntu.com/ubuntu noble-security InRelease [126 kB]
Fetched 126 kB in 1s (112 kB/s)
Reading package lists... Done
Building dependency tree... Done
All packages are up to date.

alpine: Pulling from library/nginx
Digest: sha256:4c2e1...
Status: Downloaded newer image for nginx:alpine
```
* **Important parts:** Both `apt` (HTTP/HTTPS to Ubuntu repositories) and `docker pull` (HTTPS to Docker Hub) succeed seamlessly through the NAT Gateway without exposing SSH (`22`) or any app port to the internet.

### 6. Important points
* **Must live in a public subnet:** Placing a NAT Gateway in a private subnet will fail because it needs a route to an Internet Gateway to reach the internet.
* **Regional vs. Zonal:** A NAT Gateway is tied to a single Availability Zone (AZ). For production high availability, deploy **one NAT Gateway per AZ** and point each AZ's private subnet route table to the NAT Gateway in the same AZ (also avoids cross-AZ data transfer charges).
* **Security Groups don't apply to NAT Gateways:** You cannot attach a Security Group directly to an AWS NAT Gateway. Control outbound traffic using the **private instance's Security Group** or **Network ACLs (NACLs)**.
* **Cost awareness:** NAT Gateways charge **per hour** plus **per GB of data processed**. Pulling massive Docker images or downloading large S3 datasets through a NAT Gateway can get expensive—use **VPC Gateway Endpoints** (free) for S3 and DynamoDB traffic instead.

#### NAT Gateway vs. Internet Gateway (IGW)

| Feature | Internet Gateway (IGW) | NAT Gateway |
| :--- | :--- | :--- |
| **Direction** | Bidirectional (Outbound + Inbound) | Outbound-initiated only (blocks unsolicited inbound) |
| **Target Subnet** | Public Subnets | Private Subnets (deployed *inside* a Public Subnet) |
| **Instance IP Needed** | Public IP / Elastic IP on the EC2 | Private IP only on the EC2; 1 EIP on the NAT Gateway |
| **Primary Use Case** | Load Balancers (ALB), Bastion Hosts, public web servers | App servers, worker nodes, private databases |

### 7. DevOps relevance
* **Linux Administration:** Keeps Ubuntu/RHEL servers patched (`apt upgrade`, `dnf update`) and able to download GPG keys or monitoring agents (Datadog, CloudWatch, Prometheus node exporter) safely inside private networks.
* **AWS & Infrastructure as Code (Terraform):** Standard 3-tier VPC architectures create public subnets (ALB + NAT Gateway) and private subnets (EC2/ECS/RDS). You also pair NAT Gateways with **S3/ECR VPC Endpoints** to cut NAT data processing bills during heavy container pulls.
* **Docker & Kubernetes (EKS):** Private EKS worker nodes use a NAT Gateway to pull container images from public registries (Docker Hub, `ghcr.io`, `quay.io`) and communicate with external OAuth/webhook services without exposing worker node IPs.
* **CI/CD & Security:** Self-hosted GitHub Actions runners placed in private subnets use a NAT Gateway to fetch dependencies (`npm`, `pip`, `apt`, Docker base images) and push build artifacts while staying completely invisible to inbound internet traffic (and giving external APIs a single allowlistable Elastic IP).

### 8. Quick revision
* A **NAT Gateway** enables **outbound-only** internet access for private subnet instances while blocking unsolicited inbound connections.
* Deploy it in a **public subnet** with an **Elastic IP**, and route `0.0.0.0/0` from the **private subnet's route table** to the NAT Gateway.
* Essential for private EC2/EKS nodes running `apt update`, `docker pull`, or calling external APIs without public IPs.
* Use **one NAT Gateway per Availability Zone** for high availability, and use **VPC Endpoints** for S3/DynamoDB/ECR to reduce NAT data-transfer costs.
