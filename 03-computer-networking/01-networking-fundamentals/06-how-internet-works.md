# How the Internet Works

### 1. What is it?
The **Internet** is a global "network of networks" connecting millions of private, public, and cloud networks using standard communication rules (**protocols**). When you open a website hosted on AWS EC2, your device uses an **ISP** (Internet Service Provider—the company supplying your internet access), **DNS** (Domain Name System—the internet's phonebook), **routing hops** across intermediate networks, **TCP** (Transmission Control Protocol—a reliable connection layer), and **HTTP** (Hypertext Transfer Protocol—the web request/response language) to fetch the page.

---

### 2. Why is it needed?
* **No single direct wire:** Your laptop is not directly wired to an AWS data center; traffic must cross multiple independent networks seamlessly.
* **Human-friendly access:** People remember names like `app.example.com`, while routers only forward traffic using numeric **IP addresses** (like `203.0.113.25`).
* **Reliable delivery over an unreliable path:** Packets can take different routes, arrive out of order, or drop on busy links—protocols ensure the full webpage arrives intact.
* **Standardized communication:** A Windows laptop, a home Wi-Fi router, an ISP backbone, and an Ubuntu Linux server running Nginx on AWS all speak the same open standards.

---

### 3. How does it work?
When you type `http://app.example.com` in your browser to reach an EC2-hosted site:

1. **Local Network & ISP Entry:** Your browser sends the request through your operating system to your local router, which forwards it to your **ISP** (your gateway to the wider Internet).
2. **DNS Lookup:** If the IP address is not cached locally, your device queries a **DNS resolver** (often your ISP's or `8.8.8.8`). The resolver walks the DNS hierarchy (Root → `.com` TLD → Authoritative nameserver such as AWS Route 53) to get the EC2 server's public IP (e.g., `203.0.113.25`).
3. **Routing Hops Across the Internet:** Your data is split into small **packets** stamped with source and destination IPs. Each router along the path examines the destination IP, checks its routing table (built via **BGP**, Border Gateway Protocol), and forwards the packet one **hop** closer—through regional and Tier-1 backbone ISPs—until it enters AWS's network and reaches your VPC's **Internet Gateway (IGW)**.
4. **TCP Connection (3-Way Handshake):** Before sending web data, your laptop and the EC2 instance open a reliable **TCP** session on port `80` (or `443` for HTTPS):
   * Client sends `SYN` ("Can we connect?")
   * Server replies `SYN-ACK` ("Yes, ready.")
   * Client sends `ACK` ("Confirmed, starting transfer.")
   *(If HTTPS is used, a **TLS handshake** follows immediately to encrypt the session.)*
5. **HTTP Request & Response:** Your browser sends an `HTTP GET /` request. Inside the EC2 instance, **Nginx** (listening on port `80`) processes it and returns an `HTTP/1.1 200 OK` response containing HTML/CSS/JSON. Those response packets route back across the Internet to your browser, which renders the page.

---

### 4. Real-world example
Think of ordering a custom book from a publisher in another city:
* **DNS Lookup:** You look up "Apex Books" in a directory to get their exact street address.
* **ISP & Routing Hops:** You drop your order form at a local post office (your ISP). It passes through regional sorting hubs (intermediate routers) until it reaches the publisher's city hub and loading dock (AWS IGW).
* **TCP Handshake:** Before shipping fragile items, the courier calls ahead to confirm the recipient is home and ready to sign (`SYN` / `SYN-ACK` / `ACK`).
* **HTTP Response:** You send the specific order ("Book Title, Edition 2" = `GET /`), and the publisher ships the book back (`200 OK` + payload).

---

### 5. Technical example
Suppose an Ubuntu EC2 instance running **Nginx** is reachable at `app.example.com` (`203.0.113.25`). Below is the end-to-end traffic path from your Windows laptop (or a Linux terminal via SSH):

```text
[Laptop / Client]
       |
       |  1. DNS Query (UDP/53): "What is app.example.com?" -> 203.0.113.25
       v
[Home Router & ISP] ---> [Hop 2..N: Backbone Routers (BGP)] ---> [AWS Edge & VPC IGW]
                                                                         |
                                                2. TCP 3-Way Handshake   |
                                                3. HTTP GET / (TCP/80)   v
                                                             [EC2 Security Group]
                                                                         |
                                                                         v
                                                             [Ubuntu EC2: Nginx :80]
                                                                         |
                                                4. HTTP 200 OK + HTML  --+
```

From a Linux client (no `sudo` needed for any of these diagnostic commands), you can inspect each stage directly:

#### Step A: Check DNS resolution (`dig`)
```bash
# No sudo required
dig +short app.example.com
```
**Sample Output (Illustrative):**
```text
203.0.113.25
```
* **Explanation:** Confirms DNS successfully resolved `app.example.com` to the EC2 instance's public/Elastic IP. If this returns nothing or `NXDOMAIN`, the failure is at DNS before any TCP packet leaves for EC2.

#### Step B: Trace routing hops (`traceroute` or `tracepath`)
```bash
# No sudo required for standard UDP/ICMP tracepath
tracepath -n app.example.com
```
**Sample Output (Illustrative):**
```text
 1?: [LOCALHOST]                      pmtu 1500
 1:  192.168.1.1                       1.820ms
 2:  100.64.0.1                        6.410ms
 3:  198.51.100.14                    14.230ms
 4:  52.93.24.10                      28.550ms
 5:  no reply
```
* **Explanation:**
  * Hop `1` (`192.168.1.1`) is your local router; Hop `2` is your ISP gateway.
  * Hop `3` is an intermediate transit router; Hop `4` enters AWS's edge network (`52.93.x.x`).
  * Hop `5: no reply` is normal for cloud VMs—AWS Security Groups or routers drop traceroute probe packets even when web traffic (`80`/`443`) works.

#### Step C: Verify TCP handshake and HTTP response (`curl -v`)
```bash
# No sudo required
curl -v http://app.example.com
```
**Sample Output (Illustrative):**
```text
*   Trying 203.0.113.25:80...
* Connected to app.example.com (203.0.113.25) port 80 (#0)
> GET / HTTP/1.1
> Host: app.example.com
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Content-Type: text/html
< Content-Length: 612
<
<!DOCTYPE html>
<html>...</html>
```
* **Explanation:**
  * `Trying 203.0.113.25:80...` → `Connected` proves routing reached EC2 and the **TCP 3-way handshake** succeeded (Security Group and NACL allowed port `80`).
  * `>` lines show the outgoing **HTTP request** headers.
  * `< HTTP/1.1 200 OK` and `Server: nginx/1.24.0 (Ubuntu)` show the **HTTP response** returned by Nginx on the EC2 instance.

---

### 6. Important points

| Stage | Protocol / Component | Typical Port | What Happens If It Fails |
| :--- | :--- | :--- | :--- |
| **ISP Access** | Local Gateway / ISP | — | No internet connectivity at all (`Network is unreachable`). |
| **DNS Lookup** | DNS (UDP/TCP) | `53` | Browser says *Site can't be reached / DNS_PROBE_FINISHED_NXDOMAIN*. |
| **Routing Hops** | IP + BGP | — | Packets loop or time out before reaching AWS (`Request timed out`). |
| **Connection** | TCP (+ TLS for HTTPS) | `80` / `443` | Connection hangs or is refused (`Connection timed out` / `Connection refused`). |
| **Web Response** | HTTP / HTTPS | `80` / `443` | TCP connects, but app returns errors like `404 Not Found` or `502 Bad Gateway`. |

* **DNS caching & TTL:** Results are cached locally (OS/browser) and at resolvers for a **TTL** (Time To Live) duration—changes to an EC2 IP may take minutes to propagate.
* **Stateless routing vs stateful TCP:** Intermediate ISP routers only care about forwarding individual IP packets hop-by-hop; only the client and the EC2 server maintain TCP session state.
* **Cloud firewalls sit in front of EC2:** Even if Nginx runs on Ubuntu, an AWS **Security Group** (stateful) or **NACL** (stateless) blocking port `80`/`443` will drop the initial `SYN` packet, causing a TCP timeout.
* **Return path may differ (asymmetric routing):** Outbound and inbound packets across the Internet do not have to follow the exact same router hops.

---

### 7. DevOps relevance
* **Linux Troubleshooting (Divide & Conquer):** When users report "the site is down," isolate the exact layer in order: `dig` (DNS) → `curl -v` (TCP + HTTP) → `ss -tulpn` on EC2 (confirm Nginx is listening on `0.0.0.0:80`).
* **AWS VPC Architecture:** For an EC2 instance to serve Internet traffic, it needs a **public IP / Elastic IP** (or a public Load Balancer), a subnet route `0.0.0.0/0 → Internet Gateway (igw-...)`, permissive **NACLs**, and an inbound **Security Group** rule allowing TCP `80`/`443` from `0.0.0.0/0`, plus **Route 53** DNS records.
* **Docker & Kubernetes:** Containers bind ports internally; mapping (`docker run -p 80:80`) or Kubernetes **Service / Ingress** rules connect external TCP/HTTP requests arriving at the host/load balancer down to the container process.
* **CI/CD (GitHub Actions):** Pipeline runners rely on this exact flow to resolve package registries (`npm`, `apt`, Docker Hub), pull dependencies over HTTPS, and run post-deploy `curl` smoke tests against your EC2 endpoint.

---

### 8. Quick revision
* **Full request flow:** Client → Local Router → ISP → **DNS** (name to IP) → **Routing Hops** (IP/BGP across ISPs to AWS IGW) → **TCP Handshake** (`SYN`, `SYN-ACK`, `ACK`) → **HTTP Request/Response**.
* **DNS (`53`) translates names to IPs**; **TCP (`80`/`443`) establishes reliability**; **HTTP exchanges web content**.
* **Timeout vs Refused:** A TCP *timeout* usually points to routing or an AWS Security Group/firewall dropping packets; *Connection refused* means traffic reached EC2, but Nginx (or the service) is not listening on that port.
* **Diagnostic toolkit:** Use `dig` for DNS, `tracepath` for routing hops, and `curl -v` to verify both TCP connection and HTTP response in one command.
