# Client-Server Architecture

### 1. What is it?
**Client-server architecture** is a computing model where tasks and resources are split between two roles: a **client** (a device or program that requests a service) and a **server** (a machine or program that waits for requests and sends back responses). They communicate over a network using agreed rules called **protocols** (such as HTTP or SSH) and specific **ports** (numbered communication doors on a machine, like port 80 for HTTP).

### 2. Why is it needed?
Before centralized servers, sharing files or applications required copying them onto every user's machine. Client-server architecture solves several core problems:
- **Centralized data and control:** Files, databases, and application logic live in one managed place instead of being duplicated across every user's laptop.
- **Resource efficiency:** Lightweight clients (phones, laptops, browsers) do not need heavy CPU, storage, or 24/7 uptime—the server handles the heavy lifting.
- **Easier updates and security:** Fixing a bug or applying a security patch on the server updates the service for all clients at once, while access rules can be enforced in one place.
- **Multi-user concurrency:** One server can serve hundreds or thousands of clients simultaneously over the network.

### 3. How does it work?
Communication follows a **request-response lifecycle**:
1. **Server listens:** A server program starts on a host machine and **binds** (attaches) to a network IP address and a port (for example, Nginx listening on port `80`).
2. **Client initiates connection:** The client looks up the server's IP address (often via DNS) and opens a network connection to that IP and port using an **ephemeral port** (a temporary port chosen by the client OS).
3. **Client sends request:** The client sends a structured request message (such as an HTTP `GET /` request or an SSH login request).
4. **Server processes request:** The server validates the request, runs the required logic (reads a web page, queries a database, or authenticates a user), and prepares the result.
5. **Server sends response:** The server sends a response back to the client's IP and ephemeral port (for example, `200 OK` with HTML content, or an error like `404 Not Found`).
6. **Connection closes or persists:** Depending on the protocol, the connection is closed or kept open briefly for follow-up requests, while the server stays running and listening for the next client.

### 4. Real-world example
Think of ordering food at a **restaurant**:
- **You (Client):** You sit at a table, read the menu, and place a specific order (request) with the kitchen. You do not need to own a commercial stove or store bulk ingredients at home.
- **Kitchen (Server):** The kitchen stays open, waits for orders from many tables, prepares the dish using shared ingredients, and sends the plated meal (response) back to your table number.

### 5. Technical example
Consider accessing an **Nginx** web server running on an **Ubuntu AWS EC2** instance from a **Windows laptop**.

```text
+---------------------------+                    +-----------------------------------+
|      Windows Laptop       |                    |      AWS EC2 (Ubuntu Linux)       |
|         (Client)          |                    |             (Server)              |
|                           |  1. TCP + HTTP GET |                                   |
|  Browser / curl           | -----------------> |  Public IP: 203.0.113.25          |
|  Local IP: 192.168.1.15   |     Port 80        |  Listening: 0.0.0.0:80 (Nginx)    |
|  Ephemeral Port: 54321    |                    |                                   |
|                           |  2. HTTP 200 OK    |  Reads /var/www/html/index.html   |
|  Renders webpage          | <----------------- |  Sends HTML response              |
+---------------------------+                    +-----------------------------------+
```

#### Step A: Verify Nginx is listening on the EC2 server (Ubuntu Linux)
On the EC2 instance, check which process is listening on port `80`. Standard `ss` works without `sudo`, though `sudo` is needed to see the exact process name (`nginx`) owned by root.

```bash
sudo ss -tulpn | grep :80
```

**Sample Output (illustrative):**
```text
tcp   LISTEN 0      511          0.0.0.0:80        0.0.0.0:*    users:(("nginx",pid=1142,fd=6))
tcp   LISTEN 0      511             [::]:80           [::]:*    users:(("nginx",pid=1142,fd=7))
```

**Output breakdown:**
- `tcp` / `LISTEN`: Nginx is actively waiting for incoming TCP connections.
- `0.0.0.0:80`: Listening on all IPv4 addresses on port `80` (standard HTTP). `[::]:80` is the IPv6 equivalent.
- `users:(("nginx",pid=1142,fd=6))`: Confirms the `nginx` process (PID `1142`) owns this listening socket.

#### Step B: Send a request from the Windows laptop (Client)
From Windows PowerShell or Command Prompt, send an HTTP request to the EC2 instance's public IP (no admin privileges required):

```powershell
curl.exe -I http://203.0.113.25
```

**Sample Output (illustrative):**
```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Sun, 13 Dec 2026 04:00:00 GMT
Content-Type: text/html
Content-Length: 615
Connection: keep-alive
```

**Output breakdown:**
- `HTTP/1.1 200 OK`: Status line from the server confirming the request succeeded.
- `Server: nginx/1.24.0 (Ubuntu)`: Identifies the server software handling the request.
- `Content-Type` & `Content-Length`: Tells the client the response format (`text/html`) and size (`615` bytes).

#### Step C: Check the server log on EC2
No `sudo` is required if your user is in the `adm` group; otherwise prefix with `sudo`:

```bash
tail -n 1 /var/log/nginx/access.log
```

**Sample Output (illustrative):**
```text
198.51.100.10 - - [13/Dec/2026:04:00:00 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.7.1"
```

**Output breakdown:**
- `198.51.100.10`: The client's public IP address seen by the EC2 server.
- `"HEAD / HTTP/1.1" 200`: The request method (`HEAD` from `curl.exe -I`), requested path (`/`), and returned status (`200`).
- `"curl/8.7.1"`: The `User-Agent` string identifying the client program.

### 6. Important points
| Aspect | Client | Server |
| :--- | :--- | :--- |
| **Primary role** | Initiates requests for data or services | Waits passively (`LISTEN`) and sends responses |
| **Lifecycle** | Runs on demand (short-lived connections) | Runs continuously (always-on daemon/service) |
| **Port usage** | Uses a temporary **ephemeral port** (e.g., `54321`) | Uses a fixed **well-known port** (e.g., `22`, `80`, `443`) |
| **Examples** | Chrome, `curl`, `ssh`, `psql`, `kubectl` | Nginx, `sshd`, PostgreSQL, Kubernetes API server |

- **A machine can play both roles:** Your EC2 server acts as a **server** to your Windows browser on port `80`, and as a **client** when it calls `apt update` or queries an RDS database on port `5432`.
- **Stateless vs. Stateful:** Protocols like HTTP are **stateless** (each request stands alone unless cookies/tokens are added), while SSH or database connections are **stateful** (the server tracks your active session).
- **Same-machine client-server:** Running `curl http://localhost` on the EC2 instance itself is still client-server communication over the loopback interface (`127.0.0.1`).

### 7. DevOps relevance
- **Linux administration:** Managing server processes with `systemd` (`systemctl status nginx`, `systemctl restart ssh`) and verifying listening ports with `ss -tulpn`.
- **AWS & Security Groups:** Inbound rules on an EC2 Security Group define which **clients** (source IPs) can reach which **server ports** (e.g., allow port `22` from your laptop IP, port `80/443` from `0.0.0.0/0`).
- **Docker:** Containers often run a single server process in the foreground (e.g., Nginx on container port `80`) exposed to clients via port mapping (`-p 8080:80`).
- **Kubernetes:** `kubectl` on your laptop is a CLI client talking to the `kube-apiserver` over HTTPS (`443`/`6443`); inside the cluster, Kubernetes `Services` route client Pods to backend server Pods.
- **CI/CD (GitHub Actions):** The CI runner acts as a client when pushing Docker images to a registry or SSHing into an EC2 server to deploy updates.

### 8. Quick revision
- **Client vs. Server:** The client initiates requests using an ephemeral port; the server listens continuously on a known port and returns responses.
- **Request-Response Lifecycle:** Listen -> Connect -> Send Request -> Process -> Send Response.
- **Role is per-connection:** One Linux host can be a web server to users and a database client to RDS at the same time.
- **DevOps checks:** Use `ss -tulpn` to verify a server is listening, `curl` to test responses, and Security Groups/firewalls to allow client traffic to the server port.
