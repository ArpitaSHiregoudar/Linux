# VPC Peering

### 1. What is it?
**VPC Peering** is a direct, private network connection between two **VPCs** (**Virtual Private Clouds**, isolated virtual networks inside AWS) that lets instances in both VPCs communicate using private IP addresses as if they were on the same network. Traffic travels strictly over the **AWS private backbone** without passing through the public internet, an **Internet Gateway (IGW)**, a **NAT Gateway**, or a **VPN**.

---

### 2. Why is it needed?
* **No public internet exposure:** Without peering, communicating between two VPCs over public IPs sends traffic out through an **IGW** and across the internet, increasing attack surface and latency.
* **Lower cost and simpler setup:** Unlike setting up an **AWS Site-to-Site VPN** or **AWS Transit Gateway**, VPC Peering has no hourly gateway fee and requires no encryption appliances or extra hardware.
* **Cross-account and cross-region sharing:** Allows separate AWS accounts (e.g., `dev`, `prod`, or `shared-services`) or VPCs in different AWS regions to privately share databases, internal APIs, or monitoring servers.
* **High bandwidth and low latency:** Traffic stays on AWS's internal fiber network with no single point of failure or bandwidth bottleneck.

---

### 3. How does it work?
1. **Verify non-overlapping CIDRs:** Both VPCs must have distinct **CIDR blocks** (IP address ranges, e.g., `10.0.0.0/16` and `10.1.0.0/16`). If IP ranges overlap, AWS rejects the peering connection because routers cannot tell which VPC owns a duplicate IP.
2. **Create a peering request:** The owner of the requester VPC initiates a VPC peering connection (`pcx-...`) targeting the accepter VPC (same or different AWS account/region).
3. **Accept the peering request:** The owner of the accepter VPC explicitly accepts the request; the connection status changes to `Active`.
4. **Update Route Tables in both VPCs:** In each VPC's **Route Table** (the rulebook that tells AWS where to forward network packets), add a route pointing the peer VPC's CIDR block to the peering connection ID (`pcx-...`).
5. **Update Security Groups / NACLs:** Allow inbound and outbound traffic from the peer VPC's CIDR block (or Security Group ID for same-region peering) in the instance **Security Groups** (stateful virtual firewalls) and **Network ACLs**.

---

### 4. Real-world example
Imagine two neighboring office buildings owned by the same company—Building A (Engineering) and Building B (Finance). Instead of employees walking out onto the busy public street (the **public internet**), passing through security checkpoints (**IGW**), and entering the other building's front lobby, the company builds a **private skybridge** directly between the 3rd floors of both buildings.

* **Non-overlapping CIDRs:** Room numbers in Building A are `100–199` and in Building B are `200–299` so internal mail never gets delivered to the wrong building.
* **Non-transitive routing:** Even if Building B also has a skybridge to Building C (HR), Building A cannot walk through Building B to reach Building C—Building A must build its own direct skybridge to Building C.

---

### 5. Technical example

**Scenario:** An Ubuntu EC2 web server (`10.0.1.25`) in `VPC-App` (`10.0.0.0/16`) needs to privately query a PostgreSQL database (`10.1.2.40`) in `VPC-DB` (`10.1.0.0/16`) over port `5432` without using an IGW.

```text
+-----------------------------------+           +-----------------------------------+
|  VPC-App (10.0.0.0/16)            |           |  VPC-DB (10.1.0.0/16)             |
|                                   |           |                                   |
|  +-----------------------------+  |           |  +-----------------------------+  |
|  | Ubuntu EC2 (Nginx / App)    |  |           |  | Ubuntu EC2 (PostgreSQL)     |  |
|  | Private IP: 10.0.1.25       |  |           |  | Private IP: 10.1.2.40:5432  |  |
|  +--------------+--------------+  |           |  +--------------+--------------+  |
|                 |                 |           |                 ^                 |
|                 v                 |           |                 |                 |
|  Route Table (VPC-App):           |           |  Route Table (VPC-DB):            |
|  10.0.0.0/16 -> local             |           |  10.1.0.0/16 -> local             |
|  10.1.0.0/16 -> pcx-0a1b2c3d      +==========>+  10.0.0.0/16 -> pcx-0a1b2c3d      |
+-----------------------------------+  Private  +-----------------------------------+
                                       AWS Link
                                   (No IGW / Internet)
```

From your Windows laptop, SSH into the `VPC-App` Ubuntu EC2 instance (using its bastion/public IP if applicable), then test private connectivity and routing to the database in `VPC-DB`.

#### Command 1: Test TCP reachability to the peered database (`sudo` not required)
```bash
nc -zv 10.1.2.40 5432
```

**Sample Output** (illustrative):
```text
Connection to 10.1.2.40 5432 port [tcp/postgresql] succeeded!
```
* **Important parts:** `10.1.2.40` is the private IP of the database in `VPC-DB`, and `succeeded!` confirms both the VPC peering route table entries (`pcx-...`) and Security Group rules on port `5432` are working.

#### Command 2: Verify packet path stays off the public internet (`sudo` not required)
```bash
traceroute -n 10.1.2.40
```
*(If `traceroute` is not installed on Ubuntu, install it with `sudo apt update && sudo apt install -y traceroute` — `sudo` is required only for package installation.)*

**Sample Output** (illustrative):
```text
traceroute to 10.1.2.40 (10.1.2.40), 30 hops max, 60 byte packets
 1  10.1.2.40  0.412 ms  0.398 ms  0.405 ms
```
* **Important parts:** Only **1 hop** (`10.1.2.40`) appears with sub-millisecond latency (`~0.4 ms`), proving AWS routes VPC-peered traffic directly over the internal backbone without intermediate internet routers or gateways.

---

### 6. Important points
* **Non-overlapping CIDRs are mandatory:** You cannot peer two VPCs with overlapping IP ranges (for example, both using `10.0.0.0/16` or `172.31.0.0/16` default VPCs).
* **Non-transitive routing:** Peering is strictly 1-to-1. If `VPC-A` peers with `VPC-B`, and `VPC-B` peers with `VPC-C`, `VPC-A` **cannot** reach `VPC-C` through `VPC-B`. You must create a direct peering connection between `VPC-A` and `VPC-C` (full mesh).
* **No edge-to-edge routing:** A VPC cannot use a peered VPC's IGW, NAT Gateway, or VPN connection to reach the internet or on-premises networks.
* **Route tables are not automatic:** Accepting a peering connection does **not** route traffic automatically—both VPCs must explicitly add routes pointing to `pcx-...`.
* **Cross-region peering costs:** Same-region peering in the same Availability Zone has no data transfer charge; cross-AZ and cross-region peering incur standard AWS data transfer fees.

| Feature | VPC Peering | AWS Transit Gateway | AWS Site-to-Site VPN |
| :--- | :--- | :--- | :--- |
| **Topology** | 1-to-1 (Non-transitive) | Hub-and-spoke (Transitive) | Encrypted tunnel over internet |
| **Overlapping CIDRs** | Not allowed | Not allowed (without NAT) | Allowed only with NAT |
| **Hourly Cost** | Free (pay only cross-AZ/region data) | Hourly per-attachment fee + data | Hourly VPN fee + data |
| **Best Use Case** | Small number of VPCs (2–5) | Many VPCs + on-premises routing | Connecting on-prem data center to AWS |

---

### 7. DevOps relevance
* **Environment isolation in AWS:** DevOps teams separate `shared-services` (Jenkins/GitHub Actions self-hosted runners, Prometheus, Grafana, Nexus/ECR caches) into one VPC and peer it with `dev` and `staging` VPCs so runners deploy privately without exposing SSH or Kubernetes API ports to the internet.
* **Docker & private registries:** EC2 hosts running Docker containers in `VPC-App` pull images from a private container registry hosted in `VPC-Shared` over private IPs, avoiding NAT Gateway data processing charges.
* **Kubernetes (EKS) & microservices:** An EKS cluster in one VPC peers with a managed RDS or self-managed database VPC so pods connect directly over private IPs without routing database queries through public endpoints.
* **Terraform / IaC pitfalls:** Always design a company-wide **IPAM** (IP Address Management) CIDR plan before provisioning VPCs (`10.10.0.0/16` for Dev, `10.20.0.0/16` for Prod) so future VPC Peering never fails due to overlapping default `172.31.0.0/16` CIDRs.

---

### 8. Quick revision
* **VPC Peering** connects two VPCs directly over AWS's private backbone using private IPs—no internet, IGW, or VPN needed.
* **Non-overlapping CIDRs** are strictly required; default VPCs (`172.31.0.0/16`) cannot be peered together.
* **Non-transitive routing** means `A <-> B` and `B <-> C` does **not** allow `A <-> C`.
* **Both sides must configure:** Peering requires request acceptance, Route Table entries (`pcx-...`) in **both** VPCs, and Security Group rules allowing the peer CIDR.
* **Scaling rule of thumb:** Use VPC Peering for a few VPCs; switch to **AWS Transit Gateway** when full-mesh peering becomes hard to manage.
