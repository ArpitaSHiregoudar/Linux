# Text Processing and Filtering
> Extract, transform, sort, and summarize logs and config files directly from the Linux terminal using standard CLI streams.

---

## 1. Introduction
- **Text processing** means reading, searching, modifying, and summarizing plain-text files (logs, configs, CSVs) without opening an editor.
- Linux treats almost everything—application logs, `/etc` configs, and command outputs—as plain text lines.
- **Filtering** narrows thousands of lines down to only the errors, IPs, or values you care about.
- Tools work together in pipelines (`|`), where one command's output becomes the next command's input.
- **Analogy:** Think of a coffee filter and grinder—raw log lines pour in at the top, and each piped tool removes noise until only clean, structured insights drip out.

---

## 2. Why Is It Needed?
- **Fast Incident Debugging on EC2:** Quickly pinpoint `502`/`500` errors or failed SSH logins inside multi-gigabyte logs over a lightweight SSH session.
- **Zero-Dependency Automation:** Tools like `grep`, `sed`, `awk`, and `cut` are preinstalled on virtually every Linux server and CI/CD runner.
- **Dynamic Config Updates:** Patch ports, endpoints, or feature flags in config files automatically during EC2 user-data scripts or CI/CD deploys.
- **Log Aggregation & Reporting:** Count unique client IPs, top error codes, or line counts without importing logs into external tools.

---

## 3. How It Works
1. **Input Stream:** Text enters from a file (`app.log`) or standard input (`stdin`) via a pipe (`|`).
2. **Line-by-Line Processing:** Utilities read one line at a time into memory, keeping RAM usage tiny even on large files.
3. **Pattern Matching & Splitting:** Tools match regex/text patterns (`grep`, `sed`) or split lines into columns using delimiters (`cut`, `awk`).
4. **Pipeline Chaining:** Standard output (`stdout`) streams into the next command (`sort`, `uniq`, `wc`) or directly to `xargs` as command arguments.

```
[ app.log ] ──▶ grep "ERROR" ──▶ awk '{print $1}' ──▶ sort | uniq -c ──▶ [ Top Error IPs ]
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `grep` | Searches for text or regex patterns in files/streams | No (Yes for `/var/log/secure` or `auth.log`) |
| `sed` | Stream editor for find/replace, deleting, or printing lines | No (Yes to edit system configs in `/etc`) |
| `awk` | Column-based text processor for extracting fields and totals | No |
| `cut` | Extracts specific character ranges or delimiter-separated columns | No |
| `sort` | Orders lines alphabetically, numerically, or by column | No |
| `uniq` | Collapses or counts adjacent duplicate lines | No |
| `wc` | Counts lines, words, and bytes/characters | No |
| `xargs` | Converts stdin text into arguments for another command | Depends on target command |

---

### `grep` — Search & Filter Lines

```bash
# Case-insensitive search with line numbers for "error" in a log file
grep -in "error" app.log
```
Expected output:
```text
14:2026-12-01 08:12:03 ERROR Database connection timeout
29:2026-12-01 08:15:44 error Failed to reach upstream 10.0.1.25
```

- `-i`: Ignore case (`Error`, `ERROR`, `error`).
- `-n`: Show matching line numbers.
- `-v`: Invert match (exclude lines matching the pattern, great for stripping `#` comments).
- `-r`: Recursive search across directories (e.g., `grep -rn "listen 80" /etc/nginx/`).
- `-E`: Extended regex (e.g., `grep -E "500|502|503" access.log`).
- `-c`: Return only the count of matching lines.

> **AL2023 vs Ubuntu:** Both include GNU `grep`. On Amazon Linux 2023, SSH logs live in journald (`journalctl -u sshd`) or `/var/log/messages` (if `rsyslog` is installed); on Ubuntu, SSH auth logs live in `/var/log/auth.log`.

---

### `sed` — Stream Edit & Replace

```bash
# Replace port 8080 with 80 in output (preview without modifying file)
sed 's/8080/80/g' app.conf

# Edit file in-place and keep a .bak backup copy
sed -i.bak 's/DEBUG=true/DEBUG=false/g' .env

# Print only lines 5 through 10 of a file
sed -n '5,10p' app.log
```
Expected output (preview):
```text
server_port=80
healthcheck_url=http://localhost:80/health
```

- `s/old/new/g`: Substitute all occurrences on each line (`g` = global).
- `-i` / `-i.bak`: Edit the file in place (use `.bak` to create a rollback backup).
- `-n` with `p`: Suppress default output and print only requested line ranges (`5,10p`).
- `/pattern/d`: Delete lines matching a pattern (e.g., `sed '/^#/d' config.ini`).

> **AL2023 vs Ubuntu:** Both use GNU `sed`, so `-i` and `-i.bak` syntax behave identically. (macOS BSD `sed` differs and requires `-i ''`.)

---

### `awk` — Column Extraction & Reporting

```bash
# Print the 1st and 7th space-separated columns from a log
awk '{print $1, $7}' access.log

# Parse /etc/passwd using ":" as delimiter and print username + shell
awk -F: '{print $1, $NF}' /etc/passwd | head -n 3
```
Expected output:
```text
root /bin/bash
bin /sbin/nologin
daemon /sbin/nologin
```

- `-F:`: Set field delimiter (default is any whitespace).
- `$1, $2, $NF`: First field, second field, and last field (`NF` = number of fields).
- `$0`: Entire line.
- `NR`: Current line (record) number (e.g., `awk 'NR>1 {sum+=$3} END {print sum}'`).

> **AL2023 vs Ubuntu:** Amazon Linux 2023 ships `gawk` (GNU Awk) as `awk`; minimal Ubuntu ships `mawk` by default. Stick to POSIX features (`-F`, `$1`, `NR`, `END`) so scripts work cleanly on both.

---

### `cut`, `sort`, `uniq`, `wc` — Slice, Order, Count

```bash
# Extract the 2nd comma-separated field, sort, and count unique occurrences
cut -d',' -f2 users.csv | sort | uniq -c | sort -rn

# Count total lines in a log file
wc -l app.log
```
Expected output:
```text
      4 us-east-1
      2 eu-west-1
      1 ap-south-1
```
```text
142 app.log
```

- `cut -d',' -f1,3`: Split by single character `,` and extract fields 1 and 3 (use `awk` instead when columns are separated by variable spaces).
- `sort -n` / `-r` / `-k2`: Numeric sort (`-n`), reverse order (`-r`), sort by column 2 (`-k2`).
- `uniq -c` / `-d`: Prefix lines with occurrence count (`-c`) or show only duplicates (`-d`). **Always `sort` before `uniq`**, because `uniq` only checks adjacent lines.
- `wc -l` / `-w` / `-c`: Count lines (`-l`), words (`-w`), or bytes (`-c`).

---

### `xargs` — Build Commands from Output

```bash
# Find .log files older than 7 days and safely pass them to rm
find /tmp/logs -name "*.log" -mtime +7 -print0 | xargs -0 rm -f

# Read a list of service names and check each one with a placeholder
printf "sshd\ncrond\n" | xargs -I {} echo "Checking service: {}"
```
Expected output:
```text
Checking service: sshd
Checking service: crond
```

- `-0` (with `find ... -print0`): Safely handles filenames with spaces or special characters.
- `-I {}`: Replaces `{}` with each input line instead of appending all inputs at the end.
- `-n 1`: Passes one argument per command execution.
- `-P 4`: Runs up to 4 processes in parallel.

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Create a Practice Lab with Sample Logs & Configs
Run these commands to create an isolated lab folder with a sample web access log and app config:

```bash
mkdir -p ~/text-lab && cd ~/text-lab

cat << 'EOF' > access.log
192.168.1.10 - - [01/Dec/2026:10:00:01] "GET /api/health HTTP/1.1" 200 128
10.0.2.15 - - [01/Dec/2026:10:00:05] "POST /api/login HTTP/1.1" 401 64
10.0.2.15 - - [01/Dec/2026:10:00:08] "POST /api/login HTTP/1.1" 401 64
172.16.0.9 - - [01/Dec/2026:10:01:12] "GET /api/orders HTTP/1.1" 502 512
192.168.1.10 - - [01/Dec/2026:10:01:30] "GET /api/orders HTTP/1.1" 200 1024
172.16.0.9 - - [01/Dec/2026:10:02:00] "GET /api/checkout HTTP/1.1" 500 256
10.0.2.15 - - [01/Dec/2026:10:02:15] "GET /api/health HTTP/1.1" 200 128
EOF

cat << 'EOF' > app.conf
# App environment config
APP_ENV=staging
APP_PORT=8080
LOG_LEVEL=DEBUG
DB_HOST=10.0.1.40
EOF
```
- **Teaches:** Setting up realistic Nginx-style logs and key-value config files safely without touching live `/etc` or `/var/log` files.

---

### Exercise 2: Find Failing Requests and Rank Top Client IPs
Filter HTTP `4xx`/`5xx` responses and count requests per IP:

```bash
# 1. Find all 500 or 502 server errors
grep -E " (500|502) " access.log

# 2. Rank all client IPs by request count (highest first)
awk '{print $1}' access.log | sort | uniq -c | sort -rn
```
Expected output:
```text
172.16.0.9 - - [01/Dec/2026:10:01:12] "GET /api/orders HTTP/1.1" 502 512
172.16.0.9 - - [01/Dec/2026:10:02:00] "GET /api/checkout HTTP/1.1" 500 256
```
```text
      3 10.0.2.15
      2 192.168.1.10
      2 172.16.0.9
```
- **Teaches:** Combining `grep -E`, `awk`, `sort`, and `uniq -c` to triage outages and identify noisy clients or attackers.

---

### Exercise 3: Strip Comments & Patch Config Safely with `sed` and `cut`
Inspect active config values and update settings in place with a backup:

```bash
# 1. View config without comment or blank lines, and extract keys only
grep -vE '^(#|$)' app.conf | cut -d'=' -f1

# 2. Switch staging to production and save backup app.conf.bak
sed -i.bak -e 's/APP_ENV=staging/APP_ENV=production/' -e 's/LOG_LEVEL=DEBUG/LOG_LEVEL=INFO/' app.conf
cat app.conf
```
Expected output:
```text
APP_ENV
APP_PORT
LOG_LEVEL
DB_HOST
```
```text
# App environment config
APP_ENV=production
APP_PORT=8080
LOG_LEVEL=INFO
DB_HOST=10.0.1.40
```
- **Teaches:** Using `grep -vE` + `cut` to audit configs and `sed -i.bak` to perform safe, reversible updates in deployment scripts.

---

### Exercise 4: Batch Inspect System Users & Process Files with `xargs`
Count real login shells on your EC2 instance and verify backup files:

```bash
# 1. Count how many system accounts use each shell
awk -F: '{print $NF}' /etc/passwd | sort | uniq -c | sort -rn

# 2. Find .bak files in ~/text-lab and count their lines via xargs
find ~/text-lab -name "*.bak" -print0 | xargs -0 wc -l
```
Expected output (line counts and shells vary slightly between AL2023 and Ubuntu):
```text
     24 /sbin/nologin
      2 /bin/bash
      1 /bin/sync
```
```text
 5 /home/ec2-user/text-lab/app.conf.bak
```
- **Teaches:** Auditing `/etc/passwd` with `awk` and safely piping `find` results into `xargs`.

---

### Exercise 5: Cleanup Lab Files
Remove the temporary lab folder when done to keep your EC2 disk clean (and stop/terminate unused EC2 instances from the AWS Console if not needed):

```bash
cd ~ && rm -rf ~/text-lab
```
- **Teaches:** Keeping EC2 instances tidy after hands-on practice.

---

## 6. Real-World DevOps Usage
- **Nginx / ALB Log Triage:** Run `awk '$9 >= 500 {print $7}' /var/log/nginx/access.log | sort | uniq -c | sort -rn` during an incident to immediately identify which API endpoints are throwing `5xx` errors.
- **EC2 User-Data & CI/CD Templating:** Use `sed -i` in Jenkins or GitHub Actions deploy scripts to inject environment variables, container image tags, or reverse-proxy upstreams before restarting services.
- **Docker Container Cleanup:** Pipe filtered container or image IDs into `xargs` (e.g., `docker ps -aq --filter status=exited | xargs -r docker rm`) inside nightly maintenance cron jobs.
- **Ansible / Shell Inventory Parsing:** Use `grep -v '^#'`, `cut`, and `awk` to parse `/etc/hosts`, `.env` files, or AWS CLI `--output text` responses inside automation scripts.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `uniq -c` shows duplicate entries separately | `uniq` only compares adjacent identical lines | Always pipe through `sort` first: `sort file \| uniq -c` |
| `cut -f2` prints the wrong field on space-padded logs | `cut` treats each consecutive space as a separate delimiter | Use `awk '{print $2}'` instead of `cut` for variable whitespace |
| `sed -i` fails with `Permission denied` on `/etc/...` | System config files are owned by `root` | Run with `sudo sed -i.bak ...` and double-check the command first |
| `xargs` breaks on filenames containing spaces | Default `xargs` splits on whitespace and newlines | Pair `find ... -print0` with `xargs -0` |
| `grep: /var/log/auth.log: Permission denied` | Security/auth logs restrict non-root read access | Use `sudo grep ...` (or `sudo journalctl -u sshd` on AL2023) |

---

## 8. Interview Questions

**Beginner:**
1. Q: Why do we pipe `sort` before `uniq`?
   A: `uniq` only detects adjacent duplicate lines; `sort` groups identical lines together so `uniq` (or `uniq -c`) can deduplicate or count all occurrences accurately.

2. Q: When should you use `awk` instead of `cut`?
   A: Use `cut` for fixed single-character delimiters like commas (`-d','`) or colons (`-d':'`). Use `awk` when fields are separated by variable spaces/tabs, or when you need conditions and math.

3. Q: What does `grep -v` do, and when is it useful in DevOps?
   A: `grep -v` inverts the match to show lines that do *not* contain a pattern—commonly used to exclude `#` comments, blank lines, or noisy health-check requests from logs.

**Intermediate:**
4. Q: On an EC2 instance, Nginx is throwing intermittent `502` errors. How do you quickly find the top 5 failing URLs from `/var/log/nginx/access.log`?
   A: Filter for `502`, extract the URL column, count duplicates, and show the top 5:
   `awk '$9 == 502 {print $7}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -n 5`

5. Q: How do you safely replace a value across a config file in a deploy script without risking broken filenames or irreversible mistakes?
   A: Use `sed -i.bak 's/old/new/g' file.conf` so a `.bak` backup is created automatically, and test the regex first without `-i`.

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| `grep` | Searches lines matching text or regex (`-i`, `-v`, `-E`, `-r`, `-n`) |
| `sed` | Replaces or deletes text streams (`s/old/new/g`, `-i.bak`) |
| `awk` | Splits lines into columns (`$1`, `$NF`, `-F:`) and aggregates data |
| `cut` | Slices columns by fixed delimiter (`-d`) and field (`-f`) |
| `sort` & `uniq` | Always `sort` before `uniq -c` to count unique values |
| `wc` | Counts lines (`-l`), words (`-w`), and bytes (`-c`) |
| `xargs` | Passes piped input safely as command arguments (`-0`, `-I {}`) |

**Must-remember commands:**
```bash
grep -in "error" app.log                              # Case-insensitive search with line numbers
sed -i.bak 's/old/new/g' app.conf                     # In-place replace with backup
awk '{print $1}' access.log | sort | uniq -c | sort -rn   # Top occurrences by first column
grep -vE '^(#|$)' app.conf | cut -d'=' -f1            # List active config keys without comments
find . -name "*.log" -print0 | xargs -0 wc -l         # Safely count lines across matched files
```

---
*Topic 16 of 20 | Linux Fundamentals for DevOps*
