# Shell Scripting Basics
> Automate repetitive Linux tasks, server checks, and DevOps workflows using reusable Bash scripts and cron jobs.

---

## 1. Introduction
- A **shell script** is a plain text file containing Linux commands executed sequentially by a shell (usually **Bash**).
- Instead of typing commands manually every time, you store them in a `.sh` file and run it with one command.
- Scripts support **variables, conditionals (`if/else`), loops, functions, and exit codes** to make decisions automatically.
- **Analogy:** If single Linux commands are individual cooking steps, a shell script is the written recipe card anyone (or a timer like `cron`) can follow consistently.

---

## 2. Why Is It Needed?
- **Eliminates human error:** Manual server setups and deployments miss steps; scripts execute the exact same logic every time.
- **Saves engineering time:** Turns 15-minute multi-command routines (backups, log cleanup, health checks) into a 1-second execution.
- **Enables CI/CD & cloud automation:** EC2 User Data, Jenkins build steps, and Docker entrypoints rely heavily on shell scripts.
- **Unattended scheduling:** Paired with `cron`, scripts monitor disk space, rotate logs, or verify services 24/7 without manual login.

---

## 3. How It Works
1. You write commands in a `.sh` file starting with a **shebang** (`#!/usr/bin/env bash` or `#!/bin/bash`) on line 1.
2. You grant execute permission (`chmod +x script.sh`) so the kernel treats it as a runnable program.
3. When executed (`./script.sh`), the Linux kernel reads the shebang, spawns the specified shell interpreter (`/bin/bash`), and runs lines top-to-bottom.
4. Each command returns an **exit code** (`0` = success, `1-255` = failure), which `if` statements and CI pipelines inspect to decide the next step.

```
./deploy.sh ──▶ Kernel reads #!/bin/bash ──▶ Spawns Bash ──▶ Runs line-by-line
                                                                    │
                                            Exit Code 0 (Success) ◀─┴─▶ Exit Code != 0 (Fail)
```

---

## 4. Important Commands

| Command / Syntax | What it does | Needs sudo? |
|---|---|---|
| `#!/usr/bin/env bash` | Shebang telling the kernel to run the script with Bash | No |
| `chmod +x script.sh` | Makes a script file executable | No (unless root-owned) |
| `bash -n script.sh` | Checks script syntax without executing commands | No |
| `bash -x script.sh` | Runs script in debug mode, printing each command as it runs | No |
| `echo $?` | Prints the exit code of the last executed command | No |
| `set -euo pipefail` | Exits on errors, unset variables, or failed piped commands | No |
| `crontab -e` | Edits the current user's scheduled cron jobs | No (Yes for `/etc/crontab`) |
| `crontab -l` | Lists the current user's scheduled cron jobs | No |

### Shebang, Variables & Permissions
```bash
# Make a script executable and check syntax before running
chmod +x healthcheck.sh
bash -n healthcheck.sh
./healthcheck.sh
```
Expected output:
```text
Checking service status on ip-172-31-10-25...
Status: OK
```

### Exit Codes & Debugging
```bash
# Run a command, inspect its exit code, or trace script execution
ls /nonexistent_dir
echo $?
bash -x healthcheck.sh
```
Expected output:
```text
ls: cannot access '/nonexistent_dir': No such file or directory
2
+ HOST=ip-172-31-10-25
+ echo 'Checking service status on ip-172-31-10-25...'
Checking service status on ip-172-31-10-25...
```

### Cron Automation
```bash
# List scheduled jobs for the current user
crontab -l
```
Expected output:
```text
# Run disk check every day at 02:00 AM
0 2 * * * /home/ec2-user/disk_check.sh >> /home/ec2-user/disk.log 2>&1
```

### Key Flags, Variables & OS Differences

| Item | Meaning |
|---|---|
| `$1`, `$2`, `$@` | First argument, second argument, all arguments passed to script/function |
| `$?` | Exit status of the previous command (`0` = success, non-zero = error) |
| `-e` / `-d` / `-f` | Test flags: path exists / is directory / is regular file (`[ -f file ]`) |
| `-eq` / `-gt` / `-lt` | Numeric comparisons in `[ ... ]` (equal / greater than / less than) |
| `set -euo pipefail` | `-e` exit on error, `-u` fail on unset var, `-o pipefail` catch pipe failures |

- **Amazon Linux 2023 vs Ubuntu:**
  - `/bin/sh` points to `bash` on Amazon Linux 2023, but points to `dash` on Ubuntu—always use `#!/usr/bin/env bash` or `#!/bin/bash` so Bash features (`[[ ]]`, arrays, `pipefail`) work identically.
  - The cron daemon package/service is `cronie` (`crond.service`) on Amazon Linux 2023 (`dnf install cronie` if missing on minimal AMIs) and `cron` (`cron.service`) on Ubuntu.

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Shebang, Variables & Permissions
1. Create a working directory and write a script using `cat << 'EOF'`:
```bash
mkdir -p ~/scripts && cd ~/scripts
cat << 'EOF' > sys_info.sh
#!/usr/bin/env bash
set -euo pipefail

APP_ENV="${1:-dev}"
HOST=$(hostname)
echo "Environment: $APP_ENV | Host: $HOST | User: $USER"
EOF
```
2. Make it executable and run it with an argument:
```bash
chmod +x sys_info.sh
./sys_info.sh prod
```
Expected output:
```text
Environment: prod | Host: ip-172-31-xx-xx | User: ec2-user
```
- **What this teaches:** Shebang usage, default variable fallback (`${1:-dev}`), command substitution (`$(...)`), and execute permissions.

### Exercise 2: Functions, `if/else` & Exit Codes
1. Write a script that checks if the SSH daemon (`sshd` or `ssh`) is active using a function and returns a clear exit code:
```bash
cat << 'EOF' > check_service.sh
#!/usr/bin/env bash
set -uo pipefail

check_svc() {
  local svc_name="$1"
  if systemctl is-active --quiet "$svc_name"; then
    echo "[OK] $svc_name is running."
    return 0
  else
    echo "[ALERT] $svc_name is NOT running." >&2
    return 1
  fi
}

# Amazon Linux uses sshd; Ubuntu uses ssh (fallback check)
if systemctl list-unit-files | grep -q '^sshd.service'; then
  check_svc "sshd"
else
  check_svc "ssh"
fi
exit $?
EOF
chmod +x check_service.sh
./check_service.sh
echo "Exit code: $?"
```
Expected output:
```text
[OK] sshd is running.
Exit code: 0
```
- **What this teaches:** Defining functions with `local` variables, `if/else` branching, writing errors to `stderr` (`>&2`), and propagating exit codes.

### Exercise 3: Loops (`for` & `while`) for DevOps Checks
1. Create a script that loops over critical directories and checks disk usage threshold:
```bash
cat << 'EOF' > disk_monitor.sh
#!/usr/bin/env bash
set -euo pipefail

THRESHOLD=80
PATHS=("/" "/tmp" "/var")

for dir in "${PATHS[@]}"; do
  USAGE=$(df -P "$dir" | awk 'NR==2 {gsub("%",""); print $5}')
  if [ "$USAGE" -ge "$THRESHOLD" ]; then
    echo "WARNING: $dir is at ${USAGE}% (threshold: ${THRESHOLD}%)"
  else
    echo "OK: $dir is at ${USAGE}%"
  fi
done
EOF
chmod +x disk_monitor.sh
./disk_monitor.sh
```
Expected output:
```text
OK: / is at 18%
OK: /tmp is at 18%
OK: /var is at 18%
```
- **What this teaches:** Iterating over arrays with `for` loops, parsing command output safely, and numeric comparisons (`-ge`).

### Exercise 4: Automate with Cron (and Clean Up)
1. Verify the cron daemon is running (`crond` on Amazon Linux 2023; `cron` on Ubuntu):
```bash
# Amazon Linux 2023 (install cronie first if needed: sudo dnf install -y cronie && sudo systemctl enable --now crond)
sudo systemctl status crond --no-pager | head -n 3
# Ubuntu:
# sudo systemctl status cron --no-pager | head -n 3
```
2. Schedule `disk_monitor.sh` to log every minute for testing (back up existing crontab first):
```bash
(crontab -l 2>/dev/null || true; echo "* * * * * $HOME/scripts/disk_monitor.sh >> $HOME/scripts/disk.log 2>&1") | crontab -
crontab -l
```
3. Wait ~65 seconds, then inspect the log:
```bash
cat ~/scripts/disk.log
```
Expected output:
```text
OK: / is at 18%
OK: /tmp is at 18%
OK: /var is at 18%
```
4. **Cleanup (remove test cron job and practice files):**
```bash
crontab -l | grep -v 'disk_monitor.sh' | crontab -
rm -rf ~/scripts
```
- **What this teaches:** Cron scheduling syntax (`* * * * *`), redirecting `stdout` and `stderr` (`>> file 2>&1`), and safely removing test cron entries.

---

## 6. Real-World DevOps Usage
- **AWS EC2 User Data:** Bootstraps new instances on launch—installing Nginx, Docker, or CloudWatch agents automatically via a startup Bash script.
- **Jenkins / GitHub Actions CI/CD:** Build, test, and deployment stages execute shell scripts that fail fast on non-zero exit codes (`set -e`).
- **Docker Entrypoint Scripts:** Containers use `entrypoint.sh` scripts to check environment variables, wait for databases, and start the app with `exec`.
- **Automated Maintenance via Cron:** Runs nightly database dumps (`mysqldump`/`pg_dump`), pushes backups to S3 (`aws s3 cp`), and prunes old logs or unused Docker images.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|---|---|---|
| `Permission denied` when running `./script.sh` | Missing execute (`x`) permission bit on the file | Run `chmod +x script.sh` |
| `bad interpreter: /bin/bash^M: no such file` | File created on Windows with CRLF (`\r\n`) line endings | Strip CR characters: `sed -i 's/\r$//' script.sh` (or use `dos2unix`) |
| `syntax error: unexpected end of file` or `[: missing ]` | Missing spaces inside `[ ... ]`, unclosed quote, or missing `fi`/`done` | Run `bash -n script.sh`; always put spaces inside `[ "$a" = "$b" ]` |
| Script works manually, fails in `cron` | `cron` runs with a minimal `PATH` and different working directory | Use full paths (`/usr/bin/aws`, `$HOME/scripts/...`) or set `PATH` at top of crontab |
| `[[ : not found` or `pipefail: Illegal option` | Script executed with `sh script.sh` on Ubuntu (`dash` shell) | Use `#!/usr/bin/env bash` and execute with `./script.sh` or `bash script.sh` |

---

## 8. Interview Questions

**Beginner:**
1. Q: What is the purpose of the shebang (`#!/usr/bin/env bash`) at the top of a script?
   A: It tells the Linux kernel which interpreter to invoke to execute the file; using `env bash` finds `bash` in `PATH` portably across Linux distributions.

2. Q: How do you check whether the previous command in a script succeeded or failed?
   A: Check `$?`. An exit code of `0` means success; any non-zero value (`1`–`255`) indicates an error.

3. Q: What is the difference between `sh script.sh` and `./script.sh`?
   A: `sh script.sh` forces `/bin/sh` (which is `dash` on Ubuntu) to run the file and ignores the shebang; `./script.sh` requires execute permission and runs using the interpreter specified in the shebang.

**Intermediate:**
4. Q: Your backup script works when you run it over SSH, but fails when scheduled in `cron`. What are the first things you check?
   A: Check `PATH` and relative paths (`cron` uses a minimal environment like `/usr/bin:/bin` and starts in `$HOME`), verify script execute permissions, and check `/var/log/cron` (AL2023) or `/var/log/syslog` (Ubuntu) plus redirected script logs (`>> log 2>&1`).

5. Q: Why do DevOps engineers put `set -euo pipefail` at the top of production Bash scripts?
   A: `-e` stops the script immediately if any command fails, `-u` fails on undefined variables (preventing empty-variable accidents like `rm -rf /$DIR/`), and `-o pipefail` ensures a failure in any stage of a pipeline (`cmd1 | cmd2`) returns a non-zero exit code.

---

## 9. Quick Revision

| Concept | Key Point |
|---|---|
| Shebang | `#!/usr/bin/env bash` on line 1 selects the Bash interpreter |
| Strict Mode | `set -euo pipefail` fails fast on errors, unset vars, and broken pipes |
| Variables | `NAME="val"` (no spaces around `=`); reference safely with `"$NAME"` |
| Conditionals & Loops | `if [ ... ]; then ... fi` and `for item in ...; do ... done` |
| Functions & Exit Codes | Functions return `0-255`; `$?` reads the last exit code |
| Cron Format | `min hour day month weekday command` (`* * * * *`) |

**Must-remember commands:**
```bash
chmod +x script.sh        # Grant execute permission to script
bash -nx script.sh        # Check syntax (-n) or trace execution (-x)
echo $?                   # Print exit code of the last command (0 = OK)
crontab -e                # Edit current user's scheduled cron jobs
```

---
*Topic 12 of 20 | Linux Fundamentals for DevOps*
