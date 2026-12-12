# What is Routing?

### 1. What is it?
**Routing** is the process of moving **packets** (small units of data with source and destination IP addresses) from one IP network to another until they reach their final destination. A **router** inspects the destination IP address of each packet and forwards it to the next **hop** (the next router along the path). Every IP packet also carries a **TTL (Time to Live)** counter that limits how many hops the packet can take so it never loops forever.

---

### 2. Why is it needed?
* **Connecting separate networks:** Devices on the same local network (subnet) talk directly, but devices on different networks—such as your laptop at home and an AWS EC2 server—cannot reach each other without routing.
* **Choosing the best path:** The internet and cloud networks have many possible paths; routing selects a valid (and usually shortest or lowest-cost) path across intermediate networks.
* **Preventing infinite loops:** Misconfigured networks can send packets in circles. TTL ensures that looping packets are dropped instead of congesting the network forever.
* **Network isolation and control:** Routing lets engineers enforce boundaries between subnets (for example, keeping a database subnet unreachable from the public internet).

---

### 3. How does it work?
1. **Check if the destination is local or remote:** The sender compares the destination IP with its own IP and subnet mask. If it is in a different network, the sender forwards the packet to its **default gateway** (local router).
2. **Look up the routing table:** The router reads the packet's destination IP and searches its **routing table** (a map of destination networks to next-hop IP addresses and interfaces) using the **longest prefix match** (most specific network rule).
3. **Decrement TTL:** Before forwarding, the router reduces the packet's **TTL** value by `1`.
4. **Drop if TTL reaches zero:** If TTL becomes `0`, the router discards the packet and sends an **ICMP Time Exceeded** message back to the sender.
5. **Forward to the next hop:** Otherwise, the router sends the packet out of the matching network interface toward the next router (hop).
6. **Repeat until delivery:** Each router along the path repeats steps 2–5 until the final router delivers the packet directly to the destination host's local network.

---

### 4. Real-world example
Think of sending a physical letter from your home in Delhi to a friend's office in London:
* You do not drive the letter to London yourself—you drop it in your **local postbox** (your **default gateway**).
* Each **postal sorting center** along the way is a **hop**. A center does not know your friend's exact street, only which hub handles the next region (Delhi hub → Mumbai international hub → London hub → local delivery office).
* If an address error causes the letter to bounce endlessly between two centers, a **"max transfers" stamp** (the **TTL**) expires after too many hops, and the post office returns an undeliverable notice to you.

---

### 5. Technical example
Suppose you connect from your **Windows laptop** over SSH (`ssh ubuntu@203.0.113.10`) to an **Ubuntu Linux server on AWS EC2**. Your packet leaves your private home network (`192.168.1.0/24`), crosses several ISP and AWS routers (hops), and reaches the EC2 subnet (`10.0.1.0/24`).

#### ASCII Diagram: Routing Across Hops and TTL Decrement

```text
+-----------------+      Hop 1 (Home)      Hop 2 (ISP)       Hop 3 (AWS Edge)    +-------------------+
| Windows Laptop  |    +-------------+   +-------------+   +----------------+    | Ubuntu EC2 Server |
| 192.168.1.25    |--->| Home Router |-->| ISP Router  |-->| AWS VPC Router |--->| 10.0.1.50         |
| Starts: TTL=64  |    |   TTL=63    |   |   TTL=62    |   |     TTL=61     |    | Arrives: TTL=61   |
+-----------------+    +-------------+   +-------------+   +----------------+    +-------------------+
  192.168.1.0/24           NAT/GW           Core Network       10.0.0.0/16           10.0.1.0/24
```

*(Note: Windows typically starts packets with `TTL=128` and Linux with `TTL=64`; the diagram uses `64` to illustrate per-hop decrement.)*

#### Inspecting the routing table and hops on Ubuntu Linux
Neither command below requires `sudo` for normal inspection:

```bash
ip route
```

**Sample Output (Illustrative):**
```text
default via 10.0.1.1 dev eth0 proto dhcp src 10.0.1.50 metric 100
10.0.1.0/24 dev eth0 proto kernel scope link src 10.0.1.50 metric 100
```

* `default via 10.0.1.1 dev eth0`: Any traffic for an unknown or external network goes to the **default gateway** (`10.0.1.1`, the AWS VPC router) via interface `eth0`.
* `10.0.1.0/24 dev eth0`: Traffic inside the local subnet is delivered directly without needing an external hop.

To trace each hop a packet takes from Ubuntu to an external host (uses increasing TTL values starting at `1`, `2`, `3`, ...; no `sudo` needed):

```bash
tracepath -n 198.51.100.20
```

**Sample Output (Illustrative):**
```text
 1?: [LOCALHOST]                      pmtu 9001
 1:  10.0.1.1                                              0.412ms
 2:  no reply
 3:  203.0.113.1                                           4.830ms
 4:  198.51.100.20                                         12.145ms
     Resume: pmtu 1500
```

* **Hop `1` (`10.0.1.1`):** First router reached when `TTL=1` expires (your local gateway).
* **Hop `2` (`no reply`):** An intermediate router dropped or hid its ICMP Time Exceeded reply (normal for cloud/ISP firewalls).
* **Hops `3–4`:** Subsequent routers along the path until `198.51.100.20` responds; times (`0.412ms`, `12.145ms`) show round-trip latency to each hop.

---

### 6. Important points
* **Routing is hop-by-hop:** No single router knows the entire end-to-end path in advance; each router only needs to know the **next hop**.
* **IP addresses stay the same (without NAT); MAC addresses change at every hop:** Source/destination IPs identify the original sender and final receiver across networks, while Layer 2 MAC addresses change at each link between routers.
* **TTL prevents routing loops:** Standard starting TTL values are `64` (Linux) and `128` (Windows); `traceroute` / `tracepath` intentionally send packets with `TTL=1, 2, 3...` to discover each hop.
* **Longest prefix match wins:** If a routing table has both `0.0.0.0/0` (default) and `10.0.2.0/24`, packets for `10.0.2.15` always use the more specific `/24` route.

| Feature | Switching (Local) | Routing (Cross-Network) |
| :--- | :--- | :--- |
| **Scope** | Same network / subnet | Between different networks |
| **Address used** | MAC address (Layer 2) | IP address (Layer 3) |
| **Uses TTL?** | No | Yes (decremented by 1 per hop) |
| **Key lookup** | MAC address table | Routing table (longest prefix match) |

---

### 7. DevOps relevance
* **Linux Administration:** Debugging unreachable services by checking `ip route` for missing or conflicting default gateways, VPN routes, or multi-NIC setups.
* **AWS VPC:** Configuring **VPC Route Tables**—attaching a `0.0.0.0/0` route to an **Internet Gateway (IGW)** makes a subnet public, while routing `0.0.0.0/0` to a **NAT Gateway** keeps instances private while allowing outbound updates.
* **Docker & Kubernetes:** Containers live on virtual bridge networks (e.g., `172.17.0.0/16`) and Pod CIDRs; Linux kernel IP forwarding and container network plugins (CNI) route packets between containers, host nodes, and external load balancers.
* **CI/CD Pipelines (GitHub Actions):** Self-hosted runners inside private subnets rely on proper VPC routing (and NAT/peering routes) to pull images, reach package registries, or deploy to internal clusters.

---

### 8. Quick revision
* **Routing** moves IP packets across **different networks** via intermediate routers called **hops**.
* Routers decide where to send each packet using their **routing table** and **longest prefix match**; unknown networks fall back to the **default gateway** (`0.0.0.0/0`).
* **TTL (Time to Live)** decreases by `1` at every hop and drops the packet at `0` to prevent infinite routing loops.
* Tools like `ip route` and `tracepath` (or `traceroute`) let you inspect local routes and discover every hop to a destination without needing `sudo`.
