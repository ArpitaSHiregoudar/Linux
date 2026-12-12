# nslookup and dig

### 1. What is it?
`nslookup` (Name Server Lookup) and `dig` (Domain Information Groper) are command-line tools used to query **DNS (Domain Name System)** servers and troubleshoot domain name resolution. **DNS** acts like the internet's phonebook, translating human-readable domain names (such as `example.com`) into IP addresses (such as `93.184.216.34`). `nslookup` gives quick, simple lookups, while `dig` provides detailed, script-friendly DNS responses.

### 2. Why is it needed?
* **Verify DNS changes:** Confirm whether newly added or updated DNS records (like an `A` record pointing to a new server IP) have propagated.
* **Isolate network vs. DNS issues:** Check if an application is failing because a server is down or simply because the hostname cannot resolve to an IP.
* **Bypass local DNS cache:** Query a specific public DNS server (such as Google's `8.8.8.8` or Cloudflare's `1.1.1.1`) to compare against your system's default resolver.
* **Inspect different record types:** Check mail routing (`MX`), domain aliases (`CNAME`), domain verification/SPF strings (`TXT`), and authoritative name servers (`NS`).
* **Debug split-horizon DNS:** Verify whether an internal hostname resolves to a private IP inside a cloud VPC versus a public IP outside.

### 3. How does it work?
1. You run `nslookup` or `dig` with a domain name (and optionally a record type like `A`, `MX`, or `TXT`, or a target DNS server like `@8.8.8.8`).
2. Unless you specify a custom DNS server, the tool reads your Linux system's configured DNS resolver from `/etc/resolv.conf`.
3. It sends a **DNS query** (typically over **UDP port 53**, or **TCP port 53** for large responses) to that resolver.
4. If the resolver does not have the answer cached, it queries root, Top-Level Domain (TLD), and **authoritative name servers** (the servers holding the official DNS records for that domain).
5. The DNS server returns a response divided into sections—most importantly `ANSWER` (the requested record) and `AUTHORITY` (which name servers are responsible for the domain)—which `nslookup` or `dig` prints to your terminal.

### 4. Real-world example
Imagine calling directory assistance instead of guessing a friend's phone number.
* **`nslookup`** is like asking the operator, *"What is the phone number for Joe's Pizza?"* and getting back just the name and number.
* **`dig`** is like asking the operator for the full call log: which phonebook edition they checked (`HEADER`), the exact number (`ANSWER`), which branch manager owns the listing (`AUTHORITY`), and how long it took them to look it up (`Query time`).
* **`dig @8.8.8.8`** is like calling a different directory service (Google's directory instead of your local carrier's) to double-check if your local directory has outdated information.

### 5. Technical example
Suppose you SSH from your Windows laptop into an **Ubuntu EC2 instance** inside an **AWS VPC** to verify why your Nginx site or API client cannot reach `api.example.com`. Neither `dig` nor `nslookup` requires `sudo` (both are part of the `dnsutils` package on Ubuntu).

```text
+-------------------+        Query: api.example.com        +---------------------+
| Ubuntu EC2        | -----------------------------------> | AWS VPC DNS         |
| (dig / nslookup)  |        (default /etc/resolv.conf)     | (169.254.169.253)   |
+-------------------+                                      +---------------------+
         |
         |  dig @8.8.8.8 api.example.com
         +-----------------------------------------------> +---------------------+
                       (bypass VPC DNS, test public DNS)   | Google Public DNS   |
                                                           | (8.8.8.8)           |
                                                           +---------------------+
```

#### A. Basic `dig` query and reading `ANSWER` / `AUTHORITY` sections
Command (no `sudo` required):
```bash
dig example.com A
```

**Sample Output:**
```text
; <<>> DiG 9.18.18-0ubuntu0.22.04.2-Ubuntu <<>> example.com A
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 41235
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 2, ADDITIONAL: 1

;; QUESTION SECTION:
;example.com.                   IN      A

;; ANSWER SECTION:
example.com.            300     IN      A       93.184.216.34

;; AUTHORITY SECTION:
example.com.            86400   IN      NS      a.iana-servers.net.
example.com.            86400   IN      NS      b.iana-servers.net.

;; Query time: 14 msec
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)
;; WHEN: Sun Dec 13 04:05:00 UTC 2026
;; MSG SIZE  rcvd: 112
```

**How to interpret the output:**
* **`status: NOERROR`:** The query succeeded (`NXDOMAIN` means the domain does not exist; `SERVFAIL` means the DNS server failed to answer).
* **`QUESTION SECTION`:** Confirms what you asked for (`example.com`, Internet class `IN`, IPv4 `A` record).
* **`ANSWER SECTION`:** The actual result. `300` is the **TTL (Time to Live)** in seconds (how long resolvers can cache it), and `93.184.216.34` is the resolved IPv4 address.
* **`AUTHORITY SECTION`:** Lists the **authoritative NS (Name Server)** records (`a.iana-servers.net`, `b.iana-servers.net`) that own the domain's zone. If `ANSWER` is empty (e.g., querying a non-existent record), `AUTHORITY` often shows the domain's **SOA (Start of Authority)** record so you know which server declared it missing.
* **`SERVER:`** Shows which DNS server answered (`127.0.0.53` is Ubuntu's `systemd-resolved` stub resolver).

#### B. Clean output for scripts with `dig +short`
Command (no `sudo` required):
```bash
dig +short example.com
```

**Sample Output:**
```text
93.184.216.34
```
* `+short` strips headers and metadata, returning only the answer—ideal for shell scripts and quick checks.

#### C. Querying a specific DNS server (`dig @8.8.8.8`) and other record types
Command (no `sudo` required):
```bash
dig @8.8.8.8 example.com MX +noall +answer
dig @8.8.8.8 example.com TXT +short
```

**Sample Output:**
```text
example.com.            86400   IN      MX      0 .
"v=spf1 -all"
```
* `@8.8.8.8` forces `dig` to query Google Public DNS directly instead of your EC2 instance's local/VPC resolver.
* `+noall +answer` hides everything except the `ANSWER` section (useful when you want TTL and record type without clutter).

#### D. Quick lookup with `nslookup`
Command (no `sudo` required):
```bash
nslookup -type=A example.com 8.8.8.8
```

**Sample Output:**
```text
Server:         8.8.8.8
Address:        8.8.8.8#53

Non-authoritative answer:
Name:   example.com
Address: 93.184.216.34
```
* **`Non-authoritative answer`:** Normal for cached lookups—it means `8.8.8.8` fetched or cached the answer rather than being the primary owner of `example.com`.

### 6. Important points
* **Install if missing:** On minimal Ubuntu images, install both tools with `sudo apt update && sudo apt install -y dnsutils`.
* **`/etc/hosts` caveat:** `dig` and `nslookup` query DNS servers directly and **ignore `/etc/hosts`**; use `getent hosts <domain>` to test how normal Linux apps resolve a name.
* **Common DNS record types to know:**

| Record Type | Purpose | Example Use Case |
| :--- | :--- | :--- |
| `A` / `AAAA` | Maps hostname to IPv4 / IPv6 address | Pointing `app.example.com` to an EC2 / Load Balancer IP |
| `CNAME` | Alias pointing one hostname to another | Pointing `www.example.com` to an AWS ALB DNS name |
| `MX` | Specifies mail servers for a domain | Routing company email to Google Workspace or SES |
| `TXT` | Stores arbitrary text metadata | SPF/DKIM email security, domain ownership verification |
| `NS` | Lists authoritative name servers | Checking whether Route 53 or Cloudflare manages DNS |

* **`nslookup` vs `dig`:**

| Feature | `nslookup` | `dig` |
| :--- | :--- | :--- |
| Availability | Linux, macOS, and Windows (built-in) | Linux and macOS (`dnsutils` / `bind-utils`) |
| Output detail | Brief and human-readable | Detailed (shows TTL, flags, `ANSWER`, `AUTHORITY`, query time) |
| Automation / scripting | Awkward to parse | Excellent (`dig +short`) |
| Troubleshooting depth | Basic lookups | Preferred by network and DevOps engineers |

### 7. DevOps relevance
* **AWS & VPC debugging:** Compare `dig internal.corp` (against the VPC resolver at `169.254.169.253` or `.2` of the VPC CIDR) with `dig @8.8.8.8` to verify **AWS Route 53** private hosted zones and DNS propagation after blue/green cutovers.
* **Kubernetes:** Run `dig` inside a debug pod (e.g., `dnsutils` or `busybox`) to verify **CoreDNS** service discovery (such as `my-svc.default.svc.cluster.local`).
* **Docker:** Troubleshoot container-to-container DNS resolution against Docker's embedded DNS server (`127.0.0.11`).
* **Nginx & reverse proxies:** Confirm upstream service FQDNs resolve properly and check TTLs when Nginx caches stale backend IPs.
* **CI/CD pipelines:** Use `dig +short` in GitHub Actions deployment scripts to wait until a newly provisioned domain or SSL validation `TXT` record is live before running integration tests.

### 8. Quick revision
* `nslookup` and `dig` query DNS servers directly (bypassing `/etc/hosts`) over UDP/TCP port 53 without needing `sudo`.
* Use `dig +short <domain>` for clean IP/record output in scripts, and `dig @8.8.8.8 <domain>` to test against an external DNS server.
* In `dig` output, check `status: NOERROR`, read the resolved IP and TTL in the `ANSWER` section, and check the domain's authoritative name servers (`NS` / `SOA`) in the `AUTHORITY` section.
* Know core record types (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`) and key status codes (`NOERROR`, `NXDOMAIN`, `SERVFAIL`).
* Prefer `dig` for Linux troubleshooting and automation; use `nslookup` when you need a quick cross-platform check (including Windows).
