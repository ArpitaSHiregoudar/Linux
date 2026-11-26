# Linux Log Management and Monitoring: The Black Box Flight Recorder of Your Servers

Linux logs record every important event across your kernel, services, and security layers so you can debug failures, detect attacks, and keep production systems healthy.

## What is it?

Imagine an airplane's **black box flight recorder**. During a flight, it continuously records engine temperature, altitude, pilot actions, and warning signals. If something goes wrong—or if you simply want to inspect how the flight went—engineers open the black box to see the exact timeline of events.

In Linux, **log management and monitoring** is your server's black box. Every time a user logs in, a service crashes, a disk throws a hardware error, or a web server handles a request, Linux writes a timestamped record (a **log entry**) to disk or memory.

Here are the key building blocks in plain English:

- **`/var/log`**: The central folder where Linux stores almost all traditional plain-text log files.
- **Syslog (`rsyslog`)**: A background service that collects log messages from applications and the OS, then routes them into organized text files inside `/var/log` (or forwards them over the network to a central server).
- **`systemd-journald` & `journalctl`**: Modern Linux systems use `systemd-journald` to capture logs in a fast, indexed binary format (the "journal"). `journalctl` is the command-line tool you use to search and read those logs.
- **`dmesg`**: A command that reads the **kernel ring buffer**—messages directly from the Linux kernel about hardware, drivers, CPU, memory, and disk errors.
- **`logrotate`**: An automated housekeeping tool that archives, compresses, and deletes old log files so logs never fill up your hard drive.
- **`tail -f`**: A command for watching new log lines appear on your screen in real time, like a live ticker tape.

## Why is it needed?

Without logs, troubleshooting a Linux server is pure guesswork. When a production application goes down at 3:00 AM, logs are the only reliable source of truth.

Specifically, log management solves four critical problems for Linux administrators and DevOps engineers:

1. **Root Cause Analysis (RCA)**: Find out *why* a service crashed (e.g., out-of-memory kill, bad config file, port already in use, or database timeout).
2. **Security & Auditing**: Track who logged into the server, which `sudo` commands were run, and detect brute-force SSH attacks or unauthorized access attempts.
3. **Preventing Disk Full Outages**: Unmanaged logs grow silently until the root filesystem hits 100% usage, crashing databases and locking out logins. Log rotation prevents this automatically.
4. **Proactive Monitoring & Compliance**: In cloud and DevOps environments, logs feed into alerting systems (like AWS CloudWatch or Datadog) to notify engineers before minor errors become full outages, and satisfy security compliance audits.

## How does it work?

On modern Linux distributions (Ubuntu, Debian, RHEL, Rocky Linux), logging works as a clear pipeline from event generation to storage, viewing, and cleanup:

1. **Event Generation**: The Linux kernel, `systemd` services (like Nginx or Docker), and applications emit log messages with a timestamp, source name, and severity level.
2. **Collection**:
   - Kernel messages go into the in-memory **kernel ring buffer** (readable via `dmesg`) and are also picked up by `systemd-journald`.
   - Service output (`stdout`/`stderr`) and syslog messages are captured by **`systemd-journald`** and stored in structured binary files (`/run/log/journal/` in RAM or `/var/log/journal/` on disk).
3. **Text File Routing (Syslog)**: On systems running `rsyslog`, `rsyslog` reads messages from the journal (or `/dev/log`) and writes human-readable text files into `/var/log/` (such as `syslog`/`messages` and `auth.log`/`secure`).
4. **Inspection & Monitoring**: Administrators inspect past events with `journalctl`, `dmesg`, or `grep`, or watch live events with `tail -f` and `journalctl -f`.
5. **Rotation & Shipping**:
   - **`logrotate`** runs daily (via a `systemd` timer or `cron`) to rename, compress, and purge old text logs.
   - A **log shipper** (such as the CloudWatch Agent, Fluent Bit, or Promtail) tails `/var/log` or reads the journal and ships copies to centralized cloud storage.

```mermaid
flowchart LR
    A["Kernel & Hardware"] --> B["Kernel Ring Buffer (dmesg)"]
    A --> C["systemd-journald (Binary Journal)"]
    D["Apps & Systemd Services"] --> C
    C --> E["journalctl (Query & Filter)"]
    C --> F["rsyslog (Text Log Router)"]
    F --> G["/var/log/*.log (Plain Text Files)"]
    G --> H["tail -f / grep (Live & Text Search)"]
    G --> I["logrotate (Compress & Purge)"]
    G --> J["Log Agent (CloudWatch / ELK / Loki)"]
```

## Important Concepts

### 1. Crucial Log Files in `/var/log` (Ubuntu/Debian vs. RHEL/Rocky Linux)

While the `/var/log` directory exists on every Linux server, the exact filenames for system and authentication logs differ between the Debian/Ubuntu family and the Red Hat (RHEL/Rocky Linux) family.

| Purpose | Ubuntu / Debian Path | RHEL / Rocky Linux Path | What It Contains |
| :--- | :--- | :--- | :--- |
| **General System Logs** | `/var/log/syslog` | `/var/log/messages` | Kernel, service startups, cron jobs, and general system events |
| **Authentication & Security** | `/var/log/auth.log` | `/var/log/secure` | SSH logins, failed passwords, `sudo` usage, user/group changes |
| **Package Manager Logs** | `/var/log/apt/history.log` & `/var/log/dpkg.log` | `/var/log/dnf.log` | Installed, upgraded, and removed software packages |
| **Kernel Boot Messages** | `/var/log/dmesg` (or `dmesg` command) | `/var/log/dmesg` (or `dmesg` command) | Hardware detection, drivers, disk/network initialization |
| **Service-Specific Logs** | `/var/log/nginx/`, `/var/log/apache2/` | `/var/log/nginx/`, `/var/log/httpd/` | Application access and error logs |
| **Binary Journal Storage** | `/var/log/journal/` (if persistent) | `/var/log/journal/` (if persistent) | Indexed binary logs read by `journalctl` |

### 2. Syslog Severity Levels

Syslog classifies every log message by how urgent it is, from `0` (worst) to `7` (most verbose). `journalctl -p` uses these exact level names or numbers:

| Level | Name | Meaning |
| :--- | :--- | :--- |
| `0` | `emerg` | System is unusable (e.g., kernel panic) |
| `1` | `alert` | Action must be taken immediately |
| `2` | `crit` | Critical conditions (e.g., hardware failure) |
| `3` | `err` | Error conditions (e.g., service failed to start) |
| `4` | `warning` | Warning conditions (e.g., disk nearing threshold) |
| `5` | `notice` | Normal but significant condition |
| `6` | `info` | Informational messages (normal operations) |
| `7` | `debug` | Detailed debugging output for developers |

### 3. Volatile vs. Persistent Journald Storage

By default on some minimal installations, `systemd-journald` stores logs in `/run/log/journal/` (RAM), meaning logs disappear after a reboot. If the directory `/var/log/journal/` exists and `Storage=auto` or `Storage=persistent` is set in `/etc/systemd/journald.conf`, logs survive reboots.

### 4. How `logrotate` Works

`logrotate` reads `/etc/logrotate.conf` and per-application configs inside `/etc/logrotate.d/`. A typical configuration block looks like this:

```text
/var/log/nginx/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 www-data adm
    sharedscripts
    postrotate
        systemctl reload nginx > /dev/null 2>&1 || true
    endscript
}
```

- `daily`: Rotate logs once per day (other options: `weekly`, `monthly`, or `size 100M`).
- `rotate 14`: Keep 14 archived log files before deleting the oldest.
- `compress` & `delaycompress`: Gzip old logs (`.gz`), leaving the most recent rotated file uncompressed for one cycle so active readers aren't disrupted.
- `missingok` & `notifempty`: Don't throw an error if the file is missing, and skip rotation if the file is empty.
- `postrotate`: Tells Nginx to reopen its log file handles so it writes to the newly created file instead of the renamed old file.

## Practical Linux Commands

### 1. Live Monitoring with `tail`

`tail` prints the last lines of a file. Adding `-f` (follow) keeps the command running and prints new lines as they are written.

- **Permissions**: Requires `sudo` for protected logs like `/var/log/auth.log` or `/var/log/secure`. Normal users in the `adm` group (Ubuntu/Debian) can often read `/var/log/syslog` and `/var/log/auth.log` without `sudo`.
- **Important Options**:
  - `-n 50`: Show the last 50 lines before following (default is 10).
  - `-f`: Follow the file descriptor (stops updating if `logrotate` renames the file).
  - `-F`: Follow by filename and retry (keeps working seamlessly across log rotation—preferred in production).

**Example (Ubuntu/Debian):**

```bash
sudo tail -n 5 -F /var/log/auth.log
```

**Example (RHEL/Rocky Linux):**

```bash
sudo tail -n 5 -F /var/log/secure
```

**Expected Output:**

```text
Nov 26 14:18:02 prod-web-01 sshd[4102]: Accepted publickey for deploy from 203.0.113.45 port 51922 ssh2
Nov 26 14:19:11 prod-web-01 sudo:   deploy : TTY=pts/0 ; PWD=/home/deploy ; USER=root ; COMMAND=/usr/bin/systemctl restart nginx
Nov 26 14:20:05 prod-web-01 sshd[4189]: Invalid user admin from 198.51.100.88 port 44120
```

**What this means**: User `deploy` logged in via SSH key from `203.0.113.45`, ran `sudo systemctl restart nginx`, and an unknown bot from `198.51.100.88` tried and failed to log in as `admin`.

---

### 2. Querying Structured Logs with `journalctl`

`journalctl` queries the `systemd` journal across all services, boot sessions, and the kernel.

- **Permissions**: Normal users see only their own user logs. Use `sudo` (or add the user to the `systemd-journal` or `adm` group) to see all system and service logs.
- **Important Options**:
  - `-u <service>`: Filter by a specific `systemd` unit (e.g., `-u nginx` or `-u sshd`).
  - `-f`: Follow live logs (similar to `tail -f`).
  - `-p err`: Show only priority `err` (`3`) and more severe (`crit`, `alert`, `emerg`).
  - `--since "1 hour ago"` / `--until "10 minutes ago"`: Time-based filtering (also accepts `"2026-11-26 14:00:00"`).
  - `-b` / `-b -1`: Show logs from the current boot (`-b`) or the previous boot (`-b -1`, invaluable after an unexpected crash).
  - `--no-pager`: Print directly to stdout without opening `less` (useful in scripts).

**Example (works identically on Ubuntu/Debian and RHEL/Rocky Linux):**

```bash
sudo journalctl -u nginx -p warning --since "2 hours ago" --no-pager
```

**Expected Output:**

```text
Nov 26 13:12:44 prod-web-01 systemd[1]: Starting A high performance web server and a reverse proxy server...
Nov 26 13:12:44 prod-web-01 nginx[2910]: nginx: [emerg] bind() to 0.0.0.0:80 failed (98: Address already in use)
Nov 26 13:12:44 prod-web-01 systemd[1]: nginx.service: Control process exited, code=exited, status=1/FAILURE
Nov 26 13:12:44 prod-web-01 systemd[1]: Failed to start A high performance web server and a reverse proxy server.
```

**What this means**: Nginx failed to start at `13:12:44` because another process was already listening on port `80` (`Address already in use`).

---

### 3. Inspecting Kernel and Hardware Messages with `dmesg`

`dmesg` prints messages from the Linux kernel ring buffer. It is the first place to check for disk errors, network link drops, USB/device issues, and Out-Of-Memory (OOM) kills.

- **Permissions**: On modern hardened Linux distributions (Ubuntu 20.10+, RHEL 8/9, Rocky Linux 8/9), `kernel.dmesg_restrict` is enabled by default, so **`sudo` is required**.
- **Important Options**:
  - `-T`: Print human-readable timestamps (without `-T`, it shows raw seconds since boot).
  - `-H`: Human-friendly paged output with color.
  - `-l err,warn`: Filter by kernel log level (`emerg`, `alert`, `crit`, `err`, `warn`, `notice`, `info`, `debug`).
  - `-w`: Wait and follow new kernel messages live.

**Example (Ubuntu/Debian & RHEL/Rocky Linux):**

```bash
sudo dmesg -T -l err,warn | tail -n 10
```

**Expected Output:**

```text
[Thu Nov 26 13:45:10 2026] nvme0n1: I/O error, dev nvme0n1, sector 8492016 op 0x1:(WRITE) flags 0x800
[Thu Nov 26 14:02:18 2026] Out of memory: Killed process 5421 (java) total-vm:4194304kB, anon-rss:3812400kB
```

**What this means**: The NVMe disk experienced a write I/O error at `13:45:10`, and later at `14:02:18`, the Linux kernel's OOM killer terminated a `java` process because the server ran out of RAM.

---

### 4. Searching Plain-Text Logs with `grep` and Compressed Logs with `zgrep`

Since rotated logs in `/var/log` are compressed as `.gz` files, `grep` won't read them directly—use `zgrep` or `zcat` instead.

- **Permissions**: `sudo` required for root-owned logs.
- **Important Options**:
  - `-i`: Case-insensitive search.
  - `-C 3`: Show 3 lines of context before and after each match.

**Example (Ubuntu/Debian vs. RHEL/Rocky Linux):**

```bash
# Ubuntu/Debian
sudo grep -i "Failed password" /var/log/auth.log | tail -n 3

# RHEL/Rocky Linux
sudo grep -i "Failed password" /var/log/secure | tail -n 3

# Searching yesterday's compressed log on Ubuntu/Debian
sudo zgrep -i "error" /var/log/syslog.2.gz | head -n 5
```

**Expected Output:**

```text
Nov 26 14:21:01 prod-web-01 sshd[4201]: Failed password for invalid user test from 198.51.100.88 port 50112 ssh2
Nov 26 14:21:04 prod-web-01 sshd[4201]: Failed password for invalid user test from 198.51.100.88 port 50112 ssh2
Nov 26 14:21:07 prod-web-01 sshd[4201]: Failed password for invalid user test from 198.51.100.88 port 50112 ssh2
```

**What this means**: An automated brute-force attempt from IP `198.51.100.88` tried logging in every 3 seconds with invalid user `test`.

---

### 5. Testing and Checking `logrotate` and Disk Usage

Before deploying a custom `logrotate` config, always test it in debug (dry-run) mode.

- **Permissions**: Requires `sudo`.
- **Important Options**:
  - `-d`: Debug mode (simulates rotation without changing any files).
  - `-f`: Force rotation immediately (useful after verifying `-d`).
  - `journalctl --disk-usage`: Shows how much disk space the binary journal is using.

**Example:**

```bash
sudo logrotate -d /etc/logrotate.d/nginx
sudo journalctl --disk-usage
```

**Expected Output:**

```text
reading config file /etc/logrotate.d/nginx
Handling 1 logs
rotating pattern: /var/log/nginx/*.log  after 1 days (14 rotations)
empty log files are not rotated, old logs are removed
considering log /var/log/nginx/access.log
  log does not need rotating (log has already been rotated)

Archived and active journals take up 412.0M in the file system.
```

**What this means**: `logrotate` parsed `/etc/logrotate.d/nginx` with zero syntax errors and confirmed `access.log` was already rotated today. Meanwhile, `systemd-journald` is currently consuming `412.0M` on disk.

## Real-World DevOps Use Cases

### Scenario 1: Preserving Logs on Ephemeral AWS EC2 Auto Scaling Instances

**The Problem**: In AWS, an Auto Scaling Group (ASG) launches and terminates EC2 instances automatically based on CPU load or health check failures. When an EC2 instance fails its health check and terminates, its local `/var/log` directory is destroyed forever—making it impossible to debug why the instance died.

**How Log Management Solves It**:
1. DevOps engineers install the **Amazon CloudWatch Agent** (or Fluent Bit) inside the EC2 AMI or via EC2 User Data.
2. The agent tails `/var/log/messages` (RHEL/Rocky/Amazon Linux) or `/var/log/syslog` (Ubuntu), `/var/log/secure` or `/var/log/auth.log`, and application logs like `/var/log/nginx/error.log`.
3. Logs are streamed in near real-time to **AWS CloudWatch Logs** (or an ELK/OpenSearch cluster) over IAM-authenticated API calls.
4. Even after the EC2 instance is terminated, engineers open CloudWatch Logs Insights, query the last 5 minutes before termination, and immediately see whether the app crashed due to an OOM kill, a database connection timeout, or a failed deployment.

### Scenario 2: Investigating a Production 502 Bad Gateway Outage

**The Problem**: Users report `502 Bad Gateway` errors on your production API hosted behind Nginx.

**How Log Management Solves It**:
1. You SSH into the server and watch Nginx's error log live with `sudo tail -F /var/log/nginx/error.log`. You see: `connect() to 127.0.0.1:8080 failed (111: Connection refused)`.
2. That tells you Nginx is fine, but your backend app on port `8080` is down.
3. You run `sudo journalctl -u myapp --since "15 minutes ago"` to see why the backend died. It shows the process exited abruptly with `Killed`.
4. You run `sudo dmesg -T | grep -i oom` and confirm the Linux kernel OOM killer terminated `myapp` because a memory leak exhausted all RAM.
5. In minutes—without guessing—you have identified the exact chain of events and can roll back the leaky release or adjust memory limits.

## Troubleshooting

### 1. Disk Space 100% Full (`No space left on device`) Due to Unmanaged Logs

- **Why it happens**: A noisy application writes gigabytes of debug logs per hour, `logrotate` is misconfigured/missing, or `journald` has no size cap.
- **How to investigate**:
  ```bash
  df -h /var/log
  sudo du -sh /var/log/* | sort -hr | head -n 10
  sudo journalctl --disk-usage
  ```
- **How to fix safely**:
  - **Never run `rm -f` on a log file that an application currently has open!** Deleting an open file removes its filename, but the running process still holds the file descriptor open, so **the disk space is not freed** until the service restarts.
  - To safely free space from an oversized active text log immediately, truncate it in place:
    ```bash
    sudo truncate -s 0 /var/log/my-noisy-app.log
    ```
  - To reclaim space from `systemd-journald` safely:
    ```bash
    sudo journalctl --vacuum-size=200M
    ```
  - If you already ran `rm` and `df -h` still shows 100% full, find the deleted-but-open file with `sudo lsof +L1` and gracefully reload or restart that service.
  - Long-term fix: Add a proper `logrotate` rule with `size` or `daily` + `maxsize` limits.

### 2. `journalctl` Shows Logs Only From the Current Boot (Old Logs Missing After Reboot)

- **Why it happens**: `systemd-journald` is writing to volatile RAM (`/run/log/journal`) because `/var/log/journal` does not exist or `Storage=volatile` is set.
- **How to investigate**:
  ```bash
  ls -ld /var/log/journal
  grep -E "^#?Storage=" /etc/systemd/journald.conf
  ```
- **How to fix safely**:
  1. Ensure `Storage=persistent` (or `Storage=auto`) is set in `/etc/systemd/journald.conf`, and configure `SystemMaxUse=500M` so it won't fill the disk.
  2. Create the directory if needed and restart `systemd-journald`:
     ```bash
     sudo mkdir -p /var/log/journal
     sudo systemd-tmpfiles --create --prefix /var/log/journal
     sudo systemctl restart systemd-journald
     ```

### 3. `Permission denied` When Running `dmesg`, `tail`, or `journalctl`

- **Why it happens**: Security hardening restricts non-root users from reading kernel buffers (`kernel.dmesg_restrict=1`) and sensitive logs like `/var/log/auth.log` or `/var/log/secure`.
- **How to investigate**: Check your user's groups with `id` and check file ownership with `ls -l /var/log/auth.log` (or `/var/log/secure`).
- **How to fix safely**: Run the inspection command with `sudo`. If a specific monitoring user or read-only operations engineer needs ongoing access without full `sudo`, add that user to the `adm` group (Ubuntu/Debian) or `systemd-journal` group (`sudo usermod -aG systemd-journal <username>`). **Never** use `chmod 777` on `/var/log` files.

### 4. `logrotate` Rotated the File, But the App Still Writes to the Old `.1` File

- **Why it happens**: Linux processes write to an open file descriptor (inode), not a filename. When `logrotate` renames `app.log` to `app.log.1`, the app keeps writing to `app.log.1` unless told to reopen its logs.
- **How to fix safely**: Add a `postrotate` script in `/etc/logrotate.d/<app>` to reload the service (or send `SIGUSR1`/`SIGHUP`). If the legacy app cannot reopen log files without a full restart, use the `copytruncate` directive in `logrotate` (with awareness that a tiny window of log lines can be lost during the copy-and-truncate step).

## Best Practices

- **Centralize logs off the server**: Treat local `/var/log` as a temporary buffer. Ship logs to a central system (AWS CloudWatch Logs, OpenSearch, Grafana Loki, Datadog) so logs survive server crashes, disk corruption, and Auto Scaling terminations, and attackers cannot easily wipe their tracks locally.
- **Keep server clocks synchronized**: Always run `chrony` or `systemd-timesyncd` (NTP) in UTC across all servers. Correlating logs across a load balancer, API server, and database is nearly impossible if server clocks are skewed.
- **Cap `journald` disk usage**: Set `SystemMaxUse=500M` (or appropriate for your disk size) in `/etc/systemd/journald.conf` so binary journals never exhaust `/var/log`.
- **Use least-privilege permissions (Security)**:
  - Keep `/var/log/auth.log` (`secure`) readable only by `root` and `adm` (`0640`).
  - Never expose log files via web roots or grant world-read/write permissions (`chmod 777` or `0666`).
  - Mask or avoid logging sensitive data (passwords, API keys, JWT tokens, credit card numbers) in application logs.
- **Common beginner mistakes to avoid**:
  - Deleting an active log file with `rm` instead of `truncate -s 0` or `logrotate`.
  - Using `tail -f` instead of `tail -F` when watching logs that rotate.
  - Checking only `/var/log/syslog` on RHEL/Rocky Linux (where the file is `/var/log/messages`) or forgetting `sudo` on `dmesg` and `journalctl`.
  - Editing `logrotate` configs without testing them first with `sudo logrotate -d`.

## Interview Preparation

### 1. What is the difference between `syslog`/`messages` and `journalctl`?
**Answer**: `/var/log/syslog` (Ubuntu/Debian) and `/var/log/messages` (RHEL/Rocky) are plain-text files managed by `rsyslog` that you read with tools like `cat`, `grep`, and `tail`. `journalctl` queries the binary, indexed database maintained by `systemd-journald`. Because `journalctl` stores structured metadata (unit name, PID, priority, boot ID), you can filter reliably by service (`-u`), severity (`-p`), boot (`-b`), or time range (`--since`) without writing complex `grep`/`awk` pipelines.

### 2. Where do you check SSH login attempts and `sudo` activity on Ubuntu vs. Rocky Linux?
**Answer**: On Ubuntu and Debian, authentication and authorization events are logged to `/var/log/auth.log`. On RHEL, Rocky Linux, and Amazon Linux 2/2023 (with rsyslog), they are logged to `/var/log/secure`. You can also query the SSH daemon directly across both families using `sudo journalctl -u ssh` (Ubuntu/Debian) or `sudo journalctl -u sshd` (RHEL/Rocky).

### 3. Scenario: Your monitoring alerts that `/var/log` is 100% full. You delete a 20 GB `app.log` file using `rm`, but `df -h` still reports 100% used. Why did that happen, and how do you fix it?
**Answer**: The application still has the file descriptor open. In Linux, `rm` only unlinks the filename from the directory; the kernel does not free the underlying disk blocks until the last process holding the file open closes it. To fix it, run `sudo lsof +L1` (or `sudo lsof | grep deleted`) to find the PID holding the deleted file, and gracefully restart or reload that service so it releases the file handle. In the future, use `sudo truncate -s 0 /path/to/app.log` instead of `rm`, and configure `logrotate`.

### 4. What is the difference between `tail -f` and `tail -F`?
**Answer**: `tail -f` follows a file by its open file descriptor (inode). If `logrotate` renames the log file (e.g., `nginx.log` to `nginx.log.1`) and creates a fresh `nginx.log`, `tail -f` keeps watching the old rotated file and stops showing new logs. `tail -F` (equivalent to `--follow=name --retry`) follows by filename and automatically switches to the newly created file after rotation.

### 5. Scenario: A production EC2 instance keeps crashing or rebooting every few hours, and when you SSH back in, the application logs don't show any error before the crash. How would you investigate?
**Answer**:
1. Check logs from the *previous* boot using `sudo journalctl -b -1 -n 100` to see what happened right before the crash or reboot.
2. Check kernel-level events and OOM kills using `sudo journalctl -k -b -1` or `sudo dmesg -T` (if the system didn't fully power-cycle, or check `/var/log/messages` / `/var/log/syslog` around the reboot timestamp).
3. Verify `journald` persistent storage (`/var/log/journal`) is enabled, and check AWS CloudWatch Logs if the instance was replaced by an Auto Scaling Group.

## Quick Revision

### Key Takeaways
- `/var/log` holds system, security, and application text logs; `journalctl` queries `systemd`'s structured binary logs; `dmesg` inspects kernel and hardware messages.
- Know the distro split: Ubuntu/Debian uses `syslog` + `auth.log`; RHEL/Rocky Linux uses `messages` + `secure`.
- Always use `logrotate` (tested with `logrotate -d`) and cap `journald` disk usage to prevent disk-full outages.
- In production/AWS, ship logs off-host (e.g., CloudWatch Logs) so logs survive instance termination.

### Commands Cheat Sheet

| Task | Command | Notes / Permissions |
| :--- | :--- | :--- |
| Watch live text log (rotation-safe) | `sudo tail -F /var/log/syslog` | Use `/var/log/messages` on RHEL/Rocky |
| Watch live service logs | `sudo journalctl -u nginx -f` | Works on all systemd distros |
| View errors since 1 hour ago | `sudo journalctl -p err --since "1 hour ago"` | `sudo` needed for all system logs |
| View logs from previous boot | `sudo journalctl -b -1` | Requires persistent `/var/log/journal` |
| Check kernel & OOM messages | `sudo dmesg -T` | `sudo` needed when `dmesg_restrict=1` |
| Search auth failures (Ubuntu/Debian) | `sudo grep "Failed" /var/log/auth.log` | Use `/var/log/secure` on RHEL/Rocky |
| Search compressed rotated logs | `sudo zgrep "error" /var/log/syslog.2.gz` | Reads `.gz` files without extracting |
| Dry-run a logrotate config | `sudo logrotate -d /etc/logrotate.d/nginx` | Simulates rotation safely |
| Check & shrink journal disk usage | `sudo journalctl --disk-usage` / `--vacuum-size=200M` | Reclaims binary journal space safely |
| Safely empty an active log file | `sudo truncate -s 0 /var/log/app.log` | Frees disk space without breaking open FDs |

### What to Remember for Actual DevOps Work
- When an incident happens, check **three places in order**: application logs (`/var/log/<app>/` or `journalctl -u <app>`), system/auth logs (`syslog`/`messages`, `auth.log`/`secure`), and kernel messages (`dmesg -T` for OOM or disk I/O errors).
- Never `rm` an actively written log file—truncate or rotate it properly.
- Never trust local disk storage alone in the cloud; centralize logs automatically as part of your server provisioning (Ansible, Terraform, Packer AMIs, or user data).
