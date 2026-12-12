# Docker Networking

### 1. What is it?
Docker networking is the virtual networking layer that allows containers to communicate with each other, the host machine, and external networks. Under the hood, Docker uses Linux kernel features like **network namespaces** (isolated network stacks per container), **veth** (virtual Ethernet) pairs, and **bridges** (software network switches) to connect containers cleanly without needing physical cables.

---

### 2. Why is it needed?
- **Container isolation:** Each container gets its own IP address, routing table, and ports so multiple apps (e.g., two Nginx containers both using port `80`) do not clash on the same host.
- **Container-to-container communication:** Microservices (like a backend API and a database) need to discover and talk to each other reliably.
- **External access:** Users on the internet or an AWS VPC need a controlled way to reach services running inside containers via published ports.
- **Multi-host connectivity:** Applications scaled across multiple EC2 instances need containers on different servers to communicate as if they were on the same network.

---

### 3. How does it work?
1. When the Docker daemon starts on Linux, it creates a default virtual bridge interface named **`docker0`** (typically with IP `172.17.0.1/16`).
2. When you start a container using the default **bridge** driver, Docker creates an isolated **network namespace** for that container.
3. Docker creates a **`veth` pair** (a virtual network cable with two ends): one end (`eth0`) is placed inside the container, and the other end (`veth...`) is plugged into `docker0` on the host.
4. Docker assigns an IP address from the bridge subnet (e.g., `172.17.0.2`) to the container's `eth0`, and sets `docker0` as its default gateway.
5. For outbound internet traffic, Docker configures Linux **NAT (MASQUERADE)** rules in `iptables` so container IPs are translated to the host's IP.
6. For inbound traffic (e.g., `-p 8080:80`), Docker adds port-forwarding rules so traffic arriving on host port `8080` is routed to container port `80`.
7. Depending on the workload, you can switch drivers: **`host`** skips the bridge and shares the host's network directly, **`none`** disables external networking completely, and **`overlay`** encapsulates traffic (via VXLAN) across multiple Docker hosts.

---

### 4. Real-world example
Think of a large office building (**the Linux host**):
- **Bridge (`docker0`):** Like an internal office switchboard. Every room (**container**) has an internal extension (`172.17.0.x`) connected by a patch cord (**`veth` pair**) to the switchboard, and callers from outside reach a specific room through a receptionist forwarding a public line (**`-p` port mapping**).
- **Host:** Like removing the internal switchboard and plugging a desk phone directly into the building's main street line—fast and direct, but no two rooms can use the same line number.
- **None:** A soundproof room with no phone line at all—only internal self-talk (`localhost`/`lo`) is possible.
- **Overlay:** A private VPN tunnel linking office switchboards in two different cities (**multiple EC2 hosts**) so extensions in City A can dial City B directly.

---

### 5. Technical example
Suppose you SSH from your Windows laptop into an **Ubuntu Linux EC2 instance** and run an Nginx container on a user-defined bridge or the default `docker0` bridge.

#### Architecture (Default `bridge` / `docker0` on Ubuntu EC2)
```text
+-------------------------------------------------------------------+
| Ubuntu EC2 Host (eth0: 10.0.1.25 / Public IP)                     |
|                                                                   |
|   Internet / SSH / ALB ---> Host Port 8080 (NAT / iptables)       |
|                                  |                                |
|                                  v                                |
|                      +-----------------------+                    |
|                      | docker0 (172.17.0.1)  |  <-- Linux Bridge  |
|                      +-----------+-----------+                    |
|                         |                 |                       |
|                   vethA1b2c         vethD3e4f   <-- Host ends     |
|                         |                 |                       |
|          +--------------+--+           +--+--------------+        |
|          | eth0: 172.17.0.2|           | eth0: 172.17.0.3|        |
|          |   Nginx (:80)   |           |   App (:5000)   |        |
|          |  (Container A)  |           |  (Container B)  |        |
|          +-----------------+           +-----------------+        |
+-------------------------------------------------------------------+
```

#### Step 1: Run an Nginx container and inspect host interfaces
Run on Ubuntu EC2 (`sudo` is required for `docker` unless your user is in the `docker` group; `ip addr` works without `sudo`):

```bash
sudo docker run -d --name web -p 8080:80 nginx:alpine
ip addr show docker0
ip link show type veth
```

**Sample Output (Illustrative):**
```text
4: docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 02:42:a1:9c:31:02 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever

12: veth9a3f1c2@if11: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master docker0 state UP mode DEFAULT
    link/ether ae:44:7b:12:9d:01 brd ff:ff:ff:ff:ff:ff link-netnsid 0
```

**Output explanation:**
- `docker0` has IP `172.17.0.1/16` and `state UP`: this is the virtual switch gateway on the EC2 host.
- `veth9a3f1c2@if11`: the host side of the `veth` cable; `master docker0` confirms it is plugged into the `docker0` bridge, and `@if11` points to interface index `11` (`eth0`) inside the container's network namespace (`link-netnsid 0`).

#### Step 2: Check Docker networks and test other drivers
```bash
sudo docker network ls
sudo docker run --rm --network host nginx:alpine nginx -V
sudo docker run --rm --network none alpine ip addr
```

**Sample Output (Illustrative):**
```text
NETWORK ID     NAME      DRIVER    SCOPE
a1b2c3d4e5f6   bridge    bridge    local
b2c3d4e5f6a7   host      host      local
c3d4e5f6a7b8   none      null      local
```
*(In the `none` container, `ip addr` only lists `1: lo` (`127.0.0.1/8`) with no `eth0`.)*

---

### 6. Important points

#### Docker Network Drivers Summary
- **Default `bridge` (`docker0`):** Containers talk to each other by IP, **not** by container name.
- **User-defined `bridge` (`docker network create app-net`):** Includes Docker's embedded DNS server (`127.0.0.11`), so containers can reach each other by **container name** (e.g., `http://api:5000`), and offers better isolation than `docker0`.
- **`host`:** Removes network isolation between container and host; highest network throughput (zero NAT overhead), but only works on Linux hosts (not Docker Desktop on Windows/macOS in the same way) and risks port conflicts.
- **`none`:** Completely isolates the container from all networks (only `lo` loopback exists). Useful for offline batch jobs or high-security processing.
- **`overlay`:** Uses **VXLAN** encapsulation (UDP port `4789`) to create a virtual Layer 2 network spanning multiple Docker hosts (used in Docker Swarm).

#### Comparison: Docker Bridge vs Host vs None Networking

| Feature | Bridge (`bridge`) | Host (`host`) | None (`none`) |
| :--- | :--- | :--- | :--- |
| **Network Namespace** | Isolated per container | Shared with Linux host | Isolated (loopback `lo` only) |
| **Own IP Address** | Yes (e.g., `172.17.0.2`) | No (uses host IP) | No (only `127.0.0.1`) |
| **Port Mapping (`-p`)** | Required for external access | Ignored (binds host ports directly) | Not possible |
| **Performance** | Slight NAT/bridge overhead | Native host speed (no NAT) | N/A (no external traffic) |
| **Container DNS** | Yes (user-defined bridge only) | Uses host DNS | None |
| **Best Use Case** | Standard apps, microservices | High-throughput monitoring/proxies | Security-sensitive offline jobs |

---

### 7. DevOps relevance
- **Linux Administration:** Troubleshooting container connectivity often comes down to checking `ip link`, `bridge link`, `iptables -t nat -L`, and verifying `docker0` does not collide with corporate or VPC subnets.
- **AWS & Cloud Networking:** The default `172.17.0.0/16` subnet can overlap with an AWS VPC or VPN CIDR block; DevOps engineers customize `/etc/docker/daemon.json` (`bip` and `default-address-pools`) to avoid routing conflicts.
- **Docker & Compose:** Production `docker-compose.yml` stacks automatically create user-defined bridge networks so services resolve each other by service name (e.g., `db:5432`) without exposing database ports to the host.
- **Kubernetes (K8s):** Kubernetes builds on the exact same Linux primitives (`veth` pairs, network namespaces, bridges/CNI plugins) and uses overlay/encapsulation concepts (like VXLAN in Flannel/Calico) so pods across different EC2 nodes can talk directly.
- **CI/CD (GitHub Actions):** Service containers in CI pipelines communicate over a shared Docker bridge network, allowing test runners to connect to ephemeral Postgres or Redis containers by hostname.

---

### 8. Quick revision
- Docker creates **`veth` pairs** to connect each container's `eth0` (in its own network namespace) to the **`docker0`** Linux bridge on the host.
- Prefer **user-defined bridge** networks over the default `docker0` bridge because they provide automatic DNS resolution by container name.
- **`host`** shares the host's network stack (best speed, no port mapping isolation), while **`none`** removes all network access except `localhost`.
- **`overlay`** uses VXLAN tunnels to connect containers across multiple physical or cloud hosts (e.g., multiple EC2 instances).
- Always watch for IP CIDR overlaps between Docker's default `172.17.0.0/16` range and your AWS VPC or office VPN.
