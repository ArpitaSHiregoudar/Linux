# The ip Command (iproute2)

### 1. What is it?
The `ip` command is the standard Linux utility for inspecting and configuring networking—covering network interfaces, IP addresses, routing tables, and neighbor caches—from the command line. It is part of the **iproute2** toolkit, which communicates directly with the Linux **kernel** (the core of the OS) using **Netlink** (a fast kernel-to-user-space messaging protocol) to read and update live network settings.

### 2. Why is it needed?
* **Replaces deprecated `net-tools`:** Older commands like `ifconfig`, `route`, and `arp` rely on legacy kernel APIs (`ioctl`) and are no longer maintained or installed by default on modern Linux distributions such as Ubuntu.
* **Unified single tool:** Instead of remembering different tools with inconsistent flags, `ip` manages interfaces (`link`), addresses (`addr`), paths (`route`), and MAC mappings (`neigh`) under one syntax.
* **Supports modern Linux networking:** Legacy `ifconfig` cannot properly display multiple IP addresses on one interface, **network namespaces** (isolated network stacks used by Docker/Kubernetes), policy-based routing, or virtual interfaces like `veth` and VXLAN.
* **Zero-downtime live debugging:** Engineers can inspect interface drops, MTU mismatches, gateway routes, and ARP failures in seconds without restarting networking services.

### 3. How does it work?
1. You run `ip [OPTIONS] OBJECT COMMAND` (for example, `ip addr show`).
2. The `ip` binary opens a **Netlink socket** directly to the Linux kernel's networking subsystem.
3. For read commands (`show` / `list`), the kernel dumps the current state of the requested subsystem (interfaces, IPs, routes, or ARP/NDP neighbor cache) back to `ip`, which formats and prints it. No `sudo` is needed for reading.
4. For write commands (`add`, `del`, `set`, `replace`), `ip` sends a Netlink instruction to modify kernel tables immediately in memory—requiring `sudo` (root or `CAP_NET_ADMIN` privilege).
5. Because changes apply directly to kernel memory, they take effect instantly but are **ephemeral** (lost on reboot unless saved in Netplan, `systemd-networkd`, or NetworkManager).

### 4. Real-world example
Imagine managing an office building's mail and entry desk using one master console with four tabs:
* **`ip link` (Physical Doors & Cables):** Shows which doors exist, whether they are unlocked (`UP`), whether a hallway is physically connected (`LOWER_UP`), and the maximum package size allowed through each door (`mtu`).
* **`ip addr` (Suite Numbers):** Shows the mailing addresses (IPs) assigned to each door—and one door can have multiple suite numbers.
* **`ip route` (Delivery Directions):** Tells the mail carrier where to send packages—deliver locally within the floor, or hand off everything else to the building's main mailroom (`default via` gateway).
* **`ip neigh` (Local Contact Directory):** Maps a local colleague's suite number (IP) to their physical desk badge ID (MAC address) so you do not have to shout across the room asking who owns that IP every time.

### 5. Technical example
Consider an Ubuntu Linux EC2 instance inside an AWS VPC (`10.0.1.0/24`) running Docker, accessed over SSH from your laptop:

```text
+-------------------------------------------------------------------+
|  Ubuntu EC2 Instance                                              |
|                                                                   |
|  [ docker0: 172.17.0.1/16 ] <--- virtual bridge for containers    |
|                                                                   |
|  [ ens5: 10.0.1.25/24 ] <------- Elastic Network Interface (ENI)  |
+-------------|-----------------------------------------------------+
              |  Default route -> via 10.0.1.1
              v
      [ AWS VPC Router: 10.0.1.1 ] (MAC: 0a:1b:2c:3d:4e:5f)
```

#### A. Inspecting Interfaces: `ip link`
* **Privileges:** No `sudo` required to view (`show`). `sudo` is required to modify (`set`).

```bash
ip link show
```

**Sample Output (illustrative):**
```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 0a:88:12:34:56:78 brd ff:ff:ff:ff:ff:ff
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN mode DEFAULT group default
    link/ether 02:42:ac:11:00:01 brd ff:ff:ff:ff:ff:ff
```

**Key fields explained:**
* `1:`, `2:`, `3:`: Kernel interface index numbers.
* `lo`, `ens5`, `docker0`: Interface names (`lo` is loopback, `ens5` is the AWS EC2 Elastic Network Interface, `docker0` is Docker's default bridge).
* `<BROADCAST,MULTICAST,UP,LOWER_UP>`: Interface flags. `UP` means enabled in software; `LOWER_UP` means physical/virtual link carrier is detected (`NO-CARRIER` on `docker0` means no containers are attached yet).
* `mtu 9001`: **Maximum Transmission Unit** in bytes (AWS EC2 often defaults to `9001` jumbo frames within a VPC; standard Ethernet is `1500`).
* `qdisc mq`: Queuing discipline (`mq` = multi-queue for high-throughput NICs).
* `state UP` / `DOWN`: Operational status of the interface.
* `link/ether 0a:88:12:34:56:78`: The interface's Layer 2 **MAC address**.

#### B. Inspecting IP Addresses: `ip addr`
* **Privileges:** No `sudo` required to view. `sudo` is required to add/delete IPs.

```bash
ip addr show
# Shortcut: ip -br addr   (brief, single-line summary per interface)
```

**Sample Output (illustrative):**
```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 0a:88:12:34:56:78 brd ff:ff:ff:ff:ff:ff
    inet 10.0.1.25/24 metric 100 brd 10.0.1.255 scope global dynamic ens5
       valid_lft 3102sec preferred_lft 3102sec
    inet6 fe80::888:12ff:fe34:5678/64 scope link
       valid_lft forever preferred_lft forever
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN mode DEFAULT group default
    link/ether 02:42:ac:11:00:01 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
```

**Key fields explained:**
* `inet 10.0.1.25/24`: IPv4 address (`10.0.1.25`) and CIDR subnet mask (`/24`, meaning `255.255.255.0`).
* `brd 10.0.1.255`: Broadcast address for that subnet.
* `scope global` / `scope host` / `scope link`: Reachability scope (`global` = valid across networks, `host` = only inside this machine, `link` = only on the local link like `fe80::/64` IPv6 link-local).
* `dynamic`: Address was leased via **DHCP** (by AWS VPC), rather than statically configured.
* `valid_lft 3102sec`: Remaining DHCP lease lifetime before renewal is required.

#### C. Inspecting Routing Table: `ip route`
* **Privileges:** No `sudo` required to view. `sudo` is required to add/modify routes.

```bash
ip route show
```

**Sample Output (illustrative):**
```text
default via 10.0.1.1 dev ens5 proto dhcp src 10.0.1.25 metric 100
10.0.1.0/24 dev ens5 proto kernel scope link src 10.0.1.25 metric 100
10.0.1.1 dev ens5 proto dhcp scope link src 10.0.1.25 metric 100
169.254.169.254 via 10.0.1.1 dev ens5 proto dhcp src 10.0.1.25 metric 100
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
```

**Key fields explained:**
* `default via 10.0.1.1 dev ens5`: The **default gateway** (`0.0.0.0/0`). Any traffic without a more specific route goes to `10.0.1.1` out of `ens5`.
* `10.0.1.0/24 dev ens5 ... scope link`: Direct subnet route—hosts in `10.0.1.0/24` are reached directly on `ens5` without a router.
* `proto kernel` vs `proto dhcp`: Who installed the route (`kernel` automatically when the IP was added, or `dhcp` from the VPC DHCP server).
* `src 10.0.1.25`: Preferred source IP the kernel uses when sending packets matching this route.
* `metric 100`: Route priority (lower number = higher preference when multiple routes exist).
* `linkdown`: Indicates the outgoing interface (`docker0`) currently has no active carrier.

#### D. Inspecting Neighbor (ARP / NDP) Cache: `ip neigh`
* **Privileges:** No `sudo` required to view. `sudo` is required to add/flush entries.

```bash
ip neigh show
```

**Sample Output (illustrative):**
```text
10.0.1.1 dev ens5 lladdr 0a:1b:2c:3d:4e:5f REACHABLE
10.0.1.40 dev ens5 lladdr 0a:99:aa:bb:cc:dd STALE
10.0.1.99 dev ens5 FAILED
```

**Key fields explained:**
* `10.0.1.1`: Target neighbor IP on the local subnet.
* `dev ens5`: Interface used to reach this neighbor.
* `lladdr 0a:1b:2c:3d:4e:5f`: Link-layer (MAC) address learned via ARP (IPv4) or NDP (IPv6).
* State flags:
  * `REACHABLE`: Recently verified and valid.
  * `STALE`: Entry exists, but hasn't been confirmed recently; kernel will re-verify when traffic resumes.
  * `FAILED`: ARP resolution received no reply (host is down, wrong subnet, or blocked at Layer 2).

#### E. Modifying State (Requires `sudo`)
```bash
# Bring an interface up or down
sudo ip link set dev eth1 up

# Temporarily add a secondary IP to ens5
sudo ip addr add 10.0.1.26/24 dev ens5

# Check which exact route and source IP will be used to reach 8.8.8.8 (no sudo needed)
ip route get 8.8.8.8
```

### 6. Important points
* **Common `ip` Flags:**
  * `-c` (or `-color`): Colorizes output for readability (`ip -c a`).
  * `-br`: Brief, tabular output (`ip -br link`, `ip -br addr`).
  * `-4` / `-6`: Filter to IPv4 or IPv6 only (`ip -4 addr`).
  * `-s`: Show packet/byte statistics and drops (`ip -s link`).
* **Shorthand abbreviations:** `ip` allows prefix abbreviations—`ip a` (`ip addr`), `ip l` (`ip link`), `ip r` (`ip route`), `ip n` (`ip neigh`).
* **Not persistent across reboots:** Everything configured via `ip` lives only in kernel memory. Persist production changes in Netplan (`/etc/netplan/*.yaml` on Ubuntu), `systemd-networkd`, or NetworkManager.
* **Legacy `net-tools` vs `iproute2` comparison:**

| Task | Legacy (`net-tools`) | Modern (`iproute2`) |
| :--- | :--- | :--- |
| Show interfaces & IPs | `ifconfig -a` | `ip addr show` (`ip a`) |
| Enable / disable NIC | `ifconfig eth0 up` | `sudo ip link set eth0 up` |
| Show routing table | `route -n` | `ip route show` (`ip r`) |
| Add static route | `route add -net ...` | `sudo ip route add ...` |
| Show ARP table | `arp -n` | `ip neigh show` (`ip n`) |
| Interface packet stats | `netstat -i` | `ip -s link` |

### 7. DevOps relevance
* **AWS EC2 & VPC troubleshooting:** Verify that secondary private IPs attached to an ENI are actually bound in the OS (`ip addr`), check jumbo frame `mtu 9001` settings, and test route selection to VPC endpoints or NAT gateways (`ip route get <target-ip>`).
* **Docker networking:** Inspect `docker0` and custom bridge interfaces, plus `veth*` virtual Ethernet pairs connecting containers to the host bridge (`ip -br link`).
* **Kubernetes & CNI debugging:** Inspect pod network namespaces (`sudo ip netns exec <ns> ip addr` or `nsenter`) when Calico, Cilium, or Flannel routes or `veth` links fail to forward pod traffic.
* **CI/CD & automation runners:** In GitHub Actions or self-hosted Linux runners, `ip -br addr` and `ip route` are standard diagnostic steps to verify VPN tunnels, WireGuard peers, or runner subnet access before deployments.

### 8. Quick revision
* `ip` (from `iproute2`) talks to the Linux kernel over **Netlink** and replaces deprecated `ifconfig`, `route`, and `arp`.
* Use the four core objects daily: `ip link` (Layer 2 NICs & MTU), `ip addr` (Layer 3 IPs), `ip route` (forwarding paths & gateways), and `ip neigh` (ARP/MAC cache).
* `ip -br -c addr` and `ip -s link` give fast, readable overviews of assigned IPs, link states (`UP` / `LOWER_UP`), and packet drops.
* Viewing state needs no `sudo`; modifying interfaces, IPs, routes, or neighbors requires `sudo` and is **temporary until reboot** unless saved in Netplan or `systemd-networkd`.
* Use `ip route get <IP>` to instantly see which interface, gateway, and source IP Linux will pick for a destination.
