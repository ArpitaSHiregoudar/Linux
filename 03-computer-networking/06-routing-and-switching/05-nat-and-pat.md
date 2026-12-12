# NAT and PAT

### 1. What is it?
**NAT (Network Address Translation)** is a technique where a router or firewall rewrites the source or destination **IP address** in packet headers as traffic passes between a private network and a public network (like the internet). **PAT (Port Address Translation)**—also called **NAT Overload** or **masquerading** in Linux—is a type of NAT that also rewrites the **source port number**, allowing many private devices to share a single public IP address. Both rely on a **NAT translation table** (state table) to remember which internal device owns each active connection.

### 2. Why is it needed?
* **IPv4 address shortage:** There are ~4.3 billion IPv4 addresses total, far fewer than the billions of laptops, phones, containers, and cloud servers in use today.
* **Private IPs cannot route on the internet:** Internal networks use **RFC 1918 private IP ranges** (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), which internet routers drop. NAT translates them to a routable **public IP**.
* **Security and topology hiding:** External servers only see the gateway's public IP, hiding the internal IP layout of your servers, VPC subnets, or containers.
* **Controlled outbound access:** Private servers (such as backend databases or app servers) can download OS updates or call external APIs without exposing a public IP for inbound attacks.

### 3. How does it work?
NAT operates on a gateway device (home router, Linux firewall, or cloud NAT Gateway) sitting between a private and a public network. Depending on the setup, it uses one of three modes:

* **Static NAT (1-to-1):** Permanently maps one private IP to one fixed public IP. Used when an internal server must be reachable from the internet at a consistent public IP (for example, an AWS Elastic IP mapped to an EC2 instance by an Internet Gateway).
* **Dynamic NAT (Many-to-Many):** Maps private IPs to a pool of available public IPs on a first-come, first-served basis. If the pool has 5 public IPs, only 5 internal hosts can access the internet at once.
* **PAT / Masquerading (Many-to-One):** Maps thousands of private IP + port pairs to **one** public IP by assigning a unique source port per session.

**Step-by-step packet flow (PAT / Masquerading):**
1. **Outbound packet leaves client:** An internal host (`10.0.2.15`) sends an HTTPS request from ephemeral port `51234` to `93.184.216.34:443`.
2. **Gateway rewrites header:** The NAT router replaces the private source IP (`10.0.2.15`) with its public IP (`203.0.113.10`) and assigns an available source port (e.g., `40001`).
3. **Gateway records the mapping:** It saves `10.0.2.15:51234 <-> 203.0.113.10:40001` in its **NAT translation table**.
4. **Remote server replies:** The web server responds to `203.0.113.10:40001`.
5. **Gateway translates back:** The router checks its NAT table for port `40001`, rewrites the destination back to `10.0.2.15:51234`, and forwards the reply to the internal host.

### 4. Real-world example
Think of a large company office with **one main public phone number** (`+1-555-0100`) and a receptionist at the front desk:
* Employees at internal desks have private **extension numbers** (`Ext 101`, `Ext 102`) that cannot be dialed directly from outside.
* When `Ext 101` calls a client outside, the client's caller ID only sees `+1-555-0100` (the public IP).
* The receptionist (NAT/PAT router) keeps a log of who called whom. When the client calls back or replies on that line, the receptionist checks the log and routes the call straight back to `Ext 101`.

### 5. Technical example
Consider an **Ubuntu EC2 instance** in an **AWS VPC private subnet** (`10.0.2.15`) downloading packages with `apt update`. Because it has no public IP, traffic routes through an **AWS NAT Gateway** (which performs PAT using its attached Elastic IP `203.0.113.10`):

```text
Private Subnet (10.0.2.0/24)         Public Subnet (10.0.1.0/24)              Internet
+--------------------------+        +-----------------------------+        +------------------+
| Ubuntu EC2 (Private)     |        | AWS NAT Gateway (PAT)       |        | Ubuntu Mirror    |
| IP: 10.0.2.15            |------->| Public EIP: 203.0.113.10    |------->| 91.189.91.81:443 |
| Src: 10.0.2.15:51234     |        | Rewrites Src ->             |        |                  |
|                          |<-------|   203.0.113.10:40001        |<-------|                  |
| Receives reply on :51234 |        | Table:                      |        |                  |
+--------------------------+        | 10.0.2.15:51234 <-> :40001  |        +------------------+
                                    +-----------------------------+
```

On a Linux host acting as a router or container host (such as an Ubuntu server running Docker), Linux uses `iptables` (or `nftables`) `MASQUERADE` for PAT.

**1. Check the instance's private IP (no `sudo` needed):**
```bash
ip -4 -brief addr show eth0
```

**Sample Output (illustrative):**
```text
eth0             UP             10.0.2.15/24
```
* `10.0.2.15/24` is the private RFC 1918 IP assigned inside the VPC subnet; this interface has no public IP attached.

**2. Inspect Linux NAT / Masquerade rules (`sudo` required):**
```bash
sudo iptables -t nat -L POSTROUTING -n -v
```

**Sample Output (illustrative):**
```text
Chain POSTROUTING (policy ACCEPT 120 packets, 8400 bytes)
 pkts bytes target     prot opt in     out     source               destination
  412 31450 MASQUERADE all  --  *      eth0    172.17.0.0/16        0.0.0.0/0
```
* `-t nat`: Inspects the NAT table (where address translation rules live).
* `POSTROUTING`: Runs just before a packet leaves the network interface (`out eth0`).
* `MASQUERADE`: Performs PAT—dynamically replaces the container subnet source IP (`172.17.0.0/16`) with `eth0`'s current IP (`10.0.2.15`) and a unique source port.

### 6. Important points
* **Static NAT vs Dynamic NAT vs PAT:** Static NAT gives a fixed 1:1 mapping; Dynamic NAT pulls from a public IP pool (1:1 at a time); PAT shares 1 public IP across thousands of hosts using ports.
* **NAT vs PAT comparison:**

| Feature | NAT (Static / Dynamic) | PAT (NAT Overload / Masquerading) |
| :--- | :--- | :--- |
| **Translation scope** | Translates **IP address only** (Layer 3) | Translates **IP address + Port** (Layers 3 & 4) |
| **Mapping ratio** | 1:1 (Static) or Many-to-Many pool (Dynamic) | **Many-to-One** (many private IPs -> 1 public IP) |
| **Public IPs needed** | One public IP per active internal host | **One** public IP can serve up to ~65,000 connections |
| **Inbound connections** | Supported easily in **Static NAT** | **Blocked by default** unless port forwarding is configured |
| **Primary use case** | Exposing a specific server at a fixed public IP | Home routers, AWS NAT Gateway, Docker/Linux outbound access |

* **Stateful tracking:** NAT/PAT gateways are stateful—unsolicited inbound traffic from the internet is dropped unless a matching entry already exists in the NAT table (or Static NAT / port forwarding is explicitly configured).
* **AWS NAT Gateway specifics:**
  * Lives in a **public subnet**, requires an **Elastic IP (EIP)**, and needs a route (`0.0.0.0/0 -> nat-xxxx`) in the private subnet's route table.
  * Supports **outbound-only** initiation (internet hosts cannot initiate connections to private EC2 instances through a NAT Gateway).
  * Each NAT Gateway IP supports up to ~55,000 simultaneous connections to a single destination IP/port before SNAT port exhaustion occurs (you can attach secondary IPs if needed).
* **Protocol edge cases:** Protocols without TCP/UDP ports (like ICMP `ping`) are tracked by PAT using special fields (such as ICMP Query ID).

### 7. DevOps relevance
* **AWS VPC architecture:** Production databases, app servers, and EKS worker nodes live in **private subnets** and use an **AWS NAT Gateway** to pull packages, Docker images, and call external APIs safely. Public-facing EC2 instances or Load Balancers in public subnets use an **Internet Gateway (IGW)**, which performs 1:1 Static NAT between the instance's private IP and its public IP / Elastic IP.
* **Docker networking:** By default, Docker creates a private bridge network (`172.17.0.0/16`) on your Linux host and adds an `iptables` `MASQUERADE` rule so containers can reach the internet through the host's IP.
* **Kubernetes (`kube-proxy`):** Nodes perform **SNAT (Source NAT / masquerading)** when Pods in a private Pod CIDR call endpoints outside the cluster, replacing the Pod IP with the Node IP.
* **CI/CD runners:** Self-hosted GitHub Actions runners placed in private AWS subnets rely on a NAT Gateway to communicate outbound with GitHub (`api.github.com`) and container registries without exposing inbound SSH or HTTP ports to the internet.

### 8. Quick revision
* **NAT** translates private IP addresses to public IP addresses; **PAT (masquerading)** also translates **ports** so thousands of devices share **one** public IP.
* **Static NAT** = fixed 1:1 mapping; **Dynamic NAT** = 1:1 from a pool; **PAT** = Many-to-One via unique source ports.
* Linux implements PAT with `iptables` `MASQUERADE` (or `SNAT`) in the `POSTROUTING` chain of the `nat` table.
* **AWS NAT Gateway** sits in a **public subnet** with an **Elastic IP** and lets **private subnet** EC2 instances initiate outbound internet traffic without accepting unsolicited inbound connections.
* Docker bridge networks and Kubernetes nodes rely on PAT/masquerading so containers and Pods can reach external networks.
