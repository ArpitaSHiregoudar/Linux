# Firewall and Network Security
> Control inbound and outbound network traffic on Linux servers using `firewalld`, `ufw`, `iptables`, and AWS Security Groups.

---

## 1. Introduction
- A **firewall** inspects network packets and decides whether to **allow** or **drop/reject** them based on rules (IP address, port, and protocol).
- Every network service listens on a numbered **port** (`22` for SSH, `80` for HTTP, `443` for HTTPS).
- In AWS, security uses two layers: **AWS Security Groups** (cloud network layer) and **OS firewalls** (`firewalld` on Amazon Linux 2023, `ufw` on Ubuntu).
- Both `firewalld` and `ufw` are friendly management layers on top of the Linux kernel's **Netfilter** packet-filtering engine (via `nftables`/`iptables`).

> **Real-World Analogy:** Think of an **AWS Security Group** as the security gate at an office campus entrance, and the **Linux OS firewall** (`firewalld`/`ufw`) as the reception desk inside the building checking which room (port) each visitor may enter.

---

## 2. Why Is It Needed?
- **Shrinks the attack surface:** Public EC2 instances are scanned by automated bots within seconds; firewalls close all unused ports by default.
- **Defense in depth:** Even if an AWS Security Group is accidentally opened (`0.0.0.0/0`), the host OS firewall acts as a second safety barrier.
- **Least-privilege network access:** Restricts admin ports (SSH `22`, databases `3306`/`5432`) strictly to trusted IPs, VPNs, or internal VPC subnets.
- **Compliance and auditability:** Production environments require explicit, documented ingress/egress rules and connection logging.

---

## 3. How It Works
1. A client sends a packet toward your EC2 public IP and destination port (e.g., TCP `443`).
2. **AWS Security Group** evaluates the packet at the VPC hypervisor level before it ever reaches the EC2 instance (stateful: return traffic is automatically allowed).
3. If permitted, the packet enters the Linux kernel's **Netfilter** hooks (`INPUT`, `FORWARD`, `OUTPUT`).
4. **Netfilter** checks active rules configured by `firewalld` (AL2023), `ufw` (Ubuntu), or `iptables` from top to bottom and applies `ACCEPT`, `DROP` (silent), or `REJECT` (sends error).
5. If accepted, the packet is delivered to the listening application socket (e.g., Nginx on port `443`).

```text
Internet Client
      │
      ▼
[ AWS Security Group ] ──(Denied)──▶ Packet dropped in AWS VPC
      │ (Allowed)
      ▼
[ Linux Kernel Netfilter ] ◀── managed by firewalld / ufw / iptables
      │
      ├── INPUT   ──▶ Local Service (e.g., sshd :22, nginx :80)
      ├── FORWARD ──▶ Routed / Container Traffic (e.g., Docker)
      └── OUTPUT  ──▶ Outbound Connections from EC2
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `ss -tulnp` | List all listening TCP/UDP ports and processes | Yes (for PIDs) |
| `firewall-cmd --state` | Check if `firewalld` is running (AL2023) | Yes |
| `firewall-cmd --list-all` | View active `firewalld` zone, services, and ports | Yes |
| `firewall-cmd --permanent --add-port=80/tcp` | Permanently allow TCP port `80` in `firewalld` | Yes |
| `ufw status verbose` | Check `ufw` status and active rules (Ubuntu) | Yes |
| `ufw allow 22/tcp` | Allow inbound SSH traffic in `ufw` (Ubuntu) | Yes |
| `iptables -L -n -v --line-numbers` | List low-level kernel packet filter rules | Yes |

### Check Listening Ports (Both AL2023 & Ubuntu)
```bash
# Show all listening TCP (-t) and UDP (-u) sockets with numeric ports (-n) and process names (-p)
sudo ss -tulnp
```
Expected output:
```text
Netid  State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port  Process
tcp    LISTEN  0       128      0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=1142,fd=3))
tcp    LISTEN  0       128      [::]:22              [::]:*             users:(("sshd",pid=1142,fd=3))
```

### Manage `firewalld` (Amazon Linux 2023)
> **Note:** On minimal Amazon Linux 2023 AMIs, `firewalld` may not be installed or enabled by default—install it with `sudo dnf install -y firewalld` first.

```bash
# Start and enable firewalld, then check active rules
sudo systemctl enable --now firewalld
sudo firewall-cmd --list-all
```
Expected output:
```text
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: eth0
  sources:
  services: dhcpv6-client ssh
  ports:
  ...
```

```bash
# Allow HTTP permanently and reload to apply changes
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```
Expected output:
```text
success
success
success
```

### Manage `ufw` (Ubuntu)
> ⚠️ **Warning:** Always allow SSH (`sudo ufw allow OpenSSH`) **before** running `sudo ufw enable`, or you will lock yourself out of the EC2 instance.

```bash
# Allow SSH, enable ufw, and inspect rules
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status numbered
```
Expected output:
```text
Rule added
Rule added (v6)
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup

Status: active

     To                         Action      From
     --                         ------      ----
[ 1] OpenSSH                    ALLOW IN    Anywhere
[ 2] OpenSSH (v6)               ALLOW IN    Anywhere (v6)
```

### Inspect `iptables` Basics (Both AL2023 & Ubuntu)
```bash
# View current INPUT/FORWARD/OUTPUT chains with packet counters and numeric IPs
sudo iptables -L -n -v --line-numbers
```
Expected output:
```text
Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
num   pkts bytes target     prot opt in     out     source               destination
1      142 10480 ACCEPT     all  --  *      *       0.0.0.0/0            0.0.0.0/0            state RELATED,ESTABLISHED
```

**Key Flags & Distro Differences:**
- `--permanent` (`firewalld`): Writes rule to disk; requires `firewall-cmd --reload` to take effect immediately. Without `--permanent`, rules vanish on reload/reboot.
- `allow` / `deny` / `delete <num>` (`ufw`): Changes take effect immediately and persist across reboots automatically.
- `-n` (`ss`, `iptables`): Shows numeric IP addresses and port numbers instead of slow DNS/service lookups.
- **AL2023 vs Ubuntu:** AL2023 uses `firewalld` (zone-based); Ubuntu uses `ufw` (rule-list based). Both use `nftables` underneath in modern kernels (`iptables` acts as an `iptables-nft` wrapper).

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Audit Open Ports & Start a Test Web Server
1. Check which ports are currently listening on your EC2 instance:
   ```bash
   sudo ss -tulnp
   ```
   Expected output: Only `sshd` on port `22` (plus local DNS/chrony sockets if present) should appear.
2. Start a temporary Python HTTP server on port `8080` in the background:
   ```bash
   python3 -m http.server 8080 &
   ```
   Expected output:
   ```text
   Serving HTTP on 0.0.0.0 port 8080 (http://0.0.0.0:8080/) ...
   ```
3. **What this teaches:** Only services actively listening on a socket (`0.0.0.0:8080`) can accept external traffic—even if a firewall port is open.

### Exercise 2: Configure the Host OS Firewall (AL2023 or Ubuntu)
- **On Amazon Linux 2023 (`firewalld`):**
  ```bash
  sudo dnf install -y firewalld
  sudo systemctl enable --now firewalld
  sudo firewall-cmd --list-services   # Confirm 'ssh' is already listed!
  sudo firewall-cmd --permanent --add-port=8080/tcp
  sudo firewall-cmd --reload
  sudo firewall-cmd --list-ports
  ```
  Expected output:
  ```text
  ssh dhcpv6-client
  success
  success
  8080/tcp
  ```

- **On Ubuntu (`ufw`):**
  ```bash
  sudo ufw allow OpenSSH
  sudo ufw allow 8080/tcp
  sudo ufw enable
  sudo ufw status verbose
  ```
  Expected output:
  ```text
  Status: active
  Logging: on (low)
  Default: deny (incoming), allow (outgoing), disabled (routed)
  ...
  8080/tcp                   ALLOW IN    Anywhere
  ```
- **What this teaches:** Default-deny incoming policies block all traffic except explicitly permitted ports like `22` and `8080`.

### Exercise 3: Test the AWS Security Group + OS Firewall Relationship
1. Test locally from the EC2 shell:
   ```bash
   curl -I http://localhost:8080
   ```
   Expected output:
   ```text
   HTTP/1.0 200 OK
   Server: SimpleHTTP/0.6 Python/3.x
   ```
2. Test from your **Windows PowerShell** (before updating the AWS Security Group):
   ```powershell
   curl.exe -I --connect-timeout 5 http://your-ec2-public-ip:8080
   ```
   Expected output: `Connection timed out` — because **AWS Security Group** drops port `8080` before packets reach Linux.
3. In **AWS Console → EC2 → Security Groups → Inbound rules**, add: Type `Custom TCP`, Port `8080`, Source `My IP`. Re-run the PowerShell `curl.exe` command—it now returns `HTTP/1.0 200 OK`.
4. **What this teaches:** External traffic must be allowed by **both** the AWS Security Group **and** the Linux OS firewall.

### Exercise 4: Block & Test with `iptables` (Temporary Rule)
1. Inspect the active `INPUT` chain and add a rule blocking a test IP (e.g., `198.51.100.10`, a documentation-only test IP):
   ```bash
   sudo iptables -I INPUT 1 -s 198.51.100.10 -j DROP
   sudo iptables -L INPUT -n --line-numbers | head -n 5
   ```
   Expected output:
   ```text
   Chain INPUT (policy ACCEPT)
   num  target     prot opt source               destination
   1    DROP       all  --  198.51.100.10        0.0.0.0/0
   ```
2. **What this teaches:** `iptables` evaluates rules top-down (`-I INPUT 1` inserts at the top); `DROP` discards packets silently.

### Cleanup (Avoid Unnecessary Exposure & AWS Charges)
1. Remove the temporary `iptables` rule and close port `8080`:
   ```bash
   sudo iptables -D INPUT -s 198.51.100.10 -j DROP
   # AL2023:
   sudo firewall-cmd --permanent --remove-port=8080/tcp && sudo firewall-cmd --reload
   # Ubuntu:
   sudo ufw delete allow 8080/tcp
   ```
2. Stop the Python test server:
   ```bash
   pkill -f "http.server 8080"
   ```
3. In the **AWS Console**, remove the inbound `8080` rule from your Security Group, and **stop or terminate** the EC2 instance if you no longer need it.

---

## 6. Real-World DevOps Usage
- **Web Tier Hardening (Nginx / HAProxy):** Expose only ports `80` and `443` publicly via AWS Security Groups + `ufw`/`firewalld`, while keeping backend app ports (`3000`, `8000`, `8080`) bound to `127.0.0.1` or private VPC subnets.
- **Configuration Management (Ansible):** DevOps teams enforce standardized firewall rules across hundreds of servers using `ansible.posix.firewalld` or `community.general.ufw` modules instead of manual SSH edits.
- **CI/CD & Admin Access (Jenkins / Bastion Hosts):** Restrict SSH (`22`) and Jenkins UI (`8080`) strictly to corporate VPN CIDR blocks or AWS Systems Manager Session Manager (zero public SSH ports open).
- **Container Hosts (Docker):** Docker writes directly to `iptables` `DOCKER-USER` and `NAT` chains, which can bypass `ufw` input rules—production teams manage container exposure carefully via explicit port binding (`-p 127.0.0.1:8080:8080`).

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| Connection times out even though `ufw`/`firewalld` allows the port | AWS Security Group inbound rule is missing or restricted to the wrong IP | Add the required port/protocol and source IP/CIDR in the EC2 Security Group inbound rules |
| Locked out of SSH after running `ufw enable` or `iptables -P INPUT DROP` | Enabled default-deny firewall before adding an allow rule for TCP port `22` | Use **EC2 Instance Connect** / **AWS SSM Session Manager**, or detach the root volume to fix rules offline (always add SSH allow rule first!) |
| `firewalld` rule works now, then disappears after reboot | Forgot `--permanent` flag when running `firewall-cmd` | Re-run with `--permanent` and execute `sudo firewall-cmd --reload` |
| `firewall-cmd: command not found` on Amazon Linux 2023 | `firewalld` package is not installed on minimal AL2023 AMI | Install and start it: `sudo dnf install -y firewalld && sudo systemctl enable --now firewalld` |
| Docker container port is reachable publicly despite `ufw` blocking it | Docker inserts `iptables` `PREROUTING`/`FORWARD` rules that bypass `ufw` `INPUT` | Bind containers to localhost (`-p 127.0.0.1:8080:80`) or restrict in the AWS Security Group |

---

## 8. Interview Questions

**Beginner:**
1. Q: What is the difference between `DROP` and `REJECT` in a Linux firewall?
   A: `DROP` silently discards the packet with no response (causing the client to time out), whereas `REJECT` discards the packet and immediately sends an ICMP/TCP error reply back to the sender.

2. Q: How do AWS Security Groups differ from `ufw` or `firewalld`?
   A: AWS Security Groups operate outside the EC2 instance at the AWS VPC network layer (stateful, allow-only rules), while `ufw`/`firewalld` run inside the Linux kernel (`Netfilter`) on the guest OS itself.

3. Q: Why should you always check `ss -tulnp` alongside firewall rules?
   A: A firewall only filters traffic; `ss -tulnp` confirms whether an application is actually listening on the expected port and interface (`0.0.0.0` vs `127.0.0.1`).

**Intermediate:**
4. Q: You deployed an Nginx app on port `80` on Ubuntu EC2. `sudo ufw status` shows `80/tcp ALLOW IN Anywhere`, and `curl localhost` works on the server, but your browser times out. How do you debug?
   A: First verify Nginx is listening on `0.0.0.0:80` (not `127.0.0.1:80`) with `sudo ss -tulnp`. Next, check the EC2 instance's **AWS Security Group** inbound rules and VPC **Network ACLs** to ensure TCP port `80` is allowed from your IP/`0.0.0.0/0`.

5. Q: Why do `firewall-cmd` rules sometimes disappear after a server reboot while `ufw` rules persist?
   A: `ufw` writes rules persistently by default, whereas `firewall-cmd` applies changes only to runtime memory unless you pass `--permanent` (followed by `--reload`).

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| **AWS Security Group** | Cloud-level stateful firewall protecting the EC2 network interface |
| **`firewalld` (AL2023)** | Zone-based firewall; use `--permanent` + `--reload` to persist rules |
| **`ufw` (Ubuntu)** | Simple frontend over `nftables`/`iptables`; always allow SSH before enabling |
| **`iptables`** | Low-level rule chains (`INPUT`, `FORWARD`, `OUTPUT`) evaluated top-down |
| **`ss -tulnp`** | Verifies which processes are actively listening on which ports and IPs |

**Must-remember commands:**
```bash
sudo ss -tulnp                                           # Check listening ports & processes
sudo firewall-cmd --permanent --add-port=443/tcp         # AL2023: open port permanently
sudo firewall-cmd --reload                               # AL2023: apply permanent rules
sudo ufw allow OpenSSH && sudo ufw enable                # Ubuntu: safely enable firewall
sudo ufw status numbered                                 # Ubuntu: list rules with index numbers
sudo iptables -L -n -v --line-numbers                    # Inspect kernel firewall chains
```

---
*Topic 15 of 20 | Linux Fundamentals for DevOps*
