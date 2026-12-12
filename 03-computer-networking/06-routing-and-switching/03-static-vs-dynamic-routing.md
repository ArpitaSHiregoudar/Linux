# Static vs Dynamic Routing

### 1. What is it?
**Routing** is the process of choosing the best path for network packets to travel from a source to a destination across interconnected networks. In **static routing**, a network administrator manually configures fixed paths in a **routing table** (a lookup table that tells a router or Linux host where to send traffic). In **dynamic routing**, routers automatically discover networks, exchange reachability updates using **routing protocols** like **OSPF** (Open Shortest Path First) or **BGP** (Border Gateway Protocol), and recalculate paths whenever the network topology changes.

### 2. Why is it needed?
- **Predictable vs. adaptable paths:** Simple networks need fixed, predictable paths with zero protocol overhead, while large or multi-path networks need automatic path updates when links fail.
- **Zero manual effort at scale:** Manually updating hundreds of routes across dozens of routers or cloud gateways is slow and error-prone.
- **Automatic failover (high availability):** Dynamic routing automatically shifts traffic to a backup link if a primary fiber link, VPN tunnel, or router goes down.
- **Hybrid cloud connectivity:** Connecting on-premises data centers to cloud platforms like AWS requires exchanging dozens or thousands of changing IP prefixes reliably.

### 3. How does it work?
**Static Routing:**
1. An engineer manually adds a rule specifying a destination **CIDR** (Classless Inter-Domain Routing, e.g., `10.20.0.0/16`) and a **next hop** (the next router IP or network interface).
2. The router or Linux kernel saves this entry directly into its routing table.
3. Every packet matching that destination follows the exact configured path unless the link goes down or an engineer changes the rule.

**Dynamic Routing (OSPF / BGP):**
1. Routers running the same routing protocol establish **neighbor/peer sessions** with adjacent routers.
2. Each router advertises the networks it can reach along with **metrics** (such as link speed/cost in OSPF, or **AS Path**—Autonomous System hop list—in BGP).
3. Routers run an algorithm (Dijkstra's Shortest Path First in OSPF; best-path selection policy in BGP) to pick the optimal route for each destination.
4. The winning routes are installed into the routing table, and routers send periodic **keepalive** messages; if a neighbor stops responding, routes through it are automatically removed and traffic switches to a backup path.

### 4. Real-world example
Think of driving to work:
- **Static routing** is following printed step-by-step directions written on paper ("Always take Main Street, turn left at 5th Ave"). It is simple and needs no phone battery or data, but if Main Street is blocked by construction, you are stuck until someone gives you new directions.
- **Dynamic routing** is using Google Maps with live traffic updates. If an accident closes Main Street, the app automatically reroutes you onto a parallel road without you stopping to plan a new route.

### 5. Technical example
In a hybrid AWS setup, an **AWS VPC** (Virtual Private Cloud) uses **static routes** in its VPC Route Table for local and simple gateway traffic, while **BGP** is used over **AWS Direct Connect** (dedicated private fiber) or **AWS Transit Gateway** VPN attachments to dynamically advertise on-premises subnets and handle failover.

```text
On-Premises Data Center                    AWS Cloud (us-east-1)
+-----------------------+   BGP (Primary)  +---------------------+
| On-Prem Router        |=================>| Direct Connect /    |   Static VPC Route:
| Subnets: 192.168.0/16 |                  | Transit Gateway     |--> 10.0.0.0/16 -> local
+-----------------------+   BGP (Backup)   | (ASN 64512)         |    192.168.0.0/16 -> tgw-id
            |             - - - - - - - - >+---------------------+
            |                                        |
            |  Learns 10.0.0.0/16 via BGP            v
            +------------------------------ [Ubuntu EC2: 10.0.1.15]
```

On an **Ubuntu Linux EC2 instance**, you can inspect existing routes without `sudo` and add a temporary static route using `sudo`:

1. Check the current Linux routing table (`sudo` is **not** needed):

```bash
ip route show
```

**Sample Output** (illustrative):
```text
default via 10.0.1.1 dev ens5 proto dhcp src 10.0.1.15 metric 100
10.0.1.0/24 dev ens5 proto kernel scope link src 10.0.1.15 metric 100
169.254.169.254 dev ens5 scope link
```

- `default via 10.0.1.1 dev ens5`: Sends all unknown traffic (like internet-bound packets) to the VPC subnet router (`10.0.1.1`) through network interface `ens5`.
- `proto dhcp` / `proto kernel`: Shows how the route was learned (DHCP from AWS VPC or automatically by the Linux kernel for the local subnet).
- `metric 100`: Priority value; lower numbers win if multiple routes match the same destination.

2. Add a static route to reach a specific remote subnet via an internal gateway (`sudo` **is** required to modify kernel routes):

```bash
sudo ip route add 192.168.50.0/24 via 10.0.1.254 dev ens5
```

**Sample Output** (illustrative — command succeeds silently with exit code `0`, then verify with `ip route show`):
```text
192.168.50.0/24 via 10.0.1.254 dev ens5
```

- Traffic destined for `192.168.50.0/24` now bypasses the default gateway (`10.0.1.1`) and goes directly to the virtual appliance/router at `10.0.1.254`. *(Note: `ip route add` is temporary and resets on reboot unless saved in `/etc/netplan/*.yaml` on Ubuntu.)*

### 6. Important points
- **Static vs. Dynamic Routing Comparison:**

| Feature | Static Routing | Dynamic Routing (OSPF / BGP) |
| :--- | :--- | :--- |
| **Configuration** | Manual per route | Automatic via neighbor peering |
| **Failover** | Manual (unless paired with health checks) | Automatic convergence on link failure |
| **CPU / Memory / Bandwidth** | Minimal (zero protocol overhead) | Higher (protocol updates and route calculation) |
| **Best suited for** | Small networks, default routes (`0.0.0.0/0`), stub VPC subnets | Multi-path enterprise networks, ISPs, hybrid cloud |
| **Security & Predictability** | High (no route advertisements accepted) | Requires peer authentication and prefix filtering |

- **OSPF vs. BGP (the two most common dynamic protocols):**
  - **OSPF (Interior Gateway Protocol):** Used *inside* a single organization's LAN or data center; converges very fast based on link bandwidth/cost.
  - **BGP (Exterior Gateway Protocol):** Used *between* different organizations (**Autonomous Systems**, identified by an **ASN**), across the public internet, and for hybrid cloud links; scales to hundreds of thousands of routes using policy-based path selection.
- **Administrative Distance (AD):** When a router learns the same destination from multiple sources, it prefers the source with the lowest AD (for example, static routes typically have AD `1`, OSPF `110`, and external BGP `20`).
- **Longest Prefix Match:** Regardless of whether a route is static or dynamic, routers and Linux always pick the most specific subnet mask first (e.g., `/24` beats `/16`, which beats `0.0.0.0/0`).

### 7. DevOps relevance
- **AWS VPC & Hybrid Cloud:**
  - Standard **VPC Route Tables** use **static routes** (pointing `0.0.0.0/0` to an Internet Gateway or NAT Gateway, and `10.x.0.0/16` to a VPC Peering connection or Transit Gateway).
  - **AWS Direct Connect** always uses **BGP** to exchange routes between your on-premises router and AWS.
  - **AWS Site-to-Site VPN** and **Transit Gateway** support **static** routing (for simple single-subnet setups) or **BGP** (recommended in production for active/active tunnels, automatic failover, and route propagation).
- **Linux Administration & Netplan:** On Ubuntu servers acting as NAT boxes, WireGuard VPN hosts, or bastion routers, engineers persist static routes in `/etc/netplan/` or run **FRRouting (FRR)** when BGP peering is required.
- **Kubernetes & Containers:** Kubernetes **CNI** (Container Network Interface) plugins like **Calico** can use **BGP** to advertise Pod CIDR blocks across worker nodes without needing overlay encapsulation, while simpler setups rely on static host routes or VXLAN overlays.
- **Troubleshooting CI/CD & Production Outages:** Knowing how to run `ip route get <target-ip>` on a Linux runner or EC2 instance quickly reveals whether packets are taking the expected static gateway or an unexpected dynamic/VPN path.

### 8. Quick revision
- **Static routing** uses manually entered, fixed paths with zero protocol overhead; ideal for simple topologies, default gateways (`0.0.0.0/0`), and standard AWS VPC route tables.
- **Dynamic routing** uses protocols like **OSPF** (inside a corporate network, fast link-state convergence) and **BGP** (between Autonomous Systems, internet, and cloud edge) to learn routes and fail over automatically.
- **AWS rule of thumb:** VPC internal routing is **static**, whereas **AWS Direct Connect** requires **BGP**, and production **Transit Gateway / Site-to-Site VPN** links prefer **BGP** for automatic failover.
- On Linux, `ip route show` inspects the routing table without `sudo`, while `sudo ip route add` adds temporary static routes (use Netplan on Ubuntu to persist across reboots).
- Forwarding always picks the **longest prefix match** first (most specific CIDR), and routers resolve ties between protocols using **Administrative Distance** and **metric**.
