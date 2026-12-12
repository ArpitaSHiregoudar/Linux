# UDP (User Datagram Protocol)

### 1. What is it?
**UDP (User Datagram Protocol)** is a fast, **connectionless** protocol at the **Transport Layer** (Layer 4 of the OSI model) used to send data across a network. Unlike connection-oriented protocols, UDP sends independent packets called **datagrams** (self-contained units of data) directly to a destination without establishing a connection first or verifying that every packet arrived.

---

### 2. Why is it needed?
* **Eliminates connection setup delay:** Sending data immediately without a handshake saves round-trip time, which is critical for short requests like DNS lookups.
* **Prioritizes speed over guaranteed delivery:** Real-time applications like **VoIP** (voice calls) and **live video streaming** cannot pause to wait for lost packets to be resent—late audio or video frames are useless anyway.
* **Keeps overhead extremely low:** UDP uses a tiny **8-byte header** (compared to TCP's 20+ bytes), reducing bandwidth usage and CPU processing.
* **Supports one-to-many communication:** Because there is no dedicated connection per client, UDP naturally supports **broadcast** (one-to-all on a local network) and **multicast** (one-to-group).
* **Lets applications control reliability:** Protocols like **QUIC (HTTP/3)** and gaming engines build custom reliability on top of UDP when standard retransmission rules are too rigid.

---

### 3. How does it work?
1. **Application creates data:** An application (for example, a DNS client or video streamer) passes data to the operating system's UDP layer along with the destination IP address and port number.
2. **UDP wraps the data:** UDP attaches a minimal **8-byte header** containing four fields: Source Port, Destination Port, Length, and Checksum, forming a **UDP datagram**.
3. **IP routes the datagram:** The datagram is handed to the Network Layer (IP), which addresses and sends it over the network immediately—no connection setup or handshake occurs.
4. **Receiver processes the datagram:** The destination host reads the Destination Port to deliver the payload to the listening application, optionally checking the **Checksum** to detect data corruption.
5. **No acknowledgments or retries:** If a datagram is dropped or arrives out of order, UDP does not notify the sender or retransmit it; any recovery is left to the application.

---

### 4. Real-world example
Think of UDP like **sending postcards through the mail**.
* You write the message and destination address on each postcard and drop them straight into the mailbox without calling the recipient first to ask if they are ready.
* There are **no delivery receipts**—you do not get confirmation when a postcard arrives, and if one gets lost in transit, the post office will not resend it.
* If you send three postcards in a row, Postcard #2 might arrive before Postcard #1, but the process is **cheap, fast, and lightweight**.

---

### 5. Technical example
In a typical **Ubuntu Linux instance on AWS EC2**, almost every outbound web request or package update starts with a **DNS query over UDP port 53**.

#### UDP Header & DNS Flow (ASCII Diagram)
```text
UDP Datagram Header (8 Bytes Total)
+----------------------+----------------------+
|   Source Port (16b)  | Destination Port(16b)|
+----------------------+----------------------+
|     Length (16b)     |    Checksum (16b)    |
+----------------------+----------------------+
|              Application Payload            |
+---------------------------------------------+

Ubuntu EC2 Instance                        VPC DNS Resolver (169.254.169.253)
[ephemeral UDP port]  --- 1. DNS Query (UDP:53) --->  [Listening on UDP:53]
                      <-- 2. DNS Reply (UDP:53) ----
(No handshake, no ACK, completed in a single round trip)
```

#### 1) Check listening UDP sockets on Ubuntu Linux
Run `ss` to view active UDP listeners on your EC2 instance (`sudo` is **not** required to list sockets, though adding `sudo` reveals the process names owned by `root` or system users):
```bash
sudo ss -ulnp
```
*Flags: `-u` (UDP), `-l` (listening), `-n` (numeric ports), `-p` (show process).*

**Sample Output (illustrative):**
```text
State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
UNCONN  0       0       127.0.0.53%lo:53     0.0.0.0:*          users:(("systemd-resolve",pid=612,fd=13))
UNCONN  0       0       0.0.0.0:68           0.0.0.0:*          users:(("systemd-network",pid=498,fd=19))
UNCONN  0       0       127.0.0.1:323        0.0.0.0:*          users:(("chronyd",pid=745,fd=5))
```
* **Explanation:**
  * `UNCONN` means "unconnected"—normal for listening UDP sockets because UDP has no connection state.
  * `127.0.0.53%lo:53` is `systemd-resolved` handling local DNS queries on UDP port `53`.
  * `0.0.0.0:68` is the DHCP client obtaining an IP lease from the AWS VPC.
  * `127.0.0.1:323` is `chronyd` (NTP time synchronization).

#### 2) Send a UDP DNS lookup and capture it
Run a DNS query with `dig` (no `sudo` needed):
```bash
dig @8.8.8.8 example.com +short
```
**Sample Output (illustrative):**
```text
93.184.216.34
```
* **Explanation:** `dig` sends a single UDP datagram to `8.8.8.8` on port `53` and prints the returned IP address without opening a TCP session.

To verify the UDP traffic on the wire (`sudo` **is** required for packet capture):
```bash
sudo tcpdump -i eth0 udp port 53 -n -c 2
```
**Sample Output (illustrative):**
```text
10:15:02.114210 IP 10.0.1.25.54192 > 8.8.8.8.53: 41203+ [1au] A? example.com. (52)
10:15:02.126845 IP 8.8.8.8.53 > 10.0.1.25.54192: 41203 1/0/1 A 93.184.216.34 (68)
```
* **Explanation:** Notice there is no `SYN`/`ACK` handshake—just one 52-byte query from `10.0.1.25.54192` to `8.8.8.8.53` and one 68-byte reply back about 12 ms later.

---

### 6. Important points
* **Stateless & connectionless:** No handshake before sending and no teardown when done.
* **Best-effort delivery:** Packets can be dropped, duplicated, or arrive out of order.
* **No congestion or flow control:** UDP sends as fast as the application writes, which can overwhelm slow receivers or networks if the app does not throttle itself.
* **Checksum is mandatory in IPv6, optional in IPv4** (though enabled by default on modern Linux systems).
* **Common UDP ports to remember for interviews:**
  * `53` — DNS (queries)
  * `67 / 68` — DHCP
  * `123` — NTP (clock sync)
  * `161` — SNMP (monitoring)
  * `443` — QUIC / HTTP/3
  * `51820` — WireGuard VPN

| Feature | UDP | TCP |
| :--- | :--- | :--- |
| **Connection** | Connectionless | Connection-oriented (3-way handshake) |
| **Header Size** | 8 bytes | 20–60 bytes |
| **Reliability** | Best-effort (no ACKs/retries) | Guaranteed (ACKs, retransmissions) |
| **Ordering** | Not guaranteed | Strict byte-stream order |
| **Speed / Latency** | Very fast, minimal overhead | Slightly slower due to overhead |
| **Use Cases** | DNS, VoIP, live streaming, gaming, heartbeats | HTTP/HTTPS, SSH, databases, file transfers |

---

### 7. DevOps relevance
* **AWS Networking & Load Balancing:**
  * **AWS Security Groups & NACLs:** You must explicitly allow UDP rules (for example, `UDP 53` for DNS or `UDP 51820` for VPN). Remember that **NACLs are stateless**, so you must allow both inbound and outbound ephemeral UDP ports (`1024–65535`).
  * **AWS Network Load Balancer (NLB):** Supports **UDP** and **TCP_UDP** listeners for high-throughput, low-latency workloads like gaming, IoT telemetry, and media streaming.
  * **VPC Flow Logs:** Logs UDP as protocol number **`17`** (`protocol = 17`), helping you debug dropped packets.
* **Health Checks & Service Discovery:**
  * Distributed tools like **HashiCorp Consul** (Serf gossip protocol over UDP `8301`/`8302`) and cluster heartbeat monitors use lightweight UDP pings to detect unhealthy nodes quickly with minimal CPU and network overhead.
* **Docker & Kubernetes:**
  * **CoreDNS** (`kube-dns` service on **UDP port 53**) resolves every Pod and Service name inside a Kubernetes cluster. High-traffic clusters often tune UDP conntrack timeouts or deploy **NodeLocal DNSCache** to avoid UDP connection-tracking bottlenecks.
  * **Container Overlay Networks:** CNI plugins like **Flannel** and **Calico/Cilium** frequently encapsulate Pod-to-Pod traffic inside **VXLAN (UDP port 4789)** or **Geneve (UDP port 6081)**.
* **Linux Administration & Monitoring:**
  * Time-sync daemons (`chronyd` on **UDP 123**) keep EC2 instances and CI/CD runners synchronized so TLS certificates, logs, and build timestamps remain accurate.
  * Use `ss -u` to inspect UDP sockets and `netstat -su` / `nstat -az Udp*` to check `packet receive errors` caused by full socket buffers.

---

### 8. Quick revision
* **UDP is a connectionless, stateless Layer 4 protocol** that sends independent datagrams with an **8-byte header**.
* **It trades reliability for speed and low latency**—no handshake, no acknowledgments, no retransmissions, and no packet ordering.
* **Ideal for real-time and lightweight traffic:** DNS (`53`), NTP (`123`), VoIP, live streaming, online gaming, VPNs (WireGuard `51820`), and cluster heartbeats/health checks.
* **In Linux, use `ss -ulnp` to inspect listening UDP sockets** (`UNCONN` state) and `sudo tcpdump udp` to capture datagrams.
* **In AWS and Kubernetes, watch out for stateless NACLs, protocol `17` in VPC Flow Logs, CoreDNS (`UDP 53`), and VXLAN (`UDP 4789`).**
