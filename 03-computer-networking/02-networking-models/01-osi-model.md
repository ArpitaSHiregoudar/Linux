# The OSI Model

### 1. What is it?
The **OSI (Open Systems Interconnection) Model** is a conceptual 7-layer framework created by the ISO (International Organization for Standardization) that standardizes how data travels across a network from one device to another. It breaks complex network communication into seven smaller, independent layers—from physical cables and electrical signals (Layer 1) up to user-facing applications like HTTP and SSH (Layer 7). Each layer performs a specific job and communicates only with the layers directly above and below it.

---

### 2. Why is it needed?
Before standardized models, networking hardware and software from different vendors could not easily talk to each other. The OSI model solves several critical problems:
- **Vendor interoperability:** A Windows laptop with an Intel Wi-Fi card can communicate seamlessly with an Ubuntu Linux server running on AWS hardware because both follow the same layered rules.
- **Modular design:** Engineers can upgrade one layer (for example, switching from copper Ethernet cables to Wi-Fi at Layer 1/2) without rewriting web applications at Layer 7.
- **Faster troubleshooting:** Instead of guessing why an app is down, engineers can isolate failures layer by layer (e.g., "Is the cable unplugged, is routing broken, is the port blocked, or is Nginx returning 502?").
- **Common engineering language:** DevOps and network teams use layer numbers as shorthand (e.g., "Layer 4 Load Balancer" vs. "Layer 7 Load Balancer").

---

### 3. How does it work?
Data moves **down** the 7 layers on the sending machine (**encapsulation**) and **up** the 7 layers on the receiving machine (**decapsulation**):

1. **Application (Layer 7):** The user's app (like a browser or `ssh`) creates raw data (e.g., an HTTP `GET` request).
2. **Presentation (Layer 6):** Data is formatted, compressed, or encrypted (e.g., UTF-8 encoding and TLS/SSL encryption).
3. **Session (Layer 5):** A communication session is established, maintained, or synchronized between the two endpoints.
4. **Transport (Layer 4):** Data is split into **segments** (TCP) or datagrams (UDP), and source/destination **port numbers** (e.g., `443`, `22`) are added.
5. **Network (Layer 3):** A **packet** is created by adding source and destination **IP addresses** so routers can forward it across networks.
6. **Data Link (Layer 2):** A **frame** is created by adding source and destination **MAC addresses** (hardware addresses) for delivery across the local link.
7. **Physical (Layer 1):** The frame is converted into raw **bits** (`1`s and `0`s) sent as electrical pulses, light signals, or radio waves over the medium.
8. **Reverse at the receiver:** The receiving server strips off each header one by one from Layer 1 back up to Layer 7 until the application reads the original data.

---

### 4. Real-world example
Think of **sending an international business letter**:
- **Layer 7 (Application):** You write the letter in English.
- **Layer 6 (Presentation):** You translate or encrypt the message into a secret code only the recipient can read.
- **Layer 5 (Session):** You add a reference number so both sides know which ongoing conversation this letter belongs to.
- **Layer 4 (Transport):** You number the pages (`Page 1 of 3`) so the recipient can reassemble them in order if envelopes arrive separately.
- **Layer 3 (Network):** You write the destination **street address and country** on the envelope (like an IP address).
- **Layer 2 (Data Link):** Each local postal truck delivers the bag from one sorting hub to the next using local hub IDs (like MAC addresses).
- **Layer 1 (Physical):** Trucks, planes, and roads physically move the paper (like cables and fiber optics).

---

### 5. Technical example
Suppose you open an HTTPS webpage or SSH from your **Windows laptop** into an **Ubuntu 22.04 EC2 instance** in an **AWS VPC** running **Nginx**:

```text
  SENDER (Windows Laptop)                               RECEIVER (AWS EC2 Ubuntu)
+-----------------------------------+                 +-----------------------------------+
| 7. Application  (HTTP, SSH, DNS)  | -- Data ------> | 7. Application  (Nginx / sshd)    |
+-----------------------------------+                 +-----------------------------------+
| 6. Presentation (TLS/SSL, UTF-8)  | -- Data ------> | 6. Presentation (TLS Decryption)  |
+-----------------------------------+                 +-----------------------------------+
| 5. Session      (Sockets, Auth)   | -- Data ------> | 5. Session      (Session State)   |
+-----------------------------------+                 +-----------------------------------+
| 4. Transport    (TCP/UDP, Ports)  | -- Segment ---> | 4. Transport    (Port 443 / 22)   |
+-----------------------------------+                 +-----------------------------------+
| 3. Network      (IP, Routing)     | -- Packet ----> | 3. Network      (EC2 Private IP)  |
+-----------------------------------+                 +-----------------------------------+
| 2. Data Link    (MAC, Ethernet)   | -- Frame -----> | 2. Data Link    (ENI MAC / ARP)   |
+-----------------------------------+                 +-----------------------------------+
| 1. Physical     (Bits, Wi-Fi)     | -- Bits ------> | 1. Physical     (AWS Hypervisor)  |
+-----------------------------------+       |         +-----------------------------------+
                  |                         |                           ^
                  +---> [ Internet / AWS VPC / Subnet ] ----------------+
```

On the Ubuntu EC2 instance, you can inspect the different OSI layers directly from the terminal.

**Inspecting Layer 1/2 (Link & MAC) and Layer 3 (IP) — no `sudo` needed:**
```bash
ip -br link show
ip -br addr show
```
**Sample Output (illustrative):**
```text
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
ens5             UP             02:4a:9c:18:7b:11 <BROADCAST,MULTICAST,UP,LOWER_UP>

lo               UNKNOWN        127.0.0.1/8 ::1/128
ens5             UP             10.0.1.45/24 fe80::4a:9cff:fe18:7b11/64
```
- `UP` and `LOWER_UP` (Layer 1/2): Confirms the virtual network interface (`ens5`) is enabled and has an active link.
- `02:4a:9c:18:7b:11` (Layer 2): The MAC address of the AWS Elastic Network Interface (ENI).
- `10.0.1.45/24` (Layer 3): The private IPv4 address assigned inside the AWS VPC subnet.

**Inspecting Layer 4 (Listening TCP/UDP ports) — `sudo` needed to see all process names:**
```bash
sudo ss -tulpn
```
**Sample Output (illustrative):**
```text
Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:Port Process
tcp   LISTEN 0      511          0.0.0.0:443        0.0.0.0:*     users:(("nginx",pid=1142,fd=6))
tcp   LISTEN 0      128          0.0.0.0:22         0.0.0.0:*     users:(("sshd",pid=891,fd=3))
```
- `tcp` / `LISTEN`: Shows Layer 4 TCP sockets waiting for connections.
- `0.0.0.0:443` and `0.0.0.0:22`: Nginx is listening on port `443` (HTTPS) and OpenSSH on port `22` (SSH) across all IPv4 interfaces.

**Inspecting Layer 6 (TLS) and Layer 7 (HTTP) — no `sudo` needed:**
```bash
curl -Ik https://localhost
```
**Sample Output (illustrative):**
```text
HTTP/2 200
server: nginx/1.24.0 (Ubuntu)
content-type: text/html
```
- A response confirms Layer 6 (TLS handshake succeeded) and Layer 7 (Nginx processed the HTTP request and returned `200`).

---

### 6. Important points
- **PDU (Protocol Data Unit) names change per layer:** Data (L7–L5) -> Segment/Datagram (L4) -> Packet (L3) -> Frame (L2) -> Bits (L1). Interviewers test this frequently.
- **OSI is a reference model, TCP/IP is what runs in production:** The real internet uses the 4-layer TCP/IP model, which groups OSI Layers 5–7 into Application and Layers 1–2 into Network Access.
- **All 7 Layers & DevOps Troubleshooting Mapping:**

| Layer | Name | Data Unit (PDU) | Key Protocols / Hardware | Real DevOps Troubleshooting Mapping |
| :--- | :--- | :--- | :--- | :--- |
| **7** | **Application** | Data | HTTP/HTTPS, DNS, SSH, SMTP | App crashes, `502 Bad Gateway`, DNS `NXDOMAIN`, SSH auth denied |
| **6** | **Presentation** | Data | TLS/SSL, JSON, UTF-8, Gzip | Expired SSL cert, TLS handshake failure, character encoding bugs |
| **5** | **Session** | Data | NetBIOS, RPC, TLS/SSH sessions | Dropped/timed-out sessions, auth token/session state mismatch |
| **4** | **Transport** | Segment / Datagram | TCP, UDP, Ports (`22`, `80`, `443`) | `Connection refused` (service not listening), firewall/Security Group blocking port |
| **3** | **Network** | Packet | IP (IPv4/IPv6), ICMP, Routers, NAT | Wrong subnet/CIDR, missing VPC Route Table entry, NACL blocking IP |
| **2** | **Data Link** | Frame | Ethernet, Wi-Fi, MAC, ARP, Switches | ARP resolution failure, VLAN mismatch, Docker bridge/veth misconfiguration |
| **1** | **Physical** | Bits | Fiber, Cat6 cables, NICs, Hubs | Unplugged cable, faulty NIC, AWS hardware/AZ outage (`LOWER_UP` missing) |

- **Easy mnemonics to remember the 7 layers:**
  - Top-down (7 -> 1): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing
  - Bottom-up (1 -> 7): **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way

---

### 7. DevOps relevance
- **Structured Troubleshooting (Bottom-Up or Top-Down):** When an app in production is unreachable, don't guess randomly. Check Layer 1/2 (`ip link`), Layer 3 (`ping`, `ip route`, AWS Route Tables/NACLs), Layer 4 (`ss -tulpn`, `nc -zv`, AWS Security Groups), Layer 6 (`openssl s_client` for TLS certs), and Layer 7 (`curl -v`, Nginx/app logs).
- **AWS Load Balancers:** AWS explicitly sells load balancers by OSI layer—**NLB (Network Load Balancer)** operates at **Layer 4** (routes raw TCP/UDP by IP and port with ultra-low latency), while **ALB (Application Load Balancer)** operates at **Layer 7** (inspects HTTP paths, headers, and hosts to route `/api` vs `/web`).
- **Docker & Kubernetes Networking:** Docker `bridge` networks create virtual Ethernet (`veth`) pairs (Layer 2) and assign container IPs (Layer 3). Kubernetes Services route traffic by IP/Port (Layer 4), while Kubernetes **Ingress** controllers (like Nginx Ingress) route HTTP/HTTPS traffic by domain and URL path (Layer 7).
- **CI/CD Pipelines (GitHub Actions):** When a deployment job fails to reach an EC2 server or container registry, OSI mapping quickly separates DNS failures (L7) from TLS certificate errors (L6), blocked firewall ports (L4), or missing runner network routes (L3).

---

### 8. Quick revision
- The **OSI Model** divides networking into **7 layers** (Physical to Application) so vendors stay compatible and engineers can isolate problems cleanly.
- **Encapsulation** adds headers moving down (L7 -> L1); **decapsulation** strips headers moving up (L1 -> L7).
- Remember the PDUs: **Data (L7–L5) -> Segment (L4) -> Packet (L3) -> Frame (L2) -> Bits (L1)**.
- In DevOps, **Layer 3/4** covers IPs, routing, ports, Security Groups, and NLBs; **Layer 6/7** covers TLS certificates, DNS, HTTP, ALBs, and Nginx.
- When debugging outages, follow the layers in order using `ip link`, `ip addr`, `ss -tulpn`, and `curl`.
