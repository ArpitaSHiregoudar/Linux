# Firewalls

### 1. What is it?
A **firewall** is a network security barrier that monitors and filters incoming and outgoing network traffic based on predefined security rules. It inspects **packets** (small chunks of data traveling over a network) using details like IP addresses, **ports** (numbered endpoints for specific services, like `22` for SSH or `443` for HTTPS), and protocols (`TCP`/`UDP`). Based on those rules, it decides whether to allow, drop, or reject each packet.

---

### 2. Why is it needed?
* **Reduces attack surface:** Exposes only the required ports (such as `80`/`443` for a web server) and hides internal services like databases (`3306`, `5432`) or admin panels from the public internet.
* **Blocks unauthorized access:** Restricts sensitive management ports like SSH (`22`) to trusted IP addresses only.
* **Contains breaches (lateral movement & data exfiltration):** Outbound rules stop compromised applications from connecting to attacker command-and-control servers or scanning other internal machines.
* **Defense in depth:** Adds multiple layers of protection so that even if an application has a bug or a cloud rule is misconfigured, another firewall layer still blocks unwanted traffic.

---

### 3. How does it work?
1. **Packet arrives at a boundary:** Network traffic reaches either a cloud virtual network boundary (ingress into a subnet/instance) or the Linux kernel network stack (via a network interface like `eth0`).
2. **Direction is identified:** The firewall checks whether the packet is **ingress** (inbound, entering the resource) or **egress** (outbound, leaving the resource).
3. **Connection state check (stateful firewalls only):** If the firewall is **stateful**, it first checks its connection tracking table (like Linux `conntrack`). If the packet belongs to an already-approved `ESTABLISHED` connection (such as a reply packet), it is allowed immediately.
4. **Rule evaluation:** For new connections (or every packet in a **stateless** firewall), the firewall matches packet headers—source IP, destination IP, protocol, and port—against its rule list.
   * Rules are usually evaluated **top-to-bottom** (e.g., AWS NACLs, Linux `iptables`/`ufw`) or as a **union of allow rules** (e.g., AWS Security Groups).
5. **Action is enforced:**
   * **ALLOW / ACCEPT:** The packet passes through to the application or next hop.
   * **DROP:** The packet is silently discarded without notifying the sender (common on the public internet to avoid giving scanners feedback).
   * **REJECT:** The packet is blocked and an error response (like ICMP unreachable or TCP RST) is sent back (common on internal networks for faster failure).
   * **Default policy:** If no rule matches, the default action applies (best practice: **deny all inbound** by default).

---

### 4. Real-world example
Think of a firewall like **security at an office building**:
* **Stateless firewall** is a guard checking an ID badge every single time someone walks through a door—both when entering the building (ingress) and when leaving (egress). Even if you just walked in two minutes ago, you still need an explicit rule/permission to walk back out.
* **Stateful firewall** is a receptionist who checks your ID when you arrive, logs you into the visitor book as an active visit, and waves you through when you leave because they remember letting you in.
* **Cloud firewall vs. Host firewall** is like **building perimeter security** (at the front gate) vs. **a locked server-room door** (on the specific room inside). Even if someone gets past the front gate, the room door still stops them.

---

### 5. Technical example
Suppose you manage an **Ubuntu EC2 instance** inside an **AWS VPC** running **Nginx** (`443`) and **SSH** (`22`). You connect from your **Windows laptop** (`203.0.113.10`) over SSH, while users worldwide access Nginx over HTTPS.

```text
Windows Laptop (203.0.113.10)
        │
        │  SSH (TCP 22) / HTTPS (TCP 443)
        ▼
┌───────────────────────────────────────────────────────────┐
│ AWS VPC Subnet                                            │
│  ┌─────────────────────┐      ┌────────────────────────┐  │
│  │ AWS Network ACL     │─────▶│ AWS Security Group     │  │
│  │ (Cloud, Stateless)  │      │ (Cloud, Stateful)      │  │
│  │ • Subnet-level      │      │ • Instance/ENI-level   │  │
│  │ • Needs inbound +   │      │ • Auto-allows return   │  │
│  │   ephemeral return  │      │   traffic              │  │
│  └─────────────────────┘      └───────────┬────────────┘  │
│                                           │               │
│                                           ▼               │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ Ubuntu EC2 Instance                                 │  │
│  │  ┌──────────────────────────┐                       │  │
│  │  │ UFW / nftables           │                       │  │
│  │  │ (Host Firewall, Stateful)│                       │  │
│  │  └────────────┬─────────────┘                       │  │
│  │               ├──▶ Port 22  ──▶ sshd                │  │
│  │               └──▶ Port 443 ──▶ Nginx               │  │
│  └─────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
```

#### Inspecting and configuring the Ubuntu host firewall (`ufw`)
Checking or modifying firewall rules on Linux requires root privileges, so **`sudo` is needed** for `ufw` commands.

```bash
sudo ufw allow from 203.0.113.10 to any port 22 proto tcp
sudo ufw allow 443/tcp
sudo ufw status verbose
```

**Sample Output (Illustrative):**
```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    203.0.113.10
443/tcp                    ALLOW IN    Anywhere
443/tcp (v6)               ALLOW IN    Anywhere (v6)
```

**Important parts of the output:**
* `Status: active`: Confirms the host firewall is enabled and enforcing rules.
* `Default: deny (incoming), allow (outgoing)`: Drops all unsolicited inbound traffic by default while permitting the server to initiate outbound connections (e.g., `apt` updates).
* `22/tcp ALLOW IN 203.0.113.10`: Allows SSH ingress only from your specific IP (`203.0.113.10`), blocking everyone else.
* `443/tcp ALLOW IN Anywhere`: Permits HTTPS traffic from any client to reach Nginx (both IPv4 and IPv6 `(v6)`).
* Because `ufw` (backed by `nftables`/`iptables`) is **stateful**, return packets from Nginx or SSH back to the client are allowed automatically.

*(Tip: To check which local ports are actually listening on Ubuntu without changing firewall rules, `ss -tuln` works without `sudo`, though adding `-p` to see process names requires `sudo`.)*

---

### 6. Important points

#### Stateful vs. Stateless Packet Filtering
| Feature | Stateless Firewall | Stateful Firewall |
| :--- | :--- | :--- |
| **Connection tracking** | None; inspects every packet in isolation | Tracks active sessions (`NEW`, `ESTABLISHED`, `RELATED`) |
| **Return traffic** | Must be explicitly allowed (often TCP ephemeral ports `1024–65535`) | Automatically allowed for valid established sessions |
| **Rule types** | Usually supports both `ALLOW` and `DENY` rules | Often allow-only (e.g., AWS Security Groups) or policy + allow/deny |
| **Performance** | Very fast, minimal memory overhead | Slightly more memory/CPU for the state table |
| **Common examples** | AWS Network ACLs (NACLs), router ACLs | AWS Security Groups, Linux `ufw`/`nftables`/`iptables` |

#### Ingress vs. Egress Rules
| Aspect | Ingress (Inbound) | Egress (Outbound) |
| :--- | :--- | :--- |
| **Direction** | Traffic **entering** a server, container, or subnet | Traffic **leaving** a server, container, or subnet |
| **Primary goal** | Protect exposed services from unauthorized external access | Prevent data exfiltration, malware callbacks, and unintended API calls |
| **Default best practice** | **Deny all**, allow only required ports/IPs | Allow needed destinations (`443` for packages/APIs) or restrict strictly in high-security setups |

#### Host Firewall vs. Cloud Firewall
| Aspect | Host Firewall | Cloud Firewall |
| :--- | :--- | :--- |
| **Where it runs** | Inside the server's OS kernel (`ufw`, `nftables`, `firewalld`) | At the cloud hypervisor/virtual network edge (AWS Security Groups, NACLs) |
| **Traffic impact** | Reaches the instance NIC before being dropped by the OS | Dropped before reaching the instance, saving CPU and bandwidth |
| **Management** | Configured per host (via SSH, cloud-init, or Ansible) | Managed centrally via AWS Console, CLI, or Terraform |
| **Best use** | Last-line defense inside the OS; fine-grained local rules | Primary network segmentation across VPCs, subnets, and instance groups |

* **Rule ordering matters in NACLs & `iptables`/`ufw`:** Rules are processed sequentially; a broad `DENY` rule placed above an `ALLOW` rule will block the traffic.
* **Avoid locking yourself out:** On a remote EC2/Linux server, always allow SSH (`22/tcp`) *before* running `sudo ufw enable`.
* **Docker caveat:** Docker manipulates `iptables` directly when publishing ports (`-p 8080:80`), which can bypass `ufw` input rules—making cloud firewalls (like Security Groups) critical for container hosts.

---

### 7. DevOps relevance
* **Linux Administration:** Engineers harden servers using `ufw` (Ubuntu) or `firewalld` (RHEL/Amazon Linux), underpinned by `nftables`/`iptables`, and verify open ports with `ss -tuln` and `sudo ufw status`.
* **AWS & Infrastructure as Code (IaC):** AWS **Security Groups** (stateful, instance-level) and **Network ACLs** (stateless, subnet-level) are defined in **Terraform** to isolate tiers—e.g., Load Balancer SG → App SG → Database SG (referencing Security Group IDs rather than hardcoded IPs).
* **Docker:** Because Docker adds `DOCKER` chain rules in `iptables` that bypass `ufw` for published ports (`-p`), production Docker hosts rely on AWS Security Groups or bind containers to `127.0.0.1` behind Nginx.
* **Kubernetes:** **NetworkPolicies** act as cluster-level stateful firewalls controlling pod-to-pod **ingress** and **egress** traffic inside the cluster (enforced by CNI plugins like Calico or Cilium).
* **CI/CD (e.g., GitHub Actions):** Self-hosted runners or deployment pipelines often need tightly scoped **egress** rules (to reach registries and AWS APIs) or temporary **ingress** allowances/VPN tunnels to deploy into private VPCs securely.

---

### 8. Quick revision
* A **firewall** filters traffic by IP, port, and protocol, acting as the primary gatekeeper for both **ingress** (incoming) and **egress** (outgoing) packets.
* **Stateless** firewalls inspect every packet independently (requiring explicit return-traffic rules, like AWS NACLs), while **stateful** firewalls track connections and auto-allow return traffic (like AWS Security Groups and `ufw`).
* **Cloud firewalls** stop unwanted traffic before it reaches your server; **host firewalls** protect the OS directly as a second layer of defense.
* Follow **least privilege**: default-deny inbound traffic, open only required ports to the narrowest IP/Security Group source, and always allow SSH before enabling a host firewall.
* Remember that **Docker published ports can bypass `ufw`**, so always pair host security with cloud Security Groups.
