# AWS Security Groups

### 1. What is it?
An **AWS Security Group (SG)** is a **stateful, instance-level virtual firewall** that controls inbound (incoming) and outbound (outgoing) network traffic for AWS resources such as EC2 instances. **Stateful** means if you allow an incoming request, the matching return traffic is automatically allowed out without needing a separate rule. Security Groups attach to a resource's **ENI (Elastic Network Interface)**—its virtual network card—inside an **AWS VPC (Virtual Private Cloud)**.

---

### 2. Why is it needed?
- **Blocks unwanted internet traffic by default:** A newly launched Ubuntu EC2 instance with a public IP is immediately scanned by bots; SGs block all incoming connections unless you explicitly allow them.
- **Replaces manual per-server firewall setup at the cloud edge:** Instead of SSH-ing into dozens of servers to update `ufw` or `iptables`, you manage access centrally in AWS before traffic even reaches the Linux kernel.
- **Eliminates brittle IP-based rules between tiers:** In auto-scaling environments where backend EC2 IPs change constantly, SGs let you reference another **SG ID** (e.g., `sg-0abc123...`) instead of hardcoding IP addresses.
- **Enforces least-privilege access:** You can lock SSH (port 22) strictly to your Windows laptop's public IP while keeping HTTP/HTTPS (ports 80/443) open for Nginx web traffic.

---

### 3. How does it work?
1. **Default behavior:** By default, a new Security Group denies **all inbound traffic** and allows **all outbound traffic**.
2. **Attach to an ENI:** You attach one or more Security Groups to an EC2 instance's virtual network interface (ENI), or to an RDS database or Load Balancer.
3. **Allow-only rule evaluation:** You add **Allow** rules specifying **Protocol** (e.g., TCP), **Port range** (e.g., 22, 443), and **Source/Destination** (a CIDR IP range like `203.0.113.10/32` or another **SG ID**). There are no explicit **Deny** rules.
4. **Rule aggregation:** If multiple SGs are attached to one instance, AWS combines all their allow rules into one effective rule set before evaluating traffic.
5. **Stateful connection tracking:** When a packet arrives and matches an inbound allow rule, AWS records the connection in a state table and automatically permits the response packets back out—even if outbound rules were restricted.

---

### 4. Real-world example
Think of an AWS Security Group like a **VIP guest-list bouncer at an office building's front door**:
- **Allow-only list:** The bouncer only has a list of *who is allowed in* (not a blacklist of banned people). If your name is not on the list, you stay outside.
- **Stateful memory:** Once the bouncer lets a verified guest inside, the guest does not need a separate exit pass to leave—returning out the door is automatically permitted.
- **Referencing another SG ID:** Instead of checking every employee's home address, the reception rule simply says, *"Anyone wearing a verified Engineering Badge (`sg-web`) may enter the Database Room (`sg-db`)."*

---

### 5. Technical example
Consider a two-tier setup in an AWS VPC:
- **Web EC2 (`Ubuntu 22.04` running Nginx)** attached to `sg-web` (`sg-0111aaaa2222bbbb3`)
- **Database EC2 (`PostgreSQL`)** attached to `sg-db` (`sg-0444cccc5555dddd6`)

```text
+------------------+          TCP 22 (SSH)           +-----------------------------+
|  Windows Laptop  | ------------------------------> |  Web EC2 (Ubuntu + Nginx)   |
| 203.0.113.10/32  |          TCP 80 (HTTP)          |  SG: sg-web                 |
+------------------+ ------------------------------> |  Allows: 22 from laptop IP  |
                                                     |          80 from 0.0.0.0/0  |
                                                     +--------------+--------------+
                                                                    |
                                                      TCP 5432      | Source = sg-web
                                                      (PostgreSQL)  | (SG ID reference)
                                                                    v
                                                     +-----------------------------+
                                                     |  Database EC2               |
                                                     |  SG: sg-db                  |
                                                     |  Allows: 5432 from sg-web   |
                                                     +-----------------------------+
```

#### Inspecting SG rules with AWS CLI (from your terminal)
No `sudo` is needed for AWS CLI read commands (requires configured AWS credentials with read permissions):

```bash
aws ec2 describe-security-groups --group-ids sg-0444cccc5555dddd6 --query "SecurityGroups[0].IpPermissions"
```

**Sample Output (illustrative):**
```json
[
    {
        "IpProtocol": "tcp",
        "FromPort": 5432,
        "ToPort": 5432,
        "UserIdGroupPairs": [
            {
                "Description": "Allow PostgreSQL from Web tier",
                "GroupId": "sg-0111aaaa2222bbbb3"
            }
        ]
    }
]
```
- `"IpProtocol": "tcp"`, `"FromPort": 5432`, `"ToPort": 5432`: Permits TCP traffic on PostgreSQL's port `5432`.
- `"UserIdGroupPairs"`: Shows that the source is **another SG ID** (`sg-0111aaaa2222bbbb3`), not a static IP. Any EC2 instance wearing `sg-web` can reach the database, even if its private IP changes.

#### Verifying inside the Ubuntu EC2 instance
From your Windows laptop, SSH into the Ubuntu EC2 (`ssh -i my-key.pem ubuntu@<ec2-public-ip>`). To verify Nginx is listening locally (no `sudo` needed for basic socket listing, though `sudo` shows process names for all users):

```bash
sudo ss -tlnp | grep -E '22|80'
```

**Sample Output (illustrative):**
```text
LISTEN 0      128          0.0.0.0:22        0.0.0.0:*    users:(("sshd",pid=912,fd=3))
LISTEN 0      511          0.0.0.0:80        0.0.0.0:*    users:(("nginx",pid=1145,fd=6))
```
- `0.0.0.0:22` and `0.0.0.0:80`: The Linux OS is listening on all interfaces, so if SSH or HTTP times out from outside, the **AWS Security Group** is the first place to check.

---

### 6. Important points
- **Stateful filtering:** Return traffic for any allowed inbound or outbound connection is automatically permitted.
- **Allow-only rules:** You cannot create a "Deny" rule in a Security Group. Everything not explicitly allowed is implicitly denied.
- **SG-to-SG referencing:** Referencing another Security Group ID only works for **private IP** traffic inside the same VPC (or peered VPCs), not across the public internet.
- **Changes apply immediately:** Adding or removing SG rules takes effect in seconds without rebooting the EC2 instance.
- **Up to 5 SGs per ENI (default quota):** Rules across all attached SGs are evaluated together as a union of allows.

#### Firewall (OS / Network) vs AWS Security Group

| Feature | Traditional / OS Firewall (`ufw`, `iptables`, NACL) | AWS Security Group (SG) |
| :--- | :--- | :--- |
| **Scope / Level** | Inside the Linux OS kernel or at subnet/network edge | Cloud virtual firewall attached to an ENI (instance level) |
| **Statefulness** | Can be stateful (`ufw`) or stateless (AWS NACL) | Always **stateful** |
| **Rule Types** | Supports both **Allow** and **Deny** rules | **Allow-only** rules (implicit deny for everything else) |
| **Rule Order** | Often evaluated top-to-bottom by rule number | All rules evaluated together (order does not matter) |
| **Dynamic Targets** | Primarily uses IP addresses / CIDR blocks | Supports CIDR blocks **and referencing another SG ID** |
| **Visibility inside OS** | Visible with `sudo ufw status` or `sudo iptables -L` | Invisible to Linux OS; managed via AWS Console/CLI/Terraform |

---

### 7. DevOps relevance
- **AWS & Infrastructure as Code (Terraform/CloudFormation):** DevOps engineers define `aws_security_group` resources in Terraform, referencing `security_groups = [aws_security_group.web.id]` so application tiers scale cleanly without manual IP updates.
- **Linux Administration & Troubleshooting:** When `curl` or `ssh` hangs (`Connection timed out` rather than `Connection refused`), check the EC2 Security Group before debugging `ufw`, `iptables`, or Nginx configs—a timeout usually means an SG dropped the packet silently.
- **Docker & Kubernetes (EKS):** In AWS EKS, worker nodes use SGs for cluster communication, and Kubernetes can assign dedicated Security Groups directly to Pods (`SecurityGroupPolicy`) for fine-grained microservice isolation.
- **CI/CD (GitHub Actions):** Pipelines deploying to EC2 often fail if GitHub runner IPs are blocked on port 22. Avoid opening `0.0.0.0/0` for SSH; instead, use **AWS SSM Session Manager** (needs zero inbound SG ports) or temporarily allow/revoke the runner IP during deployment.

---

### 8. Quick revision
- **Stateful virtual firewall:** Operates at the ENI (instance) level; automatically allows return traffic for permitted requests.
- **Allow-only model:** Only Allow rules exist; anything not matched is implicitly denied (no Deny rules).
- **Default settings:** Blocks all inbound traffic and allows all outbound traffic when first created.
- **SG ID referencing:** Allows traffic from another Security Group ID (e.g., `sg-web` -> `sg-db`), ideal for dynamic cloud architectures.
- **Troubleshooting clue:** A `Connection timed out` error to an AWS EC2 port almost always points to a missing Security Group inbound rule.
