# TCP vs UDP

### 1. What is it?
**TCP (Transmission Control Protocol)** and **UDP (User Datagram Protocol)** are the two main **Transport Layer (Layer 4)** protocols used to send data between applications over a network. **TCP** is connection-oriented and guarantees reliable, ordered delivery of data, whereas **UDP** is connectionless and sends packets (**datagrams**) rapidly without guaranteeing delivery or order.

---

### 2. Why is it needed?
Different cloud applications and microservices have different trade-offs between **accuracy** and **speed**:
- **Reliable delivery problem:** APIs, databases, and file transfers cannot afford missing or out-of-order bytes—one dropped byte can corrupt a JSON payload or SQL transaction. TCP solves this with acknowledgments and retransmissions.
- **Low-latency / real-time problem:** Live video, voice calls, DNS lookups, and real-time metrics cannot wait for lost packets to be resent because delayed data becomes useless. UDP solves this by avoiding connection handshakes and retransmission delays.
- **Resource efficiency:** Maintaining connection state consumes CPU and memory. UDP lets high-throughput services (like DNS or log shippers) handle millions of small requests with minimal overhead.

---

### 3. How does it work?
**TCP (Reliable, Connection-Oriented):**
1. **Three-Way Handshake:** Before sending data, the client and server exchange `SYN` → `SYN-ACK` → `ACK` packets to establish a connection.
2. **Sequencing & Acknowledgments:** Data is split into numbered segments. The receiver sends `ACK` packets to confirm receipt and reorders out-of-order segments.
3. **Retransmission & Flow Control:** If an `ACK` is missing, the sender retransmits the lost segment and adjusts sending speed (**congestion/flow control**) so the receiver is not overwhelmed.
4. **Connection Teardown:** Both sides close the session cleanly using `FIN` and `ACK` packets.

**UDP (Fast, Connectionless):**
1. **No Handshake:** The sender immediately wraps data into a small 8-byte header UDP datagram and fires it toward the destination IP and port.
2. **Best-Effort Delivery:** The network routes each datagram independently; there are no sequence numbers, `ACK`s, or automatic retries.
3. **Application Responsibility:** If reliability is needed (for example, in HTTP/3 over **QUIC**), the application layer handles it instead of the OS kernel.

---

### 4. Real-world example
- **TCP is like a certified courier with signature confirmation:** Before shipping, you confirm the recipient is home (handshake). Every box is numbered (1 of 3, 2 of 3, 3 of 3), and the recipient signs for each box. If box 2 goes missing, the courier sends a replacement so the full order arrives intact and in order.
- **UDP is like shouting updates across a stadium or tossing flyers:** You don't check who is listening first, and you don't wait for confirmation. It is instant and lightweight, but if someone misses a word due to noise, you just keep going with the latest update.

---

### 5. Technical example
Consider a typical cloud setup on **AWS**: an **Ubuntu EC2** web/API server behind an **AWS VPC** receiving **TCP** traffic (HTTPS/REST API on port `443` and SSH on port `22` from a Windows laptop) while making **UDP** queries to a DNS resolver on port `53` and pushing metrics over UDP.

```text
+-------------------+       TCP :443 (HTTPS / API)        +------------------------+
|  Client / Micro-  | ==================================> |   Ubuntu EC2 (Nginx)   |
|  service (Docker) | <== ACK / Retransmit if dropped === |   10.0.1.15 (AWS VPC)  |
+-------------------+                                     +-----------+------------+
                                                                      |
                                            UDP :53 (DNS Query)       |
                                            ------------------------->| AWS DNS (10.0.0.2)
                                            <-------------------------+ (Fast, 1 packet each)
```

On the **Ubuntu EC2** instance, you can inspect active TCP and UDP sockets using `ss` (Socket Statistics). No `sudo` is required to list open listening sockets (`-tuln`), though `sudo` is needed with `-p` to see process names owned by other users like `root`:

```bash
sudo ss -tulnp
```

**Sample Output (illustrative):**
```text
Netid State   Recv-Q Send-Q Local Address:Port   Peer Address:Port Process
udp   UNCONN  0      0      127.0.0.53%lo:53     0.0.0.0:*         users:(("systemd-resolve",pid=612,fd=13))
udp   UNCONN  0      0      0.0.0.0:8125         0.0.0.0:*         users:(("datadog-agent",pid=1420,fd=9))
tcp   LISTEN  0      511    0.0.0.0:80           0.0.0.0:*         users:(("nginx",pid=1104,fd=6))
tcp   LISTEN  0      128    0.0.0.0:22           0.0.0.0:*         users:(("sshd",pid=842,fd=3))
```

**Important parts of the output:**
- **`Netid` (`tcp` / `udp`):** Shows whether the socket uses TCP or UDP.
- **`State` (`LISTEN` vs `UNCONN`):** TCP sockets sit in `LISTEN` waiting for handshakes, while UDP sockets show `UNCONN` (unconnected) because UDP does not maintain connections.
- **`Local Address:Port`:** Port `53` (`systemd-resolved`) and `8125` (StatsD metrics) use UDP for fast fire-and-forget traffic; ports `80` (`nginx`) and `22` (`sshd`) use TCP for reliable sessions.
- **`Process`:** Displays the daemon and PID bound to each port (visible because `sudo` was used).

---

### 6. Important points

#### TCP vs UDP Comparison Table

| Feature | TCP | UDP |
| :--- | :--- | :--- |
| **Connection Type** | Connection-oriented (3-way handshake) | Connectionless (no handshake) |
| **Reliability** | Guaranteed delivery via `ACK` & retransmission | Best-effort; packets may drop without notice |
| **Ordering** | Strictly ordered using sequence numbers | No ordering guaranteed |
| **Header Size** | 20–60 bytes (higher overhead) | 8 bytes (minimal overhead) |
| **Speed / Latency** | Slower due to handshake, ACKs, and congestion control | Faster, minimal latency |
| **Flow & Congestion Control** | Built-in | None |
| **Communication Pattern** | Unicast only (1-to-1) | Unicast, Broadcast, and Multicast (1-to-many) |
| **Common Protocols / Ports** | HTTP/HTTPS (`80`/`443`), SSH (`22`), PostgreSQL (`5432`), gRPC | DNS (`53`), DHCP (`67`/`68`), NTP (`123`), StatsD (`8125`), HTTP/3 (QUIC `443`) |

#### When to use TCP vs UDP in Microservices and Cloud Apps
- **Use TCP when correctness and state matter:**
  - **Synchronous microservice APIs:** REST/JSON over HTTP/1.1 or HTTP/2, **gRPC**, and GraphQL calls where lost payload bytes break parsing or business logic.
  - **Databases & Message Brokers:** PostgreSQL, MySQL, Redis, Kafka, and RabbitMQ require ordered, lossless reads and writes.
  - **Remote Admin & CI/CD:** SSH from Windows/Linux laptops, Git pushes over HTTPS/SSH, and Docker image pulls.
- **Use UDP when low latency or high-volume telemetry matters:**
  - **Service Discovery & DNS:** Kubernetes CoreDNS and AWS VPC DNS lookups (`port 53`) where a single small request/response is faster without a 3-way handshake.
  - **Metrics & Observability:** StatsD (`8125`) or syslog agents emitting thousands of non-critical metrics per second without blocking the app if a collector slows down.
  - **Real-time Media & Edge Protocols:** WebRTC (voice/video), VoIP, gaming servers, and **HTTP/3 (QUIC)** at CDNs/load balancers to avoid TCP **head-of-line blocking**.

---

### 7. DevOps relevance
- **AWS Security Groups & NACLs:** You must explicitly select the protocol (`TCP`, `UDP`, or `All`) in AWS Security Group rules. A common beginner mistake is allowing `TCP 53` when DNS primarily needs `UDP 53` (and `TCP 53` only for large responses/zone transfers).
- **Docker Port Mapping:** Docker defaults `-p 8080:80` to **TCP**. For UDP services (like a DNS container or game/metrics server), you must append `/udp`, e.g., `docker run -p 8125:8125/udp`.
- **Kubernetes Services & CoreDNS:** Kubernetes `Service` manifests default `protocol: TCP`. If your cluster DNS (`CoreDNS`) fails, pods cannot resolve service names—always check both `UDP 53` and `TCP 53` in `NetworkPolicy` rules.
- **Load Balancers (AWS ALB vs NLB):** AWS Application Load Balancer (ALB) handles HTTP/HTTPS/gRPC (**TCP** at Layer 7), whereas Network Load Balancer (NLB) supports both **TCP and UDP** at Layer 4 for ultra-low-latency workloads.
- **Troubleshooting Connection Timeouts:** In Linux, `tcpdump -i eth0 udp port 53` or `nc -zv <host> <port>` (TCP) vs `nc -zuv <host> <port>` (UDP) helps verify whether firewalls are silently dropping packets.

---

### 8. Quick revision
- **TCP** is connection-oriented, ordered, and reliable (3-way handshake, `ACK`s, retransmissions); **UDP** is connectionless, unordered, and fast (8-byte header, best-effort).
- Choose **TCP** for microservices APIs (REST, gRPC), databases, SSH, and file transfers where data loss is unacceptable.
- Choose **UDP** for DNS, real-time audio/video (WebRTC), metrics (StatsD), NTP, and HTTP/3 (QUIC) where low latency matters more than retransmission.
- In **Docker and Kubernetes**, port mappings and `Service` definitions default to **TCP**—you must explicitly specify `/udp` or `protocol: UDP` when needed.
- On Linux, `ss -tulnp` shows TCP sockets in `LISTEN` state and UDP sockets in `UNCONN` state.
