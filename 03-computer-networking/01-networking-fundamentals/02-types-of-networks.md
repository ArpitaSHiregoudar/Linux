# Types of Networks (LAN, MAN, WAN)

### 1. What is it?
Computer networks are classified by the **geographic area** they cover and who manages them. From smallest to largest, the main types are **PAN** (Personal Area Network, for devices within a few meters of one person), **LAN** (Local Area Network, inside one room, home, or office), **MAN** (Metropolitan Area Network, spanning a city), and **WAN** (Wide Area Network, spanning countries or the globe). In the cloud, an **AWS VPC** (Virtual Private Cloud) acts as a **virtual LAN**—an isolated, software-defined local network inside a cloud provider's data centers.

---

### 2. Why is it needed?
* **Right-sizing speed and cost:** Short-distance networks (PAN/LAN) are cheap and very fast, while long-distance networks (MAN/WAN) cost more and have higher delay (**latency**), so engineers only pay for long-distance links where needed.
* **Security and isolation:** Keeping internal servers on a private LAN or cloud VPC prevents exposing databases and internal tools directly to the public internet (WAN).
* **Resource sharing:** A LAN lets laptops, printers, and servers in one office share files and a single internet gateway efficiently.
* **Connecting distributed teams and clouds:** WANs allow a developer on a Windows laptop in one city to SSH into an Ubuntu server running in an AWS region thousands of kilometers away.

---

### 3. How does it work?
1. **PAN connects personal devices:** Short-range wireless (Bluetooth) or USB links peripherals like a keyboard, phone, or headphones within ~10 meters.
2. **LAN connects local machines:** Devices in one building connect via Wi-Fi or Ethernet cables to a local **switch** (connects devices on the same LAN) and **router** (connects the LAN to outside networks).
3. **MAN bridges sites in a city:** Telecom providers link multiple office LANs or university campuses across a metro area using high-speed fiber-optic rings.
4. **WAN routes across long distances:** Internet Service Providers (ISPs) and undersea/terrestrial fiber backbones forward packets from router to router across regions and continents.
5. **Cloud VPC simulates a LAN:** AWS creates isolated virtual switches and private IP ranges inside its data centers so EC2 instances talk to each other like a physical office LAN, while an **Internet Gateway** connects that virtual LAN to the WAN.

---

### 4. Real-world example
Think of how you communicate in everyday life:
* **PAN:** Your wireless earbuds paired to your smartphone in your pocket (personal space).
* **LAN:** Your laptop, phone, and smart TV connected to your home Wi-Fi router (one building).
* **MAN:** A city's metro rail ticketing network or a university connecting three campuses across the same city using dedicated fiber lines.
* **WAN:** Sending a message from your home Wi-Fi in India to a friend's phone in the US over the global internet.

---

### 5. Technical example
Suppose you SSH from your **Windows laptop** (on your home LAN) over the **Internet (WAN)** into an **Ubuntu Linux EC2 instance** running **Nginx** inside an **AWS VPC (virtual LAN)**.

```text
+-----------------------+        WAN (Internet)        +-----------------------------------+
|  Windows Laptop       |                              |  AWS VPC (Virtual LAN: 172.31.0.0/16)
|  Home LAN:            | ====(SSH over TCP/22)=====>  |  +-----------------------------+  |
|  192.168.1.15         |        ISP Routers           |  | Ubuntu EC2 (Nginx)          |  |
+-----------------------+                              |  | Private IP: 172.31.18.45    |  |
                                                       |  | Public IP:  203.0.113.10    |  |
                                                       |  +-----------------------------+  |
                                                       +-----------------------------------+
```

On the Ubuntu EC2 instance, inspect your virtual LAN interface and routing table (no `sudo` required):

```bash
ip addr show eth0
```

**Sample Output (illustrative):**
```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    link/ether 0a:1b:2c:3d:4e:5f brd ff:ff:ff:ff:ff:ff
    inet 172.31.18.45/20 brd 172.31.31.255 scope global dynamic eth0
       valid_lft 3100sec preferred_lft 3100sec
```

**What the important parts mean:**
* `eth0`: The primary virtual network interface card attached to your EC2 instance.
* `state UP`: The interface is active and ready to pass traffic.
* `inet 172.31.18.45/20`: The private IP address assigned inside your AWS VPC (virtual LAN). Other EC2 instances in the same VPC reach this server using `172.31.18.45` without going out to the WAN.

Check how traffic leaves this virtual LAN toward the WAN (no `sudo` required):

```bash
ip route show
```

**Sample Output (illustrative):**
```text
default via 172.31.16.1 dev eth0 proto dhcp src 172.31.18.45 metric 100
172.31.16.0/20 dev eth0 proto kernel scope link src 172.31.18.45 metric 100
```

**What the important parts mean:**
* `172.31.16.0/20 ... scope link`: Traffic for neighbors inside the same VPC subnet stays local on the virtual LAN.
* `default via 172.31.16.1`: Any traffic meant for outside the VPC (such as packages from `apt` or responses back to your Windows laptop over the WAN) goes to the VPC's virtual router (`172.31.16.1`).

---

### 6. Important points

#### Comparison Table: LAN vs MAN vs WAN

| Feature | LAN (Local Area Network) | MAN (Metropolitan Area Network) | WAN (Wide Area Network) |
| :--- | :--- | :--- | :--- |
| **Area Covered** | Single room, home, office, or building (up to ~1 km) | A city or metro area (~5–50 km) | Countries, continents, or global (unlimited) |
| **Ownership** | Private (you, your home, or your company) | Telecom/ISP or consortium of organizations | Multiple ISPs, telecom carriers, public/leased infrastructure |
| **Speed / Bandwidth** | Very high (1 Gbps – 100 Gbps) | High (100 Mbps – 100 Gbps over metro fiber) | Lower per link (tens of Mbps – multi-Gbps, shared/expensive) |
| **Latency (Delay)** | Very low (< 1–2 ms) | Low to moderate (2–10 ms) | Higher (20–200+ ms depending on distance) |
| **Cost to Set Up** | Low (router, switch, Ethernet/Wi-Fi) | High (city-wide fiber leasing) | Very high (long-haul fiber, leased lines, MPLS) |
| **Common Tech** | Ethernet, Wi-Fi (802.11), Switches | Metro Ethernet, Fiber Rings, DWDM | Internet, MPLS, Leased Lines, 4G/5G backhaul |

* **PAN (Personal Area Network):** Covers ~1–10 meters around one individual (Bluetooth, USB tethering, NFC). Often tested as a quick warm-up in interviews alongside LAN/MAN/WAN.
* **Cloud VPC = Virtual LAN:** A VPC behaves like a traditional LAN (private IP space like `10.0.0.0/16` or `172.31.0.0/16`, low latency, internal DNS) except it is created in software across cloud hypervisors rather than physical office switches.
* **Private vs. Public IPs:** LANs and VPCs use **private IP addresses** (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), which cannot be routed directly over the public WAN without **NAT** (Network Address Translation) or a VPN.

---

### 7. DevOps relevance
* **AWS & Cloud Architecture (VPC as Virtual LAN):** You place databases and backend microservices in private subnets (LAN-only, no public IP) and expose only an Application Load Balancer or Nginx reverse proxy to the WAN. Connecting two VPCs across AWS regions uses **VPC Peering** or **Transit Gateway** over AWS's private WAN backbone.
* **Docker & Kubernetes:** A Docker bridge network (`docker0`) acts as a tiny virtual LAN inside one Linux host so containers can talk by container name/IP. Kubernetes CNI plugins (like Calico or Cilium) extend that virtual LAN across all worker nodes in a cluster.
* **Linux Administration & Firewalls:** When configuring `ufw`, `iptables`, or Nginx `listen` directives on Ubuntu, binding a service to `127.0.0.1` restricts it to the host, binding to the VPC IP restricts it to the virtual LAN, and `0.0.0.0` listens on all interfaces (including WAN-facing gateways if a public IP and security group allow it).
* **CI/CD (GitHub Actions):** Hosted GitHub Actions runners sit outside your AWS VPC on the public WAN, so deployments either connect over the WAN via SSH/OIDC or run inside a **self-hosted runner** placed inside your VPC (virtual LAN) to access private resources safely.

---

### 8. Quick revision
* **PAN < LAN < MAN < WAN:** Networks scale from personal (~10 m), to a building (LAN), to a city (MAN), to the globe (WAN).
* **Trade-off:** As geographic coverage increases from LAN to WAN, **latency and cost go up** while **direct ownership goes down**.
* **AWS VPC is a virtual LAN:** It provides isolated, private, low-latency networking inside the cloud just like an office LAN, using private IP ranges (`10.x`, `172.16–31.x`, `192.168.x`).
* **DevOps boundary:** Keep databases and internal services strictly inside the LAN/VPC (or Docker/K8s virtual network) and expose only controlled entry points (load balancers, Nginx, SSH bastion/VPN) to the WAN.
