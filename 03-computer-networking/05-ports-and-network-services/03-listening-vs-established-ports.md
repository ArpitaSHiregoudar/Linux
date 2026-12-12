# Listening vs Established Ports

### 1. What is it?
A **listening port** (`LISTEN`) is a network port where a server program is waiting passively for incoming connections. An **established port** (`ESTABLISHED`) represents an active, live connection where data is actively flowing between a client and a server. A **socket** (an IP address + port pair) transitions through **TCP states**—such as `LISTEN`, `ESTABLISHED`, and `TIME_WAIT`—over the lifetime of a connection.

---

### 2. Why is it needed?
Separating listening ports from established connections solves several critical networking problems:

- **Clear service availability:** You can immediately verify whether an application (like Nginx or SSH) is actually running and ready to accept traffic (`LISTEN`).
- **Multiple clients on one port:** One listening port (such as port `443`) can serve thousands of simultaneous users because each client gets its own `ESTABLISHED` connection identified by a unique **4-tuple** (`Source IP`, `Source Port`, `Destination IP`, `Destination Port`).
- **Safe connection cleanup:** The `TIME_WAIT` state prevents old, delayed packets from a closed session from corrupting a brand-new connection on the same port pair.
- **Faster troubleshooting:** Distinguishing between "nothing is listening," "connections are active," and "connections are stuck closing" pinpoints whether a failure is caused by a stopped service, a firewall, or application exhaustion.

---

### 3. How does it work?
1. **Service startup (`LISTEN`):** A server process (for example, `sshd` on port `22`) binds to a local IP and port and tells the Linux kernel to put that socket in the `LISTEN` state.
2. **Client initiates connection:** A client (such as your Windows laptop) picks a temporary client-side **ephemeral port** (for example, `54322`) and sends a TCP `SYN` packet to the server's listening port (`22`).
3. **3-way handshake completes (`ESTABLISHED`):** After `SYN` → `SYN-ACK` → `ACK`, the kernel spawns a dedicated connected socket in the `ESTABLISHED` state for this specific client, while the original `LISTEN` socket stays open for other clients.
4. **Data transfer:** Application traffic (SSH commands, HTTP requests) flows over the `ESTABLISHED` socket.
5. **Connection closes (`TIME_WAIT`):** When one side closes the connection first (active close), its socket enters `TIME_WAIT` for a short timeout (typically `60` seconds on Linux) before the kernel fully frees the port pair.

---

### 4. Real-world example
Think of a **restaurant host stand and dining tables**:
- The **host stand** is the `LISTEN` port. The host stands at the entrance waiting for guests to arrive, and never leaves that spot to eat with a customer.
- Once a guest arrives, the host assigns them to a **dining table**—that is an `ESTABLISHED` connection where food and conversation actually happen. One host stand (`:443`) can seat dozens of separate tables at the same time.
- When guests leave, the busser **clears and sanitizes the table** before new guests can sit there—that brief cleanup pause is `TIME_WAIT`.

---

### 5. Technical example
Suppose you connect from your **Windows laptop** (`203.0.113.10`) via SSH to an **Ubuntu EC2 instance** (`10.0.1.25`), where `sshd` (port `22`) and `nginx` (port `80`) are running.

```text
Windows Laptop (Client)                   Ubuntu EC2 Server
IP: 203.0.113.10                          IP: 10.0.1.25
                                          
                                          [Socket 1] 0.0.0.0:22  -> LISTEN (waiting)
                                          [Socket 2] 0.0.0.0:80  -> LISTEN (waiting)

Ephemeral Port: 54322  --- SSH Traffic --->  10.0.1.25:22        -> ESTABLISHED
(ESTABLISHED)                                (with 203.0.113.10:54322)

Ephemeral Port: 54388  --- Closed HTTP --->  10.0.1.25:80        -> TIME-WAIT
(Closed)                                     (cleaning up 203.0.113.10:54388)
```

#### Command 1: Inspect listening ports and owning processes (`ss -tulnp`)
The `ss` (**Socket Statistics**) utility inspects active kernel sockets.
- `sudo` is **optional** for basic listing, but **needed** to display process names and PIDs (`-p`) for services owned by `root` or service users (like `sshd` and `nginx`).

```bash
sudo ss -tulnp
```

Flags:
- `-t`: Show TCP sockets
- `-u`: Show UDP sockets
- `-l`: Show only listening sockets
- `-n`: Show numeric ports and IPs (faster; skips DNS/service name lookup)
- `-p`: Show the process name and PID using each socket

**Sample Output (illustrative):**
```text
Netid  State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
udp    UNCONN  0       0       127.0.0.53%lo:53     0.0.0.0:*          users:(("systemd-resolve",pid=612,fd=13))
tcp    LISTEN  0       128     0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=945,fd=3))
tcp    LISTEN  0       511     0.0.0.0:80           0.0.0.0:*          users:(("nginx",pid=1120,fd=6))
tcp    LISTEN  0       128     [::]:22              [::]:*             users:(("sshd",pid=945,fd=4))
```

**What this tells you:**
- `State`: `LISTEN` means TCP is waiting for connections (`UNCONN` is normal for connectionless UDP like DNS on port `53`).
- `Local Address:Port`: `0.0.0.0:80` means `nginx` listens on all IPv4 interfaces; `127.0.0.53%lo:53` means it listens only locally (loopback).
- `Peer Address:Port`: `0.0.0.0:*` means it accepts connections from any remote IP and port.
- `Process`: Shows the exact process (`nginx`, `pid=1120`) bound to that port.

#### Command 2: Inspect all TCP states (`ss -tan`)
`sudo` is **not needed** here because `-p` is omitted. Note that `ss` displays `TIME_WAIT` as `TIME-WAIT`.

```bash
ss -tan
```

Flags:
- `-t`: Show TCP sockets
- `-a`: Show **all** sockets (both `LISTEN` and active/closing states)
- `-n`: Show numeric IPs and ports

**Sample Output (illustrative):**
```text
State       Recv-Q  Send-Q  Local Address:Port   Peer Address:Port
LISTEN      0       128     0.0.0.0:22           0.0.0.0:*
LISTEN      0       511     0.0.0.0:80           0.0.0.0:*
ESTAB       0       0       10.0.1.25:22         203.0.113.10:54322
ESTAB       0       0       10.0.1.25:80         198.51.100.44:61012
TIME-WAIT   0       0       10.0.1.25:80         203.0.113.10:54388
```

**What this tells you:**
- `ESTAB` (`ESTABLISHED`): Two active sessions exist—your SSH session from `203.0.113.10:54322` to port `22`, and a web user from `198.51.100.44:61012` connected to port `80`.
- `TIME-WAIT`: An HTTP connection to port `80` recently closed (`nginx` closed it first) and is waiting out its cleanup timer.
- `Recv-Q` / `Send-Q`: Bytes queued waiting to be read by the app (`Recv-Q`) or acknowledged by the remote peer (`Send-Q`). Consistently high values indicate a slow app or network bottleneck.

---

### 6. Important points
- **A listening port does not get "used up" by one client:** The `LISTEN` socket stays open while the kernel creates separate `ESTABLISHED` sockets for each client.
- **UDP has no `ESTABLISHED` handshake:** UDP services appear as `UNCONN` in `ss -tulnp` because UDP is connectionless.
- **`LISTEN` on `127.0.0.1` vs `0.0.0.0`:** Listening on `127.0.0.1:8080` only allows connections from inside the same machine; `0.0.0.0:8080` accepts external network traffic (if allowed by firewalls/Security Groups).
- **`TIME_WAIT` is normal:** Seeing dozens of `TIME-WAIT` sockets on a busy web server is healthy; seeing tens of thousands can indicate a service opening and closing short-lived connections without connection pooling.

#### State Comparison Table

| State | `ss` Label | Meaning | Action Needed? |
| :--- | :--- | :--- | :--- |
| **Listening** | `LISTEN` | Server is up and waiting for new connections | Normal for servers; verify bind address (`0.0.0.0` vs `127.0.0.1`) |
| **Established** | `ESTAB` | Active TCP session transferring data | Normal; high counts mean heavy active traffic |
| **Time Wait** | `TIME-WAIT` | Recently closed connection waiting `2 * MSL` (~60s) before full cleanup | Normal in moderate numbers; use keep-alive/pooling if excessive |

#### Command Comparison Table

| Command | Root (`sudo`) Needed? | Shows UDP? | Shows `ESTAB` / `TIME-WAIT`? | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| `ss -tulnp` | Only to see other users' PIDs | Yes | No (only `LISTEN` / `UNCONN`) | Checking which service owns which open port |
| `ss -tan` | No | No | Yes | Checking live connections and socket states |

---

### 7. DevOps relevance
- **AWS EC2 & Security Groups:** When a web app on EC2 times out, `sudo ss -tulnp` proves whether the app is actually `LISTEN`ing on `0.0.0.0:80` (or mistakenly bound to `127.0.0.1:80`) before you blame the AWS VPC Security Group or NACL.
- **Docker:** Running `ss -tulnp` on the host shows `docker-proxy` listening on published host ports (`-p 8080:80`), confirming port forwarding is active.
- **Kubernetes:** Inside a pod or node, `ss -tan` helps debug `Connection refused` (nothing in `LISTEN`) or **ephemeral port exhaustion** when microservices create too many `TIME-WAIT` sockets against a database or external API.
- **CI/CD (GitHub Actions / Deployments):** Smoke-test steps often verify a service bound its port (`ss -tuln`) before marking a deployment healthy, or wait until old `ESTAB` connections drain during graceful shutdowns.

---

### 8. Quick revision
- `LISTEN` = service is waiting for connections; `ESTAB` = live active session; `TIME-WAIT` = closed connection waiting safely before port reuse.
- A single `LISTEN` port supports many concurrent `ESTAB` connections because each connection has a unique `(Src IP, Src Port, Dst IP, Dst Port)` 4-tuple.
- Use `sudo ss -tulnp` to see **what is listening and which process owns it**; use `ss -tan` to see **all TCP states** (`LISTEN`, `ESTAB`, `TIME-WAIT`).
- Always check the **Local Address** (`0.0.0.0` vs `127.0.0.1`) when debugging unreachable services—an app listening only on `127.0.0.1` rejects external traffic even if firewalls are open.
