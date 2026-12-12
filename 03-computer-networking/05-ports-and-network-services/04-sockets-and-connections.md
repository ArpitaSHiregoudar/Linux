# Sockets and Connections

### 1. What is it?
A **socket** is one communication endpoint on a machine, formed by combining an **IP address** and a **port number** (`Socket = IP + Port`, such as `10.0.1.15:443`). A **connection** is an active communication session between two sockets—a client socket and a server socket—tracked by the operating system using a **5-tuple** (five pieces of identifying information). On Linux, processes on the same host can also communicate without IP or ports using a **Unix domain socket**, which uses a special file path (such as `/var/run/docker.sock`) instead of a network address.

---

### 2. Why is it needed?
- **Reaching the right program, not just the right server:** An IP address identifies a machine on a network, while a port identifies a specific service on that machine. Combining them into a socket tells the OS exactly where to deliver data.
- **Separating multiple users on the same port:** Hundreds of users can connect to Nginx on port `443` at the same time. The OS uses the connection's 5-tuple to keep each user's traffic separate so responses never get mixed up.
- **Tracking connection state:** Protocols like TCP need to know whether a session is listening, connecting, active (`ESTABLISHED`), or closing (`TIME_WAIT`). Sockets give the kernel a handle to track that state.
- **Fast local communication:** When two processes run on the same Linux server (for example, the `docker` CLI and the Docker daemon), sending packets through the full TCP/IP network stack adds unnecessary overhead. Unix domain sockets bypass networking completely for faster, file-permission-controlled local communication.

---

### 3. How does it work?
1. **Server opens a listening socket:** A service (like Nginx) asks the OS to bind to an IP and port (e.g., `0.0.0.0:443`) and wait in a `LISTEN` state.
2. **Client creates an outbound socket:** The client OS assigns its own IP address and picks a temporary, unused **ephemeral port** (a short-lived client-side port, e.g., `52410`) to form the client socket.
3. **Connection is established (TCP):** The client connects to the server socket (`10.0.1.15:443`). After the TCP handshake, both operating systems store the active session as a **5-tuple**:
   - **Protocol** (e.g., `TCP`)
   - **Source IP** (e.g., `203.0.113.25`)
   - **Source Port** (e.g., `52410`)
   - **Destination IP** (e.g., `10.0.1.15`)
   - **Destination Port** (e.g., `443`)
4. **Multiple connections stay unique:** If the same client opens a second tab to the same server, the OS picks a new ephemeral port (`52411`). Even though four values match, the 5-tuple is different, so the kernel treats it as a separate connection.
5. **Unix domain socket alternative (local only):** Instead of IP + Port, the server creates a socket file on disk (e.g., `/var/run/docker.sock`). The client connects to that path, and the Linux kernel passes data directly through memory—skipping IP routing, TCP headers, and network interfaces.

---

### 4. Real-world example
Think of a large office building:
- The **IP address** is the building's street address.
- The **port** is the internal department extension (for example, Customer Support at ext. `443`).
- A **socket** (`IP + Port`) is a specific desk phone at that address.

When two callers from the same home phone line call Customer Support (`443`) at the same time from two different handsets, the receptionist (the OS) tells the calls apart using the full call record (**5-tuple**: phone network, caller number + handset line, office number + ext. `443`).

Meanwhile, two coworkers sitting in the same office walking over to talk face-to-face instead of calling through the external phone switchboard is a **Unix domain socket**—faster, local only, and protected by office badge access (Linux file permissions).

---

### 5. Technical example

#### Diagram 1: TCP Sockets and the 5-Tuple (Windows Laptop to Ubuntu EC2)
```text
Windows Laptop (Client)                           Ubuntu EC2 Instance (Server)
Public IP: 203.0.113.25                           Private IP: 10.0.1.15
                                                  Nginx listening on 0.0.0.0:443
                                                  SSH   listening on 0.0.0.0:22

Connection 1 (Browser Tab 1):
[203.0.113.25:52410] ────(TCP: 203.0.113.25:52410 -> 10.0.1.15:443)────> [10.0.1.15:443]

Connection 2 (Browser Tab 2):
[203.0.113.25:52411] ────(TCP: 203.0.113.25:52411 -> 10.0.1.15:443)────> [10.0.1.15:443]

Connection 3 (SSH Terminal):
[203.0.113.25:53108] ────(TCP: 203.0.113.25:53108 -> 10.0.1.15:22)─────> [10.0.1.15:22]
```

#### Diagram 2: TCP Socket vs Unix Domain Socket on the Same Ubuntu EC2 Host
```text
TCP Socket (Loopback Network Stack):
  [docker CLI / curl] ──> 127.0.0.1:2375 ──> TCP/IP Stack ──> [dockerd / app]

Unix Domain Socket (Direct Kernel IPC via File Path):
  [docker CLI] ─────────> /var/run/docker.sock (Linux Kernel) ──> [dockerd]
```

#### Checking TCP sockets and active connections on Ubuntu
Run `ss` (socket statistics). Basic inspection does not require `sudo`, while viewing process names/PIDs (`-p`) for services owned by other users or `root` requires `sudo`.

```bash
sudo ss -tnp
```

**Sample Output:**
```text
State    Recv-Q   Send-Q     Local Address:Port       Peer Address:Port   Process
ESTAB    0        0              10.0.1.15:22         203.0.113.25:53108  users:(("sshd",pid=1412,fd=4))
ESTAB    0        0              10.0.1.15:443        203.0.113.25:52410  users:(("nginx",pid=982,fd=12))
ESTAB    0        0              10.0.1.15:443        203.0.113.25:52411  users:(("nginx",pid=982,fd=13))
```

**What this output shows:**
- **`State` (`ESTAB`)**: The TCP handshake completed and the connection is active.
- **`Local Address:Port`**: The EC2 instance's socket (`10.0.1.15:443`). Notice both Nginx connections share the exact same server socket.
- **`Peer Address:Port`**: The remote client's socket (`203.0.113.25:52410` vs `52411`). Different ephemeral source ports make each 5-tuple unique.
- **`Process` (`fd=12`, `fd=13`)**: Each active socket in Linux is assigned its own **file descriptor (`fd`)** inside the `nginx` process.

#### Inspecting a Unix domain socket on Ubuntu
No `sudo` is needed just to view the socket file metadata or list listening Unix sockets (add `sudo` with `-p` to see process names):

```bash
ls -l /var/run/docker.sock
ss -xl | grep docker
```

**Sample Output:**
```text
srw-rw---- 1 root docker 0 Dec 13 03:40 /var/run/docker.sock

u_str LISTEN 0      4096   /run/docker.sock 24891            * 0
```

**What this output shows:**
- **`s` in `srw-rw----`**: The leading `s` means this is a **socket file**, not a regular file or directory.
- **`root docker` and `rw-rw----`**: Access is controlled by standard Linux permissions—only `root` or users in the `docker` group can talk to the Docker daemon.
- **`u_str LISTEN`**: A stream-oriented Unix domain socket (`AF_UNIX`) actively listening for local connections.

---

### 6. Important points
- **Socket vs Connection:** A socket is one side (`IP + Port`), while a connection is a full communication channel defined by the **5-tuple** (`Protocol`, `Source IP`, `Source Port`, `Destination IP`, `Destination Port`).
- **One listening socket, many connections:** A server only needs one listening socket on port `443` to accept thousands of concurrent client connections, because each client has a different source IP or source port.
- **Everything is a file descriptor in Linux:** Every open TCP socket and Unix socket uses one file descriptor (`fd`) slot in the process.
- **Unix sockets cannot cross machines:** A Unix domain socket only works between processes sharing the same Linux kernel (same host or shared volume). To talk across different EC2 instances or subnets, you must use a network socket (TCP/UDP).

| Feature | TCP Socket (`AF_INET`) | Unix Domain Socket (`AF_UNIX`) |
| :--- | :--- | :--- |
| **Address Format** | `IP:Port` (e.g., `127.0.0.1:8000`) | Filesystem path (e.g., `/var/run/docker.sock`) |
| **Scope** | Same host or across any IP network | Same Linux host only (local IPC) |
| **Performance** | Higher overhead (TCP/IP headers, routing) | Faster (direct kernel memory transfer) |
| **Access Control** | Firewalls, Security Groups, TLS/auth | Linux file permissions (`chmod`, `chown`) |
| **Common Examples** | SSH (`22`), HTTPS (`443`), RDS (`5432`) | Docker daemon, Nginx -> Gunicorn/PHP-FPM |

---

### 7. DevOps relevance
- **Docker security (`/var/run/docker.sock`):** The Docker CLI talks to `dockerd` over `/var/run/docker.sock`. Anyone who can read/write that socket (or any container with `-v /var/run/docker.sock:/var/run/docker.sock`) effectively has **root-level control** over the host. Never expose Docker's TCP socket (`2375`) unencrypted, and avoid mounting `docker.sock` into untrusted containers.
- **Nginx & application servers:** On an EC2 instance, Nginx often proxies requests to Python (Gunicorn) or PHP-FPM over a local `.sock` file (e.g., `/run/gunicorn.sock`) for lower latency, while using TCP sockets (`proxy_pass http://10.0.2.20:8000`) when the app runs on a separate server or container.
- **AWS networking & firewalls:** AWS Security Groups, Network ACLs, NAT Gateways, and Load Balancers inspect and track connections using the **5-tuple**. Security Groups are stateful because they remember the 5-tuple of an allowed request and automatically permit the return traffic.
- **Troubleshooting high-load Linux servers:** Under heavy traffic, servers can hit **file descriptor limits** (`Too many open files` — check `ulimit -n`), **ephemeral port exhaustion** on outbound proxies/NATs, or large counts of `TIME_WAIT` sockets visible in `ss -s`.
- **Kubernetes & CI/CD:** Pods communicate across nodes over TCP/UDP sockets, while node-level tools (`kubelet`, container runtime `containerd`) use Unix domain sockets (such as `/run/containerd/containerd.sock`) on each worker node.

---

### 8. Quick revision
- A **network socket** is an endpoint defined by `IP + Port`; a **connection** between two sockets is uniquely identified by a **5-tuple** (`Protocol`, `Source IP`, `Source Port`, `Destination IP`, `Destination Port`).
- Multiple clients can connect to the same server socket (e.g., `:443`) because each client connection has a unique source IP or ephemeral source port.
- **Unix domain sockets** (like `/var/run/docker.sock`) use filesystem paths instead of IP + Port, giving faster local-only communication secured by Linux file permissions.
- In Linux, every open socket consumes a **file descriptor**, and `ss` is the primary tool to inspect both TCP (`ss -tnp`) and Unix (`ss -xlp`) sockets.
