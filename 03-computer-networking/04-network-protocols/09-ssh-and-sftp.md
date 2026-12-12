# SSH and SFTP

### 1. What is it?
**SSH (Secure Shell)** is a cryptographic network protocol that lets you securely log into and run commands on a remote machine over an encrypted connection on **TCP port 22**. **SFTP (SSH File Transfer Protocol)** is a secure file transfer protocol that runs inside that same encrypted SSH tunnel on port 22 to upload, download, and manage remote files safely.

### 2. Why is it needed?
* **Replaces insecure plaintext protocols:** Older protocols like Telnet and FTP sent usernames, passwords, and commands in readable text, making them easy to intercept on public networks.
* **Encrypts all traffic end-to-end:** Prevents eavesdropping, credential theft, and tampering (Man-in-the-Middle attacks) over the internet.
* **Eliminates weak password logins:** Supports cryptographic key pairs (**public/private keys**), which are far harder to brute-force than passwords.
* **Single port for both shell and files:** Using port 22 for both SSH and SFTP keeps firewall rules simple compared to older FTP setups that require multiple ports.
* **Standard remote access in the cloud:** Cloud servers (like AWS EC2 Ubuntu instances) have no physical monitor or keyboard attached, so SSH/SFTP is the primary way to manage them.

### 3. How does it work?
1. **TCP connection:** Your client (e.g., Windows PowerShell) opens a TCP connection to the server's IP address on **port 22**, where the `sshd` (SSH daemon) service is listening.
2. **Version & algorithm negotiation:** Client and server agree on the SSH protocol version (SSH-2) and encryption algorithms.
3. **Server identity verification:** The server sends its **host public key**. On first connect, your client asks you to trust the fingerprint and saves it in `~/.ssh/known_hosts` to detect future spoofing.
4. **Encrypted tunnel setup:** Both sides perform a key exchange (such as Diffie-Hellman) to create a shared **session key** so all further traffic is encrypted.
5. **User authentication:** Using **key-based authentication**, the server checks if your public key is listed in `~/.ssh/authorized_keys`, sends a random challenge, and your client signs it with your local **private key** (which never leaves your laptop).
6. **Session starts:** Once verified, SSH opens an interactive remote shell, or SFTP starts a secure file-transfer subsystem inside the same encrypted tunnel.

### 4. Real-world example
Think of SSH like a **locked armored courier van with a unique physical key**. Anyone watching the highway (the internet) sees the van moving, but cannot see what is inside. Only someone holding the matching private key at the destination can open the lock and prove who they are—no password shouted across the street required.

### 5. Technical example
Connecting from a **Windows PowerShell** client to an **Ubuntu AWS EC2** instance using key-based authentication on port 22:

```text
+---------------------------+     TCP Port 22 (Encrypted)     +-------------------------------+
|  Windows Laptop           | ==============================> |  AWS EC2 (Ubuntu 22.04/24.04) |
|  PowerShell (ssh / sftp)  |                                 |  sshd listening on :22        |
|  Key: C:\Users\you\.ssh\  |  Challenge signed locally with  |  Public key stored in:        |
|       ec2-key.pem         |  private key (never sent!)      |  /home/ubuntu/.ssh/           |
|                           |                                 |  authorized_keys              |
+---------------------------+                                 +-------------------------------+
```

**1) Connect via SSH from Windows PowerShell** (`sudo` is not needed):
```powershell
ssh -i "$env:USERPROFILE\.ssh\ec2-key.pem" ubuntu@203.0.113.25
```

**Sample Output (illustrative):**
```text
The authenticity of host '203.0.113.25 (203.0.113.25)' can't be established.
ED25519 key fingerprint is SHA256:xYzAbC1234567890ExampleFingerprintValue.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '203.0.113.25' (ED25519) to the list of known hosts.
Welcome to Ubuntu 24.04.1 LTS (GNU/Linux 6.8.0-1015-aws x86_64)

ubuntu@ip-10-0-1-42:~$
```
* **Important parts of the output:**
  * `ED25519 key fingerprint`: Identifies the EC2 server; typing `yes` saves it in `known_hosts` on your Windows machine.
  * `ubuntu@ip-10-0-1-42:~$`: Confirms you are authenticated as the `ubuntu` user inside the EC2 instance's private VPC IP (`10.0.1.42`).

**2) Verify the SSH service on the Ubuntu EC2 instance** (`sudo` is not required just to view status, though `sudo` is needed to restart `ssh` or edit `/etc/ssh/sshd_config`):
```bash
systemctl status ssh
```

**Sample Output (illustrative):**
```text
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled; preset: enabled)
     Active: active (running) since Sun 2026-12-13 03:40:12 UTC; 22min ago
       Docs: man:sshd(8)
   Main PID: 1042 (sshd)
```
* **Important parts of the output:** `Active: active (running)` confirms the SSH server (`sshd`) is running, and `enabled` means it starts automatically on reboot.

**3) Upload a local config file using SFTP from Windows PowerShell** (`sudo` is not needed):
```powershell
sftp -i "$env:USERPROFILE\.ssh\ec2-key.pem" ubuntu@203.0.113.25
```

**Sample Output (illustrative):**
```text
Connected to 203.0.113.25.
sftp> put C:\projects\nginx\app.conf /home/ubuntu/app.conf
Uploading C:\projects\nginx\app.conf to /home/ubuntu/app.conf
app.conf                                      100%  512     18.4KB/s   00:00
sftp> ls -l /home/ubuntu/app.conf
-rw-r--r--    1 ubuntu   ubuntu        512 Dec 13 04:01 app.conf
sftp> exit
```
* **Important parts of the output:** `put` uploads from Windows to EC2 (`get` downloads from EC2 to Windows), and `100% 512` confirms the entire file transferred over the encrypted port 22 tunnel.

### 6. Important points
* **Strict key file permissions:** SSH refuses to use a private key if other users can read it. On Linux/macOS run `chmod 400 ec2-key.pem`; on Windows, restrict file permissions via Properties > Security (disable inheritance and keep only your user) if you see `UNPROTECTED PRIVATE KEY FILE!`.
* **Never share your private key:** Only the **public key** (`~/.ssh/authorized_keys` or AWS Key Pairs) goes onto servers; the `.pem` or `id_ed25519` private key stays strictly on your machine.
* **SSH config simplifies commands:** Store host aliases, usernames, and key paths in `~/.ssh/config` so you can simply type `ssh my-ec2`.
* **SFTP vs. SCP:** Both run over SSH on port 22, but **SFTP** is interactive, supports directory listing (`ls`), resuming transfers, and removing files, whereas **SCP** is mainly for quick one-line copies.

| Feature | Telnet / FTP | SSH / SFTP |
| :--- | :--- | :--- |
| **Default Port** | 23 (Telnet) / 21 (FTP) | **22** (both SSH and SFTP) |
| **Encryption** | None (plaintext) | **Full end-to-end encryption** |
| **Authentication** | Username & password | **Key pairs (recommended)** or password |
| **Production Use** | Deprecated / insecure | **Industry standard** |

### 7. DevOps relevance
* **AWS EC2 & VPC access:** Every Linux EC2 launch asks for an SSH key pair; AWS Security Groups must explicitly allow inbound **TCP port 22** (ideally restricted to your IP or a Bastion/VPN, never `0.0.0.0/0` in production).
* **Linux administration & Nginx:** Engineers SSH in to inspect logs (`/var/log/nginx/error.log`), reload services (`sudo systemctl reload nginx`), and upload configs via SFTP.
* **CI/CD pipelines (GitHub Actions):** Deployment workflows store an SSH deploy key in GitHub Secrets to copy build artifacts over SFTP/SCP and trigger `docker compose up -d` on remote servers, or use SSH keys to pull private Git repositories.
* **Bastion hosts & SSH tunneling:** In private AWS VPC subnets without public IPs, engineers SSH through a Bastion host (Jump Box) or use SSH port forwarding (`ssh -L`) to reach internal databases and Kubernetes control nodes securely.

### 8. Quick revision
* **Port & encryption:** Both **SSH** (remote shell) and **SFTP** (file transfer) operate over an encrypted **TCP port 22** tunnel.
* **Key-based auth:** Your **private key** stays on your laptop; your **public key** lives in `/home/<user>/.ssh/authorized_keys` on the server.
* **Host verification:** `~/.ssh/known_hosts` stores server fingerprints to prevent Man-in-the-Middle attacks.
* **Key permissions:** Keep private keys locked down (`chmod 400` on Linux, single-user NTFS permissions on Windows), or SSH will reject them.
* **SFTP essentials:** Use `put` to upload, `get` to download, and `exit` to close the session.
