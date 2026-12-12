# TCP (Transmission Control Protocol)

### 1. What is it?
**TCP (Transmission Control Protocol)** is a **connection-oriented** Transport Layer (Layer 4) protocol that provides reliable, ordered, and error-checked delivery of a stream of bytes between applications over an IP network. Before sending data, TCP establishes a virtual connection between the sender and receiver, tracks every byte with **sequence** and **acknowledgment** numbers, and regulates sending speed using **flow control**.

### 2. Why is it needed?
IP (Internet Protocol) only provides **best-effort** delivery—packets can be lost, duplicated, corrupted, or arrive out of order. TCP solves these problems:
- **Lost data recovery:** If a packet (called a **segment** at Layer 4) is dropped on the network, TCP detects the missing acknowledgment and retransmits it.
- **Correct ordering:** Packets taking different routes across the internet can arrive out of order; TCP reassembles them in the exact order sent.
- **No overwhelming the receiver:** A fast server can flood a slow client's memory buffer; TCP uses **flow control** so the sender pauses or slows down when needed.
- **Error detection:** Every TCP segment includes a **checksum** to detect corrupted data in transit.
- **Process-to-process delivery:** Using **port numbers** (e.g., `22` for SSH, `443` for HTTPS), TCP delivers data to the exact application running on a machine.

### 3. How does it work?
1. **Three-Way Handshake (Connection Establishment):**
   Before exchanging application data, the client and server synchronize their initial sequence numbers:
   - **SYN:** Client sends a `SYN` (Synchronize) segment with its initial sequence number (`Seq=x`).
   - **SYN-ACK:** Server replies with `SYN-ACK`, acknowledging the client (`Ack=x+1`) and sending its own initial sequence number (`Seq=y`).
   - **ACK:** Client replies with `ACK` (`Ack=y+1`). The connection is now `ESTABLISHED`.
2. **Sequence and Acknowledgment Numbers:**
   - Every byte sent has a **Sequence Number (`Seq`)** so the receiver knows where it fits in the data stream.
   - The receiver sends back an **Acknowledgment Number (`Ack`)** indicating the *next byte* it expects to receive. If the sender does not receive an `Ack` before a timeout, it retransmits the segment.
3. **Flow Control (Sliding Window):**
   - Each side advertises a **Window Size** (`rwnd` — Receive Window) in the TCP header telling the sender how many bytes of free buffer space it currently has.
   - The sender never sends more unacknowledged bytes than the receiver's advertised window. If the receiver's buffer fills up, it advertises `Win=0` until the application reads the buffered data.
4. **Congestion Control:**
   - TCP also monitors network congestion (packet loss or rising delay) and automatically reduces its sending rate so it does not overload intermediate routers.
5. **Graceful Termination (Four-Way Teardown):**
   - Either side sends a `FIN` (Finish) segment when done, which the other side acknowledges with `ACK`. Both sides close their half of the connection cleanly (`FIN` -> `ACK`, `FIN` -> `ACK`).

### 4. Real-world example
Think of TCP like a **registered, signed-receipt courier delivery for a multi-page contract**:
- First, you call the recipient to confirm they are ready to receive pages (**3-way handshake**).
- You number every page (`Page 1, 2, 3...`) so even if pages arrive in separate envelopes out of order, the recipient puts them back in sequence (**sequence numbers**).
- The recipient texts back, *"Got up to Page 3, send Page 4 next"* (**acknowledgment numbers**). If Page 4 gets lost, you re-send it.
- If the recipient says, *"My desk only has room for 2 pages right now,"* you wait before sending more (**flow control**).

### 5. Technical example

#### TCP Three-Way Handshake (Windows Laptop SSH to Ubuntu EC2)
When you SSH from your Windows laptop to an Ubuntu EC2 instance on port `22`, TCP performs the handshake before any SSH login prompt appears:

```text
Windows Laptop (Client)                     Ubuntu EC2 (Server :22)
        |                                            |
        |  1. SYN (Seq=100, Win=64240)               |
        | -----------------------------------------> |  (LISTEN -> SYN_RECV)
        |                                            |
        |  2. SYN-ACK (Seq=300, Ack=101, Win=62720)  |
        | <----------------------------------------- |
        |                                            |
        |  3. ACK (Seq=101, Ack=301)                 |
        | -----------------------------------------> |  (ESTABLISHED)
        |                                            |
        |  ==== Encrypted SSH Data Transfer ====     |
```

#### Inspecting Active TCP Connections and Handshake States on Ubuntu EC2
On your Ubuntu EC2 instance, use `ss` (socket statistics) to view live TCP connections and receive/send queue sizes (no `sudo` needed for basic socket info; add `sudo` to see process names owned by other users like `sshd` or `nginx`):

```bash
sudo ss -tnp state established '( sport = :22 or sport = :80 )'
```

**Sample Output (illustrative):**
```text
Recv-Q Send-Q   Local Address:Port      Peer Address:Port   Process
0      0        10.0.1.15:22            203.0.113.42:54312  users:(("sshd",pid=1142,fd=4))
0      64       10.0.1.15:80            203.0.113.88:49154  users:(("nginx",pid=980,fd=6))
```

**Understanding the output:**
- `Recv-Q`: Bytes waiting in the receive buffer for the application (`sshd`/`nginx`) to read. A consistently high `Recv-Q` means the app is too slow to read data, which triggers TCP flow control to shrink the advertised window.
- `Send-Q`: Bytes sent by the application that have not yet been acknowledged by the peer (`64` bytes waiting for `ACK` on port `80`).
- `Local Address:Port`: Private IP of the EC2 instance (`10.0.1.15`) and listening service port (`22` or `80`).
- `Peer Address:Port`: Client's IP and ephemeral source port (`54312`, `49154`).
- `Process`: The Linux daemon owning the TCP socket (visible because `sudo` was used).

To capture the actual `SYN`, `SYN-ACK`, and `ACK` flags on the wire (`sudo` required for packet capture):

```bash
sudo tcpdump -i eth0 -nn tcp port 22 -c 3
```

**Sample Output (illustrative):**
```text
04:10:01.112004 IP 203.0.113.42.54312 > 10.0.1.15.22: Flags [S], seq 100, win 64240, length 0
04:10:01.112045 IP 10.0.1.15.22 > 203.0.113.42.54312: Flags [S.], seq 300, ack 101, win 62720, length 0
04:10:01.135410 IP 203.0.113.42.54312 > 10.0.1.15.22: Flags [.], ack 301, win 501, length 0
```
*(In `tcpdump`, `[S]` = `SYN`, `[S.]` = `SYN-ACK`, and `[.]` = `ACK`.)*

### 6. Important points
- **TCP is byte-stream oriented:** It treats data as a continuous stream of bytes, not isolated messages.
- **Full-duplex:** Both client and server can send and receive data simultaneously once `ESTABLISHED`.
- **Header overhead:** A standard TCP header is **20 bytes** (without options), compared to 8 bytes for UDP.
- **Common TCP states to know for debugging:** `LISTEN` (waiting for connections), `SYN_SENT`, `SYN_RECV`, `ESTABLISHED`, `TIME_WAIT` (waiting after close so delayed packets don't corrupt a new connection), and `CLOSE_WAIT` (remote side closed, local app hasn't closed its socket yet).

| Feature | TCP | UDP |
| :--- | :--- | :--- |
| **Connection** | Connection-oriented (3-way handshake) | Connectionless |
| **Reliability** | Guaranteed delivery via `Seq`/`Ack` & retransmission | Best-effort (no retries) |
| **Ordering** | Strict byte ordering | No ordering guarantee |
| **Flow Control** | Yes (Sliding Window) | No |
| **Use Cases** | SSH (`22`), HTTP/HTTPS (`80`/`443`), Databases (`5432`, `3306`) | DNS queries (`53`), Video streaming, VoIP |

### 7. DevOps relevance
- **AWS Security Groups & NACLs:** Security Groups are **stateful** (allowing an inbound `SYN` on port `443` automatically permits the outbound `SYN-ACK` and data), whereas Network ACLs are **stateless** and require explicit rules for both inbound service ports and outbound ephemeral TCP ports (`1024–65535`).
- **Nginx & Load Balancers (ALB/NLB):** High traffic can exhaust available TCP ports or leave thousands of sockets in `TIME_WAIT`. DevOps engineers tune Linux kernel parameters (like `net.ipv4.ip_local_port_range` and `net.core.somaxconn`) and configure TCP keepalives to prevent dropped idle connections.
- **Docker & Kubernetes Debugging:** Health checks (Kubernetes **TCP readiness/liveness probes**) test whether a container completes the 3-way handshake on its target port. Stuck connections in `SYN_SENT` usually point to a firewall, Security Group, or NetworkPolicy drop, while `Connection Refused` (`RST` packet) means traffic reached the host, but no process is listening on that port.
- **CI/CD Pipelines (GitHub Actions):** Git pulls (`HTTPS`/`SSH`), Docker image pushes, and package downloads (`apt`, `npm`, `pip`) all rely on TCP; transient runner network issues show up as TCP timeouts or connection resets.

### 8. Quick revision
- **TCP** is a reliable, connection-oriented Layer 4 protocol that delivers an ordered stream of bytes.
- Connections begin with a **3-way handshake** (`SYN` -> `SYN-ACK` -> `ACK`) and end gracefully with `FIN`/`ACK`.
- **Sequence numbers** track sent bytes for ordering; **Acknowledgment numbers** confirm receipt and trigger retransmission on loss.
- **Flow control** uses the receiver's advertised **Window Size** to stop a fast sender from overflowing a slow receiver's buffer.
- In Linux/DevOps troubleshooting, use `ss` to inspect socket states/queues and `tcpdump` to verify `SYN`/`SYN-ACK`/`ACK` or `RST` packets.
