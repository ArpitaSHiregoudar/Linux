# AWS Route Tables

### 1. What is it?
An **AWS Route Table** is a set of rules (called **routes**) inside an **AWS VPC** (Virtual Private Cloud — your isolated private network in AWS) that decides where network traffic from a subnet is directed. Each rule matches a destination IP range (**CIDR block**, such as `10.0.0.0/16` or `0.0.0.0/0`) and sends matching packets to a specific **target** (such as `local`, an Internet Gateway, or a NAT Gateway).

---

### 2. Why is it needed?
Without route tables, instances inside a VPC would not know how to reach other subnets, the internet, or on-premises networks.

- **Traffic direction:** Determines whether packets stay inside the VPC or leave through a gateway.
- **Public vs. private subnet separation:** A subnet becomes "public" only when its route table sends `0.0.0.0/0` (all external traffic) to an **Internet Gateway (IGW)**; otherwise, it stays private.
- **Controlled outbound paths:** Routes private subnet traffic through a **NAT Gateway** (so servers can download Ubuntu updates without exposing themselves to inbound internet connections).
- **Safe default isolation:** Prevents accidental internet exposure by letting you assign strict custom route tables per subnet instead of sharing one open table everywhere.

---

### 3. How does it work?
1. **Default Main Route Table creation:** When you create a VPC (e.g., `10.0.0.0/16`), AWS automatically creates a **Main Route Table** containing one mandatory **local route** (`10.0.0.0/16 -> local`). You cannot delete this local route.
2. **Subnet Association:** Every subnet in the VPC must be associated with exactly **one** route table at a time (one route table can serve multiple subnets).
   - If you do not explicitly associate a subnet with a route table, it **implicitly** uses the VPC's Main Route Table.
3. **Packet Evaluation (Longest Prefix Match):** When an EC2 instance sends a packet, the VPC router checks the destination IP against the subnet's associated route table using **longest prefix match** (most specific CIDR wins):
   - `/32` beats `/24`, `/24` beats `/16`, and `/16` beats `/0` (`0.0.0.0/0`).
   - Because `10.0.0.0/16` is more specific than `0.0.0.0/0`, VPC-internal traffic **always** matches the `local` route first instead of leaving to the internet.
4. **Target Forwarding:** Once the best matching route is chosen, AWS forwards the packet to that route's **target** (`local` for another subnet in the same VPC, `igw-...` for the Internet Gateway, `nat-...` for a NAT Gateway, etc.).
5. **Custom Route Tables for Safety:** Best practice is to leave the Main Route Table private (only `local` or private routes) and create **Custom Route Tables** explicitly associated with public or specialized subnets.

---

### 4. Real-world example
Think of an office building's **mailroom directory**:
- Any letter addressed to another floor inside the building (`10.0.0.0/16 -> local`) stays inside and goes straight via internal elevators—it never leaves the building.
- Any letter addressed anywhere outside (`0.0.0.0/0`) goes to the front desk (`igw-...` for direct public mail, or `nat-...` for outgoing-only courier).
- Each department (subnet) follows one specific mailroom rule sheet (route table): if a department doesn't have its own custom sheet, it automatically follows the building's default sheet (Main Route Table).

---

### 5. Technical example
Suppose you have a VPC (`10.0.0.0/16`) with two subnets:
- **Public Subnet (`10.0.1.0/24`)** running an Ubuntu EC2 instance with **Nginx** (reachable from your Windows laptop via SSH/HTTP).
- **Private Subnet (`10.0.2.0/24`)** running a backend database/API EC2 instance.

```text
                        AWS VPC (10.0.0.0/16)
  +---------------------------------------------------------------+
  |                                                               |
  |  [Public Subnet: 10.0.1.0/24]   [Private Subnet: 10.0.2.0/24] |
  |   Ubuntu EC2 (Nginx: 10.0.1.10)  Backend EC2 (10.0.2.20)      |
  |            |                              |                   |
  |   Custom Route Table (Public)    Main Route Table (Private)   |
  |   - 10.0.0.0/16 -> local         - 10.0.0.0/16 -> local       |
  |   - 0.0.0.0/0   -> igw-0abc123   - 0.0.0.0/0   -> nat-0def456 |
  |            |                              |                   |
  +------------|------------------------------|-------------------+
               v                              v
      [Internet Gateway]                [NAT Gateway]
               ^                              |
               | (SSH from Windows / HTTP)    v (Outbound apt update only)
        Your Windows Laptop            Public Internet
```

On the **Ubuntu EC2 instance** (`10.0.1.10`), you can inspect its OS routing table and test connectivity to the private EC2 (`10.0.2.20`) and external internet. Neither command requires `sudo`:

```bash
ip route show
```

**Sample Output** (illustrative):
```text
default via 10.0.1.1 dev ens5 proto dhcp src 10.0.1.10 metric 100
10.0.1.0/24 dev ens5 proto kernel scope link src 10.0.1.10 metric 100
10.0.1.1 dev ens5 proto dhcp scope link src 10.0.1.10 metric 100
```

**Explanation of output:**
- `default via 10.0.1.1 dev ens5`: The Linux kernel sends all non-local traffic (`0.0.0.0/0`) to `10.0.1.1` (AWS's reserved VPC router IP, which is always the `.1` address of the subnet). AWS's **Route Table** then decides whether to route that packet via `local`, `igw-0abc123`, or `nat-0def456`.
- `10.0.1.0/24 dev ens5`: Traffic to instances inside the same subnet goes directly on interface `ens5`.

You can also inspect the AWS Route Table from your terminal using AWS CLI (if configured with read permissions; no `sudo` needed):

```bash
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=vpc-0123456789abcdef0" --output table
```

**Sample Output** (illustrative):
```text
-----------------------------------------------------------------
|                      DescribeRouteTables                      |
+--------------------+------------------+-----------------------+
|  DestinationCidr   |     Target       |         State         |
+--------------------+------------------+-----------------------+
|  10.0.0.0/16       |  local           |  active               |
|  0.0.0.0/0         |  igw-0abc123     |  active               |
+--------------------+------------------+-----------------------+
```

**Explanation of output:**
- `10.0.0.0/16 -> local`: Keeps all traffic between `10.0.1.10` (Nginx) and `10.0.2.20` (Backend) inside the VPC.
- `0.0.0.0/0 -> igw-0abc123`: Allows SSH from your Windows laptop and outbound/inbound web traffic through the Internet Gateway.
- If `State` shows `blackhole`, the target (e.g., a deleted NAT Gateway or VPC peering connection) no longer exists and traffic matching that route is dropped.

---

### 6. Important points

#### Local Route vs. `0.0.0.0/0` Target
| Feature | `local` Route (e.g., `10.0.0.0/16 -> local`) | `0.0.0.0/0` Route (Default Route) |
| :--- | :--- | :--- |
| **Scope** | Traffic staying inside the same VPC | All traffic going outside the VPC (Internet / external) |
| **Target** | Always `local` (built-in VPC router) | `igw-...` (Public), `nat-...` (Private outbound), or Transit/VPN |
| **Priority** | Higher priority (more specific prefix like `/16`) | Lowest priority (`/0` — fallback only when no specific route matches) |
| **Editable?** | Cannot be modified or deleted | Optional; fully controlled by you |

#### Main Route Table vs. Custom Route Table
| Feature | Main Route Table | Custom Route Table |
| :--- | :--- | :--- |
| **Creation** | Created automatically with every VPC | Created manually by you (or Terraform/CloudFormation) |
| **Subnet Association** | Automatically (implicitly) used by any subnet without an explicit association | Must be explicitly associated with specific subnets |
| **Deletion** | Cannot be deleted | Can be deleted once no subnets are associated with it |
| **Best Practice** | Keep **private** (no `igw-` route) so new subnets are secure by default | Create separate custom tables for public, private, and database tiers |

**Key rules to remember:**
- **One route table per subnet:** A subnet can only attach to **one** route table, but one route table can attach to **many** subnets.
- **Public subnet = IGW route + Public IP:** Having `0.0.0.0/0 -> igw-...` alone is not enough if the EC2 instance has no public IPv4/Elastic IP (or if Security Groups/NACLs block the port).
- **Asymmetric routing break:** If an instance in a subnet with `0.0.0.0/0 -> nat-...` gets a public IP and receives traffic from an IGW, return traffic goes to the NAT Gateway and the connection breaks. Never mix public IPs into private route tables.
- **`blackhole` state:** Always check route status after deleting a NAT Gateway or peering connection—a `blackhole` route silently drops packets.

---

### 7. DevOps relevance
- **AWS & Terraform/IaC:** Every production VPC setup (Terraform `aws_route_table` and `aws_route_table_association`) explicitly separates public and private custom route tables across Availability Zones (often giving each AZ its own private route table pointing to that AZ's NAT Gateway for high availability).
- **Linux Administration:** Knowing that Linux `ip route` sends everything to `.1` (`10.0.1.1`) helps you avoid wasting time debugging OS routes when the real problem is a missing AWS route table entry or `blackhole` target.
- **Docker & Kubernetes (EKS):** Worker nodes run inside VPC subnets; if private EKS worker nodes cannot pull container images from Docker Hub/ECR, the first check is whether their subnet's route table has `0.0.0.0/0 -> nat-...` (or a VPC Endpoint route).
- **CI/CD (GitHub Actions):** Self-hosted GitHub Actions runners placed in private subnets rely on the subnet's route table (`0.0.0.0/0 -> nat-...`) to reach `github.com` and package registries while staying unreachable from inbound internet scans.

---

### 8. Quick revision
- **Local route (`VPC CIDR -> local`)** keeps intra-VPC traffic inside AWS and always beats `0.0.0.0/0` due to **longest prefix match**.
- **`0.0.0.0/0`** is the catch-all default route: point it to an **Internet Gateway (`igw-`)** for public subnets or a **NAT Gateway (`nat-`)** for private outbound access.
- Every subnet maps to **exactly one** route table; unassociated subnets fall back to the **Main Route Table**.
- Best practice: keep the **Main Route Table private** and use **Custom Route Tables** with explicit subnet associations for public subnets.
- If traffic drops unexpectedly in AWS, check `ip route` on Linux first, then inspect the subnet's AWS Route Table for missing routes or `blackhole` targets.
