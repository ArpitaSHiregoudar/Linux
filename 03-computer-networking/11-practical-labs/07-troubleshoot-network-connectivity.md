# Lab 7: Troubleshoot Network Connectivity Step by Step

### 1. Objective
Learn a structured, step-by-step workflow to diagnose why a network service appears unreachable on an Ubuntu AWS EC2 instance. By the end of this lab, you will be able to isolate routing, DNS, socket binding, host firewall, and application-layer issues using `ping`, `ip route`, `dig`, `ss`, `ufw`, and `curl`.

### 2. Prerequisites
- **Windows Laptop with PowerShell**: Connect to your running Ubuntu EC2 instance via SSH:
  ```powershell
  ssh -i "your-key.pem" ubuntu@<EC2_PUBLIC_IP>
  ```
- **AWS Resources**:
  - One running Ubuntu 22.04 LTS or 24.04 LTS EC2 instance (t2.micro / t3.micro Free Tier eligible).
  - EC2 Security Group allowing inbound **SSH (TCP port 22)** from **My IP** (your Windows laptop's public IP).
- **Packages on Ubuntu** (most are pre-installed; install any missing tools with `sudo`):
  - `iputils-ping` (`ping`), `iproute2` (`ip route`, `ss`), `ufw`, `curl`, `python3`, and `dnsutils` (`dig`).
  - Run as `sudo`:
    ```bash
    sudo apt update && sudo apt install -y iputils-ping iproute2 dnsutils ufw curl python3
    ```

### 3. Commands / Configuration

> **CRITICAL SAFETY WARNING (Avoid SSH Lockout):**
> Never enable `ufw` (`sudo ufw enable`) until you have **explicitly allowed SSH (port 22)** with `sudo ufw allow OpenSSH` or `sudo ufw allow 22/tcp`. Enabling UFW without allowing port 22 will immediately drop your PowerShell SSH session and block you from reconnecting.

#### Step 1: Simulate an Unreachable Service Safely
In this step, you will intentionally create a common misconfiguration: a web server listening only on loopback (`127.0.0.1`) while a host firewall (`ufw`) also restricts inbound port `8080`.

1. **Check current UFW status** (requires `sudo`):
   ```bash
   sudo ufw status verbose
   ```
   *What it does*: Shows whether the host firewall is `inactive` or `active`, and lists existing rules so you know your starting state before making changes.

2. **Safely allow SSH and enable UFW** (requires `sudo`):
   ```bash
   sudo ufw allow 22/tcp
   sudo ufw --force enable
   ```
   *What it does*: Explicitly permits inbound SSH on port `22/tcp` first so your PowerShell session stays safe, then enables UFW with its default policy (`deny incoming`, `allow outgoing`).

3. **Find your EC2 instance's private IP address** (runs as a **normal user**):
   ```bash
   hostname -I
   ```
   *What it does*: Prints the instance's private IPv4 address (for example, `172.31.25.10`), which we will refer to as `<EC2_PRIVATE_IP>`.

4. **Start a test web server bound only to `127.0.0.1`** (runs as a **normal user**):
   ```bash
   nohup python3 -m http.server 8080 --bind 127.0.0.1 >/tmp/lab7-http.log 2>&1 &
   ```
   *What it does*: Launches a harmless Python HTTP server on port `8080` in the background, but restricts it to `127.0.0.1` (loopback only). This simulates a very common production bug where an app only listens locally instead of on the network interface.

#### Step 2: Reproduce the Problem with `curl`
5. **Test reaching the service on the EC2 private IP** (runs as a **normal user**):
   ```bash
   curl -v --connect-timeout 5 http://<EC2_PRIVATE_IP>:8080
   ```
   *What it does*: Attempts an HTTP connection to `<EC2_PRIVATE_IP>:8080` with verbose output (`-v`) and a 5-second timeout. It will fail with `Connection refused`.

#### Step 3: Diagnose Layer by Layer (`ping`, `ip route`, `dig`, `ss`, `ufw`)
6. **Verify IP reachability with `ping`** (runs as a **normal user**):
   ```bash
   ping -c 3 <EC2_PRIVATE_IP>
   ping -c 3 1.1.1.1
   ```
   *What it does*: Sends 3 ICMP echo requests to your instance's private IP and to an external IP (`1.1.1.1`) to confirm local and outbound IP-layer connectivity are healthy.

7. **Inspect the routing table with `ip route`** (runs as a **normal user**):
   ```bash
   ip route
   ip route get 1.1.1.1
   ```
   *What it does*: Displays the kernel routing table (`default via ...` gateway and primary interface such as `ens5` or `eth0`) and confirms which route and source IP Linux uses to reach external destinations.

8. **Verify DNS resolution with `dig`** (runs as a **normal user**):
   ```bash
   dig example.com +noall +answer
   dig nonexistent-lab7-test.invalid +noall +comments
   ```
   *What it does*: Queries the configured DNS resolver for a real domain (`example.com`) to confirm DNS works (`NOERROR`), and contrasts it with an invalid domain to show what a DNS failure (`NXDOMAIN`) looks like.

9. **Inspect listening sockets with `ss`** (normal user works; `sudo` shows process names/PIDs for all users):
   ```bash
   sudo ss -tulpn | grep 8080
   ```
   *What it does*: Lists listening TCP/UDP sockets (`-tul`), port numbers without resolving names (`-n`), and owning processes (`-p`). Filtering for `8080` reveals whether anything is listening and on which IP address (`127.0.0.1` vs `0.0.0.0`).

10. **Check the host firewall rules with `ufw`** (requires `sudo`):
    ```bash
    sudo ufw status numbered
    ```
    *What it does*: Lists active firewall rules with rule numbers. You will see `22/tcp ALLOW` is present, while `8080/tcp` has no allow rule (meaning external traffic to port `8080` would be blocked by UFW's default deny incoming policy).

#### Step 4: Fix the Root Causes and Re-Verify
11. **Stop the misconfigured server and bind to all interfaces (`0.0.0.0`)** (runs as a **normal user**):
    ```bash
    pkill -f "http.server 8080"
    nohup python3 -m http.server 8080 --bind 0.0.0.0 >/tmp/lab7-http.log 2>&1 &
    ```
    *What it does*: Stops the `127.0.0.1`-only Python process and restarts it bound to `0.0.0.0` (all network interfaces).

12. **Allow port `8080/tcp` in UFW** (requires `sudo`):
    ```bash
    sudo ufw allow 8080/tcp
    sudo ufw status numbered
    ```
    *What it does*: Permits incoming TCP traffic on port `8080` through the Ubuntu firewall without affecting SSH on port `22`.

13. **Verify the fix with `ss` and `curl`** (runs as a **normal user**, or `sudo` for `ss -p`):
    ```bash
    sudo ss -tulpn | grep 8080
    curl -i http://<EC2_PRIVATE_IP>:8080
    ```
    *What it does*: Confirms Python is now listening on `0.0.0.0:8080` and verifies that `curl` receives an `HTTP/1.0 200 OK` response.

#### Step 5: Cleanup (Important to Keep Your System Clean and Avoid AWS Charges)
14. **Stop the test HTTP server and delete temporary log file** (runs as a **normal user**):
    ```bash
    pkill -f "http.server 8080"
    rm -f /tmp/lab7-http.log
    ```
    *What it does*: Terminates the background Python web server and cleans up `/tmp/lab7-http.log`.

15. **Remove the temporary UFW rule (and disable UFW if it was inactive initially)** (requires `sudo`):
    ```bash
    sudo ufw delete allow 8080/tcp
    sudo ufw disable
    ```
    > **Note**: Only run `sudo ufw disable` if UFW was `inactive` in Step 1. If you choose to keep UFW enabled, verify `22/tcp` remains `ALLOW` before closing your SSH session.

16. **Clean up AWS resources** (in AWS Console, if you launched a temporary EC2 instance for this lab):
    - **Stop** or **Terminate** the EC2 instance when you are done practicing so you do not incur ongoing compute or Elastic IP charges.
    - Ensure you did **not** leave port `8080` open to `0.0.0.0/0` in your EC2 Security Group.

### 4. Expected Output

> **Note:** The outputs below are **illustrative sample output** from an Ubuntu 24.04 EC2 instance (`172.31.25.10`). Your IP addresses, interface names (e.g., `ens5` vs `eth0`), and PIDs will vary.

#### Sample Output: Initial Failing `curl` (Step 2)
```text
*   Trying 172.31.25.10:8080...
* connect to 172.31.25.10 port 8080 failed: Connection refused
* Failed to connect to 172.31.25.10 port 8080 after 0 ms: Couldn't connect to server
* Closing connection
curl: (7) Failed to connect to 172.31.25.10 port 8080 after 0 ms: Couldn't connect to server
```

#### Sample Output: `ping` (Step 3)
```text
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=53 time=1.42 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=53 time=1.39 ms
64 bytes from 1.1.1.1: icmp_seq=3 ttl=53 time=1.41 ms

--- 1.1.1.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 1.390/1.406/1.420/0.012 ms
```

#### Sample Output: `ip route` (Step 3)
```text
default via 172.31.16.1 dev ens5 proto dhcp src 172.31.25.10 metric 100
172.31.16.0/20 dev ens5 proto kernel scope link src 172.31.25.10 metric 100
172.31.16.1 dev ens5 proto dhcp scope link src 172.31.25.10 metric 100
```

#### Sample Output: `dig` (Step 3)
```text
; <<>> DiG 9.18.28-0ubuntu0.24.04.1-Ubuntu <<>> example.com +noall +answer
;; global options: +cmd
example.com.            300     IN      A       93.184.215.14
```

#### Sample Output: `ss` Before Fix (Step 3)
```text
tcp   LISTEN 0      5          127.0.0.1:8080       0.0.0.0:*    users:(("python3",pid=4128,fd=3))
```

#### Sample Output: `ufw status numbered` Before and After Adding Rule (Steps 3 & 4)
Before adding `8080/tcp`:
```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere
[ 2] 22/tcp (v6)                ALLOW IN    Anywhere (v6)
```

After adding `8080/tcp`:
```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere
[ 2] 8080/tcp                   ALLOW IN    Anywhere
[ 3] 22/tcp (v6)                ALLOW IN    Anywhere (v6)
[ 4] 8080/tcp (v6)              ALLOW IN    Anywhere (v6)
```

#### Sample Output: `ss` and `curl` After Fix (Step 4)
```text
tcp   LISTEN 0      5            0.0.0.0:8080       0.0.0.0:*    users:(("python3",pid=4295,fd=3))
```
```text
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.12.3
Date: Sun, 13 Dec 2026 04:10:00 GMT
Content-type: text/html; charset=utf-8
Content-Length: 412

<!DOCTYPE HTML>
<html lang="en">
...
```

### 5. Explanation

- **`curl -v` (`Connection refused` vs `timed out`)**:
  - `Connection refused` means packets reached the host and a TCP `RST` came back immediately—nothing is listening on that IP/port combination.
  - A timeout (`Connection timed out`) usually points to a firewall (`ufw` or AWS Security Group) silently dropping packets, or a broken route.
- **`ping` (`0% packet loss`, `time=1.41 ms`)**:
  - Confirms Layer 3 IP connectivity and low round-trip latency (`rtt`). If `ping` works, your network cable/virtual NIC and basic IP path are healthy.
- **`ip route` (`default via 172.31.16.1 dev ens5 ... src 172.31.25.10`)**:
  - `default via 172.31.16.1` is your VPC subnet router (default gateway) used for internet-bound traffic.
  - `dev ens5` is your EC2 virtual network interface, and `src 172.31.25.10` is your instance's primary private IP.
- **`dig` (`example.com. 300 IN A 93.184.215.14`)**:
  - `IN A` shows the domain successfully resolved to an IPv4 address with a TTL of `300` seconds. Seeing `status: NXDOMAIN` instead indicates a nonexistent domain or wrong DNS record.
- **`ss -tulpn` (`127.0.0.1:8080` vs `0.0.0.0:8080`)**:
  - `LISTEN` confirms the process is running and accepting connections.
  - `127.0.0.1:8080` (Local Address column) means the server **only** accepts traffic from `localhost` on the same machine, rejecting requests sent to `172.31.25.10:8080`.
  - `0.0.0.0:8080` means it listens on **all** IPv4 interfaces, including `172.31.25.10`.
  - `users:(("python3",pid=4295,fd=3))` identifies the exact process and PID owning the port.
- **`ufw status numbered`**:
  - Shows host-level firewall rules enforced by Ubuntu. Even when an app listens on `0.0.0.0:8080`, external hosts (like your Windows laptop) cannot reach port `8080` unless both **UFW** and the **AWS EC2 Security Group** allow it.

### 6. Troubleshooting Tips

1. **`curl: (7) Failed to connect ... Connection refused` even after restarting Python**
   - **Cause**: The old `127.0.0.1:8080` process was still running, so the new `0.0.0.0:8080` command failed with `Address already in use`.
   - **Fix**: Check `/tmp/lab7-http.log`, run `sudo ss -tulpn | grep 8080` to find the existing `pid`, stop it with `pkill -f "http.server 8080"`, then start the `0.0.0.0` server again.

2. **`dig: command not found`**
   - **Cause**: The `dnsutils` package is not installed on minimal Ubuntu images.
   - **Fix**: Run `sudo apt update && sudo apt install -y dnsutils` and re-run `dig`.

3. **Timeout when trying `curl http://<EC2_PUBLIC_IP>:8080` from Windows PowerShell**
   - **Cause**: On AWS EC2, inbound traffic from the internet must be allowed in **two** places: Ubuntu's `ufw` **and** the **AWS EC2 Security Group** attached to the instance.
   - **Fix**: Either keep testing safely from inside the EC2 SSH session using `<EC2_PRIVATE_IP>`, or temporarily add an inbound rule in the AWS Console for Custom TCP `8080` with source **My IP** (and delete that Security Group rule during cleanup).

4. **Accidentally locked out of SSH after enabling `ufw`**
   - **Cause**: `sudo ufw enable` was run before `sudo ufw allow 22/tcp`.
   - **Fix**: Do not panic—in the AWS EC2 Console, use **EC2 Instance Connect** or **AWS Systems Manager Session Manager** (if configured), or stop the instance, attach its root volume to a rescue instance to edit `/etc/ufw/ufw.conf` (`ENABLED=no`), and reattach it. Always run `sudo ufw allow 22/tcp` first to prevent this.

### 7. What I Learned
- How to isolate network failures systematically from Layer 3/4 upward using `ping`, `ip route`, `dig`, `ss`, `ufw`, and `curl`.
- The difference between `Connection refused` (nothing listening on that IP:port) and a connection timeout (packets dropped by a firewall or routing issue).
- Why an application bound to `127.0.0.1` works locally on `localhost` but fails on the EC2 private or public IP—and how `ss -tulpn` reveals this immediately.
- How to safely configure `ufw` on a remote EC2 instance by always permitting SSH (`22/tcp`) before enabling the firewall.
- Why AWS EC2 connectivity depends on both OS-level rules (`ufw` and socket bind address) and cloud-level rules (AWS Security Groups).
