# Lab 5: Configure UFW Firewall Safely on EC2

### 1. Objective
In this lab, you will learn how to safely configure Ubuntu's Uncomplicated Firewall (`ufw`) on an AWS EC2 instance without locking yourself out of your SSH session. You will allow SSH (port 22) before enabling the firewall, permit HTTP traffic (port 80) for a lightweight test web server, verify active rules, and safely delete or reset firewall rules.

---

### 2. Prerequisites
- An **Ubuntu AWS EC2 instance** (e.g., Ubuntu 22.04 LTS or 24.04 LTS) running in AWS (a Free Tier `t2.micro` or `t3.micro` instance is sufficient).
- **AWS Security Group** attached to the EC2 instance allowing inbound **SSH (TCP port 22)** from your IP address (and optionally **HTTP TCP port 80** if you want to test from your Windows browser).
- A **Windows laptop** with **PowerShell** and your EC2 private key file (`.pem`), connected to the instance via SSH:
  ```powershell
  ssh -i "C:\path\to\your-key.pem" ubuntu@<EC2_PUBLIC_IP>
  ```
- Basic familiarity with running commands in the Ubuntu terminal and using `sudo` (your default `ubuntu` user has `sudo` privileges).
- Packages used: `ufw` (pre-installed on standard Ubuntu EC2 images; we verify and install if missing) and `python3` (pre-installed, used briefly to test port 80 safely without installing extra web server packages).

---

### 3. Commands / Configuration

> [!CAUTION]
> **Critical Safety Rule — Never Enable UFW Before Allowing Port 22!**
> On an AWS EC2 instance, you do **not** have a physical keyboard or monitor attached. If you run `sudo ufw enable` while the default incoming policy is `deny` and port 22 (`ssh` / `22/tcp`) is not allowed, **your SSH connection may drop or block all new SSH logins**, locking you out of the server. Always add the SSH allow rule **first**, verify it, and only then enable UFW.

#### Step 1: Connect from Windows PowerShell and Confirm UFW Status
Run this on your **Windows PowerShell** terminal (normal Windows user):
```powershell
ssh -i "C:\path\to\your-key.pem" ubuntu@<EC2_PUBLIC_IP>
```
Once logged into your Ubuntu EC2 instance, check whether `ufw` is installed and inspect its current status.
- Runs with **`sudo`** (required to read firewall rules and kernel packet-filter state):
```bash
sudo ufw status verbose
```
If `ufw` is not installed (`ufw: command not found`), install it using **`sudo`**:
```bash
sudo apt update && sudo apt install -y ufw
```

#### Step 2: Set Safe Default Policies (Incoming Deny, Outgoing Allow)
Before turning the firewall on, explicitly define the baseline behavior: block unsolicited incoming connections while allowing the EC2 instance to make outbound requests (for `apt`, DNS, AWS APIs, etc.).
- Runs with **`sudo`**:
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

#### Step 3: Allow SSH (Port 22) FIRST
Add the rule permitting SSH traffic **before** enabling UFW. Using `22/tcp` (or `OpenSSH` / `ssh`) ensures your remote PowerShell connection remains permitted.
- Runs with **`sudo`**:
```bash
sudo ufw allow 22/tcp comment 'Allow SSH for remote management'
```
*(Tip: If you have a static home/office public IP such as `203.0.113.10`, an even stricter production pattern is `sudo ufw allow from 203.0.113.10 to any port 22 proto tcp`, though `22/tcp` is safer for beginners on dynamic ISP IPs.)*

Double-check queued rules before enabling UFW:
- Runs with **`sudo`**:
```bash
sudo ufw show added
```
Confirm that `ufw allow 22/tcp` appears in the output before proceeding to Step 4.

#### Step 4: Enable UFW Safely
Now that `22/tcp` is explicitly allowed, enable the firewall.
- Runs with **`sudo`**:
```bash
sudo ufw enable
```
When prompted with `Command may disrupt existing ssh connections. Proceed with operation (y|n)?`, verify once more that you already ran `sudo ufw allow 22/tcp`, then type `y` and press **Enter**.

> [!TIP]
> **Safe Verification Habit:** Keep your current PowerShell SSH window open as a safety net, open a **second** Windows PowerShell window, and test `ssh -i "C:\path\to\your-key.pem" ubuntu@<EC2_PUBLIC_IP>`. If the second session connects cleanly, your SSH rule works! Never close your working SSH session until a new test connection succeeds.

#### Step 5: Allow HTTP (Port 80) and Test Locally
Allow inbound HTTP traffic on TCP port 80:
- Runs with **`sudo`**:
```bash
sudo ufw allow 80/tcp comment 'Allow HTTP web traffic'
```

Verify the active firewall rules with rule numbers (needed for safe deletion later):
- Runs with **`sudo`**:
```bash
sudo ufw status numbered
```

*(Optional quick verification test)* Start a temporary Python HTTP server on port 80 to confirm the port accepts traffic, then stop it immediately afterward:
- Runs with **`sudo`** (ports below 1024 require elevated privileges):
```bash
sudo python3 -m http.server 80
```
From a **second** SSH session (or from your EC2 instance via `curl`), verify port 80 responds:
- Runs as a **normal user** (`ubuntu`):
```bash
curl -I http://localhost:80
```
*(If your AWS EC2 Security Group also allows inbound TCP port 80 from your IP, you can test `curl.exe -I http://<EC2_PUBLIC_IP>` from Windows PowerShell.)*

Return to the terminal running the Python server and press **`Ctrl + C`** to stop it cleanly.

#### Step 6: Safely Remove a Specific Rule (Without Affecting SSH)
Suppose you no longer want port 80 open. Always list rules with numbers first so you do **not** accidentally delete rule `[ 1 ]` (`22/tcp`).
- Runs with **`sudo`**:
```bash
sudo ufw status numbered
```
Identify the rule number for `80/tcp` (for example, rule `2` in IPv4 and/or rule `4` in IPv6, depending on your output). Delete the HTTP rule by number—**from highest rule number to lowest** if deleting multiple rules, because rule numbers shift up after each deletion:
- Runs with **`sudo`**:
```bash
sudo ufw delete 2
```
Or, even safer for beginners because it avoids rule-number mistakes, delete by exact rule specification:
- Runs with **`sudo`**:
```bash
sudo ufw delete allow 80/tcp
```
Verify that `22/tcp` is still intact and `80/tcp` is gone:
- Runs with **`sudo`**:
```bash
sudo ufw status numbered
```

#### Step 7: Safely Reset UFW Rules (When Starting Over)
> [!WARNING]
> **Destructive Command Warning (`ufw reset`):**
> `sudo ufw reset` deletes **all** UFW rules you added and **disables** the firewall (reverting UFW to its default inactive state). Do **not** run `ufw reset` if you expect the firewall to stay active, and if you re-enable UFW afterward, you **must** run `sudo ufw allow 22/tcp` again before `sudo ufw enable` or you will lock yourself out of SSH.

To practice a clean reset safely:
- Runs with **`sudo`**:
```bash
sudo ufw reset
```
Type `y` when prompted to confirm. Afterward, inspect the status to confirm UFW is inactive:
- Runs with **`sudo`**:
```bash
sudo ufw status verbose
```
If you want UFW active again after a reset, immediately re-add SSH first, then enable:
- Runs with **`sudo`**:
```bash
sudo ufw allow 22/tcp comment 'Allow SSH for remote management'
sudo ufw enable
```

#### Step 8: Cleanup (Avoid Unwanted AWS Charges & Leave Lab Clean)
1. **Ensure no test server is left running** on port 80 (verify with normal user or `sudo`):
   ```bash
   ss -tulpn | grep ':80'
   ```
   *(No output means nothing is listening on port 80.)*
2. **Keep or disable UFW** depending on whether this EC2 instance remains in use:
   - If keeping the EC2 instance running, leave UFW enabled with only `22/tcp` allowed (`sudo ufw status numbered`).
   - If you opened port 80 in your **AWS EC2 Security Group** for testing, remove that temporary inbound HTTP (port 80) rule in the AWS Console (**EC2 > Security Groups > Inbound rules**).
3. **Stop or Terminate the EC2 instance** in the AWS Management Console (**EC2 > Instances > Instance state > Stop instance** or **Terminate instance**) when you finish the lab so you do not incur ongoing compute or Elastic IP charges.

---

### 4. Expected Output

> [!NOTE]
> The outputs below are **illustrative sample outputs** showing what you should expect to see on a typical Ubuntu EC2 instance. Your IPv6 settings, exact timestamps, or rule numbering may vary slightly.

**Sample Output — Initial Check (`sudo ufw status verbose`)**
```text
Status: inactive
```

**Sample Output — Previewing Queued Rules Before Enabling (`sudo ufw show added`)**
```text
Added user rules (see 'ufw status' for running firewall):
ufw allow 22/tcp comment 'Allow SSH for remote management'
```

**Sample Output — Enabling UFW (`sudo ufw enable`)**
```text
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
```

**Sample Output — Verifying Numbered Rules After Adding Port 80 (`sudo ufw status numbered`)**
```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere                   # Allow SSH for remote management
[ 2] 80/tcp                     ALLOW IN    Anywhere                   # Allow HTTP web traffic
[ 3] 22/tcp (v6)                ALLOW IN    Anywhere (v6)              # Allow SSH for remote management
[ 4] 80/tcp (v6)                ALLOW IN    Anywhere (v6)              # Allow HTTP web traffic
```

**Sample Output — Deleting HTTP Rule Safely (`sudo ufw delete allow 80/tcp` and `sudo ufw status numbered`)**
```text
Rule deleted
Rule deleted (v6)
```
```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere                   # Allow SSH for remote management
[ 2] 22/tcp (v6)                ALLOW IN    Anywhere (v6)              # Allow SSH for remote management
```

**Sample Output — Resetting UFW (`sudo ufw reset` followed by `sudo ufw status verbose`)**
```text
Resetting all rules to installed defaults. Proceed with operation (y|n)? y
Backing up 'user.rules' to '/etc/ufw/user.rules.20261213_041500'
Backing up 'before.rules' to '/etc/ufw/before.rules.20261213_041500'
Backing up 'after.rules' to '/etc/ufw/after.rules.20261213_041500'
Backing up 'user6.rules' to '/etc/ufw/user6.rules.20261213_041500'
Backing up 'before6.rules' to '/etc/ufw/before6.rules.20261213_041500'
Backing up 'after6.rules' to '/etc/ufw/after6.rules.20261213_041500'
```
```text
Status: inactive
```

---

### 5. Explanation
Understanding each field in the UFW output helps you verify security quickly and spot mistakes before they cause outages:

- **`Status: inactive` vs `Status: active`**: Tells you whether UFW is currently enforcing packet-filtering rules in the Linux kernel (`iptables`/`nftables`). When `inactive`, rules you add are saved on disk but not enforced yet.
- **`Firewall is active and enabled on system startup`**: Confirms UFW is running now **and** registered as a systemd service so your firewall remains active after an EC2 reboot.
- **`[ 1]`, `[ 2]`, ...` (Rule Numbers)**: UFW evaluates rules top-to-bottom. Numbers let you target a specific rule with `sudo ufw delete <number>`. Notice that adding a single port creates **two** rules (IPv4 and `(v6)`) when IPv6 is enabled in `/etc/default/ufw`.
- **`To` (`22/tcp`, `80/tcp`)**: The destination port and protocol on your EC2 instance. Specifying `/tcp` avoids unnecessarily opening UDP on those ports.
- **`Action` (`ALLOW IN`)**: Indicates inbound traffic matching that port/protocol is permitted. Unlisted incoming ports fall back to the default policy (`deny incoming`).
- **`From` (`Anywhere` / `Anywhere (v6)`)**: Shows which source IP addresses are allowed to connect. `Anywhere` means `0.0.0.0/0` (any IPv4 address) and `Anywhere (v6)` means `::/0` (any IPv6 address), though traffic still has to pass your **AWS EC2 Security Group** first.
- **`# Allow SSH for remote management`**: Inline comment saved with the rule, making audits easy when you return to a server months later.
- **`Backing up 'user.rules' ...`**: When running `ufw reset`, UFW saves timestamped backups of your previous rule files under `/etc/ufw/` before disabling itself.

---

### 6. Troubleshooting Tips

1. **Error: `Permission denied` or `ERROR: You need to be root to run this script`**
   - **Cause:** You ran a `ufw` command as the normal `ubuntu` user without `sudo`.
   - **Fix:** Prefix every `ufw` command with `sudo` (e.g., `sudo ufw status verbose`).

2. **Problem: Added `sudo ufw allow 80/tcp`, started a web server, but Windows PowerShell / browser still times out on `http://<EC2_PUBLIC_IP>`**
   - **Cause:** AWS EC2 has **two** firewalls in series: the **AWS Security Group** (external cloud firewall) and **UFW** (OS-level firewall inside Ubuntu). Both must permit TCP port 80.
   - **Fix:** In the AWS Console, open your EC2 instance's **Security Group > Edit inbound rules**, and ensure **HTTP (TCP port 80)** is allowed from **My IP** (or `0.0.0.0/0` temporarily for testing), then re-test.

3. **Problem: Deleted the wrong rule number or worried about rule numbers shifting**
   - **Cause:** Deleting rule `[ 2]` causes rule `[ 3]` and `[ 4]` to renumber immediately, so deleting multiple rules in ascending order (`2`, then `3`) can accidentally delete the wrong rule (including SSH).
   - **Fix:** Always run `sudo ufw status numbered` before every numbered delete, delete from **highest number to lowest**, or delete by rule specification instead (`sudo ufw delete allow 80/tcp`).

4. **Emergency: Accidentally blocked port 22 and lost SSH access to EC2**
   - **Cause:** `ufw enable` was run without an active `22/tcp` allow rule, or the `22/tcp` rule was deleted while UFW was active.
   - **Fix:** Do **not** panic—you have safe AWS recovery paths without losing your data:
     1. Use **AWS Systems Manager (SSM) Session Manager** (if the SSM agent and IAM role are attached) or **EC2 Instance Connect** (only works if port 22 isn't blocked by UFW; SSM works even when port 22 is blocked) to open a shell and run `sudo ufw allow 22/tcp`.
     2. If SSM is unavailable, stop the EC2 instance, detach its root EBS volume, attach it as a secondary volume to a temporary recovery EC2 instance, edit `/etc/ufw/ufw.conf` on the mounted volume to set `ENABLED=no`, then reattach the root volume and start your instance.

---

### 7. What I Learned
- **Always allow SSH (`22/tcp`) before enabling UFW** on cloud servers like AWS EC2 to prevent remote lockouts.
- **How UFW works alongside AWS Security Groups** as a defense-in-depth host firewall on Ubuntu.
- **How to configure baseline policies** (`default deny incoming`, `default allow outgoing`) and open specific TCP ports (`22/tcp`, `80/tcp`) with clear comments.
- **How to inspect, safely delete, and reset rules** using `sudo ufw status numbered`, `sudo ufw delete allow <port>/<proto>`, and `sudo ufw reset` without breaking active management access.
- **How to test and clean up safely** by validating connectivity from a second session before closing the first and stopping/terminating unused AWS resources.
