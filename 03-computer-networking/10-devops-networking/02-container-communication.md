# Container-to-Container & External Communication

### 1. What is it?
**Container-to-container communication** lets isolated containers on the same host talk to each other over a private virtual network, while **external communication** lets outside users or servers reach a container through the host's IP and a published port. Docker handles this using **user-defined bridge networks**, an **embedded DNS server** (automatic name resolution inside Docker), and **port publishing** (`-p host_port:container_port`).

### 2. Why is it needed?
- **Dynamic container IPs break hardcoded configs:** Containers get new private IP addresses every time they restart. Hardcoding IPs (like `172.17.0.2`) fails in production.
- **Name-based discovery:** On a user-defined bridge network, containers can call each other by container name (for example, `http://api:5000` or `postgres://db:5432`) without knowing IPs.
- **Network isolation:** By default, all containers on the default `bridge` network can reach each other. Creating separate user-defined networks isolates apps (e.g., keeping `app-net` separate from `monitoring-net`).
- **Controlled external access:** Containers run inside private virtual networks unreachable from the internet. Port publishing (`-p 8080:80`) safely exposes only the specific port you choose on the Linux host.

### 3. How does it work?
1. **Create a user-defined bridge network:** Docker creates an isolated virtual switch (Linux bridge) with its own subnet (for example, `172.18.0.0/16`).
2. **Attach containers to the network:** Each container gets a virtual Ethernet pair (`veth`) plugged into that bridge and receives a private IP.
3. **Docker embedded DNS resolves names:** Docker runs an internal DNS server at `127.0.0.11` inside every container on a user-defined network. When container `web` looks up `api`, `127.0.0.11` returns `api`'s current private IP.
4. **Containers talk directly over the bridge:** Traffic from `web` to `api` travels across the virtual bridge inside the Linux kernel without leaving the host.
5. **Port publishing exposes a service externally:** When you run a container with `-p 8080:80`, Docker adds a NAT (`DNAT`) rule in `iptables`/`nftables` on the host so incoming traffic to `<Host-IP>:8080` forwards to `<Container-IP>:80`.
6. **Inspecting the network:** `docker network inspect <network>` prints the subnet, gateway, connected containers, and their assigned IPs for troubleshooting.

### 4. Real-world example
Think of an **office building**:
- **User-defined bridge network** is a private floor reserved for one company.
- **Embedded DNS** is the floor's internal directory: you dial `"Finance"` instead of memorizing room numbers that change whenever teams move desks.
- **Port publishing (`-p 8080:80`)** is the building's front reception desk: outside visitors cannot walk straight into private rooms, so they arrive at the public lobby window (`8080`) and get directed to the internal reception room (`80`).

### 5. Technical example
Suppose you are running Docker on an **Ubuntu Linux AWS EC2 instance**, hosting an Nginx web proxy (`web`) and a backend API (`api`) on a custom network `app-net`, and accessing Nginx from your **Windows laptop**.

```text
Windows Laptop / Browser
        |
        |  HTTP -> <EC2-Public-IP>:8080
        v
+-------------------------------------------------------------+
| AWS EC2 Ubuntu Host (iptables NAT: 8080 -> 172.18.0.3:80)   |
|                                                             |
|  +------------------ app-net (172.18.0.0/16) ------------+  |
|  |  Docker Embedded DNS: 127.0.0.11                      |  |
|  |                                                       |  |
|  |  +----------------+   http://api:5000  +-----------+  |  |
|  |  | web (nginx)    | -----------------> | api       |  |  |
|  |  | 172.18.0.3:80  |                    | 172.18.0.2|  |  |
|  |  +----------------+                    +-----------+  |  |
|  +-------------------------------------------------------+  |
+-------------------------------------------------------------+
```

> **Note on `sudo`:** Run `docker` without `sudo` if your Ubuntu user is in the `docker` group (`sudo usermod -aG docker $USER`); otherwise prefix commands with `sudo`.

**Step 1: Create the user-defined bridge network and start both containers**
```bash
docker network create app-net
docker run -d --name api --network app-net hashicorp/http-echo -listen=:5000 -text="ok"
docker run -d --name web --network app-net -p 8080:80 nginx:alpine
```

**Sample Output** (illustrative):
```text
7c9e2b4a1f08d6e3a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4
9a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f47c9e2b4a1f08d6e3
f4e3d2c1b0a9f8e7d6c5b4a3f2e1d0c9b8a7f6e5d4c3b2a1f08d6e37c9e2b4a1
```
- `-d` runs containers in the background.
- `--network app-net` places both containers on the same isolated bridge with DNS enabled.
- `-p 8080:80` maps EC2 host port `8080` to container port `80` (EC2 Security Group must allow inbound TCP `8080`).

**Step 2: Verify container-to-container DNS resolution**
```bash
docker exec web getent hosts api
```

**Sample Output** (illustrative):
```text
172.18.0.2      api
```
- `web` resolved `api` via Docker's embedded DNS (`127.0.0.11`) to its internal IP without exposing port `5000` to the host.

**Step 3: Inspect the network**
```bash
docker network inspect app-net
```

**Sample Output** (illustrative):
```json
[
    {
        "Name": "app-net",
        "Driver": "bridge",
        "IPAM": {
            "Config": [
                {
                    "Subnet": "172.18.0.0/16",
                    "Gateway": "172.18.0.1"
                }
            ]
        },
        "Containers": {
            "9a1b2c3d4e5f...": {
                "Name": "api",
                "IPv4Address": "172.18.0.2/16"
            },
            "f4e3d2c1b0a9...": {
                "Name": "web",
                "IPv4Address": "172.18.0.3/16"
            }
        }
    }
]
```
- **`Driver: "bridge"`:** Local single-host virtual switch.
- **`Subnet` / `Gateway`:** Private IP range (`172.18.0.0/16`) and host bridge gateway (`172.18.0.1`).
- **`Containers`:** Shows every attached container and its assigned private IP.

### 6. Important points

| Feature | Default `bridge` (`docker0`) | User-Defined Bridge (`app-net`) |
| :--- | :--- | :--- |
| **Automatic DNS by container name** | No (only deprecated `--link`) | **Yes** (`127.0.0.11` embedded DNS) |
| **Isolation between apps** | Weak (all default containers share it) | **Strong** (separate network per stack) |
| **Attach/detach running containers** | Must recreate container | Supported (`docker network connect` / `disconnect`) |
| **Production recommendation** | Avoid | **Recommended** (Docker Compose creates one automatically) |

- **Port format is always `HOST:CONTAINER`:** `-p 8080:80` means host port `8080` forwards to container port `80`.
- **Bind to localhost for internal-only services:** Use `-p 127.0.0.1:8080:80` when an SSH tunnel or local reverse proxy (like host Nginx) should reach the container, blocking direct public internet access even if firewall rules are loose.
- **Container-to-container does not need `-p`:** Containers on the same user-defined network reach each other's listening ports directly (e.g., `api:5000`), even without `-p`.
- **`EXPOSE` in a `Dockerfile` does not publish ports:** `EXPOSE 80` is only documentation; `-p` is still required for external traffic.

### 7. DevOps relevance
- **Docker Compose:** Automatically creates a user-defined bridge network for every `docker compose up`, letting your `nginx` container proxy to `http://backend:8000` using service names.
- **AWS EC2 & Security Groups:** Publishing `-p 8080:80` opens the port on the EC2 OS, but external clients still get blocked unless the **AWS Security Group** allows inbound TCP `8080`. Note also that Docker manipulates `iptables` directly and can bypass `ufw` rules on Ubuntu.
- **CI/CD (GitHub Actions):** Integration tests spin up app + database containers on a shared Docker network or `services:` block and connect using service hostnames (`db:5432`) instead of `localhost`.
- **Kubernetes transition:** Docker's embedded DNS and isolated bridge concepts scale up to Kubernetes **Services** and **CoreDNS**, where pods discover each other by service name across multiple nodes.

### 8. Quick revision
- Always use a **user-defined bridge network** instead of the default `bridge` so containers get **isolation** and **automatic DNS** (`127.0.0.11`).
- Use `-p <host_port>:<container_port>` (e.g., `-p 8080:80`) only for services that need external access; internal container-to-container traffic works without `-p`.
- Remember `-p 127.0.0.1:8080:80` binds only to the host's loopback interface, keeping the port private from outside traffic.
- Use `docker network inspect <network>` to check subnets, gateways, attached containers, and their private IPs when debugging connectivity.
