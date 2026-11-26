# Shell Scripting Basics: Automating Linux from the Command Line

A practical guide to writing safe, reliable Bash scripts for everyday Linux administration, AWS cloud automation, and DevOps workflows.

---

## What is it?

When you open a Linux terminal and type commands like `ls`, `mkdir`, or `systemctl status nginx`, a program called a **shell** reads your commands and asks the Linux operating system to run them. **Shell scripting** simply means saving a list of those commands into a plain text file so Linux can run them automatically from top to bottom, with added logic like decisions (`if/else`) and repetition (`loops`).

### Real-World Analogy

Imagine you own a coffee shop. On day one, you verbally tell a new barista every single step: *"Grind the beans, boil the water, pour into a cup, add milk, hand it to the customer."* Doing that for every single order is exhausting and error-prone. Instead, you write down a **standard recipe card** once. Whenever an order comes in, the barista just follows the recipe card step by step.

A **shell script** is that recipe card for Linux. You write the steps once, test them, and let the system execute them reliably every time.

### Important Technical Terms

| Term | Plain-English Meaning |
| :--- | :--- |
| **Shell** | A command-line interpreter that sits between you and the Linux kernel, translating typed commands into system actions. |
| **Bash** | *Bourne Again SHell* — the default and most widely used shell on Linux distributions (Ubuntu, Debian, RHEL, Rocky Linux, Amazon Linux). |
| **Shebang (`#!`)** | The very first line of a script (e.g., `#!/usr/bin/env bash`) that tells Linux which program should run the file. |
| **Standard Streams** | Three built-in data channels for every command: **stdin (`0`)** for input, **stdout (`1`)** for normal output, and **stderr (`2`)** for error messages. |
| **Exit Code** | A number (`0` to `255`) returned when a command finishes. `0` means success; any non-zero number means an error occurred. |
| **Subshell** | A child shell process spawned to execute a script or command block without polluting your current terminal session's variables. |

---

## Why is it needed?

Typing commands manually works when you manage one server once a month. In real Linux and DevOps environments, manual work breaks down quickly:

* **Eliminates Repetitive Work:** Tasks like rotating logs, backing up databases, or checking disk space across 50 servers would take hours manually. A script runs in seconds.
* **Prevents Human Error:** Forgetting one flag in a manual `tar` or `rsync` command can break a backup or delete the wrong folder. Scripts execute the exact same tested commands every time.
* **Powers Cloud & CI/CD Automation:** Cloud platforms like AWS EC2 use shell scripts (via **EC2 User Data**) to install software and configure servers automatically at boot. CI/CD pipelines (GitHub Actions, Jenkins, GitLab CI) rely heavily on Bash scripts to build, test, and deploy applications.
* **Connects Linux Tools Together:** Bash acts as the "glue" between system utilities (`grep`, `awk`, `systemctl`, `curl`, `aws` CLI) without needing to install Python or Go on minimal servers.

---

## How does it work?

When you run a shell script, the Linux kernel and the Bash interpreter follow a clear sequence:

1. **You create a text file** containing a shebang line at the top and valid Bash commands below it (for example, `backup.sh`).
2. **You make the file executable** using `chmod +x backup.sh` (or run it explicitly via `bash backup.sh`).
3. **The Linux kernel reads the first two bytes (`#!`)** when you execute `./backup.sh`. It looks up the interpreter path listed after `#!`.
4. **A new Bash process (subshell) is started** and handed the script file.
5. **Bash parses and executes line by line:** it expands variables, runs command substitutions, follows `if/else` branches and loops, connects commands with pipes (`|`), and sends output to files or the terminal.
6. **The script finishes and returns an exit code** (`0` for success, non-zero for failure) back to your terminal, cron daemon, or CI/CD runner.

```mermaid
flowchart LR
    A["Run ./deploy.sh"] --> B["Kernel reads Shebang #!/usr/bin/env bash"]
    B --> C["Spawns Bash Subshell"]
    C --> D["Parses Variables, Conditionals, Loops"]
    D --> E["Executes Commands & Redirections"]
    E --> F["Returns Exit Code 0 or Non-Zero"]
```

---

## Important Concepts

### 1. The Shebang and Comments

Always start Bash scripts with a shebang on **line 1** with no leading spaces. Anything starting with `#` on later lines is a comment ignored by Bash.

* `#!/bin/bash` — Points directly to `/bin/bash`. Common on RHEL/Rocky Linux and Ubuntu.
* `#!/usr/bin/env bash` — Searches your `PATH` for `bash`. More portable across Linux, macOS, and minimal containers where `bash` might live in `/usr/local/bin/bash`.

> **Ubuntu/Debian vs. RHEL/Rocky Note:** Never use `#!/bin/sh` if your script uses Bash features like `[[ ... ]]` or arrays. On RHEL/Rocky Linux, `/bin/sh` is a symlink to `bash`, so Bash syntax works accidentally. On Ubuntu/Debian, `/bin/sh` points to `dash` (a stricter POSIX shell), which will crash on Bash-specific syntax.

### 2. Variables and Quoting

Variables store text or numbers. **Do not put spaces around `=`** when assigning a variable. Always wrap variable expansions in double quotes (`"$VAR"`) to prevent spaces or empty values from breaking your commands.

```bash
#!/usr/bin/env bash

APP_NAME="billing-api"
PORT=8080
readonly ENV="production"   # Cannot be overwritten later

echo "Starting $APP_NAME on port ${PORT} in ${ENV}"
```

**Special Built-in Variables:**

| Variable | Meaning | Example Use |
| :--- | :--- | :--- |
| `$0` | Name of the script itself | Usage help messages |
| `$1`, `$2` | First and second arguments passed to the script | `./deploy.sh prod us-east-1` |
| `$#` | Total number of arguments passed | Checking if required args exist |
| `"$@"` | All arguments, safely preserving spaces in each | Forwarding args to another tool |
| `$?` | Exit code of the previous command | Checking if the last step failed |

### 3. Command Substitution

Command substitution captures the output of a command and stores it in a variable or passes it into another command. Always use `$(...)` instead of legacy backticks (`` `...` ``), because `$(...)` is easier to read and nest.

```bash
CURRENT_DATE=$(date +"%Y-%m-%d")
HOSTNAME_SHORT=$(hostname -s)
LOG_FILE="/var/log/backup-${HOSTNAME_SHORT}-${CURRENT_DATE}.log"
```

### 4. Exit Codes and Strict Mode (`set -euo pipefail`)

Every command reports whether it worked via an exit code (`0` = success, `1–255` = failure). By default, Bash ignores failed commands and keeps running the next line—which is dangerous in production scripts.

Adding `set -euo pipefail` at the top makes your script fail fast:

* `set -e` — Exit immediately if any command returns a non-zero exit code.
* `set -u` — Treat unset (undefined) variables as an error instead of expanding to empty text.
* `set -o pipefail` — Make a pipeline (`cmd1 | cmd2`) fail if *any* command in the pipe fails, not just the last one.

### 5. Conditionals (`if / elif / else`)

Use `[[ ... ]]` in Bash for tests. Always leave spaces inside the brackets (`[[` and `]]`).

```bash
#!/usr/bin/env bash
set -euo pipefail

CONFIG_FILE="/etc/nginx/nginx.conf"

if [[ -f "$CONFIG_FILE" ]]; then
  echo "Config found: $CONFIG_FILE"
elif [[ -d "/etc/nginx" ]]; then
  echo "Directory exists, but nginx.conf is missing."
  exit 1
else
  echo "Nginx does not appear to be installed."
  exit 1
fi
```

**Common Test Operators:**

| Category | Operator | Meaning |
| :--- | :--- | :--- |
| **Files** | `-f "$path"` | True if file exists and is a regular file |
| **Files** | `-d "$path"` | True if directory exists |
| **Files** | `-r "$path"` / `-w "$path"` | True if readable / writable |
| **Strings** | `-z "$str"` / `-n "$str"` | True if string is empty / non-empty |
| **Strings** | `"$a" == "$b"` / `"$a" != "$b"` | String equality / inequality |
| **Numbers** | `-eq`, `-ne`, `-gt`, `-lt`, `-ge`, `-le` | Equal, not equal, greater, less, greater-or-equal, less-or-equal |

### 6. Loops (`for` and `while`)

Use `for` loops when iterating over a known list of items (servers, files, arguments), and `while` loops when reading lines from a file or waiting for a condition.

```bash
# For loop over a list of services
for service in nginx postgresql redis; do
  echo "Checking $service..."
  systemctl is-active --quiet "$service" && echo "$service is running" || echo "$service is DOWN"
done

# While loop reading a file line by line safely
while IFS= read -r server; do
  [[ -z "$server" || "$server" == \#* ]] && continue
  echo "Pinging $server..."
  ping -c 1 -W 2 "$server" >/dev/null && echo "OK: $server" || echo "FAIL: $server"
done < servers.txt
```

### 7. Functions

Functions group reusable logic into named blocks. Always use `local` for variables inside functions so they do not accidentally overwrite global variables.

```bash
log_info() {
  local message="$1"
  local timestamp
  timestamp=$(date +"%Y-%m-%d %H:%M:%S")
  echo "[$timestamp] [INFO] $message"
}

log_info "Starting application deployment"
```

### 8. Piping (`|`) and Redirection (`>`, `>>`, `2>`, `&>`)

* **Piping (`|`)** sends the standard output (`stdout`) of one command directly into the standard input (`stdin`) of the next command.
* **Redirection** sends input or output to files instead of the screen.

| Syntax | What It Does |
| :--- | :--- |
| `cmd > file.txt` | Redirect `stdout` to `file.txt` (overwrites existing file) |
| `cmd >> file.txt` | Append `stdout` to the end of `file.txt` |
| `cmd 2> err.log` | Redirect `stderr` (errors) to `err.log` |
| `cmd &> all.log` | Redirect both `stdout` and `stderr` to `all.log` (Bash shorthand) |
| `cmd > /dev/null 2>&1` | Discard all output and errors silently (POSIX portable) |
| `cmd < input.txt` | Feed `input.txt` into `cmd` as `stdin` |

---

## Practical Linux Commands

### 1. `chmod` — Grant Execute Permission

Before running a script directly as `./script.sh`, the file needs execute (`x`) permission.

* **Permissions needed:** Normal user (if you own the file); `sudo` for scripts placed in system directories like `/usr/local/bin/`.

```bash
chmod 750 deploy.sh
ls -l deploy.sh
```

**Expected Output:**

```text
-rwxr-x--- 1 devops devops 412 Nov 26 19:10 deploy.sh
```

**What this means:** `750` gives the owner read/write/execute (`rwx`), the group read/execute (`r-x`), and everyone else no access (`---`).

### 2. `bash` — Run, Validate Syntax, and Debug Scripts

* **Permissions needed:** Normal user (unless commands inside the script require `sudo`/root).

```bash
# Check syntax without executing any commands
bash -n deploy.sh

# Run with execution tracing (prints every command after variable expansion)
bash -x deploy.sh
```

**Expected Output (`bash -x`):**

```text
+ APP_NAME=billing-api
+ echo 'Starting billing-api...'
Starting billing-api...
```

**What this means:** Lines starting with `+` show the exact command and expanded variable values before Bash executes them—invaluable for debugging broken conditionals or empty variables.

### 3. `command -v` — Verify Required Tools Exist

Prefer `command -v` over `which` inside scripts because `command -v` is a POSIX shell built-in and behaves consistently across distros.

* **Permissions needed:** Normal user.

```bash
command -v aws jq systemctl
```

**Expected Output:**

```text
/usr/local/bin/aws
/usr/bin/jq
/usr/bin/systemctl
```

**What this means:** Prints the path to each available binary and returns exit code `0`. If any command is missing, it returns a non-zero exit code, letting your script fail cleanly with a helpful message.

### 4. `tee` — View Output and Write to a Log Simultaneously

* **Permissions needed:** Normal user for user-owned directories; `sudo tee` when writing to root-owned paths like `/var/log/` or `/etc/`.

```bash
./healthcheck.sh | tee -a /tmp/healthcheck.log
```

**Expected Output:**

```text
[2026-11-26 19:15:02] [INFO] Disk usage on /: 42% (OK)
[2026-11-26 19:15:02] [INFO] Service nginx is active
```

**What this means:** You see the output live in your terminal *and* `-a` appends the exact same text to `/tmp/healthcheck.log`.

### 5. `grep`, `awk`, and `wc` — Process Command Output in Pipelines

* **Permissions needed:** Normal user for user files; `sudo` when reading protected system logs.

> **Distro Difference (Logs & Packages):**
> * **Ubuntu/Debian:** System logs are typically in `/var/log/syslog` and auth logs in `/var/log/auth.log`. Install tools with `sudo apt update && sudo apt install -y jq shellcheck`.
> * **RHEL/Rocky Linux:** System logs are in `/var/log/messages` and auth logs in `/var/log/secure`. Install tools with `sudo dnf install -y jq ShellCheck` (requires EPEL enabled for `ShellCheck`: `sudo dnf install -y epel-release`).

```bash
# Count failed SSH login attempts on Ubuntu/Debian (use /var/log/secure on RHEL/Rocky)
sudo grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr | head -n 3
```

**Expected Output:**

```text
     48 203.0.113.19
     15 198.51.100.44
      3 192.0.2.81
```

**What this means:** `grep` filters failed SSH lines, `awk` extracts the source IP column, `sort | uniq -c | sort -nr` counts and ranks IPs from highest to lowest, and `head -n 3` shows the top 3 offending IPs.

### 6. `shellcheck` — Static Analysis Linter for Scripts

* **Permissions needed:** `sudo` to install; normal user to run.

```bash
shellcheck deploy.sh
```

**Expected Output (when an issue is found):**

```text
In deploy.sh line 8:
rm -rf $BUILD_DIR/*
       ^--------^ SC2086 (info): Double quote to prevent globbing and word splitting.
```

**What this means:** `shellcheck` catches unquoted variables, unused variables, bashisms in `#!/bin/sh` scripts, and common syntax traps before you run the script on a production server.

---

## Real-World DevOps Use Cases

### Scenario 1: AWS EC2 User Data Bootstrap Script (Multi-Distro)

When launching an EC2 instance via Launch Templates or Terraform, **User Data** runs once at first boot as `root` to install dependencies, configure the web server, and publish a basic health endpoint.

Because teams often run both Ubuntu and Rocky Linux/RHEL AMIs, detecting the OS package manager dynamically keeps one script compatible with both:

```bash
#!/usr/bin/env bash
set -euo pipefail

LOG_FILE="/var/log/user-data-bootstrap.log"
exec > >(tee -a "$LOG_FILE") 2>&1

log() {
  echo "[$(date -u +"%Y-%m-%dT%H:%M:%SZ")] $1"
}

log "Starting EC2 instance bootstrap..."

if command -v apt-get >/dev/null 2>&1; then
  log "Detected Debian/Ubuntu system"
  export DEBIAN_FRONTEND=noninteractive
  apt-get update -y
  apt-get install -y nginx curl jq
  WEB_ROOT="/var/www/html"
elif command -v dnf >/dev/null 2>&1; then
  log "Detected RHEL/Rocky Linux system"
  dnf install -y nginx curl jq
  WEB_ROOT="/usr/share/nginx/html"
else
  log "ERROR: Unsupported Linux distribution"
  exit 1
fi

# Fetch Instance ID safely using AWS IMDSv2 token
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
INSTANCE_ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" "http://169.254.169.254/latest/meta-data/instance-id")

echo "<h1>Healthy - Instance: ${INSTANCE_ID}</h1>" > "${WEB_ROOT}/index.html"

systemctl enable --now nginx
log "Bootstrap complete. Nginx is running."
```

**Why this matters in AWS:** Using `exec > >(tee -a "$LOG_FILE") 2>&1` saves all startup logs to `/var/log/user-data-bootstrap.log` for later debugging, and using an **IMDSv2** token meets modern AWS EC2 security standards.

---

### Scenario 2: Production Disk & Service Health Monitor (Cron-Ready)

In production environments without heavy monitoring agents—or as a lightweight pre-check in auto-scaling/cron—DevOps engineers write health check scripts that inspect disk space and verify critical systemd services.

```bash
#!/usr/bin/env bash
set -euo pipefail

THRESHOLD=80
SERVICES=("nginx" "sshd")
EXIT_CODE=0

check_disk() {
  local mount_point="$1"
  local usage
  usage=$(df -P "$mount_point" | awk 'NR==2 {gsub("%", "", $5); print $5}')

  if [[ "$usage" -ge "$THRESHOLD" ]]; then
    echo "CRITICAL: Disk usage on $mount_point is ${usage}% (threshold: ${THRESHOLD}%)" >&2
    EXIT_CODE=1
  else
    echo "OK: Disk usage on $mount_point is ${usage}%"
  fi
}

check_services() {
  for svc in "${SERVICES[@]}"; do
    if systemctl is-active --quiet "$svc"; then
      echo "OK: Service $svc is active"
    else
      echo "CRITICAL: Service $svc is NOT running" >&2
      EXIT_CODE=1
    fi
  done
}

check_disk "/"
check_services
exit "$EXIT_CODE"
```

> **Note:** When scheduling this script in `cron`, Ubuntu/Debian runs the `cron` service (`systemctl status cron`), whereas RHEL/Rocky Linux runs `crond` (`systemctl status crond`). Always pass full paths or set `PATH` at the top of your crontab.

---

## Troubleshooting

| Symptom / Error | Root Cause | How to Investigate & Fix Safely |
| :--- | :--- | :--- |
| `bash: ./script.sh: Permission denied` | File lacks execute (`x`) permission, or the filesystem is mounted with `noexec` (common on `/tmp` in hardened servers). | Check permissions with `ls -l script.sh`. Fix with `chmod 750 script.sh`. If `/tmp` is `noexec`, move the script to `/usr/local/bin/` or `~/bin/`. |
| `/usr/bin/env: ‘bash\r’: No such file or directory` | Script was edited on Windows and saved with CRLF (`\r\n`) line endings instead of Unix LF (`\n`). | Inspect with `file script.sh` (look for `CRLF line terminators`). Fix with `sed -i 's/\r$//' script.sh` or `dos2unix script.sh`. |
| `script.sh: 5: [[: not found` | Script uses `#!/bin/sh` on Ubuntu/Debian (which invokes `dash`) alongside Bash syntax like `[[ ... ]]`. | Change line 1 to `#!/usr/bin/env bash` or rewrite conditionals using POSIX `[ ... ]`. |
| Script works in SSH, fails in `cron` | `cron` runs with a minimal environment (`PATH=/usr/bin:/bin`). Tools in `/usr/local/bin` (like `aws` or custom binaries) aren't found. | Run `command -v aws` to find the full path, then set `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin` inside the script or crontab. |
| `[: =: unary operator expected` | Unquoted variable in `[ $VAR = "prod" ]` expanded to nothing when `VAR` was empty. | Always double-quote variables (`"$VAR"`) and prefer `[[ "$VAR" == "prod" ]]` in Bash scripts. |
| Pipeline exits `0` even though the first command failed | By default, a pipe (`cmd1 | cmd2`) returns only the exit code of the *last* command (`cmd2`). | Enable `set -o pipefail` at the top of the script so any failure in the pipeline returns a non-zero exit code. |

---

## Best Practices

### Industry Standards & Reliability
* **Always enable `set -euo pipefail`:** Catch failed commands, typos in variable names, and broken pipes immediately instead of letting a broken deployment continue.
* **Make scripts idempotent:** Running a setup script twice should leave the server in the same healthy state without errors (e.g., use `mkdir -p` instead of `mkdir`, check if a line exists before appending with `>>`).
* **Use `mktemp` for temporary files:** Never write to predictable filenames like `/tmp/output.txt` (which causes race conditions and symlink attacks). Use `TMP_FILE=$(mktemp)` and clean it up with a trap: `trap 'rm -f "$TMP_FILE"' EXIT`.
* **Lint with `shellcheck`:** Run `shellcheck` locally and inside CI/CD pipelines before merging any shell script changes.

### Security Considerations
* **Never hardcode secrets:** Do not put AWS access keys, database passwords, or API tokens directly inside `.sh` files. Use **IAM Instance Profiles/Roles** on AWS EC2, AWS Systems Manager Parameter Store, Secrets Manager, or environment variables loaded from a `chmod 600` file.
* **Never use `chmod 777`:** Giving everyone write access lets any local user modify a script that might later run as `root` or `sudo`. Use `750` for shared group scripts or `700` for private admin scripts.
* **Guard destructive commands:** Never write `rm -rf "$DIR"/*` without verifying `$DIR` is set and non-empty. Use parameter expansion safety: `rm -rf "${DIR:?}/"*` (aborts immediately if `DIR` is empty or unset).

### Common Beginner Mistakes to Avoid
* Adding spaces around `=` in assignments (`VAR = "value"` fails because Bash tries to run a command named `VAR`).
* Leaving out spaces inside `[ "$a" = "$b" ]` or `[[ "$a" == "$b" ]]`.
* Parsing `ls` output inside scripts (`for f in $(ls)` breaks on filenames with spaces). Use shell globs directly: `for f in /var/log/*.log; do ... done`.
* Using `cd /some/dir` without checking if it succeeded—if `/some/dir` doesn't exist, subsequent commands run in the wrong directory (`cd /some/dir || exit 1`).

---

## Interview Preparation

### 1. What is the difference between `#!/bin/bash` and `#!/usr/bin/env bash`, and why does `#!/bin/sh` cause issues across Linux distros?
**Answer:** `#!/bin/bash` hardcodes the exact path to the Bash binary, whereas `#!/usr/bin/env bash` looks up `bash` dynamically in the user's `PATH`, making scripts more portable across different Unix/Linux systems. `#!/bin/sh` invokes the system's POSIX shell: on RHEL/Rocky Linux, `/bin/sh` points to `bash`, but on Ubuntu/Debian it points to `dash`. If a script has `#!/bin/sh` and uses Bash features like `[[ ... ]]` or arrays, it will work on RHEL/Rocky and break on Ubuntu/Debian.

### 2. What does `set -euo pipefail` do, and are there any edge cases to watch out for?
**Answer:** `-e` exits on any non-zero command return; `-u` fails if an undefined variable is referenced; `-o pipefail` ensures a pipeline returns the exit code of the first failing command rather than the last. One common edge case is `grep`: if `grep` finds zero matches, it returns exit code `1`, which will abort a `set -e` script unless handled intentionally (for example, `grep "pattern" file.log || true`).

### 3. Why should you use `"$@"` instead of `$*` or unquoted `$@` when forwarding script arguments?
**Answer:** `"$@"` expands each positional argument as a separate quoted string, preserving spaces inside arguments (e.g., `"my file.txt"` stays one argument). Unquoted `$@` or `$*` splits arguments on spaces, while `"$*"` merges all arguments into a single string joined by the first character of `IFS`.

### 4. Scenario: Your backup script works perfectly when you run it manually over SSH, but fails every night when triggered by `cron`. How do you troubleshoot it?
**Answer:**
1. **Check cron logs:** Inspect `/var/log/syslog` (Ubuntu/Debian) or `/var/log/cron` (RHEL/Rocky) to confirm the job actually triggered and check for error messages.
2. **Capture script output:** Redirect both stdout and stderr in the crontab entry (`0 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1`) to see the exact failure.
3. **Check `PATH` and environment variables:** `cron` runs with a minimal `PATH` (`/usr/bin:/bin`) and does not load `.bashrc` or `.bash_profile`. Tools like `aws`, `docker`, or custom scripts often fail with `command not found` unless full paths or an explicit `PATH=` are defined inside the script.
4. **Check relative paths:** `cron` starts in the user's home directory, so any relative path like `./config.env` will fail if you didn't `cd` to the script directory or use absolute paths.

### 5. Scenario: A junior engineer's cleanup script ran `rm -rf $BUILD_DIR/*` in CI/CD, and `$BUILD_DIR` happened to be unset—deleting critical root files. How did this happen and how do you prevent it?
**Answer:** Because `$BUILD_DIR` was unset and unquoted, Bash expanded `$BUILD_DIR/*` to `/*`, turning the command into `rm -rf /*`. To prevent this:
1. Always set `set -u` (`nounset`) at the top of scripts so unset variables cause an immediate abort.
2. Quote the path and enforce a non-empty check: `rm -rf "${BUILD_DIR:?BUILD_DIR must be set}/"*`.
3. Validate the target directory exists (`[[ -d "$BUILD_DIR" ]]`) and never test destructive scripts as `root` without dry-run checks first.

---

## Quick Revision

### Key Takeaways
* A shell script is a plain-text file of commands run sequentially by an interpreter defined on line 1 (`#!/usr/bin/env bash`).
* Start production scripts with `set -euo pipefail` so failures stop immediately rather than cascading silently.
* Always double-quote variables (`"$VAR"`, `"$@"`) and avoid spaces around `=` during assignment.
* Use `[[ ... ]]` for Bash tests, `$(...)` for command substitution, and `local` inside functions.
* Expect distribution differences between **Ubuntu/Debian** (`apt`, `cron`, `/bin/sh -> dash`, `/var/log/syslog`) and **RHEL/Rocky Linux** (`dnf`, `crond`, `/bin/sh -> bash`, `/var/log/messages`).

### Commands & Syntax Cheat Sheet

| Item | Purpose | Example |
| :--- | :--- | :--- |
| `#!/usr/bin/env bash` | Portable Bash shebang | First line of every Bash script |
| `set -euo pipefail` | Strict error & unset-var handling | Top of script (right after shebang) |
| `chmod 750 script.sh` | Make script executable safely | Owner `rwx`, group `r-x`, others none |
| `bash -n script.sh` | Syntax check without running | Pre-flight validation |
| `bash -x script.sh` | Print expanded commands while running | Step-by-step debugging |
| `shellcheck script.sh` | Static linter for bugs & quoting | Run locally and in CI/CD |
| `$(command)` | Capture command output | `TODAY=$(date +%F)` |
| `cmd > out.log 2>&1` | Redirect stdout and stderr to file | Cron job logging |
| `cmd1 \| tee -a out.log` | Show output on screen and append to log | Interactive automation scripts |
| `"${VAR:?msg}"` | Abort if `VAR` is empty or unset | Guarding `rm -rf` or critical paths |

### What to Remember for Actual DevOps Work
* **Cloud & CI/CD Ready:** Your scripts will run unattended in AWS EC2 User Data, systemd timers, cron jobs, and GitHub Actions/Jenkins runners—never write scripts that wait for interactive keyboard prompts (`read`) unless specifically intended for CLI tools.
* **Logs Are Your Lifeline:** Always log timestamps and redirect `stdout`/`stderr` clearly so you can diagnose why a 3:00 AM automation job failed.
* **Know When to Switch Languages:** Bash is unbeatable for glueing Linux commands, file checks, and service orchestration together. When a script grows beyond ~150 lines or needs complex JSON parsing, API retries, and data structures, switch to Python or Go.
