# MAC Address

### 1. What is it?
A **MAC (Media Access Control) address** is a unique 48-bit (6-byte) hardware identifier assigned to a **NIC (Network Interface Card)**—the physical or virtual network adapter that connects a device to a network. It operates at **Layer 2 (Data Link Layer)** of the OSI model and is used to deliver data **frames** (Layer 2 packets) between devices on the same local network. It is usually written as six pairs of hexadecimal digits separated by colons, such as `02:42:ac:11:00:02`.

---

### 2. Why is it needed?
* **Local Delivery on a LAN:** IP addresses route traffic across different networks, but switches on a local area network (LAN) do not read IP headers—they forward frames using MAC addresses.
* **Device Identification Before IP Assignment:** A brand-new server or laptop has no IP address when it boots. Its MAC address lets the **DHCP (Dynamic Host Configuration Protocol)** server identify the device and lease it an IP address.
* **Preventing Collisions on Shared Links:** Every interface on the same Layer 2 broadcast domain needs a distinct hardware address so switches know which physical port leads to which device.
* **Stable Hardware Identity:** While a device's IP address changes whenever it joins a new Wi-Fi network or restarts an EC2 instance without an Elastic IP, the physical MAC address stays tied to the network interface (unless intentionally changed in software).

---

### 3. How does it work?
1. **48-bit Structure (OUI + NIC ID):** A MAC address consists of 48 bits (12 hex characters), split into two 24-bit halves:
   * **OUI (Organizationally Unique Identifier) — First 24 bits (first 3 bytes):** Assigned by the IEEE to the hardware manufacturer (for example, Intel, Apple, or Amazon).
   * **NIC Specific / Device ID — Last 24 bits (last 3 bytes):** Assigned by the manufacturer to uniquely identify that specific network interface.
2. **Frame Encapsulation:** When your Linux server sends data to another host on the same subnet, the OS wraps the Layer 3 IP packet inside a Layer 2 Ethernet frame containing the **Source MAC** and **Destination MAC**.
3. **ARP Resolution (Finding the Target MAC):** If the sender only knows the destination IP on the local subnet, it sends an **ARP (Address Resolution Protocol)** broadcast to `ff:ff:ff:ff:ff:ff` asking, *"Who has this IP?"* The target replies with its MAC address.
4. **Switch Forwarding:** The Layer 2 switch reads the Destination MAC, checks its **MAC address table** (which maps MAC addresses to switch ports), and forwards the frame only out of the matching port.
5. **Router Boundary (Layer 2 vs Layer 3):** When traffic leaves the local subnet (for example, going out to the internet), the Destination MAC is set to the **default gateway (router)** MAC. At every router hop, the Layer 2 MAC addresses are stripped and replaced for the next link, while the Layer 3 Source and Destination IP addresses stay intact end-to-end.

---

### 4. Real-world example
Think of an **IP address** as your **mailing street address** and a **MAC address** as your **physical fingerprint or apartment door number inside a building**.
* If you send a package across the country, postal hubs read the street address (Layer 3 IP) to move it from city to city.
* Once the package reaches your apartment building's front desk (the local switch/gateway), the courier does not look at the city or zip code anymore—they walk it straight to the exact apartment door (Layer 2 MAC) on that floor.

---

### 5. Technical example

#### MAC Address Breakdown
```text
+-----------------------------------+-----------------------------------+
|      First 24 bits (3 bytes)      |      Last 24 bits (3 bytes)       |
|   OUI (Vendor / Manufacturer ID)  |    NIC ID (Device-specific ID)    |
+-----------------------------------+-----------------------------------+
|            02 : 42 : ac           |            11 : 00 : 02           |
+-----------------------------------+-----------------------------------+
```

#### Layer 2 MAC vs Layer 3 IP Across a Router Hop
```text
[Ubuntu EC2 / Client]  ------->  [VPC Router / Gateway]  ------->  [Remote Server]
Src IP:  10.0.1.10               (Keeps same Src/Dst IP)           Src IP:  10.0.1.10
Dst IP:  93.184.216.34                                             Dst IP:  93.184.216.34
Src MAC: 0a:1b:2c:3d:4e:5f       Src MAC: 0a:ff:ee:dd:cc:bb       (New link MACs)
Dst MAC: 0a:ff:ee:dd:cc:bb       Dst MAC: <next-hop-mac>
```

#### Viewing MAC Addresses on Ubuntu Linux
You can inspect the MAC address of every network interface using `ip link show` (no `sudo` required for viewing):

```bash
ip link show
```

**Sample Output (illustrative):**
```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 0a:1b:2c:3d:4e:5f brd ff:ff:ff:ff:ff:ff
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN mode DEFAULT group default
    link/ether 02:42:ac:11:00:01 brd ff:ff:ff:ff:ff:ff
```

**Understanding the output:**
* `lo` (`link/loopback 00:00:00:00:00:00`): The internal loopback interface (`127.0.0.1`) used for local process communication; it has no real hardware MAC.
* `eth0` (`link/ether 0a:1b:2c:3d:4e:5f`): The primary Ethernet interface (for example, an AWS EC2 ENI). `0a:1b:2c:3d:4e:5f` is its 48-bit MAC address.
* `brd ff:ff:ff:ff:ff:ff`: The Layer 2 **broadcast MAC address**—frames sent here go to every device in the same subnet.
* `docker0` (`02:42:ac:11:00:01`): A virtual bridge created by Docker. Notice the `02:` prefix, which marks it as a **locally administered** (software-generated) MAC rather than a burned-in hardware address.

---

### 6. Important points

| Feature | MAC Address (Layer 2) | IP Address (Layer 3) |
| :--- | :--- | :--- |
| **OSI Layer** | Data Link Layer (Layer 2) | Network Layer (Layer 3) |
| **Size & Format** | 48 bits, hex (`0a:1b:2c:3d:4e:5f`) | 32 bits IPv4 (`10.0.1.10`) / 128 bits IPv6 |
| **Assigned By** | Hardware vendor (burned-in) or OS/hypervisor | Network admin, DHCP, or cloud VPC |
| **Scope** | Local subnet / broadcast domain only | End-to-end across routed networks |
| **Changes on Move?** | Usually stays fixed with the NIC | Changes when moving to a new network |

* **Special Broadcast MAC:** `ff:ff:ff:ff:ff:ff` targets every host on the local Layer 2 segment.
* **Burned-In vs Spoofed/Virtual MACs:** Physical NICs come with a **BIA (Burned-In Address)** in firmware, but Linux (`ip link set dev eth0 address ...`, requires `sudo`), hypervisors, and container runtimes can assign virtual MACs.
* **Locally Administered Bit:** If the second hex character of the first byte is `2`, `6`, `a`, or `e` (like `02:42:...`), the MAC is locally administered rather than globally unique from a vendor OUI.
* **Not Routed Over the Internet:** Routers drop Layer 2 headers at every hop, so a remote web server on the internet never sees your laptop's MAC address.

---

### 7. DevOps relevance
* **Linux Administration & Netplan:** On Ubuntu servers, Netplan (`match: macaddress`) or `udev` rules bind interface names (`eth0`, `ens5`) and static IP configurations to a specific MAC address so configurations stay consistent across reboots.
* **AWS EC2 & ENIs:** Every **ENI (Elastic Network Interface)** in an AWS VPC gets its own virtual MAC address. You can view it via `ip link show` or EC2 instance metadata (`mac`) when debugging multi-ENI routing or packet captures (`tcpdump -e`).
* **Docker & Kubernetes:** Every container gets a `veth` (virtual Ethernet) pair with a software-generated MAC address (often starting with `02:42:` in Docker). CNI plugins like Calico or Cilium rely on MAC-to-IP mappings and ARP/eBPF to route pod traffic across nodes.
* **Troubleshooting Packet Drops:** When `ping` fails inside a subnet or VPC, checking `ip link show` (is the interface `UP`?) and `ip neigh show` (did ARP resolve the target MAC?) quickly isolates Layer 2 vs Layer 3 issues.

---

### 8. Quick revision
* A **MAC address** is a 48-bit (6-byte) hexadecimal Layer 2 address used for frame delivery on a local network.
* It is split into a 24-bit **OUI** (vendor ID) and a 24-bit **NIC ID** (device-specific ID).
* **Layer 2 (MAC)** handles hop-by-hop local delivery and changes at every router, while **Layer 3 (IP)** handles end-to-end routing across networks.
* `ff:ff:ff:ff:ff:ff` is the Layer 2 broadcast address used by protocols like ARP and DHCP.
* Run `ip link show` (no `sudo` needed) on Linux to view interface names, link state, and `link/ether` MAC addresses.
