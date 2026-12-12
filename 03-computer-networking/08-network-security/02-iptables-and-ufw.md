# iptables and UFW

### 1. What is it?
**iptables** is a command-line Linux firewall utility that configures **Netfilter** (the packet-filtering framework built into the Linux kernel) using tables, chains, and rules to allow, block, or redirect network traffic. **UFW** (**Uncomplicated Firewall**) is a user-friendly frontend on Ubuntu that wraps `iptables` or **nftables** (the modern replacement for `iptables`) so administrators can manage firewall rules with simple commands instead of complex syntax.

### 2. Why is it needed?
* **Blocks unwanted traffic at the host level:** Even inside a cloud network, a misconfigured service listening on `0.0.0.0` (all interfaces) is exposed unless a host firewall restricts which ports can be reached.
* **Prevents brute-force and port-scanning attacks:** Dropping or rate-limiting unsolicited traffic reduces noise and attack surface on exposed servers (such as SSH on port `22`).
* **Simplifies complex kernel firewall rules:** Raw `iptables` rules are error-prone and depend heavily on exact rule order; UFW provides safe defaults and readable syntax.
* **Supports Defense in Depth:** Combining cloud firewalls (like AWS Security Groups) with an OS-level firewall (`UFW`/`iptables`) ensures that a single misconfiguration does not leave the server unprotected.

### 3. How does it work?
1. **Kernel Netfilter hooks inspect packets:** Whenever a network packet enters, leaves, or passes through a Linux machine, the kernel's Netfilter framework intercepts it at specific checkpoints called **hooks** (such as incoming `INPUT`, outgoing `OUTPUT`, or routed `FORWARD`).
2. **Rules are evaluated top-to-bottom in chains:** `iptables` (or `nftables`) organizes rules into **chains**. Each packet is matched against rules in order (by IP, port, protocol, or interface) until a rule matches and triggers a target action: `ACCEPT`, `DROP` (silently discard), or `REJECT` (discard and send an error back).
3. **UFW acts as a wrapper/translator:** When you run a `ufw` command on Ubuntu, UFW does not filter packets itself. Instead, it translates your high-level rule (e.g., `ufw allow 80/tcp`) into low-level `iptables` or `nftables` rules (via the `iptables-nft` backend on modern Ubuntu) and loads them into the kernel.
4. **UFW persists rules across reboots:** Unlike raw `iptables` commands—which disappear on reboot unless explicitly saved—UFW automatically stores rules in `/etc/ufw/` and reloads them at boot via systemd.
5. **Default policy catches unmatched traffic:** If a packet does not match any rule in a chain, the default policy applies—typically `deny` (block) for incoming traffic and `allow` (permit) for outgoing traffic.

### 4. Real-world example
Think of **Netfilter/iptables** as a high-security office building's detailed security rulebook written in dense legal code: *"Check badge at Gate A; if visitor lacks Escort Form 4B and arrives on Floor 3 after 18:00, deny entry."* Reading or editing it directly is tedious, and putting one clause in the wrong order can accidentally lock out the building manager.

**UFW** is the reception manager's simple checklist app: you click **"Allow Employees"** and **"Allow Delivery Door"**, and the app automatically writes and orders the exact legal clauses in the master rulebook for you.

### 5. Technical example
Suppose you launch an **Ubuntu EC2 instance** in AWS to host an **Nginx** web server (`80/tcp`, `443/tcp`) while connecting to it from your **Windows laptop via SSH** (`22/tcp`).

```text
Windows Laptop (SSH) ──► Port 22/tcp  ──┐
                                        ▼
Browser Users (HTTP) ──► Port 80/tcp  ──► [ UFW ] ──► translates to ──► [ iptables / nftables ] ──► [ Nginx / sshd ]
                                        ▲                                        │
Random Scanner       ──► Port 3306    ──┘                                   (DROP/DENY)
```

#### Step 1: Prevent SSH lockout BEFORE enabling UFW
> [!WARNING]
> UFW defaults to denying all incoming traffic. Always allow SSH **before** running `ufw enable`, or you will immediately cut off your active SSH session.

```bash
sudo ufw allow OpenSSH
# Or explicitly by port and protocol (rate-limited for brute-force protection):
sudo ufw limit 22/tcp
```
*(Requires `sudo` because modifying firewall rules alters kernel Netfilter state.)*

**Sample Output:**
```text
Rule added
Rule added (v6)
```
* **Explanation:** UFW creates rules for both IPv4 and IPv6 (`(v6)`). Using `limit` allows normal SSH logins while blocking an IP if it attempts 6 or more connections within 30 seconds.

#### Step 2: Allow Nginx, deny a specific port, and enable UFW
```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw deny 3306/tcp
sudo ufw enable
```
**Sample Output:**
```text
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
```
* **Explanation:** `ufw enable` activates the rules immediately and enables the `ufw` systemd service so rules survive reboots.

#### Step 3: Check status and delete a rule safely
```bash
sudo ufw status numbered
```
*(Requires `sudo` because reading active UFW/kernel firewall state requires root privileges.)*

**Sample Output:**
```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     LIMIT IN    Anywhere
[ 2] 80/tcp                     ALLOW IN    Anywhere
[ 3] 443/tcp                    ALLOW IN    Anywhere
[ 4] 3306/tcp                   DENY IN     Anywhere
[ 5] 22/tcp (v6)                LIMIT IN    Anywhere (v6)
[ 6] 80/tcp (v6)                ALLOW IN    Anywhere (v6)
[ 7] 443/tcp (v6)               ALLOW IN    Anywhere (v6)
[ 8] 3306/tcp (v6)              DENY IN     Anywhere (v6)
```
* **Explanation:**
  * `[ 1]`–`[ 8]`: Rule index numbers used for easy deletion.
  * `LIMIT IN` / `ALLOW IN` / `DENY IN`: Action applied to incoming packets.
  * `Anywhere`: Applies to all source IP addresses (`0.0.0.0/0` for IPv4, `::/0` for IPv6).

To remove rule `[ 4]` (`3306/tcp`):
```bash
sudo ufw delete 4
# Or delete by matching rule syntax:
sudo ufw delete deny 3306/tcp
```
**Sample Output:**
```text
Deleting:
 deny 3306/tcp
Proceed with operation (y|n)? y
Rule deleted
```
* **Explanation:** Deleting by rule number removes that exact entry (note that numbers shift after each deletion, so re-run `sudo ufw status numbered` before deleting another by index).

#### Step 4: See how UFW wraps iptables/nftables underneath
```bash
sudo iptables -L ufw-user-input -n -v
```
*(Requires `sudo` to inspect kernel Netfilter tables.)*

**Sample Output:**
```text
Chain ufw-user-input (1 references)
 pkts bytes target     prot opt in     out     source               destination
   12   720            tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            tcp dpt:22 ctstate NEW recent: SET name: DEFAULT side: source mask: 255.255.255.255
    0     0 ufw-user-limit-accept  tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            tcp dpt:22
   45  2700 ACCEPT     tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            tcp dpt:80
    8   480 ACCEPT     tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            tcp dpt:443
```
* **Explanation:** UFW creates custom chains (`ufw-user-input`, `ufw-before-input`, etc.) inside `iptables` (which on modern Ubuntu uses the `iptables-nft` kernel backend). Notice how `ufw allow 80/tcp` became an `ACCEPT` rule for `tcp dpt:80` (destination port 80), and `pkts`/`bytes` show live matched traffic counters.
* Note: Non-root users can check which ports are currently listening locally without `sudo` using `ss -tulpn`, which helps verify which services actually need firewall rules.

### 6. Important points
| Feature | `iptables` | `nftables` | `UFW` |
| :--- | :--- | :--- | :--- |
| **Role** | Legacy kernel packet filter CLI | Modern kernel packet filter CLI | High-level firewall frontend (Ubuntu/Debian) |
| **Syntax** | Verbose, chain-and-table based | Cleaner unified syntax (`nft`) | Simple human-readable (`allow`/`deny`) |
| **Persistence** | Not persistent by default | Stored in `/etc/nftables.conf` | Automatically persisted in `/etc/ufw/` |
| **Best used for** | Custom routing, NAT, Kubernetes/Docker internals | Modern low-level rulesets & high-performance filtering | Day-to-day Ubuntu server administration |

* **Rule order matters (first match wins):** In `iptables` and `UFW`, packets stop at the first matching rule. Adding a broad `allow` rule above a specific `deny` rule makes the `deny` rule unreachable.
* **SSH lockout safety rules:**
  1. Always run `sudo ufw allow OpenSSH` (or `sudo ufw allow 22/tcp`) **before** `sudo ufw enable`.
  2. Restrict SSH to your known static IP or VPN CIDR when possible (e.g., `sudo ufw allow from 203.0.113.10 to any port 22 proto tcp`).
  3. On cloud VMs (AWS EC2), keep a secondary recovery path ready (AWS Systems Manager Session Manager or EC2 Instance Connect) in case of a mistake.
* **Check the backend on Ubuntu:** Run `iptables --version`; if it shows `(nf_tables)`, your `iptables` and `UFW` commands are actually compiling into `nftables` rules inside the kernel.
* **`DROP` vs `REJECT`:** `ufw deny` silently drops packets (`DROP`), giving attackers no feedback (standard for public servers), while `ufw reject` sends back an ICMP/TCP error so internal clients fail fast instead of timing out.

### 7. DevOps relevance
* **Linux Server Hardening:** Standard baseline setup on Ubuntu/Debian servers (e.g., via Ansible or cloud-init) enables UFW with `default deny incoming`, `default allow outgoing`, and explicit allows only for `22/tcp` (or bastion IP) and application ports (`80/443`).
* **AWS & Cloud Security:** AWS Security Groups operate at the hypervisor/ENI level outside the OS, while UFW/iptables operates inside the Linux guest OS. Keeping UFW active adds defense-in-depth—even if someone opens `0.0.0.0/0` in a Security Group by mistake, the host firewall still blocks unapproved ports.
* **Docker Gotcha (Bypassing UFW):** Docker directly writes `iptables` `PREROUTING` and `DOCKER` chain rules in the `nat` and `filter` tables. Because Docker hooks into `FORWARD` **before** UFW's `INPUT` rules, publishing a container port with `-p 8080:80` exposes port `8080` publicly even if `ufw deny 8080` is set! To filter container traffic at the host firewall, DevOps engineers add rules to the `DOCKER-USER` chain or bind containers to localhost (`-p 127.0.0.1:8080:80`).
* **Kubernetes Networking:** `kube-proxy` heavily relies on `iptables` (or `nftables` / `IPVS`) NAT rules on every worker node to route ClusterIP Service traffic to Pod IPs. Never flush all `iptables` rules (`iptables -F`) on a Docker host or Kubernetes node, or you will break container and cluster networking.

### 8. Quick revision
* **UFW** is a simple wrapper around **iptables/nftables** that persists rules across reboots and sets safe defaults (`deny` incoming, `allow` outgoing).
* Always allow SSH (`sudo ufw allow OpenSSH` or `sudo ufw limit 22/tcp`) **before** running `sudo ufw enable` to prevent locking yourself out.
* Key UFW commands: `ufw allow <port>`, `ufw deny <port>`, `ufw status numbered`, and `ufw delete <number>`.
* Firewall rules are evaluated **top-to-bottom** (first match wins); modern Ubuntu maps `UFW` and `iptables` commands onto the `nftables` kernel backend.
* **Docker `-p` port mappings bypass UFW** because Docker inserts `iptables` forwarding rules before UFW's input chain; bind to `127.0.0.1` or use the `DOCKER-USER` chain.
