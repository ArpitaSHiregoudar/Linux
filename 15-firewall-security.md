# Securing the Gates: Linux Firewalls, Ports, and Host Hardening

Protect Linux servers and cloud workloads by controlling network traffic, managing open ports, blocking brute-force attacks, and confining running applications.

---

## What is it?

**Firewall and Network Security** in Linux is the practice of controlling which network connections can enter or leave a server, which programs are allowed to listen on network ports, and what those programs are allowed to do if compromised.

### A Simple Real-World Analogy

Think of a Linux server like a secure office building:

- **AWS Security Group (Cloud Perimeter):** The security gate at the outer fence of the property. Only visitors on the guest list get near the building.
- **Linux Firewall (`ufw` / `firewalld` / `iptables`):** The reception desk inside the lobby. It checks which door (port) a visitor wants to enter and turns away unauthorized traffic.
- **Listening Ports (`ss`):** The actual doors inside the building. If no service is sitting behind a door, the door is closed.
- **Fail2ban:** The security camera and bouncer. If someone tries the wrong key on the front door five times in a row, the bouncer blocks them from the building for an hour.
- **SELinux / AppArmor:** Keycards for employees inside the building. Even if a web server application gets tricked by an attacker, its keycard only lets it enter the web folder—not the payroll room (`/etc/shadow`).

### Important Technical Terms

| Term | Plain-English Meaning |
| :--- | :--- |
| **Port** | A numbered virtual doorway (`0` to `65535`) on a server used by a specific service (e.g., `22` for SSH, `80` for HTTP, `443` for HTTPS). |
| **Socket** | A combination of an IP address, protocol (`TCP` or `UDP`), and port number where a service listens or connects (e.g., `0.0.0.0:22`). |
| **Packet** | A small chunk of data traveling across a network containing source/destination IPs, ports, and payload. |
| **Netfilter** | The packet-filtering engine built directly into the Linux kernel. |
| **`iptables` / `nftables`** | Low-level tools that configure Netfilter rules in the Linux kernel (`nftables` is the modern replacement under the hood). |
| **`ufw`** | **Uncomplicated Firewall** — a beginner-friendly command-line frontend for managing firewall rules on Ubuntu/Debian. |
| **`firewalld`** | A dynamic, zone-based firewall daemon used by default on RHEL, Rocky Linux, AlmaLinux, and Fedora. |
| **AWS Security Group** | A virtual stateful firewall at the AWS cloud network level attached to an EC2 instance's network interface. |
| **MAC (Mandatory Access Control)** | Kernel-enforced security policies (**SELinux** or **AppArmor**) that restrict what files and ports a process can access. |
| **`fail2ban`** | A log-monitoring service that automatically creates temporary firewall bans for IPs showing malicious behavior (such as repeated failed logins). |

---

## Why is it needed?

The moment a Linux server gets a public IP address on the internet—whether on AWS, DigitalOcean, or an on-premises data center—automated bots start scanning its ports within seconds.

Without proper network and host security:

1. **Exposed internal services:** Databases like PostgreSQL (`5432`) or Redis (`6379`) accidentally bound to `0.0.0.0` become accessible to anyone on the internet.
2. **Brute-force attacks:** Attackers constantly test thousands of username/password combinations against SSH (`22`).
3. **Lateral movement:** If one server in a cloud VPC is compromised, an attacker can scan and attack neighboring servers unless strict firewall rules block unnecessary internal traffic.
4. **Blast radius from app bugs:** A vulnerability in Nginx or an API service could let an attacker read sensitive system files unless SELinux or AppArmor confines the process.

Linux administrators and DevOps engineers use layered security (**defense in depth**) so that no single misconfiguration exposes the entire system.

---

## How does it work?

When a network packet travels from the internet to an application running on a Linux server (such as an AWS EC2 instance), it passes through multiple checkpoints in sequence:

```mermaid
flowchart LR
    Client["Client / Internet"] --> SG["AWS Security Group (Cloud Perimeter)"]
    SG --> Kernel["Linux Kernel Netfilter (iptables / nftables)"]
    Kernel --> FW{"ufw / firewalld Rules"}
    FW -- "Blocked" --> Drop["DROP or REJECT"]
    FW -- "Allowed" --> Socket["Open Port & Service (e.g., sshd :22)"]
    Socket --> MAC["SELinux / AppArmor (App Confinement)"]
    Socket --> F2B["Fail2ban (Scans Auth Logs)"]
```

### Step-by-Step Flow

1. **Cloud Perimeter Check (AWS Security Group):** Before traffic even reaches the Linux kernel, AWS checks the Security Group attached to the EC2 instance. If inbound traffic on that port/source IP is not explicitly allowed, AWS drops it silently.
2. **Kernel Packet Filtering (Netfilter):** Once the packet reaches the Linux network interface, the kernel's Netfilter framework inspects the packet headers (source IP, destination IP, protocol, port, and connection state).
3. **Firewall Rules Evaluation (`ufw` / `firewalld` / `iptables`):** User-friendly tools like `ufw` or `firewalld` translate your high-level rules into Netfilter rules. If the packet matches an `ALLOW`/`ACCEPT` rule (or belongs to an already-established connection), it continues. Otherwise, it is dropped (`DROP` silently) or refused (`REJECT` with an error).
4. **Socket Delivery:** The kernel passes the packet to the process listening on that port (for example, `sshd` on port `22` or `nginx` on port `443`). If no process is listening on the port, the connection is refused even if the firewall allows it.
5. **Application Confinement (SELinux / AppArmor):** Even after the process receives the request, the Linux kernel checks MAC policies to verify the process is permitted to read/write the requested files or open outbound connections.
6. **Intrusion Detection (`fail2ban`):** In the background, `fail2ban` tails logs like `/var/log/auth.log` (Ubuntu/Debian) or `/var/log/secure` (RHEL/Rocky). If an IP triggers too many failed authentication attempts within a time window, `fail2ban` injects a temporary block rule into the firewall.

---

## Important Concepts

### 1. Port Management and Bind Addresses

A firewall rule alone does not open a port—a service must also be **listening** on that port. Just as importantly, *which IP address* a service binds to determines who can reach it:

| Bind Address | Meaning | Who Can Connect? |
| :--- | :--- | :--- |
| `127.0.0.1:5432` | Loopback interface only | Only processes on the **same machine** |
| `10.0.1.15:5432` | Private VPC interface only | Only machines in the private network (if firewall allows) |
| `0.0.0.0:5432` | All IPv4 interfaces (`*` or `::` for IPv6) | Anyone who can reach any IP on the host (if firewall allows) |

> **Beginner Rule:** Always check both what is **listening** (`ss`) and what the **firewall allows** (`ufw` / `firewalld` / Security Group).

### 2. Stateful vs. Stateless Firewalls

- **Stateful Firewall (`ufw`, `firewalld`, `iptables` conntrack, AWS Security Groups):** Remembers active connections. If you allow inbound HTTPS (`443`), the return traffic back to the client is automatically allowed without needing a separate outbound rule.
- **Stateless Firewall (AWS Network ACLs):** Evaluates inbound and outbound traffic independently. You must explicitly allow both the inbound request port and outbound ephemeral response ports (`1024–65535`).

### 3. `DROP` vs. `REJECT`

- **`DROP`:** Silently discards the packet and sends nothing back. The sender waits until timeout. Best for untrusted public internet traffic because it hides information from port scanners.
- **`REJECT`:** Actively sends an ICMP/TCP error back (`Connection refused`). Useful on internal networks so legitimate apps fail fast instead of hanging.

### 4. `iptables` Basics (Tables, Chains, Targets)

Even when you use `ufw` or `firewalld`, understanding `iptables` concepts helps you read kernel rules:

- **Tables:** Group rules by purpose (`filter` for allow/block, `nat` for port forwarding/masquerading, `mangle` for packet modification). The `filter` table is the default.
- **Chains (in `filter`):**
  - `INPUT`: Packets destined **for this server**.
  - `OUTPUT`: Packets originating **from this server**.
  - `FORWARD`: Packets **routed through** this server (containers, VPNs, routers).
- **Targets (Actions):** `ACCEPT` (allow), `DROP` (silent discard), `REJECT` (refuse with reply).

> **Note:** Modern distributions (Ubuntu 20.04+, Debian 10+, RHEL 8/9, Rocky 8/9) use `nftables` inside the kernel, and the `iptables` command acts as a compatibility layer (`iptables-nft`).

### 5. `ufw` vs. `firewalld` vs. AWS Security Groups

| Feature | `ufw` | `firewalld` | AWS Security Group |
| :--- | :--- | :--- | :--- |
| **Where it runs** | Inside Ubuntu/Debian OS | Inside RHEL/Rocky OS | AWS Cloud hypervisor / ENI |
| **Default behavior** | Deny incoming, allow outgoing | Zone-based (`public` allows SSH/DHCP by default) | Deny all inbound, allow all outbound |
| **Rule style** | Simple port/IP rules | Zones + named services (`http`, `ssh`) | Inbound/outbound rules, supports referencing other SGs |
| **Applies changes** | Immediately (persists automatically) | Runtime vs `--permanent` (needs `--reload`) | Immediately across attached EC2 instances |

### 6. SELinux vs. AppArmor (Mandatory Access Control)

Standard Linux permissions (`chmod`/`chown`) are **Discretionary Access Control (DAC)**—if a user or service owns a file, or runs as `root`, it can access it. **MAC** adds a stricter policy layer enforced by the kernel:

- **SELinux (RHEL, Rocky Linux, AlmaLinux):** Labels every file, port, and process with a security context (e.g., `httpd_t` can only read `httpd_sys_content_t` and bind to `http_port_t`). Modes: `Enforcing` (blocks & logs), `Permissive` (logs only), `Disabled` (off).
- **AppArmor (Ubuntu, Debian):** Uses file-path-based profiles stored in `/etc/apparmor.d/` to restrict specific applications (like `mysqld`, `nginx`, or `snap` apps). Modes: `enforce` and `complain`.

---

## Practical Linux Commands

> **Permissions:** Checking open ports with `ss` works as a normal user (add `sudo` to see process names/PIDs owned by other users). Viewing or modifying firewall rules, `fail2ban`, and SELinux/AppArmor states requires **`sudo` / `root`**.

### 1. Port Management (`ss`) — All Distros

`ss` (Socket Statistics) replaces the older `netstat` tool and shows active sockets and listening ports.

- `-t`: TCP sockets
- `-u`: UDP sockets
- `-l`: Listening sockets only
- `-n`: Show numeric ports/IPs instead of resolving names
- `-p`: Show the process name and PID (needs `sudo` for all processes)

```bash
sudo ss -tulnp
```

**Expected Output:**

```text
Netid  State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
udp    UNCONN  0       0       127.0.0.53%lo:53     0.0.0.0:*          users:(("systemd-resolve",pid=612,fd=13))
tcp    LISTEN  0       128     0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=845,fd=3))
tcp    LISTEN  0       511     0.0.0.0:80           0.0.0.0:*          users:(("nginx",pid=1102,fd=6))
tcp    LISTEN  0       128     127.0.0.1:5432       0.0.0.0:*          users:(("postgres",pid=1290,fd=5))
```

**What this means:**
- `sshd` (`:22`) and `nginx` (`:80`) are listening on `0.0.0.0` (all network interfaces).
- `postgres` (`:5432`) is bound to `127.0.0.1`, meaning it is only reachable locally on this host—safe from external network access.

---

### 2. Managing `ufw` — Ubuntu / Debian

Always allow SSH **before** enabling `ufw`, or you will lock yourself out of a remote server.

```bash
# Check status and numbered rules (sudo required)
sudo ufw status verbose

# Allow SSH (or rate-limit SSH brute-force attempts)
sudo ufw limit 22/tcp comment 'Rate-limit SSH'

# Allow HTTPS from anywhere, and PostgreSQL only from a private app subnet
sudo ufw allow 443/tcp comment 'HTTPS web traffic'
sudo ufw allow from 10.0.1.0/24 to any port 5432 proto tcp comment 'App subnet to Postgres'

# Enable the firewall
sudo ufw enable

# View numbered rules and delete rule #2 if needed
sudo ufw status numbered
sudo ufw delete 2
```

**Expected Output (`sudo ufw status numbered`):**

```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     LIMIT IN    Anywhere                   # Rate-limit SSH
[ 2] 443/tcp                    ALLOW IN    Anywhere                   # HTTPS web traffic
[ 3] 5432/tcp                   ALLOW IN    10.0.1.0/24                # App subnet to Postgres
```

**What this means:**
- `LIMIT IN` automatically blocks IPs that attempt 6 or more SSH connections within 30 seconds.
- Port `5432` is restricted solely to the `10.0.1.0/24` subnet.

---

### 3. Managing `firewalld` — RHEL / Rocky Linux / AlmaLinux

In `firewalld`, changes without `--permanent` take effect immediately in memory but disappear on reboot. Best practice is adding `--permanent` and then running `--reload`.

```bash
# Check service state and active rules in the default zone (sudo required)
sudo firewall-cmd --state
sudo firewall-cmd --list-all

# Allow HTTPS permanently using a named service, and allow a custom app port
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-port=8080/tcp

# Restrict SSH to a specific office/VPN IP using a rich rule
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="203.0.113.10/32" service name="ssh" accept'

# Reload to apply permanent rules without dropping existing connections
sudo firewall-cmd --reload
```

**Expected Output (`sudo firewall-cmd --list-all`):**

```text
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: eth0
  sources:
  services: cockpit dhcpv6-client https ssh
  ports: 8080/tcp
  protocols:
  forward: yes
  masquerade: no
  rich rules:
        rule family="ipv4" source address="203.0.113.10/32" service name="ssh" accept
```

**What this means:**
- The `eth0` interface is assigned to the `public` zone.
- `https`, `ssh`, and TCP port `8080` are allowed permanently across reboots.

---

### 4. Inspecting `iptables` Basics — All Distros

Even when using `ufw` or `firewalld`, DevOps engineers inspect `iptables` when debugging Docker networking, Kubernetes (`kube-proxy`), or low-level packet drops.

- `-L`: List rules
- `-n`: Numeric IPs/ports (fast, skips DNS lookups)
- `-v`: Verbose (shows packet/byte counters and interfaces)
- `--line-numbers`: Prints rule numbers so you can insert or delete accurately

```bash
# View INPUT chain rules with packet counters (sudo required)
sudo iptables -L INPUT -nv --line-numbers
```

**Expected Output:**

```text
Chain INPUT (policy DROP 14 packets, 840 bytes)
num   pkts bytes target     prot opt in     out     source               destination
1     1420  118K ACCEPT     all  --  lo     *       0.0.0.0/0            0.0.0.0/0
2     8932 1420K ACCEPT     all  --  *      *       0.0.0.0/0            0.0.0.0/0            ctstate RELATED,ESTABLISHED
3       12   720 ACCEPT     tcp  --  eth0   *       0.0.0.0/0            0.0.0.0/0            tcp dpt:22
```

**What this means:**
- Default policy is `DROP` (anything not matched is dropped).
- Rule `1` allows loopback (`lo`) traffic (critical for local services).
- Rule `2` allows return traffic for already-established connections (`RELATED,ESTABLISHED`).
- Rule `3` allows incoming TCP traffic on port `22` via `eth0`, and `12` packets have matched it.

*(To inspect `nftables` directly on modern distros, run `sudo nft list ruleset`.)*

---

### 5. `fail2ban` — Intrusion Prevention (All Distros)

`fail2ban` is installed via `apt install fail2ban` (Ubuntu/Debian) or `dnf install epel-release && dnf install fail2ban` (RHEL/Rocky). Never edit `/etc/fail2ban/jail.conf` directly—put overrides in `/etc/fail2ban/jail.local`.

```bash
# Check overall fail2ban status and active jails (sudo required)
sudo fail2ban-client status

# Inspect the SSH jail specifically
sudo fail2ban-client status sshd

# Unban an IP address (for example, if a teammate got locked out)
sudo fail2ban-client set sshd unbanip 198.51.100.25
```

**Expected Output (`sudo fail2ban-client status sshd`):**

```text
Status for the jail: sshd
|- Filter
|  |- Currently failed: 2
|  |- Total failed:     48
|  `- File list:        /var/log/auth.log
`- Actions
   |- Currently banned: 1
   |- Total banned:     7
   `- Banned IP list:   198.51.100.25
```

**What this means:**
- `fail2ban` is monitoring `/var/log/auth.log` (on RHEL/Rocky this path is `/var/log/secure` or `systemd` journal).
- One IP (`198.51.100.25`) is currently blocked at the firewall level due to repeated failed SSH attempts.

---

### 6. Checking SELinux & AppArmor Status

#### RHEL / Rocky Linux (SELinux)

```bash
# Check current SELinux mode (normal user works)
getenforce

# View detailed status and policy name (normal user works)
sestatus

# Check if SELinux denied a custom port or file access recently (sudo required)
sudo ausearch -m avc -ts recent
```

**Expected Output (`sestatus`):**

```text
SELinux status:                 enabled
SELinuxfs mount:                /sys/fs/selinux
SELinux root directory:         /etc/selinux
Loaded policy name:             targeted
Current mode:                   enforcing
Mode from config file:          enforcing
```

#### Ubuntu / Debian (AppArmor)

```bash
# Check loaded AppArmor profiles and enforcement modes (sudo required)
sudo aa-status
```

**Expected Output (`sudo aa-status`):**

```text
apparmor module is loaded.
38 profiles are loaded.
36 profiles are in enforce mode.
   /usr/sbin/mysqld
   /usr/sbin/tcpdump
2 profiles are in complain mode.
   /usr/bin/lxc-start
```

---

## Real-World DevOps Use Cases

### Scenario 1: Two-Tier Web & Database Architecture on AWS EC2

Suppose you deploy a web application in an AWS VPC across two subnets:
- **Public Subnet:** EC2 running Nginx (`web-server`)
- **Private Subnet:** EC2 running PostgreSQL (`db-server`)

**How DevOps secures this end-to-end:**
1. **AWS Security Groups (Cloud Layer):**
   - `web-sg`: Allows inbound `443` (HTTPS) from `0.0.0.0/0`, and SSH (`22`) **only** from the corporate VPN IP (or better yet, uses **AWS Systems Manager Session Manager** with port `22` closed completely).
   - `db-sg`: Allows inbound `5432` **only from `web-sg`** (Security Group ID reference, not `0.0.0.0/0`). No public IP is assigned to `db-server`.
2. **Host Firewall (`ufw` / `firewalld`):**
   - Even inside the VPC, `db-server` only allows port `5432` from the private subnet CIDR (`10.0.1.0/24`) and binds PostgreSQL to its private IP instead of leaving everything open.
3. **Why both AWS Security Groups and host firewalls?**
   - If someone mistakenly edits `db-sg` in the AWS Console to open `0.0.0.0/0` during debugging, the host firewall on the Linux machine still blocks unauthorized traffic.

### Scenario 2: Hardening a Bastion / Standalone VPS Against SSH Brute-Force

A company runs a public-facing Linux server on a cloud provider where developers occasionally need SSH access from dynamic home IPs:

1. **Port & SSH Config:** Disable password authentication (`PasswordAuthentication no`) and root login (`PermitRootLogin no`) in `/etc/ssh/sshd_config`, allowing SSH keys only.
2. **Host Firewall:** Use `ufw limit 22/tcp` (Ubuntu) or `firewalld` rich rules/rate-limiting so rapid connection floods are dropped.
3. **Fail2ban Jail (`/etc/fail2ban/jail.local`):** Configure `maxretry = 5`, `findtime = 10m`, and `bantime = 1h` on the `sshd` jail so persistent scanners are banned automatically across all ports or SSH.
4. **SELinux / AppArmor:** Keep SELinux `Enforcing` (RHEL/Rocky) or AppArmor active (Ubuntu) so even if a public web service on the same host is exploited, it cannot modify `/etc/ssh` or read system credentials.

---

## Troubleshooting

### Problem 1: "Connection Timed Out" vs. "Connection Refused"

| Error | Likely Cause | How to Investigate | How to Fix |
| :--- | :--- | :--- | :--- |
| **`Connection timed out`** | Packet is being **dropped silently** by an AWS Security Group, Network ACL, or host firewall (`DROP`). | 1. Check AWS Security Group inbound rules.<br>2. Check `sudo ufw status` or `sudo firewall-cmd --list-all`.<br>3. Verify traffic arrives with `sudo tcpdump -ni eth0 port 8080`. | Add the missing allow rule in the AWS Security Group and/or host firewall. |
| **`Connection refused`** | Packet reached the server, but **no process is listening** on that IP/port (or firewall uses `REJECT`). | Run `sudo ss -tulnp \| grep 8080`. Check if the service is running (`systemctl status <service>`) or bound only to `127.0.0.1`. | Start the service, or update its config to listen on the proper interface (`0.0.0.0` or private IP). |

### Problem 2: Firewall Rule Added on RHEL/Rocky Disappeared After Reboot

- **Why it happens:** You ran `sudo firewall-cmd --add-port=8080/tcp` without `--permanent`. Runtime rules are stored in memory only.
- **How to fix safely:**
  ```bash
  sudo firewall-cmd --permanent --add-port=8080/tcp
  sudo firewall-cmd --reload
  sudo firewall-cmd --list-all
  ```

### Problem 3: Service Fails to Start or Bind on Custom Port on RHEL/Rocky (SELinux Block)

- **Why it happens:** You changed Nginx or Apache from port `80` to `8081`, and even though `firewalld` allows `8081`, the service fails with `Permission denied` on bind. SELinux only permits web servers (`http_port_t`) to bind to standard HTTP ports by default.
- **How to investigate:**
  ```bash
  sudo ausearch -m avc -ts recent
  sudo semanage port -l | grep http_port_t
  ```
- **How to fix safely (never disable SELinux):**
  ```bash
  sudo semanage port -a -t http_port_t -p tcp 8081
  sudo systemctl restart nginx
  ```

### Problem 4: Locked Yourself Out After Enabling Firewall

- **Why it happens:** Enabling `ufw` without adding an SSH allow rule first, or accidentally blocking your own IP with `fail2ban`.
- **How to fix safely:**
  - On AWS EC2: Use **AWS Systems Manager (SSM) Session Manager** (works over outbound HTTPS without needing inbound SSH) or the **EC2 Serial Console** to run `sudo ufw allow 22/tcp` or `sudo fail2ban-client set sshd unbanip <your-ip>`.
  - On local/cloud VMs: Use the cloud provider's web rescue/serial console.

### Problem 5: Docker Bypassed Your `ufw` Rules!

- **Why it happens:** Docker directly manipulates `iptables` `DOCKER` and `FORWARD` chains, which are evaluated before `ufw`'s `INPUT` rules. Publishing `-p 5432:5432` exposes the container on `0.0.0.0:5432` even if `ufw` denies `5432`.
- **How to fix safely:** Bind container ports to localhost (`-p 127.0.0.1:5432:5432`) when only local access is needed, and restrict external access via AWS Security Groups or Docker's `DOCKER-USER` iptables chain.

---

## Best Practices

1. **Follow Least Privilege:** Deny all inbound traffic by default and open only the exact ports and source IP ranges required.
2. **Never Expose Databases or Admin UIs to `0.0.0.0/0`:** Restrict ports like `22` (SSH), `3306` (MySQL), `5432` (PostgreSQL), and `6379` (Redis) to private VPC subnets, VPN IPs, or another AWS Security Group.
3. **Prefer SSH Keys + Bastion/SSM Over Open Port 22:** In AWS production environments, replace public SSH access with **AWS SSM Session Manager** or a hardened bastion host.
4. **Never Disable SELinux or AppArmor to "Fix" an Error:** Set SELinux temporarily to `Permissive` (`sudo setenforce 0`) only to diagnose logs, fix the label or boolean (`semanage` / `setsebool`), and immediately restore `Enforcing` (`sudo setenforce 1`).
5. **Test Firewall Changes Safely:** Keep an active SSH session open while testing new rules in a second terminal—existing established sessions stay alive while you verify you can still open new connections.
6. **Use Automation / IaC:** Manage Security Groups with Terraform/CloudFormation and host firewalls (`ufw`/`firewalld`) with Ansible so rules are peer-reviewed and reproducible.

### Common Mistakes Beginners Must Avoid

- Running `sudo ufw enable` on a remote cloud server before running `sudo ufw allow 22/tcp`.
- Leaving `0.0.0.0/0` open on all ports (`All Traffic`) in an AWS Security Group "temporarily" and forgetting about it.
- Disabling the OS firewall completely in production without a compensating control.
- Assuming `ufw` protects published Docker container ports without checking `ss -tulnp` and `iptables`.

---

## Interview Preparation

### Q1. What is the difference between `DROP` and `REJECT` in a firewall?
**Answer:** `DROP` silently discards incoming packets without sending any response, causing the client to wait until its connection times out. `REJECT` discards the packet and immediately returns an error response (such as TCP RST or ICMP port unreachable). `DROP` is preferred on public interfaces to avoid giving feedback to scanners, while `REJECT` is useful internally so applications fail fast.

### Q2. How do AWS Security Groups differ from Linux host firewalls (`ufw`/`firewalld`)?
**Answer:** AWS Security Groups operate at the cloud network/hypervisor layer before packets ever reach the EC2 OS, are stateful, support allow-only rules, and can reference other Security Group IDs dynamically. Host firewalls (`ufw`/`firewalld`) run inside the Linux kernel via Netfilter, support both allow and explicit deny/rate-limit rules, and protect the host even if a cloud Security Group is misconfigured or traffic originates from inside the same subnet.

### Q3. Why would a service be unreachable even though `ss -tulnp` shows it is running?
**Answer:** Two common reasons:
1. The service is bound to `127.0.0.1` (loopback) instead of `0.0.0.0` or the server's private/public IP, so external traffic cannot reach it.
2. A firewall (AWS Security Group, NACL, `ufw`, `firewalld`, or `iptables`) is blocking inbound traffic on that port.

### Q4. (Scenario) You deployed a web app on port `8080` on a Rocky Linux EC2 instance. `ss -tulnp` shows it listening on `0.0.0.0:8080`, and AWS Security Group allows `8080`, but users still get a timeout. What do you check next?
**Answer:** A timeout indicates packets are being dropped rather than refused. Since AWS Security Group allows `8080` and the app is listening on `0.0.0.0:8080`, I would check:
1. The host firewall (`sudo firewall-cmd --list-all`)—`firewalld` on Rocky Linux blocks non-standard ports like `8080` by default unless explicitly added (`--add-port=8080/tcp --permanent` + `--reload`).
2. Whether an AWS Network ACL on the subnet is blocking inbound `8080` or outbound ephemeral return ports (`1024–65535`).
3. Verify packet arrival on the instance using `sudo tcpdump -ni any port 8080`.

### Q5. (Scenario) You changed Nginx on RHEL to listen on port `9000` and opened `9000/tcp` in `firewalld`, yet Nginx fails to start with `bind() to 0.0.0.0:9000 failed (13: Permission denied)`. Why, and how do you fix it properly?
**Answer:** This is caused by **SELinux** running in `Enforcing` mode, which only allows `httpd_t` processes to bind to ports labeled `http_port_t`. Disabling SELinux is insecure. The proper fix is to inspect AVC denials (`sudo ausearch -m avc -ts recent`) and add port `9000` to the `http_port_t` SELinux port type with `sudo semanage port -a -t http_port_t -p tcp 9000`, then restart Nginx.

---

## Quick Revision

### Key Takeaways

- Security works in layers: **AWS Security Group → Linux Firewall (`ufw`/`firewalld`/`iptables`) → Listening Socket (`ss`) → MAC (`SELinux`/`AppArmor`) + `fail2ban`**.
- **Always allow SSH before enabling a firewall** on remote servers.
- Always check **bind address** (`127.0.0.1` vs `0.0.0.0`) alongside firewall rules.
- Never turn off SELinux, AppArmor, or firewalls permanently as a troubleshooting fix.

### Commands Cheat Sheet

| Task | Ubuntu / Debian | RHEL / Rocky Linux | Permissions |
| :--- | :--- | :--- | :--- |
| Check open/listening ports | `sudo ss -tulnp` | `sudo ss -tulnp` | `sudo` (for all PIDs) |
| Check firewall status | `sudo ufw status verbose` | `sudo firewall-cmd --list-all` | `sudo` |
| Allow HTTPS traffic | `sudo ufw allow 443/tcp` | `sudo firewall-cmd --permanent --add-service=https && sudo firewall-cmd --reload` | `sudo` |
| Allow IP/subnet to port | `sudo ufw allow from 10.0.1.0/24 to any port 5432` | `sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.0.1.0/24" port port="5432" protocol="tcp" accept' && sudo firewall-cmd --reload` | `sudo` |
| Inspect kernel packet rules | `sudo iptables -L INPUT -nv --line-numbers` | `sudo iptables -L INPUT -nv --line-numbers` | `sudo` |
| Check `fail2ban` SSH jail | `sudo fail2ban-client status sshd` | `sudo fail2ban-client status sshd` | `sudo` |
| Unban an IP in `fail2ban` | `sudo fail2ban-client set sshd unbanip <IP>` | `sudo fail2ban-client set sshd unbanip <IP>` | `sudo` |
| Check MAC security status | `sudo aa-status` | `getenforce` / `sestatus` | `sudo` (AppArmor) / Normal user (SELinux status) |

### What to Remember for Actual DevOps Work

- **Timeouts = silent drop** (Security Group, `ufw`/`firewalld`, NACL); **Refused = no listener or `REJECT`**.
- **Docker bypasses `ufw`:** bind container ports to `127.0.0.1` or enforce Security Groups / `DOCKER-USER` rules.
- **Persistent changes:** `ufw` saves automatically; `firewalld` requires `--permanent` + `--reload`.
