# What Are Network Ports?

### 1. What is it?
A **network port** is a 16-bit logical number (from `0` to `65535`) used by the operating system to identify a specific application or network service running on a host. While an **IP address** identifies the machine on a network, a **port number** identifies the exact process inside that machine. Combining an IP address and a port (for example, `54.210.15.8:443`) forms a **socket** endpoint that lets multiple services share one IP address (**multiplexing**).

### 2. Why is it needed?
* **Multiplexing multiple services on one IP:** A single AWS EC2 instance usually has one public IP address, yet it may run SSH, a web server (Nginx), a database, and monitoring agents simultaneously. Ports keep their traffic completely separate.
* **Routing traffic to the right process:** When a packet arrives at the Linux kernel's network stack, the kernel needs a way to know whether to hand that data to `sshd`, `nginx`, or a Node.js app.
* **Handling multiple client connections at once:** Hundreds of users can browse port `443` on the same server because each client uses a unique source IP and source port pair, allowing the server to track every session independently.
* **Enabling firewall and security rules:** Firewalls (like AWS Security Groups or Linux `ufw`) allow or block traffic by port number—letting you expose port `443` to the public while keeping port `22` (SSH) restricted to your IP.

### 3. How does it work?
1. **Service binds to a port:** When a service starts (such as Nginx), it asks the Linux kernel to reserve a port (e.g., TCP `80` or `443`) and enters the `LISTEN` state.
2. **Client picks an ephemeral port:** When your Windows laptop connects to that server, your OS automatically assigns a temporary **ephemeral port** (for example, `52418`) as the source port for the outgoing connection.
3. **Packet carries source and destination ports:** The transport-layer header (**TCP** or **UDP**) inside every packet stores both the **Source Port** (`52418`) and **Destination Port** (`443`).
4. **Kernel demultiplexes incoming traffic:** The EC2 Linux kernel reads the destination port from the incoming packet, looks up which process owns that port in its socket table, and delivers the payload to that process.
5. **Reply goes back to the client port:** The server sends its response back to the client's IP and source port (`52418`), so your browser receives the exact web page it requested.

### 4. Real-world example
Think of an **office building** with one street address (**IP address**) and numbered suite doors inside (**port numbers**):
* A courier arrives at **100 Main Street** (the server's IP).
* Without a suite number, the courier wouldn't know where to drop the package.
* **Suite 22** is IT Support (SSH), **Suite 80** is the Front Reception (HTTP), and **Suite 5432** is the Accounting Vault (PostgreSQL).
* One building address handles dozens of different departments cleanly because every delivery specifies the suite number.

### 5. Technical example
Suppose you have a single Ubuntu EC2 instance (`54.210.15.8`) hosting a public web app via **Nginx** while you manage it from your **Windows laptop via SSH** and run an internal **Docker** container API:

```text
+--------------------------+                 +-----------------------------------------+
|   Your Windows Laptop    |                 |      Ubuntu EC2 Instance (54.210.15.8)  |
|   IP: 203.0.113.10       |                 |                                         |
|                          |                 |   Linux Kernel (TCP/IP Demultiplexer)   |
|  SSH Client              |                 |      |           |            |         |
|  Src Port: 51892 --------+-- Dst Port 22 --+---> :22 (sshd)   |            |         |
|                          |                 |                  |            |         |
|  Web Browser             |                 |                  v            |         |
|  Src Port: 52418 --------+-- Dst Port 443 -+-------------> :443 (nginx)    |         |
|                          |                 |                               v         |
|  (Blocked by AWS SG)     |   Dst Port 5432 |                      :5432 (postgres)   |
+--------------------------+                 +-----------------------------------------+
```

On the Ubuntu EC2 instance, you can inspect which ports are open and which processes own them using `ss` (Socket Statistics). Running with `sudo` is recommended so the `-p` flag can display the process name and PID for services owned by `root` or other system users (without `sudo`, process names for other users' sockets are hidden).

```bash
sudo ss -tulnp
```

**Sample Output** (illustrative):

```text
Netid  State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
tcp    LISTEN  0       128     0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=912,fd=3))
tcp    LISTEN  0       511     0.0.0.0:80           0.0.0.0:*          users:(("nginx",pid=1420,fd=6))
tcp    LISTEN  0       511     0.0.0.0:443          0.0.0.0:*          users:(("nginx",pid=1420,fd=7))
tcp    LISTEN  0       128     127.0.0.1:5432       0.0.0.0:*          users:(("postgres",pid=1605,fd=5))
tcp    LISTEN  0       4096    127.0.0.1:8080       0.0.0.0:*          users:(("docker-proxy",pid=2104,fd=4))
```

**Understanding the output:**
* **`-tulnp` flags:** Show **T**CP, **U**DP, **L**istening sockets, **N**umeric ports (don't convert `22` to `ssh`), and **P**rocess info.
* **`0.0.0.0:443`:** Nginx is listening on port `443` across **all** network interfaces on the EC2 instance (reachable externally if the AWS Security Group allows it).
* **`127.0.0.1:5432`:** PostgreSQL is bound only to the loopback interface (`localhost`), meaning external clients cannot reach it directly even if a firewall port were open.
* **`users:(("nginx",pid=1420,...))`:** Confirms the exact process and PID bound to each port.

### 6. Important points

#### The 0–65535 Port Ranges (IANA Standard)

| Port Range | Category | Purpose & Privilege | Common Examples |
| :--- | :--- | :--- | :--- |
| **0 – 1023** | **Well-Known (System) Ports** | Reserved for standard, core internet protocols. On Linux, binding to ports `< 1024` requires `root` privileges (or the `CAP_NET_BIND_SERVICE` capability). | `22` (SSH), `53` (DNS), `80` (HTTP), `443` (HTTPS) |
| **1024 – 49151** | **Registered (User) Ports** | Assigned by IANA to specific applications, databases, and vendor tools. Regular non-root users can bind services here. | `3000` (Node/Grafana), `3306` (MySQL), `5432` (PostgreSQL), `6379` (Redis), `8080` (Alt HTTP/App) |
| **49152 – 65535** | **Ephemeral (Dynamic/Private) Ports** | Short-lived source ports automatically assigned by the OS for outgoing client connections and NAT translations. Never used for permanent server listeners. | Outgoing browser/curl/API connections (`52418`, `60122`, etc.) |

> **Linux note:** While IANA defines `49152–65535` as the ephemeral range, Linux kernels by default use `32768–60999` (check with `cat /proc/sys/net/ipv4/ip_local_port_range`, no `sudo` needed).

* **Port `0` is special:** You cannot connect to port `0` over the network, but when an application binds to port `0`, the OS automatically picks any free ephemeral port for it.
* **TCP and UDP ports are separate:** Port `53/TCP` and port `53/UDP` are independent. Two different processes could technically bind to the same number if one uses TCP and the other uses UDP.
* **One listener per IP + Protocol + Port:** Two processes cannot bind to `0.0.0.0:80` over TCP at the same time (causing an `Address already in use` error), unless they bind to different IP addresses on the same host (e.g., `10.0.1.10:80` vs `10.0.1.11:80`).

### 7. DevOps relevance
* **Linux Administration:** Troubleshooting why a web app isn't reachable starts with checking whether the service is actually listening on the expected port and interface (`0.0.0.0` vs `127.0.0.1`) using `ss -tulnp`, and resolving `Address already in use` port conflicts.
* **AWS (Security Groups & NACLs):** AWS Security Groups act as stateful firewalls built around **port numbers and protocols** (e.g., allow inbound TCP `443` from `0.0.0.0/0`, restrict TCP `22` to your corporate IP). Stateless **Network ACLs** also require allowing outbound **ephemeral ports** (`1024–65535` or `32768–65535`) so return traffic can leave the subnet.
* **Docker:** Port mapping (`docker run -p 8080:80 nginx`) forwards host port `8080` to container port `80`, allowing multiple containers that internally listen on port `80` to run on one EC2 host without colliding.
* **Kubernetes:** Services map a stable cluster `port` to a pod's `targetPort`, and `NodePort` services expose applications across cluster nodes using a dedicated high range (`30000–32767` by default).
* **CI/CD (GitHub Actions):** Runners open temporary ephemeral ports to pull code, push Docker images, or SSH/deploy to EC2; knowing which target ports must be reachable from runner IPs prevents hanging deployment pipelines.

### 8. Quick revision
* A **port** (`0–65535`) is a 16-bit number that identifies a specific application/process on a machine, enabling **multiplexing** of many services on one IP address.
* **0–1023** are **Well-Known** ports (privileged on Linux), **1024–49151** are **Registered** ports for apps/databases, and **49152–65535** (or `32768–60999` on Linux) are **Ephemeral** ports for temporary client source connections.
* A **socket endpoint** combines `IP + Port` (and protocol), and the OS uses the **destination port** to route incoming packets to the right process.
* TCP and UDP port spaces are separate, and binding to `127.0.0.1:<port>` restricts access to localhost whereas `0.0.0.0:<port>` listens on all interfaces.
* In DevOps, ports are the foundation of `ss -tulnp` debugging, AWS Security Groups/NACLs, Docker `-p` publishing, and Kubernetes Services.
