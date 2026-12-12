# What is Computer Networking

### 1. What is it?
Computer networking is the practice of connecting two or more computing devices—called **nodes** (such as laptops, Linux servers, or routers)—so they can exchange data and share resources. These devices connect through physical or wireless **links** (such as Ethernet cables, Wi-Fi, or virtual cloud links) and communicate using shared rules called **protocols** (such as IP, TCP, HTTP, or SSH). Without networking, every server would be an isolated machine unable to serve users or talk to other systems.

### 2. Why is it needed?
- **Separation of workloads:** Modern applications split responsibilities across dedicated machines—for example, one server runs the web frontend (Nginx) while another runs the database (PostgreSQL) for better security and scaling.
- **Remote administration:** Engineers do not walk into AWS data centers with a monitor and keyboard; networking lets you manage remote Ubuntu EC2 instances from your Windows laptop over SSH.
- **Resource and data sharing:** Multiple servers can read/write to a shared database, object storage (like AWS S3), or package repository (`apt`) instead of duplicating everything locally.
- **High availability and fault tolerance:** If one server crashes, traffic can automatically move to another healthy server across the network.
- **Automation and delivery:** CI/CD tools (like GitHub Actions) pull code from Git repositories, download dependencies, and push deployments to cloud servers entirely over the network.

### 3. How does it work?
1. **Addressing:** Each node on a network gets an address (like an **IP address**, e.g., `10.0.1.10`) so senders and receivers can identify each other.
2. **Establishing a link:** Nodes connect over a physical medium (cable/Wi-Fi) or a virtual cloud link (inside an AWS VPC).
3. **Packaging data:** The sending application breaks data into small chunks called **packets** and attaches headers (source address, destination address, and port number).
4. **Following a protocol:** Both nodes agree on a **protocol** (such as TCP/IP, HTTP, or SSH) that defines how packets are formatted, delivered, acknowledged, and reordered.
5. **Routing across hops:** Network devices (switches and routers) inspect the destination address and forward the packets across one or more links until they reach the target node.
6. **Listening and responding:** On the target Linux server, a running process (like `sshd` on port 22 or `nginx` on port 80) accepts the incoming data and sends a response back along the network.

### 4. Real-world example
Think of **sending a physical letter through the postal system**:
- **Nodes:** Your house and your friend's house.
- **Links:** Roads, sorting hubs, and delivery vans connecting the houses.
- **Addresses:** The sender and recipient street addresses written on the envelope.
- **Protocols:** The postal rules—putting the letter in an envelope, writing the address in a standard format, attaching a stamp, and using a common language inside the letter so your friend can understand it.

If you write in a format the post office cannot read or omit the address, the letter never arrives—just like mismatched protocols or missing IP addresses in networking.

### 5. Technical example
Suppose you connect from your **Windows laptop** to an **Ubuntu web server (AWS EC2)** via SSH, and that web server talks to a separate **database server** inside the same **AWS VPC** (Virtual Private Cloud):

```text
+-------------------+       Internet / SSH (TCP 22)       +-----------------------+
|  Windows Laptop   | ----------------------------------> |   Ubuntu EC2 (Web)    |
|  (Client Node)    |                                     |  Nginx + App Server   |
+-------------------+                                     |  10.0.1.10 (Node)     |
                                                          +-----------+-----------+
                                                                      |
                                                       AWS VPC Virtual Link
                                                          SQL (TCP 5432)
                                                                      |
                                                          +-----------v-----------+
                                                          |  Ubuntu EC2 (DB)      |
                                                          |  PostgreSQL           |
                                                          |  10.0.2.20 (Node)     |
                                                          +-----------------------+
```

On the Ubuntu EC2 web server, you can inspect its network interface, active links, and open listening sockets (no `sudo` needed for basic inspection):

```bash
ip addr show eth0
```

**Sample Output (illustrative):**
```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    link/ether 0a:1b:2c:3d:4e:5f brd ff:ff:ff:ff:ff:ff
    inet 10.0.1.10/24 brd 10.0.1.255 scope global dynamic eth0
```

- `eth0`: The virtual network interface connecting this EC2 node to the AWS VPC link.
- `state UP` / `LOWER_UP`: Confirms the virtual link is active and ready to pass traffic.
- `link/ether 0a:1b:2c:3d:4e:5f`: The hardware/MAC address of the interface on the local link.
- `inet 10.0.1.10/24`: The private IPv4 address used by other nodes in the VPC to reach this server.

To test basic reachability from the web server (`10.0.1.10`) to the database server (`10.0.2.20`) (no `sudo` needed):

```bash
ping -c 2 10.0.2.20
```

**Sample Output (illustrative):**
```text
PING 10.0.2.20 (10.0.2.20) 56(84) bytes of data.
64 bytes from 10.0.2.20: icmp_seq=1 ttl=64 time=0.412 ms
64 bytes from 10.0.2.20: icmp_seq=2 ttl=64 time=0.389 ms

--- 10.0.2.20 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
```

- `0% packet loss`: Confirms both nodes have a working link, valid routing, and security rules allowing ICMP traffic.
- `time=0.412 ms`: Shows low latency inside the same AWS VPC region.

To check which protocols/ports are actively listening for connections on the server (`sudo` is optional, but adding `sudo` reveals the owning process names like `sshd` or `nginx`):

```bash
sudo ss -tulnp
```

**Sample Output (illustrative):**
```text
Netid  State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
tcp    LISTEN  0       128     0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=812,fd=3))
tcp    LISTEN  0       511     0.0.0.0:80           0.0.0.0:*          users:(("nginx",pid=1045,fd=6))
```

- `tcp` / `LISTEN`: Shows services waiting for incoming TCP connections.
- `0.0.0.0:22` (`sshd`): Accepts SSH management traffic from remote clients like your Windows laptop.
- `0.0.0.0:80` (`nginx`): Accepts HTTP web traffic.

### 6. Important points
- **Every network boils down to three building blocks:** Nodes (endpoints/devices), Links (connections), and Protocols (communication rules).
- **Virtual networking still follows physical rules:** Cloud networks (AWS VPC, Docker bridge networks) virtualize cables and switches, but IP addressing, routing, and protocols work the same way.
- **Reachability vs. Service Availability:** A successful `ping` (ICMP) only proves the nodes can reach each other; it does not guarantee an application port (like TCP 5432 or TCP 80) is open or listening.
- **Common Core Building Blocks:**

| Concept | Role in Networking | Example in Linux / AWS |
| :--- | :--- | :--- |
| **Node** | Any device that sends, receives, or forwards data | EC2 instance, Windows laptop, router |
| **Link** | Physical or virtual path carrying signals/packets | Ethernet cable, Wi-Fi, AWS VPC subnet link |
| **Protocol** | Agreed set of rules for formatting and exchanging data | SSH (remote shell), HTTP (web), TCP/IP (transport/routing) |
| **Port** | Numeric endpoint identifying a specific service on a node | `22` (SSH), `80` (HTTP), `5432` (PostgreSQL) |

### 7. DevOps relevance
- **Linux Administration:** Troubleshooting "app is down" often starts at the network layer—checking if interfaces are `UP` (`ip addr`), verifying services are listening (`ss -tulnp`), and testing reachability (`ping`, `curl`).
- **AWS Cloud Architecture:** An AWS VPC is an isolated virtual network where web, app, and database EC2 instances live in subnets and communicate privately over virtual links controlled by Route Tables and Security Groups.
- **Docker & Containers:** Containers are isolated nodes with virtual network interfaces (`veth`) connected to a virtual bridge (`docker0`) so containers can talk to each other and the host.
- **Kubernetes:** Pods act as ephemeral nodes that receive their own IP addresses and rely on virtual cluster networking so microservices can discover and talk to each other reliably.
- **CI/CD (GitHub Actions):** Pipelines depend on outbound and inbound networking to clone repositories, fetch Docker images from registries, and SSH or call cloud APIs to deploy code.

### 8. Quick revision
- **Computer networking** connects **nodes** over **links** using **protocols** so they can exchange data and share resources.
- **Nodes** are endpoints or forwarding devices (laptops, EC2 servers, containers); **links** are physical or virtual paths between them.
- **Protocols** (like IP, TCP, HTTP, SSH) define the shared rules so different operating systems (Windows, Ubuntu) understand each other.
- In **AWS and Linux**, servers communicate over networks to separate roles (web, app, database), enable remote SSH access, and support scaling and high availability.
- When debugging Linux networking, verify the **interface/IP** (`ip addr`), **reachability** (`ping`), and **listening service/port** (`ss -tulnp`).
