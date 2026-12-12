# IPv4 and IPv6

### 1. What is it?
**IPv4** (Internet Protocol version 4) and **IPv6** (Internet Protocol version 6) are the two addressing systems used to give devices unique **IP addresses** (logical network identifiers) on a network or the internet. IPv4 uses a **32-bit** number written as four decimal numbers separated by dots (for example, `192.168.1.10`), while IPv6 uses a **128-bit** number written as eight groups of **hexadecimal** (base-16, using `0–9` and `a–f`) values separated by colons (for example, `2001:db8:85a3::8a2e:370:7334`).

### 2. Why is it needed?
* **IPv4 address exhaustion:** A 32-bit address space only allows about **4.3 billion** (`2^32`) total addresses, which ran out globally as smartphones, cloud servers, and **IoT** (Internet of Things) devices multiplied.
* **Massive address space with IPv6:** A 128-bit address space provides roughly **340 undecillion** (`2^128`) addresses—more than enough to give every device its own globally unique IP without running out.
* **Eliminating NAT complexity:** Because IPv4 addresses are scarce, networks rely heavily on **NAT** (Network Address Translation, a method that maps many private IPs behind one public IP), which adds cost, state tracking, and debugging overhead; IPv6 restores direct end-to-end connectivity.
* **Coexistence via Dual-Stack:** Since much of the internet still uses IPv4 while modern networks adopt IPv6, **dual-stack** mode allows a server or **VPC** (Virtual Private Cloud, an isolated virtual network in AWS) to run both IPv4 and IPv6 at the same time.

### 3. How does it work?
1. **Address assignment:** An operating system interface (like `eth0` or `ens5` on Linux) receives an IPv4 address (usually via **DHCP**, a protocol that automatically assigns IPs) and/or an IPv6 address (via **SLAAC**, Stateless Address Autoconfiguration where a device builds its own IP from router advertisements, or DHCPv6).
2. **DNS resolution:** When an application connects to a domain name (such as `api.example.com`), **DNS** (Domain Name System, the internet's phonebook) returns an **A record** for IPv4 and/or an **AAAA record** ("quad-A") for IPv6.
3. **Protocol selection (Happy Eyeballs):** On a **dual-stack** client (supporting both IPv4 and IPv6), the OS typically prefers IPv6 and quickly falls back to IPv4 if IPv6 fails or is slow.
4. **Packet routing:** Routers inspect the destination IP in the packet header—32-bit for IPv4 or 128-bit for IPv6—and forward the packet hop by hop to the destination.
5. **AWS VPC Dual-Stack flow:** An AWS VPC has a primary IPv4 **CIDR** (Classless Inter-Domain Routing, an IP range notation like `10.0.0.0/16`) block plus an Amazon-provided `/56` IPv6 CIDR block; subnets get both an IPv4 range (e.g., `/24`) and an IPv6 `/64` range, so EC2 instances receive both IP types on the same network interface.

### 4. Real-world example
Think of **IPv4** like 7-digit local phone numbers in a fast-growing city: eventually the city runs out of numbers, so apartment buildings share one main receptionist number with internal extensions (**NAT**). **IPv6** is like switching to a 16-digit global numbering system where every single person gets their own direct line without needing a receptionist to translate extensions. Running **dual-stack** is like a business listing both its old local number and its new direct line so every caller can reach it during the transition.

### 5. Technical example
Consider an Ubuntu Linux EC2 instance inside a **dual-stack AWS VPC** accessed from a Windows laptop over SSH:

```text
+-------------------------------------------------------------------+
| AWS Dual-Stack VPC (IPv4: 10.0.0.0/16 | IPv6: 2600:1f18:abcd::/56)|
|                                                                   |
|  +-------------------------------------------------------------+  |
|  | Public Subnet (10.0.1.0/24 | 2600:1f18:abcd:0100::/64)      |  |
|  |                                                             |  |
|  |  +-----------------------+       Internet Gateway (IGW)     |  |
|  |  | Ubuntu EC2 (ens5)     |<-------------------------------->+----> Internet
|  |  | IPv4: 10.0.1.25       |   Routes IPv4 (0.0.0.0/0)        |  |
|  |  | IPv6: 2600:1f18:...:5 |   Routes IPv6 (::/0)             |  |
|  |  +-----------------------+                                  |  |
|  +-------------------------------------------------------------+  |
+-------------------------------------------------------------------+
```

On the Ubuntu EC2 instance, inspect the IPv4 and IPv6 addresses assigned to the network interface (no `sudo` needed for read-only inspection):

```bash
ip addr show dev ens5
```

**Sample Output** (illustrative):

```text
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    link/ether 0a:1b:2c:3d:4e:5f brd ff:ff:ff:ff:ff:ff
    inet 10.0.1.25/24 metric 100 brd 10.0.1.255 scope global dynamic ens5
       valid_lft 3542sec preferred_lft 3542sec
    inet6 2600:1f18:abcd:100:2a:ff:fe11:2233/128 scope global dynamic noprefixroute
       valid_lft 400sec preferred_lft 120sec
    inet6 fe80::81b:2cff:fe3d:4e5f/64 scope link
       valid_lft forever preferred_lft forever
```

**Output explanation:**
* `inet 10.0.1.25/24`: The private **IPv4** address assigned by the AWS VPC DHCP server.
* `inet6 2600:1f18:abcd:100:2a:ff:fe11:2233/128 scope global`: The globally routable **IPv6** address assigned in the dual-stack subnet.
* `inet6 fe80::.../64 scope link`: A **link-local** IPv6 address (valid only on the local subnet, used for neighbor discovery and routing).

To test connectivity separately over IPv4 and IPv6 (no `sudo` needed):

```bash
curl -4 -I https://ifconfig.co
curl -6 -I https://ifconfig.co
```

**Sample Output** (illustrative):

```text
HTTP/2 200
...
```

* `-4` forces IPv4; `-6` forces IPv6. If `curl -6` fails with `Network is unreachable`, IPv6 routing or security group rules are missing.

### 6. Important points
* **Comparison: IPv4 vs IPv6**

| Feature | IPv4 | IPv6 |
| :--- | :--- | :--- |
| **Address Size** | 32-bit (4 bytes) | 128-bit (16 bytes) |
| **Total Addresses** | ~4.3 billion (`2^32`) | ~340 undecillion (`2^128`) |
| **Notation** | Dotted decimal (`192.0.2.10`) | Colon-separated hexadecimal (`2001:db8::1`) |
| **Zero Compression** | Not supported | Supported once per address using `::` |
| **Header Structure** | Variable length (20–60 bytes) with options | Fixed 40-byte header (simpler for routers) |
| **NAT Usage** | Widely required due to IP scarcity | Usually unnecessary (globally unique IPs) |
| **Broadcast Support** | Yes (e.g., `255.255.255.255`) | No broadcast; uses **multicast** (one-to-many) |
| **Auto-configuration** | DHCP | SLAAC or DHCPv6 |
| **Loopback Address** | `127.0.0.1` | `::1` |
| **Default Route** | `0.0.0.0/0` | `::/0` |
| **DNS Record Type** | `A` | `AAAA` |

* **IPv6 shortening rules:** Leading zeros in each 16-bit block can be dropped (`0db8` → `db8`), and one contiguous run of all-zero blocks can be replaced with `::` (only once per address to avoid ambiguity).
* **IPv6 has no private-vs-NAT model like IPv4:** Global Unicast Addresses (`2000::/3`) are publicly routable, while Unique Local Addresses (`fc00::/7`) are meant for private internal communication without internet routing.

### 7. DevOps relevance
* **AWS VPC & Cost Optimization:** AWS charges for **public IPv4 addresses** (even when attached to running EC2 instances or NAT Gateways), whereas IPv6 addresses are free. Migrating workloads to **dual-stack** or IPv6-only subnets with an **Egress-Only Internet Gateway** (allows outbound IPv6 traffic while blocking unsolicited inbound connections) lowers AWS networking costs.
* **Security Groups & Firewalls:** In AWS Security Groups, Terraform, or Linux `ufw`/`nftables`, opening `0.0.0.0/0` only allows IPv4; you must explicitly add `::/0` (or specific IPv6 CIDRs) to permit or restrict IPv6 traffic.
* **Nginx & Web Servers:** To accept both IPv4 and IPv6 connections in Nginx, configure both `listen 80;` and `listen [::]:80;` (note the square brackets around IPv6 addresses in configs and URLs like `http://[::1]:8080`).
* **Docker & Kubernetes:** Docker bridges default to IPv4 unless IPv6 is explicitly enabled in `/etc/docker/daemon.json`. Kubernetes supports **IPv4/IPv6 dual-stack** clusters so Pods and Services can get both IP types simultaneously.
* **CI/CD (GitHub Actions):** GitHub-hosted runners primarily use IPv4 by default; if your runner deploys to an IPv6-only server, either use a dual-stack endpoint, a self-hosted runner with IPv6 enabled, or an IPv4 proxy/bastion.

### 8. Quick revision
* **IPv4** is **32-bit** (~4.3 billion addresses, dotted decimal); **IPv6** is **128-bit** (~340 undecillion addresses, hexadecimal with colons).
* **IPv6 exists** primarily to solve IPv4 exhaustion, simplify packet headers, and remove the dependency on NAT.
* **Dual-stack** lets hosts and AWS VPCs run IPv4 (`0.0.0.0/0`, DNS `A`) and IPv6 (`::/0`, DNS `AAAA`) side by side during transition.
* IPv6 replaces **broadcast** with **multicast**, uses `::1` for loopback, and compresses one group of zeros with `::`.
* In cloud and DevOps, enabling dual-stack reduces public IPv4/NAT costs in AWS, but requires separate `::/0` firewall rules and `[::]` web server listeners.
