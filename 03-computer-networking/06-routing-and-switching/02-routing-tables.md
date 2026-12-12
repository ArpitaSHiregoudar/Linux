# Routing Tables

### 1. What is it?
A **routing table** is a lookup table inside a device's operating system kernel or a network router that lists paths to different IP networks. Each row (called a **route**) tells the device which network **interface** (such as `eth0` or `ens5`) to use and whether to send the packet directly or forward it to a **gateway** (an intermediate router, also called the next hop). Every networked machine—from your laptop to an Ubuntu EC2 server—checks its routing table before sending any packet.

### 2. Why is it needed?
- **Multiple network paths:** A server often has multiple interfaces (physical NIC, loopback `lo`, Docker bridge `docker0`, VPN `tun0`) and must know which interface owns each destination.
- **Direct vs. remote delivery:** Separates traffic for devices on the same local subnet (sent directly) from traffic bound for other networks or the internet (forwarded to a router).
- **Predictable path selection:** Resolves overlaps when several routes cover the same IP address by using deterministic rules (prefix length and metric).
- **Traffic isolation & cost control:** Lets engineers steer specific traffic (such as database or backup traffic) over a private link while sending general traffic out a default gateway.

### 3. How does it work?
When an application sends data to a destination IP address, the OS kernel walks through these steps:

1. **Read the destination IP:** The kernel extracts the destination IP from the outgoing packet (for example, `10.0.1.50`).
2. **Find all matching routes:** It checks every entry in the routing table to see which **Destination + Netmask/Prefix** ranges contain `10.0.1.50`.
3. **Apply Longest Prefix Match (LPM):** If multiple routes match, the **most specific route** (the one with the largest prefix number, like `/24` over `/16`, or `/32` over `/24`) always wins.
4. **Break ties with Metric:** If two matching routes have the exact same prefix length, the kernel chooses the route with the **lowest metric** (lower cost = higher priority).
5. **Forward the packet:**
   - **No gateway listed (directly connected):** The kernel sends the packet straight out of the specified **Interface** to the destination device on the local network.
   - **Gateway listed (`via <IP>`):** The kernel sends the packet out of the specified **Interface** toward the gateway router, which then performs its own routing table lookup.
6. **Fallback or drop:** If no specific route matches, the **default route** (`0.0.0.0/0`) catches the packet. If there is no default route either, the kernel drops the packet and returns `Network is unreachable`.

### 4. Real-world example
Think of a company mailroom sorting outgoing packages:
- Rule A: *"Packages for **Building 4, Floor 2** -> hand to the Floor 2 runner."* (Most specific: `/24`)
- Rule B: *"Packages for **Building 4** -> send to the Building 4 mail desk."* (Less specific: `/16`)
- Rule C: *"Packages for **anywhere else** -> put on the city postal truck."* (Catch-all default: `/0`)

If a package is addressed to `Building 4, Floor 2, Room 205`, all three rules technically apply. The clerk always picks **Rule A** because it is the most specific (**Longest Prefix Match**). If two runners both serve `Building 4, Floor 2`, the clerk picks the one with the faster/shorter route (**lowest Metric**).

### 5. Technical example
Consider an Ubuntu Linux server running on AWS EC2 with Docker installed:

```text
+-------------------------------------------------------+
|              Ubuntu EC2 Instance (10.0.1.15)          |
|                                                       |
|  [ens5: 10.0.1.15/24]       [docker0: 172.17.0.1/16]  |
+-----------+---------------------------+---------------+
            |                           |
            v                           v
   AWS VPC Router (10.0.1.1)     Local Containers
   - 10.0.1.0/24 (local subnet)  - 172.17.0.0/16
   - 0.0.0.0/0   (internet/IGW)
```

To inspect the IPv4 routing table on Ubuntu, run (`sudo` is **not** needed for viewing):

```bash
ip route
```

**Sample Output** *(illustrative)*:
```text
default via 10.0.1.1 dev ens5 proto dhcp src 10.0.1.15 metric 100
10.0.1.0/24 dev ens5 proto kernel scope link src 10.0.1.15 metric 100
169.254.169.254 dev ens5 proto dhcp scope link src 10.0.1.15 metric 100
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
```

**How to read each part of this output:**
- **`default via 10.0.1.1 dev ens5 ... metric 100`**
  - `default`: Shorthand for `0.0.0.0/0` (matches any IP not covered by a more specific route).
  - `via 10.0.1.1`: The **Gateway** (AWS VPC router) that handles off-subnet and internet traffic.
  - `dev ens5`: The outgoing network **Interface**.
  - `proto dhcp`: Route was learned automatically via DHCP.
  - `src 10.0.1.15`: Preferred source IP placed on outgoing packets.
  - `metric 100`: Route priority/cost (lower wins if another `default` route exists, e.g., `metric 200` on Wi-Fi/secondary NIC).
- **`10.0.1.0/24 dev ens5 proto kernel scope link ...`**
  - `10.0.1.0/24`: **Destination** network (`10.0.1.0` with `/24` prefix = netmask `255.255.255.0`).
  - No `via` field + `scope link`: Directly connected subnet—packets go straight to peers on `10.0.1.x` without a gateway.
  - `proto kernel`: Added automatically by the Linux kernel when `ens5` received `10.0.1.15/24`.
- **`169.254.169.254 dev ens5 ...`**
  - No `/prefix` shown means `/32` (a single host route—here, the AWS EC2 instance metadata service).
- **`172.17.0.0/16 dev docker0 ... linkdown`**
  - Routes container subnet traffic into the `docker0` bridge (`linkdown` indicates no containers are currently attached).

To check which exact route the kernel will pick for a specific IP, run (no `sudo` needed):

```bash
ip route get 8.8.8.8
```

**Sample Output** *(illustrative)*:
```text
8.8.8.8 via 10.0.1.1 dev ens5 src 10.0.1.15 uid 1000
    cache
```

Adding or removing a temporary static route **does** require `sudo`:

```bash
sudo ip route add 192.168.50.0/24 via 10.0.1.254 dev ens5 metric 50
```

### 6. Important points

#### Core Routing Table Fields
| Field | Meaning | Example in `ip route` | Key Rule |
| :--- | :--- | :--- | :--- |
| **Destination** | Target network or host IP | `10.0.1.0` or `default` | `default` equals `0.0.0.0/0` |
| **Netmask / Prefix** | Size of the network (CIDR `/0`–`/32`) | `/24` (`255.255.255.0`) | Larger prefix = more specific match |
| **Gateway** | Next-hop router IP to forward to | `via 10.0.1.1` | Omitted if directly connected |
| **Interface** | Local NIC packet leaves from | `dev ens5` | Gateway must be reachable on this NIC |
| **Metric** | Route cost / preference | `metric 100` | Lowest wins **only** on equal prefixes |

#### Longest Prefix Match Example
Suppose a packet is destined for `10.0.1.50` and the table has these matching routes:

| Route Destination | Prefix Length | Metric | Matches `10.0.1.50`? | Winner? |
| :--- | :--- | :--- | :--- | :--- |
| `0.0.0.0/0` (`default`) | `/0` | `10` | Yes | No |
| `10.0.0.0/16` | `/16` | `50` | Yes | No |
| `10.0.1.0/24` | `/24` | `200` | Yes | **Yes** (longest prefix wins even with higher metric `200`) |

- **LPM beats Metric:** A `/24` with `metric 200` always beats a `/16` with `metric 50`.
- **Two-way routing matters:** A packet reaching a server is only half the trip; the remote side's routing table must also have a valid route back.
- **Persistence on Ubuntu:** Changes made with `ip route add` vanish on reboot. Permanent routes belong in Netplan (`/etc/netplan/*.yaml`).

### 7. DevOps relevance
- **Linux Troubleshooting:** When `curl` or `ssh` fails with `Network is unreachable` or hangs, running `ip route` and `ip route get <target-ip>` immediately reveals whether traffic is leaving the expected interface and gateway.
- **AWS VPC Networking:** AWS VPC Route Tables obey the exact same Longest Prefix Match rule (e.g., `10.0.0.0/16 -> local`, `172.31.0.0/16 -> pcx-xxx` VPC peering, `0.0.0.0/0 -> igw-xxx` or `nat-xxx`). Connectivity requires **both** the AWS subnet route table and the EC2 instance's OS routing table to be correct.
- **Docker & Kubernetes:** Container runtimes and Kubernetes CNIs (like Flannel, Calico, or Cilium) automatically insert `/16` and `/24` routes into Linux node routing tables so Pod traffic reaches the right container interface or remote cluster node.
- **CI/CD & Corporate VPNs:** Self-hosted GitHub Actions runners and developer laptops use **split tunneling**—adding specific `/16` or `/24` routes over a VPN (`tun0`) so internal artifact registries go through the VPN while public internet downloads stay on `eth0`.

### 8. Quick revision
- A routing table maps destination IP prefixes to an outgoing **interface** and optional **gateway** (next hop).
- **Longest Prefix Match (LPM)** always picks the most specific matching route (`/32` > `/24` > `/16` > `/0`), regardless of metric.
- **Metric** only breaks ties between routes with the **exact same prefix length** (lowest metric wins).
- In Ubuntu `ip route`, `default` means `0.0.0.0/0`, `via <IP>` is the gateway, `dev <nic>` is the interface, and routes without `via` are directly connected (`scope link`).
- Viewing routes (`ip route`, `ip route get <ip>`) needs no `sudo`; temporary changes (`sudo ip route add`) reset after reboot unless saved in Netplan.
