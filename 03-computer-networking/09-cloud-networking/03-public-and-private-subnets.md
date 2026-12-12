# Public and Private Subnets

### 1. What is it?
A **subnet** (subnetwork) is a smaller IP address range carved out of an **AWS VPC** (Virtual Private Cloud—your isolated virtual network in AWS). A **public subnet** has a **route table** (traffic ruleset) that sends internet-bound traffic (`0.0.0.0/0`) directly to an **Internet Gateway (IGW)**, making resources reachable from the internet. A **private subnet** has no direct route to an IGW, so its instances cannot receive direct inbound connections from the internet and instead reach the internet outbound through a **NAT Gateway** (Network Address Translation device).

### 2. Why is it needed?
- **Protect sensitive workloads (defense in depth):** Databases (PostgreSQL, MySQL, Redis) and internal backend APIs do not need direct public access. Keeping them in private subnets blocks internet attackers from even reaching their ports.
- **Expose only what must be public:** Web servers, reverse proxies (like Nginx), and Load Balancers need to accept user traffic from the internet, so they belong in public subnets (or Load Balancers in public subnets forwarding to app servers in private subnets).
- **Reduce blast radius:** If a public-facing web server is compromised, Security Groups and subnet isolation limit lateral movement to backend services and databases.
- **Clean network architecture:** Separating public entry points from private data/processing layers makes firewall rules, routing, and compliance audits (like PCI-DSS or HIPAA) much simpler.

### 3. How does it work?
1. **Create a VPC** with a broad CIDR block (for example, `10.0.0.0/16`) and attach an **Internet Gateway (IGW)** to it.
2. **Split the VPC into subnets**, such as `10.0.1.0/24` (Public) and `10.0.2.0/24` (Private).
3. **Configure the Public Route Table:** Add a route `0.0.0.0/0 -> igw-xxxx` and associate it with the public subnet. Instances here get a **public IP** (or Elastic IP) and can talk directly to the internet both inbound and outbound.
4. **Place a NAT Gateway in the Public Subnet:** Assign it an **Elastic IP** (static public IP) so it can send outbound traffic to the internet on behalf of private instances.
5. **Configure the Private Route Table:** Add a route `0.0.0.0/0 -> nat-xxxx` (not the IGW) and associate it with the private subnet.
6. **Traffic flow:**
   - A user on the internet connects to the **Nginx web server** in the public subnet (ports 80/443).
   - The web server forwards API/DB requests internally over the VPC (`10.0.x.x`) to the **backend/database** in the private subnet.
   - When the private database/backend needs OS updates (`apt update`), its outbound request goes through the **NAT Gateway**, which hides its private IP and blocks unsolicited inbound connections.

### 4. Real-world example
Think of a **bank branch**:
- **Public Subnet = The Lobby:** Customers walk in from the street to speak with tellers or use ATMs. Security guards (Security Groups) check who enters, and tellers sit behind glass.
- **Private Subnet = The Vault and Back Office:** Customers can never walk directly into the vault from the street. Only authorized tellers from the lobby can pass requests to the back office through a secure internal door. If a clerk in the back office needs an outside delivery, it goes through a guarded service desk (NAT Gateway) that only allows approved outgoing requests and never lets strangers walk straight in.

### 5. Technical example

#### Architecture Diagram: Web Server (Public) + Database (Private)
```text
                        Internet (Users & Updates)
                                    |
                          [ Internet Gateway ]
                                    |
+-------------------------------------------------------------------+
| AWS VPC (10.0.0.0/16)                                             |
|                                                                   |
|  +-----------------------------+   +---------------------------+  |
|  | Public Subnet               |   | Private Subnet            |  |
|  | 10.0.1.0/24                 |   | 10.0.2.0/24               |  |
|  | Route: 0.0.0.0/0 -> IGW     |   | Route: 0.0.0.0/0 -> NAT   |  |
|  |                             |   |                           |  |
|  |  +-----------------------+  |   |  +---------------------+  |  |
|  |  | Nginx Web Server EC2  |-------->| PostgreSQL DB EC2   |  |  |
|  |  | Private: 10.0.1.10    |  |   |  | Private: 10.0.2.25  |  |  |
|  |  | Public:  54.210.x.x   |  |   |  | Public:  None       |  |  |
|  |  +-----------------------+  |   |  +---------------------+  |  |
|  |                             |   |                           |  |
|  |  +-----------------------+  |   |                           |  |
|  |  | NAT Gateway           |<--------- Outbound apt updates   |  |
|  |  | Elastic IP: 3.95.x.x  |  |   |                           |  |
|  |  +-----------------------+  |   |                           |  |
|  +-----------------------------+   +---------------------------+  |
+-------------------------------------------------------------------+
```

#### Step 1: SSH from your Windows laptop to the Public EC2 instance
From Windows PowerShell (no `sudo` needed on Windows):
```powershell
ssh -i C:\keys\my-ec2-key.pem ubuntu@54.210.12.34
```
From the public EC2 instance (acting as a jump/bastion host or web server), inspect its network interface and routing using `ip` (no `sudo` needed for read-only inspection):
```bash
ip addr show eth0
ip route
```
**Sample Output:**
```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    inet 10.0.1.10/24 brd 10.0.1.255 scope global dynamic eth0

default via 10.0.1.1 dev eth0 proto dhcp src 10.0.1.10 metric 100
10.0.1.0/24 dev eth0 proto kernel scope link src 10.0.1.10
```
- `inet 10.0.1.10/24`: The instance's private IP inside the public subnet (`10.0.1.0/24`). AWS maps its public IP (`54.210.12.34`) at the Internet Gateway.
- `default via 10.0.1.1`: The VPC router (`10.0.1.1`) forwards `0.0.0.0/0` traffic according to the public subnet's route table (to the IGW).

#### Step 2: Test connectivity to the Private Database EC2 (`10.0.2.25`)
From the public Nginx EC2, check that PostgreSQL port `5432` on the private subnet host is reachable internally (no `sudo` needed):
```bash
nc -zv 10.0.2.25 5432
```
**Sample Output:**
```text
Connection to 10.0.2.25 5432 port [tcp/postgresql] succeeded!
```
- `10.0.2.25`: Private IP in the private subnet (`10.0.2.0/24`).
- `succeeded!`: Confirms the VPC local route (`10.0.0.0/16 -> local`) and Security Group allow the public web server to talk to the private DB over internal IPs.

#### Step 3: Verify outbound internet access from the Private EC2 (via NAT Gateway)
Inside the private EC2 (`10.0.2.25`), check its public-facing outbound IP using `curl` (no `sudo` needed; `sudo` is only needed if you run `sudo apt update` to install packages):
```bash
curl -s https://checkip.amazonaws.com
```
**Sample Output:**
```text
3.95.88.14
```
- `3.95.88.14`: This is the **NAT Gateway's Elastic IP**, proving the private instance has no public IP of its own, yet can still download OS security patches and packages outbound.

### 6. Important points
- **What makes a subnet "public" or "private" in AWS?** It is NOT the subnet name or CIDR block—it is strictly whether its **Route Table** has a default route (`0.0.0.0/0`) pointing to an **Internet Gateway (IGW)**.
- **NAT Gateway placement:** Always deploy the NAT Gateway inside a **public subnet**, then point the **private subnet's** route table (`0.0.0.0/0`) to that NAT Gateway.
- **High Availability:** In production, create public and private subnets in at least **two Availability Zones (AZs)**, with one NAT Gateway per AZ so one AZ outage does not break private outbound access in another.
- **Best practice for web apps:** Even better than putting EC2 web servers in public subnets is putting an **Application Load Balancer (ALB)** in the public subnet and keeping **both** web/app servers and databases in private subnets.

| Feature | Public Subnet | Private Subnet |
| :--- | :--- | :--- |
| **Route to `0.0.0.0/0`** | Points to Internet Gateway (IGW) | None, or points to NAT Gateway |
| **Public IP assigned?** | Usually yes (or Elastic IP) | No |
| **Inbound from internet** | Allowed (if Security Group permits) | Blocked (cannot be reached directly) |
| **Outbound to internet** | Direct via IGW | Only via NAT Gateway (if configured) |
| **Typical workloads** | ALB, Bastion host, NAT Gateway, public Nginx | Databases (RDS/PostgreSQL), backend APIs, caches |

### 7. DevOps relevance
- **AWS & Terraform/IaC:** Every production VPC module (e.g., `terraform-aws-modules/vpc/aws`) explicitly takes `public_subnets` and `private_subnets` lists and provisions IGW + NAT Gateways automatically.
- **Linux Administration:** Engineers SSH into a **Bastion host** (or use **AWS SSM Session Manager**, which needs no public IP or open SSH port at all) to administer Linux servers sitting in private subnets.
- **Kubernetes (EKS):** Worker nodes running application pods and databases are placed in **private subnets**, while AWS Load Balancer Controller provisions public-facing ALBs/NLBs in **public subnets**.
- **Docker & CI/CD:** Self-hosted GitHub Actions runners are commonly placed in private subnets so they can reach internal databases/registries over private IPs while pulling external Docker images outbound through a NAT Gateway.

### 8. Quick revision
- **Public subnet** = route table sends `0.0.0.0/0` to an **Internet Gateway (IGW)**; used for public entry points (ALBs, NAT Gateways, public web servers).
- **Private subnet** = no direct route to an IGW; used for backend servers and databases to block unsolicited internet traffic.
- **NAT Gateway** lives in a **public subnet** and gives **private subnet** instances outbound-only internet access (e.g., `sudo apt update`).
- **Local VPC traffic** (`10.0.0.0/16 -> local`) always allows public and private subnets in the same VPC to communicate privately (controlled by Security Groups and NACLs).
- **Interview rule of thumb:** Put the load balancer/entry point in public subnets; keep app servers, containers, and databases in private subnets.
