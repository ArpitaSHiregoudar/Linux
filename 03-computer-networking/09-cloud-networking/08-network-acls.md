# Network ACLs (NACLs)

### 1. What is it?
A **Network ACL (Network Access Control List)** is a virtual, **stateless** firewall that controls inbound and outbound traffic at the **subnet** level inside an AWS VPC (Virtual Private Cloud). Unlike stateful firewalls, a NACL does not remember previous connections—every packet entering or leaving a subnet is checked independently against numbered rules that explicitly **allow** or **deny** traffic.

### 2. Why is it needed?
- **Explicitly block malicious traffic:** Security Groups only support `ALLOW` rules, so you cannot blacklist a specific attacker IP with them. NACLs support explicit `DENY` rules.
- **Subnet-wide protection (Defense in Depth):** Acts as an outer perimeter for an entire subnet, protecting all EC2 instances inside it even if someone misconfigures an instance's Security Group.
- **Enforce compliance guardrails:** Prevents risky protocols (such as Telnet on port `23` or unencrypted database access) from ever entering or leaving sensitive subnets like database tiers.
- **Emergency incident response:** Lets DevOps engineers immediately drop traffic from an abusive IP or CIDR block across dozens of servers using a single low-numbered rule.

### 3. How does it work?
1. A packet arrives at (inbound) or tries to leave (outbound) an AWS subnet.
2. AWS locates the NACL attached to that subnet (every subnet must be associated with exactly one NACL).
3. Rules are evaluated in **ascending order by rule number** (lowest number first, e.g., `50`, then `100`, then `110`).
4. Evaluation **stops immediately at the first matching rule**, and its action (`ALLOW` or `DENY`) is applied.
5. If no numbered rule matches, traffic hits the final catch-all rule (`*`) and is **denied** by default.
6. Because NACLs are **stateless**, allowing an inbound request does **not** automatically allow the response—outbound rules must also explicitly allow the **ephemeral return ports** (and vice versa for outbound-initiated traffic).

### 4. Real-world example
Think of a NACL as the **main security gates (Entry Gate and Exit Gate) of a gated apartment complex**, while a Security Group is the **lock and guard at each individual apartment door**:
- If a troublemaker's name is at the top of the blacklist (`Rule #50: DENY`), the gate guard turns them away immediately without checking the rest of the list.
- Even after the Entry Gate guard lets a delivery driver inside, the Exit Gate guard has **no memory** of them entering—the Exit Gate checks its own outbound list before letting the driver back out onto the road.

### 5. Technical example
Suppose you have an **Ubuntu EC2 instance** (`10.0.1.25`) running **Nginx** (`80/TCP`) and **SSH** (`22/TCP`) inside a public AWS VPC subnet (`10.0.1.0/24`). You connect from your **Windows laptop** (`203.0.113.10`) while blocking a brute-force scanner (`198.51.100.45`).

```text
Windows Laptop (203.0.113.10)
   |  Src Port: 54321 (ephemeral)  -->  Dst Port: 22 (SSH) or 80 (HTTP)
   v
+-------------------------------------------------------------------+
|  AWS Public Subnet (10.0.1.0/24)  <-- NACL acts here (Stateless)  |
|                                                                   |
|  Inbound Rules:                                                   |
|   #50   DENY   198.51.100.45/32  TCP 22     (Block scanner first) |
|   #100  ALLOW  203.0.113.10/32   TCP 22     (Your SSH)            |
|   #110  ALLOW  0.0.0.0/0         TCP 80     (Public HTTP)         |
|   #120  ALLOW  0.0.0.0/0         TCP 1024-65535 (Return for apt)  |
|   *     DENY   0.0.0.0/0         ALL                              |
|                                                                   |
|  Outbound Rules:                                                  |
|   #100  ALLOW  0.0.0.0/0         TCP 1024-65535 (Ephemeral reply) |
|   #110  ALLOW  0.0.0.0/0         TCP 443        (EC2 apt/HTTPS)   |
|   *     DENY   0.0.0.0/0         ALL                              |
|                                                                   |
|     +---------------------------------------------------------+   |
|     | Security Group (Stateful) -> Ubuntu EC2 (10.0.1.25)     |   |
|     |   Listening: sshd (:22), nginx (:80)                    |   |
|     +---------------------------------------------------------+   |
+-------------------------------------------------------------------+
```

#### Inspecting the NACL and verifying on Ubuntu EC2
1. **Check the NACL rules from your terminal (requires AWS CLI configured; `sudo` is not needed):**

```bash
aws ec2 describe-network-acls --filters "Name=association.subnet-id,Values=subnet-0abc12345def67890"
```

**Sample Output** (illustrative, trimmed for clarity):
```json
{
  "NetworkAcls": [
    {
      "NetworkAclId": "acl-0123456789abcdef0",
      "Entries": [
        { "RuleNumber": 50,  "Protocol": "6", "RuleAction": "deny",  "Egress": false, "CidrBlock": "198.51.100.45/32", "PortRange": { "From": 22, "To": 22 } },
        { "RuleNumber": 100, "Protocol": "6", "RuleAction": "allow", "Egress": false, "CidrBlock": "203.0.113.10/32",  "PortRange": { "From": 22, "To": 22 } },
        { "RuleNumber": 100, "Protocol": "6", "RuleAction": "allow", "Egress": true,  "CidrBlock": "0.0.0.0/0",        "PortRange": { "From": 1024, "To": 65535 } }
      ]
    }
  ]
}
```
- `Protocol: "6"`: IANA protocol number for **TCP**.
- `Egress: false`: **Inbound** rule; `Egress: true`: **Outbound** rule.
- `RuleNumber: 50` vs `100`: `198.51.100.45/32` is blocked at rule `50` before reaching any broader allow rules.
- `PortRange: 1024–65535` (`Egress: true`): Lets the EC2 instance send replies back to the client's random **ephemeral port** (e.g., `54321` on your Windows laptop).

2. **Verify on the Ubuntu EC2 instance that services are actually listening (`sudo` is needed to view process names/PIDs owned by root):**

```bash
sudo ss -tlnp
```

**Sample Output** (illustrative):
```text
State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
LISTEN  0       511     0.0.0.0:80           0.0.0.0:*          users:(("nginx",pid=1142,fd=6))
LISTEN  0       128     0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=891,fd=3))
```
- `LISTEN` on `0.0.0.0:80` and `0.0.0.0:22`: Confirms Nginx and SSH are running and accepting traffic. If your Windows laptop still hangs when running `ssh` or `curl`, the most common NACL culprit is a missing outbound ephemeral port rule (`1024–65535`).

### 6. Important points

#### Security Groups vs Network ACLs

| Feature | Security Group (SG) | Network ACL (NACL) |
| :--- | :--- | :--- |
| **Scope / Level** | Instance / Network Interface (ENI) level | Subnet level (applies to all resources in the subnet) |
| **Statefulness** | **Stateful** (return traffic is automatically allowed) | **Stateless** (return traffic must be explicitly allowed) |
| **Rule Types** | **Allow** rules only (cannot explicitly deny an IP) | Both **Allow** and **Deny** rules |
| **Rule Evaluation** | **All rules** are evaluated before deciding | Evaluated **in numerical order** (lowest first; stops at first match) |
| **Default Rules (Custom)** | Denies all inbound; allows all outbound | Denies all inbound and all outbound until rules are added |
| **Default Rules (VPC Default)** | Allows traffic from itself inbound; all outbound | Allows all inbound and all outbound (`Rule #100`) |
| **Ephemeral Return Ports** | Handled automatically | Must be explicitly configured (`1024–65535`) |
| **Attachment** | Optional/multiple SGs per ENI (up to 5 by default) | Mandatory—1 NACL per subnet (1 NACL can cover many subnets) |

- **Rule numbering:** Valid rule numbers are `1` to `32766`. Always increment by `100` (e.g., `100`, `200`, `300`) so you have room to insert emergency `DENY` rules (like `50`) later without renumbering everything.
- **Ephemeral port trap:** Clients never use port `80` or `22` as their *source* port; OS kernels pick temporary ephemeral ports (`32768–60999` on Linux, `49152–65535` on Windows/IANA). In NACLs, opening `1024–65535` covers return traffic safely for all standard clients.
- **Same-subnet traffic bypasses NACLs:** Traffic between two EC2 instances inside the **same** subnet does not cross the subnet boundary and is **not** filtered by the NACL (only Security Groups apply).

### 7. DevOps relevance
- **AWS & Terraform (IaC):** Multi-tier VPC architectures use `aws_network_acl` to lock down database subnets so only private application subnet CIDRs can talk to port `5432` (PostgreSQL) or `3306` (MySQL).
- **Linux Troubleshooting:** When `sudo tcpdump -i eth0 port 22` on Ubuntu shows incoming `SYN` packets arriving and `SYN-ACK` packets leaving, yet the remote SSH client times out, a stateless NACL blocking outbound ephemeral ports (`1024–65535`) is a top suspect.
- **Docker, Kubernetes (EKS), & CI/CD:** Private EKS worker nodes and self-hosted GitHub Actions runners need NACL **inbound** ephemeral ports (`1024–65535`) allowed when pulling Docker images from ECR/Docker Hub or running `apt update` over outbound HTTPS (`443`).

### 8. Quick revision
- A **NACL** is a **stateless**, **subnet-level** firewall in AWS that supports both `ALLOW` and `DENY` rules.
- Rules are processed from **lowest rule number to highest**, stopping at the **first match** (with a final `*` deny-all rule).
- Because NACLs are stateless, you must explicitly allow **ephemeral return ports (`1024–65535`)** for response packets.
- Use **Security Groups** for primary stateful instance protection and **NACLs** for subnet-wide guardrails and explicit IP blacklisting.
- Traffic within the **same subnet** does not pass through the NACL; only traffic crossing the subnet boundary is evaluated.
