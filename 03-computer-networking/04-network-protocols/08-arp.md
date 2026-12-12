# ARP (Address Resolution Protocol)

### 1. What is it?
**ARP (Address Resolution Protocol)** is a network protocol that translates an **IPv4 address** (a logical Layer 3 network address, such as `10.0.1.20`) into a **MAC address** (Media Access Control address—the physical Layer 2 hardware address burned into a network interface, such as `02:42:ac:11:00:02`) on a **LAN** (Local Area Network). Without ARP, devices on the same local network cannot wrap IP packets into Ethernet frames for physical delivery.

### 2. Why is it needed?
* **Bridging Layer 3 and Layer 2:** Applications and routing use IP addresses, but Ethernet switches and network cards (NICs) deliver frames locally using MAC addresses.
* **Automatic discovery:** Manually maintaining IP-to-MAC mappings for every device on a dynamic network does not scale.
* **Speed via caching:** Once an IP-to-MAC mapping is learned, it is stored temporarily in the **ARP cache** (ARP table) so the host does not have to ask the network before sending every single packet.
* **Reachability to other networks:** To send traffic outside the local subnet (for example, to the internet), a host uses ARP to find the MAC address of its **default gateway** (router).

### 3. How does it work?
Suppose Host A (`10.0.1.10`) wants to send a packet to Host B (`10.0.1.20`) on the same LAN:

1. **Check the ARP cache:** Host A checks its local ARP table for `10.0.1.20`. If a valid entry exists, it uses that MAC address immediately and skips the next steps.
2. **Send an ARP Request (Broadcast):** If no entry exists, Host A sends an **ARP Request** frame to the Ethernet broadcast MAC address (`ff:ff:ff:ff:ff:ff`). Every device on the LAN receives it, asking: *"Who has `10.0.1.20`? Tell `10.0.1.10` (my MAC is `aa:aa:aa:aa:aa:01`)."*
3. **Ignore or process:** All hosts inspect the target IP inside the ARP Request. Devices that do not own `10.0.1.20` silently drop the frame.
4. **Send an ARP Reply (Unicast):** Host B recognizes its own IP (`10.0.1.20`) and sends a direct **ARP Reply** back to Host A's MAC address (`aa:aa:aa:aa:aa:01`): *"I am `10.0.1.20`, and my MAC is `bb:bb:bb:bb:bb:02`."*
5. **Update the ARP cache:** Host A saves `10.0.1.20 -> bb:bb:bb:bb:bb:02` in its ARP cache with a timer (TTL) and sends the queued IP packet. Host B also typically caches Host A's mapping from the request.

*(Note: If the destination IP is on a **different** subnet, Host A runs ARP for the **default gateway's IP** instead of the remote host's IP.)*

### 4. Real-world example
Imagine walking into a crowded office room where you only know a colleague's name (**IP address**), not which desk they are sitting at (**MAC address**).
* First, you check your personal sticky note (**ARP cache**). If their desk number isn't written down, you call out loudly to the whole room (**Broadcast ARP Request**): *"Hey, is Priya here? Which desk are you at?"*
* Everyone else ignores you, and only Priya answers directly (**Unicast ARP Reply**): *"I'm at Desk 14."*
* You write *"Priya = Desk 14"* on your sticky note (**ARP cache**) so you can walk straight to Desk 14 next time without shouting again—until she moves desks or your note expires.

### 5. Technical example
Consider an **Ubuntu EC2 instance** (`10.0.1.10`) communicating with another EC2 instance (`10.0.1.20`) and its VPC default gateway (`10.0.1.1`) on the same subnet:

```text
+---------------------------+                    +---------------------------+
| Ubuntu EC2 (10.0.1.10)    |                    | Target EC2 (10.0.1.20)    |
| MAC: 0a:11:22:33:44:55    |                    | MAC: 0a:99:88:77:66:55    |
+-------------+-------------+                    +-------------+-------------+
              |                                                ^
              | 1. ARP Request (Broadcast: ff:ff:ff:ff:ff:ff)  |
              |    "Who has 10.0.1.20? Tell 10.0.1.10"          |
              +----------------------------------------------->|
              |                                                |
              | 2. ARP Reply (Unicast -> 0a:11:22:33:44:55)    |
              |    "10.0.1.20 is at 0a:99:88:77:66:55"          |
              |<-----------------------------------------------+
```

#### Viewing the ARP cache on Ubuntu
Modern Linux distributions (including Ubuntu) replace the legacy `arp` command (from `net-tools`) with **`ip neigh`** (from `iproute2`). No `sudo` is needed to view the table:

```bash
ip neigh show
```

**Sample Output (illustrative):**
```text
10.0.1.1 dev eth0 lladdr 0a:00:00:00:00:01 REACHABLE
10.0.1.20 dev eth0 lladdr 0a:99:88:77:66:55 STALE
10.0.1.50 dev eth0 FAILED
```

**Key fields explained:**
* `10.0.1.1` / `10.0.1.20`: The remote IPv4 address on the local subnet.
* `dev eth0`: The local network interface used to reach that neighbor.
* `lladdr`: Link-layer address (the resolved MAC address).
* `REACHABLE`: The mapping was recently confirmed and is valid.
* `STALE`: The entry is still usable, but its timer expired; Linux will re-verify it if traffic flows again.
* `FAILED`: ARP resolution failed (the host did not reply—for example, it is powered off, disconnected, or blocked).

#### Clearing or testing ARP entries
Flushing the ARP cache modifies kernel networking state, so **`sudo` is required**:

```bash
sudo ip neigh flush dev eth0
```
After flushing, running `ping -c 1 10.0.1.20` forces Ubuntu to send a fresh ARP Request and repopulate `ip neigh show`.

### 6. Important points
* **Layer 2/3 boundary:** ARP has no IP header of its own; ARP messages are encapsulated directly inside Ethernet frames (`EtherType 0x0806`).
* **Local scope only:** Routers do **not** forward ARP broadcast requests across subnets. ARP only works within a single broadcast domain (LAN/VLAN).
* **IPv4 vs. IPv6:** ARP is used only for **IPv4**. IPv6 replaces ARP with **NDP (Neighbor Discovery Protocol)** over ICMPv6 (which also appears in `ip neigh`).
* **Gratuitous ARP (GARP):** A host broadcasts an ARP announcement for its *own* IP to detect IP conflicts or notify switches/neighbors when a failover IP moves to a new MAC address.
* **Security risk (ARP Spoofing):** Because standard ARP has no built-in authentication, a malicious host on the same LAN can send fake ARP Replies to impersonate the gateway and intercept traffic (Man-in-the-Middle attack).

| Feature | ARP Request | ARP Reply |
| :--- | :--- | :--- |
| **Purpose** | Ask *"Who has this IP?"* | Answer *"I have that IP; here is my MAC."* |
| **Destination MAC** | Broadcast (`ff:ff:ff:ff:ff:ff`) | Unicast (requester's MAC) |
| **Who receives it?** | All hosts in the LAN/subnet | Only the requesting host |

### 7. DevOps relevance
* **Docker bridge networking:** When containers on the same `docker0` bridge communicate (for example, Nginx proxying to an app container), the Linux bridge and virtual Ethernet (`veth`) interfaces rely on ARP to resolve container IPs to virtual MAC addresses.
* **Kubernetes networking & load balancing:**
  * In bare-metal clusters using **MetalLB (Layer 2 mode)**, a leader node responds to ARP requests for a `LoadBalancer` service's external IP so cluster traffic routes to that node.
  * When pods are deleted and recreated with reused IPs, stale ARP entries can briefly delay traffic until neighbors refresh their caches.
* **AWS VPC behavior:** In AWS VPCs, the underlying Software-Defined Networking (SDN) fabric handles ARP centrally—meaning VPCs do not flood real broadcast frames across physical switches, and the VPC router answers ARP queries for EC2 instances and the subnet gateway.
* **Linux troubleshooting:** When debugging *"No route to host"* or intermittent packet drops between two servers on the same subnet, checking `ip neigh show` immediately reveals whether Layer 2 resolution succeeded (`REACHABLE`) or failed (`FAILED` / `INCOMPLETE`).

### 8. Quick revision
* **ARP resolves IPv4 to MAC** within a local subnet (Layer 3 to Layer 2); for remote networks, it resolves the **default gateway's** MAC.
* **ARP Request = Broadcast** to all hosts on the LAN; **ARP Reply = Unicast** back to the sender.
* Learned mappings are stored in the **ARP cache** with a timeout to reduce broadcast traffic.
* On Ubuntu Linux, use **`ip neigh show`** (no `sudo` required) to inspect the ARP table and check neighbor states (`REACHABLE`, `STALE`, `FAILED`).
* ARP applies only to **IPv4**; IPv6 uses **NDP (Neighbor Discovery Protocol)**.
