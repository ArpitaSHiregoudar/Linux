# Cron Jobs and Task Scheduling
> Automate recurring backups, log cleanups, and server maintenance on Linux EC2 instances using `cron`, `/etc/cron.d`, and `systemd` timers.

---

## 1. Introduction
- **Task scheduling** lets Linux run commands or scripts automatically at set times or intervals without manual input.
- **`cron` (`crond`)** is a background daemon that reads schedule files (**crontabs**) and runs jobs down to the minute.
- **`crontab -e`** edits your personal user schedule; **`/etc/cron.d/`** holds system-wide schedules that specify which user runs the job.
- **`systemd` timers** are modern `.timer` + `.service` unit pairs with built-in `journalctl` logging, dependency ordering, and missed-run catch-up.

**Real-world analogy:** `cron` is like a recurring phone alarm set for "2:00 AM every day," while a `systemd` timer is a smart-home routine that logs every run, waits for Wi-Fi first, and catches up if the hub was rebooted.

---

## 2. Why Is It Needed?
- **Eliminates manual toil:** Servers need daily backups, temp-file purges, and health checks at off-peak hours (e.g., 2:00 AM UTC) when engineers are offline.
- **Prevents disk-full outages:** Scheduled cleanup jobs prune old Docker images, build artifacts, and temp files before `/` hits 100% on an EC2 EBS volume.
- **Ensures consistency across fleets:** Placing drop-in files in `/etc/cron.d/` or `systemd` timers lets tools like Ansible or EC2 User Data configure identical maintenance on every instance.
- **Supports modern cloud workflows:** `systemd` timers (`Persistent=true`) safely catch up missed maintenance after an EC2 instance was stopped overnight to save costs.

---

## 3. How It Works
1. You define a schedule in a user crontab (`crontab -e`), a drop-in file (`/etc/cron.d/my-job`), or a `systemd` `.timer` unit.
2. For `cron`: the `crond` (AL2023) / `cron` (Ubuntu) daemon wakes up once per minute, checks the system clock against loaded crontabs, and spawns a minimal shell (`/bin/sh` with a tiny `PATH`).
3. For `systemd` timers: `systemd` (PID 1) tracks monotonic or wall-clock (`OnCalendar`) triggers and starts the matching `.service` unit directly, capturing all `stdout`/`stderr` in the journal.
4. Job output is logged to `journald` (viewable with `journalctl`) or redirected to a file (e.g., `>> /var/log/backup.log 2>&1`).

```
User / Admin
  ├── crontab -e ─────────▶ /var/spool/cron/... ──▶ crond / cron (checks every 1 min) ──▶ runs command
  ├── /etc/cron.d/job ────▶ (includes username) ──┘
  └── *.timer + *.service ▶ systemd (PID 1) ──────▶ triggers .service on schedule ────▶ logs to journalctl
```

### Cron 5-Field Syntax Reference

```
┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of month (1 - 31)
│ │ │ ┌───────────── month (1 - 12)
│ │ │ │ ┌───────────── day of week (0 - 7, Sun = 0 or 7)
│ │ │ │ │
* * * * *  /path/to/command
```

| Expression | Meaning |
|---|---|
| `*/5 * * * *` | Every 5 minutes |
| `0 2 * * *` | Daily at 02:00 (2:00 AM) |
| `30 3 * * 0` | Every Sunday at 03:30 |
| `0 0 1 * *` | First day of every month at 00:00 |
| `@reboot` | Once at system startup (cron special string) |

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `crontab -e` | Edit current user's crontab | No (Yes for other users via `-u`) |
| `crontab -l` | List current user's scheduled cron jobs | No |
| `crontab -r` | Delete current user's entire crontab (careful!) | No |
| `sudo systemctl status crond` | Check cron daemon on Amazon Linux 2023 | Yes |
| `sudo systemctl status cron` | Check cron daemon on Ubuntu | Yes |
| `systemctl list-timers --all` | List all active and inactive `systemd` timers | No |
| `sudo journalctl -u <unit>` | View logs for a cron daemon or timer service | Yes |

### 1. Managing User Crontabs (`crontab`)

```bash
# List your existing cron jobs
crontab -l
```
Expected output:
```
# m h  dom mon dow   command
0 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

- **Key flags:**
  - `-e`: Edit crontab in your default editor (`nano` or `vi`).
  - `-l`: List current crontab entries.
  - `-r`: Remove the entire crontab immediately (use `crontab -e` to delete a single line instead).
  - `-u <user>`: Manage another user's crontab (requires `sudo`).

### 2. System-Wide Drop-In Jobs (`/etc/cron.d/`)

Files in `/etc/cron.d/` require **6 fields** before the command (5 time fields + **username**) and must have `root` ownership with permissions `644`.

```bash
# Inspect system-wide cron drop-in files
ls -l /etc/cron.d/
```
Expected output:
```
total 4
-rw-r--r-- 1 root root 112 Dec  1 01:15 ec2-backup
```

### 3. `systemd` Timers & Logs

```bash
# List all systemd timers with next and last run timestamps
systemctl list-timers --all
```
Expected output:
```
NEXT                        LEFT          LAST                        PASSED       UNIT                         ACTIVATES
Tue 2026-12-01 02:00:00 UTC 44min left    Mon 2026-11-30 02:00:00 UTC 23h ago      ec2-maintenance.timer        ec2-maintenance.service
Tue 2026-12-01 06:12:00 UTC 4h 56min left Mon 2026-11-30 06:10:00 UTC 19h ago      logrotate.timer              logrotate.service
```

- **Key `systemd` timer options:**
  - `OnCalendar=daily` / `OnCalendar=*-*-* 02:00:00`: Wall-clock schedule (like cron).
  - `OnBootSec=5min` / `OnUnitActiveSec=15min`: Relative interval after boot or last run.
  - `Persistent=true`: Runs immediately at boot if a scheduled run was missed while powered off.
  - `RandomizedDelaySec=5m`: Adds jitter so hundreds of EC2 instances don't hit S3/APIs at the exact same second.

### Amazon Linux 2023 vs Ubuntu Differences

| Feature | Amazon Linux 2023 | Ubuntu (22.04 / 24.04) |
|---|---|---|
| **Pre-installed cron?** | **No** (uses `systemd` timers by default) | **Yes** (`cron` pre-installed) |
| **Package & service name** | `cronie` / `crond` | `cron` / `cron` |
| **User crontab directory** | `/var/spool/cron/<user>` | `/var/spool/cron/crontabs/<user>` |
| **Cron logs location** | `sudo journalctl -u crond` | `sudo journalctl -u cron` or `/var/log/syslog` |

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Verify (or Install) the Cron Daemon
On Amazon Linux 2023, `cronie` is not installed by default. Confirm your daemon is running first.

```bash
# Amazon Linux 2023: install and start cronie
sudo dnf install -y cronie
sudo systemctl enable --now crond
sudo systemctl status crond --no-pager

# Ubuntu: verify cron is already active
sudo systemctl status cron --no-pager
```
Expected output (Ubuntu example):
```
● cron.service - Regular background program processing daemon
     Loaded: loaded (/usr/lib/systemd/system/cron.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-01 01:10:00 UTC; 15min ago
```
*Teaches:* How to check and enable the scheduler service on both distros.

### Exercise 2: Schedule a Local Backup Script with `crontab -e`
Create a safe local backup script that archives `/etc` (read-only) to `/tmp/ec2-backups` every 2 minutes so you can verify it quickly.

1. Create the script and make it executable:
```bash
sudo mkdir -p /usr/local/bin /tmp/ec2-backups
sudo tee /usr/local/bin/ec2-config-backup.sh > /dev/null <<'EOF'
#!/bin/bash
set -euo pipefail
mkdir -p /tmp/ec2-backups
tar -czf "/tmp/ec2-backups/etc-$(date +%Y%m%d-%H%M).tar.gz" /etc/hosts /etc/ssh/sshd_config 2>/dev/null
EOF
sudo chmod +x /usr/local/bin/ec2-config-backup.sh
```
2. Open your crontab and add the job (use full paths and log output):
```bash
crontab -e
```
Add this line, save, and exit:
```cron
*/2 * * * * /usr/local/bin/ec2-config-backup.sh >> /tmp/ec2-backup.log 2>&1
```
3. Verify it was saved and check the generated backup after 2 minutes:
```bash
crontab -l
ls -lh /tmp/ec2-backups/
```
Expected output:
```
total 4.0K
-rw-r--r-- 1 ec2-user ec2-user 1.4K Dec  1 01:22 etc-20261201-0122.tar.gz
```
*Teaches:* Writing idempotent scripts with full paths, scheduling with `crontab -e`, and redirecting `stdout`/`stderr`.

### Exercise 3: Create a System-Wide Job in `/etc/cron.d`
Use `/etc/cron.d/` when a package or automation tool needs a dedicated drop-in file that specifies the user.

```bash
# Write a drop-in file that logs disk usage every 5 minutes as root
sudo tee /etc/cron.d/ec2-disk-check > /dev/null <<'EOF'
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
*/5 * * * * root df -h / >> /var/log/ec2-disk-check.log 2>&1
EOF

# Required permissions (644, owned by root)
sudo chmod 644 /etc/cron.d/ec2-disk-check
```
Wait up to 5 minutes, then verify execution:
```bash
tail -n 4 /var/log/ec2-disk-check.log
```
Expected output:
```
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       7.7G  2.1G  5.6G  28% /
```
*Teaches:* Using the 6-field `/etc/cron.d` format (including `root` user and `PATH`) for DevOps drop-in automation.

### Exercise 4: Create a `systemd` Timer for EC2 Maintenance
Build a modern `systemd` timer that cleans old files in `/tmp/ec2-backups` and tracks missed runs (`Persistent=true`).

1. Create the `.service` unit:
```bash
sudo tee /etc/systemd/system/ec2-cleanup.service > /dev/null <<'EOF'
[Unit]
Description=Clean old EC2 backup archives

[Service]
Type=oneshot
ExecStart=/usr/bin/find /tmp/ec2-backups -type f -name "*.tar.gz" -mmin +5 -delete
EOF
```
2. Create the matching `.timer` unit:
```bash
sudo tee /etc/systemd/system/ec2-cleanup.timer > /dev/null <<'EOF'
[Unit]
Description=Run EC2 backup cleanup every 5 minutes

[Timer]
OnBootSec=1min
OnUnitActiveSec=5min
Persistent=true

[Install]
WantedBy=timers.target
EOF
```
3. Reload, enable, and inspect:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ec2-cleanup.timer
systemctl list-timers ec2-cleanup.timer --no-pager
sudo journalctl -u ec2-cleanup.service -n 5 --no-pager
```
Expected output:
```
NEXT                        LEFT     LAST PASSED UNIT              ACTIVATES
Tue 2026-12-01 01:30:00 UTC 4min     -    -      ec2-cleanup.timer ec2-cleanup.service
```
*Teaches:* Pairing `.service` and `.timer` units, reloading `systemd`, and querying logs via `journalctl`.

### Exercise 5: Cleanup (Avoid Leaving Test Jobs Running)
Remove the test schedules and temp files so they do not consume disk space or clutter your EC2 instance:
```bash
# 1. Remove user crontab line (or clear test crontab with crontab -r ONLY if you have no other jobs)
crontab -r

# 2. Remove /etc/cron.d test file and log
sudo rm -f /etc/cron.d/ec2-disk-check /var/log/ec2-disk-check.log

# 3. Disable and remove systemd timer + service
sudo systemctl disable --now ec2-cleanup.timer
sudo rm -f /etc/systemd/system/ec2-cleanup.timer /etc/systemd/system/ec2-cleanup.service
sudo systemctl daemon-reload

# 4. Remove test script and backup files
sudo rm -rf /usr/local/bin/ec2-config-backup.sh /tmp/ec2-backups /tmp/ec2-backup.log
```

---

## 6. Real-World DevOps Usage
- **SSL certificate renewal (Nginx + Certbot):** Certbot installs a `systemd` timer (`certbot.timer`) or `/etc/cron.d/certbot` entry that runs twice daily with a randomized delay and reloads Nginx after renewal.
- **Docker disk housekeeping:** Production hosts run a daily cron job or `systemd` timer (`docker system prune -af --filter "until=168h"`) to stop build caches from filling EBS volumes.
- **Automated backups to Amazon S3:** Nightly `cron` or `systemd` jobs dump PostgreSQL/MySQL databases (`pg_dump` / `mysqldump`) and sync archives with `aws s3 cp` using an EC2 IAM Role (never hardcoded keys).
- **Configuration management (Ansible):** Teams deploy maintenance schedules via Ansible's `ansible.builtin.cron` module (writing to `/etc/cron.d/`) or `systemd` templates so every EC2 instance stays uniform.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|---|---|---|
| Cron job works manually but fails in `cron` (`command not found`) | `cron` runs with a minimal `PATH` (often `/usr/bin:/bin`) | Use absolute paths (`/usr/local/bin/aws`) or define `PATH=...` at the top of the crontab |
| `/etc/cron.d/myjob` is silently ignored | Wrong permissions, non-root owner, dot `.` in filename, or missing username column | Set `chown root:root`, `chmod 644`, avoid `.` in filename, and include the 6th user field |
| Job ran at the wrong hour on AWS EC2 | EC2 defaults to `UTC`, while you scheduled in local time | Run `timedatectl` to check timezone; schedule in UTC or set `CRON_TZ` / update timezone |
| `crontab: command not found` on AL2023 | Amazon Linux 2023 omits `cronie` by default | Run `sudo dnf install -y cronie && sudo systemctl enable --now crond` |
| `systemd` timer enabled, but `.service` fails | Missing `Type=oneshot` or bad `ExecStart` path | Test with `sudo systemctl start <name>.service` and inspect `sudo journalctl -u <name>.service` |

---

## 8. Interview Questions

**Beginner:**
1. **Q:** What do the 5 fields in a `cron` expression represent?
   **A:** Minute (`0-59`), Hour (`0-23`), Day of Month (`1-31`), Month (`1-12`), and Day of Week (`0-7`, where `0` and `7` are Sunday).

2. **Q:** What is the difference between `crontab -e` and `/etc/cron.d/`?
   **A:** `crontab -e` edits a single user's personal crontab (5 time fields). `/etc/cron.d/` stores system-wide drop-in files managed by admins/automation and requires a 6th field specifying which user runs the command.

3. **Q:** Why do scripts often work in your SSH terminal but fail when executed by `cron`?
   **A:** `cron` uses a minimal non-interactive shell environment without your `.bashrc` variables and with a restricted `PATH`, so commands like `aws` or `docker` fail unless full paths or `PATH=` are set.

**Intermediate:**
4. **Q:** Your EC2 instance shuts down every night from 10 PM to 6 AM to save costs, and your 2 AM `cron` backup never runs. How do you fix this without keeping the instance on?
   **A:** Replace the `cron` job with a `systemd` `.timer` unit that sets `Persistent=true` (or install `anacron`). When the EC2 instance boots at 6 AM, `systemd` detects the missed 2 AM run and triggers the backup immediately.

5. **Q:** What happens if a `cron` job scheduled every minute (`* * * * *`) takes 3 minutes to finish?
   **A:** `cron` does not wait for the previous run to finish—it spawns overlapping instances every minute, which can exhaust CPU/memory. Prevent this by wrapping the command with `flock` (a file lock) or using a `systemd` timer (`OnUnitActiveSec`).

---

## 9. Quick Revision

| Concept | Key Point |
|---|---|
| `crontab -e` / `-l` | Edit or list current user's 5-field cron schedule |
| `/etc/cron.d/` | System-wide drop-in cron files (6th field = user, `chmod 644`) |
| `crond` vs `cron` | Service name on Amazon Linux 2023 (`cronie` pkg) vs Ubuntu |
| `systemd` `.timer` | Modern scheduler pairing `.timer` + `.service` with `journalctl` logs |
| `Persistent=true` | Catches up missed timer runs after reboot or EC2 downtime |
| `PATH` & `UTC` | Always use absolute binary paths and verify `timedatectl` timezone |

**Must-remember commands:**
```bash
crontab -e                         # Edit user's cron jobs
systemctl list-timers --all        # View all systemd timers and next run times
sudo journalctl -u crond -f        # Watch live cron logs (use 'cron' on Ubuntu)
```

---
*Topic 14 of 20 | Linux Fundamentals for DevOps*
