# What is an IP Address?

### 1. What is it?
An **IP Address** (Internet Protocol Address) is a unique numerical label assigned to every device (such as a server, laptop, or container) connected to a network. It identifies the device and provides its location on the network so data can be delivered accurately. For **IPv4** (Internet Protocol version 4, the most common 32-bit addressing format), it is written in **dotted decimal notation** as four numbers separated by dots, such as `172.31.18.42`.

---

### 2. Why is it needed?
* **Unique device identification:** Without an IP address, a network cannot tell one machine apart from another when thousands of servers and laptops are connected.
* **Accurate data routing:** Routers (devices that forward traffic between networks) read the destination IP address on each **packet** (a small chunk of data) to send it along the right path.
* **Two-part location tracking:** It separates *which network* a device belongs to (**Network ID**) from *which specific device* it is inside that network (**Host ID**), similar to a street name and a house number.
* **Remote access and automation:** Tools like SSH, Nginx, and deployment scripts rely on IP addresses (directly or via DNS) to reach target servers.

---

### 3. How does it work?
1. **32-bit binary under the hood:** Computers process an IPv4 address as 32 binary bits (0s and 1s), divided into four groups of 8 bits called **octets** (each octet ranges from `0` to `255`).
2. **Dotted decimal notation:** To make those 32 bits readable for humans, each 8-bit octet is converted into a decimal number and separated by dots (for example, `11000000.10101000.00000001.00001010` becomes `192.168.1.10`).
3. **Splitting into Network ID and Host ID:** A **subnet mask** (or CIDR notation like `/24` or `/20`) tells the system where the **Network ID** ends and the **Host ID** begins:
   * **Network ID:** Identifies the specific network or AWS VPC subnet (must match for devices on the same local network).
   * **Host ID:** Identifies the individual device (EC2 instance, laptop, or container) inside that network.
4. **Packet delivery:** When your laptop sends a request, the OS checks the destination IP's Network ID. If it matches your local network, traffic goes directly to that host; otherwise, it is sent to your **default gateway** (router) to reach the target network.

---

### 4. Real-world example
Think of an IP address like a **postal street address**:
* **Street name = Network ID** (e.g., `Oak Street` — all houses on the same street share this part).
* **House number = Host ID** (e.g., `House 42` — unique to your home on Oak Street).

If a courier needs to deliver a package to `42 Oak Street`, they first find `Oak Street` (Network ID) and then walk to `House 42` (Host ID). Two different streets can each have a `House 42`, just as two separate private networks can both have a host ending in `.42`.

---

### 5. Technical example
Suppose you connect from your **Windows laptop** via SSH to an **Ubuntu Linux server on AWS EC2** inside an AWS VPC (`172.31.0.0/16`).

```text
+--------------------+               Internet / AWS VPC              +--------------------------+
|   Windows Laptop   |  --- SSH --->  Public IP: 54.210.88.15  --->  |  Ubuntu EC2 Instance     |
|  (SSH Client)      |                                               |  Private IP: 172.31.18.42|
+--------------------+                                               +--------------------------+

Breaking down the EC2 Private IP (172.31.18.42/20):

  Binary:   10101100 . 00011111 . 00010010 . 00101010   (32 bits total)
  Decimal:    172    .    31    .    18    .    42      (Dotted decimal notation)
            |----------- 20 bits ----------|--- 12 bits ---|
                       Network ID               Host ID
```

#### Checking the IP address on Ubuntu EC2
Run `ip addr` (or the shorter `ip a`) in the Ubuntu terminal. **`sudo` is not required** because reading network interface information is a read-only operation available to normal users like `ubuntu`.

```bash
ip addr
```

**Sample Output (illustrative):**

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    link/ether 0a:2b:3c:4d:5e:6f brd ff:ff:ff:ff:ff:ff
    altname enp0s5
    inet 172.31.18.42/20 metric 100 brd 172.31.31.255 scope global dynamic ens5
       valid_lft 2890sec preferred_lft 2890sec
    inet6 fe80::82b:3cff:fe4d:5e6f/64 scope link
       valid_lft forever preferred_lft forever
```

#### Key parts of the output explained
* `1: lo`: The **loopback interface** (`127.0.0.1/8`). Used when processes on the same server talk to each other (for example, Nginx forwarding to an app running on `127.0.0.1:3000`).
* `2: ens5`: The primary virtual **network interface (NIC)** on modern AWS EC2 instances (older instances may name it `eth0`). `state UP` confirms the interface is active.
* `link/ether 0a:2b:3c:4d:5e:6f`: The Layer 2 **MAC address** (hardware identifier) of the virtual NIC.
* `inet 172.31.18.42/20`: The IPv4 address (`172.31.18.42`) in dotted decimal notation. The `/20` suffix means the first 20 bits are the **Network ID** (your AWS VPC subnet) and the remaining 12 bits are the **Host ID** (this EC2 instance).
* `brd 172.31.31.255`: The **broadcast address** for that subnet.
* `scope global dynamic`: This IP is usable across the network (`global`) and was assigned automatically via DHCP (`dynamic`).

---

### 6. Important points
* **Octet limits:** Each of the four numbers in an IPv4 dotted decimal address must be between `0` and `255` (because $2^8 = 256$ possible values per 8-bit octet). An address like `192.168.300.1` is invalid.
* **Network ID + Host ID are inseparable:** An IP address alone does not tell you where the Network ID ends—you always need the subnet mask or prefix length (like `/20` or `/24`).
* **Interfaces, not just machines, hold IPs:** A single Linux server can have multiple IP addresses (e.g., `127.0.0.1` on `lo`, `172.31.18.42` on `ens5`, and `172.17.0.1` on `docker0`).
* **Deprecated `ifconfig`:** Older guides use `ifconfig`, which is not installed by default on modern Ubuntu. Always prefer `ip addr` (from the `iproute2` package).

| Component | Purpose | Shared across same subnet? | Example in `172.31.18.42/20` |
| :--- | :--- | :--- | :--- |
| **Network ID** | Identifies the network/subnet | **Yes** | First 20 bits (`172.31.16.0`) |
| **Host ID** | Identifies the specific device | **No** (must be unique) | Last 12 bits (`0.0.2.42`) |

---

### 7. DevOps relevance
* **Linux Administration:** Verifying server interfaces (`ip addr`), diagnosing why a service bound to `127.0.0.1` is unreachable externally instead of `0.0.0.0` or the primary NIC IP, and inspecting local routing.
* **AWS VPC & EC2:** Every EC2 instance gets a private IP from its subnet's Network ID range; security groups, NAT gateways, and load balancers route traffic using these IPs. (Note: `ip addr` on EC2 shows the **private IP**; AWS maps the public IP at the Internet Gateway.)
* **Docker:** Docker creates a virtual bridge interface (`docker0`) and assigns private IP addresses from a dedicated Network ID (commonly `172.17.0.0/16`) so containers get unique Host IDs to communicate with each other.
* **Kubernetes:** Every Pod receives its own IP address from the cluster's pod CIDR, allowing pods across nodes to communicate without port conflicts.
* **CI/CD (GitHub Actions):** Deployment workflows SSH into target servers or update DNS/load balancers using server IPs, and firewall rules often allowlist runner IPs.

---

### 8. Quick revision
* An **IPv4 address** is a 32-bit identifier written in **dotted decimal notation** as four 0–255 octets (e.g., `172.31.18.42`).
* Every IP address has two parts defined by its prefix/mask: the **Network ID** (which network) and the **Host ID** (which device on that network).
* On Ubuntu EC2, run `ip addr` (no `sudo` needed) and look for `inet` under the active interface (such as `ens5` or `eth0`).
* `127.0.0.1` on `lo` is the local **loopback** address (same machine only), while `ens5` holds the instance's **private VPC IP**.
* Remember: IP addresses belong to **network interfaces**, so one Linux host can have several IPs (loopback, VPC NIC, Docker bridge).
