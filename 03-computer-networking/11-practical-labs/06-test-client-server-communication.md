# Lab 6: Test Client-Server Communication

### 1. Objective
Launch a lightweight web server on your Ubuntu EC2 instance using both Python's built-in HTTP server (`python3 -m http.server`) and Nginx, then configure AWS Security Group inbound rules to safely allow HTTP traffic from your Windows laptop. Verify end-to-end client-server communication from Windows PowerShell (`curl.exe` / `Invoke-WebRequest`) and a web browser.

---

### 2. Prerequisites
- An Ubuntu AWS EC2 instance running and reachable via SSH from Windows PowerShell:
  ```powershell
  ssh -i "your-key.pem" ubuntu@<EC2_PUBLIC_IP>
  ```
- Access to the **AWS Management Console** with permissions to view and edit your EC2 instance's **Security Group** inbound rules.
- Your EC2 instance's **Public IPv4 address** (found in the AWS EC2 Console under **Instances** -> **Details**).
- `python3` installed on Ubuntu (pre-installed on standard Ubuntu AMIs) and `apt` access to install `nginx`.
- A Windows laptop with **Windows PowerShell** (includes `curl.exe` and `Invoke-WebRequest`) and any web browser (Edge, Chrome, Firefox).

---

### 3. Commands / Configuration

> [!WARNING]
> **Avoid SSH Lockout (Port 22):** When editing your AWS Security Group, **never delete or modify your existing SSH (TCP port 22) inbound rule**. Only *add* new rules for ports `8000` and `80`, and restrict the source to **My IP** whenever possible.

#### Step 1: Connect to EC2 from Windows PowerShell
Run on **Windows PowerShell** (normal Windows user):

```powershell
ssh -i "your-key.pem" ubuntu@<EC2_PUBLIC_IP>
```
- Connects you to the Ubuntu EC2 instance as the `ubuntu` user.

#### Step 2: Create a Sample Web Page on EC2
Run on **EC2 SSH session** (normal user `ubuntu` — no `sudo` needed):

```bash
mkdir -p ~/web-lab
cat <<'EOF' > ~/web-lab/index.html
<!DOCTYPE html>
<html>
<head><title>EC2 Lab 6</title></head>
<body>
  <h1>Hello from Ubuntu EC2!</h1>
  <p>Client-server communication is working.</p>
</body>
</html>
EOF
```
- `mkdir -p ~/web-lab`: Creates a safe working directory in your home folder.
- `cat <<'EOF' > ~/web-lab/index.html`: Writes a simple HTML page so your server returns readable content instead of just a directory listing.

#### Step 3: Start a Temporary HTTP Server with Python
Run on **EC2 SSH session** (normal user `ubuntu` — no `sudo` needed because port `8000` is an unprivileged port above `1024`):

```bash
cd ~/web-lab
python3 -m http.server 8000 --bind 0.0.0.0
```
- `python3 -m http.server 8000`: Starts an HTTP server serving files from `~/web-lab` on TCP port `8000`.
- `--bind 0.0.0.0`: Explicitly listens on all network interfaces so external clients (your Windows laptop) can reach it, not just `127.0.0.1`.
- Leave this terminal open while testing! Press `Ctrl + C` later when you want to stop it.

*(Optional local check)* If you open a **second** PowerShell SSH session to EC2 (normal user `ubuntu`), you can verify the server responds locally before touching AWS firewall rules:
```bash
curl -i http://127.0.0.1:8000
```

#### Step 4: Allow Port 8000 in the AWS EC2 Security Group
Perform in the **AWS Management Console** (browser on Windows):

1. Open **EC2** -> **Instances** and select your Ubuntu instance.
2. Click the **Security** tab and click the linked **Security group** name (e.g., `launch-wizard-1`).
3. Click **Edit inbound rules** -> **Add rule**:
   - **Type:** `Custom TCP`
   - **Port range:** `8000`
   - **Source:** `My IP` (automatically fills `<YOUR_LAPTOP_PUBLIC_IP>/32`, keeping the port private to you)
   - **Description:** `Lab 6 temporary Python HTTP server`
4. Verify your existing **SSH (port 22)** rule is still untouched, then click **Save rules**.

#### Step 5: Test from Windows PowerShell and Your Browser
Run on a **local Windows PowerShell window** (normal Windows user — *not* inside the SSH session):

```powershell
curl.exe -i http://<EC2_PUBLIC_IP>:8000
```
- Uses `curl.exe` (the real `curl` binary on Windows 10/11) instead of `curl` (which in Windows PowerShell is an alias for `Invoke-WebRequest` and uses different flags).
- `-i` prints both the HTTP response headers and the HTML body.

You can also test with PowerShell's native cmdlet:
```powershell
Invoke-WebRequest -Uri "http://<EC2_PUBLIC_IP>:8000" -UseBasicParsing
```
And in your **Windows web browser**, visit `http://<EC2_PUBLIC_IP>:8000` (be sure to include `http://`, not `https://`) to see the rendered page. Look back at your EC2 SSH terminal—you will see live `GET / HTTP/1.1` access logs printed in real time.

When done testing Python's server, return to the EC2 SSH session and press `Ctrl + C` to stop it.

#### Step 6: Install, Start, and Test Nginx (Port 80)
Unlike `python3 -m http.server`, **Nginx** runs as a background system service (`systemd`) and uses privileged port `80`.

1. **Install and check Nginx on EC2** (requires `sudo` because it installs system packages and binds to port `80`):
   ```bash
   sudo apt update
   sudo apt install -y nginx
   sudo systemctl status nginx --no-pager
   ```
2. **Verify Nginx is listening on port 80** (normal user `ubuntu` — or `sudo ss -tlnp` if you want to see the process name `nginx` owned by root):
   ```bash
   sudo ss -tlnp | grep :80
   ```
3. **Allow Port 80 in the AWS Security Group** (AWS Management Console):
   - Edit inbound rules on the same Security Group -> **Add rule**:
     - **Type:** `HTTP` (automatically sets TCP port `80`)
     - **Source:** `My IP`
     - **Description:** `Lab 6 Nginx HTTP`
   - Click **Save rules** (again, **do not remove port 22**).
4. **Test Nginx from Windows PowerShell** (local Windows PowerShell, normal user):
   ```powershell
   curl.exe -i http://<EC2_PUBLIC_IP>
   ```
   You can also open `http://<EC2_PUBLIC_IP>` in your Windows web browser to view the **"Welcome to nginx!"** page.

#### Step 7: Cleanup (Prevent Unwanted Exposure and AWS Charges)
Perform these steps once you finish the lab:

1. **Stop and remove Nginx on EC2** (requires `sudo`) and delete your temporary test folder (normal user `ubuntu`):
   ```bash
   sudo systemctl stop nginx
   sudo systemctl disable nginx
   sudo apt remove -y nginx
   rm -rf ~/web-lab
   ```
   *(Optional)* Run `sudo apt autoremove -y` to clean up unused Nginx dependencies.
2. **Remove temporary Security Group rules** (AWS Management Console):
   - Go to **Security** -> your Security Group -> **Edit inbound rules**.
   - Delete only the two rules you added for this lab (**Custom TCP 8000** and **HTTP 80**).
   - **Keep your SSH (TCP 22) rule** so you can connect for future labs.
   - Click **Save rules**.
3. **Stop or terminate your EC2 instance** (AWS Management Console):
   - If you are done for the day, select your instance -> **Instance state** -> **Stop instance** (pauses EC2 compute billing; small EBS storage charges may still apply) or **Terminate instance** (permanently deletes the instance if no longer needed).

---

### 4. Expected Output

*(All outputs below are **illustrative sample outputs**; your exact IP addresses, timestamps, package versions, and byte counts will differ.)*

#### A. Starting `python3 -m http.server` on EC2 and Receiving a Request
```text
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
203.0.113.45 - - [13/Dec/2026 04:12:18] "GET / HTTP/1.1" 200 -
203.0.113.45 - - [13/Dec/2026 04:12:19] "GET /favicon.ico HTTP/1.1" 404 -
```

#### B. Testing Port 8000 from Windows PowerShell (`curl.exe -i`)
```text
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.12.3
Date: Sun, 13 Dec 2026 04:12:18 GMT
Content-type: text/html
Content-Length: 147
Last-Modified: Sun, 13 Dec 2026 04:10:05 GMT

<!DOCTYPE html>
<html>
<head><title>EC2 Lab 6</title></head>
<body>
  <h1>Hello from Ubuntu EC2!</h1>
  <p>Client-server communication is working.</p>
</body>
</html>
```

#### C. Checking Nginx Status and Listening Socket on EC2
```text
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Sun 2026-12-13 04:15:02 UTC; 12s ago
...
LISTEN 0      511          0.0.0.0:80         0.0.0.0:*    users:(("nginx",pid=2145,fd=6),("nginx",pid=2144,fd=6))
LISTEN 0      511             [::]:80            [::]:*    users:(("nginx",pid=2145,fd=7),("nginx",pid=2144,fd=7))
```

#### D. Testing Nginx from Windows PowerShell (`curl.exe -i`)
```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Sun, 13 Dec 2026 04:16:10 GMT
Content-Type: text/html
Content-Length: 615
Last-Modified: Sun, 13 Dec 2026 04:15:01 GMT
Connection: keep-alive
ETag: "675c12a5-267"
Accept-Ranges: bytes

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
```

---

### 5. Explanation

- **`Serving HTTP on 0.0.0.0 port 8000`:** `0.0.0.0` is a wildcard bind address meaning the server accepts connections on all IPv4 network interfaces on the EC2 instance (both loopback `127.0.0.1` and the instance's VPC network interface).
- **`203.0.113.45 - - [...] "GET / HTTP/1.1" 200 -`:**
  - `203.0.113.45`: The client IP address (your Windows laptop's public IP) reaching the server.
  - `"GET / HTTP/1.1"`: The HTTP request method (`GET`) and path (`/`) sent by your client.
  - `200`: HTTP status code meaning **OK** (success). A `404` on `/favicon.ico` is normal when a browser automatically looks for a tab icon that you did not create.
- **`HTTP/1.0 200 OK` / `HTTP/1.1 200 OK`:** Confirms the TCP handshake succeeded and the server returned a valid HTTP response.
- **`Server:` header:** Identifies which server software answered (`SimpleHTTP/0.6 Python/...` vs. `nginx/... (Ubuntu)`), proving your traffic reached the intended process.
- **`Active: active (running)`:** In `systemctl status nginx`, confirms the Nginx daemon is running in the background and will keep serving even if you close a shell prompt.
- **`LISTEN ... 0.0.0.0:80` in `ss -tlnp`:** Confirms the kernel has an open TCP listening socket on port `80` owned by `nginx` (`pid=2145`), waiting for inbound connections.

---

### 6. Troubleshooting Tips

1. **Connection Timed Out (`curl: (28) Failed to connect ... Timed out` or browser hangs)**
   - **Cause:** Packets are being dropped by the AWS Security Group firewall, you used the EC2 **Private IPv4** (`172.31.x.x` / `10.x.x.x`) instead of the **Public IPv4**, or your laptop's public IP changed (e.g., switched Wi-Fi/VPN).
   - **Fix:** Confirm you are targeting `<EC2_PUBLIC_IP>` from the AWS Console, verify the Security Group inbound rule matches the exact port (`8000` or `80`), and click **My IP** again in **Edit inbound rules** if your public IP changed.

2. **Connection Refused (`curl: (7) Failed to connect to ... Connection refused`)**
   - **Cause:** Traffic reached the EC2 instance, but no process is listening on that port (for example, `python3 -m http.server` was stopped with `Ctrl + C`, your SSH session closed, or Nginx was stopped), or the server bound only to `127.0.0.1`.
   - **Fix:** Check what is listening on EC2 using `sudo ss -tlnp`. Restart `python3 -m http.server 8000 --bind 0.0.0.0` or `sudo systemctl start nginx`.

3. **PowerShell `curl -i` Fails with Parameter Errors or Prompts**
   - **Cause:** In Windows PowerShell 5.1, `curl` is a built-in alias for `Invoke-WebRequest`, which does not support flags like `-i` the same way GNU `curl` does.
   - **Fix:** Explicitly invoke `curl.exe -i http://<EC2_PUBLIC_IP>:8000`, or use PowerShell syntax: `Invoke-WebRequest -Uri "http://<EC2_PUBLIC_IP>:8000" -UseBasicParsing`.

4. **Browser Fails or Shows `ERR_CONNECTION_REFUSED` on Port 443**
   - **Cause:** Modern browsers often auto-upgrade bare IPs or URLs to `https://` (port `443`), which is neither running on your server nor allowed in your Security Group.
   - **Fix:** Explicitly type `http://` in the address bar (`http://<EC2_PUBLIC_IP>:8000` or `http://<EC2_PUBLIC_IP>`), or test first with `curl.exe -i http://...` in PowerShell.

---

### 7. What I Learned
- How to start both a foreground development HTTP server (`python3 -m http.server`) and a background production web server (`nginx`) on Ubuntu EC2.
- Why binding to `0.0.0.0` (all interfaces) is necessary for external client access, and how `sudo ss -tlnp` verifies listening TCP sockets.
- How AWS Security Group inbound rules control network reachability to specific ports (`8000` and `80`) while protecting SSH access on port `22`.
- How to test and inspect HTTP client-server headers and bodies from Windows PowerShell using `curl.exe` and `Invoke-WebRequest`.
- How to safely clean up temporary services, Security Group rules, and EC2 state to minimize exposure and avoid unnecessary AWS charges.
