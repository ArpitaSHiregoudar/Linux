# Default Gateway

### 1. What is it?
A **default gateway** is the IP address of the router (or virtual router) on your local network that forwards traffic to destinations outside your local **subnet** (a smaller, logical IP network range). When your system does not have a specific route for a destination IP, it sends the packet to this fallback exit point.

---

### 2. Why is it needed?
- **Reaching networks beyond the local LAN:** Devices on the same subnet communicate directly using **MAC addresses** (Layer 2 hardware addresses), whereas devices on other subnets or the internet cannot be reached directly at Layer 2.
- **No need to know the whole internet:** Instead of storing routes for millions of external networks, a server only needs one catch-all rule (`0.0.0.0/0`) pointing to its default gateway.
- **Clear failure boundary:** Without a default gateway, an Ubuntu host can still reach neighbors in its own subnet, but any external traffic fails immediately with `Network is unreachable`.

---

### 3. How does it work?
When an application sends traffic to a destination IP outside the local subnet, the Linux kernel follows these steps:

1. **Subnet check:** The OS compares the destination IP with its own IP and **subnet mask** (the boundary of the local network). They do not match, so the destination is remote.
2. **Routing table lookup:** The kernel checks its routing table for a specific route. Finding none, it selects the **default route** (`default` / `0.0.0.0/0`).
3. **Gateway MAC resolution:** The OS checks its **ARP cache** (a table mapping local IPs to MAC addresses) for the **default gateway's IP**—not the remote server's IP. If missing, it sends an ARP request on the local subnet.
4. **Packet encapsulation:** The host places the IP packet (Destination IP = remote server) inside an Ethernet frame addressed to the **gateway's MAC address**.
5. **Forwarding across hops:** The gateway receives the frame, strips the Layer 2 header, reads the destination IP, and forwards the packet toward the next router until it reaches the final network.

---

### 4. Real-world example
Think of sending a physical letter from your apartment building:
- If the letter is for a neighbor on your floor (same subnet), you walk over and drop it directly at their door.
- If the letter is for someone in another city (outside your subnet), you do not walk across the country yourself—you put the recipient's city address on the envelope and drop it into your building's **outgoing mailroom** (the default gateway). The mailroom knows how to pass it along to the regional postal network.

---

### 5. Technical example
Suppose an Ubuntu EC2 instance (`10.0.1.25/24`) in an AWS VPC runs `curl https://93.184.216.34` (outside `10.0.1.0/24`).

```text
+-----------------------------------+        +-----------------------------------+        +------------------------+
| Ubuntu EC2 (10.0.1.25/24)         |        | Default Gateway (10.0.1.1)        |        | Remote Server          |
| MAC: aa:aa:aa:aa:aa:01            | -----> | (AWS VPC Router)                  | -----> | IP: 93.184.216.34      |
+-----------------------------------+        | MAC: bb:bb:bb:bb:bb:01            |        +------------------------+
                                             +-----------------------------------+
  Frame Dest MAC : bb:bb:bb:bb:bb:01           Router strips L2 frame, checks
  Packet Dest IP : 93.184.216.34               Dest IP (93.184.216.34), forwards
  (Outside 10.0.1.0/24 -> use gateway)         to Internet Gateway / next hop
```

#### Checking the default gateway on Ubuntu
Reading the routing table does **not** require `sudo`.

```bash
ip route
```

**Sample Output (Illustrative):**
```text
default via 10.0.1.1 dev eth0 proto dhcp src 10.0.1.25 metric 100
10.0.1.0/24 dev eth0 proto kernel scope link src 10.0.1.25 metric 100
```

**Understanding the output:**
- `default`: Matches `0.0.0.0/0` (any IP not matched by a more specific route).
- `via 10.0.1.1`: The **default gateway IP** where packets are forwarded.
- `dev eth0`: The local network interface used to send the traffic.
- `proto dhcp`: The route was learned automatically via DHCP (common on cloud VMs).
- `src 10.0.1.25`: The source IP the kernel stamps on outgoing packets.
- `metric 100`: Route priority; **lower metric wins** if multiple default routes exist.
- `10.0.1.0/24 ... scope link`: Traffic inside `10.0.1.0/24` goes directly on the link—no gateway needed.

You can also ask the kernel directly which gateway it will use for a specific destination IP (no `sudo` needed):

```bash
ip route get 93.184.216.34
```

**Sample Output (Illustrative):**
```text
93.184.216.34 via 10.0.1.1 dev eth0 src 10.0.1.25 uid 1000
```

This confirms the kernel sends packets for `93.184.216.34` through gateway `10.0.1.1` out of `eth0`.

---

### 6. Important points
- **Must live on the local subnet:** A host's default gateway IP must belong to the same subnet as the host's interface (e.g., `10.0.1.25/24` can use `10.0.1.1`, not `10.0.2.1`).
- **IP stays constant, MAC changes per hop:** Across routers, the destination IP remains the final target (unless NAT is applied), while source and destination MAC addresses are rewritten at every hop.
- **Specific routes override the default:** Linux uses **longest prefix match**. A `/24` or `/16` route always takes precedence over `default` (`0.0.0.0/0`).
- **Avoid duplicate default gateways:** On multi-NIC servers, having two `default` routes with equal metrics causes asymmetric routing bugs; configure only one default gateway or control priority using `metric`.

| Behavior | Local Subnet Destination | Outside-Subnet Destination |
| :--- | :--- | :--- |
| **Route matched** | Interface subnet route (e.g., `10.0.1.0/24`) | `default` (`0.0.0.0/0`) |
| **ARP lookup target** | Destination host's IP | Default gateway's IP |
| **Ethernet Dest MAC** | Destination host's MAC | Default gateway's MAC |
| **IP packet Dest IP** | Destination host's IP | Destination host's IP |

---

### 7. DevOps relevance
- **Linux administration:** When a server loses internet or cross-subnet access, checking `ip route` is one of the first troubleshooting steps. In Ubuntu Netplan (`/etc/netplan/*.yaml`), misconfigured `routes` (`to: default`) on a secondary NIC can hijack outbound traffic and break SSH sessions.
- **AWS VPC:** AWS reserves the `.1` IP of every subnet (e.g., `10.0.1.1`) as the virtual VPC router—your EC2 instance's default gateway. Inside the AWS VPC Route Table, `0.0.0.0/0` must then point to an **Internet Gateway (IGW)** for public subnets or a **NAT Gateway** for private subnets.
- **Docker:** By default, a container attached to a bridge network receives a default gateway pointing to the Docker bridge IP (typically `172.17.0.1` on `docker0`), which uses NAT on the host to reach external APIs and package registries.
- **Kubernetes & CI/CD:** Every Pod uses a default gateway on its virtual Ethernet (`veth`) interface to send non-Pod traffic through the node's network stack. In CI/CD, self-hosted runners in private subnets fail builds (`apt`, `docker pull`, `git clone`) if the subnet's default route (`0.0.0.0/0`) lacks a working NAT gateway.

---

### 8. Quick revision
- A **default gateway** is the local router IP used whenever a destination IP falls outside your host's subnet.
- For remote IPs, your OS ARPs for the **gateway's MAC address**, while keeping the **destination IP** set to the final server.
- Run `ip route` (no `sudo` required) on Ubuntu and look for the `default via <IP> dev <iface>` line—and verify specific paths with `ip route get <IP>`.
- More specific routes (longer subnet prefixes) always win over `default` (`0.0.0.0/0`), and lower `metric` values win among competing default routes.
