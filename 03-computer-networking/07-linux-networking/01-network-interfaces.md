# Linux Network Interfaces

### 1. What is it?
A **Linux network interface** is a software abstraction in the Linux kernel that represents a connection point for sending and receiving network packets. It can correspond to a physical/cloud network card (like `ens5` on AWS EC2) or a purely virtual device inside memory (like `lo`, `docker0`, or a `veth` pair). Every network packet entering or leaving a Linux machine passes through a network interface.

### 2. Why is it needed?
- **Hardware and virtual abstraction:** Applications (like Nginx or `curl`) do not need to know about NIC hardware drivers or virtual switches; they simply bind to an IP address on an interface.
- **Traffic isolation and routing:** Different interfaces separate local machine traffic (`lo`), VPC/internet traffic (`ens5`), and container traffic (`docker0` / `veth`).
- **Per-link configuration:** Each interface independently manages its own IP address, **MAC address** (hardware/virtual Layer 2 identifier), **MTU** (maximum packet size), and **UP/DOWN** link state.
- **Container & cloud networking:** Virtual interfaces make it possible to run isolated containers (Docker/Kubernetes) and attach multiple cloud network cards (**ENIs** on AWS) on a single Linux host.

### 3. How does it work?
1. **Interface registration:** At boot (or when a container starts), the Linux kernel creates interface objects in `/sys/class/net/` and assigns names (e.g., `lo`, `ens5`, `docker0`).
2. **State activation:** An interface must be set to **`UP`** (administratively enabled) before the kernel allows traffic through it. If a link is **`DOWN`**, packets are dropped immediately.
3. **Address & MTU assignment:** An IP address (e.g., `10.0.1.25/24`) and **MTU** (Maximum Transmission Unit, typically `1500` bytes) are assigned via `systemd-networkd` / Netplan (Ubuntu), DHCP, or `ip` commands.
4. **Packet transmission (egress):** When an app sends data, the kernel consults the routing table, picks the outgoing interface, checks the MTU (fragmenting or dropping oversized packets), wraps the packet in a frame, and passes it to the interface driver or virtual bridge.
5. **Packet reception (ingress):** Incoming frames arrive at the interface, get stripped of Layer 2 headers, and are handed to the kernel's TCP/IP stack for delivery to the listening socket.

### 4. Real-world example
Think of a Linux server as an **office building** and its network interfaces as **doors and internal intercoms**:
- **`lo` (Loopback)** is the building's **internal intercom**—talking to yourself inside the same building without ever stepping outside.
- **`eth0` / `ens5`** is the **main front door** connected to the street (the AWS VPC / internet).
- **`docker0`** is an **internal hallway switchboard** connecting small private cubicles (containers) inside the building.
- **`veth` pair** is a **two-ended hallway cable** running from a cubicle's wall jack (`eth0` inside the container) to the hallway switchboard (`veth...` on the host).
- **UP/DOWN** is whether a door is **unlocked or locked**, and **MTU** is the **maximum box size** that fits through that doorway without unpacking.

### 5. Technical example
On an **Ubuntu AWS EC2 instance (Nitro-based)** running **Docker**, your host typically has `lo`, `ens5` (AWS ENI), `docker0`, and a `veth` pair connecting a running Nginx container.

```text
+-------------------------------------------------------------------+
|  Ubuntu EC2 Host (10.0.1.25/24)                                   |
|                                                                   |
|  [lo: 127.0.0.1/8, MTU 65536]  <-- Localhost-only traffic         |
|                                                                   |
|  [ens5: 10.0.1.25/24, MTU 9001 or 1500]  <--->  AWS VPC Subnet    |
|         ^                                                         |
|         | (NAT / IP forwarding)                                   |
|         v                                                         |
|  [docker0: 172.17.0.1/16, MTU 1500]  (Virtual Linux Bridge)       |
|         |                                                         |
|     [veth4a9b1c@if2]  <== Virtual Patch Cable (veth pair) ==>     |
|                                    |                              |
|                          +---------v--------------------------+   |
|                          | Nginx Container (Network Namespace)|   |
|                          | [eth0@if3: 172.17.0.2/16, MTU 1500]|   |
|                          +------------------------------------+   |
+-------------------------------------------------------------------+
```

#### Inspect interfaces, IPs, MTUs, and UP/DOWN states
Viewing network interfaces does **not** require `sudo`:

```bash
ip addr show
```

**Sample Output** (illustrative):
```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever

2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    link/ether 0a:1b:2c:3d:4e:5f brd ff:ff:ff:ff:ff:ff
    altname enp0s5
    inet 10.0.1.25/24 metric 100 brd 10.0.1.255 scope global dynamic ens5
       valid_lft 2890sec preferred_lft 2890sec

3: docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 02:42:ac:11:00:01 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever

4: veth4a9b1c@if3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master docker0 state UP group default
    link/ether 8e:3a:11:9c:44:10 brd ff:ff:ff:ff:ff:ff
```

**Key parts of the output explained:**
- **`<...,UP,LOWER_UP>`**: `UP` means the admin enabled the interface; `LOWER_UP` means the physical/virtual cable link is active.
- **`state UP` vs `state UNKNOWN`**: `ens5`, `docker0`, and `veth4a9b1c` show `state UP`. `lo` normally reports `state UNKNOWN` because it has no physical carrier—this is completely healthy.
- **`mtu 9001` / `mtu 1500` / `mtu 65536`**: Max packet size in bytes. AWS EC2 Nitro instances often default `ens5` to `9001` (jumbo frames inside VPC) or `1500` (standard Ethernet).
- **`master docker0`**: Shows that `veth4a9b1c` is plugged into the `docker0` virtual bridge.
- **`@if3`**: Indicates the peer end of this `veth` pair is interface index `3` inside the container's network namespace.

#### Change interface state or MTU (requires `sudo`)
Modifying interface state, IP, or MTU changes kernel networking configuration and requires **`sudo`**:

```bash
# Bring a secondary interface DOWN or UP (never run DOWN on ens5 over SSH!)
sudo ip link set dev docker0 down
sudo ip link set dev docker0 up

# Change MTU temporarily (e.g., to fix VPN/tunnel packet drops)
sudo ip link set dev ens5 mtu 1500
```

**Sample Output:**
```text
(No output on success; exit code 0)
```
Verify afterward with `ip link show dev docker0` (no `sudo` needed). Note that `ip` changes are temporary and reset on reboot unless saved in `/etc/netplan/*.yaml` on Ubuntu.

### 6. Important points

| Interface | Type | Typical IP / Role | Typical MTU | Key Detail |
| :--- | :--- | :--- | :--- | :--- |
| **`lo`** | Virtual loopback | `127.0.0.1/8` (`::1`) | `65536` | Host-internal traffic only; `state UNKNOWN` is normal |
| **`eth0` / `ens5`** | Physical / Cloud NIC | VPC private IP (e.g., `10.0.1.25/24`) | `1500` or `9001` | `eth0` = legacy/container naming; `ens5` = AWS EC2 Nitro |
| **`docker0`** | Virtual Linux bridge | `172.17.0.1/16` | `1500` | Acts as a virtual L2 switch & gateway for default containers |
| **`veth` pair** | Virtual patch cable | No IP on host end; IP on container end | `1500` | Always created in pairs; connects namespaces to bridges |

- **Never bring down your active SSH interface:** Running `sudo ip link set dev ens5 down` over SSH immediately locks you out of the EC2 instance until you reboot or recover it via AWS console.
- **MTU mismatches cause silent hangs:** If a host sends `9001`-byte packets over a VPN or tunnel with an MTU of `1400` and ICMP "Fragmentation Needed" is blocked, TCP handshakes succeed while large responses hang.
- **Persistent vs runtime config:** Commands using `ip addr` / `ip link` are lost after reboot. On Ubuntu EC2, persistent network config lives in `/etc/netplan/` (applied with `sudo netplan apply`).
- **UP vs LOWER_UP:** An interface can be `UP` (enabled by admin) yet have `NO-CARRIER` / `state DOWN` (no link/plug connected). Both `UP` and `LOWER_UP` are required to pass traffic.

### 7. DevOps relevance
- **Linux Administration & Troubleshooting:** Checking `ip a` and `ip -s link` (packet drops/errors) is step one when a service isn't reachable or when diagnosing MTU blackholes.
- **AWS EC2:** Older instances and containers name the primary NIC `eth0`, whereas modern EC2 Nitro instances use `ens5` (and attach secondary **ENIs** as `ens6`, `ens7`). Misconfigured multi-ENI routing causes asymmetric routing failures.
- **Docker:** Understanding `docker0` and `veth` pairs explains how containers share the host kernel yet remain isolated, and why exposing ports (`-p 8080:80`) works via host NAT rules.
- **Kubernetes:** CNI plugins (Calico, Flannel, AWS VPC CNI) automate creating `veth` pairs for every Pod and wiring them to host interfaces or bridges—often requiring tuned MTUs (e.g., `1450` for VXLAN overlays).
- **CI/CD Runners:** Self-hosted GitHub Actions runners using Docker-in-Docker or custom VPC tunnels frequently hit MTU or `docker0` subnet overlap issues (e.g., `172.17.0.0/16` colliding with corporate private networks).

### 8. Quick revision
- **`lo`** handles internal host traffic (`127.0.0.1`, MTU `65536`); **`eth0` / `ens5`** connects the host/EC2 instance to the real or cloud VPC network.
- **`docker0`** is a virtual switch (bridge) on the host, and **`veth` pairs** act as two-ended virtual cables linking containers to it.
- Both **`UP`** (admin enabled) and **`LOWER_UP`** (link active) are needed for traffic; **`MTU`** defines the largest packet size an interface can send without fragmentation.
- `ip addr` / `ip link` are read-only without `sudo`, while changing states, IPs, or MTUs requires `sudo` (and Netplan for persistence across reboots).
