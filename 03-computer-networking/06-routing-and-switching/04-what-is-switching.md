# What is Switching?

### 1. What is it?
**Switching** is the process of forwarding network traffic within the same local network (LAN) at **Layer 2 (Data Link Layer)** of the OSI model. A **network switch** inspects each incoming **frame** (a Layer 2 data packet) and sends it directly to the intended destination device using its **MAC address** (a unique hardware address burned into a network interface) stored in a **MAC address table** (also called a CAM table).

---

### 2. Why is it needed?
- **Eliminates shared collisions:** Older devices called **hubs** repeated every signal out of every port, placing all connected devices in one **collision domain** (a shared wire where simultaneous transmissions collide and fail). A switch isolates each port into its own collision domain.
- **Stops unnecessary traffic:** Instead of flooding every frame to all machines like a hub, a switch sends frames only out the specific port where the target device lives, preserving bandwidth and improving security.
- **Enables full-duplex communication:** Devices can send and receive data at the same time on dedicated switch ports without waiting for the wire to clear.
- **Supports logical network separation (VLANs):** Managed switches can split one physical switch into multiple isolated virtual networks using **VLANs (Virtual Local Area Networks)** without buying extra hardware.

---

### 3. How does it work?
A switch builds and uses its MAC address table dynamically using four main actions:

1. **Receive and inspect:** A device sends an Ethernet frame into a switch port (for example, Port 1). The switch reads the **Source MAC** and **Destination MAC** in the frame header.
2. **Learn (Source MAC):** The switch records `Source MAC -> Port 1` in its **MAC address table** along with a timer (aging time, typically 300 seconds).
3. **Lookup (Destination MAC):**
   - **Known unicast:** If the Destination MAC is already in the table (e.g., `Port 4`), the switch **forwards** the frame only out of `Port 4`.
   - **Unknown unicast or broadcast:** If the Destination MAC is not in the table—or is the broadcast address (`ff:ff:ff:ff:ff:ff`, used by ARP)—the switch **floods** the frame out of all other ports in the same VLAN (never back out the port it arrived on).
4. **Filter / Drop:** If the Destination MAC lives on the same port the frame came from, the switch drops it to avoid loops or wasted forwarding.
5. **Segment with VLANs (optional):** If ports belong to different **VLANs** (e.g., VLAN 10 for Web, VLAN 20 for DB), the switch treats each VLAN as a separate broadcast domain and never forwards Layer 2 frames directly between them (a router is needed for that).

---

### 4. Real-world example
Think of the difference between a **megaphone** and an **office mailroom**:
- A **hub** is like someone using a megaphone in an open room—everyone hears every message, and if two people speak at once, nobody understands either (a collision).
- A **switch** is like a smart receptionist with a desk directory (the MAC table). When Alice drops a letter for Bob, the receptionist checks the directory, sees Bob sits at Desk 4, and delivers it only to Desk 4. If Bob isn't in the directory yet, the receptionist checks every desk once, notes where Bob replies from, and delivers directly next time.
- **VLANs** are like putting colored security badges on employees (Blue Team vs. Green Team) so mailroom runners only pass internal notes within the same team's badge group.

---

### 5. Technical example
On an Ubuntu Linux server (such as an AWS EC2 instance running Docker), the Linux kernel creates a **virtual Layer 2 switch** called a **Linux bridge** (for example, `docker0`). Each container's virtual Ethernet pair (`veth*`) plugs into a port on that bridge, just like physical servers plugging into a hardware switch.

```text
+-----------------------------------------------------------------------+
| Ubuntu EC2 Host                                                       |
|                                                                       |
|  +------------------+                    +------------------+         |
|  | Container A      |                    | Container B      |         |
|  | eth0             |                    | eth0             |         |
|  | 02:42:ac:11:00:02|                    | 02:42:ac:11:00:03|         |
|  +--------+---------+                    +---------+--------+         |
|           |                                        |                  |
|      [veth1a2b] (Port 1)                      [veth3c4d] (Port 2)     |
|           |                                        |                  |
|           +-----------------> +--------------------+                  |
|                               |                                       |
|                     +---------+---------+                             |
|                     | Linux Bridge      |  (Virtual L2 Switch)        |
|                     | (docker0)         |                             |
|                     | MAC Table (FDB)   |                             |
|                     +-------------------+                             |
+-----------------------------------------------------------------------+
```

Run the following command on Ubuntu to inspect the bridge's **Forwarding Database (FDB)**—Linux's MAC address table (`sudo` is **not** required to read this state):

```bash
bridge fdb show br docker0
```

**Sample Output:**
```text
02:42:ac:11:00:02 dev veth1a2b master docker0
02:42:ac:11:00:03 dev veth3c4d master docker0
33:33:00:00:00:01 dev veth1a2b self permanent
02:42:9f:3a:1c:01 dev docker0 vlan 1 master docker0 permanent
```

**Important parts of the output:**
- `02:42:ac:11:00:02` / `02:42:ac:11:00:03`: Learned MAC addresses of the containers plugged into the bridge.
- `dev veth1a2b` / `dev veth3c4d`: The virtual switch ports where those MAC addresses live.
- `master docker0`: Confirms these ports belong to the `docker0` bridge switch.
- `vlan 1` / `permanent`: Shows the default VLAN (`1`) and static entries belonging to the bridge interface itself (which do not expire).

To inspect VLAN assignments on a Linux bridge (when VLAN filtering is enabled; `sudo` is **not** required to view):

```bash
bridge vlan show
```

**Sample Output:**
```text
port              vlan-id
eth0              10 PVID Egress Untagged
eth1              20 PVID Egress Untagged
eth2              10
                  20
```

**Important parts of the output:**
- `eth0` / `eth1`: Access ports assigned to single VLANs (`10` and `20`). `PVID` sets the default VLAN for untagged incoming frames.
- `eth2`: A **trunk port** carrying multiple VLANs (`10` and `20`) using IEEE 802.1Q VLAN tags between switches or hypervisors.

---

### 6. Important points
- **Layer 2 vs. Layer 3:** Switches forward frames within the *same* subnet using **MAC addresses**; routers forward packets *between* different subnets using **IP addresses**.
- **Collision Domain vs. Broadcast Domain:**
  - Every switch port is its own **collision domain** (zero collisions in full-duplex mode).
  - By default, all ports on a switch share one **broadcast domain** (ARP and broadcast frames reach every port). **VLANs** split one physical switch into multiple broadcast domains.
- **Access vs. Trunk ports:**
  - **Access port:** Connects an end device (server, laptop) and belongs to **one** VLAN (traffic is untagged).
  - **Trunk port:** Connects switches together (or a switch to a hypervisor/router) and carries **multiple** VLANs using **802.1Q tags** (4-byte VLAN ID header inserted into the Ethernet frame).

| Feature | Hub (Layer 1) | Unmanaged Switch (Layer 2) | Managed Switch with VLANs (Layer 2) | Router (Layer 3) |
| :--- | :--- | :--- | :--- | :--- |
| **Forwarding decision** | None (repeats electrical signal) | MAC address table | MAC address table + VLAN ID | IP routing table |
| **Collision domains** | 1 shared domain | 1 per port | 1 per port | 1 per port |
| **Broadcast domains** | 1 shared domain | 1 shared domain | 1 per VLAN | 1 per interface/subnet |
| **Bandwidth efficiency** | Poor (shared medium) | High (dedicated per port) | High + segmented | High + inter-network routing |

---

### 7. DevOps relevance
- **Docker networking:** The default `docker0` network and user-defined Docker bridge networks are Linux kernel Layer 2 switches connecting containers via `veth` pairs. Knowing `bridge fdb show` helps debug container-to-container connectivity on the same host.
- **Kubernetes & CNI plugins:** Many Kubernetes clusters attach pods to a node-level Linux bridge or Open vSwitch (OVS) bridge. Pod traffic on the same node is switched at Layer 2 before hitting routing or overlay tunnels (like VXLAN) across nodes.
- **Bare-metal / Proxmox / VMware virtualization:** Hypervisors use virtual switches (`vmbr0`, vSphere vSwitch) with **802.1Q VLAN trunking** so VMs in Web, App, and Database tiers stay isolated on the same physical NICs.
- **AWS VPC behavior:** In AWS EC2, you do not configure physical switches or VLAN tags directly—AWS simulates Layer 2 switching inside its virtualized **Nitro** network fabric, and **Subnets** + **Security Groups** replace traditional VLAN segmentation. Still, broadcast/multicast traffic is blocked in AWS VPCs, which explains why certain L2-dependent tools behave differently in the cloud than on-prem.

---

### 8. Quick revision
- **Switching** operates at **Layer 2** and forwards frames inside a local network using **MAC addresses** learned in a **MAC address table**.
- A switch gives every port its own **collision domain**, eliminating the shared-wire collisions caused by hubs.
- Unknown destination MACs and broadcasts (`ff:ff:ff:ff:ff:ff`) are **flooded** to all other ports in the same **VLAN**.
- **VLANs (802.1Q)** logically split one physical switch into separate **broadcast domains**; **access ports** carry one VLAN, while **trunk ports** carry multiple tagged VLANs.
- In Linux/DevOps, **Linux bridges** (`docker0`, `br0`) act as software Layer 2 switches connecting containers and VMs.
