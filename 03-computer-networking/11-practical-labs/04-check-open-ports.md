# Lab 4: Check Open Ports with Nginx

### 1. Objective
In this lab, you will install and verify the Nginx web server on an Ubuntu AWS EC2 instance, then inspect active listening ports (`LISTEN`) and active network connections (`ESTABLISHED`) using `ss` and `curl`. By the end, you will understand how Linux services bind to TCP ports, why `sudo` reveals process details, and how to test local and remote port reachability safely.

---

### 2. Prerequisites
- An **Ubuntu AWS EC2 instance** (e.g., `t2.micro` or `t3.micro`) running and reachable via SSH from **Windows PowerShell**:
  ```powershell
  ssh -i "your-key.pem" ubuntu@<EC2_PUBLIC_IP>
  ```
- **AWS Security Group**:
  - Inbound rule allowing **SSH (TCP port 22)** from your IP (`My IP`) so you do not lose access.
  - *(Optional for remote browser/PowerShell testing)* Inbound rule allowing **HTTP (TCP port 80)** from your IP (`My IP`).
- **Ubuntu packages**: `apt` access to install `nginx` and `curl` (`iproute2`, which provides `ss`, is pre-installed on Ubuntu).

---

### 3. Commands / Configuration

Unless noted otherwise, run all commands inside your **SSH session on the Ubuntu EC2 instance** as the default `ubuntu` user. Each step explicitly notes whether `sudo` is required.

#### Step 1: Update the package index and install Nginx (and `curl`)
Requires **`sudo`** (installing software modifies system directories):
```bash
sudo apt update
sudo apt install -y nginx curl
```
- `sudo apt update` refreshes the local list of available Ubuntu packages.
- `sudo apt install -y nginx curl` installs the Nginx web server and `curl` (a command-line HTTP client).

#### Step 2: Confirm Nginx is running
Runs as a **normal user** (`ubuntu`), no `sudo` needed for read-only status:
```bash
systemctl status nginx --no-pager
```
If Nginx is not `active (running)`, start and enable it using **`sudo`**:
```bash
sudo systemctl enable --now nginx
```
> [!IMPORTANT]
> Never stop `ssh` (`sshd`) or block TCP port 22 while testing services or firewalls on EC2, or you will lock yourself out of your remote session.

#### Step 3: Check listening (`LISTEN`) ports with `ss -tulnp`
Requires **`sudo`** to display the process name and PID (`-p`) for services owned by `root` or `www-data`:
```bash
sudo ss -tulnp
```
What the flags mean:
- `-t`: Show TCP sockets
- `-u`: Show UDP sockets
- `-l`: Show **listening** sockets (`LISTEN` state)
- `-n`: Show numeric ports and IP addresses (e.g., `:80` instead of `:http`)
- `-p`: Show the owning process name and PID

#### Step 4: Test Nginx locally with `curl`
Runs as a **normal user** (`ubuntu`):
```bash
curl -I http://localhost
```
- `-I` fetches only the HTTP response headers (e.g., `HTTP/1.1 200 OK`), proving Nginx is accepting connections on TCP port 80.

#### Step 5: Inspect `ESTABLISHED` sockets (active connections)
Because `-l` in `ss -tulnp` filters for *listening* sockets only, drop `-l` (or use `-a` for all sockets) to inspect active `ESTABLISHED` connections—such as your current Windows PowerShell SSH session on port 22.

Requires **`sudo`** to see process names for all connections:
```bash
sudo ss -tunp state established
```
To generate and observe an active HTTP `ESTABLISHED` connection alongside your SSH session, run a brief `curl` request with a slight rate/keep-alive or open a **second Windows PowerShell tab** (if you opened port 80 in your EC2 Security Group) and run:
```powershell
# Run in a Windows PowerShell window on your laptop (replace <EC2_PUBLIC_IP>)
curl.exe -I http://<EC2_PUBLIC_IP>
```
Or, directly inside your Ubuntu SSH session (normal user or `sudo`), you can inspect all TCP/UDP sockets (`LISTEN` and `ESTAB`) at once:
```bash
sudo ss -tunap
```
- `-a`: Show **all** sockets (both `LISTEN` and `ESTAB`).

*(Optional)* Check whether Ubuntu's host firewall (`ufw`) is enabled before modifying anything—requires **`sudo`**:
```bash
sudo ufw status
```
On default AWS Ubuntu AMIs, `ufw` is `inactive` because AWS Security Groups handle filtering at the network layer. **Do not** run `sudo ufw enable` unless you have first run `sudo ufw allow 22/tcp` (otherwise you risk locking yourself out of SSH).

#### Step 6: Cleanup (avoiding unwanted open ports and AWS charges)
When you finish the lab, clean up what you created:

1. **Stop and remove Nginx on the EC2 instance** (requires **`sudo`**) if you do not plan to keep a web server running:
   ```bash
   sudo systemctl stop nginx
   sudo apt remove -y nginx
   sudo apt autoremove -y
   ```
   Verify port 80 is no longer listening (**`sudo`**):
   ```bash
   sudo ss -tulnp | grep :80 || echo "Port 80 is closed"
   ```
2. **Exit the SSH session** (normal user):
   ```bash
   exit
   ```
3. **In the AWS Management Console**:
   - Remove the inbound **HTTP (port 80)** rule from your EC2 Security Group if you added it for this lab.
   - **Stop** or **Terminate** the EC2 instance if you are done practicing so you do not incur ongoing AWS EC2 or EBS charges.

---

### 4. Expected Output

> [!NOTE]
> The outputs below are **illustrative sample outputs**. Your exact IP addresses, PIDs, package versions, and timestamps will differ.

**Sample Output — `systemctl status nginx --no-pager`:**
```text
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Sun 2026-12-13 04:10:12 UTC; 1min 5s ago
       Docs: man:nginx(8)
   Main PID: 1842 (nginx)
      Tasks: 3 (limit: 1130)
     Memory: 3.4M (peak: 3.8M)
        CPU: 28ms
     CGroup: /system.slice/nginx.service
             ├─1842 "nginx: master process /usr/sbin/nginx -g daemon on; master_process on;"
             ├─1843 "nginx: worker process"
             └─1844 "nginx: worker process"
```

**Sample Output — `sudo ss -tulnp`:**
```text
Netid  State   Recv-Q  Send-Q   Local Address:Port     Peer Address:Port  Process
udp    UNCONN  0       0        127.0.0.53%lo:53            0.0.0.0:*      users:(("systemd-resolve",pid=512,fd=14))
udp    UNCONN  0       0        172.31.18.42%ens5:68        0.0.0.0:*      users:(("systemd-network",pid=498,fd=16))
tcp    LISTEN  0       511            0.0.0.0:80            0.0.0.0:*      users:(("nginx",pid=1844,fd=6),("nginx",pid=1843,fd=6),("nginx",pid=1842,fd=6))
tcp    LISTEN  0       4096     127.0.0.53%lo:53            0.0.0.0:*      users:(("systemd-resolve",pid=512,fd=15))
tcp    LISTEN  0       511               [::]:80               [::]:*      users:(("nginx",pid=1844,fd=7),("nginx",pid=1843,fd=7),("nginx",pid=1842,fd=7))
tcp    LISTEN  0       4096                 *:22                  *:*      users:(("sshd",pid=915,fd=3))
```

**Sample Output — `curl -I http://localhost`:**
```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Sun, 13 Dec 2026 04:12:05 GMT
Content-Type: text/html
Content-Length: 615
Last-Modified: Sun, 13 Dec 2026 04:10:10 GMT
Connection: keep-alive
ETag: "675b..."
Accept-Ranges: bytes
```

**Sample Output — `sudo ss -tunp state established`:**
```text
Netid  Recv-Q  Send-Q   Local Address:Port   Peer Address:Port   Process
tcp    0       36       172.31.18.42:22      203.0.113.25:54312  users:(("sshd",pid=1620,fd=4),("sshd",pid=1588,fd=4))
```

---

### 5. Explanation

- **`Netid` (`tcp` / `udp`)**: Shows the transport protocol. Web traffic (`nginx`, port `80`) and `ssh` (`sshd`, port `22`) use `tcp`. DNS (`systemd-resolve`, port `53`) and DHCP (`68`) use `udp` (and `tcp` for larger DNS queries).
- **`State` (`LISTEN` vs. `ESTAB` / `UNCONN`)**:
  - `LISTEN`: A TCP socket is waiting for incoming connections (e.g., `nginx` waiting on port `80`, `sshd` waiting on port `22`).
  - `ESTAB` (when inspecting established sockets): An active, connected TCP session—such as your Windows PowerShell SSH client (`203.0.113.25:54312`) connected to your EC2 private IP on port `22`.
  - `UNCONN`: Typical for UDP sockets, which are connectionless.
- **`Local Address:Port`**:
  - `0.0.0.0:80` and `[::]:80` mean Nginx is listening on **all IPv4 and IPv6 interfaces** on port `80`.
  - `127.0.0.53%lo:53` means the service only listens on the local loopback address (`127.0.0.53`) and is **not** reachable from outside the EC2 instance.
  - `172.31.18.42:22` is your EC2 instance's private VPC IP address (AWS EC2 instances see their private IP on the network interface `ens5`, while AWS maps your public IP externally).
- **`Peer Address:Port`**:
  - `0.0.0.0:*` or `*:*` on a `LISTEN` socket means it accepts connections from any remote IP and port (before AWS Security Groups or firewalls filter them).
  - `203.0.113.25:54312` on an `ESTAB` socket shows the remote client's IP address and ephemeral source port.
- **`Process` (`users:(("nginx",pid=1842,fd=6))`)**:
  - Shows the program name (`nginx`, `sshd`) and Process ID (`pid`). Without `sudo`, `ss -tulnp` hides this column for processes owned by other users such as `root` or `www-data`.

---

### 6. Troubleshooting Tips

1. **`ss -tulnp` shows blank `Process` column for port `80` or `22`**
   - **Cause**: You ran `ss -tulnp` as `ubuntu` without `sudo`. Normal users can only see PIDs for processes they own.
   - **Fix**: Run `sudo ss -tulnp`.

2. **`curl -I http://localhost` returns `curl: (7) Failed to connect to localhost port 80: Connection refused`**
   - **Cause**: Nginx is stopped or failed to start.
   - **Fix**: Check `systemctl status nginx --no-pager` and start it with `sudo systemctl start nginx`. If another web server (such as Apache) already holds port 80, `sudo ss -tulnp` will reveal which process owns `:80`.

3. **`curl -I http://localhost` works on EC2, but `curl.exe -I http://<EC2_PUBLIC_IP>` from Windows PowerShell times out**
   - **Cause**: The service is listening inside Ubuntu (`0.0.0.0:80`), so the traffic is being blocked outside the OS—almost always by the **AWS EC2 Security Group** missing an inbound rule for TCP port 80 (or by an active `ufw` firewall).
   - **Fix**: In the AWS EC2 Console, select your instance's **Security Group** -> **Edit inbound rules** -> Add **HTTP (TCP 80)** from **My IP**. Also check `sudo ufw status`; if active, allow HTTP safely with `sudo ufw allow 80/tcp` (and confirm `22/tcp` is allowed).

4. **`sudo apt install -y nginx` fails with `Unable to locate package nginx` or connection errors**
   - **Cause**: The local `apt` cache has not been updated yet, or the EC2 instance has no outbound internet route / DNS access.
   - **Fix**: Run `sudo apt update` first, then retry `sudo apt install -y nginx`. If `apt update` hangs, verify your EC2 subnet has a route to an Internet Gateway (`0.0.0.0/0 -> igw-...`) and that outbound Security Group rules allow HTTP/HTTPS (`80`/`443`).

---

### 7. What I Learned
- How to install, check, start, and cleanly remove **Nginx** on Ubuntu using `apt` and `systemctl`.
- How to inspect open **`LISTEN`** TCP/UDP ports with `sudo ss -tulnp` and why `sudo` is needed to see owning process names and PIDs.
- How to distinguish **`LISTEN`** sockets from active **`ESTABLISHED`** connections using `sudo ss -tunp state established` and `sudo ss -tunap`.
- How to verify local service reachability with `curl -I http://localhost` and isolate OS-level port binding from AWS Security Group rules when remote connections time out.
