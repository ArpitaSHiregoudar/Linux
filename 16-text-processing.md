# Text Processing and Filtering: Turning Raw Server Logs into Actionable Answers

Linux text processing is the art of searching, extracting, transforming, and summarizing plain-text files and command outputs directly from the terminal without opening a heavy editor or writing a full program.

---

## What is it?

In Linux, almost everything—configuration files, system logs, user lists, and command outputs—is stored or displayed as **plain text**. **Text processing and filtering** means reading that text as a stream of lines and using small, specialized command-line tools to keep only what matters, reshape it, count it, or pass it to the next command.

### Real-World Analogy

Imagine you receive a 5,000-page printed phone book and need to find out which customers in one city called support more than three times today. You would not read every page from top to bottom with a highlighter. Instead, you would run the pages through an **assembly line of specialists**:

1. One person pulls out only pages from today's city (`grep`).
2. Another cuts out just the customer name column (`cut` or `awk`).
3. Another puts the names in alphabetical order (`sort`).
4. Another counts how many times each name repeats (`uniq -c`).

Linux works the exact same way using small tools connected together.

### Key Technical Terms

- **Standard Input (`stdin`)**: The stream of text data flowing *into* a command (by default from your keyboard, or from a file/previous command).
- **Standard Output (`stdout`)**: The normal text output produced by a command (by default printed on your screen).
- **Standard Error (`stderr`)**: A separate output stream used for error messages so errors do not accidentally mix into your filtered data.
- **Pipe (`|`)**: An operator that sends the `stdout` of one command directly into the `stdin` of the next command.
- **Delimiter**: A character (such as `,`, `:`, space, or tab) that separates columns or fields in a line of text.
- **Regular Expression (Regex)**: A compact pattern language (for example, `^Error` or `[0-9]+`) used to match text patterns rather than only exact words.

---

## Why is it needed?

Production servers generate gigabytes of log lines every day across web servers, databases, kernels, and containers. When a website goes down at 2:00 AM, opening a 4 GB log file in a graphical text editor—or even `nano`/`vim`—can freeze the terminal or exhaust server memory.

Linux administrators and DevOps engineers rely on text processing because:

- **Speed and low memory usage**: Stream tools read text line by line instead of loading the whole file into RAM.
- **Remote troubleshooting**: Over an SSH session to an AWS EC2 instance, you only have a terminal—no GUI tools.
- **Automation and scripting**: CI/CD pipelines, cron jobs, health checks, and AWS CLI output parsing depend on extracting exact values reliably.
- **Safe log investigation**: You can filter, count, and inspect live production logs in read-only mode without modifying them.

---

## How does it work?

Text processing in Linux follows the **Unix Philosophy**: *write programs that do one thing well and work together through text streams*.

Step by step, a typical text-filtering pipeline works like this:

1. **Read**: A source (a file like `/var/log/nginx/access.log` or a command like `ps aux`) emits lines of text.
2. **Filter**: A tool like `grep` keeps only lines matching a pattern (for example, HTTP `500` errors).
3. **Extract / Transform**: Tools like `cut`, `awk`, `tr`, or `sed` pull out specific fields, clean characters, or replace text.
4. **Aggregate**: Tools like `sort`, `uniq`, and `wc` order lines, remove or count duplicates, and total the results.
5. **Output or Act**: The final text is printed to the terminal, saved cleanly with `tee` or `>`, or converted into arguments for another command using `xargs`.

```mermaid
flowchart LR
    A["Raw Log File or Command Output"] --> B["Filter lines (grep)"]
    B --> C["Extract or edit fields (cut, awk, sed, tr)"]
    C --> D["Order and summarize (sort, uniq, wc)"]
    D --> E["Save or execute (tee, xargs)"]
```

---

## Important Concepts

### 1. Streams vs. In-Place Editing

Most text tools (`grep`, `awk`, `cut`, `sort`, `tr`, `sed` by default) are **non-destructive**: they read input, print transformed output to the screen, and **never alter the original file**. Only specific flags like `sed -i` overwrite a file on disk.

### 2. Sorting Before Deduplicating (`sort | uniq`)

The `uniq` command only detects **adjacent** duplicate lines. If identical lines are scattered across a file, `uniq` alone will miss them. Always run `sort` right before `uniq`.

### 3. Field Extraction: `cut` vs. `awk`

| Feature | `cut` | `awk` |
| :--- | :--- | :--- |
| Best for | Strict single-character delimiters (CSV, `/etc/passwd`) | Space-separated logs with irregular spacing |
| Multiple spaces | Treats each space as a separate delimiter | Automatically treats runs of spaces/tabs as one separator |
| Reordering columns | Prints in original order only | Can reorder, format, and perform math |

### 4. Grouping the 11 Core Tools by Role

| Role | Tools | Primary Job |
| :--- | :--- | :--- |
| **Search & Compare** | `grep`, `diff` | Find matching lines; compare two files line by line |
| **Extract & Transform** | `cut`, `awk`, `sed`, `tr` | Slice columns, process fields, find/replace, translate characters |
| **Order & Count** | `sort`, `uniq`, `wc` | Sort lines, filter/count duplicates, count lines/words/bytes |
| **Route & Execute** | `tee`, `xargs` | Write to screen and file simultaneously; turn text lines into command arguments |

---

## Practical Linux Commands

> [!NOTE]
> **Permissions & Distro Differences:**
> - **Permissions**: Running these commands on your own files or command outputs requires **normal-user** permissions. Reading system logs (such as `/var/log/auth.log`, `/var/log/secure`, `/var/log/syslog`, or `/var/log/messages`) or editing `/etc/` files requires **`sudo` / root** permissions.
> - **Ubuntu/Debian vs. RHEL/Rocky Linux**: The GNU versions of `grep`, `sed`, `awk` (`gawk` on RHEL/Rocky; `mawk` or `gawk` on Ubuntu/Debian), `cut`, `sort`, `uniq`, `wc`, `tr`, `diff`, `tee`, and `xargs` behave almost identically. The main practical difference is **system log file paths**:
>   - System logs: `/var/log/syslog` (Ubuntu/Debian) vs. `/var/log/messages` (RHEL/Rocky Linux)
>   - SSH/Auth logs: `/var/log/auth.log` (Ubuntu/Debian) vs. `/var/log/secure` (RHEL/Rocky Linux)

---

### 1. `grep` — Search for Patterns in Text

**Syntax:** `grep [OPTIONS] PATTERN [FILE...]`

**Important Options:**
- `-i`: Case-insensitive search (`error`, `Error`, `ERROR`).
- `-v`: Invert match (show lines that do **not** match—great for stripping comments).
- `-n`: Show line numbers.
- `-r` or `-R`: Search recursively through directories.
- `-E`: Extended regular expressions (replaces deprecated `egrep`).
- `-c`: Print only the count of matching lines.

**Example (requires `sudo` for system auth logs):**
```bash
# Ubuntu/Debian:
sudo grep -i "failed password" /var/log/auth.log | head -n 3

# RHEL/Rocky Linux:
sudo grep -i "failed password" /var/log/secure | head -n 3
```

**Expected Output:**
```text
Nov 26 10:14:02 web-01 sshd[1842]: Failed password for invalid user admin from 203.0.113.45 port 51234 ssh2
Nov 26 10:14:05 web-01 sshd[1842]: Failed password for invalid user admin from 203.0.113.45 port 51234 ssh2
Nov 26 10:15:11 web-01 sshd[1901]: Failed password for root from 198.51.100.12 port 44810 ssh2
```
*Meaning:* Shows the first 3 failed SSH login attempts with timestamps, daemon PID, target username, and attacker IP.

---

### 2. `sed` — Stream Editor (Find, Replace, Delete Lines)

**Syntax:** `sed [OPTIONS] 'SCRIPT' [FILE...]`

**Important Options:**
- `-n`: Suppress automatic printing (commonly paired with `p` to print specific line ranges).
- `-i.bak`: Edit file in place **after** creating a `.bak` backup copy (safer than bare `-i`).
- `-E`: Use extended regex.

**Example (normal user for reading/testing; `sudo` when modifying system configs):**
```bash
# Preview replacing Port 80 with 8080 without changing the file
sed 's/listen 80;/listen 8080;/g' nginx.conf

# Print only lines 10 to 15 of a log file
sed -n '10,15p' app.log

# Delete blank lines and '#' comments when viewing a config
sed -E '/^\s*#|^\s*$/d' /etc/ssh/sshd_config | head -n 4
```

**Expected Output (for the third command):**
```text
Include /etc/ssh/sshd_config.d/*.conf
Port 22
PermitRootLogin prohibit-password
PasswordAuthentication no
```
*Meaning:* Strips noisy comments and empty lines so you see only active SSH configuration directives.

---

### 3. `awk` — Column and Pattern Processing

**Syntax:** `awk [OPTIONS] 'pattern { action }' [FILE...]`

**Important Options & Built-in Variables:**
- `-F','`: Set field delimiter (default is whitespace).
- `$1, $2, ..., $NF`: First field, second field, and last field (`$NF`).
- `$0`: The entire line.
- `NR`: Current line number.

**Example (normal user on readable files; `sudo` on `/var/log/nginx/access.log`):**
```bash
# Print IP ($1), HTTP status ($9), and request path ($7) where status >= 500
sudo awk '$9 >= 500 {print $1, $9, $7}' /var/log/nginx/access.log
```

**Expected Output:**
```text
10.0.1.24 502 /api/v1/orders
10.0.1.88 504 /api/v1/payments
10.0.1.24 500 /api/v1/checkout
```
*Meaning:* Quickly isolates server-side failures (`5xx`) along with the client/load-balancer IP and failing endpoint.

---

### 4. `cut` — Extract Specific Columns or Characters

**Syntax:** `cut [OPTIONS] [FILE...]`

**Important Options:**
- `-d ':'`: Set delimiter character.
- `-f 1,7`: Select fields 1 and 7 (`-f 1-3` for a range).
- `-c 1-10`: Extract characters 1 through 10.

**Example (normal user—`/etc/passwd` is world-readable):**
```bash
cut -d ':' -f 1,7 /etc/passwd | head -n 4
```

**Expected Output:**
```text
root:/bin/bash
daemon:/usr/sbin/nologin
www-data:/usr/sbin/nologin
ubuntu:/bin/bash
```
*Meaning:* Extracts only usernames (field 1) and their login shells (field 7) from colon-separated user records.

---

### 5. `sort` — Order Lines Alphabetically or Numerically

**Syntax:** `sort [OPTIONS] [FILE...]`

**Important Options:**
- `-n`: Numeric sort (so `10` comes after `2`, not before).
- `-r`: Reverse order (largest or Z first).
- `-k 2`: Sort by column 2.
- `-h`: Human-readable numeric sort (understands `K`, `M`, `G` like `du -h` output).
- `-u`: Output only unique lines.

**Example (normal user for home directories; `sudo` for `/var/log`):**
```bash
sudo du -sh /var/log/* 2>/dev/null | sort -hr | head -n 4
```

**Expected Output:**
```text
1.4G    /var/log/journal
320M    /var/log/nginx
48M     /var/log/syslog
12M     /var/log/apt
```
*Meaning:* Ranks log directories from largest to smallest using human-readable sizes (`G`, `M`) to spot what is filling the disk.

---

### 6. `uniq` — Filter or Count Adjacent Duplicate Lines

**Syntax:** `uniq [OPTIONS] [INPUT]`

**Important Options:**
- `-c`: Prefix each line with its occurrence count.
- `-d`: Show only lines that appeared more than once.
- `-u`: Show only lines that appeared exactly once.
- `-i`: Ignore case differences.

**Example (normal user on readable files):**
```bash
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -n 3
```

**Expected Output:**
```text
   1420 198.51.100.77
    312 203.0.113.19
     85 192.0.2.10
```
*Meaning:* Lists the top 3 IP addresses hitting the server along with their exact request counts.

---

### 7. `wc` — Word, Line, and Byte Counter

**Syntax:** `wc [OPTIONS] [FILE...]`

**Important Options:**
- `-l`: Count lines only (most used in DevOps).
- `-w`: Count words.
- `-c`: Count bytes.

**Example (normal user on readable files):**
```bash
grep "502" /var/log/nginx/error.log | wc -l
```

**Expected Output:**
```text
47
```
*Meaning:* Tells you immediately that `502` errors occurred 47 times in the error log.

---

### 8. `tr` — Translate or Delete Characters

**Syntax:** `tr [OPTIONS] SET1 [SET2]` *(reads only from `stdin`, not directly from a filename argument)*

**Important Options:**
- `-d`: Delete characters in `SET1`.
- `-s`: Squeeze repeated consecutive characters into one (great for collapsing multiple spaces).

**Example (normal user):**
```bash
# Convert uppercase to lowercase and collapse extra spaces
echo "ERROR   Connection    TIMEOUT" | tr 'A-Z' 'a-z' | tr -s ' '
```

**Expected Output:**
```text
error connection timeout
```
*Meaning:* Normalizes messy text casing and whitespace before further parsing.

---

### 9. `diff` — Compare Two Files Line by Line

**Syntax:** `diff [OPTIONS] FILE1 FILE2`

**Important Options:**
- `-u`: Unified format (`-` for removed lines, `+` for added lines)—standard in Git and patches.
- `-i`: Ignore case.
- `-w`: Ignore all whitespace differences.
- `-r`: Compare directories recursively.

**Example (normal user, or `sudo` for restricted `/etc` files):**
```bash
diff -u nginx.conf.bak nginx.conf
```

**Expected Output:**
```text
--- nginx.conf.bak	2026-11-26 09:00:00.000000000 +0000
+++ nginx.conf	    2026-11-26 09:15:12.000000000 +0000
@@ -12,7 +12,7 @@
     server {
-        listen 80;
+        listen 8080;
         server_name example.com;
     }
```
*Meaning:* Clearly highlights that line 13 changed from `listen 80;` (`-`) to `listen 8080;` (`+`).

---

### 10. `tee` — Split Output to Screen and File

**Syntax:** `command | tee [OPTIONS] FILE`

**Important Options:**
- `-a`: Append to the file instead of overwriting it.

**Example (`sudo tee` is especially useful when redirecting to root-owned files):**
```bash
echo "10.0.2.15 internal-db" | sudo tee -a /etc/hosts
```

**Expected Output:**
```text
10.0.2.15 internal-db
```
*Meaning:* Prints the line to your terminal **and** safely appends it to `/etc/hosts` with root permissions (avoiding permission errors from `sudo echo ... >> /etc/hosts`).

---

### 11. `xargs` — Build and Run Commands from Standard Input

**Syntax:** `command | xargs [OPTIONS] TARGET_COMMAND`

**Important Options:**
- `-0`: Read null-terminated items (pair with `find -print0` to handle spaces in filenames safely).
- `-n 1`: Pass one item per command execution.
- `-I {}`: Replace `{}` with the input item anywhere in the target command.
- `-p`: Prompt for confirmation before running each command (safe for destructive actions).

**Example (normal user on own files; `sudo` on system logs):**
```bash
# Safely compress all .log files older than 7 days in /var/log/app
sudo find /var/log/app -name "*.log" -mtime +7 -print0 | sudo xargs -0 -n 1 gzip
```

**Expected Output:**
```text
(No output on success; each matching .log file is compressed to .log.gz)
```
*Meaning:* Converts the list of old log file paths from `find` into safe individual `gzip` commands, even if filenames contain spaces.

---

## Real-World DevOps Use Cases

### Scenario 1: Investigating a Traffic Spike & Brute-Force Attack on an AWS EC2 Web Server

**Situation:** CloudWatch alarms show CPU at 95% on an Ubuntu EC2 instance running Nginx, and SSH login latency is high.

**Investigation Pipeline (`sudo` required for system logs):**
```bash
# 1. Find top 5 IP addresses hitting Nginx and count their requests
sudo awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -nr | head -n 5

# 2. Check which URLs are triggering 500/502/504 errors
sudo awk '$9 ~ /^5/ {print $9, $7}' /var/log/nginx/access.log | sort | uniq -c | sort -nr

# 3. Verify if an attacker IP is also brute-forcing SSH (use /var/log/secure on RHEL/Rocky)
sudo grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr | head -n 5
```

**Why it matters:** Within 10 seconds over SSH, you identify whether the outage is caused by a bot flood, a broken backend API endpoint, or an SSH brute-force attack—without installing extra monitoring agents.

---

### Scenario 2: Parsing AWS CLI Output and Automating Safe Config Audits

**Situation:** You need to list all running EC2 instances in a VPC, extract their private IPs, and check whether a recent config change on a fleet caused drift.

**Commands (normal user with configured AWS CLI profile):**
```bash
# 1. Extract Instance ID and Private IP from AWS CLI text output, sorted by IP
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].[InstanceId,PrivateIpAddress]" \
  --output text | sort -k 2 | tee running_ec2_ips.txt

# 2. Count how many running instances were found
wc -l running_ec2_ips.txt

# 3. Compare local Nginx config against golden template before reloading
diff -u golden-nginx.conf /etc/nginx/nginx.conf
```

**Why it matters:** Combining `aws --output text` with `sort`, `tee`, `wc`, and `diff` lets you audit cloud inventory and verify configuration changes before pushing them to production.

---

## Troubleshooting

| Symptom / Error | Cause | How to Investigate & Fix Safely |
| :--- | :--- | :--- |
| **`uniq -c` shows duplicates separately** | `uniq` only merges **adjacent** identical lines. | Always pipe through `sort` first: `sort file.txt \| uniq -c`. |
| **`sort` puts `10` before `2`** | Default `sort` is alphabetical (lexicographical), not numeric. | Add `-n` for numbers (`sort -n`) or `-h` for `K/M/G` sizes (`sort -h`). |
| **`sudo cmd > /etc/file` fails with `Permission denied`** | Shell redirection (`>`) runs as your normal user, not `sudo`. | Use `tee`: `echo "setting=1" \| sudo tee -a /etc/file >/dev/null`. |
| **`xargs` breaks on filenames with spaces** | By default `xargs` splits on any whitespace or newline. | Pair `find ... -print0` with `xargs -0`. |
| **`cut` outputs wrong columns on `ps` or logs** | `cut` treats consecutive spaces as empty columns. | Switch to `awk '{print $2}'`, which handles multi-space delimiters automatically. |
| **`sed -i` works on Linux but fails or behaves weirdly on scripts** | Mistyped delimiter `/` when text contains file paths (e.g., `/var/www`). | Use an alternate delimiter like `\|` or `#`: `sed 's#/var/www#/srv/www#g'`. |

---

## Best Practices

1. **Always preview before modifying (`sed` / `xargs`)**: Run `sed 's/old/new/' file` without `-i` first, and use `xargs -p` or `echo` before running `rm` or `kill` via `xargs`.
2. **Create backups on in-place edits**: Use `sed -i.bak` so you can roll back immediately with `mv file.bak file` or inspect changes with `diff -u file.bak file`.
3. **Never write filtered output back to the same input file with `>`**: Running `grep "ok" app.log > app.log` empties `app.log` before `grep` reads it. Write to a new file or a temporary file first.
4. **Filter early in the pipeline**: Put `grep` at the beginning of a pipeline so expensive commands like `sort` process far fewer lines.
5. **Security considerations**:
   - Never pass untrusted user input or filenames into `xargs` without `-0` (prevents command/argument injection).
   - Never expose sensitive logs (which may contain tokens, passwords, or PII) into world-readable temp files in `/tmp`; restrict permissions (`umask 077` or `chmod 600`) if saving excerpts.
   - Avoid running `sed -i` directly on live `/etc/` configs without testing syntax first (`nginx -t`, `sshd -t`).

---

## Interview Preparation

### Q1. Why do we almost always run `sort` before `uniq`?
**Answer:** Because `uniq` only compares **adjacent** lines. If identical lines appear in different parts of a file, `uniq` will not collapse or count them together unless `sort` groups identical lines next to each other first.

### Q2. When would you choose `awk` over `cut`?
**Answer:** Use `cut` for clean, single-character delimiters like CSVs or `/etc/passwd` (`:`). Use `awk` when columns are separated by variable numbers of spaces/tabs (like `ps aux` or log files), when you need to filter by numeric conditions (`$9 >= 500`), or when you want to reorder output columns.

### Q3. How do you append text to a root-owned file like `/etc/hosts` using `sudo` without switching to a root shell?
**Answer:** Using `tee -a` with `sudo`:
```bash
echo "127.0.0.1 myapp.local" | sudo tee -a /etc/hosts
```
A standard `sudo echo ... >> /etc/hosts` fails because the shell opens `/etc/hosts` for redirection *before* `sudo` elevates privileges.

### Q4. *(Scenario)* An EC2 instance's `/var` partition hit 100% disk usage, and an application log file has millions of lines. How do you find out which error message is spamming the log without crashing the server?
**Answer:** Stream-process the log without loading it into an editor:
```bash
sudo grep -i "error" /var/log/app/app.log | awk -F':' '{print $NF}' | sort | uniq -c | sort -nr | head -n 10
```
Wait-free tools like `grep`, `awk`, `sort`, and `uniq` read line by line with minimal memory. Once the root cause is captured, inspect disk usage (`du -sh /var/log/* | sort -hr`) and configure `logrotate` rather than blindly deleting an open log file (since deleting an open file does not free disk space until the process restarts or reloads).

### Q5. *(Scenario)* You need to find all `.tmp` files modified over 30 days ago in `/data` and delete them safely, even if folder or file names contain spaces. How do you do it?
**Answer:** Use null-delimited output with `find` and `xargs`:
```bash
# Preview first
find /data -type f -name "*.tmp" -mtime +30 -print0 | xargs -0 ls -lh

# Delete safely once verified
find /data -type f -name "*.tmp" -mtime +30 -print0 | xargs -0 rm -f
```
Using `-print0` and `-0` separates paths with a null byte (`\0`) instead of spaces or newlines, preventing broken paths or unintended file deletions.

---

## Quick Revision

### Key Takeaways

- Linux text tools read line-by-line streams, making them safe and fast for multi-gigabyte logs.
- Use `|` to chain small single-purpose tools into powerful one-liners.
- Always `sort` before `uniq`; always use `-n` or `-h` when sorting numbers or file sizes.
- Preview changes with `diff -u` or non-`-i` `sed` before touching production files.
- Always pair `find -print0` with `xargs -0` for safe filename handling.

### Essential Commands Cheat Sheet

| Command | Common Usage | What It Does |
| :--- | :--- | :--- |
| `grep` | `grep -in "error" app.log` | Case-insensitive search with line numbers |
| `sed` | `sed -i.bak 's/old/new/g' file` | Find & replace in-place with `.bak` backup |
| `awk` | `awk '$9 == 500 {print $1, $7}' access.log` | Filter by column value and print selected fields |
| `cut` | `cut -d':' -f1,3 /etc/passwd` | Extract fields 1 and 3 using `:` delimiter |
| `sort` | `sort -nr` / `sort -hr` | Sort numbers or human sizes (`K/M/G`) descending |
| `uniq` | `sort file \| uniq -c` | Count occurrences of each unique line |
| `wc` | `wc -l file.log` | Count total number of lines |
| `tr` | `tr 'a-z' 'A-Z'` / `tr -s ' '` | Translate characters or squeeze repeated spaces |
| `diff` | `diff -u old.conf new.conf` | Show unified line-by-line differences |
| `tee` | `cmd \| sudo tee -a /etc/file` | Print output and append to a root-owned file |
| `xargs` | `find . -print0 \| xargs -0 rm` | Safely pass piped items as command arguments |
