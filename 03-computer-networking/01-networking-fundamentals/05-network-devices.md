# Network Devices

### 1. What is it?
**Network devices** are physical or virtual hardware components that connect computers, servers, and networks together so they can exchange data. Common devices include **Switches**, **Routers**, **Modems**, **Access Points (APs)**, **Firewalls**, and **Load Balancers**. Each device operates at a specific layer of the network to forward, translate, filter, or distribute traffic efficiently.

---

### 2. Why is it needed?
Computers cannot scale or safely communicate across the internet with just a single cable between two machines. Network devices solve these real-world problems:

* **Local connection (Switch):** Connects multiple devices inside the same **LAN (Local Area Network)** and sends data only to the intended device instead of flooding everyone.
* **Cross-network routing (Router):** Connects different networks together (such as your home LAN to the internet) and picks the best path for **packets** (formatted chunks of data).
* **Signal translation (Modem):** Converts digital computer signals into signals that travel over ISP (Internet Service Provider) lines like fiber, cable, or telephone wires, and vice versa.
* **Wireless access (Access Point):** Lets Wi-Fi devices (laptops, phones) join a wired LAN without physical Ethernet cables.
* **Security filtering (Firewall):** Blocks unauthorized traffic and attacks based on rules (ports, IP addresses, protocols) before they reach your servers.
* **Traffic distribution (Load Balancer):** Splits incoming user requests across multiple backend servers so no single server crashes under heavy traffic.

---

### 3. How does it work?
In a typical home or cloud-connected request, network devices work together in sequence:

1. **Access Point (Wi-Fi):** Your laptop sends data wirelessly to the Access Point over a Wi-Fi **SSID** (network name). The AP converts the wireless signal into wired Ethernet **frames** (Layer 2 data units).
2. **Switch (Layer 2):** The switch reads the destination **MAC address** (a unique hardware address burned into each network card) from its internal **MAC address table** and forwards the frame directly to the right port—such as the router.
3. **Router (Layer 3):** The router inspects the destination **IP address** (a logical network address like `192.168.1.10` or `54.12.34.56`), checks its **routing table**, and forwards the packet toward the external network. It also often performs **NAT (Network Address Translation)** to map private local IPs to a single public IP.
4. **Modem:** If traffic is leaving a home or office over broadband, the modem modulates the digital packets into optical, coaxial, or DSL signals to travel across the ISP's infrastructure.
5. **Firewall:** Along the boundary (and on the server itself), a firewall inspects each packet's source IP, destination IP, and **port number** (e.g., port `22` for SSH, `443` for HTTPS) against security rules, allowing or dropping the packet.
6. **Load Balancer:** Inside a cloud environment, the load balancer receives the allowed HTTPS request, checks which backend servers are healthy, and forwards the request to one of them (for example, using Round Robin).

---

### 4. Real-world example
Think of sending a physical package from your apartment to an office building in another city:

* **Access Point:** The building's drop-off counter where residents hand over packages without walking to the mailroom.
* **Switch:** Your apartment building's internal mailroom, which delivers letters directly to the right apartment number (MAC address) inside the building.
* **Router:** The city post office sorting hub, which looks at the destination city and ZIP code (IP address) to choose which highway or flight route to use.
* **Modem:** A translator at the port who repackages local mail crates into shipping containers that fit on cargo planes or ships.
* **Firewall:** The security guard at the office entrance checking ID badges and visitor lists before letting anyone inside.
* **Load Balancer:** A reception desk with 3 clerks—when a line of customers walks in, the host sends Customer 1 to Clerk A, Customer 2 to Clerk B, and Customer 3 to Clerk C so nobody gets overwhelmed.

---

### 5. Technical example
Suppose you SSH from your Windows laptop (on Wi-Fi) into an AWS EC2 Ubuntu web stack protected by a Firewall (AWS Security Group + UFW) and a Load Balancer (AWS ALB / Nginx).

#### Traffic Flow Diagram

```text
[Windows Laptop] --(Wi-Fi)--> [Access Point] --> [Switch] --> [Router] --> [Modem]
                                                                               |
                                                                          (Internet)
                                                                               |
                                                                               v
[Ubuntu EC2 #1 (Nginx)] <-- [Load Balancer] <-- [Firewall / Security Group] <--+
[Ubuntu EC2 #2 (Nginx)] <----------'
```

#### Inspecting Routing, Firewall, and Listening Services on Ubuntu EC2

**1. Check the routing table (no `sudo` needed):**
```bash
ip route show
```

**Sample Output (illustrative):**
```text
default via 10.0.1.1 dev eth0 proto dhcp src 10.0.1.25 metric 100
10.0.1.0/24 dev eth0 proto kernel scope link src 10.0.1.25 metric 100
```
* `default via 10.0.1.1`: The **default gateway** (the AWS VPC virtual router IP) where traffic to external IPs is sent.
* `dev eth0`: The network interface on the Ubuntu server.
* `src 10.0.1.25`: The server's own private IP address inside the `10.0.1.0/24` subnet.

**2. Check the host firewall rules (`sudo` required):**
```bash
sudo ufw status verbose
```

**Sample Output (illustrative):**
```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    203.0.113.10
443/tcp                    ALLOW IN    Anywhere
```
* `Default: deny (incoming)`: Drops all inbound traffic unless explicitly allowed.
* `22/tcp ALLOW IN 203.0.113.10`: Allows SSH only from your trusted IP, blocking brute-force attacks from the wider internet.
* `443/tcp ALLOW IN Anywhere`: Allows HTTPS web traffic to reach Nginx or the local load balancer.

**3. Verify Nginx is listening on port 80/443 (no `sudo` needed for basic view):**
```bash
ss -tulnp
```

**Sample Output (illustrative):**
```text
Netid  State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port
tcp    LISTEN  0       511     0.0.0.0:443          0.0.0.0:*
tcp    LISTEN  0       511     0.0.0.0:80           0.0.0.0:*
```
* `LISTEN`: Confirms the web server or reverse proxy/load balancer is ready to accept connections on ports `80` and `443`.

---

### 6. Important points

#### Summary of Devices

| Device | Primary OSI Layer | Addressing / Identifier Used | Main Job |
| :--- | :--- | :--- | :--- |
| **Modem** | Layer 1 (Physical) | Signal modulation | Converts ISP line signals to digital data |
| **Access Point** | Layer 2 (Data Link) | MAC address / SSID | Bridges wireless clients to a wired LAN |
| **Switch** | Layer 2 (Data Link) | MAC address | Connects devices inside one LAN |
| **Router** | Layer 3 (Network) | IP address | Connects different networks and routes packets |
| **Firewall** | Layer 3–7 | IP, Port, Protocol, App data | Filters traffic using allow/deny security rules |
| **Load Balancer** | Layer 4 or Layer 7 | IP/Port (L4) or HTTP/URL (L7) | Distributes requests across healthy backend servers |

#### Router vs Switch Comparison

| Feature | Switch | Router |
| :--- | :--- | :--- |
| **Primary Role** | Connects devices within the **same** network (LAN) | Connects **different** networks together (LAN to WAN/Internet) |
| **OSI Layer** | Layer 2 (Data Link) *(L3 switches also exist)* | Layer 3 (Network) |
| **Address Used** | **MAC address** (hardware address) | **IP address** (logical address) |
| **Data Unit** | Frame | Packet |
| **Decision Table** | MAC address table (CAM table) | Routing table |
| **Broadcast Domain** | Single broadcast domain (unless VLANs are used) | Splits broadcast domains (each router interface is a separate subnet) |
| **Extra Features** | VLANs, port speed negotiation | NAT, DHCP relay, inter-VLAN routing, BGP/OSPF |

* Note: Home "Wi-Fi routers" are actually **3-in-1 combo boxes** containing a Router, a built-in Switch (the LAN Ethernet ports), and a Wireless Access Point.
* **L4 vs L7 Load Balancers:** A Layer 4 load balancer routes based on IP and TCP/UDP port (faster, no payload inspection), while a Layer 7 load balancer inspects HTTP headers, cookies, and URL paths (e.g., `/api` vs `/images`).

---

### 7. DevOps relevance
In cloud and DevOps environments, these physical devices mostly become **software-defined virtual components**:

* **Linux Administration:** `iptables` / `nftables` (and `ufw`) act as host-based firewalls, `ip route` manages Linux kernel routing tables, and `ip link` / Linux bridges act like virtual switches.
* **AWS VPC:**
  * **Virtual Switch:** Handled invisibly by the VPC subnet fabric.
  * **Virtual Router:** **VPC Route Tables** + **Internet Gateway (IGW)** / **NAT Gateway**.
  * **Firewall:** **Security Groups** (stateful, attached to instances) and **Network ACLs** (stateless, attached to subnets).
  * **Load Balancer:** **AWS ALB** (Application Load Balancer, Layer 7) and **NLB** (Network Load Balancer, Layer 4).
* **Docker:** Creating a custom bridge network (`docker network create`) creates a virtual switch (`docker0` or `br-...`) and uses Linux kernel routing + `iptables` NAT so containers can talk to each other and reach the internet.
* **Kubernetes:** `kube-proxy` programs Linux `iptables` or IPVS rules so a Kubernetes **Service** acts as an internal Layer 4 load balancer across Pods, while an **Ingress Controller** (like Nginx Ingress) acts as a Layer 7 load balancer.
* **CI/CD (GitHub Actions):** Runners sit behind cloud NAT gateways and firewalls; deployment pipelines often update load balancer target groups (for zero-downtime blue/green or rolling deployments) and verify health checks before shifting traffic.

---

### 8. Quick revision
* **Switch = same network (Layer 2, MAC addresses)**; **Router = between networks (Layer 3, IP addresses)**.
* **Modem** translates ISP physical signals (fiber/cable) into digital packets; **Access Point** adds Wi-Fi access to a wired LAN.
* **Firewall** enforces allow/deny rules on IPs, ports, and protocols (e.g., AWS Security Groups, Linux `ufw`).
* **Load Balancer** distributes traffic across multiple servers and removes unhealthy ones automatically (e.g., Nginx, AWS ALB/NLB).
* In cloud/DevOps (AWS, Docker, Kubernetes), switches, routers, firewalls, and load balancers are mostly **virtualized in software**.
