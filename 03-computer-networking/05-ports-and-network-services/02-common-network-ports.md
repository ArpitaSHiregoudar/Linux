# Common Network Ports

### 1. What is it?
**Common network ports** are standardized 16-bit numbers (`0`–`65535`) assigned to widely used network services and protocols so clients and servers know where to communicate by default. A **port** identifies a specific application or service running on a host (like SSH or a web server), while a **protocol** (**TCP** or **UDP**) defines how data is transported to that port.

### 2. Why is it needed?
- **Predictable defaults:** Clients (such as browsers or SSH tools) connect automatically without asking the user for a port number every time.
- **Service separation on one host:** A single Linux server with one IP address can run SSH (`22`), Nginx (`80`/`443`), and a database (`5432`) simultaneously without traffic colliding.
- **Firewall and security rule clarity:** Security groups, `ufw`, and network ACLs allow or block traffic cleanly using known port numbers.
- **Faster troubleshooting:** Engineers immediately recognize which service is failing or exposed when inspecting open ports.

### 3. How does it work?
1. **Service binds to a port:** When a daemon starts (for example, `sshd` or `nginx`), the Linux kernel reserves its configured port on the host IP address and marks it as `LISTEN`.
2. **Client targets IP + default port:** A client resolves the server IP (via DNS on port `53`) and sends packets to the service's standard destination port (for example, `443` for `https://`).
3. **Transport protocol delivers traffic:** **TCP** establishes a reliable connection (3-way handshake) for services like SSH or HTTPS, while **UDP** sends lightweight datagrams without a handshake for fast lookups like DNS.
4. **Firewall checks the port:** Cloud Security Groups and local Linux firewalls inspect the destination port and protocol before permitting packets to reach the application.
5. **Kernel routes to the process:** The OS kernel hands incoming packets to the exact process listening on that port and sends replies back to the client's temporary **ephemeral port**.

### 4. Real-world example
Think of an apartment building with one street address (the **IP address**) and numbered apartment doors (the **ports**). Mail carriers and visitors know standard conventions without asking every time: the **front lobby** (`80`/`443`) receives public guests, the **maintenance room** (`22`) is locked for building staff only, and the **file archive** (`3306`/`5432`) is kept in an internal room never opened directly to the street.

### 5. Technical example
In a typical setup on an **Ubuntu AWS EC2 instance**, your Windows laptop connects via **SSH (22)**, users hit **Nginx (80/443)**, Nginx proxies requests to a local **Node.js/Java app (3000/8080)**, and the app talks to **PostgreSQL (5432)**, **MySQL (3306)**, or **Redis (6379)** while **DNS (53)** resolves hostnames.

```
Windows Laptop               AWS EC2 (Ubuntu 22.04)
+--------------+             +--------------------------------------------+
| SSH Client   |---TCP/22--->| sshd (Admin access)                        |
| Web Browser  |---TCP/443-->| Nginx (HTTPS)                              |
|              |             |   +--proxy--> App Server (TCP/3000 or 8080)|
+--------------+             |                 |--TCP/5432--> PostgreSQL  |
                             |                 |--TCP/3306--> MySQL       |
                             |                 +--TCP/6379--> Redis       |
                             +--------------------------------------------+
                                   |
                             UDP/53 (DNS lookup)
```

To check which services are currently listening on your Ubuntu EC2 instance, run `ss` (Socket Statistics). Basic port listing works without `sudo`, while `-p` (to view process names owned by root or other users) requires `sudo`:

```bash
sudo ss -tulnp
```

**Sample Output (illustrative):**
```text
Netid  State   Recv-Q  Send-Q   Local Address:Port    Peer Address:Port  Process
udp    UNCONN  0       0        127.0.0.53%lo:53      0.0.0.0:*          users:(("systemd-resolve",pid=512,fd=13))
tcp    LISTEN  0       128      0.0.0.0:22            0.0.0.0:*          users:(("sshd",pid=784,fd=3))
tcp    LISTEN  0       511      0.0.0.0:80            0.0.0.0:*          users:(("nginx",pid=1021,fd=6))
tcp    LISTEN  0       511      0.0.0.0:443           0.0.0.0:*          users:(("nginx",pid=1021,fd=7))
tcp    LISTEN  0       511      127.0.0.1:3000        0.0.0.0:*          users:(("node",pid=1450,fd=18))
tcp    LISTEN  0       128      127.0.0.1:5432        0.0.0.0:*          users:(("postgres",pid=1190,fd=5))
tcp    LISTEN  0       128      127.0.0.1:6379        0.0.0.0:*          users:(("redis-server",pid=1240,fd=6))
```

**Key parts of the output:**
- **`Netid` (`tcp` / `udp`):** Transport protocol used by the service (`UNCONN` is normal for listening UDP sockets).
- **`0.0.0.0:22` / `0.0.0.0:443`:** Bound to all network interfaces, reachable externally if the AWS Security Group allows it.
- **`127.0.0.1:3000`, `5432`, `6379`:** Bound only to loopback (`localhost`), meaning external traffic cannot reach the app, PostgreSQL, or Redis directly—only local processes (like Nginx) can.
- **`Process`:** Confirms the exact daemon owning each port (for example, `sshd` on `22`, `systemd-resolve` on `53`).

### 6. Important points

#### Essential Ports to Memorize
| Port | Protocol | Service / Use Case | Security Best Practice |
| :--- | :--- | :--- | :--- |
| **22** | TCP | **SSH** (encrypted remote shell, `scp`, Git over SSH) | Restrict to your IP/VPN or use AWS SSM; disable password login |
| **53** | UDP / TCP | **DNS** (domain-to-IP resolution; TCP for large/zone transfers) | Allow outbound DNS; restrict inbound DNS unless running a DNS server |
| **80** | TCP | **HTTP** (unencrypted web traffic) | Redirect all traffic to HTTPS (`443`) |
| **443** | TCP | **HTTPS** (TLS-encrypted web traffic, APIs, webhooks) | Publicly open on load balancers or reverse proxies |
| **3306** | TCP | **MySQL / MariaDB** database | Never expose to `0.0.0.0/0`; allow only app subnet/security group |
| **5432** | TCP | **PostgreSQL** database | Keep in private subnet or bound to `127.0.0.1` |
| **6379** | TCP | **Redis** (in-memory cache, session store, message broker) | Bind to private network/localhost; enable `requirepass` / TLS |
| **3000 / 8080** | TCP | **Custom backend apps** (Node.js/React/Grafana on `3000`; Java/Tomcat/proxies on `8080`) | Run behind Nginx/ALB on `443` instead of exposing directly |

#### TCP vs UDP Ports
| Feature | TCP Ports | UDP Ports |
| :--- | :--- | :--- |
| **Connection model** | Connection-oriented (3-way handshake before data flows) | Connectionless (sends packets immediately without handshake) |
| **Reliability** | Guaranteed delivery, packet ordering, and retransmission | Best-effort delivery; lost packets are not resent automatically |
| **Speed & overhead** | Higher overhead (20+ byte header, ACKs, flow control) | Lower latency and minimal overhead (8-byte header) |
| **Common port examples** | `22` (SSH), `80` (HTTP), `443` (HTTPS), `3306` (MySQL), `5432` (Postgres), `6379` (Redis), `3000`/`8080` (Apps) | `53` (standard DNS queries), `123` (NTP time sync), `67`/`68` (DHCP) |
| **Port namespace** | TCP port `53` and UDP port `53` are separate sockets in the OS | Independent from TCP ports with the same number |

- **Port ranges:** `0`–`1023` are **well-known ports** (require root or `CAP_NET_BIND_SERVICE` on Linux), `1024`–`49151` are **registered ports** (`3306`, `5432`, `6379`, `8080`), and `49152`–`65535` are **ephemeral ports**.
- **Non-standard ports ≠ security:** Moving SSH from `22` to `2222` reduces automated bot noise, but real protection comes from SSH keys, firewalls, and least-privilege rules.

### 7. DevOps relevance
- **AWS VPC & Security Groups:** Production architectures expose only `443` (and `80` for redirect) on an Application Load Balancer, keep app servers (`3000`/`8080`) in private subnets, and restrict RDS (`3306`/`5432`) and ElastiCache (`6379`) to the app's Security Group ID.
- **Docker:** Containers expose internal ports with `docker run -p 8080:3000 myapp` (maps host port `8080` to container port `3000`), while containers on the same Docker bridge network talk directly over `5432` or `6379` without publishing database ports to the host.
- **Kubernetes:** A `Service` maps external `port: 80` or `443` to a pod's `targetPort: 8080`, and **CoreDNS** inside the cluster handles service discovery over port `53` (UDP and TCP).
- **CI/CD (GitHub Actions):** Runners pull code and deploy to servers over **SSH (`22`)**, reach package registries and APIs over **HTTPS (`443`)**, and spin up ephemeral service containers (`5432`, `3306`, `6379`) during integration tests.

### 8. Quick revision
- **Web & Remote Access:** `22` (SSH), `80` (HTTP), `443` (HTTPS), `53` (DNS - primarily UDP, TCP for large responses).
- **Databases & Cache:** `3306` (MySQL), `5432` (PostgreSQL), `6379` (Redis) — all TCP, and all must stay private.
- **Application Ports:** `3000` (Node/frontend/Grafana) and `8080` (Java/HTTP alt/proxy) usually sit behind Nginx or a load balancer on `443`.
- **TCP vs UDP:** TCP guarantees reliable ordered delivery (SSH, HTTP, DBs); UDP trades reliability for speed and low overhead (standard DNS queries).
- **Check listening ports on Linux:** Run `sudo ss -tulnp` and verify whether services bind to `0.0.0.0` (public interfaces) or `127.0.0.1` (localhost only).
