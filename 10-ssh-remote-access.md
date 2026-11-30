# SSH and Remote Access
> Securely connect to, manage, and transfer files with remote AWS EC2 Linux servers over an encrypted channel.

---

## 1. Introduction
- **SSH (Secure Shell)** is an encrypted network protocol (default TCP port `22`) used to log into remote Linux servers and run commands.
- **SSH Client (`ssh`)** runs on your local machine (e.g., Windows PowerShell) to initiate connections.
- **SSH Daemon (`sshd`)** runs in the background on the remote EC2 instance waiting for connections.
- **SSH Key Pair** uses two mathematically linked keys: a **private key** (kept secret on your laptop) and a **public key** (stored on the server in `~/.ssh/authorized_keys`).
- **Real-world analogy:** Think of your public key as a padlock you place on a server's door, and your private key as the only physical key in your pocket that can unlock it—over an encrypted intercom.

---

## 2. Why Is It Needed?
- **Replaces insecure protocols:** Older tools like Telnet and FTP sent usernames, passwords, and commands in plain text over the network.
- **Headless cloud servers:** AWS EC2 instances have no physical monitor or keyboard—SSH is the primary way to administer them.
- **Stronger authentication:** Cryptographic key pairs resist brute-force password attacks far better than human passwords.
- **Encrypted file transfer & automation:** Enables secure file copying (`scp`) and agentless automation tools like Ansible in DevOps pipelines.

---

## 3. How It Works
1. **TCP Handshake & Host Check:** Your SSH client connects to port `22` on the EC2 server, and the server sends its public **host key** (checked against `~/.ssh/known_hosts` to prevent impersonation).
2. **Encrypted Tunnel Setup:** Client and server negotiate a temporary shared **symmetric session key** so all traffic is encrypted.
3. **Client Authentication:** The client declares which public key it wants to use; the server checks `~/.ssh/authorized_keys` for a match.
4. **Challenge-Response:** The server sends a challenge that only your **private key** can sign; once verified, an interactive shell opens.

```mermaid
sequenceDiagram
    participant C as SSH Client (PowerShell)
    participant S as EC2 Server (sshd :22)
    C->>S: 1. TCP connect & protocol negotiation
    S-->>C: 2. Send server host key
    C->>C: 3. Verify against ~/.ssh/known_hosts
    C->>S: 4. Establish encrypted session tunnel
    C->>S: 5. Offer public key ID
    S->>S: 6. Match in ~/.ssh/authorized_keys
    S-->>C: 7. Cryptographic challenge
    C->>S: 8. Signed response (via private key)
    S-->>C: 9. Shell session granted
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `ssh` | Connect to a remote server over SSH | No |
| `ssh-keygen` | Generate, manage, and convert SSH key pairs | No |
| `scp` | Securely copy files between local and remote hosts | No |
| `ssh-copy-id` | Copy a local public key to a remote server (Linux/macOS) | No |
| `sshd -t` | Validate `/etc/ssh/sshd_config` syntax before reloading | Yes |
| `systemctl status sshd` | Check SSH daemon status (AL2023: `sshd`, Ubuntu: `ssh`) | No (Yes to restart) |

### Connecting via SSH (Windows PowerShell & Linux)

```powershell
# Connect to EC2 from Windows PowerShell using an AWS .pem key
ssh -i "C:\path\to\your-key.pem" ec2-user@<EC2-PUBLIC-IP>
```
Expected output (first connection prompt):
```text
The authenticity of host '<EC2-PUBLIC-IP> (<EC2-PUBLIC-IP>)' can't be established.
ED25519 key fingerprint is SHA256:<host-key-fingerprint>.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '<EC2-PUBLIC-IP>' (ED25519) to the list of known hosts.
[ec2-user@ip-172-31-xx-xx ~]$
```

- `-i <file>`: Identity (private key) file path.
- `-p <port>`: Custom SSH port (default `22`).
- `-v`: Verbose debug output (use `-vvv` when troubleshooting auth failures).
- **OS difference:** Default EC2 username is `ec2-user` on **Amazon Linux 2023** and `ubuntu` on **Ubuntu**.

### Generating an SSH Key Pair (`ssh-keygen`)

```bash
# Generate a modern Ed25519 key pair with a comment label
ssh-keygen -t ed25519 -C "devops-admin@ec2" -f ~/.ssh/my_devops_key
```
Expected output:
```text
Generating public/private ed25519 key pair.
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/ec2-user/.ssh/my_devops_key
Your public key has been saved in /home/ec2-user/.ssh/my_devops_key.pub
The key fingerprint is:
SHA256:<key-fingerprint> devops-admin@ec2
```

- `-t ed25519`: Key algorithm (faster and stronger than legacy RSA; use `-t rsa -b 4096` only for older systems).
- `-C`: Comment label stored at the end of the `.pub` file.
- `-f`: Output file path (`<name>` = private key, `<name>.pub` = public key).

### Transferring Files with `scp`

```powershell
# Upload a local file from Windows PowerShell to EC2
scp -i "C:\path\to\your-key.pem" .\app.conf ec2-user@<EC2-PUBLIC-IP>:/home/ec2-user/

# Download a log directory recursively from EC2 to Windows
scp -i "C:\path\to\your-key.pem" -r ec2-user@<EC2-PUBLIC-IP>:/var/log/nginx .\logs\
```
Expected output:
```text
app.conf                                      100%  512     8.4KB/s   00:00
```

- `-r`: Recursively copy directories.
- `-P <port>`: Specify custom SSH port (note uppercase `-P`, unlike lowercase `-p` in `ssh`).

### Validating & Managing the SSH Daemon

```bash
# Test SSH server config syntax before applying changes
sudo sshd -t

# Restart SSH daemon on Amazon Linux 2023
sudo systemctl restart sshd

# Restart SSH daemon on Ubuntu
sudo systemctl restart ssh
```
Expected output (`sshd -t` produces no output when syntax is valid; exit code `0`):
```text
```

- **OS difference:** Amazon Linux 2023 names the service `sshd`; Ubuntu names the service `ssh`.

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Generate an SSH Key Pair & Inspect Permissions
1. On your EC2 instance, create a new Ed25519 key pair (useful for GitHub deploy keys or jumping to private EC2s):
   ```bash
   ssh-keygen -t ed25519 -C "practice-key" -f ~/.ssh/practice_key -N ""
   ls -l ~/.ssh/
   ```
   Expected output:
   ```text
   total 12
   -rw------- 1 ec2-user ec2-user  411 Dec  1 01:00 authorized_keys
   -rw------- 1 ec2-user ec2-user  399 Dec  1 01:05 practice_key
   -rw-r--r-- 1 ec2-user ec2-user   94 Dec  1 01:05 practice_key.pub
   ```
2. View the public key safely (never share or expose the private key `practice_key`):
   ```bash
   cat ~/.ssh/practice_key.pub
   ```
   Expected output:
   ```text
   ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI<public-key-data> practice-key
   ```
- **What this teaches:** SSH strictly enforces `600` (`-rw-------`) permissions on private keys and `authorized_keys`, and `700` on `~/.ssh`.

### Exercise 2: Transfer Files Between Windows and EC2 with `scp`
1. In **Windows PowerShell** (open a new local tab, not inside EC2), create a sample file and copy it to EC2:
   ```powershell
   "server=ec2-practice" | Out-File -Encoding ascii .\demo.txt
   scp -i "C:\path\to\your-key.pem" .\demo.txt ec2-user@<EC2-PUBLIC-IP>:/tmp/
   ```
   Expected output:
   ```text
   demo.txt                                      100%   21     0.4KB/s   00:00
   ```
2. Verify on the **EC2 terminal**:
   ```bash
   cat /tmp/demo.txt
   ```
   Expected output:
   ```text
   server=ec2-practice
   ```
- **What this teaches:** `scp` uses the same SSH key and port `22` encryption to push configs or pull logs without FTP.

### Exercise 3: Simplify Logins with an SSH Config File (`~/.ssh/config`)
1. On **Windows PowerShell**, create or edit `C:\Users\<YourUser>\.ssh\config` (or `~/.ssh/config` on Linux):
   ```powershell
   notepad $env:USERPROFILE\.ssh\config
   ```
   Add:
   ```text
   Host my-ec2
       HostName <EC2-PUBLIC-IP>
       User ec2-user
       IdentityFile C:\Users\<YourUser>\.ssh\your-key.pem
       ServerAliveInterval 60
   ```
   *(On Ubuntu EC2, set `User ubuntu`.)*
2. Test connecting using only the alias:
   ```powershell
   ssh my-ec2
   ```
   Expected output:
   ```text
   [ec2-user@ip-172-31-xx-xx ~]$
   ```
- **What this teaches:** `~/.ssh/config` removes repetitive flags and keeps idle EC2 sessions alive using `ServerAliveInterval`.

### Exercise 4: Harden SSH Safely on EC2
> ⚠️ **Warning:** Never close your active SSH session while editing `sshd_config`. Always validate with `sudo sshd -t` and test a second connection before logging out.

1. Check the effective SSH configuration currently active on EC2:
   ```bash
   sudo sshd -T | grep -E "permitrootlogin|passwordauthentication|pubkeyauthentication"
   ```
   Expected output:
   ```text
   pubkeyauthentication yes
   permitrootlogin prohibit-password
   passwordauthentication no
   ```
2. Create a dedicated hardening drop-in file (respected on both Amazon Linux 2023 and Ubuntu 22.04+/24.04 without breaking cloud-init defaults):
   ```bash
   sudo tee /etc/ssh/sshd_config.d/99-hardening.conf > /dev/null <<'EOF'
   PermitRootLogin no
   PasswordAuthentication no
   PubkeyAuthentication yes
   MaxAuthTries 3
   EOF
   ```
   *(Note: Drop-in files in `/etc/ssh/sshd_config.d/` are read in order; verify with `sudo sshd -T` if another file like `50-cloud-init.conf` sets an earlier value, because OpenSSH uses the **first** matching directive.)*
3. Validate syntax and restart the SSH service:
   ```bash
   sudo sshd -t
   # Amazon Linux 2023:
   sudo systemctl restart sshd
   # Ubuntu:
   # sudo systemctl restart ssh
   ```
4. Open a **new** PowerShell window and run `ssh my-ec2` to verify you can still log in before closing your original session.
- **What this teaches:** How to disable root and password logins, test config syntax with `sshd -t`, and avoid locking yourself out of a cloud VM.

### Cleanup (Avoid Unwanted Files / AWS Charges)
1. Remove practice files from EC2 and your local machine:
   ```bash
   rm -f ~/.ssh/practice_key ~/.ssh/practice_key.pub /tmp/demo.txt
   sudo rm -f /etc/ssh/sshd_config.d/99-hardening.conf
   sudo sshd -t && sudo systemctl restart sshd   # use 'ssh' on Ubuntu
   ```
2. In the **AWS EC2 Console**, stop or terminate your practice EC2 instance when finished to avoid ongoing hourly charges.

---

## 6. Real-World DevOps Usage
- **Bastion / Jump Hosts (`ProxyJump`):** Production EC2 instances sit in private subnets with no public IP; engineers SSH through a locked-down bastion using `ProxyJump` in `~/.ssh/config`.
- **Configuration Management (Ansible):** Ansible connects to fleets of Linux servers over SSH (port `22`) using SSH keys to install packages, configure **Nginx**, and deploy apps without installing agents.
- **CI/CD Deployments (Jenkins / GitHub Actions):** Build pipelines use scoped SSH deploy keys and `scp`/`rsync` over SSH to push artifacts or run `docker compose` commands on staging servers.
- **Zero-Trust Alternative (AWS SSM):** In modern AWS setups, engineers often pair hardened SSH with **AWS Systems Manager Session Manager** so port `22` doesn't need to be open to the public internet at all.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `Permissions for 'your-key.pem' are too open` | Private key can be read by other users | Linux/macOS: `chmod 400 your-key.pem`. Windows PowerShell: remove inherited permissions with `icacls your-key.pem /inheritance:r /grant:r "$($env:USERNAME):(R)"` |
| `Permission denied (publickey)` | Wrong username, wrong `-i` key, or bad `~/.ssh` permissions on server | Confirm user (`ec2-user` vs `ubuntu`), verify key path, and ensure server has `700` on `~/.ssh` and `600` on `~/.ssh/authorized_keys` |
| `Connection timed out` | AWS Security Group, NACL, or local firewall blocks port `22`, or wrong public IP | Add inbound TCP port `22` rule for **My IP** in the EC2 Security Group and confirm the instance is running |
| `REMOTE HOST IDENTIFICATION HAS CHANGED!` | EC2 IP was reassigned to a new instance whose host key differs from `~/.ssh/known_hosts` | Verify the instance IP in AWS Console, then run `ssh-keygen -R <EC2-PUBLIC-IP>` |
| `Connection refused` | `sshd` is stopped or listening on a non-standard port | Check service status (`systemctl status sshd` / `ssh`) or specify the right port with `-p` |

---

## 8. Interview Questions

**Beginner:**
1. Q: What is the difference between a public key and a private key in SSH?
   A: The **public key** is placed on remote servers (`~/.ssh/authorized_keys`) and can be shared safely; the **private key** stays secret on your machine and proves your identity by signing the server's challenge.

2. Q: Why does SSH fail if a `.pem` file has `644` permissions?
   A: SSH refuses to use private keys readable by other local users (`group` or `others`) to prevent key theft; it requires `400` or `600` on Linux, or restricted user-only read access on Windows.

3. Q: What is the difference between `ssh` and `scp`?
   A: `ssh` opens an interactive remote shell or runs remote commands, while `scp` copies files and directories over an SSH-encrypted connection.

**Intermediate:**
4. Q: You edited `/etc/ssh/sshd_config` on an EC2 instance to change the SSH port and restarted `sshd`, and now you cannot connect. Why, and how do you prevent this?
   A: Either the AWS Security Group does not allow inbound traffic on the new port, or a syntax/drop-in error broke `sshd`. Always validate with `sudo sshd -t`, keep the current SSH session open, update the Security Group first, and test a second connection before logging out.

5. Q: Why did setting `PasswordAuthentication no` in `/etc/ssh/sshd_config` seem to have no effect on Ubuntu 22.04+/24.04?
   A: OpenSSH uses the **first** matching value it reads, and `/etc/ssh/sshd_config` includes `/etc/ssh/sshd_config.d/*.conf` at the top (such as `50-cloud-init.conf`). Check effective settings with `sudo sshd -T` and update or override in `/etc/ssh/sshd_config.d/`.

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| Default SSH port | TCP `22` |
| Key pair auth | Private key stays local (`chmod 400`/`600`); public key goes in server `~/.ssh/authorized_keys` |
| Host verification | Server fingerprints are cached in `~/.ssh/known_hosts` |
| EC2 default users | `ec2-user` (Amazon Linux 2023), `ubuntu` (Ubuntu) |
| SSH config | `~/.ssh/config` stores host aliases, users, keys, and keep-alives |
| SSH hardening | Disable root/password login, validate with `sudo sshd -t`, test new session before closing old one |

**Must-remember commands:**
```bash
ssh -i "key.pem" ec2-user@<IP>   # Connect to Amazon Linux 2023 EC2
ssh-keygen -t ed25519            # Generate a modern SSH key pair
scp -i "key.pem" file ec2-user@<IP>:/tmp/   # Copy file to EC2
sudo sshd -t                     # Test SSH server config syntax
sudo sshd -T                     # View effective running SSH daemon config
```

---
*Topic 10 of 20 | Linux Fundamentals for DevOps*
