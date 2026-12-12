# Lab 3: Test DNS Resolution and /etc/hosts

### 1. Objective
In this lab, you will learn how Ubuntu resolves domain names into IP addresses using local configuration files (`/etc/hosts` and `/etc/resolv.conf`) and DNS diagnostic tools (`resolvectl`, `nslookup`, and `dig`). By the end, you will be able to inspect your EC2 instance's active DNS servers, query specific DNS records, and understand how local `/etc/hosts` overrides behave compared to direct DNS queries.

### 2. Prerequisites
- An Ubuntu AWS EC2 instance (Ubuntu 22.04 LTS or 24.04 LTS) running and reachable via SSH from your Windows PowerShell terminal:
  ```powershell
  ssh -i "your-key.pem" ubuntu@<EC2_PUBLIC_IP>
  ```
- **AWS Network / Security Group:** Default outbound rules on your EC2 Security Group allow all outbound traffic, which includes DNS (UDP and TCP port 53). Do **not** remove inbound port 22 (SSH) rules while working on the instance.
- **Packages:** `systemd-resolved` (`resolvectl`) is pre-installed on Ubuntu EC2. You may need to install `dnsutils` (which provides `dig` and `nslookup`) if it is not already present.

### 3. Commands / Configuration

> [!NOTE]
> Pay attention to whether each command runs as a **normal user (`ubuntu`)** or requires **`sudo`** (root privileges). Only system-wide package installs and editing `/etc/hosts` require `sudo`.

#### Step 1: Check `/etc/resolv.conf` and `systemd-resolved` status (Normal user)
Inspect how Ubuntu configures its local DNS stub resolver and which upstream DNS servers your EC2 VPC provides:

```bash
ls -l /etc/resolv.conf
cat /etc/resolv.conf
```
- `ls -l /etc/resolv.conf` shows whether `/etc/resolv.conf` is a symbolic link managed by `systemd-resolved` (typically pointing to `/run/systemd/resolve/stub-resolv.conf`).
- `cat /etc/resolv.conf` displays the active `nameserver` entry (usually `127.0.0.53`, Ubuntu's local DNS stub listener).

Next, view the actual upstream DNS server(s) configured on your network interface:

```bash
resolvectl status
```
- `resolvectl status` queries `systemd-resolved` directly and shows the per-interface DNS servers (on AWS EC2, this is typically your VPC's `.2` resolver, such as `172.31.0.2`).

#### Step 2: Inspect `/etc/hosts` (Normal user)
View the static hostname-to-IP mappings on your EC2 instance:

```bash
cat /etc/hosts
```
- `/etc/hosts` is checked by the system resolver before querying external DNS servers (as configured in `/etc/nsswitch.conf`).

#### Step 3: Verify or install DNS tools (`dig` and `nslookup`) (Normal user / `sudo` if needed)
Check if `dig` and `nslookup` are already installed:

```bash
which dig nslookup
```
- If both paths (such as `/usr/bin/dig` and `/usr/bin/nslookup`) are printed, skip the installation below.
- If either is missing, install `dnsutils` using `sudo`:

```bash
sudo apt update
sudo apt install -y dnsutils
```

#### Step 4: Test DNS resolution with `nslookup` and `dig` (Normal user)
Run basic DNS lookups against your default resolver and against a public DNS resolver (`1.1.1.1`):

```bash
nslookup example.com
dig example.com
dig +short example.com
dig @1.1.1.1 example.com A
dig example.com MX +short
```
- `nslookup example.com` performs a quick A/AAAA lookup and prints the answering DNS server and resolved IP(s).
- `dig example.com` sends a DNS query and returns detailed header flags, question, answer, TTL, and query timing.
- `dig +short example.com` prints only the resolved IP address(es) for quick scripting or verification.
- `dig @1.1.1.1 example.com A` bypasses your default EC2 resolver and queries Cloudflare's public DNS (`1.1.1.1`) directly for `A` (IPv4) records.
- `dig example.com MX +short` queries Mail Exchange (`MX`) records.

#### Step 5: Safely test a local `/etc/hosts` override (`sudo` for edit, Normal user for tests)

> [!WARNING]
> Never overwrite `/etc/hosts` with `>` or delete the existing `127.0.0.1 localhost` line, as doing so can break local services and `sudo` hostname lookups. Always create a backup first and append only a safe test entry.

1. Back up `/etc/hosts` (`sudo` required):
   ```bash
   sudo cp /etc/hosts /etc/hosts.bak
   ```
2. Append a safe test domain pointing to loopback (`127.0.0.1`) (`sudo` required):
   ```bash
   echo "127.0.0.1 myapp.local" | sudo tee -a /etc/hosts
   ```
   - Using `| sudo tee -a /etc/hosts` safely appends the line without overwriting existing entries.
3. Compare how the OS resolver (`getent` and `ping`) vs. `dig` handles `myapp.local` (Normal user):
   ```bash
   getent hosts myapp.local
   ping -c 2 myapp.local
   dig myapp.local
   ```
   - `getent hosts myapp.local` uses the system's Name Service Switch (`/etc/nsswitch.conf`), so it reads `/etc/hosts` and resolves `myapp.local` to `127.0.0.1`.
   - `ping -c 2 myapp.local` also uses the system resolver, sending 2 ICMP packets to `127.0.0.1` and exiting cleanly.
   - `dig myapp.local` queries DNS servers directly (ignoring `/etc/hosts`), so it will return `NXDOMAIN` (non-existent domain).

#### Step 6: Cleanup (`sudo` required)
Restore the original `/etc/hosts` file so your instance stays clean:

```bash
sudo mv /etc/hosts.bak /etc/hosts
cat /etc/hosts
getent hosts myapp.local
```
- `sudo mv /etc/hosts.bak /etc/hosts` restores the exact backup you created before testing.
- `getent hosts myapp.local` should now return nothing (exit code 2), confirming the temporary entry is removed.
- **AWS Cost Cleanup:** This lab does not create any new AWS resources (no extra Elastic IPs, Route 53 hosted zones, or load balancers). When you are completely done practicing on your EC2 instance, remember to **Stop** or **Terminate** the EC2 instance in the AWS Console if you no longer need it to avoid ongoing AWS charges.

### 4. Expected Output

*(All outputs below are **illustrative sample outputs**; your exact IP addresses, interface names, and query timings will vary by AWS region and time.)*

**Sample Output — `cat /etc/resolv.conf`:**
```text
nameserver 127.0.0.53
options edns0 trust-ad
search ec2.internal
```

**Sample Output — `resolvectl status`:**
```text
Global
         Protocols: -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
  resolv.conf mode: stub

Link 2 (ens5)
    Current Scopes: DNS
         Protocols: +DefaultRoute -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
Current DNS Server: 172.31.0.2
       DNS Servers: 172.31.0.2
        DNS Domain: ec2.internal
```

**Sample Output — `cat /etc/hosts`:**
```text
127.0.0.1 localhost

# The following lines are desirable for IPv6 capable hosts
::1 ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
ff02::3 ip6-allhosts
```

**Sample Output — `nslookup example.com`:**
```text
Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   example.com
Address: 93.184.215.14
Name:   example.com
Address: 2606:2800:21f:cb07:6820:80da:af6b:8b2c
```

**Sample Output — `dig example.com`:**
```text
; <<>> DiG 9.18.28-0ubuntu0.24.04.1-Ubuntu <<>> example.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 41293
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 65494
;; QUESTION SECTION:
;example.com.                   IN      A

;; ANSWER SECTION:
example.com.            300     IN      A       93.184.215.14

;; Query time: 4 msec
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)
;; WHEN: Sun Dec 13 04:10:15 UTC 2026
;; MSG SIZE  rcvd: 56
```

**Sample Output — `getent hosts myapp.local` vs. `dig myapp.local` (while test entry is active):**
```text
$ getent hosts myapp.local
127.0.0.1       myapp.local

$ dig +noall +comments myapp.local
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 19842
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
```

### 5. Explanation
- **`nameserver 127.0.0.53` in `/etc/resolv.conf`:** Ubuntu routes local DNS queries through `systemd-resolved`, which listens on loopback IP `127.0.0.53:53` and caches responses locally before forwarding to your upstream DNS server.
- **`Current DNS Server: 172.31.0.2` in `resolvectl status`:** In AWS VPCs, the VPC base CIDR `+2` address (for example, `172.31.0.2` in a `172.31.0.0/16` VPC) is the Amazon-provided Route 53 Resolver. `DNS Domain: ec2.internal` lets short internal AWS hostnames resolve automatically within the VPC.
- **`status: NOERROR` vs. `status: NXDOMAIN` in `dig`:**
  - `NOERROR` means the DNS query succeeded and a valid domain exists.
  - `NXDOMAIN` means "Non-Existent Domain"—no DNS record exists for that name on the queried DNS server.
- **`ANSWER SECTION` (`example.com. 300 IN A 93.184.215.14`):**
  - `300` is the **TTL (Time to Live)** in seconds, indicating how long resolvers may cache the record.
  - `IN` stands for Internet class, and `A` indicates an IPv4 address record.
- **`Query time: 4 msec` and `SERVER: 127.0.0.53#53`:** Shows how fast the lookup completed and which DNS server (`#53` = port 53) answered. Subsequent runs of the same query often drop to `0 msec` because `systemd-resolved` caches the result.
- **Why `getent`/`ping` succeeded for `myapp.local` while `dig` returned `NXDOMAIN`:** Linux applications use the system resolver (`glibc` + `/etc/nsswitch.conf`), which checks `files` (`/etc/hosts`) before `dns`. By contrast, `dig` and `nslookup` are dedicated DNS diagnostic tools that bypass `/etc/hosts` and talk straight to DNS servers.

### 6. Troubleshooting Tips
1. **`dig: command not found` or `nslookup: command not found`**
   - **Cause:** The `dnsutils` package is not installed on minimal Ubuntu images.
   - **Fix:** Run `sudo apt update` followed by `sudo apt install -y dnsutils`.
2. **`;; connection timed out; no servers could be reached` in `dig`**
   - **Cause:** Either `systemd-resolved` is stopped/misconfigured, or an AWS Security Group / Network ACL is blocking outbound UDP/TCP port 53.
   - **Fix:** First check `systemctl status systemd-resolved` (start it safely if inactive with `sudo systemctl start systemd-resolved`). Next, test bypassing the stub with `dig @1.1.1.1 example.com`. If that also times out, verify in the AWS Console that your EC2 Security Group allows outbound traffic (UDP/TCP port 53 or All traffic) and your Subnet NACL allows outbound port 53 and inbound ephemeral return ports (`1024-65535`).
3. **`bash: /etc/hosts: Permission denied` when using `sudo echo ... >> /etc/hosts`**
   - **Cause:** Shell output redirection (`>>`) is handled by your current non-root shell before `sudo` runs `echo`.
   - **Fix:** Pipe to `sudo tee -a /etc/hosts` instead (`echo "127.0.0.1 myapp.local" | sudo tee -a /etc/hosts`), and always keep a backup (`/etc/hosts.bak`) before editing.
4. **`myapp.local` does not resolve with `getent hosts myapp.local` after editing `/etc/hosts`**
   - **Cause:** Typo in `/etc/hosts` (such as missing whitespace between IP and hostname), or `files` is missing/reordered in `/etc/nsswitch.conf`.
   - **Fix:** Inspect `tail -n 5 /etc/hosts` to ensure the format is `127.0.0.1 myapp.local`, and verify `grep hosts /etc/nsswitch.conf` lists `files` before `dns`.

### 7. What I Learned
- How to inspect Ubuntu's local DNS stub resolver (`/etc/resolv.conf`) and view real upstream VPC DNS servers using `resolvectl status`.
- How to run targeted DNS queries with `nslookup` and `dig` (including `+short`, specific record types like `A`/`MX`, and alternate resolvers like `@1.1.1.1`).
- How to read key `dig` output fields including `status` (`NOERROR` vs. `NXDOMAIN`), `ANSWER SECTION`, TTL, and `Query time`.
- How `/etc/hosts` overrides local system name resolution (`getent`, `ping`, and applications) while `dig` and `nslookup` bypass `/etc/hosts` to query DNS directly.
- How to safely back up, test, and restore `/etc/hosts` without disrupting local system services or SSH access.
