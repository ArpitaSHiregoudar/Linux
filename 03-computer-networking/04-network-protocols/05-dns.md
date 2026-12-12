# DNS (Domain Name System)

### 1. What is it?
**DNS (Domain Name System)** is the internet's directory service that translates human-readable **domain names** (like `api.example.com`) into machine-readable **IP addresses** (like `54.172.10.25`). Without DNS, computers and browsers would not know which server IP address to connect to when you type a website name or connect to a remote service.

---

### 2. Why is it needed?
- **Human readability:** People easily remember names like `github.com`, not IPv4 numbers like `140.82.121.4` or long IPv6 addresses like `2606:4700::1`.
- **Dynamic infrastructure:** Cloud servers (like AWS EC2 instances) and containers frequently change IP addresses; DNS lets you update the IP in one place without changing client configs or code.
- **Load balancing and failover:** A single domain name can point to multiple backend IPs or reroute traffic to a healthy region automatically if a server goes down.
- **Service separation:** Different DNS records let one domain route web traffic to one server, email to another, and ownership verification to third-party SaaS tools.

---

### 3. How does it work?
When you run a command or open a URL for `app.example.com`, DNS resolves the name through a hierarchy of servers:

1. **Local Cache & `/etc/hosts`:** Your OS checks its local DNS cache and the `/etc/hosts` file first. If a valid entry exists, it returns the IP immediately.
2. **Recursive Resolver:** If not cached locally, your machine sends a query to a **recursive resolver** (usually provided by your ISP, AWS VPC DNS, or public DNS like `8.8.8.8` / `1.1.1.1`).
3. **Root Nameserver:** If the resolver has no cached answer, it asks one of the **Root Nameservers** (`.`), which replies with the address of the **TLD (Top-Level Domain)** nameserver for `.com`.
4. **TLD Nameserver:** The resolver queries the `.com` TLD nameserver, which replies with the **Authoritative Nameserver** responsible for `example.com` (for example, AWS Route 53).
5. **Authoritative Nameserver:** The resolver asks the authoritative nameserver for `app.example.com`. This server holds the actual DNS zone records and returns the IP address (e.g., `13.234.50.12`).
6. **Caching & Response:** The resolver caches the answer for the record's **TTL (Time to Live)** duration and returns the IP to your machine, which then connects to the server.

---

### 4. Real-world example
Think of DNS like the **contacts app on your phone**:
- You want to call **"Mom"** (the domain name), because remembering `Mom` is much easier than memorizing a 10-digit phone number (the IP address).
- If you do not have a friend's number saved, you check a directory (the recursive resolver), which asks the city operator (Root), then the neighborhood office (TLD), and finally the building reception desk (Authoritative Nameserver) that has the exact extension number.
- Once you get the number, you save it in your recent calls list (DNS cache) so you do not have to look it up again right away.

---

### 5. Technical example

#### ASCII Diagram: DNS Resolution Flow

```text
+-------------------+         (1) Query: app.example.com?         +------------------------+
| Ubuntu EC2 / Host | ------------------------------------------> |   Recursive Resolver   |
| (Client / dig)    | <------------------------------------------ |  (e.g. VPC DNS / 8.8.8.8)
+-------------------+         (8) Answer: 13.234.50.12            +------------------------+
                                                                     |    ^     |    ^     |    ^
                                     (2) Who handles .com?           |    |     |    |     |    |
                                    +--------------------------------+    |     |    |     |    |
                                    v                                     |     |    |     |    |
                           +-----------------+  (3) Ask .com TLD          |     |    |     |    |
                           | Root Nameserver | ---------------------------+     |    |     |    |
                           |       (.)       |                                  |    |     |    |
                           +-----------------+                                  |    |     |    |
                                                                                |    |     |    |
                                     (4) Who handles example.com?               |    |     |    |
                                    +-------------------------------------------+    |     |    |
                                    v                                                |     |    |
                           +-----------------+  (5) Ask Route 53 NS                  |     |    |
                           | TLD Nameserver  | --------------------------------------+     |    |
                           |     (.com)      |                                             |    |
                           +-----------------+                                             |    |
                                                                                           |    |
                                     (6) IP for app.example.com?                           |    |
                                    +------------------------------------------------------+    |
                                    v                                                           |
                           +-----------------------+  (7) A Record: 13.234.50.12 (TTL 300s)     |
                           | Authoritative NS      | -------------------------------------------+
                           | (AWS Route 53 Zone)   |
                           +-----------------------+
```

#### Inspecting DNS from an Ubuntu EC2 Instance (`dig` and `nslookup`)

Neither `dig` nor `nslookup` requires `sudo`. They run as a normal user (if `dig` is missing on minimal Ubuntu, install `dnsutils`).

**1. Query an `A` record with `dig`:**

```bash
dig app.example.com A
```

**Sample Output (illustrative):**

```text
; <<>> DiG 9.18.18-0ubuntu0.22.04-Ubuntu <<>> app.example.com A
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 41822
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:
;app.example.com.               IN      A

;; ANSWER SECTION:
app.example.com.        300     IN      A       13.234.50.12

;; Query time: 12 msec
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)
;; WHEN: Sat Dec 13 04:00:00 UTC 2026
;; MSG SIZE  rcvd: 60
```

**Important parts of the `dig` output:**
- `status: NOERROR`: Resolution succeeded. (`NXDOMAIN` means the domain does not exist; `SERVFAIL` means the nameserver failed to respond properly.)
- `ANSWER SECTION`: Shows the resolved record (`app.example.com`), **TTL** (`300` seconds), class (`IN` for Internet), record type (`A`), and target IP (`13.234.50.12`).
- `SERVER: 127.0.0.53#53`: Ubuntu's local `systemd-resolved` stub resolver listening on port `53` over `UDP`.

**2. Query specific records (`MX`, `TXT`, or trace full hierarchy) or use `nslookup`:**

```bash
# Short output (returns only the IP)
dig +short app.example.com

# Check mail servers and TXT verification records
dig example.com MX +short
dig example.com TXT +short

# Query using nslookup (works on both Linux and Windows)
nslookup app.example.com 8.8.8.8
```

**Sample Output for `nslookup` (illustrative):**

```text
Server:         8.8.8.8
Address:        8.8.8.8#53

Non-authoritative answer:
Name:   app.example.com
Address: 13.234.50.12
```

- `Server: 8.8.8.8`: Shows the DNS server you explicitly queried (`8.8.8.8`).
- `Non-authoritative answer`: Means `8.8.8.8` returned a cached result rather than being the authoritative nameserver itself.

---

### 6. Important points

#### Common DNS Record Types

| Record Type | Purpose | Example Value |
| :--- | :--- | :--- |
| **A** | Maps a domain name to an **IPv4** address | `app.example.com -> 13.234.50.12` |
| **AAAA** | Maps a domain name to an **IPv6** address | `app.example.com -> 2600:1f18:22:cd00::1` |
| **CNAME** | Creates an **alias** pointing one domain name to another domain name (cannot be used at the root/apex domain like `example.com`) | `www.example.com -> app.example.com` |
| **MX** | Specifies **Mail Exchange** servers and priority (lower number = higher priority) for receiving email | `10 mail1.example.com` |
| **TXT** | Stores arbitrary **text** for domain ownership verification, SPF, DKIM, and DMARC email security | `"v=spf1 include:_spf.google.com ~all"` |

#### Key Concepts to Remember
- **Ports & Protocols:** DNS primarily uses **UDP port 53** for fast queries. It falls back to **TCP port 53** for responses larger than 512 bytes (unless EDNS0 is used), DNSSEC responses, and zone transfers between nameservers.
- **Hierarchy Roles:**
  - **Root (`.`):** Top of the DNS tree; points resolvers to TLD servers.
  - **TLD (`.com`, `.org`, `.io`):** Points resolvers to the domain's authoritative nameservers.
  - **Authoritative Nameserver:** Holds the actual DNS records (e.g., AWS Route 53, Cloudflare DNS).
- **TTL (Time to Live):** Controls how long (in seconds) resolvers cache a record. Lower the TTL (e.g., `60s`) *before* a server migration so cutovers propagate quickly.
- **Resolution Order on Linux:** Controlled by `/etc/nsswitch.conf` (`hosts: files dns`), which typically checks `/etc/hosts` before querying DNS servers listed in `/etc/resolv.conf`.

---

### 7. DevOps relevance
- **AWS Route 53:** Amazon's managed authoritative DNS service.
  - **Public Hosted Zones** route internet traffic to ALBs, CloudFront, or EC2 instances.
  - **Private Hosted Zones** resolve internal names (e.g., `db.internal.corp`) inside an AWS VPC without exposing them to the public internet.
  - **Alias Records** (Route 53 specific) let you point a root apex domain (`example.com`) directly to an AWS Load Balancer or S3 website, avoiding the `CNAME` apex restriction.
  - **Routing Policies:** Supports Simple, Weighted (canary deployments), Latency-based, and Failover routing with health checks.
- **Linux Administration:** Troubleshooting "can't reach host" issues often starts with checking `/etc/hosts`, `/etc/resolv.conf`, `resolvectl status`, and testing with `dig +short` or `dig @8.8.8.8` to isolate local stub resolver issues vs. upstream DNS issues.
- **Docker:** Docker runs an embedded DNS server at `127.0.0.11` inside user-defined bridge networks so containers can reach each other by service or container name (e.g., `nginx` talking to `backend:8080`).
- **Kubernetes:** CoreDNS handles internal cluster service discovery, translating Service names like `auth-svc.prod.svc.cluster.local` into ClusterIPs.
- **CI/CD & Automation:** Terraform manages Route 53 records as Infrastructure as Code (`aws_route53_record`), while ACME clients (like Certbot for Nginx TLS certificates) automate `TXT` record updates for DNS-01 domain validation.

---

### 8. Quick revision
- **DNS** translates domain names to IP addresses over **UDP/TCP port 53** using a hierarchy: **Local Cache -> Recursive Resolver -> Root -> TLD -> Authoritative Nameserver**.
- **Core Records:** `A` (IPv4), `AAAA` (IPv6), `CNAME` (domain-to-domain alias), `MX` (email routing), and `TXT` (verification & email security).
- **TTL** determines how long DNS records stay cached; reduce TTL ahead of migrations or blue/green cutovers.
- **Troubleshooting:** Use `dig` (more detailed, preferred on Linux) or `nslookup` without `sudo`, and check `NOERROR` vs. `NXDOMAIN` or `SERVFAIL`.
- **Cloud & Containers:** **AWS Route 53** manages public/private hosted zones and Alias records, **Docker** uses `127.0.0.11`, and **Kubernetes** uses **CoreDNS** for service discovery.
