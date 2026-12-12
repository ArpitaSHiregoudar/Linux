# DHCP (Dynamic Host Configuration Protocol)

### 1. What is it?
**DHCP (Dynamic Host Configuration Protocol)** is a network protocol that automatically assigns IP addresses and network settings to devices when they join a network. Instead of an administrator manually typing an IP address, **subnet mask** (which defines the network size), **default gateway** (the router used to exit the local network), and **DNS server** (which translates domain names to IPs) on every machine, a **DHCP server** hands them out dynamically for a temporary period called a **lease**.

---

### 2. Why is it needed?
* **Eliminates manual configuration:** Configuring thousands of laptops, servers, or cloud VMs by hand does not scale and slows down deployments.
* **Prevents IP conflicts:** Two devices using the same IP on a network break connectivity; a DHCP server tracks which IPs are in use so duplicates are avoided.
* **Efficient IP reuse:** When a device disconnects or a VM is terminated, its IP lease expires and returns to the pool for another device to use.
* **Centralized network updates:** If your DNS server or default gateway changes, you update the DHCP server once instead of editing configuration files on every host.

---

### 3. How does it work?
DHCP uses **UDP** (User Datagram Protocol) on ports **67** (server) and **68** (client). Obtaining an IP follows the four-step **DORA** process, followed by ongoing lease management:

1. **Discover (`DHCPDISCOVER`):** A newly connected client has no IP yet (`0.0.0.0`), so it sends a broadcast message (`255.255.255.255`) asking, *"Is there a DHCP server out there?"*
2. **Offer (`DHCPOFFER`):** One or more DHCP servers reply with an available IP address, subnet mask, default gateway, DNS server, and **lease time**.
3. **Request (`DHCPREQUEST`):** The client broadcasts a confirmation accepting one specific offer (and implicitly declining offers from any other DHCP servers).
4. **Acknowledge (`DHCPACK`):** The chosen server records the assignment, starts the lease timer, and sends final confirmation so the client can configure its network interface.
5. **Lease Renewal & Release:**
   * At **50% of the lease time (T1)**, the client sends a direct (unicast) `DHCPREQUEST` to renew the lease.
   * At **87.5% of the lease time (T2)**, if the original server did not reply, the client broadcasts `DHCPREQUEST` to any available DHCP server.
   * On a clean shutdown, the client sends `DHCPRELEASE` to return the IP immediately; if the lease expires unrenewed, the client stops using the IP and restarts DORA.

---

### 4. Real-world example
Think of DHCP like **checking into a hotel**:
* You walk up to the front desk without a room (**Discover**).
* The receptionist checks vacant rooms and says, *"Room 304 is free for 3 nights"* (**Offer**).
* You say, *"Great, I'll take Room 304"* (**Request**).
* The receptionist hands you the keycard and confirms your checkout time (**Ack**).
* You do not own the room forever (**lease**): before checkout you can ask to extend your stay (**renewal**), and when you leave, the room is cleaned and given to the next guest (**IP reuse**).

---

### 5. Technical example

#### How an AWS EC2 Ubuntu Instance Gets Its Private IP
When you launch an Ubuntu EC2 instance in an **AWS VPC** (Virtual Private Cloud) subnet (e.g., `10.0.1.0/24`), AWS allocates a private IP in the VPC control plane and attaches an Elastic Network Interface (`ens5`). Inside Ubuntu, `systemd-networkd` (managed by Netplan) acts as the DHCP client on boot, and the AWS Nitro/VPC networking layer responds with the pre-assigned IP and settings from the VPC **DHCP Options Set**:

```text
  EC2 Instance (Ubuntu / ens5)                 AWS VPC DHCP Service
  ----------------------------                 --------------------
               |                                        |
               |--- 1. DHCPDISCOVER (Broadcast) ------->|
               |       Src: 0.0.0.0:68                  |
               |       Dst: 255.255.255.255:67          |
               |                                        |
               |<-- 2. DHCPOFFER (IP: 10.0.1.25/24) ----|
               |       GW: 10.0.1.1, DNS: 10.0.0.2      |
               |                                        |
               |--- 3. DHCPREQUEST (Accept 10.0.1.25) ->|
               |                                        |
               |<-- 4. DHCPACK (Lease Confirmed) -------|
               |                                        |
        [ens5 configured: 10.0.1.25/24]
```

#### Inspecting the DHCP Assignment on Ubuntu
Run `ip addr show` to view the IP address and active DHCP lease lifetime on the interface (`sudo` is **not** required):

```bash
ip addr show dev ens5
```

**Sample Output (illustrative):**
```text
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    link/ether 0a:3b:4c:5d:6e:7f brd ff:ff:ff:ff:ff:ff
    inet 10.0.1.25/24 metric 100 brd 10.0.1.255 scope global dynamic ens5
       valid_lft 3450sec preferred_lft 3450sec
```

**Important parts of the output:**
* `inet 10.0.1.25/24`: The private IP and subnet mask received from the VPC DHCP response.
* `dynamic ens5`: Confirms the IP was assigned dynamically via DHCP rather than hardcoded as a static IP.
* `valid_lft 3450sec`: Remaining lease time in seconds before the IP expires if not renewed (AWS VPC leases are typically 3600 seconds / 1 hour, renewing at 1800s).
* `mtu 9001`: Maximum Transmission Unit (jumbo frames) also pushed by AWS DHCP for faster intra-VPC traffic.

*(Note: To manually trigger a DHCP renewal on modern Ubuntu, you would run `sudo networkctl renew ens5`, which requires `sudo` because it modifies network state.)*

---

### 6. Important points
* **Static vs. Dynamic IPs:** Servers that clients connect to directly (like a database or load balancer) usually need predictable IPs—either configured statically or via a **DHCP reservation** (mapping a specific MAC address to always receive the same IP).
* **Broadcast scope:** `DHCPDISCOVER` broadcasts stay inside the local broadcast domain (subnet/VLAN). To use one central DHCP server across multiple subnets, routers use a **DHCP Relay Agent** (`ip helper-address`).
* **APIPA fallback (`169.254.x.x`):** If a Windows or Linux client fails to reach any DHCP server, it may self-assign a link-local IP in `169.254.0.0/16` (cannot route to the internet).
* **Do not hardcode DHCP IPs inside AWS EC2:** Editing `/etc/netplan` on EC2 to hardcode an IP risks breaking connectivity if the ENI moves or network settings change; keep DHCP enabled in the guest OS and manage fixed private IPs in AWS.

#### Comparison: DNS vs. DHCP

| Feature | DHCP (Dynamic Host Configuration Protocol) | DNS (Domain Name System) |
| :--- | :--- | :--- |
| **Primary Purpose** | Assigns IP addresses, subnet masks, gateways, and DNS servers to hosts | Translates human-readable domain names (e.g., `api.example.com`) into IP addresses |
| **Transport & Ports** | **UDP** ports **67** (server) and **68** (client) | **UDP/TCP** port **53** |
| **When It Runs** | When a host joins a network or renews its IP lease | Whenever an application resolves a hostname |
| **Initial Discovery** | Uses local Layer 2/3 **broadcast** (`255.255.255.255`) | Uses **unicast** to the DNS server IP (often learned via DHCP!) |
| **Scope** | Local subnet / broadcast domain (unless forwarded by a DHCP relay) | Global / hierarchical across private networks and the public internet |
| **Data Lifespan** | Controlled by **Lease Time** (e.g., 1 hour, 24 hours) | Controlled by **TTL** (Time To Live) for cached records |

---

### 7. DevOps relevance
* **AWS VPC & DHCP Options Sets:** Every AWS VPC has a **DHCP Options Set** attached to it. DevOps engineers customize it to push internal DNS servers (like Route 53 Resolver or Active Directory DNS) and domain search suffixes to every EC2 instance automatically at boot.
* **Linux Administration:** Modern Ubuntu servers use `netplan` + `systemd-networkd` (older systems use `dhclient` or `NetworkManager`). Knowing how to inspect leases (`networkctl status`, `ip addr`) helps debug broken boot-time networking or missing default routes.
* **Docker & Kubernetes:** While Docker bridge networks and Kubernetes CNI plugins (like Calico, Cilium, or AWS VPC CNI) typically use built-in **IPAM** (IP Address Management) rather than classic broadcast DHCP, Kubernetes worker nodes themselves still rely on cloud DHCP to obtain their primary node IP and VPC DNS settings.
* **CI/CD & Ephemeral Runners:** Auto-scaled build runners (such as self-hosted GitHub Actions runners on EC2) spin up and tear down constantly; DHCP ensures each ephemeral runner gets a clean private IP without manual IP tracking.

---

### 8. Quick revision
* **DORA** stands for **Discover → Offer → Request → Ack** and runs over **UDP ports 67 and 68**.
* DHCP assigns IPs temporarily using a **lease**; clients attempt renewal at **50% (T1)** via unicast and **87.5% (T2)** via broadcast.
* **DHCP configures your host's network identity** (IP, mask, gateway, DNS server), while **DNS resolves hostnames to IPs**.
* In **AWS EC2**, the instance still uses DHCP on boot (`ens5`), and AWS responds with the specific private IP pre-allocated to the ENI plus settings from the VPC **DHCP Options Set**.
* Use `ip addr show` (no `sudo` needed) to verify a `dynamic` IP and check its remaining `valid_lft` lease timer.
