# Subnet Mask

### 1. What is it?
A **subnet mask** is a 32-bit number (written like an IPv4 address, such as `255.255.255.0`) that tells a device which part of an IP address identifies the **network** and which part identifies the **host** (the individual machine).  
In binary, **1s** mark the **network bits** and **0s** mark the **host bits**. Together with an IP address, it lets your system know whether another IP is on the same local network or requires a router.

---

### 2. Why is it needed?
* **Splits one IP into two meanings:** An IP like `192.168.1.45` alone does not tell you where the street name ends and the house number begins. The subnet mask draws that boundary.
* **Local vs. remote routing decision:** Your OS uses the subnet mask to decide whether to send traffic directly on the local network (Layer 2 via ARP/MAC address) or forward it to the **default gateway** (router).
* **Prevents oversized broadcast domains:** Dividing a large network into smaller subnets keeps broadcast traffic contained, reducing congestion and improving security.
* **Enables efficient IP allocation:** Organizations and cloud VPCs can size networks to match actual host counts instead of wasting IP addresses.

---

### 3. How does it work?
Devices extract the **Network ID** from an IP address using a bitwise operation called **binary ANDing**.

1. **Know the ANDing rule:** Compare bits in the same position—the result is `1` **only if both bits are `1`**; otherwise, the result is `0`.
   * `1 AND 1 = 1`
   * `1 AND 0 = 0`
   * `0 AND 1 = 0`
   * `0 AND 0 = 0`
2. **Convert the IP and subnet mask to binary (or octet by octet):**
   For `192.168.1.45` with mask `255.255.255.0`:
   ```text
   IP Address  : 192.168.1.45   ->  11000000 . 10101000 . 00000001 . 00101101
   Subnet Mask : 255.255.255.0  ->  11111111 . 11111111 . 11111111 . 00000000
   ---------------------------------------------------------------------------
   AND Result  : 192.168.1.0    ->  11000000 . 10101000 . 00000001 . 00000000
                                    |<------ Network Bits ------>| |<- Host ->|
   ```
3. **Use the `255` / `0` mental shortcut:**
   * Any number AND `255` (`11111111`) stays **unchanged** (network part).
   * Any number AND `0` (`00000000`) becomes **`0`** (host part).
   * So for `255.255.255.0`, the first three octets (`192.168.1`) are the **network**, and the fourth octet (`.45`) is the **host**.
4. **Compare source and destination networks:**
   The sender runs the same AND operation on the **destination IP** using its own subnet mask.
   * If `Source Network ID == Destination Network ID` → **Same subnet** (send directly).
   * If `Source Network ID != Destination Network ID` → **Different subnet** (send to default gateway).

---

### 4. Real-world example
Think of a **postal address or phone number with an area code**: `(415) 555-0192`.
* The **subnet mask** is like knowing that the **first 3 digits (`415`)** are the area code (the **network**) and the **last 7 digits (`555-0192`)** are the local subscriber (the **host**).
* If you are in area code `415` and call `(415) 555-0199`, the area codes match—it is a local call.
* If you call `(212) 555-0140`, the area codes do not match (`415 != 212`)—your carrier routes the call out of your local area to New York.

---

### 5. Technical example
Suppose you are SSH'd into an **Ubuntu Linux server on AWS EC2** inside an AWS VPC subnet (`10.0.1.0/24`, mask `255.255.255.0`). Your EC2 instance wants to reach two targets:
* Database in the same subnet: `10.0.1.25`
* API server in another subnet: `10.0.2.25`

```text
Ubuntu EC2 (10.0.1.15 / 255.255.255.0)
   |
   +--> Target 1: 10.0.1.25 AND 255.255.255.0 = 10.0.1.0 (Matches 10.0.1.0)
   |       => Same subnet: send directly via eth0 (ARP)
   |
   +--> Target 2: 10.0.2.25 AND 255.255.255.0 = 10.0.2.0 (Does NOT match 10.0.1.0)
           => Different subnet: forward to Default Gateway (10.0.1.1)
```

On the Ubuntu EC2 instance, inspect the IP, subnet mask (shown in `/24` prefix notation), and kernel routing decision (`sudo` is **not** required):

```bash
ip -4 addr show dev eth0
```

**Sample Output:**
```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    inet 10.0.1.15/24 metric 100 brd 10.0.1.255 scope global dynamic eth0
       valid_lft 3120sec preferred_lft 3120sec
```

Check how Linux routes traffic using that mask (`sudo` is **not** required):

```bash
ip route
```

**Sample Output:**
```text
default via 10.0.1.1 dev eth0 proto dhcp src 10.0.1.15 metric 100
10.0.1.0/24 dev eth0 proto kernel scope link src 10.0.1.15 metric 100
```

**What this output tells you:**
* `10.0.1.15/24`: The `/24` means 24 network bits—equivalent to subnet mask `255.255.255.0`.
* `brd 10.0.1.255`: The broadcast address (all host bits set to `1`).
* `10.0.1.0/24 dev eth0 ... scope link`: Any destination whose AND result is `10.0.1.0` goes straight out of `eth0` without a router.
* `default via 10.0.1.1`: Everything else is sent to the VPC router (`10.0.1.1`).

---

### 6. Important points
* **1s and 0s must be contiguous:** A valid subnet mask always has all `1`s on the left followed by all `0`s on the right (e.g., `255.255.255.0` is valid; `255.0.255.0` is invalid).
* **Reserved addresses per subnet:**
  * **Network ID** (all host bits = `0`, e.g., `192.168.1.0`): Identifies the subnet itself; cannot be assigned to a host.
  * **Broadcast address** (all host bits = `1`, e.g., `192.168.1.255`): Sends packets to every host on that subnet.
* **Usable host formula:** With $h$ host bits (`0`s in the mask), total addresses $= 2^h$ and standard usable hosts $= 2^h - 2$.
* **Common subnet masks reference:**

| Subnet Mask | Binary (32 bits) | CIDR | Host Bits ($h$) | Usable Hosts ($2^h - 2$) |
| :--- | :--- | :--- | :--- | :--- |
| `255.0.0.0` | `11111111.00000000.00000000.00000000` | `/8` | 24 | 16,777,214 |
| `255.255.0.0` | `11111111.11111111.00000000.00000000` | `/16` | 16 | 65,534 |
| `255.255.255.0` | `11111111.11111111.11111111.00000000` | `/24` | 8 | 254 |
| `255.255.255.128` | `11111111.11111111.11111111.10000000` | `/25` | 7 | 126 |
| `255.255.255.192` | `11111111.11111111.11111111.11000000` | `/26` | 6 | 62 |

* **Non-255 octets (like `.192`):** When a mask octet is not `255` or `0`, convert only that octet to binary to AND bit by bit (for `.192` = `11000000`, the top 2 bits belong to the network and the bottom 6 bits belong to the host).

---

### 7. DevOps relevance
* **Linux networking (`netplan` / `ip`):** Modern Ubuntu configs in `/etc/netplan/*.yaml` require a prefix length (like `10.0.1.15/24`) instead of a standalone dotted mask. Misconfiguring `/24` vs `/16` can make a server treat remote IPs as local and break routing.
* **AWS VPC design:** Every VPC and subnet uses a mask (e.g., `/16` VPC split into `/24` public and private subnets). Note that AWS reserves **5 IPs** per subnet (not 2) for the network address, VPC router, DNS, future use, and broadcast.
* **Docker networks:** Custom bridge networks (`docker network create --subnet=172.25.0.0/24 my-net`) rely on the subnet mask to isolate container groups and avoid colliding with your host LAN or corporate VPN.
* **Kubernetes:** Cluster Pod CIDRs and Service CIDRs must be sized with the right subnet mask so every node gets its own non-overlapping pod subnet without exhausting IPs under autoscaling.

---

### 8. Quick revision
* A **subnet mask** separates an IPv4 address into **network bits (`1`s)** and **host bits (`0`s)**.
* **Binary ANDing** (`IP AND Mask`) zeroes out the host bits to reveal the **Network ID**.
* With `255.255.255.0` (`/24`), the first 3 octets are the network and the last octet gives $2^8 - 2 = 254$ usable host IPs.
* If the sender's and receiver's Network IDs match, traffic goes **directly**; if not, it goes to the **default gateway**.
* Subnet masks must always have **contiguous `1`s** followed by **contiguous `0`s**.
