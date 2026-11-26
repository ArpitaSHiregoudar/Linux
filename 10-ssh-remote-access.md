# SSH and Remote Access: Your Encrypted Bridge to Cloud and Linux Servers

Secure Shell (SSH) is the standard encrypted protocol used to log into, manage, and transfer files with remote Linux servers safely over untrusted networks.

---

## What is it?

Imagine you manage a locked server room in another city. Instead of flying there every time you need to turn a knob, you use a **private, tamper-proof intercom** that verifies who you are, scrambles every word spoken so nobody listening on the wire can understand it, and lets you type commands as if you were sitting right in front of the machine.

In technical terms, **SSH (Secure Shell)** is a cryptographic network protocol (default TCP port **22**) that creates an encrypted tunnel between your local machine (the **SSH client**) and a remote Linux machine (the **SSH server**, running the `sshd` daemon).

Key terms to know from day one:
- **SSH Client (`ssh`)**: The program on your laptop or jump server that initiates the connection.
- **SSH Daemon (`sshd`)**: The background service running on the remote server waiting for incoming SSH connections.
- **Asymmetric Encryption (Key Pair)**: A pair of mathematically linked keys—a **private key** (kept secret on your machine) and a **public key** (placed on servers you want to access).
- **Symmetric Encryption**: A fast shared session key generated after login to encrypt all commands and output during that session.
- **Host Key**: A server's unique cryptographic fingerprint stored in your `~/.ssh/known_hosts` file so you know you are talking to the real server and not an impostor.

---

## Why is it needed?

Before SSH, administrators used tools like **Telnet** and **FTP**. Those protocols sent everything—including usernames, passwords, and commands—in **plain text**. Anyone sniffing traffic on the same Wi-Fi network or ISP router could read your root password in seconds.

SSH solves three critical problems for Linux administrators and DevOps engineers:
1. **Confidentiality**: All terminal commands, outputs, and file transfers are encrypted end-to-end.
2. **Authentication**: You can prove your identity using strong cryptographic keys instead of easily guessed or leaked passwords.
3. **Integrity & Server Verification**: SSH detects if data was altered in transit and warns you if a remote server's identity unexpectedly changes (protecting against Man-in-the-Middle attacks).

Because cloud servers (like AWS EC2, Google Cloud VMs, or Azure VMs) have no physical keyboard or monitor attached, SSH is the primary way engineers bootstrap, inspect, debug, and transfer files to Linux infrastructure.

---

## How does it work?

When you run `ssh user@server`, two distinct phases happen in under a second: first the client and server establish an encrypted channel and verify the server, and then the server verifies you.

```mermaid
sequenceDiagram
    participant C as "SSH Client (Your Laptop)"
    participant S as "SSH Server (sshd on Port 22)"
    C->>S: "1. TCP Connect & Protocol Negotiation"
    S-->>C: "2. Send Server Public Host Key"
    C->>C: "3. Verify Host Key against ~/.ssh/known_hosts"
    C->>S: "4. Agree on Temporary Symmetric Session Key"
    Note over C,S: "Encrypted Tunnel Established"
    C->>S: "5. Request Auth with Public Key ID"
    S->>S: "6. Check ~/.ssh/authorized_keys for Match"
    S-->>C: "7. Send Random Challenge Encrypted with Public Key"
    C->>C: "8. Sign Challenge Using Local Private Key"
    C->>S: "9. Return Signed Response"
    S-->>C: "10. Signature Valid -> Open Remote Shell"
```

Notice the crucial security rule in steps 7–9: **your private key never leaves your computer**. The server only ever sees your public key and cryptographic proof that you possess the matching private key.

---

## Important Concepts

### 1. Password vs. Key-Based Authentication
- **Password Authentication**: Sends your password inside the encrypted tunnel. Vulnerable to brute-force bots if exposed to the internet.
- **Key-Based Authentication**: Uses a public/private key pair (commonly **Ed25519** or **RSA 4096-bit**). Virtually immune to brute-force guessing and easy to automate.

### 2. Essential SSH Files and Permissions
SSH is strict about file permissions. If your key files are readable by other users on your system, SSH will refuse to use them.

| File / Directory | Location | Purpose | Required Permissions |
| :--- | :--- | :--- | :--- |
| `.ssh` directory | `~/.ssh/` | Holds keys, config, and known hosts | `700` (`drwx------`) |
| Private key | `~/.ssh/id_ed25519` or `mykey.pem` | Proves your identity (never share) | `600` or `400` (`-rw-------` / `-r--------`) |
| Public key | `~/.ssh/id_ed25519.pub` | Copied to remote servers | `644` (`-rw-r--r--`) |
| Authorized keys | `~/.ssh/authorized_keys` (on server) | List of public keys allowed to log in | `600` (`-rw-------`) |
| Known hosts | `~/.ssh/known_hosts` | Cached server fingerprints | `644` or `600` |
| Client config | `~/.ssh/config` | Host shortcuts, ports, keys, jump hosts | `600` (`-rw-------`) |
| Daemon config | `/etc/ssh/sshd_config` (on server) | Server-wide SSH security settings | `644` (owned by `root`) |

### 3. SCP vs. SFTP
Both copy files securely over SSH (port 22), without needing a separate FTP server:
- **SCP (Secure Copy)**: Best for quick, one-line file or directory transfers (`scp file.tar.gz user@host:/tmp/`).
- **SFTP (SSH File Transfer Protocol)**: Interactive shell (like FTP, but encrypted) that lets you browse directories, resume transfers, delete files, and list remote contents.

### 4. SSH Port Forwarding (Tunneling)
Port forwarding wraps another network connection (like a database port or internal web dashboard) inside your encrypted SSH session:
- **Local Port Forwarding (`-L`)**: Opens a port on **your laptop** and forwards traffic through the SSH server to a private internal destination (e.g., reaching a private RDS database via a bastion host).
- **Remote Port Forwarding (`-R`)**: Opens a port on the **remote server** and forwards traffic back to a service on your local machine (e.g., sharing a local webhook endpoint for testing).
- **Dynamic Port Forwarding (`-D`)**: Turns your SSH connection into a local SOCKS5 proxy so a browser can route traffic through a remote VPC.

---

## Practical Linux Commands

> **Permissions Note**: Client commands (`ssh`, `ssh-keygen`, `ssh-copy-id`, `scp`, `sftp`) run as a **normal user**. Server configuration (`/etc/ssh/sshd_config`), firewall rules, and restarting the SSH service require **`sudo` / `root`**.

### 1. Generate an SSH Key Pair (`ssh-keygen`)
Creates an Ed25519 key pair (modern, fast, and recommended over legacy 2048-bit RSA).
- `-t ed25519`: Algorithm type.
- `-C "..."`: Comment label (helps identify the key owner).

```bash
# Normal user
ssh-keygen -t ed25519 -C "devops-laptop-2026"
```

Expected output:
```text
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/alex/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/alex/.ssh/id_ed25519
Your public key has been saved in /home/alex/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:9xK3mP2vL8qR1zW4nB7cT5yH6jD0fA2eU3sG4hI5jK0 devops-laptop-2026
```
**What it means**: Your private key (`id_ed25519`) and public key (`id_ed25519.pub`) are created. Setting a passphrase encrypts the private key on disk so a stolen laptop does not immediately expose your servers.

### 2. Copy Your Public Key to a Server (`ssh-copy-id`)
Appends your `.pub` key into the remote user's `~/.ssh/authorized_keys` and automatically sets safe permissions.
- `-i`: Specific public key file to install.
- `-p`: Custom SSH port if not 22.

```bash
# Normal user (requires password auth enabled initially)
ssh-copy-id -i ~/.ssh/id_ed25519.pub alex@203.0.113.10
```

Expected output:
```text
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
alex@203.0.113.10's password:

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'alex@203.0.113.10'"
and check to make sure that only the key(s) you wanted were added.
```
**What it means**: Your public key is now trusted on the target server; future logins use your key instead of your password.

### 3. Connect to a Remote Server (`ssh`) & AWS EC2
Basic connection and AWS EC2 connection using a downloaded `.pem` key:
- `-i`: Path to the private identity file.
- `-v` / `-vvv`: Verbose debugging output (essential for troubleshooting).

```bash
# Normal user: lock down AWS .pem key first, then connect
chmod 400 ~/keys/prod-ec2.pem
ssh -i ~/keys/prod-ec2.pem ec2-user@54.198.12.34
```

Expected output (first time connecting):
```text
The authenticity of host '54.198.12.34 (54.198.12.34)' can't be established.
ED25519 key fingerprint is SHA256:k8LmN2pQ4rS6tU8vW0xY2zA4bC6dE8fG0hI2jK4lM6n.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '54.198.12.34' (ED25519) to the list of known hosts.
   ,     #_
   ~\_  ####_        Amazon Linux 2023
  ~~  \_#####\
  ~~     \###|
  ~~       \#/ ___   https://aws.amazon.com/linux/amazon-linux-2023
   ~~       V~' '->
    ~~~         /
      ~~._.   _/
         _/ _/
       _/m/'
[ec2-user@ip-10-0-1-25 ~]$
```
**What it means**: After you verify the fingerprint and type `yes`, the host key is saved in `~/.ssh/known_hosts`, and you receive an interactive shell on the EC2 instance. Default AWS EC2 usernames vary by OS:
- **Ubuntu**: `ubuntu`
- **Amazon Linux**: `ec2-user`
- **RHEL**: `ec2-user` or `cloud-user`
- **Rocky Linux**: `rocky`
- **Debian**: `admin`

### 4. Simplify Connections with `~/.ssh/config`
Instead of typing long IPs, users, and `-i` paths every time, define reusable aliases in `~/.ssh/config` (`chmod 600 ~/.ssh/config`).

```ini
Host prod-web
    HostName 54.198.12.34
    User ubuntu
    IdentityFile ~/.ssh/prod-ec2.pem
    Port 22

Host private-db-host
    HostName 10.0.2.50
    User ec2-user
    IdentityFile ~/.ssh/prod-ec2.pem
    ProxyJump prod-web
```
Now simply run `ssh prod-web` or `ssh private-db-host` (which automatically hops through `prod-web` using `ProxyJump`).

### 5. Transfer Files with `scp` and `sftp`
```bash
# Normal user: Upload local file to remote server
scp -i ~/.ssh/prod-ec2.pem app-release.tar.gz ubuntu@54.198.12.34:/opt/releases/

# Normal user: Download directory recursively (-r) and preserve timestamps (-p)
scp -rp prod-web:/var/log/nginx ./nginx-logs/
```

Expected output:
```text
app-release.tar.gz                            100%   24MB  12.1MB/s   00:02
```
**What it means**: The file transferred at 12.1 MB/s in 2 seconds over an encrypted channel.

For interactive file management:
```bash
# Normal user: Start SFTP session
sftp prod-web
```

Expected output:
```text
Connected to prod-web.
sftp> ls /var/www/
html
sftp> get /var/www/html/index.html ./backup-index.html
Fetching /var/www/html/index.html to ./backup-index.html
sftp> exit
```
**What it means**: Inside the `sftp>` prompt, standard commands (`ls`, `cd`, `pwd`) operate on the remote server, while `lls`, `lcd`, and `lpwd` operate on your local machine; `put` uploads and `get` downloads.

### 6. Local Port Forwarding (`ssh -L`)
Access a private database or internal dashboard listening on `10.0.2.15:5432` through an SSH bastion host:
- `-L 15432:10.0.2.15:5432`: Bind local port `15432` and forward to `10.0.2.15:5432` from the bastion's perspective.
- `-N`: Do not open a remote shell (tunnel only).

```bash
# Normal user
ssh -N -L 15432:10.0.2.15:5432 prod-web
```
**What it means**: The command stays open without printing a shell prompt. While it runs, connecting your local database tool to `127.0.0.1:15432` securely reaches `10.0.2.15:5432`.

### 7. Hardening & Managing the SSH Daemon (`sshd`)
Editing `/etc/ssh/sshd_config` and restarting the service requires `sudo`. Always validate syntax before restarting so you do not lock yourself out!

**Distribution differences**:
- **Ubuntu / Debian**: The service is usually named `ssh` (and `sshd` may be an alias). Firewall tool is `ufw`.
- **RHEL / Rocky Linux / Amazon Linux**: The service is named `sshd`. Firewall tool is `firewalld` (`firewall-cmd`), and SELinux enforces allowed SSH ports.

```bash
# Root/sudo: Test sshd configuration syntax before applying
sudo sshd -t

# Ubuntu / Debian: Restart and check status
sudo systemctl restart ssh
sudo systemctl status ssh

# RHEL / Rocky Linux: Restart and check status
sudo systemctl restart sshd
sudo systemctl status sshd
```

Expected output of `sudo sshd -t` (no output means syntax is valid):
```text
# (exit code 0 with no output)
```

Expected output of `sudo systemctl status sshd`:
```text
● sshd.service - OpenSSH server daemon
     Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-11-26 14:10:02 UTC; 5s ago
   Main PID: 2148 (sshd)
      Tasks: 1 (limit: 4915)
     Memory: 3.4M
        CPU: 22ms
```
**What it means**: `sshd` reloaded cleanly with no configuration errors and is actively listening for connections.

---

## Real-World DevOps Use Cases

### Scenario 1: Accessing Private AWS EC2 Instances via a Bastion Host (Jump Server)
In production VPC architectures, application servers and databases sit in **private subnets** with no public IP addresses. Only a hardened **Bastion Host** (or AWS Systems Manager Session Manager) sits in a public subnet or edge path.
- **How engineers do it**: Configure `ProxyJump bastion` in `~/.ssh/config` instead of copying private `.pem` keys onto the bastion server.
- **Why this matters**: Using `ProxyJump` keeps your private key safely on your laptop while forwarding the encrypted connection through the bastion. Even if the bastion were compromised, your private key is not sitting on its disk.
- **Modern AWS note**: For AWS EC2 in production, many teams replace open port 22 altogether with **AWS Systems Manager (SSM) Session Manager** (or EC2 Instance Connect Endpoints), and can even tunnel SSH over SSM using a `ProxyCommand` in `~/.ssh/config` so port 22 stays closed in AWS Security Groups.

### Scenario 2: Hardening a Newly Provisioned Production Linux Server
When spinning up a fresh Ubuntu or Rocky Linux VM for production, its default SSH config often allows password logins or root logins if not baked into a golden AMI.
- **How engineers do it**: Automate (via Cloud-Init or Ansible) updates to `/etc/ssh/sshd_config` (or drop-in files under `/etc/ssh/sshd_config.d/`):
  ```ini
  PermitRootLogin no
  PasswordAuthentication no
  PubkeyAuthentication yes
  KbdInteractiveAuthentication no
  MaxAuthTries 3
  AllowUsers deployops
  ```
- **Next steps**: Run `sudo sshd -t`, restart `ssh` (Ubuntu/Debian) or `sshd` (RHEL/Rocky) **while keeping an existing verified root/sudo SSH session open**, test logging in from a second terminal, and restrict port 22 in Security Groups / `ufw` / `firewalld` to only your VPN or office CIDR.

---

## Troubleshooting

| Symptom / Error | Likely Cause | How to Investigate & Fix Safely |
| :--- | :--- | :--- |
| `Permissions 0644 for 'key.pem' are too open` | Private key is readable by group/others. | Run `chmod 400 key.pem` (or `chmod 600 ~/.ssh/id_ed25519`). |
| `Permission denied (publickey)` | Wrong username (e.g., `root` instead of `ubuntu`/`ec2-user`), wrong key, or bad `.ssh` permissions on server. | Run `ssh -vvv user@host` to see which keys are offered. Check server `~/.ssh` is `700` and `authorized_keys` is `600`. |
| `Connection timed out` | Firewall, AWS Security Group, Network ACL, or wrong IP blocking port 22. | Verify AWS Security Group inbound rule allows TCP 22 from your current IP, and check `ufw status` (Ubuntu) or `firewall-cmd --list-all` (RHEL/Rocky). |
| `Connection refused` | Server is reachable, but `sshd` is stopped or listening on a different port. | Use serial console / AWS EC2 Serial Console / SSM to check `sudo systemctl status ssh` (or `sshd`) and `sudo ss -tlnp \| grep ssh`. |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` | Server was rebuilt/reinstalled (new IP reuse) **or** a Man-in-the-Middle attack is occurring. | Verify out-of-band (AWS console/team) that the server was legitimately rebuilt. Only then remove the old entry safely with `ssh-keygen -R <hostname-or-ip>`. |
| Locked out after changing SSH port on RHEL/Rocky | SELinux blocks `sshd` from binding non-standard ports. | Keep existing session open; register custom port with `sudo semanage port -a -t ssh_port_t -p tcp <port>` and allow it in `firewalld` before restarting `sshd`. |

---

## Best Practices

- **Use `ed25519` keys with a passphrase**: Faster and stronger than older RSA 2048-bit keys; pair with `ssh-agent` (`ssh-add`) so you only type the passphrase once per session.
- **Never copy private keys to remote servers**: Use `ProxyJump` (`ssh -J`) instead of uploading your `.pem` or `id_ed25519` onto a jump host.
- **Test `sshd` changes safely**: Always run `sudo sshd -t` and test a new login in a **second terminal** before closing your current working SSH session.
- **Restrict network exposure**: Never leave port 22 open to `0.0.0.0/0` in production Security Groups or firewalls; restrict to corporate VPN/bastion CIDRs or use AWS SSM Session Manager.
- **Keep `PermitRootLogin no` and `PasswordAuthentication no`**: Log in as a named unprivileged user and escalate with `sudo` for full audit trails.
- **Mistakes beginners must avoid**:
  - **Never** run `chmod 777` on `.ssh` or `.pem` files—SSH will immediately reject them.
  - **Never** set `StrictHostKeyChecking=no` blindly in production scripts; it silently disables protection against server impersonation.
  - **Never** delete `~/.ssh/known_hosts` entirely when one host key changes; remove only the single host with `ssh-keygen -R <host>`.

---

## Interview Preparation

**Q1. What is the difference between asymmetric and symmetric encryption in an SSH connection?**
> Asymmetric encryption (public/private keys) is used during the initial handshake to verify the server's identity and authenticate the user securely without transmitting secrets. Once authenticated, both sides negotiate a fast symmetric session key to encrypt all terminal traffic and file transfers for the duration of the session.

**Q2. What do `Permission denied (publickey)` and `Permissions 0644 are too open` mean, and how do you fix them?**
> `Permissions 0644 are too open` means your local private key is readable by other users; fix it with `chmod 400` or `chmod 600`. `Permission denied (publickey)` means the server rejected all keys offered by the client—commonly caused by using the wrong OS username (e.g., `root` instead of `ubuntu` or `ec2-user`), specifying the wrong `-i` key, missing the public key in `~/.ssh/authorized_keys`, or overly permissive permissions on the server's `~/.ssh` (`700`) or `authorized_keys` (`600`).

**Q3. How do `scp`, `sftp`, and `ssh -L` differ?**
> `scp` performs fast, one-off encrypted file copies; `sftp` opens an interactive encrypted file-transfer session supporting directory browsing and file management; `ssh -L` sets up local port forwarding to tunnel TCP traffic (such as a database connection) from a local port securely through an SSH host to a private internal endpoint.

**Q4. (Scenario) You edit `/etc/ssh/sshd_config` to disable password authentication and change the SSH port on a production Rocky Linux server. After restarting `sshd`, you can no longer connect. What went wrong and how should you have prevented it?**
> On Rocky Linux (RHEL-based), either `firewalld` was not updated to allow the new port or **SELinux** blocked `sshd` from binding to a non-default port (requiring `semanage port -a -t ssh_port_t -p tcp <port>`). To prevent locking yourself out: (1) always run `sudo sshd -t` first, (2) update firewall and SELinux rules before restarting, and (3) keep your original SSH session open while testing the new port in a second terminal.

**Q5. (Scenario) A developer asks you to copy the production `.pem` key onto a Bastion server so the whole team can SSH from the Bastion into private EC2 instances. Why is this a bad idea, and what should you do instead?**
> Copying a shared private key onto a Bastion creates a single point of compromise—if the Bastion is breached, attackers gain direct access to every private instance, and you lose individual user accountability. Instead, each engineer should have their own personal SSH key pair on their laptop, use `ProxyJump` in `~/.ssh/config` to hop through the Bastion without storing private keys there, or better yet, use AWS Systems Manager Session Manager with IAM-based auditing.

---

## Quick Revision

### Key Takeaways
- SSH encrypts remote shell sessions and file transfers over TCP port **22**.
- Your **private key** stays on your machine (`chmod 400`/`600`); your **public key** goes into the server's `~/.ssh/authorized_keys` (`chmod 600`).
- Use `~/.ssh/config` and `ProxyJump` for clean multi-hop workflows without copying keys onto jump hosts.
- Harden servers via `/etc/ssh/sshd_config`: disable root login and password authentication, restrict network access, and validate with `sudo sshd -t` before restarting (`ssh` on Ubuntu/Debian, `sshd` on RHEL/Rocky).

### Essential Commands Cheat Sheet

| Task | Command | Permissions |
| :--- | :--- | :--- |
| Generate Ed25519 key pair | `ssh-keygen -t ed25519 -C "label"` | Normal user |
| Install public key on server | `ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host` | Normal user |
| Lock down AWS `.pem` key | `chmod 400 ~/keys/mykey.pem` | Normal user |
| Connect to AWS EC2 | `ssh -i ~/keys/mykey.pem ec2-user@<ip>` | Normal user |
| Debug failed SSH login | `ssh -vvv user@host` | Normal user |
| Copy file to remote server | `scp file.txt user@host:/path/` | Normal user |
| Interactive file transfer | `sftp user@host` | Normal user |
| Local port forward (tunnel) | `ssh -N -L 15432:10.0.2.15:5432 bastion` | Normal user |
| Remove stale host fingerprint | `ssh-keygen -R <host-or-ip>` | Normal user |
| Validate `sshd` config | `sudo sshd -t` | `sudo` / `root` |
| Restart SSH (Ubuntu / Debian) | `sudo systemctl restart ssh` | `sudo` / `root` |
| Restart SSH (RHEL / Rocky) | `sudo systemctl restart sshd` | `sudo` / `root` |

### What to Remember for Real DevOps Work
1. **Always check the OS username first** (`ubuntu`, `ec2-user`, `rocky`, `admin`) before assuming an EC2 key is broken.
2. **Never close your active SSH session** until a new terminal confirms your `sshd_config` or firewall change actually works.
3. **Treat private keys like root passwords**: never commit them to Git, never `chmod 777` them, and never store them on jump servers.
